# Testy skriptů: gitleaks, push bez dokumentace, hlídač CI a veřejné návody

[Reference](../README.md) · [Reference nasazení backendu a společné SSH vrstvy](../provoz/deploy-ssh.md) · [Vývojářský obal `gb.ps1`](../provoz/gb-vyvojarsky-obal.md) · [Veřejný export: hlídky](../provoz/verejny-export-run9.md)

Devět testových modulů ve složce `scripts/tests/` hlídá vývojářské nástroje a dokumenty, které chrání repozitář a veřejný export: ruční i exportní kontrolu uniklých tajemství gitleaks, push v `scripts/deploy-backend.ps1` bez složky dokumentace a bez nových nesledovaných souborů, hlídač zakázaných souborů v CI s cestami s diakritikou, dokumenty bez uživatelských jmen v cestách, veřejné návody bez údajů o serveru autora a provozní návod výměny přístupových klíčů s pojistkou proti prázdné proměnné. Jeden modul sdružuje drobné kontroly z 5. 11. 2026. Většina testů čte skripty a dokumenty jako text. Testy chování pouštějí skutečné řádky skriptů v PowerShellu nebo bashi nad dočasným repozitářem či složkou; bez PowerShellu, bashe nebo Dockeru se přeskočí. Server, skutečný `.env` ani skutečná tajemství testy nepoužívají.

**Platnost (`test_gitleaks_lokalne_2026_10_29.py`):** Testový kód repozitáře; testy nejsou součástí APK, serveru ani aplikací hodinek. Hlídaný skript `scripts/gitleaks-lokalne.ps1` je vývojářský nástroj, který v žádném vydání není; na HEAD `60cfb7572` je shodný s revizí `1dae80729`, ze které byl 18. 11. 2026 nasazen backend 1.56.0. Konfiguraci `.gitleaks.toml` naposledy změnil commit `e629a258b` (18. 11. 2026, po nasazení backendu 1.56.0), který do allowlistu přidal přesné výjimky vymyšlených testovacích hodnot.

**Platnost (`test_gitleaks_v_exportu_2026_11_04.py`):** Testový kód repozitáře; testy nejsou součástí APK, serveru ani aplikací hodinek. Hlídaný skript `scripts/gitleaks-lokalne.ps1` a nástroj exportu `tools/export/gitleaks_strom.py` jsou vývojářské nástroje, které v žádném vydání nejsou; na HEAD `60cfb7572` jsou shodné s revizí `1dae80729`, ze které byl 18. 11. 2026 nasazen backend 1.56.0. Konfiguraci `.gitleaks.toml` naposledy změnil commit `e629a258b` (18. 11. 2026, po nasazení backendu 1.56.0), který do allowlistu přidal přesné výjimky vymyšlených testovacích hodnot.

**Platnost (`test_k_g5_2_push_bez_dokumentace_2026_10_24.py`):** Testový kód repozitáře; testy nejsou součástí APK, serveru ani aplikací hodinek. Hlídané `scripts/deploy-backend.ps1` a `scripts/_ssh-common.ps1` jsou vývojářské nástroje, které se spouštějí z repozitáře na počítači; na HEAD `60cfb7572` jsou shodné s revizí `1dae80729`, ze které byl 18. 11. 2026 nasazen backend 1.56.0, v žádném vydání ale nejsou.

**Platnost (`test_k7_28_drobnosti_2026_11_05.py`):** Testový kód repozitáře; testy nejsou součástí APK, serveru ani aplikací hodinek. Hlídaný `scripts/deploy-backend.ps1` je vývojářský nástroj a `deploy/stehovani/over.sh` běží z klonu repozitáře na hostiteli; na HEAD `60cfb7572` jsou shodné s revizí `1dae80729`, ze které byl 18. 11. 2026 nasazen backend 1.56.0, v žádném vydání ale nejsou. Test aplikace `mobile/test/core/services/device_context_test.dart` je na HEAD shodný s revizemi `7b0b6e029` (APK 1.46.2+62) i `527494428` (APK 1.47.0+63); testy ale do APK nepatří.

**Platnost (`test_r8_d1_ci_guard_diakritika_2026_11_06.py`):** Testový kód repozitáře; testy nejsou součástí APK, serveru ani aplikací hodinek. Hlídaný workflow `.github/workflows/ci.yml` je nastavení CI repozitáře; na HEAD `60cfb7572` je shodný s revizí `1dae80729`, ze které byl 18. 11. 2026 nasazen backend 1.56.0, v žádném vydání ale není.

**Platnost (`test_r8o_backlog_bez_jmena_uzivatele_v_cestach_2026_11_06.py`):** Testový kód repozitáře; testy nejsou součástí APK, serveru ani aplikací hodinek. Test hlídá dokumenty repozitáře (`docs/BACKLOG.md` a sledované soubory `docs/**/*.md`), které v žádném vydání nejsou. Výjimku ukázkových jmen a poslední test souboru přidal commit `e629a258b` (18. 11. 2026, po nasazení backendu 1.56.0).

**Platnost (`test_run8_verejne_navody_bez_serveru_autora_2026_11_05.py`):** Testový kód repozitáře; testy nejsou součástí APK, serveru ani aplikací hodinek. Test hlídá dokumenty repozitáře určené pro veřejný export (návody `docs/self-host/NAVOD-*.md`, textové soubory exportu a `deploy/stehovani/README.md`); s vydáním aplikace nesouvisí. Nástroj exportu (`tools/export/allowlist.py` a dva seznamy) a README stěhování na HEAD `60cfb7572` jsou shodné s revizí `1dae80729`.

**Platnost (`test_r8_b5_navod_vymeny_klicu_2026_11_06.py`, `test_r8o_b1_navod_vymeny_prazdna_promenna_2026_11_06.py`):** Testový kód repozitáře; testy nejsou součástí APK, serveru ani aplikací hodinek. Hlídaný provozní návod `docs/PROVOZ-VYMENA-PRISTUPOVYCH-KLICU-2026-11-05.md` je dokument repozitáře; na HEAD `60cfb7572` je shodný s revizí `1dae80729`, ze které byl 18. 11. 2026 nasazen backend 1.56.0, v žádném vydání ale není.

Stránka popisuje 65 definic devíti modulů s 49 případy testů. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu a spuštění; hranice definic určil modul `ast` nad textem souboru, křížově ověřené odsazením. Soubory nemají vnořené funkce; anonymní funkce v argumentu dekorátoru je součástí karty testu. Konstanty modulů samostatnou identitu nemají a popisuje je úvod oddílu souboru. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`).

## Soubor `scripts/tests/test_gitleaks_lokalne_2026_10_29.py`

Soubor má 82 řádků (SHA-256 obsahu v LF `cb87606f24a8dcacfcf44d24636bde7112bf1dea86c5fff78b15ed52f18c2f6f`). Přidal ho commit `df16a12e5` (29. 10. 2026); dál ho měnil commit `b91c14882` (3. 11. 2026). Statický modul z 29. 10. 2026 hlídá ruční kontrolu uniklých tajemství `scripts/gitleaks-lokalne.ps1` a konfiguraci `.gitleaks.toml`: pevný obraz, výpis bez hodnot, jen neignorované soubory a čisté ASCII. Konstanty modulu jsou cesty k repozitáři, skriptu a konfiguraci. Definic: 8, z toho 6 testů; testy celkem: 6 případů.

<a id="symbol-7de2bd77f700b152"></a>
### `_t`

**ID:** `SYMBOL-7de2bd77f700b152` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_gitleaks_lokalne_2026_10_29.py:23–24`

```python
def _t() -> str:
```

**Účel:** Přečte skript `scripts/gitleaks-lokalne.ps1` jako text.

**Vstupy:** Bez parametrů (cesta z konstanty `_PS1`).

**Výstup:** Text skriptu.

**Postup:** Přečte bajty souboru a dekóduje je jako ASCII.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Ne-ASCII bajt vyhodí `UnicodeDecodeError`, chybějící soubor `FileNotFoundError`; volající test pak selže.

**Volající a návaznosti:** `_kod` a `test_obraz_ma_pevnou_verzi_2026_10_29`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-fd032b86e2609117"></a>
### `_kod`

**ID:** `SYMBOL-fd032b86e2609117` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_gitleaks_lokalne_2026_10_29.py:27–28`

```python
def _kod() -> str:
```

**Účel:** Vrátí vykonávané řádky skriptu bez komentářů.

**Vstupy:** Bez parametrů.

**Výstup:** Text spojený znakem konce řádku.

**Postup:** Z textu `_t` ponechá řádky, které po odsazení nezačínají `#`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Komentář za kódem na témže řádku zůstává; blok komentáře `<# … #>` se neodstraňuje.

**Volající a návaznosti:** Statické testy modulu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-8c96ab4b3bbf0aef"></a>
### `test_ps1_je_ciste_ascii_2026_10_29`

**ID:** `SYMBOL-8c96ab4b3bbf0aef` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_gitleaks_lokalne_2026_10_29.py:31–37`

```python
def test_ps1_je_ciste_ascii_2026_10_29():
```

**Účel:** Hlídá, že skript gitleaks je čisté ASCII bez BOM (PowerShell 5.1 čte soubor bez BOM jako ANSI).

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V bajtech skriptu nesmí být hodnota nad 0x7F; hlášení uvádí nejvýš deset čísel řádků. Soubor nesmí začínat BOM UTF-8. Čísla řádků se počítají předem do proměnné, aby výraz ve f-stringu neobsahoval zpětné lomítko (Python starší než 3.12).

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-7017acc9f58ee0ef"></a>
### `test_obraz_ma_pevnou_verzi_2026_10_29`

**ID:** `SYMBOL-7017acc9f58ee0ef` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_gitleaks_lokalne_2026_10_29.py:40–47`

```python
def test_obraz_ma_pevnou_verzi_2026_10_29():
```

**Účel:** Hlídá, že obraz gitleaks je připnutý verzí i digestem a skript to kontroluje i za běhu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Parametr `[string]$Obraz = '…'` musí existovat a jeho výchozí hodnota musí mít přesně tvar `zricethezav/gitleaks:v<číslo>.<číslo>.<číslo>@sha256:<64 hex>`. Ve vykonávaných řádcích nesmí být slovo `latest`. Text skriptu musí obsahovat kontrolu `$Obraz -notmatch ':v\d+\.\d+\.\d+@sha256:[0-9a-f]{64}$'` pro obraz předaný parametrem.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Tag lze přepsat, digest ne; test proto žádá obojí. Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-b52426b8a658bc67"></a>
### `test_redact_a_jen_soubor_radek_2026_10_29`

**ID:** `SYMBOL-b52426b8a658bc67` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_gitleaks_lokalne_2026_10_29.py:50–55`

```python
def test_redact_a_jen_soubor_radek_2026_10_29():
```

**Účel:** Hlídá, že skript nevypíše hodnotu nalezeného tajemství, jen soubor a řádek.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vykonávané řádky musí obsahovat přepínač `'--redact'` a výpis `${soubor}:$($n.StartLine)` a nesmějí obsahovat `.Secret` ani `.Match`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-c81b2362ed4de104"></a>
### `test_strom_jen_neignorovane_soubory_2026_10_29`

**ID:** `SYMBOL-c81b2362ed4de104` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_gitleaks_lokalne_2026_10_29.py:58–64`

```python
def test_strom_jen_neignorovane_soubory_2026_10_29():
```

**Účel:** Hlídá, že do kontroly pracovního stromu jdou jen soubory, které git neignoruje, a git se volá jen ke čtení.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vykonávané řádky musí obsahovat `ls-files --cached --others --exclude-standard` a `--no-optional-locks`. Žádný řádek s voláním `& git …` nesmí obsahovat zapisující příkaz (`commit`, `push`, `checkout`, `add`, `reset`, `fetch`, `pull`, `stash`, `clean`, `apply`, `restore`, `switch`, `config`).

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Soubory z `.gitignore` (například `.env` a klíče) se tak do kontejneru nedostanou. Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-a4dd7df77c65ea69"></a>
### `test_kontejner_bez_site_a_git_jen_pro_cteni_2026_10_29`

**ID:** `SYMBOL-a4dd7df77c65ea69` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_gitleaks_lokalne_2026_10_29.py:67–72`

```python
def test_kontejner_bez_site_a_git_jen_pro_cteni_2026_10_29():
```

**Účel:** Hlídá, že všechny tři režimy skriptu pouštějí kontejner bez sítě a historii gitu připojují jen pro čtení.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Počet výskytů `docker run --rm` se musí rovnat počtu `docker run --rm --network none` a oba musí být 3 (historie, pracovní strom a hotový exportní strom). Kód musí připojovat `"${gitDir}:/repo/.git:ro"` a předávat konfiguraci `'/cfg/gitleaks.toml'`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-2db989102a7f71f3"></a>
### `test_gitleaks_toml_zaklad_a_allowlist_2026_10_29`

**ID:** `SYMBOL-2db989102a7f71f3` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_gitleaks_lokalne_2026_10_29.py:75–82`

```python
def test_gitleaks_toml_zaklad_a_allowlist_2026_10_29():
```

**Účel:** Hlídá základ konfigurace `.gitleaks.toml` a to, že allowlist neschová skutečné tajné soubory.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Konfigurace musí obsahovat `useDefault = true`, oddíl `[allowlist]` a slovo `change_me` (bez ohledu na velikost písmen). Nesmí obsahovat vzor `\.env$'''` ani názvy `key.properties`, `.jks` a `developer_key`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Kontroluje jen přítomnost řetězců, ne význam jednotlivých pravidel. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_gitleaks_v_exportu_2026_11_04.py`

Soubor má 104 řádků (SHA-256 obsahu v LF `707019591929a7340071991c78558ac2c053eda4c8af12cf38f2b15a69187508`). Přidal ho commit `b91c14882` (3. 11. 2026) a od té doby se nezměnil. Modul ze 3. 11. 2026 (název souboru nese datum 4. 11.) hlídá kontrolu gitleaks nad hotovým exportním stromem (`tools/export/gitleaks_strom.py`), připnutí obrazu digestem, dočasný archiv mimo repozitář a výjimky pro `.env.example`. Při načtení přidá `tools/export` do `sys.path`. Konstanty modulu jsou cesty a regulární výraz tvaru obrazu s digestem. Definic: 8, z toho 6 testů; testy celkem: 6 případů.

<a id="symbol-2cc90a9115d5c69d"></a>
### `_kod_ps1`

**ID:** `SYMBOL-2cc90a9115d5c69d` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_gitleaks_v_exportu_2026_11_04.py:33–34`

```python
def _kod_ps1() -> str:
```

**Účel:** Vrátí vykonávané řádky skriptu gitleaks bez komentářů.

**Vstupy:** Bez parametrů.

**Výstup:** Text spojený znakem konce řádku.

**Postup:** Přečte skript jako ASCII a ponechá řádky, které po odsazení nezačínají `#`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Ne-ASCII znak vyhodí `UnicodeDecodeError`.

**Volající a návaznosti:** `test_docasny_tar_v_temp_a_maze_se_ve_finally_2026_11_04`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-4238293ae4c1e3e9"></a>
### `test_obraz_pripnuty_digestem_v_exportu_i_ve_skriptu_2026_11_04`

**ID:** `SYMBOL-4238293ae4c1e3e9` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_gitleaks_v_exportu_2026_11_04.py:37–42`

```python
def test_obraz_pripnuty_digestem_v_exportu_i_ve_skriptu_2026_11_04():
```

**Účel:** Hlídá, že kontrola exportu i ruční skript používají týž obraz gitleaks připnutý digestem a obraz bez digestu se odmítne.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Načte modul `gitleaks_strom` z `tools/export/` (cestu přidal modul při načtení do `sys.path`). `gitleaks_strom.OBRAZ` musí mít tvar verze s digestem, výchozí `$Obraz` ve skriptu se mu musí rovnat. Volání `gitleaks_strom.skenuj` nad kořenem repozitáře s obrazem jen s verzí musí vrátit výsledek s neprázdným polem `chyba`.

**Vedlejší účinky:** Načtení modulu nástroje exportu; volání `skenuj`.

**Chyby a meze:** Co přesně `skenuj` udělá před odmítnutím obrazu, test neurčuje. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-577094394a4dc06f"></a>
### `test_prikaz_bez_site_jen_pro_cteni_a_redact_2026_11_04`

**ID:** `SYMBOL-577094394a4dc06f` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_gitleaks_v_exportu_2026_11_04.py:45–50`

```python
def test_prikaz_bez_site_jen_pro_cteni_a_redact_2026_11_04(tmp_path):
```

**Účel:** Hlídá tvar příkazu, kterým nástroj exportu pouští gitleaks.

**Vstupy:** `tmp_path`: dočasná složka (jako strom i jako výstup).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `gitleaks_strom.prikaz(tmp_path, .gitleaks.toml, tmp_path)` vrátí seznam argumentů. Prvních pět musí být `docker`, `run`, `--rm`, `--network`, `none`; některý argument musí končit `:/strom:ro` a v seznamu musí být `--redact`.

**Vedlejší účinky:** Žádné; příkaz se jen sestaví.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-1a163d022b95cab4"></a>
### `test_docasny_tar_v_temp_a_maze_se_ve_finally_2026_11_04`

**ID:** `SYMBOL-1a163d022b95cab4` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_gitleaks_v_exportu_2026_11_04.py:53–58`

```python
def test_docasny_tar_v_temp_a_maze_se_ve_finally_2026_11_04():
```

**Účel:** Hlídá, že dočasný archiv stromu vzniká mimo repozitář a skript ho vždy smaže.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vykonávané řádky musí obsahovat `Join-Path $env:TEMP` a nesmějí obsahovat `"strom-$datum.tar"` ani `Join-Path $Out "strom-`. Od přiřazení `$tar = Join-Path $env:TEMP` dál musí být blok `finally {`, ve kterém po sobě následují `Remove-Item -LiteralPath $seznam` a `Remove-Item -LiteralPath $tar`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-9c02a50e161698e6"></a>
### `test_env_example_neni_vyrazeny_cely_2026_11_04`

**ID:** `SYMBOL-9c02a50e161698e6` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_gitleaks_v_exportu_2026_11_04.py:61–65`

```python
def test_env_example_neni_vyrazeny_cely_2026_11_04():
```

**Účel:** Hlídá, že allowlist nevyřazuje celý soubor `.env.example`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V úseku `.gitleaks.toml` od `paths = [` po nejbližší `]` nesmí být vzor `env\.example`. Celá konfigurace musí obsahovat `change_me` (zástupné hodnoty dál pokrývají stopwords).

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-b5974b8d3203cde7"></a>
### `test_r3_16_stary_test_jde_na_pythonu_3_11_2026_11_04`

**ID:** `SYMBOL-b5974b8d3203cde7` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_gitleaks_v_exportu_2026_11_04.py:68–75`

```python
def test_r3_16_stary_test_jde_na_pythonu_3_11_2026_11_04():
```

**Účel:** Hlídá, že starší test gitleaks jde spustit i na Pythonu 3.11.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Rozebere `test_gitleaks_lokalne_2026_10_29.py` modulem `ast` a u každého výrazu uvnitř složených závorek f-stringu vezme jeho zdrojový úsek; ten nesmí obsahovat zpětné lomítko (Python starší než 3.12 to nedovolí). Hlášení uvádí číslo řádku.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Jen rozbor textu; starší test se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-fbc3df0f7a1d0810"></a>
### `_docker_obraz_je`

**ID:** `SYMBOL-fbc3df0f7a1d0810` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_gitleaks_v_exportu_2026_11_04.py:78–84`

```python
def _docker_obraz_je() -> bool:
```

**Účel:** Zjistí, zda je na stroji Docker a stažený obraz gitleaks.

**Vstupy:** Bez parametrů.

**Výstup:** `True`, když `docker image inspect` obrazu (bez části za `@`) skončí kódem 0; jinak `False`.

**Postup:** Načte `gitleaks_strom` a spustí `docker image inspect` s výstupem zachyceným do paměti. Chybějící program `docker` (`FileNotFoundError`) vrátí `False`.

**Vedlejší účinky:** Spuštění procesu `docker`; volá se už při načtení modulu (podmínka dekorátoru `skipif`).

**Chyby a meze:** Jiné chyby než `FileNotFoundError` se šíří.

**Volající a návaznosti:** Dekorátor `test_nastrazeny_fernet_a_hex64_v_exportu_zastavi_2026_11_04`.

**Čas a životní cyklus:** Synchronní; jednou při sběru testů.

<a id="symbol-4fae02576811f558"></a>
### `test_nastrazeny_fernet_a_hex64_v_exportu_zastavi_2026_11_04`

**ID:** `SYMBOL-4fae02576811f558` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_gitleaks_v_exportu_2026_11_04.py:88–104`

```python
def test_nastrazeny_fernet_a_hex64_v_exportu_zastavi_2026_11_04(tmp_path):
```

**Dekorátory:** `@pytest.mark.skipif(not _docker_obraz_je(), reason="…")` (důvod přeskočení shrnuje pole Chyby a meze)

**Účel:** Hlídá, že kontrola gitleaks nad hotovým exportním stromem najde nastražené tajemství a jeho hodnotu nevypíše.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Za běhu vygeneruje klíč tvaru Fernet (base64 z 32 náhodných bajtů) a 64 hex znaků; v repozitáři tedy žádné tajemství neleží. Zapíše je do `backend/nastaveni.py` v dočasném stromu spolu s `README.md`. `skenuj` nad stromem nesmí vrátit chybu, nálezy musí být právě v souboru `backend/nastaveni.py` a žádný nález nesmí obsahovat vygenerované hodnoty. Strom jen se souborem `a.py` s `X = 1` musí dát prázdné nálezy.

**Vedlejší účinky:** Zápis do dočasné složky; běh kontejneru gitleaks přes `skenuj`.

**Chyby a meze:** Bez Dockeru nebo obrazu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_k_g5_2_push_bez_dokumentace_2026_10_24.py`

Soubor má 187 řádků (SHA-256 obsahu v LF `96af6d87e31edfc27be1a6dc1b7aca2f0350136ac395bfaab3eee4e4a04375a0`). Přidal ho commit `9d286cac7` (24. 10. 2026); dál ho měnil commit `cce35da23` (4. 11. 2026). Modul z 24. 10. 2026 hlídá, že push v `scripts/deploy-backend.ps1` nepřibalí složku `docs/dokumentace-v1/`. Podle docstringu takto jednou do commitu spadlo přes deset tisíc necommitnutých souborů souběžné práce na dokumentaci. Testy chování spouštějí skutečné řádky skriptu v PowerShellu nad dočasným repozitářem, nikdy nad projektem. Konstanty modulu jsou cesty ke skriptům a značka `_BEZ_PS` (přeskočení bez PowerShellu). Definic: 12, z toho 5 testů; testy celkem: 6 případů.

<a id="symbol-9fab03f7ea07dd92"></a>
### `_kod`

**ID:** `SYMBOL-9fab03f7ea07dd92` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_g5_2_push_bez_dokumentace_2026_10_24.py:39–40`

```python
def _kod(p: Path) -> str:
```

**Účel:** Přečte skript PowerShellu jako text.

**Vstupy:** `p`: cesta ke skriptu.

**Výstup:** Text souboru.

**Postup:** Přečte bajty a dekóduje je jako ASCII.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Ne-ASCII bajt vyhodí `UnicodeDecodeError`.

**Volající a návaznosti:** Funkce a testy modulu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-a0f4a6679d451432"></a>
### `_powershell`

**ID:** `SYMBOL-a0f4a6679d451432` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_g5_2_push_bez_dokumentace_2026_10_24.py:43–44`

```python
def _powershell() -> str | None:
```

**Účel:** Najde PowerShell na stroji, kde test běží.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta k `powershell`, jinak k `pwsh`, jinak `None`.

**Postup:** Dvakrát `shutil.which`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Konstanta `_BEZ_PS` (podmínka přeskočení) a `_pust_push_blok`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-9c32c1a1066f5700"></a>
### `_git`

**ID:** `SYMBOL-9c32c1a1066f5700` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_g5_2_push_bez_dokumentace_2026_10_24.py:47–51`

```python
def _git(repo: Path, *args: str) -> str:
```

**Účel:** Spustí git v zadaném repozitáři a vrátí jeho výstup.

**Vstupy:** `repo`: složka repozitáře; `args`: argumenty gitu.

**Výstup:** Standardní výstup gitu jako text.

**Postup:** Spustí `git -C <repo> …` se zachyceným výstupem a limitem 60 sekund; návratový kód musí být 0.

**Vedlejší účinky:** Spuštění gitu nad dočasným repozitářem.

**Chyby a meze:** Nenulový kód shodí assert se standardním chybovým výstupem; překročení limitu vyhodí výjimku.

**Volající a návaznosti:** `_repo`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-65bf3dbb4b33a24d"></a>
### `_radek`

**ID:** `SYMBOL-65bf3dbb4b33a24d` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_g5_2_push_bez_dokumentace_2026_10_24.py:54–57`

```python
def _radek(kod: str, vzor: str) -> str:
```

**Účel:** Najde ve skriptu právě jeden řádek podle vzoru.

**Vstupy:** `kod`: text skriptu; `vzor`: regulární výraz od začátku řádku.

**Výstup:** Nalezený řádek bez okrajových mezer.

**Postup:** Vybere řádky, na které pasuje `re.match(vzor, …)`; musí být právě jeden.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Jiný počet shodí assert s počtem nalezených řádků.

**Volající a návaznosti:** `_pust_push_blok` a `test_g3_a_kontrola_po_commitu_sdili_jeden_test_2026_10_24`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-b90ecc4da52cb98e"></a>
### `_funkce`

**ID:** `SYMBOL-b90ecc4da52cb98e` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_g5_2_push_bez_dokumentace_2026_10_24.py:60–63`

```python
def _funkce(kod: str, jmeno: str) -> str:
```

**Účel:** Vyřízne ze skriptu celou funkci PowerShellu.

**Vstupy:** `kod`: text skriptu; `jmeno`: jméno funkce.

**Výstup:** Text funkce od deklarace po zavírací závorku.

**Postup:** Regulárním výrazem (víceřádkový režim, tečka zahrnuje konec řádku) najde nejkratší úsek od řádku `function <jméno> {` po první řádek, který začíná `}`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenalezení shodí assert.

**Volající a návaznosti:** `_pust_push_blok` a `test_g3_a_kontrola_po_commitu_sdili_jeden_test_2026_10_24`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-bd9ee6ad7862f577"></a>
### `_repo`

**ID:** `SYMBOL-bd9ee6ad7862f577` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_g5_2_push_bez_dokumentace_2026_10_24.py:66–81`

```python
def _repo(tmp_path: Path) -> Path:
```

**Účel:** Založí dočasný repozitář s jedním commitem.

**Vstupy:** `tmp_path`.

**Výstup:** Cesta k repozitáři.

**Postup:** Vytvoří složky `backend`, `docs/dokumentace-v1` a `docs/changelog` se soubory `a.py`, `stary.md` a `C.md`, založí repozitář, nastaví vymyšlenou identitu autora, vypne podpis commitů a převod konců řádků a vše commitne.

**Vedlejší účinky:** Zápis do dočasné složky; spuštění gitu.

**Chyby a meze:** Viz `_git`.

**Volající a návaznosti:** Testy chování modulu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-8e4d26bd92af1199"></a>
### `_pust_push_blok`

**ID:** `SYMBOL-8e4d26bd92af1199` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_g5_2_push_bez_dokumentace_2026_10_24.py:84–118`

```python
def _pust_push_blok(tmp_path: Path, repo: Path) -> dict:
```

**Účel:** Spustí v PowerShellu skutečné řádky přidání, commitu a kontroly po commitu z `deploy-backend.ps1` nad dočasným repozitářem.

**Vstupy:** `tmp_path`; `repo`: dočasný repozitář.

**Výstup:** Slovník z JSON: `KodAdd`, `NovyCommit`, `VCommitu` (soubory nového commitu), `Zbyva` (výsledek kontroly po commitu) a `Vse` (celý `git status --porcelain`).

**Postup:** Ze skriptu vezme řádek `$kodAdd = Kod-Gitu (Git-Bez-Otazek …` a řádek `$zbyva = @(& git -C $RepoRoot status --porcelain …` (každý právě jednou) a funkci `Kod-Gitu`. Zapíše `harness.ps1`: načte `_ssh-common.ps1`, nastaví `$RepoRoot`, zapamatuje HEAD, provede řádek přidání a commit, pustí řádek kontroly s `$ErrorActionPreference = 'Continue'`, zjistí soubory nového commitu a stav a vypíše JSON. Skript spustí s `-NoProfile -NonInteractive -ExecutionPolicy Bypass` a limitem 120 sekund.

**Vedlejší účinky:** Zápis harness skriptu; spuštění PowerShellu a gitu nad dočasným repozitářem (nikdy nad projektem).

**Chyby a meze:** Nenulový kód PowerShellu shodí assert s výstupem.

**Volající a návaznosti:** Tři testy chování modulu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-30b330ef30635c87"></a>
### `test_push_neprida_dokumentaci_ale_zmenu_jinde_ano_2026_10_24`

**ID:** `SYMBOL-30b330ef30635c87` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_g5_2_push_bez_dokumentace_2026_10_24.py:126–143`

```python
def test_push_neprida_dokumentaci_ale_zmenu_jinde_ano_2026_10_24(tmp_path):
```

**Dekorátory:** `@_BEZ_PS`

**Účel:** Hlídá, že přidání před pushem nevezme necommitnutou dokumentaci, ale změnu jinde ano.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V dočasném repozitáři změní `backend/a.py`, přidá `docs/dokumentace-v1/novy.md` a změní `stary.md`. Po `_pust_push_blok` musí být `KodAdd` 0, vzniknout nový commit jen se souborem `backend/a.py` a kontrola po commitu nesmí nic hlásit (deploy nezastaví). Oba soubory dokumentace musí zůstat ve stavu necommitnuté a nový soubor beze změny na disku.

**Vedlejší účinky:** Viz `_pust_push_blok`.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-80c57918f4ad104b"></a>
### `test_jen_dokumentace_nic_necommituje_a_nezastavi_2026_10_24`

**ID:** `SYMBOL-80c57918f4ad104b` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_g5_2_push_bez_dokumentace_2026_10_24.py:147–155`

```python
def test_jen_dokumentace_nic_necommituje_a_nezastavi_2026_10_24(tmp_path):
```

**Dekorátory:** `@_BEZ_PS`

**Účel:** Hlídá, že samotná dokumentace nevytvoří commit a deploy nezastaví.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Přidá jen `docs/dokumentace-v1/novy.md`; `KodAdd` musí být 0, nový commit nesmí vzniknout a kontrola po commitu nesmí nic hlásit.

**Vedlejší účinky:** Viz `_pust_push_blok`.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-bf3e686e30dbd1c6"></a>
### `test_vyjimka_je_uzka_changelog_a_podobne_jmeno_se_commituji_2026_10_24`

**ID:** `SYMBOL-bf3e686e30dbd1c6` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_g5_2_push_bez_dokumentace_2026_10_24.py:159–169`

```python
def test_vyjimka_je_uzka_changelog_a_podobne_jmeno_se_commituji_2026_10_24(tmp_path):
```

**Dekorátory:** `@_BEZ_PS`

**Účel:** Hlídá, že výjimka platí jen pro složku dokumentace, ne pro podobné jméno nebo changelog.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Přidá nový `docs/dokumentace-v1-jine.md` a změní `docs/changelog/C.md`. V commitu musí být jen `docs/changelog/C.md`; nový soubor s podobným jménem do commitu nejde (přidání bere od 5. 11. 2026 jen sledované soubory, nové soubory skript zastaví dřív), ale kontrola po commitu ho musí hlásit.

**Vedlejší účinky:** Viz `_pust_push_blok`.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-73d7bbad79b0a6b8"></a>
### `test_g3_a_kontrola_po_commitu_sdili_jeden_test_2026_10_24`

**ID:** `SYMBOL-73d7bbad79b0a6b8` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_g5_2_push_bez_dokumentace_2026_10_24.py:172–181`

```python
def test_g3_a_kontrola_po_commitu_sdili_jeden_test_2026_10_24():
```

**Účel:** Hlídá, že brána rozpracované práce a kontrola po commitu poznají dokumentaci toutéž funkcí.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `_ssh-common.ps1` musí obsahovat `function Test-JeDokumentaceV1` a funkce `Get-NecistaPrace` ji musí volat. Řádek `$zbyva = …` v `deploy-backend.ps1` musí obsahovat `Test-JeDokumentaceV1` a řádek `$kodAdd = …` vyloučení `':!docs/dokumentace-v1'`.

**Vedlejší účinky:** Čtení souborů.

**Chyby a meze:** Dva seznamy dokumentace by se jinak mohly rozejít. Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-1a668b5b177f6251"></a>
### `test_skripty_jsou_ascii_2026_10_24`

**ID:** `SYMBOL-1a668b5b177f6251` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_g5_2_push_bez_dokumentace_2026_10_24.py:185–187`

```python
def test_skripty_jsou_ascii_2026_10_24(soubor: Path):
```

**Dekorátory:** `@pytest.mark.parametrize('soubor', [2 případy], ids=lambda p: p.name)` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že `deploy-backend.ps1` i `_ssh-common.ps1` jsou čisté ASCII.

**Vstupy:** Parametrizace `soubor` (dva případy: oba skripty); jména případů jsou jména souborů (anonymní funkce v `ids`).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V bajtech souboru nesmí být hodnota nad 0x7F; hlášení uvádí prvních pět pozic.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, dva případy.

## Soubor `scripts/tests/test_k7_28_drobnosti_2026_11_05.py`

Soubor má 76 řádků (SHA-256 obsahu v LF `4dff87cfc209e4dfd1470a9ef54ab8fb6c1259a67b77052836dc0bbbd1c3fa91`). Přidal ho commit `cce35da23` (4. 11. 2026) a od té doby se nezměnil. Modul ze 4. 11. 2026 (název souboru nese datum 5. 11.) sdružuje drobné kontroly: přidání jen sledovaných souborů při pushi, počet vyloučených tracebacků v evidenci, dočasný soubor a výsledek kontroly po stěhování `over.sh` a jednu kontrolu testu aplikace v Dartu. Konstanty modulu jsou cesty. Definic: 6, z toho 5 testů; testy celkem: 6 případů.

<a id="symbol-817b090d4cea3cc7"></a>
### `test_push_jen_sledovane_a_stop_u_novych_2026_11_05`

**ID:** `SYMBOL-817b090d4cea3cc7` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_28_drobnosti_2026_11_05.py:27–33`

```python
def test_push_jen_sledovane_a_stop_u_novych_2026_11_05():
```

**Účel:** Hlídá, že push v `deploy-backend.ps1` přidá jen sledované soubory a u nových nesledovaných se skript zastaví dřív.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Text nesmí obsahovat `'add' '-A'`. Hláška „V repu jsou NOVE nesledovane soubory“ musí stát před řádkem `$kodAdd = Kod-Gitu (Git-Bez-Otazek '-C' $RepoRoot 'add' '-u' '--' '.' ':!docs/dokumentace-v1')` a v 600 znacích před hláškou musí být `status --porcelain --untracked-files=all`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-863365d308b57d14"></a>
### `test_evidence_nese_vyloucene_tracebacky_2026_11_05`

**ID:** `SYMBOL-863365d308b57d14` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_28_drobnosti_2026_11_05.py:36–40`

```python
def test_evidence_nese_vyloucene_tracebacky_2026_11_05():
```

**Účel:** Hlídá, že počet jmenovitě vyloučených tracebacků jde i do zápisu evidence nasazení.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Text musí obsahovat `$script:TracebackVyloucene = $vyloucene` a řádek, který k poznámce přidá „Traceback jmenovite vylouceno“; ten musí stát před sestavením řádku evidence `$radek = "| $kdy | **$Ver** |`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-28af0a06e21dbe67"></a>
### `_bash`

**ID:** `SYMBOL-28af0a06e21dbe67` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_28_drobnosti_2026_11_05.py:43–52`

```python
def _bash() -> str:
```

**Účel:** Najde bash z instalace Gitu nebo jiný použitelný bash.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta k bashi.

**Postup:** Od cesty `git` z `shutil.which` jde o dvě složky výš a zkusí `bin/bash.exe` a `usr/bin/bash.exe`. Jinak vezme `shutil.which("bash")`, pokud cesta neobsahuje `system32`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez bashe zavolá `pytest.skip`, takže volající test se přeskočí.

**Volající a návaznosti:** `test_over_k6_preskoceno_neni_vse_v_poradku_2026_11_05`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-91d04e53572f6843"></a>
### `test_over_mktemp_a_trap_2026_11_05`

**ID:** `SYMBOL-91d04e53572f6843` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_28_drobnosti_2026_11_05.py:55–58`

```python
def test_over_mktemp_a_trap_2026_11_05():
```

**Účel:** Hlídá, že kontrola po stěhování `over.sh` dělá dočasný soubor bezpečně a uklidí ho.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `over.sh` musí obsahovat `POCTY="$(mktemp` a `trap 'rm -f "$POCTY"' EXIT` a nesmí obsahovat pevné jméno `gb-over-pocty.$$`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-d7608147ee485b1f"></a>
### `test_over_k6_preskoceno_neni_vse_v_poradku_2026_11_05`

**ID:** `SYMBOL-d7608147ee485b1f` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_28_drobnosti_2026_11_05.py:62–69`

```python
def test_over_k6_preskoceno_neni_vse_v_poradku_2026_11_05(k6, cekam_kod, cekam_vetu):
```

**Dekorátory:** `@pytest.mark.parametrize('k6,cekam_kod,cekam_vetu', [2 případy])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že přeskočená kontrola K6 v `over.sh` nevede na závěr „VSE V PORADKU“.

**Vstupy:** Parametrizace `k6`, `cekam_kod`, `cekam_vetu` (dva případy): přeskočeno „ano“ čeká kód 2 bez věty, „ne“ kód 0 s větou.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vezme konec `over.sh` od posledního samostatného řádku `echo`, předřadí náhradní funkce `ok` a `varuj`, `CHYB=0` a `K6_PRESKOCENO=<k6>` a pustí to v bashi. Kód musí odpovídat a věta „VSE V PORADKU“ se ve výstupu musí, nebo nesmí objevit.

**Vedlejší účinky:** Spuštění bashe se závěrem skriptu; server se nepoužívá.

**Chyby a meze:** Bez bashe se přeskočí (`_bash`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, dva případy.

<a id="symbol-2bc8828bfd704dae"></a>
### `test_device_context_test_overuje_neco_2026_11_05`

**ID:** `SYMBOL-2bc8828bfd704dae` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k7_28_drobnosti_2026_11_05.py:72–76`

```python
def test_device_context_test_overuje_neco_2026_11_05():
```

**Účel:** Hlídá, že test kontextu zařízení v aplikaci místo prázdné kontroly něco skutečně ověřuje.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V `mobile/test/core/services/device_context_test.dart` bez řádků komentářů `//` nesmí být dřívější kontrola `blob.contains(…)` se smyšleným jménem a musí tam být `localHostname` a `readAsLinesSync`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Dart test se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_r8_d1_ci_guard_diakritika_2026_11_06.py`

Soubor má 94 řádků (SHA-256 obsahu v LF `a52a2b9d0934fdb20baa27d78b1f0a3f276d78a4aebc9e148729168cec06dd55`). Přidal ho commit `fe22d02d2` (5. 11. 2026); dál ho měnil commit `38c4d8e7e` (5. 11. 2026). Modul z 5. 11. 2026 (název souboru nese datum 6. 11.) hlídá krok CI, který zastaví zakázané typy souborů (PDF, DOCX, MSG). `git ls-files` bez `core.quotepath=false` vypíše cestu s diakritikou v uvozovkách s osmičkovými kódy a vzor přípony na ni nepasuje. Test vytáhne skutečný skript kroku z `.github/workflows/ci.yml` a pustí ho v bashi nad dočasným repozitářem. Konstanty modulu jsou cesty. Definic: 7, z toho 3 testy; testy celkem: 9 případů.

<a id="symbol-76a2aa69142e4ff8"></a>
### `_bash`

**ID:** `SYMBOL-76a2aa69142e4ff8` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8_d1_ci_guard_diakritika_2026_11_06.py:21–30`

```python
def _bash() -> str | None:
```

**Účel:** Najde bash z instalace Gitu nebo jiný použitelný bash.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta k bashi, nebo `None`.

**Postup:** Hledá bash z instalace Gitu: od cesty `git` z `shutil.which` jde o dvě složky výš a zkusí `bin/bash.exe` a `usr/bin/bash.exe`. Jinak vezme `shutil.which("bash")`, pokud cesta neobsahuje `system32`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bash ze `system32` (WSL) se nepoužije.

**Volající a návaznosti:** Dva testy chování modulu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-36089ec28244f8ef"></a>
### `_skript_hlidace`

**ID:** `SYMBOL-36089ec28244f8ef` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8_d1_ci_guard_diakritika_2026_11_06.py:33–44`

```python
def _skript_hlidace() -> str:
```

**Účel:** Vytáhne z `.github/workflows/ci.yml` skutečný krok hlídače zakázaných souborů a udělá z něj samostatný skript.

**Vstupy:** Bez parametrů.

**Výstup:** Text skriptu bashe.

**Postup:** Najde řádek `PATTERN='…'` a řádek `MATCHES=$(…)` a složí skript: `set -euo pipefail`, oba řádky, při neprázdném `MATCHES` výpis „NALEZ“ a kód 1, jinak „OK“.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící řádek shodí assert.

**Volající a návaznosti:** `_spust`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-bc8b7b62610974e0"></a>
### `_repo_se_souborem`

**ID:** `SYMBOL-bc8b7b62610974e0` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8_d1_ci_guard_diakritika_2026_11_06.py:47–56`

```python
def _repo_se_souborem(tmp_path: Path, cesta: str) -> Path:
```

**Účel:** Založí dočasný repozitář s jedním souborem v indexu.

**Vstupy:** `tmp_path`; `cesta`: relativní cesta souboru.

**Výstup:** Cesta k repozitáři.

**Postup:** V prostředí bez globální a systémové konfigurace gitu založí repozitář, vytvoří soubor s jedním bajtem a přidá ho s `core.quotepath=true` (cesty s diakritikou git pak uvozuje).

**Vedlejší účinky:** Zápis do dočasné složky; spuštění gitu.

**Chyby a meze:** Chyba gitu vyhodí `CalledProcessError`.

**Volající a návaznosti:** Dva testy chování modulu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-b777033bed23440f"></a>
### `_spust`

**ID:** `SYMBOL-b777033bed23440f` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8_d1_ci_guard_diakritika_2026_11_06.py:59–62`

```python
def _spust(r: Path, bash: str) -> subprocess.CompletedProcess:
```

**Účel:** Spustí skript hlídače v dočasném repozitáři.

**Vstupy:** `r`: repozitář; `bash`: cesta k bashi.

**Výstup:** `CompletedProcess` se zachyceným výstupem (UTF-8, neplatné bajty nahrazené).

**Postup:** Spustí `bash -c` se skriptem z `_skript_hlidace` ve složce repozitáře, bez globální a systémové konfigurace gitu.

**Vedlejší účinky:** Spuštění bashe a gitu nad dočasným repozitářem.

**Chyby a meze:** Žádné vlastní.

**Volající a návaznosti:** Dva testy chování modulu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-7396478bad8565bf"></a>
### `test_hlidac_ci_chyti_cestu_s_diakritikou_2026_11_06`

**ID:** `SYMBOL-7396478bad8565bf` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8_d1_ci_guard_diakritika_2026_11_06.py:75–80`

```python
def test_hlidac_ci_chyti_cestu_s_diakritikou_2026_11_06(tmp_path, cesta):
```

**Dekorátory:** `@pytest.mark.parametrize('cesta', [7 případů])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že hlídač v CI najde zakázaný soubor i v cestě s diakritikou a s příponou velkými písmeny.

**Vstupy:** Parametrizace `cesta` (sedm případů): dokumenty PDF, DOCX a MSG, většinou ve složkách nebo se jmény s diakritikou či mezerami; tři z nich mají příponu velkými nebo smíšenými písmeny.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Bez bashe se přeskočí. Jinak založí repozitář se souborem a pustí hlídač; ten musí skončit kódem 1 a vypsat „NALEZ“.

**Vedlejší účinky:** Viz `_repo_se_souborem` a `_spust`.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, sedm případů.

<a id="symbol-bc40b12b93dd63cd"></a>
### `test_hlidac_ci_cista_cesta_s_diakritikou_projde_2026_11_06`

**ID:** `SYMBOL-bc40b12b93dd63cd` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8_d1_ci_guard_diakritika_2026_11_06.py:83–88`

```python
def test_hlidac_ci_cista_cesta_s_diakritikou_projde_2026_11_06(tmp_path):
```

**Účel:** Hlídá, že povolený soubor s diakritikou v cestě hlídač nezastaví.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Bez bashe se přeskočí. Repozitář se souborem `docs/návod.md` musí hlídačem projít s kódem 0 a výpisem „OK“.

**Vedlejší účinky:** Viz `_repo_se_souborem` a `_spust`.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-feabccdaf09d9f29"></a>
### `test_ci_yml_ls_files_bez_uvozovani_cest_2026_11_06`

**ID:** `SYMBOL-feabccdaf09d9f29` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8_d1_ci_guard_diakritika_2026_11_06.py:91–94`

```python
def test_ci_yml_ls_files_bez_uvozovani_cest_2026_11_06():
```

**Účel:** Hlídá, že výpis souborů v hlídači CI neuvozuje cesty s diakritikou.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Obsah `$(…)` řádku `MATCHES=` musí obsahovat `core.quotepath=false` nebo ` -z`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Uvozená cesta končí uvozovkou, a vzor přípony by na ni nepasoval. Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_r8o_backlog_bez_jmena_uzivatele_v_cestach_2026_11_06.py`

Soubor má 80 řádků (SHA-256 obsahu v LF `527331b59b08f8e24a33a9765c3dcee891a615049ba09c651fb7c9dcb5a26a89`). Přidal ho commit `17895642f` (5. 11. 2026); dál ho měnily commity `599ee09b0` (5. 11. 2026), `e629a258b` (18. 11. 2026). Modul z 5. 11. 2026 hlídá, že dokumenty ve `docs` neobsahují cestu s uživatelským jménem Windows; místo něj patří zástupný tvar. Výjimky: chráněné složky, které agenti nečtou, a složka dokumentace generovaná jiným nástrojem. Konstanty modulu: cesta k BACKLOGu, regulární výraz `VZOR`, výjimky složek a od 18. 11. 2026 výraz `UKAZKOVA_JMENA` pro vyjmenovaná ukázková jména; hodnoty jmen se zde neuvádějí. Definic: 6, z toho 4 testy; testy celkem: 4 případy.

<a id="symbol-55de501eaf359aa2"></a>
### `_nalezy_jmen`

**ID:** `SYMBOL-55de501eaf359aa2` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8o_backlog_bez_jmena_uzivatele_v_cestach_2026_11_06.py:31–35`

```python
def _nalezy_jmen(text: str) -> int:
```

**Účel:** Spočítá cesty s uživatelským jménem Windows, které nejsou vyjmenovaným ukázkovým jménem.

**Vstupy:** `text`: prohledávaný text.

**Výstup:** Počet nálezů.

**Postup:** Projde shody `VZOR` (písmeno disku nebo tvar `/x/`, složka `Users` a jméno, které nezačíná `<`, `%` ani výpustkou) a počítá ty, jejichž poslední část cesty nevyhovuje `UKAZKOVA_JMENA`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `test_zb1_docs_md_bez_uzivatelskeho_jmena_v_cestach_2026_11_05` a `test_v3d_ukazkova_jmena_jen_vyjmenovana_2026_11_18`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-0b5531ae19108256"></a>
### `test_r8o_backlog_bez_uzivatelskeho_jmena_v_cestach_2026_11_06`

**ID:** `SYMBOL-0b5531ae19108256` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8o_backlog_bez_jmena_uzivatele_v_cestach_2026_11_06.py:38–41`

```python
def test_r8o_backlog_bez_uzivatelskeho_jmena_v_cestach_2026_11_06():
```

**Účel:** Hlídá, že `docs/BACKLOG.md` neobsahuje cestu s uživatelským jménem Windows.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vybere čísla řádků BACKLOGu, na kterých `VZOR` něco najde; seznam musí být prázdný. Hlášení uvádí jen čísla řádků, ne obsah.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Výjimku ukázkových jmen tento test nepoužívá (volá `VZOR` přímo, ne `_nalezy_jmen`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-dd128b76e33378d9"></a>
### `_sledovane_docs_md`

**ID:** `SYMBOL-dd128b76e33378d9` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8o_backlog_bez_jmena_uzivatele_v_cestach_2026_11_06.py:44–49`

```python
def _sledovane_docs_md():
```

**Účel:** Vrátí sledované soubory Markdownu ve složce `docs` bez chráněných a výjimečných složek.

**Vstupy:** Bez parametrů.

**Výstup:** Seznam relativních cest.

**Postup:** Spustí `git -c core.quotepath=false ls-files -z -- "docs/*.md"` v kořeni repozitáře a vynechá cesty začínající `docs/pravni/`, `docs/tester1/zaznamy/` a `docs/dokumentace-v1/`.

**Vedlejší účinky:** Spuštění gitu (jen čtení).

**Chyby a meze:** Chyba gitu vyhodí `CalledProcessError`.

**Volající a návaznosti:** `test_zb1_docs_md_bez_uzivatelskeho_jmena_v_cestach_2026_11_05`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-1f5037db7c9c7b58"></a>
### `test_zb1_docs_md_bez_uzivatelskeho_jmena_v_cestach_2026_11_05`

**ID:** `SYMBOL-1f5037db7c9c7b58` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8o_backlog_bez_jmena_uzivatele_v_cestach_2026_11_06.py:52–64`

```python
def test_zb1_docs_md_bez_uzivatelskeho_jmena_v_cestach_2026_11_05():
```

**Účel:** Hlídá, že žádný sledovaný dokument ve `docs` (mimo výjimky) neobsahuje cestu s uživatelským jménem.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Souborů musí být víc než 100 (pojistka, že git něco vrátil). U každého existujícího souboru spočítá `_nalezy_jmen` nad textem dekódovaným s náhradou neplatných bajtů; slovník nálezů musí být prázdný. Hlášení uvádí jen jména souborů a počty.

**Vedlejší účinky:** Čtení souborů; spuštění gitu.

**Chyby a meze:** Složky chráněné a generované jiným nástrojem se nekontrolují (viz `_sledovane_docs_md`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-e939b73ed53d44da"></a>
### `test_r8o_vzor_chyta_tvary_2026_11_06`

**ID:** `SYMBOL-e939b73ed53d44da` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8o_backlog_bez_jmena_uzivatele_v_cestach_2026_11_06.py:67–71`

```python
def test_r8o_vzor_chyta_tvary_2026_11_06():
```

**Účel:** Hlídá, které tvary cest vzor chytí a které ne.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `VZOR` musí najít cestu s obráceným lomítkem na disku C, tvar `/c/Users/…` a cestu s dopřednými lomítky na jiném disku (test zkouší disk D). Nesmí najít zástupné tvary `<uživatel>`, `<vy>`, `%USERPROFILE%` ani výpustku.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-6f49b7dbf123b975"></a>
### `test_v3d_ukazkova_jmena_jen_vyjmenovana_2026_11_18`

**ID:** `SYMBOL-6f49b7dbf123b975` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8o_backlog_bez_jmena_uzivatele_v_cestach_2026_11_06.py:74–80`

```python
def test_v3d_ukazkova_jmena_jen_vyjmenovana_2026_11_18():
```

**Účel:** Hlídá, že výjimku mají jen vyjmenovaná ukázková jména z návodů a zkoušek ve virtuálním stroji.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `_nalezy_jmen` musí dát 0 pro obecné slovo „uzivatel“ (i s interpunkcí za ním), pro vymyšlené jméno místního účtu ve virtuálním stroji s diakritikou a mezerou a pro jeho poškozené tvary z doslovné chybové hlášky. Pro jiné jméno a pro podobné slovo „uzivatelka“ musí dát 1.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_run8_verejne_navody_bez_serveru_autora_2026_11_05.py`

Soubor má 76 řádků (SHA-256 obsahu v LF `2514804c303130d24182977a1112cfb14f94e9dffa6c0f609e903458911ba778`). Přidal ho commit `18424090e` (5. 11. 2026); dál ho měnil commit `9aa86b219` (5. 11. 2026). Modul z 5. 11. 2026 hlídá, že veřejné návody a texty exportu neprozrazují, na čem běží server autora, a README stěhování neradí prázdný soubor prostředí compose. Konstanty modulu jsou cesta k repozitáři, tři zakázané vzory a výraz `_TEXTOVE` pro textové soubory. Definic: 5, z toho 3 testy; testy celkem: 3 případy.

<a id="symbol-1195e9d70fe7c819"></a>
### `_verejne_navody`

**ID:** `SYMBOL-1195e9d70fe7c819` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run8_verejne_navody_bez_serveru_autora_2026_11_05.py:24–25`

```python
def _verejne_navody() -> list[Path]:
```

**Účel:** Vrátí veřejné návody vlastního serveru.

**Vstupy:** Bez parametrů.

**Výstup:** Seřazený seznam souborů `docs/self-host/NAVOD-*.md`.

**Postup:** Glob nad složkou.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Prázdný seznam test zachytí.

**Volající a návaznosti:** `test_verejne_navody_nezminuji_server_autora_2026_11_05`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-5d66db8e28f2b9b9"></a>
### `test_verejne_navody_nezminuji_server_autora_2026_11_05`

**ID:** `SYMBOL-5d66db8e28f2b9b9` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run8_verejne_navody_bez_serveru_autora_2026_11_05.py:28–35`

```python
def test_verejne_navody_nezminuji_server_autora_2026_11_05():
```

**Účel:** Hlídá, že veřejné návody neprozrazují, na čem běží server autora.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Každý řádek každého návodu porovná se třemi vzory konstanty `ZAKAZANE` („server“ v pádech následované slovem „projektu“, „majitele“ nebo „autora“, bez ohledu na velikost písmen). Seznam návodů nesmí být prázdný a nálezy (soubor a řádek) musí být prázdné.

**Vedlejší účinky:** Čtení souborů.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-45dc227dbfed4249"></a>
### `_exportovane_texty`

**ID:** `SYMBOL-45dc227dbfed4249` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run8_verejne_navody_bez_serveru_autora_2026_11_05.py:42–55`

```python
def _exportovane_texty() -> list[str]:
```

**Účel:** Vrátí textové soubory, které jdou do veřejného exportu.

**Vstupy:** Bez parametrů.

**Výstup:** Seřazený seznam relativních cest.

**Postup:** Dočasně přidá `tools/export` do `sys.path`, načte modul `allowlist` a cestu zase odebere. Z `git ls-files` a seznamů `allowlist-core.txt` a `allowlist-garmin.txt` (`al.nacti(…).rozres(…).mapa`) sestaví množinu exportovaných cest a ponechá existující soubory, které podle `_TEXTOVE` jsou textové dokumenty nebo vzory (`.md`, `.txt`, `.yml`, `.conf`, `.example`, `.toml`, `.ini` a README).

**Vedlejší účinky:** Načtení modulu nástroje exportu; spuštění gitu (jen čtení).

**Chyby a meze:** Chyba gitu vyhodí `CalledProcessError`.

**Volající a návaznosti:** `test_r8_d5_exportovane_texty_nezminuji_server_autora_2026_11_06`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-0fa324e6036de200"></a>
### `test_r8_d5_exportovane_texty_nezminuji_server_autora_2026_11_06`

**ID:** `SYMBOL-0fa324e6036de200` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run8_verejne_navody_bez_serveru_autora_2026_11_05.py:58–69`

```python
def test_r8_d5_exportovane_texty_nezminuji_server_autora_2026_11_06():
```

**Účel:** Hlídá totéž pravidlo ve všech textových souborech celého exportu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Bez `tools/export/allowlist.py` (veřejný klon) se přeskočí. Textů musí být víc než 50; žádný řádek nesmí pasovat na `ZAKAZANE`.

**Vedlejší účinky:** Čtení souborů; viz `_exportovane_texty`.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-7db50db177f17cb2"></a>
### `test_stehovani_readme_neradi_compose_env_pomlcku_2026_11_05`

**ID:** `SYMBOL-7db50db177f17cb2` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run8_verejne_navody_bez_serveru_autora_2026_11_05.py:72–76`

```python
def test_stehovani_readme_neradi_compose_env_pomlcku_2026_11_05():
```

**Účel:** Hlídá, že README stěhování neradí `GB_COMPOSE_ENV=-` a nezmiňuje server majitele.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V `deploy/stehovani/README.md` nesmí být řádek s `GB_COMPOSE_ENV=-` bez slova „Nikdy“ a text malými písmeny nesmí obsahovat „server majitele“. Docstring vysvětluje, že compose by pak bral hodnoty z nepoužívaného `docker/.env`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_r8_b5_navod_vymeny_klicu_2026_11_06.py`

Soubor má 38 řádků (SHA-256 obsahu v LF `f12d7afab4ca608806690617cb9dd92bfbddffb8d2b1495c22708d3a64a9addd`). Přidal ho commit `5fc27507c` (5. 11. 2026) a od té doby se nezměnil. Modul z 5. 11. 2026 (název souboru nese datum 6. 11.) hlídá provozní návod výměny přístupových klíčů, část hesla databáze: rychlé provedení kroků, restart kontejneru databáze, heslo mimo argumenty a logy a `--env-file` u každého `docker compose`. Konstanta `_NAVOD` je cesta k návodu. Definic: 4, z toho 3 testy; testy celkem: 3 případy.

<a id="symbol-ef9c4dbff8e7e2d9"></a>
### `_text`

**ID:** `SYMBOL-ef9c4dbff8e7e2d9` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8_b5_navod_vymeny_klicu_2026_11_06.py:18–19`

```python
def _text() -> str:
```

**Účel:** Přečte provozní návod výměny přístupových klíčů.

**Vstupy:** Bez parametrů.

**Výstup:** Text návodu.

**Postup:** Čtení v UTF-8.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící soubor vyhodí `FileNotFoundError`.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-2e893b2a0c571748"></a>
### `test_r8_b5_heslo_nikdy_jako_argument_ani_do_logu_postgresu_2026_11_06`

**ID:** `SYMBOL-2e893b2a0c571748` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8_b5_navod_vymeny_klicu_2026_11_06.py:22–26`

```python
def test_r8_b5_heslo_nikdy_jako_argument_ani_do_logu_postgresu_2026_11_06():
```

**Účel:** Hlídá, že návod nepředává heslo databáze v argumentu `psql` a nenechá ho zapsat do logu PostgreSQL.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Text nesmí obsahovat `-c "ALTER USER` ani tvar s apostrofem. Musí obsahovat `log_min_error_statement = panic`, `log_statement = none` a `ON_ERROR_STOP=1`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Kontroluje text návodu, ne jeho provedení. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-b7c65fc4de6da0a8"></a>
### `test_r8_b5_navod_rika_rychle_za_sebou_a_restart_databaze_2026_11_06`

**ID:** `SYMBOL-b7c65fc4de6da0a8` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8_b5_navod_vymeny_klicu_2026_11_06.py:29–32`

```python
def test_r8_b5_navod_rika_rychle_za_sebou_a_restart_databaze_2026_11_06():
```

**Účel:** Hlídá, že návod upozorní na výpadek spojení a na restart kontejneru databáze.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Text musí obsahovat „rychle za sebou“ a „i kontejner databáze“.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-2b37c2a6913c8bfe"></a>
### `test_r8_b5_compose_v_navodu_vzdy_s_env_file_2026_11_06`

**ID:** `SYMBOL-2b37c2a6913c8bfe` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8_b5_navod_vymeny_klicu_2026_11_06.py:35–38`

```python
def test_r8_b5_compose_v_navodu_vzdy_s_env_file_2026_11_06():
```

**Účel:** Hlídá, že každý `docker compose` v návodu má `--env-file`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Žádný řádek nesmí obsahovat `docker compose`, za kterým po mezerách následuje něco jiného než `--env-file`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_r8o_b1_navod_vymeny_prazdna_promenna_2026_11_06.py`

Soubor má 128 řádků (SHA-256 obsahu v LF `66633d3341a593ad142b782d6352ffa9d4daab8bf126fc987123df38e299e7c8`). Přidal ho commit `77fa9cbfb` (5. 11. 2026); dál ho měnil commit `3c73337d9` (5. 11. 2026). Modul z 5. 11. 2026 (název souboru nese datum 6. 11.) hlídá v témž návodu pojistku proti prázdné proměnné: prázdné heslo by databázi heslo smazalo a prázdný klíč by se zapsal do `.env`. Kontroluje staticky a, je-li k dispozici bash, i spuštěním zápisových řádků. Konstanty modulu: cesta k návodu, očekávané délky `_DELKA` (48 a 64 znaků) a vymyšlený text `.env` `_ENV`. Definic: 9, z toho 4 testy; testy celkem: 6 případů.

<a id="symbol-d1de18a8cae6e9d6"></a>
### `_radky_kodu`

**ID:** `SYMBOL-d1de18a8cae6e9d6` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8o_b1_navod_vymeny_prazdna_promenna_2026_11_06.py:26–34`

```python
def _radky_kodu() -> list[str]:
```

**Účel:** Vrátí řádky z bloků kódu v návodu výměny klíčů.

**Vstupy:** Bez parametrů.

**Výstup:** Seznam řádků bez okrajových mezer.

**Postup:** Prochází návod a přepíná stav na každém řádku, který začíná trojicí zpětných apostrofů; řádky uvnitř bloku ukládá.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Neuzavřený blok bere všechny další řádky.

**Volající a návaznosti:** `_zapisove_radky`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-41d2f6cdb08f9b03"></a>
### `_zapisove_radky`

**ID:** `SYMBOL-41d2f6cdb08f9b03` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8o_b1_navod_vymeny_prazdna_promenna_2026_11_06.py:37–46`

```python
def _zapisove_radky(promenna: str) -> list[str]:
```

**Účel:** Vybere řádky kódu, které hodnotu proměnné zapisují.

**Vstupy:** `promenna`: jméno proměnné.

**Výstup:** Seznam řádků.

**Postup:** Ponechá řádky z `_radky_kodu`, které obsahují `${<proměnná>}` a nezačínají `grep -c` (kontrola) ani `<proměnná>=` (vygenerování hodnoty).

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-6212d78c24b468ca"></a>
### `_pojistka`

**ID:** `SYMBOL-6212d78c24b468ca` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8o_b1_navod_vymeny_prazdna_promenna_2026_11_06.py:49–50`

```python
def _pojistka(promenna: str) -> str:
```

**Účel:** Vrátí začátek pojistky proti prázdné proměnné.

**Vstupy:** `promenna`.

**Výstup:** Text `: "${<proměnná>:?`.

**Postup:** Formátování řetězce.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-b7e708f7622fc4e5"></a>
### `test_r8o_b1_kazdy_zapis_zacina_pojistkou_2026_11_06`

**ID:** `SYMBOL-b7e708f7622fc4e5` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8o_b1_navod_vymeny_prazdna_promenna_2026_11_06.py:54–60`

```python
def test_r8o_b1_kazdy_zapis_zacina_pojistkou_2026_11_06(promenna):
```

**Dekorátory:** `@pytest.mark.parametrize('promenna', sorted(_DELKA))` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že každý řádek návodu, který zapisuje nové heslo databáze nebo nový klíč, začíná pojistkou proti prázdné hodnotě a kontrolou délky.

**Vstupy:** Parametrizace `promenna` (dva případy: `NOVE_DB` a `NOVY_KLIC` ze seřazených klíčů `_DELKA`).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zápisových řádků musí být aspoň jeden. Každý musí začínat `_pojistka` a obsahovat `[ "${#<proměnná>}" -eq <délka> ] && ` s délkou 48 nebo 64 podle `_DELKA`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, dva případy.

<a id="symbol-e916a80bef84bc6e"></a>
### `test_r8o_b1_navrat_se_starym_heslem_ma_pojistku_2026_11_06`

**ID:** `SYMBOL-e916a80bef84bc6e` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8o_b1_navod_vymeny_prazdna_promenna_2026_11_06.py:63–65`

```python
def test_r8o_b1_navrat_se_starym_heslem_ma_pojistku_2026_11_06():
```

**Účel:** Hlídá, že i návrat ke starému heslu má pojistku.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Text návodu musí obsahovat pojistku pro `STARE_DB`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-91dc2544cd7fefc0"></a>
### `_bash`

**ID:** `SYMBOL-91dc2544cd7fefc0` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8o_b1_navod_vymeny_prazdna_promenna_2026_11_06.py:68–79`

```python
def _bash() -> str | None:
```

**Účel:** Najde GNU bash.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta k bashi, nebo `None`.

**Postup:** Zkusí pevnou cestu bashe z instalace Gitu pro Windows a `shutil.which("bash")`. U existující cesty spustí `--version` s limitem 20 sekund; přijme ji, když skončí kódem 0 a výstup obsahuje „GNU bash“. `OSError` a překročení limitu přeskočí.

**Vedlejší účinky:** Spuštění bashe s `--version`.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `test_r8o_b1_prazdna_promenna_nic_nezmeni_spustenim_2026_11_06`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-476a3f10d8e37e1d"></a>
### `_spust`

**ID:** `SYMBOL-476a3f10d8e37e1d` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8o_b1_navod_vymeny_prazdna_promenna_2026_11_06.py:87–102`

```python
def _spust(bash: str, tmp: Path, radek: str, promenna: str, hodnota: str | None):
```

**Účel:** Pustí jeden zápisový řádek návodu v bashi nad dočasnou složkou a vrátí, co se změnilo.

**Vstupy:** `bash`, `tmp`, `radek`, `promenna`, `hodnota` (`None` = proměnná nenastavená).

**Výstup:** Trojice: text `.env`, text souboru klíče a zda se zavolal docker.

**Postup:** Zapíše vymyšlený `.env` (konstanta `_ENV`) a soubor klíče `.config/glucobite-dashboard/service-key`, smaže záznam volání. Skript bashe nahradí `docker` funkcí, která přečte vstup a zapíše „DOCKER“, nastaví nebo zruší proměnnou a provede řádek. Běží s `HOME` v dočasné složce, bez proměnných z `_DELKA` z prostředí a s limitem 60 sekund.

**Vedlejší účinky:** Zápis do dočasné složky; spuštění bashe.

**Chyby a meze:** Návratový kód bashe se nekontroluje; rozhoduje stav souborů.

**Volající a návaznosti:** `test_r8o_b1_prazdna_promenna_nic_nezmeni_spustenim_2026_11_06`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-c989afc999b170fb"></a>
### `test_r8o_b1_prazdna_promenna_nic_nezmeni_spustenim_2026_11_06`

**ID:** `SYMBOL-c989afc999b170fb` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8o_b1_navod_vymeny_prazdna_promenna_2026_11_06.py:106–122`

```python
def test_r8o_b1_prazdna_promenna_nic_nezmeni_spustenim_2026_11_06(promenna, tmp_path):
```

**Dekorátory:** `@pytest.mark.parametrize('promenna', sorted(_DELKA))` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá spuštěním, že zápisový řádek s prázdnou, krátkou nebo nenastavenou proměnnou nic nezmění a se správnou délkou zápis proběhne.

**Vstupy:** Parametrizace `promenna` (dva případy); `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Bez GNU bashe se přeskočí. Pro hodnoty nenastaveno, prázdný řetězec a „abc“ musí každý zápisový řádek nechat `.env` i klíč beze změny a docker nezavolat. S hodnotou správné délky z písmen „a“ musí aspoň jeden řádek něco změnit (pojistka neblokuje vše).

**Vedlejší účinky:** Viz `_spust`.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, dva případy.

<a id="symbol-578fc711caa0d7bd"></a>
### `test_r8o_b3_navod_rika_ze_sed_grep_vidi_heslo_v_ps_2026_11_06`

**ID:** `SYMBOL-578fc711caa0d7bd` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_r8o_b1_navod_vymeny_prazdna_promenna_2026_11_06.py:125–128`

```python
def test_r8o_b3_navod_rika_ze_sed_grep_vidi_heslo_v_ps_2026_11_06():
```

**Účel:** Hlídá, že návod přizná, že `sed` a `grep` dostávají heslo jako argument.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Text musí obsahovat „ve výpisu procesů (`ps`)“.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.
