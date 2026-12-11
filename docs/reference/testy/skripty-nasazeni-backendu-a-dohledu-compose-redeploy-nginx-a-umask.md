# Testy skriptů: nasazení backendu a dohledu, compose, redeploy, nginx a umask

[Reference](../README.md) · [Nasazení backendu a společná SSH vrstva](../provoz/deploy-ssh.md) · [Nasazovací shell backendu](../provoz/nasazovaci-shell-backendu.md) · [Nasazovací obal dohledového centra](../provoz/nasazeni-dohledu.md) · [Pomocník vlastního serveru `deploy/glucobite.py`](../provoz/deploy-glucobite.md)

Dvanáct testových modulů ve složce `scripts/tests/` hlídá nasazení backendu a dohledového centra: návrat po neúspěšném nasazení (vrací jen kód, ne databázi), volbu `--env-file` u každého volání `docker compose`, doplnění a převod hodnot `dashboard.env` při nasazení dohledu, vzorovou složku `deploy/` bez údajů serveru majitele, jmenovité vyloučení známé hlášky v logu, bránu obsahu při nasazení stejného čísla verze dohledu, provoz mimo port 443, porovnání commitu podle plného hashe, log ověření e-mailu bez tokenu v nginx a práva souborů kolem `git pull`. Většina testů čte skripty a konfigurace jako text. Testy chování vyříznou blok bashe nebo funkci PowerShellu a pustí je nad vymyšlenými hodnotami v dočasné složce (bez bashe nebo PowerShellu se přeskočí); jeden test pustí úsek šablony v izolovaném kontejneru Dockeru bez sítě. Server, ssh ani skutečný `.env` testy nepoužívají.

**Platnost:** Testový kód repozitáře; testy nejsou součástí APK, serveru ani aplikací hodinek. Hlídané nasazovací skripty (`scripts/deploy.sh`, `scripts/deploy-backend.ps1`, `scripts/_ssh-common.ps1`, `scripts/health-check.ps1`, `scripts/backup.sh`, `admin-dashboard/deploy/redeploy.sh`, `admin-dashboard/deploy-dashboard.ps1`), konfigurace `nginx/nginx.conf` a `docker/docker-compose.yml`, vzor `deploy/` a `backend/config.py` jsou na HEAD `60cfb7572` shodné s revizí `1dae80729`, ze které byl 18. 11. 2026 nasazen backend 1.56.0, i s revizí `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026). Nasazovací skripty se ale spouštějí z repozitáře na počítači nebo z klonu na hostiteli, takže nasazení o jejich verzi na konkrétním serveru nic nedokládá.

Modul hlídání `--env-file` hlídá celé skupiny souborů podle vzorů cest a naposledy ho změnil commit `e629a258b` (18. 11. 2026). Dva testy brány obsahu dohledu čtou navíc evidenci nasazení dohledu a bránu `scripts/check-co-bezi.py`; obojí je jen v repozitáři.

Stránka popisuje 116 definic dvanácti modulů s 109 pevně danými případy testů a 3 testy, jejichž počet případů určí sběr testů podle souborů v pracovní kopii. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu a spuštění; hranice definic určil modul `ast` nad textem souboru, křížově ověřené odsazením. Jediná vnořená funkce má vlastní kartu se jménem ve tvaru `rodič.jméno`; anonymní funkce v parametrizaci (`ids=lambda …`) jsou součástí karty dekorovaného testu. Konstanty modulů samostatnou identitu nemají a popisuje je úvod oddílu souboru. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`). Obrázkové značky z názvů testů, komentářů a řetězců kódu jsou v citacích na této stránce vynechané.

## Soubor `scripts/tests/test_a34_deploy_navrat_bez_databaze_2026_11_05.py`

Soubor má 109 řádků (SHA-256 obsahu v LF `434500c2e678577c150851eefb1ef382f25253832caecc01ab25158588b6bb3f`). Přidal ho commit `b29bd3875` (5. 11. 2026) a od té doby se nezměnil. Modul hlídá návratovou větev `scripts/deploy.sh`: když po nasazení neodpoví kontrola živosti, skript vrátí předchozí kód, ale databáze zůstane na novém schématu, protože migrace pouští backend sám při startu. Skript má proto před vrácením kódu varovat a podle `git diff` rozlišit, zda nasazení neslo migrace, nenese je, nebo to nevíme. Testy chování větev vyříznou a pustí v bashi s podvrženými příkazy; nic se nenasazuje. Konstanty `_KOREN`, `_SH` a `_RUNBOOK` jsou cesty ke kořeni repozitáře, ke skriptu a k runbooku `docs/DEPLOY-SERVER-RUNBOOK.md`; `skip` je značka přeskočení bez bashe. Definic: 8; testů 5; pevně daných případů 5.

<a id="symbol-d5638db53da396b7"></a>
### `_bash`

**ID:** `SYMBOL-d5638db53da396b7` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_a34_deploy_navrat_bez_databaze_2026_11_05.py:30–34`

```python
def _bash() -> str | None:
```

**Účel:** Najde bash na stroji, kde test běží.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta k bashi, nebo `None`.

**Postup:** Zkusí pevnou cestu k `bash.exe` ve výchozí instalaci Gitu pro Windows a výsledek `shutil.which("bash")`; vrátí první cestu, která existuje a neobsahuje `System32`, jinak `None`.

**Vedlejší účinky:** Čtení metadat souborů.

**Chyby a meze:** Bash ze složky `System32` (WSL) se odmítne.

**Volající a návaznosti:** `_spust`, značka `skip` a `test_deploy_sh_syntaxe_2026_11_05`.

**Čas a životní cyklus:** Synchronní, bez stavu; volá se už při načtení modulu (značka `skip`).

<a id="symbol-24bb8cb9458c6d01"></a>
### `_vetev`

**ID:** `SYMBOL-24bb8cb9458c6d01` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_a34_deploy_navrat_bez_databaze_2026_11_05.py:37–41`

```python
def _vetev() -> str:
```

**Účel:** Vyřízne ze `scripts/deploy.sh` návratovou větev po neúspěšné kontrole živosti.

**Vstupy:** Bez parametrů.

**Výstup:** Text větve.

**Postup:** Regulárním výrazem (víceřádkový režim, tečka zahrnuje konec řádku) najde nejkratší úsek od řádku, který začíná čtyřmi mezerami a `log "❌ Liveness check SELHAL`, po řádek `    exit 1`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Bez nálezu selže assert „návratová větev v deploy.sh nenalezena“.

**Volající a návaznosti:** `_spust`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-59a3418ab61832b0"></a>
### `_spust`

**ID:** `SYMBOL-59a3418ab61832b0` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_a34_deploy_navrat_bez_databaze_2026_11_05.py:44–64`

```python
def _spust(git_diff: str) -> str:
```

**Účel:** Pustí návratovou větev v bashi s podvrženými příkazy a vrátí výstup.

**Vstupy:** `git_diff`: `"migrace"` (podvržený `git diff` vypíše dvě cesty ve složce `backend/migrations/versions/`), `"nic"` (nevypíše nic) nebo `"chyba"` (skončí kódem 128).

**Výstup:** Spojený standardní a chybový výstup.

**Postup:** Sestaví skript: `set -e`, funkce `log` (vypíše `LOG …`), `git` (u `diff` podvržená odpověď, jinak vypíše `VOLANO git …`), `gb_compose` (vypíše `VOLANO compose …`), `curl` (vrátí JSON se stavem ok) a `sleep` (nic), proměnné `PREV_COMMIT` a `NEW_COMMIT`, pak větev z `_vetev` v podshellu a nakonec řádek `KONEC=<kód>`. Pustí `bash -c` s časovým limitem 60 s a kódováním UTF-8.

**Vedlejší účinky:** Podproces bash; skutečný git, Docker ani síť se nepoužijí.

**Chyby a meze:** Neznámá hodnota `git_diff` vyhodí `KeyError`. Bez bashe by `_bash()` vrátil `None`; volající testy se ale bez bashe přeskočí.

**Volající a návaznosti:** `test_navrat_s_migracemi_varuje_pred_checkoutem_2026_11_05`, `test_navrat_bez_migraci_2026_11_05` a `test_navrat_git_diff_selhal_je_nevime_ne_nula_2026_11_05`.

**Čas a životní cyklus:** Synchronní, čeká na konec procesu.

<a id="symbol-3b2b667babd5d22c"></a>
### `test_navrat_s_migracemi_varuje_pred_checkoutem_2026_11_05`

**ID:** `SYMBOL-3b2b667babd5d22c` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_a34_deploy_navrat_bez_databaze_2026_11_05.py:71–80`

```python
def test_navrat_s_migracemi_varuje_pred_checkoutem_2026_11_05():
```

**Dekorátory:** `@skip`

**Účel:** Hlídá, že při návratu s novými migracemi skript varuje dřív, než vrátí kód.

**Vstupy:** Bez parametrů; `_spust("migrace")`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Výstup musí obsahovat „Databáze se NEVRACÍ“, „neslo 2 soubor“ a odkaz `scripts/restore.sh`; varování musí ležet před řádkem `VOLANO git checkout aaaaaaa` a návrat musí skončit `KONEC=1` (návratový kód větve se nemění).

**Vedlejší účinky:** Podproces bash (`_spust`).

**Chyby a meze:** Bez bashe se přeskočí (značka `skip`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-1c00749041c97111"></a>
### `test_navrat_bez_migraci_2026_11_05`

**ID:** `SYMBOL-1c00749041c97111` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_a34_deploy_navrat_bez_databaze_2026_11_05.py:84–88`

```python
def test_navrat_bez_migraci_2026_11_05():
```

**Dekorátory:** `@skip`

**Účel:** Hlídá hlášku návratu, když nové nasazení migrace nenese.

**Vstupy:** Bez parametrů; `_spust("nic")`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Výstup musí obsahovat „Databáze se NEVRACÍ“ a „migrace nenese“ a nesmí obsahovat „neslo“.

**Vedlejší účinky:** Podproces bash (`_spust`).

**Chyby a meze:** Bez bashe se přeskočí (značka `skip`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-4d8640070a257392"></a>
### `test_navrat_git_diff_selhal_je_nevime_ne_nula_2026_11_05`

**ID:** `SYMBOL-4d8640070a257392` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_a34_deploy_navrat_bez_databaze_2026_11_05.py:92–96`

```python
def test_navrat_git_diff_selhal_je_nevime_ne_nula_2026_11_05():
```

**Dekorátory:** `@skip`

**Účel:** Hlídá, že selhaný `git diff` skript nevydává za „bez migrací“.

**Vstupy:** Bez parametrů; `_spust("chyba")`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Výstup musí obsahovat „NEVÍME“, nesmí obsahovat „migrace nenese“ a musí skončit `KONEC=1`.

**Vedlejší účinky:** Podproces bash (`_spust`).

**Chyby a meze:** Bez bashe se přeskočí (značka `skip`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-181e2df8bcbaa4c9"></a>
### `test_hlavicka_a_runbook_2026_11_05`

**ID:** `SYMBOL-181e2df8bcbaa4c9` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_a34_deploy_navrat_bez_databaze_2026_11_05.py:99–103`

```python
def test_hlavicka_a_runbook_2026_11_05():
```

**Účel:** Hlídá, že hlavička skriptu i runbook říkají, že návrat vrací jen kód, ne databázi.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Druhý řádek `scripts/deploy.sh` musí obsahovat „jen KÓD, ne databázi“. Runbook `docs/DEPLOY-SERVER-RUNBOOK.md` musí obsahovat větu podle regulárního výrazu `návrat .*vrací jen \*\*kód\*\*.*databázi.*NEvrací`.

**Vedlejší účinky:** Čtení dvou souborů.

**Chyby a meze:** Věta runbooku se hledá jen na jednom řádku (tečka nezahrnuje konec řádku). Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-701fad8efcaa586e"></a>
### `test_deploy_sh_syntaxe_2026_11_05`

**ID:** `SYMBOL-701fad8efcaa586e` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_a34_deploy_navrat_bez_databaze_2026_11_05.py:107–109`

```python
def test_deploy_sh_syntaxe_2026_11_05():
```

**Dekorátory:** `@skip`

**Účel:** Hlídá, že skript je syntakticky platný bash.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pustí `bash -n` nad skriptem (jen kontrola syntaxe, skript se nevykoná) s časovým limitem 60 s; návratový kód musí být 0, jinak assert vypíše chybový výstup.

**Vedlejší účinky:** Podproces bash.

**Chyby a meze:** Bez bashe se přeskočí (značka `skip`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_b7_compose_vzdy_env_file_2026_11_05.py`

Soubor má 239 řádků (SHA-256 obsahu v LF `1514e8b992e06432b13d6a8d77a90af3212ad39acd1710f72902ffb81271026e`). Přidal ho commit `3d2b5401b` (5. 11. 2026), dál ho změnily `9d9037474` (5. 11. 2026), `30b13ba06` (9. 11. 2026) a `e629a258b` (18. 11. 2026). Modul hlídá, že každé volání `docker compose` ve skriptech pro server a v provozních návodech má volbu `--env-file`. Bez ní by compose dosadil proměnné v souboru compose (například heslo databáze) ze souboru `.env` ve složce `docker/`, ne z kořenového `.env`, který čte kontejner. Od 9. 11. 2026 hlídá i řetězce v kódu backendu. Konstanty: `_KOD_VZORY` (vzory cest ke skriptům ve `scripts/`, `admin-dashboard/`, `docker/` a `backend/scripts/`), `_DOCS` (příručka, runbooky, skilly a znalostní soubor), `_PODPRIKAZY` (podpříkazy compose), regulární výrazy `_VOLANI` (volání compose s volbami a podpříkazem) a `_SPATNY_ENV` (`--env-file` na `docker/.env` nebo `.env`) a `_BACKEND_VYJIMKY` (vynechané složky backendu). Uprostřed modulu je `import ast`. Tři parametrizace mají počet případů podle souborů v pracovní kopii. Definic: 17; testů 11; pevně daných případů 8 a 3 testy s počtem případů podle souborů v pracovní kopii.

<a id="symbol-5a75762124ce462a"></a>
### `_soubory`

**ID:** `SYMBOL-5a75762124ce462a` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_b7_compose_vzdy_env_file_2026_11_05.py:60–64`

```python
def _soubory(vzory) -> list[Path]:
```

**Účel:** Vrátí soubory, které odpovídají vzorům cest.

**Vstupy:** `vzory`: řada vzorů pro `Path.glob` relativně ke kořeni repozitáře.

**Výstup:** Seznam cest k souborům (výsledky každého vzoru seřazené).

**Postup:** Pro každý vzor přidá seřazené výsledky `_KOREN.glob(v)`, které jsou soubory.

**Vedlejší účinky:** Čtení metadat souborů pracovní kopie.

**Chyby a meze:** Duplicitu mezi vzory nehledá; vzor bez shody nic nepřidá.

**Volající a návaznosti:** Parametrizace `test_kod_compose_vzdy_s_env_file_2026_11_05` a `test_docs_compose_vzdy_s_env_file_2026_11_05`, test `test_vsechny_soubory_existuji_2026_11_05`.

**Čas a životní cyklus:** Synchronní, bez stavu; volá se už při sběru testů (parametrizace).

<a id="symbol-feb4c4328c88b80b"></a>
### `_nalezy_radku`

**ID:** `SYMBOL-feb4c4328c88b80b` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_b7_compose_vzdy_env_file_2026_11_05.py:67–75`

```python
def _nalezy_radku(radek: str) -> list[str]:
```

**Účel:** Najde v jednom řádku volání compose bez správného `--env-file`.

**Vstupy:** `radek`: text řádku.

**Výstup:** Seznam popisů chyb; prázdný seznam znamená v pořádku.

**Postup:** Pro každý výskyt vzoru `_VOLANI` (`docker compose` nebo `docker-compose`, volby a podpříkaz ze seznamu `_PODPRIKAZY`) vezme skupinu voleb. Bez `--env-file` přidá „bez --env-file: …“; když `--env-file` míří podle `_SPATNY_ENV` na `docker/.env` nebo `.env`, přidá „--env-file na docker/.env: …“. Ukázka volání je zkrácená na 90 znaků.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Volby se hledají jen před podpříkazem; `--env-file` až za podpříkazem se nepočítá. Volání bez známého podpříkazu (např. `docker compose version`) se nehledá.

**Volající a návaznosti:** `_nalezy_docs`, `_nalezy_python`, `test_vzor_regexu_2026_11_05` a `test_kod_compose_vzdy_s_env_file_2026_11_05`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-a66d003a937836bb"></a>
### `_nalezy_docs`

**ID:** `SYMBOL-a66d003a937836bb` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_b7_compose_vzdy_env_file_2026_11_05.py:78–95`

```python
def _nalezy_docs(text: str) -> list[tuple[int, str]]:
```

**Účel:** Najde v dokumentu Markdown příkazy compose k opsání bez správného `--env-file`.

**Vstupy:** `text`: obsah dokumentu.

**Výstup:** Seznam dvojic (číslo řádku, popis chyby).

**Postup:** Prochází řádky. Řádek, který po odsazení začíná třemi zpětnými apostrofy, přepne stav bloku kódu. V bloku kódu kontroluje celý řádek přes `_nalezy_radku`. Mimo blok kontroluje jen úseky v jednoduchých zpětných apostrofech; úsek, ve kterém za podpříkazem nic nenásleduje a chybí `--env-file` (obecná zmínka typu `docker compose exec`), přeskočí.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Odsazený blok kódu bez plotu se za kód nepovažuje a kontrolují se v něm jen úseky v apostrofech.

**Volající a návaznosti:** `test_vzor_regexu_2026_11_05` a `test_docs_compose_vzdy_s_env_file_2026_11_05`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-8dae6031f2f12df6"></a>
### `test_vzor_regexu_2026_11_05`

**ID:** `SYMBOL-8dae6031f2f12df6` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_b7_compose_vzdy_env_file_2026_11_05.py:98–109`

```python
def test_vzor_regexu_2026_11_05():
```

**Účel:** Hlídá chování vzorů na ukázkových řádcích.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Jako chybu musí `_nalezy_radku` označit volání `logs` po `cd docker`, volání s `-f` bez `--env-file`, `docker-compose exec`, volání s `--env-file .env` a s `--env-file docker/.env`; jako v pořádku volání s `--env-file ../.env`, s `--env-file "$GB_ENV_FILE"`, s absolutní cestou ke kořenovému `.env` a zmínku `docker compose version`. `_nalezy_docs` nesmí hlásit obecnou zmínku `docker compose exec` a musí hlásit `docker compose up -d glucobite` v apostrofech.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-4e7661a34f513241"></a>
### `test_kod_compose_vzdy_s_env_file_2026_11_05`

**ID:** `SYMBOL-4e7661a34f513241` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_b7_compose_vzdy_env_file_2026_11_05.py:113–117`

```python
def test_kod_compose_vzdy_s_env_file_2026_11_05(cesta: Path):
```

**Dekorátory:** `@pytest.mark.parametrize("cesta", _soubory(_KOD_VZORY), ids=lambda p: p.relative_to(_KOREN).as_posix())`

**Účel:** Hlídá, že každé volání compose ve skriptech pro server má správný `--env-file`.

**Vstupy:** `cesta`: jeden soubor ze `_soubory(_KOD_VZORY)`, případ na soubor. Jména případů jsou cesty relativně ke kořeni repozitáře (anonymní funkce `ids=lambda p: …` je součástí této karty).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Přečte soubor v UTF-8 (chybné bajty nahradí) a projde jeho řádky přes `_nalezy_radku`; chybová zpráva uvádí soubor, řádek a nález.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Počet případů určí až sběr testů podle souborů v pracovní kopii; na stránce se nečísluje. Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, případ na soubor.

<a id="symbol-c7390d34ad2d8f79"></a>
### `test_docs_compose_vzdy_s_env_file_2026_11_05`

**ID:** `SYMBOL-c7390d34ad2d8f79` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_b7_compose_vzdy_env_file_2026_11_05.py:121–124`

```python
def test_docs_compose_vzdy_s_env_file_2026_11_05(cesta: Path):
```

**Dekorátory:** `@pytest.mark.parametrize("cesta", _soubory(_DOCS), ids=lambda p: p.relative_to(_KOREN).as_posix())`

**Účel:** Hlídá, že provozní návody, příručka a skilly nedávají k opsání příkaz compose bez správného `--env-file`.

**Vstupy:** `cesta`: jeden soubor ze `_soubory(_DOCS)`, případ na soubor. Jména případů jsou cesty relativně ke kořeni repozitáře (anonymní funkce `ids=lambda p: …` je součástí této karty).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Přečte dokument v UTF-8 (chybné bajty nahradí) a projde ho `_nalezy_docs`; chybová zpráva uvádí soubor, řádek a nález.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Počet případů určí až sběr testů podle souborů v pracovní kopii; na stránce se nečísluje. Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, případ na soubor.

<a id="symbol-2cd6f204bcc7ec7c"></a>
### `test_vsechny_soubory_existuji_2026_11_05`

**ID:** `SYMBOL-2cd6f204bcc7ec7c` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_b7_compose_vzdy_env_file_2026_11_05.py:127–132`

```python
def test_vsechny_soubory_existuji_2026_11_05():
```

**Účel:** Hlídá, že strážce nehlídá potichu prázdnou množinu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `_soubory(_KOD_VZORY)` musí najít víc než 20 souborů a každá položka `_DOCS` bez hvězdičky musí existovat jako soubor.

**Vedlejší účinky:** Čtení metadat souborů.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-37bee9aa41fff726"></a>
### `test_proc_je_env_file_nutny_compose_soubor_2026_11_05`

**ID:** `SYMBOL-37bee9aa41fff726` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_b7_compose_vzdy_env_file_2026_11_05.py:135–139`

```python
def test_proc_je_env_file_nutny_compose_soubor_2026_11_05():
```

**Účel:** Doloží, proč je `--env-file` nutný: kontejner čte kořenový `.env`, ale interpolaci v souboru compose dělá compose z `.env` projektu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `docker/docker-compose.yml` musí obsahovat `env_file: ../.env` (proměnné do kontejneru) a `${DB_PASSWORD}` (interpolace přímo v souboru compose).

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-f0191c5d0a347d43"></a>
### `test_deploy_sh_pojistka_env_souboru_2026_11_05`

**ID:** `SYMBOL-f0191c5d0a347d43` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_b7_compose_vzdy_env_file_2026_11_05.py:142–149`

```python
def test_deploy_sh_pojistka_env_souboru_2026_11_05():
```

**Účel:** Hlídá jediné místo s cestou k `.env` v `scripts/deploy.sh` a jeho kontrolu před zálohou.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Skript musí mít řádek `GB_ENV_FILE="$DEPLOY_DIR/.env"` a řádek začínající `gb_compose() { docker compose --env-file "$GB_ENV_FILE" `. Kontrola `if [ ! -f "$GB_ENV_FILE" ]` musí ležet před voláním `"$DEPLOY_DIR/scripts/backup.sh"` a text `docker compose -f` se ve skriptu nesmí vyskytovat.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Pořadí kontroluje podle prvního výskytu obou textů. Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-1fd2c6d601f5b521"></a>
### `test_health_check_meri_env_soubory_2026_11_05`

**ID:** `SYMBOL-1fd2c6d601f5b521` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_b7_compose_vzdy_env_file_2026_11_05.py:152–159`

```python
def test_health_check_meri_env_soubory_2026_11_05():
```

**Účel:** Hlídá oddíl kontroly zdraví, který měří soubory `.env`, a že nevypisuje jejich obsah.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `scripts/health-check.ps1` musí obsahovat `echo "@@ENVSOUBORY@@"` a `config --quiet`. Úsek od této značky po další `echo "@@` (hledaný od desátého znaku úseku) nesmí obsahovat `cat ` ani `grep`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-b78c1c040a33686e"></a>
### `_backend_py`

**ID:** `SYMBOL-b78c1c040a33686e` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_b7_compose_vzdy_env_file_2026_11_05.py:174–181`

```python
def _backend_py() -> list[Path]:
```

**Účel:** Vrátí soubory Pythonu backendu mimo testy a prostředí.

**Vstupy:** Bez parametrů.

**Výstup:** Seřazený seznam cest.

**Postup:** Projde `backend/**/*.py` (`rglob`) a vynechá soubory, které mají v cestě relativně k `backend/` složku ze `_BACKEND_VYJIMKY` (`tests`, `.venv`, `venv`, `__pycache__`, `node_modules`).

**Vedlejší účinky:** Čtení metadat souborů pracovní kopie.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Parametrizace `test_vr3_backend_retezce_compose_s_env_file_2026_11_09` a test `test_vr3_backend_hlida_neprazdnou_mnozinu_2026_11_09`.

**Čas a životní cyklus:** Synchronní, bez stavu; volá se už při sběru testů.

<a id="symbol-76adc43266c65181"></a>
### `_retezce_bez_docstringu`

**ID:** `SYMBOL-76adc43266c65181` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_b7_compose_vzdy_env_file_2026_11_05.py:184–194`

```python
def _retezce_bez_docstringu(text: str) -> list[tuple[int, str]]:
```

**Účel:** Vrátí řetězcové literály zdroje Pythonu bez docstringů.

**Vstupy:** `text`: zdroj Pythonu.

**Výstup:** Seznam dvojic (řádek, text řetězce).

**Postup:** Rozparsuje text modulem `ast`. Za docstring považuje první výraz těla modulu, třídy nebo funkce, pokud je to řetězcová konstanta, a zapamatuje si jeho uzel. Vrátí všechny ostatní řetězcové konstanty s číslem řádku.

**Vedlejší účinky:** Žádné (jen parsování textu, kód se nespouští).

**Chyby a meze:** Syntaktická chyba ve zdroji vyhodí `SyntaxError`. Části f-řetězců se vracejí jako samostatné konstanty.

**Volající a návaznosti:** `_nalezy_python`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-51ccc22302d45b7f"></a>
### `_nalezy_python`

**ID:** `SYMBOL-51ccc22302d45b7f` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_b7_compose_vzdy_env_file_2026_11_05.py:197–204`

```python
def _nalezy_python(text: str) -> list[tuple[int, str]]:
```

**Účel:** Najde v řetězcích Pythonu volání compose bez správného `--env-file` a rady k `docker/.env`.

**Vstupy:** `text`: zdroj Pythonu.

**Výstup:** Seznam dvojic (řádek, popis chyby).

**Postup:** Každý řetězec z `_retezce_bez_docstringu` rozdělí na řádky a každý zkontroluje `_nalezy_radku`. Navíc přidá nález „rada na docker/.env“, když řetězec obsahuje `docker/.env`, před kterým není písmeno, číslice, podtržítko, tečka ani pomlčka.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Číslo řádku je řádek začátku řetězce.

**Volající a návaznosti:** `test_vr3_vzor_python_2026_11_09` a `test_vr3_backend_retezce_compose_s_env_file_2026_11_09`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-32cbcc23f1f7a1b5"></a>
### `test_vr3_vzor_python_2026_11_09`

**ID:** `SYMBOL-32cbcc23f1f7a1b5` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_b7_compose_vzdy_env_file_2026_11_05.py:207–212`

```python
def test_vr3_vzor_python_2026_11_09():
```

**Účel:** Hlídá chování kontroly řetězců Pythonu na ukázkách.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nález musí dát řetězec s radou přepsat `.env` i `docker/.env` a spustit `docker compose up -d --build` a text výjimky s `docker compose up -d`. Nález nesmí dát řetězec s `--env-file ../.env` ani docstring funkce se zmínkou `docker compose up -d`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-ca7d8eb21fb533fd"></a>
### `test_vr3_backend_retezce_compose_s_env_file_2026_11_09`

**ID:** `SYMBOL-ca7d8eb21fb533fd` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_b7_compose_vzdy_env_file_2026_11_05.py:216–219`

```python
def test_vr3_backend_retezce_compose_s_env_file_2026_11_09(cesta: Path):
```

**Dekorátory:** `@pytest.mark.parametrize("cesta", _backend_py(), ids=lambda p: p.relative_to(_KOREN).as_posix())`

**Účel:** Hlídá řetězce v souborech backendu: volání compose jen s `--env-file` a žádná rada upravovat `docker/.env`.

**Vstupy:** `cesta`: jeden soubor z `_backend_py()`, případ na soubor. Jména případů jsou cesty relativně ke kořeni repozitáře (anonymní funkce `ids=lambda p: …` je součástí této karty).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Přečte soubor v kódování `utf-8-sig` (chybné bajty nahradí) a projde ho `_nalezy_python`; chybová zpráva uvádí soubor, řádek a nález.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Počet případů určí až sběr testů podle souborů v pracovní kopii; na stránce se nečísluje. Soubor se syntaktickou chybou test shodí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, případ na soubor.

<a id="symbol-27329bd38356e38d"></a>
### `test_vr3_backend_hlida_neprazdnou_mnozinu_2026_11_09`

**ID:** `SYMBOL-27329bd38356e38d` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_b7_compose_vzdy_env_file_2026_11_05.py:222–225`

```python
def test_vr3_backend_hlida_neprazdnou_mnozinu_2026_11_09():
```

**Účel:** Hlídá, že kontrola backendu má co hlídat.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Množina cest z `_backend_py()` musí obsahovat `backend/config.py`, mít víc než 50 položek a žádná cesta nesmí obsahovat `/tests/`.

**Vedlejší účinky:** Čtení metadat souborů.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-9f485a282d5c873d"></a>
### `test_vr3_hlaska_strazce_klicu_jen_korenovy_env_2026_11_09`

**ID:** `SYMBOL-9f485a282d5c873d` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_b7_compose_vzdy_env_file_2026_11_05.py:228–239`

```python
def test_vr3_hlaska_strazce_klicu_jen_korenovy_env_2026_11_09():
```

**Účel:** Hlídá hlášku strážce slabých klíčů v `backend/config.py`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vezme text od „Slabe/testovaci sekrety v production“ po první další `logger.warning(`. Hláška musí odkazovat na `docs/self-host/NAVOD-SPRAVCE-NASTAVENI-SERVERU.md` a obsahovat „cast 4“; pokud obsahuje `docker compose`, musí to být `docker compose --env-file ../.env up -d --build`; `docker/.env` obsahovat nesmí.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test. Podle komentáře z 18. 11. 2026 hláška od 13. a 17. 11. 2026 neuvádí příkaz, ale odkazuje na veřejný návod správce.

## Soubor `scripts/tests/test_dd17_redeploy_doplni_server_2026_11_06.py`

Soubor má 75 řádků (SHA-256 obsahu v LF `55120fcf3efc693b4135a7e9a9784982f3f571e8af173b5eb28c6434179400cf`). Přidal ho commit `1d5a6889a` (5. 11. 2026) a od té doby se nezměnil. Modul hlídá blok `# >>> DD-17` až `# <<< DD-17` v `admin-dashboard/deploy/redeploy.sh`: chybějící `DASHBOARD_SERVER_PROJECT_DIR` a `DASHBOARD_SERVER_OPS_USER` skript doplní sám z kořene repozitáře na serveru a z uživatele, který nasazuje (`SUDO_USER`, jinak `id -un`). Hodnota z `dashboard.env` nebo prostředí má přednost a vypisuje se jen název klíče. Testy blok vyříznou a pustí v bashi s vymyšlenou cestou repozitáře. Konstanty: `_REDEPLOY` (cesta ke skriptu) a `_KLICE` (proměnné, které testy odeberou z prostředí). Definic: 7; testů 4; pevně daných případů 4.

<a id="symbol-03e9ec7961fbc5fe"></a>
### `_bash`

**ID:** `SYMBOL-03e9ec7961fbc5fe` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_dd17_redeploy_doplni_server_2026_11_06.py:21–30`

```python
def _bash() -> str:
```

**Účel:** Najde bash pro spuštění bloku z `redeploy.sh`; bez něj test přeskočí.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta k bashi.

**Postup:** Hledá bash z instalace Gitu: od cesty `git` z `shutil.which` jde o dvě složky výš a zkusí `bin/bash.exe` a `usr/bin/bash.exe`. Jinak vezme `shutil.which("bash")`, pokud cesta (malými písmeny) neobsahuje `system32`. Když nenajde nic, zavolá `pytest.skip("bash na stroji není")`.

**Vedlejší účinky:** Čtení metadat souborů.

**Chyby a meze:** Přeskočení vyvolá výjimkou `pytest.skip` přímo z pomocné funkce.

**Volající a návaznosti:** `_spust`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-98b6858f29da1f0c"></a>
### `_blok`

**ID:** `SYMBOL-98b6858f29da1f0c` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_dd17_redeploy_doplni_server_2026_11_06.py:33–37`

```python
def _blok() -> str:
```

**Účel:** Vyřízne z `admin-dashboard/deploy/redeploy.sh` blok, který doplní chybějící údaje serveru.

**Vstupy:** Bez parametrů.

**Výstup:** Text bloku od začáteční značky po začátek koncové (koncová značka v textu není).

**Postup:** Text skriptu musí obsahovat `# >>> DD-17` i `# <<< DD-17`; vrátí úsek od začáteční značky po první koncovou značku za ní.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Bez značek selže assert „blok DD-17 v redeploy.sh chybí“.

**Volající a návaznosti:** `_spust`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-b3f41c75dfba90bd"></a>
### `_spust`

**ID:** `SYMBOL-b3f41c75dfba90bd` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_dd17_redeploy_doplni_server_2026_11_06.py:40–48`

```python
def _spust(predem: str, **env_navic: str) -> tuple[list[str], str]:
```

**Účel:** Pustí blok v bashi a vrátí doplněné hodnoty.

**Vstupy:** `predem`: řádky bashe před blokem (např. hodnoty jako z `dashboard.env`); `env_navic`: proměnné prostředí navíc.

**Výstup:** Dvojice: seznam tří hodnot (adresář projektu, uživatel, výsledek `id -un`) a celý standardní výstup.

**Postup:** Sestaví skript: `REPO_ROOT="/srv/smyslene-repo"`, `predem`, blok z `_blok` a řádek `@@<adresář>|<uživatel>|<id -un>`. Prostředí převezme bez proměnných `_KLICE` a doplní `env_navic`. Pustí `bash -c`; návratový kód musí být 0. Z posledního řádku začínajícího `@@` vezme tři hodnoty oddělené `|`.

**Vedlejší účinky:** Podproces bash.

**Chyby a meze:** Nenulový kód bashe selže assert s chybovým výstupem; bez řádku `@@` vyhodí `IndexError`. Časový limit nemá.

**Volající a návaznosti:** Tři testy chování modulu.

**Čas a životní cyklus:** Synchronní, čeká na konec procesu.

<a id="symbol-05fd4fa5d738adbc"></a>
### `test_dd17_chybejici_klice_doplni_z_tohoto_serveru_2026_11_06`

**ID:** `SYMBOL-05fd4fa5d738adbc` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_dd17_redeploy_doplni_server_2026_11_06.py:51–58`

```python
def test_dd17_chybejici_klice_doplni_z_tohoto_serveru_2026_11_06():
```

**Účel:** Hlídá, že chybějící klíče doplní blok z toho serveru, na kterém běží, a do výpisu dá jen název klíče.

**Vstupy:** Bez parametrů; `_spust("")`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Adresář musí být vymyšlená cesta `REPO_ROOT`, uživatel neprázdný a rovný `id -un`. Výstup bez řádku `@@` musí obsahovat „DASHBOARD_SERVER_PROJECT_DIR doplneno“ a nesmí obsahovat cestu repozitáře.

**Vedlejší účinky:** Podproces bash (`_spust`).

**Chyby a meze:** Bez bashe se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-c7612c1b0a699dac"></a>
### `test_dd17_pri_sudo_bere_puvodniho_uzivatele_2026_11_06`

**ID:** `SYMBOL-c7612c1b0a699dac` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_dd17_redeploy_doplni_server_2026_11_06.py:61–63`

```python
def test_dd17_pri_sudo_bere_puvodniho_uzivatele_2026_11_06():
```

**Účel:** Hlídá, že při nasazení přes sudo se jako uživatel provozu vezme původní uživatel.

**Vstupy:** Bez parametrů; `SUDO_USER=provoz` v prostředí.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Doplněný uživatel musí být `provoz`.

**Vedlejší účinky:** Podproces bash (`_spust`).

**Chyby a meze:** Bez bashe se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-f39845938fd7feaa"></a>
### `test_dd17_hodnota_z_dashboard_env_ma_prednost_2026_11_06`

**ID:** `SYMBOL-f39845938fd7feaa` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_dd17_redeploy_doplni_server_2026_11_06.py:66–70`

```python
def test_dd17_hodnota_z_dashboard_env_ma_prednost_2026_11_06():
```

**Účel:** Hlídá, že hodnoty zadané předem mají přednost před doplněním.

**Vstupy:** Bez parametrů; hodnoty `/opt/jinde` a `spravce` nastavené před blokem.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Adresář a uživatel musí zůstat zadané hodnoty a výstup nesmí obsahovat „doplneno“.

**Vedlejší účinky:** Podproces bash (`_spust`).

**Chyby a meze:** Bez bashe se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-accc74c9137a47fa"></a>
### `test_dd17_blok_pred_predanim_do_kontejneru_2026_11_06`

**ID:** `SYMBOL-accc74c9137a47fa` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_dd17_redeploy_doplni_server_2026_11_06.py:73–75`

```python
def test_dd17_blok_pred_predanim_do_kontejneru_2026_11_06():
```

**Účel:** Hlídá, že blok běží dřív, než skript sestaví proměnné pro kontejner dohledu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Koncová značka `# <<< DD-17` musí v `redeploy.sh` ležet před `DASH_ENV_ARGS=()`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_deploy_sablona_2026_10_29.py`

Soubor má 84 řádků (SHA-256 obsahu v LF `034eafbc7e02429cb642d80a7ff1461b7914d360044b6b95002708fbb3d4e41e`). Přidal ho commit `df16a12e5` (29. 10. 2026) a od té doby se nezměnil. Modul hlídá vzorovou složku `deploy/` pro vlastní server: vzor nesmí obsahovat údaje serveru majitele a má zástupnou doménu. Konstanty: `_REPO` a `_DEPLOY` (cesty), `_SOUBORY` (tři kontrolované soubory) a `_ZAKAZANE` (dvanáct zakázaných útržků údajů serveru majitele složených z kousků; hodnoty se zde neuvádějí). Definic: 7; testů 6; pevně daných případů 12.

<a id="symbol-463f6389e7c46d98"></a>
### `_text`

**ID:** `SYMBOL-463f6389e7c46d98` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_deploy_sablona_2026_10_29.py:39–40`

```python
def _text(jmeno: str) -> str:
```

**Účel:** Přečte soubor vzoru ze složky `deploy/`.

**Vstupy:** `jmeno`: jméno souboru.

**Výstup:** Text souboru.

**Postup:** Vrátí `(_DEPLOY / jmeno).read_text(encoding="utf-8")`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící soubor vyhodí `FileNotFoundError`.

**Volající a návaznosti:** Testy modulu kromě `test_deploy_soubor_existuje_2026_10_29` a `test_ps_soubory_v_deploy_nejsou_2026_10_29`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-089fe213899f275a"></a>
### `test_deploy_soubor_existuje_2026_10_29`

**ID:** `SYMBOL-089fe213899f275a` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_deploy_sablona_2026_10_29.py:44–45`

```python
def test_deploy_soubor_existuje_2026_10_29(jmeno):
```

**Dekorátory:** `@pytest.mark.parametrize("jmeno", _SOUBORY)`

**Účel:** Hlídá, že tři soubory vzoru existují.

**Vstupy:** `jmeno`: jeden ze `_SOUBORY` (`README.md`, `docker-compose.example.yml`, `nginx.example.conf`); 3 případy.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Soubor `deploy/<jméno>` musí existovat.

**Vedlejší účinky:** Čtení metadat souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, 3 případy.

<a id="symbol-be98f678e0a58339"></a>
### `test_deploy_bez_udaju_majitele_2026_10_29`

**ID:** `SYMBOL-be98f678e0a58339` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_deploy_sablona_2026_10_29.py:49–52`

```python
def test_deploy_bez_udaju_majitele_2026_10_29(jmeno):
```

**Dekorátory:** `@pytest.mark.parametrize("jmeno", _SOUBORY)`

**Účel:** Hlídá, že vzor neobsahuje údaje serveru majitele.

**Vstupy:** `jmeno`: jeden ze `_SOUBORY`; 3 případy.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Text souboru malými písmeny nesmí obsahovat žádný z dvanácti útržků `_ZAKAZANE` (také malými písmeny); chybová zpráva vypíše nalezené útržky. Útržky jsou ve zdroji složené z kousků, aby hledaný řetězec v repozitáři nebyl doslova.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Kontroluje jen tři soubory `_SOUBORY`; další soubory složky `deploy/` (např. `glucobite.py`) se nekontrolují. Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, 3 případy.

<a id="symbol-9024e1f1c8e3d62b"></a>
### `test_deploy_ip_jen_dokumentacni_rozsah_2026_10_29`

**ID:** `SYMBOL-9024e1f1c8e3d62b` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_deploy_sablona_2026_10_29.py:56–59`

```python
def test_deploy_ip_jen_dokumentacni_rozsah_2026_10_29(jmeno):
```

**Dekorátory:** `@pytest.mark.parametrize("jmeno", _SOUBORY)`

**Účel:** Hlídá, že vzor uvádí jen bezpečné adresy IPv4.

**Vstupy:** `jmeno`: jeden ze `_SOUBORY`; 3 případy.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Každý řetězec ve tvaru čtyř čísel oddělených tečkami musí být adresa zpětné smyčky, adresa všech rozhraní, nebo začínat dokumentačním rozsahem `192.0.2.` (RFC 5737).

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, 3 případy.

<a id="symbol-b5544384eeb80f0b"></a>
### `test_nginx_vzor_ma_zastupnou_domenu_2026_10_29`

**ID:** `SYMBOL-b5544384eeb80f0b` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_deploy_sablona_2026_10_29.py:62–69`

```python
def test_nginx_vzor_ma_zastupnou_domenu_2026_10_29():
```

**Účel:** Hlídá zástupnou doménu a převzatá bezpečnostní pravidla ve vzoru nginx.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `deploy/nginx.example.conf` musí obsahovat řádek `server_name` se zástupnou doménou a cestu k certifikátu Let's Encrypt téže domény, formát logu `glucobite_report_redacted`, proměnnou `$gb_api_form_blocked`, `max_ranges 0;`, `proxy_set_header X-Forwarded-For $remote_addr;` a `server_tokens off;` (pravidla převzatá z `nginx/nginx.conf`).

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-ee1a4147e8b74ed9"></a>
### `test_compose_vzor_bez_tajemstvi_a_pevnych_cest_2026_10_29`

**ID:** `SYMBOL-ee1a4147e8b74ed9` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_deploy_sablona_2026_10_29.py:72–80`

```python
def test_compose_vzor_bez_tajemstvi_a_pevnych_cest_2026_10_29():
```

**Účel:** Hlídá, že vzor compose nemá tajemství ani pevná jména kontejnerů produkce.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `deploy/docker-compose.example.yml` musí obsahovat `env_file: ../.env`, povinnou proměnnou `${DB_PASSWORD:?` a port `"127.0.0.1:8765:8765"`. Nesmí obsahovat `container_name` ani řádek s klíčem, jehož jméno obsahuje `password`, a za dvojtečkou hodnotu, která nezačíná `$`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-548cb6693cd5bfcc"></a>
### `test_ps_soubory_v_deploy_nejsou_2026_10_29`

**ID:** `SYMBOL-548cb6693cd5bfcc` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_deploy_sablona_2026_10_29.py:83–84`

```python
def test_ps_soubory_v_deploy_nejsou_2026_10_29():
```

**Účel:** Hlídá, že ve složce `deploy/` nejsou skripty PowerShellu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `deploy/*.ps1` nesmí nic najít (jen horní úroveň složky).

**Vedlejší účinky:** Čtení metadat složky.

**Chyby a meze:** Podsložky se nekontrolují. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_deploy_traceback_jmenovite_2026_11_04.py`

Soubor má 221 řádků (SHA-256 obsahu v LF `e9cf73b7c3f50f1aef4c7bfd5d0c4aae21e47d5fef7325e770d47a76b5c9a922`). Přidal ho commit `fce226d2f` (4. 11. 2026) a od té doby se nezměnil. Modul hlídá, že nasazení backendu (`scripts/deploy-backend.ps1`) nezastaví na známé neškodné hlášce knihovny passlib o verzi bcrypt, kterou backend i kontrola zdraví vylučují jmenovitě podle `backend/utils/log_noise_rules.json`, a přitom zastaví na každém jiném tracebacku. Vyloučení se vždy spočítá a vypíše. Testy chování pustí skutečné funkce `Over-TracebackVLogu` z nasazovacího skriptu a `Get-JmenoviteVyjimky` ze `scripts/_ssh-common.ps1` v PowerShellu nad ukázkovým logem v dočasné složce; bez PowerShellu se přeskočí. Konstanty: cesty `_KOREN`, `_DEPLOY`, `_COMMON`, `_HEALTH` a `_JSON`; ukázkové řádky logu `_BCRYPT` (hláška bcrypt s tracebackem), `_START` (start aplikace), `_SKUTECNY` (skutečný traceback jiného loggeru), `_JINY_PREFIX` (týž logger, jiná zpráva), `_JINY_LOGGER` a `_PODLOGGER` (táž zpráva, jiný nebo podřízený logger); `_BEZ_PS` je značka přeskočení. Definic: 16; testů 11; pevně daných případů 12.

<a id="symbol-ed9535e7309f72bc"></a>
### `_kod`

**ID:** `SYMBOL-ed9535e7309f72bc` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_deploy_traceback_jmenovite_2026_11_04.py:64–65`

```python
def _kod(p: Path) -> str:
```

**Účel:** Přečte skript jako ASCII.

**Vstupy:** `p`: cesta ke skriptu.

**Výstup:** Text skriptu.

**Postup:** Vrátí `p.read_bytes().decode("ascii")`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Ne-ASCII bajt vyhodí `UnicodeDecodeError`.

**Volající a návaznosti:** `_pust` a statické testy modulu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-cd2f4eebd1e80691"></a>
### `_powershell`

**ID:** `SYMBOL-cd2f4eebd1e80691` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_deploy_traceback_jmenovite_2026_11_04.py:68–69`

```python
def _powershell() -> str | None:
```

**Účel:** Najde PowerShell na stroji, kde test běží.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta k `powershell`, jinak k `pwsh`, jinak `None`.

**Postup:** Dvakrát `shutil.which`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Značka `_BEZ_PS`, `_pust` a `test_7c_loader_vraci_logger_a_vadny_logger_vypne_seznam_2026_11_04`.

**Čas a životní cyklus:** Vyhodnocuje se i při načtení modulu (značka `_BEZ_PS`).

<a id="symbol-b6be19dc30460161"></a>
### `_funkce`

**ID:** `SYMBOL-b6be19dc30460161` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_deploy_traceback_jmenovite_2026_11_04.py:72–75`

```python
def _funkce(kod: str, jmeno: str) -> str:
```

**Účel:** Vyřízne z textu skriptu jednu funkci PowerShellu.

**Vstupy:** `kod`: text skriptu; `jmeno`: jméno funkce.

**Výstup:** Text funkce od deklarace po uzavírací závorku na začátku řádku.

**Postup:** Regulárním výrazem (víceřádkový režim, tečka zahrnuje konec řádku) najde nejkratší úsek od řádku `function <jméno> {` na začátku řádku po první řádek, který začíná `}`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez nálezu selže assert „funkce … v deploy-backend.ps1 nenalezena“.

**Volající a návaznosti:** `_pust` (funkce `Die` a `Over-TracebackVLogu`).

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-0ee101bedbe7b0a2"></a>
### `_vypisove`

**ID:** `SYMBOL-0ee101bedbe7b0a2` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_deploy_traceback_jmenovite_2026_11_04.py:78–82`

```python
def _vypisove(kod: str) -> str:
```

**Účel:** Vyřízne z nasazovacího skriptu jednořádkové výpisové funkce `Say`, `Ok` a `Warn`.

**Vstupy:** `kod`: text skriptu.

**Výstup:** Tři řádky spojené koncem řádku.

**Postup:** Vybere řádky, které začínají `function Say`, `function Ok` nebo `function Warn`, za jménem mezery a `(`; musí být přesně tři.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Jiný počet selže assert se seznamem nalezených řádků.

**Volající a návaznosti:** `_pust`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-99e5c7f60712400c"></a>
### `_pust`

**ID:** `SYMBOL-99e5c7f60712400c` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_deploy_traceback_jmenovite_2026_11_04.py:85–109`

```python
def _pust(tmp_path: Path, radky: list[str], json_cesta: Path = _JSON) -> subprocess.CompletedProcess:
```

**Účel:** Pustí kontrolu tracebacku z nasazovacího skriptu nad ukázkovým logem.

**Vstupy:** `tmp_path`: dočasná složka; `radky`: řádky logu; `json_cesta`: soubor pravidel (výchozí skutečný `backend/utils/log_noise_rules.json`).

**Výstup:** Objekt `subprocess.CompletedProcess` (kód, standardní a chybový výstup).

**Postup:** Zapíše log do `log.txt` a skript `harness.ps1` (ASCII): `$ErrorActionPreference = 'Stop'`, načtení `_ssh-common.ps1`, funkce `Say`, `Ok`, `Warn`, `Die` a `Over-TracebackVLogu` z nasazovacího skriptu, vymyšlené proměnné serveru, načtení logu, `Get-JmenoviteVyjimky -Cesta <soubor pravidel>`, volání `Over-TracebackVLogu -Log $log -Vyjimky $vyj` a výpis „DOJEL“. Pustí PowerShell bez profilu a neinteraktivně s `-ExecutionPolicy Bypass` a časovým limitem 120 s.

**Vedlejší účinky:** Zápis dvou souborů do dočasné složky, podproces PowerShell. Server ani ssh se nepoužijí.

**Chyby a meze:** Bez PowerShellu by `_powershell()` vrátil `None`; volající testy se ale přeskočí.

**Volající a návaznosti:** Testy 1 až 6 modulu.

**Čas a životní cyklus:** Synchronní, čeká na konec procesu.

<a id="symbol-904ab96e8dadbe94"></a>
### `test_1_jen_bcrypt_neni_stop_a_je_spocitany_2026_11_04`

**ID:** `SYMBOL-904ab96e8dadbe94` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_deploy_traceback_jmenovite_2026_11_04.py:116–122`

```python
def test_1_jen_bcrypt_neni_stop_a_je_spocitany_2026_11_04(tmp_path):
```

**Dekorátory:** `@_BEZ_PS`

**Účel:** Hlídá, že samotná známá hláška bcrypt nasazení nezastaví a vyloučení se spočítá.

**Vstupy:** Fixtura `tmp_path`; log z řádku startu aplikace a řádku bcrypt.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Návratový kód musí být 0, výstup obsahuje „DOJEL“, „jmenovite vyloucene: 1x passlib_bcrypt_version“ a řádek OK (`  OK `), protože výjimka nesmí být tichá.

**Vedlejší účinky:** Viz `_pust`.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-01312cdfac96c81c"></a>
### `test_1b_dva_bcrypt_radky_se_spocitaji_2026_11_04`

**ID:** `SYMBOL-01312cdfac96c81c` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_deploy_traceback_jmenovite_2026_11_04.py:126–129`

```python
def test_1b_dva_bcrypt_radky_se_spocitaji_2026_11_04(tmp_path):
```

**Dekorátory:** `@_BEZ_PS`

**Účel:** Hlídá, že se spočítají dva řádky bcrypt.

**Vstupy:** Fixtura `tmp_path`; log se dvěma řádky bcrypt a startem mezi nimi.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Návratový kód 0 a ve standardním výstupu „jmenovite vyloucene: 2x passlib_bcrypt_version“.

**Vedlejší účinky:** Viz `_pust`.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-3d91f5bd547b6876"></a>
### `test_2_bcrypt_plus_skutecny_traceback_je_stop_2026_11_04`

**ID:** `SYMBOL-3d91f5bd547b6876` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_deploy_traceback_jmenovite_2026_11_04.py:133–138`

```python
def test_2_bcrypt_plus_skutecny_traceback_je_stop_2026_11_04(tmp_path):
```

**Dekorátory:** `@_BEZ_PS`

**Účel:** Hlídá, že skutečný traceback vedle hlášky bcrypt nasazení zastaví.

**Vstupy:** Fixtura `tmp_path`; řádek bcrypt a skutečný traceback jiného loggeru.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Návratový kód 1, ve výstupu „STOP“ a ne „DOJEL“; i při zastavení musí výstup uvést „jmenovite vyloucene: 1x passlib_bcrypt_version“.

**Vedlejší účinky:** Viz `_pust`.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-2da44c6cb16f0ecc"></a>
### `test_3_stejny_logger_jiny_prefix_je_stop_2026_11_04`

**ID:** `SYMBOL-2da44c6cb16f0ecc` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_deploy_traceback_jmenovite_2026_11_04.py:142–145`

```python
def test_3_stejny_logger_jiny_prefix_je_stop_2026_11_04(tmp_path):
```

**Dekorátory:** `@_BEZ_PS`

**Účel:** Hlídá, že týž logger s jinou zprávou nasazení zastaví.

**Vstupy:** Fixtura `tmp_path`; řádek `_JINY_PREFIX`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Návratový kód 1 a ve výstupu „STOP“.

**Vedlejší účinky:** Viz `_pust`.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-43391866c37aff62"></a>
### `test_4_stejny_prefix_jiny_logger_je_stop_2026_11_04`

**ID:** `SYMBOL-43391866c37aff62` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_deploy_traceback_jmenovite_2026_11_04.py:150–153`

```python
def test_4_stejny_prefix_jiny_logger_je_stop_2026_11_04(tmp_path, radek):
```

**Dekorátory:** `@pytest.mark.parametrize('radek', [2 případy], ids=['jiny_logger', 'podlogger'])` · `@_BEZ_PS` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že táž zpráva od jiného nebo podřízeného loggeru nasazení zastaví.

**Vstupy:** `radek`: `_JINY_LOGGER` nebo `_PODLOGGER`; fixtura `tmp_path`; 2 případy (`jiny_logger`, `podlogger`).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Návratový kód 1 a ve výstupu „STOP“.

**Vedlejší účinky:** Viz `_pust`.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, 2 případy.

<a id="symbol-57ace486581fcd47"></a>
### `test_5_seznam_nenacten_je_failsafe_stop_2026_11_04`

**ID:** `SYMBOL-57ace486581fcd47` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_deploy_traceback_jmenovite_2026_11_04.py:157–161`

```python
def test_5_seznam_nenacten_je_failsafe_stop_2026_11_04(tmp_path):
```

**Dekorátory:** `@_BEZ_PS`

**Účel:** Hlídá, že nenačtený seznam pravidel zastaví i u hlášky bcrypt a řekne proč.

**Vstupy:** Fixtura `tmp_path`; řádek bcrypt a neexistující soubor pravidel.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Návratový kód 1, ve výstupu „STOP“ a „nenacten“.

**Vedlejší účinky:** Viz `_pust`.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-345ecfe91a331643"></a>
### `test_6_bez_tracebacku_neni_stop_2026_11_04`

**ID:** `SYMBOL-345ecfe91a331643` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_deploy_traceback_jmenovite_2026_11_04.py:165–168`

```python
def test_6_bez_tracebacku_neni_stop_2026_11_04(tmp_path):
```

**Dekorátory:** `@_BEZ_PS`

**Účel:** Hlídá, že log bez tracebacku nasazení nezastaví.

**Vstupy:** Fixtura `tmp_path`; jen řádek startu aplikace.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Návratový kód 0 a ve výstupu „DOJEL“.

**Vedlejší účinky:** Viz `_pust`.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-ce79092c70ff1468"></a>
### `test_7_statika_deploy_cte_json_a_nema_holy_match_2026_11_04`

**ID:** `SYMBOL-ce79092c70ff1468` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_deploy_traceback_jmenovite_2026_11_04.py:171–179`

```python
def test_7_statika_deploy_cte_json_a_nema_holy_match_2026_11_04():
```

**Účel:** Hlídá, že nasazení čte pravidla ze souboru a nemá vlastní opis pravidla.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V textu `deploy-backend.ps1` bez řádků komentářů nesmí být `$log -match 'Traceback'` a musí tam být `log_noise_rules.json`, `Get-JmenoviteVyjimky` a `Over-TracebackVLogu -Log $log`. Celý skript včetně komentářů nesmí obsahovat „error reading bcrypt“.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-b79fbaf6169a61e1"></a>
### `test_7b_loader_je_jeden_pro_oba_skripty_2026_11_04`

**ID:** `SYMBOL-b79fbaf6169a61e1` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_deploy_traceback_jmenovite_2026_11_04.py:182–188`

```python
def test_7b_loader_je_jeden_pro_oba_skripty_2026_11_04():
```

**Účel:** Hlídá, že načítač pravidel je jediný pro nasazení i kontrolu zdraví.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `scripts/_ssh-common.ps1` musí definovat `function Get-JmenoviteVyjimky {`; `deploy-backend.ps1` ani `health-check.ps1` ji definovat nesmí a oba ji musí volat s `-Cesta`.

**Vedlejší účinky:** Čtení tří souborů.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-633a981f2846d36b"></a>
### `test_7c_loader_vraci_logger_a_vadny_logger_vypne_seznam_2026_11_04`

**ID:** `SYMBOL-633a981f2846d36b` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_deploy_traceback_jmenovite_2026_11_04.py:192–214`

```python
def test_7c_loader_vraci_logger_a_vadny_logger_vypne_seznam_2026_11_04(tmp_path):
```

**Dekorátory:** `@_BEZ_PS`

**Účel:** Hlídá výsledek načítače: logger ze skutečných pravidel a prázdný seznam s chybou u vadného loggeru.

**Vstupy:** Fixtura `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zapíše vadná pravidla (logger s mezerou) do `r.json` a skript `h.ps1`, který načte `_ssh-common.ps1`, skutečná pravidla (vypíše logger prvního pravidla a chybu) a vadná pravidla (vypíše počet a chybu). Pustí PowerShell bez profilu a neinteraktivně s `-ExecutionPolicy Bypass` a limitem 60 s. Výstup musí obsahovat `LOGGER=passlib.handlers.bcrypt|CHYBA=` a `POCET=0|CHYBA=` se zmínkou `logger`.

**Vedlejší účinky:** Zápis dvou souborů do dočasné složky, podproces PowerShell.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-709e88d5e8c0bbe4"></a>
### `test_8_skripty_ciste_ascii_a_lf_2026_11_04`

**ID:** `SYMBOL-709e88d5e8c0bbe4` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_deploy_traceback_jmenovite_2026_11_04.py:217–221`

```python
def test_8_skripty_ciste_ascii_a_lf_2026_11_04():
```

**Účel:** Hlídá, že tři skripty jsou čisté ASCII s konci řádků LF.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** U `deploy-backend.ps1`, `_ssh-common.ps1` a `health-check.ps1` musí být všechny bajty menší než 128 a žádný bajt CR.

**Vedlejší účinky:** Čtení tří souborů.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_k6_2_redeploy_normalizace_dashboard_env_2026_11_05.py`

Soubor má 209 řádků (SHA-256 obsahu v LF `6a429f83578aa58d545ca8ed63de8e21db5df04245259d386b4921201c3520ea`). Přidal ho commit `3dc281fd0` (5. 11. 2026) a od té doby se nezměnil. Modul hlídá blok `# >>> K6-2` až `# <<< K6-2` v `admin-dashboard/deploy/redeploy.sh`: čtení `dashboard.env` toleruje tvar řádku (BOM, CRLF, `export`, mezery kolem `=`, uvozovky, komentáře za hodnotou) a hodnoty převede na přísný tvar před tvarovou kontrolou `dash_env_tvar` z bloku R3-2. Co převést nejde, dál zastaví; vypisuje se jen název klíče. Testy bloky vyříznou a pustí v bashi nad vymyšlenými hodnotami v dočasné složce; bez bashe se přeskočí. Konstanty: `_SH` (cesta), `_KLICE` (šest čtených klíčů), `_PRISNE` (vymyšlené hodnoty v přísném tvaru se zástupnými doménami) a značka `skip`. Definic: 13; testů 8; pevně daných případů 17.

<a id="symbol-faa3e03939eab16b"></a>
### `_kod`

**ID:** `SYMBOL-faa3e03939eab16b` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k6_2_redeploy_normalizace_dashboard_env_2026_11_05.py:34–35`

```python
def _kod() -> str:
```

**Účel:** Přečte `admin-dashboard/deploy/redeploy.sh` v UTF-8.

**Vstupy:** Bez parametrů.

**Výstup:** Text skriptu.

**Postup:** Vrátí `_SH.read_text(encoding="utf-8")`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící soubor vyhodí `FileNotFoundError`.

**Volající a návaznosti:** `_blok` a `test_poradi_k6_2_pred_kontrolou_r3_2_2026_11_05`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-3092010827657524"></a>
### `_blok`

**ID:** `SYMBOL-3092010827657524` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k6_2_redeploy_normalizace_dashboard_env_2026_11_05.py:38–41`

```python
def _blok(jmeno: str) -> str:
```

**Účel:** Vyřízne ze skriptu pojmenovaný blok.

**Vstupy:** `jmeno`: jméno bloku (`K6-2` nebo `R3-2`).

**Výstup:** Text bloku včetně obou značek.

**Postup:** Regulárním výrazem (víceřádkový režim, tečka zahrnuje konec řádku) najde úsek od řádku `# >>> <jméno>` po řádek `# <<< <jméno>` (do konce tohoto řádku).

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Bez bloku selže assert se jménem chybějícího bloku.

**Volající a návaznosti:** `_spust`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-b246f7975fedf637"></a>
### `_bash`

**ID:** `SYMBOL-b246f7975fedf637` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k6_2_redeploy_normalizace_dashboard_env_2026_11_05.py:44–48`

```python
def _bash() -> str | None:
```

**Účel:** Najde bash na stroji, kde test běží.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta k bashi, nebo `None`.

**Postup:** Zkusí pevnou cestu k `bash.exe` ve výchozí instalaci Gitu pro Windows a výsledek `shutil.which("bash")`; vrátí první cestu, která existuje a neobsahuje `System32`, jinak `None`.

**Vedlejší účinky:** Čtení metadat souborů.

**Chyby a meze:** Bash ze složky `System32` (WSL) se odmítne.

**Volající a návaznosti:** `_spust`, značka `skip` a `test_redeploy_syntaxe_2026_11_05`.

**Čas a životní cyklus:** Synchronní, bez stavu; volá se už při načtení modulu.

<a id="symbol-3c4fa054509cc4df"></a>
### `_spust`

**ID:** `SYMBOL-3c4fa054509cc4df` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k6_2_redeploy_normalizace_dashboard_env_2026_11_05.py:51–73`

```python
def _spust(tmp_path: Path, obsah: bytes, env: dict[str, str] | None = None) -> tuple[int, str, dict[str, str]]:
```

**Účel:** Pustí bloky K6-2 a R3-2 nad souborem `dashboard.env` a vrátí výsledek kontroly a převedené hodnoty.

**Vstupy:** `tmp_path`: dočasná složka; `obsah`: bajty souboru; `env`: proměnné prostředí navíc (volitelné).

**Výstup:** Trojice: návratový kód funkce `dash_env_tvar`, celý výstup a slovník hodnot klíčů po bloku.

**Postup:** Zapíše `dashboard.env` do dočasné složky. Skript: `set -euo pipefail`, `DASH_ENV_FILE` z argumentu, `DASH_ENV_KEYS` ze `_KLICE`, blok K6-2, blok R3-2, volání `dash_env_tvar` se čtyřmi hodnotami (kód do `rc`), výpis `VAL <klíč>=<hodnota>` pro každý klíč a `RC=<kód>`. Prostředí převezme bez proměnných začínajících `DASHBOARD_` a doplní `env`. Pustí `bash -c` s limitem 60 s; návratový kód bashe musí být 0. Hodnoty vezme z řádků `VAL`, kód z řádku `RC=` (bez něj 99).

**Vedlejší účinky:** Zápis souboru do dočasné složky, podproces bash.

**Chyby a meze:** Uvnitř funkce je `import os`. Řádky `VAL` vypisuje jen test, aby mohl porovnat hodnoty; testy je z kontrolovaného výstupu odstraní.

**Volající a návaznosti:** Testy chování modulu.

**Čas a životní cyklus:** Synchronní, čeká na konec procesu.

<a id="symbol-fa95f9961746b07f"></a>
### `_vystup_bez_hodnot`

**ID:** `SYMBOL-fa95f9961746b07f` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k6_2_redeploy_normalizace_dashboard_env_2026_11_05.py:86–88`

```python
def _vystup_bez_hodnot(out: str) -> str:
```

**Účel:** Odstraní z výstupu řádky `VAL`, které vypisuje jen test.

**Vstupy:** `out`: výstup.

**Výstup:** Text bez řádků začínajících `VAL `.

**Postup:** Rozdělí výstup na řádky a vynechá ty, které začínají `VAL `.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy, které hlídají, že výpis neobsahuje hodnoty.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-3e03a6936fbb331f"></a>
### `test_prisny_tvar_beze_zmeny_a_bez_pozor_2026_11_05`

**ID:** `SYMBOL-3e03a6936fbb331f` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k6_2_redeploy_normalizace_dashboard_env_2026_11_05.py:92–98`

```python
def test_prisny_tvar_beze_zmeny_a_bez_pozor_2026_11_05(tmp_path):
```

**Dekorátory:** `@skip`

**Účel:** Hlídá, že soubor v přísném tvaru projde beze změny a bez varování.

**Vstupy:** Fixtura `tmp_path`; soubor z `_PRISNE` (řádky `klíč=hodnota`).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Kód musí být 0, hodnoty po bloku shodné s `_PRISNE` a výstup bez řádků `VAL` bez slova „POZOR“.

**Vedlejší účinky:** Viz `_spust`.

**Chyby a meze:** Bez bashe se přeskočí (značka `skip`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-bb4fa7522b90a42e"></a>
### `test_tolerovane_tvary_souboru_projdou_2026_11_05`

**ID:** `SYMBOL-bb4fa7522b90a42e` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k6_2_redeploy_normalizace_dashboard_env_2026_11_05.py:102–125`

```python
def test_tolerovane_tvary_souboru_projdou_2026_11_05(tmp_path):
```

**Dekorátory:** `@skip`

**Účel:** Hlídá, že tolerované tvary souboru (i z Windows) projdou a hodnoty se převedou na přísný tvar.

**Vstupy:** Fixtura `tmp_path`; vymyšlený soubor se zástupnými doménami.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Soubor má BOM, konce řádků CRLF, komentář, prázdný řádek, `export`, mezery kolem `=`, uvozovky, velká písmena, schéma, port a lomítka a komentáře za hodnotou; poslední řádek je bez konce řádku. Kód musí být 0. Povolení hosté musí vyjít malými písmeny bez portu, schématu a lomítka, originy malými písmeny bez koncového lomítka, veřejná adresa dohledu malými písmeny s ponechaným koncovým lomítkem a host serveru bez schématu a lomítka; adresář projektu zůstane. Výstup bez řádků `VAL` musí obsahovat „POZOR: DASHBOARD_ALLOWED_HOSTS“ a „POZOR: DASHBOARD_PUBLIC_SERVER_HOST“ a nesmí obsahovat zástupné domény (hodnoty).

**Vedlejší účinky:** Viz `_spust`.

**Chyby a meze:** Bez bashe se přeskočí (značka `skip`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-b2d7069536048a83"></a>
### `test_normalizace_hodnot_2026_11_05`

**ID:** `SYMBOL-b2d7069536048a83` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k6_2_redeploy_normalizace_dashboard_env_2026_11_05.py:143–149`

```python
def test_normalizace_hodnot_2026_11_05(tmp_path, klic, hodnota, ocekavane):
```

**Dekorátory:** `@skip` · `@pytest.mark.parametrize(('klic', 'hodnota', 'ocekavane'), [6 případů], ids=['hosts-prazdne-polozky', 'hosts-velka-port', 'hosts-uvozovky-polozek', 'origin-lomitka', 'url-velka-cesta-zustava', 'srv-schema-lomitka'])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá převod jednotlivých hodnot na přísný tvar.

**Vstupy:** `klic`, `hodnota`, `ocekavane`; fixtura `tmp_path`; 6 případů: prázdné položky v seznamu hostů, velká písmena a port u hostu, uvozovky kolem položek, zdvojená lomítka u originu, velká písmena v adrese dohledu (cesta zůstane) a schéma s lomítky u hostu serveru.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Do `_PRISNE` dosadí hodnotu jednoho klíče; kód musí být 0 a hodnota po bloku rovna očekávané.

**Vedlejší účinky:** Viz `_spust`.

**Chyby a meze:** Bez bashe se přeskočí (značka `skip`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, 6 případů.

<a id="symbol-f2ada1fa50c4ad73"></a>
### `test_co_normalizovat_nejde_dal_stop_2026_11_05`

**ID:** `SYMBOL-f2ada1fa50c4ad73` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k6_2_redeploy_normalizace_dashboard_env_2026_11_05.py:169–177`

```python
def test_co_normalizovat_nejde_dal_stop_2026_11_05(tmp_path, klic, hodnota, stop_klic):
```

**Dekorátory:** `@skip` · `@pytest.mark.parametrize(('klic', 'hodnota', 'stop_klic'), [5 případů], ids=['origin-bez-schematu', 'host-hvezdicka', 'host-chybi', 'origin-jiny-port', 'url-bez-schematu'])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že co převést nejde, dál zastaví s názvem klíče a bez hodnot.

**Vstupy:** `klic`, `hodnota`, `stop_klic`; fixtura `tmp_path`; 5 případů: origin bez schématu, hvězdička v hostech, host veřejné adresy chybí v povolených, jiný port v originu a veřejná adresa bez schématu.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Do `_PRISNE` dosadí hodnotu jednoho klíče; kód musí být 1, výstup bez řádků `VAL` musí obsahovat „STOP“ a název klíče a nesmí obsahovat zástupné domény.

**Vedlejší účinky:** Viz `_spust`.

**Chyby a meze:** Bez bashe se přeskočí (značka `skip`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, 5 případů.

<a id="symbol-76d81205f1848179"></a>
### `test_prostredi_ma_prednost_pred_souborem_2026_11_05`

**ID:** `SYMBOL-76d81205f1848179` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k6_2_redeploy_normalizace_dashboard_env_2026_11_05.py:181–186`

```python
def test_prostredi_ma_prednost_pred_souborem_2026_11_05(tmp_path):
```

**Dekorátory:** `@skip`

**Účel:** Hlídá, že hodnota z prostředí má přednost před souborem a také se převede.

**Vstupy:** Fixtura `tmp_path`; `DASHBOARD_PUBLIC_SERVER_HOST` v prostředí se schématem a koncovým lomítkem.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Kód 0 a hodnota hostu serveru po bloku je host z prostředí bez schématu a lomítka.

**Vedlejší účinky:** Viz `_spust`.

**Chyby a meze:** Bez bashe se přeskočí (značka `skip`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-1006712e9a429a38"></a>
### `test_nezname_klice_se_nenactou_2026_11_05`

**ID:** `SYMBOL-1006712e9a429a38` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k6_2_redeploy_normalizace_dashboard_env_2026_11_05.py:190–194`

```python
def test_nezname_klice_se_nenactou_2026_11_05(tmp_path):
```

**Dekorátory:** `@skip`

**Účel:** Hlídá, že neznámé klíče se ze souboru nenačtou.

**Vstupy:** Fixtura `tmp_path`; soubor navíc s `PATH=/zlo` a `export LD_PRELOAD=/zlo.so`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Kód 0 a výstup neobsahuje „zlo“.

**Vedlejší účinky:** Viz `_spust`.

**Chyby a meze:** Bez bashe se přeskočí (značka `skip`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-d2cedc7747d30211"></a>
### `test_poradi_k6_2_pred_kontrolou_r3_2_2026_11_05`

**ID:** `SYMBOL-d2cedc7747d30211` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k6_2_redeploy_normalizace_dashboard_env_2026_11_05.py:197–203`

```python
def test_poradi_k6_2_pred_kontrolou_r3_2_2026_11_05():
```

**Účel:** Hlídá, že blok K6-2 je jediná čtečka souboru a běží před kontrolou R3-2.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Začátek bloku `# >>> K6-2` musí ležet před `echo "== 1/5 kontrola secretu` a konec bloku před voláním `dash_env_tvar "${DASHBOARD_ALLOWED_HOSTS}"`. Text `done < "${DASH_ENV_FILE}"` musí být ve skriptu právě jednou a až za začátkem bloku K6-2.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-9830d6d04c9eb758"></a>
### `test_redeploy_syntaxe_2026_11_05`

**ID:** `SYMBOL-9830d6d04c9eb758` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k6_2_redeploy_normalizace_dashboard_env_2026_11_05.py:207–209`

```python
def test_redeploy_syntaxe_2026_11_05():
```

**Dekorátory:** `@skip`

**Účel:** Hlídá, že skript je syntakticky platný bash.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pustí `bash -n` nad skriptem (jen kontrola syntaxe, skript se nevykoná) s časovým limitem 60 s; návratový kód musí být 0, jinak assert vypíše chybový výstup.

**Vedlejší účinky:** Podproces bash.

**Chyby a meze:** Bez bashe se přeskočí (značka `skip`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_k7_2_dohled_stejne_cislo_jiny_obsah_2026_11_05.py`

Soubor má 103 řádků (SHA-256 obsahu v LF `5239efcd5a37c7312f8010aadfe14593afcfd49754f03b83a6dd136e7d299e45`). Přidal ho commit `1f4aa1a5c` (4. 11. 2026), dál ho změnil `dc1561752` (5. 11. 2026). Modul hlídá bránu obsahu v nasazení dohledu `admin-dashboard/deploy-dashboard.ps1`: když se nasazuje stejné číslo verze, brána porovná otisk obsahu s posledním řádkem evidence nasazení dohledu téže verze; jiný obsah nebo chybějící otisk zastaví a volba `-Force` bránu nepřeskočí. Testy chování načtou skript v PowerShellu jen s funkcemi a volají je; bez PowerShellu se přeskočí. Poslední test načte bránu CO BĚŽÍ `scripts/check-co-bezi.py` jako modul Pythonu. Konstanty: `_REPO`, `_SKRIPT` a `_EVIDENCE` (`docs/changelog/EVIDENCE-NASAZENI-DOHLED.md`). Definic: 9; testů 7; pevně daných případů 11.

<a id="symbol-c2b97b06a3d45e8a"></a>
### `_text`

**ID:** `SYMBOL-c2b97b06a3d45e8a` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_2_dohled_stejne_cislo_jiny_obsah_2026_11_05.py:27–28`

```python
def _text() -> str:
```

**Účel:** Přečte `admin-dashboard/deploy-dashboard.ps1` v UTF-8.

**Vstupy:** Bez parametrů.

**Výstup:** Text skriptu.

**Postup:** Vrátí `_SKRIPT.read_text(encoding="utf-8")`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící soubor vyhodí `FileNotFoundError`.

**Volající a návaznosti:** Statické testy modulu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-294ef2eae2fca4dd"></a>
### `_ps`

**ID:** `SYMBOL-294ef2eae2fca4dd` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_2_dohled_stejne_cislo_jiny_obsah_2026_11_05.py:31–41`

```python
def _ps(prikaz: str) -> str:
```

**Účel:** Načte nasazovací skript dohledu v PowerShellu jen s funkcemi a provede příkaz.

**Vstupy:** `prikaz`: text příkazu PowerShellu.

**Výstup:** Standardní výstup bez okrajových bílých znaků.

**Postup:** Najde `powershell` nebo `pwsh`, jinak zavolá `pytest.skip`. Do kopie prostředí přidá `GB_DOHLED_JEN_FUNKCE=1` (skript se po načtení funkcí vrátí a nic nespustí), příkaz `. '<skript>'; <příkaz>` pustí s `-NoProfile -NonInteractive -Command` v kořeni repozitáře s limitem 120 s. Návratový kód musí být 0; chybová zpráva uvádí posledních 2000 znaků chybového výstupu.

**Vedlejší účinky:** Podproces PowerShell; server ani ssh se nepoužijí.

**Chyby a meze:** Bez PowerShellu přeskočí volající test.

**Volající a návaznosti:** `test_rozhodnuti_brany_2026_11_05` a `test_skutecna_1_17_13_z_evidence_je_stop_2026_11_05`.

**Čas a životní cyklus:** Synchronní, čeká na konec procesu.

<a id="symbol-c831712ea6a4c69d"></a>
### `test_skript_je_ascii_2026_11_05`

**ID:** `SYMBOL-c831712ea6a4c69d` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_2_dohled_stejne_cislo_jiny_obsah_2026_11_05.py:44–45`

```python
def test_skript_je_ascii_2026_11_05():
```

**Účel:** Hlídá, že skript dohledu je čisté ASCII.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Bajty skriptu se musí dát dekódovat jako ASCII.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Ne-ASCII bajt vyhodí `UnicodeDecodeError`. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-724cad7fb877a97a"></a>
### `test_funkce_brany_existuji_2026_11_05`

**ID:** `SYMBOL-724cad7fb877a97a` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_2_dohled_stejne_cislo_jiny_obsah_2026_11_05.py:48–52`

```python
def test_funkce_brany_existuji_2026_11_05():
```

**Účel:** Hlídá, že skript definuje čtyři funkce brány obsahu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Text musí obsahovat `function Otisk-Stromu`, `function Rozhodni-StejneCislo`, `function Otisk-Z-Radku` a `function Evidence-PosledniRadek`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-94809edd54633684"></a>
### `test_brana_pred_serverem_a_force_ji_nepreskoci_2026_11_05`

**ID:** `SYMBOL-94809edd54633684` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_2_dohled_stejne_cislo_jiny_obsah_2026_11_05.py:55–63`

```python
def test_brana_pred_serverem_a_force_ji_nepreskoci_2026_11_05():
```

**Účel:** Hlídá, že brána běží před spojením se serverem a volba `-Force` ji nepřeskočí.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Přiřazení `$g4 = Rozhodni-StejneCislo` musí ležet před `Head "SERVER`. Úsek mezi nimi musí obsahovat hlášku „Stejne cislo, jiny obsah“ a `if ($StejneCislo)` a nesmí obsahovat `$Force`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-9bed24a7ba628421"></a>
### `test_evidence_nese_otisk_2026_11_05`

**ID:** `SYMBOL-9bed24a7ba628421` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_2_dohled_stejne_cislo_jiny_obsah_2026_11_05.py:66–69`

```python
def test_evidence_nese_otisk_2026_11_05():
```

**Účel:** Hlídá, že otisk obsahu jde do evidence nasazení dohledu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Skript musí obsahovat `return "otisk $OtiskTed"` a `$poznS = "$poznS, $poznOtisk"` (poznámka evidence ve tvaru „otisk …“).

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-33175cc65a6ce306"></a>
### `test_rozhodnuti_brany_2026_11_05`

**ID:** `SYMBOL-33175cc65a6ce306` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_2_dohled_stejne_cislo_jiny_obsah_2026_11_05.py:79–81`

```python
def test_rozhodnuti_brany_2026_11_05(radek, otisk, cekam):
```

**Dekorátory:** `@pytest.mark.parametrize('radek,otisk,cekam', [5 případů])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá rozhodnutí brány pro poslední řádek evidence téže verze a aktuální otisk.

**Vstupy:** `radek`, `otisk`, `cekam`; 5 případů: prázdný řádek evidence („ticho“), řádek se stejným otiskem („shoda“), s jiným otiskem („zmena“), řádek bez otisku („nevime“) a prázdný aktuální otisk („nevime“). Řádky jsou ukázkové ve tvaru tabulky evidence.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Přes `_ps` zavolá `(Rozhodni-StejneCislo -RadekMin '<řádek>' -OtiskTed '<otisk>').Stav`; poslední řádek výstupu musí být očekávaný stav.

**Vedlejší účinky:** Podproces PowerShell (`_ps`).

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, 5 případů.

<a id="symbol-3e7afaa469b01e9a"></a>
### `test_skutecna_1_17_13_z_evidence_je_stop_2026_11_05`

**ID:** `SYMBOL-3e7afaa469b01e9a` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_2_dohled_stejne_cislo_jiny_obsah_2026_11_05.py:84–92`

```python
def test_skutecna_1_17_13_z_evidence_je_stop_2026_11_05():
```

**Účel:** Hlídá, že skutečný poslední řádek evidence verze 1.17.13 (bez otisku) vede na „nevime“, tedy zastavení.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Přes `_ps` zavolá `Evidence-PosledniRadek` nad skutečnou evidencí dohledu pro verzi 1.17.13, `Otisk-Stromu` nad pracovní kopií s cestami `$OtiskCesty` a `Rozhodni-StejneCislo`; vypíše otisk a stav. Předposlední řádek výstupu musí být osm šestnáctkových znaků velkými písmeny a poslední „nevime“.

**Vedlejší účinky:** Podproces PowerShell; čtení evidence a stromů gitu pracovní kopie.

**Chyby a meze:** Výsledek závisí na obsahu evidence; bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-52dd383b65a15e0f"></a>
### `test_tvar_otisku_cte_check_co_bezi_2026_11_05`

**ID:** `SYMBOL-52dd383b65a15e0f` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_2_dohled_stejne_cislo_jiny_obsah_2026_11_05.py:95–103`

```python
def test_tvar_otisku_cte_check_co_bezi_2026_11_05():
```

**Účel:** Hlídá, že tvar otisku v evidenci umí přečíst brána CO BĚŽÍ.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Přidá `scripts/` do `sys.path`, načte `scripts/check-co-bezi.py` přes `importlib` jako modul `check_co_bezi` a na ukázkovém řádku evidence najde jeho regulárním výrazem `HEX_RE` šestnáctkové řetězce; mezi nimi (velkými písmeny) musí být commit i otisk z řádku.

**Vedlejší účinky:** Provedení kódu modulu brány na úrovni modulu v procesu testu; trvalá změna `sys.path` v procesu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_k7_32_port_mimo_443_2026_11_05.py`

Soubor má 140 řádků (SHA-256 obsahu v LF `deb8a61fdd7ca315a99ea64e3f21039dda2434c798ae16c09be8f5788a848fc4`). Přidal ho commit `21d11f864` (4. 11. 2026) a od té doby se nezměnil. Modul hlídá provoz na portu jiném než 443, například na NASu, kde port 443 drží systém NASu a GlucoBite běží na 8443: nginx předává hlavičku `Host` s portem a `X-Forwarded-For` jen z adresy spojení, pomocník `deploy/glucobite.py` v kontrole `doctor` hlásí chybu, když nginx běží mimo 443 a `PUBLIC_BASE_URL` port nemá, kontrola zdraví u portu mimo 443 varuje a vzor nginx má blok ověření e-mailu s logem bez tokenu. nginx se nespouští. Konstanty: cesty `_REPO`, `_EX` (`deploy/nginx.example.conf`), `_PROD` (`nginx/nginx.conf`) a `_HC` (`scripts/health-check.ps1`). Definic: 12; testů 7; pevně daných případů 15.

<a id="symbol-67e770f5043a5eff"></a>
### `_bez_komentaru`

**ID:** `SYMBOL-67e770f5043a5eff` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_32_port_mimo_443_2026_11_05.py:30–31`

```python
def _bez_komentaru(t: str) -> str:
```

**Účel:** Odstraní z konfigurace nginx komentáře.

**Vstupy:** `t`: text konfigurace.

**Výstup:** Text bez komentářů (počet řádků zůstane).

**Postup:** Řádek, který po odsazení začíná `#`, nahradí prázdným; u ostatních odřízne vše od prvního `#`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Znak `#` uvnitř hodnoty se odřízne také.

**Volající a návaznosti:** `_blok` a testy 1, 2 a 5.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-338c74e3113ad7b5"></a>
### `_blok`

**ID:** `SYMBOL-338c74e3113ad7b5` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_32_port_mimo_443_2026_11_05.py:34–46`

```python
def _blok(t: str, hlavicka: str) -> str:
```

**Účel:** Vrátí tělo bloku konfigurace nginx podle hlavičky.

**Vstupy:** `t`: text konfigurace; `hlavicka`: začátek bloku (např. `location /api/ {`).

**Výstup:** Text těla bloku.

**Postup:** V textu bez komentářů najde hlavičku, od první `{` za ní počítá hloubku složených závorek a vrátí text mezi otevírací a odpovídající uzavírací závorkou.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Chybějící hlavička vyhodí `ValueError` (`str.index`); neuzavřený blok `AssertionError`.

**Volající a návaznosti:** Testy 1 a 5.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-9ffdb43bbe8bd72f"></a>
### `_direktivy`

**ID:** `SYMBOL-9ffdb43bbe8bd72f` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_32_port_mimo_443_2026_11_05.py:49–50`

```python
def _direktivy(blok: str) -> list[str]:
```

**Účel:** Rozdělí tělo bloku na direktivy.

**Vstupy:** `blok`: text těla bloku.

**Výstup:** Seznam direktiv jako jednořádkových textů.

**Postup:** Složené závorky nahradí středníky, text rozdělí podle `;`, části ořízne a vícenásobné bílé znaky sloučí do jedné mezery; prázdné části vynechá.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Středník uvnitř hodnoty v uvozovkách direktivu rozdělí.

**Volající a návaznosti:** Testy 1 a 5.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-510cb4786295dbe8"></a>
### `test_1_host_s_portem_a_2_xff_jen_remote_addr_2026_11_05`

**ID:** `SYMBOL-510cb4786295dbe8` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_32_port_mimo_443_2026_11_05.py:57–63`

```python
def test_1_host_s_portem_a_2_xff_jen_remote_addr_2026_11_05(conf, lokace):
```

**Dekorátory:** `@pytest.mark.parametrize('conf,lokace', [2 případy], ids=['example', 'produkce'])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že nginx předává hlavičku `Host` s portem a `X-Forwarded-For` jen z adresy spojení.

**Vstupy:** `conf`, `lokace`: vzor `deploy/nginx.example.conf` (`example`) a produkční `nginx/nginx.conf` (`produkce`), vždy bloky `location /api/`, `location /report/` a `location = /api/v1/auth/verify-email`; 2 případy.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Každý blok musí mít direktivy `proxy_set_header Host $http_host` a `proxy_set_header X-Forwarded-For $remote_addr`; text bez komentářů nesmí obsahovat `$proxy_add_x_forwarded_for` (hlavičku podvrženou klientem).

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, 2 případy.

<a id="symbol-086151572d8a672f"></a>
### `test_1_priklad_presmerovani_na_https_se_stejnym_portem_2026_11_05`

**ID:** `SYMBOL-086151572d8a672f` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_32_port_mimo_443_2026_11_05.py:66–69`

```python
def test_1_priklad_presmerovani_na_https_se_stejnym_portem_2026_11_05():
```

**Účel:** Hlídá, že vzor nginx přepisuje přesměrování backendu na HTTPS se stejným portem.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Každý ze tří bloků vzoru musí mít direktivu `proxy_redirect http://$http_host/ https://$http_host/`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-596b3a80dd047fd8"></a>
### `test_5_priklad_verify_email_redigovany_a_uplny_2026_11_05`

**ID:** `SYMBOL-596b3a80dd047fd8` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_32_port_mimo_443_2026_11_05.py:72–81`

```python
def test_5_priklad_verify_email_redigovany_a_uplny_2026_11_05():
```

**Účel:** Hlídá, že vzor nginx loguje ověření e-mailu bez tokenu a blok má vše z bloku API.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Formát `log_format glucobite_verify_redacted` (do středníku) nesmí obsahovat `$request` (s mezerou nebo uvozovkou za ním), `$request_uri`, `$args`, `$uri`, `$query_string` ani `$http_referer`. Blok ověření e-mailu musí mít `access_log /var/log/nginx/access.log glucobite_verify_redacted` a obsahovat všechny direktivy bloku `location /api/`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-f24ee95a31d31c43"></a>
### `_cli`

**ID:** `SYMBOL-f24ee95a31d31c43` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_32_port_mimo_443_2026_11_05.py:84–88`

```python
def _cli():
```

**Účel:** Načte pomocníka vlastního serveru `deploy/glucobite.py` jako modul.

**Vstupy:** Bez parametrů.

**Výstup:** Objekt modulu.

**Postup:** Přes `importlib.util.spec_from_file_location` ho pod jménem `glucobite_cli_k732` načte a provede.

**Vedlejší účinky:** Provedení kódu modulu pomocníka na úrovni modulu v procesu testu.

**Chyby a meze:** Chyba při načtení se propaguje do testu.

**Volající a návaznosti:** `test_3_port_z_compose_2026_11_05` a `test_3_doctor_port_mimo_443_2026_11_05`.

**Čas a životní cyklus:** Synchronní; každé volání načte modul znovu.

<a id="symbol-ef5c6b6bc0a38886"></a>
### `test_3_port_z_compose_2026_11_05`

**ID:** `SYMBOL-ef5c6b6bc0a38886` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_32_port_mimo_443_2026_11_05.py:97–98`

```python
def test_3_port_z_compose_2026_11_05(compose, cekam):
```

**Dekorátory:** `@pytest.mark.parametrize('compose,cekam', [4 případy])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, jak pomocník zjistí veřejný port nginx z textu compose.

**Vstupy:** `compose`, `cekam`; 4 případy: porty 80 a 443 (443), 8080 a 8443 (8443), port 9443 vázaný na adresu zpětné smyčky (9443) a port mapovaný na jiný vnitřní port než 443 (žádný).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `verejny_port_nginx(compose)` musí vrátit očekávaný port, nebo `None`.

**Vedlejší účinky:** Provedení modulu pomocníka (`_cli`).

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, 4 případy.

<a id="symbol-1fb3b86f0e7b6699"></a>
### `test_3_doctor_port_mimo_443_2026_11_05`

**ID:** `SYMBOL-1fb3b86f0e7b6699` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_32_port_mimo_443_2026_11_05.py:102–110`

```python
def test_3_doctor_port_mimo_443_2026_11_05(tmp_path, capsys, pbu, chyb):
```

**Dekorátory:** `@pytest.mark.parametrize('pbu,chyb', [3 případy])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že kontrola `doctor` hlásí chybu, když nginx běží mimo 443 a `PUBLIC_BASE_URL` port nemá, a hodnotu nevypisuje.

**Vstupy:** `pbu`, `chyb`; fixtury `tmp_path` a `capsys`; 3 případy: prázdná `PUBLIC_BASE_URL` (1 chyba), adresa bez portu (1 chyba) a adresa s portem 8443 (0 chyb).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V dočasné složce vytvoří `deploy/docker-compose.yml` s portem `8443:443`, zavolá `_port(Zprava(), tmp_path, prostředí)` (u prázdné hodnoty prázdný slovník) a počet chyb zprávy musí odpovídat; standardní výstup nesmí obsahovat hostitele z adresy.

**Vedlejší účinky:** Zápis souboru do dočasné složky; provedení modulu pomocníka.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, 3 případy.

<a id="symbol-2dca830dd12e7f7e"></a>
### `_powershell`

**ID:** `SYMBOL-2dca830dd12e7f7e` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_32_port_mimo_443_2026_11_05.py:113–114`

```python
def _powershell():
```

**Účel:** Najde PowerShell na stroji, kde test běží.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta k `powershell`, jinak k `pwsh`, jinak `None`.

**Postup:** Dvakrát `shutil.which`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Podmínka přeskočení `test_4_health_port_mimo_443_varovani_2026_11_05` a tento test.

**Čas a životní cyklus:** Vyhodnocuje se i při načtení modulu (dekorátor `skipif`).

<a id="symbol-59d6ca587aafbf67"></a>
### `test_4_health_port_mimo_443_varovani_2026_11_05`

**ID:** `SYMBOL-59d6ca587aafbf67` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_32_port_mimo_443_2026_11_05.py:123–136`

```python
def test_4_health_port_mimo_443_varovani_2026_11_05(tmp_path, pc, stav):
```

**Dekorátory:** `@pytest.mark.skipif(_powershell() is None, reason="PowerShell na stroji není")` · `@pytest.mark.parametrize('pc,stav', [3 případy])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že kontrola zdraví u adresy s portem mimo 443 varuje místo hlášení shody.

**Vstupy:** `pc`, `stav`; fixtura `tmp_path`; 3 případy: adresa počítače s portem 8443 („varovani“), bez portu („ok“) a s portem 443 a koncovým lomítkem („ok“).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vyřízne funkci `Get-ShodaHostu` ze `scripts/health-check.ps1`, jako oddíl serveru jí dá `MD5=` a MD5 téhož zástupného hostitele, zapíše skript `t.ps1` (ASCII) s převodem výsledku na JSON a pustí ho v PowerShellu (limit 60 s). Kód musí být 0; z posledního řádku výstupu musí `Stav` odpovídat a `Text` nesmí obsahovat jméno hostitele.

**Vedlejší účinky:** Zápis souboru do dočasné složky, podproces PowerShell.

**Chyby a meze:** Bez PowerShellu se přeskočí. Chybějící funkce vyhodí `AttributeError` (`None.group`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, 3 případy.

<a id="symbol-b9697b349ae1f992"></a>
### `test_health_check_ascii_2026_11_05`

**ID:** `SYMBOL-b9697b349ae1f992` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_32_port_mimo_443_2026_11_05.py:139–140`

```python
def test_health_check_ascii_2026_11_05():
```

**Účel:** Hlídá, že skript kontroly zdraví je čisté ASCII.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Bajty `scripts/health-check.ps1` se musí dát dekódovat jako ASCII.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Ne-ASCII bajt vyhodí `UnicodeDecodeError`. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_plny_hash_deploy_2026_10_28.py`

Soubor má 96 řádků (SHA-256 obsahu v LF `5ade6432102a224e3d71500684906e051d9576ea8f0059d7d6079702e0df23d4`). Přidal ho commit `0df8e7b01` (28. 10. 2026) a od té doby se nezměnil. Modul hlídá, že nasazovací skripty backendu (`scripts/deploy-backend.ps1`) a dohledu (`admin-dashboard/deploy-dashboard.ps1`) porovnávají commit počítače a serveru podle plného hashe. Zkrácený hash nemá pevnou délku, takže tentýž commit mohl na počítači a na serveru vyjít různě dlouhý a nasazení se zastavilo; prázdný hash na počítači má nasazení zastavit. Konstanty: `_REPO`, `_SKRIPTY` (dva skripty) a `_LOCAL_PLNY` (očekávaný řádek, který načte plný hash na počítači). Definic: 5, z toho 1 vnořená; testů 2; pevně daných případů 4.

<a id="symbol-9caa01241760076e"></a>
### `_text`

**ID:** `SYMBOL-9caa01241760076e` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_plny_hash_deploy_2026_10_28.py:29–30`

```python
def _text(p: Path) -> str:
```

**Účel:** Přečte skript v UTF-8.

**Vstupy:** `p`: cesta.

**Výstup:** Text skriptu.

**Postup:** Vrátí `p.read_text(encoding="utf-8")`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící soubor vyhodí `FileNotFoundError`.

**Volající a návaznosti:** `test_porovnava_plny_hash_2026_10_28` a `_blok`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-54690925375bc848"></a>
### `test_porovnava_plny_hash_2026_10_28`

**ID:** `SYMBOL-54690925375bc848` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_plny_hash_deploy_2026_10_28.py:34–44`

```python
def test_porovnava_plny_hash_2026_10_28(skript):
```

**Dekorátory:** `@pytest.mark.parametrize("skript", _SKRIPTY, ids=lambda p: p.name)`

**Účel:** Hlídá, že nasazovací skript porovnává commit počítače a serveru podle plného hashe.

**Vstupy:** `skript`: jeden z `_SKRIPTY`; 2 případy. Jména případů jsou jména skriptů (anonymní funkce `ids=lambda p: p.name` je součástí této karty).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Text musí obsahovat `_LOCAL_PLNY` (načtení plného hashe na počítači); za ním kontrolu tvaru `'^[0-9a-f]{40}$'` a za ní `$ocekavany = if ($Force)`. Musí mít řádek `$ocekavany = if ($Force) { '' } else { $LocalHeadPlny }`, ve vzdálené části `SRVHEAD_PLNY="$(git rev-parse HEAD)"` a `[ "$SRVHEAD_PLNY" != "%%OCEKAVANY%%" ]`; porovnání zkráceného `[ "$SRVHEAD" != "%%OCEKAVANY%%" ]` tam být nesmí.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, 2 případy.

<a id="symbol-0a18aa346dad859f"></a>
### `_blok`

**ID:** `SYMBOL-0a18aa346dad859f` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_plny_hash_deploy_2026_10_28.py:47–52`

```python
def _blok(skript: Path) -> str:
```

**Účel:** Vyřízne ze skriptu blok bashe, který na serveru porovná commit.

**Vstupy:** `skript`: cesta ke skriptu.

**Výstup:** Text bloku s konci řádků LF a koncovým LF.

**Postup:** Vezme text od `SRVHEAD="$(git rev-parse --short HEAD)"` po první následující konec řádku s `fi` (včetně), převede CRLF na LF (na server jde šablona jako LF) a přidá koncový LF.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Bez začátku nebo `fi` vyhodí `ValueError`.

**Volající a návaznosti:** Vnořená funkce `spust`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-c0b45bce82d2e284"></a>
### `test_bash_blok_stejny_commit_projde_jiny_zastavi_2026_10_28`

**ID:** `SYMBOL-c0b45bce82d2e284` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_plny_hash_deploy_2026_10_28.py:56–96`

```python
def test_bash_blok_stejny_commit_projde_jiny_zastavi_2026_10_28(skript, tmp_path):
```

**Dekorátory:** `@pytest.mark.parametrize("skript", _SKRIPTY, ids=lambda p: p.name)`

**Účel:** Hlídá, že blok porovnání projde u téhož commitu a zastaví u jiného, i když se délka zkráceného hashe liší.

**Vstupy:** `skript`: jeden z `_SKRIPTY`; fixtura `tmp_path`; 2 případy. Jména případů jsou jména skriptů (anonymní funkce `ids=lambda p: p.name` je součástí této karty).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Bez bashe nebo gitu se přeskočí. V dočasné složce založí repozitář s jedním commitem (vymyšlené jméno a e-mail autora jen v proměnných prostředí), přečte plný hash a ověří jeho tvar. Pro běh bloku nastaví přes proměnné `GIT_CONFIG_*` délku zkráceného hashe 12 znaků (jinou než výchozí). Vnořená `spust` musí s plným hashem skončit kódem 0 a s hashem ze 40 znaků `f` kódem 90 a výpisem `@@CHYBA@@`.

**Vedlejší účinky:** Založení dočasného repozitáře a commit jen v dočasné složce; podprocesy git a bash.

**Chyby a meze:** Bez bashe nebo gitu přeskočí `pytest.skip`. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, 2 případy.

<a id="symbol-1b02c2c3fa3b5c0a"></a>
### `test_bash_blok_stejny_commit_projde_jiny_zastavi_2026_10_28.spust`

**ID:** `SYMBOL-1b02c2c3fa3b5c0a` · **Druh:** vnořená funkce · **Zdroj:** `scripts/tests/test_plny_hash_deploy_2026_10_28.py:81–90`

```python
def spust(ocekavany: str):
```

**Účel:** Pustí blok porovnání s dosazeným očekávaným hashem.

**Vstupy:** `ocekavany`: hash dosazený za `%%OCEKAVANY%%`.

**Výstup:** Objekt `subprocess.CompletedProcess` s výstupy jako textem.

**Postup:** Blok z `_blok(skript)` s dosazeným hashem pošle jako bajty UTF-8 na standardní vstup `bash -s` v dočasném repozitáři s prostředím `env_abbrev`; výstupy dekóduje jako UTF-8 (chybné bajty nahradí). Podle komentářů jde skript přes standardní vstup, protože cesta k souboru by v Git Bash pro Windows ztratila zpětná lomítka, a jako bajty, aby se z LF nestal CRLF.

**Vedlejší účinky:** Podproces bash.

**Chyby a meze:** Časový limit nemá.

**Volající a návaznosti:** Jen rodičovský test (uzávěr nad `skript`, `bash`, `repo` a `env_abbrev`).

**Čas a životní cyklus:** Vnořená funkce; vzniká při každém běhu rodičovského testu.

## Soubor `scripts/tests/test_r3_2_redeploy_tvar_dashboard_env_2026_11_03.py`

Soubor má 105 řádků (SHA-256 obsahu v LF `b8ea365f5b8ff809902db50edc4f9060fac2534ae4f7e3ed91e94fda22b33f94`). Přidal ho commit `49226f506` (3. 11. 2026) a od té doby se nezměnil. Modul hlídá tvarovou kontrolu `dash_env_tvar` (blok `# >>> R3-2` až `# <<< R3-2`) v `admin-dashboard/deploy/redeploy.sh`: dohled porovnává hlavičku `Host` bez portu a malými písmeny s povolenými hosty a `Origin` doslova s povolenými originy, takže špatný tvar `dashboard.env` by rozbil přihlášení až po nasazení. Kontrola běží v kroku 1/5 před sestavením obrazu a při chybě zastaví s názvem klíče bez hodnoty. Testy funkci vyříznou a pustí v bashi nad vymyšlenými hodnotami. Konstanty: `_SH` (cesta) a `_OK` (tři vymyšlené hodnoty v pořádku se zástupnými doménami). Definic: 7; testů 3; pevně daných případů 14.

<a id="symbol-548f84ee36f02032"></a>
### `_kod`

**ID:** `SYMBOL-548f84ee36f02032` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r3_2_redeploy_tvar_dashboard_env_2026_11_03.py:30–31`

```python
def _kod() -> str:
```

**Účel:** Přečte `admin-dashboard/deploy/redeploy.sh` v UTF-8.

**Vstupy:** Bez parametrů.

**Výstup:** Text skriptu.

**Postup:** Vrátí `_SH.read_text(encoding="utf-8")`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící soubor vyhodí `FileNotFoundError`.

**Volající a návaznosti:** `_blok` a `test_volani_v_kroku_1_pred_buildem_2026_11_03`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-998c961d111f490d"></a>
### `_blok`

**ID:** `SYMBOL-998c961d111f490d` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r3_2_redeploy_tvar_dashboard_env_2026_11_03.py:34–38`

```python
def _blok() -> str:
```

**Účel:** Vyřízne ze skriptu blok R3-2 s funkcí `dash_env_tvar`.

**Vstupy:** Bez parametrů.

**Výstup:** Text bloku včetně obou značek.

**Postup:** Regulárním výrazem (víceřádkový režim, tečka zahrnuje konec řádku) najde úsek od řádku `# >>> R3-2` po řádek `# <<< R3-2` (do konce tohoto řádku).

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Bez bloku selže assert „v redeploy.sh chybí blok R3-2 (dash_env_tvar)“.

**Volající a návaznosti:** `_spust`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-5739826d582a9825"></a>
### `_bash`

**ID:** `SYMBOL-5739826d582a9825` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r3_2_redeploy_tvar_dashboard_env_2026_11_03.py:41–45`

```python
def _bash() -> str | None:
```

**Účel:** Najde bash na stroji, kde test běží.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta k bashi, nebo `None`.

**Postup:** Zkusí pevnou cestu k `bash.exe` ve výchozí instalaci Gitu pro Windows a výsledek `shutil.which("bash")`; vrátí první cestu, která existuje a neobsahuje `System32`, jinak `None`.

**Vedlejší účinky:** Čtení metadat souborů.

**Chyby a meze:** Bash ze složky `System32` (WSL) se odmítne.

**Volající a návaznosti:** `_spust` a podmínky přeskočení dvou testů.

**Čas a životní cyklus:** Synchronní, bez stavu; volá se už při načtení modulu.

<a id="symbol-63b92d198dbf81e2"></a>
### `test_volani_v_kroku_1_pred_buildem_2026_11_03`

**ID:** `SYMBOL-63b92d198dbf81e2` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r3_2_redeploy_tvar_dashboard_env_2026_11_03.py:48–53`

```python
def test_volani_v_kroku_1_pred_buildem_2026_11_03():
```

**Účel:** Hlídá, že tvarová kontrola běží v kroku 1/5 před sestavením obrazu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Volání `dash_env_tvar "${DASHBOARD_ALLOWED_HOSTS}"` musí ležet mezi `echo "== 1/5 kontrola secretu` a `echo "== 2/5 build image` a začátek bloku R3-2 před krokem 1/5 (funkce definovaná před použitím).

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-1ff68f2834339018"></a>
### `_spust`

**ID:** `SYMBOL-1ff68f2834339018` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r3_2_redeploy_tvar_dashboard_env_2026_11_03.py:56–60`

```python
def _spust(hosts: str, origins: str, url: str, srv: str = "") -> tuple[int, str]:
```

**Účel:** Pustí funkci `dash_env_tvar` se čtyřmi hodnotami.

**Vstupy:** `hosts`, `origins`, `url`: povolení hosté, povolené originy a veřejná adresa dohledu; `srv`: host serveru (výchozí prázdný).

**Výstup:** Dvojice: návratový kód a spojený výstup.

**Postup:** Skript tvoří blok R3-2 a volání `dash_env_tvar "$1" "$2" "$3" "$4"`; hodnoty jdou jako argumenty `bash -c` (limit 60 s).

**Vedlejší účinky:** Podproces bash.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `test_dash_env_tvar_2026_11_03`.

**Čas a životní cyklus:** Synchronní, čeká na konec procesu.

<a id="symbol-cc63e3fb0fa674af"></a>
### `test_dash_env_tvar_2026_11_03`

**ID:** `SYMBOL-cc63e3fb0fa674af` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r3_2_redeploy_tvar_dashboard_env_2026_11_03.py:93–99`

```python
def test_dash_env_tvar_2026_11_03(hosts, origins, url, srv, rc, klic):
```

**Dekorátory:** `@pytest.mark.skipif(_bash() is None, reason="bash na stroji není")` · `@pytest.mark.parametrize(('hosts', 'origins', 'url', 'srv', 'rc', 'klic'), [12 případů], ids=['ok', 'ok-srv', 'ok-mezery-lomitko', 'host-port', 'host-schema', 'host-velka', 'origin-lomitko', 'origin-bez-schematu', 'url-bez-schematu', 'url-host-chybi', 'url-origin-chybi', 'srv-schema'])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá výsledek tvarové kontroly `dashboard.env` pro dobré a špatné tvary.

**Vstupy:** `hosts`, `origins`, `url`, `srv`, `rc`, `klic`; 12 případů: tři v pořádku (i s hostem serveru a s mezerami a koncovým lomítkem adresy) a devět chyb: host s portem, se schématem a s velkými písmeny, origin s lomítkem a bez schématu, adresa dohledu bez schématu, host adresy chybí v povolených, origin adresy chybí (jiný port) a host serveru se schématem. Hodnoty jsou vymyšlené se zástupnými doménami.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Kód z `_spust` musí odpovídat `rc`; při chybě musí výstup obsahovat „STOP“ a název klíče a nesmí obsahovat zástupné domény (hodnoty).

**Vedlejší účinky:** Podproces bash.

**Chyby a meze:** Bez bashe se přeskočí (dekorátor `skipif`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, 12 případů.

<a id="symbol-5395dc0dcec0d3fe"></a>
### `test_redeploy_syntaxe_2026_11_03`

**ID:** `SYMBOL-5395dc0dcec0d3fe` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r3_2_redeploy_tvar_dashboard_env_2026_11_03.py:103–105`

```python
def test_redeploy_syntaxe_2026_11_03():
```

**Dekorátory:** `@pytest.mark.skipif(_bash() is None, reason="bash na stroji není")`

**Účel:** Hlídá, že skript je syntakticky platný bash.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pustí `bash -n` nad skriptem (jen kontrola syntaxe, skript se nevykoná) s časovým limitem 60 s; návratový kód musí být 0, jinak assert vypíše chybový výstup.

**Vedlejší účinky:** Podproces bash.

**Chyby a meze:** Bez bashe se přeskočí (dekorátor `skipif`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_r3_6_nginx_verify_email_log_2026_11_03.py`

Soubor má 78 řádků (SHA-256 obsahu v LF `0ba56f90b6a55a1f455f505a2caf48066d7ab11115c02ffe8c00678db857bd2b`). Přidal ho commit `49226f506` (3. 11. 2026) a od té doby se nezměnil. Modul hlídá, že produkční nginx (`nginx/nginx.conf`) neloguje jednorázový token z odkazu na ověření e-mailu: má vlastní blok `location = /api/v1/auth/verify-email` s redigovaným formátem `glucobite_verify_redacted` a se stejným nastavením proxy jako `location /api/`. Test jen čte soubor; nginx se nespouští. Konstanty: `_CONF` (cesta) a `_ZAKAZANE` (proměnné nginx, které formát nesmí obsahovat: `$request`, `$request_uri`, `$args`, `$uri`, `$query_string`, `$http_referer` a `$arg_`). Definic: 7; testů 3; pevně daných případů 3.

<a id="symbol-dd729e485c4bcb10"></a>
### `_text`

**ID:** `SYMBOL-dd729e485c4bcb10` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r3_6_nginx_verify_email_log_2026_11_03.py:27–28`

```python
def _text() -> str:
```

**Účel:** Přečte `nginx/nginx.conf` v UTF-8.

**Vstupy:** Bez parametrů.

**Výstup:** Text konfigurace.

**Postup:** Vrátí `_CONF.read_text(encoding="utf-8")`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící soubor vyhodí `FileNotFoundError`.

**Volající a návaznosti:** `_blok` a `test_format_verify_je_redigovany_2026_11_03`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-0d454ee507602813"></a>
### `_bez_komentaru`

**ID:** `SYMBOL-0d454ee507602813` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r3_6_nginx_verify_email_log_2026_11_03.py:31–32`

```python
def _bez_komentaru(t: str) -> str:
```

**Účel:** Odstraní z konfigurace nginx komentáře.

**Vstupy:** `t`: text konfigurace.

**Výstup:** Text bez komentářů (počet řádků zůstane).

**Postup:** Řádek, který po odsazení začíná `#`, nahradí prázdným; u ostatních odřízne vše od prvního `#`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Znak `#` uvnitř hodnoty se odřízne také.

**Volající a návaznosti:** `_blok` a `test_format_verify_je_redigovany_2026_11_03`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-984878b232e28743"></a>
### `_blok`

**ID:** `SYMBOL-984878b232e28743` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r3_6_nginx_verify_email_log_2026_11_03.py:35–48`

```python
def _blok(hlavicka: str) -> str:
```

**Účel:** Vrátí tělo bloku produkční konfigurace nginx podle hlavičky.

**Vstupy:** `hlavicka`: začátek bloku.

**Výstup:** Text těla bloku.

**Postup:** Najde hlavičku v textu bez komentářů (bez nálezu selže assert, že hlavička chybí), od první `{` za ní počítá hloubku složených závorek a vrátí text mezi otevírací a odpovídající uzavírací závorkou.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Neuzavřený blok vyhodí `AssertionError`.

**Volající a návaznosti:** Testy bloku ověření e-mailu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-28bcd71015c3e4d1"></a>
### `_direktivy`

**ID:** `SYMBOL-28bcd71015c3e4d1` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r3_6_nginx_verify_email_log_2026_11_03.py:51–52`

```python
def _direktivy(blok: str) -> list[str]:
```

**Účel:** Rozdělí tělo bloku na direktivy.

**Vstupy:** `blok`: text těla bloku.

**Výstup:** Seznam direktiv jako jednořádkových textů.

**Postup:** Složené závorky nahradí středníky, text rozdělí podle `;`, části ořízne a vícenásobné bílé znaky sloučí do jedné mezery; prázdné části vynechá.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Středník uvnitř hodnoty v uvozovkách direktivu rozdělí.

**Volající a návaznosti:** Testy bloku ověření e-mailu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-f096de27bc07ad40"></a>
### `test_format_verify_je_redigovany_2026_11_03`

**ID:** `SYMBOL-f096de27bc07ad40` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r3_6_nginx_verify_email_log_2026_11_03.py:55–63`

```python
def test_format_verify_je_redigovany_2026_11_03():
```

**Účel:** Hlídá, že formát logu ověření e-mailu neobsahuje dotaz s tokenem.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V textu bez komentářů musí být `log_format glucobite_verify_redacted`; jeho text do středníku nesmí obsahovat žádnou položku `_ZAKAZANE` a musí obsahovat `/api/v1/auth/verify-email?[REDACTED]`, `$status` a `$remote_addr`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-c1e7e1f3b6f19a12"></a>
### `test_location_verify_email_loguje_redigovane_2026_11_03`

**ID:** `SYMBOL-c1e7e1f3b6f19a12` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r3_6_nginx_verify_email_log_2026_11_03.py:66–68`

```python
def test_location_verify_email_loguje_redigovane_2026_11_03():
```

**Účel:** Hlídá, že blok ověření e-mailu loguje redigovaným formátem.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Direktivy bloku `location = /api/v1/auth/verify-email` spojené mezerou musí obsahovat `access_log /var/log/nginx/access.log glucobite_verify_redacted`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-f8a32a5a6c7c6f53"></a>
### `test_location_verify_email_ma_vse_z_api_2026_11_03`

**ID:** `SYMBOL-f8a32a5a6c7c6f53` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r3_6_nginx_verify_email_log_2026_11_03.py:71–78`

```python
def test_location_verify_email_ma_vse_z_api_2026_11_03():
```

**Účel:** Hlídá, že blok ověření e-mailu má všechny direktivy bloku API a posílá na backend.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Každá direktiva bloku `location /api/ {` musí být i v bloku ověření e-mailu (chybějící vypíše) a ten musí obsahovat `proxy_pass http://glucobite:8765` (jinak by odkaz z e-mailu vracel 404).

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_r9_2_umask_zpet_077_po_git_pull_2026_11_10.py`

Soubor má 116 řádků (SHA-256 obsahu v LF `827f845ce07aec04e3b7a03179421388524cc0fbcc51820ba506dd974aa2ce9a`). Přidal ho commit `07d09788b` (10. 11. 2026) a od té doby se nezměnil. Modul hlídá práva souborů při nasazení backendu: vzdálená šablona `scripts/deploy-backend.ps1` nastaví `umask 022` jen kolem `git pull` (kód má být čitelný pro dohled) a hned potom vrátí `umask 077`, takže záloha databáze před nasazením vznikne s právy 600; `scripts/backup.sh` má vlastní `umask 077`, protože cron má 022. Poslední test pustí úsek šablony v izolovaném kontejneru Dockeru bez sítě nad vymyšlenými soubory; bez Dockeru nebo obrazu se přeskočí. Konstanty: cesty `_KOREN`, `_DEPLOY_BE` a `_BACKUP` a `_OBRAZ` (obraz `node:24.15.0-bookworm`). Definic: 8; testů 4; pevně daných případů 4.

<a id="symbol-550302b70d09adfe"></a>
### `_sablona`

**ID:** `SYMBOL-550302b70d09adfe` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r9_2_umask_zpet_077_po_git_pull_2026_11_10.py:30–33`

```python
def _sablona() -> str:
```

**Účel:** Vrátí vzdálenou šablonu skriptu nasazení backendu.

**Vstupy:** Bez parametrů.

**Výstup:** Text šablony s konci řádků LF.

**Postup:** Přečte `scripts/deploy-backend.ps1` jako ASCII, převede CRLF na LF a vezme text od `$sablona = @'` po první následující řádek `'@` (konec here-stringu).

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Ne-ASCII bajt vyhodí `UnicodeDecodeError`; chybějící značka `ValueError`.

**Volající a návaznosti:** `_git_pull_usek` a `test_zaloha_pred_nasazenim_bezi_pod_umask_077_2026_11_10`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-cf3b8375538a86c2"></a>
### `_git_pull_usek`

**ID:** `SYMBOL-cf3b8375538a86c2` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r9_2_umask_zpet_077_po_git_pull_2026_11_10.py:36–38`

```python
def _git_pull_usek() -> str:
```

**Účel:** Vrátí úsek šablony kolem `git pull`.

**Vstupy:** Bez parametrů.

**Výstup:** Text úseku.

**Postup:** Ze `_sablona()` vezme text od `echo '@@KROK@@ git pull'` po `SRVHEAD="$(git rev-parse --short HEAD)"` (bez něj).

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící značka vyhodí `ValueError`.

**Volající a návaznosti:** `test_po_git_pull_a_chmod_je_umask_zpet_077_2026_11_10` a `test_simulace_kod_644_zaloha_600_2026_11_10`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-c19663d4b8a16261"></a>
### `_umasky`

**ID:** `SYMBOL-c19663d4b8a16261` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r9_2_umask_zpet_077_po_git_pull_2026_11_10.py:41–42`

```python
def _umasky(text: str) -> list[tuple[int, str]]:
```

**Účel:** Najde v textu řádky `umask` s trojmístnou hodnotou.

**Vstupy:** `text`: text skriptu.

**Výstup:** Seznam dvojic (pozice začátku shody v textu, hodnota).

**Postup:** Regulárním výrazem ve víceřádkovém režimu najde řádky, které obsahují jen `umask` a tři číslice (s bílými znaky okolo).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Pozice je začátek řádku, kde shoda začíná; úvodní bílé znaky vzoru mohou zahrnout i prázdné řádky před `umask`.

**Volající a návaznosti:** Dva statické testy modulu: `test_po_git_pull_a_chmod_je_umask_zpet_077_2026_11_10` a `test_zaloha_pred_nasazenim_bezi_pod_umask_077_2026_11_10`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-821f00b9278e67ae"></a>
### `test_po_git_pull_a_chmod_je_umask_zpet_077_2026_11_10`

**ID:** `SYMBOL-821f00b9278e67ae` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r9_2_umask_zpet_077_po_git_pull_2026_11_10.py:45–50`

```python
def test_po_git_pull_a_chmod_je_umask_zpet_077_2026_11_10():
```

**Účel:** Hlídá, že po `git pull` a `chmod go+r` se `umask` vrátí na 077.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V úseku z `_git_pull_usek` musí za `chmod go+r` být aspoň jeden řádek `umask` a poslední z nich musí mít hodnotu 077. `umask 022` musí ležet před řádkem `git pull` a ten před tímto posledním `umask`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-50780264c3a03fca"></a>
### `test_zaloha_pred_nasazenim_bezi_pod_umask_077_2026_11_10`

**ID:** `SYMBOL-50780264c3a03fca` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r9_2_umask_zpet_077_po_git_pull_2026_11_10.py:53–57`

```python
def test_zaloha_pred_nasazenim_bezi_pod_umask_077_2026_11_10():
```

**Účel:** Hlídá, že záloha databáze před nasazením vzniká pod `umask 077`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V celé šabloně musí mít poslední řádek `umask` před značkou `%%ZALOHA%%` hodnotu 077.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-c394f4b8aa3e1248"></a>
### `test_backup_sh_ma_umask_077_pred_prvnim_souborem_2026_11_10`

**ID:** `SYMBOL-c394f4b8aa3e1248` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r9_2_umask_zpet_077_po_git_pull_2026_11_10.py:60–69`

```python
def test_backup_sh_ma_umask_077_pred_prvnim_souborem_2026_11_10():
```

**Účel:** Hlídá, že `scripts/backup.sh` má vlastní `umask 077` před prvním vytvořeným souborem.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V textu skriptu bez řádků komentářů musí být řádek `umask 077` a ten musí ležet před prvním `mkdir`, `pg_dump`, `tar` a zápisem `>> "$LOG"`, pokud se ve skriptu vyskytují.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící vzor se nekontroluje. Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-927161be1cd06dbc"></a>
### `_docker_ok`

**ID:** `SYMBOL-927161be1cd06dbc` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r9_2_umask_zpet_077_po_git_pull_2026_11_10.py:72–76`

```python
def _docker_ok() -> bool:
```

**Účel:** Zjistí, zda je k dispozici Docker se staženým obrazem `_OBRAZ`.

**Vstupy:** Bez parametrů.

**Výstup:** `True`, nebo `False`.

**Postup:** Bez `docker` v `PATH` vrátí `False`; jinak pustí `docker image inspect <obraz>` s limitem 60 s a vrátí, zda skončil kódem 0.

**Vedlejší účinky:** Podproces docker (jen dotaz na místní obraz, nic se nestahuje).

**Chyby a meze:** Překročení limitu vyhodí `TimeoutExpired` už při načtení modulu.

**Volající a návaznosti:** Podmínka přeskočení `test_simulace_kod_644_zaloha_600_2026_11_10`.

**Čas a životní cyklus:** Volá se při načtení modulu (dekorátor `skipif`).

<a id="symbol-75820d07ba00d251"></a>
### `test_simulace_kod_644_zaloha_600_2026_11_10`

**ID:** `SYMBOL-75820d07ba00d251` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r9_2_umask_zpet_077_po_git_pull_2026_11_10.py:80–116`

```python
def test_simulace_kod_644_zaloha_600_2026_11_10(tmp_path):
```

**Dekorátory:** `@pytest.mark.skipif(not _docker_ok(), reason=f"docker / obraz {_OBRAZ} na stroji není")`

**Účel:** V izolovaném kontejneru ověří práva: nový soubor kódu po `git pull` 644, záloha 600.

**Vstupy:** Fixtura `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Do dočasné složky zapíše úsek z `_git_pull_usek` (`usek.sh`) a scénář `scenar.sh`: s `umask 022` založí holý repozitář, pracovní klon a klon „serveru“, do pracovního klonu přidá druhý commit s novým souborem dohledu, pak v klonu serveru v podřízeném bashi s `umask 077` provede úsek (git pull) a vytvoří vymyšlenou zálohu `backups/pred-nasazenim.sql.gz`; vypíše práva obou souborů. Kontejner pustí `docker run --rm` s náhodným jménem `glucobite-zkusebna-r9-2-umask-<8 znaků>`, `--network none`, uživatelem `1000:1000` a dočasnou složkou připojenou jako `/w` (limit 300 s). Kód kontejneru i úseku musí být 0, nový soubor kódu musí mít práva 644 a záloha 600.

**Vedlejší účinky:** Zápis souborů do dočasné složky; kontejner Dockeru bez sítě, po skončení se smaže.

**Chyby a meze:** Bez Dockeru nebo obrazu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.
