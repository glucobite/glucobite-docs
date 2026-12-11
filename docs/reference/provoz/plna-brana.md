# Reference plné a noční testovací brány

[Reference](../README.md) · [Provozní výklad](../../provoz/plna-brana.md)

Vlastník: vývoj / provoz. Platnost dle [matice vydání](../../zmeny/vydani.md). Všechny vlastní funkce a hlavní úseky dvou Bash skriptů plus jedna vložená podmínka G5 v deploy. 72 izolovaných kontrol, nikoli skutečný serverový test nebo nasazení.

## Modul `docker/run-full-gate.sh`

<a id="symbol-3c387e96167eec52"></a>
### `main.inicializace`

**ID:** `SYMBOL-3c387e96167eec52` · **Umístění:** `docker/run-full-gate.sh:71`

```bash
set -euo pipefail; source common; parse argv
```

Načte společnou přípravu a určí plný běh nebo pouze sběr.

**Vstupy, výsledek, účinky a meze:** Implicitně argv a umístění skriptu. Nastaví počet kroků 8, sourcuje _brana-spolecne.sh, default REZIM=plna/ZNOVU=0. --jen-sber mění režim, --znovu ruší přeskočení přes potvrzenku, neznámá volba exit2. Obě známé volby lze kombinovat. Původní společná knihovna určuje kořen repa a kontejnery; v izolovaném ověření měla výslovnou náhradu bez skutečných účinků.

**Souvislosti:** [Průchod bránou a význam výsledků](../../provoz/plna-brana.md), [zdraví serveru](../../provoz/zdravi-serveru.md), [vývoj](../../vyvoj/README.md).

<a id="symbol-5b8b23f2c78dd630"></a>
### `main.zamek`

**ID:** `SYMBOL-5b8b23f2c78dd630` · **Umístění:** `docker/run-full-gate.sh:105`

```bash
GB_LOCK_DIR; inherited fd9; flock -n 9
```

Před přípravou nebo použitím potvrzenky zabrání známému souběhu plných sad.

**Vstupy, výsledek, účinky a meze:** Zkusí GB_LOCK_DIR/full-gate.lock, jinak TMPDIR s UID. Je-li flock dostupný a soubor zapisovatelný, znovu použije fd9 pouze při existenci /proc/self/fd/9 a totožnosti -ef; jinak otevře fd9 pro čtení. Neúspěšné neblokující flock vrátí značku @@SADA@@ZAMEK a exit 4. Chybějící flock/nepoužitelný soubor jen vypíše varování a pokračuje bez zámku. Nemá čekání ani retry. Test kontroloval rozhodovací větve s náhradním flock, nikoli Linux kernel či dědění fd.

**Souvislosti:** [Průchod bránou a význam výsledků](../../provoz/plna-brana.md), [zdraví serveru](../../provoz/zdravi-serveru.md), [vývoj](../../vyvoj/README.md).

<a id="symbol-05d4847e73fbe789"></a>
### `main.pouziti_potvrzenky`

**ID:** `SYMBOL-05d4847e73fbe789` · **Umístění:** `docker/run-full-gate.sh:133`

```bash
git rev-parse HEAD; grep commit, zelena, rezim
```

Rozhodne, zda lze převzít dříve uložený zelený výsledek pro tentýž commit.

**Vstupy, výsledek, účinky a meze:** Pro plna a ZNOVU=0 a existující soubor vyžaduje tři doslovné grep shody: celý commit, zelena true, rezim plna. Není JSON parser ani časová expirace, neověřuje hash pracovních změn. Při shodě vypíše obsah a zelenou značku, exit 0 bez přípravy/testů. Chybný JSON s fragmenty může projít; odlišné formátování může vyvolat nový běh. Zámek se zkouší již před touto větví.

**Souvislosti:** [Průchod bránou a význam výsledků](../../provoz/plna-brana.md), [zdraví serveru](../../provoz/zdravi-serveru.md), [vývoj](../../vyvoj/README.md).

<a id="symbol-2dced41b821cad9b"></a>
### `main.priprava`

**ID:** `SYMBOL-2dced41b821cad9b` · **Umístění:** `docker/run-full-gate.sh:168`

```bash
brana_zaloz_testdb; packages; copy; freshness; runtime_dependencies; safety; brana_env
```

Předá přípravu prostředí společné knihovně v pevném pořadí.

**Vstupy, výsledek, účinky a meze:** Volá založení test DB, doplnění vývojových balíků, kopii HEAD, kontrolu čerstvosti, doplnění běhových požadavků do dočasné složky a poštovní/úložné pojistky, pak získá text prostředí ENVP. Skutečné helpery mají zápisy do serverového prostředí; při tvorbě dokumentace se nespouštěly. Chyba/exit helperu zastavuje další postup. Konkrétní testy se volají až po přípravě; není to read-only serverový příkaz.

**Souvislosti:** [Průchod bránou a význam výsledků](../../provoz/plna-brana.md), [zdraví serveru](../../provoz/zdravi-serveru.md), [vývoj](../../vyvoj/README.md).

<a id="symbol-801b4070a97ffe44"></a>
### `_pytest`

**ID:** `SYMBOL-801b4070a97ffe44` · **Umístění:** `docker/run-full-gate.sh:191`

```bash
_pytest() # pytest argument string
```

Spustí pytest v kopii backendu uvnitř aplikačního kontejneru.

**Vstupy, výsledek, účinky a meze:** Implicitní APP,SRCB,ENVP; argumenty $* interpoluje do shellového příkazu cd a python -m pytest. Docker exec vrací návratový kód a výstup procesu. Volají sběr a plný běh s pevně zadanými argumenty. Není všeobecné bezpečné API pro neověřený uživatelský shellový text. V izolaci docker vracel pouze syntetický výstup/kód.

**Souvislosti:** [Průchod bránou a význam výsledků](../../provoz/plna-brana.md), [zdraví serveru](../../provoz/zdravi-serveru.md), [vývoj](../../vyvoj/README.md).

<a id="symbol-fe15a4c39bdf3534"></a>
### `main.sber`

**ID:** `SYMBOL-fe15a4c39bdf3534` · **Umístění:** `docker/run-full-gate.sh:195`

```bash
_pytest tests --collect-only; count/error parsing
```

Ověří, že se testy sesbíraly v minimálním očekávaném rozsahu.

**Vstupy, výsledek, účinky a meze:** Do dočasného logu sbírá celý tests, ukládá exitcode. Regexy hledají souhrnný počet items/tests collected a errors; neznámý formát→0. Nenulový kód, počet<100 nebo chyby sběru vedou na exit2 po výpisu a úklidu logu. Hranice 100 je minimální pojistka, ne inventář testů verze. Při režimu sber končí 0 bez potvrzenky; v plném režimu pokračuje k tělům testů.

**Souvislosti:** [Průchod bránou a význam výsledků](../../provoz/plna-brana.md), [zdraví serveru](../../provoz/zdravi-serveru.md), [vývoj](../../vyvoj/README.md).

<a id="symbol-8b6a27dbe352a01e"></a>
### `main.plny_beh`

**ID:** `SYMBOL-8b6a27dbe352a01e` · **Umístění:** `docker/run-full-gate.sh:279`

```bash
_pytest tests --timeout=300 --timeout-method=thread | tee
```

Zachytí celý běh testů, jeho délku a skutečný návratový kód.

**Vstupy, výsledek, účinky a meze:** Vypne dočasně errexit, spustí pytest s timeoutem 300s na test, thread metodou, durations15, krátkými chybami a bez pytest cache. Výstup tee uloží do mktemp a na obrazovku. KOD je PIPESTATUS[0], nikoli exit tee. Poté obnoví -e a spočítá délku z epoch. Log/čas nejsou samy důkazem úspěchu; neobsahuje vnější limit celku, ten dává noční obal.

**Souvislosti:** [Průchod bránou a význam výsledků](../../provoz/plna-brana.md), [zdraví serveru](../../provoz/zdravi-serveru.md), [vývoj](../../vyvoj/README.md).

<a id="symbol-f49e65f070ace309"></a>
### `_cislo`

**ID:** `SYMBOL-f49e65f070ace309` · **Umístění:** `docker/run-full-gate.sh:295`

```bash
_cislo() # $1: passed|failed|error|skipped
```

Vytáhne dílčí počet ze souhrnného textu pytestu.

**Vstupy, výsledek, účinky a meze:** Implicitní SOUHRN a první argument. grep vybere první výraz číslo+slovo a jeho číslo; při nenalezení echo 0. Čistý textový parser bez JSON, jeho nula může znamenat nepřítomný údaj, ne prokázanou nulu. Volá výsledková fáze pro passed/failed/error/skipped; nerozhoduje zelený verdikt.

**Souvislosti:** [Průchod bránou a význam výsledků](../../provoz/plna-brana.md), [zdraví serveru](../../provoz/zdravi-serveru.md), [vývoj](../../vyvoj/README.md).

<a id="symbol-3fee3f67de776ff4"></a>
### `main.vysledek`

**ID:** `SYMBOL-3fee3f67de776ff4` · **Umístění:** `docker/run-full-gate.sh:294`

```bash
summary parsing; KOD==0; ASCII verdict marker
```

Převede kód sady na verdikt a připraví doprovodnou diagnostiku.

**Vstupy, výsledek, účinky a meze:** SOUHRN je poslední rozpoznaný souhrnný řádek, počty přes _cislo. CERVENE bere FAILED/ERROR řádky, odstraní důvod za pomlčkou, seřadí a deduplikuje. Jen KOD==0 nastaví ZELENA=true; i nerozpoznané počty pak mohou být 0. Při chybě vypíše ASCII červenou značku, jména a až 120 neprázdných řádků sekce FAILURES; dále přehled nejpomalejších testů. Neúspěch pomocných výpisů není oprava verdiktu.

**Souvislosti:** [Průchod bránou a význam výsledků](../../provoz/plna-brana.md), [zdraví serveru](../../provoz/zdravi-serveru.md), [vývoj](../../vyvoj/README.md).

<a id="symbol-b12ae8b66672ef33"></a>
### `_json_seznam`

**ID:** `SYMBOL-b12ae8b66672ef33` · **Umístění:** `docker/run-full-gate.sh:356`

```bash
_json_seznam()
```

Vytiskne pole názvů neúspěšných testů pro potvrzenku.

**Vstupy, výsledek, účinky a meze:** Implicitní CERVENE; prázdné→[], jinak postupně řádky v dvojitých uvozovkách a čárky. Funkce neescapuje znaky uvnitř řádku. Uvozovka nebo zpětné lomítko v parametrizovaném názvu může rozbít JSON. Vrací výstup na stdout, používá heredoc konstrukce potvrzenky. Toto je samostatné omezení od správnosti kódu testu.

**Souvislosti:** [Průchod bránou a význam výsledků](../../provoz/plna-brana.md), [zdraví serveru](../../provoz/zdravi-serveru.md), [vývoj](../../vyvoj/README.md).

<a id="symbol-f0b9927895563205"></a>
### `main.zapis_potvrzenky`

**ID:** `SYMBOL-f0b9927895563205` · **Umístění:** `docker/run-full-gate.sh:370`

```bash
NOVA heredoc; writable status file or parent
```

Zapíše čas, commit, verdikt a počty dokončené testovací fáze pro dohled.

**Vstupy, výsledek, účinky a meze:** JSON sestavuje ručně včetně _json_seznam; čas date --iso-8601=seconds nese systémový offset. Zapisuje přímo do zapisovatelného souboru nebo nového souboru se zapisovatelným rodičem, bez atomického mv a bez validace JSON. Není-li cesta použitelná, jen varuje a pokračuje. Varování vypíše jednorázový postup pro PuTTY (`sudo touch`, `sudo chown`, `sudo chmod 644`). Vlastníka pro `chown` zjistí z vlastníka složky repozitáře (`stat -c '%U:%G'`); když `stat` selže, použije uživatele a skupinu, pod kterými brána běží (`id -un`, `id -gn`). Dřívější verze v radě vypisovala pevně zadaného uživatele. Samotná chyba printf po úspěšném testu zapisovatelnosti není chráněna ||true, může pod -e ukončit skript. Příprava/sběr před tímto krokem novou potvrzenku nepíší.

**Souvislosti:** [Průchod bránou a význam výsledků](../../provoz/plna-brana.md), [zdraví serveru](../../provoz/zdravi-serveru.md), [vývoj](../../vyvoj/README.md).

<a id="symbol-933ce1e85f41e5d5"></a>
### `main.uklid_a_navrat`

**ID:** `SYMBOL-933ce1e85f41e5d5` · **Umístění:** `docker/run-full-gate.sh:417`

```bash
green rm log; red chmod600; exit KOD
```

Ukončí plnou bránu s návratem pytestu a vhodnou životností diagnostického logu.

**Vstupy, výsledek, účinky a meze:** KOD0 smaže BEH_LOG; jinak se pokusí chmod600, ponechá log a vypíše cestu. Kopie zdrojů uvnitř kontejneru zůstává. Výsledný exit KOD může obsahovat i jiné pytest kódy než 1. Žádný automatický retry, úklid původního serverového prostředí nebo potvrzení nasazení.

**Souvislosti:** [Průchod bránou a význam výsledků](../../provoz/plna-brana.md), [zdraví serveru](../../provoz/zdravi-serveru.md), [vývoj](../../vyvoj/README.md).

## Modul `scripts/nightly-full-gate.sh`

<a id="symbol-92ed3a9b5e708d32"></a>
### `main.nastaveni`

**ID:** `SYMBOL-92ed3a9b5e708d32` · **Umístění:** `scripts/nightly-full-gate.sh:36`

```bash
set -uo pipefail; GB_REPO and GB_FULL_GATE_*
```

Připraví noční spouštění brány a cesty jeho evidence.

**Vstupy, výsledek, účinky a meze:** Přebírá GB_REPO, GB_FULL_GATE_LOG, GB_FULL_GATE_FAILURES a timeout default 5400s; potvrzenka a cesta brány jsou odvozené z repa. Nepoužívá set-e, výsledek dítěte zpracuje vlastní case. GB_FULL_GATE_CMD je volitelná testovací náhrada příkazu, ne konfigurace samotné testovací sady.

**Souvislosti:** [Průchod bránou a význam výsledků](../../provoz/plna-brana.md), [zdraví serveru](../../provoz/zdravi-serveru.md), [vývoj](../../vyvoj/README.md).

<a id="symbol-c475dbd6d5daa845"></a>
### `log`

**ID:** `SYMBOL-c475dbd6d5daa845` · **Umístění:** `scripts/nightly-full-gate.sh:45`

```bash
log() # $1: text
```

Přidá časovou poznámku nočního obalu do logu a stderr.

**Vstupy, výsledek, účinky a meze:** Místní čas plus první argument. Při zapisovatelném LOG používá tee -a na stderr, jinak echo na stderr. Na rozdíl od backup.sh nemá explicitní return 0 ani vlastní fallback při selhání tee. Volající obal nepoužívá set-e. Otevření logu pro celý běh dítěte je samostatný krok s odlišným chováním.

**Souvislosti:** [Průchod bránou a význam výsledků](../../provoz/plna-brana.md), [zdraví serveru](../../provoz/zdravi-serveru.md), [vývoj](../../vyvoj/README.md).

<a id="symbol-e381478ac3d6aaad"></a>
### `_json_text`

**ID:** `SYMBOL-e381478ac3d6aaad` · **Umístění:** `scripts/nightly-full-gate.sh:52`

```bash
_json_text() # $1: reason
```

Připraví důvod selhání pro vložení do JSON řetězce.

**Vstupy, výsledek, účinky a meze:** První argument bez nového řádku projde tr odstraněním řídicích znaků 0–31, pak sed escapuje zpětná lomítka a dvojité uvozovky. Výstup stdout, žádný zápis souboru. Používá _denik_zapis; chování není totožné s neescapovaným seznamem testů v plné bráně.

**Souvislosti:** [Průchod bránou a význam výsledků](../../provoz/plna-brana.md), [zdraví serveru](../../provoz/zdravi-serveru.md), [vývoj](../../vyvoj/README.md).

<a id="symbol-81ab444ed1fc5d52"></a>
### `_denik_zapis`

**ID:** `SYMBOL-81ab444ed1fc5d52` · **Umístění:** `scripts/nightly-full-gate.sh:53`

```bash
_denik_zapis() # key, count, reason
```

Zapíše jeden aktuální stav deníku spouštění noční sady.

**Vstupy, výsledek, účinky a meze:** Vstupy klíč failed_at/ok_at, počet a důvod; UTC čas a pevné script jméno. Přímý printf do FAIL_FILE v subshellu dovolí potlačit chybu přesměrování. Neúspěch jen loguje, vždy return 0. Soubor není append-only historie ani atomicky vyměňovaný JSON. Volají denik_selhani a denik_uspech.

**Souvislosti:** [Průchod bránou a význam výsledků](../../provoz/plna-brana.md), [zdraví serveru](../../provoz/zdravi-serveru.md), [vývoj](../../vyvoj/README.md).

<a id="symbol-57e3cae9ed309861"></a>
### `denik_selhani`

**ID:** `SYMBOL-57e3cae9ed309861` · **Umístění:** `scripts/nightly-full-gate.sh:64`

<a id="symbol-474b74ef73ae8d50"></a>
**Inventární identita:** `SYMBOL-474b74ef73ae8d50` označuje tutéž funkci `denik_selhani` (ř. 64–71). Zmrazený lexikální inventář ji vedl jako `_denik_zapis.denik_selhani` s rozsahem 64–72; předpona je jméno dřívější funkce téhož skriptu (lexikální artefakt inventáře), nikoli obalující funkce. Na HEAD je funkce definovaná na nejvyšší úrovni skriptu a její význam popisuje tato karta.

```bash
denik_selhani() # reason
```

Zvýší počet po sobě jdoucích selhání nočního spouštění.

**Vstupy, výsledek, účinky a meze:** Je-li FAIL_FILE čitelný, sed vyzvedne první rozpoznané nezáporné celé consecutive; neplatný/nenalezený údaj→0. Pak zapíše failed_at, předchozí+1 a důvod. Neparsuje celý JSON a neprovádí uzamčenou transakci samostatně. Volá fail; ochrana souběhu závisí na společném zámku.

**Souvislosti:** [Průchod bránou a význam výsledků](../../provoz/plna-brana.md), [zdraví serveru](../../provoz/zdravi-serveru.md), [vývoj](../../vyvoj/README.md).

<a id="symbol-a6e4c1ddd8d1f259"></a>
### `denik_uspech`

**ID:** `SYMBOL-a6e4c1ddd8d1f259` · **Umístění:** `scripts/nightly-full-gate.sh:72`

<a id="symbol-881e54bef21b3446"></a>
**Inventární identita:** `SYMBOL-881e54bef21b3446` označuje tutéž funkci `denik_uspech` (ř. 72). Zmrazený lexikální inventář ji vedl jako `_denik_zapis.denik_uspech` s rozsahem 72–74; předpona je jméno dřívější funkce téhož skriptu (lexikální artefakt inventáře), nikoli obalující funkce. Na HEAD je funkce definovaná na nejvyšší úrovni skriptu a její význam popisuje tato karta.

```bash
denik_uspech()
```

Vynuluje deník problémů se spuštěním, když obal přijal dokončený výsledek.

**Vstupy, výsledek, účinky a meze:** Deleguje _denik_zapis s ok_at,0 a prázdným důvodem. Volá se pro exit 0 i exit 1 dítěte; nula tedy neznamená zelené testy. Vrácený úspěch deníku navíc negarantuje, že šlo soubor skutečně zapsat.

**Souvislosti:** [Průchod bránou a význam výsledků](../../provoz/plna-brana.md), [zdraví serveru](../../provoz/zdravi-serveru.md), [vývoj](../../vyvoj/README.md).

<a id="symbol-c8835ade4b89eef0"></a>
### `fail`

**ID:** `SYMBOL-c8835ade4b89eef0` · **Umístění:** `scripts/nightly-full-gate.sh:74`

<a id="symbol-3f398f2f49be0472"></a>
**Inventární identita:** `SYMBOL-3f398f2f49be0472` označuje tutéž funkci `fail` (ř. 74). Zmrazený lexikální inventář ji vedl jako `_denik_zapis.fail` s rozsahem 73–163; předpona je jméno dřívější funkce téhož skriptu (lexikální artefakt inventáře), nikoli obalující funkce. Na HEAD je funkce definovaná na nejvyšší úrovni skriptu a její význam popisuje tato karta.

```bash
fail() # reason, optional exit code
```

Ohlásí chybu nočního obalu, zapíše deník a ukončí běh.

**Vstupy, výsledek, účinky a meze:** První argument je důvod; volitelný druhý návratový kód default 3. Loguje CHYBA, volá denik_selhani a exit. Používají vstupní kontroly, chybné cd a výsledkové větve timeout/ostatní. Selhání zápisu deníku samo nebrání ukončení se zvoleným kódem.

**Souvislosti:** [Průchod bránou a význam výsledků](../../provoz/plna-brana.md), [zdraví serveru](../../provoz/zdravi-serveru.md), [vývoj](../../vyvoj/README.md).

<a id="symbol-32bf2e906899d3ee"></a>
### `main.zamek`

**ID:** `SYMBOL-32bf2e906899d3ee` · **Umístění:** `scripts/nightly-full-gate.sh:81`

```bash
open fd9; flock -n 9
```

Získá zámek pro noční běh dříve, než začne ověřovat a spouštět bránu.

**Vstupy, výsledek, účinky a meze:** Volba souboru odpovídá plné bráně včetně UID fallbacku. Otevře fd9 pro čtení, neblokující flock. Obsazeno→log a exit 3 bez deníku selhání; nepoužitelný zámek/flock→log a pokračování. Deskriptor má předat dítěti. Linuxová identita fd a vzájemná výlučnost nebyly v tomto nosiči kernelově prokázány.

**Souvislosti:** [Průchod bránou a význam výsledků](../../provoz/plna-brana.md), [zdraví serveru](../../provoz/zdravi-serveru.md), [vývoj](../../vyvoj/README.md).

<a id="symbol-349de5b11db2db55"></a>
### `main.vstupni_kontroly`

**ID:** `SYMBOL-349de5b11db2db55` · **Umístění:** `scripts/nightly-full-gate.sh:103`

```bash
repo directory; script/docker unless test override; receipt warning
```

Ověří minimální předpoklady nočního spuštění a upozorní na chybějící potvrzenku.

**Vstupy, výsledek, účinky a meze:** Repo musí být adresář. Bez GB_FULL_GATE_CMD musí existovat skript brány a docker v PATH; jinak fail 3. Chybějící potvrzenka jen varuje, nezakládá ji a neukončí obal. Přítomnost souboru sama neprokazuje platný JSON nebo správná práva.

**Souvislosti:** [Průchod bránou a význam výsledků](../../provoz/plna-brana.md), [zdraví serveru](../../provoz/zdravi-serveru.md), [vývoj](../../vyvoj/README.md).

<a id="symbol-37f5d46d199e3f3f"></a>
### `main.spusteni`

**ID:** `SYMBOL-37f5d46d199e3f3f` · **Umístění:** `scripts/nightly-full-gate.sh:117`

```bash
timeout -k60 TIMEOUT_S PRIKAZ; capture KOD
```

Spustí bránu nebo testovací náhradu a změří délku.

**Vstupy, výsledek, účinky a meze:** Po cd do repa vytvoří pole bash BRANA --znovu nebo bash -c GB_FULL_GATE_CMD. Je-li timeout dostupný, limituje celý běh a přidá 60s pro vynucené ukončení, jinak bez vnějšího stropu. Stdin /dev/null, stdout/stderr připojí do LOG. KOD=$? je i kód chyby přesměrování před startem dítěte, což následná case větev nerozlišuje. Čas v sekundách z epoch.

**Souvislosti:** [Průchod bránou a význam výsledků](../../provoz/plna-brana.md), [zdraví serveru](../../provoz/zdravi-serveru.md), [vývoj](../../vyvoj/README.md).

<a id="symbol-2f99158c43d3dcd3"></a>
### `main.vysledek`

**ID:** `SYMBOL-2f99158c43d3dcd3` · **Umístění:** `scripts/nightly-full-gate.sh:135`

```bash
case KOD: 0,1,124,*
```

Rozliší dokončený výsledek sady od selhání jejího spuštění podle návratového kódu.

**Vstupy, výsledek, účinky a meze:** 0 loguje zelenou a nuluje deník;1 loguje červenou a také nuluje deník;124 volá fail s timeout důvodem/exit2; ostatní fail s původním kódem/exit2. Pokud samotný redirect logu selže kódem 1, chybně se vyhodnotí jako dokončená červená sada. Nevstupuje sem JSON potvrzenky ani důkaz, že pytest opravdu začal.

**Souvislosti:** [Průchod bránou a význam výsledků](../../provoz/plna-brana.md), [zdraví serveru](../../provoz/zdravi-serveru.md), [vývoj](../../vyvoj/README.md).

<a id="symbol-1295a45cebe3ba16"></a>
### `main.cerstvost_a_navrat`

**ID:** `SYMBOL-1295a45cebe3ba16` · **Umístění:** `scripts/nightly-full-gate.sh:156`

```bash
mtime status compared with TRVALO+120; exit KOD
```

Varuje, že potvrzenka nebyla během aktuálního běhu obnovena.

**Vstupy, výsledek, účinky a meze:** Pouze existující soubor: stáří epoch-now minus statmtime, chyba stat→0. Je-li stáří>trvání+120s, vypíše varování, jinak nic. Neporovnává commit, verdikt nebo parsovatelnost JSON. Chybějící soubor se řešil jen dřívějším varováním. Nakonec zachová KOD0/1; ostatní skončily už ve fail.

**Souvislosti:** [Průchod bránou a význam výsledků](../../provoz/plna-brana.md), [zdraví serveru](../../provoz/zdravi-serveru.md), [vývoj](../../vyvoj/README.md).

## Modul `scripts/deploy-backend.ps1`

<a id="symbol-10f35af3d8817a5d"></a>
### `remote.G5.vysledek_plne_brany`

**ID:** `SYMBOL-10f35af3d8817a5d` · **Umístění:** `scripts/deploy-backend.ps1:696`

```bash
bash run-full-gate.sh </dev/null; dispatch RCT
```

Převede výsledek plné testovací brány na zastavení nebo pokračování nasazení.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Původní vložený Bash spustí run-full-gate se stdin /dev/null, zachytí RCT při dočasném set +e a obnoví set -e. RCT1 ukončí deploy kódem 91, RCT4 zámku kódem 95, jiný nenulový 93 a nula dovolí pokračovat k záloze. Je to stejný text jako v přesném starém zdroji, v novém dokumentačním ověření se nespustil. BezTestu nahrazuje blok výslovným varováním a důkazem přeskočení. Samotná nula neříká počet testů ani nezávisle neověřuje vloženou zelenou značku.

**Druh ověření:** Současný původní kód je shodný se starším doloženým úsekem podle uloženého porovnání. Starší izolovaný běh zachovává původní rozsah; nový běh se neopakoval.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).
