# Testy skriptů: kontrola zdraví, shoda hostu a commitu a brána CO BĚŽÍ

[Reference](../README.md) · [Reference provozní kontroly zdraví](../provoz/kontrola-zdravi.md) · [Funkce `Get-ShodaCommitu`](../provoz/kontrola-zdravi.md#get-shodacommitu) · [Tabulková brána CO BĚŽÍ](../provoz/brana-co-bezi.md)

Pět testových modulů ve složce `scripts/tests/` hlídá dva vývojářské nástroje. Tři se týkají kontroly zdraví `scripts/health-check.ps1`: přesměrování standardního vstupu u `docker exec` ve vzdáleném skriptu, shodu hostitele odkazu v e-mailu s obnovou hesla a App Linku v APK (bez adres ve výpisu) a porovnání commitu počítače a serveru podle plného hashe. Dva se týkají brány CO BĚŽÍ `scripts/check-co-bezi.py`: falešná zastavení na názvech záloh a pinech balíků a poznání zápisu instalace APK jen z celého slova. Statické testy čtou skripty jako text. Testy chování vyříznou funkci PowerShellu a pustí ji nad podvrženými vstupy v dočasné složce (bez PowerShellu se přeskočí), nebo pustí bránu nad malým vymyšleným repozitářem. Ssh, server ani skutečná konfigurace se nepoužívají.

**Platnost:** Testový kód repozitáře; testy nejsou součástí APK, serveru ani aplikací hodinek. Hlídané `scripts/health-check.ps1` a `scripts/_ssh-common.ps1` jsou vývojářské nástroje, které se spouštějí z repozitáře na počítači (vzdálenou část pošle kontrola zdraví na server přes ssh); na HEAD `60cfb7572` jsou shodné s revizí `1dae80729` backendu 1.56.0 (nasazen 18. 11. 2026), v žádném vydání ale nejsou.

**Platnost u brány CO BĚŽÍ:** Testový kód repozitáře; testy nejsou součástí žádného vydání. Hlídaná brána `scripts/check-co-bezi.py` je vývojářský nástroj jen v repozitáři. Na HEAD `60cfb7572` ji naposledy změnil commit `e629a258b` (18. 11. 2026, po nasazení backendu 1.56.0): značka instalace se pozná jen z celého slova „NAINSTALOVÁNO“ nebo „NAINSTALOVANO“.

Druhý test prvního modulu čte navíc `.gitignore` a skripty sestavení hodinek; ty jsou na HEAD shodné s revizí `07a4f642c` ostrého sestavení widgetu 1.31.0 a ciferníku 0.3.0, které majitel nainstaloval 18. 11. 2026.

Stránka popisuje 32 definic pěti modulů s 41 případy testů. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu a spuštění; hranice definic určil modul `ast` nad textem souboru, křížově ověřené odsazením. Soubory nemají vnořené ani anonymní funkce. Konstanty modulů samostatnou identitu nemají a popisuje je úvod oddílu souboru. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`). Obrázkové značky z názvů testů, komentářů a řetězců kódu jsou v citacích na této stránce vynechané.

## Soubor `scripts/tests/test_k6_8_health_docker_exec_stdin_2026_11_04.py`

Soubor má 46 řádků (SHA-256 obsahu v LF `7815838513d20c8674a8e64c475f2a5f64775ffde53b79cde2350f0a4d50ee5c`). Přidal ho commit `f1634a4c6` (3. 11. 2026) a od té doby se nezměnil. Modul ze 3. 11. 2026 (název souboru nese datum 4. 11.) hlídá přesměrování standardního vstupu ve vzdáleném skriptu kontroly zdraví a dočasný soubor konfigurace ze sestavení hodinek. Konstanta `_HC` je cesta ke `scripts/health-check.ps1`. Definic: 3, z toho 2 testy; testy celkem: 2 případy.

<a id="symbol-b99f3b7e58f4f218"></a>
### `_vzdaleny_skript`

**ID:** `SYMBOL-b99f3b7e58f4f218` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k6_8_health_docker_exec_stdin_2026_11_04.py:21–24`

```python
def _vzdaleny_skript() -> str:
```

**Účel:** Vrátí šablonu vzdáleného skriptu kontroly zdraví.

**Vstupy:** Bez parametrů.

**Výstup:** Text šablony bez ukončovacího řádku.

**Postup:** Vezme text `scripts/health-check.ps1` od přiřazení `$sablona = @'` po první následující řádek `'@` (konec here-stringu), tedy šablonu skriptu, který kontrola zdraví pouští na serveru přes ssh.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Bez začátku nebo konce šablony vyhodí `str.index` výjimku `ValueError`.

**Volající a návaznosti:** `test_docker_exec_ma_stdin_z_dev_null_2026_11_04`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-190fa924252cdf8c"></a>
### `test_docker_exec_ma_stdin_z_dev_null_2026_11_04`

**ID:** `SYMBOL-190fa924252cdf8c` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k6_8_health_docker_exec_stdin_2026_11_04.py:27–35`

```python
def test_docker_exec_ma_stdin_z_dev_null_2026_11_04():
```

**Účel:** Hlídá, že každé `docker exec` ve vzdáleném skriptu kontroly zdraví má standardní vstup z `/dev/null`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vybere řádky šablony, které nejsou komentářem a obsahují `docker exec` nebo `docker compose exec`. Aspoň jeden takový řádek musí být (jinak se změnil tvar šablony) a každý musí obsahovat `< /dev/null`. Podle docstringu jde o past ze září 2026: příkaz pod ssh, který čte standardní vstup, spolkl zbytek vzdáleného skriptu a další oddíly výpisu chyběly.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chyba uvádí prvních 90 znaků každého řádku bez přesměrování. Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-b0f44f9abaa490be"></a>
### `test_gitignore_docasny_config_2026_11_04`

**ID:** `SYMBOL-b0f44f9abaa490be` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k6_8_health_docker_exec_stdin_2026_11_04.py:38–46`

```python
def test_gitignore_docasny_config_2026_11_04():
```

**Účel:** Hlídá, že dočasný soubor konfigurace ze sestavení hodinek je v `.gitignore`.

**Vstupy:** Bez parametrů; čte `.gitignore` a oba skripty sestavení hodinek.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `.gitignore` musí mít řádek `glucobite.config.json.tmp-*`. Skripty `garmin-widget/build-widget.ps1` a `garmin-cifernik/build-cifernik.ps1` musí obsahovat `'.tmp-'`, tedy dál ukládat konfiguraci přes dočasný soubor s touto příponou. Podle komentáře přerušené sestavení soubor nechalo ležet a hrozilo, že se s adresou serveru dostane do commitu.

**Vedlejší účinky:** Čtení tří souborů.

**Chyby a meze:** Obsah skutečné konfigurace se nečte. Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_k_a3g5_2_health_shoda_hostu_2026_11_03.py`

Soubor má 128 řádků (SHA-256 obsahu v LF `5bdbc987160f4f9b4e4be19fb0bdff4ce0eecc2587de0ff5329e97b34634b1e6`). Přidal ho commit `49226f506` (3. 11. 2026) a od té doby se nezměnil. Modul ze 3. 11. 2026 hlídá shodu hostitele odkazu v e-mailu s obnovou hesla (na serveru z `PUBLIC_BASE_URL`) a hostitele App Linku v APK (na počítači z `GB_API_BASE_URL`). Když se rozejdou, Android odkaz neověří a otevře prohlížeč. Server posílá jen otisk MD5 hostitele a počítač ho porovná se svým; do výpisu nejde žádná adresa. Testy chování nepoužívají ssh: funkci vyříznou a pustí v PowerShellu. Konstanta `_HC` je cesta ke skriptu. Definic: 10, z toho 4 testy; testy celkem: 11 případů.

<a id="symbol-7a447855d9c7da2e"></a>
### `_kod`

**ID:** `SYMBOL-7a447855d9c7da2e` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_a3g5_2_health_shoda_hostu_2026_11_03.py:32–33`

```python
def _kod() -> str:
```

**Účel:** Přečte `scripts/health-check.ps1` v UTF-8.

**Vstupy:** Bez parametrů.

**Výstup:** Text skriptu.

**Postup:** Vrátí `read_text(encoding="utf-8")` konstanty `_HC`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící soubor vyhodí `FileNotFoundError`.

**Volající a návaznosti:** Pomocné funkce a statické testy modulu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-2cb2577d9f6e0604"></a>
### `_funkce`

**ID:** `SYMBOL-2cb2577d9f6e0604` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_a3g5_2_health_shoda_hostu_2026_11_03.py:36–39`

```python
def _funkce(jmeno: str) -> str:
```

**Účel:** Vyřízne ze skriptu kontroly zdraví text jedné funkce PowerShellu.

**Vstupy:** `jmeno`: jméno funkce.

**Výstup:** Text funkce od deklarace po uzavírací závorku na začátku řádku.

**Postup:** Regulárním výrazem (víceřádkový režim, tečka zahrnuje konec řádku) najde nejkratší úsek od řádku `function <jméno> {` na začátku řádku po první řádek, který začíná `}`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící funkce: assert selže se zprávou, že funkce chybí.

**Volající a návaznosti:** `_spust`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-305a32901896e86d"></a>
### `_vzdaleny_skript`

**ID:** `SYMBOL-305a32901896e86d` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_a3g5_2_health_shoda_hostu_2026_11_03.py:42–45`

```python
def _vzdaleny_skript() -> str:
```

**Účel:** Vrátí šablonu vzdáleného skriptu kontroly zdraví.

**Vstupy:** Bez parametrů.

**Výstup:** Text šablony.

**Postup:** Vezme text z `_kod` od přiřazení `$sablona = @'` po první následující řádek `'@` (konec here-stringu), tedy šablonu skriptu, který kontrola zdraví pouští na serveru přes ssh.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Bez začátku nebo konce šablony vyhodí `str.index` výjimku `ValueError`.

**Volající a návaznosti:** `test_server_posila_jen_otisk_hostu_2026_11_03`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-4d61a98634a9d45d"></a>
### `_powershell`

**ID:** `SYMBOL-4d61a98634a9d45d` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_a3g5_2_health_shoda_hostu_2026_11_03.py:48–49`

```python
def _powershell() -> str | None:
```

**Účel:** Najde PowerShell na stroji, kde test běží.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta k `powershell`, jinak k `pwsh`, jinak `None`.

**Postup:** Dvakrát `shutil.which`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Podmínka přeskočení `test_get_shoda_hostu_2026_11_03` a `_spust`.

**Čas a životní cyklus:** Vyhodnocuje se i při načtení modulu (dekorátor `skipif`).

<a id="symbol-1f986d28c2c3746b"></a>
### `_md5`

**ID:** `SYMBOL-1f986d28c2c3746b` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_a3g5_2_health_shoda_hostu_2026_11_03.py:52–53`

```python
def _md5(h: str) -> str:
```

**Účel:** Vrátí otisk MD5 textu jako šestnáctkový řetězec.

**Vstupy:** `h`: text (jméno hostitele).

**Výstup:** 32 šestnáctkových znaků.

**Postup:** `hashlib.md5(h.encode()).hexdigest()`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Parametry `test_get_shoda_hostu_2026_11_03` (při načtení modulu).

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-68bc242b066c12bd"></a>
### `test_ps1_je_ascii_2026_11_03`

**ID:** `SYMBOL-68bc242b066c12bd` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_a3g5_2_health_shoda_hostu_2026_11_03.py:59–60`

```python
def test_ps1_je_ascii_2026_11_03():
```

**Účel:** Hlídá, že skript kontroly zdraví je čisté ASCII.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Každý znak textu z `_kod` musí mít kód menší než 128.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-35a3d077f7337a08"></a>
### `test_server_posila_jen_otisk_hostu_2026_11_03`

**ID:** `SYMBOL-35a3d077f7337a08` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_a3g5_2_health_shoda_hostu_2026_11_03.py:63–73`

```python
def test_server_posila_jen_otisk_hostu_2026_11_03():
```

**Účel:** Hlídá, že server do výpisu kontroly zdraví posílá o veřejné adrese jen otisk hostitele, nikdy hodnotu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Šablona musí vypisovat oddíl `@@PUBLICHOST@@`. Úsek od něj po další `echo "@@` musí volat `docker exec glucobite python -c`, číst `PUBLIC_BASE_URL` z prostředí kontejneru (`os.environ.get`), počítat `hashlib.md5` a znát výstupy `MD5=`, `PRAZDNE` a `CHYBA`. Úsek nesmí obsahovat `printenv` ani `cat ` a nesmí číst soubor `.env`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-d282b0efcee7e31e"></a>
### `test_pc_porovna_a_vypise_bez_hodnot_2026_11_03`

**ID:** `SYMBOL-d282b0efcee7e31e` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_a3g5_2_health_shoda_hostu_2026_11_03.py:76–82`

```python
def test_pc_porovna_a_vypise_bez_hodnot_2026_11_03():
```

**Účel:** Hlídá, že počítač porovná hostitele funkcí `Get-ShodaHostu` a adresu do výpisu nepíše.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Skript musí obsahovat přiřazení `$shodaHostu = Get-ShodaHostu (Get-Sekce $V 'PUBLICHOST') $pcApiUrl`, výpis výsledku „e-mail x App Link“ funkcí `Vysledek` a odkaz na `glucobite.config.json`. Žádné volání `Say` nesmí vypisovat `$pcApiUrl`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Zákaz kontroluje jen volání `Say` na témže řádku. Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-b42dc497b1daeb8a"></a>
### `_spust`

**ID:** `SYMBOL-b42dc497b1daeb8a` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_a3g5_2_health_shoda_hostu_2026_11_03.py:88–104`

```python
def _spust(srv: str, pc: str, tmp_path: Path) -> dict:
```

**Účel:** Pustí funkci `Get-ShodaHostu` v PowerShellu nad podvrženým oddílem serveru a adresou z počítače.

**Vstupy:** `srv`: text oddílu `@@PUBLICHOST@@`; `pc`: adresa API na počítači; `tmp_path`: dočasná složka.

**Výstup:** Slovník `Stav` a `Text` z výsledku funkce.

**Postup:** Do `t.ps1` v dočasné složce zapíše (v ASCII) text funkce z `_funkce`, její volání se vstupy v apostrofech (apostrofy zdvojí) a převod výsledku na JSON. Spustí PowerShell bez profilu a neinteraktivně s `-ExecutionPolicy Bypass` a časovým limitem 60 s; návratový kód musí být 0. Poslední řádek výstupu rozebere jako JSON.

**Vedlejší účinky:** Zápis souboru v dočasné složce, spuštění podprocesu PowerShell. Ssh ani server se nepoužije.

**Chyby a meze:** Ne-ASCII ve vstupech vyhodí při zápisu `UnicodeEncodeError`; překročení limitu vyhodí `TimeoutExpired`.

**Volající a návaznosti:** `test_get_shoda_hostu_2026_11_03`.

**Čas a životní cyklus:** Synchronní, čeká na konec procesu.

<a id="symbol-fe1fa5295ee34c49"></a>
### `test_get_shoda_hostu_2026_11_03`

**ID:** `SYMBOL-fe1fa5295ee34c49` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_a3g5_2_health_shoda_hostu_2026_11_03.py:123–128`

```python
def test_get_shoda_hostu_2026_11_03(srv, pc, stav, kus, tmp_path: Path):
```

**Dekorátory:** `@pytest.mark.skipif(_powershell() is None, reason="PowerShell na stroji není — ověří se na PC")` · `@pytest.mark.parametrize(('srv', 'pc', 'stav', 'kus'), [8 případů], ids=['shoda', 'shoda-tvar', 'neshoda', 'server-prazdne', 'server-chyba', 'sekce-chybi', 'pc-chybi', 'pc-nesmysl'])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá chování porovnání hostitele odkazu v e-mailu a App Linku v APK.

**Vstupy:** Parametrizace `srv`, `pc`, `stav`, `kus` (osm případů): shoda, shoda při jiné velikosti písmen, portu, koncovém lomítku a konci řádku `\r\n` ze ssh, neshoda, server hlásí `PRAZDNE`, server hlásí `CHYBA`, oddíl chybí, adresa na počítači chybí a adresa na počítači není adresa. Hostitelé jsou vymyšlené domény a otisk serveru počítá `_md5`; jména případů určuje `ids`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Bez PowerShellu se přeskočí. Jinak výsledek z `_spust` musí mít očekávaný stav (`ok`, `problem` nebo `nevime`) a text musí obsahovat očekávaný kus („shoda ano“, „shoda NE“, `PUBLIC_BASE_URL`, „nepodarilo“ nebo `GB_API_BASE_URL`). Text výsledku nesmí obsahovat ani jednu z vymyšlených domén.

**Vedlejší účinky:** Viz `_spust`.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, osm případů.

## Soubor `scripts/tests/test_k_a3h_4_health_plny_hash_2026_10_29.py`

Soubor má 160 řádků (SHA-256 obsahu v LF `288053afbd6c1950bc005952f7b101ae51abfa3f80bc3a5c8fbeb18f40ae5db3`). Přidal ho commit `23c6a581f` (29. 10. 2026) a od té doby se nezměnil. Modul z 29. 10. 2026 hlídá, že kontrola zdraví porovnává commit na počítači a na serveru podle plného hashe. Zkrácený hash nemá pevnou délku, takže dřívější porovnání hlásilo jiný commit i u téhož. Konstanty modulu (cesty ke skriptům a vymyšlený plný hash `_PLNY` doplněný nulami) samostatnou identitu nemají. Definic: 10, z toho 4 testy; testy celkem: 9 případů.

<a id="symbol-1de3868b35f553a5"></a>
### `_kod`

**ID:** `SYMBOL-1de3868b35f553a5` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_a3h_4_health_plny_hash_2026_10_29.py:32–33`

```python
def _kod(p: Path = _HC) -> str:
```

**Účel:** Přečte skript PowerShellu v UTF-8, výchozí je `scripts/health-check.ps1`.

**Vstupy:** `p`: cesta, výchozí `_HC`.

**Výstup:** Text skriptu.

**Postup:** Vrátí `p.read_text(encoding="utf-8")`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící soubor vyhodí `FileNotFoundError`.

**Volající a návaznosti:** `_funkce`, `_vzdaleny_skript` a statické testy modulu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-139d08f87df81963"></a>
### `_funkce`

**ID:** `SYMBOL-139d08f87df81963` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_a3h_4_health_plny_hash_2026_10_29.py:36–39`

```python
def _funkce(jmeno: str, p: Path = _HC) -> str:
```

**Účel:** Vyřízne text jedné funkce PowerShellu ze zadaného skriptu.

**Vstupy:** `jmeno`: jméno funkce; `p`: skript, výchozí `scripts/health-check.ps1`.

**Výstup:** Text funkce.

**Postup:** Regulárním výrazem (víceřádkový režim, tečka zahrnuje konec řádku) najde nejkratší úsek od řádku `function <jméno> {` na začátku řádku po první řádek, který začíná `}`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící funkce: assert selže se zprávou se jménem funkce a souboru.

**Volající a návaznosti:** `test_porovnava_plny_hash_ne_kratky_2026_10_29`, `test_get_shoda_commitu_2026_10_29` a `test_stejny_commit_ruzna_delka_kratkeho_hashe_je_ok_2026_10_29` (tam i `Get-Sekce` ze `scripts/_ssh-common.ps1`).

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-43579668ed2d8378"></a>
### `_vzdaleny_skript`

**ID:** `SYMBOL-43579668ed2d8378` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_a3h_4_health_plny_hash_2026_10_29.py:42–45`

```python
def _vzdaleny_skript() -> str:
```

**Účel:** Vrátí šablonu vzdáleného skriptu kontroly zdraví.

**Vstupy:** Bez parametrů.

**Výstup:** Text šablony.

**Postup:** Vezme text z `_kod` od přiřazení `$sablona = @'` po první následující řádek `'@` (konec here-stringu), tedy šablonu skriptu, který kontrola zdraví pouští na serveru přes ssh.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Bez začátku nebo konce šablony vyhodí `str.index` výjimku `ValueError`.

**Volající a návaznosti:** `test_porovnava_plny_hash_ne_kratky_2026_10_29`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-309dc129d60ef49f"></a>
### `test_porovnava_plny_hash_ne_kratky_2026_10_29`

**ID:** `SYMBOL-309dc129d60ef49f` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_a3h_4_health_plny_hash_2026_10_29.py:51–65`

```python
def test_porovnava_plny_hash_ne_kratky_2026_10_29():
```

**Účel:** Hlídá, že kontrola zdraví porovnává commit počítače a serveru podle plného hashe, ne podle zkráceného.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Skript nesmí obsahovat staré porovnání prvních slov `git log --oneline`. Šablona musí vypisovat oddíl `@@COMMITPLNY@@` z `git -C %%SRV_REPO%% rev-parse HEAD` a dál krátký řádek `git -C %%SRV_REPO%% log --oneline -1`. Část na počítači musí brát `git rev-parse HEAD` repozitáře, číst oddíl `COMMITPLNY` funkcí `Get-Sekce`, volat `Get-ShodaCommitu` a vypsat výsledek „shoda PC x server“. Funkce `Get-ShodaCommitu` musí obsahovat vzor přesně 40 šestnáctkových znaků.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Podle docstringu měl zkrácený hash na počítači a na serveru různou délku, takže kontrola hlásila jiný commit i u téhož commitu. Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-546d6be59740f469"></a>
### `test_ps1_je_ascii_2026_10_29`

**ID:** `SYMBOL-546d6be59740f469` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_a3h_4_health_plny_hash_2026_10_29.py:68–70`

```python
def test_ps1_je_ascii_2026_10_29():
```

**Účel:** Hlídá, že skript kontroly zdraví je čisté ASCII.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Seznam pozic znaků s kódem nad 127 musí být prázdný; chyba uvádí prvních pět pozic.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-6cfe16d64a543ff6"></a>
### `_powershell`

**ID:** `SYMBOL-6cfe16d64a543ff6` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_a3h_4_health_plny_hash_2026_10_29.py:76–77`

```python
def _powershell() -> str | None:
```

**Účel:** Najde PowerShell na stroji, kde test běží.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta k `powershell`, jinak k `pwsh`, jinak `None`.

**Postup:** Dvakrát `shutil.which`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Podmínky přeskočení testů chování a `_spust_ps`.

**Čas a životní cyklus:** Vyhodnocuje se i při načtení modulu (dekorátor `skipif`).

<a id="symbol-36b4bbe6f65a7b1d"></a>
### `_spust_ps`

**ID:** `SYMBOL-36b4bbe6f65a7b1d` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_a3h_4_health_plny_hash_2026_10_29.py:80–88`

```python
def _spust_ps(telo: str, tmp_path: Path) -> dict:
```

**Účel:** Pustí zadaný text PowerShellu a vrátí poslední řádek výstupu jako JSON.

**Vstupy:** `telo`: text skriptu; `tmp_path`: dočasná složka.

**Výstup:** Slovník z JSON.

**Postup:** Zapíše `telo` v ASCII do `t.ps1` v dočasné složce, spustí PowerShell bez profilu a neinteraktivně s `-ExecutionPolicy Bypass` a časovým limitem 60 s; návratový kód musí být 0. Poslední řádek výstupu rozebere jako JSON.

**Vedlejší účinky:** Zápis souboru v dočasné složce, spuštění podprocesu PowerShell.

**Chyby a meze:** Ne-ASCII vyhodí `UnicodeEncodeError`; překročení limitu `TimeoutExpired`.

**Volající a návaznosti:** Dva testy chování.

**Čas a životní cyklus:** Synchronní, čeká na konec procesu.

<a id="symbol-875314f8f0c44440"></a>
### `_git_repo`

**ID:** `SYMBOL-875314f8f0c44440` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_a3h_4_health_plny_hash_2026_10_29.py:91–104`

```python
def _git_repo(tmp_path: Path) -> str:
```

**Účel:** Založí v dočasné složce malý repozitář s jedním commitem a vrátí jeho plný hash.

**Vstupy:** `tmp_path`: dočasná složka.

**Výstup:** Plný hash commitu (40 znaků).

**Postup:** Bez gitu test přeskočí (`pytest.skip`). Jinak nastaví vymyšlené jméno a e-mail autora v prostředí, provede `git init`, přidá soubor `a.txt`, udělá commit a vrátí `git rev-parse HEAD`.

**Vedlejší účinky:** Zápis repozitáře v dočasné složce, podprocesy git. Skutečný repozitář projektu se nemění.

**Chyby a meze:** Selhání gitu vyhodí `CalledProcessError`.

**Volající a návaznosti:** `test_stejny_commit_ruzna_delka_kratkeho_hashe_je_ok_2026_10_29`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-e542f1274ec4517b"></a>
### `test_get_shoda_commitu_2026_10_29`

**ID:** `SYMBOL-e542f1274ec4517b` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_a3h_4_health_plny_hash_2026_10_29.py:123–135`

```python
def test_get_shoda_commitu_2026_10_29(srv, pc, stav, kus, tmp_path):
```

**Dekorátory:** `@pytest.mark.skipif(_powershell() is None, reason="PowerShell na stroji není — ověří se na PC")` · `@pytest.mark.parametrize(('srv', 'pc', 'stav', 'kus'), [6 případů], ids=['stejny', 'stejny-crlf-velka', 'jiny', 'kratke-hashe', 'server-prazdny', 'pc-chyba'])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá chování funkce `Get-ShodaCommitu` nad podvrženými plnými hashi.

**Vstupy:** Parametrizace `srv`, `pc`, `stav`, `kus` (šest případů): stejný hash, stejný hash s koncem řádku, mezerou a velkými písmeny, jiný hash, krátké hashe, prázdný výstup serveru a chybová hláška gitu na počítači. Jména případů určuje `ids`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Bez PowerShellu se přeskočí. Hashe zapíše do dvou souborů bez převodu konců řádků, funkci z `_funkce` zavolá s jejich obsahem (`ReadAllText`) a výsledek z `_spust_ps` musí mít očekávaný stav (`ok` nebo `nevime`) a kus textu („tyz commit“, „jiny commit“ nebo „nepodarilo precist“).

**Vedlejší účinky:** Zápis souborů v dočasné složce, viz `_spust_ps`.

**Chyby a meze:** Jiný commit hlásí funkce jako „nevíme“, ne jako problém. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, šest případů.

<a id="symbol-cda885319111243c"></a>
### `test_stejny_commit_ruzna_delka_kratkeho_hashe_je_ok_2026_10_29`

**ID:** `SYMBOL-cda885319111243c` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_a3h_4_health_plny_hash_2026_10_29.py:139–160`

```python
def test_stejny_commit_ruzna_delka_kratkeho_hashe_je_ok_2026_10_29(tmp_path):
```

**Dekorátory:** `@pytest.mark.skipif(_powershell() is None, reason="PowerShell na stroji není — ověří se na PC")`

**Účel:** Hlídá celou cestu porovnání: server pošle krátký hash o 8 znacích, počítač má 9 znaků, a výsledek je přesto shoda.

**Vstupy:** Bez parametrů; repozitář z `_git_repo`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Bez PowerShellu se přeskočí. Sestaví výpis serveru s oddíly `@@COMMIT@@`, `@@COMMITPLNY@@` a `@@GITHUB@@`, spojí `Get-Sekce` ze `scripts/_ssh-common.ps1` s `Get-ShodaCommitu` a pustí je. Oddíl `COMMIT` musí obsahovat jen krátký řádek, oddíl `COMMITPLNY` plný hash, staré porovnání prvních slov musí dát rozdíl (modelová situace) a nové porovnání stav `ok`.

**Vedlejší účinky:** Zápis souborů v dočasné složce, podprocesy git a PowerShell.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

## Soubor `scripts/tests/test_k_z147_4_co_bezi_kontext_2026_11_03.py`

Soubor má 127 řádků (SHA-256 obsahu v LF `89dfe9b4194d5b312c49d8867691c3f305163989323b27b084e8b334db75a1ec`). Přidal ho commit `49226f506` (3. 11. 2026) a od té doby se nezměnil. Modul ze 3. 11. 2026 hlídá, že brána CO BĚŽÍ nepovažuje název zálohy s datem ani pin balíku za otisk nebo verzi, a přitom dál zastaví na skutečném rozporu. Testy staví vlastní malý repozitář v dočasné složce a pouštějí skutečný skript; skutečný `docs/BACKLOG.md` nečtou. Konstanty modulu (cesta ke skriptu a základní texty buněk s údaji z evidence) samostatnou identitu nemají. Definic: 5, z toho 3 testy; testy celkem: 12 případů.

<a id="symbol-7f5e229f8f71d421"></a>
### `_mini_repo`

**ID:** `SYMBOL-7f5e229f8f71d421` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_z147_4_co_bezi_kontext_2026_11_03.py:43–69`

```python
def _mini_repo(tmp_path: Path, nasazeno: str, overeno: str) -> Path:
```

**Účel:** Postaví v dočasné složce malý repozitář, nad kterým brána CO BĚŽÍ ověří řádek backendu.

**Vstupy:** `tmp_path`: dočasná složka; `nasazeno`, `overeno`: text buněk „Nasazeno“ a „Čím ověřeno“ řádku backendu.

**Výstup:** Cesta ke kořeni malého repozitáře.

**Postup:** Zapíše `backend/build_info.py` s verzí backendu, `docs/changelog/EVIDENCE-NASAZENI-SERVER.md` se dvěma řádky nasazení, `docs/changelog/CHANGELOG-BACKEND.md` s jednou verzí a `docs/BACKLOG.md` s tabulkou „CO JE V REPU“, do jejíhož řádku backendu vloží `nasazeno` a `overeno`. Verze, commity a otisky v souborech jsou převzaté z evidence k 1. 11. 2026 a tato stránka je neuvádí.

**Vedlejší účinky:** Zápis souborů v dočasné složce; skutečný `docs/BACKLOG.md` se nečte ani nemění.

**Chyby a meze:** Žádné vlastní ošetření.

**Volající a návaznosti:** Všechny tři testy modulu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-175ae381c26f5c5b"></a>
### `_spust`

**ID:** `SYMBOL-175ae381c26f5c5b` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_z147_4_co_bezi_kontext_2026_11_03.py:72–81`

```python
def _spust(repo: Path) -> tuple[int, str]:
```

**Účel:** Spustí skutečnou bránu `scripts/check-co-bezi.py` nad malým repozitářem jen pro backend.

**Vstupy:** `repo`: kořen malého repozitáře.

**Výstup:** Dvojice návratový kód a spojený standardní a chybový výstup.

**Postup:** Spustí skript interpretem testů s `--repo <repo> --jen backend`, výstup v UTF-8 (chybné znaky nahradí) a v prostředí nastaví `PYTHONIOENCODING=utf-8`.

**Vedlejší účinky:** Spuštění podprocesu Pythonu; skript čte jen soubory malého repozitáře.

**Chyby a meze:** Návratový kód vyhodnocují testy.

**Volající a návaznosti:** Všechny tři testy modulu.

**Čas a životní cyklus:** Synchronní, čeká na konec procesu.

<a id="symbol-d0ca68a006bb6283"></a>
### `test_zaklad_mini_repa_je_zeleny`

**ID:** `SYMBOL-d0ca68a006bb6283` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_z147_4_co_bezi_kontext_2026_11_03.py:84–87`

```python
def test_zaklad_mini_repa_je_zeleny(tmp_path: Path):
```

**Účel:** Hlídá, že malý repozitář bez přídavků bránou projde; jinak by ostatní testy nic neměřily.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Brána nad repozitářem se základními buňkami musí skončit kódem 0; při selhání se vypíše výstup brány.

**Vedlejší účinky:** Viz `_mini_repo` a `_spust`.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-2cc1b0790ad796b1"></a>
### `test_nefalesny_stop`

**ID:** `SYMBOL-2cc1b0790ad796b1` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_z147_4_co_bezi_kontext_2026_11_03.py:102–107`

```python
def test_nefalesny_stop(tmp_path: Path, sloupec: str, pridavek: str):
```

**Dekorátory:** `@pytest.mark.parametrize(('sloupec', 'pridavek'), [6 případů], ids=['zaloha-overeno', 'zaloha-nasazeno', 'soubor-spojovnik', 'pin-overeno', 'piny-operatory', 'pin-nasazeno'])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že brána nezastaví na textech, které jen vypadají jako otisk nebo verze: název zálohy s datem, soubor se spojovníkem a pin balíku.

**Vstupy:** Parametrizace `sloupec`, `pridavek` (šest případů): název zálohy v buňce „Čím ověřeno“ i „Nasazeno“, soubor zálohy s datem spojeným spojovníkem, pin balíku `==` v obou buňkách a piny s operátory `>=`, `~=` a `!=`. Jména případů určuje `ids`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Přídavek připojí k zvolené buňce, postaví malý repozitář a brána musí skončit kódem 0. Podle docstringu takové texty 25. 10. 2026 dvakrát vyvolaly falešné zastavení.

**Vedlejší účinky:** Viz `_mini_repo` a `_spust`.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, šest případů.

<a id="symbol-1163271473a22d5c"></a>
### `test_pojistka_skutecny_rozpor_dal_stopne`

**ID:** `SYMBOL-1163271473a22d5c` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_k_z147_4_co_bezi_kontext_2026_11_03.py:122–127`

```python
def test_pojistka_skutecny_rozpor_dal_stopne(tmp_path: Path, sloupec: str, pridavek: str, hlaska: str):
```

**Dekorátory:** `@pytest.mark.parametrize(('sloupec', 'pridavek', 'hlaska'), [5 případů], ids=['ciselny-otisk', 'cizi-commit-overeno', 'cizi-commit-nasazeno', 'cizi-verze', 'cizi-evidence'])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že skutečný rozpor bránu dál zastaví: neznámý čistě číselný otisk, cizí commit, cizí verze a cizí řádek evidence.

**Vstupy:** Parametrizace `sloupec`, `pridavek`, `hlaska` (pět případů); jména případů určuje `ids`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Přídavek připojí k zvolené buňce a brána musí skončit kódem 1 a ve výstupu jmenovat neznámou hodnotu. Docstring vysvětluje, proč pravidlo „otisk musí obsahovat písmeno A až F“ nejde použít: skutečný otisk z evidence může být čistě číselný.

**Vedlejší účinky:** Viz `_mini_repo` a `_spust`.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, pět případů.

## Soubor `scripts/tests/test_v1_co_bezi_nainstalovano_cely_tvar_2026_11_18.py`

Soubor má 53 řádků (SHA-256 obsahu v LF `76fb8696d211ed9a68b027d39a8aeac3ec10a43bb747e5c48f0d898eb4d83926`). Přidal ho commit `e629a258b` (18. 11. 2026) a od té doby se nezměnil. Modul z 18. 11. 2026 hlídá, že brána CO BĚŽÍ pozná zápis instalace APK jen z celého slova „NAINSTALOVÁNO“ nebo „NAINSTALOVANO“. Přidal ho týž commit, který regulární výraz brány změnil. Konstanta `_SKRIPT` je cesta k bráně. Definic: 4, z toho 3 testy; testy celkem: 7 případů.

<a id="symbol-1f85dd9705c7f118"></a>
### `_modul`

**ID:** `SYMBOL-1f85dd9705c7f118` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_v1_co_bezi_nainstalovano_cely_tvar_2026_11_18.py:21–25`

```python
def _modul():
```

**Účel:** Načte bránu `scripts/check-co-bezi.py` jako modul Pythonu, aby test mohl použít její regulární výraz.

**Vstupy:** Bez parametrů.

**Výstup:** Načtený modul (jméno `check_co_bezi_v1`).

**Postup:** Přes `importlib.util.spec_from_file_location` vytvoří modul ze souboru skriptu a vykoná ho (`exec_module`). Hlavní běh brány je ve skriptu pod podmínkou `if __name__ == "__main__":`, takže se při načtení nespustí.

**Vedlejší účinky:** Vykonání kódu nejvyšší úrovně skriptu (importy, konstanty, definice).

**Chyby a meze:** Chyba v kódu nejvyšší úrovně skriptu se šíří jako výjimka.

**Volající a návaznosti:** Všechny tři testy modulu.

**Čas a životní cyklus:** Synchronní; modul se načítá při každém volání znovu.

<a id="symbol-3d0e4b9defc12214"></a>
### `test_nainstalovat_neni_nainstalovano`

**ID:** `SYMBOL-3d0e4b9defc12214` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_v1_co_bezi_nainstalovano_cely_tvar_2026_11_18.py:36–37`

```python
def test_nainstalovat_neni_nainstalovano(hlavicka):
```

**Dekorátory:** `@pytest.mark.parametrize('hlavicka', [3 případy])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že předpona „nainstalovat“ nebo „nainstalovaný“ v hlavičce changelogu APK neznamená zápis instalace.

**Vstupy:** Parametrizace `hlavicka` (tři případy): skutečný tvar hlavičky APK 1.47.0+63 se slovy „nainstalovat až po nasazení backendu“, „NAINSTALOVAT po backendu“ a „nainstalovaný bude zítra“.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Regulární výraz `NAINSTALOV_RE` načteného modulu nesmí v hlavičce nic najít. Podle docstringu dřívější výraz chytil i předponu a brána hlásila instalaci APK, které v telefonu nebylo.

**Vedlejší účinky:** Viz `_modul`.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, tři případy.

<a id="symbol-98ae39c698e38e37"></a>
### `test_skutecne_nainstalovano_dal_ok`

**ID:** `SYMBOL-98ae39c698e38e37` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_v1_co_bezi_nainstalovano_cely_tvar_2026_11_18.py:48–49`

```python
def test_skutecne_nainstalovano_dal_ok(hlavicka):
```

**Dekorátory:** `@pytest.mark.parametrize('hlavicka', [3 případy])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že skutečný zápis instalace brána dál pozná.

**Vstupy:** Parametrizace `hlavicka` (tři případy): „NAINSTALOVÁNO“ s diakritikou, „NAINSTALOVANO“ bez ní a „nainstalováno“ malými písmeny.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `NAINSTALOV_RE` musí v každé hlavičce najít shodu.

**Vedlejší účinky:** Viz `_modul`.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, tři případy.

<a id="symbol-a8e17c4989896a9d"></a>
### `test_nenainstalovano_dal_ne_ok`

**ID:** `SYMBOL-a8e17c4989896a9d` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_v1_co_bezi_nainstalovano_cely_tvar_2026_11_18.py:52–53`

```python
def test_nenainstalovano_dal_ne_ok():
```

**Účel:** Hlídá, že „NENAINSTALOVÁNO“ brána nepovažuje za zápis instalace.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `NAINSTALOV_RE` nesmí v textu „⛔ NENAINSTALOVÁNO (build spadl)“ nic najít (zákaz předpony `NE` před slovem).

**Vedlejší účinky:** Viz `_modul`.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.
