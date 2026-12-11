# Testy a soubory vydání serveru z 20. a 23. 11. 2026: diakritika zprávy, nginx, návrat po aktualizaci a vydání sestavy

[Reference](../README.md) · [Kontrola nové verze serveru](../backend/obnova-hesla-a-verze-serveru.md#kontrola-nove-verze-serveru) · [Pomocník vlastního serveru](../provoz/deploy-glucobite.md) · [Matice verzí dohledu](../dohled/matice-verzi.md) · [Jazyk zprávy](../../technika/jazyk-reportu.md)

Commity z 20. 11. 2026 přinesly backend 1.56.3 (zpráva pro lékaře česky s diakritikou, návrat po aktualizaci, kontrola tagů vydání sestavy) a 1.56.4 (bezpečnostní oprava nginx NGINX2Root) a dohled 1.18.2; commit `525dd3a64` z 23. 11. 2026 přinesl dohled 1.18.3. S nimi přibylo sedm testových modulů a soubory vydání sestavy.

**Platnost:** Testový kód repozitáře; testy samy nejsou součástí žádného vydání. Hlídané chování patří k backendu 1.56.3 a 1.56.4, k dohledu 1.18.3 a ke skriptům repozitáře ze stejných commitů.

Stránka popisuje 94 definic sedmi modulů. Zdroje byly přečteny celé v revizi `fef5eabe5` přes git bez importu a spuštění; hranice definic určil modul `ast` nad textem souboru. Vnořené funkce (například náhrada `subprocess.run` v `_maketa`) patří ke kartě rodiče. Konstanty modulů samostatnou identitu nemají a popisuje je úvod oddílu souboru. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`).

## Soubor `backend/tests/test_report_diakritika_2026_11_20.py`

Soubor má 97 řádků (SHA-256 obsahu v LF `6a2181377600d91cc908ba2b1ba63f0167734e989d94143115aa300ebb58b3c7`) a přidal ho commit `98361b77b` (20. 11. 2026, backend 1.56.3). Modul hlídá, že česká zpráva pro lékaře od backendu 1.56.3 píše nadpisy s diakritikou ([jazyk zprávy](../../technika/jazyk-reportu.md)). Konstanta `STARE_ASCII` obsahuje sedm starých nadpisů bez diakritiky (například „Klicove metriky“), které v českém renderu být nesmějí, a `NOVE` šest jejich spisovných podob (například „Klíčové metriky“), které tam být musejí. Render bere z testu zlatých souborů B4 (`test_b4_texty_reportu_golden_2026_11_05.py`, scénáře `SCENARE`) a viditelný text z pomocníka testu R1 (`test_r1_sanity_renderu_2026_10_06.py`). Katalogy textů načítá z `locales.cs` a `locales.en`. Databázi nepotřebuje. Definic: 6; testů 5.

<a id="symbol-f10a58202b36dc8d"></a>
### `_viditelny`

**ID:** `SYMBOL-f10a58202b36dc8d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_diakritika_2026_11_20.py:49–51`

```python
def _viditelny(html: str) -> str:
```

**Účel:** Vrátí viditelný text zprávy bez skriptů, stylů a komentářů HTML.

**Vstupy:** `html` – text renderu.

**Výstup:** Text bez značek.

**Postup:** Regulárním výrazem odstraní komentáře `<!-- … -->` a zbytek předá pomocníkovi `_txt` testu R1.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-60359a62d2485286"></a>
### `test_cesky_render_nema_stare_ascii_nadpisy_2026_11_20`

**ID:** `SYMBOL-60359a62d2485286` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_diakritika_2026_11_20.py:55–58`

```python
def test_cesky_render_nema_stare_ascii_nadpisy_2026_11_20(scenar):
```

**Dekorátory:** `@pytest.mark.parametrize("scenar", list(g.SCENARE))`

**Účel:** Hlídá, že český render zprávy neobsahuje staré nadpisy bez diakritiky.

**Vstupy:** `scenar`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Parametrizace `scenar` přes všechny scénáře zlatých souborů B4. Žádný text z `STARE_ASCII` nesmí být ve viditelném textu českého renderu.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-a24ef86c624e266a"></a>
### `test_cesky_render_ma_nadpisy_s_diakritikou_2026_11_20`

**ID:** `SYMBOL-a24ef86c624e266a` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_diakritika_2026_11_20.py:62–65`

```python
def test_cesky_render_ma_nadpisy_s_diakritikou_2026_11_20(scenar):
```

**Dekorátory:** `@pytest.mark.parametrize("scenar", list(g.SCENARE))`

**Účel:** Hlídá, že český render zprávy obsahuje nadpisy s diakritikou.

**Vstupy:** `scenar`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Parametrizace `scenar` přes všechny scénáře zlatých souborů B4. Každý text z `NOVE` musí být ve viditelném textu českého renderu.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-3bb2b89e1df46253"></a>
### `test_anglicky_render_bez_ceskych_nadpisu_2026_11_20`

**ID:** `SYMBOL-3bb2b89e1df46253` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_diakritika_2026_11_20.py:69–74`

```python
def test_anglicky_render_bez_ceskych_nadpisu_2026_11_20(scenar):
```

**Dekorátory:** `@pytest.mark.parametrize("scenar", list(g.SCENARE))`

**Účel:** Hlídá, že anglický překlad zprávy dál funguje.

**Vstupy:** `scenar`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Parametrizace `scenar` přes všechny scénáře zlatých souborů B4. V anglickém renderu nesmí být žádný text z `NOVE` ani `STARE_ASCII` a musí tam být „Key metrics“.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-161ea4a3941a6971"></a>
### `test_katalog_report_texts_bez_starych_ascii_nadpisu_2026_11_20`

**ID:** `SYMBOL-161ea4a3941a6971` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_diakritika_2026_11_20.py:77–85`

```python
def test_katalog_report_texts_bez_starych_ascii_nadpisu_2026_11_20():
```

**Účel:** Hlídá, že katalog `REPORT_TEXTS` píše tytéž texty s diakritikou jako šablona.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Šest starých hodnot bez diakritiky (například „Klicove metriky“, „Lecba hypoglykemie“) nesmí být mezi hodnotami katalogu; klíče `report.p3b.key_metrics`, `report.daily_profiles` a `report.clinician_summary` mají přesně „Klíčové metriky“, „Denní profily CGM“ a „Lékařský souhrn“.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-5f60fd674f06c70b"></a>
### `test_katalog_jeden_cesky_text_jeden_anglicky_preklad_2026_11_20`

**ID:** `SYMBOL-5f60fd674f06c70b` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_diakritika_2026_11_20.py:88–97`

```python
def test_katalog_jeden_cesky_text_jeden_anglicky_preklad_2026_11_20():
```

**Účel:** Hlídá, že po doplnění diakritiky nemají dva klíče stejný český text s různým anglickým překladem.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pro každý klíč českého katalogu s odlišným anglickým překladem sbírá překlady podle českého textu; žádný český text nesmí mít víc než jeden překlad. Jinak by pořadí náhrad záviselo na náhodě a anglická zpráva by nebyla deterministická.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


## Soubor `backend/tests/test_texty_bez_…_2026_11_20.py`

Soubor má 48 řádků (SHA-256 obsahu v LF `ad0c2852981d9cedd6c47879de888d3196169b0c40df94164191514817bdd58b`) a přidal ho commit `cc3e111d3` (20. 11. 2026, backend 1.56.3). Modul hlídá, že katalogy textů serveru (`MESSAGES` a `REPORT_TEXTS` v `locales/cs.py` i `locales/en.py`) neobsahují označení, která pravidla veřejných textů projektu nepovolují, a že dva staré klíče upozornění zprávy (`report.not_[regulační označení, anglicky].v1`, `report.p3b.they_do_not_replace_clinical_judgement`) mají styl „GlucoBite je aplikace ve vývoji, používáte ji na vlastní odpovědnost“. Zpráva tuto větu nevykresluje od 5. 10. 2026; katalog je ale zdrojový kód, který jde ven. Konstanty `_ZAKAZANE_CS` a `_ZAKAZANE_EN` jsou regulární výrazy zakázaných označení (bez ohledu na velikost písmen). Celé jméno souboru obsahuje jedno z těchto označení; stránka ho proto zkracuje výpustkou a plné jméno je v registru u ID karet. Databázi nepotřebuje. Definic: 4; testů 3.

<a id="symbol-751f1fd477435891"></a>
### `_hodnoty`

**ID:** `SYMBOL-751f1fd477435891` · **Druh:** funkce · **Zdroj:** `backend/tests/test_texty_bez_…_2026_11_20.py:26–27`

```python
def _hodnoty(katalog: dict) -> list[tuple[str, str]]:
```

**Účel:** Vrátí dvojice klíč a text z katalogu, jen textové hodnoty.

**Vstupy:** `katalog` – slovník textů.

**Výstup:** Seznam dvojic (klíč, text).

**Postup:** Projde položky slovníku a ponechá ty, jejichž hodnota je řetězec.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-fa3fc4f5f6b7aa51"></a>
### `test_cesky_katalog_bez_zakazanych_slov`

**ID:** `SYMBOL-fa3fc4f5f6b7aa51` · **Druh:** funkce · **Zdroj:** `backend/tests/test_texty_bez_…_2026_11_20.py:31–33`

```python
def test_cesky_katalog_bez_zakazanych_slov(katalog):
```

**Dekorátory:** `@pytest.mark.parametrize("katalog", ["MESSAGES", "REPORT_TEXTS"])`

**Účel:** Hlídá, že český katalog neobsahuje zakázaná označení.

**Vstupy:** `katalog`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Parametrizace `katalog` = `MESSAGES`, `REPORT_TEXTS` (2 případy). Seznam klíčů českého katalogu, jejichž text odpovídá `_ZAKAZANE_CS`, musí být prázdný.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-11753e8c4983eefa"></a>
### `test_anglicky_katalog_bez_…`

**ID:** `SYMBOL-11753e8c4983eefa` · **Druh:** funkce · **Zdroj:** `backend/tests/test_texty_bez_…_2026_11_20.py:37–39`

```python
def test_anglicky_katalog_bez_…(katalog):
```

**Dekorátory:** `@pytest.mark.parametrize("katalog", ["MESSAGES", "REPORT_TEXTS"])`

**Účel:** Hlídá, že anglický katalog neobsahuje anglické označení, které pravidla veřejných textů projektu nepovolují.

**Vstupy:** `katalog`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Parametrizace `katalog` = `MESSAGES`, `REPORT_TEXTS` (2 případy). Seznam klíčů anglického katalogu, jejichž text odpovídá `_ZAKAZANE_EN`, musí být prázdný.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-a77abaa3196f0288"></a>
### `test_stare_klice_maji_styl_aplikace_ve_vyvoji`

**ID:** `SYMBOL-a77abaa3196f0288` · **Druh:** funkce · **Zdroj:** `backend/tests/test_texty_bez_…_2026_11_20.py:46–48`

```python
def test_stare_klice_maji_styl_aplikace_ve_vyvoji(klic):
```

**Dekorátory:** `@pytest.mark.parametrize("klic", [ …])`

**Účel:** Hlídá nové znění dvou starých klíčů upozornění.

**Vstupy:** `klic`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Parametrizace `klic` přes dva staré klíče. Český text musí obsahovat „GlucoBite je aplikace ve vývoji, používáte ji na vlastní odpovědnost.“ a anglický „GlucoBite is an app in development; you use it at your own risk.“

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


## Soubor `deploy/tests/test_nginx_nginx2root_2026_11_20.py`

Soubor má 126 řádků (SHA-256 obsahu v LF `636bd2ee1b81e4619de31faceb89f1a8a7a7a9db9d35b5a019dbf36378917e6e`) a přidal ho commit `f838dd1ad` (20. 11. 2026, backend 1.56.4). Modul hlídá bezpečnostní opravu NGINX2Root ve veřejném rozložení: vzor `deploy/docker-compose.example.yml` má mít nginx aspoň 1.30.7 (ve vývojové řadě 1.31.9) připnutý digestem, `deploy/README.md` uvádí minimum a výměnu obrazu ve vlastní kopii compose a `doctor` na starý obraz upozorní ([`_nginx_obraz`](../provoz/deploy-glucobite.md#symbol-2eed027131cf5c2a)). Konstanty: `_DEPLOY` (složka `deploy/`), `_REPO` (kořen repozitáře), `_VZOR` (vzor compose) a `_OBRAZ_RE` (řádek `image: nginx:X.Y.Z-alpine@sha256:<64 hex>`). Pomocník `glucobite.py` se načítá jako samostatný modul; adresy jsou syntetické (`example.org`). Jen standardní knihovna a pytest. Definic: 12; testů 8.

<a id="symbol-a8358634d4f98203"></a>
### `_cli`

**ID:** `SYMBOL-a8358634d4f98203` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_nginx_nginx2root_2026_11_20.py:25–29`

```python
def _cli():
```

**Účel:** Načte `deploy/glucobite.py` jako nový samostatný modul.

**Vstupy:** —

**Výstup:** Načtený modul pomocníka.

**Postup:** Přes `importlib.util.spec_from_file_location` vytvoří modul `glucobite_cli_nginx2root` a vykoná ho.

**Vedlejší účinky:** Vykoná kód modulu (jen definice a konstanty).

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-61fa343e80e190d2"></a>
### `_opraveno`

**ID:** `SYMBOL-61fa343e80e190d2` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_nginx_nginx2root_2026_11_20.py:32–38`

```python
def _opraveno(verze: tuple[int, int, int]) -> bool:
```

**Účel:** Nezávisle na pomocníkovi rozhodne, zda je verze nginx opravená.

**Vstupy:** `verze` – trojice čísel.

**Výstup:** `bool`.

**Postup:** Větev 1.30 od patche 7, větev 1.31 od patche 9, větve od 1.32 výš ano; ostatní ne.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-fb11a9214310e7cf"></a>
### `test_vzor_compose_ma_opraveny_nginx_pripnuty_digestem_2026_11_20`

**ID:** `SYMBOL-fb11a9214310e7cf` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_nginx_nginx2root_2026_11_20.py:41–47`

```python
def test_vzor_compose_ma_opraveny_nginx_pripnuty_digestem_2026_11_20():
```

**Účel:** Hlídá, že vzor compose má opravený nginx připnutý digestem.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Ve vzoru musí být přesně jeden řádek podle `_OBRAZ_RE`, jeho verze musí projít `_opraveno` a text nesmí obsahovat `nginx:1.25`.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-b8fd078936a23474"></a>
### `test_strazce_padne_na_starem_obrazu_2026_11_20`

**ID:** `SYMBOL-b8fd078936a23474` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_nginx_nginx2root_2026_11_20.py:50–57`

```python
def test_strazce_padne_na_starem_obrazu_2026_11_20():
```

**Účel:** Ověřuje, že kontrola starý obraz nepustí (mutace).

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `_OBRAZ_RE` nenajde `nginx:1.25-alpine` ani `nginx:1.30.7-alpine` bez digestu; `_opraveno` odmítne 1.25.5, 1.30.6, 1.31.8 a 1.29.99 a přijme 1.30.7, 1.31.9 a 1.32.0.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-079e45c122fb5914"></a>
### `test_readme_uvadi_minimum_a_vymenu_obrazu_2026_11_20`

**ID:** `SYMBOL-079e45c122fb5914` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_nginx_nginx2root_2026_11_20.py:60–63`

```python
def test_readme_uvadi_minimum_a_vymenu_obrazu_2026_11_20():
```

**Účel:** Hlídá, že `deploy/README.md` uvádí minimum a výměnu obrazu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Text musí obsahovat `1.30.7`, `NGINX2Root` a `up -d nginx`.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-b35c756e57462000"></a>
### `test_exportovane_navody_nemaji_nginx_1_25_2026_11_20`

**ID:** `SYMBOL-b35c756e57462000` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_nginx_nginx2root_2026_11_20.py:66–68`

```python
def test_exportovane_navody_nemaji_nginx_1_25_2026_11_20():
```

**Účel:** Hlídá, že veřejné návody vlastního serveru neuvádějí nginx 1.25.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Žádný soubor `docs/self-host/NAVOD-*.md` nesmí obsahovat `nginx:1.25`.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-1a6ff8c616da1c0a"></a>
### `test_doctor_verze_obrazu_2026_11_20`

**ID:** `SYMBOL-1a6ff8c616da1c0a` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_nginx_nginx2root_2026_11_20.py:82–86`

```python
def test_doctor_verze_obrazu_2026_11_20(obraz, zranitelny):
```

**Dekorátory:** `@pytest.mark.parametrize("obraz, zranitelny", [ …])`

**Účel:** Hlídá rozpoznání obrazu a verdikt zranitelnosti v pomocníkovi.

**Vstupy:** `obraz`, `zranitelny`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Parametrizace dvojic obraz a očekávaný verdikt (9 případů: 1.25, 1.25.5, 1.27, 1.30.6, 1.31.8 a 1.29.0 s předponou `docker.io/library/` zranitelné; 1.30.7 s digestem, 1.31.9 a 1.32.0 opravené). [`nginx_obraz_verze`](../provoz/deploy-glucobite.md#symbol-2709461c1f4cb03b) musí z malého compose vrátit přesně zadaný obraz a [`nginx_zranitelny`](../provoz/deploy-glucobite.md#symbol-9c1df8398efaad0e) očekávaný verdikt.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-75c52c738ebad978"></a>
### `test_doctor_ignoruje_komentar_a_neznamy_tag_2026_11_20`

**ID:** `SYMBOL-75c52c738ebad978` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_nginx_nginx2root_2026_11_20.py:89–93`

```python
def test_doctor_ignoruje_komentar_a_neznamy_tag_2026_11_20():
```

**Účel:** Hlídá, že komentář, značka bez čísla verze a jiný obraz se nepočítají.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `nginx_obraz_verze` vrátí None pro zakomentovaný řádek s nginx 1.25, pro `nginx:alpine` i pro `postgres:15-alpine`.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-7f026b101b79eea3"></a>
### `koren`

**ID:** `SYMBOL-7f026b101b79eea3` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_nginx_nginx2root_2026_11_20.py:97–107`

```python
def koren(tmp_path: Path) -> Path:
```

**Dekorátory:** `@pytest.fixture()`

**Účel:** Fixture: dočasná instalace veřejného rozložení.

**Vstupy:** `tmp_path`.

**Výstup:** Cesta dočasného kořene.

**Postup:** Zkopíruje `.env.example`, zavolá `install` se syntetickým e-mailem a doménou (`example.org`), vytvoří `deploy/nginx.conf` se syntetickou doménou a dva povinné soubory nginx.

**Vedlejší účinky:** Zápisy jen do dočasné složky testu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy `doctor` v modulu.

**Čas a životní cyklus:** Fixture pytestu na jeden test.


<a id="symbol-ca204cd891ecd5e1"></a>
### `_doctor`

**ID:** `SYMBOL-ca204cd891ecd5e1` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_nginx_nginx2root_2026_11_20.py:110–112`

```python
def _doctor(koren: Path, capsys) -> str:
```

**Účel:** Spustí `doctor` bez kontroly Dockeru a vrátí výpis.

**Vstupy:** `koren`, `capsys`.

**Výstup:** Text výpisu.

**Postup:** Zavolá `main` s `--koren`, `doctor` a `--bez-dockeru` a vrátí zachycený standardní výstup.

**Vedlejší účinky:** Výpis do zachyceného výstupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-05b95602d78cc06f"></a>
### `test_doctor_upozorni_na_stary_nginx_v_kopii_compose_2026_11_20`

**ID:** `SYMBOL-05b95602d78cc06f` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_nginx_nginx2root_2026_11_20.py:115–119`

```python
def test_doctor_upozorni_na_stary_nginx_v_kopii_compose_2026_11_20(koren, capsys):
```

**Účel:** Hlídá, že `doctor` upozorní na starý nginx ve vlastní kopii compose.

**Vstupy:** `koren`, `capsys`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Do `deploy/docker-compose.yml` zapíše obraz `nginx:1.25-alpine`; výpis musí obsahovat „stary obraz nginx:1.25-alpine“, `NGINX2Root` a `1.30.7`.

**Vedlejší účinky:** Zápis do dočasné složky.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-4a0e7ce23fc238b8"></a>
### `test_doctor_kopie_ze_vzoru_je_ok_2026_11_20`

**ID:** `SYMBOL-4a0e7ce23fc238b8` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_nginx_nginx2root_2026_11_20.py:122–126`

```python
def test_doctor_kopie_ze_vzoru_je_ok_2026_11_20(koren, capsys):
```

**Účel:** Hlídá, že kopie compose ze vzoru projde.

**Vstupy:** `koren`, `capsys`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zkopíruje vzor jako `deploy/docker-compose.yml`; výpis nesmí obsahovat „stary obraz“ a musí obsahovat „je opraveny (NGINX2Root)“.

**Vedlejší účinky:** Zápis do dočasné složky.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


## Soubor `deploy/tests/test_vm_navrat_po_aktualizaci_2026_11_20.py`

Soubor má 163 řádků (SHA-256 obsahu v LF `7eff8c01d9f54fcb4405bc86817071eefa6448205205ecfff14ed44cabc72c96`) a přidal ho commit `94be2cb83` (20. 11. 2026, backend 1.56.3). Modul hlídá tři opravy návratu po `python3 deploy/glucobite.py update` z ověření ve virtuálním stroji (20. 11. 2026): postup návratu se vypíše i v ukázce a po úspěchu, návrat vede přes `git reset --keep` místo `git checkout` a s `--dohled` se schová a vrací i obraz dohledu ([`_navrat`](../provoz/deploy-glucobite.md#symbol-7b2f3c304dac1ad2), [`update`](../provoz/deploy-glucobite.md#symbol-c0fea09098a8b262)). Spouštění procesů nahrazuje maketa; skutečný Docker ani git se nevolá. Konstanta `_NIKDY` vyjmenovává části příkazů, které se nesmějí objevit nikdy (`down`, `prune`, `-v`, `downgrade`, `restore.sh`). Definic: 14; testů 8.

<a id="symbol-f0c5c6799304b969"></a>
### `_cli`

**ID:** `SYMBOL-f0c5c6799304b969` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_navrat_po_aktualizaci_2026_11_20.py:24–28`

```python
def _cli():
```

**Účel:** Načte `deploy/glucobite.py` jako nový samostatný modul.

**Vstupy:** —

**Výstup:** Načtený modul pomocníka.

**Postup:** Přes `importlib.util` vytvoří modul `glucobite_cli_navrat` a vykoná ho.

**Vedlejší účinky:** Vykoná kód modulu (jen definice a konstanty).

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-992b9a377069772d"></a>
### `_R`

**ID:** `SYMBOL-992b9a377069772d` · **Druh:** třída · **Zdroj:** `deploy/tests/test_vm_navrat_po_aktualizaci_2026_11_20.py:31–34`

```python
class _R:
```

**Účel:** Nejmenší náhrada výsledku `subprocess.run`.

**Vstupy:** —

**Výstup:** Třída.

**Postup:** Třída s atributy `returncode` a `stdout`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** `_maketa`.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-ffd8b3022437fdaf"></a>
### `_R.__init__`

**ID:** `SYMBOL-ffd8b3022437fdaf` · **Druh:** metoda · **Zdroj:** `deploy/tests/test_vm_navrat_po_aktualizaci_2026_11_20.py:32–34`

```python
def __init__(self, rc: int = 0, out: str = ""):
```

**Účel:** Uloží návratový kód a standardní výstup.

**Vstupy:** `rc`, `out`.

**Výstup:** Instance.

**Postup:** Nastaví `returncode` (výchozí 0) a `stdout` (výchozí prázdný).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** `_maketa`.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-a6c4aeee79c810b5"></a>
### `koren`

**ID:** `SYMBOL-a6c4aeee79c810b5` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_navrat_po_aktualizaci_2026_11_20.py:38–43`

```python
def koren(tmp_path: Path) -> Path:
```

**Dekorátory:** `@pytest.fixture()`

**Účel:** Fixture: minimální vymyšlená instalace v dočasné složce.

**Vstupy:** `tmp_path`.

**Výstup:** Cesta dočasného kořene.

**Postup:** Zapíše `.env` s vymyšlenou hodnotou, `deploy/docker-compose.yml` s prázdnými službami a prázdný skript `deploy/stehovani/zaloha.sh`.

**Vedlejší účinky:** Zápisy jen do dočasné složky testu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Fixture pytestu na jeden test.


<a id="symbol-1caf14674d59a59c"></a>
### `_maketa`

**ID:** `SYMBOL-1caf14674d59a59c` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_navrat_po_aktualizaci_2026_11_20.py:46–63`

```python
def _maketa(monkeypatch, cli, selze=lambda argv: False):
```

**Účel:** Nahradí v načteném modulu spouštění procesů, hledání programů a čekání.

**Vstupy:** `monkeypatch`, `cli`, `selze` (funkce nad argumenty; výchozí nic nesmí selhat).

**Výstup:** Seznam zaznamenaných příkazů.

**Postup:** Vnořená náhrada `subprocess.run` zapíše každý příkaz a vrátí `_R` s kódem 1, když ho funkce `selze` označí, jinak 0; `git rev-parse` vrátí smyšlenou revizi `abc123def4567890`, příkaz s `python` vrátí „1“. `shutil.which` vrací smyšlenou cestu a `time.sleep` nic nedělá.

**Vedlejší účinky:** Náhrady platí jen po dobu testu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-d47088bbdea07f07"></a>
### `_nic_…`

**ID:** `SYMBOL-d47088bbdea07f07` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_navrat_po_aktualizaci_2026_11_20.py:69–72`

```python
def _nic_…(volani):
```

**Jméno:** plné jméno funkce obsahuje slovo, které pravidla textů dokumentace nepovolují; uvádí ho registr u ID karty.

**Účel:** Ověří, že žádný zaznamenaný příkaz neobsahuje zakázanou část.

**Vstupy:** `volani` – seznam příkazů.

**Výstup:** None, nebo selhaný assert.

**Postup:** Pro každý příkaz a každou položku `_NIKDY` assert, že položka mezi argumenty není.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-94eb864d10ad9158"></a>
### `test_jen_ukaz_vypise_postup_navratu_2026_11_20`

**ID:** `SYMBOL-94eb864d10ad9158` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_navrat_po_aktualizaci_2026_11_20.py:76–86`

```python
def test_jen_ukaz_vypise_postup_navratu_2026_11_20(koren, monkeypatch, capsys):
```

**Účel:** Hlídá, že ukázka `--jen-ukaz` vypíše i postup návratu.

**Vstupy:** `koren`, `monkeypatch`, `capsys`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Spouštění procesů shodí test. `update --dohled --jen-ukaz` vrátí 0 a výpis obsahuje „JAK SE VRATIT“, `git reset --keep <soucasna-verze>`, přeznačení obrazu backendu i dohledu zpět na `latest`, `--profile dohled up -d --no-build` a upozornění na zálohu databáze.

**Vedlejší účinky:** Žádné mimo testovací náhrady.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-c8eab896d80dc8ac"></a>
### `test_uspesna_aktualizace_vypise_postup_navratu_s_hashem_2026_11_20`

**ID:** `SYMBOL-c8eab896d80dc8ac` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_navrat_po_aktualizaci_2026_11_20.py:89–99`

```python
def test_uspesna_aktualizace_vypise_postup_navratu_s_hashem_2026_11_20(koren, monkeypatch, capsys):
```

**Účel:** Hlídá, že úspěšná aktualizace vypíše postup návratu se skutečnou revizí, ale sama nic nevrací.

**Vstupy:** `koren`, `monkeypatch`, `capsys`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `update` s maketou vrátí 0; výpis obsahuje „Aktualizace hotova“, „JAK SE VRATIT“ a `git reset --keep abc123def4567890`. Mezi příkazy není `git reset` ani přeznačení obrazu zpět a kontrola zakázaných příkazů projde.

**Vedlejší účinky:** Žádné mimo testovací náhrady.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-428cfabecfd9041f"></a>
### `test_navrat_pres_reset_keep_ne_checkout_2026_11_20`

**ID:** `SYMBOL-428cfabecfd9041f` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_navrat_po_aktualizaci_2026_11_20.py:103–110`

```python
def test_navrat_pres_reset_keep_ne_checkout_2026_11_20(koren, monkeypatch, capsys):
```

**Účel:** Hlídá, že návrat po chybě radí `git reset --keep`, ne `git checkout`.

**Vstupy:** `koren`, `monkeypatch`, `capsys`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Sestavení (`build`) selže; `update` vrátí 1, výpis obsahuje `git reset --keep abc123def4567890` a „dalsi aktualizace pak zase normalne“ a neobsahuje `git checkout abc123def4567890`.

**Vedlejší účinky:** Žádné mimo testovací náhrady.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-b7b68e7acb464a56"></a>
### `test_stop_odpojeny_head_zminuje_navrat_a_git_checkout_main_2026_11_20`

**ID:** `SYMBOL-b7b68e7acb464a56` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_navrat_po_aktualizaci_2026_11_20.py:113–122`

```python
def test_stop_odpojeny_head_zminuje_navrat_a_git_checkout_main_2026_11_20(koren, monkeypatch, capsys):
```

**Účel:** Hlídá novou hlášku STOP na odpojeném HEAD.

**Vstupy:** `koren`, `monkeypatch`, `capsys`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `git symbolic-ref` selže; `update` vrátí 2 a proběhnou jen dva příkazy (`git status` a `git symbolic-ref`). Výpis zmiňuje návrat a `git checkout main`, `update --verze <znacka>` a „Nic jsem nezmenil“ a neobsahuje starou hlášku o minulém `update --verze`.

**Vedlejší účinky:** Žádné mimo testovací náhrady.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-7d758de7e916f3d7"></a>
### `test_update_dohled_schova_i_obraz_dohledu_2026_11_20`

**ID:** `SYMBOL-7d758de7e916f3d7` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_navrat_po_aktualizaci_2026_11_20.py:126–137`

```python
def test_update_dohled_schova_i_obraz_dohledu_2026_11_20(koren, monkeypatch, capsys):
```

**Účel:** Hlídá, že `update --dohled` schová i obraz dohledu ještě před novým kódem.

**Vstupy:** `koren`, `monkeypatch`, `capsys`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `update --dohled` vrátí 0; mezi příkazy je přeznačení `latest` na `pred-aktualizaci` pro backend i dohled a schování dohledu předchází `git pull --ff-only`. Výpis obsahuje návrat obrazu dohledu a radu smazat oba staré obrazy; kontrola zakázaných příkazů projde.

**Vedlejší účinky:** Žádné mimo testovací náhrady.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-5f84cbcc739098af"></a>
### `test_navrat_po_chybe_vrati_i_dohled_2026_11_20`

**ID:** `SYMBOL-5f84cbcc739098af` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_navrat_po_aktualizaci_2026_11_20.py:140–145`

```python
def test_navrat_po_chybe_vrati_i_dohled_2026_11_20(koren, monkeypatch, capsys):
```

**Účel:** Hlídá, že návrat po chybě vrací i obraz dohledu.

**Vstupy:** `koren`, `monkeypatch`, `capsys`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Příkaz s `python` (kontrola verze) selže; `update --dohled` vrátí 1 a výpis obsahuje přeznačení `glucobite-dohled:pred-aktualizaci` na `latest`.

**Vedlejší účinky:** Žádné mimo testovací náhrady.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-2aed1c9ce24639c4"></a>
### `test_bez_dohledu_se_obraz_dohledu_neresi_2026_11_20`

**ID:** `SYMBOL-2aed1c9ce24639c4` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_navrat_po_aktualizaci_2026_11_20.py:148–153`

```python
def test_bez_dohledu_se_obraz_dohledu_neresi_2026_11_20(koren, monkeypatch, capsys):
```

**Účel:** Hlídá, že bez `--dohled` se obraz dohledu neřeší.

**Vstupy:** `koren`, `monkeypatch`, `capsys`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `update` vrátí 0; žádný příkaz ani výpis nezmiňuje `glucobite-dohled`.

**Vedlejší účinky:** Žádné mimo testovací náhrady.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-9f53fd99e4a4ff16"></a>
### `test_obraz_dohledu_chybi_jen_upozorni_a_pokracuje_2026_11_20`

**ID:** `SYMBOL-9f53fd99e4a4ff16` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_navrat_po_aktualizaci_2026_11_20.py:156–163`

```python
def test_obraz_dohledu_chybi_jen_upozorni_a_pokracuje_2026_11_20(koren, monkeypatch, capsys):
```

**Účel:** Hlídá, že chybějící obraz dohledu aktualizaci nezastaví.

**Vstupy:** `koren`, `monkeypatch`, `capsys`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Schování obrazu dohledu selže; `update --dohled` vrátí 0, výpis obsahuje POZOR o obrazu dohledu, „Aktualizace hotova“ a „dohled zustane na nove verzi“ a neradí přeznačit neexistující obraz dohledu.

**Vedlejší účinky:** Žádné mimo testovací náhrady.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


## Soubor `scripts/tests/test_nginx_nginx2root_server_2026_11_20.py`

Soubor má 96 řádků (SHA-256 obsahu v LF `eba32bfda7675e4de9d30ef63b8bef77d4ecac71b9c76bdfc97252d0e7d32bc3`) a přidal ho commit `f838dd1ad` (20. 11. 2026, backend 1.56.4); případy zkušebního nginx přidal `525dd3a64` (23. 11. 2026). Modul hlídá stejnou opravu NGINX2Root na serveru autora (`docker/docker-compose.yml`): obraz nginx má být opravený, připnutý digestem a shodný s veřejným vzorem. Od 23. 11. 2026 hlídá i Dockerfile nginx v soukromém zkušebním prostředí repozitáře (stejný obraz jako server autora) a že vybrané živé interní dokumenty a návody už neuvádějí nginx 1.25. Konstanty: `_KOREN` (kořen repozitáře), `_OBRAZ_RE` (řádek `image:` s obrazem a digestem) a `_FROM_RE` (řádek `FROM` s obrazem a digestem). Soubory, které modul čte, nejsou součástí veřejného exportu. Definic: 10; testů 6.

<a id="symbol-a6c795063c410470"></a>
### `_obraz`

**ID:** `SYMBOL-a6c795063c410470` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_nginx_nginx2root_server_2026_11_20.py:20–24`

```python
def _obraz(cesta: str) -> tuple[str, tuple[int, int, int]]:
```

**Účel:** Najde v souboru repozitáře jediný řádek obrazu nginx s digestem.

**Vstupy:** `cesta` – relativní cesta v repozitáři.

**Výstup:** Dvojice (obraz, verze).

**Postup:** Přečte soubor, najde řádky podle `_OBRAZ_RE`; musí být právě jeden. Vrátí jméno obrazu a trojici čísel verze.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-5087fed7f3a7a377"></a>
### `_opraveno`

**ID:** `SYMBOL-5087fed7f3a7a377` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_nginx_nginx2root_server_2026_11_20.py:27–32`

```python
def _opraveno(v: tuple[int, int, int]) -> bool:
```

**Účel:** Rozhodne, zda je verze nginx opravená.

**Vstupy:** `v` – trojice čísel.

**Výstup:** `bool`.

**Postup:** Stejné pravidlo jako ve veřejném testu: 1.30 od patche 7, 1.31 od patche 9, od 1.32 ano.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-03d9512683b4eafc"></a>
### `test_server_majitele_ma_opraveny_nginx_s_digestem_2026_11_20`

**ID:** `SYMBOL-03d9512683b4eafc` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_nginx_nginx2root_server_2026_11_20.py:35–38`

```python
def test_server_majitele_ma_opraveny_nginx_s_digestem_2026_11_20():
```

**Účel:** Hlídá, že compose serveru autora má opravený nginx s digestem.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Obraz z `docker/docker-compose.yml` musí projít `_opraveno` a soubor nesmí obsahovat `nginx:1.25`.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-d17a0b2b35be5d35"></a>
### `test_server_a_verejny_vzor_maji_tentyz_obraz_2026_11_20`

**ID:** `SYMBOL-d17a0b2b35be5d35` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_nginx_nginx2root_server_2026_11_20.py:41–42`

```python
def test_server_a_verejny_vzor_maji_tentyz_obraz_2026_11_20():
```

**Účel:** Hlídá, že server autora a veřejný vzor mají tentýž obraz.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Jméno obrazu z `docker/docker-compose.yml` se musí rovnat jménu obrazu z `deploy/docker-compose.example.yml` (včetně digestu).

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-09cac3bb1cd77aaa"></a>
### `test_mutace_stary_obraz_neprojde_2026_11_20`

**ID:** `SYMBOL-09cac3bb1cd77aaa` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_nginx_nginx2root_server_2026_11_20.py:45–48`

```python
def test_mutace_stary_obraz_neprojde_2026_11_20():
```

**Účel:** Ověřuje, že kontrola starý obraz nepustí (mutace).

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `_OBRAZ_RE` nenajde `nginx:1.25-alpine`; `_opraveno` odmítne 1.25.5 a 1.30.6.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-9ad92cb6ce8f0433"></a>
### `_from_zkusebny`

**ID:** `SYMBOL-9ad92cb6ce8f0433` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_nginx_nginx2root_server_2026_11_20.py:56–60`

```python
def _from_zkusebny(text: str) -> tuple[str, tuple[int, int, int]]:
```

**Účel:** Najde v textu Dockerfile jediný řádek `FROM` s obrazem nginx a digestem.

**Vstupy:** `text`.

**Výstup:** Dvojice (obraz, verze).

**Postup:** Řádky podle `_FROM_RE`; musí být právě jeden. Vrátí jméno obrazu a trojici čísel verze.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-290cca220a88104d"></a>
### `_kontrola_zkusebny`

**ID:** `SYMBOL-290cca220a88104d` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_nginx_nginx2root_server_2026_11_20.py:63–66`

```python
def _kontrola_zkusebny(text: str) -> None:
```

**Účel:** Ověří obraz nginx zkušebního prostředí.

**Vstupy:** `text` – obsah Dockerfile.

**Výstup:** None, nebo selhaný assert.

**Postup:** Obraz z `_from_zkusebny` musí projít `_opraveno` a rovnat se obrazu serveru autora.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-5e02e09016be0968"></a>
### `test_zkusebna_ma_tentyz_opraveny_nginx_2026_11_23`

**ID:** `SYMBOL-5e02e09016be0968` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_nginx_nginx2root_server_2026_11_20.py:69–70`

```python
def test_zkusebna_ma_tentyz_opraveny_nginx_2026_11_23():
```

**Účel:** Hlídá, že zkušební prostředí má tentýž opravený nginx jako server autora.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Na skutečný Dockerfile nginx zkušebního prostředí zavolá `_kontrola_zkusebny`.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-a649564b12f3a9e3"></a>
### `test_mutace_zkusebna_stary_nebo_jiny_obraz_neprojde_2026_11_23`

**ID:** `SYMBOL-a649564b12f3a9e3` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_nginx_nginx2root_server_2026_11_20.py:79–84`

```python
def test_mutace_zkusebna_stary_nebo_jiny_obraz_neprojde_2026_11_23(from_radek):
```

**Dekorátory:** `@pytest.mark.parametrize("from_radek", [ …])`

**Účel:** Ověřuje, že starý nebo jiný obraz zkušebního prostředí neprojde (mutace).

**Vstupy:** `from_radek`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Parametrizace `from_radek` (4 případy: 1.27 bez digestu, 1.27.5 s digestem, 1.30.7 bez digestu, 1.30.7 s jiným digestem). Řádek `FROM` nahradí mutací a `_kontrola_zkusebny` musí selhat assertem.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-5c2c108dbb366d90"></a>
### `test_zive_dokumenty_neuvadeji_nginx_1_25_2026_11_20`

**ID:** `SYMBOL-5c2c108dbb366d90` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_nginx_nginx2root_server_2026_11_20.py:95–96`

```python
def test_zive_dokumenty_neuvadeji_nginx_1_25_2026_11_20(cesta):
```

**Dekorátory:** `@pytest.mark.parametrize("cesta", [ …])`

**Účel:** Hlídá, že vybrané živé dokumenty neuvádějí nginx 1.25.

**Vstupy:** `cesta`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Parametrizace `cesta` přes šest interních dokumentů a návodů repozitáře; žádný nesmí obsahovat `nginx:1.25`.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


## Soubor `scripts/tests/test_vs4_releases_compatibility_2026_11_20.py`

Soubor má 268 řádků (SHA-256 obsahu v LF `ce4a7c12e1b893180c9eec3fe903c81976a950b04c429f83288b4df1cb59037c`) a přidal ho commit `cc3e111d3` (20. 11. 2026, backend 1.56.3). Modul hlídá, že strojové soubory vydání sestavy v kořeni repozitáře, `releases.json` a `compatibility.json` (viz [oddíl níže](#soubory-vydani-sestavy)), odpovídají kódu: nejnovější vydání `RELEASE_TAG` a verzím částí, kompatibilita matici dohledu `admin-dashboard/app/versions.py`. Dokud žádná sestava nevyšla, jsou oba soubory prázdné, proto logiku kontrol ověřují i případy nad smyšlenými daty. Konstanty: `_KOREN`, `CASTI` (pět částí: server, aplikace, dohled, widget, ciferník), `PORADI` (pořadí aktualizace: server, dohled, aplikace, widget, ciferník), `STITKY` (povolené štítky `meni-vypocty`, `meni-alarmy`, `bezpecnostni`), `STAVY` (převod stavů `ok`, `starsi`, `zavada` na verdikty matice `ok`, `older_ok`, `known_issue`), `SEKCE_KOMPAT`, `_SEMVER` a `_DATUM`. Definic: 17; testů 7.

<a id="symbol-2eaa2a8d80296d1e"></a>
### `_versions`

**ID:** `SYMBOL-2eaa2a8d80296d1e` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vs4_releases_compatibility_2026_11_20.py:43–48`

```python
def _versions():
```

**Účel:** Načte `admin-dashboard/app/versions.py` jako samostatný modul.

**Vstupy:** —

**Výstup:** Modul s maticí dohledu.

**Postup:** Přes `importlib.util` vytvoří modul `_gb_versions_vs4` a vykoná ho.

**Vedlejší účinky:** Vykoná kód modulu `versions.py`.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-51b25222e3167510"></a>
### `_konstanta_py`

**ID:** `SYMBOL-51b25222e3167510` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vs4_releases_compatibility_2026_11_20.py:51–55`

```python
def _konstanta_py(soubor: Path, jmeno: str) -> str:
```

**Účel:** Přečte hodnotu konstanty ze souboru Pythonu bez importu.

**Vstupy:** `soubor`, `jmeno`.

**Výstup:** Hodnota konstanty.

**Postup:** Projde přiřazení nejvyšší úrovně stromu `ast` a pro první se zadaným jménem vrátí `ast.literal_eval` hodnoty; jinak vyhodí assert.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-df81f9f36a718574"></a>
### `_manifest_verze`

**ID:** `SYMBOL-df81f9f36a718574` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vs4_releases_compatibility_2026_11_20.py:58–61`

```python
def _manifest_verze(soubor: Path) -> str:
```

**Účel:** Přečte verzi aplikace hodinek z manifestu.

**Vstupy:** `soubor` – cesta manifestu.

**Výstup:** Text verze.

**Postup:** Regulárním výrazem najde atribut `version` v elementu `iq:application`; bez nálezu assert.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-daafd90be37ac900"></a>
### `_pubspec_verze`

**ID:** `SYMBOL-daafd90be37ac900` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vs4_releases_compatibility_2026_11_20.py:64–67`

```python
def _pubspec_verze() -> str:
```

**Účel:** Přečte verzi mobilní aplikace z `mobile/pubspec.yaml`.

**Vstupy:** —

**Výstup:** Text verze (s číslem sestavení).

**Postup:** Regulární výraz řádku `version:`.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-e3bb7bfad8b03555"></a>
### `_skutecnost`

**ID:** `SYMBOL-e3bb7bfad8b03555` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vs4_releases_compatibility_2026_11_20.py:70–82`

```python
def _skutecnost() -> dict:
```

**Účel:** Sestaví skutečný stav repozitáře pro porovnání.

**Vstupy:** —

**Výstup:** Slovník stavu.

**Postup:** Vrátí slovník s `release_tag` (`RELEASE_TAG` z `backend/build_info.py`), verzemi pěti částí (`BACKEND_VERSION`, verze z `pubspec.yaml`, `DASHBOARD_VERSION`, verze manifestů widgetu a ciferníku) a načteným modulem `versions.py`.

**Vedlejší účinky:** Čte soubory repozitáře a vykoná `versions.py`.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-a79729cd58321df7"></a>
### `_nacti`

**ID:** `SYMBOL-a79729cd58321df7` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vs4_releases_compatibility_2026_11_20.py:85–86`

```python
def _nacti(jmeno: str) -> dict:
```

**Účel:** Načte soubor JSON z kořene repozitáře.

**Vstupy:** `jmeno` – název souboru.

**Výstup:** Slovník.

**Postup:** `json.loads` textu souboru.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-8c0ea2f66b0d2774"></a>
### `_semver_tuple`

**ID:** `SYMBOL-8c0ea2f66b0d2774` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vs4_releases_compatibility_2026_11_20.py:90–91`

```python
def _semver_tuple(s: str) -> tuple[int, ...]:
```

**Účel:** Převede text X.Y.Z na n-tici čísel.

**Vstupy:** `s`.

**Výstup:** N-tice čísel.

**Postup:** Rozdělí tečkami a převede na `int`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-7a399397c12bce69"></a>
### `chyby_releases`

**ID:** `SYMBOL-7a399397c12bce69` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vs4_releases_compatibility_2026_11_20.py:94–133`

```python
def chyby_releases(data: dict, skut: dict) -> list[str]:
```

**Účel:** Vrátí seznam rozporů souboru `releases.json` s pravidly a s repozitářem.

**Vstupy:** `data` (načtený JSON), `skut` (stav repozitáře).

**Výstup:** Seznam textů chyb; prázdný = v pořádku.

**Postup:** Kontroluje `schema` 2 a seznam `vydani`; u každého záznamu verzi X.Y.Z, `tag` = `sestava-` + verze, datum RRRR-MM-DD, jen povolené štítky, přesné `poradi_aktualizace`, přesně pět částí v `casti` a neprázdné `nazev` a `shrnuti`. Vydání musí jít od nejnovějšího bez opakování. Prázdný seznam vyžaduje prázdný `RELEASE_TAG`; jinak se nejnovější záznam musí shodovat s `RELEASE_TAG` a jeho `casti` s verzemi v repozitáři.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-d4f85f4c1b7e598e"></a>
### `chyby_compatibility`

**ID:** `SYMBOL-d4f85f4c1b7e598e` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vs4_releases_compatibility_2026_11_20.py:136–179`

```python
def chyby_compatibility(data: dict, releases: dict, skut: dict) -> list[str]:
```

**Účel:** Vrátí seznam rozporů souboru `compatibility.json` s pravidly a s maticí dohledu.

**Vstupy:** `data`, `releases`, `skut`.

**Výstup:** Seznam textů chyb; prázdný = v pořádku.

**Postup:** Kontroluje `schema` 2, přesně tři stavy, že text neobsahuje stav „nevime“, a v sekcích aplikace, widget, ciferník a dohled u každé verze stav ze `STAVY`, neprázdné `omezeni` u stavu jiného než `ok` a `server_min` X.Y.Z. U aplikace a widgetu musí řádek matice `versions.py` existovat a mít odpovídající verdikt. Bez vydání musí být `sestava` null; jinak se rovná nejnovějšímu vydání a každá verze části z každého vydání má řádek.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-d154d9194524fa67"></a>
### `test_releases_json_odpovida_repu`

**ID:** `SYMBOL-d154d9194524fa67` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vs4_releases_compatibility_2026_11_20.py:183–184`

```python
def test_releases_json_odpovida_repu():
```

**Účel:** Hlídá skutečný `releases.json`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `chyby_releases` nad souborem a skutečným stavem musí vrátit prázdný seznam.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-a7ed13e6944f7a0a"></a>
### `test_compatibility_json_odpovida_dohledu`

**ID:** `SYMBOL-a7ed13e6944f7a0a` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vs4_releases_compatibility_2026_11_20.py:187–189`

```python
def test_compatibility_json_odpovida_dohledu():
```

**Účel:** Hlídá skutečný `compatibility.json`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `chyby_compatibility` nad oběma skutečnými soubory musí vrátit prázdný seznam.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-6d8e88911c083a74"></a>
### `test_verze_casti_v_repu_se_neroziseji`

**ID:** `SYMBOL-6d8e88911c083a74` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vs4_releases_compatibility_2026_11_20.py:192–198`

```python
def test_verze_casti_v_repu_se_neroziseji():
```

**Účel:** Hlídá, že verze částí v repozitáři souhlasí s konstantami dohledu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Jádro verze z `pubspec.yaml` = `CURRENT_APP_VERSION`, verze widgetu = `CURRENT_WIDGET_VERSION` a `BACKEND_VERSION` = `BACKEND_VERSION_EXPECTED`.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-054424f2bfa44a73"></a>
### `_smyslene`

**ID:** `SYMBOL-054424f2bfa44a73` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vs4_releases_compatibility_2026_11_20.py:202–223`

```python
def _smyslene():
```

**Účel:** Sestaví smyšlené správné vydání sestavy a kompatibilitu.

**Vstupy:** —

**Výstup:** Trojice (vydání, kompatibilita, stav).

**Postup:** Ze skutečného stavu s `release_tag` `sestava-1.0.0` vytvoří jedno smyšlené vydání 1.0.0 (datum 1. 12. 2026, části z repozitáře) a kompatibilitu, kde stavy aplikace a widgetu odpovídají verdiktům matice a ciferník a dohled jsou `ok`.

**Vedlejší účinky:** Čte soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-c9331885ae0d4e59"></a>
### `test_smyslene_spravne_projde`

**ID:** `SYMBOL-c9331885ae0d4e59` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vs4_releases_compatibility_2026_11_20.py:226–229`

```python
def test_smyslene_spravne_projde():
```

**Účel:** Ověřuje, že kontroly nad správnými smyšlenými daty nehlásí chybu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Obě kontroly nad výsledkem `_smyslene` vrátí prázdný seznam.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-3b6be16effea09aa"></a>
### `test_smyslene_chyba_releases_se_najde`

**ID:** `SYMBOL-3b6be16effea09aa` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vs4_releases_compatibility_2026_11_20.py:243–248`

```python
def test_smyslene_chyba_releases_se_najde(pokazit, ceka):
```

**Dekorátory:** `@pytest.mark.parametrize("pokazit, ceka", [ …])`

**Účel:** Ověřuje, že kontrola `releases.json` najde každou z devíti chyb.

**Vstupy:** `pokazit`, `ceka`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Parametrizace dvojic pokažení a očekávaného textu (9 případů: jiný tag, jiná verze serveru nebo ciferníku, chybějící část, verze bez tří čísel, nepovolený štítek, jiné pořadí, novější vydání vzadu a prázdný `RELEASE_TAG`). Po pokažení kopie musí mezi chybami být očekávaný text.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-89cb7afbb5befa9a"></a>
### `test_smyslene_prazdne_vydani_ale_release_tag`

**ID:** `SYMBOL-89cb7afbb5befa9a` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vs4_releases_compatibility_2026_11_20.py:251–253`

```python
def test_smyslene_prazdne_vydani_ale_release_tag():
```

**Účel:** Ověřuje chybu prázdného seznamu vydání při vyplněném `RELEASE_TAG`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `chyby_releases` nad prázdným seznamem a smyšleným tagem musí hlásit `RELEASE_TAG`.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-233c4474d8e991a6"></a>
### `test_smyslene_chyba_compatibility_se_najde`

**ID:** `SYMBOL-233c4474d8e991a6` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vs4_releases_compatibility_2026_11_20.py:264–268`

```python
def test_smyslene_chyba_compatibility_se_najde(pokazit, ceka):
```

**Dekorátory:** `@pytest.mark.parametrize("pokazit, ceka", [ …])`

**Účel:** Ověřuje, že kontrola `compatibility.json` najde každou ze šesti chyb.

**Vstupy:** `pokazit`, `ceka`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Parametrizace (6 případů: stav „nevime“, `starsi` bez omezení, stav proti matici, verze, kterou matice nezná, chybějící řádek widgetu a jiná sestava). Po pokažení kopie musí mezi chybami být očekávaný text.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


## Soubor `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py`

Soubor má 353 řádků (SHA-256 obsahu v LF `032a7f2e4ca926e87e1833b0dfc55b4e0b1f6250b7bdccf82e6bb0c4e49455fe`) a přidal ho commit `525dd3a64` (23. 11. 2026, dohled 1.18.3). Modul hlídá pravidlo „verze dohledu = identita obsahu“: když už má verze dohledu `DASHBOARD_VERSION` řádek v evidenci nasazení dohledu (`docs/changelog/EVIDENCE-NASAZENI-DOHLED.md`), musí mít obsah dohledu v repozitáři stejný otisk jako poslední řádek evidence té verze; verze bez řádku (nenasazená) projde. Vznikl po nálezu z 23. 11. 2026: backend 1.56.4 změnil `versions.py` po nasazení dohledu 1.18.2 a číslo zůstalo, proto vyšel dohled 1.18.3. Otisk se počítá stejně jako funkce `Otisk-Stromu` ve skriptu nasazení dohledu (hash stromu nebo souboru čtyř cest `admin-dashboard/app`, `Dockerfile`, `requirements-runtime.lock` a `deploy`, řádky „cesta hash“ spojené LF, SHA-256 a prvních 8 hexadecimálních znaků velkými písmeny), ale z obsahu na disku, takže zachytí i necommitnutou změnu a funguje i bez `.git`. Otisky v testu jsou otisky kódu dohledu, ne dat. Konstanty: `_REPO`, `_EVIDENCE_REL`, `_VERSIONS_REL`, `_SKRIPT`, `OTISK_CESTY`, `_IGNOROVAT_DIRS`, `_IGNOROVAT_PRIPONY`, `_VERZE_RE` a `_OTISK_RE`. Definic: 31; testů 11.

<a id="symbol-d5aba33526ded21d"></a>
### `otisk_z_textu`

**ID:** `SYMBOL-d5aba33526ded21d` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:52–54`

```python
def otisk_z_textu(text: str) -> str:
```

**Účel:** Spočítá krátký otisk textu.

**Vstupy:** `text`.

**Výstup:** Osm znaků.

**Postup:** SHA-256 textu v UTF-8, prvních 8 hexadecimálních znaků velkými písmeny.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-4ce1c2c7602d9a79"></a>
### `otisk_z_hashu`

**ID:** `SYMBOL-4ce1c2c7602d9a79` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:57–59`

```python
def otisk_z_hashu(hashe: dict[str, str]) -> str:
```

**Účel:** Spočítá otisk dohledu z hashů čtyř cest.

**Vstupy:** `hashe` – slovník cesta → hash.

**Výstup:** Osm znaků.

**Postup:** Řádky „cesta hash“ v pořadí `OTISK_CESTY` spojí LF a předá `otisk_z_textu`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-4ee95784a42af5a4"></a>
### `_git_objekt`

**ID:** `SYMBOL-4ee95784a42af5a4` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:62–63`

```python
def _git_objekt(typ: str, obsah: bytes) -> str:
```

**Účel:** Spočítá hash objektu gitu.

**Vstupy:** `typ`, `obsah`.

**Výstup:** Hexadecimální hash.

**Postup:** SHA-1 hlavičky „typ délka“, nulového bajtu a obsahu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-5545d8caeb404c41"></a>
### `_git`

**ID:** `SYMBOL-5545d8caeb404c41` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:66–67`

```python
def _git() -> str | None:
```

**Účel:** Najde program git.

**Vstupy:** —

**Výstup:** Cesta, nebo None.

**Postup:** `shutil.which("git")`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-781d5dd6643fe9d7"></a>
### `_je_git_koren`

**ID:** `SYMBOL-781d5dd6643fe9d7` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:70–76`

```python
def _je_git_koren(root: Path) -> bool:
```

**Účel:** Zjistí, zda je složka kořenem pracovní kopie gitu.

**Vstupy:** `root`.

**Výstup:** `bool`.

**Postup:** Bez gitu nebo bez `.git` vrátí False; jinak porovná výstup `git rev-parse --show-toplevel` se složkou.

**Vedlejší účinky:** Spustí git jen ke čtení.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-8ce0a570d8a37ed7"></a>
### `_soubory_git`

**ID:** `SYMBOL-8ce0a570d8a37ed7` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:79–95`

```python
def _soubory_git(root: Path, cesta: str) -> dict[str, str]:
```

**Účel:** Vrátí soubory cesty tak, jak by je viděl commit.

**Vstupy:** `root`, `cesta`.

**Výstup:** Slovník relativní cesta → režim.

**Postup:** Sledované soubory z `git ls-files -s`, které na disku existují, s jejich režimem; k nim nesledované neignorované soubory z `git ls-files -o --exclude-standard` s režimem podle shebangu.

**Vedlejší účinky:** Spustí git jen ke čtení.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-c2f870a6c40ee519"></a>
### `_ma_shebang`

**ID:** `SYMBOL-c2f870a6c40ee519` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:98–100`

```python
def _ma_shebang(p: Path) -> bool:
```

**Účel:** Zjistí, zda soubor začíná znaky `#!`.

**Vstupy:** `p`.

**Výstup:** `bool`.

**Postup:** Přečte první dva bajty.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-e7bb5d9ac7d92270"></a>
### `_soubory_bez_gitu`

**ID:** `SYMBOL-e7bb5d9ac7d92270` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:103–118`

```python
def _soubory_bez_gitu(root: Path, cesta: str) -> dict[str, str]:
```

**Účel:** Vrátí soubory cesty bez gitu (například z archivu).

**Vstupy:** `root`, `cesta`.

**Výstup:** Slovník relativní cesta → režim.

**Postup:** Projde složku, vynechá generované složky a přípony; režim 100755 dostane soubor se shebangem, jinak 100644. Pro samotný soubor vrátí jeden záznam.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-165c9a198c0be16e"></a>
### `_hash_blobu`

**ID:** `SYMBOL-165c9a198c0be16e` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:121–129`

```python
def _hash_blobu(root: Path, rels: list[str], v_gitu: bool) -> dict[str, str]:
```

**Účel:** Spočítá hashe obsahu souborů jako git.

**Vstupy:** `root`, `rels`, `v_gitu`.

**Výstup:** Slovník cesta → hash.

**Postup:** V gitu `git hash-object --stdin-paths` bez zápisu (s filtry `.gitattributes`); bez gitu `_git_objekt` nad obsahem upraveným `_jako_git_clean`.

**Vedlejší účinky:** Spustí git jen ke čtení.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-8126c74a1390e81d"></a>
### `_jako_git_clean`

**ID:** `SYMBOL-8126c74a1390e81d` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:132–137`

```python
def _jako_git_clean(obsah: bytes) -> bytes:
```

**Účel:** Napodobí převod konců řádků při uložení do gitu.

**Vstupy:** `obsah`.

**Výstup:** Bajty.

**Postup:** Obsah s nulovým bajtem v prvních 8000 bajtech vrátí beze změny; jinak nahradí CRLF za LF.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-2e34971b8d79880b"></a>
### `_hash_stromu`

**ID:** `SYMBOL-2e34971b8d79880b` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:140–158`

```python
def _hash_stromu(polozky: dict[str, tuple[str, str]]) -> str:
```

**Účel:** Spočítá hash stromu gitu z položek.

**Vstupy:** `polozky` – cesta → (režim, hash).

**Výstup:** Hash stromu.

**Postup:** Rozdělí položky na přímé soubory a podstromy, podstromy spočítá rekurzivně, záznamy seřadí jako git (složka s lomítkem) a spočítá `_git_objekt` typu tree.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-34bbc94efa7eba5c"></a>
### `hash_cesty_na_disku`

**ID:** `SYMBOL-34bbc94efa7eba5c` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:161–170`

```python
def hash_cesty_na_disku(root: Path, cesta: str) -> str:
```

**Účel:** Spočítá hash cesty, jako by se obsah disku teď commitnul.

**Vstupy:** `root`, `cesta`.

**Výstup:** Hash.

**Postup:** Podle `_je_git_koren` vybere soubory přes git, nebo bez něj; spočítá hashe obsahu a pro soubor vrátí jeho hash, pro složku hash stromu.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** Prázdná cesta vyvolá assert. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-826456913c35d309"></a>
### `otisk_dohledu_na_disku`

**ID:** `SYMBOL-826456913c35d309` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:173–174`

```python
def otisk_dohledu_na_disku(root: Path) -> str:
```

**Účel:** Spočítá otisk dohledu z obsahu na disku.

**Vstupy:** `root`.

**Výstup:** Osm znaků.

**Postup:** `otisk_z_hashu` nad `hash_cesty_na_disku` všech čtyř cest.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-02ddfc38977c6274"></a>
### `otisk_dohledu_v_commitu`

**ID:** `SYMBOL-02ddfc38977c6274` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:177–186`

```python
def otisk_dohledu_v_commitu(commit: str, root: Path = _REPO) -> str:
```

**Účel:** Spočítá otisk dohledu v zadaném commitu.

**Vstupy:** `commit`, `root`.

**Výstup:** Osm znaků.

**Postup:** Pro každou cestu `git rev-parse <commit>:cesta`; když commit chybí, test přeskočí; výsledek předá `otisk_z_hashu`.

**Vedlejší účinky:** Spustí git jen ke čtení.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-0eaffc1ad2d6cba2"></a>
### `posledni_radek_evidence`

**ID:** `SYMBOL-0eaffc1ad2d6cba2` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:191–198`

```python
def posledni_radek_evidence(evidence: str, verze: str) -> str:
```

**Účel:** Najde poslední řádek evidence se zadanou verzí.

**Vstupy:** `evidence`, `verze`.

**Výstup:** Řádek, nebo prázdný text.

**Postup:** Projde řádky a ponechá poslední, který obsahuje buňku tabulky s tučnou verzí.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-c24f94e1bbfd4ceb"></a>
### `otisk_z_radku`

**ID:** `SYMBOL-c24f94e1bbfd4ceb` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:201–204`

```python
def otisk_z_radku(radek: str) -> str:
```

**Účel:** Vytáhne z řádku evidence poslední otisk.

**Vstupy:** `radek`.

**Výstup:** Osm znaků, nebo prázdný text.

**Postup:** Poslední výskyt „otisk XXXXXXXX“ velkými písmeny.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-8711f7b32062ff8a"></a>
### `kontrola`

**ID:** `SYMBOL-8711f7b32062ff8a` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:207–222`

```python
def kontrola(root: Path) -> tuple[bool, str]:
```

**Účel:** Rozhodne, zda verze dohledu v repozitáři odpovídá evidenci.

**Vstupy:** `root`.

**Výstup:** Dvojice (úspěch, zpráva).

**Postup:** Přečte `DASHBOARD_VERSION`, poslední řádek evidence té verze a otisk na disku. Bez řádku vrátí úspěch (nenasazeno); řádek bez otisku je neúspěch „nevime“; jiný otisk je neúspěch s radou zvednout `DASHBOARD_VERSION`; shodný otisk úspěch.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-85cbe0cc37f48fc2"></a>
### `test_verze_dohledu_v_evidenci_ma_v_repu_stejny_otisk_2026_11_23`

**ID:** `SYMBOL-85cbe0cc37f48fc2` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:227–229`

```python
def test_verze_dohledu_v_evidenci_ma_v_repu_stejny_otisk_2026_11_23():
```

**Účel:** Hlídá skutečný repozitář: verze dohledu s řádkem v evidenci má stejný otisk.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `kontrola` nad kořenem repozitáře musí vrátit úspěch.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-db6adff2ddaf6459"></a>
### `test_cesty_shodne_se_skriptem_2026_11_23`

**ID:** `SYMBOL-db6adff2ddaf6459` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:232–236`

```python
def test_cesty_shodne_se_skriptem_2026_11_23():
```

**Účel:** Hlídá, že čtyři cesty otisku jsou stejné jako ve skriptu nasazení dohledu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Z bloku `$OtiskCesty = @(…)` skriptu vytáhne cesty v apostrofech; musí se rovnat `OTISK_CESTY`.

**Vedlejší účinky:** Žádné; čte jen soubory repozitáře.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-ca555a960d8d8a3c"></a>
### `test_vzorec_sedi_s_evidenci_a_kontrolou_2026_11_23`

**ID:** `SYMBOL-ca555a960d8d8a3c` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:244–248`

```python
def test_vzorec_sedi_s_evidenci_a_kontrolou_2026_11_23(commit, cekam):
```

**Dekorátory:** `@pytest.mark.parametrize("commit,cekam", [ …])`

**Účel:** Ověřuje vzorec otisku proti známým commitům.

**Vstupy:** `commit`, `cekam`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Parametrizace (3 případy: nasazený dohled 1.18.2, stav repozitáře po backendu 1.56.4 a nasazený dohled 1.18.1 s otisky z evidence a z kontroly). Bez gitu přeskočí; jinak `otisk_dohledu_v_commitu` musí dát očekávaný otisk.

**Vedlejší účinky:** Spustí git jen ke čtení.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-9f537cdd9f8268e4"></a>
### `test_hash_stromu_z_disku_sedi_s_gitem_2026_11_23`

**ID:** `SYMBOL-9f537cdd9f8268e4` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:251–265`

```python
def test_hash_stromu_z_disku_sedi_s_gitem_2026_11_23():
```

**Účel:** Ověřuje, že hash stromu z disku souhlasí s gitem.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** U cest bez místních změn porovná `hash_cesty_na_disku` s `git rev-parse HEAD:cesta`; porovnat se musí aspoň dvě cesty. Bez gitu přeskočí.

**Vedlejší účinky:** Spustí git jen ke čtení.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-4fb71e80c0af3012"></a>
### `test_shebang_heuristika_sedi_s_gitem_2026_11_23`

**ID:** `SYMBOL-4fb71e80c0af3012` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:268–277`

```python
def test_shebang_heuristika_sedi_s_gitem_2026_11_23():
```

**Účel:** Ověřuje, že režim podle shebangu souhlasí s režimem v gitu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pro každou cestu musí soubory z gitu ležet v souborech bez gitu se stejným režimem. Bez gitu přeskočí.

**Vedlejší účinky:** Spustí git jen ke čtení.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-c63f681ab4b5a3a6"></a>
### `_kopie`

**ID:** `SYMBOL-c63f681ab4b5a3a6` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:280–290`

```python
def _kopie(tmp_path: Path) -> Path:
```

**Účel:** Zkopíruje čtyři cesty dohledu, `versions.py` a evidenci do dočasné složky.

**Vstupy:** `tmp_path`.

**Výstup:** Kořen kopie.

**Postup:** Složky kopíruje bez generovaných souborů, soubory přes `copy2`.

**Vedlejší účinky:** Zápisy jen do dočasné složky testu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-2c21e7910541b0dc"></a>
### `test_kopie_bez_gitu_ma_stejny_otisk_jako_repo_2026_11_23`

**ID:** `SYMBOL-2c21e7910541b0dc` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:293–295`

```python
def test_kopie_bez_gitu_ma_stejny_otisk_jako_repo_2026_11_23(tmp_path):
```

**Účel:** Ověřuje, že kopie bez gitu má stejný otisk jako repozitář.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `otisk_dohledu_na_disku` kopie a repozitáře se musí rovnat.

**Vedlejší účinky:** Zápisy jen do dočasné složky testu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-411359c388aee3c1"></a>
### `_nastav_verzi`

**ID:** `SYMBOL-411359c388aee3c1` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:298–301`

```python
def _nastav_verzi(root: Path, verze: str) -> None:
```

**Účel:** Přepíše v kopii `DASHBOARD_VERSION`.

**Vstupy:** `root`, `verze`.

**Výstup:** None.

**Postup:** Nahradí první výskyt přiřazení zadanou verzí a zapíše soubor s LF.

**Vedlejší účinky:** Zápis do kopie.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-1c23e7964b38700f"></a>
### `_pridej_radek`

**ID:** `SYMBOL-1c23e7964b38700f` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:304–309`

```python
def _pridej_radek(root: Path, verze: str, otisk: str) -> None:
```

**Účel:** Přidá do kopie evidence smyšlený řádek nasazení.

**Vstupy:** `root`, `verze`, `otisk`.

**Výstup:** None.

**Postup:** Na konec tabulky připíše řádek s datem 1. 1. 2099, tučnou verzí, smyšleným commitem a volitelně „otisk …“.

**Vedlejší účinky:** Zápis do kopie.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-f9b8badfec25f79f"></a>
### `test_mutace_vratit_1_18_2_neprojde_2026_11_23`

**ID:** `SYMBOL-f9b8badfec25f79f` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:312–317`

```python
def test_mutace_vratit_1_18_2_neprojde_2026_11_23(tmp_path):
```

**Účel:** Mutace: číslo zpět na 1.18.2 při jiném obsahu neprojde.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V kopii nastaví verzi 1.18.2; `kontrola` musí selhat a zpráva obsahovat otisk z evidence verze 1.18.2.

**Vedlejší účinky:** Zápisy jen do dočasné složky testu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-805ef713d8f90c03"></a>
### `test_mutace_nasazena_verze_s_jinym_otiskem_neprojde_2026_11_23`

**ID:** `SYMBOL-805ef713d8f90c03` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:320–324`

```python
def test_mutace_nasazena_verze_s_jinym_otiskem_neprojde_2026_11_23(tmp_path):
```

**Účel:** Mutace: nasazená verze s jiným otiskem neprojde.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Smyšlená verze X.Y.Z s řádkem evidence a otiskem 11111111; `kontrola` musí selhat.

**Vedlejší účinky:** Zápisy jen do dočasné složky testu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-0a62bf5ab95dfeff"></a>
### `test_mutace_radek_bez_otisku_je_nevime_2026_11_23`

**ID:** `SYMBOL-0a62bf5ab95dfeff` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:327–332`

```python
def test_mutace_radek_bez_otisku_je_nevime_2026_11_23(tmp_path):
```

**Účel:** Mutace: řádek evidence bez otisku je „nevime“.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Smyšlená verze X.Y.Z s řádkem bez otisku; `kontrola` musí selhat se zprávou obsahující „nevime“.

**Vedlejší účinky:** Zápisy jen do dočasné složky testu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-cf5bcd0020a26164"></a>
### `test_nasazena_verze_se_stejnym_otiskem_projde_2026_11_23`

**ID:** `SYMBOL-cf5bcd0020a26164` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:335–342`

```python
def test_nasazena_verze_se_stejnym_otiskem_projde_2026_11_23(tmp_path):
```

**Účel:** Ověřuje, že nasazená verze se stejným otiskem projde a rozhoduje poslední otisk v řádku.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Smyšlená verze X.Y.Z s řádkem, kde je nejdřív jiný otisk a na konci otisk kopie; `kontrola` musí projít.

**Vedlejší účinky:** Zápisy jen do dočasné složky testu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-495d6a2b58e50a99"></a>
### `test_mutace_zmena_obsahu_po_nasazeni_neprojde_2026_11_23`

**ID:** `SYMBOL-495d6a2b58e50a99` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_z3_1_otisk_dohledu_x_evidence_2026_11_23.py:345–353`

```python
def test_mutace_zmena_obsahu_po_nasazeni_neprojde_2026_11_23(tmp_path):
```

**Účel:** Mutace: změna obsahu po nasazení bez nového čísla neprojde.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Smyšlená verze X.Y.Z s otiskem kopie projde; po připsání komentáře do `versions.py` už `kontrola` projít nesmí.

**Vedlejší účinky:** Zápisy jen do dočasné složky testu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="soubory-vydani-sestavy"></a>
## Soubory vydání sestavy

Commit `cc3e111d3` (20. 11. 2026, backend 1.56.3) přidal do kořene repozitáře dva strojové soubory pro vydání sestavy, ze kterých má web kreslit stránky Vydání a Kompatibilita, a skript, který po vytvoření vydání na GitHubu ověří, že vydání nemá přílohy. Identitu v registru nemají (nejsou v nich definice); popisuje je tento oddíl.

- `releases.json` (4 řádky, SHA-256 v LF `02e09bbf821ed23797715471be93ff9f35166113fbe0e66e2eeeb1bfc86d56a4`): `schema` 2 a seznam `vydani`, zatím prázdný. Záznam vydání má podle testu VS-4 verzi X.Y.Z, tag `sestava-X.Y.Z`, datum, název, shrnutí, štítky, pořadí aktualizace a verze pěti částí.
- `compatibility.json` (13 řádků, SHA-256 v LF `8a563a1f2f2d473c797c145f3af41ee8a224db9a085cdb10a193fdae3cb640c7`): `schema` 2, `sestava` null, popisky stavů `ok` („v pořádku“), `starsi` („starší — viz omezení“) a `zavada` („známá závada“) a prázdné sekce aplikace, widget, ciferník a dohled.
- `scripts/over-release-bez-binarek.ps1` (63 řádky, SHA-256 v LF `2335678181979244cd996b54267f4108188efa50bb1a4af3de8934d995bd7f4f`): parametry `Tag` (jen `sestava-X.Y.Z`) a `Repo` (vlastník/repozitář, výchozí hlavní repozitář projektu). Jen čte odpověď `gh release view` (tag, koncept, předběžné vydání, přílohy) a nic nemění ani nemaže. Kód 0, když vydání existuje a nemá přílohy; 1, když přílohy má (vypíše je a připomene, že vydání ani tag se nemažou); 2, když `gh` chybí, selže, vrátí jiný tag nebo odpověď není JSON. Skript není součástí veřejného exportu.
