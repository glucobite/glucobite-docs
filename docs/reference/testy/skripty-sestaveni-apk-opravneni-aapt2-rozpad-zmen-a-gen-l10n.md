# Testy skriptů: sestavení APK, oprávnění a aapt2, rozpad změn a gen-l10n

[Reference](../README.md) · [Sestavovací skript Android APK](../provoz/build-apk-skript.md) · [Vývojářský obal `gb.ps1`](../provoz/gb-vyvojarsky-obal.md)

Šest testových modulů ve složce `scripts/tests/` hlídá sestavení APK skriptem `mobile/build-apk.ps1` a jeho okolí: hledání `aapt2` i podle `sdk.dir`, bránu oprávnění APK (porovnání výpisu oprávnění s předchozím APK a schválené změny jen pro jednu verzi), rozpad souborů mimo commit v README sestavení, rozhodnutí „APK odpovídá commitu“ jen podle složky `mobile/`, komentář nejnovější APK v `backend/build_info.py` a kontrolu `flutter gen-l10n` v příkazu `gb.ps1 mobil`. Statické testy čtou skripty jako text. Testy chování vyříznou čisté funkce PowerShellu a pustí je nad podvrženými vstupy v dočasné složce (bez PowerShellu se přeskočí); `aapt2` a flutter jsou v nich podvržené. Jen jeden živý test čte skutečné APK z historie, pokud je na disku i `aapt2`. Nic se nestaví.

**Platnost:** Testový kód repozitáře; testy nejsou součástí APK ani jiného vydání. Sestavovací skript `mobile/build-apk.ps1` a vývojářský obal `scripts/gb.ps1` se spouštějí na počítači a do APK se nebalí; na HEAD `60cfb7572` jsou shodné s revizí `527494428` APK 1.47.0+63 (sestaveného 17. 11. 2026, nainstalovaného, instalace nahlášena 19. 11. 2026) i s revizí `7b0b6e029` APK 1.46.2+62 (nainstalované 17. 11. 2026).

**Platnost u komentáře v `backend/build_info.py`:** Testový kód repozitáře; testy nejsou součástí žádného vydání. Hlídaný `backend/build_info.py` je kód backendu: na HEAD `aae0f183f` je shodný s revizí `54018eb58` backendu 1.56.4 (nasazen 20. 11. 2026); od revize `1dae80729` backendu 1.56.0 (nasazen 18. 11. 2026; soubor shodný s revizí `527494428`) ho změnily commity `2de86dc6b` (1.56.1), `700456a50` (1.56.2), `98361b77b` a `cc3e111d3` (1.56.3) a `f838dd1ad` (1.56.4). Tabulka v `docs/BACKLOG.md` je pracovní dokument jen v repozitáři a průběžně se mění.

Stránka popisuje 57 definic šesti modulů s 46 případy testů. Zdroje byly přečteny celé na HEAD `60cfb7572` (soubor `test_run9_build_info_komentar_apk_postaveno_2026_11_09.py` znovu v revizi `e1cd233a8`) přes git bez importu a spuštění; hranice definic určil modul `ast` nad textem souboru, křížově ověřené odsazením. Soubory nemají vnořené ani anonymní funkce. Konstanty modulů samostatnou identitu nemají a popisuje je úvod oddílu souboru. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`). Obrázkové značky z názvů testů, komentářů a řetězců kódu jsou v citacích na této stránce vynechané.

## Soubor `scripts/tests/test_k6_8_build_apk_aapt2_sdk_dir_2026_11_05.py`

Soubor má 106 řádků (SHA-256 obsahu v LF `fb460c84035335e7f69fb41aa3d56811ef47d4d14ec4e7a23b823ca255609afe`). Přidal ho commit `70bec0e89` (5. 11. 2026) a od té doby se nezměnil. Modul hlídá, že brána G7 sestavovacího skriptu `mobile/build-apk.ps1` najde `aapt2` i podle řádku `sdk.dir` v `mobile/android/local.properties`: čistá funkce `Sdk-Z-LocalProperties` čte jen tento řádek (s odescapováním podle Java properties) a cesta se přidá mezi kořeny SDK po proměnných prostředí a před výchozím SDK v profilu uživatele. `key.properties` se nečte. Testy chování vyříznou funkce `Sdk-Z-LocalProperties` a `Najdi-Aapt2` a pustí je v PowerShellu nad soubory v dočasné složce; bez PowerShellu se přeskočí a nic se nestaví. Konstanty: `_REPO`, `_PS1` a značka `_SKIP`. Definic: 8; testů 4; pevně daných případů 8.

<a id="symbol-e84df50f2e95c3d2"></a>
### `_kod`

**ID:** `SYMBOL-e84df50f2e95c3d2` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k6_8_build_apk_aapt2_sdk_dir_2026_11_05.py:28–29`

```python
def _kod() -> str:
```

**Účel:** Přečte `mobile/build-apk.ps1` jako ASCII.

**Vstupy:** Bez parametrů.

**Výstup:** Text skriptu.

**Postup:** Vrátí `_PS1.read_bytes().decode("ascii")`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Ne-ASCII bajt vyhodí `UnicodeDecodeError`.

**Volající a návaznosti:** `_funkce` a `test_brana_g7_pouziva_sdk_dir_2026_11_05`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-3808755dac7a8fd9"></a>
### `_funkce`

**ID:** `SYMBOL-3808755dac7a8fd9` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k6_8_build_apk_aapt2_sdk_dir_2026_11_05.py:32–35`

```python
def _funkce(jmeno: str) -> str:
```

**Účel:** Vyřízne ze sestavovacího skriptu jednu funkci PowerShellu.

**Vstupy:** `jmeno`: jméno funkce.

**Výstup:** Text funkce od deklarace po uzavírací závorku na začátku řádku.

**Postup:** Regulárním výrazem (víceřádkový režim, tečka zahrnuje konec řádku) najde nejkratší úsek od řádku `function <jméno> {` na začátku řádku po první řádek, který začíná `}`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící funkce: assert selže se zprávou, že funkce v `build-apk.ps1` chybí (K6-8).

**Volající a návaznosti:** `_ps` a `test_brana_g7_pouziva_sdk_dir_2026_11_05`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-cedac858653df63c"></a>
### `_powershell`

**ID:** `SYMBOL-cedac858653df63c` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k6_8_build_apk_aapt2_sdk_dir_2026_11_05.py:38–39`

```python
def _powershell() -> str | None:
```

**Účel:** Najde PowerShell na stroji, kde test běží.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta k `powershell`, jinak k `pwsh`, jinak `None`.

**Postup:** Dvakrát `shutil.which`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Značka `_SKIP` a `_ps`.

**Čas a životní cyklus:** Vyhodnocuje se i při načtení modulu (značka `_SKIP`).

<a id="symbol-3c37f7d30d1efb33"></a>
### `_ps`

**ID:** `SYMBOL-3c37f7d30d1efb33` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k6_8_build_apk_aapt2_sdk_dir_2026_11_05.py:45–53`

```python
def _ps(telo: str, tmp_path: Path) -> str:
```

**Účel:** Pustí tělo skriptu PowerShellu s funkcemi `Sdk-Z-LocalProperties` a `Najdi-Aapt2`.

**Vstupy:** `telo`: příkazy PowerShellu; `tmp_path`: dočasná složka.

**Výstup:** Standardní výstup bez okrajových bílých znaků.

**Postup:** Hlavička: `$ErrorActionPreference = 'Stop'` a obě vyříznuté funkce; s tělem ji zapíše do `t.ps1` (ASCII) a pustí PowerShell bez profilu a neinteraktivně s `-ExecutionPolicy Bypass` a limitem 120 s; kód musí být 0.

**Vedlejší účinky:** Zápis souboru do dočasné složky, podproces PowerShell.

**Chyby a meze:** Nenulový kód selže assert s oběma výstupy.

**Volající a návaznosti:** Testy chování modulu.

**Čas a životní cyklus:** Synchronní, čeká na konec procesu.

<a id="symbol-80d0941dc5697077"></a>
### `test_sdk_z_local_properties_2026_11_05`

**ID:** `SYMBOL-80d0941dc5697077` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k6_8_build_apk_aapt2_sdk_dir_2026_11_05.py:68–72`

```python
def test_sdk_z_local_properties_2026_11_05(tmp_path, obsah, ocekavane):
```

**Dekorátory:** `@_SKIP` · `@pytest.mark.parametrize(('obsah', 'ocekavane'), [5 případů], ids=['windows', 'crlf-mezery', 'linux', 'bez-sdk-dir', 'zakomentovane'])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, jak `Sdk-Z-LocalProperties` přečte řádek `sdk.dir`.

**Vstupy:** `obsah`, `ocekavane`; fixtura `tmp_path`; 5 případů: cesta Windows s escapováním podle Java properties (`windows`), konce řádků CRLF a mezery kolem `=` (`crlf-mezery`), cesta Linuxu (`linux`), soubor bez `sdk.dir` (`bez-sdk-dir`) a zakomentovaný řádek (`zakomentovane`); u posledních dvou je výsledek prázdný.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zapíše obsah do `local.properties` v dočasné složce (ASCII), vypíše výsledek funkce v hranatých závorkách a porovná ho s očekávanou cestou bez escapování.

**Vedlejší účinky:** Viz `_ps`.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, 5 případů.

<a id="symbol-6e6e22b2fdc3c4a3"></a>
### `test_chybejici_soubor_je_prazdno_2026_11_05`

**ID:** `SYMBOL-6e6e22b2fdc3c4a3` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k6_8_build_apk_aapt2_sdk_dir_2026_11_05.py:76–78`

```python
def test_chybejici_soubor_je_prazdno_2026_11_05(tmp_path):
```

**Dekorátory:** `@_SKIP`

**Účel:** Hlídá, že chybějící `local.properties` dá prázdný výsledek, ne chybu.

**Vstupy:** Fixtura `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Výsledek funkce pro neexistující soubor musí být prázdný (`[]` ve výpisu).

**Vedlejší účinky:** Viz `_ps`.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-86426d3af8c6e4ce"></a>
### `test_aapt2_nalezen_jen_pres_sdk_dir_2026_11_05`

**ID:** `SYMBOL-86426d3af8c6e4ce` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k6_8_build_apk_aapt2_sdk_dir_2026_11_05.py:82–91`

```python
def test_aapt2_nalezen_jen_pres_sdk_dir_2026_11_05(tmp_path):
```

**Dekorátory:** `@_SKIP`

**Účel:** Hlídá, že `aapt2` se najde i v SDK, které zná jen řádek `sdk.dir`.

**Vstupy:** Fixtura `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V dočasné složce vytvoří SDK s prázdným `build-tools/34.0.0/aapt2.exe` a `local.properties` s escapovanou cestou k němu. `Najdi-Aapt2` s kořeny (dva prázdné, cesta z `Sdk-Z-LocalProperties` a neexistující složka) musí vrátit cestu k tomuto `aapt2.exe`.

**Vedlejší účinky:** Zápis souborů do dočasné složky; viz `_ps`.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-daf597cce9e2d3fb"></a>
### `test_brana_g7_pouziva_sdk_dir_2026_11_05`

**ID:** `SYMBOL-daf597cce9e2d3fb` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k6_8_build_apk_aapt2_sdk_dir_2026_11_05.py:94–106`

```python
def test_brana_g7_pouziva_sdk_dir_2026_11_05():
```

**Účel:** Hlídá, že brána G7 používá `sdk.dir` ve správném pořadí a nečte `key.properties`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vezme 900 znaků od `$sdkKoreny = @($env:ANDROID_HOME, $env:ANDROID_SDK_ROOT)`: musí obsahovat `Sdk-Z-LocalProperties` a `android\local.properties` a volání funkce musí ležet před `LOCALAPPDATA`. Funkce ani úsek nesmí obsahovat `key.properties`. Úsek 600 znaků od hlášky „G7: aapt2 nenalezen“ musí zmínit `sdk.dir`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Pevné délky úseků (900 a 600 znaků) závisí na rozložení skriptu. Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_k_r5a_1_build_apk_opravneni_2026_11_03.py`

Soubor má 278 řádků (SHA-256 obsahu v LF `78bf33c004030e1b9525cae75db7a918f51d462dc89687c833a8e1f5ba95887f`). Přidal ho commit `5b19dbe70` (3. 11. 2026) a od té doby se nezměnil. Modul hlídá bránu oprávnění APK (G7) v `mobile/build-apk.ps1`. Před sestavením najde poslední APK v `APK - history` a `aapt2`: předchozí APK bez `aapt2` zastaví hned, bez předchozího APK brána jen varuje a do evidence zapíše „OPRAVNENI NEOVERENA“. Po sestavení porovná výpis oprávnění nového a předchozího APK a každý rozdíl zastaví před zápisem evidence; výjimku povolí jen řádek se slovem majitele v `mobile/opravneni-schvalene-zmeny.txt`, a to pro jednu verzi. Podle docstringu bránu vyvolalo první sestavení 1.42.0+56, kterému knihovna při slučování manifestů přidala `READ_EXTERNAL_STORAGE`. Testy chování vyříznou šest čistých funkcí a pustí je v PowerShellu; `aapt2` je v testu podvržený skript. Konstanty: `_REPO`, `_PS1`, `_FUNKCE` (šest jmen funkcí), `_VYPIS` (ukázkový výpis `aapt2 dump permissions`) a značka `_SKIP`. Definic: 17; testů 11; pevně daných případů 15.

<a id="symbol-02b1a9038e5ea1d8"></a>
### `_kod`

**ID:** `SYMBOL-02b1a9038e5ea1d8` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r5a_1_build_apk_opravneni_2026_11_03.py:48–49`

```python
def _kod() -> str:
```

**Účel:** Přečte `mobile/build-apk.ps1` jako ASCII.

**Vstupy:** Bez parametrů.

**Výstup:** Text skriptu.

**Postup:** Vrátí `_PS1.read_bytes().decode("ascii")`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Ne-ASCII bajt vyhodí `UnicodeDecodeError`.

**Volající a návaznosti:** `_funkce` a statické testy modulu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-ade39bf397315957"></a>
### `_funkce`

**ID:** `SYMBOL-ade39bf397315957` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r5a_1_build_apk_opravneni_2026_11_03.py:52–55`

```python
def _funkce(jmeno: str) -> str:
```

**Účel:** Vyřízne ze sestavovacího skriptu jednu funkci PowerShellu.

**Vstupy:** `jmeno`: jméno funkce.

**Výstup:** Text funkce od deklarace po uzavírací závorku na začátku řádku.

**Postup:** Regulárním výrazem (víceřádkový režim, tečka zahrnuje konec řádku) najde nejkratší úsek od řádku `function <jméno> {` na začátku řádku po první řádek, který začíná `}`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící funkce: assert selže se zprávou, že funkce v `build-apk.ps1` chybí (K-R5A-1).

**Volající a návaznosti:** `_ps`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-61e716055ddaf525"></a>
### `_powershell`

**ID:** `SYMBOL-61e716055ddaf525` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r5a_1_build_apk_opravneni_2026_11_03.py:58–59`

```python
def _powershell() -> str | None:
```

**Účel:** Najde PowerShell na stroji, kde test běží.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta k `powershell`, jinak k `pwsh`, jinak `None`.

**Postup:** Dvakrát `shutil.which`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Značka `_SKIP` a `_ps`.

**Čas a životní cyklus:** Vyhodnocuje se i při načtení modulu (značka `_SKIP`).

<a id="symbol-ee4f449d04012988"></a>
### `_ps`

**ID:** `SYMBOL-ee4f449d04012988` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r5a_1_build_apk_opravneni_2026_11_03.py:65–74`

```python
def _ps(telo: str, tmp_path: Path) -> object:
```

**Účel:** Pustí tělo skriptu PowerShellu se šesti funkcemi brány oprávnění a vrátí výsledek jako JSON.

**Vstupy:** `telo`: příkazy PowerShellu končící převodem na JSON; `tmp_path`: dočasná složka.

**Výstup:** Hodnota z JSON posledního řádku výstupu.

**Postup:** Hlavička: `$ErrorActionPreference = 'Stop'` a funkce ze `_FUNKCE`; s tělem ji zapíše do `t.ps1` (ASCII) a pustí PowerShell bez profilu a neinteraktivně s `-ExecutionPolicy Bypass` a limitem 120 s. Kód musí být 0; poslední řádek výstupu rozebere jako JSON.

**Vedlejší účinky:** Zápis souboru do dočasné složky, podproces PowerShell.

**Chyby a meze:** Nenulový kód selže assert s oběma výstupy; prázdný výstup vyhodí `IndexError`.

**Volající a návaznosti:** Testy chování modulu.

**Čas a životní cyklus:** Synchronní, čeká na konec procesu.

<a id="symbol-a2cdfd610c1a939d"></a>
### `_pole`

**ID:** `SYMBOL-a2cdfd610c1a939d` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r5a_1_build_apk_opravneni_2026_11_03.py:77–78`

```python
def _pole(xs: list[str]) -> str:
```

**Účel:** Převede seznam textů na literál pole PowerShellu.

**Vstupy:** `xs`: seznam textů.

**Výstup:** Text ve tvaru `@('…', '…')`.

**Postup:** Každou položku obalí apostrofy (apostrofy uvnitř zdvojí) a spojí čárkami.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy chování modulu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-d1e66842f4d78eba"></a>
### `test_ps1_zustava_ascii_2026_11_03`

**ID:** `SYMBOL-d1e66842f4d78eba` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r5a_1_build_apk_opravneni_2026_11_03.py:94–95`

```python
def test_ps1_zustava_ascii_2026_11_03():
```

**Účel:** Hlídá, že sestavovací skript je čisté ASCII.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Všechny bajty `mobile/build-apk.ps1` musí být menší než 0x80.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-4179fd645fe42bc4"></a>
### `test_g7_pred_buildem_v_branach_2026_11_03`

**ID:** `SYMBOL-4179fd645fe42bc4` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r5a_1_build_apk_opravneni_2026_11_03.py:98–108`

```python
def test_g7_pred_buildem_v_branach_2026_11_03():
```

**Účel:** Hlídá, že příprava brány G7 patří mezi brány před sestavením.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Značka `# G7 - OPRAVNENI APK` musí ležet mezi `Head 'BRANY (nic se jeste nestavi)'` a `Head 'PROSTREDI'`. Úsek od značky po `PROSTREDI` musí volat `Posledni-Apk-Historie -Koren (Join-Path $RepoRoot 'APK - history')` a `Najdi-Aapt2 -SdkKoreny`, obsahovat `Die ` (chybějící `aapt2` při existujícím předchozím APK zastaví před sestavením) a `$script:G7Neovereno = $true`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-6f33b1f12d1c0ac7"></a>
### `test_g7_po_buildu_pred_evidenci_2026_11_03`

**ID:** `SYMBOL-6f33b1f12d1c0ac7` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r5a_1_build_apk_opravneni_2026_11_03.py:111–123`

```python
def test_g7_po_buildu_pred_evidenci_2026_11_03():
```

**Účel:** Hlídá, že porovnání oprávnění běží po sestavení a před zápisem evidence a volba `-Force` ho neobchází.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `flutter build apk --release $GbDartDefine` musí ležet před `# G7 po buildu` a to před `Head 'EVIDENCE'`. Úsek mezi značkou a evidencí musí volat `Dump-Opravneni -Aapt2 $script:G7Aapt2 -Apk $ApkPath` i `… -Apk $script:G7Predchozi`, obsahovat `Rozhodni-Opravneni` a `Die ` a nesmí obsahovat `$Force`; skript musí jmenovat `opravneni-schvalene-zmeny.txt`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-3ebb9bf25be49e33"></a>
### `test_g7_jde_do_evidence_2026_11_03`

**ID:** `SYMBOL-3ebb9bf25be49e33` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r5a_1_build_apk_opravneni_2026_11_03.py:126–129`

```python
def test_g7_jde_do_evidence_2026_11_03():
```

**Účel:** Hlídá, že výsledek brány G7 jde do poznámky evidence.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Skript musí obsahovat řádek, který při `$script:G7Neovereno` přidá poznámku „OPRAVNENI NEOVERENA (neni predchozi APK v historii)“, a řádek, který přidá `$script:G7Pozn`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-b383da6e529d9c12"></a>
### `test_opravneni_z_vypisu_2026_11_03`

**ID:** `SYMBOL-b383da6e529d9c12` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r5a_1_build_apk_opravneni_2026_11_03.py:136–143`

```python
def test_opravneni_z_vypisu_2026_11_03(tmp_path: Path):
```

**Dekorátory:** `@_SKIP`

**Účel:** Hlídá, jak `Opravneni-Z-Vypisu` vybere řádky oprávnění z výpisu `aapt2`.

**Vstupy:** Fixtura `tmp_path`; ukázkový výpis `_VYPIS`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Výsledek musí být seřazený seznam čtyř řádků `permission:` a `uses-permission:` s oříznutými okrajovými mezerami a sloučenými mezerami za dvojtečkou; řádek `package:` a prázdný řádek vypadnou.

**Vedlejší účinky:** Viz `_ps`.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-5712cf71292a0e40"></a>
### `test_rozhodni_opravneni_2026_11_03`

**ID:** `SYMBOL-5712cf71292a0e40` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r5a_1_build_apk_opravneni_2026_11_03.py:168–183`

```python
def test_rozhodni_opravneni_2026_11_03(tmp_path: Path, ted, schvalene, stav, pridana, odebrana):
```

**Dekorátory:** `@_SKIP` · `@pytest.mark.parametrize(('ted', 'schvalene', 'stav', 'pridana', 'odebrana'), [5 případů], ids=['shoda', 'pridane-1-42-0', 'odebrane', 'maxsdk', 'schvalene'])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá rozhodnutí brány oprávnění pro rozdíl dvou výpisů.

**Vstupy:** `ted`, `schvalene`, `stav`, `pridana`, `odebrana`; fixtura `tmp_path`; 5 případů: stejný výpis („shoda“), přidané `READ_EXTERNAL_STORAGE` jako u 1.42.0+56 („zmena“), odebrané oprávnění kamery („zmena“), změněný `maxSdkVersion` („zmena“: jedno přidané a jedno odebrané) a přidané oprávnění mikrofonu schválené řádkem `+ …` („schvaleno“).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Oba výpisy převede `Opravneni-Z-Vypisu`, zavolá `Rozhodni-Opravneni -Pred -Ted -Schvalene` a porovná stav, přidaná a odebraná oprávnění. U změny musí být neschválených tolik, kolik je přidaných a odebraných dohromady, jinak žádné.

**Vedlejší účinky:** Viz `_ps`.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, 5 případů.

<a id="symbol-36c2ef3a3c7d8f34"></a>
### `test_schvalene_jen_pro_svou_verzi_2026_11_03`

**ID:** `SYMBOL-36c2ef3a3c7d8f34` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r5a_1_build_apk_opravneni_2026_11_03.py:187–201`

```python
def test_schvalene_jen_pro_svou_verzi_2026_11_03(tmp_path: Path):
```

**Dekorátory:** `@_SKIP`

**Účel:** Hlídá, že schválená změna oprávnění platí jen pro svou verzi.

**Vstupy:** Fixtura `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Ze vzorových řádků (komentář, řádek pro 1.43.0+57 s komentářem majitele, řádek pro 1.42.0+56, prázdný a nesmyslný řádek) musí `Schvalene-Zmeny-Opravneni` pro verzi 1.43.0+57 vrátit jen `+ uses-permission: …RECORD_AUDIO…` (jako text nebo pole s jednou položkou) a pro 1.44.0+58 nic (počet 0).

**Vedlejší účinky:** Viz `_ps` (dvakrát).

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-f46993ea8b452153"></a>
### `test_posledni_apk_historie_2026_11_03`

**ID:** `SYMBOL-f46993ea8b452153` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r5a_1_build_apk_opravneni_2026_11_03.py:205–223`

```python
def test_posledni_apk_historie_2026_11_03(tmp_path: Path):
```

**Dekorátory:** `@_SKIP`

**Účel:** Hlídá, které APK z historie brána vezme jako předchozí.

**Vstupy:** Fixtura `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V dočasné složce `APK - history` vytvoří pět složek verzí, každou s `README.md`; v jedné (s vyšším číslem buildu) APK chybí. Dvě složky téže verze 1.42.0+56 mají APK; souboru ve složce s datem sestavení nastaví čas změny daleko v budoucnosti. `Posledni-Apk-Historie` musí vrátit tento soubor (podle komentáře funkce vybírá nejvyšší číslo buildu se souborem APK, při shodě novější soubor) a pro neexistující složku prázdný řetězec.

**Vedlejší účinky:** Zápis souborů do dočasné složky; viz `_ps`.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-5c5925e6aca7c79a"></a>
### `test_najdi_aapt2_nejvyssi_build_tools_2026_11_03`

**ID:** `SYMBOL-5c5925e6aca7c79a` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r5a_1_build_apk_opravneni_2026_11_03.py:227–236`

```python
def test_najdi_aapt2_nejvyssi_build_tools_2026_11_03(tmp_path: Path):
```

**Dekorátory:** `@_SKIP`

**Účel:** Hlídá, že `Najdi-Aapt2` vezme `aapt2` z nejvyšší verze build-tools.

**Vstupy:** Fixtura `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vytvoří SDK s `build-tools` 9.0.0, 35.0.0 a 36.1.0 (každá s `aapt2.exe`) a 37.0.0-rc1 bez něj. S kořeny (prázdný, neexistující, SDK) musí funkce vrátit `aapt2.exe` z 36.1.0 (verze se neřadí abecedně), pro samé neexistující kořeny prázdný řetězec.

**Vedlejší účinky:** Zápis souborů do dočasné složky; viz `_ps`.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-e5c8e3fb4fb4d119"></a>
### `test_dump_opravneni_s_podvrzenym_aapt2_2026_11_03`

**ID:** `SYMBOL-e5c8e3fb4fb4d119` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r5a_1_build_apk_opravneni_2026_11_03.py:240–256`

```python
def test_dump_opravneni_s_podvrzenym_aapt2_2026_11_03(tmp_path: Path):
```

**Dekorátory:** `@_SKIP`

**Účel:** Hlídá, že selhaný `aapt2` znamená „nevíme“, ne prázdný seznam oprávnění.

**Vstupy:** Fixtura `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zapíše podvržený `aapt2.cmd` (dávka Windows), který pro `zly.apk` skončí kódem 1 a jinak vypíše balík a oprávnění kamery. `Dump-Opravneni` musí pro dobré APK vrátit `Ok` true a jediný řádek oprávnění, pro špatné `Ok` false.

**Vedlejší účinky:** Zápis souboru do dočasné složky; viz `_ps`.

**Chyby a meze:** Bez PowerShellu se přeskočí. Podvržený `aapt2` je dávka Windows. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-1d050c17db1cb4fa"></a>
### `_skutecny_aapt2`

**ID:** `SYMBOL-1d050c17db1cb4fa` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r5a_1_build_apk_opravneni_2026_11_03.py:259–262`

```python
def _skutecny_aapt2() -> Path | None:
```

**Účel:** Najde skutečný `aapt2.exe` ve výchozím SDK v profilu uživatele.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta, nebo `None`.

**Postup:** Ve složce `Android/Sdk/build-tools` pod proměnnou prostředí `LOCALAPPDATA` vezme abecedně poslední `*/aapt2.exe`; bez složky nebo shody vrátí `None`.

**Vedlejší účinky:** Čtení metadat souborů.

**Chyby a meze:** Řadí abecedně, takže například 9.x by se řadila za 36.x. Jiná umístění SDK nezná.

**Volající a návaznosti:** Podmínka přeskočení a tělo `test_zivy_skutecne_apk_proti_sobe_je_shoda_2026_11_03`.

**Čas a životní cyklus:** Synchronní; volá se i při načtení modulu (dekorátor `skipif`).

<a id="symbol-7d4a9c596a38299a"></a>
### `test_zivy_skutecne_apk_proti_sobe_je_shoda_2026_11_03`

**ID:** `SYMBOL-7d4a9c596a38299a` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_r5a_1_build_apk_opravneni_2026_11_03.py:267–278`

```python
def test_zivy_skutecne_apk_proti_sobe_je_shoda_2026_11_03(tmp_path: Path):
```

**Dekorátory:** `@_SKIP` · `@pytest.mark.skipif(_skutecny_aapt2() is None, reason="aapt2 na stroji není")`

**Účel:** Živý test nad skutečným APK: výpis oprávnění porovnaný sám se sebou je shoda.

**Vstupy:** Fixtura `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Bez APK v `APK - history` se přeskočí. Vezme poslední APK z neřazeného seznamu `glob`, vypíše jeho oprávnění skutečným `aapt2` a porovná výpis sám se sebou; musí platit `Ok`, víc než 5 řádků a stav „shoda“.

**Vedlejší účinky:** Čtení skutečných souborů na disku; podproces PowerShell spouští skutečný `aapt2`.

**Chyby a meze:** Přeskočí se bez PowerShellu, bez `aapt2` nebo bez APK. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_k_z146_1_build_apk_rozpad_zmen_2026_11_03.py`

Soubor má 148 řádků (SHA-256 obsahu v LF `055260472ffedba9421299e3f44732583cbb1f8e485f1b507d60a31bb6c3dc59`). Přidal ho commit `5b19dbe70` (3. 11. 2026) a od té doby se nezměnil. Modul hlídá, že README sestavení v `APK - history` uvádí, jaké soubory byly mimo commit: čistá funkce `Rozpad-Zmen` z řádků `git status --porcelain --untracked-files=no` sestaví rozpad podle horní složky a zvlášť soubory v otisku zdrojů aplikace (`pubspec.yaml`, `pubspec.lock`, `l10n.yaml`, `lib/`, `assets/`, `third_party/` a `android/` ve složce `mobile/`). Testy chování funkci vyříznou a pustí v PowerShellu nad ručně zadanými řádky statusu; git ani sestavení se nespouští. Konstanty: `_REPO`, `_PS1` a značka `_SKIP`. Definic: 12; testů 8; pevně daných případů 8.

<a id="symbol-a0784b656ff415c6"></a>
### `_kod`

**ID:** `SYMBOL-a0784b656ff415c6` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_z146_1_build_apk_rozpad_zmen_2026_11_03.py:37–38`

```python
def _kod() -> str:
```

**Účel:** Přečte `mobile/build-apk.ps1` jako ASCII.

**Vstupy:** Bez parametrů.

**Výstup:** Text skriptu.

**Postup:** Vrátí `_PS1.read_bytes().decode("ascii")`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Ne-ASCII bajt vyhodí `UnicodeDecodeError`.

**Volající a návaznosti:** `_funkce`, `test_readme_ma_radek_rozpadu_2026_11_03`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-5c19077a44ff8435"></a>
### `_funkce`

**ID:** `SYMBOL-5c19077a44ff8435` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_z146_1_build_apk_rozpad_zmen_2026_11_03.py:41–44`

```python
def _funkce(jmeno: str) -> str:
```

**Účel:** Vyřízne ze sestavovacího skriptu jednu funkci PowerShellu.

**Vstupy:** `jmeno`: jméno funkce.

**Výstup:** Text funkce od deklarace po uzavírací závorku na začátku řádku.

**Postup:** Regulárním výrazem (víceřádkový režim, tečka zahrnuje konec řádku) najde nejkratší úsek od řádku `function <jméno> {` na začátku řádku po první řádek, který začíná `}`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící funkce: assert selže se zprávou, že funkce v `build-apk.ps1` chybí (K-Z146-1).

**Volající a návaznosti:** `_rozpad` a `test_git_info_drzi_radky_statusu_a_je_jen_ke_cteni_2026_11_03`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-a146cfc2c24fde48"></a>
### `_powershell`

**ID:** `SYMBOL-a146cfc2c24fde48` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_z146_1_build_apk_rozpad_zmen_2026_11_03.py:47–48`

```python
def _powershell() -> str | None:
```

**Účel:** Najde PowerShell na stroji, kde test běží.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta k `powershell`, jinak k `pwsh`, jinak `None`.

**Postup:** Dvakrát `shutil.which`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Značka `_SKIP` a `_rozpad`.

**Čas a životní cyklus:** Vyhodnocuje se i při načtení modulu (značka `_SKIP`).

<a id="symbol-1b904efadf7f3f9f"></a>
### `_rozpad`

**ID:** `SYMBOL-1b904efadf7f3f9f` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_z146_1_build_apk_rozpad_zmen_2026_11_03.py:51–67`

```python
def _rozpad(radky: list[str], tmp_path: Path) -> dict:
```

**Účel:** Pustí `Rozpad-Zmen` nad ručně zadanými řádky `git status`.

**Vstupy:** `radky`: řádky statusu; `tmp_path`: dočasná složka.

**Výstup:** Slovník s klíči `Text`, `VOtisku` a `Celkem`.

**Postup:** Skript tvoří vyříznutá funkce, seznamy otisku zdrojů (soubory `pubspec.yaml`, `pubspec.lock`, `l10n.yaml`; složky `lib`, `assets`, `third_party`, `android`), volání s řádky v apostrofech (apostrofy zdvojí) a převod výsledku na JSON. Zapíše ho do `t.ps1` (ASCII), pustí PowerShell bez profilu a neinteraktivně s `-ExecutionPolicy Bypass` a limitem 60 s; kód musí být 0 a poslední řádek výstupu rozebere jako JSON.

**Vedlejší účinky:** Zápis souboru do dočasné složky, podproces PowerShell; git se nespouští.

**Chyby a meze:** Seznamy otisku jsou v testu opsané, ze skriptu se nepřebírají.

**Volající a návaznosti:** Testy chování modulu.

**Čas a životní cyklus:** Synchronní, čeká na konec procesu.

<a id="symbol-9dadcd72aea7981e"></a>
### `test_ps1_zustava_ascii_2026_11_03`

**ID:** `SYMBOL-9dadcd72aea7981e` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_z146_1_build_apk_rozpad_zmen_2026_11_03.py:73–75`

```python
def test_ps1_zustava_ascii_2026_11_03():
```

**Účel:** Hlídá, že sestavovací skript je čisté ASCII.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Všechny bajty `mobile/build-apk.ps1` musí být menší než 0x80.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-6cbaf05ce3f36978"></a>
### `test_git_info_drzi_radky_statusu_a_je_jen_ke_cteni_2026_11_03`

**ID:** `SYMBOL-6cbaf05ce3f36978` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_z146_1_build_apk_rozpad_zmen_2026_11_03.py:78–85`

```python
def test_git_info_drzi_radky_statusu_a_je_jen_ke_cteni_2026_11_03():
```

**Účel:** Hlídá, že `Git-Info` drží řádky statusu a zůstává jen ke čtení.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Funkce `Git-Info` musí obsahovat `Radky = @()` a `$info.Radky = $st`. V jejím textu bez blokových komentářů `<# … #>` nesmí být ` commit`, ` add `, `checkout`, `fetch`, `reset` ani `switch`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-b74e3c13338d738b"></a>
### `test_readme_ma_radek_rozpadu_2026_11_03`

**ID:** `SYMBOL-b74e3c13338d738b` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_z146_1_build_apk_rozpad_zmen_2026_11_03.py:88–94`

```python
def test_readme_ma_radek_rozpadu_2026_11_03():
```

**Účel:** Hlídá, že README sestavení má řádek rozpadu změn na správném místě.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Skript musí volat `Rozpad-Zmen -Radky $gitInfo.Radky -OtiskSoubory $OtiskZdrojuSoubory -OtiskSlozky $OtiskZdrojuSlozky` a přidávat řádek `| Mimo commit (rozpad) | $rozpadTxt |`, a to za řádkem „Git commit“ a před řádkem „Velikost“.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-b196f42d6e74eb3a"></a>
### `test_modelova_situace_z_kontroly_2026_11_03`

**ID:** `SYMBOL-b196f42d6e74eb3a` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_z146_1_build_apk_rozpad_zmen_2026_11_03.py:103–107`

```python
def test_modelova_situace_z_kontroly_2026_11_03(tmp_path: Path):
```

**Dekorátory:** `@_SKIP`

**Účel:** Hlídá modelovou situaci: jeden změněný dokument a jeden soubor kódu aplikace.

**Vstupy:** Fixtura `tmp_path`; řádky ` M docs/x.md` a ` M mobile/lib/y.dart`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Celkem 2, v otisku jen `mobile/lib/y.dart` a text „docs: 1, mobile: 1; z toho v otisku zdroju: 1“ se jménem souboru v závorce.

**Vedlejší účinky:** Viz `_rozpad`.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-8aef68665acca0da"></a>
### `test_jen_dokumentace_otisk_nula_2026_11_03`

**ID:** `SYMBOL-8aef68665acca0da` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_z146_1_build_apk_rozpad_zmen_2026_11_03.py:111–114`

```python
def test_jen_dokumentace_otisk_nula_2026_11_03(tmp_path: Path):
```

**Dekorátory:** `@_SKIP`

**Účel:** Hlídá, že změny jen v dokumentaci dají v otisku nulu.

**Vstupy:** Fixtura `tmp_path`; tři změny v `docs/` (jedna připravená ke commitu).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Text „docs: 3; z toho v otisku zdroju: 0“ a prázdný seznam souborů v otisku.

**Vedlejší účinky:** Viz `_rozpad`.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-86650324e74c5f4d"></a>
### `test_mobile_mimo_otisk_a_vynechane_slozky_2026_11_03`

**ID:** `SYMBOL-86650324e74c5f4d` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_z146_1_build_apk_rozpad_zmen_2026_11_03.py:118–133`

```python
def test_mobile_mimo_otisk_a_vynechane_slozky_2026_11_03(tmp_path: Path):
```

**Dekorátory:** `@_SKIP`

**Účel:** Hlídá, které změny v `mobile/` patří do otisku zdrojů.

**Vstupy:** Fixtura `tmp_path`; 7 řádků statusu.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Řádky: test v `mobile/test/`, cache `mobile/android/.gradle/`, `mobile/pubspec.yaml`, `mobile/android/app/build.gradle`, přejmenování v `mobile/lib/` (počítá se nové jméno), cesta s diakritikou v uvozovkách gitu a `README.md` v kořeni. Celkem 7, v otisku seřazeně `mobile/android/app/build.gradle`, `mobile/lib/novy.dart` a `mobile/pubspec.yaml`; text začíná „(koren): 1, docs: 1, mobile: 5; z toho v otisku zdroju: 3 (“.

**Vedlejší účinky:** Viz `_rozpad`.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-d47e5125f4dfb8b1"></a>
### `test_prazdny_status_2026_11_03`

**ID:** `SYMBOL-d47e5125f4dfb8b1` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_z146_1_build_apk_rozpad_zmen_2026_11_03.py:137–140`

```python
def test_prazdny_status_2026_11_03(tmp_path: Path):
```

**Dekorátory:** `@_SKIP`

**Účel:** Hlídá výsledek pro prázdný status.

**Vstupy:** Fixtura `tmp_path`; žádné řádky.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Celkem 0 a text „zadne zmenene sledovane soubory“.

**Vedlejší účinky:** Viz `_rozpad`.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-8c7c9b0c09f47855"></a>
### `test_dlouhy_seznam_se_zkrati_2026_11_03`

**ID:** `SYMBOL-8c7c9b0c09f47855` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_z146_1_build_apk_rozpad_zmen_2026_11_03.py:144–148`

```python
def test_dlouhy_seznam_se_zkrati_2026_11_03(tmp_path: Path):
```

**Dekorátory:** `@_SKIP`

**Účel:** Hlídá, že dlouhý seznam jmen v textu se zkrátí.

**Vstupy:** Fixtura `tmp_path`; 25 změněných souborů v `mobile/lib/`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V otisku musí být všech 25 jmen a text musí obsahovat „z toho v otisku zdroju: 25 (“ a „... a dalsich 5“.

**Vedlejší účinky:** Viz `_rozpad`.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_k_zr_2_r2_20_build_apk_2026_10_29.py`

Soubor má 87 řádků (SHA-256 obsahu v LF `11bf5b420d338b1110966b26686d4d46f33801155e25d97400002a947fa401d4`). Přidal ho commit `df16a12e5` (29. 10. 2026) a od té doby se nezměnil. Modul je statický test `mobile/build-apk.ps1` pro dvě úpravy: o tom, zda APK odpovídá commitu, rozhoduje jen stav složky `mobile/` (změny jinde jsou jen poznámka s počtem), a věta u porovnání překladů `git diff -w` netvrdí stejný obsah, protože `-w` přehlíží bílé znaky i uvnitř textu; zastavení zůstává. Konstanty: `_REPO` a `_PS1`. Definic: 8; testů 5; pevně daných případů 5.

<a id="symbol-c813a9954ad471fb"></a>
### `_t`

**ID:** `SYMBOL-c813a9954ad471fb` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_zr_2_r2_20_build_apk_2026_10_29.py:25–26`

```python
def _t() -> str:
```

**Účel:** Přečte `mobile/build-apk.ps1` jako ASCII.

**Vstupy:** Bez parametrů.

**Výstup:** Text skriptu.

**Postup:** Vrátí `_PS1.read_bytes().decode("ascii")`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Ne-ASCII bajt vyhodí `UnicodeDecodeError`.

**Volající a návaznosti:** `_kod`, `_git_info`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-2e3954a102fac5e3"></a>
### `_kod`

**ID:** `SYMBOL-2e3954a102fac5e3` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_zr_2_r2_20_build_apk_2026_10_29.py:29–30`

```python
def _kod() -> str:
```

**Účel:** Vrátí text sestavovacího skriptu bez řádků komentářů.

**Vstupy:** Bez parametrů.

**Výstup:** Text skriptu.

**Postup:** Z `_t()` vynechá řádky, které po odsazení začínají `#`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Komentáře za kódem a blokové komentáře `<# … #>` zůstanou.

**Volající a návaznosti:** Testy README a věty u porovnání překladů.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-44087a49ba3d19b7"></a>
### `_git_info`

**ID:** `SYMBOL-44087a49ba3d19b7` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_zr_2_r2_20_build_apk_2026_10_29.py:33–36`

```python
def _git_info() -> str:
```

**Účel:** Vyřízne ze skriptu funkci `Git-Info`.

**Vstupy:** Bez parametrů.

**Výstup:** Text funkce.

**Postup:** Vezme text od `function Git-Info {` po další konec řádku s `function ` (hledaný od deseti znaků za začátkem).

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící funkce nebo poslední funkce ve skriptu vyhodí `ValueError`.

**Volající a návaznosti:** Testy `test_k_zr_2_git_info_pocita_mobile_zvlast_2026_10_29` a `test_k_zr_2_status_mobile_je_read_only_2026_10_29`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-6d4799fa3e9da281"></a>
### `test_k_zr_2_git_info_pocita_mobile_zvlast_2026_10_29`

**ID:** `SYMBOL-6d4799fa3e9da281` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_zr_2_r2_20_build_apk_2026_10_29.py:42–49`

```python
def test_k_zr_2_git_info_pocita_mobile_zvlast_2026_10_29():
```

**Účel:** Hlídá, že `Git-Info` počítá změny ve složce `mobile/` zvlášť.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Funkce musí obsahovat `ZmenenychMobile = -1`, volání `& $git.Source --no-optional-locks -C $Repo status --porcelain --untracked-files=no -- mobile 2>$null` a `$info.ZmenenychMobile = $stm.Count`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-f4dc018369e676b1"></a>
### `test_k_zr_2_readme_rozhoduje_jen_mobile_2026_10_29`

**ID:** `SYMBOL-f4dc018369e676b1` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_zr_2_r2_20_build_apk_2026_10_29.py:52–63`

```python
def test_k_zr_2_readme_rozhoduje_jen_mobile_2026_10_29():
```

**Účel:** Hlídá, že o tom, zda APK odpovídá commitu, rozhoduje README jen podle `mobile/`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Kód bez komentářů musí obsahovat `if ($gitInfo.ZmenenychMobile -gt 0) {` a `' - APK = commit (mobile cisty)'`. Věta „APK NENI presne tenhle commit“ smí být na jediném řádku a ten musí jmenovat `ZmenenychMobile`. Musí tam být výpočet `$mimoMobile = $gitInfo.Zmenenych - $gitInfo.ZmenenychMobile` a poznámka „poznamka: $mimoMobile zmenenych sledovanych souboru mimo mobile/“; stará podmínka `if ($gitInfo.Zmenenych -gt 0) {` tam být nesmí.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-c9394e3c073b59ce"></a>
### `test_k_zr_2_status_mobile_je_read_only_2026_10_29`

**ID:** `SYMBOL-c9394e3c073b59ce` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_zr_2_r2_20_build_apk_2026_10_29.py:66–69`

```python
def test_k_zr_2_status_mobile_je_read_only_2026_10_29():
```

**Účel:** Hlídá, že každé volání `git status` ve funkci `Git-Info` je jen ke čtení.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Každé volání `& $git….Source …` ve funkci, které obsahuje ` status `, musí začínat volbou `--no-optional-locks`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Když funkce žádné takové volání nemá, test projde. Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-8197787ed6fb97cc"></a>
### `test_r2_20_veta_netvrdi_stejny_obsah_2026_10_29`

**ID:** `SYMBOL-8197787ed6fb97cc` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_zr_2_r2_20_build_apk_2026_10_29.py:75–78`

```python
def test_r2_20_veta_netvrdi_stejny_obsah_2026_10_29():
```

**Účel:** Hlídá, že věta u porovnání překladů netvrdí stejný obsah.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Kód bez komentářů nesmí obsahovat „obsah prekladu je stejny“ a musí obsahovat „rozdil jen v bilych znacich - muze byt i uvnitr textu“ (volba `git diff -w` přehlíží bílé znaky i uvnitř textu).

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-c1f4321444a30873"></a>
### `test_r2_20_stop_zustava_2026_10_29`

**ID:** `SYMBOL-c1f4321444a30873` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_zr_2_r2_20_build_apk_2026_10_29.py:81–87`

```python
def test_r2_20_stop_zustava_2026_10_29():
```

**Účel:** Hlídá, že u rozdílu jen v bílých znacích sestavení dál zastaví.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Řádek s větou „rozdil jen v bilych znacich …“ musí po odsazení začínat `Die 'K-A7-1:` a obsahovat „JEN v mezerach / formatu“.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_run9_build_info_komentar_apk_postaveno_2026_11_09.py`

Soubor má 64 řádků (SHA-256 obsahu v LF `323e862883c51436656850a41c1d92a95a857b8a2276de6826dc1cfa3a0abbb7`). Přidal ho commit `97b22cc1c` (9. 11. 2026), dál ho změnily `121d07c4e` (10. 11. 2026) a `2de86dc6b` (19. 11. 2026: pomocná funkce vybírá zápis konkrétní verze). Modul hlídá, že komentář u `LATEST_APP_VERSION` v `backend/build_info.py` neříká „nepostaveno“ u APK, které je podle řádku „APK na telefonu“ v tabulce „CO JE V REPU“ v `docs/BACKLOG.md` postavené. Konstanta `_KOREN` je kořen repozitáře. Definic: 3; testů 1; pevně daných případů 1.

<a id="symbol-f727c685444fdb04"></a>
### `_apk_radek`

**ID:** `SYMBOL-f727c685444fdb04` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_build_info_komentar_apk_postaveno_2026_11_09.py:20–24`

```python
def _apk_radek() -> str:
```

**Účel:** Najde v `docs/BACKLOG.md` řádek tabulky „APK na telefonu“.

**Vstupy:** Bez parametrů.

**Výstup:** Text řádku.

**Postup:** Vrátí první řádek, který začíná `| **APK na telefonu** |`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Bez řádku selže assert, že řádek v BACKLOG nenalezen.

**Volající a návaznosti:** `test_komentar_latest_apk_odpovida_stavu_2026_11_09`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-1a74baf5793aff4e"></a>
### `_komentar_nad_latest`

**ID:** `SYMBOL-1a74baf5793aff4e` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_build_info_komentar_apk_postaveno_2026_11_09.py:27–48`

```python
def _komentar_nad_latest(verze: str) -> str:
```

**Účel:** Vrátí položku komentáře nad `LATEST_APP_VERSION` v `backend/build_info.py`, která patří k zadané verzi APK.

**Vstupy:** `verze` – verze APK ve tvaru `X.Y.Z+N` z řádku „APK na telefonu“.

**Výstup:** Text od posledního řádku, který zmiňuje `## [<verze>]`, po řádek před dalším zápisem jiné verze (`## [` bez zadané verze), nebo po konec komentáře.

**Postup:** Najde první řádek začínající `LATEST_APP_VERSION =`, nad ním souvislý blok řádků začínajících `#:`, v něm poslední řádek se zápisem `## [<verze>]` a vrátí řádky od něj po další zápis jiné verze. Od commitu `2de86dc6b` (19. 11. 2026); dřív vracela jen poslední zápis bloku, takže po zapsání nové, ještě nepostavené APK hledal test verzi z telefonu ve špatném zápisu.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Bez řádku `LATEST_APP_VERSION` vyhodí `StopIteration`; bez zápisu `## [<verze>]` v bloku selže assert se zprávou, který zápis chybí.

**Volající a návaznosti:** `test_komentar_latest_apk_odpovida_stavu_2026_11_09`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-b9599b934c582893"></a>
### `test_komentar_latest_apk_odpovida_stavu_2026_11_09`

**ID:** `SYMBOL-b9599b934c582893` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_build_info_komentar_apk_postaveno_2026_11_09.py:51–64`

```python
def test_komentar_latest_apk_odpovida_stavu_2026_11_09():
```

**Účel:** Hlídá, že komentář u nejnovější APK v `backend/build_info.py` neříká „nepostaveno“, když tabulka „CO JE V REPU“ říká postaveno.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Z řádku „APK na telefonu“ vezme verzi z prvního tučného údaje ve tvaru `X.Y.Z+N`; položka komentáře k této verzi (`_komentar_nad_latest(verze)`, od commitu `2de86dc6b`) musí obsahovat `## [<verze>]`. Stav čte jen z části buňky před první přeškrtnutou historií (` · ~~`): když obsahuje „✅ postaveno“, komentář nesmí obsahovat „nepostaveno“ a musí obsahovat „postaveno“.

**Vedlejší účinky:** Čtení dvou souborů.

**Chyby a meze:** Výsledek závisí na pracovním dokumentu `docs/BACKLOG.md`, který se průběžně mění. Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_run9_l10n_gb_mobil_2026_11_09.py`

Soubor má 143 řádků (SHA-256 obsahu v LF `39c5fb669467a6478307f65d32adb97159e6e14a9264603ad1c7ca60fd437783`). Přidal ho commit `0f4a46793` (9. 11. 2026) a od té doby se nezměnil. Modul hlídá, že `scripts/gb.ps1 mobil` pustí `flutter gen-l10n` a hlídá jeho výstup: porovná generované soubory `mobile/lib/l10n/*.dart` před a po; přepsaný nebo nový soubor zastaví (kód 1), selhaný gen-l10n je chyba (kód 1), beze změny se pokračuje (kód 0) a bez `package_config.json` nebo bez vygenerovaných souborů je výsledek „nevíme“ (kód 2). Testy vyříznou blok mezi značkami ze `scripts/gb.ps1` a pustí ho v PowerShellu se zástupnými funkcemi místo flutteru; bez PowerShellu se přeskočí. Konstanty: `REPO`, `GB` a `CLAUDE` (cesty), značka `_PS` a `_STUB` (text PowerShellu se zástupnými funkcemi `Pis`, `Hlavicka`, `PisTicho` a `SpustSledovane`; ta podle proměnné `TEST_REZIM` přepíše, přidá nebo smaže generované soubory, nebo zapíše chybu). Definic: 9; testů 5; pevně daných případů 9.

<a id="symbol-7831db7137ae67c4"></a>
### `_t`

**ID:** `SYMBOL-7831db7137ae67c4` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_l10n_gb_mobil_2026_11_09.py:29–30`

```python
def _t() -> str:
```

**Účel:** Přečte `scripts/gb.ps1` v UTF-8.

**Vstupy:** Bez parametrů.

**Výstup:** Text skriptu.

**Postup:** Vrátí `GB.read_text(encoding="utf-8")`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící soubor vyhodí `FileNotFoundError`.

**Volající a návaznosti:** `_blok` a statické testy modulu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-6f01d97a90fdaad8"></a>
### `_blok`

**ID:** `SYMBOL-6f01d97a90fdaad8` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_l10n_gb_mobil_2026_11_09.py:33–36`

```python
def _blok() -> str:
```

**Účel:** Vyřízne ze `scripts/gb.ps1` blok kontroly `flutter gen-l10n`.

**Vstupy:** Bez parametrů.

**Výstup:** Text bloku bez koncové značky.

**Postup:** Vezme text od řádku se značkou začátku bloku (`# --- … zacatek`) po první značku konce (`# --- … konec`) za ní.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící značka vyhodí `ValueError`.

**Volající a návaznosti:** `_spust` a `test_mobil_pousti_gen_l10n_po_analyze_pred_testem`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-75ffd1545c15b076"></a>
### `_powershell`

**ID:** `SYMBOL-75ffd1545c15b076` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_l10n_gb_mobil_2026_11_09.py:39–40`

```python
def _powershell() -> str | None:
```

**Účel:** Najde PowerShell na stroji, kde test běží.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta k `powershell`, jinak k `pwsh`, jinak `None`.

**Postup:** Dvakrát `shutil.which`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Značka `_PS` a `_spust`.

**Čas a životní cyklus:** Vyhodnocuje se i při načtení modulu (značka `_PS`).

<a id="symbol-32a7baf842fff6f6"></a>
### `_spust`

**ID:** `SYMBOL-32a7baf842fff6f6` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_l10n_gb_mobil_2026_11_09.py:66–89`

```python
def _spust(tmp_path: Path, rezim: str, balicky: bool = True) -> subprocess.CompletedProcess:
```

**Účel:** Připraví vymyšlený projekt a pustí blok `SpustGenL10n` v PowerShellu se zástupnými funkcemi.

**Vstupy:** `tmp_path`: dočasná složka; `rezim`: chování zástupného `SpustSledovane`; `balicky`: zda vytvořit `package_config.json` (výchozí ano).

**Výstup:** Objekt `subprocess.CompletedProcess`.

**Postup:** V dočasné složce vytvoří `mobile/lib/l10n` se dvěma generovanými soubory (`app_localizations.dart` a ručně upravený `app_localizations_cs.dart`) a `app_cs.arb`, při `balicky` i `mobile/.dart_tool/package_config.json`, a složku `logs`. Skript `t.ps1` (ASCII): `_STUB`, proměnné `$RepoRoot`, `$Zaklad`, `$Dnes`, `$Cas` a `$Co`, blok z `_blok` a volání `SpustGenL10n` s výpisem `KOD|<kód>`. Pustí PowerShell bez profilu a neinteraktivně s `-ExecutionPolicy Bypass`, limitem 120 s a proměnnou `TEST_REZIM=<režim>`.

**Vedlejší účinky:** Zápis souborů do dočasné složky, podproces PowerShell; flutter se nespouští.

**Chyby a meze:** Návratový kód nekontroluje (dělají to testy).

**Volající a návaznosti:** Dva testy chování modulu.

**Čas a životní cyklus:** Synchronní, čeká na konec procesu.

<a id="symbol-e063319c9db9473e"></a>
### `test_gen_l10n_kontrola`

**ID:** `SYMBOL-e063319c9db9473e` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_l10n_gb_mobil_2026_11_09.py:104–114`

```python
def test_gen_l10n_kontrola(rezim, kod, kus, tmp_path):
```

**Dekorátory:** `@_PS` · `@pytest.mark.parametrize(('rezim', 'kod', 'kus'), [5 případů], ids=['shoda', 'rucne-upraveny', 'novy-soubor', 'rozbity-arb', 'nic-nevygeneroval'])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá výsledek kontroly generovaného l10n pro pět chování `flutter gen-l10n`.

**Vstupy:** `rezim`, `kod`, `kus`; fixtura `tmp_path`; 5 případů: beze změny (`shoda`, kód 0, „STAV: OK“), přepsaný ručně upravený soubor (`rucne-upraveny`, kód 1, hláška o přepsání jednoho souboru), nový soubor (`novy-soubor`, kód 1, jeho cesta), rozbitý `.arb` (`rozbity-arb`, kód 1, „flutter gen-l10n skoncil s kodem 1“) a smazané generované soubory (`nic-nevygeneroval`, kód 2, „STAV: NEVIME“).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Kód PowerShellu musí být 0 a výstup musí obsahovat `SPUSTENO|flutter gen-l10n|`, `KOD|<kód>` a očekávaný text. U přepsání navíc jméno přepsaného souboru a „Test se NESPUSTIL“ a žádnou zmínku o nezměněném `app_localizations.dart`; u rozbitého `.arb` text chyby „Unexpected character“.

**Vedlejší účinky:** Viz `_spust`.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, 5 případů.

<a id="symbol-694099826b804e5e"></a>
### `test_bez_package_config_nespusti_gen_l10n_nevime`

**ID:** `SYMBOL-694099826b804e5e` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_l10n_gb_mobil_2026_11_09.py:118–124`

```python
def test_bez_package_config_nespusti_gen_l10n_nevime(tmp_path):
```

**Dekorátory:** `@_PS`

**Účel:** Hlídá, že bez `package_config.json` se gen-l10n nespustí a výsledek je „nevíme“.

**Vstupy:** Fixtura `tmp_path`; režim přepsání, bez `package_config.json`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Výstup musí obsahovat `KOD|2` a „package_config.json“, nesmí obsahovat `SPUSTENO|` a ručně upravený soubor musí zůstat beze změny. Podle docstringu by gen-l10n v čerstvém klonu bez `pub get` formátoval jinak a přepsal všechny soubory, takže by zastavil falešně.

**Vedlejší účinky:** Viz `_spust`.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-4735089c85a87d14"></a>
### `test_mobil_pousti_gen_l10n_po_analyze_pred_testem`

**ID:** `SYMBOL-4735089c85a87d14` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_l10n_gb_mobil_2026_11_09.py:127–134`

```python
def test_mobil_pousti_gen_l10n_po_analyze_pred_testem():
```

**Účel:** Hlídá pořadí kroků příkazu `gb.ps1 mobil`: analyze, gen-l10n, test.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V části `'mobil'` (do části `'push'`) musí `$a = SpustFlutterAnalyze` ležet před `$g = SpustGenL10n` a to před `SpustFlutterTest`; část musí obsahovat `if ($g -eq 0) { $t = SpustFlutterTest`. Blok musí volat `SpustSledovane -Program 'flutter' -Argumenty @('gen-l10n')`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Docstring modulu uvádí gen-l10n jako první krok, test ale vyžaduje pořadí analyze, gen-l10n, test. Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-477f5cc5caa06b8d"></a>
### `test_gb_ps1_je_ascii`

**ID:** `SYMBOL-477f5cc5caa06b8d` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_l10n_gb_mobil_2026_11_09.py:137–138`

```python
def test_gb_ps1_je_ascii():
```

**Účel:** Hlídá, že `scripts/gb.ps1` je čisté ASCII.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Každý znak textu (čteného v UTF-8) musí mít kód menší než 128.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-2459a64a99e0d1b1"></a>
### `test_claude_md_pokyn_gen_l10n`

**ID:** `SYMBOL-2459a64a99e0d1b1` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run9_l10n_gb_mobil_2026_11_09.py:141–143`

```python
def test_claude_md_pokyn_gen_l10n():
```

**Účel:** Hlídá, že pokyny pro agenty v `CLAUDE.md` zmiňují kontrolu gen-l10n.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `CLAUDE.md` musí obsahovat označení bloku (totéž jako ve značkách v `gb.ps1`), „flutter gen-l10n“ a „gb.ps1 mobil“.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.
