# Testy skriptů: zámek plné brány a vlastník deníků selhání po deployi

**Vlastník oblasti:** vývoj provozních skriptů / testy skriptů: zámek plné testovací brány proti souběhu s nočním během a vrácení vlastníka potvrzenek a deníků selhání po nasazení.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy a zdroj shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `scripts/tests/test_u7_zamek_brany_2026_10_15.sh` | `5878123496c789c0698c3ed506e2cb25347bcb93412a38031c7ef437a8eab2a4` | 120 |
| `scripts/tests/test_v5z3_deploy_pamatuje_deniky_2026_09_26.sh` | `245da55367a96fe15333ddeaef6b7bc85ecf470e8c31155b3d42925f7a81b9cc` | 81 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Plná a noční testovací brána](../provoz/plna-brana.md) · [Nasazovací shell backendu](../provoz/nasazovaci-shell-backendu.md)

Dva bashové testy provozních skriptů z `scripts/tests` (září a říjen 2026): zámek plné testovací brány a vrácení vlastníka stavových souborů po nasazení. Reference vychází z ruční četby současného zdroje. **Tyto testy zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o skriptech

Testy nedokládají, že brána nebo nasazení na serveru fungují. Dokládají jen, co požadují nad textem produkčních skriptů a nad jejich během s podvrženými příkazy `docker`, `git`, `chown` a `sudo` v dočasném adresáři. Příklady:

- [Modul 1](#shmodule-scripts-tests-test-u7-zamek-brany-2026-10-15): obsazený zámek ukončí bránu kódem 4 do 5 s, bez volání `docker`.
- [Modul 1](#shmodule-scripts-tests-test-u7-zamek-brany-2026-10-15): brána pod rodičem, který zámek drží na fd 9, zámkem projde.
- [Modul 2](#shmodule-scripts-tests-test-v5z3-deploy-pamatuje-deniky-2026-09-26): po `chown -R` na UID a GID „obrazu“ se třem souborům vrátí původní vlastník.

Produkční skripty se zde nečetly nad rámec toho, co testy hledají; odkazy vedou na jejich přijaté reference. Tvrzení komentářů o tom, co platilo před opravou, test nedokládá.

V souborech je 7 evidovaných identit, všechny jsou vlastní pomocné definice (shellové funkce): `ok`, `bad`, `nevime` a `head2` v modulu 1, `ok`, `bad` a náhrada `log` v modulu 2. Terminální test cases, registrační kořeny, vnořené callbacky ani místa čtení konfigurace ve zmrazeném inventáři těchto souborů nejsou: shellové testy nemají funkce případů, kontroly jsou přímo v těle skriptu a níže jsou popsané bez vlastní identity. Každá identita má vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Žádná současná funkce není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Čas je v sekundách (`date +%s`, mez 5 s, blokátor `sleep 8`), návratové kódy jsou celá čísla (0, 1, 4, 77, 95), UID a GID jsou čísla (podvržených 100 a 101). Hodnoty glykémie ani inzulinu tyto testy nepoužívají. Výpočet dávky, IOB ani alarmů aplikace tato stránka nemění ani nehodnotí.

Žádný volaný ani čtený produkční symbol ani soubor (`run-full-gate.sh`, `nightly-full-gate.sh`, `deploy-backend.ps1`, `deploy.sh`, `gb_compose`, `log`, `STATUS_OWNERS`, `brana_zaloz_testdb`) není v `symbol_names` výpočetních karet ve `vypocty-vyznam.json`; build to ověřuje strojově. Identity proto mají vazbu bez CALC karty (testy kontrolují text a chování provozních skriptů, ne výpočet). Komentáře a názvy proměnných v testech uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář nebo název odporuje kódu, platí kód.

<a id="shmodule-scripts-tests-test-u7-zamek-brany-2026-10-15"></a>
## Modul 1: `test_u7_zamek_brany_2026_10_15.sh`

**Zdroj:** `scripts/tests/test_u7_zamek_brany_2026_10_15.sh`

Bashový test (U7-6, 15. 10. 2026) podle úvodního komentáře hlídá, že plná testovací brána `docker/run-full-gate.sh` bere stejný zámek jako noční běh `scripts/nightly-full-gate.sh`, aby se dvě sady nepopraly o sdílenou test DB. Chování zámku v bráně popisuje přijatá reference [`main.zamek` plné brány](../provoz/plna-brana.md#symbol-5b8b23f2c78dd630), noční obal [`main.zamek` nočního běhu](../provoz/plna-brana.md#symbol-32bf2e906899d3ee) a převod kódu 4 na `exit 95` v nasazení [`remote.G5.vysledek_plne_brany`](../provoz/plna-brana.md#symbol-10f35af3d8817a5d). Kořen stromu je `GB_TEST_KOREN`, jinak adresář o dvě úrovně nad testem. Oddíl 1 jen čte text tří produkčních souborů (`grep`, `bash -n`). Oddíly 2 a 3 potřebují `flock`; v dočasném adresáři z `mktemp -d` (smaže ho `trap … EXIT`) založí podvržený `docker`, který jen zapíše volání do protokolu a skončí kódem 1, podvržený `git`, který vypíše pevný 40znakový hash, a prázdný soubor zámku. Bránu pak spouští s tímto `PATH`, s `GB_LOCK_DIR` v dočasném adresáři a se vstupem z `/dev/null`. Souhrn vypíše počty ✓ / ✗ / ?; návratový kód je výsledek `[ "$BAD" -eq 0 ]`, takže „nevíme“ test neshodí.

### Kontroly bez vlastní identity

Kontroly jsou volání `ok` a `bad` (v modulu 1 i `nevime`) přímo v těle skriptu, bez funkce případu. Řádky build ověřuje proti zdroji.

| Oddíl | Řádky | Požadovaný assert contract |
|---|---|---|
| 1 · statika | 39–41 | Brána `docker/run-full-gate.sh` i noční obal `scripts/nightly-full-gate.sh` obsahují doslovně text `GB_LOCK_DIR/full-gate.lock` (`grep -q` v obou souborech). |
| 1 · statika | 42–44 | Oba soubory obsahují záložní jméno zámku `glucobite-full-gate.$(id -u).lock`, tedy s UID. |
| 1 · statika | 45–46 | Brána obsahuje přiřazení `GB_LOCK_DIR="${GB_LOCK_DIR:-/run/glucobite}"`. |
| 1 · statika | 47–51 | Číslo prvního řádku brány s textem `flock -n 9` (i v komentáři, viz meze) je menší než číslo prvního řádku začínajícího `brana_zaloz_testdb`; obě čísla musí existovat. |
| 1 · statika | 52 | Brána obsahuje kdekoli text `exit 4`. |
| 1 · statika | 53–55 | `scripts/deploy-backend.ps1` obsahuje `"$RCT" = "4"`, `exit 95` i `match 'ZAMEK SADY'`. |
| 1 · statika | 56–57 | `deploy-backend.ps1` nemá žádný bajt mimo ASCII (`LC_ALL=C grep -qP`). |
| 1 · statika | 60–62 | Řádky `deploy-backend.ps1`, které začínají (po mezerách) `exit 9` a číslicí, se po odstranění mezer neopakují (`sort` a `uniq -d` nevrátí nic). |
| 1 · statika | 63 | `bash -n` brány projde. |
| 2–3 · chování (podvržený docker / git) | 68–69 | Bez příkazu `flock` vypíše jedno „nevíme“ a oddíly 2 a 3 přeskočí. |
| 2–3 · chování (podvržený docker / git) | 97 | Oddíl 2 (zámek drží jiný proces přes `flock -x … sleep 8` na pozadí): brána skončí kódem 4. |
| 2–3 · chování (podvržený docker / git) | 98 | Oddíl 2: brána skončí do 5 s (měřeno `date +%s`). |
| 2–3 · chování (podvržený docker / git) | 99–100 | Oddíl 2: výstup brány obsahuje `ZÁMEK` i `UŽ BĚŽÍ`. |
| 2–3 · chování (podvržený docker / git) | 101–102 | Oddíl 2: protokol podvrženého `docker` zůstal prázdný. |
| 2–3 · chování (podvržený docker / git) | 114–116 | Oddíl 3 (podshell drží zámek na fd 9 a spustí bránu s `--znovu`): kód není 4 ani 77 a protokol podvrženého `docker` není prázdný. |

**Meze:**

- Oddíl 1 hledá řetězce kdekoli v souborech, včetně komentářů. Kontrola pořadí bere první výskyt `flock -n 9`; při sestavení byl prvním výskytem v bráně komentář na ř. 103, samotné volání je na ř. 118 a `brana_zaloz_testdb` na ř. 168. Kontrola tedy projde i podle komentáře a prošla by, i kdyby se volání `flock -n 9` přesunulo až za založení test DB. Výpis ✓ „zámek se bere PŘED založením test DB (ř. …)“ i hlavička testu (ř. 7–8, „zámek se bere PŘED přípravou“) tvrdí víc: na této revizi by výpis uvedl ř. 103, tedy komentář, ne místo, kde se zámek bere. Platí kód: porovnává se první textový výskyt včetně komentářů (FIND-D3-2161).
- `exit 4` se hledá kdekoli v bráně, ne jen ve větvi obsazeného zámku.
- Kontrola ASCII je zapsaná jako `grep … && bad … || ok …`: když `grep -P` v prostředí nefunguje (kód 2), vypíše se ✓.
- Kontrola duplicit `exit 9x` odstraňuje jen mezery (`tr -d ' '`); řádky odsazené tabulátorem se s ostatními neporovnají jako shodné.
- Bez `flock` (Windows, Git Bash) se oddíly 2 a 3 neověří; test pak skončí 0, pokud prošel oddíl 1.
- Oddíl 3 neověřuje konkrétní kód brány: podvržený `docker` končí 1, test jen požaduje, aby brána na `docker` vůbec došla. Linuxové dědění fd a výlučnost zámku dokládá jen skutečný běh se `flock`; zde se nic nespustilo.
- Úvodní věta „Dnes (před U7-6) padá 1 … i 2“ a „Ověřeno 15. 10. 2026“ jsou historická tvrzení autora testu; tato reference je nedokládá.

### Vlastní pomocné definice

<a id="symbol-c268537f6bd8212c"></a>
#### `ok`

**ID:** `SYMBOL-c268537f6bd8212c` · **Umístění:** `31` · **Role:** pomocná definice · **Zmrazený rozsah (jen historie):** `31–32`

Vstup: text zprávy v `$1`. Vypíše zelené ✓ se zprávou a zvýší počítadlo `OK`. V kódu testu se volá na 14 řádcích (ř. 40, 43, 46, 50, 52, 54, 57, 61, 63, 97, 98, 100, 101, 115). Vazba: bez CALC karty (výpis a počítadla testu, ne výpočet).

<a id="symbol-b6858a31acedaf0c"></a>
#### `bad`

**ID:** `SYMBOL-b6858a31acedaf0c` · **Umístění:** `32` · **Role:** pomocná definice · **Zmrazený rozsah (jen historie):** `32–33`

Vstup: text zprávy v `$1`. Vypíše červené ✗ se zprávou a zvýší počítadlo `BAD`, které rozhoduje o návratovém kódu testu. V kódu testu se volá na 14 řádcích (ř. 41, 44, 46, 51, 52, 55, 56, 62, 63, 97, 98, 100, 102, 116). Vazba: bez CALC karty (výpis a počítadla testu, ne výpočet).

<a id="symbol-9b6141cdb6ab6ec1"></a>
#### `nevime`

**ID:** `SYMBOL-9b6141cdb6ab6ec1` · **Umístění:** `33` · **Role:** pomocná definice · **Zmrazený rozsah (jen historie):** `33–34`

Vstup: text zprávy v `$1`. Vypíše žluté ? se zprávou a zvýší počítadlo `NEVIME`; to se do návratového kódu nepočítá. V kódu testu se volá na 1 řádku (ř. 69). Vazba: bez CALC karty (výpis a počítadla testu, ne výpočet).

<a id="symbol-e0333b72448b7864"></a>
#### `head2`

**ID:** `SYMBOL-e0333b72448b7864` · **Umístění:** `34` · **Role:** pomocná definice · **Zmrazený rozsah (jen historie):** `34–49`

Vstup: nadpis v `$1`. Vypíše prázdný řádek a tučný nadpis oddílu; počítadla nemění. V kódu testu se volá na 2 řádcích (ř. 37, 66). Vazba: bez CALC karty (výpis a počítadla testu, ne výpočet).

<a id="shmodule-scripts-tests-test-v5z3-deploy-pamatuje-deniky-2026-09-26"></a>
## Modul 2: `test_v5z3_deploy_pamatuje_deniky_2026_09_26.sh`

**Zdroj:** `scripts/tests/test_v5z3_deploy_pamatuje_deniky_2026_09_26.sh`

Bashový test (V5-Z3) podle úvodního komentáře hlídá, že `scripts/deploy.sh` si před rekurzivním `chown` datového adresáře zapamatuje vlastníka nejen potvrzenek `*_status.json`, ale i deníků selhání `*_failures.json`, a po `chown -R` ho vrátí. Blok oprávnění popisuje přijatá [reference nasazovacího shellu backendu](../provoz/nasazovaci-shell-backendu.md) (oddíl o oprávnění datových adresářů a stavových souborů). Testovaný soubor je `GB_TEST_DEPLOY`, jinak `deploy.sh` v adresáři o úroveň nad testem (`scripts/`). Test vyřízne z `deploy.sh` skutečný blok příkazem `awk` (od řádku `STATUS_OWNERS=""` po první řádek `fi`) a první řádek definice [`gb_compose`](../provoz/nasazovaci-shell-backendu.md#gb-compose), obojí spustí přes `eval` v podshellu. V dočasném adresáři z `mktemp -d` (smaže ho `trap … EXIT`) podvrhne `docker` (vypíše 100 a 101 jako UID a GID „obrazu“), `chown` (jen zapíše volání do `chown.log` a skončí 0) a `sudo` (skončí 1). Založí tři soubory s obsahem `{}` a nastaví `DATA_DIR`, `LOGS_DIR`, `DEPLOY_DIR` a `GB_ENV_FILE` do dočasného stromu; výstup podshellu zahodí. Souhrn vypíše počty ✓ / ✗; při nule vad skončí 0, jinak 1.

### Kontroly bez vlastní identity

Kontroly jsou volání `ok` a `bad` (v modulu 1 i `nevime`) přímo v těle skriptu, bez funkce případu. Řádky build ověřuje proti zdroji.

| Oddíl | Řádky | Požadovaný assert contract |
|---|---|---|
| kontroly | 30 | `bash -n` souboru `deploy.sh` projde. |
| kontroly | 48 | Blok od řádku `STATUS_OWNERS=""` po první řádek `fi` se v `deploy.sh` našel (je neprázdný). |
| kontroly | 63–64 | Protokol podvrženého `chown` má řádek začínající `chown -R 100:101 <T>/koren/data`. |
| kontroly | 65–71 | Pro každý ze tří souborů (`backup_status.json`, `nas_copy_failures.json`, `cleanup_failures.json`) má protokol řádek přesně `chown <UID>:<GID> <T>/koren/data/<soubor>`, kde UID a GID jsou z `id -u` a `id -g` testu. |
| kontroly | 73–77 | První řádek `chown -R` v protokolu je před prvním řádkem vrácení vlastníka (`chown <UID>:<GID>`). |

**Meze:**

- Test ověřuje jen vyříznutý blok, ne celý `deploy.sh`, a jen se třemi soubory; `server_backup` a `test_gate` z úvodního komentáře v datech testu nejsou.
- Podvržený `docker` vypíše 100 a 101 bez ohledu na argumenty; skutečný obraz se nečte. `stat` a `chmod` v bloku jsou skutečné příkazy nad dočasným stromem.
- Řádky protokolu se hledají regulárním výrazem, do kterého se dosazuje cesta dočasného adresáře bez escapování.
- Kontrola pořadí bere první řádek `chown -R` a první řádek vrácení. Proměnná se jmenuje `POSL_VRAC` („poslední vrácení“), ale `head -1` vybere první vrácení. Platí kód: porovnává se první vrácení (FIND-D3-2160).
- Komentář „po deployi by je `chown -R` vzal kontejneru … dohled by místo 🔴 „SELHALO“ hlásil“ s ikonou otazníku na konci je zdůvodnění autora testu; dohled ani skutečný deploy se zde nečetly.

### Vlastní pomocné definice

<a id="symbol-b4216cec8a7a567a"></a>
#### `ok`

**ID:** `SYMBOL-b4216cec8a7a567a` · **Umístění:** `23` · **Role:** pomocná definice · **Zmrazený rozsah (jen historie):** `23–24`

Vstup: text zprávy v `$1`. Vypíše zelené ✓ se zprávou a zvýší počítadlo `OK`. V kódu testu se volá na 5 řádcích (ř. 30, 48, 64, 67, 76). Vazba: bez CALC karty (výpis a počítadla testu, ne výpočet).

<a id="symbol-5e5b16714b47477c"></a>
#### `bad`

**ID:** `SYMBOL-5e5b16714b47477c` · **Umístění:** `24` · **Role:** pomocná definice · **Zmrazený rozsah (jen historie):** `24–76`

Vstup: text zprávy v `$1`. Vypíše červené ✗ se zprávou a zvýší počítadlo `BAD`; při nenulovém `BAD` test skončí 1. V kódu testu se volá na 5 řádcích (ř. 30, 48, 64, 69, 77). Vazba: bez CALC karty (výpis a počítadla testu, ne výpočet).

<a id="symbol-20af14d80c292812"></a>
#### `log`

**ID:** `SYMBOL-20af14d80c292812` · **Umístění:** `52` · **Role:** pomocná definice · **Zmrazený rozsah (jen historie):** `49–76`

Prázdná náhrada `log() { :; }` definovaná uvnitř podshellu (ř. 50–61) před `eval` vyříznutého bloku. Blok z `deploy.sh` vypisuje hlášky přes [`log` nasazovacího shellu](../provoz/nasazovaci-shell-backendu.md#symbol-d6cc20c370aec6c4), který se nevyřezává; náhrada ho zastoupí a nic nevypíše. Kód testu ho sám nevolá (0 volání mimo komentáře). Volá ho až blok spuštěný přes `eval "$BLOK"`. Definice platí jen v podshellu. Zmrazený inventář ho vede jako `bad.log`; jde o starý lexikální záznam: `bad` je jednořádková funkce na ř. 24 a `log` leží mimo ni, v podshellu. Identitou je jediná současná funkce `log` v souboru. Vazba: bez CALC karty (výpis a počítadla testu, ne výpočet).

## Dohledatelnost vnořených funkcí

Jediná funkce definovaná mimo nejvyšší úroveň je [`log` v modulu 2](#symbol-20af14d80c292812): leží v podshellu `( … )`, ne v jiné funkci. Podshell není definice s identitou a shellové moduly nemají modulovou identitu, proto je vlastníkem sama sebe (`ROOT-UPRESNENI-VNORENE-FUNKCE.json`); build ověřuje, že ji žádná definice funkce neobaluje. Anonymní callbacky ani lambdy v těchto souborech nejsou.

## Rozsah důkazu

Assert contract kontroly může být užší než její výpis nebo komentář. Komentáře jako „HNED“, „⛔ nečeká“ nebo „po deployi by je vzal kontejner“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy tabulka kontrol a meze. Kontroly textu hledají řetězce v celém souboru, včetně komentářů.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Přiřazení všech 7 existujících identit k pomocným definicím zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh `bash`, `flock`, `docker` ani nasazení. Produkční `docker/run-full-gate.sh` byl jen prohledán kvůli tomu, který řádek najde `grep` kontroly pořadí; `scripts/nightly-full-gate.sh`, `scripts/deploy-backend.ps1` a `scripts/deploy.sh` se zde jako produkce nehodnotily a odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
