# Testy skriptů: sestavení hodinek skriptem sestav-hodinky.ps1

[Reference](../README.md) · [Reference veřejného skriptu `sestav-hodinky.ps1`](../garmin/sestav-hodinky.md) · [Sestavit a nahrát widget do Garminu](../../instalace/garmin-widget.md)

Jeden testový modul ve složce `scripts/tests/` hlídá veřejný skript `scripts/sestav-hodinky.ps1`, kterým si člověk mimo projekt na Windows sestaví widget i ciferník s vlastním klíčem a vlastním ID. Kontroluje kódy kroků K1 až K8 jako v návodu, to, že se klíč majitele nikdy nepoužije ani nečte, tvar a zakrytí adresy serveru, kopii projektu mimo repozitář, paměť pozadí widgetu z hlavičky `.prg`, diagnostiku bez tajemství, úplnost návodu a to, že skript nesmaže cizí složku. Statické testy čtou skript a dokumenty jako text; testy funkcí pouštějí funkce skriptu v PowerShellu nad smyšlenými vstupy v dočasné složce. Bez PowerShellu (a u některých testů mimo Windows nebo bez Connect IQ SDK) se přeskočí.

**Platnost (`test_sestav_hodinky_2026_10_30.py`):** Testový kód repozitáře; testy nejsou součástí APK, serveru ani aplikací hodinek. Hlídaný skript `scripts/sestav-hodinky.ps1` je veřejný skript pro sestavení widgetu a ciferníku mimo projekt. Spolu s manifesty `garmin-widget/GlucoBiteWidget/manifest.xml` a `garmin-cifernik/GlucoBiteFace/manifest.xml` je na HEAD `60cfb7572` shodný s revizí `07a4f642c` ostrého sestavení widgetu 1.31.0 a ciferníku 0.3.0, které majitel nainstaloval 18. 11. 2026. Skript ani testy ale nejsou součástí aplikací hodinek.

Stránka popisuje 27 definic jednoho modulu s 19 případy testů. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu a spuštění; hranice definic určil modul `ast` nad textem souboru, křížově ověřené odsazením. Soubory nemají vnořené funkce; anonymní funkce v argumentu dekorátoru je součástí karty testu. Konstanty modulů samostatnou identitu nemají a popisuje je úvod oddílu souboru. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`).

## Soubor `scripts/tests/test_sestav_hodinky_2026_10_30.py`

Soubor má 451 řádků (SHA-256 obsahu v LF `99323de2077597bd264c326b99d69cf289e19317fe439d202b686fae48123562`). Přidal ho commit `0a5c8e871` (30. 10. 2026); dál ho měnily commity `14f927ec0` (30. 10. 2026), `e854c5a09` (30. 10. 2026), `f1f3820c6` (4. 11. 2026), `b3fea5d30` (4. 11. 2026), `bbb0de1f6` (5. 11. 2026), `1a5c6e6b2` (5. 11. 2026). Modul z 30. 10. 2026 hlídá veřejný skript `scripts/sestav-hodinky.ps1`, kterým si člověk mimo projekt sestaví widget i ciferník podle návodu `docs/navody/hodinky-sestaveni/NAVOD.md`. Statické testy čtou text skriptu; testy funkcí načtou skript s přepínačem `-JenFunkce` a pouštějí jeho funkce nad smyšlenými vstupy v dočasné složce. Konstanty modulu jsou cesty, seznam kódů kroků `_KODY`, příznak veřejného klonu a značky `_BEZ_PS` a `_JEN_WIN`. Spouštěcí příkaz v docstringu uvádí cestu `backend/tests/`, soubor je ale ve `scripts/tests/`. Definic: 27, z toho 19 testů; testy celkem: 19 případů.

<a id="symbol-59d96252970aa3b6"></a>
### `_text`

**ID:** `SYMBOL-59d96252970aa3b6` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:60–63`

```python
def _text(p: Path) -> str:
```

**Účel:** Přečte soubor v UTF-8; chybějící soubor je chyba testu, ne přeskočení.

**Vstupy:** `p`: cesta.

**Výstup:** Text souboru.

**Postup:** Neexistuje-li soubor, zavolá `pytest.fail`; jinak vrátí text.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící soubor shodí test.

**Volající a návaznosti:** Většina funkcí a testů modulu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-1857972608c4131c"></a>
### `_kod`

**ID:** `SYMBOL-1857972608c4131c` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:66–69`

```python
def _kod() -> str:
```

**Účel:** Vrátí vykonávané řádky skriptu bez komentářů a bloku nápovědy.

**Vstupy:** Bez parametrů.

**Výstup:** Text spojený znakem konce řádku.

**Postup:** Odstraní bloky `<# … #>` a řádky, které po odsazení začínají `#`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Komentář za kódem na témže řádku zůstává.

**Volající a návaznosti:** Statické testy modulu a `test_g6_pamet_pozadi_z_hlavicky_2026_10_30`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-99bd555827e926c6"></a>
### `_powershell`

**ID:** `SYMBOL-99bd555827e926c6` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:72–74`

```python
def _powershell() -> str | None:
```

**Účel:** Najde PowerShell na stroji, kde test běží.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta k `powershell`, jinak k `pwsh`, jinak `None`.

**Postup:** Dvakrát `shutil.which`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Konstanta `_BEZ_PS` a funkce, které PowerShell spouštějí.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-dd0e717a74a83dcb"></a>
### `_ps`

**ID:** `SYMBOL-dd0e717a74a83dcb` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:81–94`

```python
def _ps(telo: str, timeout: int = 180) -> str:
```

**Účel:** Načte skript s přepínačem `-JenFunkce` a pustí v PowerShellu zadaný příkaz.

**Vstupy:** `telo`: příkaz PowerShellu; `timeout`: limit v sekundách (výchozí 180).

**Výstup:** Standardní výstup bez okrajových mezer.

**Postup:** Ověří existenci skriptu, sestaví příkaz `$ErrorActionPreference = 'Stop'; . '<skript>' -JenFunkce; <telo>` a spustí ho s `-NoProfile -NonInteractive -ExecutionPolicy Bypass -Command`. Návratový kód musí být 0.

**Vedlejší účinky:** Spuštění PowerShellu; funkce skriptu se jen načtou (dot-source), hlavní běh ne.

**Chyby a meze:** Nenulový kód shodí assert s výstupem.

**Volající a návaznosti:** Testy funkcí PowerShellu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-98e82b3fb87f36d8"></a>
### `_manifest_id`

**ID:** `SYMBOL-98e82b3fb87f36d8` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:97–100`

```python
def _manifest_id(proj: Path) -> str:
```

**Účel:** Přečte ID aplikace z manifestu projektu hodinek.

**Vstupy:** `proj`: složka projektu.

**Výstup:** ID malými písmeny.

**Postup:** Regulárním výrazem najde atribut `id` prvku `<iq:application …>` v `manifest.xml`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Nenalezení shodí assert.

**Volající a návaznosti:** Testy vlastního ID a kopie projektu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-c4c5eeafa48634a5"></a>
### `test_skript_existuje_a_je_ciste_ascii_2026_10_30`

**ID:** `SYMBOL-c4c5eeafa48634a5` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:104–107`

```python
def test_skript_existuje_a_je_ciste_ascii_2026_10_30() -> None:
```

**Účel:** Hlídá, že skript existuje a je čisté ASCII.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Skript musí existovat (`_text`) a v jeho bajtech nesmí být hodnota nad 127.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-4eae82821e64aad4"></a>
### `test_powershell_parser_nula_chyb_2026_10_30`

**ID:** `SYMBOL-4eae82821e64aad4` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:111–121`

```python
def test_powershell_parser_nula_chyb_2026_10_30() -> None:
```

**Dekorátory:** `@_BEZ_PS`

**Účel:** Hlídá, že parser PowerShellu ve skriptu nenajde chybu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pustí `[System.Management.Automation.Language.Parser]::ParseFile` nad skriptem a vypíše počet chyb; výstup musí být „0“.

**Vedlejší účinky:** Spuštění PowerShellu (jen rozbor textu skriptu).

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-dcd7ade7c7b141e9"></a>
### `test_kody_kroku_k1_az_k8_v_poradi_2026_10_30`

**ID:** `SYMBOL-dcd7ade7c7b141e9` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:124–133`

```python
def test_kody_kroku_k1_az_k8_v_poradi_2026_10_30() -> None:
```

**Účel:** Hlídá, že skript vypisuje kódy kroků K1 až K8 v pořadí návodu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pro každý kód z `_KODY` musí ve vykonávaných řádcích být řádek začínající `Krok '<kód>' ` a jejich pozice musí jít vzestupně. Kód musí obsahovat výpis `Write-Host "[$Kod] $Text"` a text zastavení `"  STOP [$kod] $Text"`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-eed68ceb81f280a2"></a>
### `test_klic_jen_vlastni_nikdy_majitele_2026_10_30`

**ID:** `SYMBOL-eed68ceb81f280a2` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:136–144`

```python
def test_klic_jen_vlastni_nikdy_majitele_2026_10_30() -> None:
```

**Účel:** Hlídá, že kompilátor dostane jen vlastní klíč uživatele a klíč majitele se nikdy nečte.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Kód musí předávat `-y $KlicSoubor` a `-KlicSoubor $klic.Cesta`, nesmí předat `-y` přímo na `developer_key`, musí obsahovat `$KlicMajitele` a `Test-KlicCesta` a na žádném řádku nesmí `Get-FileHash`, `ReadAll…` ani `Get-Content` pracovat s `$KlicMajitele`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-056e02fc8ab155d9"></a>
### `test_zadna_sit_git_ani_evidence_2026_10_30`

**ID:** `SYMBOL-056e02fc8ab155d9` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:147–152`

```python
def test_zadna_sit_git_ani_evidence_2026_10_30() -> None:
```

**Účel:** Hlídá, že skript nestahuje ze sítě, nemění git ani evidenci projektu a uklidí proměnnou Javy.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Kód nesmí obsahovat `Invoke-WebRequest`, `Invoke-RestMethod`, `WebClient`, `Start-BitsTransfer`, `EVIDENCE-BUILDU` ani `CHANGELOG-`, ani volání gitu s `add`, `commit`, `push`, `pull`, `checkout`, `reset`, `switch` nebo `status`. Musí obsahovat `Uklid-Java` a `Remove-Item Env:JAVA_TOOL_OPTIONS`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-8cb4572abc388ca1"></a>
### `test_gitignore_hodinky_vystup_2026_10_30`

**ID:** `SYMBOL-8cb4572abc388ca1` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:155–157`

```python
def test_gitignore_hodinky_vystup_2026_10_30() -> None:
```

**Účel:** Hlídá, že výstupní složka skriptu je v `.gitignore`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Mezi řádky `.gitignore` bez okrajových mezer musí být `/hodinky-vystup/` (kopie projektu s adresou serveru a sestavené soubory).

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-287d8a2c323307df"></a>
### `test_tvar_adresy_serveru_2026_10_30`

**ID:** `SYMBOL-287d8a2c323307df` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:162–186`

```python
def test_tvar_adresy_serveru_2026_10_30() -> None:
```

**Dekorátory:** `@_BEZ_PS`

**Účel:** Hlídá, které adresy serveru funkce `Test-AdresaServeru` přijme v běžném a ve zkušebním režimu.

**Vstupy:** Bez parametrů (14 adres s očekávaným výsledkem v kódu testu).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pro každou adresu zavolá `Test-AdresaServeru` s příznakem zkušebního režimu a prázdný výsledek bere jako OK. V běžném režimu projde jen HTTPS adresa hostitele bez cesty, i s portem. Zastavit musí lomítko na konci, cesta, HTTP, vyhrazená ukázková doména nejvyšší úrovně, localhost, adresy IP, příliš dlouhé jméno hostitele a konec řádku za adresou. Ve zkušebním režimu projde HTTP na loopbacku jen s portem zkušebny 18765, s jiným portem ne.

**Vedlejší účinky:** Spuštění PowerShellu (`_ps`).

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-01aed0f26a7bcf17"></a>
### `test_maskovani_adresy_2026_10_30`

**ID:** `SYMBOL-01aed0f26a7bcf17` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:190–200`

```python
def test_maskovani_adresy_2026_10_30() -> None:
```

**Dekorátory:** `@_BEZ_PS`

**Účel:** Hlídá, jak funkce `Maskuj-Adresu` zakryje adresu serveru pro výpisy.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Ze dvou adres se jménem hostitele musí zůstat schéma, první znak hostitele, tři hvězdičky a doména nejvyšší úrovně; z adresy IP schéma, první znak a hvězdičky. Ostatní části jména ani adresy ve výsledku nesmějí být. Prázdný vstup dá `(nezadana)`.

**Vedlejší účinky:** Spuštění PowerShellu (`_ps`).

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-c41d07dfd3c36f6c"></a>
### `test_parse_verze_javy_2026_10_30`

**ID:** `SYMBOL-c41d07dfd3c36f6c` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:204–209`

```python
def test_parse_verze_javy_2026_10_30() -> None:
```

**Dekorátory:** `@_BEZ_PS`

**Účel:** Hlídá, jak funkce `Parse-VerzeJavy` čte hlavní verzi z výpisu `java -version`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pro výpis OpenJDK 25.0.3, výpis Javy 1.8.0, výpis OpenJDK „17“ a nesmyslný text musí výsledek být 25, 8, 17 a 0.

**Vedlejší účinky:** Spuštění PowerShellu (`_ps`).

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-6f3a243558004dd2"></a>
### `test_seznam_modelu_z_manifestu_2026_10_30`

**ID:** `SYMBOL-6f3a243558004dd2` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:213–220`

```python
def test_seznam_modelu_z_manifestu_2026_10_30() -> None:
```

**Dekorátory:** `@_BEZ_PS`

**Účel:** Hlídá, že funkce `Nacti-Modely` vrátí přesně seznam modelů z manifestu widgetu i ciferníku.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** U obou projektů odstraní z manifestu komentáře, vytáhne regulárním výrazem ID prvků `<iq:product …/>` a porovná je s výstupem `Nacti-Modely`. Seznam musí obsahovat `fenix9pro43mm` a `venusq2` a žádný model nesmí začínat `instinct3solar` ani `instincte`.

**Vedlejší účinky:** Čtení souborů; spuštění PowerShellu (`_ps`).

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-f7bd8cbe1e9a467d"></a>
### `test_cesta_klice_majitel_repo_stop_tmp_ok_2026_10_30`

**ID:** `SYMBOL-f7bd8cbe1e9a467d` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:225–237`

```python
def test_cesta_klice_majitel_repo_stop_tmp_ok_2026_10_30(tmp_path: Path) -> None:
```

**Dekorátory:** `@_BEZ_PS` · `@_JEN_WIN`

**Účel:** Hlídá, že funkce `Test-KlicCesta` odmítne klíč majitele a každý klíč v repozitáři a přijme klíč mimo něj.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Šest cest: klíč majitele ve widgetu, jeho přejmenovaná kopie, klíč ve složce ciferníku, v `docs` a ve výstupní složce `hodinky-vystup` musí dát zastavení; klíč ve složce `.glucobite-hodinky` v dočasném profilu musí projít.

**Vedlejší účinky:** Spuštění PowerShellu (`_ps`); klíče se nevytvářejí ani nečtou.

**Chyby a meze:** Jen na Windows; bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-e3db57ad14868bc8"></a>
### `test_vlastni_id_vygeneruje_a_pak_nemeni_2026_10_30`

**ID:** `SYMBOL-e3db57ad14868bc8` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:241–264`

```python
def test_vlastni_id_vygeneruje_a_pak_nemeni_2026_10_30(tmp_path: Path) -> None:
```

**Dekorátory:** `@_BEZ_PS`

**Účel:** Hlídá, že skript vyrobí uživateli vlastní ID widgetu a ciferníku, uloží je a podruhé už nemění; ID majitele odmítne.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Načte nastavení z neexistujícího souboru, zavolá `Zajisti-Id` s ID majitele z obou manifestů, uloží a znovu načte nastavení a zavolá `Zajisti-Id` podruhé. Obě nová ID musí mít tvar UUID, lišit se od sebe i od ID majitele, chyba musí být prázdná a nová musí být obě pole; po druhém volání se ID nezmění a nové není žádné. Nastavení s ID widgetu majitele musí dát chybu se slovem „majitele“.

**Vedlejší účinky:** Zápis souboru nastavení do dočasné složky; spuštění PowerShellu.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-af6c421f2ac1cea9"></a>
### `test_kopie_projektu_s_vlastnim_id_a_adresou_repo_beze_zmeny_2026_10_30`

**ID:** `SYMBOL-af6c421f2ac1cea9` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:269–297`

```python
def test_kopie_projektu_s_vlastnim_id_a_adresou_repo_beze_zmeny_2026_10_30(tmp_path: Path) -> None:
```

**Dekorátory:** `@_BEZ_PS` · `@_JEN_WIN`

**Účel:** Hlídá, že funkce `Priprav-Projekt` připraví kopii widgetu s vlastním ID a adresou serveru a repozitář nezmění.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Připraví kopii widgetu do pracovní složky s vymyšleným ID a testovací adresou. Výstup musí být prázdný; manifest kopie musí mít nové ID a ne ID majitele; vygenerovaný `GlucoBiteServer.mc` musí obsahovat adresu s cestou `/api/v1/garmin-ciq` bez zástupných `@@` a šablona `.sablona` v kopii nesmí zůstat. V kopii nesmí být klíč ani binárka (`developer_key*`, `.der`, `.pem`, `.key`, `.prg`) ani složka `bin`. Otisk manifestu v repozitáři i existence `GlucoBiteServer.mc` v repozitáři se nesmějí změnit. Kopie mimo pracovní složku se musí odmítnout hláškou „neni v pracovni slozce“.

**Vedlejší účinky:** Zápis kopie do dočasné složky; čtení repozitáře; spuštění PowerShellu.

**Chyby a meze:** Jen na Windows; bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-d2822c4cf67fe238"></a>
### `_prg`

**ID:** `SYMBOL-d2822c4cf67fe238` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:300–302`

```python
def _prg(sekce: list[tuple[int, bytes]]) -> bytes:
```

**Účel:** Sestaví syntetický soubor `.prg` ze sekcí.

**Vstupy:** `sekce`: seznam dvojic (značka, data).

**Výstup:** Bajty souboru.

**Postup:** Za každou sekci zapíše čtyřbajtovou značku a čtyřbajtovou délku (big-endian) a data, na konec přidá 32 nulových bajtů.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `test_g6_pamet_pozadi_z_hlavicky_2026_10_30`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-6a912c9dfd08a0f4"></a>
### `test_g6_pamet_pozadi_z_hlavicky_2026_10_30`

**ID:** `SYMBOL-6a912c9dfd08a0f4` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:306–322`

```python
def test_g6_pamet_pozadi_z_hlavicky_2026_10_30(tmp_path: Path) -> None:
```

**Dekorátory:** `@_BEZ_PS`

**Účel:** Hlídá, že funkce `Zmer-Pozadi` přečte paměť pozadí widgetu z hlavičky `.prg` a skript nad limitem nebo při „nevím“ zastaví.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Ze čtyř souborů (sekce paměti s kódem 23836 a daty 5972 B, sekce s 25530 a 6803 B, soubor bez sekce a neexistující soubor) musí vyjít součet 29808 s rozpadem a bez chyby, součet 32333 (podle komentáře velikost verze 1.28.0, nad limitem 30 500 B), součet −1 s chybou „NEVIM“ a neprázdná chyba. Skript musí obsahovat `$PrgBgLimit    = 30500` a v kódu musí chyba G6 i součet nad limitem vést na `Die`.

**Vedlejší účinky:** Zápis syntetických souborů; spuštění PowerShellu.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-a04a743fb3be2245"></a>
### `test_diagnostika_bez_tajemstvi_2026_10_30`

**ID:** `SYMBOL-a04a743fb3be2245` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:327–349`

```python
def test_diagnostika_bez_tajemstvi_2026_10_30(tmp_path: Path) -> None:
```

**Dekorátory:** `@_BEZ_PS` · `@_JEN_WIN`

**Účel:** Hlídá, že soubor `diagnostika.txt` nese údaje pro pomoc, ale žádné tajemství.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zavolá `Zapis-Diagnostiku` se stavem kroku K6 (hláška s adresou serveru a cestou ke klíči v profilu uživatele, model, verze widgetu 1.31.0 a ciferníku 0.3.0) a výstupem překladu se smyšleným soukromým klíčem PEM (hlavička se skládá za běhu, aby zdroj sám nevypadal jako klíč) a jménem hostitele. Funkce musí vrátit cestu k `diagnostika.txt` v dočasné složce. Soubor musí obsahovat kód kroku, model, řádky „PowerShell:“, „Windows:“ a „Java:“ a zakrytou adresu; nesmí obsahovat plné jméno hostitele, hlavičku ani tělo klíče, cestu profilu ani jméno přihlášeného uživatele (má-li aspoň tři znaky).

**Vedlejší účinky:** Zápis souboru do dočasné složky; spuštění PowerShellu.

**Chyby a meze:** Jen na Windows; bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-e7d04a83fab6ca46"></a>
### `test_beh_neplatna_adresa_konci_stop_s_kodem_a_diagnostikou_2026_10_30`

**ID:** `SYMBOL-e7d04a83fab6ca46` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:354–375`

```python
def test_beh_neplatna_adresa_konci_stop_s_kodem_a_diagnostikou_2026_10_30(tmp_path: Path) -> None:
```

**Dekorátory:** `@_BEZ_PS` · `@_JEN_WIN`

**Účel:** Hlídá, že celý skript s neplatnou adresou serveru skončí zastavením s kódem kroku a diagnostikou dřív, než vyrobí klíč.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Spustí celý skript s adresou HTTP, modelem `fenix9pro43mm`, dočasnými složkami domova a výstupu a bez otevření Průzkumníka. Kód musí být 1, výstup musí obsahovat zastavení v kroku K1 nebo K2 (bez Connect IQ SDK skončí už v K1). Diagnostika musí mít výsledek „CHYBA“ a nesmí obsahovat jméno serveru; klíč ani `.prg` nesmí vzniknout.

**Vedlejší účinky:** Spuštění skriptu PowerShellu s dočasnými složkami; sestavení nezačne.

**Chyby a meze:** Jen na Windows; bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-fca8de748b353cf9"></a>
### `test_navod_ma_vsechny_casti_kroky_a_obrazky_2026_10_30`

**ID:** `SYMBOL-fca8de748b353cf9` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:379–398`

```python
def test_navod_ma_vsechny_casti_kroky_a_obrazky_2026_10_30() -> None:
```

**Účel:** Hlídá úplnost návodu sestavení hodinek a jeho obrázky.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Návod musí obsahovat všech osm kódů kroků, sedm názvů částí ve vykání (například „Co budete mít na konci“ a „Když se zaseknete“), cestu ke skriptu, odkaz na stažení Connect IQ SDK a slova „aplikace ve vývoji“ a „vlastní odpovědnost“. Zakázané výrazy podle pravidel textu nesmějí být v návodu ani ve skriptu. Mimo veřejný klon musí být každý zástupný obrázek `WIN-*` nebo `MOB-*` uvedený v `SCREENSHOTY-PRO-MAJITELE.md`; ostatní obrázky musí existovat.

**Vedlejší účinky:** Čtení souborů.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-621d5bf08a6e2609"></a>
### `test_prirucka_15_odkazuje_na_bfu_navod_2026_10_30`

**ID:** `SYMBOL-621d5bf08a6e2609` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:401–409`

```python
def test_prirucka_15_odkazuje_na_bfu_navod_2026_10_30() -> None:
```

**Účel:** Hlídá, že příručka 15 odkazuje na návod a skript; ve veřejném klonu ověří návod a skript jinak.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Ve veřejném klonu (bez `tools/export/export.py`) musí návod zmiňovat skript a skript existovat. Jinak musí příručka `15-SESTAV-SI-APK-WIDGET-CIFERNIK.md` obsahovat cestu návodu i skriptu.

**Vedlejší účinky:** Čtení souborů.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-5e3a20758ccd5340"></a>
### `_sdk_je`

**ID:** `SYMBOL-5e3a20758ccd5340` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:412–414`

```python
def _sdk_je() -> bool:
```

**Účel:** Zjistí, zda je na stroji Connect IQ SDK.

**Vstupy:** Bez parametrů.

**Výstup:** `True`, když ve složce `Garmin/ConnectIQ/Sdks` v `%APPDATA%` je některé SDK s `bin/monkeyc.bat`.

**Postup:** Glob nad složkou SDK.

**Vedlejší účinky:** Čtení metadat souborů; volá se už při načtení modulu (podmínka dekorátoru).

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Dekorátor `test_cizi_pracovni_slozka_bez_znacky_zustane_2026_10_30`.

**Čas a životní cyklus:** Synchronní; jednou při sběru testů.

<a id="symbol-1de4fb44b554fb61"></a>
### `_beh_zkusebna`

**ID:** `SYMBOL-1de4fb44b554fb61` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:417–425`

```python
def _beh_zkusebna(tmp_path: Path, vystup: Path) -> subprocess.CompletedProcess:
```

**Účel:** Spustí celý skript ve zkušebním režimu se serverem zkušebny na loopbacku.

**Vstupy:** `tmp_path`; `vystup`: výstupní složka.

**Výstup:** `CompletedProcess` se zachyceným výstupem.

**Postup:** Spustí skript s `-Zkusebna`, adresou HTTP na loopbacku s portem 18765, modelem `fenix9pro43mm`, dočasným domovem, zadanou výstupní složkou a bez Průzkumníka; limit 900 sekund.

**Vedlejší účinky:** Spuštění skriptu PowerShellu (včetně Connect IQ SDK na stroji).

**Chyby a meze:** Návratový kód nekontroluje.

**Volající a návaznosti:** `test_cizi_pracovni_slozka_bez_znacky_zustane_2026_10_30`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-ad20291084ce1a9c"></a>
### `test_cizi_pracovni_slozka_bez_znacky_zustane_2026_10_30`

**ID:** `SYMBOL-ad20291084ce1a9c` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_sestav_hodinky_2026_10_30.py:431–451`

```python
def test_cizi_pracovni_slozka_bez_znacky_zustane_2026_10_30(tmp_path: Path) -> None:
```

**Dekorátory:** `@_BEZ_PS` · `@_JEN_WIN` · `@pytest.mark.skipif(not _sdk_je(), reason="…")` (důvod přeskočení shrnuje pole Chyby a meze)

**Účel:** Hlídá, že skript nesmaže cizí složku, která má jméno jeho pracovní složky, ale nemá jeho značku.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Ve výstupní složce vytvoří soubory ve starší `prace` a v `prace-glucobite-hodinky`. První běh ve zkušebním režimu musí skončit nenulovým kódem s hláškou „chybi znacka“ a oba soubory musí zůstat. Po odstranění cizí složky musí druhý běh skončit kódem 0, starou `prace` nechat a `prace-glucobite-hodinky` po sobě nenechat.

**Vedlejší účinky:** Zápis do dočasné složky; dva běhy celého skriptu (`_beh_zkusebna`).

**Chyby a meze:** Jen na Windows s PowerShellem a Connect IQ SDK; jinak se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.
