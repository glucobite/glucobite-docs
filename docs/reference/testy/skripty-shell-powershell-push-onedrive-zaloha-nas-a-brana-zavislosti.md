# Testy skriptů v shellu a PowerShellu: odmítnutí push, skripty bez OneDrive, záloha na NAS a brána závislostí

[Reference](../README.md) · [Vývojářský obal `gb.ps1`](../provoz/gb-vyvojarsky-obal.md) · [Reference doplnění běhových závislostí](../provoz/brana-behovych-zavislosti.md) · [Reference plné a noční testovací brány](../provoz/plna-brana.md)

Pět testů ve složce `scripts/tests/` je samostatných skriptů v PowerShellu a bashi, ne modulů pytest. Hlídají odmítnutí `gb.ps1 push`, skripty bez OneDrive, skripty práce na více počítačích přes NAS a krok brány nasazení, který dočasně doplní chybějící běhové závislosti. Každý skript vypisuje řádky OK a CHYBA (nebo VADA) a končí kódem 0 jen bez vady. Testy PowerShellu pracují v dočasné složce s kopií skriptu nebo se zkušebními složkami místo NASu; testy brány podvrhnou `docker`, `pip` a `python` v `PATH`, takže skutečný Docker ani server se nepoužijí.

**Platnost (`test-gb-push-odmitne_2026_11_04.ps1`):** Testový kód repozitáře; testy nejsou součástí APK, serveru ani aplikací hodinek. Hlídaný `scripts/gb.ps1` je vývojářský obal, který se spouští z repozitáře na počítači; na HEAD `60cfb7572` je shodný s revizí `1dae80729`, ze které byl 18. 11. 2026 nasazen backend 1.56.0, v žádném vydání ale není.

**Platnost (`test-skripty-bez-onedrive_2026_11_02.sh`):** Testový kód repozitáře; testy nejsou součástí APK, serveru ani aplikací hodinek. Test hlídá skripty repozitáře (21 vyjmenovaných, `scripts/sestav-hodinky.ps1` a všechny sledované `.ps1` a `.sh` mimo `docs/` a testy). Vyjmenované skripty na HEAD `60cfb7572` jsou shodné s revizí `1dae80729`, ze které byl 18. 11. 2026 nasazen backend 1.56.0; samy v žádném vydání nejsou.

**Platnost (`test-zaloha-na-nas_2026_11_03.ps1`):** Testový kód repozitáře; testy nejsou součástí APK, serveru ani aplikací hodinek. Hlídané `scripts/zaloha-na-nas.ps1`, `scripts/predej.ps1` a `scripts/prevezmi.ps1` jsou vývojářské nástroje pro práci na více počítačích; na HEAD `60cfb7572` jsou shodné s revizí `1dae80729`, ze které byl 18. 11. 2026 nasazen backend 1.56.0, v žádném vydání ale nejsou.

**Platnost (`test_k_g5_1_brana_zavislosti_2026_10_24.sh`):** Testový kód repozitáře; testy nejsou součástí APK, serveru ani aplikací hodinek. Hlídaná společná část bran `docker/_brana-spolecne.sh` a pomocník `docker/brana_zavislosti.py` na HEAD `60cfb7572` jsou shodné s revizí `1dae80729`, ze které byl 18. 11. 2026 nasazen backend 1.56.0. Brána běží při nasazení nad kopií repozitáře v běžícím kontejneru; testy v žádném vydání nejsou.

**Platnost (`test_brana_serving_jsonschema_2026_11_03.sh`):** Testový kód repozitáře; testy nejsou součástí APK, serveru ani aplikací hodinek. Hlídaná společná část bran `docker/_brana-spolecne.sh`, pomocník `docker/brana_zavislosti.py` a `docker/Dockerfile` na HEAD `60cfb7572` jsou shodné s revizí `1dae80729`, ze které byl 18. 11. 2026 nasazen backend 1.56.0. Brána běží při nasazení nad kopií repozitáře v běžícím kontejneru; testy v žádném vydání nejsou.

Stránka popisuje 20 pojmenovaných funkcí pěti skriptů. Skripty byly přečteny celé na HEAD `60cfb7572` přes git bez spuštění. Pojmenované funkce určil lexikální výčet mimo heredoc, konec těla počítání složených závorek mimo řetězce, křížově ověřené zavírací závorkou v odsazení deklarace. Vnořená funkce má jméno `rodič.dítě`. Oddíly těla skriptu, ve kterých jsou samotné kontroly, identitu nemají a popisuje je úvod oddílu souboru. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`).

## Soubor `scripts/tests/test-gb-push-odmitne_2026_11_04.ps1`

Soubor má 57 řádků (SHA-256 obsahu v LF `3580118b6ea357acbbb530107f122bc2626b6ade4fcebc0086f834b863863053`). Přidal ho commit `f1634a4c6` (3. 11. 2026) a od té doby se nezměnil. Test v PowerShellu ze 3. 11. 2026 (název souboru nese datum 4. 11.) hlídá, že `scripts/gb.ps1 push` odmítne práci: přidání všeho by přibalilo i cizí rozpracované soubory. Tělo skriptu zkopíruje `gb.ps1` do dočasné složky, nasměruje `GIT_DIR` na neexistující cestu a `GIT_CEILING_DIRECTORIES` na tu složku, takže git nic nenajde. Tři bloky: push s `-Message` musí skončit kódem 2 s hláškou „ODMITNUTO“, odkazem na `CLAUDE.md` a radou `git add <soubor>` a nesmí spustit git (žádný záznam `*-push-git.txt`); push bez `-Message` musí skončit totéž; původní `gb.ps1` musí být čisté ASCII. Na konci obnoví proměnné, smaže dočasnou složku, vypíše souhrn a při chybě skončí kódem 1. Pojmenovaných funkcí: 1; kontroly samy jsou v těle skriptu, ne ve funkcích.

<a id="symbol-1e2e32c7c761dd10"></a>
### `Over`

**ID:** `SYMBOL-1e2e32c7c761dd10` · **Druh:** funkce · **Zdroj:** `scripts/tests/test-gb-push-odmitne_2026_11_04.ps1:17–19`

```powershell
function Over([string]$jmeno, [bool]$podminka) {
```

**Účel:** Zapíše výsledek jedné kontroly do počítadel skriptu.

**Vstupy:** `$jmeno`: popis kontroly; `$podminka`: výsledek.

**Výstup:** Nic nevrací; vypíše „OK“ nebo „CHYBA“ s popisem.

**Postup:** Při splněné podmínce zvýší `$script:ok` a vypíše „OK“, jinak zvýší `$script:chyby` a vypíše „CHYBA“.

**Vedlejší účinky:** Výpis na konzoli; změna proměnných v oboru skriptu.

**Chyby a meze:** Žádné; souhrn a kód 1 při chybě dělá konec skriptu.

**Volající a návaznosti:** Všechny kontroly těla skriptu.

**Čas a životní cyklus:** Definována na začátku skriptu; volá se za běhu.

## Soubor `scripts/tests/test-skripty-bez-onedrive_2026_11_02.sh`

Soubor má 154 řádků (SHA-256 obsahu v LF `37e5f74374733a2a42c3f27be8f30834b6ec37a2ff433197dbecfc0d0cbaf4f0`). Přidal ho commit `52d7e2a1e` (2. 11. 2026) a od té doby se nezměnil. Test v bashi z 2. 11. 2026 hlídá, že skripty OneDrive neovládají ani nezmiňují (projekt se přesunul mimo OneDrive). Tělo skriptu: oddíl 1 projde 21 vyjmenovaných živých skriptů a testů, oddíl 1b dva skripty webu, je-li složka webu vedle repozitáře; oddíl 2 projde všechny sledované `.ps1` a `.sh` mimo `docs/` a testy a hledá ukončení nebo spuštění OneDrive (prázdný výpis gitu je vada); oddíl 3 povolí v `scripts/sestav-hodinky.ps1` OneDrive jen ve funkci, proměnných prostředí a varování o klíči v cloudu a hlídá ASCII. Kód 0 jen bez vady. Pojmenovaných funkcí: 5; kontroly samy jsou v těle skriptu, ne ve funkcích.

<a id="symbol-c986702341902243"></a>
### `ok`

**ID:** `SYMBOL-c986702341902243` · **Druh:** funkce · **Zdroj:** `scripts/tests/test-skripty-bez-onedrive_2026_11_02.sh:31`

```bash
ok()    { printf '  \033[32m✓\033[0m %s\n' "$1"; OK=$((OK + 1)); }
```

**Účel:** Zapíše splněnou kontrolu.

**Vstupy:** `$1`: popis kontroly.

**Výstup:** Nic nevrací; vypíše řádek s popisem.

**Postup:** Zvýší počítadlo `OK` a vypíše popis se zelenou značkou zaškrtnutí.

**Vedlejší účinky:** Výpis; změna proměnné skriptu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Kontroly těla skriptu a `zkontroluj_bez_zminky`.

**Čas a životní cyklus:** Definována na začátku skriptu; volá se za běhu.

<a id="symbol-b9435ec67d5a719b"></a>
### `bad`

**ID:** `SYMBOL-b9435ec67d5a719b` · **Druh:** funkce · **Zdroj:** `scripts/tests/test-skripty-bez-onedrive_2026_11_02.sh:32`

```bash
bad()   { printf '  \033[31m✗ %s\033[0m\n' "$1"; BAD=$((BAD + 1)); }
```

**Účel:** Zapíše vadu.

**Vstupy:** `$1`: popis vady.

**Výstup:** Nic nevrací; vypíše řádek s popisem.

**Postup:** Zvýší počítadlo `BAD` a vypíše celý řádek se značkou křížku červeně.

**Vedlejší účinky:** Výpis; změna proměnné skriptu.

**Chyby a meze:** Žádné; nenulové `BAD` dá na konci skriptu kód 1.

**Volající a návaznosti:** Kontroly těla skriptu a `zkontroluj_bez_zminky`.

**Čas a životní cyklus:** Definována na začátku skriptu; volá se za běhu.

<a id="symbol-d1e54faa69613300"></a>
### `info`

**ID:** `SYMBOL-d1e54faa69613300` · **Druh:** funkce · **Zdroj:** `scripts/tests/test-skripty-bez-onedrive_2026_11_02.sh:33`

```bash
info()  { printf '  · %s\n' "$1"; }
```

**Účel:** Vypíše informační řádek bez vlivu na výsledek.

**Vstupy:** `$1`: text.

**Výstup:** Nic nevrací.

**Postup:** Vypíše text s tečkou na začátku.

**Vedlejší účinky:** Výpis.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Oddíl 1b (Web-GlucoBite vedle repozitáře není).

**Čas a životní cyklus:** Definována na začátku skriptu; volá se za běhu.

<a id="symbol-d40d984c4680add2"></a>
### `head2`

**ID:** `SYMBOL-d40d984c4680add2` · **Druh:** funkce · **Zdroj:** `scripts/tests/test-skripty-bez-onedrive_2026_11_02.sh:34`

```bash
head2() { printf '\n\033[1m%s\033[0m\n' "$1"; }
```

**Účel:** Vypíše tučný nadpis oddílu.

**Vstupy:** `$1`: text nadpisu.

**Výstup:** Nic nevrací.

**Postup:** Vypíše prázdný řádek a nadpis tučně.

**Vedlejší účinky:** Výpis.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Oddíly 1, 1b, 2 a 3.

**Čas a životní cyklus:** Definována na začátku skriptu; volá se za běhu.

<a id="symbol-24eb4bc1a0291eb7"></a>
### `zkontroluj_bez_zminky`

**ID:** `SYMBOL-24eb4bc1a0291eb7` · **Druh:** funkce · **Zdroj:** `scripts/tests/test-skripty-bez-onedrive_2026_11_02.sh:68–90`

```bash
zkontroluj_bez_zminky() {   # $1 = kořen, $2 = relativní cesta
```

**Účel:** Zkontroluje, že jeden skript slovo OneDrive vůbec nezmiňuje a skript PowerShellu je čisté ASCII.

**Vstupy:** `$1`: kořen repozitáře; `$2`: relativní cesta.

**Výstup:** Nic nevrací; výsledek zapíše přes `ok` a `bad`.

**Postup:** Neexistující soubor je vada „NEVÍME“ a funkce skončí. Jinak hledá `onedrive` bez ohledu na velikost písmen; nález je vada s prvními třemi řádky. U `.ps1` navíc hledá ne-ASCII znak (`grep -P`); nález je vada s prvními dvěma řádky.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Vyžaduje `grep` s volbou `-P`. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Oddíly 1 a 1b.

**Čas a životní cyklus:** Definována na začátku skriptu; volá se za běhu.

## Soubor `scripts/tests/test-zaloha-na-nas_2026_11_03.ps1`

Soubor má 137 řádků (SHA-256 obsahu v LF `0d9e09b92b9bd2414bafc819654b50acfb9911acb40f07cfdc05d207ccb07ee3`). Přidal ho commit `3f18a7c95` (3. 11. 2026); dál ho měnily commity `5e79cc401` (3. 11. 2026), `8f55ffc49` (3. 11. 2026), `f1634a4c6` (3. 11. 2026). Test v PowerShellu ze 3. 11. 2026 hlídá skripty práce na více počítačích `zaloha-na-nas.ps1`, `predej.ps1` a `prevezmi.ps1` nad dočasnými složkami místo NASu, bez upozornění Windows. Tělo skriptu založí zkušební repozitář, NAS a druhý počítač a má třináct bloků: pojistky prázdného zdroje a malého počtu souborů (kód 2, počítadlo chyb), úspěšnou zálohu se značkou posledního úspěchu a zámkem, dvě selhání kopie za sebou a nápravu, odmítnutí cizího zámku při záloze i převzetí, předání s uvolněním zámku, převzetí do prázdné složky a pojistky převzetí: soubor, nová složka (i prázdná) a novější soubor jen na tomto počítači; vynechané složky sestavení převzetí nevadí. Na konci smaže dočasnou složku a při chybě skončí kódem 1. Pojmenovaných funkcí: 3; kontroly samy jsou v těle skriptu, ne ve funkcích.

<a id="symbol-c5e16ca966155915"></a>
### `Over`

**ID:** `SYMBOL-c5e16ca966155915` · **Druh:** funkce · **Zdroj:** `scripts/tests/test-zaloha-na-nas_2026_11_03.ps1:10–12`

```powershell
function Over([string]$jmeno, [bool]$podminka) {
```

**Účel:** Zapíše výsledek jedné kontroly do počítadel skriptu.

**Vstupy:** `$jmeno`: popis kontroly; `$podminka`: výsledek.

**Výstup:** Nic nevrací; vypíše „OK“ nebo „CHYBA“ s popisem.

**Postup:** Při splněné podmínce zvýší `$script:ok` a vypíše „OK“, jinak zvýší `$script:chyby` a vypíše „CHYBA“.

**Vedlejší účinky:** Výpis na konzoli; změna proměnných v oboru skriptu.

**Chyby a meze:** Žádné; souhrn a kód 1 při chybě dělá konec skriptu.

**Volající a návaznosti:** Všechny kontroly těla skriptu.

**Čas a životní cyklus:** Definována na začátku skriptu; volá se za běhu.

<a id="symbol-802999d47b0d8a47"></a>
### `Spust`

**ID:** `SYMBOL-802999d47b0d8a47` · **Druh:** funkce · **Zdroj:** `scripts/tests/test-zaloha-na-nas_2026_11_03.ps1:13–16`

```powershell
function Spust([string]$skript, [hashtable]$argy) {
```

**Účel:** Spustí jeden ze skriptů práce s NASem v novém PowerShellu a vrátí jeho kód.

**Vstupy:** `$skript`: jméno skriptu ve složce `scripts`; `$argy`: tabulka parametrů.

**Výstup:** Návratový kód (`$LASTEXITCODE`).

**Postup:** Spustí `powershell -NoProfile -ExecutionPolicy Bypass -File <skript>` s parametry z tabulky (splatting); výstup zahodí.

**Vedlejší účinky:** Spuštění skriptu nad dočasnými složkami (kopie dat, zámek, soubory počítadel).

**Chyby a meze:** Výstup skriptu se nekontroluje; rozhoduje kód a stav složek.

**Volající a návaznosti:** Bloky těla skriptu (zálohy, předání a převzetí).

**Čas a životní cyklus:** Definována na začátku skriptu; volá se za běhu.

<a id="symbol-626ca167b91d159b"></a>
### `Zamek`

**ID:** `SYMBOL-626ca167b91d159b` · **Druh:** funkce · **Zdroj:** `scripts/tests/test-zaloha-na-nas_2026_11_03.ps1:17`

```powershell
function Zamek { (Get-Content (Join-Path $nas 'KDO-PRACUJE.txt') -TotalCount 1).Trim() }
```

**Účel:** Přečte, kdo drží zámek na zkušebním NASu.

**Vstupy:** Bez parametrů (čte proměnnou `$nas` z oboru skriptu).

**Výstup:** První řádek `KDO-PRACUJE.txt` bez okrajových mezer.

**Postup:** Přečte první řádek souboru zámku a ořízne ho.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící soubor vyhodí výjimku (`$ErrorActionPreference = 'Stop'`).

**Volající a návaznosti:** Kontroly zámku v těle skriptu.

**Čas a životní cyklus:** Definována na začátku skriptu; `$nas` se nastaví až v bloku `try`.

## Soubor `scripts/tests/test_k_g5_1_brana_zavislosti_2026_10_24.sh`

Soubor má 154 řádků (SHA-256 obsahu v LF `8126c37385d657ff6c94fff0a4f36d660c1b5b695e55440fe632a6c0d563f708`). Přidal ho commit `6b01fb2c0` (24. 10. 2026); dál ho měnil commit `49226f506` (3. 11. 2026). Test v bashi z 24. 10. 2026 hlídá skutečnou funkci brány `brana_doinstaluj_bezove_zavislosti` a pomocníka `docker/brana_zavislosti.py`. Tělo skriptu najde Python 3.8 nebo novější, vytvoří podvržené `python` (převod cest v Git Bash), `pip` (zapisuje volání a podle `FAKE_PIP` vyrobí metadata) a `docker` (`exec` pustí příkaz místně). Čtyři oddíly: nic nechybí (pip se nevolá, výpis OK), chybějící `pyrage==1.4.0` se doinstaluje jen do dočasné složky v kopii, pip „projde“ bez instalace (kód 2 a hláška o chybějící závislosti), statická kontrola funkce (bez `--break-system-packages`, `--target "$zav"`, `bash -n`). Pojmenovaných funkcí: 5, z toho 1 vnořená; kontroly samy jsou v těle skriptu, ne ve funkcích.

<a id="symbol-2b69bfd290fc8185"></a>
### `ok`

**ID:** `SYMBOL-2b69bfd290fc8185` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_g5_1_brana_zavislosti_2026_10_24.sh:23`

```bash
ok()  { OK=$((OK + 1));  printf '  \033[32mOK\033[0m %s\n' "$1"; }
```

**Účel:** Zapíše splněnou kontrolu.

**Vstupy:** `$1`: popis kontroly.

**Výstup:** Nic nevrací; vypíše řádek s popisem.

**Postup:** Zvýší počítadlo `OK` a vypíše popis s předponou „OK“ zeleně.

**Vedlejší účinky:** Výpis; změna proměnné skriptu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Kontroly těla skriptu.

**Čas a životní cyklus:** Definována na začátku skriptu; volá se za běhu.

<a id="symbol-63aee2135c26ae4d"></a>
### `bad`

**ID:** `SYMBOL-63aee2135c26ae4d` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_g5_1_brana_zavislosti_2026_10_24.sh:24`

```bash
bad() { BAD=$((BAD + 1)); printf '  \033[31mVADA\033[0m %s\n' "$1"; }
```

**Účel:** Zapíše vadu.

**Vstupy:** `$1`: popis vady.

**Výstup:** Nic nevrací; vypíše řádek s popisem.

**Postup:** Zvýší počítadlo `BAD` a vypíše předponu „VADA“ červeně a za ní popis.

**Vedlejší účinky:** Výpis; změna proměnné skriptu.

**Chyby a meze:** Žádné; nenulové `BAD` dá na konci skriptu kód 1.

**Volající a návaznosti:** Kontroly těla skriptu.

**Čas a životní cyklus:** Definována na začátku skriptu; volá se za běhu.

<a id="symbol-96efda569755014d"></a>
### `priprav`

**ID:** `SYMBOL-96efda569755014d` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_g5_1_brana_zavislosti_2026_10_24.sh:82–90`

```bash
priprav() {
```

**Účel:** Připraví malou kopii repozitáře, jakou brána vidí v kontejneru.

**Vstupy:** Bez parametrů.

**Výstup:** Nic nevrací.

**Postup:** Smaže a znovu vytvoří `$T/src` se složkami `docker` a `backend` (a `$T/site`), zkopíruje skutečný `docker/brana_zavislosti.py`, zapíše `requirements.txt` s `fastapi==0.116.2` a `pyrage==1.4.0`, prázdný `requirements-serving.txt` a vyprázdní záznam volání pipu.

**Vedlejší účinky:** Zápis do dočasné složky.

**Chyby a meze:** Chyba kopírování se potlačí (`|| true`); chybějící pomocník se projeví až v bráně.

**Volající a návaznosti:** Oddíly 1 až 3.

**Čas a životní cyklus:** Definována na začátku skriptu; volá se za běhu.

<a id="symbol-4c3c4f6d0e38d52a"></a>
### `pust`

**ID:** `SYMBOL-4c3c4f6d0e38d52a` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_g5_1_brana_zavislosti_2026_10_24.sh:93–108`

```bash
pust() {
```

**Účel:** Spustí skutečnou funkci `brana_doinstaluj_bezove_zavislosti` z `docker/_brana-spolecne.sh` v podshellu s podvrženými programy.

**Vstupy:** Bez parametrů.

**Výstup:** Návratový kód podshellu (kód brány); výstup jde do `$T/out.txt`.

**Postup:** V podshellu dá `$T/bin` na začátek `PATH` a nastaví záznam volání pipu. Pojistka: pokud `docker`, `pip` nebo `python` nejsou podvržené programy z `$T/bin`, skončí kódem 97. Načte `_brana-spolecne.sh`, nastaví `SRC`, `SRCB` a `APP=fake`, předefinuje `brana_env` a zavolá funkci brány.

**Vedlejší účinky:** Spuštění podvržených programů a pomocníka brány nad dočasnou složkou; skutečný docker ani pip se nevolají.

**Chyby a meze:** Kód 2 brány (STOP) je očekávaný výsledek některých oddílů.

**Volající a návaznosti:** Oddíly 1 až 3.

**Čas a životní cyklus:** Definována na začátku skriptu; volá se za běhu.

<a id="symbol-8280174e5b72a588"></a>
### `pust.brana_env`

**ID:** `SYMBOL-8280174e5b72a588` · **Druh:** vnořená funkce · **Zdroj:** `scripts/tests/test_k_g5_1_brana_zavislosti_2026_10_24.sh:105`

```bash
brana_env() { echo "PYTHONPATH=$SRCB:$SRC/.brana-zavislosti:$T/site"; }
```

**Účel:** Nahradí v bráně funkci `brana_env` tak, aby pomocník viděl i podvržené „systémové“ balíky.

**Vstupy:** Bez parametrů.

**Výstup:** Text `PYTHONPATH=<kopie backendu>:<dočasná složka závislostí>:<$T/site>`.

**Postup:** Vypíše přiřazení `PYTHONPATH` se třemi cestami.

**Vedlejší účinky:** Výpis.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Funkce brány `brana_doinstaluj_bezove_zavislosti` (místo skutečné `brana_env`).

**Čas a životní cyklus:** Definuje se při každém volání `pust` v podshellu.

## Soubor `scripts/tests/test_brana_serving_jsonschema_2026_11_03.sh`

Soubor má 163 řádků (SHA-256 obsahu v LF `b45d3f0a720fd72c8c11394f4697f3c9588a41fe2bdb5627d0b08989f5f28228`). Přidal ho commit `49226f506` (3. 11. 2026) a od té doby se nezměnil. Test v bashi ze 3. 11. 2026 hlídá, že brána vidí i `backend/requirements-serving.txt`, který `docker/Dockerfile` také instaluje. Tělo skriptu má stejné podvržené programy jako test z 24. 10. a „kontejner“ s numpy 2.4.0. Čtyři oddíly: chybějící `numpy==2.5.1` ze serving souboru se doinstaluje do dočasné složky, chybějící serving soubor v kopii dá STOP s kódem 2 bez volání pipu, pomocník zvládne víc souborů a duplicitu vypíše jednou (chybějící soubor dá kód 2), statická kontrola (`jsonschema` v kladné detekci, serving soubor ve funkci, Dockerfile, `bash -n`). Pojmenovaných funkcí: 6, z toho 1 vnořená; kontroly samy jsou v těle skriptu, ne ve funkcích.

<a id="symbol-8e9408a04efaf296"></a>
### `ok`

**ID:** `SYMBOL-8e9408a04efaf296` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_brana_serving_jsonschema_2026_11_03.sh:26`

```bash
ok()  { OK=$((OK + 1));  printf '  \033[32mOK\033[0m %s\n' "$1"; }
```

**Účel:** Zapíše splněnou kontrolu.

**Vstupy:** `$1`: popis kontroly.

**Výstup:** Nic nevrací; vypíše řádek s popisem.

**Postup:** Zvýší počítadlo `OK` a vypíše popis s předponou „OK“ zeleně.

**Vedlejší účinky:** Výpis; změna proměnné skriptu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Kontroly těla skriptu.

**Čas a životní cyklus:** Definována na začátku skriptu; volá se za běhu.

<a id="symbol-78caf8e5c9062545"></a>
### `bad`

**ID:** `SYMBOL-78caf8e5c9062545` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_brana_serving_jsonschema_2026_11_03.sh:27`

```bash
bad() { BAD=$((BAD + 1)); printf '  \033[31mVADA\033[0m %s\n' "$1"; }
```

**Účel:** Zapíše vadu.

**Vstupy:** `$1`: popis vady.

**Výstup:** Nic nevrací; vypíše řádek s popisem.

**Postup:** Zvýší počítadlo `BAD` a vypíše předponu „VADA“ červeně a za ní popis.

**Vedlejší účinky:** Výpis; změna proměnné skriptu.

**Chyby a meze:** Žádné; nenulové `BAD` dá na konci skriptu kód 1.

**Volající a návaznosti:** Kontroly těla skriptu.

**Čas a životní cyklus:** Definována na začátku skriptu; volá se za běhu.

<a id="symbol-247dbf89f73eb246"></a>
### `dist`

**ID:** `SYMBOL-247dbf89f73eb246` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_brana_serving_jsonschema_2026_11_03.sh:78–81`

```bash
dist() {  # dist <slozka> <jmeno> <verze>
```

**Účel:** Vytvoří v zadané složce metadata nainstalovaného balíku.

**Vstupy:** `$1`: složka; `$2`: jméno; `$3`: verze.

**Výstup:** Nic nevrací.

**Postup:** Vytvoří složku `<jméno>-<verze>.dist-info` a v ní soubor `METADATA` se jménem a verzí.

**Vedlejší účinky:** Zápis do dočasné složky.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Příprava „kontejneru“ v těle skriptu (fastapi, lightgbm, scipy a numpy 2.4.0).

**Čas a životní cyklus:** Definována na začátku skriptu; volá se za běhu.

<a id="symbol-bbb4af0bdf39a456"></a>
### `priprav`

**ID:** `SYMBOL-bbb4af0bdf39a456` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_brana_serving_jsonschema_2026_11_03.sh:90–97`

```bash
priprav() {  # priprav [bez-serving]
```

**Účel:** Připraví malou kopii repozitáře, volitelně bez souboru závislostí pro modely.

**Vstupy:** `$1`: volitelně `bez-serving`.

**Výstup:** Nic nevrací.

**Postup:** Smaže a znovu vytvoří `$T/src` se složkami `docker` a `backend`, zkopíruje skutečný `docker/brana_zavislosti.py`, zapíše `requirements.txt` s `fastapi==0.116.2` a (bez argumentu `bez-serving`) `requirements-serving.txt` s `lightgbm==4.6.0`, `numpy==2.5.1` a `scipy==1.18.0`; vyprázdní záznam volání pipu.

**Vedlejší účinky:** Zápis do dočasné složky.

**Chyby a meze:** Chyba kopírování se potlačí (`|| true`).

**Volající a návaznosti:** Oddíly 1 a 2.

**Čas a životní cyklus:** Definována na začátku skriptu; volá se za běhu.

<a id="symbol-789ed5641b2a7893"></a>
### `pust`

**ID:** `SYMBOL-789ed5641b2a7893` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_brana_serving_jsonschema_2026_11_03.sh:99–112`

```bash
pust() {
```

**Účel:** Spustí skutečnou funkci `brana_doinstaluj_bezove_zavislosti` z `docker/_brana-spolecne.sh` v podshellu s podvrženými programy.

**Vstupy:** Bez parametrů.

**Výstup:** Návratový kód podshellu (kód brány); výstup jde do `$T/out.txt`.

**Postup:** V podshellu dá `$T/bin` na začátek `PATH` a nastaví záznam volání pipu. Pojistka: pokud `docker`, `pip` nebo `python` nejsou podvržené programy z `$T/bin`, skončí kódem 97. Načte `_brana-spolecne.sh`, nastaví `SRC`, `SRCB` a `APP=fake`, předefinuje `brana_env` a zavolá funkci brány.

**Vedlejší účinky:** Spuštění podvržených programů a pomocníka brány nad dočasnou složkou; skutečný docker ani pip se nevolají.

**Chyby a meze:** Kód 2 brány (STOP) je očekávaný výsledek některých oddílů.

**Volající a návaznosti:** Oddíly 1 a 2.

**Čas a životní cyklus:** Definována na začátku skriptu; volá se za běhu.

<a id="symbol-2e984727e8ca5d7a"></a>
### `pust.brana_env`

**ID:** `SYMBOL-2e984727e8ca5d7a` · **Druh:** vnořená funkce · **Zdroj:** `scripts/tests/test_brana_serving_jsonschema_2026_11_03.sh:109`

```bash
brana_env() { echo "PYTHONPATH=$SRCB:$SRC/.brana-zavislosti:$T/site"; }
```

**Účel:** Nahradí v bráně funkci `brana_env` tak, aby pomocník viděl i podvržené „systémové“ balíky.

**Vstupy:** Bez parametrů.

**Výstup:** Text `PYTHONPATH=<kopie backendu>:<dočasná složka závislostí>:<$T/site>`.

**Postup:** Vypíše přiřazení `PYTHONPATH` se třemi cestami.

**Vedlejší účinky:** Výpis.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Funkce brány `brana_doinstaluj_bezove_zavislosti` (místo skutečné `brana_env`).

**Čas a životní cyklus:** Definuje se při každém volání `pust` v podshellu.
