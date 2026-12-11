# Testy skriptů: záloha serveru, stahování a trezor na NASu, deník selhání, brány CO BĚŽÍ a kompatibility APK, pojistka push a hlášky bez dohadu

**Vlastník oblasti:** vývoj a provoz / shellové testy skriptů záloh serveru a NAS, bran dokumentace CO BĚŽÍ a kompatibility APK, pojistky `gb.ps1 push` a chybových hlášek bez nezměřeného závěru.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy a zdroj shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `scripts/server/tests/test-backup-server.sh` | `edb70220c4212b4e261c8a444ada485a4f5b67cd52e53312d9ff06011ce0d80f` | 556 |
| `scripts/server/tests/test-pull-chain.sh` | `58fefe0993e6358767fce043c79f9023cc553ea8a6ce05220a402df289670e2a` | 396 |
| `scripts/server/tests/test-vault-sync.sh` | `c3bb9c75fc93dcb6cffa0f09ee9225649cadcf92a8af778be63e2f9ce40ff368` | 370 |
| `scripts/tests/test-brana-kompatibilita-apk_2026_09_24.sh` | `5c2cc8e9d652dee78be0316cde123a0b14b05ff951191c32101cdfb279ec74d3` | 200 |
| `scripts/tests/test-co-bezi-evidence_2026_09_24.sh` | `7afa9414a36a18a4f22eedfb9d0a3ce7ef36e3df95460cb3794a584f27e71cc6` | 231 |
| `scripts/tests/test-co-bezi.sh` | `3d9dcaf50813cceffd1bd212bf2b299b3a4e03544149a9e2f3a8c616172b75fe` | 161 |
| `scripts/tests/test-denik-selhani.sh` | `182a73f12cdf76790a6b270b489c92b1b3f31b6ec67a567e599be47a1d14e33a` | 162 |
| `scripts/tests/test-gb-push-onedrive_2026_09_23.sh` | `d86aaa7bd9ac9acb1608244bd0e7c871204e9680014dc9736848e70c9fa9151f` | 110 |
| `scripts/tests/test-hlaska-g5-nehada_2026_09_24.sh` | `77a6eea2c2379a48abd2e9894a4c84b189463403a111278cdc3799cf5f97a9f4` | 197 |
| `scripts/tests/test-hlaska-nehada-squash_2026_09_24.sh` | `d0098282c0faa5cacb0c6fa7b53d38f53e0ba87ed9996600819b44bc43fd5778` | 187 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Funkce záloh serveru a NAS](../provoz/server-nas-zalohy.md) · [Výdejní okénko pull](../provoz/nasazeni-a-pull-guard.md) · [Zálohy serveru a NAS (technika)](../../technika/server-nas-zalohy.md) · [Brána CO BĚŽÍ](../provoz/brana-co-bezi.md) · [Brána kompatibility APK](../provoz/brana-kompatibility-apk.md) · [Sestavovací skript APK](../provoz/build-apk-skript.md) · [gb.ps1](../provoz/gb-vyvojarsky-obal.md)

Deset shellových testových skriptů ze září 2026 (podle komentářů s úpravami až do listopadu 2026) hlídá provozní skripty projektu: zálohu serveru šifrovanou gpg, zamítnutou variantu stahování záloh na NAS, trezor na NASu, deník selhání kopie na NAS, dvě vrstvy brány dokumentace CO BĚŽÍ, bránu kompatibility APK, pojistku `gb.ps1 push` a dvě chybové hlášky, které nemají k naměřenému přidávat nezměřený závěr. Testy běží v dočasných adresářích s podstrčenými příkazy, nebo čtou jen text testovaného skriptu. Reference vychází z ruční četby současného zdroje. **Tyto testové skripty zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o provozních skriptech

Testy nedokládají, že zálohy na serveru nebo NASu skutečně běží, ani že brány v provozu zastaví chybné vydání. Dokládají jen, co by testovaný skript vrátil a zapsal v dočasném prostředí s podstrčenými příkazy, nebo co obsahuje jeho text. Příklady:

- Modul 1 (`test-backup-server.sh`): bez souboru hesla skript skončí nenulovým kódem bez statusu a na NASu nevznikne soubor `*.tar.gz`; úspěšný archiv na NASu musí jít rozšifrovat a rozbalit.
- Modul 1 (`test-backup-server.sh`): kód 1 z `tar` je varování zapsané do statusu, kód 2 zastaví běh bez statusu.
- Modul 2 (`test-pull-chain.sh`): výdejní okénko odmítne zápis na server (`rsync` bez `--sender`) a smazání záloh na serveru nesmaže kopii na NASu.
- Modul 3 (`test-vault-sync.sh`): přepis souboru na místě do trezoru neprojde a negativní kontrola ukazuje, že `rsync` bez `--ignore-existing` by přepsal.
- Modul 3 (`test-vault-sync.sh`): trezor se stářím 40 h i 26 h (práh 20 h) zastaví běh, při 40 h odejde ping selhání.
- Modul 4 (`test-brana-kompatibilita-apk_2026_09_24.sh`): `VERDICT_OK` bez výslovného „nic“ v `prestava_fungovat` zastaví parser kompatibility kódem 1.
- Modul 5 (`test-co-bezi-evidence_2026_09_24.sh`): jediný rozbitý údaj v kopii tabulky CO JE V REPU dá kód 1 s hláškou, která jmenuje řádek.
- Modul 6 (`test-co-bezi.sh`): tabulka bez nadpisu nebo řádku dá kód 2 (NEVÍME), ne 0.
- Modul 7 (`test-denik-selhani.sh`): po selhání kopie na NAS se potvrzenka o úspěchu nezmění a deník počítá selhání po sobě.
- Modul 8 (`test-gb-push-onedrive_2026_09_23.sh`): verdikt `STAV: OK` v `gb.ps1 push` je podmíněný stavem z `git status`.
- Modul 9 (`test-hlaska-g5-nehada_2026_09_24.sh`): tělo brány G5 netvrdí, že číslo verze už jednou odešlo.
- Modul 10 (`test-hlaska-nehada-squash_2026_09_24.sh`): hláška o odepřeném zápisu nese uid i jméno a squash exportu označí otazníkem.

Testované produkční skripty a dokumenty se zde nečetly; odkazy vedou na jejich přijaté reference. Tvrzení hlaviček o tom, co se v provozu stalo (data selhání, přerušené běhy, změřené doby), jsou tvrzení autora testu; test je nedokládá.

V souborech je 63 evidovaných identit: 63 vlastních pomocných definic (shellové funkce, žádná uvnitř jiné funkce). Terminální test cases, registrační kořeny, vnořené callbacky ani místa čtení konfigurace ve zmrazeném inventáři těchto souborů nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují a žádná současná shellová funkce není mimo zmrazený inventář. Zmrazený inventář shellových funkcí je lexikální. U 30 identit nese zmrazený název tečkový prefix (např. `ok.bad` nebo `setup_env.set_pass.teardown_env.run_script`) a řada zmrazených rozsahů končí daleko za skutečným koncem funkce. Ve zdroji ale žádná funkce těchto souborů není definovaná uvnitř jiné funkce (strojově ověřeno); všechny stojí na nejvyšší úrovni skriptu kromě `spust` v modulu 9, která je definovaná uvnitř větve `if`. Prefix tedy zdroji neodpovídá. Identita se proto ověřuje podle souboru, jména funkce (poslední složka zmrazeného názvu, shodná se zmrazenou signaturou) a druhu `function`. Zmrazený název i rozsah jsou uvedené jen jako historie.

## Jednotky a vazba na výpočetní karty

Čas je v sekundách (s), hodinách (h) a dnech (stáří souborů nastavované přes `touch -d`), doby z minulého běhu v sekundách a v hláškách v minutách; velikosti v bajtech (B), prahy volného místa v megabajtech (MB); práva souborů jako oktalový režim (např. 600, 644, 500, 555, 444); návratové kódy jako celá čísla; verze jako řetězce x.y.z+build. Glykémie, inzulin ani jiné zdravotní hodnoty v těchto testech nejsou. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-NAS-VAULT-FRESHNESS-RETENTION](../../technika/server-nas-zalohy.md#calc-nas-vault-freshness-retention) — čerstvost cíle, kontrola gzip a retence trezoru (modul 3, helper `run_vault` a oddíly 5, 7 a 8).

Ostatní moduly a helpery výpočetní kartu nemají: kontrolují provozní kroky záloh, zámky, text skriptů a výstupy bran dokumentace, ne výpočet. Hledání volaného produkčního kódu (`backup-server.sh`, `gb-pull-guard.sh`, `pull-from-server.sh`, `vault-sync.sh`, `backup-to-nas.sh`, `check-kompatibilita-apk.py`, `check-co-bezi.py`, `build-apk.ps1`, `gb.ps1`) v registru výpočtů našlo ještě dvě karty skriptu `build-apk.ps1`, [CALC-APK-BUILD-RAM-GATE](../../technika/klientske-sestavovaci-skripty.md#pameti-brana) a [CALC-CLIENT-BUILD-SOURCE-FINGERPRINT](../../technika/klientske-sestavovaci-skripty.md#otisk-zdroju); vazbu nemají, protože se týkají brány volné paměti a otisku zdrojů, které moduly 4, 5 a 9 nejmenují, a postroj modulu 9 definuje jen atrapy `Say`, `Ok`, `Warn`, `Die` a funkci `Evidence-PosledniRadek`. Komentáře a texty výpisů testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test-backup-server.sh`

**Zdroj:** `scripts/server/tests/test-backup-server.sh`

Shellový sandbox test skriptu `scripts/server/backup-server.sh` (záloha složky Dockeru na serveru, šifrovaná gpg, a kopie na NAS). Podle hlavičky nesahá na skutečný NAS, Docker ani server: vše běží v dočasném adresáři z `mktemp -d` a příkazy `docker`, `findmnt`, `mountpoint` a `tar` nahrazují podstrčené skripty na začátku `PATH`; hlavička zdůvodňuje, proč produkční skript nemá testovací přepínač. Ostatní nástroje z hlavičky (bash, gpg, tar, gzip, rsync, sha256sum, flock, awk) se nepodstrkují; podstrčený `tar` volá `/usr/bin/tar` a jen oddíl 11 podstrčí i `gpg`. Spuštění podle hlavičky `bash scripts/server/tests/test-backup-server.sh`. Skript má `set -uo pipefail` bez `-e`; cestu k testovanému skriptu skládá z adresáře testu (`../backup-server.sh`). Výsledky sčítá do `PASSED` a `FAILED`; na konci vypíše oba počty, při `FAILED` větším než 0 vypíše jména selhání a skončí kódem 1, jinak kódem 0. Produkční skript se zde nečetl; jeho funkce popisuje přijatá reference [Funkce záloh serveru a NAS](../provoz/server-nas-zalohy.md). Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené lexikální rozsahy a názvy jsou uvedené jen jako historie.

### Vlastní pomocné definice

<a id="symbol-3cc0767f79bf68ad"></a>
#### `ok`

**ID:** `SYMBOL-3cc0767f79bf68ad` · **Umístění:** `26` · **Zmrazený rozsah (historie):** `25–27` · **Role:** pomocná definice

Přičte 1 ke globálnímu čítači `PASSED` a vypíše řádek se značkou ✅ a textem prvního argumentu. Podle výskytu jména ve zdroji má 73 míst volání: v oddílech 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14.

<a id="symbol-d3556f06312a64bb"></a>
#### `bad`

**ID:** `SYMBOL-d3556f06312a64bb` · **Umístění:** `27` · **Zmrazený rozsah (historie):** `27–38` · **Role:** pomocná definice

Přičte 1 k `FAILED`, připojí první argument do pole `FAILED_NAMES` a vypíše řádek se značkou ⛔; je-li druhý argument neprázdný, vypíše ho odsazeně na dalším řádku. Bez druhého argumentu končí návratovým kódem 1 (poslední příkaz je neúspěšný test `[ -n … ]`); skript nemá `set -e`, takže to běh nepřeruší. V 17 kontrolách tvaru `X && bad "…" || ok "…"` se proto po selhání provede i `ok`: vypíše se ⛔ i ✅ a zvýší se `FAILED` i `PASSED`; konečný kód 1 to nezmění. Podle výskytu jména ve zdroji má 73 míst volání: v oddílech 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14.

<a id="symbol-89333a9f97c28cf0"></a>
#### `head2`

**ID:** `SYMBOL-89333a9f97c28cf0` · **Umístění:** `28` · **Zmrazený rozsah (historie):** `28–135` · **Role:** pomocná definice

Vypíše prázdný řádek a nadpis oddílu ve tvaru „══ text ══“. Čítače nemění. Podle výskytu jména ve zdroji má 14 míst volání: v oddílech 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14.

<a id="symbol-8cbff436fdd52cf0"></a>
#### `make_stubs`

**ID:** `SYMBOL-8cbff436fdd52cf0` · **Umístění:** `31–90` · **Zmrazený rozsah (historie):** `31–38` · **Zmrazený název (historie):** `bad.head2.make_stubs` · **Role:** pomocná definice

Vstup: cílový adresář. Vytvoří ho a zapíše do něj čtyři podstrčené příkazy, kterým nastaví spustitelnost: `findmnt` vypíše typ souboru systému z `FAKE_FSTYPE` (výchozí `nfs`); `mountpoint` uspěje, když `FAKE_MOUNTED` je 1 (výchozí), jinak vrátí 1; `docker` pro `ps` a `images` vypíše pevný výpis, pro `volume ls` při `FAKE_DOCKER_DOWN=1` vrátí chybu 1, s `-q` vypíše `FAKE_VOLUMES` (výchozí jeden svazek `docker_postgres_data`), pro `run` zabalí `FAKE_VOLUME_DIR` tarem na standardní výstup a při `FAKE_VOL_TAR_EXIT` navíc vypíše varování „file changed as we read it“ a skončí daným kódem; jiné volby skončí 0. Podstrčený `tar` u argumentu `--create` s nastaveným `FAKE_TAR_EXIT` spustí `/usr/bin/tar`, vypíše dvě varování o změněných souborech a vrátí daný kód; jinak předá vše `/usr/bin/tar`. Podle výskytu jména ve zdroji má 1 místo volání: uvnitř helperu [`setup_env`](#symbol-ea05e09bcfe899b9).

<a id="symbol-ea05e09bcfe899b9"></a>
#### `setup_env`

**ID:** `SYMBOL-ea05e09bcfe899b9` · **Umístění:** `93–135` · **Zmrazený rozsah (historie):** `93–557` · **Role:** pomocná definice

Bez vstupů; připraví jedno dočasné prostředí. Založí `ROOT` přes `mktemp -d`, podstrčené příkazy přes [`make_stubs`](#symbol-8cbff436fdd52cf0) do `ROOT/bin` a ten předřadí do `PATH`. Exportuje proměnné `SERVER_BACKUP_*` do `ROOT`: neexistující konfigurační soubor, NAS, `DOCKER_ROOT`, zálohy Home Assistant, dočasný adresář, log, status, zámek, soubor hesla a `GNUPGHOME`; dále `MIN_TAR_BYTES=100` (B), `MIN_FREE_MB=1` (MB), `KEEP_DAYS=14` (dní) a `FAKE_VOLUME_DIR`, a zruší proměnné `FAKE_*`. Vytvoří adresáře a obsah: `.env` z 200 000 B náhodných bajtů s doplněným řádkem testovacího tajemství (hodnota se neopisuje), keš jellyfin 300 000 B, textovou knihovnu jellyfin, `glucobite/backups/glucobite_x.sql.gz` 400 000 B, soubor zálohy Home Assistant a data svazku 150 000 B; status a log založí prázdné. Proměnná `PASSWORD_OK` se nastaví, ale dál se nepoužívá. Proměnné `SERVER_BACKUP_MODE`, `SERVER_BACKUP_LOCAL_DIR` a `SERVER_BACKUP_VERIFY` neruší; ruší je oddíly samy. Podle výskytu jména ve zdroji má 23 míst volání: v oddílech 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14.

<a id="symbol-85f660b99ff43d66"></a>
#### `set_pass`

**ID:** `SYMBOL-85f660b99ff43d66` · **Umístění:** `137–140` · **Zmrazený rozsah (historie):** `136–557` · **Zmrazený název (historie):** `setup_env.set_pass` · **Role:** pomocná definice

Vstupy: heslo (výchozí testovací heslo, hodnota se neopisuje) a oktalová práva (výchozí 600). Zapíše heslo bez nového řádku do souboru `SERVER_BACKUP_PASSFILE` a nastaví mu práva. Podle výskytu jména ve zdroji má 22 míst volání: v oddílech 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14.

<a id="symbol-15e9da31efb4ff42"></a>
#### `teardown_env`

**ID:** `SYMBOL-15e9da31efb4ff42` · **Umístění:** `142` · **Zmrazený rozsah (historie):** `141–557` · **Zmrazený název (historie):** `setup_env.set_pass.teardown_env` · **Role:** pomocná definice

Je-li `ROOT` neprázdné, smaže celý dočasný adresář. Proměnnou `ROOT` ani `PATH` neobnovuje. Podle výskytu jména ve zdroji má 23 míst volání: v oddílech 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14.

<a id="symbol-dae031ecb6aba8f8"></a>
#### `run_script`

**ID:** `SYMBOL-dae031ecb6aba8f8` · **Umístění:** `144` · **Zmrazený rozsah (historie):** `143–146` · **Zmrazený název (historie):** `setup_env.set_pass.teardown_env.run_script` · **Role:** pomocná definice

Spustí testovaný skript přes `bash`, standardní výstup uloží do `ROOT/stdout.txt`, chybový do `ROOT/stderr.txt` a vrátí jeho návratový kód. V oddílech 5 a 14 se u jeho volání komentář nebo text výpisu rozchází s kódem (FIND-D3-2141 a FIND-D3-2140); platí kód, podrobnosti jsou u těchto oddílů v průběhu testu. Podle výskytu jména ve zdroji má 25 míst volání: v oddílech 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14.

<a id="symbol-2967886a1bd64528"></a>
#### `status_exists`

**ID:** `SYMBOL-2967886a1bd64528` · **Umístění:** `146` · **Zmrazený rozsah (historie):** `145–168` · **Zmrazený název (historie):** `setup_env.set_pass.teardown_env.status_exists` · **Role:** pomocná definice

Uspěje, když status soubor `SERVER_BACKUP_STATUS` existuje a není prázdný (`-s`); jinak vrátí 1. Podle výskytu jména ve zdroji má 8 míst volání: v oddílech 2, 3, 4, 5, 7, 11, 13.

### Průběh testu (oddíly bez vlastních ID)

- **Oddíl 1 (149–153), syntaxe:** `bash -n` nad testovaným skriptem; chybový výstup jde do pevné cesty `/tmp/syn.err` mimo dočasný adresář testu.
- **Oddíl 2 (154–218), úspěšný běh a rozšifrování:** Příprava [`setup_env`](#symbol-ea05e09bcfe899b9) a [`set_pass`](#symbol-85f660b99ff43d66), běh [`run_script`](#symbol-dae031ecb6aba8f8). Požaduje kód 0, neprázdný status ([`status_exists`](#symbol-2967886a1bd64528)) s `"encrypted":true` a v prvním denním adresáři NASu archiv `Docker/docker_root_*.tar.gz.gpg`. Archiv pak rozšifruje skutečným `gpg` s heslem ze souboru a rozbalí `tar`; v rozbaleném obsahu musí být testovací tajemství z `.env`, v syrových bajtech celého NASu naopak ne. Dočasný adresář zálohy nesmí obsahovat žádný soubor. V rozbaleném archivu chybí keš jellyfin a `glucobite/backups/glucobite_x.sql.gz`, knihovna jellyfin zůstává. Na NASu je šifrovaná záloha svazku `Docker/volumes/*.gpg` a status nese `"volumes_count":1` a `"tar_warnings":0`. Kontroly obsahu archivu proběhnou, jen když se archiv našel. Úklid [`teardown_env`](#symbol-15e9da31efb4ff42).
- **Oddíl 3 (219–236), tar s kódem 1 jako varování:** Se `FAKE_TAR_EXIT=1` podstrčený `tar` při `--create` vrátí 1 a vypíše dvě varování. Požaduje kód 0 ([`run_script`](#symbol-dae031ecb6aba8f8)), zapsaný status ([`status_exists`](#symbol-2967886a1bd64528)), archiv `docker_root_*.gpg` na NASu, ve statusu `"tar_warnings"` s číslem 1–9 a v logu slova „VAROVÁNÍ“ i „file changed as we read it“.
- **Oddíl 4 (237–259), tar s kódem 2 jako chyba, totéž u svazku:** Se `FAKE_TAR_EXIT=2` požaduje nenulový kód, prázdný status a v logu „SKUTEČNÁ CHYBA“. Pro svazek (`FAKE_VOL_TAR_EXIT`) požaduje při kódu 1 výsledek 0 a `"tar_warnings"` 1–9, při kódu 2 nenulový výsledek a nezapsaný status. Vše přes [`run_script`](#symbol-dae031ecb6aba8f8) a [`status_exists`](#symbol-2967886a1bd64528).
- **Oddíl 5 (260–295), bez hesla se nezálohuje:** Bez [`set_pass`](#symbol-85f660b99ff43d66) požaduje nenulový kód ([`run_script`](#symbol-dae031ecb6aba8f8)), nezapsaný status ([`status_exists`](#symbol-2967886a1bd64528)), žádný soubor `*.tar.gz` na NASu a v logu `escrow` nebo `50-ZALOHA-KLICU`. Dále nenulový kód pro krátké testovací heslo, pro heslo s právy 644, pro soubor hesla uvnitř zálohovaného stromu (`DOCKER_ROOT/secret`, v logu navíc „kruh“) a pro `SERVER_BACKUP_GNUPGHOME` pod `/proc`, který nelze založit. Kontrola nešifrované zálohy hledá jen jména `*.tar.gz`. Komentář u posledního případu (ř. 289–290) popisuje podstrčení prázdného souboru a nesedící heslo; kód jen přesměruje `GNUPGHOME` a požaduje nenulový kód. Platí kód (FIND-D3-2141). Text „zastavilo běh PŘED balením“ test neověřuje, kontroluje jen kód.
- **Oddíl 6 (296–314), spadlý mount:** Pro `FAKE_FSTYPE=autofs` požaduje nenulový kód a v logu „NFS spojení NEEXISTUJE“, pro `ext4` nenulový kód a pro `FAKE_MOUNTED=0` také nenulový kód ([`run_script`](#symbol-dae031ecb6aba8f8)).
- **Oddíl 7 (315–323), plný disk:** Se `SERVER_BACKUP_MIN_FREE_MB=99999999` (MB) požaduje nenulový kód ([`run_script`](#symbol-dae031ecb6aba8f8)) a nezapsaný status ([`status_exists`](#symbol-2967886a1bd64528)). Kdy přesně skript skončil, test neověřuje.
- **Oddíl 8 (324–346), retence jen po úspěchu a jen vlastní adresáře:** Na NASu založí dva adresáře z ledna 2026 se stářím 60 dní, jeden s markerem `.server-backup` a jeden bez něj (`KEEP_DAYS` 14 dní z [`setup_env`](#symbol-ea05e09bcfe899b9)). Po běhu se `FAKE_TAR_EXIT=2` (jeho kód se nekontroluje) musí vlastní adresář zůstat. Po druhém běhu ([`run_script`](#symbol-dae031ecb6aba8f8), jeho kód se nekontroluje) musí vlastní adresář zmizet, cizí zůstat a status nést `"retention_deleted":1`.
- **Oddíl 9 (347–360), dvojí spuštění:** Na pozadí drží `flock -x` zámek `SERVER_BACKUP_LOCK` po dobu 6 s; po 1 s spustí [`run_script`](#symbol-dae031ecb6aba8f8). Požaduje kód 0, v logu „jiná instance“ a žádný soubor `*.gpg` na NASu. Výsledek závisí na časování (1 s a 6 s).
- **Oddíl 10 (361–369), Docker neodpovídá:** S `FAKE_DOCKER_DOWN=1` (výpis svazků selže) požaduje nenulový kód ([`run_script`](#symbol-dae031ecb6aba8f8)).
- **Oddíl 11 (370–390), ověření zachytí poškozený archiv:** Do `BIN` podstrčí `gpg`, které při `--symmetric` zahodí vstup a vypíše „ROZBITE“, `--dump-options` předá skutečnému `gpg` a jinak volá skutečné `gpg`. Požaduje nenulový kód ([`run_script`](#symbol-dae031ecb6aba8f8)), žádný `*.gpg` na NASu a nezapsaný status ([`status_exists`](#symbol-2967886a1bd64528)).
- **Oddíl 12 (391–400), rychlé ověření:** Se `SERVER_BACKUP_VERIFY=quick` požaduje kód 0 ([`run_script`](#symbol-dae031ecb6aba8f8)) a ve statusu `"verified":"quick"`.
- **Oddíl 13 (401–477), režim local:** Se `SERVER_BACKUP_MODE=local`, lokálním cílovým adresářem v `ROOT` a `FAKE_FSTYPE=ext4` požaduje kód 0 ([`run_script`](#symbol-dae031ecb6aba8f8)), archiv `Docker/docker_root_*.tar.gz.gpg` v lokálním adresáři, prázdný adresář NASu, žádné testovací tajemství v čitelné podobě v lokálním adresáři, ve statusu `"mode":"local"` a `"encrypted":true` a lokální archiv, který jde rozšifrovat a vypsat `tar -tz`. Část 13b: lokální cíl, o kterém `findmnt` tvrdí `nfs`, musí skončit nenulovým kódem bez statusu ([`status_exists`](#symbol-2967886a1bd64528)). Část 13c: režim `nesmysl` musí skončit nenulovým kódem.
- **Oddíl 14 (478–544), tichý krok a doba z minulého běhu:** Po běhu [`run_script`](#symbol-dae031ecb6aba8f8) (kód se nekontroluje) požaduje v logu „TENHLE KROK NIC NEVYPISUJE“ aspoň na třech řádcích (`grep -c` počítá řádky), větu „minulý běh neznáme“, žádný údaj tvaru „minule N s/min“ a ve statusu klíče `tar_seconds`, `verify_seconds` a `push_seconds`. Pak předloží status minulého běhu s dobami 900 s, 210 s a 600 s, vyprázdní log, znovu spustí skript a hledá „minule ~15 min“ a „minule ~10 min“. Text úspěchu tvrdí, že to platí pro všechny tři kroky, kód ale údaj odvozený z doby ověření 210 s nehledá. Platí kód (FIND-D3-2140).

## Modul 2: `test-pull-chain.sh`

**Zdroj:** `scripts/server/tests/test-pull-chain.sh`

Shellový sandbox test pro otočený směr záloh z 3. 9. 2026: výdejní okénko `scripts/server/gb-pull-guard.sh` na serveru a stahovací úlohu `scripts/nas/pull-from-server.sh` na NASu. Hlavička v rámečku uvádí, že soubor testuje **zamítnutou** variantu pull, ne to, co se nasazuje; aktuální variantou je podle ní trezor (`scripts/nas/vault-sync.sh`, testy v modulu 3 této stránky) a zelený výsledek tohoto souboru podle ní neznamená, že je pull v pořádku. Hlavička uvádí 41 kontrol; zdroj má 41 míst volání [`ok`](#symbol-d549580971d58b87), každé s protějškem [`bad`](#symbol-5c376f1d84280446). Podle hlavičky nesahá na NAS, server ani síť: místo `ssh` podstrčí skript, který rovnou spustí guard s `SSH_ORIGINAL_COMMAND`, takže přenos jde skutečným `rsync` bez sítě; `curl` jen zapisuje adresy pingů. Potřebuje bash, rsync, gzip, flock, GNU find a awk. Kořen repozitáře skládá z adresáře testu (`../../..`). Má `set -uo pipefail` bez `-e`; konec stejný jako modul 1 (počty, při selhání jména a kód 1). Produkční skripty se zde nečetly; popisují je přijaté reference [Funkce záloh serveru a NAS](../provoz/server-nas-zalohy.md) (stahovací úloha) a [výdejní okénko `gb-pull-guard.sh`](../provoz/nasazeni-a-pull-guard.md). Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené lexikální rozsahy a názvy jsou uvedené jen jako historie.

### Vlastní pomocné definice

<a id="symbol-d549580971d58b87"></a>
#### `ok`

**ID:** `SYMBOL-d549580971d58b87` · **Umístění:** `48` · **Zmrazený rozsah (historie):** `48–49` · **Role:** pomocná definice

Přičte 1 k `PASSED` a vypíše řádek se značkou ✅ a prvním argumentem. Podle výskytu jména ve zdroji má 41 míst volání: v oddílech 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12.

<a id="symbol-5c376f1d84280446"></a>
#### `bad`

**ID:** `SYMBOL-5c376f1d84280446` · **Umístění:** `49` · **Zmrazený název (historie):** `ok.bad` · **Role:** pomocná definice

Přičte 1 k `FAILED`, připojí první argument do `FAILED_NAMES`, vypíše řádek ⛔ a neprázdný druhý argument odsazeně. Bez druhého argumentu vrací 1, běh pokračuje (bez `set -e`). V 10 kontrolách tvaru `X && bad "…" || ok "…"` se proto po selhání provede i `ok`: vypíše se ⛔ i ✅ a zvýší se `FAILED` i `PASSED`; konečný kód 1 to nezmění. Podle výskytu jména ve zdroji má 41 míst volání: v oddílech 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12.

<a id="symbol-418369d68c2a4bb4"></a>
#### `head2`

**ID:** `SYMBOL-418369d68c2a4bb4` · **Umístění:** `50` · **Zmrazený rozsah (historie):** `50–92` · **Role:** pomocná definice

Vypíše prázdný řádek a nadpis oddílu „══ text ══“. Podle výskytu jména ve zdroji má 12 míst volání: v oddílech 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12.

<a id="symbol-2d1b4bf4d2291ffd"></a>
#### `setup`

**ID:** `SYMBOL-2d1b4bf4d2291ffd` · **Umístění:** `55–136` · **Zmrazený rozsah (historie):** `55–92` · **Zmrazený název (historie):** `head2.setup` · **Role:** pomocná definice

Bez vstupů; připraví dočasný „server“ a „NAS“ v `ROOT` z `mktemp -d`. Na serveru adresáře `backups/daily` a `backups/server`, prázdnou potvrzenku `data/nas_pull_status.json`, prázdný log guardu a tři zálohy: SQL dump a uploads komprimované gzip s razítkem 20260903_030000 a 5 000 B náhodných bajtů jako `docker_root_20260903.tar.gz.gpg`. Na NASu cíl stahování, prázdný soubor klíče `id_ed25519` s právy 600, `known_hosts` s jedním syntetickým řádkem (neopisuje se), log stahování a soubor pingů. Zapíše podstrčené `ssh`: přeskočí volby `-o`, `-i`, `-p`, `-l`, `-F` s argumentem a ostatní volby, přeskočí první nevolbový argument (uživatel a hostitel), zbytek spojí do `SSH_ORIGINAL_COMMAND`, nastaví syntetické `SSH_CONNECTION` (adresy se neopisují) a proměnné `PULL_GUARD_*` (neexistující konfigurace, kořen záloh, log, potvrzenka z `FAKE_RECEIPT` nebo výchozí, `rrsync` z `FAKE_RRSYNC` nebo prázdné) a přes `exec` spustí guard. Podstrčený `curl` zapíše každý argument začínající `http` do souboru pingů a skončí 0. Exportuje `GB_PULL_*`: neexistující konfiguraci, hostitele `server`, syntetické uživatelské jméno (neopisuje se), vzdálenou cestu `./`, cíl, klíč, `known_hosts`, log, zámek, podstrčené `ssh` a `curl`, skutečný `rsync`, testovací adresu pingu (neopisuje se) a `MIN_FREE_MB=1` (MB); zruší `FAKE_RECEIPT` a `FAKE_RRSYNC`. Podle výskytu jména ve zdroji má 16 míst volání: v oddílech 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12.

<a id="symbol-6e96eb625bea899a"></a>
#### `teardown`

**ID:** `SYMBOL-6e96eb625bea899a` · **Umístění:** `138` · **Zmrazený rozsah (historie):** `137–397` · **Role:** pomocná definice

Je-li `ROOT` neprázdné, smaže dočasný adresář. Podle výskytu jména ve zdroji má 15 míst volání: v oddílech 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12.

<a id="symbol-519c7669951aa6fc"></a>
#### `run_pull`

**ID:** `SYMBOL-519c7669951aa6fc` · **Umístění:** `140` · **Zmrazený rozsah (historie):** `139–151` · **Zmrazený název (historie):** `teardown.run_pull` · **Role:** pomocná definice

Spustí stahovací úlohu přes `bash`, standardní i chybový výstup uloží do `ROOT/pull.out` a vrátí její kód. Podle výskytu jména ve zdroji má 16 míst volání: v oddílech 3, 4, 5, 6, 7, 8, 9, 10, 11, 12.

<a id="symbol-9ef7a274b7d24911"></a>
#### `guard_cmd`

**ID:** `SYMBOL-9ef7a274b7d24911` · **Umístění:** `143–151` · **Zmrazený rozsah (historie):** `143–247` · **Zmrazený název (historie):** `teardown.guard_cmd` · **Role:** pomocná definice

Vstup: řetězec příkazu. Spustí guard napřímo se `SSH_ORIGINAL_COMMAND` rovným vstupu, se syntetickým `SSH_CONNECTION` a proměnnými `PULL_GUARD_CONF` (neexistující), `ROOT`, `LOG` a `RECEIPT` podle proměnných nastavených v `setup`; vstup z `/dev/null`, výstupy do `ROOT/g.out` a `ROOT/g.err`. Vrací kód guardu. `PULL_GUARD_RRSYNC` nenastavuje (převezme prostředí). Podle výskytu jména ve zdroji má 4 místa volání: v oddílu 2.

### Průběh testu (oddíly bez vlastních ID)

- **Oddíl 1 (154–171), syntaxe a statické pojistky:** `bash -n` nad guardem i stahovací úlohou (chybové výstupy do pevných cest `/tmp/g.err` a `/tmp/p.err`). Ve stahovací úloze nesmí být mimo řádky komentářů řetězec `--delete`, v guardu mimo komentáře podřetězec `eval`.
- **Oddíl 2 (172–188), co guard musí odmítnout:** Po [`setup`](#symbol-2d1b4bf4d2291ffd) volá [`guard_cmd`](#symbol-9ef7a274b7d24911) s prázdným příkazem, `bash -i`, `cat /etc/shadow` a `rsync --server` bez `--sender` (zápis na server); každý musí skončit nenulově. Log guardu musí obsahovat „ODMÍTNUTO“ a potvrzenka musí zůstat prázdná. Úklid [`teardown`](#symbol-6e96eb625bea899a).
- **Oddíl 3 (189–213), úspěšné stažení:** Požaduje kód 0 ([`run_pull`](#symbol-519c7669951aa6fc)), na NASu `daily/glucobite_20260903_030000.sql.gz`, `daily/uploads_20260903_030000.tar.gz` a `server/docker_root_20260903.tar.gz.gpg`, v logu „gzip -t prošlo“, ping úspěchu (řádek končící `/uuid`) a žádný ping `/fail`. Potvrzenka musí obsahovat `"rsync_exit":0` a `"mode":"pull"` a pole `"peer"` se syntetickou adresou klienta.
- **Oddíl 4 (214–222), idempotence:** Dva běhy [`run_pull`](#symbol-519c7669951aa6fc) po sobě; druhý musí skončit 0 a DB záloha zůstat na NASu.
- **Oddíl 5 (223–254), smazání na serveru nesmaže kopii:** Po prvním běhu smaže na serveru zálohy `daily/*.gz` a `server/*.gpg` a spustí další běh: kopie DB i zálohy serveru musí na NASu zůstat a v pingách nesmí být `/fail` (podle komentáře je běh s čerstvou, byť nepřibylou kopií úspěch). Pak nastaví DB kopii na NASu stáří 5 dní a po dalším běhu požaduje ping `/fail`. Soubor pingů se mezi běhy nemaže, takže první kontrola pokrývá oba běhy. Kódy jednotlivých běhů se nekontrolují.
- **Oddíl 6 (255–269), server přestal zálohovat:** DB záloha na serveru dostane stáří 5 dní; běh [`run_pull`](#symbol-519c7669951aa6fc) musí skončit nenulově a odejít ping `/fail`.
- **Oddíl 7 (270–281), poškozený archiv:** DB záloha na serveru se přepíše textem, který není gzip; běh musí skončit nenulově ([`run_pull`](#symbol-519c7669951aa6fc)).
- **Oddíl 8 (282–311), retence:** S `GB_PULL_KEEP_DAYS=30` (dní) a dvěma soubory na NASu se stářím 400 dní (vlastní starý dump a cizí textový soubor) musí po běhu [`run_pull`](#symbol-519c7669951aa6fc) vlastní dump zmizet a cizí soubor zůstat. Část 8b: když běh selže (zdroj starý 5 dní), starý vlastní dump musí zůstat. Kódy běhů se nekontrolují.
- **Oddíl 9 (312–323), nezapisovatelná potvrzenka:** S `FAKE_RECEIPT` do neexistujícího adresáře musí běh [`run_pull`](#symbol-519c7669951aa6fc) skončit 0 a DB záloha být na NASu.
- **Oddíl 10 (324–345), vestavěná varianta guardu:** S `FAKE_RRSYNC=none` musí běh skončit 0 ([`run_pull`](#symbol-519c7669951aa6fc)) a potvrzenka nést `"guard":"builtin"`. Část 10b volá guard napřímo (bez helperu `guard_cmd`) s `PULL_GUARD_RRSYNC=none` a `rsync --server --sender` na `/etc/`; musí skončit nenulově.
- **Oddíl 11 (346–367), dvojí spuštění:** Nejdřív na pozadí podshell drží zámek (`flock -n` na deskriptoru 8, jinak kód 9) a spustí stahovací úlohu; po 0,2 s se na něj čeká a jeho výsledek (`rc2`, `pull2.out`) se nečte. Pak znovu [`setup`](#symbol-2d1b4bf4d2291ffd) bez předchozího [`teardown`](#symbol-6e96eb625bea899a) (první dočasný adresář zůstane), hlavní shell vezme zámek na deskriptoru 7 a [`run_pull`](#symbol-519c7669951aa6fc) musí skončit 0, nic nestáhnout a nezapsat žádný ping. Ověřuje se jen tato druhá, deterministická část.
- **Oddíl 12 (368–384), chybějící klíč a known_hosts:** Smazaný klíč, klíč s právy 644 a prázdný `known_hosts` musí každý skončit nenulovým kódem ([`run_pull`](#symbol-519c7669951aa6fc)).

## Modul 3: `test-vault-sync.sh`

**Zdroj:** `scripts/server/tests/test-vault-sync.sh`

Shellový sandbox test trezoru na NASu z 4. 9. 2026: skriptu `scripts/nas/vault-sync.sh`, který podle hlavičky dělá druhou kopii uvnitř NASu jen přidáváním. Podle hlavičky nesahá na NAS, server ani síť; `curl` je podstrčený a jen zapisuje adresy pingů, `rsync` je skutečný. Hlavička označuje za nejdůležitější oddíl 3 (přepis na místě nesmí projít) s negativní kontrolou. Modul 2 této stránky uvádí 50 kontrol tohoto souboru; zdroj má 50 míst volání [`ok`](#symbol-94df6090e418c1d2), každé s protějškem [`bad`](#symbol-248b184c82af4097). Potřebuje bash, rsync, gzip, GNU find, awk a volitelně flock. Kořen repozitáře skládá z adresáře testu; chybí-li testovaný skript, vypíše hlášku a skončí kódem 1. Má `set -uo pipefail` bez `-e`; konec stejný jako modul 1. Produkční skript se zde nečetl; popisuje ho přijatá reference [Funkce záloh serveru a NAS](../provoz/server-nas-zalohy.md) a výpočetní karta [CALC-NAS-VAULT-FRESHNESS-RETENTION](../../technika/server-nas-zalohy.md#calc-nas-vault-freshness-retention). Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené lexikální rozsahy a názvy jsou uvedené jen jako historie.

### Vlastní pomocné definice

<a id="symbol-94df6090e418c1d2"></a>
#### `ok`

**ID:** `SYMBOL-94df6090e418c1d2` · **Umístění:** `31` · **Zmrazený rozsah (historie):** `31–32` · **Role:** pomocná definice

Přičte 1 k `PASSED` a vypíše řádek se značkou ✅ a prvním argumentem. Podle výskytu jména ve zdroji má 50 míst volání: v oddílech 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11.

<a id="symbol-248b184c82af4097"></a>
#### `bad`

**ID:** `SYMBOL-248b184c82af4097` · **Umístění:** `32` · **Zmrazený název (historie):** `ok.bad` · **Role:** pomocná definice

Přičte 1 k `FAILED`, připojí první argument do `FAILED_NAMES`, vypíše řádek ⛔ a neprázdný druhý argument odsazeně. Bez druhého argumentu vrací 1, běh pokračuje. V 10 kontrolách tvaru `X && bad "…" || ok "…"` se proto po selhání provede i `ok`: vypíše se ⛔ i ✅ a zvýší se `FAILED` i `PASSED`; konečný kód 1 to nezmění. Podle výskytu jména ve zdroji má 50 míst volání: v oddílech 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11.

<a id="symbol-a55fed6d5f7263d8"></a>
#### `head2`

**ID:** `SYMBOL-a55fed6d5f7263d8` · **Umístění:** `33` · **Zmrazený rozsah (historie):** `33–371` · **Role:** pomocná definice

Vypíše prázdný řádek a nadpis oddílu „══ text ══“. Podle výskytu jména ve zdroji má 11 míst volání: v oddílech 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11.

<a id="symbol-b9ed591a62c19547"></a>
#### `setup`

**ID:** `SYMBOL-b9ed591a62c19547` · **Umístění:** `40–76` · **Zmrazený rozsah (historie):** `40–78` · **Zmrazený název (historie):** `head2.setup` · **Role:** pomocná definice

Bez vstupů. V `ROOT` z `mktemp -d` vytvoří zdroj `nas/Zalohy-server/glucobite` se třemi soubory komprimovanými gzip (DB dump, uploads, model registry, v názvu razítko 20260904_030001) a určí cíl `nas/Trezor/glucobite` (nezakládá ho). Založí prázdný log a soubor pingů a podstrčený `curl`, který zapíše argumenty začínající `http` do souboru pingů. Exportuje `GB_VAULT_*`: neexistující konfiguraci, zdroj, cíl, log, zámek, skutečný `rsync`, podstrčený `curl`, testovací adresu pingu (neopisuje se), `MIN_FREE_MB=1` (MB), `MAX_AGE_HOURS=20` (h) a `KEEP_DAYS=370` (dní). Proměnnou `GB_VAULT_MARKER` neruší; ruší ji oddíl 8 sám. Podle výskytu jména ve zdroji má 15 míst volání: v oddílech 2, 3, 4, 5, 6, 7, 8, 9, 10, 11.

<a id="symbol-21bbddff7908f768"></a>
#### `teardown`

**ID:** `SYMBOL-21bbddff7908f768` · **Umístění:** `78` · **Zmrazený rozsah (historie):** `77–371` · **Zmrazený název (historie):** `head2.teardown` · **Role:** pomocná definice

Je-li `ROOT` neprázdné, smaže dočasný adresář. Podle výskytu jména ve zdroji má 15 míst volání: v oddílech 2, 3, 4, 5, 6, 7, 8, 9, 10, 11.

<a id="symbol-42800fa90c815c7b"></a>
#### `run_vault`

**ID:** `SYMBOL-42800fa90c815c7b` · **Umístění:** `80` · **Zmrazený rozsah (historie):** `79–203` · **Zmrazený název (historie):** `head2.teardown.run_vault` · **Role:** pomocná definice

Spustí trezorový skript přes `bash`, standardní i chybový výstup uloží do `ROOT/vault.out` a vrátí jeho kód. Čerstvost a retenci, které oddíly 5, 7 a 8 přes tento helper zkoušejí, popisuje karta [CALC-NAS-VAULT-FRESHNESS-RETENTION](../../technika/server-nas-zalohy.md#calc-nas-vault-freshness-retention). Podle výskytu jména ve zdroji má 24 míst volání: v oddílech 2, 3, 4, 5, 6, 7, 8, 9, 10, 11.

### Průběh testu (oddíly bez vlastních ID)

- **Oddíl 1 (83–114), statické pojistky:** Řádek začínající `"$RSYNC"` spolu se dvěma následujícími musí obsahovat `--ignore-existing`. Na řádcích, kde výskytu nepředchází `#`, nesmí být `--delete`, `--link-dest`, `--inplace` ani samostatné slovo `eval`. Musí existovat řádek začínající `set -uo pipefail`; text „BEZ -e“ test ověřuje jen tímto řádkem, jiné `set -e` v souboru nehledá.
- **Oddíl 2 (115–137), první běh a idempotence:** Po [`setup`](#symbol-b9ed591a62c19547) požaduje kód 0 ([`run_vault`](#symbol-42800fa90c815c7b)), v trezoru DB dump a uploads, marker `.glucobite-vault`, v logu „gzip -t prošlo“ a „nejnovější DB záloha“, ping úspěchu končící `/uuid` a žádný `/fail`. Pořadí pingu a ověření test nekontroluje. Druhý běh musí skončit 0 a otisk MD5 DB dumpu v trezoru se nesmí změnit.
- **Oddíl 3 (138–180), přepis na místě nesmí projít:** Po prvním běhu přepíše všechny soubory zdroje pod stejnými jmény krátkým textem „ZASIFROVANO-RANSOMWAREM-“ s 64 znaky X a obnoví jim čas; další běh ([`run_vault`](#symbol-42800fa90c815c7b), kód se nekontroluje). MD5 i rozbalený text DB dumpu v trezoru musí zůstat původní a soubor v trezoru nesmí obsahovat „ZASIFROVANO“. Negativní kontrola: kopie DB dumpu v pomocném adresáři po `rsync -rt` bez `--ignore-existing` ze zdroje musí řetězec „ZASIFROVANO“ obsahovat.
- **Oddíl 4 (181–196), smazání ve zdroji:** Po prvním běhu smaže celý zdroj; další běh musí skončit 0 a DB dump i uploads musí v trezoru zůstat.
- **Oddíl 5 (197–220), branka čerstvosti:** Všem souborům v trezoru nastaví stáří 40 h; běh [`run_vault`](#symbol-42800fa90c815c7b) musí skončit nenulově, odejít ping `/fail` a ping úspěchu ne. Ve druhém prostředí stáří 26 h musí také skončit nenulově (práh `MAX_AGE_HOURS` 20 h z [`setup`](#symbol-b9ed591a62c19547)). Vazba: [CALC-NAS-VAULT-FRESHNESS-RETENTION](../../technika/server-nas-zalohy.md#calc-nas-vault-freshness-retention).
- **Oddíl 6 (221–231), poškozený archiv na cíli:** Do zdroje přidá nový soubor `uploads_20260904_999999.tar.gz` z 300 B náhodných bajtů; běh musí skončit nenulově a log obsahovat „POŠKOZENO“.
- **Oddíl 7 (232–268), retence:** S `GB_VAULT_KEEP_DAYS=30` (dní) po prvním běhu přidá do trezoru starý obsah: denní adresář serveru s `HA/backup_abc.tar`, `Inventory/docker_ps.txt` a `Docker/docker_root.tar.gz.gpg`, prázdný adresář a starý DB dump, vše se stářím 400 dní. Běh musí skončit 0; smazány musí být všechny tři staré soubory, starý dump, prázdný adresář i vyprázdněný denní adresář, zůstat musí kořen trezoru, marker a čerstvá záloha. Vazba: [CALC-NAS-VAULT-FRESHNESS-RETENTION](../../technika/server-nas-zalohy.md#calc-nas-vault-freshness-retention).
- **Oddíl 8 (269–304), retence až po úspěchu a jen s markerem:** Starý dump (400 dní) musí zůstat, když běh selže kvůli trezoru starému 40 h. Ve druhém prostředí se marker smaže, `GB_VAULT_MARKER` míří na jméno, pod kterým leží adresář (marker tak nejde založit), a starý dump musí po běhu také zůstat. Kódy běhů se nekontrolují. Vazba: [CALC-NAS-VAULT-FRESHNESS-RETENTION](../../technika/server-nas-zalohy.md#calc-nas-vault-freshness-retention).
- **Oddíl 9 (305–324), brány proti překlepu v cestě:** Neexistující zdroj, trezor uvnitř zdroje, trezor rovný zdroji a `GB_VAULT_MIN_FREE_MB=99999999` (MB) musí každý skončit nenulovým kódem ([`run_vault`](#symbol-42800fa90c815c7b)).
- **Oddíl 10 (325–343), dvojí spuštění:** Jen když je k dispozici `flock`: zámek otevřený pro čtení na deskriptoru 7 a `flock -n`; běh musí skončit 0, nic nepřenést a nezapsat ping. Bez `flock` vypíše ⚠️ a oddíl přeskočí bez [`bad`](#symbol-248b184c82af4097).
- **Oddíl 11 (344–358), úklid nedopsaných přenosů:** Po prvním běhu založí v trezoru dočasný soubor ve tvaru rsync `.<jméno>.XXXXXX` se stářím 3 dny; po dalším běhu musí zmizet a hotový DB dump zůstat.

## Modul 4: `test-brana-kompatibilita-apk_2026_09_24.sh`

**Zdroj:** `scripts/tests/test-brana-kompatibilita-apk_2026_09_24.sh`

Test brány G4c v `mobile/build-apk.ps1` z 24. 9. 2026: podle hlavičky má build APK zastavit, když matice `APP_COMPATIBILITY` v `admin-dashboard/app/versions.py` neříká, co na předchozí verzi přestane fungovat (hlavička cituje majitele a zdůvodňuje to tím, že dohled jinak poplach o staré APK nevyhlásí). Část A spouští parser `scripts/check-kompatibilita-apk.py` (Python z proměnné `PYTHON`, výchozí `python3`) proti umělým souborům `versions.py` v dočasném adresáři; část B čte jen text `mobile/build-apk.ps1`, protože podle hlavičky v sandboxu není `pwsh`. Číslování v hlavičce (1–10, 7b) se liší od číslování oddílů v kódu (1–9, 4b). Bez Pythonu vypíše, že jde o NEVÍME, a skončí kódem 1; chybí-li parser nebo build skript, také kód 1. Dočasný adresář maže `trap` při ukončení. Na konci vypíše souhrn ✓ a ✗ a při `BAD` větším než 0 skončí kódem 1. Parser a build skript se zde nečetly; popisují je přijaté reference [Brána kompatibility APK](../provoz/brana-kompatibility-apk.md) a [Sestavovací skript Android APK](../provoz/build-apk-skript.md). Obsah souboru se od zmrazeného pinu nezměnil; zmrazené lexikální rozsahy a názvy se přesto od skutečných definic liší a jsou uvedené jen jako historie, rozsahy jsou čerstvé z revize `55b361347`.

### Vlastní pomocné definice

<a id="symbol-02081bf6328054fb"></a>
#### `ok`

**ID:** `SYMBOL-02081bf6328054fb` · **Umístění:** `43` · **Zmrazený rozsah (historie):** `42–44` · **Role:** pomocná definice

Vypíše zelenou značku ✓ s prvním argumentem (barvy přes escape sekvence ANSI) a přičte 1 ke globálnímu čítači `OK`. Podle výskytu jména ve zdroji má 34 míst volání: v oddílech 1, 2, 3, 4, 4b, 5, 6, 7, 8, 9 a uvnitř helperu [`over`](#symbol-2a88485cd1245339).

<a id="symbol-5798f39643bd588f"></a>
#### `bad`

**ID:** `SYMBOL-5798f39643bd588f` · **Umístění:** `44` · **Zmrazený rozsah (historie):** `44–45` · **Role:** pomocná definice

Vypíše červený řádek ✗ s prvním argumentem a přičte 1 ke globálnímu čítači `BAD`. Druhý argument nemá. Podle výskytu jména ve zdroji má 34 míst volání: v oddílech 1, 2, 3, 4, 4b, 5, 6, 7, 8, 9 a uvnitř helperu [`over`](#symbol-2a88485cd1245339).

<a id="symbol-fb073a4e124d647c"></a>
#### `head2`

**ID:** `SYMBOL-fb073a4e124d647c` · **Umístění:** `45` · **Zmrazený rozsah (historie):** `45–51` · **Role:** pomocná definice

Vypíše prázdný řádek a tučný nadpis oddílu (escape sekvence ANSI). Čítače nemění. Podle výskytu jména ve zdroji má 10 míst volání: v oddílech 1, 2, 3, 4, 4b, 5, 6, 7, 8, 9.

<a id="symbol-81401cc308d16c11"></a>
#### `napis_versions`

**ID:** `SYMBOL-81401cc308d16c11` · **Umístění:** `60–77` · **Zmrazený rozsah (historie):** `60–76` · **Role:** pomocná definice

Vstupy: cílový soubor, tělo slovníku pro verzi 1.12.1 a příznak, zda vložit řádek 1.14.0 (výchozí 1). Zapíše umělý `versions.py` ve tvaru, který podle komentáře odpovídá skutečnému: docstring, `from __future__ import annotations`, konstanty `VERDICT_OK`, `VERDICT_OLDER_OK`, `VERDICT_UNKNOWN`, `VERDICT_KNOWN_ISSUE` a `APP_COMPATIBILITY` s typovou anotací; při příznaku 1 řádek 1.14.0 s `VERDICT_OK` a poznámkou ze dvou spojených řetězců, dále řádek 1.12.1 s daným tělem a řádek 1.12.0 s `VERDICT_OLDER_OK` a poznámkou. Podle výskytu jména ve zdroji má 16 míst volání: v oddílech 1, 2, 3, 4, 4b.

<a id="symbol-2a88485cd1245339"></a>
#### `over`

**ID:** `SYMBOL-2a88485cd1245339` · **Umístění:** `82–92` · **Zmrazený rozsah (historie):** `82–201` · **Role:** pomocná definice

Vstupy: očekávaný návratový kód, popis a soubor `versions.py`. Spustí parser s `--repo` kořenem repozitáře, `--verze 1.14.0+22` a `--versions` daným souborem; spojený výstup uloží do globální proměnné `V` (podle komentáře ne přes podshell volání, aby se neztratily čítače). Při shodě kódu zavolá [`ok`](#symbol-02081bf6328054fb) s popisem a kódem, jinak [`bad`](#symbol-5798f39643bd588f) a vypíše výstup parseru odsazeně. Podle výskytu jména ve zdroji má 20 míst volání: v oddílech 1, 2, 3, 4, 4b, 5.

### Průběh testu (oddíly bez vlastních ID)

- **Oddíl 1 (94–103), vyplněná matice projde:** Přes [`napis_versions`](#symbol-81401cc308d16c11) a [`over`](#symbol-2a88485cd1245339): `VERDICT_OLDER_OK` s konkrétní poznámkou musí dát kód 0 a výstup obsahovat `@@PREDCHOZI@@1.12.1`; `VERDICT_OK` s `prestava_fungovat` „nic nepřestává fungovat — …“ i jen „nic“ musí dát 0.
- **Oddíl 2 (104–108), chybí řádek stavěné verze:** Bez řádku 1.14.0 musí parser dát kód 1 ([`over`](#symbol-2a88485cd1245339)) a výstup obsahovat `@@CHYBI@@verze=1.14.0`.
- **Oddíl 3 (109–122), zástupný text:** Kód 1 požaduje pro poznámku „TODO“ (výstup `@@CHYBI@@verze=1.12.1 klic=note`), pro `prestava_fungovat` „doplnit“ (výstup `…klic=prestava_fungovat`), pro poznámku „…“, pro prázdné `prestava_fungovat` a pro „TBD - dopsat po testu“.
- **Oddíl 4 (123–133), VERDICT_OK bez výslovného „nic“:** Bez klíče `prestava_fungovat` kód 1 a výstup, kde za `klic=prestava_fungovat` následuje „klíč chybí“, dále „nikdy nevyhlásí“ a `admin-dashboard/app/versions.py`. Kód 1 také pro `VERDICT_OK`, jehož `prestava_fungovat` popisuje nefunkčnost, a pro `VERDICT_OLDER_OK` s `prestava_fungovat` „nic“.
- **Oddíl 4b (134–148), VERDICT_KNOWN_ISSUE u předchozí verze:** `VERDICT_KNOWN_ISSUE` s konkrétní poznámkou musí dát 0 a výstup jmenovat `KNOWN_ISSUE`; s poznámkou „TODO“ kód 1 a `@@CHYBI@@verze=1.12.1 klic=note`; s `prestava_fungovat` „nic“ kód 1; `VERDICT_UNKNOWN` kód 1.
- **Oddíl 5 (149–159), matice nejde přečíst:** Kód 2 požaduje pro neexistující soubor, neplatný Python, soubor bez `APP_COMPATIBILITY` a matici s hodnotou z `os.environ` (nedá se vyhodnotit staticky), vše přes [`over`](#symbol-2a88485cd1245339); přímým voláním parseru s `--verze nesmysl` také kód 2.
- **Oddíl 6 (160–164), skutečný versions.py:** Parser nad skutečným `admin-dashboard/app/versions.py` bez `--verze` nesmí vrátit 2 (projde 0 i 1) a výstup musí obsahovat `@@STAVENA@@`. Výsledek závisí na aktuálním stavu repozitáře.
- **Oddíl 7 (165–181), zapojení v build-apk.ps1:** V textu skriptu musí být řádek začínající `# G4c - MATICE KOMPATIBILITY`, řetězce `check-kompatibilita-apk.py`, `--verze $FullVer`, `if ($kompatKod -eq 1) {` a `elseif ($kompatKod -ne 0) {`. Výřez od `# G4c - MATICE` po `# G5 - nezaznamenane` musí mít aspoň 3 řádky s `Die "` a obsahovat `prestava_fungovat`, `kompatPredchozi`, cestu k matici se slovy `slovnik APP_COMPATIBILITY`, větu `poplach o stare APK se NIKDY neozve`, `VERDICT_OLDER_OK` a `nic neprestava fungovat`; `$Force` v něm být nesmí. Které větve `Die` patří k parseru, exit 1 a exit 2, test neurčuje, počítá jen řádky.
- **Oddíl 8 (182–190), vědomé obejití -BezKompatibility:** V textu skriptu musí být `[switch]$BezKompatibility,` na začátku řádku (s mezerami), `.PARAMETER BezKompatibility` a podmíněný zápis `KOMPATIBILITA PRESKOCENA (-BezKompatibility)` do `$pozn` při `$script:PresG4c` (hledá se jako podřetězec); ve výřezu G4c `if ($BezKompatibility) {`, `$script:PresG4c = $true`, žluté varování `-BezKompatibility: brana G4c` a věta `KOMPATIBILITA PRESKOCENA - je to videt`.
- **Oddíl 9 (191–198), ASCII a platný Python:** `mobile/build-apk.ps1` nesmí obsahovat bajt mimo ASCII (`grep -P`) a parser musí jít přečíst `ast.parse`.

## Modul 5: `test-co-bezi-evidence_2026_09_24.sh`

**Zdroj:** `scripts/tests/test-co-bezi-evidence_2026_09_24.sh`

Test druhé vrstvy brány `scripts/check-co-bezi.py` z 24. 9. 2026: podle hlavičky má brána chytit, když sloupec „Nasazeno“, „Čím ověřeno“ nebo řádek Testy v tabulce „CO JE V REPU“ v `docs/BACKLOG.md` lže proti evidenci, kterou píšou skripty (`docs/changelog/EVIDENCE-*.md`). Hlavička uvádí dva příklady rozchodu tabulky se skutečností (řádek Testy a řádek APK) a zdůvodnění, proč test bere kopii skutečné tabulky a v ní rozbije vždy jen jeden údaj. Očekávané hodnoty čte z evidence a changelogů (poslední a předposlední řádek tabulek evidence, počet zelených testů G5 z `CHANGELOG-BACKEND.md` u nasazené verze, počet `flutter test` z `CHANGELOG-APK.md` u postavené verze), ne z pevných čísel. Python z `PYTHON` (výchozí `python3`); bez něj, bez brány nebo bez `docs/BACKLOG.md` skončí kódem 1. Dočasný adresář maže `trap`. Na konci souhrn a při `BAD` větším než 0 kód 1. Brána ani dokumenty se zde nečetly; bránu popisuje přijatá reference [Tabulková brána CO BĚŽÍ](../provoz/brana-co-bezi.md). Obsah souboru se od zmrazeného pinu nezměnil; zmrazené lexikální rozsahy a názvy se přesto od skutečných definic liší a jsou uvedené jen jako historie, rozsahy jsou čerstvé z revize `55b361347`.

### Vlastní pomocné definice

<a id="symbol-e762abdb025d02d0"></a>
#### `ok`

**ID:** `SYMBOL-e762abdb025d02d0` · **Umístění:** `53` · **Zmrazený rozsah (historie):** `52–54` · **Role:** pomocná definice

Vypíše zelenou značku ✓ s prvním argumentem (barvy přes escape sekvence ANSI) a přičte 1 ke globálnímu čítači `OK`. Podle výskytu jména ve zdroji má 15 míst volání: v oddílech 0, A, B, F a uvnitř helperu [`cekam`](#symbol-8965664a3979111f).

<a id="symbol-8088cbc0fde738cc"></a>
#### `bad`

**ID:** `SYMBOL-8088cbc0fde738cc` · **Umístění:** `54` · **Zmrazený rozsah (historie):** `54–55` · **Role:** pomocná definice

Vypíše červený řádek ✗ s prvním argumentem a přičte 1 ke globálnímu čítači `BAD`. Druhý argument nemá. Podle výskytu jména ve zdroji má 29 míst volání: v oddílech 0, A, B, D, F a uvnitř helperu [`cekam`](#symbol-8965664a3979111f).

<a id="symbol-3fc31f21ac5b60b3"></a>
#### `head2`

**ID:** `SYMBOL-3fc31f21ac5b60b3` · **Umístění:** `55` · **Zmrazený rozsah (historie):** `55–61` · **Role:** pomocná definice

Vypíše prázdný řádek a tučný nadpis oddílu (escape sekvence ANSI). Čítače nemění. Podle výskytu jména ve zdroji má 7 míst volání: v oddílech 0, A, B, C, D, E, F.

<a id="symbol-597206c99095ab99"></a>
#### `posledni_radek`

**ID:** `SYMBOL-597206c99095ab99` · **Umístění:** `68` · **Zmrazený rozsah (historie):** `68–168` · **Role:** pomocná definice

Vstup: soubor evidence. Vypíše poslední řádek začínající `| 20NN-` (tabulkový řádek s rokem). Podle výskytu jména ve zdroji má 4 místa volání: v přípravě před prvním oddílem.

<a id="symbol-06c32487fd9b0838"></a>
#### `predposledni_radek`

**ID:** `SYMBOL-06c32487fd9b0838` · **Umístění:** `69` · **Zmrazený rozsah (historie):** `69–168` · **Zmrazený název (historie):** `posledni_radek.predposledni_radek` · **Role:** pomocná definice

Vstup: soubor evidence. Vypíše předposlední řádek začínající `| 20NN-` (`tail -2 | head -1`); při jediném takovém řádku vypíše ten. Podle výskytu jména ve zdroji má 5 míst volání: v přípravě před prvním oddílem.

<a id="symbol-f3ae1f0e33def8ba"></a>
#### `bunka`

**ID:** `SYMBOL-f3ae1f0e33def8ba` · **Umístění:** `70` · **Zmrazený rozsah (historie):** `70–168` · **Zmrazený název (historie):** `posledni_radek.predposledni_radek.bunka` · **Role:** pomocná definice

Vstupy: řádek tabulky a číslo pole. Rozdělí řádek podle `|` v `awk` (pole 1 je prázdné před první svislicí), z pole odstraní hvězdičky, zpětné apostrofy a mezery a vypíše ho. Podle výskytu jména ve zdroji má 9 míst volání: v přípravě před prvním oddílem.

<a id="symbol-e39f22651776f7ca"></a>
#### `upravit`

**ID:** `SYMBOL-e39f22651776f7ca` · **Umístění:** `97–128` · **Zmrazený rozsah (historie):** `97–105` · **Zmrazený název (historie):** `posledni_radek.predposledni_radek.bunka.upravit` · **Role:** pomocná definice

Vstupy: cílový soubor, začátek názvu řádku, index buňky 0–3, režim a jeho argumenty. Zkopíruje skutečný `docs/BACKLOG.md` do cíle a spustí vložený Python: najde první nadpis `##` s „CO BĚŽÍ“ nebo „CO JE V REPU“ a datem RRRR-MM-DD. Režim `nadpis` v něm nahradí datum argumentem. Ostatní režimy projdou řádky za nadpisem až k dalšímu nadpisu druhé úrovně, v prvním řádku tabulky, jehož první buňka (bez `**`, bez ohledu na velikost) začíná daným textem, upraví buňku: `nahrad` ji nahradí textem, `sub` v ní nahradí regulární výraz (všechny výskyty, `re.sub`), `odskrtni` odstraní `~~`. Řádek složí znovu ze svislic a skončí kódem 0, když upravil právě jeden řádek, jinak 3. Úprava `sub` bez shody se jako selhání nehlásí, protože řádek se našel; chybí-li nadpis, Python skončí výjimkou s nenulovým kódem. Podle výskytu jména ve zdroji má 14 míst volání: v oddílech B, D.

<a id="symbol-19e041a03d6c7921"></a>
#### `spust`

**ID:** `SYMBOL-19e041a03d6c7921` · **Umístění:** `132` · **Zmrazený rozsah (historie):** `132–134` · **Zmrazený název (historie):** `posledni_radek.predposledni_radek.bunka.spust` · **Role:** pomocná definice

Vstupy: cesta k tabulce a další argumenty. Spustí bránu s `--repo` kořenem repozitáře a `--backlog` s danými argumenty; spojený výstup uloží do globální `V` a kód do `RC` (podle komentáře ne přes podshell). Podle výskytu jména ve zdroji má 20 míst volání: v oddílech A, B, C, D, E.

<a id="symbol-8965664a3979111f"></a>
#### `cekam`

**ID:** `SYMBOL-8965664a3979111f` · **Umístění:** `133–139` · **Zmrazený rozsah (historie):** `133–134` · **Zmrazený název (historie):** `posledni_radek.predposledni_radek.bunka.spust.cekam` · **Role:** pomocná definice

Vstupy: očekávaný kód, popis a volitelný řetězec. Při shodě `RC` s kódem zavolá [`ok`](#symbol-e762abdb025d02d0), jinak [`bad`](#symbol-8088cbc0fde738cc) a vypíše řádky `V` se značkami 🔴, ⛔ nebo s otazníkem. Je-li řetězec zadán, hledá ho ve `V` a zavolá [`ok`](#symbol-e762abdb025d02d0) nebo [`bad`](#symbol-8088cbc0fde738cc) (při chybě vypíše řádky s 🔴 nebo s otazníkem). Podle výskytu jména ve zdroji má 21 míst volání: v oddílech A, B, C, D, E.

### Průběh testu (oddíly bez vlastních ID)

- **Oddíl 0 (83–140), evidence se dala přečíst:** Pro sedm dvojic (backend, dohled a APK jako poslední ← předposlední verze, otisk předchozího APK, widget, počet G5 a počet mobilních testů) hlásí [`bad`](#symbol-8088cbc0fde738cc), když je hodnota prázdná nebo jedna strana dvojice chybí, jinak [`ok`](#symbol-e762abdb025d02d0). Hodnoty plní helpery `posledni_radek`, `predposledni_radek` a `bunka` v přípravě před prvním oddílem.
- **Oddíl A (141–151), skutečná tabulka proti skutečné evidenci:** [`spust`](#symbol-19e041a03d6c7921) nad skutečným `docs/BACKLOG.md` a [`cekam`](#symbol-8965664a3979111f) na kód 0. Výstup musí obsahovat `✅` u sedmi položek (Backend, Dohled, APK na telefonu a Widget na zápěstí · Nasazeno, Testy · backend G5, Testy · mobil, nadpis), větu „NEUMÍM OVĚŘIT“ i ve spojení s „Testy · dohled“ a „Widget na zápěstí · Nasazeno“ a „nic netvrdí“. Výsledek závisí na aktuálním stavu tabulky a evidence v repozitáři.
- **Oddíl B (152–195), rozbitá kopie, každý údaj zvlášť:** Třináct kopií přes [`upravit`](#symbol-e39f22651776f7ca), každá s jednou změnou, a pro každou [`spust`](#symbol-19e041a03d6c7921) a [`cekam`](#symbol-8965664a3979111f) na kód 1 s řetězcem ve výstupu: backend „Nasazeno“ o verzi zpět (navíc obě čísla „tabulka říká …“ a „naposled …“), cizí commit `deadbeef`, schéma `0001`, dohled a APK o verzi zpět (u APK s escapováním `.` a `+`), cizí otisk APK (řetězec „otisk“), widget o verzi zpět, chybějící počet G5 (navíc „říká“ s počtem), chybějící počet mobilních testů, odškrtnutá věta „Ještě NIKDY neběžela“, neznámá verze 9.99.9+999 v „Čím ověřeno“, nadpis s datem 2026-09-01 a dohled „✅ běží“ bez verze („nenese žádnou verzi“). Selhání úpravy se hlásí přes [`bad`](#symbol-8088cbc0fde738cc).
- **Oddíl C (196–212), NEVÍME místo zelené:** V dočasném minimálním repozitáři se zdroji verzí, evidencí, changelogy a tabulkou chybí `EVIDENCE-NASAZENI-SERVER.md`; brána s `--jen backend` musí dát kód 2 a výstup ten soubor jmenovat ([`cekam`](#symbol-8965664a3979111f)). Kopie tabulky s hlavičkou, kde se sloupec „Nasazeno“ jmenuje „Svět“, musí dát kód 2 a „nemá sloupec“ ([`spust`](#symbol-19e041a03d6c7921)).
- **Oddíl D (213–216), přeškrtnuté je historie:** Přeškrtnutý text s verzí 0.0.1 a commitem `deadbeef` přidaný přes [`upravit`](#symbol-e39f22651776f7ca) do „Čím ověřeno“ u backendu nesmí bránu shodit (kód 0).
- **Oddíl E (217–222), --jen backend hlídá jen backend:** S `--jen backend` rozbité APK projde (0), rozbitý backend i chybějící počet G5 dají 1 s řetězcem; s `--jen apk` rozbitý backend projde (0). Kopie z oddílu B se znovu používají ([`spust`](#symbol-19e041a03d6c7921), [`cekam`](#symbol-8965664a3979111f)).
- **Oddíl F (223–229), zapojení:** Grep v textu: `scripts/deploy.sh` volá bránu s `--repo "$DEPLOY_DIR" --jen backend`, `scripts/deploy-backend.ps1` s `--jen backend`, `admin-dashboard/deploy/redeploy.sh` s `--jen dohled` a `mobile/build-apk.ps1` ji jmenuje; brána musí jít přečíst `ast.parse`.

## Modul 6: `test-co-bezi.sh`

**Zdroj:** `scripts/tests/test-co-bezi.sh`

Test první vrstvy brány `scripts/check-co-bezi.py` z 23. 9. 2026: podle hlavičky má ověřit, že parser markdownové tabulky „CO BĚŽÍ“ je měřidlo, tedy že ji ve skutečném `docs/BACKLOG.md` najde a na umělých tabulkách rozliší shodu (0), neshodu (1) a nečitelný stav (2). Skutečné verze čte ze zdrojů pravdy (`backend/build_info.py`, `admin-dashboard/app/versions.py`, `mobile/pubspec.yaml`, manifest widgetu) a poslední řádky evidence; podle komentáře z 24. 9. je dosazuje do umělé tabulky, aby „sedí“ platilo i pro druhou vrstvu, kterou hlídá modul 5. Python z `PYTHON` (výchozí `python3`); bez něj kód 1. Dočasný adresář maže `trap`. Na konci vypíše výsledek a návratový kód je výsledek testu `BAD` = 0. Brána ani dokumenty se zde nečetly; bránu popisuje přijatá reference [Tabulková brána CO BĚŽÍ](../provoz/brana-co-bezi.md). Obsah souboru se od zmrazeného pinu nezměnil; zmrazené lexikální rozsahy a názvy se přesto od skutečných definic liší a jsou uvedené jen jako historie, rozsahy jsou čerstvé z revize `55b361347`.

### Vlastní pomocné definice

<a id="symbol-a83492e523857e4e"></a>
#### `ok`

**ID:** `SYMBOL-a83492e523857e4e` · **Umístění:** `24` · **Zmrazený rozsah (historie):** `23–42` · **Role:** pomocná definice

Vypíše zelenou značku ✓ s prvním argumentem (barvy přes escape sekvence ANSI) a přičte 1 ke globálnímu čítači `OK`. Podle výskytu jména ve zdroji má 18 míst volání: v oddílech 0, 1, 2, 3, 4, 5, 6.

<a id="symbol-3f5b417afdaf5e6c"></a>
#### `bad`

**ID:** `SYMBOL-3f5b417afdaf5e6c` · **Umístění:** `25` · **Zmrazený rozsah (historie):** `25–42` · **Zmrazený název (historie):** `ok.bad` · **Role:** pomocná definice

Vypíše červený řádek ✗ s prvním argumentem a přičte 1 ke globálnímu čítači `BAD`. Druhý argument nemá. Podle výskytu jména ve zdroji má 18 míst volání: v oddílech 0, 1, 2, 3, 4, 5, 6.

<a id="symbol-fad5218c68d0b688"></a>
#### `head2`

**ID:** `SYMBOL-fad5218c68d0b688` · **Umístění:** `26` · **Zmrazený rozsah (historie):** `26–42` · **Zmrazený název (historie):** `ok.bad.head2` · **Role:** pomocná definice

Vypíše prázdný řádek a tučný nadpis oddílu (escape sekvence ANSI). Čítače nemění. Podle výskytu jména ve zdroji má 7 míst volání: v oddílech 0, 1, 2, 3, 4, 5, 6.

<a id="symbol-e9c9c3713d1871d9"></a>
#### `posledni_radek`

**ID:** `SYMBOL-e9c9c3713d1871d9` · **Umístění:** `50` · **Zmrazený rozsah (historie):** `50–82` · **Role:** pomocná definice

Vstup: soubor evidence. Vypíše poslední řádek začínající `| 20NN-`. Podle výskytu jména ve zdroji má 4 místa volání: v oddílu 0.

<a id="symbol-179161708670ab7e"></a>
#### `bunka`

**ID:** `SYMBOL-179161708670ab7e` · **Umístění:** `51` · **Zmrazený rozsah (historie):** `51–82` · **Zmrazený název (historie):** `posledni_radek.bunka` · **Role:** pomocná definice

Vstupy: řádek tabulky a číslo pole. Rozdělí řádek podle `|` v `awk`, z pole odstraní hvězdičky, zpětné apostrofy a mezery a vypíše ho. Podle výskytu jména ve zdroji má 8 míst volání na 4 řádcích: v oddílu 0.

<a id="symbol-1c3a0285f4aa5b93"></a>
#### `tabulka`

**ID:** `SYMBOL-1c3a0285f4aa5b93` · **Umístění:** `72–94` · **Zmrazený rozsah (historie):** `72–82` · **Zmrazený název (historie):** `posledni_radek.bunka.tabulka` · **Role:** pomocná definice

Vstupy: verze backendu, dohledu, APK a widgetu pro sloupec „V repu“ a volitelně APK pro sloupec „Nasazeno“ (výchozí poslední verze z evidence). Vypíše umělý Markdown: úvodní řádek, nadpis `## 🔢 CO JE V REPU — a co z toho už běží` s datem 2026-12-31, tabulku se čtyřmi sloupci a řádky Backend (nasazená verze, commit a schéma z evidence, přeškrtnutá historie), Dohled, APK na telefonu (otisk SHA z evidence), Widget na zápěstí a Testy (počet mobilních testů a G5 z changelogů), text pod tabulkou a další nadpis. Podle komentáře je tvar opsaný z `docs/BACKLOG.md` k 24. 9. 2026. Podle výskytu jména ve zdroji má 6 míst volání: v oddílech 2, 3, 4, 5.

<a id="symbol-e19feaeb34d84532"></a>
#### `spust`

**ID:** `SYMBOL-e19feaeb34d84532` · **Umístění:** `96` · **Zmrazený rozsah (historie):** `95–96` · **Role:** pomocná definice

Vstupy: soubor a volitelný řetězec dalších argumentů (bez uvozovek, takže se rozdělí podle mezer). Spustí bránu s `--repo` kořenem a `--backlog` souborem, spojený výstup zapíše do `T/out.txt` a vypíše návratový kód; volá se přes podshell `$(…)`. Podle výskytu jména ve zdroji má 12 míst volání: v oddílech 1, 2, 3, 4, 5, 6.

### Průběh testu (oddíly bez vlastních ID)

- **Oddíl 0 (40–97), zdroje pravdy se daly přečíst:** Čtyři verze ze zdrojů a devět hodnot z evidence a changelogů (verze, commit a schéma backendu, verze dohledu, verze a otisk APK, verze widgetu, počty G5 a mobilních testů) nesmějí být prázdné; hodnoty evidence plní [`posledni_radek`](#symbol-e9c9c3713d1871d9) a [`bunka`](#symbol-179161708670ab7e).
- **Oddíl 1 (98–109), skutečná tabulka:** [`spust`](#symbol-e19feaeb34d84532) nad skutečným `docs/BACKLOG.md` nesmí vrátit 2 (projde 0 i 1). Výstup musí obsahovat `nadpis:  ověřený stav k 20` a pro Backend, Dohled, APK na telefonu a Widget řádek začínající třemi mezerami a značkou ✅ nebo 🔴.
- **Oddíl 2 (110–114), vše sedí:** Umělá tabulka z [`tabulka`](#symbol-1c3a0285f4aa5b93) se skutečnými verzemi musí dát kód 0 ([`spust`](#symbol-e19feaeb34d84532)).
- **Oddíl 3 (115–130), jedno číslo nesedí:** Backend 0.0.1 musí dát 1 a výstup `🔴 Backend`. APK 0.0.1+1 v obou sloupcích musí dát 1 a řádek `🔴 APK na telefonu` s `mobile/pubspec.yaml říká` (podle komentáře V6-Z z 26. 9. jde o vrstvu 1).
- **Oddíl 4 (131–146), soubor bez tabulky:** Soubor bez nadpisu, nadpis bez tabulky a tabulka bez řádku Dohled musí dát 2; tatáž tabulka s `--jen backend,apk` musí dát 0 a neexistující soubor 2 ([`spust`](#symbol-e19feaeb34d84532), [`tabulka`](#symbol-1c3a0285f4aa5b93)). Soubor `prazdny.md` se vytvoří, ale nepoužije.
- **Oddíl 5 (147–154), podřetězec neprojde:** Verze backendu s připojenou jedničkou za i před číslem musí s `--jen backend` dát kód 1.
- **Oddíl 6 (155–158), neznámá součást:** `--jen backend,mobil` musí dát kód 2 ([`spust`](#symbol-e19feaeb34d84532)).

## Modul 7: `test-denik-selhani.sh`

**Zdroj:** `scripts/tests/test-denik-selhani.sh`

Test deníku selhání kopie na NAS z 21. 9. 2026: skriptu `scripts/backup-to-nas.sh`. Podle hlavičky kopie padala pět dní po sobě a dohled hlásil jen „NEVÍME“; test má ukázat, že skript selhání počítá a hlášku měří. Za nejdůležitější označuje oddíl 3: potvrzenka o úspěchu se po poruše nesmí změnit. Kořen bere jako adresář `scripts` (`dirname/..`). Komentář zdůvodňuje, že se podvrhuje prostředí, ne skript: v `T/bin` jsou podstrčené `mountpoint` (vždy 0) a `findmnt` (vypíše `nfs`). Skutečné selhání se podle komentáře vyrábí cílem bez práva zápisu: adresář s právy 500 (oktalově). Modul nemá zvláštní větev pro běh pod rootem; komentář modulu 10 na ř. 135–136 uvádí, že pod rootem `chmod 444` zápis nezakáže. Dočasný adresář maže `trap`. Na konci vypíše počty, při `BAD` větším než 0 skončí kódem 1, jinak vypíše „Vše v pořádku.“. Produkční skript se zde nečetl; popisuje ho přijatá reference [Funkce záloh serveru a NAS](../provoz/server-nas-zalohy.md). Obsah souboru se od zmrazeného pinu nezměnil; zmrazené lexikální rozsahy a názvy se přesto od skutečných definic liší a jsou uvedené jen jako historie, rozsahy jsou čerstvé z revize `55b361347`.

### Vlastní pomocné definice

<a id="symbol-ccb7c31143c0ecc7"></a>
#### `ok`

**ID:** `SYMBOL-ccb7c31143c0ecc7` · **Umístění:** `19` · **Zmrazený rozsah (historie):** `19–163` · **Role:** pomocná definice

Vypíše zelenou značku ✓ s prvním argumentem (barvy přes escape sekvence ANSI) a přičte 1 ke globálnímu čítači `OK`. Podle výskytu jména ve zdroji má 15 míst volání: v oddílech 1, 2, 3, 4, 5.

<a id="symbol-3f36d4e0bd9188df"></a>
#### `bad`

**ID:** `SYMBOL-3f36d4e0bd9188df` · **Umístění:** `20` · **Zmrazený rozsah (historie):** `20–163` · **Zmrazený název (historie):** `ok.bad` · **Role:** pomocná definice

Vypíše červený řádek ✗ s prvním argumentem a přičte 1 ke globálnímu čítači `BAD`. Druhý argument nemá. Podle výskytu jména ve zdroji má 15 míst volání: v oddílech 1, 2, 3, 4, 5.

<a id="symbol-b23f445f72ca1b2b"></a>
#### `head2`

**ID:** `SYMBOL-b23f445f72ca1b2b` · **Umístění:** `21` · **Zmrazený rozsah (historie):** `21–163` · **Zmrazený název (historie):** `ok.bad.head2` · **Role:** pomocná definice

Vypíše prázdný řádek a tučný nadpis oddílu (escape sekvence ANSI). Čítače nemění. Podle výskytu jména ve zdroji má 5 míst volání: v oddílech 1, 2, 3, 4, 5.

<a id="symbol-591aadfa549c46ed"></a>
#### `pripravit_zdroj`

**ID:** `SYMBOL-591aadfa549c46ed` · **Umístění:** `32–40` · **Zmrazený rozsah (historie):** `31–163` · **Zmrazený název (historie):** `ok.bad.head2.pripravit_zdroj` · **Role:** pomocná definice

Vstup: adresář. Založí ho, vezme časové razítko `date +%Y%m%d_%H%M%S`, převede 8 000 000 B z `/dev/urandom` do base64 v pomocném souboru a z něj gzip vyrobí tři zálohy (`glucobite_<razítko>.sql.gz`, `uploads_<razítko>.tar.gz`, `model_registry_<razítko>.tar.gz`); pomocný soubor smaže. Podle výskytu jména ve zdroji má 2 místa volání: v přípravě před prvním oddílem a v oddílu 5.

<a id="symbol-4607a5eb6d6a627b"></a>
#### `spustit`

**ID:** `SYMBOL-4607a5eb6d6a627b` · **Umístění:** `42–52` · **Zmrazený rozsah (historie):** `41–56` · **Zmrazený název (historie):** `ok.bad.head2.pripravit_zdroj.spustit` · **Role:** pomocná definice

Vstup: cesta mountu. Spustí `backup-to-nas.sh` s `PATH` začínajícím podstrčenými příkazy, `GB_LOCK_DIR` v dočasném adresáři, `NAS_COPY_MOUNT` ze vstupu a `NAS_COPY_SRC`, `NAS_COPY_LOG`, `NAS_COPY_STATUS`, `NAS_COPY_FAILURES` z globálních proměnných a `NAS_COPY_KEEP=60`; výstupy zahodí a vrátí kód skriptu. Podle výskytu jména ve zdroji má 7 míst volání: v oddílech 1, 2, 3, 4, 5.

<a id="symbol-63ec5de3b766d890"></a>
#### `pocet`

**ID:** `SYMBOL-63ec5de3b766d890` · **Umístění:** `54–56` · **Zmrazený rozsah (historie):** `53–163` · **Zmrazený název (historie):** `ok.bad.head2.pripravit_zdroj.pocet` · **Role:** pomocná definice

Z deníku `DENIK` vytáhne `sed` první číslo za `"consecutive":`; chybí-li soubor nebo klíč, vypíše prázdný řetězec. Podle výskytu jména ve zdroji má 6 míst volání: v oddílech 1, 4.

### Průběh testu (oddíly bez vlastních ID)

- **Oddíl 1 (71–89), selhání se počítá:** Tři běhy [`spustit`](#symbol-4607a5eb6d6a627b) proti cíli bez práva zápisu: po prvním musí [`pocet`](#symbol-63ec5de3b766d890) vrátit 1, po třetím 3. Deník musí obsahovat `"last_error"` a být platný JSON (kontrola `python3`).
- **Oddíl 2 (90–115), hláška měří, nehádá:** Další běh [`spustit`](#symbol-4607a5eb6d6a627b): log nesmí obsahovat „práva? read-only mount?“ ani „root_squash to nejde“ a musí obsahovat `mode=` s oktalovým číslem a obě větve „A) zkus totéž pod rootem“ a „B) nebo na NASu“. Komentář varuje, že vrácení práv cíle by rozbilo oddíl 3.
- **Oddíl 3 (116–125), porucha nepřepíše potvrzenku:** Do statusu zapíše potvrzenku o úspěchu z 1. 9. 2026 se třemi zkopírovanými soubory, uloží její SHA-256, spustí běh proti cíli bez práv ([`spustit`](#symbol-4607a5eb6d6a627b)) a požaduje stejný otisk.
- **Oddíl 4 (126–140), úspěch deník vynuluje:** Proti zapisovatelnému mountu s podadresářem `glucobite` požaduje v logu „Hotovo“, [`pocet`](#symbol-63ec5de3b766d890) 0 a v deníku `"ok_at"`.
- **Oddíl 5 (141–159), nezapisovatelný deník neshodí zálohu:** Znovu připraví cíl a zdroj ([`pripravit_zdroj`](#symbol-591aadfa549c46ed)), deník přesměruje do neexistujícího adresáře a po běhu [`spustit`](#symbol-4607a5eb6d6a627b) požaduje kód 0, v logu „Hotovo“ a záznam, že deník nejde zapsat (regulární výraz `deník.*nejde zapsat`).

## Modul 8: `test-gb-push-onedrive_2026_09_23.sh`

**Zdroj:** `scripts/tests/test-gb-push-onedrive_2026_09_23.sh`

Statický test pojistky `gb.ps1 push` proti zamčenému `.git/objects` z 23. 9. 2026. Podle hlavičky se `git push` při zamčeném `.git/objects` přeruší dotazem, který vypadá jako úspěch; protože sandbox nemá PowerShell, test čte jen text `scripts/gb.ps1`. Bod 4 hlavičky (od 2. 11. 2026) uvádí, že push nic nezastavuje ani nespouští, a odkazuje na samostatný test celých skriptů. Vystřihne tělo funkce `SpustPush` od řádku `function SpustPush` po první oddělovač `# ----------` se slovem „obal“; prázdný výřez je [`bad`](#symbol-06cf771ce5c1f253) s okamžitým koncem kódem 1. Chybí-li `scripts/gb.ps1`, vypíše NEVÍME a skončí kódem 1. Všechny kontroly jsou `grep` po řádcích nad výřezem nebo nad celým souborem. Na konci vypíše výsledek a návratový kód je výsledek testu `BAD` = 0. Skript `gb.ps1` se zde nečetl; popisuje ho přijatá reference [gb.ps1 — vývojářský obal](../provoz/gb-vyvojarsky-obal.md). Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené lexikální rozsahy a názvy jsou uvedené jen jako historie.

### Vlastní pomocné definice

<a id="symbol-68bcd99f74db19a6"></a>
#### `ok`

**ID:** `SYMBOL-68bcd99f74db19a6` · **Umístění:** `27` · **Zmrazený rozsah (historie):** `29–162` · **Role:** pomocná definice

Vypíše zelenou značku ✓ s prvním argumentem (escape sekvence ANSI) a přičte 1 ke globálnímu čítači `OK`. Podle výskytu jména ve zdroji má 8 míst volání: v oddílech 1, 2, 3, 4, 5.

<a id="symbol-06cf771ce5c1f253"></a>
#### `bad`

**ID:** `SYMBOL-06cf771ce5c1f253` · **Umístění:** `28` · **Zmrazený rozsah (historie):** `31–162` · **Zmrazený název (historie):** `ok.bad` · **Role:** pomocná definice

Vypíše červený řádek ✗ s prvním argumentem a přičte 1 ke globálnímu čítači `BAD`. Podle výskytu jména ve zdroji má 9 míst volání: v přípravě před prvním oddílem a v oddílech 1, 2, 3, 4, 5.

<a id="symbol-972a2f5fdc1710c5"></a>
#### `head2`

**ID:** `SYMBOL-972a2f5fdc1710c5` · **Umístění:** `29` · **Zmrazený rozsah (historie):** `32–162` · **Zmrazený název (historie):** `ok.bad.head2` · **Role:** pomocná definice

Vypíše prázdný řádek a tučný nadpis oddílu (escape sekvence ANSI). Podle výskytu jména ve zdroji má 5 míst volání: v oddílech 1, 2, 3, 4, 5.

### Průběh testu (oddíly bez vlastních ID)

- **Oddíl 1 (44–53), push se opakuje:** Výřez musí obsahovat smyčku `for ($pokus = 1; $pokus -le N` s N od 2 do 9 a volání `& git push` nebo `& git -c gc.auto=0 push`; obojí dává jednu kontrolu.
- **Oddíl 2 (54–79), verdikt OK jen z git status:** Výřez musí obsahovat `git status --porcelain=v1 --branch`, podmínku `if ($pushOk -and -not $ahead -and $neulozene.Count -eq 0)` a přiřazení `$ahead = $vetev -match 'ahead'`. Negativní kontrola: na žádném řádku nesmí po `if ($pushOk) {` bez další `}` následovat `STAV: OK`; víceřádkový tvar tato kontrola nezachytí.
- **Oddíl 3 (80–90), add, commit a push s -c gc.auto=0:** Pro `add`, `commit` a `push` musí výřez obsahovat `& git -c gc.auto=0 <příkaz>`.
- **Oddíl 4 (91–99), push nic nezastavuje ani nespouští:** Ve výřezu nesmí být `Stop-Process`, `Start-Process` ani `taskkill`.
- **Oddíl 5 (100–107), čisté ASCII:** Celý `scripts/gb.ps1` nesmí obsahovat bajt mimo ASCII (`grep -P`).

## Modul 9: `test-hlaska-g5-nehada_2026_09_24.sh`

**Zdroj:** `scripts/tests/test-hlaska-g5-nehada_2026_09_24.sh`

Test hlášky brány G5 v `mobile/build-apk.ps1` z 24. 9. 2026: podle hlavičky brána zastavila build 1.14.0+22 větou, že APK by odešlo s číslem, které už jednou odešlo, ačkoli tato verze nikdy neodešla; hláška má říkat jen to, co brána naměřila, a nabídnout obě cesty (sloučit [Nevydáno] do nepostaveného bloku, nebo zvednout verzi) podle `EVIDENCE-BUILDU-APK.md`. Podle hlavičky test nespouští celý build, vystřihne jen funkci `Evidence-PosledniRadek` a blok G5; chování ověří jen s `pwsh` (cesta z proměnné `PWSH`, jinak `command -v pwsh`). Hlavička popisuje i ruční postup, jak ukázat, že test umí spadnout. Proměnná `PY` se nastaví, ale nepoužije. Chybí-li build skript, changelog APK nebo evidence buildů, skončí kódem 1. Dočasný adresář maže `trap`. Na konci souhrn a při `BAD` větším než 0 kód 1. Hlavička na ř. 28 tvrdí, že bez `pwsh` test nepředstírá zelenou; konečný kód ale závisí jen na `BAD`, takže bez `pwsh` při úspěšné statice skončí kódem 0, který ř. 40 nazývá „vše zelené“ (FIND-D3-2142, viz [`nevim`](#symbol-1c9292b918a5a20a)). Build skript se zde nečetl; popisuje ho přijatá reference [Sestavovací skript Android APK](../provoz/build-apk-skript.md). Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené lexikální rozsahy a názvy jsou uvedené jen jako historie.

### Vlastní pomocné definice

<a id="symbol-c2138dd9fdf9717f"></a>
#### `ok`

**ID:** `SYMBOL-c2138dd9fdf9717f` · **Umístění:** `51` · **Zmrazený rozsah (historie):** `50–52` · **Role:** pomocná definice

Vypíše zelenou značku ✓ s prvním argumentem (escape sekvence ANSI) a přičte 1 ke globálnímu čítači `OK`. Podle výskytu jména ve zdroji má 33 míst volání: v oddílech 1, 2, 3, 4, 5.

<a id="symbol-87ecd813a3d05f44"></a>
#### `bad`

**ID:** `SYMBOL-87ecd813a3d05f44` · **Umístění:** `52` · **Zmrazený rozsah (historie):** `52–53` · **Role:** pomocná definice

Vypíše červený řádek ✗ s prvním argumentem a přičte 1 ke globálnímu čítači `BAD`. Podle výskytu jména ve zdroji má 33 míst volání: v oddílech 1, 2, 3, 4, 5.

<a id="symbol-1c9292b918a5a20a"></a>
#### `nevim`

**ID:** `SYMBOL-1c9292b918a5a20a` · **Umístění:** `53` · **Zmrazený rozsah (historie):** `53–54` · **Role:** pomocná definice

Vypíše žlutý řádek se značkou otazníku a prvním argumentem; čítače `OK` ani `BAD` nemění. Bez `pwsh` je to jediný výsledek oddílu 4 a druhé části oddílu 5, takže konečný kód testu se tím nezmění. Hlavička na ř. 28 tvrdí, že test bez `pwsh` nepředstírá zelenou; podle kódu skončí kódem 0, který ř. 40 nazývá „vše zelené“. Platí kód (FIND-D3-2142). Podle výskytu jména ve zdroji má 2 místa volání: v oddílech 4, 5.

<a id="symbol-2d060630fc5f896c"></a>
#### `head2`

**ID:** `SYMBOL-2d060630fc5f896c` · **Umístění:** `54` · **Zmrazený rozsah (historie):** `54–56` · **Role:** pomocná definice

Vypíše prázdný řádek a tučný nadpis oddílu (escape sekvence ANSI). Podle výskytu jména ve zdroji má 5 míst volání: v oddílech 1, 2, 3, 4, 5.

<a id="symbol-15e3004c211ebe02"></a>
#### `vytahni_g5`

**ID:** `SYMBOL-15e3004c211ebe02` · **Umístění:** `65` · **Zmrazený rozsah (historie):** `65–124` · **Role:** pomocná definice

Bez vstupů. Vypíše `sed` výřez `mobile/build-apk.ps1` od řádku `# G5 - nezaznamenane zmeny` po řádek `# G5b - VERZE` a dvakrát odebere poslední řádek; podle komentáře tím odpadne nadpis G5b a oddělovač nad ním. Že nad G5b je právě jeden řádek oddělovače, test nekontroluje. Podle výskytu jména ve zdroji má 1 místo volání: v přípravě před prvním oddílem.

<a id="symbol-cfec389d85b24ad4"></a>
#### `spust`

**ID:** `SYMBOL-cfec389d85b24ad4` · **Umístění:** `154` · **Zmrazený rozsah (historie):** `153–198` · **Role:** pomocná definice

Definuje se jen ve větvi s funkčním `pwsh` (uvnitř `if`, ne uvnitř jiné funkce). Vstupy: umělý changelog a umělá evidence. Spustí `postroj.ps1` přes `pwsh -NoProfile -File` s `-Changelog`, `-Evidence` a `-FullVer 1.14.0+22` a vypíše spojený výstup a řádek `exit=<kód>`. Podle výskytu jména ve zdroji má 4 místa volání: v oddílu 4.

### Průběh testu (oddíly bez vlastních ID)

- **Oddíl 1 (70–86), statika: G5 nehádá:** Výřez z helperu `vytahni_g5` (volaného v přípravě před prvním oddílem, ř. 66) je v `g5-cely.ps1`; tělo `g5-telo.ps1` je výřez bez řádků začínajících `#`. Výřez musí být neprázdný; tělo nesmí obsahovat „jednou odeslo“ ani „Od posledniho vydani jsou zmeny“ a musí obsahovat přesnou STOP větu `Die 'Changelog ma nevydane zmeny, ale verze se od posledniho bloku nezvedla.'`.
- **Oddíl 2 (87–94), statika: naměřená čísla:** Tělo musí obsahovat `$nevPocet = $polozky.Count`, `ma $nevPocet polozek`, `pubspec = $FullVer`, `posledni blok v CHANGELOG-APK.md = $posledniBlok`, `posledni POSTAVENA verze podle EVIDENCE-BUILDU-APK.md = $posledniPostavena` a volání `Evidence-PosledniRadek -Path $Evidence -Verze $posledniBlok`.
- **Oddíl 3 (95–106), statika: obě cesty a NEVÍME:** Tělo musí obsahovat text cesty a) (sloučit) a cesty b) (zvednout verzi), přiznání, že platnou cestu říká evidence, větu `chybi => NEVIME, jestli $posledniBlok uz bylo postaveno`, verdikty `=> plati (a): sloucit` a `=> plati (b): zvednout verzi` a větev `if (-not $Force) {` spolu s `Warn '-Force: stavim pres to`.
- **Oddíl 4 (107–181), chování pod pwsh:** Bez funkčního `pwsh` jen [`nevim`](#symbol-1c9292b918a5a20a) (statika výš platí, běh ne; čítače se nemění, viz FIND-D3-2142, platí kód). S `pwsh` sestaví `postroj.ps1`: parametry, atrapy `Say`, `Ok`, `Warn` a `Die` (vypíše STOP a skončí 1), funkci `Evidence-PosledniRadek` vystřiženou ze skriptu, načtení changelogu a celý výřez G5. Umělý changelog má v [Nevydáno] poznámku `>`, podnadpis a dvě odrážky nad bloky 1.14.0+22 a 1.13.0+21; prázdná varianta je z něj odvozená `sed`. Umělé evidence končí u 1.13.0+21, nebo mají navíc 1.14.0+22 z 2026-09-25 08:00. Přes [`spust`](#symbol-cfec389d85b24ad4) požaduje: prázdný blok dá „OK Blok [Nevydano] je prazdny.“ a `exit=0`; neprázdný blok s evidencí do 1.13.0+21 dá `exit=1`, bez „jednou odeslo“, s „[Nevydano] ma 3 polozek“, pubspec, posledním blokem a poslední postavenou 1.13.0+21, obě cesty a verdikt (a); s evidencí 1.14.0+22 verdikt (b) s datem a poslední postavenou 1.14.0+22; bez evidence `chybi => NEVIME`, `exit=1` a „= ?.“. Přímé volání s `-Force` musí vypsat „-Force: stavim pres to“ a `exit=0`.
- **Oddíl 5 (182–195), ASCII a parser PowerShellu:** `mobile/build-apk.ps1` nesmí obsahovat bajt mimo ASCII. S `pwsh` musí `[System.Management.Automation.Language.Parser]::ParseFile` vrátit 0 chyb, bez něj jen [`nevim`](#symbol-1c9292b918a5a20a).

## Modul 10: `test-hlaska-nehada-squash_2026_09_24.sh`

**Zdroj:** `scripts/tests/test-hlaska-nehada-squash_2026_09_24.sh`

Test hlášky o odepřeném zápisu z 24. 9. 2026 ve dvou skriptech: `scripts/backup-to-nas.sh` a `scripts/server/backup-server.sh`. Podle hlavičky hláška tři noci tvrdila, že přes `root_squash` to nejde ani přes sudo, ačkoli export měl `no_root_squash` a běh přes sudo prošel; test hlídá, že k naměřenému nepřidává nezměřený závěr (sourozenec `test-zmereny-cil_2026_09_23.sh` hlídá, že měří). Podle hlavičky nepouští celou zálohu: z obou skriptů vystřihne jen funkci `_zmer_cil` a zámek zkouší na skutečném `backup-to-nas.sh`, který podle hlavičky spadne hned za zámkem na bráně mountu. Kořen bere jako adresář `scripts` (`dirname/..`). Dočasný adresář maže `trap`. Na konci souhrn a při `BAD` větším než 0 kód 1. Skripty se zde nečetly; funkci `_zmer_cil` popisují přijaté reference [`_zmer_cil` v `backup-server.sh`](../provoz/server-nas-zalohy.md#symbol-c8a7d8273550049c) a [`_zmer_cil` v `backup-to-nas.sh`](../provoz/server-nas-zalohy.md#symbol-9b82219aa768e86c) na stránce [Funkce záloh serveru a NAS](../provoz/server-nas-zalohy.md). Obsah souboru se od zmrazeného pinu nezměnil; zmrazené lexikální rozsahy a názvy se přesto od skutečných definic liší a jsou uvedené jen jako historie, rozsahy jsou čerstvé z revize `55b361347`.

### Vlastní pomocné definice

<a id="symbol-50219c93ebc31573"></a>
#### `ok`

**ID:** `SYMBOL-50219c93ebc31573` · **Umístění:** `47` · **Zmrazený rozsah (historie):** `47–48` · **Role:** pomocná definice

Vypíše zelenou značku ✓ s prvním argumentem (escape sekvence ANSI) a přičte 1 ke globálnímu čítači `OK`. Podle výskytu jména ve zdroji má 15 míst volání: v oddílech 1, 2, 3.

<a id="symbol-906b8595738f1109"></a>
#### `bad`

**ID:** `SYMBOL-906b8595738f1109` · **Umístění:** `48` · **Zmrazený rozsah (historie):** `48–49` · **Role:** pomocná definice

Vypíše červený řádek ✗ s prvním argumentem a přičte 1 ke globálnímu čítači `BAD`. Podle výskytu jména ve zdroji má 15 míst volání: v oddílech 1, 2, 3.

<a id="symbol-98b870f343f00690"></a>
#### `head2`

**ID:** `SYMBOL-98b870f343f00690` · **Umístění:** `49` · **Zmrazený rozsah (historie):** `49–54` · **Role:** pomocná definice

Vypíše prázdný řádek a tučný nadpis oddílu (escape sekvence ANSI). Podle výskytu jména ve zdroji má 3 místa volání: v oddílech 1, 2, 3.

<a id="symbol-bdf1e3df5252cd7e"></a>
#### `vytahni_funkci`

**ID:** `SYMBOL-bdf1e3df5252cd7e` · **Umístění:** `54` · **Zmrazený rozsah (historie):** `53–188` · **Role:** pomocná definice

Vstup: cesta ke skriptu. Vypíše `sed` výřez od řádku `_zmer_cil() {` po první řádek začínající `}`. Podle výskytu jména ve zdroji má 3 místa volání: v oddílu 1 a uvnitř helperu [`zmer_pomoci`](#symbol-9f9b0abb2322a841).

<a id="symbol-9f9b0abb2322a841"></a>
#### `zmer_pomoci`

**ID:** `SYMBOL-9f9b0abb2322a841` · **Umístění:** `55–58` · **Zmrazený rozsah (historie):** `55–188` · **Zmrazený název (historie):** `vytahni_funkci.zmer_pomoci` · **Role:** pomocná definice

Vstupy: skript a adresář. Výřez z [`vytahni_funkci`](#symbol-bdf1e3df5252cd7e) spustí v novém `bash -c` spolu s voláním `_zmer_cil` na zadaný adresář (předaný jako `$1`, `$0` je `_`) a vypíše jeho výstup. Podle výskytu jména ve zdroji má 1 místo volání: v oddílu 2.

### Průběh testu (oddíly bez vlastních ID)

- **Oddíl 1 (61–79), statika: dohad o root_squash je pryč:** Pro oba skripty výřez z [`vytahni_funkci`](#symbol-bdf1e3df5252cd7e) nesmí obsahovat „root_squash to nejde“ ani „ne odsud“; hledá se jen ve výřezu funkce, ne v komentářích jinde ve skriptu.
- **Oddíl 2 (80–129), chování: uid, jméno, squash s otazníkem a obě větve:** Cíl s právy 555 (oktalově), aktuální uid a jméno z `id -u` a `id -un`. Pro oba skripty výstup [`zmer_pomoci`](#symbol-9f9b0abb2322a841) musí obsahovat `píše sem uid=<uid> (<jméno>)`, „squash exportu:“ s ikonou otazníku a „mount: “. Pod uid 0 musí říct, že větev A (zkusit root) je vyčerpaná; jinak musí obsahovat větev A se `sudo`, větev B s přidáním uid do ACL na NASu a přiznání, že platnou větev skript nezměřil. Výstup nesmí obsahovat ASCII otazník.
- **Oddíl 3 (130–185), zámek jen pro čtení se pořád použije:** Zámek `nas-copy.lock` s právy 444 v dočasném adresáři, prázdný log, `TMPDIR` do dočasného adresáře a smazaný záložní zámek s uid v názvu. Na pozadí `flock -x` drží zámek 4 s; po 1 s se spustí `backup-to-nas.sh` s `GB_LOCK_DIR` na adresář zámku a neexistujícím mountem. Požaduje: záložní zámek s uid v názvu nevznikl; log není prázdný a obsahuje „jiná instance už běží“ a ne „nejde použít“ (prázdný log je [`bad`](#symbol-906b8595738f1109)); kód skriptu je 0. Podle komentáře pod rootem `chmod 444` zápis nezakáže a test pak měří jen použití zámku. Výsledek závisí na časování (1 s a 4 s).

## Rozsah důkazu

Shellové testy nemají pojmenované test cases: kontroly jsou v hlavním těle skriptu, oddělené voláním helperu `head2`, a výsledek zapisují helpery `ok` a `bad` (v modulech 4 a 5 také `over` a `cekam`). Oddíly proto nemají vlastní ID ani kotvu a popisuje je část Průběh testu každého modulu. Texty výpisů `ok` a `bad` jsou tvrzení autora testu; co test požaduje, určuje podmínka, ne text. Odkazy na helpery u helperů a oddílů build ověřuje strojově: helper nebo oddíl odkazuje jen na helper, který v daném rozsahu opravdu volá. Počty volání jsou strojové počty výskytů jména v pozici příkazu mimo komentáře a těla heredoců.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Přiřazení všech 63 existujících identit k pomocným definicím zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala spuštění testů, bashe, PowerShellu, Pythonu nad testovanými skripty, gpg ani rsync ani přístup k síti či databázi. Testované skripty `scripts/server/backup-server.sh`, `scripts/server/gb-pull-guard.sh`, `scripts/nas/pull-from-server.sh`, `scripts/nas/vault-sync.sh`, `scripts/backup-to-nas.sh`, `scripts/check-kompatibilita-apk.py`, `scripts/check-co-bezi.py`, `mobile/build-apk.ps1` a `scripts/gb.ps1`, dokumenty `docs/BACKLOG.md` a `docs/changelog/*`, zdroje verzí ani skripty nasazení se zde nečetly; odkazy vedou na jejich přijaté reference, kde existují. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
