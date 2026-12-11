# Testy skriptů: stěhování serveru, pojistky rozbalení a secrety dohledu

[Reference](../README.md) · [Skripty Python nástroje stěhování](../provoz/deploy-stehovani.md) · [Pomocník vlastního serveru a obsah složky `deploy/`](../provoz/deploy-glucobite.md) · [Obnova serveru](../../provoz/obnova.md)

Šest testových modulů ve složce `scripts/tests/` hlídá nástroj na stěhování serveru ve složce `deploy/stehovani/`: balení starého serveru (`zabal.sh`), rozbalení na novém (`rozbal.sh`), kontrolu po stěhování (`over.sh`), společnou část (`spolecne.sh`) a pomocníka v Pythonu (`pomocnik.py`). Kontrolují zákaz produkčního skriptu obnovy, heslo balíku mimo příkazovou řádku, šifrování a zkušební rozšifrování balíku, pojistné výpisy databáze před jejím přepsáním, upozornění na nešifrované pojistky a místo, kam se vybalí secrety dohledu. Většina testů čte skripty jako text. Testy funkcí `semver_ge`, `dohled_dir_z_mista`, `dohled_misto_z_cesty` a výběru složky secretů načtou `spolecne.sh` v bashi nad dočasnými složkami; bez bashe se přeskočí. Testy pomocníka ho pouštějí nad vymyšleným textem `.env`. Docker, server ani skutečný `.env` testy nepoužívají.

**Platnost:** Testový kód repozitáře; testy nejsou součástí APK, serveru ani aplikací hodinek. Hlídané soubory nástroje stěhování (`deploy/stehovani/`), návod `docs/self-host/NAVOD-STEHOVANI-SERVERU.md` a zkušební sestava `zkusebna/stehovani/` jsou na HEAD `60cfb7572` shodné s revizí `1dae80729`, ze které byl 18. 11. 2026 nasazen backend 1.56.0. Skripty stěhování ale běží z klonu repozitáře na hostiteli, ne z obrazu backendu, takže nasazení backendu o jejich verzi na konkrétním serveru nic nedokládá.

Stránka popisuje 33 definic šesti modulů s 34 případy testů. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu a spuštění; hranice definic určil modul `ast` nad textem souboru, křížově ověřené odsazením. Soubory nemají vnořené ani anonymní funkce. Konstanty modulů samostatnou identitu nemají a popisuje je úvod oddílu souboru. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`).

## Soubor `scripts/tests/test_stehovani_serveru_2026_11_04.py`

Soubor má 173 řádků (SHA-256 obsahu v LF `267fe6b30f69a3dcd43c315e68a77dc1efa45ffaf5211cf550630d934284dfa9`). Přidal ho commit `2217c0396` (3. 11. 2026) a od té doby se nezměnil. Statický modul nástroje stěhování z 3. 11. 2026. Podle docstringu běží bez Dockeru (u auditora i v CI); plnou zkoušku se dvěma servery dělá skript zkušební sestavy. Konstanty modulu (cesty k repozitáři, nástroji a zkušební sestavě, seznam čtyř shellových skriptů, dvě části jména a adresy produkčního hostitele a vymyšlený text `.env` pro pomocníka) samostatnou identitu nemají; hodnoty hostitele a hesla se zde neuvádějí. Definic: 18, z toho 14 testů; testy celkem: 20 případů.

<a id="symbol-81f208785976220e"></a>
### `_txt`

**ID:** `SYMBOL-81f208785976220e` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_stehovani_serveru_2026_11_04.py:25–26`

```python
def _txt(p: Path) -> str:
```

**Účel:** Přečte textový soubor v UTF-8.

**Vstupy:** `p`: cesta k souboru.

**Výstup:** Text souboru.

**Postup:** Vrátí `p.read_text(encoding="utf-8")`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící soubor vyhodí `FileNotFoundError`; test pak selže, nepřeskočí se.

**Volající a návaznosti:** `_kod` a statické testy modulu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-6088f3a78b954be9"></a>
### `_kod`

**ID:** `SYMBOL-6088f3a78b954be9` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_stehovani_serveru_2026_11_04.py:29–31`

```python
def _kod(p: Path) -> list[str]:
```

**Účel:** Vrátí vykonávané řádky skriptu bez prázdných řádků a komentářů.

**Vstupy:** `p`: cesta ke skriptu shellu.

**Výstup:** Seznam řádků.

**Postup:** Rozdělí text z `_txt` na řádky a ponechá ty, které nejsou prázdné a po odsazení nezačínají `#`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Komentář za kódem na témže řádku zůstane součástí řádku.

**Volající a návaznosti:** `test_nikdy_restore_sh_2026_11_04` a `test_heslo_nikdy_na_prikazove_radce_2026_11_04`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-b9df8ca7e021a82d"></a>
### `test_nastroj_existuje_2026_11_04`

**ID:** `SYMBOL-b9df8ca7e021a82d` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_stehovani_serveru_2026_11_04.py:34–36`

```python
def test_nastroj_existuje_2026_11_04():
```

**Účel:** Hlídá, že nástroj stěhování má všechny své soubory.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Ve složce `deploy/stehovani/` musí být soubory `spolecne.sh`, `zabal.sh`, `rozbal.sh`, `over.sh`, `pomocnik.py`, `over_sifrovani.py` a `README.md`.

**Vedlejší účinky:** Čtení metadat souborů.

**Chyby a meze:** Kontroluje jen existenci. Novější skripty složky (`zaloha.sh`, `obnov_ze_zalohy.sh`) seznam neobsahuje. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-8d95d63d4b34b38e"></a>
### `test_prisny_rezim_bash_2026_11_04`

**ID:** `SYMBOL-8d95d63d4b34b38e` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_stehovani_serveru_2026_11_04.py:39–43`

```python
def test_prisny_rezim_bash_2026_11_04():
```

**Účel:** Hlídá přísný režim shellu a omezená práva nových souborů ve společné části nástroje.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `spolecne.sh` musí obsahovat `set -euo pipefail` a `umask 077`; `zabal.sh`, `rozbal.sh` i `over.sh` musí odkazovat na `spolecne.sh"` (načtení společné části).

**Vedlejší účinky:** Čtení souborů.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-ce9112e10fb6f522"></a>
### `test_nikdy_restore_sh_2026_11_04`

**ID:** `SYMBOL-ce9112e10fb6f522` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_stehovani_serveru_2026_11_04.py:46–50`

```python
def test_nikdy_restore_sh_2026_11_04():
```

**Účel:** Hlídá, že žádný skript stěhování nevolá produkční skript obnovy `restore.sh`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Ve vykonávaných řádcích (`_kod`) čtyř shellových skriptů nesmí být text `restore.sh`; chybová zpráva uvádí skript a řádek.

**Vedlejší účinky:** Čtení souborů.

**Chyby a meze:** Komentáře se nekontrolují, takže zmínka v komentáři test neshodí. Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-d47fe220be49f58e"></a>
### `test_heslo_nikdy_na_prikazove_radce_2026_11_04`

**ID:** `SYMBOL-d47fe220be49f58e` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_stehovani_serveru_2026_11_04.py:53–61`

```python
def test_heslo_nikdy_na_prikazove_radce_2026_11_04():
```

**Účel:** Hlídá, že heslo balíku nikdy nejde na příkazovou řádku gpg.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `spolecne.sh` musí předávat heslo přes `--passphrase-fd 3` a číst ho příkazem `read -rs GB_HESLO` (bez zobrazení). Ve vykonávaných řádcích čtyř skriptů nesmí být `--passphrase` následované mezerou nebo `=` ani `--passphrase-file`.

**Vedlejší účinky:** Čtení souborů.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-9cd46247d0213030"></a>
### `test_sifrovani_aes256_a_zkusebni_rozsifrovani_2026_11_04`

**ID:** `SYMBOL-9cd46247d0213030` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_stehovani_serveru_2026_11_04.py:64–69`

```python
def test_sifrovani_aes256_a_zkusebni_rozsifrovani_2026_11_04():
```

**Účel:** Hlídá šifrování balíku a jeho zkušební rozšifrování při balení.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `spolecne.sh` musí obsahovat `--symmetric --cipher-algo AES256`. `zabal.sh` musí volat `gpg_zasifruj` i `gpg_rozsifruj` (balík se po zašifrování zkusmo rozšifruje) a obsahovat `pg_dump` a `-Fc` (výpis databáze ve vlastním formátu).

**Vedlejší účinky:** Čtení souborů.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-b8ee7b09003dd493"></a>
### `test_manifest_o_klicich_jen_ano_ne_2026_11_04`

**ID:** `SYMBOL-b8ee7b09003dd493` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_stehovani_serveru_2026_11_04.py:72–82`

```python
def test_manifest_o_klicich_jen_ano_ne_2026_11_04():
```

**Účel:** Hlídá, že manifest balíku o šifrovacích klíčích říká jen „ano“ nebo „ne“, nikdy hodnotu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `zabal.sh` musí zapisovat řádky `klic.<klíč>=` výsledkem funkce `env_ma_klic`. Tělo funkce `env_ma_klic` v `spolecne.sh` (od `env_ma_klic() {` po první řádek `}`) musí obsahovat `echo ano` a `echo ne` a nesmí obsahovat `cut` ani `sed`. `spolecne.sh` musí jmenovat `CREDENTIALS_ENCRYPTION_KEY`, `GARMIN_ENCRYPTION_KEY` a `DATA_ENCRYPTION_KEY`.

**Vedlejší účinky:** Čtení souborů.

**Chyby a meze:** Zákaz `cut` a `sed` je jen nepřímá pojistka proti vrácení hodnoty. Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-266b7cc9e98230a2"></a>
### `test_rozbal_odmitne_starsi_kod_a_neprazdnou_db_2026_11_04`

**ID:** `SYMBOL-266b7cc9e98230a2` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_stehovani_serveru_2026_11_04.py:85–93`

```python
def test_rozbal_odmitne_starsi_kod_a_neprazdnou_db_2026_11_04():
```

**Účel:** Hlídá základní pojistky rozbalení na novém serveru.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `rozbal.sh` musí porovnávat verze voláním `semver_ge "$CIL_VERZE" "$ZDROJ_VERZE"`, zastavit se s kódem 10 hláškou se slovy „STARSI kod“ a hláškou „NENI prazdna“, znát volbu `--prepsat-db`, ověřovat kontrolní součty (`sha256sum -c`), spouštět migrace (`alembic` a `upgrade head`) a před přepsáním dělat pojistný výpis `pred-stehovanim-$TS.dump`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-f2ca9e0fcd8029dc"></a>
### `test_over_kontroluje_vse_pozadovane_2026_11_04`

**ID:** `SYMBOL-f2ca9e0fcd8029dc` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_stehovani_serveru_2026_11_04.py:96–102`

```python
def test_over_kontroluje_vse_pozadovane_2026_11_04():
```

**Účel:** Hlídá, že kontrola po stěhování ověřuje všechna požadovaná místa.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `over.sh` musí obsahovat cesty `/api/health/live`, `/api/v1/auth/login`, `/api/v1/alerts/proactive`, `/api/v1/glucose/readings/` a `/api/v1/notifications/log`, odkaz na `over_sifrovani.py` a proměnnou `GB_KLICOVE_TABULKY`. Přístupový token se předává jen hlavičkou ze standardního vstupu (`curl_in -H @-`).

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-9a74f298bab12e37"></a>
### `test_zadna_produkcni_adresa_2026_11_04`

**ID:** `SYMBOL-9a74f298bab12e37` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_stehovani_serveru_2026_11_04.py:105–109`

```python
def test_zadna_produkcni_adresa_2026_11_04():
```

**Účel:** Hlídá, že nástroj stěhování ani jeho zkušební sestava neobsahují adresu produkčního serveru autora.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Projde všechny soubory přímo ve složkách `deploy/stehovani/` a `zkusebna/stehovani/` a v jejich textu hledá jméno produkčního hostitele a jeho adresu v místní síti. Obě hodnoty modul skládá ze dvou částí, aby se v testu samém nenašly; tato stránka je neuvádí.

**Vedlejší účinky:** Čtení souborů.

**Chyby a meze:** Podsložky neprochází; soubor, který není v UTF-8, test shodí výjimkou. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-0ad6a76ea501c11b"></a>
### `test_zkusebna_stehovani_izolovana_2026_11_04`

**ID:** `SYMBOL-0ad6a76ea501c11b` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_stehovani_serveru_2026_11_04.py:112–121`

```python
def test_zkusebna_stehovani_izolovana_2026_11_04():
```

**Účel:** Hlídá, že zkušební sestava stěhování ve Zkušebně je oddělená od provozu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `zkusebna/stehovani/docker-compose.stehovani.yml` musí mít síť s `internal: true`, nesmí obsahovat `ports:` ani `container_name` a musí mít právě dva řádky `mem_limit` s hodnotou v MB nebo GB. `zkouska_stehovani.sh` musí pojmenovat projekty `glucobite-zkusebna-st-zdroj` a `glucobite-zkusebna-st-cil` a nesmí odkazovat na provozní `docker/docker-compose.yml`. `zkouska_stehovani.ps1` musí jít dekódovat jako ASCII.

**Vedlejší účinky:** Čtení souborů.

**Chyby a meze:** Ne-ASCII v souboru PowerShellu se projeví výjimkou `UnicodeDecodeError`. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-1db0308be3136737"></a>
### `_pomocnik`

**ID:** `SYMBOL-1db0308be3136737` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_stehovani_serveru_2026_11_04.py:124–126`

```python
def _pomocnik(akce: str, vstup: str) -> subprocess.CompletedProcess:
```

**Účel:** Spustí pomocníka nástroje stěhování s jednou akcí a textem na standardním vstupu.

**Vstupy:** `akce`: jméno akce `pomocnik.py`; `vstup`: text předaný na standardní vstup.

**Výstup:** `subprocess.CompletedProcess` s výstupem jako textem.

**Postup:** Spustí `pomocnik.py` interpretem, který pouští testy (`sys.executable`), s argumentem `akce`; zachytí standardní i chybový výstup v UTF-8.

**Vedlejší účinky:** Spuštění podprocesu Pythonu. Pomocník běží na stroji testu, ne v kontejneru backendu jako při stěhování.

**Chyby a meze:** Návratový kód nekontroluje; to dělají testy.

**Volající a návaznosti:** Tři testy pomocníka.

**Čas a životní cyklus:** Synchronní, čeká na konec procesu.

<a id="symbol-84614c879f9c7f4c"></a>
### `test_pomocnik_identita_bez_hesla_2026_11_04`

**ID:** `SYMBOL-84614c879f9c7f4c` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_stehovani_serveru_2026_11_04.py:132–136`

```python
def test_pomocnik_identita_bez_hesla_2026_11_04():
```

**Účel:** Hlídá, že akce `identita` vypíše údaje připojení k databázi bez hesla.

**Vstupy:** Bez parametrů; vymyšlený text `.env` modulu (`ENV`) s adresou databáze, jejíž heslo obsahuje apostrof a zavináč v kódování URL.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Akce musí skončit kódem 0 a vypsat čtyři hodnoty oddělené tabulátorem: uživatele, hostitele, port a jméno databáze z `DATABASE_URL`. Ve výstupu nesmí být heslo dekódované ani v kódování URL.

**Vedlejší účinky:** Spuštění podprocesu (`_pomocnik`).

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-5b4bd508ca196327"></a>
### `test_pomocnik_heslo_sql_escapuje_2026_11_04`

**ID:** `SYMBOL-5b4bd508ca196327` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_stehovani_serveru_2026_11_04.py:139–142`

```python
def test_pomocnik_heslo_sql_escapuje_2026_11_04():
```

**Účel:** Hlídá, že akce `heslo-sql` sestaví příkaz změny hesla role se správně zdvojeným apostrofem.

**Vstupy:** Bez parametrů; tentýž vymyšlený text `.env`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Akce musí skončit kódem 0 a vypsat právě jeden řádek `ALTER ROLE "<uživatel>" PASSWORD '<heslo>';` s dekódovaným heslem, v němž je apostrof zdvojený.

**Vedlejší účinky:** Spuštění podprocesu (`_pomocnik`).

**Chyby a meze:** Test sám heslo do výstupu pouští; jde o vymyšlenou hodnotu. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-b7b5145e30176013"></a>
### `test_pomocnik_doplni_db_password_jen_kdyz_chybi_2026_11_04`

**ID:** `SYMBOL-b7b5145e30176013` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_stehovani_serveru_2026_11_04.py:145–149`

```python
def test_pomocnik_doplni_db_password_jen_kdyz_chybi_2026_11_04():
```

**Účel:** Hlídá, že akce `doplnit-db-password` doplní `DB_PASSWORD` jen tehdy, když v `.env` chybí.

**Vstupy:** Bez parametrů; tentýž vymyšlený text `.env`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Bez `DB_PASSWORD` musí výstup začínat původním textem a končit řádkem `DB_PASSWORD=` s heslem dekódovaným z `DATABASE_URL`. S existujícím řádkem `DB_PASSWORD` musí být výstup beze změny.

**Vedlejší účinky:** Spuštění dvou podprocesů (`_pomocnik`).

**Chyby a meze:** Návratový kód akce test nekontroluje. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-6f2cae78584c4fb4"></a>
### `_bash`

**ID:** `SYMBOL-6f2cae78584c4fb4` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_stehovani_serveru_2026_11_04.py:152–159`

```python
def _bash() -> str | None:
```

**Účel:** Najde bash, kterým lze pustit funkce `spolecne.sh`.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta k bashi, nebo `None`.

**Postup:** Nejdřív pevná cesta `C:/Program Files/Git/bin/bash.exe`, potom `shutil.which("bash")`, pokud cesta neobsahuje `system32` (spouštěč WSL se nebere).

**Vedlejší účinky:** Čtení metadat souborů.

**Chyby a meze:** Git for Windows nainstalovaný jinam než do výchozí složky se najde jen přes `PATH`.

**Volající a návaznosti:** `test_semver_ge_2026_11_04`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-faa4dfa2683911d7"></a>
### `test_semver_ge_2026_11_04`

**ID:** `SYMBOL-faa4dfa2683911d7` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_stehovani_serveru_2026_11_04.py:167–173`

```python
def test_semver_ge_2026_11_04(a, b, ok):
```

**Dekorátory:** `@pytest.mark.parametrize('a,b,ok', [7 případů])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá porovnání verzí `semver_ge` ze `spolecne.sh`, kterým rozbalení odmítá starší kód.

**Vstupy:** Parametrizace `a`, `b`, `ok`: sedm dvojic verzí (stejné verze, vyšší minor, vyšší patch, vyšší major, nižší minor, nižší patch a dvojice 1.9.0 proti 1.10.0, kde by textové porovnání selhalo).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Bez bashe se přeskočí. Jinak v bashi načte `spolecne.sh` a zavolá `semver_ge a b`; návratový kód 0 musí odpovídat očekávání `ok` (a ≥ b).

**Vedlejší účinky:** Spuštění podprocesu bash; `spolecne.sh` se načte celé.

**Chyby a meze:** Načtení zapne přísný režim shellu; selhání při načtení se projeví nenulovým kódem a u kladných případů selháním testu. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, sedm případů.

## Soubor `scripts/tests/test_dd13_rozbal_pojistka_overena_2026_11_05.py`

Soubor má 20 řádků (SHA-256 obsahu v LF `9a6534c775a3f197deaf88aeaf5a8e26caec0ab94cdb4ce21fa97f09cde17b5d`). Přidal ho commit `fc65c95ae` (5. 11. 2026) a od té doby se nezměnil. Modul z 5. 11. 2026 hlídá ověření pojistného výpisu databáze před smazáním schématu. Konstanta `ST` je cesta k nástroji. Definic: 1, z toho 1 test; testy celkem: 1 případ.

<a id="symbol-f6b39fb49b528eb3"></a>
### `test_dd13_pojistny_dump_overen_pred_drop_2026_11_05`

**ID:** `SYMBOL-f6b39fb49b528eb3` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_dd13_rozbal_pojistka_overena_2026_11_05.py:14–20`

```python
def test_dd13_pojistny_dump_overen_pred_drop_2026_11_05():
```

**Účel:** Hlídá, že rozbalení před smazáním schématu databáze ověří, že pojistný výpis není prázdný a jde přečíst.

**Vstupy:** Bez parametrů; čte `deploy/stehovani/rozbal.sh`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vezme úsek skriptu od prvního `pg_dump -U` po první `DROP SCHEMA IF EXISTS public CASCADE`. Úsek musí obsahovat `[ -s "$POJISTKA" ] || stop` (prázdný soubor zastaví rozbalení) a `pg_restore -l` se vstupem `< "$POJISTKA"` (výpis jde přečíst).

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Bez některého z obou míst vyhodí `str.index` výjimku `ValueError`. Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_k7_19_rozbal_pojistka_neprazdna_2026_11_05.py`

Soubor má 37 řádků (SHA-256 obsahu v LF `0aebd19ad806d7bc613217d5017c6fd38c22a24f95603e45ab89838507737b21`). Přidal ho commit `c6d086d92` (4. 11. 2026) a od té doby se nezměnil. Modul z 4. 11. 2026 hlídá, kdy rozbalení považuje databázi nového serveru za neprázdnou a kdy dělá pojistný výpis. Podle docstringu autor SQL dotaz vyzkoušel na PostgreSQL 15 se třemi tabulkami. Konstanta `R` je cesta ke skriptu. Definic: 3, z toho 2 testy; testy celkem: 2 případy.

<a id="symbol-3af3620b068d2174"></a>
### `_t`

**ID:** `SYMBOL-3af3620b068d2174` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_19_rozbal_pojistka_neprazdna_2026_11_05.py:19–20`

```python
def _t() -> str:
```

**Účel:** Přečte `deploy/stehovani/rozbal.sh` v UTF-8.

**Vstupy:** Bez parametrů.

**Výstup:** Text skriptu.

**Postup:** Vrátí `read_text(encoding="utf-8")` konstanty `R`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící soubor vyhodí `FileNotFoundError`.

**Volající a návaznosti:** Oba testy modulu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-bc1f2489136a5f51"></a>
### `test_neprazdna_je_jakakoli_tabulka_s_radky_2026_11_05`

**ID:** `SYMBOL-bc1f2489136a5f51` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_19_rozbal_pojistka_neprazdna_2026_11_05.py:23–28`

```python
def test_neprazdna_je_jakakoli_tabulka_s_radky_2026_11_05():
```

**Účel:** Hlídá, že rozbalení považuje databázi nového serveru za neprázdnou, když má řádky kterákoli tabulka, ne jen tabulka uživatelů.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Skript nesmí obsahovat `public.users`. Musí počítat řádky každé tabulky dotazem `query_to_xml(format('SELECT count(*) AS c FROM %I.%I'`, vynechat tabulku `alembic_version` a obsahovat podmínku: když je `NEPRAZDNYCH` nenulové a `PREPSAT_DB` je `ne`, na dalším řádku zastaví hláškou „databaze noveho serveru NENI prazdna…“ s kódem 10.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Podmínku hledá regulárním výrazem včetně zalomení řádku; jiné formátování skriptu test shodí, i když chování zůstane. Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-84b941a02f7c1029"></a>
### `test_pojistka_pred_kazdym_drop_2026_11_05`

**ID:** `SYMBOL-84b941a02f7c1029` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_19_rozbal_pojistka_neprazdna_2026_11_05.py:31–37`

```python
def test_pojistka_pred_kazdym_drop_2026_11_05():
```

**Účel:** Hlídá, že pojistný výpis vzniká před každým smazáním schématu, jakmile v databázi je aspoň jedna tabulka.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Blok `if [ "${TABULEK:-0}" != 0 ]; then` musí ležet před `DROP SCHEMA IF EXISTS public CASCADE`. Úsek od něj po první řádek `fi` musí obsahovat `pg_dump` a `chmod 600` a nesmí záviset na `PREPSAT_DB` (pojistka se dělá vždy).

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_k7_21_rozbal_vypis_pojistek_2026_11_05.py`

Soubor má 27 řádků (SHA-256 obsahu v LF `9c9d2bff77b83f2e5cb30dc835431a0b973cef9e3d1ab21b47a1df53a195d6cf`). Přidal ho commit `c30a70071` (4. 11. 2026) a od té doby se nezměnil. Modul z 4. 11. 2026 hlídá, že rozbalení a návod upozorní na nešifrované pojistky (starý `.env` s klíči, výpisy databáze, data a secrety dohledu), které po stěhování zůstanou na disku. Konstanta `REPO` je kořen repozitáře. Definic: 2, z toho 2 testy; testy celkem: 2 případy.

<a id="symbol-f839423321674a49"></a>
### `test_rozbal_vypise_pojistky_pred_koncem_2026_11_05`

**ID:** `SYMBOL-f839423321674a49` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_21_rozbal_vypis_pojistek_2026_11_05.py:15–21`

```python
def test_rozbal_vypise_pojistky_pred_koncem_2026_11_05():
```

**Účel:** Hlídá, že rozbalení na konci upozorní na nešifrované pojistky, které po stěhování zůstaly na disku.

**Vstupy:** Bez parametrů; čte `deploy/stehovani/rozbal.sh`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Varování `varuj "NESIFROVANE pojistky` musí ležet před podmínkou `if [ "$BEZ_STARTU" = ano ]; then`, která následuje za výpisem `ok "alembic upgrade head"`. Skript musí jmenovat čtyři vzory pojistek: starý `.env` backendu, stavovou složku nástroje, `.env` pro compose a složku secretů dohledu, vždy s příponou `pred-stehovanim-*`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-b6a2ac59f524b113"></a>
### `test_navod_uklid_zminuje_pojistky_2026_11_05`

**ID:** `SYMBOL-b6a2ac59f524b113` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_21_rozbal_vypis_pojistek_2026_11_05.py:24–27`

```python
def test_navod_uklid_zminuje_pojistky_2026_11_05():
```

**Účel:** Hlídá, že návod na stěhování serveru v úklidu zmiňuje nešifrované pojistky.

**Vstupy:** Bez parametrů; čte `docs/self-host/NAVOD-STEHOVANI-SERVERU.md`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vezme úsek návodu od „Úklid (až nový server“ po „Když se něco pokazí“; úsek musí obsahovat „nešifrované pojistky“ a `pred-stehovanim-`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Přejmenovaný nadpis úklidu nebo následujícího oddílu test shodí výjimkou `ValueError`. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_dd14_stehovani_misto_dohledu_2026_11_05.py`

Soubor má 66 řádků (SHA-256 obsahu v LF `ae35425f9dbd294bebf9c9ea12f0101f34fd130e7706662f8c4560b1f9d3bc69`). Přidal ho commit `240028b3f` (5. 11. 2026) a od té doby se nezměnil. Modul z 5. 11. 2026 hlídá, že balík nese, odkud secrety dohledu pocházejí, a rozbalení je vybalí na odpovídající místo; dřív je na serveru podle vzoru compose vybalilo do `~/.config`. Konstanta `ST` je cesta k nástroji. Definic: 5, z toho 3 testy; testy celkem: 4 případy.

<a id="symbol-cf23b114ddedf38a"></a>
### `_bash`

**ID:** `SYMBOL-cf23b114ddedf38a` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_dd14_stehovani_misto_dohledu_2026_11_05.py:21–30`

```python
def _bash() -> str:
```

**Účel:** Najde bash pro spuštění funkcí `spolecne.sh`; bez něj test přeskočí.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta k bashi.

**Postup:** Hledá bash z instalace Gitu: od cesty `git` z `shutil.which` jde o dvě složky výš a zkusí `bin/bash.exe` a `usr/bin/bash.exe`. Jinak vezme `shutil.which("bash")`, pokud cesta neobsahuje `system32`. Když nenajde nic, zavolá `pytest.skip("bash na stroji neni")`.

**Vedlejší účinky:** Čtení metadat souborů.

**Chyby a meze:** Přeskočení vyvolá výjimkou `pytest.skip` přímo z pomocné funkce.

**Volající a návaznosti:** `_spolecne`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-1f5767c274ed3696"></a>
### `_spolecne`

**ID:** `SYMBOL-1f5767c274ed3696` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_dd14_stehovani_misto_dohledu_2026_11_05.py:33–44`

```python
def _spolecne(tmp_path, skript: str, zadana: str | None = None) -> str:
```

**Účel:** Načte `spolecne.sh` v bashi nad prázdnou dočasnou domovskou složkou a repozitářem, provede kus skriptu a vrátí poslední řádek výstupu.

**Vstupy:** `tmp_path`: dočasná složka pytest; `skript`: text bashe; `zadana`: volitelná hodnota `GB_DASHBOARD_DIR`.

**Výstup:** Poslední řádek standardního výstupu.

**Postup:** Vytvoří `home/.config` a `repo/deploy`, z prostředí odstraní `GB_DASHBOARD_DIR`, nastaví `HOME` a `GB_ROOT` na dočasné složky a případně `GB_DASHBOARD_DIR` na `zadana`. Spustí `bash -c` s načtením `spolecne.sh` a textem `skript`; návratový kód musí být 0 (jinak assert s koncem chybového výstupu).

**Vedlejší účinky:** Vytvoření složek v dočasné složce testu, spuštění podprocesu bash.

**Chyby a meze:** Proměnné `GB_DOHLED_SECRETS`, `GB_COMPOSE_ENV` a `GB_ENV_FILE`, které `spolecne.sh` při hledání secretů dohledu také čte, z prostředí neodstraní. Prázdný výstup vyhodí `IndexError`.

**Volající a návaznosti:** Tři testy modulu.

**Čas a životní cyklus:** Synchronní, čeká na konec procesu.

<a id="symbol-d58de12ce491e4d4"></a>
### `test_dd14_rozbal_vybali_na_misto_z_manifestu_2026_11_05`

**ID:** `SYMBOL-d58de12ce491e4d4` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_dd14_stehovani_misto_dohledu_2026_11_05.py:49–51`

```python
def test_dd14_rozbal_vybali_na_misto_z_manifestu_2026_11_05(tmp_path, misto, konec):
```

**Dekorátory:** `@pytest.mark.parametrize('misto,konec', [2 případy])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že rozbalení vybalí secrety dohledu na místo, které zapsal manifest balíku, i když tam na novém serveru ještě žádná složka není.

**Vstupy:** Parametrizace `misto`, `konec`: `deploy` → cesta končí `deploy/dohled-secrets`, `konfigurace` → cesta končí `.config/glucobite-dashboard`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Přes `_spolecne` zavolá `dohled_dir_z_mista <místo>` a vypíše `GB_DASHBOARD_DIR`; hodnota musí končit očekávanou cestou.

**Vedlejší účinky:** Viz `_spolecne`.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, dva případy.

<a id="symbol-26ba530394a3f92f"></a>
### `test_dd14_zadana_slozka_ma_prednost_2026_11_05`

**ID:** `SYMBOL-26ba530394a3f92f` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_dd14_stehovani_misto_dohledu_2026_11_05.py:54–56`

```python
def test_dd14_zadana_slozka_ma_prednost_2026_11_05(tmp_path):
```

**Účel:** Hlídá, že ručně zadaná složka secretů dohledu má přednost před místem z manifestu.

**Vstupy:** Bez parametrů; dočasná složka `jinde`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Přes `_spolecne` se zadaným `GB_DASHBOARD_DIR` zavolá `dohled_dir_z_mista deploy`; vypsaná hodnota musí zůstat zadanou složkou.

**Vedlejší účinky:** Viz `_spolecne`.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-e01d89e2d0004d2a"></a>
### `test_dd14_zabal_zapise_misto_2026_11_05`

**ID:** `SYMBOL-e01d89e2d0004d2a` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_dd14_stehovani_misto_dohledu_2026_11_05.py:59–66`

```python
def test_dd14_zabal_zapise_misto_2026_11_05(tmp_path):
```

**Účel:** Hlídá, že balení zapíše do manifestu, odkud secrety dohledu jsou, a rozbalení to přečte dřív, než je vybalí.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Funkce `dohled_misto_z_cesty` musí pro druhou výchozí složku vrátit `deploy`, pro první `konfigurace` a pro jinou cestu `vlastni`. `zabal.sh` musí zapisovat řádek `dohled_misto=` výsledkem této funkce. V `rozbal.sh` musí volání `dohled_dir_z_mista` s hodnotou `dohled_misto` z manifestu ležet před podmínkou `if [ -f "$B/dohled.tar" ]`.

**Vedlejší účinky:** Tři podprocesy bash (`_spolecne`), čtení dvou souborů.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_k7_20_stehovani_secrety_dohledu_2026_11_05.py`

Soubor má 63 řádků (SHA-256 obsahu v LF `9978ec625929de2b9aee2edbaa3638ca02f25221050c23041481a6d521379afe`). Přidal ho commit `4ce4396bb` (4. 11. 2026) a od té doby se nezměnil. Modul z 4. 11. 2026 hlídá, kde nástroj hledá secrety dohledu: dřív jen v `~/.config`, takže u serveru podle vzoru compose se klíč a webhook dohledu potichu ztratily. Konstanta `ST` je cesta k nástroji. Definic: 4, z toho 2 testy; testy celkem: 5 případů.

<a id="symbol-e4eb94935171fc03"></a>
### `_bash`

**ID:** `SYMBOL-e4eb94935171fc03` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_20_stehovani_secrety_dohledu_2026_11_05.py:22–31`

```python
def _bash() -> str:
```

**Účel:** Najde bash pro spuštění bloku ze `spolecne.sh`; bez něj test přeskočí.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta k bashi.

**Postup:** Hledá bash z instalace Gitu: od cesty `git` z `shutil.which` jde o dvě složky výš a zkusí `bin/bash.exe` a `usr/bin/bash.exe`. Jinak vezme `shutil.which("bash")`, pokud cesta neobsahuje `system32`. Když nenajde nic, zavolá `pytest.skip("bash na stroji neni")`.

**Vedlejší účinky:** Čtení metadat souborů.

**Chyby a meze:** Přeskočení vyvolá výjimkou `pytest.skip` přímo z pomocné funkce.

**Volající a návaznosti:** `test_vychozi_slozka_secretu_2026_11_05`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-a40c63a5e61f123c"></a>
### `_blok`

**ID:** `SYMBOL-a40c63a5e61f123c` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_20_stehovani_secrety_dohledu_2026_11_05.py:34–38`

```python
def _blok() -> str:
```

**Účel:** Vyřízne ze `spolecne.sh` blok, který volí výchozí složku secretů dohledu.

**Vstupy:** Bez parametrů.

**Výstup:** Text bloku.

**Postup:** Úsek začíná přiřazením `GB_DASHBOARD_DIR_VYCHOZI_1=` a končí prvním řádkem `fi` za podmínkou `if [ -z "${GB_DASHBOARD_DIR:-}" ]; then` (včetně něj).

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Od 5. 11. 2026 patří do úseku i hledání třetího místa podle `GB_DOHLED_SECRETS`. Bez značek vyhodí `str.index` výjimku `ValueError`.

**Volající a návaznosti:** `test_vychozi_slozka_secretu_2026_11_05`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-638444addba912c0"></a>
### `test_vychozi_slozka_secretu_2026_11_05`

**ID:** `SYMBOL-638444addba912c0` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_20_stehovani_secrety_dohledu_2026_11_05.py:42–57`

```python
def test_vychozi_slozka_secretu_2026_11_05(tmp_path, mam, cekam):
```

**Dekorátory:** `@pytest.mark.parametrize('mam,cekam', [4 případy])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, jakou složku secretů dohledu nástroj stěhování zvolí, když ji nikdo nezadal.

**Vstupy:** Parametrizace `mam`, `cekam`: existuje jen složka v `~/.config` → ta; jen `deploy/dohled-secrets` → ta; obě → ta v `~/.config`; žádná → ta v `~/.config`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V dočasné složce vytvoří domovskou složku a repozitář s požadovanými složkami, z prostředí odstraní `GB_DASHBOARD_DIR` a v bashi provede `_blok` s nastaveným `GB_ROOT` a `HOME`. Zvolená složka musí končit očekávanou cestou a příznak `GB_DASHBOARD_DIR_ZADANA` musí být `ne`.

**Vedlejší účinky:** Vytvoření složek v dočasné složce testu, spuštění podprocesu bash.

**Chyby a meze:** Proměnné `GB_DOHLED_SECRETS`, `GB_COMPOSE_ENV` a `GB_ENV_FILE`, které blok také čte, z prostředí neodstraní. Varování „POZOR“ u dvou míst kontroluje až druhý test v `zabal.sh`. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, čtyři případy.

<a id="symbol-f3a839cab12a3840"></a>
### `test_zabal_hlasi_chybejici_a_dvoji_2026_11_05`

**ID:** `SYMBOL-f3a839cab12a3840` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_20_stehovani_secrety_dohledu_2026_11_05.py:60–63`

```python
def test_zabal_hlasi_chybejici_a_dvoji_2026_11_05():
```

**Účel:** Hlídá, že balení varuje, když secrety dohledu nenajde nebo je najde na dvou místech.

**Vstupy:** Bez parametrů; čte `deploy/stehovani/zabal.sh`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Skript musí obsahovat varování „secrety dohledu jsem nenasel…“ a „secrety dohledu jsou na DVOU mistech…“ (volání `varuj`).

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.
