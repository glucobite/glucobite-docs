# Testy skriptů: ID aplikace z otisku podpisového klíče a brány skriptu build-apk.ps1

[Reference](../README.md) · [ID aplikace z otisku klíče](../mobile/id-aplikace-a-otisk.md) · [Skript sestavení APK](../provoz/build-apk-skript.md)

Tři testové moduly skriptů z 29. 10. až 11. 11. 2026 hlídají ID aplikace Android: ID odvozené z otisku podpisového klíče ve skriptu Gradlu, stráž ID autora projektu a výjimku `GB_MAJITEL_APP_ID`, která se po buildu uklidí. Dál brány skriptu `mobile/build-apk.ps1`: změna ID, kontrola generované lokalizace a přesný tvar adresy serveru. Vymyšlená hesla, otisky, adresy a ID ze zdroje stránka neuvádí.

Stránka popisuje 36 definic 3 modulů s 40 případy testů. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu a spuštění; hranice definic určil modul `ast` nad textem souboru, křížově ověřené odsazením. Karty jsou definice modulu a metody tříd; vnořené funkce a anonymní funkce jsou součástí karty rodiče a konstanty modulů popisuje úvod oddílu souboru. Seznamy případů parametrizace jsou v dekorátorech zkrácené na počet. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`).

## Soubor `scripts/tests/test_bu_build_apk_appid_l10n_adresa_2026_10_29.py`

Soubor má 300 řádků (SHA-256 obsahu v LF `f3e5c3480781bf690fb42ad951f734efd92eb42eabfbcfcc40fd6845ce45e251`). Přidal ho commit `23c6a581f` (29. 10. 2026), později ho upravily commity `5b19dbe70` (3. 11. 2026), `37f73eb45` (9. 11. 2026) a `b10ef3b3d` (11. 11. 2026). Hlídá čtyři brány skriptu `mobile/build-apk.ps1` z 29. 10. 2026: změna ID aplikace zastaví build bez výslovného povolení (Android by jinou aplikaci nainstaloval vedle staré bez dat), rozdíl generované lokalizace jen v mezerách dostane vlastní radu, ZIP bez gitu jasnou větu a adresa serveru musí končit přesně (`\z`, rozlišení velikosti písmen). Od 9. 11. 2026 hlídá i výjimku Gradlu pro ID autora. Bloky se vyříznou ze skriptu a spustí v PowerShellu se zástupnými funkcemi `Die`, `Ok` a `Warn` (konstanta `_STUB`); bez PowerShellu se dynamické testy přeskočí (značka `_PS`). Konstanty modulu: `_REPO`, `_PS1` (skript) a `_PRIRUCKA` (příručka 15). Vymyšlené adresy, otisky a ID ze zdroje stránka neuvádí. Definic: 18, z toho 9 testů; testy celkem: 29 případů.

**Platnost:** Testový kód repozitáře ve složce `scripts/tests/`; testy nejsou součástí žádného vydání. Skript `mobile/build-apk.ps1` je nástroj repozitáře, kterým se APK sestavuje ručně na PC; skript Gradlu `mobile/android/gradle/gb-application-id.gradle` a `mobile/android/app/build.gradle.kts` se uplatňují při sestavení. Všechny tři soubory jsou na HEAD `60cfb7572` shodné s revizemi APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a 1.47.0+63 (`527494428`, sestavené, nainstalované, instalace nahlášena 19. 11. 2026); testový soubor je shodný s oběma revizemi. Příručka 15 v `docs/` je dokumentace repozitáře, ne součást vydání.

<a id="symbol-638d410d16f1086f"></a>
### `_t`

**ID:** `SYMBOL-638d410d16f1086f` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_bu_build_apk_appid_l10n_adresa_2026_10_29.py:35–36`

```python
def _t() -> str:
```

**Účel:** Přečte skript `mobile/build-apk.ps1` jako text.

**Vstupy:** Bez parametrů; konstanta `_PS1`.

**Výstup:** Text skriptu.

**Postup:** Jen `read_text` v UTF-8.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící soubor vyvolá výjimku.

**Volající a návaznosti:** Ostatní pomocné funkce a statické testy modulu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-ee88d1e4d9d06180"></a>
### `_usek`

**ID:** `SYMBOL-ee88d1e4d9d06180` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_bu_build_apk_appid_l10n_adresa_2026_10_29.py:39–42`

```python
def _usek(zac: str, kon: str) -> str:
```

**Účel:** Vyřízne ze skriptu úsek od počátečního po koncový text včetně.

**Vstupy:** `zac`, `kon`: hledané texty.

**Výstup:** Úsek skriptu.

**Postup:** Najde první výskyt `zac` a za ním první `kon`; vrátí text mezi nimi i s `kon`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Chybějící text vyvolá `ValueError`.

**Volající a návaznosti:** `_blok_appid` a `_blok_l10n`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-85131956c670653f"></a>
### `_powershell`

**ID:** `SYMBOL-85131956c670653f` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_bu_build_apk_appid_l10n_adresa_2026_10_29.py:45–46`

```python
def _powershell() -> str | None:
```

**Účel:** Najde spustitelný PowerShell.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta k `powershell` nebo `pwsh`, nebo `None`.

**Postup:** `shutil.which` nejdřív pro `powershell`, pak pro `pwsh`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_spust`, značka `_PS` a test výjimky ID autora.

**Čas a životní cyklus:** Synchronní; značka `_PS` ji volá už při importu modulu.

<a id="symbol-bbbf8dda634c74c9"></a>
### `_spust`

**ID:** `SYMBOL-bbbf8dda634c74c9` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_bu_build_apk_appid_l10n_adresa_2026_10_29.py:57–68`

```python
def _spust(telo: str, tmp_path: Path, env: dict | None = None) -> subprocess.CompletedProcess:
```

**Účel:** Spustí kousek PowerShellu se zástupnými funkcemi `Die`, `Ok` a `Warn`.

**Vstupy:** `telo`: kód; `tmp_path`: dočasná složka; `env`: další proměnné prostředí.

**Výstup:** `subprocess.CompletedProcess`.

**Postup:** Zapíše do `t.ps1` konstantu `_STUB` (zástupné `Die` vypíše řádek `DIE|…` a skončí kódem 1, `Ok` a `Warn` vypíšou `OK|…` a `WARN|…`) a za ni `telo`. Z kopie prostředí odebere `GB_POVOLIT_ZMENU_APPID` a `GB_MAJITEL_APP_ID`, přidá `env` a spustí PowerShell s `-NoProfile -NonInteractive -ExecutionPolicy Bypass -File` s limitem 120 s.

**Vedlejší účinky:** Zápis dočasného skriptu a spuštění PowerShellu.

**Chyby a meze:** Bez PowerShellu by volání selhalo; testy ho chrání značkou `_PS`.

**Volající a návaznosti:** Testy chování modulu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-a97b0591ebc9242b"></a>
### `_blok_appid`

**ID:** `SYMBOL-a97b0591ebc9242b` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_bu_build_apk_appid_l10n_adresa_2026_10_29.py:77–79`

```python
def _blok_appid() -> str:
```

**Účel:** Vyřízne ze skriptu blok brány ID aplikace.

**Vstupy:** Bez parametrů.

**Výstup:** Text bloku.

**Postup:** Úsek od přiřazení `$GbAppIdAutora` po koncový komentář bloku; podle komentáře blok od 9. 11. 2026 končí až výjimkou ID autora pro Gradle.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Chybějící značka vyvolá `ValueError`.

**Volající a návaznosti:** `test_bu1_staticky_2026_10_29` a `_appid`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-546f5f76a13f400d"></a>
### `test_bu1_staticky_2026_10_29`

**ID:** `SYMBOL-546f5f76a13f400d` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_bu_build_apk_appid_l10n_adresa_2026_10_29.py:82–92`

```python
def test_bu1_staticky_2026_10_29():
```

**Účel:** Hlídá text brány ID aplikace ve skriptu a její pořadí vůči buildu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Blok musí obsahovat soubor `logs\apk-application-id.txt`, podmínku na `$env:GB_POVOLIT_ZMENU_APPID` a větu, že APK by se nainstalovalo vedle staré aplikace bez dat. Brána musí ležet před krokem `flutter build apk --release` a zápis použitého ID do souboru až za ním.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-b0b433bfc4f1daa9"></a>
### `_appid`

**ID:** `SYMBOL-b0b433bfc4f1daa9` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_bu_build_apk_appid_l10n_adresa_2026_10_29.py:95–113`

```python
def _appid(tmp_path: Path, config_id: str | None, minule: str | None, otisk: bool, povolit: bool = False) -> subprocess.CompletedProcess:
```

**Účel:** Připraví dočasné prostředí a spustí blok brány ID aplikace ze skriptu.

**Vstupy:** `tmp_path`; `config_id`: ID v konfiguraci (nebo chybí); `minule`: ID z minulého buildu (nebo chybí); `otisk`: zda existuje soubor otisku podpisu; `povolit`: zda je změna povolena.

**Výstup:** `subprocess.CompletedProcess`.

**Postup:** V `logs` založí podle parametrů soubor minulého ID a soubor otisku (vymyšlený otisk), zapíše dočasnou konfiguraci s vymyšlenou adresou serveru a případně s `GB_APPLICATION_ID`. Sestaví tělo, které nastaví `$RepoRoot`, načte konfiguraci a cestu k otisku, připojí `_blok_appid()` a spustí ho přes `_spust`, případně s `GB_POVOLIT_ZMENU_APPID=1`.

**Vedlejší účinky:** Zápis dočasných souborů, spuštění PowerShellu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `test_bu1_chovani_2026_10_29` a `test_run9_vyjimka_jen_pro_vyslovne_id_autora_2026_11_09`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-473f617c1ec5b787"></a>
### `test_bu1_chovani_2026_10_29`

**ID:** `SYMBOL-473f617c1ec5b787` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_bu_build_apk_appid_l10n_adresa_2026_10_29.py:133–136`

```python
def test_bu1_chovani_2026_10_29(config_id, minule, otisk, povolit, projde, kus, tmp_path):
```

**Dekorátory:** `@_PS` · `@pytest.mark.parametrize(('config_id', 'minule', 'otisk', 'povolit', 'projde', 'kus'), [7 případů], ids=['prvni-build-odvozene', 'prazdne-majitel-zapomnel-stop', 'stejne-s-mezerami', 'zmena-stop', 'pred-bu1-bylo-vychozi', 'prvni-build-vlastni', 'zmena-povolena'])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Ověřuje chování brány ID aplikace ve skutečném bloku skriptu v sedmi situacích.

**Vstupy:** `config_id`, `minule`, `otisk`, `povolit`, `projde`, `kus`: sedm případů (první build s odvozeným ID, prázdné ID u minulého ID autora, stejné ID s mezerami, změna ID, build před zavedením brány, první build s vlastním ID a povolená změna); `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zavolá `_appid`; návratový kód 0 musí odpovídat `projde` a výstup obsahovat očekávaný kus (použité ID nebo hlášku změny). Podle komentáře od 9. 11. 2026 znamená prázdné ID odvození z otisku klíče, ne výchozí ID autora.

**Vedlejší účinky:** Dočasné soubory v `tmp_path`.

**Chyby a meze:** Bez PowerShellu (`powershell` ani `pwsh` v cestě) se test přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test. Značka `_PS`.

<a id="symbol-06833e9fb92c8b51"></a>
### `test_run9_vyjimka_jen_pro_vyslovne_id_autora_2026_11_09`

**ID:** `SYMBOL-06833e9fb92c8b51` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_bu_build_apk_appid_l10n_adresa_2026_10_29.py:149–166`

```python
def test_run9_vyjimka_jen_pro_vyslovne_id_autora_2026_11_09(config_id, vyjimka, tmp_path):
```

**Dekorátory:** `@_PS` · `@pytest.mark.parametrize(('config_id', 'vyjimka'), [7 případů], ids=['autor', 'autor-mezery', 'autor-pripona', 'prazdne', 'chybi', 'vlastni', 'podobne-ne'])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že blok nastaví výjimku Gradlu `GB_MAJITEL_APP_ID` jen pro výslovné ID autora.

**Vstupy:** `config_id`, `vyjimka`: sedm případů (ID autora, s mezerami, s příponou, prázdné, chybějící, vlastní a podobné ID); `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zavolá `_appid` jen kvůli přípravě `t.ps1`, připojí výpis hodnoty `GB_MAJITEL_APP_ID` a skript spustí znovu. Když výjimka nemá platit, nastaví proměnnou předem na `1`, protože zbytek z dřívějška se musí smazat. Výpis hodnoty `1` musí odpovídat `vyjimka`; u prázdného nebo chybějícího ID musí výstup hlásit ID odvozené z podpisového klíče.

**Vedlejší účinky:** Dočasné soubory v `tmp_path`.

**Chyby a meze:** Bez PowerShellu (`powershell` ani `pwsh` v cestě) se test přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test. Značka `_PS`.

<a id="symbol-d565590e4e37566e"></a>
### `test_run9_vyjimka_se_po_buildu_maze_a_skript_neni_v_exportu_2026_11_09`

**ID:** `SYMBOL-d565590e4e37566e` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_bu_build_apk_appid_l10n_adresa_2026_10_29.py:169–182`

```python
def test_run9_vyjimka_se_po_buildu_maze_a_skript_neni_v_exportu_2026_11_09():
```

**Účel:** Hlídá úklid výjimky po buildu a to, že skript `build-apk.ps1` do veřejného exportu nepatří.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Komentář o platnosti výjimky jen pro build leží za krokem `flutter build apk --release` a do 200 znaků za ním je `Remove-Item Env:GB_MAJITEL_APP_ID`. Pak načte modul `allowlist` nástroje exportu v `tools/export` a seznam `allowlist-core.txt`: `mobile/build-apk.ps1` v mapě exportu není, skript Gradlu `mobile/android/gradle/gb-application-id.gradle` ano.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte skript jako text; modul allowlistu exportu importuje (je v soukromé složce `tools/export`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-7f1cff09f595fa45"></a>
### `_blok_l10n`

**ID:** `SYMBOL-7f1cff09f595fa45` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_bu_build_apk_appid_l10n_adresa_2026_10_29.py:188–189`

```python
def _blok_l10n() -> str:
```

**Účel:** Vyřízne ze skriptu blok kontroly generované lokalizace.

**Vstupy:** Bez parametrů.

**Výstup:** Text bloku.

**Postup:** Úsek od přiřazení `$L10nGitKlonVeta` po hlášku `Ok`, že `mobile/lib/l10n` se shoduje s repozitářem.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Chybějící text vyvolá `ValueError`.

**Volající a návaznosti:** `test_bu3_bu4_staticky_2026_10_29` a `_l10n`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-72919c3d16ac3232"></a>
### `test_bu3_bu4_staticky_2026_10_29`

**ID:** `SYMBOL-72919c3d16ac3232` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_bu_build_apk_appid_l10n_adresa_2026_10_29.py:192–202`

```python
def test_bu3_bu4_staticky_2026_10_29():
```

**Účel:** Hlídá text kontroly generované lokalizace a návod v příručce.

**Vstupy:** Bez parametrů; konstanta `_PRIRUCKA` (příručka 15 o sestavení APK).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Blok obsahuje větu, že kontrola potřebuje git klon, příkazy `rev-parse --is-inside-work-tree`, `diff --quiet -w -- mobile/lib/l10n` a radu `python mobile/tool/l10n_gen.py --check`. Dřívější hláška „git nenalezen“ s větou o chybě 1224 ve skriptu už není. Příručka zmiňuje git klon i ZIP.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-7591c9953b4b7c98"></a>
### `_git`

**ID:** `SYMBOL-7591c9953b4b7c98` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_bu_build_apk_appid_l10n_adresa_2026_10_29.py:205–209`

```python
def _git(*a, cwd: Path):
```

**Účel:** Spustí git v zadané složce s vymyšlenou identitou autora.

**Vstupy:** `*a`: argumenty gitu; `cwd`: složka.

**Výstup:** Nic.

**Postup:** Doplní do prostředí jméno a e-mail autora a commiteru (vymyšlené, zde se neuvádějí) a spustí git s `check=True`.

**Vedlejší účinky:** Spuštění gitu v dočasném repozitáři.

**Chyby a meze:** Nenulový kód vyvolá `CalledProcessError`.

**Volající a návaznosti:** `_l10n`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-6bc5242d3f82a940"></a>
### `_l10n`

**ID:** `SYMBOL-6bc5242d3f82a940` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_bu_build_apk_appid_l10n_adresa_2026_10_29.py:212–231`

```python
def _l10n(tmp_path: Path, zmena: str | None, klon: bool = True) -> subprocess.CompletedProcess:
```

**Účel:** Připraví dočasný repozitář s generovanou lokalizací a spustí blok kontroly ze skriptu.

**Vstupy:** `tmp_path`; `zmena`: `None`, `mezery` nebo `obsah`; `klon`: zda vytvořit git klon.

**Výstup:** `subprocess.CompletedProcess`.

**Postup:** Založí soubor `app_localizations.dart`, s `klon` vytvoří repozitář (bez převodu konců řádků) a commit. Podle `zmena` soubor upraví jen v mezerách nebo v obsahu. Tělo nastaví `$RepoRoot` a zástupnou větu o chybě 1224, připojí `_blok_l10n()` a spustí ho přes `_spust`.

**Vedlejší účinky:** Zápis dočasných souborů, git a PowerShell.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `test_bu3_bu4_chovani_2026_10_29`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-46a524012db00e60"></a>
### `test_bu3_bu4_chovani_2026_10_29`

**ID:** `SYMBOL-46a524012db00e60` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_bu_build_apk_appid_l10n_adresa_2026_10_29.py:245–253`

```python
def test_bu3_bu4_chovani_2026_10_29(zmena, klon, projde, kus, ne, tmp_path):
```

**Dekorátory:** `@_PS` · `@pytest.mark.parametrize(('zmena', 'klon', 'projde', 'kus', 'ne'), [4 případy], ids=['shoda', 'jen-mezery', 'obsah', 'zip-bez-gitu'])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Ověřuje kontrolu generované lokalizace ve čtyřech situacích: shoda, rozdíl jen v mezerách, obsahový rozdíl a ZIP bez gitu.

**Vstupy:** `zmena`, `klon`, `projde`, `kus`, `ne`: čtyři případy; `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Bez gitu se test přeskočí. Zavolá `_l10n`; kód 0 odpovídá `projde`, výstup obsahuje `kus` a neobsahuje `ne`. Při rozdílu jen v mezerách musí výstup radit `python mobile/tool/l10n_gen.py --check`; obsahový rozdíl dostane větu o chybě 1224 a ZIP větu o potřebě git klonu.

**Vedlejší účinky:** Dočasný repozitář v `tmp_path`.

**Chyby a meze:** Bez PowerShellu (`powershell` ani `pwsh` v cestě) se test přeskočí. Bez gitu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test. Značka `_PS`.

<a id="symbol-2f107c7f9cd2fa68"></a>
### `test_bu7_staticky_2026_10_29`

**ID:** `SYMBOL-2f107c7f9cd2fa68` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_bu_build_apk_appid_l10n_adresa_2026_10_29.py:259–265`

```python
def test_bu7_staticky_2026_10_29():
```

**Účel:** Hlídá tvar kontroly adresy serveru ve skriptu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Skript obsahuje podmínku `-cnotmatch` (rozlišuje velikost písmen jako Gradle) se vzorem, který začíná `\A` a končí `\z`, a neobsahuje dřívější `-notmatch` ani vzor končící `$`. Podle komentáře z 3. 11. 2026 dřívější `-notmatch` pustil adresu s velkým „HTTPS“.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-dd729f73d986abdb"></a>
### `test_bu7_chovani_2026_10_29`

**ID:** `SYMBOL-dd729f73d986abdb` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_bu_build_apk_appid_l10n_adresa_2026_10_29.py:283–295`

```python
def test_bu7_chovani_2026_10_29(adresa, projde, tmp_path):
```

**Dekorátory:** `@_PS` · `@pytest.mark.parametrize(('adresa', 'projde'), [6 případů], ids=['ok', 'port', 'koncovy-lf', 'lomitko', 'http', 'velke-https'])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Ověřuje skutečné pravidlo adresy serveru ze skriptu na šesti adresách.

**Vstupy:** `adresa`, `projde`: šest případů (adresa, adresa s portem, s koncovým novým řádkem, s lomítkem, s `http` a s velkým `HTTPS`); vymyšlené adresy se zde neuvádějí; `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Ze skriptu vytáhne operátor i vzor (podle komentáře ne opsaný, ale skutečný), adresu zapíše do souboru bez převodu nového řádku a v PowerShellu ji porovná. Poslední řádek výstupu je `ANO` pro platnou adresu a `NE` pro ostatní; projdou jen první dvě.

**Vedlejší účinky:** Dočasné soubory v `tmp_path`.

**Chyby a meze:** Bez PowerShellu (`powershell` ani `pwsh` v cestě) se test přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test. Značka `_PS`.

<a id="symbol-c300ea680946b2c2"></a>
### `test_ps1_je_ascii_2026_10_29`

**ID:** `SYMBOL-c300ea680946b2c2` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_bu_build_apk_appid_l10n_adresa_2026_10_29.py:298–300`

```python
def test_ps1_je_ascii_2026_10_29():
```

**Účel:** Hlídá, že skript `build-apk.ps1` obsahuje jen znaky ASCII.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Seznam pozic znaků nad 127 musí být prázdný; hláška ukáže prvních pět pozic.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_run9_app_id_varianta_d_2026_11_09.py`

Soubor má 228 řádků (SHA-256 obsahu v LF `c11228a31b6807a6dc815b72b3aab2eeb36589d7993e32a71fb837cfad7bcc74`). Přidal ho commit `37f73eb45` (9. 11. 2026), později ho upravil commit `b10ef3b3d` (11. 11. 2026). Hlídá variantu D ID aplikace z 9. 11. 2026: kdo si aplikaci sestaví a nechá `GB_APPLICATION_ID` prázdné, dostane ID odvozené z prvních 12 znaků otisku SHA-256 certifikátu podpisového klíče, bez klíče záložní ladicí ID, s nečitelným klíčem zastavený release bez hesla ve výpisu a s ID autora zastavený release bez výjimky `GB_MAJITEL_APP_ID`. Testy spouštějí skutečný Gradle (wrapper repozitáře, offline) nad dočasným projektem se skutečným skriptem `gb-application-id.gradle` a klíčem vyrobeným `keytool`; bez JDK 17 až 24 nebo Gradlu se přeskočí (značka `_GRADLE_OK`). Konstanty modulu: `REPO`, `ANDROID`, `SKRIPT`, `GRADLE`, `GRADLEW`, `JAVA` a vymyšlené `HESLO` a `ALIAS` (zde se neuvádějí). Definic: 14, z toho 8 testů; testy celkem: 8 případů.

**Platnost:** Testový kód repozitáře ve složce `scripts/tests/`; testy nejsou součástí žádného vydání. Skript `mobile/build-apk.ps1` je nástroj repozitáře, kterým se APK sestavuje ručně na PC; skript Gradlu `mobile/android/gradle/gb-application-id.gradle` a `mobile/android/app/build.gradle.kts` se uplatňují při sestavení. Všechny tři soubory jsou na HEAD `60cfb7572` shodné s revizemi APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a 1.47.0+63 (`527494428`, sestavené, nainstalované, instalace nahlášena 19. 11. 2026); testový soubor je shodný s oběma revizemi.

<a id="symbol-8672487892182216"></a>
### `_gradle_spustitelny`

**ID:** `SYMBOL-8672487892182216` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_app_id_varianta_d_2026_11_09.py:35–51`

```python
def _gradle_spustitelny() -> Path | None:
```

**Účel:** Najde spustitelný Gradle pro test: z proměnné prostředí, z wrapperu v repozitáři nebo ze stažené distribuce wrapperu.

**Vstupy:** Bez parametrů; proměnná `GB_TEST_GRADLE`.

**Výstup:** Cesta, nebo `None`.

**Postup:** Má-li prostředí `GB_TEST_GRADLE`, vrátí ji. Jinak vrátí `gradlew` (ve Windows `gradlew.bat`) v `mobile/android`, pokud existuje (Flutter ho generuje a v gitu není). Jinak z `gradle-wrapper.properties` přečte verzi a typ distribuce a hledá ji ve složce wrapperu v domovské složce uživatele.

**Vedlejší účinky:** Čtení souborů.

**Chyby a meze:** Bez nalezené distribuce vrátí `None`.

**Volající a návaznosti:** Konstanta `GRADLEW` při importu modulu.

**Čas a životní cyklus:** Synchronní; volá se jednou při importu.

<a id="symbol-e182f23722bc71ea"></a>
### `_java_home`

**ID:** `SYMBOL-e182f23722bc71ea` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_app_id_varianta_d_2026_11_09.py:61–74`

```python
def _java_home() -> Path | None:
```

**Účel:** Najde JDK 17 až 24 s nástrojem `keytool`.

**Vstupy:** Bez parametrů; kandidáti `GB_TEST_JAVA_HOME`, výchozí složka JBR Android Studia a `JAVA_HOME`.

**Výstup:** Cesta k JDK, nebo `None`.

**Postup:** U každého kandidáta s `keytool` spustí `java -version` a vrátí první, jehož hlavní verze je 17 až 24. Komentář: Gradle 8.14 běží na JDK 17 až 24, JDK 25 ne.

**Vedlejší účinky:** Spouští `java -version`.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Konstanta `JAVA` při importu modulu.

**Čas a životní cyklus:** Synchronní; volá se jednou při importu.

<a id="symbol-ec8ecac878960235"></a>
### `test_gradle_aplikuje_skript_a_nema_vychozi_id_autora`

**ID:** `SYMBOL-ec8ecac878960235` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_app_id_varianta_d_2026_11_09.py:87–100`

```python
def test_gradle_aplikuje_skript_a_nema_vychozi_id_autora():
```

**Účel:** Hlídá, že `build.gradle.kts` aplikace bere ID ze skriptu Gradlu a nemá výchozí ID autora.

**Vstupy:** Bez parametrů; konstanty `GRADLE` a `SKRIPT`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `mobile/android/app/build.gradle.kts` aplikuje `../gradle/gb-application-id.gradle`, čte `extra["gbApplicationId"]`, nastaví `applicationId = gbApplicationId`, nemá výchozí ID `com.glucobite.mobile` a dál má `namespace = "com.glucobite.mobile"` (balíček Kotlinu ID aplikace nemění). Ve skriptu Gradlu se ID autora mimo komentáře vyskytuje jen jako stráž `gbIdAutora`, předpona je `app.glucobite.k` a délka otisku 12.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-b38f6202000a103a"></a>
### `test_skript_je_ascii`

**ID:** `SYMBOL-b38f6202000a103a` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_app_id_varianta_d_2026_11_09.py:103–105`

```python
def test_skript_je_ascii():
```

**Účel:** Hlídá, že skript Gradlu obsahuje jen znaky ASCII.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Každý znak `gb-application-id.gradle` má kód pod 128.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-9a5c3b51efe35177"></a>
### `klic`

**ID:** `SYMBOL-9a5c3b51efe35177` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_app_id_varianta_d_2026_11_09.py:112–125`

```python
def klic(tmp_path_factory):
```

**Dekorátory:** `@pytest.fixture(scope="module")`

**Účel:** Fixtura: vyrobí dočasné úložiště podpisového klíče a spočítá otisk jeho certifikátu.

**Vstupy:** `tmp_path_factory`. Dekorátor `@pytest.fixture(scope="module")`.

**Výstup:** Dvojice: cesta k úložišti `test.jks` a SHA-256 certifikátu v DER.

**Postup:** Bez JDK test přeskočí. `keytool -genkeypair` vytvoří úložiště PKCS12 s klíčem RSA 2048 platným dva dny, vymyšleným heslem a aliasem a vymyšleným jménem. `keytool -exportcert` vyexportuje certifikát a otisk spočítá `hashlib` nezávisle na Gradlu.

**Vedlejší účinky:** Spouští `keytool` a zapisuje do dočasné složky.

**Chyby a meze:** Chyba `keytool` vyvolá `CalledProcessError`.

**Volající a návaznosti:** Testy se skutečným Gradlem.

**Čas a životní cyklus:** Jednou za modul.

<a id="symbol-26d36a586d75ac3a"></a>
### `_projekt`

**ID:** `SYMBOL-26d36a586d75ac3a` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_app_id_varianta_d_2026_11_09.py:128–148`

```python
def _projekt(tmp: Path, config_id: str | None, jks: Path | None, heslo: str = HESLO) -> Path:
```

**Účel:** Založí dočasný projekt Android, který aplikuje skutečný skript Gradlu `gb-application-id.gradle`.

**Vstupy:** `tmp`; `config_id`: ID v konfiguraci (nebo konfigurace chybí); `jks`: úložiště klíče (nebo chybí); `heslo`: heslo do `key.properties`.

**Výstup:** Cesta ke složce `mobile/android` projektu.

**Postup:** Zapíše `settings.gradle.kts`, `gradle.properties` s malou pamětí, podle parametrů dočasnou konfiguraci s `GB_APPLICATION_ID` a `key.properties`. Soubor `app/build.gradle.kts` aplikuje skript z repozitáře a registruje úlohu `vypisId` (vypíše ID, jeho původ a otisk) a náhradní `assembleRelease`, která jen vypíše značku úspěchu.

**Vedlejší účinky:** Zápis dočasných souborů.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy se skutečným Gradlem.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-11dd6e134ae0196e"></a>
### `_gradle`

**ID:** `SYMBOL-11dd6e134ae0196e` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_app_id_varianta_d_2026_11_09.py:151–157`

```python
def _gradle(android: Path, uloha: str, majitel: bool = False) -> subprocess.CompletedProcess:
```

**Účel:** Spustí Gradle nad dočasným projektem offline.

**Vstupy:** `android`: složka projektu; `uloha`: jméno úlohy; `majitel`: zda nastavit `GB_MAJITEL_APP_ID=1`.

**Výstup:** `subprocess.CompletedProcess`.

**Postup:** Nastaví `JAVA_HOME` na nalezené JDK, odebere `GB_MAJITEL_APP_ID` a s `majitel` ho nastaví na `1`. Spustí `GRADLEW -p <projekt> --offline --console=plain <úloha>` s limitem 600 s.

**Vedlejší účinky:** Spouští Gradle.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy se skutečným Gradlem.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-d7ce3df85c1000f1"></a>
### `_id`

**ID:** `SYMBOL-d7ce3df85c1000f1` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_app_id_varianta_d_2026_11_09.py:160–163`

```python
def _id(p: subprocess.CompletedProcess) -> tuple[str, str, str]:
```

**Účel:** Vytáhne z výstupu úlohy `vypisId` ID aplikace, jeho původ a otisk.

**Vstupy:** `p`: výsledek Gradlu.

**Výstup:** Trojice textů.

**Postup:** Regulárním výrazem najde řádek `GBID=…|…|…`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Chybějící řádek test shodí.

**Volající a návaznosti:** Testy se skutečným Gradlem.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-be525572bd239fb5"></a>
### `test_prazdne_id_s_klicem_je_odvozene_z_otisku`

**ID:** `SYMBOL-be525572bd239fb5` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_app_id_varianta_d_2026_11_09.py:167–178`

```python
def test_prazdne_id_s_klicem_je_odvozene_z_otisku(tmp_path, klic):
```

**Dekorátory:** `@_GRADLE_OK`

**Účel:** Hlídá, že prázdné ID s podpisovým klíčem se odvodí z otisku certifikátu.

**Vstupy:** `tmp_path`, `klic`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Projekt s prázdným ID a klíčem: úloha `vypisId` projde, ID je `app.glucobite.k` a prvních 12 znaků otisku, nezačíná ID autora, původ je `otisk` a otisk se shoduje s nezávisle spočítaným. Heslo se ve výstupu neobjeví a náhradní `assembleRelease` projde.

**Vedlejší účinky:** Dočasný projekt a běh Gradlu.

**Chyby a meze:** Bez JDK 17 až 24 nebo Gradlu se přeskočí (značka `_GRADLE_OK`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test. Značka `_GRADLE_OK`.

<a id="symbol-2e94b8d7054a53b6"></a>
### `test_chybejici_config_s_klicem_je_odvozene`

**ID:** `SYMBOL-2e94b8d7054a53b6` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_app_id_varianta_d_2026_11_09.py:182–185`

```python
def test_chybejici_config_s_klicem_je_odvozene(tmp_path, klic):
```

**Dekorátory:** `@_GRADLE_OK`

**Účel:** Hlídá, že i bez konfiguračního souboru se ID s klíčem odvodí z otisku.

**Vstupy:** `tmp_path`, `klic`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Projekt bez konfigurace s klíčem: ID je odvozené z otisku a původ `otisk`.

**Vedlejší účinky:** Dočasný projekt a běh Gradlu.

**Chyby a meze:** Bez JDK nebo Gradlu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test. Značka `_GRADLE_OK`.

<a id="symbol-4594add3821d61c6"></a>
### `test_bez_klice_zalozni_ladici_id`

**ID:** `SYMBOL-4594add3821d61c6` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_app_id_varianta_d_2026_11_09.py:189–191`

```python
def test_bez_klice_zalozni_ladici_id(tmp_path):
```

**Dekorátory:** `@_GRADLE_OK`

**Účel:** Hlídá záložní ladicí ID, když chybí podpisový klíč.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Projekt s prázdným ID bez klíče: ID je `app.glucobite.debug`, původ `zalozni` a otisk prázdný.

**Vedlejší účinky:** Dočasný projekt a běh Gradlu.

**Chyby a meze:** Bez JDK nebo Gradlu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test. Značka `_GRADLE_OK`.

<a id="symbol-b19fc2adbc5bb265"></a>
### `test_spatne_heslo_ladici_projde_release_stop_bez_hesla`

**ID:** `SYMBOL-b19fc2adbc5bb265` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_app_id_varianta_d_2026_11_09.py:195–205`

```python
def test_spatne_heslo_ladici_projde_release_stop_bez_hesla(tmp_path, klic):
```

**Dekorátory:** `@_GRADLE_OK`

**Účel:** Hlídá, že nečitelný klíč pustí ladicí build se záložním ID, ale release zastaví bez prozrazení hesla.

**Vstupy:** `tmp_path`, `klic`; jiné vymyšlené heslo (zde se neuvádí).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Projekt se špatným heslem: `vypisId` dá záložní ID s původem `zalozni`. `assembleRelease` skončí nenulovým kódem bez značky úspěchu, výstup obsahuje hlášku, že podpisový klíč nejde přečíst, a špatné heslo v něm není.

**Vedlejší účinky:** Dočasný projekt a běh Gradlu.

**Chyby a meze:** Bez JDK nebo Gradlu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test. Značka `_GRADLE_OK`.

<a id="symbol-48fcdaaee31f0402"></a>
### `test_id_autora_release_stop_bez_vyjimky_s_vyjimkou_projde`

**ID:** `SYMBOL-48fcdaaee31f0402` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_app_id_varianta_d_2026_11_09.py:209–217`

```python
def test_id_autora_release_stop_bez_vyjimky_s_vyjimkou_projde(tmp_path, klic):
```

**Dekorátory:** `@_GRADLE_OK`

**Účel:** Hlídá, že ID autora projektu zastaví release, pokud není nastavená výjimka `GB_MAJITEL_APP_ID`.

**Vstupy:** `tmp_path`, `klic`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Projekt s ID `com.glucobite.mobile`: ladicí `vypisId` projde s původem `konfigurace`. `assembleRelease` bez výjimky skončí chybou s hláškou, že ID patří autorovi projektu; s `GB_MAJITEL_APP_ID=1` projde.

**Vedlejší účinky:** Dočasný projekt a běh Gradlu.

**Chyby a meze:** Bez JDK nebo Gradlu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test. Značka `_GRADLE_OK`.

<a id="symbol-f4ad6f0aa0ca1239"></a>
### `test_vlastni_id_projde_neplatne_stop`

**ID:** `SYMBOL-f4ad6f0aa0ca1239` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_app_id_varianta_d_2026_11_09.py:221–228`

```python
def test_vlastni_id_projde_neplatne_stop(tmp_path, klic):
```

**Dekorátory:** `@_GRADLE_OK`

**Účel:** Hlídá, že vlastní platné ID projde a neplatný tvar ID zastaví už konfiguraci.

**Vstupy:** `tmp_path`, `klic`; vymyšlené vlastní ID a ID začínající číslicí (zde se neuvádějí).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Projekt s vlastním ID: `vypisId` vrátí toto ID s původem `konfigurace` a `assembleRelease` projde. Projekt s ID začínajícím číslicí: `vypisId` skončí chybou s hláškou, že nejde o platné ID.

**Vedlejší účinky:** Dva dočasné projekty a běhy Gradlu.

**Chyby a meze:** Bez JDK nebo Gradlu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test. Značka `_GRADLE_OK`.

## Soubor `scripts/tests/test_vr10_build_apk_majitel_id_try_finally_2026_11_10.py`

Soubor má 43 řádků (SHA-256 obsahu v LF `0ef45a8b8bdcf835938a167360c0721c9ecf8d80be6e38409922343cdf0141d5`). Přidal ho commit `2ebbbc084` (10. 11. 2026). Hlídá úklid proměnné `GB_MAJITEL_APP_ID` ve skriptu `mobile/build-apk.ps1` z 10. 11. 2026: nastavení výjimky i build leží v jednom bloku `try` a proměnná se maže ve `finally`, takže nezůstane v relaci PowerShellu ani po STOP nebo výjimce. Jen čtení souboru. Konstanta modulu: `_SKRIPT`. Definic: 4, z toho 3 testy; testy celkem: 3 případy.

**Platnost:** Testový kód repozitáře ve složce `scripts/tests/`; testy nejsou součástí žádného vydání. Skript `mobile/build-apk.ps1` je nástroj repozitáře, kterým se APK sestavuje ručně na PC; skript Gradlu `mobile/android/gradle/gb-application-id.gradle` a `mobile/android/app/build.gradle.kts` se uplatňují při sestavení. Všechny tři soubory jsou na HEAD `60cfb7572` shodné s revizemi APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a 1.47.0+63 (`527494428`, sestavené, nainstalované, instalace nahlášena 19. 11. 2026); testový soubor je shodný s oběma revizemi.

<a id="symbol-d70d28f8a4a898c5"></a>
### `_text`

**ID:** `SYMBOL-d70d28f8a4a898c5` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vr10_build_apk_majitel_id_try_finally_2026_11_10.py:17–18`

```python
def _text() -> str:
```

**Účel:** Přečte `mobile/build-apk.ps1` jako ASCII s konci řádků LF.

**Vstupy:** Bez parametrů; konstanta `_SKRIPT`.

**Výstup:** Text skriptu.

**Postup:** Bajty dekóduje jako ASCII a CRLF nahradí LF.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Ne-ASCII znak vyvolá `UnicodeDecodeError`.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-75c17c146e85f018"></a>
### `test_vyjimka_a_build_v_try_uklid_ve_finally_2026_11_10`

**ID:** `SYMBOL-75c17c146e85f018` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vr10_build_apk_majitel_id_try_finally_2026_11_10.py:21–33`

```python
def test_vyjimka_a_build_v_try_uklid_ve_finally_2026_11_10():
```

**Účel:** Hlídá, že nastavení výjimky `GB_MAJITEL_APP_ID` i build leží v jednom bloku `try` a úklid ve `finally`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Najde nastavení `$env:GB_MAJITEL_APP_ID = '1'`, poslední `try {` na začátku řádku před ním a první `finally {` za ním. Úsek mezi `try` a `finally` obsahuje `flutter build apk --release`, mezi `try` a nastavením není jiné `try {` na začátku řádku a blok `finally` (do první uzavírací závorky) obsahuje `Remove-Item Env:GB_MAJITEL_APP_ID`. Docstring: dřív se proměnná mazala až po buildu a po STOP zůstala v relaci PowerShellu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-92703bc9e8166e3a"></a>
### `test_po_finally_uz_proměnna_nenastavuje_2026_11_10`

**ID:** `SYMBOL-92703bc9e8166e3a` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vr10_build_apk_majitel_id_try_finally_2026_11_10.py:36–39`

```python
def test_po_finally_uz_proměnna_nenastavuje_2026_11_10():
```

**Účel:** Hlídá, že za blokem `finally` skript proměnnou `GB_MAJITEL_APP_ID` znovu nenastavuje.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Za prvním `finally {` po nastavení výjimky už není žádné přiřazení `$env:GB_MAJITEL_APP_ID = `.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-3615c2efab24a08c"></a>
### `test_skript_ciste_ascii_2026_11_10`

**ID:** `SYMBOL-3615c2efab24a08c` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vr10_build_apk_majitel_id_try_finally_2026_11_10.py:42–43`

```python
def test_skript_ciste_ascii_2026_11_10():
```

**Účel:** Hlídá, že skript `build-apk.ps1` jde dekódovat jako čisté ASCII.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Jen dekódování bajtů jako ASCII; ne-ASCII znak test shodí výjimkou.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.
