# Testy skriptů: odpojené nasazení přes ssh, zámek nasazení, umask po git pull a otisk v evidenci

[Reference](../README.md) · [Odpojený obal](../provoz/deploy-ssh.md#symbol-7889cd3670efad9f) · [Dočtení po pádu ssh](../provoz/deploy-ssh.md#symbol-a9b1f88980417547) · [Rozbor dočtení](../provoz/deploy-ssh.md#symbol-903fde6ce5ce2265) · [Dočtení v nasazení backendu](../provoz/deploy-ssh.md#symbol-9ca1d4e2f0b8fd99) · [Otisk z řádku (backend)](../provoz/deploy-ssh.md#symbol-ea368959c02d5a16) · [Otisk z řádku (dohled)](../provoz/nasazeni-dohledu.md#symbol-44723c4b398684e1) · [Poznámka otisku](../provoz/nasazeni-dohledu.md#symbol-ee128186880aaeab)

Čtyři testové moduly skriptů z 5. až 9. 11. 2026 hlídají nasazení přes ssh: odpojený běh na serveru, který přežije pád spojení, dočtení výsledku, zámek proti dvěma souběžným nasazením, práva souborů po serverovém `git pull` a otisk v evidenci nasazení. Dynamické testy běží jen v izolovaných kontejnerech bez sítě s vymyšlenými soubory; vymyšlené otisky a commity ze zdroje stránka neuvádí.

Stránka popisuje 37 definic 4 modulů s 37 případy testů. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu a spuštění; hranice definic určil modul `ast` nad textem souboru, křížově ověřené odsazením. Karty jsou definice modulu a metody tříd; vnořené funkce a anonymní funkce jsou součástí karty rodiče a konstanty modulů popisuje úvod oddílu souboru. Seznamy případů parametrizace jsou v dekorátorech zkrácené na počet. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`). Obrázkové značky z názvů testů, komentářů a řetězců kódu jsou v citacích na této stránce vynechané.

## Soubor `scripts/tests/test_k_r2z_1_nasazeni_log_na_serveru_2026_11_05.py`

Soubor má 243 řádků (SHA-256 obsahu v LF `4318f34bae266bd8bb73134ccc2e57c8238966ba6c45cc12f405e0da8053f106`). Přidal ho commit `e1ef39d93` (5. 11. 2026). Hlídá nasazení backendu, které přežije pád ssh (5. 11. 2026): `New-OdpojitelnySkript` v `scripts/_ssh-common.ps1` zabalí vzdálený skript tak, že na serveru běží odpojeně s výpisem do logu a kódem do souboru, a po pádu spojení PC výsledek dočte novým spojením. Dynamické testy generují obal skutečnou funkcí PowerShellu a pouštějí ho v izolovaném kontejneru bez sítě. Konstanty modulu: `_KOREN`, `_COMMON`, `_DEPLOY`, `_OBRAZ` (`python:3.12-slim`), `_VNITRNI` (vzorový vnitřní skript) a značka `skip_ps`. Definic: 13, z toho 7 testů; testy celkem: 11 případů.

**Platnost:** Testový kód repozitáře ve složce `scripts/tests/`; testy nejsou součástí žádného vydání. Hlídané skripty nasazení (`scripts/_ssh-common.ps1`, `scripts/deploy-backend.ps1`) jsou nástroje repozitáře spouštěné ručně z PC; na HEAD `60cfb7572` jsou shodné s revizemi nasazeného backendu 1.56.0 (`1dae80729`) a dohledu 1.18.0 (`d47ce4be4`), obojí nasazeno 18. 11. 2026. Testový soubor je s oběma revizemi shodný.

<a id="symbol-c8c3839d2096a583"></a>
### `_ps`

**ID:** `SYMBOL-c8c3839d2096a583` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r2z_1_nasazeni_log_na_serveru_2026_11_05.py:50–51`

```python
def _ps() -> str | None:
```

**Účel:** Najde spustitelný PowerShell.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta k `powershell` nebo `pwsh`, nebo `None`.

**Postup:** `shutil.which` pro `powershell`, pak `pwsh`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Značka `skip_ps`, `_ps_volej` a test odmítnutí ID.

**Čas a životní cyklus:** Synchronní; značka `skip_ps` ji volá při importu.

<a id="symbol-a6d860b316b03c35"></a>
### `_bash`

**ID:** `SYMBOL-a6d860b316b03c35` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r2z_1_nasazeni_log_na_serveru_2026_11_05.py:54–58`

```python
def _bash() -> str | None:
```

**Účel:** Najde bash pro kontrolu syntaxe vygenerovaného obalu.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta k bashi, nebo `None`.

**Postup:** Zkusí výchozí bash Gitu pro Windows a `shutil.which("bash")`; vrátí první existující cestu, která neleží v `System32` (tamní `bash.exe` je spouštěč WSL).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `test_obal_zachova_skript_doslova_a_ma_platnou_syntaxi_2026_11_05`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-2850308bf4798fda"></a>
### `_docker_ok`

**ID:** `SYMBOL-2850308bf4798fda` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r2z_1_nasazeni_log_na_serveru_2026_11_05.py:61–65`

```python
def _docker_ok() -> bool:
```

**Účel:** Zjistí, zda je k dispozici docker se staženým obrazem `python:3.12-slim`.

**Vstupy:** Bez parametrů; konstanta `_OBRAZ`.

**Výstup:** `True`, nebo `False`.

**Postup:** Bez příkazu `docker` vrátí `False`; jinak spustí `docker image inspect` obrazu (limit 60 s) a vrátí, zda skončil kódem 0.

**Vedlejší účinky:** Spouští `docker image inspect` (jen čtení).

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Značky `skipif` tohoto modulu a modulu zámku nasazení.

**Čas a životní cyklus:** Synchronní; značky ji volají při importu.

<a id="symbol-f9a36642d127f8b7"></a>
### `_ps_volej`

**ID:** `SYMBOL-f9a36642d127f8b7` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r2z_1_nasazeni_log_na_serveru_2026_11_05.py:68–75`

```python
def _ps_volej(tmp_path: Path, telo: str) -> None:
```

**Účel:** Spustí kousek PowerShellu po načtení `scripts/_ssh-common.ps1`.

**Vstupy:** `tmp_path`, `telo`: kód.

**Výstup:** Nic.

**Postup:** Zapíše `volej.ps1` s `$ErrorActionPreference = 'Stop'`, tečkovým načtením `_ssh-common.ps1` a tělem a spustí ho s `-NoProfile -ExecutionPolicy Bypass -File` (limit 120 s); kód musí být 0.

**Vedlejší účinky:** Zápis dočasného skriptu, spuštění PowerShellu.

**Chyby a meze:** Nenulový kód test shodí.

**Volající a návaznosti:** `_vygeneruj` a `test_read_docteny_vysledek_2026_11_05`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-9be2e9d3018a08ac"></a>
### `_zapis_lf`

**ID:** `SYMBOL-9be2e9d3018a08ac` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r2z_1_nasazeni_log_na_serveru_2026_11_05.py:78–79`

```python
def _zapis_lf(cesta: Path, text: str) -> None:
```

**Účel:** Zapíše text do souboru v UTF-8 s konci řádků LF.

**Vstupy:** `cesta`, `text`.

**Výstup:** Nic.

**Postup:** CRLF nahradí LF a zapíše bajty.

**Vedlejší účinky:** Zápis souboru.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy modulu a modul zámku nasazení.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-7258299fd16c01ea"></a>
### `_vygeneruj`

**ID:** `SYMBOL-7258299fd16c01ea` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r2z_1_nasazeni_log_na_serveru_2026_11_05.py:82–88`

```python
def _vygeneruj(tmp_path: Path, jmeno: str, volani: str) -> str:
```

**Účel:** Zavolá funkci PowerShellu a její textový výsledek uloží do souboru.

**Vstupy:** `tmp_path`, `jmeno`: jméno výstupního souboru, `volani`: volání funkce.

**Výstup:** Text uloženého souboru.

**Postup:** Přes `_ps_volej` přiřadí výsledek volání do proměnné, CRLF nahradí LF a zapíše ho v UTF-8 bez BOM; pak soubor přečte.

**Vedlejší účinky:** Zápis souboru, spuštění PowerShellu.

**Chyby a meze:** Chyba PowerShellu test shodí.

**Volající a návaznosti:** Testy obalu a modul zámku nasazení.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-2afe033b6ee21e55"></a>
### `test_common_ma_funkce_a_je_ascii_2026_11_05`

**ID:** `SYMBOL-2afe033b6ee21e55` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r2z_1_nasazeni_log_na_serveru_2026_11_05.py:96–100`

```python
def test_common_ma_funkce_a_je_ascii_2026_11_05():
```

**Účel:** Hlídá, že `_ssh-common.ps1` má funkce odpojeného nasazení a dočtení a je v ASCII.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Soubor jde dekódovat jako ASCII; obsahuje definice `New-OdpojitelnySkript`, `New-DocteniSkript` a `Read-DoctenyVysledek` na začátku řádku a texty `setsid`, `nohup` a `< /dev/null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-2d2937fbc9a2a35b"></a>
### `test_deploy_pouziva_obal_a_docteni_2026_11_05`

**ID:** `SYMBOL-2d2937fbc9a2a35b` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r2z_1_nasazeni_log_na_serveru_2026_11_05.py:103–115`

```python
def test_deploy_pouziva_obal_a_docteni_2026_11_05():
```

**Účel:** Hlídá, že `deploy-backend.ps1` posílá vzdálený skript v obalu a po pádu ssh dočte výsledek dřív, než vyhodnotí chybu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Skript volá `New-OdpojitelnySkript -Skript $remote…`, definuje `Invoke-DocteniNasazeni` a v pořadí obsahuje volání ssh s obaleným skriptem, větev pro kód 255 a vyhodnocení nenulového kódu. Obsahuje poznámku evidence o dočtení z logu serveru a všechny kódy vzdáleného skriptu (90 až 95 a 71) v šabloně, takže se význam kódů nezměnil.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-cac940c7af5266e6"></a>
### `test_obal_zachova_skript_doslova_a_ma_platnou_syntaxi_2026_11_05`

**ID:** `SYMBOL-cac940c7af5266e6` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r2z_1_nasazeni_log_na_serveru_2026_11_05.py:121–129`

```python
def test_obal_zachova_skript_doslova_a_ma_platnou_syntaxi_2026_11_05(tmp_path):
```

**Dekorátory:** `@skip_ps`

**Účel:** Hlídá, že obal z `New-OdpojitelnySkript` obsahuje vnitřní skript doslova a má platnou syntaxi bashe.

**Vstupy:** `tmp_path`; konstanta `_VNITRNI` (vnitřní skript s kroky, zvláštními znaky a kódem 93).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vygeneruje obal skutečnou funkcí PowerShellu. Obal obsahuje `_VNITRNI` doslova (heredoc v apostrofech) a značku `@@DEPLOYLOG@@`. Pokud je bash k dispozici, `bash -n` nad obalem skončí kódem 0.

**Vedlejší účinky:** Dočasné soubory, PowerShell a případně bash.

**Chyby a meze:** Bez PowerShellu (`powershell` ani `pwsh` v cestě) se test přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test. Značka `skip_ps`.

<a id="symbol-6be9fb58d69d241c"></a>
### `test_obal_odmitne_neplatne_id_a_kolizi_oddelovace_2026_11_05`

**ID:** `SYMBOL-6be9fb58d69d241c` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r2z_1_nasazeni_log_na_serveru_2026_11_05.py:133–143`

```python
def test_obal_odmitne_neplatne_id_a_kolizi_oddelovace_2026_11_05(tmp_path):
```

**Dekorátory:** `@skip_ps`

**Účel:** Hlídá, že obal odmítne neplatné ID běhu a vnitřní skript, který obsahuje oddělovač heredocu.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Dočasný skript PowerShellu zavolá `New-OdpojitelnySkript` s ID s mezerou a středníkem a se skriptem, který obsahuje koncový oddělovač `GB_KONEC_SKRIPTU_<id>`, a spočítá zachycené výjimky. Výstup musí hlásit dvě chyby.

**Vedlejší účinky:** Dočasný skript a PowerShell.

**Chyby a meze:** Bez PowerShellu (`powershell` ani `pwsh` v cestě) se test přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test. Značka `skip_ps`.

<a id="symbol-47419e3e297ea130"></a>
### `test_read_docteny_vysledek_2026_11_05`

**ID:** `SYMBOL-47419e3e297ea130` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r2z_1_nasazeni_log_na_serveru_2026_11_05.py:158–171`

```python
def test_read_docteny_vysledek_2026_11_05(tmp_path, vystup, stav, exit_, log_obsahuje):
```

**Dekorátory:** `@skip_ps` · `@pytest.mark.parametrize(('vystup', 'stav', 'exit_', 'log_obsahuje'), [5 případů], ids=['zelena', 'chyba-93', 'bezi', 'neni', 'spojeni'])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Ověřuje rozbor výstupu dočtení `Read-DoctenyVysledek` v pěti situacích.

**Vstupy:** `tmp_path`; `vystup`, `stav`, `exit_`, `log_obsahuje`: pět případů (zelená sada, chyba s kódem 93, běh ještě běží, běh neexistuje, spojení selhalo).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Výstup zapíše v LF, zavolá `Read-DoctenyVysledek` a uloží stav, kód (nebo `NULL`) a log. Stav a kód odpovídají případu, log obsahuje očekávaný řádek a neobsahuje značky `@@DEPLOYRC@@` ani `@@DOCTENO@@`.

**Vedlejší účinky:** Dočasné soubory a PowerShell.

**Chyby a meze:** Bez PowerShellu (`powershell` ani `pwsh` v cestě) se test přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test. Značka `skip_ps`.

<a id="symbol-5cc0aac8b0ae126d"></a>
### `test_pad_ssh_server_dobehne_a_pc_docte_2026_11_05`

**ID:** `SYMBOL-5cc0aac8b0ae126d` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r2z_1_nasazeni_log_na_serveru_2026_11_05.py:178–235`

```python
def test_pad_ssh_server_dobehne_a_pc_docte_2026_11_05(tmp_path):
```

**Dekorátory:** `@skip_ps` · `@pytest.mark.skipif(not _docker_ok(), reason=f"docker nebo obraz {_OBRAZ} na stroji není")`

**Účel:** Ověřuje v izolovaném kontejneru, že po pádu ssh nasazení na serveru doběhne a PC dočte celý výsledek.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vygeneruje tři obaly a tři skripty dočtení (hned, s čekáním 60 s a pro neznámý běh). Scénář v kontejneru `python:3.12-slim` bez sítě: (A) normální běh skončí kódem vnitřního skriptu a ukáže výpis živě; (B) obal ve vlastní skupině procesů po dvou sekundách zabije celou skupinu jako sshd při pádu spojení. Vnořená funkce `cti` čte výsledné soubory. Ověří: kód 93 a celý výpis u běhu A, úspěšný běh s kódem 0, u běhu B jen začátek výpisu, hned po pádu stav `BEZI`, po dočtení celý log se skutečným kódem 93, u neznámého běhu `NENI` a práva logu 600 (umask 077).

**Vedlejší účinky:** Spustí dočasný kontejner `glucobite-zkusebna-run8-ops-ssh-*` s `--network none` a `--rm`; sdílí jen dočasnou složku.

**Chyby a meze:** Bez PowerShellu (`powershell` ani `pwsh` v cestě) se test přeskočí. Bez dockeru nebo bez staženého obrazu se test přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test. Značky `skip_ps` a `skipif` bez dockeru.

<a id="symbol-59f91722df9f3075"></a>
### `test_docker_kontejnery_jmeno_izolovane_2026_11_05`

**ID:** `SYMBOL-59f91722df9f3075` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r2z_1_nasazeni_log_na_serveru_2026_11_05.py:238–243`

```python
def test_docker_kontejnery_jmeno_izolovane_2026_11_05():
```

**Účel:** Pojistka pravidel: modul smí pouštět jen vlastní izolovaný kontejner.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Přečte vlastní zdroj; jediné jméno kontejneru ve formátovacích řetězcích je `glucobite-zkusebna-run8-ops-ssh` a zdroj obsahuje `"--network", "none"`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte vlastní zdroj jako text. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_r8_a2_zamek_nasazeni_2026_11_06.py`

Soubor má 92 řádků (SHA-256 obsahu v LF `f18df6696303c2456cf412cfa5be5cd68e1d575d0c4e0e81d73f6fcca9ba080b`). Přidal ho commit `62ba89dd7` (5. 11. 2026). Hlídá zámek proti dvěma souběžným nasazením (6. 11. 2026): obal bere `flock` na `nasazeni.lock`, druhé nasazení skončí kódem 96 a nic nespustí, `deploy-backend.ps1` hlásí zámek a nedočtený výsledek pravdivě a návod skillu i runbook říkají, že Ctrl+C na PC nasazení na serveru nezastaví. Modul importuje pomocné funkce a konstanty z `test_k_r2z_1_nasazeni_log_na_serveru_2026_11_05` (jako `k`); kontejner je izolovaný bez sítě. Vlastní konstanta: `_KOREN`. Definic: 4, z toho 4 testy; testy celkem: 4 případy.

**Platnost:** Testový kód repozitáře ve složce `scripts/tests/`; testy nejsou součástí žádného vydání. Hlídané skripty nasazení (`scripts/_ssh-common.ps1`, `scripts/deploy-backend.ps1`) jsou nástroje repozitáře spouštěné ručně z PC; na HEAD `60cfb7572` jsou shodné s revizemi nasazeného backendu 1.56.0 (`1dae80729`) a dohledu 1.18.0 (`d47ce4be4`), obojí nasazeno 18. 11. 2026. Testový soubor je s oběma revizemi shodný. Návod skillu nasazení a runbook v `docs/` jsou dokumentace repozitáře, ne součást vydání.

<a id="symbol-9f90a279a899a113"></a>
### `test_obal_bere_zamek_s_kodem_96_2026_11_06`

**ID:** `SYMBOL-9f90a279a899a113` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8_a2_zamek_nasazeni_2026_11_06.py:24–30`

```python
def test_obal_bere_zamek_s_kodem_96_2026_11_06():
```

**Účel:** Hlídá, že obal odpojeného nasazení bere zámek `nasazeni.lock` dřív, než spustí odpojený běh.

**Vstupy:** Bez parametrů; modul `test_k_r2z_1_nasazeni_log_na_serveru_2026_11_05` importovaný jako `k` (cesta `_COMMON`).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `_ssh-common.ps1` (ASCII) otevírá deskriptor 9 na `nasazeni.lock` ve složce nasazení, volá `flock -w <sekundy> 9`, obsahuje značku `@@ZAMEK-NASAZENI@@` a `exit 96`; zámek je v textu před spuštěním `nohup bash` přes `$GB_SETSID`. Docstring: odpojený běh deskriptor zdědí, takže zámek platí i po pádu ssh.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-79791c24d247e0f8"></a>
### `test_deploy_hlasi_zamek_a_nedocteny_vysledek_pravdive_2026_11_06`

**ID:** `SYMBOL-79791c24d247e0f8` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8_a2_zamek_nasazeni_2026_11_06.py:33–40`

```python
def test_deploy_hlasi_zamek_a_nedocteny_vysledek_pravdive_2026_11_06():
```

**Účel:** Hlídá pravdivé hlášky `deploy-backend.ps1` při zámku a při nedočteném výsledku.

**Vstupy:** Bez parametrů; cesta `k._DEPLOY`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Skript má větev pro kód 96 se značkou zámku. Větev pro kód 255 s logem nasazení a bez dočtení leží před obecnou hláškou „další kroky NEPROBEHLY“ a skript obsahuje hlášky, že server možná pořád nasazuje a deploy se nemá opakovat.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-1a5c917ddd55f973"></a>
### `test_skill_a_runbook_rikaji_ctrl_c_nezastavi_2026_11_06`

**ID:** `SYMBOL-1a5c917ddd55f973` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8_a2_zamek_nasazeni_2026_11_06.py:43–48`

```python
def test_skill_a_runbook_rikaji_ctrl_c_nezastavi_2026_11_06():
```

**Účel:** Hlídá, že návod skillu nasazení a runbook říkají, že Ctrl+C na PC nasazení na serveru nezastaví.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Soubory `.claude/skills/glucobite-deploy-server/SKILL.md` a `docs/DEPLOY-SERVER-RUNBOOK.md` obsahují „Ctrl+C na PC“, „nezastaví“ a kód 96.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte dokumenty jako text. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-50a8200fa312a820"></a>
### `test_druhe_nasazeni_odmitne_zamek_i_po_padu_ssh_2026_11_06`

**ID:** `SYMBOL-50a8200fa312a820` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8_a2_zamek_nasazeni_2026_11_06.py:53–92`

```python
def test_druhe_nasazeni_odmitne_zamek_i_po_padu_ssh_2026_11_06(tmp_path):
```

**Dekorátory:** `@k.skip_ps` · `@pytest.mark.skipif(not k._docker_ok(), reason=f"docker nebo obraz {k._OBRAZ} na stroji není")`

**Účel:** Ověřuje v izolovaném kontejneru, že druhé souběžné nasazení odmítne zámek i po pádu ssh prvního.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pomocnými funkcemi modulu `k` vygeneruje tři obaly (dlouhý běh na 25 s a dva krátké). Scénář: první obal ve vlastní skupině procesů po dvou sekundách zabije (pád ssh), druhý obal během prvního skončí kódem 96 a jeho log nevznikne, po doběhnutí prvního (kód 0) třetí obal projde kódem 0. Vnořená funkce `cti` čte výsledné soubory.

**Vedlejší účinky:** Spustí dočasný kontejner `glucobite-zkusebna-run8-zamek-*` s `--network none` a `--rm`.

**Chyby a meze:** Bez PowerShellu (`powershell` ani `pwsh` v cestě) se test přeskočí. Bez dockeru nebo bez staženého obrazu se test přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test. Značky `k.skip_ps` a `skipif` bez dockeru.

## Soubor `scripts/tests/test_run9_umask_prava_po_git_pull_2026_11_09.py`

Soubor má 203 řádků (SHA-256 obsahu v LF `bd5ecb63c2f69984090a2113dc3bb1e9ac89ff23cea70875bd7d97ad85ffa641`). Přidal ho commit `32ea23e59` (9. 11. 2026). Hlídá práva souborů po serverovém `git pull` (9. 11. 2026): vzdálené šablony nasazení backendu i dohledu nastaví `umask 022` před `git pull`, backend po něm přidá čtení jen sledovaným souborům gitu a `redeploy.sh` před sestavením ověří čitelnost kódu dohledu, jinak zastaví. Docstring: zděděný `umask 077` odpojeného běhu dřív zapsal soubory s právy 600 a redeploy dohledu spadl. Dynamické testy běží v izolovaném kontejneru bez sítě s vymyšlenými soubory. Konstanty modulu: `_KOREN`, `_DEPLOY_BE`, `_DEPLOY_DASH`, `_REDEPLOY`, `_OBRAZ` (`node:24.15.0-bookworm`) a značka `skip_docker`. Definic: 13, z toho 8 testů; testy celkem: 10 případů.

**Platnost:** Testový kód repozitáře ve složce `scripts/tests/`; testy nejsou součástí žádného vydání. Hlídané skripty nasazení (`scripts/deploy-backend.ps1`, `admin-dashboard/deploy-dashboard.ps1` a `admin-dashboard/deploy/redeploy.sh`) jsou nástroje repozitáře spouštěné ručně z PC; na HEAD `60cfb7572` jsou shodné s revizemi nasazeného backendu 1.56.0 (`1dae80729`) a dohledu 1.18.0 (`d47ce4be4`), obojí nasazeno 18. 11. 2026. Testový soubor je s oběma revizemi shodný.

<a id="symbol-34bfcf62a508b416"></a>
### `_sablona`

**ID:** `SYMBOL-34bfcf62a508b416` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_umask_prava_po_git_pull_2026_11_09.py:39–42`

```python
def _sablona(cesta: Path) -> str:
```

**Účel:** Vyřízne ze skriptu nasazení vzdálenou šablonu (here-string `$sablona`).

**Vstupy:** `cesta`: skript `.ps1`.

**Výstup:** Text šablony.

**Postup:** Dekóduje skript jako ASCII, CRLF nahradí LF a vrátí úsek od `$sablona = @'` po řádek ukončení here-stringu.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící značka vyvolá `ValueError`.

**Volající a návaznosti:** `_git_pull_usek` a test šablony dohledu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-e2708895dbe9e50f"></a>
### `_git_pull_usek`

**ID:** `SYMBOL-e2708895dbe9e50f` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_umask_prava_po_git_pull_2026_11_09.py:45–47`

```python
def _git_pull_usek(cesta: Path) -> str:
```

**Účel:** Vyřízne ze šablony úsek od kroku `git pull` po zjištění commitu serveru.

**Vstupy:** `cesta`.

**Výstup:** Text úseku.

**Postup:** Z výsledku `_sablona` vezme text od `echo '@@KROK@@ git pull'` po přiřazení `SRVHEAD=`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Chybějící značka vyvolá `ValueError`.

**Volající a návaznosti:** Statické testy backendu a test v kontejneru.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-b258ebfb262723fd"></a>
### `_blok_redeploy`

**ID:** `SYMBOL-b258ebfb262723fd` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_umask_prava_po_git_pull_2026_11_09.py:50–54`

```python
def _blok_redeploy() -> str:
```

**Účel:** Vyřízne z `admin-dashboard/deploy/redeploy.sh` blok strážce čitelnosti.

**Vstupy:** Bez parametrů; konstanta `_REDEPLOY`.

**Výstup:** Text bloku.

**Postup:** Oba okrajové komentáře bloku musí existovat; vrátí text mezi nimi.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící blok test shodí.

**Volající a návaznosti:** `test_redeploy_strazce_pred_buildem_2026_11_09` a `test_redeploy_stop_kdyz_kod_necitelny_2026_11_09`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-7f90347bd5e5cbd0"></a>
### `_docker_ok`

**ID:** `SYMBOL-7f90347bd5e5cbd0` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_umask_prava_po_git_pull_2026_11_09.py:57–61`

```python
def _docker_ok() -> bool:
```

**Účel:** Zjistí, zda je k dispozici docker se staženým obrazem `node:24.15.0-bookworm`.

**Vstupy:** Bez parametrů; konstanta `_OBRAZ`.

**Výstup:** `True`, nebo `False`.

**Postup:** Bez příkazu `docker` vrátí `False`; jinak `docker image inspect` obrazu (limit 60 s) a jeho kód 0.

**Vedlejší účinky:** Spouští `docker image inspect` (jen čtení).

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Značka `skip_docker`.

**Čas a životní cyklus:** Synchronní; značka ji volá při importu.

<a id="symbol-720ce8f1e40ff59e"></a>
### `_pust`

**ID:** `SYMBOL-720ce8f1e40ff59e` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_umask_prava_po_git_pull_2026_11_09.py:67–73`

```python
def _pust(w: Path, scenar: str) -> subprocess.CompletedProcess:
```

**Účel:** Spustí scénář v izolovaném kontejneru.

**Vstupy:** `w`: sdílená dočasná složka; `scenar`: skript bashe.

**Výstup:** `subprocess.CompletedProcess`.

**Postup:** Zapíše `scenar.sh` v LF a spustí `docker run --rm` s náhodným jménem `glucobite-zkusebna-run9-d-umask-*`, `--network none`, uživatelem 1000:1000, domovskou složkou v `/tmp` a sdílenou složkou `/w` (limit 300 s).

**Vedlejší účinky:** Spustí dočasný kontejner.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Dva testy v kontejneru.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-3511cd2a43c0e15b"></a>
### `test_deploy_backend_umask_022_pred_git_pull_2026_11_09`

**ID:** `SYMBOL-3511cd2a43c0e15b` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_umask_prava_po_git_pull_2026_11_09.py:78–81`

```python
def test_deploy_backend_umask_022_pred_git_pull_2026_11_09():
```

**Účel:** Hlídá, že vzdálená šablona `deploy-backend.ps1` nastaví `umask 022` před `git pull`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V úseku `_git_pull_usek` je samostatný řádek `umask 022` a leží před řádkem `git pull`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-bf054d26c905f136"></a>
### `test_deploy_backend_chmod_jen_sledovanych_2026_11_09`

**ID:** `SYMBOL-bf054d26c905f136` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_umask_prava_po_git_pull_2026_11_09.py:84–94`

```python
def test_deploy_backend_chmod_jen_sledovanych_2026_11_09():
```

**Účel:** Hlídá, že pojistka práv po `git pull` přidá čtení jen sledovaným souborům gitu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Za `git pull` následuje `git ls-files -s -z`; za ním jsou módy `100644` a `100755`, vynechání symbolických odkazů a `chmod go+r`. Není tam plošné `chmod -R` ani `find .`, protože nesledované soubory jsou tajemství.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-5e7fde5cbab5ec1c"></a>
### `test_deploy_dashboard_umask_022_pred_git_pull_2026_11_09`

**ID:** `SYMBOL-5e7fde5cbab5ec1c` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_umask_prava_po_git_pull_2026_11_09.py:97–100`

```python
def test_deploy_dashboard_umask_022_pred_git_pull_2026_11_09():
```

**Účel:** Hlídá, že vzdálená šablona nasazení dohledu nastaví `umask 022` před `git pull`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Šablona `admin-dashboard/deploy-dashboard.ps1` má samostatný řádek `umask 022` před řádkem `git pull`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-eb5562a81d28856a"></a>
### `test_skripty_ps1_ciste_ascii_2026_11_09`

**ID:** `SYMBOL-eb5562a81d28856a` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_umask_prava_po_git_pull_2026_11_09.py:103–105`

```python
def test_skripty_ps1_ciste_ascii_2026_11_09():
```

**Účel:** Hlídá, že oba skripty nasazení jdou dekódovat jako ASCII.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Dekóduje `scripts/deploy-backend.ps1` a `admin-dashboard/deploy-dashboard.ps1` jako ASCII; ne-ASCII znak test shodí.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-0e4ba6870cb95469"></a>
### `test_redeploy_strazce_pred_buildem_2026_11_09`

**ID:** `SYMBOL-0e4ba6870cb95469` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_umask_prava_po_git_pull_2026_11_09.py:108–113`

```python
def test_redeploy_strazce_pred_buildem_2026_11_09():
```

**Účel:** Hlídá, že strážce čitelnosti v `redeploy.sh` leží před sestavením obrazu i kontrolou secretů a umí zastavit.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Konec bloku strážce leží před `docker build` obrazu dohledu i před krokem kontroly secretů. Blok obsahuje `STOP:`, `exit 1` a větu, že se nic nezměnilo.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-4437e811ea3de637"></a>
### `test_git_pull_pod_umask_077_zapise_644_a_tajemstvi_necha_2026_11_09`

**ID:** `SYMBOL-4437e811ea3de637` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_umask_prava_po_git_pull_2026_11_09.py:119–167`

```python
def test_git_pull_pod_umask_077_zapise_644_a_tajemstvi_necha_2026_11_09(tmp_path):
```

**Dekorátory:** `@skip_docker`

**Účel:** Ověřuje v kontejneru, že úsek šablony po `git pull` pod zděděným `umask 077` zapíše sledované soubory čitelné a tajemství nechá.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Uloží `_git_pull_usek` jako `usek.sh`. Scénář vytvoří holý repozitář, pracovní klon a klon „serveru“ s vymyšlenými nesledovanými tajemstvími (`.env`, `data/`) s právy 600, symbolickým odkazem na `.env` a sledovaným souborem, který už má 600; do původu pošle novou verzi. Úsek spustí pod `umask 077` a `set -e`. Běh skončí kódem 0, sledované soubory mají 644 (i ten dřívější díky `go+r`), spustitelný 755 a `.env` a soubor v `data/` zůstanou 600.

**Vedlejší účinky:** Spustí dočasný kontejner bez sítě; vše jen ve `/tmp` kontejneru.

**Chyby a meze:** Bez dockeru nebo bez staženého obrazu se test přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test. Značka `skip_docker`.

<a id="symbol-59c89b54db6bb5c4"></a>
### `test_redeploy_stop_kdyz_kod_necitelny_2026_11_09`

**ID:** `SYMBOL-59c89b54db6bb5c4` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_umask_prava_po_git_pull_2026_11_09.py:176–197`

```python
def test_redeploy_stop_kdyz_kod_necitelny_2026_11_09(tmp_path, pripad, ceka_stop):
```

**Dekorátory:** `@skip_docker` · `@pytest.mark.parametrize('pripad,ceka_stop', [3 případy])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Ověřuje v kontejneru, že strážce `redeploy.sh` zastaví, když kód dohledu není čitelný pro ostatní.

**Vstupy:** `tmp_path`; `pripad`, `ceka_stop`: tři případy (soubor s právy 600, složka šablon 700, nic).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Uloží `_blok_redeploy` jako `blok.sh`, založí vymyšlený strom `admin-dashboard/app`, provede příkaz případu a blok spustí s `set -euo pipefail`. Při nečitelném kódu skončí kódem 1, výstup má `STOP:` a cestu `admin-dashboard/app/` a další krok se nespustí; jinak skončí 0 a výstup hlásí, že kód dohledu je čitelný.

**Vedlejší účinky:** Spustí dočasný kontejner bez sítě.

**Chyby a meze:** Bez dockeru nebo bez staženého obrazu se test přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test. Značka `skip_docker`.

<a id="symbol-e672fb90aad912ec"></a>
### `test_docker_kontejnery_jmeno_izolovane_2026_11_09`

**ID:** `SYMBOL-e672fb90aad912ec` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_umask_prava_po_git_pull_2026_11_09.py:200–203`

```python
def test_docker_kontejnery_jmeno_izolovane_2026_11_09():
```

**Účel:** Pojistka pravidel: modul smí pouštět jen vlastní izolovaný kontejner.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Přečte vlastní zdroj; jediné jméno kontejneru ve formátovacích řetězcích je `glucobite-zkusebna-run9-d-umask` a zdroj obsahuje `"--network", "none"`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte vlastní zdroj jako text. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_dd2_dd3_otisk_evidence_2026_11_05.py`

Soubor má 99 řádků (SHA-256 obsahu v LF `5de17b567c7c4b81b9be2cc091471f358bde5db5a138296be082fd104a276e5e`). Přidal ho commit `dc1561752` (5. 11. 2026), později ho upravil commit `276410677` (5. 11. 2026). Hlídá otisk v evidenci nasazení (5. a 6. 11. 2026): `Otisk-Z-Radku` ve skriptech dohledu, backendu a APK bere poslední výskyt otisku na řádku, poznámka po nasazení se stejným číslem zapisuje starou hodnotu bez slova „otisk“ a dohled zapíše otisk jen tehdy, když server běží na commitu z PC. Funkce se vyříznou ze skriptů a zavolají v PowerShellu. Konstanty modulu: `_REPO`, `_DOHLED`, `_BACKEND`, `_APK` a dva vymyšlené řádky evidence (zde se neuvádějí). Definic: 7, z toho 5 testů; testy celkem: 12 případů.

**Platnost:** Testový kód repozitáře ve složce `scripts/tests/`; testy nejsou součástí žádného vydání. Hlídané skripty nasazení (`scripts/deploy-backend.ps1`, `admin-dashboard/deploy-dashboard.ps1`) jsou nástroje repozitáře spouštěné ručně z PC; na HEAD `60cfb7572` jsou shodné s revizemi nasazeného backendu 1.56.0 (`1dae80729`) a dohledu 1.18.0 (`d47ce4be4`), obojí nasazeno 18. 11. 2026. Testový soubor je s oběma revizemi shodný. Skript `mobile/build-apk.ps1` je shodný i s revizemi APK 1.46.2+62 (`7b0b6e029`) a 1.47.0+63 (`527494428`).

<a id="symbol-776b61b500ec627c"></a>
### `_funkce`

**ID:** `SYMBOL-776b61b500ec627c` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_dd2_dd3_otisk_evidence_2026_11_05.py:32–43`

```python
def _funkce(skript: Path, jmeno: str) -> str:
```

**Účel:** Vyřízne ze skriptu PowerShellu celou definici funkce podle párování složených závorek.

**Vstupy:** `skript`: cesta; `jmeno`: jméno funkce.

**Výstup:** Text definice.

**Postup:** Najde `function <jméno> {`, od první otevírací závorky počítá hloubku a vrátí text po závorku, kde hloubka klesne na nulu.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Závorky v řetězcích nerozlišuje; chybějící funkce vyvolá `ValueError`.

**Volající a návaznosti:** Testy funkcí `Otisk-Z-Radku` a `Poznamka-Otisk`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-7eb0abffa0e4015a"></a>
### `_ps`

**ID:** `SYMBOL-7eb0abffa0e4015a` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_dd2_dd3_otisk_evidence_2026_11_05.py:46–53`

```python
def _ps(kod: str) -> str:
```

**Účel:** Spustí příkaz PowerShellu a vrátí poslední řádek výstupu.

**Vstupy:** `kod`: příkaz.

**Výstup:** Poslední řádek, nebo prázdný text.

**Postup:** Bez PowerShellu test přeskočí. Spustí `-NoProfile -NonInteractive -Command` s limitem 120 s; kód musí být 0.

**Vedlejší účinky:** Spouští PowerShell.

**Chyby a meze:** Nenulový kód test shodí.

**Volající a návaznosti:** Testy chování funkcí.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-ee259407552042e4"></a>
### `test_otisk_z_radku_bere_posledni_vyskyt_2026_11_05`

**ID:** `SYMBOL-ee259407552042e4` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_dd2_dd3_otisk_evidence_2026_11_05.py:57–62`

```python
def test_otisk_z_radku_bere_posledni_vyskyt_2026_11_05(skript):
```

**Dekorátory:** `@pytest.mark.parametrize('skript', [3 případy], ids=['dohled', 'backend', 'apk'])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že `Otisk-Z-Radku` ve skriptech dohledu, backendu a APK vrátí poslední otisk na řádku evidence.

**Vstupy:** `skript`: tři případy (`deploy-dashboard.ps1`, `deploy-backend.ps1`, `build-apk.ps1`).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vyřízne funkci a v PowerShellu ji zavolá na vymyšlených řádcích evidence po nasazení se stejným číslem verze (starý i nový otisk na řádku): vrátí nový otisk. Otisk malými písmeny vrátí velkými a řádek bez otisku prázdný text. Docstring: dřív funkce četla první výskyt, takže opakované nasazení téhož dalo falešný STOP.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez PowerShellu (`powershell` ani `pwsh` v cestě) se test přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-ca0a55a93bb949cf"></a>
### `test_stara_hodnota_bez_slova_otisk_2026_11_05`

**ID:** `SYMBOL-ca0a55a93bb949cf` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_dd2_dd3_otisk_evidence_2026_11_05.py:66–71`

```python
def test_stara_hodnota_bez_slova_otisk_2026_11_05(skript):
```

**Dekorátory:** `@pytest.mark.parametrize('skript', [2 případy], ids=['dohled', 'backend'])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že poznámka po nasazení se stejným číslem zapisuje starou hodnotu bez slova „otisk“.

**Vstupy:** `skript`: dva případy (dohled a backend).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Najde řádky s `PresG4`, které přidávají do poznámky; aspoň jeden existuje a žádný nezapisuje starou hodnotu ve tvaru „otisk“ s minulým otiskem.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-94ebf2cb330bdb2a"></a>
### `test_dd2_a1_apk_g5b_stara_hodnota_bez_slova_otisk_2026_11_06`

**ID:** `SYMBOL-94ebf2cb330bdb2a` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_dd2_dd3_otisk_evidence_2026_11_05.py:74–79`

```python
def test_dd2_a1_apk_g5b_stara_hodnota_bez_slova_otisk_2026_11_06():
```

**Účel:** Hlídá totéž pro build APK: poznámka brány G5b zapisuje starou hodnotu bez slova „otisk“.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V `build-apk.ps1` najde řádky s `PresG5b`, které přidávají do poznámky; aspoň jeden existuje a žádný nezapisuje starou hodnotu ve tvaru „otisk“ s minulým otiskem.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-26ef28d23ce898ca"></a>
### `test_dohled_otisk_jen_kdyz_server_bezi_commit_pc_2026_11_05`

**ID:** `SYMBOL-26ef28d23ce898ca` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_dd2_dd3_otisk_evidence_2026_11_05.py:89–91`

```python
def test_dohled_otisk_jen_kdyz_server_bezi_commit_pc_2026_11_05(srv, local, otisk, cekam):
```

**Dekorátory:** `@pytest.mark.parametrize('srv,local,otisk,cekam', [5 případů])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že poznámka evidence dohledu zapíše otisk jen tehdy, když server běží na commitu z PC.

**Vstupy:** `srv`, `local`, `otisk`, `cekam`: pět případů (stejný commit, zkrácený stejný commit, jiný commit po `-Force`, neznámý commit serveru, prázdný otisk).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vyřízne `Poznamka-Otisk` z `deploy-dashboard.ps1` a zavolá ji s otiskem a commity serveru a PC (vymyšlené hodnoty). Při shodě commitů (i zkrácené) vrátí poznámku s otiskem, jinak a při prázdném otisku „otisk ?“.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez PowerShellu (`powershell` ani `pwsh` v cestě) se test přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-38cf09223a47b6e6"></a>
### `test_dohled_evidence_pouziva_poznamku_otisku_2026_11_05`

**ID:** `SYMBOL-38cf09223a47b6e6` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_dd2_dd3_otisk_evidence_2026_11_05.py:94–99`

```python
def test_dohled_evidence_pouziva_poznamku_otisku_2026_11_05():
```

**Účel:** Hlídá, že zápis evidence v `deploy-dashboard.ps1` používá `Poznamka-Otisk`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V části skriptu od nadpisu `EVIDENCE` je volání `Poznamka-Otisk -OtiskTed $otiskTed -SrvHead $SrvHead -LocalHead $LocalHead` a není tam dřívější přímé složení poznámky s otiskem.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.
