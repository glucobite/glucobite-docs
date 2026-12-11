# Testy skriptů: zámky, změřený cíl, useknutá záloha, provoz N4 a V5-A, historie APK a U15/U7

**Vlastník oblasti:** provoz a vývojářské skripty / testy skriptů: zámky záloh, změřená hláška cíle, useknutá záloha a kopie na NAS, nálezy N4 a V5-A v nasazení, zálohách, úklidu a návodech, historie APK, snížená brána paměti, kontrola noční sady a certifikátu a „divný tvar“ a měření nenalezených potravin v záloze.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy a zdroj shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `scripts/tests/test-zamky.sh` | `70b70b5d5c5b2796bec4c012e88f3c3866a59f84f27140116be35ab6054f0233` | 179 |
| `scripts/tests/test-zmereny-cil_2026_09_23.sh` | `1504a201c40579f9dfc3ffa20ef30d4e695e0d996c0e2ef6df8198524a1c2bcf` | 108 |
| `scripts/tests/test_backup_part_2026_09_25.sh` | `0c02353a482dc4ae0b68689eb83303d8f64f85324d04fe6cf52ac92ce9c4ed28` | 387 |
| `scripts/tests/test_build_apk_historie_2026_09_29.py` | `b14093077745031676092709c3c232c87960cd4f64b8e42161d52625c5448ec3` | 244 |
| `scripts/tests/test_n4_provoz_2026_09_28.sh` | `c5cbd01f8fdab824ecc2ecccff7da4184279a55148db9426034a964580635089` | 227 |
| `scripts/tests/test_provozni_skripty_2026_09_2x.sh` | `9b0d763d47708a9f080442c907efa0abaec4e33fde4f140088a6db142ba21481` | 596 |
| `scripts/tests/test_u15_build_apk_minfreegb_2026_10_19.py` | `38e61bfece5f34ed1397f2593f5f33a79c34b54d059a438488b4fe59ede91bc0` | 94 |
| `scripts/tests/test_u15_health_nocni_sada_cert_2026_10_19.py` | `b6c7aaf933bb0f458084cab22b1a5771488e755f8aa7f2286c4c0d48902f74be` | 167 |
| `scripts/tests/test_u15_zaloha_divny_tvar_2026_10_19.sh` | `41080c42f82815ad8804bfdd84199ab7fd92e67289c42376188ba6f495e4da4d` | 107 |
| `scripts/tests/test_u7_zaloha_food_not_found_2026_10_15.sh` | `66c877c12d1d728c0e0e6344d503a1277e06925d6be6b8cdb343b2c7685eeb46` | 110 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Zálohy aplikace](../provoz/zalohy-aplikace.md) · [Zálohy serveru a NAS](../provoz/server-nas-zalohy.md) · [Plná brána](../provoz/plna-brana.md) · [Nasazení backendu](../provoz/deploy-ssh.md) · [Kontrola zdraví](../provoz/kontrola-zdravi.md) · [Sestavení APK](../provoz/build-apk-skript.md) · [Testy dohledu V 5](dohled-v5.md)

Deset testových souborů ve `scripts/tests` ze září a října 2026: sedm shellových skriptů (`bash`), které spouštějí skutečné provozní skripty nad podvrženými příkazy v dočasných složkách nebo čtou jejich text, a tři moduly pytest, které čtou `build-apk.ps1` a `health-check.ps1` jako text a dvě funkce nebo podmínku z nich spouštějí v PowerShellu, jen když je na stroji. Reference vychází z ruční četby současného zdroje. **Tyto testy zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o skriptech

Testy nedokládají, že zálohy, nasazení nebo kontrola zdraví v provozu fungují. Dokládají jen, co by skutečné skripty udělaly nad podvrženým `docker`, `tee`, `git` nebo `chown` a nad syntetickými daty v dočasné složce, nebo jaký text skripty a návody obsahují. Příklady:

- Modul 1, oddíl 5: když zámek kopie na NAS drží jiný proces, druhá instance `backup-to-nas.sh` skončí kódem 0 a do logu napíše, že jiná instance už běží.
- Modul 3, oddíl 2: když `pg_dump` spadne uprostřed, v `daily/` nezůstane useknutý dump a kopie na NAS vezme předchozí úplnou sadu.
- Modul 5, oddíl 1: neověřené schéma s pouhým řádkem v logu vede v bashové náhradě rozhodovacího řetězu nasazení na kód 2 („nevíme“), ne na zelenou.
- Modul 6, oddíl 3: když záloha před nasazením skončí kódem 42, vytažený blok nasazení skončí kódem 71 a na další krok nedojde.
- Modul 6, oddíl 11: obnova do nového Postgresu bez kroku `pg_resetwal -e` dá nižší `change_txid`; měří se jen tam, kde jsou binárky PostgreSQL.
- Modul 4, případ 9: v `build-apk.ps1` je právě 7 volání git přes `& $git….Source` a žádné z nich neobsahuje zapisovací příkaz git (`commit`, `push` a další).
- Modul 8, případ 5: funkce stavu noční sady vrátí u zelené sady staré 27 h varování, u 26 h ještě `ok`.
- Modul 9, část a): když je soubor měření nenalezených potravin adresářem, záloha doběhne se značkou `.done` a varováním.

Produkční skripty, návody a funkce PowerShellu se zde nečetly; odkazy vedou na jejich přijaté reference. Tvrzení komentářů o tom, co padalo před opravou („dnes spadne“), test nedokládá.

V souborech je 85 evidovaných identit: 24 terminálních test cases ve třech modulech pytest, 58 vlastních pomocných definic (11 funkcí Pythonu nejvyšší úrovně a 47 shellových funkcí, z toho 5 v tělech heredoců skriptů atrap) a 3 registrační kořeny (moduly pytest jako celek). Vnořené callbacky ani místa čtení konfigurace zmrazený inventář těchto souborů nevede. Sedm shellových skriptů nemá identitu modulu; jejich 43 oddílů a částí je popsáno bez ID. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Mimo zmrazený inventář je 7 současných symbolů; mají vlastní kotvu a popis, ale nejsou klíči C1.

## Jednotky a vazba na výpočetní karty

Velikosti jsou v bajtech (B, např. 15 000 B náhodných dat atrapy `pg_dump`), stáří a lhůty v hodinách (h: sada o 30 h starší, prahy 26 h a 30 h) a dnech, pauzy a časové limity v sekundách (s: 1 s, 1,1 s, 5 s, 60 s), volná paměť a prahy brány v GB (celá čísla prahu, desetinná čísla volna), práva souborů osmičkově (555, 600) a čísla portů jednorázových serverů PostgreSQL (5711, 5712). Návratové kódy procesů jsou celá čísla bez jednotky (0, 1, 2, 3, 42, 71, 99, 125). Hodnoty glykémie ani inzulinu tyto testy nepoužívají. Výpočet dávky, IOB ani alarmů aplikace tato stránka nemění ani nehodnotí.

Žádný volaný ani čtený produkční symbol (skripty záloh, úklidu, brány a nasazení, `_zmer_cil`, funkce PowerShellu kontroly zdraví a `gb.ps1`, proměnné brány paměti `build-apk.ps1`, `_nacti_pravidla` a `_ignorovano`) není v `symbol_names` výpočetních karet ve `vypocty-vyznam.json`; build to ověřuje strojově. Karta `CALC-APK-BUILD-RAM-GATE` pokrývá `build-apk.ps1` jen cestou implementace a `symbol_names` nemá, proto ani modul 7 vazbu nezakládá a uvádí jen odkaz na kartu. Komentáře, docstringy, nadpisy oddílů, zprávy `ok` a názvy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář, docstring nebo název odporuje kódu, platí kód.

## Modul 1: `test-zamky.sh`

**Zdroj:** `scripts/tests/test-zamky.sh` · **Jazyk:** shell (`bash`)

Skript (21. 9. 2026) podle úvodního komentáře hlídá, kam si provozní skripty ukládají zámek: pevné jméno zámku v `/tmp` nebo `/run/lock` může při ochraně `fs.protected_regular=2` po ručním spuštění jiným uživatelem zůstat cronu navždy nedostupné. Komentář výslovně říká, že test jádro nesimuluje a měří jen skripty. `KOREN` je složka `scripts` (rodič složky testu), seznam `SKRIPTY` má šest cest relativních k ní (`backup-to-nas.sh`, `server/backup-server.sh`, `nas/pull-from-server.sh`, `nas/vault-sync.sh`, `nightly-full-gate.sh` a `../docker/run-full-gate.sh`). Oddíly 3 až 5 pouštějí skutečný `backup-to-nas.sh` (popis skriptu viz [reference záloh serveru a NAS](../provoz/server-nas-zalohy.md)) s proměnnými prostředí do dočasné složky `mktemp -d`, kterou `trap` při skončení smaže. Návratový kód je 1, když `BAD` není 0 (ř. 178), jinak skript vypíše „Vše v pořádku.“ a skončí 0. Shellový soubor nemá ve zmrazeném inventáři vlastní identitu modulu (C1 v něm vede jen funkce), proto oddíly níže nemají ID ani kotvu; popis oddílů je ruční četba zdroje.

### Oddíly skriptu (bez vlastního ID)

#### Oddíl 1 – Statika: zámek bez pevného jména ve sdíleném adresáři

**Řádky:** `41–54`

**Příprava:** Pro každý ze šesti skriptů `grep -nE` hledá řádky s cestou v dvojitých uvozovkách do `/tmp` nebo `/run/lock` končící `.lock` a vyřadí řádky, které obsahují text `id -u`.

**Požadovaný assert contract:** Žádný ze šesti skriptů takový řádek nemá (jinak `bad` s nalezenými řádky).

**Meze:** Hledá jen tento textový tvar; cestu složenou jinak (jednoduché uvozovky, proměnné, jiná přípona) nevidí. Řádek s `id -u` kdekoli se vyřadí, i kdyby `id -u` nebylo v názvu zámku. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 2 – Statika: přesměrování v subshellu

**Řádky:** `57–68`

**Příprava:** Pro každý ze šesti skriptů `grep -qE` hledá tvar `&& : > "$PROMĚNNÁ" 2>/dev/null` (proměnná z velkých písmen a podtržítek).

**Požadovaný assert contract:** Žádný skript tento nechráněný tvar neobsahuje.

**Meze:** Zpráva `ok` říká „redirect je v subshellu“, test ale ověřuje jen nepřítomnost jednoho tvaru za `&&`; přítomnost závorek ani jiné tvary přesměrování neověřuje. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 3 – Chování: zámek ve vlastním adresáři

**Řádky:** `71–111`

**Příprava:** Dočasná složka `T` s `trap` úklidem, podsložky `zamky-ano` a `src` a předem vytvořený prázdný `nas.log` (komentář: bez něj by log zůstal prázdný a tvrzení „log neobsahuje“ by nic neznamenalo). Skutečný `backup-to-nas.sh` běží s `GB_LOCK_DIR` na `zamky-ano`, neexistujícím cílem `NAS_COPY_MOUNT`, `NAS_COPY_SRC`, `NAS_COPY_LOG` a `NAS_COPY_STATUS` v `T`; výstup se zahodí.

**Požadovaný assert contract:** Vznikne soubor `zamky-ano/nas-copy.lock`. Log musí být neprázdný; jen když je, musí platit, že neobsahuje text „nejde použít“ (prázdný log je samostatné `bad`).

**Meze:** Návratový kód skriptu se nekontroluje; že skript skončí právě na bráně chybějícího cíle, říká jen komentář. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 4 – Chování: náhradní zámek s UID

**Řádky:** `114–137`

**Příprava:** Druhá dočasná složka `T2`, v ní obyčejný soubor `soubor-ne-adresar` jako `GB_LOCK_DIR` (komentář: `mkdir -p` na něm musí selhat), `TMPDIR` exportovaný na `T2` a předem smazaný náhradní zámek. Skript běží se stejnými proměnnými jako v oddílu 3 (cíle v `T2`, zdroj `T/src`).

**Požadovaný assert contract:** V `TMPDIR` vznikne `glucobite-nas-copy.<UID>.lock`, kde UID je výstup `id -u`.

**Meze:** Ověřuje jen existenci souboru s UID; že nevznikl zámek se sdíleným jménem, neověřuje. Na konci se `TMPDIR` zruší a `T2` smaže. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 5 – Chování: zámek pořád zamyká

**Řádky:** `140–173`

**Příprava:** Předem vytvořený soubor zámku `zamky-zamek/nas-copy.lock` a prázdný `zamceno.log`; na pozadí `flock -x` drží zámek po dobu `sleep 5` (5 s), test počká 1 s a pustí skript s `GB_LOCK_DIR` na `zamky-zamek`.

**Požadovaný assert contract:** Druhá instance skončí kódem 0 a log obsahuje text „jiná instance už běží“. Nakonec test počká na proces, který zámek drží.

**Meze:** Závisí na časování (náskok 1 s, držení 5 s) a na dostupném `flock`. Že druhá instance nic nezkopírovala, se zvlášť nekontroluje (cíl stejně neexistuje). Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

### Vlastní funkce

<a id="symbol-eb0af14471ccd02b"></a>
#### `ok`

**ID:** `SYMBOL-eb0af14471ccd02b` · **Umístění:** `25` · **Zmrazený rozsah (historie):** `24–26` · **Role:** pomocná definice

Vypíše zelený řádek se značkou ✓ a textem z prvního argumentu a zvýší počítadlo `OK` o 1. Podle míst volání ve zdroji se volá ve všech 5 oddílech modulu.

<a id="symbol-fb49af5f56cb0a0a"></a>
#### `bad`

**ID:** `SYMBOL-fb49af5f56cb0a0a` · **Umístění:** `26` · **Zmrazený rozsah (historie):** `26–27` · **Role:** pomocná definice

Vypíše červený řádek se značkou ✗ a textem z prvního argumentu a zvýší počítadlo `BAD` o 1. Hodnota `BAD` rozhoduje o návratovém kódu skriptu (ř. 178). Podle míst volání ve zdroji se volá ve všech 5 oddílech modulu.

<a id="symbol-a5ff07a0422ad5fc"></a>
#### `head2`

**ID:** `SYMBOL-a5ff07a0422ad5fc` · **Umístění:** `27` · **Zmrazený rozsah (historie):** `27–180` · **Role:** pomocná definice

Vypíše prázdný řádek a tučný nadpis z prvního argumentu; nic nepočítá. Podle míst volání ve zdroji se volá ve všech 5 oddílech modulu.

## Modul 2: `test-zmereny-cil_2026_09_23.sh`

**Zdroj:** `scripts/tests/test-zmereny-cil_2026_09_23.sh` · **Jazyk:** shell (`bash`)

Skript (23. 9. 2026) podle komentáře hlídá, že chybová hláška `scripts/server/backup-server.sh` při zakládání struktury na cíli měří, a nehádá: dřívější text „(práva? read-only mount?)“ nahradilo volání `_zmer_cil`, které má i `scripts/backup-to-nas.sh` (popis skriptů viz [reference záloh serveru a NAS](../provoz/server-nas-zalohy.md)). Komentář říká, že test celou zálohu nepouští a ze skriptů vytahuje jen funkci `_zmer_cil`. `KOREN` je složka `scripts`, `SERVER` a `NAS` jsou cesty k oběma skriptům, `T` je dočasná složka s `trap` úklidem. Návratový kód je 1, když `BAD` není 0 (ř. 108). Shellový soubor nemá ve zmrazeném inventáři vlastní identitu modulu (C1 v něm vede jen funkce), proto oddíly níže nemají ID ani kotvu; popis oddílů je ruční četba zdroje.

### Oddíly skriptu (bez vlastního ID)

#### Oddíl 1 – Hláška u zakládání struktury už nehádá

**Řádky:** `46–58`

**Příprava:** Dva `grep -q` nad `backup-server.sh`.

**Požadovaný assert contract:** Skript neobsahuje text „práva? read-only mount?“ a obsahuje řádek `|| fail "nejde založit strukturu v $OUT — $(_zmer_cil "$DEST_ROOT")"` (vzor v základním regulárním výrazu, `$` escapované).

**Meze:** Kontroluje jen přítomnost a nepřítomnost textu; kde ve skriptu řádek leží a zda se provede, neověřuje. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 2 – Obě verze `_zmer_cil` jsou stejné

**Řádky:** `60–72`

**Příprava:** [`vytahni_funkci`](#symbol-e6ff11f95515d9eb) nad oběma skripty.

**Požadovaný assert contract:** Výtah ze `backup-server.sh` není prázdný a `diff` výtahů obou skriptů skončí 0 (text shodný znak po znaku).

**Meze:** Výtah sahá od řádku `_zmer_cil() {` po první další řádek začínající `}`; kód mimo tento úsek se nesrovnává. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 3 – Funkce opravdu měří

**Řádky:** `74–95`

**Příprava:** Složka `T/cil` s právy 555 a výstup [`zmer_pomoci`](#symbol-d530701e90b069ea) nad `backup-server.sh` a touto složkou.

**Požadovaný assert contract:** Výstup obsahuje `mode=555`, `vlastnik=<UID>:`, `píše sem uid=<UID>` (UID z `id -u`) a neobsahuje otazník.

**Meze:** Spouští jen verzi ze `backup-server.sh` (shodu s druhým skriptem dokládá oddíl 2 textově). Jiné části hlášky neověřuje. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 4 – Měření nesmí shodit hlášení chyby

**Řádky:** `97–105`

**Příprava:** [`zmer_pomoci`](#symbol-d530701e90b069ea) nad neexistující složkou `T/tohle-tam-neni`.

**Požadovaný assert contract:** Návratový kód přiřazení výstupu (tedy kód `zmer_pomoci`) je 0 a výstup není prázdný.

**Meze:** Obsah textu nad neexistujícím cílem neověřuje. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

### Vlastní funkce

<a id="symbol-300d123ceb419ae4"></a>
#### `ok`

**ID:** `SYMBOL-300d123ceb419ae4` · **Umístění:** `28` · **Zmrazený rozsah (historie):** `28–29` · **Role:** pomocná definice

Vypíše zelený řádek se značkou ✓ a textem z prvního argumentu a zvýší počítadlo `OK` o 1. Podle míst volání ve zdroji se volá ve všech 4 oddílech modulu.

<a id="symbol-b4782104abe3c21e"></a>
#### `bad`

**ID:** `SYMBOL-b4782104abe3c21e` · **Umístění:** `29` · **Zmrazený rozsah (historie):** `29–30` · **Role:** pomocná definice

Vypíše červený řádek se značkou ✗ a textem z prvního argumentu a zvýší počítadlo `BAD` o 1. Hodnota `BAD` rozhoduje o návratovém kódu skriptu (ř. 108). Podle míst volání ve zdroji se volá ve všech 4 oddílech modulu.

<a id="symbol-979b28225d032f91"></a>
#### `head2`

**ID:** `SYMBOL-979b28225d032f91` · **Umístění:** `30` · **Zmrazený rozsah (historie):** `30–39` · **Role:** pomocná definice

Vypíše prázdný řádek a tučný nadpis z prvního argumentu; nic nepočítá. Podle míst volání ve zdroji se volá ve všech 4 oddílech modulu.

<a id="symbol-e6ff11f95515d9eb"></a>
#### `vytahni_funkci`

**ID:** `SYMBOL-e6ff11f95515d9eb` · **Umístění:** `37–39` · **Zmrazený rozsah (historie):** `37–109` · **Role:** pomocná definice

Vypíše ze skriptu v prvním argumentu (`sed -n`) řádky od `_zmer_cil() {` po první další řádek začínající `}`; komentář nad ní říká, že skript se celý nenačítá, protože by pustil zálohu. Podle míst volání ve zdroji se volá v oddílu 2, ve funkci [`zmer_pomoci`](#symbol-d530701e90b069ea).

<a id="symbol-d530701e90b069ea"></a>
#### `zmer_pomoci`

**ID:** `SYMBOL-d530701e90b069ea` · **Umístění:** `41–44` · **Zmrazený rozsah (historie):** `40–109` · **Zmrazený název (historie):** `vytahni_funkci.zmer_pomoci` · **Role:** pomocná definice

Vytáhne definici přes [`vytahni_funkci`](#symbol-e6ff11f95515d9eb) ze skriptu v prvním argumentu a v novém `bash -c` ji spustí s voláním `_zmer_cil` nad složkou z druhého argumentu; vrací výstup a návratový kód tohoto `bash`. Podle míst volání ve zdroji se volá v oddílech 3 a 4.

## Modul 3: `test_backup_part_2026_09_25.sh`

**Zdroj:** `scripts/tests/test_backup_part_2026_09_25.sh` · **Jazyk:** shell (`bash`)

Skript (25. 9. 2026, SECOPS02, V1-H1) podle komentáře hlídá useknutou zálohu: `scripts/backup.sh` dřív psal dump rovnou pod finální jméno a `backup-to-nas.sh` mohl zkopírovat gzip-validní, ale useknutý soubor a zapsat potvrzenku (popis skriptů viz [reference aplikační zálohy](../provoz/zalohy-aplikace.md) a [reference záloh serveru a NAS](../provoz/server-nas-zalohy.md)). Výčet tvrzení v hlavičce uvádí body 1–7 a 9; oddíly 8 a 10 v něm nejsou. `KOREN` je složka `scripts`, `T` dočasná složka s `trap` úklidem. Podvržený `docker` (heredoc ř. 53–98) po `shift 2` obslouží `pg_dump` (hlavička dumpu a podle `FAKE_PG`: `ok` = 15 000 B náhodných dat v base64, závěrečná značka a kód 0; `useknuty` = 5 000 B a kód 1; `useknuty0` = 15 000 B bez závěrečné značky a kód 0), `tar` (gzip 4 000 B, při `FAKE_UP=spadl` u `uploads` useknutý proud a kód 1), `cat` (jeden syntetický řádek deníku odvolání), `test` a trojstavovou sondu `sh` (podle `FAKE_LED` a `FAKE_MR`); jiný příkaz skončí 99. Podvržené `mountpoint` končí 0 a `findmnt` vypíše `nfs`. Ve výpisu `pg_dump` je syntetický klíč `\unrestrict` (hodnota se neopisuje). Návratový kód je 0 jen při `BAD` 0, jinak 1 (ř. 386–387). Shellový soubor nemá ve zmrazeném inventáři vlastní identitu modulu (C1 v něm vede jen funkce), proto oddíly níže nemají ID ani kotvu; popis oddílů je ruční četba zdroje. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené rozsahy jsou uvedené jen jako historie.

### Oddíly skriptu (bez vlastního ID)

#### Oddíl 1 – Úspěšný běh: tři soubory, značka `.done`, žádný `.part`

**Řádky:** `148–162`

**Příprava:** Svět `s1` z [`novy_svet`](#symbol-d7f0b892d58865e8); [`zaloha`](#symbol-497a7c76bec54b91) s `FAKE_PG=ok`, `FAKE_UP=ok`, `FAKE_MR=ano`; razítko `ST1` je poslední z [`razitka`](#symbol-3f9114bdc2d10025).

**Požadovaný assert contract:** `backup.sh` skončí 0; v `daily/` jsou `uploads_ST1.tar.gz` a `model_registry_ST1.tar.gz` (DB soubor plyne z neprázdného razítka) a `set_ST1.done`; žádný `*.part`; `backup_status.json` je neprázdný.

**Meze:** Obsah souborů ani řádky v `.done` nekontroluje. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 2 – Spadlý `pg_dump`: nic useknutého, NAS vezme předchozí sadu

**Řádky:** `165–185`

**Příprava:** Týž svět `s1` po pauze 1,1 s (jiné razítko, rozlišení 1 s), vyprázdněný `backup_status.json`; [`zaloha`](#symbol-497a7c76bec54b91) s `FAKE_PG=useknuty`, potom [`kopie_na_nas`](#symbol-952badef06c98c6f).

**Požadovaný assert contract:** `backup.sh` skončí nenulou, v `daily/` zůstane právě jedno razítko DB souboru, žádný `.part` a `backup_status.json` zůstane prázdný. Kopie skončí 0, na NAS jsou `glucobite_ST1.sql.gz` a `uploads_ST1.tar.gz` a právě jeden DB dump.

**Meze:** Že jediné zbylé razítko je právě `ST1`, říká jen zpráva `ok`; kód kontroluje počet. Výběr sady podle značky `.done` se ověřuje jen výsledkem na NAS. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 3 – Spadlý `pg_dump` a stará předchozí sada: žádná potvrzenka

**Řádky:** `188–200`

**Příprava:** Svět `s3`, ruční úplná sada se značkou z [`sada_rucne`](#symbol-1f5064ad534416ef) s razítkem o 30 h starším; [`zaloha`](#symbol-497a7c76bec54b91) s `FAKE_PG=useknuty` a [`kopie_na_nas`](#symbol-952badef06c98c6f).

**Požadovaný assert contract:** Obě skončí nenulou, stav kopie (`nas_status.json`) zůstane prázdný a deník selhání obsahuje `"consecutive":1`.

**Meze:** Hranici stáří (kolik hodin je ještě čerstvé) test nezkouší, jen 30 h. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 4 – DB v pořádku, uploads selžou: bez `.done`

**Řádky:** `203–222`

**Příprava:** Svět `s4`, ruční úplná sada o 1 h starší (`PRED`); [`zaloha`](#symbol-497a7c76bec54b91) s `FAKE_PG=ok` a `FAKE_UP=spadl`, potom [`kopie_na_nas`](#symbol-952badef06c98c6f).

**Požadovaný assert contract:** `backup.sh` skončí nenulou; nová sada (poslední razítko různé od `PRED`) buď neexistuje, nebo nemá `.done`; žádný `uploads_*` mimo `PRED`, žádný `.part`. Kopie skončí 0, na NAS jsou DB a uploads sady `PRED` a právě jeden DB dump.

**Meze:** Nepřítomnost cizího `uploads_*` se zjišťuje `grep -qv` nad výpisem názvů. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 5 – Dump bez závěrečné značky je selhání

**Řádky:** `225–232`

**Příprava:** Svět `s5`; [`zaloha`](#symbol-497a7c76bec54b91) s `FAKE_PG=useknuty0` (kód 0, chybí značka konce dumpu).

**Požadovaný assert contract:** `backup.sh` skončí nenulou a v `daily/` není DB soubor, `.part` ani `set_*.done`.

**Meze:** Jiné tvary poškozeného dumpu nezkouší. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 6 – Starý zapomenutý `.part` se uklidí

**Řádky:** `235–243`

**Příprava:** Svět `s6`, soubor `glucobite_20260101_030000.sql.gz.part` s časem změny o 1 den zpět; [`zaloha`](#symbol-497a7c76bec54b91) s `FAKE_PG=ok`.

**Požadovaný assert contract:** `backup.sh` skončí 0 a starý `.part` už neexistuje.

**Meze:** Mladší `.part` (běh, který ještě probíhá) nezkouší. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 7 – Přechodná tolerance starých sad bez `.done`

**Řádky:** `246–259`

**Příprava:** Světy `s7` a `s7b`, každý s ruční sadou o 1 h starší bez `.done` ([`sada_rucne`](#symbol-1f5064ad534416ef) s druhým argumentem 0); [`kopie_na_nas`](#symbol-952badef06c98c6f) bez a s `NAS_COPY_ALLOW_LEGACY=0`.

**Požadovaný assert contract:** Bez proměnné: kód 0, DB soubor na NAS a neprázdný stav kopie. S `NAS_COPY_ALLOW_LEGACY=0`: kód nenulový a stav kopie prázdný.

**Meze:** Kopii souboru uploads v toleranci neověřuje. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 8 – Statika: pull nestahuje rozepsané `.part`

**Řádky:** `262–268`

**Příprava:** Řádky `scripts/nas/pull-from-server.sh` bez komentářů.

**Požadovaný assert contract:** Obsahují `--exclude='*.part'`.

**Meze:** Jen statika; komentář odkazuje na koncový test tahu v `scripts/server/tests/test-pull-chain.sh` (jiná dávka, zde nečten). Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 9 – Deník odvolání v `.done` jde i na NAS

**Řádky:** `271–334`

**Příprava:** Část 9: svět `s9`, [`zaloha`](#symbol-497a7c76bec54b91) s `FAKE_LED=ano` a [`kopie_na_nas`](#symbol-952badef06c98c6f). Část 9b: svět `s9b`, pauza 1,1 s, `FAKE_LED=ne`. Část 9c: ruční sada o 1 h starší a do `.done` připsaný deník `… 123` bez souboru. Část 9d: ruční sada, deník (gzip 300 B) s řádkem v `.done` podle skutečné velikosti, na NAS pět starých deníků z 1.–5. 1. 2026 a [`kopie_na_nas`](#symbol-952badef06c98c6f) s `NAS_COPY_KEEP=3`.

**Požadovaný assert contract:** 9: zálohový běh skončí 0, deník `erasure_ledger_ST9.tar.gz` je v `daily/` i jako řádek `.done` (předpoklad); kopie skončí 0, deník je na NAS se stejným SHA-256, na NAS není `.part` a stav kopie je neprázdný. 9b: kód 0 a `.done` deník neuvádí; kopie skončí 0, stav je neprázdný a na NAS žádný deník není. 9c: kopie skončí nenulou, stav zůstane prázdný a deník selhání má `"consecutive":1`. 9d: kód 0, na NAS zůstanou 3 deníky a nejnovější je mezi nimi.

**Meze:** Účel pauzy 1,1 s v části 9b (nový svět) zdroj nevysvětluje. Rotaci ověřuje jen počtem a přítomností nejnovějšího deníku. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 10 – Měření nenalezených potravin v `.done` jde i na NAS

**Řádky:** `337–381`

**Příprava:** Část 10a: svět `s10`, sada z [`nf_sada`](#novy-symbol-test-backup-part-2026-09-25-nf-sada) o 1 h starší a [`kopie_na_nas`](#symbol-952badef06c98c6f). Část 10b: ruční sada a v `.done` řádek `food_not_found_… 40` bez souboru. Část 10c: sada z [`nf_sada`](#novy-symbol-test-backup-part-2026-09-25-nf-sada), na NAS pět starých souborů měření a kopie s `NAS_COPY_KEEP=3`.

**Požadovaný assert contract:** 10a: kód 0, soubor měření je na NAS se stejným SHA-256 a stav kopie je neprázdný. 10b: kód 0, neprázdný stav, DB soubor na NAS a v logu kopie řádek odpovídající `VAROVÁNÍ: sada .* food_not_found_`. 10c: kód 0, na NAS zůstanou 3 soubory měření a nejnovější je mezi nimi.

**Meze:** Komentář uvádí, že před opravou z 28. 10. 2026 části 10a a 10c padaly; to test nedokládá. V části 10b se ověřuje jen DB soubor na NAS, uploads ne. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

### Vlastní funkce

<a id="symbol-09ff4b13db835ad7"></a>
#### `ok`

**ID:** `SYMBOL-09ff4b13db835ad7` · **Umístění:** `40` · **Zmrazený rozsah (historie):** `40–60` · **Role:** pomocná definice

Vypíše zelený řádek se značkou ✓ a textem z prvního argumentu a zvýší počítadlo `OK` o 1. Podle míst volání ve zdroji se volá ve všech 10 oddílech modulu.

<a id="symbol-65ac8cd5af3606a7"></a>
#### `bad`

**ID:** `SYMBOL-65ac8cd5af3606a7` · **Umístění:** `41` · **Zmrazený rozsah (historie):** `41–60` · **Zmrazený název (historie):** `ok.bad` · **Role:** pomocná definice

Vypíše červený řádek se značkou ✗ a textem z prvního argumentu a zvýší počítadlo `BAD` o 1. Hodnota `BAD` rozhoduje o návratovém kódu skriptu (ř. 386–387). Podle míst volání ve zdroji se volá ve všech 10 oddílech modulu.

<a id="symbol-afad005179c59c07"></a>
#### `head2`

**ID:** `SYMBOL-afad005179c59c07` · **Umístění:** `42` · **Zmrazený rozsah (historie):** `42–60` · **Zmrazený název (historie):** `ok.bad.head2` · **Role:** pomocná definice

Vypíše prázdný řádek a tučný nadpis z prvního argumentu; nic nepočítá. Podle míst volání ve zdroji se volá ve všech 10 oddílech modulu.

<a id="symbol-d7f0b892d58865e8"></a>
#### `novy_svet`

**ID:** `SYMBOL-d7f0b892d58865e8` · **Umístění:** `105–112` · **Zmrazený rozsah (historie):** `104–142` · **Role:** pomocná definice

Pro jméno scénáře z prvního argumentu nastaví globální `BASE` (`T/<jméno>/backups`), `MNT` (NAS), `STAV` (stav kopie) a `SVET`, založí `daily/` a složku NAS a vytvoří prázdný log zálohy, `backup_status.json`, stav kopie, log kopie a deník selhání. Nic nevrací. Podle míst volání ve zdroji se volá v oddílech 1, 3, 4, 5, 6, 7, 9 a 10.

<a id="symbol-497a7c76bec54b91"></a>
#### `zaloha`

**ID:** `SYMBOL-497a7c76bec54b91` · **Umístění:** `114–120` · **Zmrazený rozsah (historie):** `113–132` · **Zmrazený název (historie):** `novy_svet.zaloha` · **Role:** pomocná definice

Spustí skutečný `backup.sh` s podvrženými příkazy na začátku `PATH` a s `GB_BACKUP_BASE`, `GB_BACKUP_LOG` a `GB_BACKUP_STATUS` ve světě nastaveném funkcí `novy_svet`; výstup zahodí a vrací kód skriptu. Proměnné `FAKE_*` předává volající před jménem funkce. Podle míst volání ve zdroji se volá v oddílech 1, 2, 3, 4, 5, 6 a 9.

<a id="symbol-952badef06c98c6f"></a>
#### `kopie_na_nas`

**ID:** `SYMBOL-952badef06c98c6f` · **Umístění:** `122–132` · **Zmrazený rozsah (historie):** `121–137` · **Zmrazený název (historie):** `novy_svet.kopie_na_nas` · **Role:** pomocná definice

Spustí skutečný `backup-to-nas.sh` s podvrženými příkazy, zámkem v `T/z`, neexistujícím konfiguračním souborem, cílem `MNT`, zdrojem `BASE/daily`, logem, stavem `STAV` a deníkem selhání světa; výstup zahodí a vrací kód skriptu. Podle míst volání ve zdroji se volá v oddílech 2, 3, 4, 7, 9 a 10.

<a id="symbol-3f9114bdc2d10025"></a>
#### `razitka`

**ID:** `SYMBOL-3f9114bdc2d10025` · **Umístění:** `134–137` · **Zmrazený rozsah (historie):** `133–142` · **Zmrazený název (historie):** `novy_svet.razitka` · **Role:** pomocná definice

Vypíše seřazená (`LC_ALL=C`) razítka `RRRRMMDD_HHMMSS` z názvů `glucobite_*.sql.gz` v `BASE/daily`; chyby `ls` zahodí. Podle míst volání ve zdroji se volá v oddílech 1, 2, 4, 5 a 9.

<a id="symbol-1f5064ad534416ef"></a>
#### `sada_rucne`

**ID:** `SYMBOL-1f5064ad534416ef` · **Umístění:** `139–145` · **Zmrazený rozsah (historie):** `138–142` · **Zmrazený název (historie):** `novy_svet.razitka.sada_rucne` · **Role:** pomocná definice

Vyrobí ručně úplnou sadu s razítkem z prvního argumentu: gzip dumpu s hlavičkou, 15 000 B náhodných dat v base64 a závěrečnou značkou, gzip 4 000 B jako `uploads_` a při druhém argumentu 1 prázdnou značku `set_<razítko>.done`. Soubor `model_registry_` nevyrábí. Podle míst volání ve zdroji se volá v oddílech 3, 4, 7, 9 a 10, ve funkci [`nf_sada`](#novy-symbol-test-backup-part-2026-09-25-nf-sada).

<a id="novy-symbol-test-backup-part-2026-09-25-nf-sada"></a>
#### Nový symbol mimo zmrazený inventář: `nf_sada`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `342–346` · **Původní název:** `nf_sada`

Funkce z 28. 10. 2026 (oddíl 10). Vyrobí úplnou sadu přes [`sada_rucne`](#symbol-1f5064ad534416ef) s `.done`, přidá `food_not_found_<razítko>.json.gz` (gzip malého JSON) a připíše jeho název a velikost do `.done`. Podle míst volání ve zdroji se volá v oddílu 10.

## Modul 4: `test_build_apk_historie_2026_09_29.py`

**Zdroj:** `scripts/tests/test_build_apk_historie_2026_09_29.py` · **Jazyk:** Python (pytest)

Modul (29. 9. 2026, TOOLS) podle docstringu hlídá, že `mobile/build-apk.ps1` odkládá každé APK do složky `APK - history` s podsložkou verze a souborem README a že standardem je jedno univerzální APK. Docstring říká, že PowerShell v sandboxu není a test je statický: čte `build-apk.ps1` jako text (popis skriptu viz [reference sestavovacího skriptu APK](../provoz/build-apk-skript.md)). Případ 12 navíc čte `docs/changelog/CHANGELOG-APK.md` a `mobile/pubspec.yaml`, případy 13 a 14 `.gitignore` a případ 14 načítá a vykonává cizí testový modul `backend/tests/test_zadne_heslo_v_docs_2026_09_2x.py`. Ve složce `scripts/tests` není `conftest.py` ani konfigurace pytest; modul žádnou fixture z conftestu nežádá a z vestavěných používá jen `tmp_path`, kde je uvedeno. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-d49ba418d0df0b0b"></a>
#### 1. Skript sestavení je čisté ASCII

**ID:** `SYMBOL-d49ba418d0df0b0b` · **Funkce:** `39–43` · **Původní název:** `test_ps1_je_ciste_ascii`

**Příprava:** Bajty `build-apk.ps1`.

**Požadovaný assert contract:** Žádný bajt není větší než `0x7F`; při chybě zpráva uvádí čísla řádků (nejvýš 20).

**Meze:** Kontroluje bajty, ne kódování; o čtení v PowerShellu 5.1 mluví jen komentář. Vazba: bez CALC (test čte nebo spouští text provozního skriptu; žádný volaný symbol není v `symbol_names` výpočetních karet).

<a id="symbol-f808bf087378343d"></a>
#### 2. Jednotné konce řádků

**ID:** `SYMBOL-f808bf087378343d` · **Funkce:** `46–50` · **Původní název:** `test_ps1_ma_jednotne_konce_radku`

**Příprava:** Bajty `build-apk.ps1`, počty `\r\n` a `\n`.

**Požadovaný assert contract:** Počet CRLF je 0, nebo se rovná počtu LF (všechny konce CRLF).

**Meze:** Samostatné `\r` nekontroluje. Vazba: bez CALC (test čte nebo spouští text provozního skriptu; žádný volaný symbol není v `symbol_names` výpočetních karet).

<a id="symbol-cf2733f2939c4089"></a>
#### 3. Blok historie APK obsahuje svá místa

**ID:** `SYMBOL-cf2733f2939c4089` · **Funkce:** `77–78` · **Dekorátor:** ř. 56–76 · **Původní název:** `test_blok_historie_obsahuje`

**Příprava:** Parametr `kus`: 13 textů (nadpis `APK - HISTORY`, cesta ke složce historie, funkce `Slozka-Historie`, `Vytah-Changelogu` a `Git-Info`, formát jména souboru, volba `arm64`/`univerzalni`, kopie bez přepisu, SHA-256 kopie a porovnání s originálem, čtení changelogu v UTF-8, zápis bez BOM a cesta k `README.md`); text z [`_ps1`](#symbol-1cce6efc790a15f7).

**Požadovaný assert contract:** Každý z 13 textů je v textu skriptu.

**Meze:** Hledá řetězce kdekoli ve skriptu; umístění v bloku historie ani pořadí neověřuje. Vazba: bez CALC (test čte nebo spouští text provozního skriptu; žádný volaný symbol není v `symbol_names` výpočetních karet).

<a id="symbol-2ba02ea1bab89148"></a>
#### 4. README historie má své sekce

**ID:** `SYMBOL-2ba02ea1bab89148` · **Funkce:** `95–96` · **Dekorátor:** ř. 81–94 · **Původní název:** `test_readme_ma_sekci`

**Příprava:** Parametr `sekce`: 9 textů (`## Build`, řádky tabulky `Git commit`, `SHA-256` a `Otisk zdroju (G5b)`, sekce povinného bloku, výtahu z changelogu, ověření po instalaci a evidence a odkaz na `EVIDENCE-BUILDU-APK.md`); text z [`_ps1`](#symbol-1cce6efc790a15f7).

**Požadovaný assert contract:** Každý z 9 textů je v textu skriptu.

**Meze:** Kontroluje text skriptu, ne vygenerovaný README. Vazba: bez CALC (test čte nebo spouští text provozního skriptu; žádný volaný symbol není v `symbol_names` výpočetních karet).

<a id="symbol-dbd8fb8bbfebcc9a"></a>
#### 5. Pořadí: evidence, historie, hotovo

**ID:** `SYMBOL-dbd8fb8bbfebcc9a` · **Funkce:** `99–105` · **Původní název:** `test_poradi_evidence_pak_historie_pak_hotovo`

**Příprava:** Text z [`_ps1`](#symbol-1cce6efc790a15f7).

**Požadovaný assert contract:** První výskyt `$evidenceOk = Zapis-Evidenci -Path $Evidence` předchází prvnímu výskytu `Head 'APK - HISTORY'` a ten předchází `"  HOTOVO  $ApkPath"`; chybějící text vyvolá `ValueError`.

**Meze:** Porovnává první výskyty v textu. Vazba: bez CALC (test čte nebo spouští text provozního skriptu; žádný volaný symbol není v `symbol_names` výpočetních karet).

<a id="symbol-fea1e3fe70ebf64c"></a>
#### 6. Existující podsložka se nepřepisuje

**ID:** `SYMBOL-fea1e3fe70ebf64c` · **Funkce:** `108–115` · **Původní název:** `test_existujici_podslozka_se_neprepisuje`

**Příprava:** Tělo funkce `Slozka-Historie` z [`_ps1`](#symbol-1cce6efc790a15f7) (regulární výraz po první řádek `}`).

**Požadovaný assert contract:** Funkce existuje a její tělo obsahuje `if (-not (Test-Path -LiteralPath $zaklad)) { return $zaklad }`, `while (Test-Path -LiteralPath $kandidat)`, `$Arch` a `yyyy-MM-dd_HHmm`.

**Meze:** Jen přítomnost textu. Vazba: bez CALC (test čte nebo spouští text provozního skriptu; žádný volaný symbol není v `symbol_names` výpočetních karet).

<a id="symbol-05bf34df45b0031f"></a>
#### 7. Selhání historie neshodí skript

**ID:** `SYMBOL-05bf34df45b0031f` · **Funkce:** `118–126` · **Původní název:** `test_selhani_historie_neshodi_skript`

**Příprava:** Úsek textu z [`_ps1`](#symbol-1cce6efc790a15f7) od `Head 'APK - HISTORY'` po `"  HOTOVO  $ApkPath"`.

**Požadovaný assert contract:** Úsek obsahuje `try {`, `catch {` a `APK - HISTORY SE NEPODARILA` a neobsahuje `Die ` ani `exit 1`.

**Meze:** Docstring mluví o hlasité chybě kopie; test hlasitost jinak než textem hlášky neověřuje. Vazba: bez CALC (test čte nebo spouští text provozního skriptu; žádný volaný symbol není v `symbol_names` výpočetních karet).

<a id="symbol-065e9340726546e1"></a>
#### 8. Kontrolní seznam je jeden pro obrazovku i README

**ID:** `SYMBOL-065e9340726546e1` · **Funkce:** `129–135` · **Původní název:** `test_kontrolni_seznam_je_jeden_pro_obrazovku_i_readme`

**Příprava:** Text z [`_ps1`](#symbol-1cce6efc790a15f7).

**Požadovaný assert contract:** `foreach ($bod in $KontrolniSeznam)` je v textu právě dvakrát; `$KontrolniSeznam = @(` stojí před `Head 'APK - HISTORY'`; řádky mimo komentáře neobsahují `PRESNE stejne cislo`.

**Meze:** Že oba cykly patří obrazovce a README, plyne jen z názvu. Vazba: bez CALC (test čte nebo spouští text provozního skriptu; žádný volaný symbol není v `symbol_names` výpočetních karet).

<a id="symbol-b1f449924a218050"></a>
#### 9. Git jen pro čtení

**ID:** `SYMBOL-b1f449924a218050` · **Funkce:** `141–153` · **Zmrazený rozsah (historie):** `141–148` · **Původní název:** `test_git_jen_read_only`

**Příprava:** Volání `& $git…Source …` v textu z [`_ps1`](#symbol-1cce6efc790a15f7) (regulární výraz `\$git\w*`).

**Požadovaný assert contract:** Volání je právě 7 (komentář: 4 přes `$git` a 3 přes `$gitL10n`); každé obsahuje `rev-parse`, `status` nebo `diff --quiet` a žádné `commit`, `push`, `checkout`, `add`, `reset`, `fetch`, `pull`, `stash`, `clean`, `apply`, `restore` ani `switch`; text obsahuje `--no-optional-locks` a každé volání přes `$gitL10n` jím začíná.

**Meze:** Volání git jinou cestou než `& $git….Source` nevidí. Docstring sousedního nového případu (`3 místo 6`) popisuje stav při opravě BU-8, ne dnešní počet; viz nový symbol níže. Vazba: bez CALC (test čte nebo spouští text provozního skriptu; žádný volaný symbol není v `symbol_names` výpočetních karet).

<a id="symbol-bc44d041e7b56554"></a>
#### 10. Výchozí build bez `-Arm64` je univerzální

**ID:** `SYMBOL-bc44d041e7b56554` · **Funkce:** `168–178` · **Zmrazený rozsah (historie):** `154–161` · **Původní název:** `test_vychozi_build_bez_arm64_je_univerzalni`

**Příprava:** Text z [`_ps1`](#symbol-1cce6efc790a15f7) a regulární výraz větví `if ($Arm64)` a `else`.

**Požadovaný assert contract:** Větev `else` staví `flutter build apk --release`, volitelně s `$GbDartDefine`, bez `--target-platform`.

**Meze:** Komentář uvádí, že od 27. 10. 2026 příkaz nese `$GbDartDefine`; obsah této proměnné test neřeší. Vazba: bez CALC (test čte nebo spouští text provozního skriptu; žádný volaný symbol není v `symbol_names` výpočetních karet).

<a id="symbol-34ff054e79b9d6da"></a>
#### 11. Nápověda říká standard a historii

**ID:** `SYMBOL-34ff054e79b9d6da` · **Funkce:** `181–187` · **Zmrazený rozsah (historie):** `164–170` · **Původní název:** `test_napoveda_rika_standard_univerzalni_a_historii`

**Příprava:** Text z [`_ps1`](#symbol-1cce6efc790a15f7) před `[CmdletBinding()]`.

**Požadovaný assert contract:** Nápověda obsahuje `JEDNO UNIVERZALNI APK` a `APK - history` a úsek mezi `.PARAMETER Arm64` a `.PARAMETER Force` obsahuje `NENI standard`.

**Meze:** Jen text nápovědy. Vazba: bez CALC (test čte nebo spouští text provozního skriptu; žádný volaný symbol není v `symbol_names` výpočetních karet).

<a id="symbol-1ab5861e24d34e80"></a>
#### 12. Výtah changelogu vezme právě jednu sekci

**ID:** `SYMBOL-1ab5861e24d34e80` · **Funkce:** `200–210` · **Zmrazený rozsah (historie):** `183–193` · **Původní název:** `test_vytah_changelogu_vezme_prave_jednu_sekci`

**Příprava:** Vzor z [`_regex_z_ps1`](#symbol-7e1a2eb1850a4125) (`\z` převedené na `\Z`), verze z `mobile/pubspec.yaml` a text `CHANGELOG-APK.md`.

**Požadovaný assert contract:** Vzor se verzí najde sekci, která začíná `## [<verze>]`, neobsahuje další `\n## [` a má víc než 3 řádky.

**Meze:** Závisí na současném obsahu changelogu a verzi v `pubspec.yaml`; regulární výraz běží v Pythonu, ne v .NET. Vazba: bez CALC (test čte nebo spouští text provozního skriptu; žádný volaný symbol není v `symbol_names` výpočetních karet).

<a id="symbol-4803e41202b4e8ea"></a>
#### 13. `.gitignore` má výslovný řádek pro APK historie

**ID:** `SYMBOL-4803e41202b4e8ea` · **Funkce:** `226–229` · **Zmrazený rozsah (historie):** `209–212` · **Původní název:** `test_gitignore_ma_vyslovny_radek`

**Příprava:** Řádky `.gitignore` bez okrajových mezer.

**Požadovaný assert contract:** Je mezi nimi `APK - history/**/*.apk` a žádný řádek nezačíná `!` s `.apk` (bez ohledu na velikost písmen).

**Meze:** Kontroluje text, git se nespouští. Vazba: bez CALC (test čte nebo spouští text provozního skriptu; žádný volaný symbol není v `symbol_names` výpočetních karet).

<a id="symbol-0901baa46af0b2e2"></a>
#### 14. Historie APK: APK ignorované, README ne

**ID:** `SYMBOL-0901baa46af0b2e2` · **Funkce:** `241–244` · **Dekorátor:** ř. 232–240 · **Zmrazený rozsah (historie):** `224–227` · **Původní název:** `test_gitignore_historie`

**Příprava:** Parametry `cesta` a `ignorovano`: 4 cesty (dvě APK v podsložkách verze ⇒ `True`, dva `README.md` ⇒ `False`); pravidla `.gitignore` přes [`_gitignore_parser`](#symbol-505bb71534f2bff7).

**Požadovaný assert contract:** `ignor(pravidla, cesta) is not None` se rovná očekávané hodnotě.

**Meze:** Výsledek dává parser cizího testového modulu, ne git. Vazba: bez CALC (test čte nebo spouští text provozního skriptu; žádný volaný symbol není v `symbol_names` výpočetních karet).

### Vlastní pomocné definice

<a id="pymodule-scripts-tests-test-build-apk-historie-2026-09-29"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:scripts/tests/test_build_apk_historie_2026_09_29.py` · **Umístění:** `1–244` · **Role:** registrační kořen

Registrační kořen modulu: pytest modul jako jednotka sběru. Modul nemá `pytestmark`, vlastní fixture ani asynchronní případy. Docstring: požadavek majitele z 29. 9. 2026 na složku historie a jedno APK pro testera i majitele, statický test (parser check podle docstringu spouští majitel; záznam testera se zde neotevřel) a tvrzení „dnes spadne“. Konstanty `_REPO` (kořen repozitáře), `_PS1`, `_GITIGNORE`, `_CHANGELOG` a `_PUBSPEC` nemají vlastní identitu. Importuje `importlib.util`, `re`, `Path` a `pytest`.

<a id="symbol-1cce6efc790a15f7"></a>
#### `_ps1`

**ID:** `SYMBOL-1cce6efc790a15f7` · **Umístění:** `32–33` · **Role:** pomocná definice

Vrátí obsah `mobile/build-apk.ps1` dekódovaný jako ASCII; bajt mimo ASCII vyvolá `UnicodeDecodeError` (chyba místo selhání aserce). Podle výskytu jména ve zdroji ho používá 9 ze 14 případů modulu (č. 3, 4, 5, 6, 7, 8, 9, 10, 11); dále helper [`_regex_z_ps1`](#symbol-7e1a2eb1850a4125), nový symbol [`test_git_jen_read_only_vidi_git_l10n_2026_10_29`](#novy-symbol-test-build-apk-historie-2026-09-29-test-git-jen-read-only-vidi-git-l10n-2026-10-29).

<a id="symbol-7e1a2eb1850a4125"></a>
#### `_regex_z_ps1`

**ID:** `SYMBOL-7e1a2eb1850a4125` · **Umístění:** `193–197` · **Zmrazený rozsah (historie):** `176–180` · **Role:** pomocná definice

V textu z [`_ps1`](#symbol-1cce6efc790a15f7) najde přiřazení `$re = '…' + [regex]::Escape($Verze) + '…'` z funkce `Vytah-Changelogu` a vrátí obě doslovné části vzoru; když tvar chybí, aserce selže se zprávou „uprav test“. Podle výskytu jména ve zdroji ho používá 1 ze 14 případů modulu (č. 12).

<a id="symbol-505bb71534f2bff7"></a>
#### `_gitignore_parser`

**ID:** `SYMBOL-505bb71534f2bff7` · **Umístění:** `216–223` · **Zmrazený rozsah (historie):** `199–206` · **Role:** pomocná definice

Načte přes `importlib` soubor `backend/tests/test_zadne_heslo_v_docs_2026_09_2x.py` pod jménem `_ops09_gitignore`, vykoná ho (`exec_module`) a vrátí jeho funkce [`_nacti_pravidla`](../testy/soukromi-hesla-v-archivu-odhlaseni-tokeny-wearables-a-widget.md#symbol-7cb6aafa54ca681f) a [`_ignorovano`](../testy/soukromi-hesla-v-archivu-odhlaseni-tokeny-wearables-a-widget.md#symbol-d4c59c26f60e6e34) (popis na přijaté stránce). Git se nespouští. Podle výskytu jména ve zdroji ho používá 1 ze 14 případů modulu (č. 14).

<a id="novy-symbol-test-build-apk-historie-2026-09-29-test-git-jen-read-only-vidi-git-l10n-2026-10-29"></a>
#### Nový symbol mimo zmrazený inventář: `test_git_jen_read_only_vidi_git_l10n_2026_10_29`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `156–162` · **Původní název:** `test_git_jen_read_only_vidi_git_l10n_2026_10_29`

Nový případ z 29. 10. 2026 (BU-8) mimo zmrazený inventář. Nad textem z [`_ps1`](#symbol-1cce6efc790a15f7) ověřuje, že existuje aspoň jedno volání `& $gitL10n.Source` a že volání podle `\$git\w*` je víc než volání jen přes `$git.Source`. Docstring uvádí, že starý regulární výraz volání `$gitL10n` neviděl a „počítal 3 místo 6“; jde o historii opravy. Dnes případ 9 téhož modulu vyžaduje 7 volání a jeho komentář uvádí 4 přes `$git`; čtvrté volání (`status … -- mobile`) komentář na ř. 145 přisuzuje K-ZR-2, které `build-apk.ps1` datuje rovněž na 29. 10. 2026. Starý výraz by tedy na dnešním zdroji viděl 4 ze 7 volání. Sám případ žádný počet nekontroluje a počty v docstringu se z dnešního zdroje ověřit nedají.

## Modul 5: `test_n4_provoz_2026_09_28.sh`

**Zdroj:** `scripts/tests/test_n4_provoz_2026_09_28.sh` · **Jazyk:** shell (`bash`)

Skript (28. 9. 2026, N4) podle hlavičky hlídá dva nálezy: SO-NEW-04 (nasazení backendu nesmí neověřené schéma s pouhým řádkem v logu vydávat za „OK“, má skončit kódem 2 „nevíme“) a SO-NEW-05 (selhaná sonda deníku odvolání nebo model-registry v `backup.sh` není „neexistuje“), plus ASCII, konce řádků a `bash -n`. `KOREN` je kořen repozitáře (dvě úrovně nad složkou testu), lze ho přepsat proměnnou `GB_TEST_KOREN` (podle komentáře pro důkaz „dnes spadne“ nad jiným stromem). PowerShell se nespouští: rozhodovací řetěz `$stav` se z `scripts/deploy-backend.ps1` vytáhne a vyhodnotí v bashi (popis nasazení viz [reference nasazení backendu](../provoz/deploy-ssh.md), zálohy viz [reference aplikační zálohy](../provoz/zalohy-aplikace.md)). Podvržený `docker` (heredoc ř. 123–150) po `shift 2` obslouží `pg_dump`, `tar` a `cat` nad `FAKE_APPDATA`, starý tvar sondy `test` a nový tvar `sh -c` se skutečným skriptem sondy; u sondy (`test` i `sh`) při poruše hlášené funkcí `porucha` vypíše na chybový výstup hlášku démona a skončí kódem `FAKE_KOD` (výchozí 125). Návratový kód je 0 jen při `BAD` 0, jinak 1 (ř. 226–227). Shellový soubor nemá ve zmrazeném inventáři vlastní identitu modulu (C1 v něm vede jen funkce), proto oddíly níže nemají ID ani kotvu; popis oddílů je ruční četba zdroje.

### Oddíly skriptu (bez vlastního ID)

#### Oddíl 1 – SO-NEW-04: neověřené schéma není zelená

**Řádky:** `35–110`

**Příprava:** `RETEZ` = řádky `if`/`elseif`/`else` z úseku `deploy-backend.ps1` od `if ($live -ne '200') { $stav = ` po `else { $stav = `; `KONEC` = úsek od `$konec = 0` po řádek `elseif … $konec = 2 }`. Vyhodnocení obstarají [`stav_pro`](#symbol-f3f399bbfea14353) a [`konec_pro`](#symbol-22f23bedc9a1896d); sedm kombinací (live, stav schématu, health, start, G7).

**Požadovaný assert contract:** Řetěz má aspoň 4 řádky; `KONEC` obsahuje přesně řádky `if ($stav -like 'CHYBA*' -or $g7 -eq 'nesoulad') { $konec = 1 }` a `elseif ($g7 -ne 'ok' -or $stav -like 'OVERIT*') { $konec = 2 }`. Kombinace: live 200 a schéma `?` (health 0 nebo 1, start 1) ⇒ kód 2; live 200, schéma `0099`, health 1 ⇒ stav `OK` a kód 0; schéma `0099` a health 0 ⇒ 2; live 500 ⇒ 1; schéma `?`, health i start 0 ⇒ 2; G7 `nevime` při stavu `OK` ⇒ 2. Jediný stav začínající `OK` je holé `OK` a jeho větev obsahuje `$healthOk` i `$schemaStav -ne '?'`; řádky skriptu mimo komentáře neobsahují `'OK (jen log)'`; skript obsahuje text `NASAZENO, NEOVERENO`; `scripts/gb.ps1` obsahuje `STAV: NEVIME (kod 2)` a do dvou řádků za `'backend' {` text `nasazeni probehlo, ale overeni neni uplne`.

**Meze:** Vyhodnocení je bashová náhrada, ne PowerShell; [`konec_pro`](#symbol-22f23bedc9a1896d) je přepis pravidel, jehož shodu se skriptem dokládají jen dvě porovnávané řádky (větev 0 se textově neověřuje). Neznámý tvar podmínky vrátí `NEZNAMA_PODMINKA`, takže kontrola padne. Parser PowerShellu podle hlavičky zůstává ručním krokem. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 2 – SO-NEW-05: selhaná sonda není „neexistuje“

**Řádky:** `113–211`

**Příprava:** Data kontejneru v `T/appdata` (fotka v `uploads/7`, `model-registry/bundle.bin`), syntetický řádek deníku odvolání, [`zaloha`](#symbol-e04e35d296e1877f) pro světy `a`–`f` a [`pocet_done`](#symbol-1a4632b0e28aa008).

**Požadovaný assert contract:** a) sonda deníku selže kódem 125 ⇒ nenulový kód, 0 značek `.done`, prázdný `backup_status.json`, v logu `sonda deníku odvolání` a ne `zatím neexistuje`, žádný `.part`. b) kód 1 ⇒ nenulový kód a 0 `.done`. c) cesta deníku je adresář ⇒ nenulový kód a 0 `.done`. d) selže sonda model-registry ⇒ nenulový kód a 0 `.done`. e) obojí existuje ⇒ kód 0, `.done` s řádky `erasure_ledger_` i `model_registry_`, neprázdný heartbeat a obsah archivu deníku = syntetický řádek. f) nic z toho neexistuje ⇒ kód 0, `.done` bez nich a v logu `zatím neexistuje` i `model-registry neexistuje`.

**Meze:** Komentář u části b) mluví o kódu 1 „bez výstupu“; atrapa i s `FAKE_KOD=1` vypíše na chybový výstup hlášku démona, prázdný zůstává jen standardní výstup sondy. Stav po selhání se ověřuje počtem značek a heartbeatem, ne obsahem sady. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 3 – ASCII `.ps1`, konce řádků a syntaxe

**Řádky:** `214–222`

**Příprava:** `deploy-backend.ps1`, `scripts/backup.sh` a `scripts/dev-sandbox-postgres.sh`.

**Požadovaný assert contract:** `deploy-backend.ps1` nemá bajt mimo ASCII ani CR; `backup.sh` nemá CR; `bash -n` projde u `backup.sh` i `dev-sandbox-postgres.sh`.

**Meze:** `bash -n` kontroluje jen syntaxi, ne chování. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

### Vlastní funkce

<a id="symbol-da0d59a5106d6cfd"></a>
#### `ok`

**ID:** `SYMBOL-da0d59a5106d6cfd` · **Umístění:** `27` · **Zmrazený rozsah (historie):** `27–62` · **Role:** pomocná definice

Vypíše zelený řádek se značkou ✓ a textem z prvního argumentu a zvýší počítadlo `OK` o 1. Podle míst volání ve zdroji se volá ve všech 3 oddílech modulu.

<a id="symbol-8c434095e76d9290"></a>
#### `bad`

**ID:** `SYMBOL-8c434095e76d9290` · **Umístění:** `28` · **Zmrazený rozsah (historie):** `28–62` · **Zmrazený název (historie):** `ok.bad` · **Role:** pomocná definice

Vypíše červený řádek se značkou ✗ a textem z prvního argumentu a zvýší počítadlo `BAD` o 1. Hodnota `BAD` rozhoduje o návratovém kódu skriptu (ř. 226–227). Podle míst volání ve zdroji se volá ve všech 3 oddílech modulu.

<a id="symbol-c4e4ca5b0879bf30"></a>
#### `head2`

**ID:** `SYMBOL-c4e4ca5b0879bf30` · **Umístění:** `29` · **Zmrazený rozsah (historie):** `29–62` · **Zmrazený název (historie):** `ok.bad.head2` · **Role:** pomocná definice

Vypíše prázdný řádek a tučný nadpis z prvního argumentu; nic nepočítá. Podle míst volání ve zdroji se volá ve všech 3 oddílech modulu.

<a id="symbol-f3f399bbfea14353"></a>
#### `stav_pro`

**ID:** `SYMBOL-f3f399bbfea14353` · **Umístění:** `44–62` · **Zmrazený název (historie):** `ok.bad.head2.stav_pro` · **Role:** pomocná definice

Bashová náhrada vyhodnocení PowerShellu: projde řádky `RETEZ` a v každé podmínce dosadí za `$live -ne '200'`, `$schemaStav -ne '?'`, `$healthOk`, `$startOk` a `$true` hodnoty 1/0 z argumentů (live, schéma, health, start) a `-and` převede na `&&`. Vypíše hodnotu `$stav` první pravdivé větve; podmínku jiného tvaru ohlásí `NEZNAMA_PODMINKA(…)`, bez pravdivé větve vypíše `ZADNA_VETEV`. Podle míst volání ve zdroji se volá v oddílu 1.

<a id="symbol-22f23bedc9a1896d"></a>
#### `konec_pro`

**ID:** `SYMBOL-22f23bedc9a1896d` · **Umístění:** `63–68` · **Zmrazený rozsah (historie):** `63–127` · **Role:** pomocná definice

Přepis pravidel bloku `$konec` v bashi: stav začínající `CHYBA` nebo G7 `nesoulad` ⇒ 1; G7 jiné než `ok` nebo stav začínající `OVERIT` ⇒ 2; jinak 0. Shodu se skriptem dokládají dvě porovnávané řádky v oddílu 1. Podle míst volání ve zdroji se volá v oddílu 1.

<a id="symbol-9d21470e357202b7"></a>
#### `porucha` (v heredocu atrapy)

**ID:** `SYMBOL-9d21470e357202b7` · **Umístění:** `126–132` · **Zmrazený rozsah (historie):** `126–127` · **Zmrazený název (historie):** `konec_pro.porucha` · **Role:** pomocná definice

Funkce uvnitř podvrženého `docker` (heredoc ř. 123–150, běží jako samostatný skript atrapy, ne v tomto testu). Vrátí úspěch, když je `FAKE_PORUCHA=ledger` a argument je cesta deníku odvolání, nebo `FAKE_PORUCHA=mr` a argument je cesta model-registry; jinak neúspěch. Podle míst volání se volá jen uvnitř téhož heredocu (ř. 142 a 145).

<a id="symbol-e04e35d296e1877f"></a>
#### `zaloha`

**ID:** `SYMBOL-e04e35d296e1877f` · **Umístění:** `152–157` · **Zmrazený rozsah (historie):** `152–158` · **Role:** pomocná definice

Pro svět z prvního argumentu založí `T/w/<svět>/backups`, prázdný log a heartbeat a spustí skutečný `scripts/backup.sh` s podvrženým `PATH`, `FAKE_APPDATA` a proměnnými `GB_BACKUP_*`; výstup zapíše do `out.txt` a vrací kód skriptu. Proměnné `FAKE_*` předává volající. Podle míst volání ve zdroji se volá v oddílu 2.

<a id="symbol-1a4632b0e28aa008"></a>
#### `pocet_done`

**ID:** `SYMBOL-1a4632b0e28aa008` · **Umístění:** `158` · **Zmrazený rozsah (historie):** `158–164` · **Role:** pomocná definice

Vypíše počet souborů `set_*.done` v `daily/` světa z prvního argumentu. Podle míst volání ve zdroji se volá v oddílu 2.

## Modul 6: `test_provozni_skripty_2026_09_2x.sh`

**Zdroj:** `scripts/tests/test_provozni_skripty_2026_09_2x.sh` · **Jazyk:** shell (`bash`)

Skript (září 2026, V5-A) podle hlavičky prochází nálezy auditu provozních skriptů a návodů ve 13 oddílech; hlavička uvádí „každý oddíl = jeden nález“, některé oddíly ale pokrývají víc nálezů (oddíl 5 OPS04, OPS05 a MIG02, oddíl 9 DOC05 a DOC09) a oddíl 12 je kontrola ASCII a syntaxe. `KOREN` je kořen repozitáře (dvě úrovně nad složkou testu), lze ho přepsat proměnnou `GB_TEST_KOREN` (podle komentáře pro důkaz „dnes spadne“ nad jiným stromem). Kromě počítadel `OK` a `BAD` vede `NEVIME`, které se do zelených nepočítá a návratový kód neovlivní: skript skončí 0 jen při `BAD` 0 (ř. 593–596). Podvržené jsou podle hlavičky `docker`, `git`, `tee`, `chown` a `sudo` (v oddílu 7 navíc `chmod`); `restore.sh` se jen čte a kontroluje `bash -n`. PowerShell se nespouští, `.ps1` se čtou jako text a blok zálohy z nasazení se vytáhne a pustí v bashi. Popis skriptů: [reference aplikační zálohy](../provoz/zalohy-aplikace.md), [reference plné a noční brány](../provoz/plna-brana.md), [reference nasazení backendu](../provoz/deploy-ssh.md), [reference `gb.ps1`](../provoz/gb-vyvojarsky-obal.md), [reference kontroly zdraví](../provoz/kontrola-zdravi.md) a [reference opravy práv datových složek](../provoz/oprava-prav-datovych-slozek.md). Shellový soubor nemá ve zmrazeném inventáři vlastní identitu modulu (C1 v něm vede jen funkce), proto oddíly níže nemají ID ani kotvu; popis oddílů je ruční četba zdroje. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené rozsahy jsou uvedené jen jako historie.

### Oddíly skriptu (bez vlastního ID)

#### Oddíl 1 – OPS01: `cleanup.sh` vrací kód úklidu, ne kód `tee`

**Řádky:** `54–117`

**Příprava:** V `T/c/bin` podvržený `docker` (vypíše `uklid: smazano 3 radky` a skončí `FAKE_DOCKER_KOD`) a `tee` (propustí vstup a skončí `FAKE_TEE_KOD`); [`uklid`](#symbol-6843064383158639) pro světy `a` a `b`, ve světě `c` přímé spuštění s logem ve složce s právy 555.

**Požadovaný assert contract:** a) úklid 42 a `tee` 0 ⇒ nenulový kód, potvrzenka s `STARA` se nezmění, deník selhání má `"consecutive":1`. b) úklid 0 a `tee` 1 ⇒ kód 0 a potvrzenka obsahuje `finished_at`. c) nezapisovatelný log ⇒ kód 0, potvrzenka s `finished_at` a ve výstupu skriptu (`out.txt`) je text `smazano 3 radky`. d) svět `a` znovu s úspěchem ⇒ deník selhání má `"consecutive":0`.

**Meze:** Práva 555 nebrání zápisu uživateli root; test to neošetřuje. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 2 – OPS08: log červené sady zůstane

**Řádky:** `120–167`

**Příprava:** Kopie skutečného `docker/run-full-gate.sh` v `T/g/repo/docker`, vedle ní podvržená společná část brány `_brana-spolecne.sh` (heredoc ř. 124–133 s funkcemi `krok` a `brana_*`), podvržený `git` a `docker` (sběr 3030 testů; `FAKE_PYTEST=0` = vše prošlo, jinak jeden `FAILED` a kód 1); [`brana`](#symbol-f6177eae42abad2a).

**Požadovaný assert contract:** Červená sada ⇒ kód 1, v `T/g/tmp` aspoň jeden soubor s `FAILED tests/test_x.py`, poslední vypsaná cesta do `T/g/tmp` existuje a má práva 600. Zelená sada ⇒ kód 0 a `T/g/tmp` je prázdný.

**Meze:** Skutečné kroky přípravy brány nahrazují prázdné funkce atrapy; test ověřuje jen zacházení s logem a kódem. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 3 – OPS03: spadlá záloha zastaví nasazení

**Řádky:** `170–199`

**Příprava:** `BLOK_PS` = poslední řádek úseku `deploy-backend.ps1` od `$zalohaBlok = ` po `$ocekavany = `, který obsahuje `backup.sh` a začíná uvozovkou. Bez něj `bad`. Jinak se obalové uvozovky odstraní, `$SRV_REPO` nahradí složkou `T/d/srv` s podvrženým `scripts/backup.sh` (kód 42) a vznikne `vzdaleny.sh` se `set -e` a značkami kroků.

**Požadovaný assert contract:** Při kódu zálohy 42 skončí `vzdaleny.sh` kódem 71, výstup neobsahuje `@@KROK@@ vendor assets` a obsahuje `@@CHYBA@@ Zaloha pred nasazenim SELHALA`; při kódu 0 skončí 0 a dojde na `vendor assets`. `deploy-backend.ps1` obsahuje `if ($r.Vystup -match 'Zaloha pred nasazenim SELHALA')`.

**Meze:** Komentář popisuje blok jako úsek `$zalohaBlok = … else { … }`; výběr řádku jde podle konce úseku `$ocekavany = `. Ověřuje jen bashovou část bloku, ne PowerShell kolem. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 4 – OPS06: analýza bez „No issues found“ nevrátí 0

**Řádky:** `202–218`

**Příprava:** `AN` = funkce `SpustFlutterAnalyze` z `scripts/gb.ps1` (od její hlavičky po řádek `# ----------…`) bez řádků komentářů.

**Požadovaný assert contract:** Neobsahuje `if ($nalezy.Count -eq 0) { return 0 }`; obsahuje řádek začínající `$cisto = $maSouhrn -and`, přiřazení `maSouhrn` s `No issues found`, `if ($cisto) { return 0 }`, `$vysl.Kod` a samostatné `return 2`. `gb.ps1` obsahuje `try { $null = $p.Handle } catch { }`.

**Meze:** Jen čtení textu funkce, PowerShell se nespouští. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 5 – OPS04, OPS05 a MIG02: statika nasazení a kontroly zdraví

**Řádky:** `221–268`

**Příprava:** `PUSH` = blok `if ($Push) {` až `}` z `deploy-backend.ps1`; dále celý `deploy-backend.ps1`, `backend/scripts/check_consent_versions.py` a `scripts/health-check.ps1`.

**Požadovaný assert contract:** OPS04: `add`/`commit` přes `Git-Bez-Otazek` nekončí v `| Out-Null`, blok obsahuje `status --porcelain` a `Commit NEDOSEDL` a první `status --porcelain` stojí před prvním `'push')`. OPS05: chybí `$stav = if ($schemaStav -ne '?') { 'OK' }`, je `if ($live -ne '200') { $stav = "CHYBA (live $live)" }`, smyčka `for i in 1 2 3 4 5 6; do` s `KOD_LIVE`, `exit $konec` v posledních pěti řádcích a `HOTOVO  backend` s `if ($konec -eq 0) {`. MIG02: volání `python scripts/check_consent_versions.py < /dev/null` se značkou `@@SOUHLASYKOD@@`, pravidlo `$konec = 1` při nesouladu, chybí starý komentář o měření v `gb.ps1 zdravi`; `check_consent_versions.py` obsahuje `seed_consent_versions.py` a mimo komentáře nemá `INSERT`, `UPDATE ` ani `.commit(`. `health-check.ps1` obsahuje totéž volání kontroly souhlasů a text `Vysledek 'texty souhlasu' 'problem'` a (P12) výběr poslední sady podle `set_*.done` s `LC_ALL=C sort` a texty `'posledni UPLNA sada'` a `'nejnovejsi dump bez znacky'`.

**Meze:** Jen přítomnost a nepřítomnost textu; pořadí se ověřuje jen u `status --porcelain` a `push`. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 6 – DOC06: obnova uploads přes `zcat | tar` nefunguje

**Řádky:** `271–285`

**Příprava:** Archiv `uploads_20260926_030000.tar.gz` se souborem `uploads/1/a.jpg` vyrobený `tar -czf`.

**Požadovaný assert contract:** Negativní kontrola: `zcat archiv | tar -tzf -` selže (jinak `bad`); `tar -tzf - < archiv` vypíše `uploads/1/a.jpg`; v `scripts/restore.sh` a třech návodech obnovy (`docs/SERVER-BACKUP-RESTORE.md`, příručka 30 a 53) není řádek odpovídající `zcat[^|]*\|[^|]*tar -x?z` mimo řádky komentářů a řádky s „tu stálo“.

**Meze:** Zprávy mluví o tvaru `tar -xzf -`, test zkouší výpis `tar -tzf -`. Chybějící soubor návodu `grep` tiše přeskočí (`2>/dev/null`). Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 7 – DOC07: `fix-prava-data.sh` vrátí potvrzenky a deníky selhání

**Řádky:** `288–336`

**Příprava:** Když `scripts/fix-prava-data.sh` chybí, `bad`. Jinak falešný kořen se čtyřmi soubory stavu a selhání v `data/`, vnořeným `uploads/1/neco_status.json` a deníkem odvolání; podvržený `chown` (zapisuje argumenty do logu, s `FAKE_CHOWN_R=1` selže u `-R`), `sudo` (zapíše a selže) a `chmod`. Spuštění s `GB_KOREN`.

**Požadovaný assert contract:** Kód 0; v logu `chown -R 100:101 <data> <logs>` a po něm pro každý ze čtyř souborů `chown <UID>:<GID> <soubor>`; vnořený soubor ani deník odvolání se hostu nevracejí. S `FAKE_CHOWN_R=1` kód 3 a výstup s `sudo bash scripts/fix-prava-data.sh`. Mimo podmínku: `deploy-backend.ps1` volá `bash scripts/fix-prava-data.sh < /dev/null`, nemá vlastní `sudo -n chown -R 100:101 $POTREBA` a zná `cleanup_failures.json`; příručka 30 a runbook nasazení neradí holé `chown -R 100:101` na `data` (řádky s „holé“, „Do 26. 9. 2026“ nebo s popisem, co dělá skript, se vyřadí).

**Meze:** Pořadí volání se ověřuje čísly řádků logu atrapy; skutečná práva ani vlastník se nemění. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 8 – DOC08: ověření klíče z návodu na syntetickém `.env`

**Řádky:** `339–363`

**Příprava:** Syntetický klíč z `python3` (base64 32 bajtů 0–31, podle komentáře veřejný testovací) zapsaný jako řádek šifrovacího klíče Garmin s CRLF do dočasného `.env`; příručka `docs/prirucka/50-ZALOHA-KLICU.md`.

**Požadovaný assert contract:** Klíč má 44 znaků a končí `=`. Negativní kontrola: starý příkaz `awk -F=` dá délku různou od 44. První řádek návodu s příkazem délky a první řádek s `sha256sum` existují (jinak `bad`); po náhradě serverové cesty dočasným souborem a `eval` dá první 44 a druhý SHA-256 rovný `sha256sum` i výpočtu v `python3`. Návod obsahuje `SHA256]::Create().ComputeHash`.

**Meze:** Komentář v hlavičce uvádí, že starý příkaz dá 43; kód kontroluje jen „různé od 44“. Zpráva `ok` jmenuje výpočet v PowerShellu, kód porovnává s `python3`. Příkazy z návodu test vykonává přes `eval`. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 9 – DOC05 a DOC09: texty návodů

**Řádky:** `366–377`

**Příprava:** Příručky `10-BUILD-APK.md` a `52-ODESILANI-MAILU.md`.

**Požadovaný assert contract:** 10: chybí rada `odinstaluj build a napiš mi`, je „NEODINSTALOVÁVEJ“ a „detailem výpočtu“. 52: chybí „jen odesílání pošty** |“ a je „SAMOSTATNÝ Gmail účet“.

**Meze:** Jen hledání textu. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 10 – SECOPS06: deník odvolání v záloze a povinný krok obnovy

**Řádky:** `380–493`

**Příprava:** Data kontejneru v `T/l/appdata`, podvržený `docker` (heredoc ř. 384–417; `FAKE_LEDGER_TAR=spadl` = kopie deníku selže, `zmenen` = `tar` vrátí 1 nad měněným souborem, sonda `sh` se skutečným skriptem) a [`zaloha_l`](#novy-symbol-test-provozni-skripty-2026-09-2x-zaloha-l) pro světy `a`–`e`; potom `scripts/restore.sh` jako text.

**Požadovaný assert contract:** a) deník neexistuje ⇒ kód 0, `.done`, žádná kopie deníku a v logu `deník odvolání … zatím neexistuje`. b) deník existuje ⇒ kód 0, archiv deníku v sadě, jeho řádek v `.done`, obsah = živý deník, archiv uploads deník neobsahuje, žádný `.part`. c) kopie selže ⇒ nenulový kód, 0 `.done`, prázdný heartbeat a žádná dočasná kopie `.erasure_ledger_*`. d) `tar` vrátí 1 ⇒ kód 0, deník v sadě a v `.done`, dočasná kopie uklizena. e) nedopsaný poslední řádek ⇒ kód 0, kopie má právě jeden řádek, obsahuje `"ps_abc"` a nekončí `"subj`; v logu „nedopsaný poslední řádek vynechán“.`restore.sh`: `bash -n` projde; obsahuje `python -m scripts.prehraj_denik_odvolani --zaloha --ostre` a také jméno modulu následované dvěma mezerami (podle zprávy krok nanečisto); úsek od textu „POVINNÝ KROK PO OBNOVĚ“ do konce není prázdný, mimo komentáře v něm není `exit`, `read` ani řádek, kde za `prehraj_denik_odvolani` do konce řádku chybí uvozovka, a obsahuje „NIKDY“ a „nepřepisuj starší kopií“.

**Meze:** `restore.sh` se nespouští. Jestli `backup.sh` deník kopíruje `cat`em nebo `tar`em, test neurčuje; atrapa obslouží obojí. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 11 – SECOPS07: obnova do nového Postgresu a epocha transakcí

**Řádky:** `496–544`

**Příprava:** Binárky PostgreSQL z `GB_PG_BIN` nebo ze dvou pevných míst instalace `pgserver`. Bez nich nebo při běhu pod rootem jen [`nevime`](#symbol-a21905bd2cbacc23). Jinak server `a` s epochou posunutou `pg_resetwal -e 1` na portu 5711, tabulka `r` se sloupcem `change_txid`, dva řádky a dump; potom pro varianty `bez` a `s` nový server `b` na portu 5712 s obnoveným dumpem, ve variantě `s` epocha z dotazu návodu (`docs/SERVER-BACKUP-RESTORE.md`, první řádek s `\gexec`) a `pg_resetwal -e`. Pomocné [`pgq`](#symbol-c4264aebcb320053), [`start`](#symbol-3b8710d4c802c679) a [`stop`](#symbol-6b437f54ba4efdac).

**Požadovaný assert contract:** Bez kroku: dotaz vodoznaku nevrátí 3 ze 3 a nový zápis nemá vyšší `change_txid` (`f`) – negativní kontrola. S krokem: dotaz z návodu není prázdný a dá epochu 2, vodoznak vrátí 3 a nový zápis je vyšší (`t`).

**Meze:** Bez binárek nebo pod rootem se nic neměří a výsledek „nevíme“ návratový kód neovlivní. Měří se na jednorázových serverech v `T/pg`, ne na produkční DB. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 12 – ASCII `.ps1` a syntaxe skriptů

**Řádky:** `547–555`

**Příprava:** Tři `.ps1` (`deploy-backend.ps1`, `gb.ps1`, `health-check.ps1`) a pět shellových skriptů (`cleanup.sh`, `backup.sh`, `restore.sh`, `fix-prava-data.sh`, `docker/run-full-gate.sh`).

**Požadovaný assert contract:** Žádný z `.ps1` nemá bajt mimo ASCII; každý z pěti skriptů existuje a projde `bash -n`.

**Meze:** `bash -n` kontroluje jen syntaxi. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Oddíl 13 – L6 a L7: deník v kontrole zdraví a kód 2 v `gb.ps1`

**Řádky:** `558–590`

**Příprava:** Šablona vzdáleného skriptu z `health-check.ps1` (mezi `$sablona = @'` a `'@`) a z ní blok od `@@DENIK@@` po řádek `fi`; [`hc_denik`](#symbol-ab686f146312cdd7) pro stavy `stopped`, `missing` a `present`.

**Požadovaný assert contract:** Když blok jde vytáhnout a šablona projde `bash -n`: neběžící kontejner ⇒ `NEVIM_KONTEJNER`, běžící ⇒ `NE` bez deníku a `ANO` s deníkem (jinak `bad`). `health-check.ps1` obsahuje `$denik -eq 'NEVIM_KONTEJNER'` a `kontejner glucobite nebezi`; `gb.ps1` obsahuje `STAV: NEVIME (kod 2)`, do dvou řádků za `'backend' {` text o neúplném ověření a přesný řádek obalu dohledu.

**Meze:** Spouští jen vytažený blok šablony nad atrapou `docker`, ne celou kontrolu zdraví. „Ostatní obaly beze změny“ ověřuje jediný řádek obalu dohledu. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

### Vlastní funkce

<a id="symbol-c7e8fbefaac8acbb"></a>
#### `ok`

**ID:** `SYMBOL-c7e8fbefaac8acbb` · **Umístění:** `44` · **Zmrazený rozsah (historie):** `44–45` · **Role:** pomocná definice

Vypíše zelený řádek se značkou ✓ a textem z prvního argumentu a zvýší počítadlo `OK` o 1. Podle míst volání ve zdroji se volá ve všech 13 oddílech modulu.

<a id="symbol-4250100b966bc507"></a>
#### `bad`

**ID:** `SYMBOL-4250100b966bc507` · **Umístění:** `45` · **Zmrazený rozsah (historie):** `45–46` · **Role:** pomocná definice

Vypíše červený řádek se značkou ✗ a textem z prvního argumentu a zvýší počítadlo `BAD` o 1. Hodnota `BAD` rozhoduje o návratovém kódu skriptu (ř. 595–596). Podle míst volání ve zdroji se volá ve všech 13 oddílech modulu.

<a id="symbol-a21905bd2cbacc23"></a>
#### `nevime`

**ID:** `SYMBOL-a21905bd2cbacc23` · **Umístění:** `46` · **Zmrazený rozsah (historie):** `46–47` · **Role:** pomocná definice

Vypíše žlutý řádek se značkou ? a textem z prvního argumentu a zvýší počítadlo `NEVIME` o 1; souhrn ho vypíše zvlášť a na návratový kód nemá vliv. Podle míst volání ve zdroji se volá v oddílu 11.

<a id="symbol-bf0fce41fdbf4e2f"></a>
#### `head2`

**ID:** `SYMBOL-bf0fce41fdbf4e2f` · **Umístění:** `47` · **Zmrazený rozsah (historie):** `47–78` · **Role:** pomocná definice

Vypíše prázdný řádek a tučný nadpis z prvního argumentu; nic nepočítá. Podle míst volání ve zdroji se volá ve všech 13 oddílech modulu.

<a id="symbol-6843064383158639"></a>
#### `uklid`

**ID:** `SYMBOL-6843064383158639` · **Umístění:** `70–78` · **Zmrazený rozsah (historie):** `69–128` · **Role:** pomocná definice

Pro svět z prvního argumentu založí `T/c/<svět>/data` a spustí skutečný `scripts/cleanup.sh` s podvrženým `PATH` a proměnnými `GB_CLEANUP_LOG`, `GB_CLEANUP_STATUS` a `GB_CLEANUP_FAILURES`; výstup zapíše do `out.txt` a vrací kód skriptu. Podle míst volání ve zdroji se volá v oddílu 1.

<a id="symbol-7936abdbb6125e72"></a>
#### `krok` (v heredocu atrapy)

**ID:** `SYMBOL-7936abdbb6125e72` · **Umístění:** `128` · **Zmrazený rozsah (historie):** `128–129` · **Role:** pomocná definice

Funkce podvržené společné části brány (heredoc ř. 124–133, zapsaný do `T/g/repo/docker/_brana-spolecne.sh`); vypíše `▶` a první argument. Test ji sám nevolá a v těle heredocu ji nic nevolá; zda a kdy ji použije zkopírovaný `run-full-gate.sh`, se zde nečetlo (viz [reference společné přípravy bran](../provoz/priprava-bran.md)).

<a id="symbol-5deae4c1cee576d5"></a>
#### `brana_zaloz_testdb` (v heredocu atrapy)

**ID:** `SYMBOL-5deae4c1cee576d5` · **Umístění:** `129` · **Zmrazený název (historie):** `krok.brana_zaloz_testdb` · **Role:** pomocná definice

Prázdná funkce (`:`) podvržené společné části brány (heredoc ř. 124–133). Test ji sám nevolá a v těle heredocu ji nic nevolá; zda a kdy ji použije zkopírovaný `run-full-gate.sh`, se zde nečetlo (viz [reference společné přípravy bran](../provoz/priprava-bran.md)).

<a id="symbol-33fa14e8cfaf444f"></a>
#### `brana_zkopiruj_repo` (v heredocu atrapy)

**ID:** `SYMBOL-33fa14e8cfaf444f` · **Umístění:** `130` · **Role:** pomocná definice

Prázdná funkce (`:`) podvržené společné části brány (heredoc ř. 124–133). Test ji sám nevolá a v těle heredocu ji nic nevolá; zda a kdy ji použije zkopírovaný `run-full-gate.sh`, se zde nečetlo (viz [reference společné přípravy bran](../provoz/priprava-bran.md)).

<a id="symbol-7ecbe622932474db"></a>
#### `brana_over_postovni_pojistku` (v heredocu atrapy)

**ID:** `SYMBOL-7ecbe622932474db` · **Umístění:** `131` · **Role:** pomocná definice

Prázdná funkce (`:`) podvržené společné části brány (heredoc ř. 124–133). Test ji sám nevolá a v těle heredocu ji nic nevolá; zda a kdy ji použije zkopírovaný `run-full-gate.sh`, se zde nečetlo (viz [reference společné přípravy bran](../provoz/priprava-bran.md)).

<a id="symbol-f6177eae42abad2a"></a>
#### `brana`

**ID:** `SYMBOL-f6177eae42abad2a` · **Umístění:** `150` · **Zmrazený rozsah (historie):** `149–507` · **Role:** pomocná definice

Spustí zkopírovaný `run-full-gate.sh` s přepínačem `--znovu`, podvrženým `PATH` a `TMPDIR` v `T/g/tmp`; výstup zapíše do `T/g/out.txt` a vrací kód brány. Podle míst volání ve zdroji se volá v oddílu 2.

<a id="symbol-c4264aebcb320053"></a>
#### `pgq`

**ID:** `SYMBOL-c4264aebcb320053` · **Umístění:** `508` · **Zmrazený rozsah (historie):** `507–508` · **Role:** pomocná definice

Definuje se jen ve větvi s binárkami PostgreSQL (oddíl 11). Pustí `psql` bez profilu nad socketem v `T/pg` na portu z prvního argumentu jako `postgres` a vypíše výsledek dotazu z druhého argumentu bez zarovnání. Podle míst volání ve zdroji se volá v oddílu 11.

<a id="symbol-3b8710d4c802c679"></a>
#### `start`

**ID:** `SYMBOL-3b8710d4c802c679` · **Umístění:** `509` · **Zmrazený rozsah (historie):** `508–509` · **Role:** pomocná definice

Definuje se jen ve větvi s binárkami PostgreSQL (oddíl 11). Spustí `pg_ctl start` pro datovou složku `T/pg/<první argument>` na portu z druhého argumentu se socketem v `T/pg`, bez TCP naslouchání, s logem a čekáním. Podle míst volání ve zdroji se volá v oddílu 11.

<a id="symbol-6b437f54ba4efdac"></a>
#### `stop`

**ID:** `SYMBOL-6b437f54ba4efdac` · **Umístění:** `510` · **Zmrazený rozsah (historie):** `509–525` · **Role:** pomocná definice

Definuje se jen ve větvi s binárkami PostgreSQL (oddíl 11). Zastaví server datové složky z prvního argumentu (`pg_ctl stop -m fast`); chybu zahodí. Podle míst volání ve zdroji se volá v oddílu 11.

<a id="symbol-ab686f146312cdd7"></a>
#### `hc_denik`

**ID:** `SYMBOL-ab686f146312cdd7` · **Umístění:** `567–572` · **Zmrazený rozsah (historie):** `566–596` · **Role:** pomocná definice

Zapíše podvržený `docker` pro stav z prvního argumentu (`inspect` vypíše `false` jen u `stopped`, jinak `true`; `exec` uspěje jen u `present`) a spustí vytažený blok `@@DENIK@@`; vypíše jeho poslední řádek. Podle míst volání ve zdroji se volá v oddílu 13.

<a id="novy-symbol-test-provozni-skripty-2026-09-2x-brana-doinstaluj-balicky"></a>
#### Nový symbol mimo zmrazený inventář: `brana_doinstaluj_balicky`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `129` · **Původní název:** `brana_doinstaluj_balicky`

Prázdná funkce podvržené společné části brány (heredoc ř. 124–133), druhá definice na ř. 129; zmrazený lexikální inventář ji nevedl. Test ji sám nevolá a v těle heredocu ji nic nevolá; zda a kdy ji použije zkopírovaný `run-full-gate.sh`, se zde nečetlo (viz [reference společné přípravy bran](../provoz/priprava-bran.md)).

<a id="novy-symbol-test-provozni-skripty-2026-09-2x-brana-over-cerstvost"></a>
#### Nový symbol mimo zmrazený inventář: `brana_over_cerstvost`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `130` · **Původní název:** `brana_over_cerstvost`

Prázdná funkce podvržené společné části brány (heredoc ř. 124–133), druhá definice na ř. 130; zmrazený lexikální inventář ji nevedl. Test ji sám nevolá a v těle heredocu ji nic nevolá; zda a kdy ji použije zkopírovaný `run-full-gate.sh`, se zde nečetlo (viz [reference společné přípravy bran](../provoz/priprava-bran.md)).

<a id="novy-symbol-test-provozni-skripty-2026-09-2x-brana-env"></a>
#### Nový symbol mimo zmrazený inventář: `brana_env`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `131` · **Původní název:** `brana_env`

Funkce podvržené společné části brány (heredoc ř. 124–133), druhá definice na ř. 131; vypíše prázdný řádek. Zmrazený lexikální inventář ji nevedl. Test ji sám nevolá a v těle heredocu ji nic nevolá; zda a kdy ji použije zkopírovaný `run-full-gate.sh`, se zde nečetlo (viz [reference společné přípravy bran](../provoz/priprava-bran.md)).

<a id="novy-symbol-test-provozni-skripty-2026-09-2x-brana-doinstaluj-bezove-zavislosti"></a>
#### Nový symbol mimo zmrazený inventář: `brana_doinstaluj_bezove_zavislosti`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `132` · **Původní název:** `brana_doinstaluj_bezove_zavislosti`

Prázdná funkce podvržené společné části brány (heredoc ř. 124–133, ř. 132); zmrazený inventář ji nevedl. Test ji sám nevolá a v těle heredocu ji nic nevolá; zda a kdy ji použije zkopírovaný `run-full-gate.sh`, se zde nečetlo (viz [reference společné přípravy bran](../provoz/priprava-bran.md)).

<a id="novy-symbol-test-provozni-skripty-2026-09-2x-zaloha-l"></a>
#### Nový symbol mimo zmrazený inventář: `zaloha_l`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `419–424` · **Původní název:** `zaloha_l`

Pro svět z prvního argumentu založí `T/l/<svět>/backups`, prázdný log a heartbeat a spustí skutečný `scripts/backup.sh` s podvrženým `PATH`, `FAKE_APPDATA` v `T/l/appdata` a proměnnými `GB_BACKUP_*`; výstup do `out.txt`, vrací kód skriptu. Podle míst volání ve zdroji se volá v oddílu 10.

## Modul 7: `test_u15_build_apk_minfreegb_2026_10_19.py`

**Zdroj:** `scripts/tests/test_u15_build_apk_minfreegb_2026_10_19.py` · **Jazyk:** Python (pytest)

Modul (19. 10. 2026, U15, K-Z133-3) podle docstringu hlídá, že evidence buildu APK zapíše snížený práh `-MinFreeGb`, když brána volné paměti projde jen díky němu (výchozí práh je podle docstringu 6 GB). Případy 1 až 3 čtou `mobile/build-apk.ps1` jako text (popis skriptu viz [reference sestavovacího skriptu APK](../provoz/build-apk-skript.md)); případ 4 vytáhne podmínku ze skriptu a spustí ji v PowerShellu, jen když je na stroji `powershell` nebo `pwsh`. Ve složce `scripts/tests` není `conftest.py` ani konfigurace pytest; modul žádnou fixture z conftestu nežádá a z vestavěných používá jen `tmp_path`, kde je uvedeno.

### Dohledatelné test cases

<a id="symbol-599abd907a26045b"></a>
#### 1. Výchozí práh parametru sedí s proměnnou

**ID:** `SYMBOL-599abd907a26045b` · **Funkce:** `36–42` · **Původní název:** `test_vychozi_hodnota_sedi_s_parametrem_2026_10_19`

**Příprava:** Text z [`_kod`](#symbol-5c59a9c3235dd1e4).

**Požadovaný assert contract:** Najde se první `[int]$MinFreeGb = <číslo>` i řádek `$VychoziMinFreeGb = <číslo>` a obě celá čísla (GB) jsou stejná.

**Meze:** Hodnotu 6 GB z docstringu neověřuje. Vazba: bez CALC (grep volaných jmen `MinFreeGb`, `VychoziMinFreeGb` a `SnizenaBranaPameti` v `symbol_names` nic nenašel; karta `CALC-APK-BUILD-RAM-GATE` pokrývá `mobile/build-apk.ps1` jen cestou implementace a `symbol_names` nemá, proto se vazba nezakládá; souvislost viz [kartu brány paměti](../../technika/klientske-sestavovaci-skripty.md#pameti-brana)).

<a id="symbol-39830860eae72e4e"></a>
#### 2. Poznámka jde do evidence i README

**ID:** `SYMBOL-39830860eae72e4e` · **Funkce:** `45–53` · **Původní název:** `test_poznamka_jde_do_evidence_i_readme_2026_10_19`

**Příprava:** Text z [`_kod`](#symbol-5c59a9c3235dd1e4) a dva přesné řádky přidání poznámky do `$pozn`.

**Požadovaný assert contract:** Řádek „pres branu pameti“ i řádek `MinFreeGb $MinFreeGb (vychozi $VychoziMinFreeGb), volno $freeGb GB` jsou ve skriptu, stojí v tomto pořadí a oba před `$poznS = if ($pozn.Count`; skript obsahuje řádek README `| Pozn. (jako v evidenci) | $poznS |`.

**Meze:** Docstring říká „hned za“; kód ověřuje jen pořadí prvních výskytů. Vazba: bez CALC (grep volaných jmen `MinFreeGb`, `VychoziMinFreeGb` a `SnizenaBranaPameti` v `symbol_names` nic nenašel; karta `CALC-APK-BUILD-RAM-GATE` pokrývá `mobile/build-apk.ps1` jen cestou implementace a `symbol_names` nemá, proto se vazba nezakládá; souvislost viz [kartu brány paměti](../../technika/klientske-sestavovaci-skripty.md#pameti-brana)).

<a id="symbol-dc07cf7704771bb2"></a>
#### 3. Skript sestavení je ASCII

**ID:** `SYMBOL-dc07cf7704771bb2` · **Funkce:** `56–58` · **Původní název:** `test_ps1_je_ascii_2026_10_19`

**Příprava:** Bajty `build-apk.ps1`.

**Požadovaný assert contract:** Žádný bajt není větší než `0x7F`.

**Meze:** Jen bajty. Vazba: bez CALC (test čte nebo spouští text provozního skriptu; žádný volaný symbol není v `symbol_names` výpočetních karet).

<a id="symbol-c4febda0375916b9"></a>
#### 4. Podmínka snížené brány paměti

**ID:** `SYMBOL-c4febda0375916b9` · **Funkce:** `77–94` · **Dekorátor:** ř. 65–76 · **Původní název:** `test_podminka_snizene_brany_2026_10_19`

**Příprava:** Přeskočí se, když [`_powershell`](#symbol-a9e5508213964a98) nic nenajde. Parametry `min_free`, `volno` (GB) a `ceka`: (4; 5,2; ano), (4; 4,0; ano), (4; 6,0; ne), (4; 3,5; ne), (6; 5,2; ne) a (8; 7,0; ne). Pravá strana řádku `$script:SnizenaBranaPameti = …` z [`_kod`](#symbol-5c59a9c3235dd1e4) se zapíše do `t.ps1` v `tmp_path` s `$MinFreeGb`, `$freeGb` a `$VychoziMinFreeGb = 6`.

**Požadovaný assert contract:** PowerShell (`-NoProfile -NonInteractive -ExecutionPolicy Bypass -File`, časový limit 60 s) skončí 0 a poslední řádek výstupu je JSON s `X` rovným `ceka`.

**Meze:** Podmínka se vyhodnocuje mimo skript s pevnou výchozí hodnotou 6 GB; na stroji bez PowerShellu se případ přeskočí. Případ spouští externí proces PowerShellu, zde se nespouštěl. Vazba: bez CALC (grep volaných jmen `MinFreeGb`, `VychoziMinFreeGb` a `SnizenaBranaPameti` v `symbol_names` nic nenašel; karta `CALC-APK-BUILD-RAM-GATE` pokrývá `mobile/build-apk.ps1` jen cestou implementace a `symbol_names` nemá, proto se vazba nezakládá; souvislost viz [kartu brány paměti](../../technika/klientske-sestavovaci-skripty.md#pameti-brana)).

### Vlastní pomocné definice

<a id="pymodule-scripts-tests-test-u15-build-apk-minfreegb-2026-10-19"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:scripts/tests/test_u15_build_apk_minfreegb_2026_10_19.py` · **Umístění:** `1–94` · **Role:** registrační kořen

Registrační kořen modulu: pytest modul jako jednotka sběru. Modul nemá `pytestmark`, vlastní fixture ani asynchronní případy. Docstring: modelová situace buildu 1.33.0, schválená malá oprava, výčet čtyř tvrzení a „dnes padá“ na HEAD `b8f8d1da`. Konstanta `_PS1` (`mobile/build-apk.ps1`) nemá vlastní identitu. Importuje `json`, `re`, `shutil`, `subprocess`, `Path` a `pytest`; případ 4 má `skipif` a `parametrize` a žádá vestavěnou fixture `tmp_path`.

<a id="symbol-5c59a9c3235dd1e4"></a>
#### `_kod`

**ID:** `SYMBOL-5c59a9c3235dd1e4` · **Umístění:** `32–33` · **Role:** pomocná definice

Vrátí obsah `mobile/build-apk.ps1` dekódovaný jako ASCII (bajt mimo ASCII vyvolá `UnicodeDecodeError`). Podle výskytu jména ve zdroji ho používají 3 ze 4 případů modulu (č. 1, 2, 4).

<a id="symbol-a9e5508213964a98"></a>
#### `_powershell`

**ID:** `SYMBOL-a9e5508213964a98` · **Umístění:** `61–62` · **Role:** pomocná definice

Vrátí cestu k `powershell`, jinak k `pwsh` (`shutil.which`), jinak `None`. Podle výskytu jména ve zdroji ho používá 1 ze 4 případů modulu (č. 4).

## Modul 8: `test_u15_health_nocni_sada_cert_2026_10_19.py`

**Zdroj:** `scripts/tests/test_u15_health_nocni_sada_cert_2026_10_19.py` · **Jazyk:** Python (pytest)

Modul (19. 10. 2026, U15) podle docstringu hlídá, že `scripts/health-check.ps1` čte výsledek noční sady testů (`data/test_gate_status.json`) a čerstvost hlídání certifikátu (`data/cert_status.json`) a že zmizela věta, že obnova certifikátu není hlídaná žádným alarmem (popis kontroly viz [reference kontroly zdraví](../provoz/kontrola-zdravi.md)). Případy 1 až 4 čtou skript jako text; případy 5 a 6 vytáhnou funkci PowerShellu ze skriptu a spustí ji, jen když je na stroji PowerShell. Docstring uvádí, že skutečný průchod přes ssh ověří až kontrola při nasazení. Ve složce `scripts/tests` není `conftest.py` ani konfigurace pytest; modul žádnou fixture z conftestu nežádá a z vestavěných používá jen `tmp_path`, kde je uvedeno.

### Dohledatelné test cases

<a id="symbol-f056278e166cd525"></a>
#### 1. Sekce vzdáleného skriptu čtou jen potvrzenky

**ID:** `SYMBOL-f056278e166cd525` · **Funkce:** `67–75` · **Původní název:** `test_sekce_ctou_jen_potvrzenky_2026_10_19`

**Příprava:** Sekce `NOCNISADA` a `CERTHLIDANI` z [`_sekce`](#symbol-34884252f7032804).

**Požadovaný assert contract:** První obsahuje `%%SRV_REPO%%/data/test_gate_status.json`, druhá `%%SRV_REPO%%/data/cert_status.json`; obě obsahují `stat -c %Y` a `NENI|` a žádná neobsahuje `.env`, `.key`, `.pem`, `docker exec`, `rm ` ani `> `.

**Meze:** Kontroluje text sekce, nespouští ho. Jiná čtení než zakázané řetězce nevylučuje. Vazba: bez CALC (test čte nebo spouští text provozního skriptu; žádný volaný symbol není v `symbol_names` výpočetních karet).

<a id="symbol-cf690ace97509242"></a>
#### 2. Výsledky se vypisují

**ID:** `SYMBOL-cf690ace97509242` · **Funkce:** `78–84` · **Původní název:** `test_vysledky_se_vypisuji_2026_10_19`

**Příprava:** Text z [`_kod`](#symbol-9cfc9fd2b10591b2).

**Požadovaný assert contract:** Skript obsahuje volání `Get-StavNocniSady (Get-Sekce $V 'NOCNISADA')`, `Get-StavHlidaniCert (Get-Sekce $V 'CERTHLIDANI')`, oba řádky `Vysledek` se stavem a textem a `if ($problem.Count -gt 0) { exit 1 }`.

**Meze:** Jen přítomnost textu. Vazba: bez CALC (test čte nebo spouští text provozního skriptu; žádný volaný symbol není v `symbol_names` výpočetních karet).

<a id="symbol-3c4f9c7a8c47ddd3"></a>
#### 3. Nepravdivá věta o certifikátu zmizela

**ID:** `SYMBOL-3c4f9c7a8c47ddd3` · **Funkce:** `87–92` · **Původní název:** `test_cert_veta_uz_nelze_2026_10_19`

**Příprava:** Text z [`_kod`](#symbol-9cfc9fd2b10591b2).

**Požadovaný assert contract:** Neobsahuje `obnova NENI hlidana zadnym alarmem` ani `Na expiraci NENI zadny alarm` a obsahuje `certbot.timer mel obnovit uz pri 30 dnech`.

**Meze:** Docstring „DNES SPADNE“ popisuje stav před opravou; test ho nedokládá. Vazba: bez CALC (test čte nebo spouští text provozního skriptu; žádný volaný symbol není v `symbol_names` výpočetních karet).

<a id="symbol-72cd30e8a07f2e3a"></a>
#### 4. Kontrola zdraví je ASCII

**ID:** `SYMBOL-72cd30e8a07f2e3a` · **Funkce:** `95–97` · **Původní název:** `test_ps1_je_ascii_2026_10_19`

**Příprava:** Text z [`_kod`](#symbol-9cfc9fd2b10591b2) (čtený jako UTF-8).

**Požadovaný assert contract:** Žádný znak nemá kód větší než 127.

**Meze:** Kontroluje znaky po dekódování UTF-8, ne bajty; neplatné UTF-8 by vyvolalo chybu čtení. Vazba: bez CALC (test čte nebo spouští text provozního skriptu; žádný volaný symbol není v `symbol_names` výpočetních karet).

<a id="symbol-96728ad7dbb7a9c0"></a>
#### 5. Stav noční sady testů

**ID:** `SYMBOL-96728ad7dbb7a9c0` · **Funkce:** `146–149` · **Dekorátor:** ř. 129–145 · **Původní název:** `test_get_stav_nocni_sady_2026_10_19`

**Příprava:** Přeskočí se, když [`_powershell`](#symbol-d81306ddc989b757) nic nenajde. Parametry `sekce`, `stav` a `kus` (9 instancí s ID `ok`, `ok-hranice-crlf`, `stara`, `cervena`, `cervena-stara`, `chybi`, `prazdna`, `spatne-stari`, `bez-sekce`): sekce je „stáří v hodinách|začátek JSON“ ze syntetických konstant `_ZELENA` a `_CERVENA`, nebo `NENI|`, `4|`, `x|abc` a prázdný text; spuštění přes [`_spust`](#symbol-150c7c0be759c131).

**Požadovaný assert contract:** Funkce `Get-StavNocniSady` vrátí: zelená 5 h ⇒ `ok` s textem obsahujícím `zelena, stara 5 h, commit b8f8d1da, proslo 5012`; zelená 26 h s CRLF ⇒ `ok` a `stara 26 h`; zelená 27 h ⇒ `varovani` a `prah 26 h`; červená 2 h ⇒ `problem` a `CERVENA (stara 2 h, commit b8f8d1da, padlo 3, chyb 1)`; červená 90 h ⇒ `problem` a `CERVENA`; `NENI|` ⇒ `nevime` a `neexistuje`; `4|` ⇒ `nevime` a `pole zelena se z ni necte`; `x|abc` ⇒ `nevime` a `se necte`; prázdná sekce ⇒ `nevime` a `sekce chybi`.

**Meze:** Funkce běží vytažená ze skriptu bez zbytku kontroly; na stroji bez PowerShellu se případ přeskočí. Případ spouští externí proces PowerShellu, zde se nespouštěl. Vazba: bez CALC (test čte nebo spouští text provozního skriptu; žádný volaný symbol není v `symbol_names` výpočetních karet).

<a id="symbol-2d106914e4437bce"></a>
#### 6. Stav hlídání certifikátu

**ID:** `SYMBOL-2d106914e4437bce` · **Funkce:** `164–167` · **Dekorátor:** ř. 152–163 · **Původní název:** `test_get_stav_hlidani_cert_2026_10_19`

**Příprava:** Přeskočí se, když [`_powershell`](#symbol-d81306ddc989b757) nic nenajde. Parametry `sekce`, `stav` a `hlida` (5 instancí `cerstva`, `hranice`, `stara`, `chybi`, `bez-sekce`); spuštění přes [`_spust`](#symbol-150c7c0be759c131) s polem `Hlida`.

**Požadovaný assert contract:** Funkce `Get-StavHlidaniCert` vrátí pro stáří 3 h a 30 h stav `ok` a `Hlida` pravdivé; pro 31 h, `NENI|` a prázdnou sekci `nevime` a `Hlida` nepravdivé.

**Meze:** Stejně jako případ 5: funkce běží izolovaně a jen s PowerShellem; zde se nespouštěla. Vazba: bez CALC (test čte nebo spouští text provozního skriptu; žádný volaný symbol není v `symbol_names` výpočetních karet).

### Vlastní pomocné definice

<a id="pymodule-scripts-tests-test-u15-health-nocni-sada-cert-2026-10-19"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:scripts/tests/test_u15_health_nocni_sada_cert_2026_10_19.py` · **Umístění:** `1–167` · **Role:** registrační kořen

Registrační kořen modulu: pytest modul jako jednotka sběru. Modul nemá `pytestmark`, vlastní fixture ani asynchronní případy. Docstring: modelová situace (noční sada v cronu 3:30 a hlídání certifikátu v cronu 5:35 podle docstringu), výčet pěti tvrzení, „dnes padá“ a příkaz spuštění s `--noconftest`. Konstanty `_HC` (`scripts/health-check.ps1`), `_ZELENA` a `_CERVENA` (zkrácené začátky syntetického JSON výsledku sady s commitem `b8f8d1da1234`) nemají vlastní identitu. Importuje `json`, `re`, `shutil`, `subprocess`, `Path` a `pytest`; případy 5 a 6 mají `skipif` a `parametrize` s ID a žádají vestavěnou fixture `tmp_path`.

<a id="symbol-9cfc9fd2b10591b2"></a>
#### `_kod`

**ID:** `SYMBOL-9cfc9fd2b10591b2` · **Umístění:** `41–42` · **Role:** pomocná definice

Vrátí text `scripts/health-check.ps1` přečtený jako UTF-8. Podle výskytu jména ve zdroji ho používají 3 ze 6 případů modulu (č. 2, 3, 4); dále helpery [`_funkce`](#symbol-cbfec85c1d3a9a62) a [`_vzdaleny_skript`](#symbol-d99d7da87adb6d34).

<a id="symbol-d99d7da87adb6d34"></a>
#### `_vzdaleny_skript`

**ID:** `SYMBOL-d99d7da87adb6d34` · **Umístění:** `45–49` · **Role:** pomocná definice

Z textu [`_kod`](#symbol-9cfc9fd2b10591b2) vrátí úsek od `$sablona = @'` po první následující řádek začínající `'@` (šablona vzdáleného skriptu); chybějící značka vyvolá `ValueError`. Podle výskytu jména ve zdroji ho žádný ze 6 případů modulu nevolá přímo; používá ho helper [`_sekce`](#symbol-34884252f7032804).

<a id="symbol-34884252f7032804"></a>
#### `_sekce`

**ID:** `SYMBOL-34884252f7032804` · **Umístění:** `52–58` · **Role:** pomocná definice

Ve vzdáleném skriptu z [`_vzdaleny_skript`](#symbol-d99d7da87adb6d34) najde `echo "@@<jméno>@@"` (jinak aserce selže) a vrátí text za ní po další značku `echo "@@…@@"` nebo do konce. Podle výskytu jména ve zdroji ho používá 1 ze 6 případů modulu (č. 1).

<a id="symbol-cbfec85c1d3a9a62"></a>
#### `_funkce`

**ID:** `SYMBOL-cbfec85c1d3a9a62` · **Umístění:** `61–64` · **Role:** pomocná definice

Regulárním výrazem vytáhne z [`_kod`](#symbol-9cfc9fd2b10591b2) celou funkci PowerShellu `function <jméno> {` po první řádek `}`; když chybí, aserce selže. Podle výskytu jména ve zdroji ho žádný ze 6 případů modulu nevolá přímo; používá ho helper [`_spust`](#symbol-150c7c0be759c131).

<a id="symbol-d81306ddc989b757"></a>
#### `_powershell`

**ID:** `SYMBOL-d81306ddc989b757` · **Umístění:** `100–101` · **Role:** pomocná definice

Vrátí cestu k `powershell`, jinak k `pwsh` (`shutil.which`), jinak `None`. Podle výskytu jména ve zdroji ho používají 2 ze 6 případů modulu (č. 5, 6); dále helper [`_spust`](#symbol-150c7c0be759c131).

<a id="symbol-150c7c0be759c131"></a>
#### `_spust`

**ID:** `SYMBOL-150c7c0be759c131` · **Umístění:** `104–122` · **Role:** pomocná definice

Zapíše sekci do `vstup.txt` v `tmp_path` (ASCII, bez převodu konců řádků) a skript `t.ps1` z funkce podle [`_funkce`](#symbol-cbfec85c1d3a9a62), načtení vstupu, volání funkce a výpisu JSON s `Stav`, `Text` a volitelným dalším polem; spustí ho přes [`_powershell`](#symbol-d81306ddc989b757) s limitem 60 s, ověří kód 0 a vrátí rozparsovaný poslední řádek výstupu. Podle výskytu jména ve zdroji ho používají 2 ze 6 případů modulu (č. 5, 6).

## Modul 9: `test_u15_zaloha_divny_tvar_2026_10_19.sh`

**Zdroj:** `scripts/tests/test_u15_zaloha_divny_tvar_2026_10_19.sh` · **Jazyk:** shell (`bash`)

Skript (19. 10. 2026, U15, rozhodnutí majitele „B8 – B“) podle hlavičky hlídá „divný tvar“ v `backup.sh`: sonda vrátí `DIVNE` (cesta existuje, ale je jiného typu). U provozní metriky `food_not_found.json` je to jen varování a záloha doběhne se značkou `.done`; DB, model-registry a deník odvolání zůstávají přísné. Popis zálohy viz [reference aplikační zálohy](../provoz/zalohy-aplikace.md). `KOREN` je kořen repozitáře (dvě úrovně nad složkou testu), lze ho přepsat proměnnou `GB_TEST_KOREN` (podle komentáře pro důkaz „dnes spadne“ nad jiným stromem). Podvržený `docker` (heredoc ř. 35–52) obslouží `pg_dump`, `tar`, `cat` a trojstavovou sondu `sh` se skutečným skriptem sondy nad `FAKE_APPDATA`. Hlavička uvádí, že na HEAD `b8f8d1da` padala část a); to test nedokládá. Skript končí příkazem `[ "$BAD" -eq 0 ]`, jehož výsledek je návratovým kódem. Shellový soubor nemá ve zmrazeném inventáři vlastní identitu modulu (C1 v něm vede jen funkce), proto oddíly níže nemají ID ani kotvu; popis oddílů je ruční četba zdroje.

### Oddíly skriptu (bez vlastního ID)

#### Část a) – a) Metrika jako adresář: záloha doběhne s varováním

**Řádky:** `69–82`

**Příprava:** [`svet`](#symbol-4ca091614a230766) `a` a v něm `food_not_found.json` jako adresář; [`zaloha`](#symbol-36966fa032b87be3).

**Požadovaný assert contract:** Kód 0 a `.done`; v logu `VAROVÁNÍ: /app/data/food_not_found.json má divný tvar`; v sadě není `food_not_found_*`; `.done` má řádky `glucobite_` i `uploads_`; žádný `.part`.

**Meze:** Text varování se hledá přesně v tomto tvaru. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Část b) – b) Model-registry jako soubor: přísně

**Řádky:** `84–90`

**Příprava:** [`svet`](#symbol-4ca091614a230766) `b` a `model-registry` jako obyčejný soubor; [`zaloha`](#symbol-36966fa032b87be3).

**Požadovaný assert contract:** Nenulový kód a žádná `.done`.

**Meze:** Hlavička uvádí kód 1, test požaduje jen nenulový kód. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Část c) – c) Deník odvolání jako adresář: přísně

**Řádky:** `92–98`

**Příprava:** [`svet`](#symbol-4ca091614a230766) `c` a `erasure_ledger.jsonl` jako adresář; [`zaloha`](#symbol-36966fa032b87be3).

**Požadovaný assert contract:** Nenulový kód a žádná `.done`.

**Meze:** Hlavička uvádí kód 1, test požaduje jen nenulový kód. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Část d) – d) Statika

**Řádky:** `100–104`

**Příprava:** `scripts/backup.sh` jako text.

**Požadovaný assert contract:** `bash -n` projde a `grep -c` napočítá právě 3 řádky s `divne_jen_varovani`.

**Meze:** Počítá řádky, ne výskyty; rozpad „definice + komentář + 1 volání“ ze zprávy `ok` kód neověřuje. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

### Vlastní funkce

<a id="symbol-8cf96a40dc0151e9"></a>
#### `ok`

**ID:** `SYMBOL-8cf96a40dc0151e9` · **Umístění:** `27` · **Zmrazený rozsah (historie):** `27–44` · **Role:** pomocná definice

Vypíše zelený řádek se značkou ✓ a textem z prvního argumentu a zvýší počítadlo `OK` o 1. Podle míst volání ve zdroji se volá ve všech 4 částech modulu.

<a id="symbol-08e9897febccb395"></a>
#### `bad`

**ID:** `SYMBOL-08e9897febccb395` · **Umístění:** `28` · **Zmrazený rozsah (historie):** `28–44` · **Zmrazený název (historie):** `ok.bad` · **Role:** pomocná definice

Vypíše červený řádek se značkou ✗ a textem z prvního argumentu a zvýší počítadlo `BAD` o 1. Hodnota `BAD` rozhoduje o návratovém kódu skriptu (ř. 107). Podle míst volání ve zdroji se volá ve všech 4 částech modulu.

<a id="symbol-5a950544dae752fe"></a>
#### `head2`

**ID:** `SYMBOL-5a950544dae752fe` · **Umístění:** `29` · **Zmrazený rozsah (historie):** `29–44` · **Zmrazený název (historie):** `ok.bad.head2` · **Role:** pomocná definice

Vypíše prázdný řádek a tučný nadpis z prvního argumentu; nic nepočítá. Podle míst volání ve zdroji se volá jednou v úvodu před částmi a)–d) (ř. 67).

<a id="symbol-4ca091614a230766"></a>
#### `svet`

**ID:** `SYMBOL-4ca091614a230766` · **Umístění:** `55–58` · **Zmrazený rozsah (historie):** `54–65` · **Role:** pomocná definice

Pro jméno z prvního argumentu smaže a znovu založí `T/app_<jméno>` s fotkou `uploads/7/f.jpg` (čistá data kontejneru). Podle míst volání ve zdroji se volá v částech a), b) a c).

<a id="symbol-36966fa032b87be3"></a>
#### `zaloha`

**ID:** `SYMBOL-36966fa032b87be3` · **Umístění:** `60–65` · **Zmrazený rozsah (historie):** `59–73` · **Role:** pomocná definice

Pro svět z prvního argumentu založí `T/<svět>/backups`, prázdný log a heartbeat a spustí skutečný `scripts/backup.sh` s podvrženým `PATH`, `FAKE_APPDATA` na `T/app_<svět>` a proměnnými `GB_BACKUP_*`; výstup do `out.txt`, vrací kód skriptu. Podle míst volání ve zdroji se volá v částech a), b) a c).

## Modul 10: `test_u7_zaloha_food_not_found_2026_10_15.sh`

**Zdroj:** `scripts/tests/test_u7_zaloha_food_not_found_2026_10_15.sh` · **Jazyk:** shell (`bash`)

Skript (15. 10. 2026, U7-4) podle hlavičky hlídá, že `scripts/backup.sh` zálohuje i měření nenalezených potravin `data/food_not_found.json` (popis zálohy viz [reference aplikační zálohy](../provoz/zalohy-aplikace.md)). `KOREN` je kořen repozitáře (dvě úrovně nad složkou testu), lze ho přepsat proměnnou `GB_TEST_KOREN` (podle komentáře pro důkaz „dnes spadne“ nad jiným stromem). Podvržený `docker` (heredoc ř. 36–58) obslouží `pg_dump`, `tar`, `cat` (s `FAKE_NF_CAT=spadl` selže kódem 2 u souboru měření) a trojstavovou sondu `sh`. Hlavička uvádí, že před U7-4 padalo 5 z 10 kontrol; kontrol (`ok`/`bad`) je v souboru opravdu deset, že pět z nich padalo, test nedokládá. Skript končí příkazem `[ "$BAD" -eq 0 ]`. Shellový soubor nemá ve zmrazeném inventáři vlastní identitu modulu (C1 v něm vede jen funkce), proto oddíly níže nemají ID ani kotvu; popis oddílů je ruční četba zdroje.

### Oddíly skriptu (bez vlastního ID)

#### Část a) – a) Soubor měření neexistuje

**Řádky:** `70–78`

**Příprava:** Smazaný `food_not_found.json`; [`zaloha`](#symbol-381a7f1449a18973) `a`.

**Požadovaný assert contract:** Kód 0, `.done` a žádný `food_not_found_*`; v logu `food_not_found.json zatím neexistuje`.

**Meze:** Jen tento stav. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Část b) – b) Soubor měření existuje

**Řádky:** `80–94`

**Příprava:** Syntetický JSON měření (počty skenů a hledání); [`zaloha`](#symbol-381a7f1449a18973) `b`.

**Požadovaný assert contract:** Kód 0 a `food_not_found_*.json.gz` v sadě; rozbalený obsah = živý soubor; v `.done` řádek, jehož první pole je název kopie; v sadě je `uploads_*.tar.gz` a `.done` má řádek `glucobite_`.

**Meze:** Zpráva říká „DB + uploads v sadě“; uploads se ověřují existencí souboru, ne řádkem v `.done`. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Část c) – c) Kopie měření selže

**Řádky:** `96–104`

**Příprava:** `FAKE_NF_CAT=spadl`; [`zaloha`](#symbol-381a7f1449a18973) `c`.

**Požadovaný assert contract:** Kód 0, `.done` a žádný `food_not_found_*`; v logu `VAROVÁNÍ: záloha měření nenalezených potravin`; žádný `.part`.

**Meze:** Selhání se simuluje jen u `cat`. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

#### Část d) – d) Statika

**Řádky:** `106–107`

**Příprava:** `scripts/backup.sh`.

**Požadovaný assert contract:** `bash -n` projde.

**Meze:** Jen syntaxe. Vazba: bez CALC (test spouští nebo čte provozní skript; žádný volaný symbol není v `symbol_names` výpočetních karet).

### Vlastní funkce

<a id="symbol-e93810b5e2cf2111"></a>
#### `ok`

**ID:** `SYMBOL-e93810b5e2cf2111` · **Umístění:** `27` · **Zmrazený rozsah (historie):** `27–45` · **Role:** pomocná definice

Vypíše zelený řádek se značkou ✓ a textem z prvního argumentu a zvýší počítadlo `OK` o 1. Podle míst volání ve zdroji se volá ve všech 4 částech modulu.

<a id="symbol-8687baa9bcb923de"></a>
#### `bad`

**ID:** `SYMBOL-8687baa9bcb923de` · **Umístění:** `28` · **Zmrazený rozsah (historie):** `28–45` · **Zmrazený název (historie):** `ok.bad` · **Role:** pomocná definice

Vypíše červený řádek se značkou ✗ a textem z prvního argumentu a zvýší počítadlo `BAD` o 1. Hodnota `BAD` rozhoduje o návratovém kódu skriptu (ř. 110). Podle míst volání ve zdroji se volá ve všech 4 částech modulu.

<a id="symbol-2bacbb5736596c23"></a>
#### `head2`

**ID:** `SYMBOL-2bacbb5736596c23` · **Umístění:** `29` · **Zmrazený rozsah (historie):** `29–45` · **Zmrazený název (historie):** `ok.bad.head2` · **Role:** pomocná definice

Vypíše prázdný řádek a tučný nadpis z prvního argumentu; nic nepočítá. Podle míst volání ve zdroji se volá jednou v úvodu před částmi a)–d) (ř. 68).

<a id="symbol-381a7f1449a18973"></a>
#### `zaloha`

**ID:** `SYMBOL-381a7f1449a18973` · **Umístění:** `61–66` · **Zmrazený rozsah (historie):** `60–74` · **Role:** pomocná definice

Pro svět z prvního argumentu založí `T/<svět>/backups`, prázdný log a heartbeat a spustí skutečný `scripts/backup.sh` s podvrženým `PATH`, `FAKE_APPDATA` na `T/appdata` a proměnnými `GB_BACKUP_*`; výstup do `out.txt`, vrací kód skriptu. Podle míst volání ve zdroji se volá v částech a), b) a c).

## Dohledatelnost vnořených funkcí

Vnořené anonymní funkce zmrazený inventář těchto souborů nevede. Python moduly nemají vnořené definice ani lambdy; shellové funkce jsou všechny na nejvyšší úrovni svého skriptu (hlavního nebo skriptu atrapy v heredocu), proto je každá svým vlastním vlastníkem. Build to ověřuje podle rozsahů řádků.

## Rozsah důkazu

Assert contract oddílu nebo případu může být užší než jeho nadpis nebo zpráva `ok`. Nadpisy, komentáře, docstringy a texty zpráv popisují záměr autora testu; co test opravdu požaduje, uvádí vždy kontrola a meze. Odkazy na helpery a funkce build ověřuje strojově: případ, oddíl nebo helper odkazuje jen na definici, kterou ve svém kódu (bez komentářů a literálů) opravdu volá.

U shellových souborů je zmrazený inventář jen lexikální: rozsahy často začínají o řádek dřív nebo končí daleko za definicí a jména dostala předponu cizí funkce (např. `ok.bad.head2`), protože inventář nesledoval konec jednořádkových těl. Podle `ROOT-UPRESNENI-C08-IDENTITA.json` platí jméno a druh v aktuálním zdroji: identita shellové funkce je soubor, poslední článek zmrazeného jména a druh `function`, jednoznačně ve zdroji; předpona je jen historie. Rozsah se bere čerstvě od řádku `jméno() {` po vyrovnání složené závorky (kód bez komentářů a literálů). Funkce v tělech heredoců patří skriptům atrap, ne testu; jejich volání se hledá jen v těle téhož heredocu. Uživatele funkcí počítá build podle míst volání jména v pozici příkazu.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Přiřazení všech 85 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala spuštění `bash`, pytest, PowerShellu ani PostgreSQL. Produkční `scripts/backup.sh`, `backup-to-nas.sh`, `server/backup-server.sh`, `nas/pull-from-server.sh`, `cleanup.sh`, `fix-prava-data.sh`, `restore.sh`, `docker/run-full-gate.sh`, `deploy-backend.ps1`, `gb.ps1`, `health-check.ps1`, `mobile/build-apk.ps1`, `backend/scripts/check_consent_versions.py`, návody v `docs/`, `.gitignore`, changelog ani cizí testové moduly se zde nečetly; odkazy vedou na jejich přijaté reference, kde existují. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
