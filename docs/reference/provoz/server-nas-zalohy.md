# Funkce záloh serveru a NAS

[Souvislosti a pravidla řetězce](../../technika/server-nas-zalohy.md) · [Reference](../README.md) · [Přijatý postup zálohy a obnovy](../../provoz/backup-obnova-pruchod.md)

Tato reference popisuje 31 skutečných funkcí čtyř skriptů. Doplňuje jejich vlastní vstupy, návratové stavy, globální proměnné, účinky a chyby. Nevytváří novou zálohu ani nový postup obnovení serveru. Základní provozní postup a jeho dosavadní důkazy se přebírají; staré kontroly nebyly znovu provedeny.

Zdroj byl bezpečně přečten 5. listopadu 2026. Pevné soukromé adresy, účty, cesty a konfigurační výchozí hodnoty se neopisují. Žádný skript, klíč, konfigurace, log, SSH, GPG, rsync, databáze nebo NAS nebyly spuštěny či použity jako testovací vstup. Příklady jsou **NOT_EXECUTED**.

## Jak číst kontrakty Bash

Bash nemá statické typové anotace parametrů. Zápis funkce `nazev() {` neříká, že se uvnitř nepoužívá `$1` nebo další argumenty. Karty proto zvlášť popisují poziční řetězce, globální proměnné, bajtové proudy a celočíselný návratový stav. Nula je stav příkazu, nikoli automaticky úplná záloha. Prázdný text, chybějící soubor a neznámý výsledek nejsou zaměnitelné.

Každá uvedená funkce je skutečná Bash deklarace v příslušném skriptu. Stejné jméno v různých skriptech označuje různé kontexty. Symbolové kotvy jsou stabilní; neznamenají skutečné vnoření funkcí. Funkce mohou číst a měnit globální proměnné vytvořené hlavním tělem.

**Zamítnutá varianta:** současná hlavička `scripts/nas/pull-from-server.sh` ji označuje jako zamítnutou od 3. září 2026 a odkazuje na `vault-sync.sh`. Její fyzicky přítomné funkce zde zůstávají vysvětlené pro orientaci ve zdroji; nejsou návodem k nasazení ani dokladem dnešního provozu.

## `scripts/server/backup-server.sh`

[`log`](#symbol-366136c05dd249f3) · [`_json_text`](#symbol-b02d34cc59ade32a) · [`_denik_zapis`](#symbol-53fd16508dd24d99) · [`denik_selhani`](#symbol-02f43bb2ca3aa605) · [`denik_uspech`](#symbol-8e9604ae4b8d9281) · [`_doba`](#symbol-9a8f6cd3c596a215) · [`ocekavani`](#symbol-adacd73ca3191eb1) · [`_zmer_cil`](#symbol-c8a7d8273550049c) · [`fail`](#symbol-a3f12d519786805d) · [`cleanup`](#symbol-2d15839b7d786a3a) · [`gpg_encrypt`](#symbol-c47afacf25449216) · [`gpg_decrypt`](#symbol-afb206c917f1c6fa) · [`tar_to_gpg`](#symbol-a48023e34b06b4ca) · [`verify_archive`](#symbol-0ac06548f87dc9c1) · [`push_to_nas`](#symbol-9d7b8bb4a0a0f1df)

<a id="symbol-366136c05dd249f3"></a>

### `log`

**Identita:** `SYMBOL-366136c05dd249f3`. **Umístění:** `scripts/server/backup-server.sh:297–305`.

```bash
log() {
```

**Účel.** Vypíše jednu časově označenou provozní zprávu a zkusí ji připojit do souboru logu.

**Vstupy a typy.** Povinný poziční řetězec `$1` a globální cesta `LOG`. Datum a čas získá příkazem `date`.

**Výsledek.** Zpráva na stderr a výslovný návrat 0.

**Průběh.** Při zapisovatelném logu použije `echo` s `tee`. Jestliže tento zápis selže, vypíše řádek znovu na stderr. Při nezapisovatelném logu použije rovnou stderr.

**Vedlejší účinky.** Výstupní zpráva a případné připsání do souboru. Funkce nezapisuje potvrzenku zálohy.

**Chyby a meze.** Nedostupný soubor logu nemá zablokovat práci. Chybějící `$1` však pod `nounset` není podporovaný vstup; ani selhání všech výstupních proudů není obecně vyloučeno.

**Návaznosti.** Hlavní tělo a další pomocné funkce tohoto skriptu.

**Čas a souběh.** Čas zprávy se zjišťuje při každém volání v místním pásmu procesu. Záznam není společnou transakcí s kopírováním.

**Ruční příklad SERVER-NAS-EX-01 — NOT_EXECUTED.** Soubor `LOG` je hypoteticky nezapisovatelný, ale výstupní proud funguje. Zpráva se přesto vypíše; sama nepotvrzuje úspěšnou zálohu.

<a id="symbol-b02d34cc59ade32a"></a>

### `_json_text`

**Identita:** `SYMBOL-b02d34cc59ade32a`. **Umístění:** `scripts/server/backup-server.sh:325–325`.

```bash
_json_text() {
```

**Účel.** Připraví důvod chyby pro vložení do jedné JSON řetězcové hodnoty.

**Vstupy a typy.** Povinný řetězec `$1`; žádný souborový vstup.

**Výsledek.** Upravený text na stdout bez přidaného konce řádku; návratový stav pipeline.

**Průběh.** Přes `tr` odstraní řídicí bajty 0–31. Přes `sed` escapuje zpětná lomítka a dvojité uvozovky. Nevytváří celý JSON objekt.

**Vedlejší účinky.** Pouze proudový převod textu; deník ještě nezapisuje.

**Chyby a meze.** Chybějící argument a selhání nástrojů nemají vlastní náhradní větev. Odstranění nového řádku spojí sousední text bez mezery.

**Návaznosti.** `_denik_zapis` téhož skriptu.

**Čas a souběh.** Funkce nemá vlastní zámek; souběh a konfiguraci řeší hlavní tělo skriptu.

**Ruční příklad SERVER-NAS-EX-02 — NOT_EXECUTED.** Syntetický text A, nový řádek, B dává AB. Žádný soubor deníku tím ještě nevzniká.

<a id="symbol-53fd16508dd24d99"></a>

### `_denik_zapis`

**Identita:** `SYMBOL-53fd16508dd24d99`. **Umístění:** `scripts/server/backup-server.sh:327–337`.

```bash
_denik_zapis() {
```

**Účel.** Pokusí se přepsat oddělený deník výsledku, aniž by chyba jeho zápisu měla zneplatnit hlavní práci.

**Vstupy a typy.** Tři povinné řetězce: `$1` je klíč časové značky, `$2` počet a `$3` důvod. Používá globální `FAIL_FILE`.

**Výsledek.** Po vlastním zpracování chyby zápisu výslovně vrací 0. Nevrací celý JSON přes stdout.

**Průběh.** Připraví důvod přes `_json_text`. V subshellu přímo přepíše JSON s časem UTC, položkami `consecutive`, `last_error` a jménem skriptu. Neúspěch přesměrování hlásí přes `log`.

**Vedlejší účinky.** Může přepsat `FAIL_FILE`; nepoužívá `.tmp` s přejmenováním a nemění `STATUS_FILE`.

**Chyby a meze.** Escapuje pouze důvod. Klíč a počet nejsou obecně validované; interní volající dodávají pevné klíče a vypočtené počty. Při chybě může zůstat starý nebo částečný soubor.

**Návaznosti.** `denik_selhani` a `denik_uspech`.

**Čas a souběh.** Čas UTC vzniká při zápisu. Neexistuje vlastní atomická transakce mezi čtením předchozího čítače a novým zápisem.

**Ruční příklad SERVER-NAS-EX-03 — NOT_EXECUTED.** Cíl deníku je hypoteticky nezapisovatelný. Funkce zkusí poznámku a vrátí 0; nevzniká tím nový platný deník ani úspěšná potvrzenka zálohy.

<a id="symbol-02f43bb2ca3aa605"></a>

### `denik_selhani`

**Identita:** `SYMBOL-02f43bb2ca3aa605`. **Umístění:** `scripts/server/backup-server.sh:339–346`.

```bash
denik_selhani() {
```

**Účel.** Zvýší evidovaný počet po sobě ohlášených selhání.

**Vstupy a typy.** Povinný důvod `$1`; předchozí `FAIL_FILE`, pokud je čitelný.

**Výsledek.** Výsledek `_denik_zapis`, který po běžném zpracování chyby zápisu vrací 0. Počet se nevrací přes stdout.

**Průběh.** Pomocí `sed` a `head` vezme první textovou shodu `consecutive`. Prázdný nebo nedigitový výsledek nahradí nulou. Přičte 1 a předá nový počet spolu s `failed_at`.

**Vedlejší účinky.** Čtení předchozího deníku a pokus o jeho přepsání. Úspěšnou potvrzenku nepíše.

**Chyby a meze.** Textové hledání není plný parser JSON. Čítač neobsahuje automaticky všechny neošetřené konce skriptu a nemá vlastní ochranu proti souběžnému přepsání.

**Návaznosti.** `fail` téhož skriptu.

**Čas a souběh.** Funkce nemá vlastní zámek; souběh a konfiguraci řeší hlavní tělo skriptu.

**Ruční příklad SERVER-NAS-EX-04 — NOT_EXECUTED.** Předchozí text nemá rozpoznatelný číselný `consecutive`. Při dostupném zápisu se předá počet 1; neznamená to důkaz první skutečné poruchy v celé historii.

<a id="symbol-8e9604ae4b8d9281"></a>

### `denik_uspech`

**Identita:** `SYMBOL-8e9604ae4b8d9281`. **Umístění:** `scripts/server/backup-server.sh:348–348`.

```bash
denik_uspech() {
```

**Účel.** Po dokončení hlavní práce zkusí vynulovat oddělený deník selhání.

**Vstupy a typy.** Nepoužívá poziční parametry. Přes `_denik_zapis` pracuje s `FAIL_FILE`.

**Výsledek.** Výsledek jediného volání `_denik_zapis` s hodnotami `ok_at`, 0 a prázdným důvodem.

**Průběh.** Pouze deleguje zápis. Archivy, kopie ani čerstvost tím znovu nekontroluje.

**Vedlejší účinky.** Pokus o přepsání deníku; nikoli zápis `STATUS_FILE`.

**Chyby a meze.** Chyba deníku má zůstat nezávažná pro dokončenou kopii. Hlavní tělo funkci volá i tehdy, když předtím selhal vlastní zápis úspěšné potvrzenky.

**Návaznosti.** Úspěšný závěr hlavního těla po kopírování a retenci.

**Čas a souběh.** Funkce nemá vlastní zámek; souběh a konfiguraci řeší hlavní tělo skriptu.

**Ruční příklad SERVER-NAS-EX-05 — NOT_EXECUTED.** Kopie je dokončená, ale `STATUS_FILE` nelze zapsat. Funkce přesto zkusí `ok_at` s počtem 0; tím chybějící úspěšná potvrzenka nevznikne.

<a id="symbol-9a8f6cd3c596a215"></a>

### `_doba`

**Identita:** `SYMBOL-9a8f6cd3c596a215`. **Umístění:** `scripts/server/backup-server.sh:364–370`.

```bash
_doba() {
```

**Účel.** Převede dobu minulého kroku na krátkou čitelnou informaci.

**Vstupy a typy.** Volitelný řetězec `${1:-}` v sekundách. Prázdné, nedigitové a nekladné hodnoty jsou neznámá doba.

**Výsledek.** Text na stdout bez koncové nové řádky.

**Průběh.** Kladnou hodnotu menší než 90 vypíše v sekundách. Jinak použije celočíselné `(sek + 30) / 60` pro přibližné minuty.

**Vedlejší účinky.** Jen textový výstup. Neměří, nespouští ani nepozastavuje zálohu.

**Chyby a meze.** Nevymýšlí čas při chybějící historii. Nejde o obecný parser všech možných číselných zápisů ani o příslib délky příštího kroku.

**Návaznosti.** `ocekavani` pro dříve načtené doby balení, ověření a přenosu.

**Čas a souběh.** Funkce nemá vlastní zámek; souběh a konfiguraci řeší hlavní tělo skriptu.

**Ruční příklad SERVER-NAS-EX-06 — NOT_EXECUTED.** Syntetických 89 sekund se zobrazí jako 89 s; 90 sekund jako přibližně 2 minuty. Neznámá hodnota zůstane neznámým minulým během.

<a id="symbol-adacd73ca3191eb1"></a>

### `ocekavani`

**Identita:** `SYMBOL-adacd73ca3191eb1`. **Umístění:** `scripts/server/backup-server.sh:372–374`.

```bash
ocekavani() {
```

**Účel.** Před tichou prací vysvětlí krok a délku jeho minulého běhu.

**Vstupy a typy.** `$1` je předchozí počet sekund, `$2` popis kroku. Pro `_doba` používá tolerantní `${1:-}`.

**Výsledek.** Zpráva přes `log`, ne časový výsledek nebo čekání.

**Průběh.** Do vysvětlující zprávy vloží text `_doba` a informaci, že následující krok nevypisuje průběh.

**Vedlejší účinky.** Provozní zpráva. Sama nespouští tar, ověření ani přenos.

**Chyby a meze.** Nemá vlastní ukazatel postupu, časový limit nebo výpočet budoucího dokončení.

**Návaznosti.** Hlavní tělo před `tar_to_gpg`, `verify_archive` a `push_to_nas`.

**Čas a souběh.** Používá předchozí trvání, nikoli změřenou budoucí dobu.

**Ruční příklad SERVER-NAS-EX-07 — NOT_EXECUTED.** Předchozí `tar_seconds` je prázdné. Zpráva vysvětlí krok a neznámou historii; nenahradí ji smyšlenou časovou zárukou.

<a id="symbol-c8a7d8273550049c"></a>

### `_zmer_cil`

**Identita:** `SYMBOL-c8a7d8273550049c`. **Umístění:** `scripts/server/backup-server.sh:398–416`.

```bash
_zmer_cil() {
```

**Účel.** Doplní chybovou zprávu o dostupná metadata cíle a procesu.

**Vstupy a typy.** Povinná cesta `$1`. Používá `stat`, `id` a `findmnt`.

**Výsledek.** Diagnostický text na stdout bez vlastní nové řádky.

**Průběh.** Zkusí zjistit práva a vlastníka, aktuální uživatelské jméno a poslední řádek typu/připojení. Z možností zachová `sec=`. Podle UID 0 volí vysvětlení; nastavení squash exportu výslovně ponechá neznámé.

**Vedlejší účinky.** Čtení metadat, bez změny práv, ACL nebo připojování úložiště.

**Chyby a meze.** Při nedostupném měření vrací náhradní text. Neurčuje jistou opravu na NAS a nepředstírá, že klient vidí jeho celou exportní konfiguraci.

**Návaznosti.** Hlavní chyba vytváření cílové struktury a neúspěšný zápisový probe.

**Čas a souběh.** Okamžitý snímek metadat; nezamyká změny práv mezi měřením a další prací.

**Ruční příklad SERVER-NAS-EX-08 — NOT_EXECUTED.** `stat` nebo `findmnt` nic nezjistí. Text zůstane u neznámého údaje a nedoplní smyšlenou konkrétní hodnotu squash.

<a id="symbol-a3f12d519786805d"></a>

### `fail`

**Identita:** `SYMBOL-a3f12d519786805d`. **Umístění:** `scripts/server/backup-server.sh:418–423`.

```bash
fail() {
```

**Účel.** Ukončí právě tento proces po výslovně rozpoznané chybě.

**Vstupy a typy.** Povinný textový důvod `$1`.

**Výsledek.** Procesový `exit 1`, nikoli běžný návrat k dalšímu příkazu.

**Průběh.** Zaloguje důvod a zavolá `denik_selhani`. Potom provede `exit 1`.

**Vedlejší účinky.** Log a oddělený deník selhání; na EXIT naváže `cleanup`.

**Chyby a meze.** Není to rollback celé sady. Jiné neošetřené ukončení nemusí touto funkcí projít.

**Návaznosti.** Výslovné neúspěšné brány hlavního těla. Některé návraty pomocných funkcí na ni převádí hlavní volající.

**Čas a souběh.** Ukončí tento proces, ne jiný souběžný běh.

**Ruční příklad SERVER-NAS-EX-09 — NOT_EXECUTED.** Brána hypoteticky zjistí nedostupný zdroj. Proces skončí stavem 1; dříve dokončená kopie nebo stará potvrzenka se automaticky neodstraní.

<a id="symbol-2d15839b7d786a3a"></a>

### `cleanup`

**Identita:** `SYMBOL-2d15839b7d786a3a`. **Umístění:** `scripts/server/backup-server.sh:427–431`.

```bash
cleanup() {
```

**Účel.** Při ukončení zkusí odstranit pracovní adresář tohoto běhu.

**Vstupy a typy.** Globální `WORK`; poziční parametry nepoužívá.

**Výsledek.** Nemá vlastní datový výsledek; chybu odstranění potlačuje.

**Průběh.** Neprázdné `WORK`, které je adresářem, zkusí odstranit přes `rm -rf`. Uvnitř funkce není další nezávislé ověření původu cesty.

**Vedlejší účinky.** Odstranění pracovního stromu. Neodstraňuje již přenesené cílové archivy, inventář nebo HA kopie.

**Chyby a meze.** Není obnova předchozího stavu celé sady. Neúspěšný úklid je ignorovaný.

**Návaznosti.** `trap cleanup EXIT` v tomto skriptu.

**Čas a souběh.** Funkce nemá vlastní zámek; souběh a konfiguraci řeší hlavní tělo skriptu.

**Ruční příklad SERVER-NAS-EX-10 — NOT_EXECUTED.** První archiv byl přenesen a další krok selhal. Úklid zkusí odstranit `WORK`; první cílový archiv tím nevrátí zpět.

<a id="symbol-c47afacf25449216"></a>

### `gpg_encrypt`

**Identita:** `SYMBOL-c47afacf25449216`. **Umístění:** `scripts/server/backup-server.sh:545–550`.

```bash
gpg_encrypt() {
```

**Účel.** Provede proudové symetrické šifrování.

**Vstupy a typy.** Poziční argumenty nepoužívá. Čte bajty ze stdin a globální pole `GPG_COMMON`; jeho cestu k souboru hesla popisujeme symbolicky, soubor se zde nečte.

**Výsledek.** Bajty na stdout a stav příkazu `gpg`. Žádná vlastní potvrzenka.

**Průběh.** Volá `gpg` s `GPG_COMMON`, `--cipher-algo AES256`, `--digest-algo SHA512`, `--compress-algo none`, `--s2k-mode 3`, `--s2k-digest-algo SHA512`, `--s2k-count 65011712` a `--symmetric`.

**Vedlejší účinky.** Při skutečném běhu spustí GPG. Sama nepřejmenovává archiv a nepíše `STATUS_FILE`.

**Chyby a meze.** Bez vlastního opakování, zachycení chyby nebo náhradní nešifrované varianty. Návratový stav posuzuje volající. Popis parametrů není nová kryptografická aprobace.

**Návaznosti.** Šifrovací probe na 566, `tar_to_gpg` na 719 a proud Docker volume na 970.

**Čas a souběh.** Žádný vlastní timeout nebo zámek. Běhové vlastnosti GPG se zde nezkoušely.

**Ruční příklad SERVER-NAS-EX-11 — NOT_EXECUTED.** Hypotetický příkaz GPG vrátí nenulový stav. Funkce jej předá volajícímu; sama neopakuje operaci ani nevytvoří úspěšnou potvrzenku. Příklad nepoužívá skutečné heslo.

<a id="symbol-afb206c917f1c6fa"></a>

### `gpg_decrypt`

**Identita:** `SYMBOL-afb206c917f1c6fa`. **Umístění:** `scripts/server/backup-server.sh:551–551`.

```bash
gpg_decrypt() {
```

**Účel.** Předá šifrovaný vstupní proud k dešifrování.

**Vstupy a typy.** Poziční argumenty nepoužívá. Čte bajty ze stdin a globální pole `GPG_COMMON`; jeho cestu k souboru hesla popisujeme symbolicky, soubor se zde nečte.

**Výsledek.** Bajty na stdout a stav příkazu `gpg`. Žádná vlastní potvrzenka.

**Průběh.** Volá `gpg` s `GPG_COMMON` a `--decrypt`. Nečte potom samostatně celý tar ani neporovnává obnovená data.

**Vedlejší účinky.** Při skutečném běhu spustí GPG. Sama nepřejmenovává archiv a nepíše `STATUS_FILE`.

**Chyby a meze.** Bez vlastního opakování, zachycení chyby nebo náhradní nešifrované varianty. Návratový stav posuzuje volající. Popis parametrů není nová kryptografická aprobace.

**Návaznosti.** Dešifrovací probe na 570 a `verify_archive` na 770 a 786.

**Čas a souběh.** Žádný vlastní timeout nebo zámek. Běhové vlastnosti GPG se zde nezkoušely.

**Ruční příklad SERVER-NAS-EX-12 — NOT_EXECUTED.** Hypotetický příkaz GPG vrátí nenulový stav. Funkce jej předá volajícímu; sama neopakuje operaci ani nevytvoří úspěšnou potvrzenku. Příklad nepoužívá skutečné heslo.

<a id="symbol-a48023e34b06b4ca"></a>

### `tar_to_gpg`

**Identita:** `SYMBOL-a48023e34b06b4ca`. **Umístění:** `scripts/server/backup-server.sh:711–759`.

```bash
tar_to_gpg() {
```

**Účel.** Spojí archivaci se šifrováním a rozliší vlastní návratové větve.

**Vstupy a typy.** `$1` je výstupní soubor, `$2` popis a zbývající argumenty se předají taru. Používá `WORK`, `TAR_WARNINGS` a `gpg_encrypt`.

**Výsledek.** 0 pro tar 0 nebo 1 spolu s GPG 0; 20 při neúspěchu GPG; 21 při jiném tar kódu. Ještě nejde o ověřenou konečnou zálohu.

**Průběh.** Připraví `tar.err`, provede `set +e` a pipeline taru do `gpg_encrypt`. Hned uloží `PIPESTATUS` a provede `set -e`. `pipefail` zde nevypíná. Nejdřív zkontroluje GPG. Při tar 1 přičte počet řádků chyby do `TAR_WARNINGS` a vypíše nejvýše deset řádků. Tvrdý neúspěch vede k pokusu smazat výstup.

**Vedlejší účinky.** Zápis archivu a `tar.err`, změna čítače varování i nastavení `errexit` a provozní zprávy.

**Chyby a meze.** Tar 1 může znamenat měněný a nekonzistentní člen. Zpráva označená jako výstup GPG čte `tar.err`, který zachycuje stderr taru. Jde o ošetřené návratové větve, nikoli obecný zachytávač všech chyb.

**Návaznosti.** Hlavní archivace stromu Dockeru na 922. Volumes používají vlastní podobnou pipeline, ne tuto funkci.

**Čas a souběh.** Bez vlastního timeoutu nebo zámku. Sdílený `WORK/tar.err` předpokládá sekvenčního volajícího.

**Ruční příklad SERVER-NAS-EX-13 — NOT_EXECUTED.** Tar hypoteticky vrátí 1 a GPG 0: funkce vrátí 0 s varováním. Při neúspěchu GPG vrátí 20 a zkusí odstranit výstup; nepřejde na nešifrovanou variantu.

<a id="symbol-0ac06548f87dc9c1"></a>

### `verify_archive`

**Identita:** `SYMBOL-0ac06548f87dc9c1`. **Umístění:** `scripts/server/backup-server.sh:762–799`.

```bash
verify_archive() {
```

**Účel.** Provede rychlou kontrolu prefixu, nebo plné přečtení dešifrovaného tar proudu.

**Vstupy a typy.** `$1` je cesta. Volitelný `$2` má výchozí `VERIFY_LOCAL`; jen přesné `quick` vybere rychlou větev. Používá `WORK`.

**Výsledek.** Návrat 0 nebo 1. Neobnovuje soubory do cílového serveru ani data do DB.

**Průběh.** Odmítne prázdný soubor. Rychlá větev čte přes `head` nanejvýš 1 MiB dešifrovaného začátku, nevyhodnotí stav pipeline a požaduje neprázdný prefix se značkou gzip `1f8b`. Plná větev zachytí oba stavy `gpg_decrypt` a `tar -tz` a požaduje oba nulové. Dočasně použije `set +e`, potom `set -e`.

**Vedlejší účinky.** Čtení archivu, GPG a pomocné nástroje, soubory pod `WORK` a zprávy. `STATUS_FILE` nepíše.

**Chyby a meze.** Rychlá větev nemusí odhalit chybu ve zbytku nebo pozdější chybu dešifrování. Plné čtení seznamu taru není obnova nebo důkaz konzistentní živé DB. Neznámý režim nemá vlastní validační chybu a jde do plné větve.

**Návaznosti.** Hlavní archiv na 933 a jednotlivé archivy Docker volumes na 994.

**Čas a souběh.** Bez vlastního timeoutu; pomocné soubory pod `WORK` předpokládají sekvenční volání.

**Ruční příklad SERVER-NAS-EX-14 — NOT_EXECUTED.** Dešifrovaný prefix má značku gzip, ale zbytek je poškozený. Rychlá větev jej nemusí odhalit. Ani úspěšné plné přečtení by nebylo obnovenou databází.

<a id="symbol-9d7b8bb4a0a0f1df"></a>

### `push_to_nas`

**Identita:** `SYMBOL-9d7b8bb4a0a0f1df`. **Umístění:** `scripts/server/backup-server.sh:810–845`.

```bash
push_to_nas() {
```

**Účel.** Přenese jeden připravený archiv přes dočasné jméno do zvoleného cíle.

**Vstupy a typy.** `$1` je zdroj, `$2` cílový adresář. Používá `VERIFY_DEST_SHA256`. Cíl je podle hlavního režimu místní nebo síťový.

**Výsledek.** 0 po úspěšném přejmenování, jinak 1 po třech pokusech. Velikost se nevrací přes stdout.

**Průběh.** Změří zdrojovou velikost. Nejvýše třikrát použije `rsync -t` do skrytého `.part` jména, zkusí `sync` a porovná velikost. Při příznaku 1 porovná také SHA-256. Potom provede `mv -f`. Po každém neúspěšném pokusu čeká 30 s, také po třetím. Na konci zkusí úklid části.

**Vedlejší účinky.** Kopie, kontrolní čtení, případný přepis cíle, přejmenování, úklid, zprávy a čekání.

**Chyby a meze.** Nemá vlastní timeout rsync, vynechání již existující finální kopie ani společnou atomickou transakci celé sady. Zdroj nezamyká a kontroly nezaručují význam obsahu DB.

**Návaznosti.** Hlavní archiv na 938 a Docker volumes na 995. Historický název neznamená vždy přenos na NAS.

**Čas a souběh.** Tři řízené pokusy neomezují celkovou dobu samotného rsync. Part jméno se může střetnout bez účinného vnějšího zámku.

**Ruční příklad SERVER-NAS-EX-15 — NOT_EXECUTED.** První přenos hypoteticky selže, druhý projde požadovanými kontrolami. Funkce přejmenuje část a vrátí 0. Při třech neúspěších zkusí úklid a vrátí 1; celou dřívější sadu tím nevrací.

## `scripts/backup-to-nas.sh`

[`log`](#symbol-f64c909bb22517a9) · [`_json_text`](#symbol-c80fdd953a2141a2) · [`_denik_zapis`](#symbol-c9e088b9ee14fc23) · [`denik_selhani`](#symbol-d97fd78ea38f19f9) · [`denik_uspech`](#symbol-4077384963d1b5b7) · [`_zmer_cil`](#symbol-9b82219aa768e86c) · [`fail`](#symbol-ea9347f416853dd6) · [`newest`](#symbol-48ca3fa27ef72853) · [`stamp_epoch_from_name`](#symbol-657d8d6207620bd4) · [`copy_one`](#symbol-00ffd8e2df380db4)

<a id="symbol-f64c909bb22517a9"></a>

### `log`

**Identita:** `SYMBOL-f64c909bb22517a9`. **Umístění:** `scripts/backup-to-nas.sh:142–150`.

```bash
log() {
```

**Účel.** Vypíše jednu časově označenou provozní zprávu a zkusí ji připojit do souboru logu.

**Vstupy a typy.** Povinný poziční řetězec `$1` a globální cesta `LOG`. Datum a čas získá příkazem `date`.

**Výsledek.** Zpráva na stderr a výslovný návrat 0.

**Průběh.** Při zapisovatelném logu použije `echo` s `tee`. Jestliže tento zápis selže, vypíše řádek znovu na stderr. Při nezapisovatelném logu použije rovnou stderr.

**Vedlejší účinky.** Výstupní zpráva a případné připsání do souboru. Funkce nezapisuje potvrzenku zálohy.

**Chyby a meze.** Nedostupný soubor logu nemá zablokovat práci. Chybějící `$1` však pod `nounset` není podporovaný vstup; ani selhání všech výstupních proudů není obecně vyloučeno.

**Návaznosti.** Hlavní tělo a další pomocné funkce tohoto skriptu.

**Čas a souběh.** Čas zprávy se zjišťuje při každém volání v místním pásmu procesu. Záznam není společnou transakcí s kopírováním.

**Ruční příklad SERVER-NAS-EX-16 — NOT_EXECUTED.** Soubor `LOG` je hypoteticky nezapisovatelný, ale výstupní proud funguje. Zpráva se přesto vypíše; sama nepotvrzuje úspěšnou zálohu.

<a id="symbol-c80fdd953a2141a2"></a>

### `_json_text`

**Identita:** `SYMBOL-c80fdd953a2141a2`. **Umístění:** `scripts/backup-to-nas.sh:171–174`.

```bash
_json_text() {
```

**Účel.** Připraví důvod chyby pro vložení do jedné JSON řetězcové hodnoty.

**Vstupy a typy.** Povinný řetězec `$1`; žádný souborový vstup.

**Výsledek.** Upravený text na stdout bez přidaného konce řádku; návratový stav pipeline.

**Průběh.** Přes `tr` odstraní řídicí bajty 0–31. Přes `sed` escapuje zpětná lomítka a dvojité uvozovky. Nevytváří celý JSON objekt.

**Vedlejší účinky.** Pouze proudový převod textu; deník ještě nezapisuje.

**Chyby a meze.** Chybějící argument a selhání nástrojů nemají vlastní náhradní větev. Odstranění nového řádku spojí sousední text bez mezery.

**Návaznosti.** `_denik_zapis` téhož skriptu.

**Čas a souběh.** Funkce nemá vlastní zámek; souběh a konfiguraci řeší hlavní tělo skriptu.

**Ruční příklad SERVER-NAS-EX-17 — NOT_EXECUTED.** Syntetický text A, nový řádek, B dává AB. Žádný soubor deníku tím ještě nevzniká.

<a id="symbol-c9e088b9ee14fc23"></a>

### `_denik_zapis`

**Identita:** `SYMBOL-c9e088b9ee14fc23`. **Umístění:** `scripts/backup-to-nas.sh:176–194`.

```bash
_denik_zapis() {
```

**Účel.** Pokusí se přepsat oddělený deník výsledku, aniž by chyba jeho zápisu měla zneplatnit hlavní práci.

**Vstupy a typy.** Tři povinné řetězce: `$1` je klíč časové značky, `$2` počet a `$3` důvod. Používá globální `FAIL_FILE`.

**Výsledek.** Po vlastním zpracování chyby zápisu výslovně vrací 0. Nevrací celý JSON přes stdout.

**Průběh.** Připraví důvod přes `_json_text`. V subshellu přímo přepíše JSON s časem UTC, položkami `consecutive`, `last_error` a jménem skriptu. Neúspěch přesměrování hlásí přes `log`. Následuje pokus o `chmod 644` nad deníkem.

**Vedlejší účinky.** Může přepsat `FAIL_FILE`; nepoužívá `.tmp` s přejmenováním a nemění `STATUS_FILE`. Práva deníku navíc zkusí změnit.

**Chyby a meze.** Escapuje pouze důvod. Klíč a počet nejsou obecně validované; interní volající dodávají pevné klíče a vypočtené počty. Při chybě může zůstat starý nebo částečný soubor.

**Návaznosti.** `denik_selhani` a `denik_uspech`.

**Čas a souběh.** Čas UTC vzniká při zápisu. Neexistuje vlastní atomická transakce mezi čtením předchozího čítače a novým zápisem.

**Ruční příklad SERVER-NAS-EX-18 — NOT_EXECUTED.** Cíl deníku je hypoteticky nezapisovatelný. Funkce zkusí poznámku a vrátí 0; nevzniká tím nový platný deník ani úspěšná potvrzenka zálohy.

<a id="symbol-d97fd78ea38f19f9"></a>

### `denik_selhani`

**Identita:** `SYMBOL-d97fd78ea38f19f9`. **Umístění:** `scripts/backup-to-nas.sh:196–203`.

```bash
denik_selhani() {
```

**Účel.** Zvýší evidovaný počet po sobě ohlášených selhání.

**Vstupy a typy.** Povinný důvod `$1`; předchozí `FAIL_FILE`, pokud je čitelný.

**Výsledek.** Výsledek `_denik_zapis`, který po běžném zpracování chyby zápisu vrací 0. Počet se nevrací přes stdout.

**Průběh.** Pomocí `sed` a `head` vezme první textovou shodu `consecutive`. Prázdný nebo nedigitový výsledek nahradí nulou. Přičte 1 a předá nový počet spolu s `failed_at`.

**Vedlejší účinky.** Čtení předchozího deníku a pokus o jeho přepsání. Úspěšnou potvrzenku nepíše.

**Chyby a meze.** Textové hledání není plný parser JSON. Čítač neobsahuje automaticky všechny neošetřené konce skriptu a nemá vlastní ochranu proti souběžnému přepsání.

**Návaznosti.** `fail` téhož skriptu.

**Čas a souběh.** Funkce nemá vlastní zámek; souběh a konfiguraci řeší hlavní tělo skriptu.

**Ruční příklad SERVER-NAS-EX-19 — NOT_EXECUTED.** Předchozí text nemá rozpoznatelný číselný `consecutive`. Při dostupném zápisu se předá počet 1; neznamená to důkaz první skutečné poruchy v celé historii.

<a id="symbol-4077384963d1b5b7"></a>

### `denik_uspech`

**Identita:** `SYMBOL-4077384963d1b5b7`. **Umístění:** `scripts/backup-to-nas.sh:205–205`.

```bash
denik_uspech() {
```

**Účel.** Po dokončení hlavní práce zkusí vynulovat oddělený deník selhání.

**Vstupy a typy.** Nepoužívá poziční parametry. Přes `_denik_zapis` pracuje s `FAIL_FILE`.

**Výsledek.** Výsledek jediného volání `_denik_zapis` s hodnotami `ok_at`, 0 a prázdným důvodem.

**Průběh.** Pouze deleguje zápis. Archivy, kopie ani čerstvost tím znovu nekontroluje.

**Vedlejší účinky.** Pokus o přepsání deníku; nikoli zápis `STATUS_FILE`.

**Chyby a meze.** Chyba deníku má zůstat nezávažná pro dokončenou kopii. Hlavní tělo funkci volá i tehdy, když předtím selhal vlastní zápis úspěšné potvrzenky.

**Návaznosti.** Úspěšný závěr hlavního těla po kopírování a retenci.

**Čas a souběh.** Funkce nemá vlastní zámek; souběh a konfiguraci řeší hlavní tělo skriptu.

**Ruční příklad SERVER-NAS-EX-20 — NOT_EXECUTED.** Kopie je dokončená, ale `STATUS_FILE` nelze zapsat. Funkce přesto zkusí `ok_at` s počtem 0; tím chybějící úspěšná potvrzenka nevznikne.

<a id="symbol-9b82219aa768e86c"></a>

### `_zmer_cil`

**Identita:** `SYMBOL-9b82219aa768e86c`. **Umístění:** `scripts/backup-to-nas.sh:228–246`.

```bash
_zmer_cil() {
```

**Účel.** Doplní chybovou zprávu o dostupná metadata cíle a procesu.

**Vstupy a typy.** Povinná cesta `$1`. Používá `stat`, `id` a `findmnt`.

**Výsledek.** Diagnostický text na stdout bez vlastní nové řádky.

**Průběh.** Zkusí zjistit práva a vlastníka, aktuální uživatelské jméno a poslední řádek typu/připojení. Z možností zachová `sec=`. Podle UID 0 volí vysvětlení; nastavení squash exportu výslovně ponechá neznámé.

**Vedlejší účinky.** Čtení metadat, bez změny práv, ACL nebo připojování úložiště.

**Chyby a meze.** Při nedostupném měření vrací náhradní text. Neurčuje jistou opravu na NAS a nepředstírá, že klient vidí jeho celou exportní konfiguraci.

**Návaznosti.** Hlavní chyba vytváření cílové struktury.

**Čas a souběh.** Okamžitý snímek metadat; nezamyká změny práv mezi měřením a další prací.

**Ruční příklad SERVER-NAS-EX-21 — NOT_EXECUTED.** `stat` nebo `findmnt` nic nezjistí. Text zůstane u neznámého údaje a nedoplní smyšlenou konkrétní hodnotu squash.

<a id="symbol-ea9347f416853dd6"></a>

### `fail`

**Identita:** `SYMBOL-ea9347f416853dd6`. **Umístění:** `scripts/backup-to-nas.sh:248–248`.

```bash
fail() {
```

**Účel.** Ukončí právě tento proces po výslovně rozpoznané chybě.

**Vstupy a typy.** Povinný textový důvod `$1`.

**Výsledek.** Procesový `exit 1`, nikoli běžný návrat k dalšímu příkazu.

**Průběh.** Zaloguje důvod a zavolá `denik_selhani`. Potom provede `exit 1`.

**Vedlejší účinky.** Log a oddělený deník selhání. Předchozí kopie nevrací zpět.

**Chyby a meze.** Není to rollback celé sady. Jiné neošetřené ukončení nemusí touto funkcí projít.

**Návaznosti.** Výslovné neúspěšné brány hlavního těla. Některé návraty pomocných funkcí na ni převádí hlavní volající.

**Čas a souběh.** Ukončí tento proces, ne jiný souběžný běh.

**Ruční příklad SERVER-NAS-EX-22 — NOT_EXECUTED.** Brána hypoteticky zjistí nedostupný zdroj. Proces skončí stavem 1; dříve dokončená kopie nebo stará potvrzenka se automaticky neodstraní.

<a id="symbol-48ca3fa27ef72853"></a>

### `newest`

**Identita:** `SYMBOL-48ca3fa27ef72853`. **Umístění:** `scripts/backup-to-nas.sh:329–332`.

```bash
newest() {
```

**Účel.** Vybere poslední položku seřazenou podle jména pro zdrojový vzor.

**Vstupy a typy.** Povinný řetězec `$1` s globem a globální `SRC_DIR`. Volající používají pevné interní vzory.

**Výsledek.** Cesta na stdout nebo prázdný výstup; neúspěch pipeline potlačí `|| true`.

**Průběh.** Použije `ls -1`, řazení s `LC_ALL=C` a `tail -n 1`. Mtime a kompletnost sady neposuzuje.

**Vedlejší účinky.** Výpis zdrojového adresáře, bez kopie či mazání.

**Chyby a meze.** Prázdno může být také chyba přístupu. Řádkový formát není obecný NUL-safe protokol pro libovolná jména.

**Návaznosti.** Výběr značky na 367, novějšího DB souboru na 413 a legacy výběry na 419–421.

**Čas a souběh.** Funkce nemá vlastní zámek; souběh a konfiguraci řeší hlavní tělo skriptu.

**Ruční příklad SERVER-NAS-EX-23 — NOT_EXECUTED.** Dva syntetické timestamp názvy mají opačné mtime. Výběr určuje jméno, nikoli novější mtime; žádná úplná sada tím ještě není potvrzená.

<a id="symbol-657d8d6207620bd4"></a>

### `stamp_epoch_from_name`

**Identita:** `SYMBOL-657d8d6207620bd4`. **Umístění:** `scripts/backup-to-nas.sh:337–343`.

```bash
stamp_epoch_from_name() {
```

**Účel.** Zkusí převést první datové razítko z názvu na epochové sekundy.

**Vstupy a typy.** Povinná cesta `$1`. Používá její basename a časové pásmo procesu.

**Výsledek.** Text epochových sekund, nebo nenulový návrat při chybě.

**Průběh.** Vybere první podřetězec osmi číslic, podtržítka a šesti číslic. Pomocí substringů složí datum a čas a předá je `date -d` s výstupem `%s`. Nevyžaduje shodu celého prefixu názvu.

**Vedlejší účinky.** Textový převod přes externí nástroje, bez čtení archivu nebo zápisu.

**Chyby a meze.** Nejde o úplnou validaci jména sady. Kalendářní převod a odmítnutí data provádí `date`; neplatný výsledek odmítne hlavní volající.

**Návaznosti.** Brána stáří zdroje na 439, nikoli cílová mtime brána trezoru.

**Čas a souběh.** Pásmo se zde nepřepíná na UTC. Funkce sama neporovnává výsledek s aktuálním časem.

**Ruční příklad SERVER-NAS-EX-24 — NOT_EXECUTED.** Syntetický název `demo_20261105_030000.sql.gz` obsahuje hledaný podřetězec. Funkce jej zkusí převést i bez standardního prefixu, ale sama nepřidělí verdikt čerstvosti.

<a id="symbol-00ffd8e2df380db4"></a>

### `copy_one`

**Identita:** `SYMBOL-00ffd8e2df380db4`. **Umístění:** `scripts/backup-to-nas.sh:477–543`.

```bash
copy_one() {
```

**Účel.** Ověří nebo zkopíruje jeden gzipový soubor vybrané sady do cíle NAS.

**Vstupy a typy.** Povinná cesta `$1`; globální `NAS_DIR`, `VERIFY_SHA256`, `COPIED`, `SKIPPED` a `LAST_SIZE`.

**Výsledek.** 0 nebo 1 a globální `LAST_SIZE`. Při úspěchu zvýší `COPIED` nebo `SKIPPED`; velikost neposílá na stdout.

**Průběh.** Existující cíl shodné velikosti a platného gzip přeskočí před SHA-256 větví, i při zapnutém příznaku. Jinak provede `cp` do `.part`, zkusí `sync`, kontroluje velikost a gzip a podmíněně hash při příznaku 1 a dostupném nástroji. Po `mv -f` nastaví výsledek a čítač.

**Vedlejší účinky.** Čtení a zápis souborů, přejmenování nebo přepis cíle, úklid části a změna čítačů.

**Chyby a meze.** Ošetřené chyby kopie, velikosti, gzipu, hashe či přejmenování vedou k návratu 1. Nemá vlastní opakování nebo vrácení celé sady. Přeskočení nedokládá bajtovou shodu se zdrojem. Povinné položky hlavní volající převádí na `fail`, metriku pouze na varování.

**Návaznosti.** DB na 545, uploads na 547, volitelný model na 551, ledger na 562 a provozní metrika na 572.

**Čas a souběh.** Part jméno je sdílené pro basename zdroje. Funkce nemá zámek; její globální výsledky vyžadují přímé volání v hlavním shellu místo command substitution.

**Ruční příklad SERVER-NAS-EX-25 — NOT_EXECUTED.** Existující cíl má hypoteticky stejnou velikost a platný gzip, ale odlišný obsah. I s `VERIFY_SHA256=1` se použije přeskočení bez nového porovnání hashe a zvýší se `SKIPPED`. Nejde o vykonaný incident.

## `scripts/nas/pull-from-server.sh`

[`log`](#symbol-de2282e5b6c29d64) · [`finish`](#symbol-e8c9084973afbe9c) · [`fail`](#symbol-c2ffc308954b5cc3)

<a id="symbol-de2282e5b6c29d64"></a>

### `log`

**Identita:** `SYMBOL-de2282e5b6c29d64`. **Umístění:** `scripts/nas/pull-from-server.sh:197–201`.

```bash
log() {
```

**Účel.** Vypíše jednu časově označenou provozní zprávu a zkusí ji připojit do souboru logu.

**Vstupy a typy.** Povinný poziční řetězec `$1` a globální cesta `LOG`. Datum a čas získá příkazem `date`.

**Výsledek.** Zpráva na stdout; návratový stav posledního `printf`. Zdroj zde nemá samostatné `return 0`.

**Průběh.** Zápis do souboru je pokus s potlačenou chybou. Potom zprávu vypíše na stdout.

**Vedlejší účinky.** Výstupní zpráva a případné připsání do souboru. Funkce nezapisuje potvrzenku zálohy.

**Chyby a meze.** Nedostupný soubor logu nemá zablokovat práci. Chybějící `$1` však pod `nounset` není podporovaný vstup; ani selhání všech výstupních proudů není obecně vyloučeno.

**Návaznosti.** Hlavní tělo a další pomocné funkce tohoto skriptu. U NAS také obsluha ukončení `finish`.

**Čas a souběh.** Čas zprávy se zjišťuje při každém volání v místním pásmu procesu. Záznam není společnou transakcí s kopírováním.

**Ruční příklad SERVER-NAS-EX-26 — NOT_EXECUTED.** Soubor `LOG` je hypoteticky nezapisovatelný, ale výstupní proud funguje. Zpráva se přesto vypíše; sama nepotvrzuje úspěšnou zálohu.

<a id="symbol-e8c9084973afbe9c"></a>

### `finish`

**Identita:** `SYMBOL-e8c9084973afbe9c`. **Umístění:** `scripts/nas/pull-from-server.sh:207–216`.

```bash
finish() {
```

**Účel.** Při EXIT zkusí ohlásit závěrečný stav tohoto procesu externím pingem.

**Vstupy a typy.** Nepoužívá poziční parametry. Čte globální `FAILED`, `PING_URL` a `CURL`.

**Výsledek.** Návratový stav obsluhy ukončení; nikoli potvrzenka JSON, checksum nebo protokol obnovy.

**Průběh.** Při neprázdné URL a spustitelném CURL zvolí pro `FAILED=0` úspěšnou URL, jinak příponu `/fail`. Použije `-m 10` a `--retry 3`.

**Vedlejší účinky.** Při skutečném běhu může kontaktovat nastavenou síťovou službu. Tento přezkum ji nekontaktoval.

**Chyby a meze.** Chybu úspěšného pingu jen ohlásí; chybu pingu selhání potlačuje. Obsazený zámek handler odregistruje. Funkce sama neopakuje zálohu nebo neopravuje data.

**Návaznosti.** `trap finish EXIT`; `FAILED=0` nastaví až úspěšný konec hlavního těla. Historická pull varianta tím není doporučená k provozu.

**Čas a souběh.** Jednotlivé síťové volání má limit 10 s a nastavené opakování curl. Není to časová mez celého skriptu nebo společný zámek.

**Ruční příklad SERVER-NAS-EX-27 — NOT_EXECUTED.** Hypoteticky zůstalo `FAILED=1` a síťový nástroj je dostupný: EXIT zkusí `/fail`. Při obsazeném zámku však tento běh handler odregistruje a neposílá žádný ping.

<a id="symbol-c2ffc308954b5cc3"></a>

### `fail`

**Identita:** `SYMBOL-c2ffc308954b5cc3`. **Umístění:** `scripts/nas/pull-from-server.sh:219–219`.

```bash
fail() {
```

**Účel.** Ukončí právě tento proces po výslovně rozpoznané chybě.

**Vstupy a typy.** Povinný textový důvod `$1`.

**Výsledek.** Procesový `exit 1`, nikoli běžný návrat k dalšímu příkazu.

**Průběh.** Zaloguje důvod. Potom provede `exit 1`.

**Vedlejší účinky.** Log a obsluha ukončení `finish`. Nezapisuje samostatný JSON deník ani úspěšnou potvrzenku.

**Chyby a meze.** Není to rollback celé sady. Jiné neošetřené ukončení nemusí touto funkcí projít.

**Návaznosti.** Výslovné neúspěšné brány hlavního těla. Některé návraty pomocných funkcí na ni převádí hlavní volající.

**Čas a souběh.** Ukončí tento proces, ne jiný souběžný běh.

**Ruční příklad SERVER-NAS-EX-28 — NOT_EXECUTED.** Brána hypoteticky zjistí nedostupný zdroj. Proces skončí stavem 1; dříve dokončená kopie nebo stará potvrzenka se automaticky neodstraní.

## `scripts/nas/vault-sync.sh`

[`log`](#symbol-3f843b5aaa476a9e) · [`finish`](#symbol-503d9b7dfc3703c5) · [`fail`](#symbol-db73544f81c7deb5)

<a id="symbol-3f843b5aaa476a9e"></a>

### `log`

**Identita:** `SYMBOL-3f843b5aaa476a9e`. **Umístění:** `scripts/nas/vault-sync.sh:167–171`.

```bash
log() {
```

**Účel.** Vypíše jednu časově označenou provozní zprávu a zkusí ji připojit do souboru logu.

**Vstupy a typy.** Povinný poziční řetězec `$1` a globální cesta `LOG`. Datum a čas získá příkazem `date`.

**Výsledek.** Zpráva na stdout; návratový stav posledního `printf`. Zdroj zde nemá samostatné `return 0`.

**Průběh.** Zápis do souboru je pokus s potlačenou chybou. Potom zprávu vypíše na stdout.

**Vedlejší účinky.** Výstupní zpráva a případné připsání do souboru. Funkce nezapisuje potvrzenku zálohy.

**Chyby a meze.** Nedostupný soubor logu nemá zablokovat práci. Chybějící `$1` však pod `nounset` není podporovaný vstup; ani selhání všech výstupních proudů není obecně vyloučeno.

**Návaznosti.** Hlavní tělo a další pomocné funkce tohoto skriptu. U NAS také obsluha ukončení `finish`.

**Čas a souběh.** Čas zprávy se zjišťuje při každém volání v místním pásmu procesu. Záznam není společnou transakcí s kopírováním.

**Ruční příklad SERVER-NAS-EX-29 — NOT_EXECUTED.** Soubor `LOG` je hypoteticky nezapisovatelný, ale výstupní proud funguje. Zpráva se přesto vypíše; sama nepotvrzuje úspěšnou zálohu.

<a id="symbol-503d9b7dfc3703c5"></a>

### `finish`

**Identita:** `SYMBOL-503d9b7dfc3703c5`. **Umístění:** `scripts/nas/vault-sync.sh:177–186`.

```bash
finish() {
```

**Účel.** Při EXIT zkusí ohlásit závěrečný stav tohoto procesu externím pingem.

**Vstupy a typy.** Nepoužívá poziční parametry. Čte globální `FAILED`, `PING_URL` a `CURL`.

**Výsledek.** Návratový stav obsluhy ukončení; nikoli potvrzenka JSON, checksum nebo protokol obnovy.

**Průběh.** Při neprázdné URL a spustitelném CURL zvolí pro `FAILED=0` úspěšnou URL, jinak příponu `/fail`. Použije `-m 10` a `--retry 3`.

**Vedlejší účinky.** Při skutečném běhu může kontaktovat nastavenou síťovou službu. Tento přezkum ji nekontaktoval.

**Chyby a meze.** Chybu úspěšného pingu jen ohlásí; chybu pingu selhání potlačuje. Obsazený zámek handler odregistruje. Funkce sama neopakuje zálohu nebo neopravuje data.

**Návaznosti.** `trap finish EXIT`; `FAILED=0` nastaví až úspěšný konec hlavního těla.

**Čas a souběh.** Jednotlivé síťové volání má limit 10 s a nastavené opakování curl. Není to časová mez celého skriptu nebo společný zámek.

**Ruční příklad SERVER-NAS-EX-30 — NOT_EXECUTED.** Vlastní hlavní brány hypoteticky nastavily `FAILED=0`, ale úspěšný ping selže. Obsluha jen ohlásí problém; není to nová kontrola všech archivů nebo důkaz jejich obnovy.

<a id="symbol-db73544f81c7deb5"></a>

### `fail`

**Identita:** `SYMBOL-db73544f81c7deb5`. **Umístění:** `scripts/nas/vault-sync.sh:189–189`.

```bash
fail() {
```

**Účel.** Ukončí právě tento proces po výslovně rozpoznané chybě.

**Vstupy a typy.** Povinný textový důvod `$1`.

**Výsledek.** Procesový `exit 1`, nikoli běžný návrat k dalšímu příkazu.

**Průběh.** Zaloguje důvod. Potom provede `exit 1`.

**Vedlejší účinky.** Log a obsluha ukončení `finish`. Nezapisuje samostatný JSON deník ani úspěšnou potvrzenku.

**Chyby a meze.** Není to rollback celé sady. Jiné neošetřené ukončení nemusí touto funkcí projít.

**Návaznosti.** Výslovné neúspěšné brány hlavního těla. Některé návraty pomocných funkcí na ni převádí hlavní volající.

**Čas a souběh.** Ukončí tento proces, ne jiný souběžný běh.

**Ruční příklad SERVER-NAS-EX-31 — NOT_EXECUTED.** Brána hypoteticky zjistí nedostupný zdroj. Proces skončí stavem 1; dříve dokončená kopie nebo stará potvrzenka se automaticky neodstraní.

## Návaznost na provozní přejímku

Zamčení, volba sady, čerstvost, kopie, retence, potvrzenka a obnova jsou různé fáze. [Technický výklad](../../technika/server-nas-zalohy.md) je propojuje a samostatně popisuje [pravidlo trezoru](../../technika/server-nas-zalohy.md#calc-nas-vault-freshness-retention). Žádný návrat 0 nebo výpis taru se zde nevydává za obnovenou databázi a funkční kompletní server.
