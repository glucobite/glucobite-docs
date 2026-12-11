# Testy skriptů: ID aplikace hodinek z konfigurace a jeho uložení

[Reference](../README.md) · [Výběr ID ve skriptu widgetu](../provoz/build-widget-skript.md#symbol-9ac8f174f033c3ab) · [Uložení ID do konfigurace](../provoz/build-widget-skript.md#symbol-706fadfcae7a98a4) · [Výběr ID ve skriptu ciferníku](../garmin/sestaveni-face.md#symbol-15849128c448608e)

Dva testové moduly ve složce `scripts/tests/` hlídají, jak skripty sestavení widgetu (`garmin-widget/build-widget.ps1`) a ciferníku (`garmin-cifernik/build-cifernik.ps1`) volí ID aplikace Connect IQ. Podle docstringů modulů platí od 30. 10. 2026, že kdo si aplikace hodinek sestaví sám, může zadat vlastní ID v `glucobite.config.json` (klíče `GB_GARMIN_WIDGET_ID` a `GB_GARMIN_FACE_ID`); dva lidé se stejným ID by si totiž na hodinkách navzájem přepsali sestavení. Od 3. 11. 2026 skript podle docstringu druhého modulu chybějící ID do konfigurace uloží sám: veřejné zástupné ID v manifestu nahradí novým náhodným UUID, jiné ID z manifestu převezme. Od 17. 11. 2026 nese `manifest.xml` v repozitáři zástupné ID a testy proto skutečné ID simulují vymyšleným UUID.

Statické testy čtou skripty jako text. Testy chování vyříznou ze skriptu funkci `Vyber-IdAplikace` a spustí ji v PowerShellu nad kopií manifestu a vymyšlenou konfigurací v dočasné složce; bez PowerShellu se přeskočí. Sestavení, SDK ani podpisový klíč testy nepoužívají a skutečnou konfiguraci nečtou. Hodnoty ID ani zástupná ID tato stránka neuvádí.

**Platnost:** Testový kód repozitáře; testy nejsou součástí APK, serveru ani aplikací hodinek. Hlídané skripty `garmin-widget/build-widget.ps1` a `garmin-cifernik/build-cifernik.ps1` jsou na HEAD `a623160ba` shodné s revizí `07a4f642c` ostrého sestavení widgetu 1.31.0 a ciferníku 0.3.0 ze 17. 11. 2026, které majitel nainstaloval 18. 11. 2026.

Stránka popisuje 41 definic: pomocné funkce a testy obou modulů. Zdroje byly přečteny celé na HEAD `a623160ba` přes git bez importu a spuštění; hranice definic určil modul `ast` nad textem souboru, křížově ověřené odsazením. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`). Obrázkové značky z názvů testů, komentářů a řetězců kódu jsou v citacích na této stránce vynechané.

## Soubor `scripts/tests/test_run4_uuid_z_konfigurace_2026_10_30.py`

Soubor má 298 řádků (SHA-256 obsahu v LF `228337ee27af9606bb777a6eb093d3e0346e6205e3ed7d3634bffa66f837a8bb`). Vznikl 30. 10. 2026 ve složce `backend/tests/` (commit `49bf91042`) a týž den ho commit `0a5c8e871` beze změny obsahu přesunul do `scripts/tests/`; příkaz pytest v docstringu dál uvádí starou cestu `backend/tests/`. Další změny: `19830eff6` (30. 10. 2026, dva testy počtu přeložených modelů), `8c01f4025` (3. 11. 2026, případ bez konfigurace končí chybou) a `ebe35caee` (17. 11. 2026, docstring a vymyšlené neplatné ID místo zkráceného skutečného).

Modul importuje jen standardní knihovnu a pytest. Konstanty modulu (cesty ke skriptům, projektům a `.gitignore`, přesný regulární výraz UUID, značky začátku a konce funkce, vymyšlené jiné UUID `_JINE_ID` a sedm případů `_PRIPADY`) samostatnou identitu nemají a popisují je karty, které je používají. Anonymní funkce `ids=lambda p: p.name` ve třech dekorátorech je součástí karty dekorovaného testu. Testy celkem: 34 případů, z toho 15 v PowerShellu (bez něj se přeskočí).

<a id="symbol-f889096e2c4924ea"></a>
### `_text`

**ID:** `SYMBOL-f889096e2c4924ea` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run4_uuid_z_konfigurace_2026_10_30.py:49–52`

```python
def _text(p: Path) -> str:
```

**Účel:** Přečte textový soubor v UTF-8; chybějící soubor test zastaví jako selhání, ne jako přeskočení.

**Vstupy:** `p`: cesta k souboru.

**Výstup:** Text souboru.

**Postup:** Když `p` neexistuje, zavolá `pytest.fail` se zprávou, že se test nesmí přeskočit. Jinak vrátí `read_text(encoding="utf-8")`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící soubor znamená selhání testu; jiné chyby čtení se šíří.

**Volající a návaznosti:** Pomocné funkce a testy modulu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-9f4c625e18a1dbe6"></a>
### `_kod`

**ID:** `SYMBOL-9f4c625e18a1dbe6` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run4_uuid_z_konfigurace_2026_10_30.py:55–57`

```python
def _kod(p: Path) -> str:
```

**Účel:** Vrátí jen vykonávané řádky skriptu PowerShell, aby statické testy nehledaly shodu v komentářích.

**Vstupy:** `p`: cesta ke skriptu.

**Výstup:** Text bez řádků komentáře.

**Postup:** Rozdělí text z `_text` na řádky, vynechá ty, které po odsazení začínají `#`, a zbytek spojí znakem LF.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Vynechá jen celé řádky komentáře; komentář za kódem na témže řádku a blokový komentář `<# … #>` zůstanou.

**Volající a návaznosti:** Statické testy modulu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-c275eea7c5a9d380"></a>
### `_funkce`

**ID:** `SYMBOL-c275eea7c5a9d380` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run4_uuid_z_konfigurace_2026_10_30.py:60–64`

```python
def _funkce(p: Path) -> str:
```

**Účel:** Vyřízne ze skriptu text funkce `Vyber-IdAplikace`.

**Vstupy:** `p`: cesta ke skriptu sestavení widgetu nebo ciferníku.

**Výstup:** Text od řádku `function Vyber-IdAplikace {` po značku `# --- konec Vyber-IdAplikace ---` (značka už do výsledku nepatří).

**Postup:** Assert, že začátek funkce ve skriptu je; najde jeho polohu a vrátí úsek po první následující koncové značce.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Bez začátku funkce assert selže; bez koncové značky vyhodí `str.index` výjimku `ValueError`.

**Volající a návaznosti:** `test_uuid_regex_a_mala_pismena_2026_10_30`, `test_funkce_je_v_obou_skriptech_stejna_2026_10_30`, `test_vlastni_cesta_preklada_pres_vlastni_jungle_2026_10_30` a `_pust`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-413dd972e978e49d"></a>
### `_manifest_id`

**ID:** `SYMBOL-413dd972e978e49d` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run4_uuid_z_konfigurace_2026_10_30.py:67–70`

```python
def _manifest_id(proj: Path) -> str:
```

**Účel:** Přečte ID aplikace z `manifest.xml` projektu hodinek.

**Vstupy:** `proj`: složka projektu widgetu nebo ciferníku.

**Výstup:** Hodnota atributu `id` prvku `iq:application`.

**Postup:** Regulárním výrazem najde v `manifest.xml` (UTF-8) atribut `id` prvku `<iq:application …>` a vrátí jeho hodnotu.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Bez shody assert selže.

**Volající a návaznosti:** `test_vyber_id_chovani_na_kopii_2026_10_30`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-7764b9b757abf485"></a>
### `test_skripty_jsou_ciste_ascii_2026_10_30`

**ID:** `SYMBOL-7764b9b757abf485` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run4_uuid_z_konfigurace_2026_10_30.py:75–76`

```python
def test_skripty_jsou_ciste_ascii_2026_10_30(skript: Path) -> None:
```

**Dekorátory:** `@pytest.mark.parametrize("skript", _SKRIPTY, ids=lambda p: p.name)`

**Účel:** Hlídá, že skripty sestavení widgetu a ciferníku jsou čisté ASCII.

**Vstupy:** Parametrizace `skript` přes skript widgetu a ciferníku (dva případy; jména případů podle jména souboru přes anonymní funkci v dekorátoru, která je součástí této karty).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Každý bajt souboru skriptu musí být menší než 128.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, dva případy.

<a id="symbol-c513cd49c0fc8775"></a>
### `test_g1b_povolene_klice_obsahuji_garmin_id_2026_10_30`

**ID:** `SYMBOL-c513cd49c0fc8775` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run4_uuid_z_konfigurace_2026_10_30.py:79–84`

```python
def test_g1b_povolene_klice_obsahuji_garmin_id_2026_10_30() -> None:
```

**Účel:** Hlídá, že brána G1b skriptu widgetu zná klíče ID aplikace hodinek a nehlásí je jako neznámé.

**Vstupy:** Bez parametrů; čte skript widgetu.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Ve vykonávaných řádcích (`_kod`) najde seznam povolených klíčů podmínky `if (@(… 'GB_CONFIG_VERSION' …) -notcontains $k)`. Seznam musí obsahovat `GB_GARMIN_WIDGET_ID`, `GB_GARMIN_FACE_ID`, `GB_APPLICATION_ID` a `GB_API_BASE_URL`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Jen skript widgetu; ciferník tuto bránu netestuje. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-61a735427b9e1177"></a>
### `test_skript_vola_vyber_id_se_svym_klicem_a_stop_pri_chybe_2026_10_30`

**ID:** `SYMBOL-61a735427b9e1177` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run4_uuid_z_konfigurace_2026_10_30.py:92–97`

```python
def test_skript_vola_vyber_id_se_svym_klicem_a_stop_pri_chybe_2026_10_30(skript: Path, klic: str) -> None:
```

**Dekorátory:** `@pytest.mark.parametrize(("skript", "klic"), [(_WIDGET, "GB_GARMIN_WIDGET_ID"), (_CIFERNIK, "GB_GARMIN_FACE_ID")], ids=["widget", "cifernik"])`

**Účel:** Hlídá, že každý skript volá výběr ID se svým klíčem konfigurace a že neplatné ID zastaví sestavení.

**Vstupy:** Parametrizace `skript`, `klic`: widget s `GB_GARMIN_WIDGET_ID` a ciferník s `GB_GARMIN_FACE_ID` (případy `widget` a `cifernik`).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vykonávané řádky musí obsahovat přiřazení `$IdVolba = Vyber-IdAplikace … -Klic '<klíč>'`, podmínku `if ($IdVolba.Chyba) {` s voláním `Die` a oba výpisy „ID aplikace: vychozi (z manifest.xml)“ a „ID aplikace: VLASTNI“.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, dva případy.

<a id="symbol-36296603995d3a25"></a>
### `test_uuid_regex_a_mala_pismena_2026_10_30`

**ID:** `SYMBOL-36296603995d3a25` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run4_uuid_z_konfigurace_2026_10_30.py:101–104`

```python
def test_uuid_regex_a_mala_pismena_2026_10_30(skript: Path) -> None:
```

**Dekorátory:** `@pytest.mark.parametrize("skript", _SKRIPTY, ids=lambda p: p.name)`

**Účel:** Hlídá přesný tvar kontroly UUID ve funkci výběru ID a převod na malá písmena.

**Vstupy:** Parametrizace `skript` přes skript widgetu a ciferníku (dva případy; jména případů podle jména souboru přes anonymní funkci v dekorátoru, která je součástí této karty).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Text funkce (`_funkce`) musí obsahovat regulární výraz PowerShellu pro UUID ve tvaru 8-4-4-4-12 hexadecimálních znaků ukončený `\z` a volání `ToLowerInvariant()`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, dva případy.

<a id="symbol-fe9dc48f4a3afb7b"></a>
### `test_funkce_je_v_obou_skriptech_stejna_2026_10_30`

**ID:** `SYMBOL-fe9dc48f4a3afb7b` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run4_uuid_z_konfigurace_2026_10_30.py:107–108`

```python
def test_funkce_je_v_obou_skriptech_stejna_2026_10_30() -> None:
```

**Účel:** Hlídá, že se funkce výběru ID ve skriptu widgetu a ciferníku nerozešla.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Porovná text funkce `Vyber-IdAplikace` z obou skriptů; musí být shodný.

**Vedlejší účinky:** Čtení dvou souborů.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-44903b1753e94478"></a>
### `test_widget_vychozi_cesta_ma_puvodni_prikaz_monkeyc_2026_10_30`

**ID:** `SYMBOL-44903b1753e94478` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run4_uuid_z_konfigurace_2026_10_30.py:111–118`

```python
def test_widget_vychozi_cesta_ma_puvodni_prikaz_monkeyc_2026_10_30() -> None:
```

**Účel:** Hlídá, že widget bez vlastního ID a bez vlastního klíče překládá stejným příkazem jako před změnou.

**Vstupy:** Bez parametrů; čte skript widgetu.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Regulární výraz musí ve vykonávaných řádcích najít větev `if (($IdVolba.Rezim -eq 'vychozi') -and (-not $KlicVlastni)) {` s jediným příkazem `& $mcBat.FullName -o $out -f monkey.jungle -y developer_key -d $m`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-758dc94235cb4855"></a>
### `test_cifernik_vychozi_cesta_ma_puvodni_prikaz_monkeyc_2026_10_30`

**ID:** `SYMBOL-758dc94235cb4855` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run4_uuid_z_konfigurace_2026_10_30.py:121–127`

```python
def test_cifernik_vychozi_cesta_ma_puvodni_prikaz_monkeyc_2026_10_30() -> None:
```

**Účel:** Hlídá, že ciferník ve výchozím režimu ID překládá původním příkazem.

**Vstupy:** Bez parametrů; čte skript ciferníku.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Regulární výraz musí najít větev `if ($IdVolba.Rezim -eq 'vychozi') {` s příkazem `& $mcBat.FullName -o $out -f monkey.jungle -y $DevKey -d $m`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-3d40d3e402d259fc"></a>
### `test_vlastni_cesta_preklada_pres_vlastni_jungle_2026_10_30`

**ID:** `SYMBOL-3d40d3e402d259fc` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run4_uuid_z_konfigurace_2026_10_30.py:131–136`

```python
def test_vlastni_cesta_preklada_pres_vlastni_jungle_2026_10_30(skript: Path) -> None:
```

**Dekorátory:** `@pytest.mark.parametrize("skript", _SKRIPTY, ids=lambda p: p.name)`

**Účel:** Hlídá, že s vlastním ID se překládá přes vygenerovaný soubor `monkey.vlastni.jungle` a manifest `manifest.vlastni.xml`.

**Vstupy:** Parametrizace `skript` přes skript widgetu a ciferníku (dva případy; jména případů podle jména souboru přes anonymní funkci v dekorátoru, která je součástí této karty).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vykonávané řádky musí obsahovat příkaz `& $mcBat.FullName -o $out -f $IdVolba.Jungle -y $DevKey -d $m`; text funkce výběru ID musí nastavovat `$vysl.Jungle = 'monkey.vlastni.jungle'` a zmiňovat `'manifest.vlastni.xml'`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, dva případy.

<a id="symbol-c3553c42fa53d758"></a>
### `test_widget_otisk_a_evidence_znaji_rezim_id_2026_10_30`

**ID:** `SYMBOL-c3553c42fa53d758` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run4_uuid_z_konfigurace_2026_10_30.py:139–145`

```python
def test_widget_otisk_a_evidence_znaji_rezim_id_2026_10_30() -> None:
```

**Účel:** Hlídá, že otisk zdrojů a zápis do evidence sestavení widgetu znají režim ID a výchozí otisk se dál počítá z `manifest.xml`.

**Vstupy:** Bez parametrů; čte skript widgetu.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vykonávané řádky musí obsahovat `$OtiskManifest = $Manifest`, právě dvakrát `Otisk-Zdroju -Manifest $OtiskManifest` a poznámku evidence `$pozn += ('id ' + $IdVolba.Rezim)`. Poznámka režimu ID musí v kódu stát až za poznámkou „vychozi sada“ a před poznámkou otisku, protože funkce `Otisk-Posledni` hledá v evidenci text „otisk“ s osmi znaky.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-84e57c0fbf8e681c"></a>
### `test_cifernik_evidence_zna_rezim_id_a_ma_5_sloupcu_2026_10_30`

**ID:** `SYMBOL-84e57c0fbf8e681c` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run4_uuid_z_konfigurace_2026_10_30.py:148–152`

```python
def test_cifernik_evidence_zna_rezim_id_a_ma_5_sloupcu_2026_10_30() -> None:
```

**Účel:** Hlídá, že evidence sestavení ciferníku zapisuje režim ID a že řádek evidence má dál pět sloupců.

**Vstupy:** Bez parametrů; čte skript ciferníku.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vykonávané řádky musí obsahovat `$idPozn = "id $($IdVolba.Rezim)"`. Řádek evidence `$radek = "|…|"` musí mít šest svislých čar, tedy pět sloupců.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-e2037fef92df2a52"></a>
### `test_param_klic_s_puvodni_vychozi_cestou_2026_10_30`

**ID:** `SYMBOL-e2037fef92df2a52` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run4_uuid_z_konfigurace_2026_10_30.py:163–169`

```python
def test_param_klic_s_puvodni_vychozi_cestou_2026_10_30(skript: Path, vychozi: str) -> None:
```

**Dekorátory:** `@pytest.mark.parametrize(("skript", "vychozi"), [(_WIDGET, "(Join-Path $PSScriptRoot 'GlucoBiteWidget\\developer_key')"), (_CIFERNIK, "(Join-Path (Split-Path -Parent $PSScriptRoot) 'garmin-widget\\GlucoBiteWidget\\developer_key')")], ids=["widget", "cifernik"])`

**Účel:** Hlídá parametr `-Klic` obou skriptů s dosavadní výchozí cestou k podpisovému klíči a práci s klíčem z této cesty.

**Vstupy:** Parametrizace `skript`, `vychozi`: widget s výchozí cestou ke klíči ve složce `GlucoBiteWidget`, ciferník s výchozí cestou ke klíči widgetu (případy `widget` a `cifernik`).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Celý text skriptu musí obsahovat deklaraci `[string]$Klic = <výchozí cesta>`. Vykonávané řádky musí obsahovat `$KlicSlozka = Split-Path -Parent $DevKey` (uniklé zálohy klíče se hledají i ve složce klíče z `-Klic`) a `Get-FileHash $DevKey -Algorithm SHA256`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Klíč samotný test nečte. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, dva případy.

<a id="symbol-2461e9e157a427fc"></a>
### `test_gitignore_obsahuje_vygenerovane_soubory_2026_10_30`

**ID:** `SYMBOL-2461e9e157a427fc` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run4_uuid_z_konfigurace_2026_10_30.py:172–180`

```python
def test_gitignore_obsahuje_vygenerovane_soubory_2026_10_30() -> None:
```

**Účel:** Hlídá, že vygenerované soubory vlastního ID nejdou do gitu.

**Vstupy:** Bez parametrů; čte `.gitignore` v kořeni repozitáře.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Množina řádků `.gitignore` (bez okrajových mezer) musí obsahovat `manifest.vlastni.xml` a `monkey.vlastni.jungle` ve složce projektu widgetu i ciferníku, celkem čtyři cesty.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Vzory se zástupnými znaky test nevyhodnocuje; hledá přesné řádky. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-adb9864a4f17c346"></a>
### `_powershell`

**ID:** `SYMBOL-adb9864a4f17c346` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run4_uuid_z_konfigurace_2026_10_30.py:184–185`

```python
def _powershell() -> str | None:
```

**Účel:** Najde PowerShell na stroji, kde test běží.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta k `powershell`, jinak k `pwsh`, jinak `None`.

**Postup:** Dvakrát `shutil.which`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Podmínka přeskočení testů chování a `_pust`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-cda19a94597b5cc6"></a>
### `_pust`

**ID:** `SYMBOL-cda19a94597b5cc6` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run4_uuid_z_konfigurace_2026_10_30.py:191–214`

```python
def _pust(skript: Path, proj: Path, tmp_path: Path, config: dict | None, klic: str) -> dict:
```

**Účel:** Spustí v izolaci funkci výběru ID nad kopií projektu a vymyšlenou konfigurací a vrátí její výsledek.

**Vstupy:** `skript`, `proj` (zdrojová složka projektu), `tmp_path`, `config` (slovník konfigurace nebo `None` pro chybějící soubor), `klic` (jméno klíče konfigurace).

**Výstup:** Slovník výsledku funkce (`Rezim`, `Chyba`, `Id`, `IdManifest`, `Jungle` a další pole).

**Postup:** Vytvoří v `tmp_path` složku `proj` s kopií `manifest.xml` a `monkey.jungle`. Když `config` není `None`, zapíše ho jako `glucobite.config.json` do `tmp_path`. Napíše skript `t.ps1` v ASCII: `$ErrorActionPreference = 'Stop'`, vyříznutý text funkce, volání `Vyber-IdAplikace -ProjektDir … -ConfigPath … -Klic …` a výpis výsledku jako řádek `JSON|` s JSON. Spustí PowerShell s `-NoProfile -NonInteractive -ExecutionPolicy Bypass -File` a limitem 60 s, ověří návratový kód 0, najde řádek `JSON|` a vrátí jeho obsah jako slovník.

**Vedlejší účinky:** Zápis souborů do dočasné složky testu a spuštění podprocesu PowerShellu. Skutečnou konfiguraci, podpisový klíč ani SDK nepoužije.

**Chyby a meze:** Nenulový návratový kód selže assert s výstupem procesu; chybějící řádek `JSON|` vyhodí `StopIteration`; překročený limit vyhodí `TimeoutExpired`.

**Volající a návaznosti:** `test_vyber_id_chovani_na_kopii_2026_10_30`.

**Čas a životní cyklus:** Synchronní, blokuje do konce podprocesu.

<a id="symbol-7300836cbdab5179"></a>
### `test_vyber_id_chovani_na_kopii_2026_10_30`

**ID:** `SYMBOL-7300836cbdab5179` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run4_uuid_z_konfigurace_2026_10_30.py:237–274`

```python
def test_vyber_id_chovani_na_kopii_2026_10_30(skript, proj, klic, nazev, config, rezim, chyba, tmp_path) -> None:
```

**Dekorátory:** `@pytest.mark.skipif(_powershell() is None, reason="PowerShell na stroji není — ověří se na PC")` · `@pytest.mark.parametrize(("skript", "proj", "klic"), [(_WIDGET, _WIDGET_PROJ, "GB_GARMIN_WIDGET_ID"), (_CIFERNIK, _FACE_PROJ, "GB_GARMIN_FACE_ID")], ids=["widget", "cifernik"])` · `@pytest.mark.parametrize(("nazev", "config", "rezim", "chyba"), _PRIPADY, ids=[p[0] for p in _PRIPADY])`

**Účel:** Hlídá chování výběru ID aplikace na kopii projektu pro sedm tvarů konfigurace u widgetu i ciferníku.

**Vstupy:** Dekorátor `skipif` (bez PowerShellu se test přeskočí s důvodem, že se ověří na PC) a dvě parametrizace: `skript`, `proj`, `klic` pro widget a ciferník a `nazev`, `config`, `rezim`, `chyba` ze sedmi případů `_PRIPADY`. Celkem 14 případů; parametr `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Případy `_PRIPADY`: konfigurace chybí (výchozí režim a chyba „chybi glucobite.config.json“; podle komentáře od 3. 11. 2026, kdy chybějící konfigurace zastaví sestavení), klíč chybí, klíč obsahuje jen mezery, klíč nese ID z manifestu velkými písmeny (vše výchozí režim bez chyby), jiné platné UUID velkými písmeny (vlastní režim), zkrácené UUID a UUID s uvozovkou na konci (výchozí režim s chybou „neni UUID“). Test dosadí do konfigurace skutečné jméno klíče a místo zástupné hodnoty ID z manifestu velkými písmeny, zavolá `_pust` a ověří `Rezim`, text chyby (obsahuje očekávaný text, nebo je prázdný) a `IdManifest` = ID z manifestu. Ve výchozím režimu musí být `Jungle` = `monkey.jungle` a nesmí vzniknout `manifest.vlastni.xml` ani `monkey.vlastni.jungle`. Ve vlastním režimu musí být `Jungle` = `monkey.vlastni.jungle` a `Id` jiné UUID malými písmeny; `manifest.vlastni.xml` se smí od originálu lišit jen hodnotou atributu `id` (ID je v originálu právě jednou a změní se jediný řádek), `monkey.vlastni.jungle` jen náhradou `= manifest.xml` za `= manifest.vlastni.xml` a kopie originálu zůstane netknutá.

**Vedlejší účinky:** Dočasné soubory a podproces PowerShellu (přes `_pust`).

**Chyby a meze:** Jiné UUID je vymyšlené, skutečná ID autora test nepoužívá. Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, 14 případů.

<a id="symbol-9f7c74bb84133601"></a>
### `test_pocet_uspesnych_modelu_pres_pole_2026_10_30`

**ID:** `SYMBOL-9f7c74bb84133601` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run4_uuid_z_konfigurace_2026_10_30.py:284–287`

```python
def test_pocet_uspesnych_modelu_pres_pole_2026_10_30(skript: Path, radek: str) -> None:
```

**Dekorátory:** `@pytest.mark.parametrize("skript, radek", [(_WIDGET, "$uspech = @($vysledky | Where-Object { $_.Ok }).Count"), (_CIFERNIK, "$okN = @($vysl | Where-Object { $_.Ok }).Count")])`

**Účel:** Hlídá, že skripty počítají úspěšně přeložené modely přes pole `@()`, aby jeden model v PowerShellu 5.1 nehlásil chybu.

**Vstupy:** Parametrizace `skript`, `radek` (dva případy bez vlastních jmen): řádek `$uspech = @($vysledky | Where-Object { $_.Ok }).Count` ve skriptu widgetu a `$okN = @($vysl | Where-Object { $_.Ok }).Count` ve skriptu ciferníku.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Přečte skript jako ASCII a ověří, že obsahuje daný řádek. Docstring vysvětluje, že jediný objekt `PSCustomObject` nemá v PowerShellu 5.1 vlastnost `.Count`, takže sestavení jednoho modelu hlásilo chybu i po úspěšném překladu.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Skript s ne-ASCII bajtem by vyhodil chybu dekódování. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, dva případy.

<a id="symbol-71d2987094fc024f"></a>
### `test_proc_pole_jeden_objekt_count_2026_10_30`

**ID:** `SYMBOL-71d2987094fc024f` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run4_uuid_z_konfigurace_2026_10_30.py:291–298`

```python
def test_proc_pole_jeden_objekt_count_2026_10_30() -> None:
```

**Dekorátory:** `@pytest.mark.skipif(_powershell() is None, reason="PowerShell na stroji není — ověří se na PC")`

**Účel:** Ukazuje přímo v PowerShellu, proč je potřeba pole `@()`: počet jednoho vyfiltrovaného objektu v poli je 1.

**Vstupy:** Bez parametrů; dekorátor `skipif` bez PowerShellu.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Spustí PowerShell s `-NoProfile -NonInteractive -Command` a výrazem, který pro pole s jedním objektem vypíše počet vyfiltrovaných položek bez pole (`bez=`) a s polem (`s=`). Výstup musí obsahovat `s=1`; hodnotu `bez=` test nekontroluje.

**Vedlejší účinky:** Spuštění podprocesu PowerShellu s limitem 120 s.

**Chyby a meze:** Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.


## Soubor `scripts/tests/test_run6_id_aplikace_automaticky_2026_11_03.py`

Soubor má 317 řádků (SHA-256 obsahu v LF `d740265f1aabd0dc05b7f128015f678eca60246e197f2da38d1a6b7538d1b72b`). Přidal ho commit `8c01f4025` (3. 11. 2026); commit `ebe35caee` (17. 11. 2026) doplnil vymyšlené skutečné ID `_SKUTECNE_ID`, protože manifest v repozitáři od té doby nese zástupné ID.

Modul importuje jen standardní knihovnu a pytest. Konstanty modulu (cesty, značky funkce, regulární výrazy `_UUID` a `_UUID4`, tabulka `_APPKY` se jmény případů `_IDS`, `_SKUTECNE_ID`, značka přeskočení `_ps`, vymyšlená „tajná“ adresa `_TAJNE`, text konfigurace `_CFG_TEXT` a `_BOM`) samostatnou identitu nemají. Testy celkem: 22 případů, z toho 16 v PowerShellu (bez něj se přeskočí).

<a id="symbol-f64d46e32e302758"></a>
### `_text`

**ID:** `SYMBOL-f64d46e32e302758` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run6_id_aplikace_automaticky_2026_11_03.py:62–65`

```python
def _text(p: Path) -> str:
```

**Účel:** Přečte textový soubor v UTF-8; chybějící soubor test zastaví jako selhání, ne jako přeskočení.

**Vstupy:** `p`: cesta k souboru.

**Výstup:** Text souboru.

**Postup:** Když `p` neexistuje, zavolá `pytest.fail` se zprávou, že se test nesmí přeskočit. Jinak vrátí `read_text(encoding="utf-8")`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící soubor znamená selhání testu; jiné chyby čtení se šíří.

**Volající a návaznosti:** Pomocné funkce a testy modulu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-83209f4a373d4103"></a>
### `_kod`

**ID:** `SYMBOL-83209f4a373d4103` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run6_id_aplikace_automaticky_2026_11_03.py:68–69`

```python
def _kod(p: Path) -> str:
```

**Účel:** Vrátí jen vykonávané řádky skriptu PowerShell, aby statické testy nehledaly shodu v komentářích.

**Vstupy:** `p`: cesta ke skriptu.

**Výstup:** Text bez řádků komentáře.

**Postup:** Rozdělí text z `_text` na řádky, vynechá ty, které po odsazení začínají `#`, a zbytek spojí znakem LF.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Vynechá jen celé řádky komentáře; komentář za kódem na témže řádku a blokový komentář `<# … #>` zůstanou.

**Volající a návaznosti:** Statické testy modulu.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-2511494c292933da"></a>
### `_funkce`

**ID:** `SYMBOL-2511494c292933da` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run6_id_aplikace_automaticky_2026_11_03.py:72–76`

```python
def _funkce(p: Path) -> str:
```

**Účel:** Vyřízne ze skriptu text funkce `Vyber-IdAplikace` včetně vnořené funkce ukládání.

**Vstupy:** `p`: cesta ke skriptu sestavení widgetu nebo ciferníku.

**Výstup:** Text od řádku `function Vyber-IdAplikace {` po značku `# --- konec Vyber-IdAplikace ---` (bez značky).

**Postup:** Assert, že skript obsahuje začátek i koncovou značku; vrátí úsek mezi nimi.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Bez některé ze značek assert selže.

**Volající a návaznosti:** `test_ukladani_je_atomicke_a_overene_2026_11_03`, `test_funkce_v_obou_skriptech_stejna_vc_ukladani_2026_11_03` a `_pust`.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-0f66cadb9492d0e3"></a>
### `_zastupne`

**ID:** `SYMBOL-0f66cadb9492d0e3` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run6_id_aplikace_automaticky_2026_11_03.py:79–82`

```python
def _zastupne(skript: Path, konst: str) -> str:
```

**Účel:** Přečte ze skriptu veřejné zástupné ID aplikace hodinek.

**Vstupy:** `skript`, `konst`: jméno konstanty (`ZastupneIdWidget` nebo `ZastupneIdCifernik`).

**Výstup:** Hodnota konstanty.

**Postup:** Víceřádkovým regulárním výrazem najde řádek `$<konst> = '…'` a vrátí hodnotu v apostrofech.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Bez konstanty assert selže se zprávou o chybějícím zástupném ID.

**Volající a návaznosti:** Testy statiky i chování.

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-f628246a671f084b"></a>
### `_manifest_id`

**ID:** `SYMBOL-f628246a671f084b` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run6_id_aplikace_automaticky_2026_11_03.py:90–93`

```python
def _manifest_id(proj: Path) -> str:
```

**Účel:** Přečte ID aplikace z `manifest.xml` projektu hodinek.

**Vstupy:** `proj`: složka projektu widgetu nebo ciferníku.

**Výstup:** Hodnota atributu `id` prvku `iq:application`.

**Postup:** Regulárním výrazem najde v `manifest.xml` (UTF-8) atribut `id` prvku `<iq:application …>` a vrátí jeho hodnotu.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Bez shody assert selže.

**Volající a návaznosti:** `_priprav` (nahrazení ID v kopii manifestu).

**Čas a životní cyklus:** Synchronní, bez stavu.

<a id="symbol-962c10e5794c31dc"></a>
### `test_konstanta_zastupneho_id_a_predani_funkci_2026_11_03`

**ID:** `SYMBOL-962c10e5794c31dc` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run6_id_aplikace_automaticky_2026_11_03.py:98–108`

```python
def test_konstanta_zastupneho_id_a_predani_funkci_2026_11_03(skript, proj, klic, konst) -> None:
```

**Dekorátory:** `@pytest.mark.parametrize(("skript", "proj", "klic", "konst"), _APPKY, ids=_IDS)`

**Účel:** Hlídá konstantu veřejného zástupného ID, její předání funkci výběru ID a hlášky pro toho, kdo sestavuje.

**Vstupy:** Parametrizace `skript`, `proj`, `klic`, `konst` z `_APPKY`: widget s klíčem `GB_GARMIN_WIDGET_ID` a konstantou `ZastupneIdWidget`, ciferník s `GB_GARMIN_FACE_ID` a `ZastupneIdCifernik` (případy `widget` a `cifernik`).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zástupné ID musí mít tvar UUID. Vykonávané řádky musí končit voláním `$IdVolba = Vyber-IdAplikace … -Klic '<klíč>' -ZastupneId $<konst>`. Kód musí obsahovat hlášku o vytvořeném vlastním ID uloženém do `glucobite.config.json`, hlášku o ID převzatém z `manifest.xml` a uloženém tamtéž a varování „NEMAZAT - jinak hodinky vezmou dalsi build jako jinou aplikaci“.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, dva případy.

<a id="symbol-28eab52fbea8d856"></a>
### `test_zastupna_id_widgetu_a_ciferniku_se_lisi_2026_11_03`

**ID:** `SYMBOL-28eab52fbea8d856` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run6_id_aplikace_automaticky_2026_11_03.py:111–112`

```python
def test_zastupna_id_widgetu_a_ciferniku_se_lisi_2026_11_03() -> None:
```

**Účel:** Hlídá, že widget a ciferník nemají stejné zástupné ID.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Porovná `ZastupneIdWidget` a `ZastupneIdCifernik`; musí se lišit.

**Vedlejší účinky:** Čtení dvou souborů.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-bc4709d469857a3a"></a>
### `test_ukladani_je_atomicke_a_overene_2026_11_03`

**ID:** `SYMBOL-bc4709d469857a3a` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run6_id_aplikace_automaticky_2026_11_03.py:116–121`

```python
def test_ukladani_je_atomicke_a_overene_2026_11_03(skript: Path) -> None:
```

**Dekorátory:** `@pytest.mark.parametrize("skript", [_WIDGET, _CIFERNIK], ids=_IDS)`

**Účel:** Hlídá, že funkce výběru ID ukládá ID do konfigurace atomicky a vrací stav uložení.

**Vstupy:** Parametrizace `skript` přes widget a ciferník (případy `widget` a `cifernik`).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Text funkce musí obsahovat vnořenou funkci `Uloz-IdDoKonfigurace`, náhradu konfigurace dočasným souborem voláním `[System.IO.File]::Replace($docasny, $ConfigPath, …)` a přiřazení `$vysl.Ulozeno = $stav`. Skript musí být čisté ASCII.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola; skutečný zápis hlídají testy chování. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, dva případy.

<a id="symbol-34b53a7434dbdd54"></a>
### `test_funkce_v_obou_skriptech_stejna_vc_ukladani_2026_11_03`

**ID:** `SYMBOL-34b53a7434dbdd54` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run6_id_aplikace_automaticky_2026_11_03.py:124–125`

```python
def test_funkce_v_obou_skriptech_stejna_vc_ukladani_2026_11_03() -> None:
```

**Účel:** Hlídá, že funkce výběru ID včetně ukládání je ve skriptu widgetu a ciferníku stejná.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Porovná text funkce z obou skriptů.

**Vedlejší účinky:** Čtení dvou souborů.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-a78b2592f0dccc21"></a>
### `_powershell`

**ID:** `SYMBOL-a78b2592f0dccc21` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run6_id_aplikace_automaticky_2026_11_03.py:129–130`

```python
def _powershell() -> str | None:
```

**Účel:** Najde PowerShell na stroji, kde test běží.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta k `powershell`, jinak k `pwsh`, jinak `None`.

**Postup:** Dvakrát `shutil.which`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Podmínka přeskočení testů chování a `_pust`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-3fb0acfaa9f99986"></a>
### `_priprav`

**ID:** `SYMBOL-3fb0acfaa9f99986` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run6_id_aplikace_automaticky_2026_11_03.py:148–158`

```python
def _priprav(tmp_path: Path, proj: Path, manifest_id: str | None = None) -> Path:
```

**Účel:** Připraví kopii projektu hodinek v dočasné složce, volitelně s jiným ID v manifestu.

**Vstupy:** `tmp_path`, `proj` (zdrojová složka projektu), `manifest_id` (výchozí `None`).

**Výstup:** Cesta ke složce `proj` v `tmp_path`.

**Postup:** Vytvoří složku a zkopíruje `manifest.xml` a `monkey.jungle`. Když je `manifest_id` zadané, ověří, že původní ID je v manifestu právě jednou, a nahradí ho.

**Vedlejší účinky:** Zápis souborů do dočasné složky testu.

**Chyby a meze:** Více výskytů původního ID selže assert.

**Volající a návaznosti:** Testy chování.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-8ddf1b9e6d4d055e"></a>
### `_pust`

**ID:** `SYMBOL-8ddf1b9e6d4d055e` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run6_id_aplikace_automaticky_2026_11_03.py:161–177`

```python
def _pust(skript: Path, projekt: Path, cfg_path: Path, klic: str, zastupne: str) -> tuple[dict, str]:
```

**Účel:** Spustí v izolaci funkci výběru ID se zástupným ID a vrátí výsledek i celý výstup procesu.

**Vstupy:** `skript`, `projekt`, `cfg_path` (cesta ke konfiguraci v dočasné složce), `klic`, `zastupne`.

**Výstup:** Dvojice: slovník výsledku funkce (`Rezim`, `Chyba`, `Id`, `Ulozeno`, `Jungle` a další) a spojený standardní a chybový výstup.

**Postup:** Vedle konfigurace napíše skript `t.ps1` v ASCII s vyříznutou funkcí a voláním `Vyber-IdAplikace -ProjektDir … -ConfigPath … -Klic … -ZastupneId …`, výsledek vypíše jako řádek `JSON|`. Spustí PowerShell s `-NoProfile -NonInteractive -ExecutionPolicy Bypass -File` a limitem 90 s, ověří návratový kód 0 a vrátí rozparsovaný řádek `JSON|` spolu s výstupem.

**Vedlejší účinky:** Zápis skriptu do dočasné složky a podproces PowerShellu. Skutečnou konfiguraci, podpisový klíč ani SDK nepoužije.

**Chyby a meze:** Nenulový návratový kód selže assert; chybějící řádek `JSON|` vyhodí `StopIteration`; překročený limit `TimeoutExpired`.

**Volající a návaznosti:** Testy chování.

**Čas a životní cyklus:** Synchronní, blokuje do konce podprocesu.

<a id="symbol-d169f00282c4cade"></a>
### `_bez_docasnych`

**ID:** `SYMBOL-d169f00282c4cade` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run6_id_aplikace_automaticky_2026_11_03.py:180–181`

```python
def _bez_docasnych(slozka: Path) -> None:
```

**Účel:** Ověří, že po zápisu nezůstal dočasný soubor konfigurace.

**Vstupy:** `slozka`.

**Výstup:** Bez návratové hodnoty.

**Postup:** Ve složce nesmí být soubor odpovídající vzoru `glucobite.config.json.tmp-*`.

**Vedlejší účinky:** Čtení obsahu složky.

**Chyby a meze:** Zbylý dočasný soubor selže assert.

**Volající a návaznosti:** Testy chování s uložením.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-0efd96bd59c8949d"></a>
### `test_majitel_bez_klice_id_prevezme_a_ulozi_2026_11_03`

**ID:** `SYMBOL-0efd96bd59c8949d` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run6_id_aplikace_automaticky_2026_11_03.py:186–211`

```python
def test_majitel_bez_klice_id_prevezme_a_ulozi_2026_11_03(skript, proj, klic, konst, tmp_path) -> None:
```

**Dekorátory:** `@_ps` · `@pytest.mark.parametrize(("skript", "proj", "klic", "konst"), _APPKY, ids=_IDS)`

**Účel:** Hlídá, že repozitář se skutečným ID v manifestu ID převezme, uloží ho do konfigurace a sestavení se nezmění.

**Vstupy:** Parametrizace `skript`, `proj`, `klic`, `konst` z `_APPKY`: widget s klíčem `GB_GARMIN_WIDGET_ID` a konstantou `ZastupneIdWidget`, ciferník s `GB_GARMIN_FACE_ID` a `ZastupneIdCifernik` (případy `widget` a `cifernik`); parametr `tmp_path`. Dekorátor `_ps` test bez PowerShellu přeskočí.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Od 17. 11. 2026 nese `manifest.xml` v repozitáři zástupné ID, proto test repozitář se skutečným ID simuluje vymyšleným UUID v kopii manifestu. Konfigurace má BOM, konce řádků CRLF, odsazení čtyřmi mezerami a vymyšlenou „tajnou“ adresu serveru. Po volání musí být chyba prázdná, `Ulozeno` = „prevzato“, výchozí režim s `monkey.jungle`, `Id` = vymyšlené ID a nesmí vzniknout vlastní manifest ani jungle. Konfigurace se smí změnit jen o jeden nový řádek s klíčem za posledním klíčem (BOM, CRLF, odsazení a pořadí zůstanou), výstup funkce nesmí obsahovat tajnou hodnotu a nesmí zůstat dočasný soubor. Druhé volání už nic neukládá (`Ulozeno` prázdné), vrátí stejné ID ve výchozím režimu a konfiguraci nemění.

**Vedlejší účinky:** Dočasné soubory a podproces PowerShellu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, dva případy.

<a id="symbol-a7487360a18af409"></a>
### `test_verejne_repo_zastupne_id_vyrobi_nove_a_ulozi_2026_11_03`

**ID:** `SYMBOL-a7487360a18af409` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run6_id_aplikace_automaticky_2026_11_03.py:216–239`

```python
def test_verejne_repo_zastupne_id_vyrobi_nove_a_ulozi_2026_11_03(skript, proj, klic, konst, tmp_path) -> None:
```

**Dekorátory:** `@_ps` · `@pytest.mark.parametrize(("skript", "proj", "klic", "konst"), _APPKY, ids=_IDS)`

**Účel:** Hlídá, že veřejný repozitář se zástupným ID vytvoří nové UUID, uloží ho a při dalším sestavení použije totéž.

**Vstupy:** Parametrizace `skript`, `proj`, `klic`, `konst` z `_APPKY`: widget s klíčem `GB_GARMIN_WIDGET_ID` a konstantou `ZastupneIdWidget`, ciferník s `GB_GARMIN_FACE_ID` a `ZastupneIdCifernik` (případy `widget` a `cifernik`); parametr `tmp_path`. Dekorátor `_ps` test bez PowerShellu přeskočí.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Kopie manifestu nese zástupné ID, konfigurace je JSON se dvěma klíči. Po volání musí být chyba prázdná, `Ulozeno` = „vytvoreno“ a nové ID musí mít tvar UUID verze 4 a lišit se od zástupného. Režim je vlastní s `monkey.vlastni.jungle` a `manifest.vlastni.xml` nese nové ID. Uložená konfigurace obsahuje původní dva klíče a nový klíč jako poslední; výstup neobsahuje tajnou hodnotu a dočasný soubor nezůstal. Druhé volání nic neukládá a vrátí stejné ID ve vlastním režimu.

**Vedlejší účinky:** Dočasné soubory a podproces PowerShellu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, dva případy.

<a id="symbol-dcae6a32032a9317"></a>
### `test_prazdny_klic_se_prepise_na_svem_miste_2026_11_03`

**ID:** `SYMBOL-dcae6a32032a9317` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run6_id_aplikace_automaticky_2026_11_03.py:244–251`

```python
def test_prazdny_klic_se_prepise_na_svem_miste_2026_11_03(skript, proj, klic, konst, tmp_path) -> None:
```

**Dekorátory:** `@_ps` · `@pytest.mark.parametrize(("skript", "proj", "klic", "konst"), _APPKY, ids=_IDS)`

**Účel:** Hlídá, že prázdný klíč ID v konfiguraci se vyplní na svém místě a jiné bajty se nezmění.

**Vstupy:** Parametrizace `skript`, `proj`, `klic`, `konst` z `_APPKY`: widget s klíčem `GB_GARMIN_WIDGET_ID` a konstantou `ZastupneIdWidget`, ciferník s `GB_GARMIN_FACE_ID` a `ZastupneIdCifernik` (případy `widget` a `cifernik`); parametr `tmp_path`. Dekorátor `_ps` test bez PowerShellu přeskočí.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Konfigurace s konci řádků LF a odsazením dvěma mezerami má prázdný klíč uprostřed. Po volání musí být chyba prázdná a `Ulozeno` = „prevzato“; konfigurace se od původní smí lišit jen vyplněnou hodnotou tohoto klíče (vymyšlené ID z kopie manifestu).

**Vedlejší účinky:** Dočasné soubory a podproces PowerShellu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, dva případy.

<a id="symbol-6170273263554203"></a>
### `test_klic_se_zastupnym_id_je_stop_2026_11_03`

**ID:** `SYMBOL-6170273263554203` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run6_id_aplikace_automaticky_2026_11_03.py:256–264`

```python
def test_klic_se_zastupnym_id_je_stop_2026_11_03(skript, proj, klic, konst, tmp_path) -> None:
```

**Dekorátory:** `@_ps` · `@pytest.mark.parametrize(("skript", "proj", "klic", "konst"), _APPKY, ids=_IDS)`

**Účel:** Hlídá, že klíč konfigurace se zástupným ID sestavení zastaví.

**Vstupy:** Parametrizace `skript`, `proj`, `klic`, `konst` z `_APPKY`: widget s klíčem `GB_GARMIN_WIDGET_ID` a konstantou `ZastupneIdWidget`, ciferník s `GB_GARMIN_FACE_ID` a `ZastupneIdCifernik` (případy `widget` a `cifernik`); parametr `tmp_path`. Dekorátor `_ps` test bez PowerShellu přeskočí.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Konfigurace nese jako ID zástupné ID velkými písmeny. Chyba musí obsahovat „verejne zastupne ID“ a konfigurace musí zůstat bajtově stejná.

**Vedlejší účinky:** Dočasné soubory a podproces PowerShellu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, dva případy.

<a id="symbol-0db8f2a4e655caeb"></a>
### `test_chybejici_konfigurace_je_stop_2026_11_03`

**ID:** `SYMBOL-0db8f2a4e655caeb` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run6_id_aplikace_automaticky_2026_11_03.py:269–275`

```python
def test_chybejici_konfigurace_je_stop_2026_11_03(skript, proj, klic, konst, tmp_path) -> None:
```

**Dekorátory:** `@_ps` · `@pytest.mark.parametrize(("skript", "proj", "klic", "konst"), _APPKY, ids=_IDS)`

**Účel:** Hlídá, že bez souboru konfigurace se sestavení zastaví a konfigurace sama nevznikne.

**Vstupy:** Parametrizace `skript`, `proj`, `klic`, `konst` z `_APPKY`: widget s klíčem `GB_GARMIN_WIDGET_ID` a konstantou `ZastupneIdWidget`, ciferník s `GB_GARMIN_FACE_ID` a `ZastupneIdCifernik` (případy `widget` a `cifernik`); parametr `tmp_path`. Dekorátor `_ps` test bez PowerShellu přeskočí.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Soubor konfigurace neexistuje. Chyba musí obsahovat „chybi glucobite.config.json“, konfigurace nesmí vzniknout (widget by jinak skončil na bráně G1b) a nesmí vzniknout ani `manifest.vlastni.xml`.

**Vedlejší účinky:** Dočasné soubory a podproces PowerShellu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, dva případy.

<a id="symbol-cd1d3cf1c8dad266"></a>
### `test_konfiguraci_nejde_zapsat_je_stop_bez_nahodneho_id_2026_11_03`

**ID:** `SYMBOL-cd1d3cf1c8dad266` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run6_id_aplikace_automaticky_2026_11_03.py:280–294`

```python
def test_konfiguraci_nejde_zapsat_je_stop_bez_nahodneho_id_2026_11_03(skript, proj, klic, konst, tmp_path) -> None:
```

**Dekorátory:** `@_ps` · `@pytest.mark.parametrize(("skript", "proj", "klic", "konst"), _APPKY, ids=_IDS)`

**Účel:** Hlídá, že když ID nejde uložit, sestavení se zastaví a jednorázové náhodné ID se nepoužije.

**Vstupy:** Parametrizace `skript`, `proj`, `klic`, `konst` z `_APPKY`: widget s klíčem `GB_GARMIN_WIDGET_ID` a konstantou `ZastupneIdWidget`, ciferník s `GB_GARMIN_FACE_ID` a `ZastupneIdCifernik` (případy `widget` a `cifernik`); parametr `tmp_path`. Dekorátor `_ps` test bez PowerShellu přeskočí.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Konfiguraci nastaví jen pro čtení, zavolá funkci a v bloku `finally` zápis znovu povolí. Chyba musí obsahovat „NEULOZILO“ a „nejde zapsat“, `Ulozeno` musí být prázdné a režim výchozí. `manifest.vlastni.xml` nesmí vzniknout, konfigurace zůstane bajtově stejná a dočasný soubor nezůstane.

**Vedlejší účinky:** Dočasné soubory, změna atributu souboru v dočasné složce a podproces PowerShellu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, dva případy.

<a id="symbol-6346478018ae1cc2"></a>
### `test_divna_konfigurace_je_stop_a_zustane_netknuta_2026_11_03`

**ID:** `SYMBOL-6346478018ae1cc2` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_run6_id_aplikace_automaticky_2026_11_03.py:307–317`

```python
def test_divna_konfigurace_je_stop_a_zustane_netknuta_2026_11_03(skript, proj, klic, konst, nazev, obsah, chyba, tmp_path) -> None:
```

**Dekorátory:** `@_ps` · `@pytest.mark.parametrize(("nazev", "obsah", "chyba"), [("neplatny-json", '{"GB_CONFIG_VERSION": "1",', "neni platny JSON"), ("klic-pole", '{"GB_CONFIG_VERSION": "1", "@KLIC@": []}', "neocekavany tvar")], ids=["neplatny-json", "klic-pole"])` · `@pytest.mark.parametrize(("skript", "proj", "klic", "konst"), _APPKY, ids=_IDS)`

**Účel:** Hlídá, že neplatná nebo neočekávaně tvarovaná konfigurace sestavení zastaví a zůstane netknutá.

**Vstupy:** Dvě parametrizace: `nazev`, `obsah`, `chyba` (neplatný JSON → „neni platny JSON“, klíč ID s hodnotou pole → „neocekavany tvar“) a `skript`, `proj`, `klic`, `konst` z `_APPKY`. Celkem čtyři případy; parametr `tmp_path`. Dekorátor `_ps` test bez PowerShellu přeskočí.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Kopie projektu se připraví bez náhrady ID. Do konfigurace zapíše daný obsah (zástupný text nahradí jménem klíče). Chyba musí obsahovat očekávaný text, konfigurace musí zůstat bajtově stejná a dočasný soubor nezůstane.

**Vedlejší účinky:** Dočasné soubory a podproces PowerShellu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** pytest.

**Čas a životní cyklus:** Synchronní test, čtyři případy.
