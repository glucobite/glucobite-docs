# Závislosti serverové brány

Sada odděluje porovnání požadavků nad falešnými dist-info, subprocess kontrolu CLI a textové kontroly shellu. Doinstalaci přes pip sama nedokládá. V požadavkových testech je 27 operátorových kombinací a pět normalizací; jeden testovací symbol proto neznamená jeden případ.

[Rozcestník této reference](README.md) · [Vývojová příručka](../../../vyvoj/testy-darovani-a-historie.md)

## Původ a způsob čtení

Celý zdroj `backend/tests/test_brana_zavislosti_2026_10_24.py` byl přečten ve stavu SHA-256 `74fdd0ab5a14be482d2b03564966c95970615553785dca71bda53a594753b559`. Rozsahy a prototypy níže odpovídají tomuto snímku z 25. 10. 2026. Jediná pasivní inventura byla převzata z již úspěšného výstupu; nový parser se neopakoval. Žádný zde popsaný test ani aplikační import nebyl vykonán.

Ve zdroji je 28 vlastních definic a 5 doplňkových module deklarací. Doplňkové konstanty se nepřičítají k počtu funkcí.

_bz načítá skutečný stdlib helper, _dist zapisuje jen do testového tmp_path. CLI by vytvořilo Python subprocess, syntaxe případně Bash subprocess. Zde nic z toho neběželo. Společný backendový conftest by i tuto sadu zasadil do session autouse databázového lifecycle.

## Přehled definic

- [_bz](#symbol-symbol-bf89a455e69dc9e4) — Načte konkrétní zdroj helperu závislostí pro testovací volání.
- [_dist](#symbol-symbol-6f5b8de46ec3b938) — Vytvoří minimální metadata vymyšlené nainstalované distribuce.
- [_nesplnene](#symbol-symbol-b5f194751c374c77) — Připraví falešné prostředí a vrátí nezajištěné požadavky.
- [test_pyrage_chybi_vrati_ho_2026_10_24](#symbol-symbol-83be1a2089b684d0) — Specifikuje detekci chybějícího nového šifrovacího balíčku.
- [test_vse_splnene_prazdne_2026_10_24](#symbol-symbol-68ddb2d4e065262c) — Specifikuje prázdný výsledek při shodě obou pinů.
- [test_jina_verze_pri_rovnosti_je_nesplnena_2026_10_24](#symbol-symbol-89063a1df251700f) — Specifikuje odmítnutí jiné verze u přesného pinu.
- [test_operatory_2026_10_24](#symbol-symbol-ef9d8b46f339b479) — Specifikuje porovnávací větve verzí na deklarovaných případech.
- [test_bez_verze_staci_ze_balik_je_2026_10_24](#symbol-symbol-5003fbcf9166ea28) — Specifikuje požadavek bez verze.
- [test_extras_se_porovnavaji_podle_zakladniho_balicku_2026_10_24](#symbol-symbol-c0da2f8846ef7126) — Specifikuje ignorování extras pro základní porovnání přítomnosti.
- [test_komentare_a_prazdne_radky_2026_10_24](#symbol-symbol-f4a54f440d8ddf48) — Specifikuje vynechání komentářů a prázdných řádků.
- [test_normalizace_jmen_2026_10_24](#symbol-symbol-33694cf3ea15f6db) — Specifikuje ekvivalenci velikosti písmen a oddělovačů názvu.
- [test_volby_radku_ignoruje_s_varovanim_2026_10_24](#symbol-symbol-bad038951cb1d253) — Specifikuje přeskočené pip volby a jejich varování.
- [test_prvni_nalez_na_ceste_vyhrava_2026_10_24](#symbol-symbol-8f899989b2309e82) — Specifikuje přednost metadata cest.
- [test_nerozpoznana_verze_je_nesplnena_2026_10_24](#symbol-symbol-5d0c6d203af95d4b) — Specifikuje fail-closed výsledek pro neporovnatelnou verzi.
- [test_marker_se_preda_pipu_beze_zmeny_2026_10_24](#symbol-symbol-396abcaadf251b4b) — Specifikuje uchování markeru u chybějícího požadavku.
- [test_skutecny_requirements_se_da_cely_rozparsovat_2026_10_24](#symbol-symbol-b11b2e1f26cde098) — Specifikuje rozpoznání skutečného seznamu běhových požadavků.
- [test_cli_vypise_nesplnene_a_vidi_pythonpath_2026_10_24](#symbol-symbol-fc19832a0bca0ae9) — Specifikuje samostatný proces CLI s vlastní metadata cestou.
- [test_cli_chybejici_soubor_je_chyba_2026_10_24](#symbol-symbol-0b2a96c94f8706cd) — Specifikuje návrat CLI při neexistujícím vstupu.
- [test_modul_nesaha_na_sit_ani_na_cizi_knihovny_2026_10_24](#symbol-symbol-05b982d43b845b1c) — Specifikuje statický allowlist importních jmen helperu.
- [_bez_komentaru](#symbol-symbol-13283af5b158edd7) — Odstraní celookomentované shell řádky pro textové testy.
- [_funkce_sh](#symbol-symbol-61b16bb1c3a714c8) — Najde vybranou shell funkci v testovaném zdroji.
- [test_brana_ma_krok_doinstalace_do_docasne_slozky_2026_10_24](#symbol-symbol-4eae73fcf0a1fca0) — Specifikuje textové pojistky instalační funkce brány.
- [test_brana_env_ma_docasnou_slozku_za_kopii_backendu_2026_10_24](#symbol-symbol-832d72f3f7c1fbf8) — Specifikuje pořadí PYTHONPATH v textu brana_env.
- [test_obe_brany_krok_volaji_po_kopii_a_pred_testy_2026_10_24.lambda#1](#symbol-symbol-c8fd9196b565cfbc) — Pojmenuje parametr podle souboru brány.
- [test_obe_brany_krok_volaji_po_kopii_a_pred_testy_2026_10_24](#symbol-symbol-3192302e88c92cde) — Specifikuje pořadí nového kroku v obou bránách.
- [test_pocet_kroku_sedi_2026_10_24](#symbol-symbol-da252ea4bba659fe) — Specifikuje deklarované počty kroků bran.
- [_bash](#symbol-symbol-a1db151c040d5566) — Vybere dostupný bash pro nepovinnou syntaktickou kontrolu.
- [test_brana_spolecne_ma_platnou_syntaxi_2026_10_24](#symbol-symbol-877048e7cd01acec) — Specifikuje syntaktickou kontrolu sdíleného shell souboru.

## Deklarace a nastavení modulu

### _KOREN

Řádky 30–30; FIELD-F9-TEST-001. Typ: Path ke kořeni repozitáře.

```python
_KOREN = Path(__file__).resolve().parents[2]
```

**Hodnota a původ:** parents[2] od testového souboru

**Úloha:** Vyhledání helperu, requirements a shell skriptů.

**Meze:** Závisí na umístění testu; není aktuální pracovní adresář.

Zdrojová module deklarace; žádná změna během dokumentování. Případné mutace v testu jsou popsané u jeho karty.

### _MODUL

Řádky 31–31; FIELD-F9-TEST-002. Typ: Path k docker/brana_zavislosti.py.

```python
_MODUL = _KOREN / "docker" / "brana_zavislosti.py"
```

**Hodnota a původ:** _KOREN / docker / brana_zavislosti.py

**Úloha:** Dynamický import a CLI subprocess v deklarovaných testech.

**Meze:** Při chybějícím helperu _bz selže; během dokumentování se neimportuje.

Zdrojová module deklarace; žádná změna během dokumentování. Případné mutace v testu jsou popsané u jeho karty.

### _SPOLECNE

Řádky 32–32; FIELD-F9-TEST-003. Typ: Path ke společnému shellu.

```python
_SPOLECNE = _KOREN / "docker" / "_brana-spolecne.sh"
```

**Hodnota a původ:** docker/_brana-spolecne.sh

**Úloha:** Textové kontroly funkcí a volitelný bash -n.

**Meze:** Textová přítomnost kroku není jeho skutečné provedení.

Zdrojová module deklarace; žádná změna během dokumentování. Případné mutace v testu jsou popsané u jeho karty.

### _FULL

Řádky 33–33; FIELD-F9-TEST-004. Typ: Path k plné serverové bráně.

```python
_FULL = _KOREN / "docker" / "run-full-gate.sh"
```

**Hodnota a původ:** docker/run-full-gate.sh

**Úloha:** Dva parametrizované testy pořadí a počtu kroků.

**Meze:** Osm kroků je očekávaná deklarace, ne nový běh.

Zdrojová module deklarace; žádná změna během dokumentování. Případné mutace v testu jsou popsané u jeho karty.

### _K2

Řádky 34–34; FIELD-F9-TEST-005. Typ: Path k izolační bráně K2.

```python
_K2 = _KOREN / "docker" / "run-k2-gate.sh"
```

**Hodnota a původ:** docker/run-k2-gate.sh

**Úloha:** Stejné kontroly jako _FULL; očekává sedm kroků.

**Meze:** K2 není plná backendová sada.

Zdrojová module deklarace; žádná změna během dokumentování. Případné mutace v testu jsou popsané u jeho karty.

## Jednotlivé definice

<a id="symbol-bf89a455e69dc9e4"></a>
<a id="symbol-symbol-bf89a455e69dc9e4"></a>

### _bz

`SYMBOL-bf89a455e69dc9e4` · řádky 37–43 · nová deterministická raw identita.

```python
def _bz():
```

**Účel:** Načte konkrétní zdroj helperu závislostí pro testovací volání.

**Vstupy a předpoklady:** Module-level _MODUL odvozený od umístění testu; implicitní filesystem a importlib.

**Výstup:** Nový modulový objekt z exec_module.

**Postup a rozhodování:** Nejprve assert existence, vytvoří spec_from_file_location, modul a ověří loader, poté provede tělo helperu.

**Vedlejší účinky:** Při skutečném běhu čte a vykoná helper Pythonu; dokumentování tento helper neimportovalo.

**Chyby a meze:** Chybějící cesta/loader vyvolá assertion; importní a I/O chyby nejsou odchyceny.

**Volající a návaznosti:** _nesplnene, test prvního nálezu a test skutečných requirements.

**Životní cyklus:** Factory načítá modul při každém volání; jde o testovací izolaci zdroje, nikoli zjištění instalovaných provozních balíků.

Otisk přesného uloženého zdrojového segmentu: `67b08c7c0a23ad313d9b078b6c3a4004b420c89358e8f26fb7bdb03d36014b54`.

<a id="symbol-6f5b8de46ec3b938"></a>
<a id="symbol-symbol-6f5b8de46ec3b938"></a>

### _dist

`SYMBOL-6f5b8de46ec3b938` · řádky 46–51 · nová deterministická raw identita.

```python
def _dist(koren: Path, jmeno: str, verze: str, adresar: str | None=None) -> None:
```

**Účel:** Vytvoří minimální metadata vymyšlené nainstalované distribuce.

**Vstupy a předpoklady:** koren Path, jmeno a verze String; adresar String nebo None pro vlastní název dist-info.

**Výstup:** None; výsledkem je soubor METADATA.

**Postup a rozhodování:** Sestaví adresář z override nebo jmeno-verze.dist-info, mkdir parents/exist_ok a zapíše Metadata-Version, Name a Version.

**Vedlejší účinky:** Při běhu zápis do testovací složky; žádná instalace pip nebo síť.

**Chyby a meze:** Chyby cesty/zápisu propagují; vstupní jméno není obecně sanitizováno.

**Volající a návaznosti:** _nesplnene a případy pořadí cesty/CLI.

**Životní cyklus:** Metadata žijí v tmp_path příslušného testu; neprokazují přítomnost importovatelného skutečného balíčku.

Otisk přesného uloženého zdrojového segmentu: `82337bf33004485b1cefbfe6628947982c7606c8dd5dbd074a257a04a25ec7d3`.

<a id="symbol-b5f194751c374c77"></a>
<a id="symbol-symbol-b5f194751c374c77"></a>

### _nesplnene

`SYMBOL-b5f194751c374c77` · řádky 54–59 · nová deterministická raw identita.

```python
def _nesplnene(tmp_path: Path, text: str, balicky: dict[str, str]) -> list[str]:
```

**Účel:** Připraví falešné prostředí a vrátí nezajištěné požadavky.

**Vstupy a předpoklady:** tmp_path, text požadavků a dict balicky jméno→verze.

**Výstup:** List String řádků z brana_zavislosti.nesplnene.

**Postup a rozhodování:** Vytvoří env, pro každý balík zavolá _dist a načte _bz; předá splitlines a jedinou explicitní metadata cestu.

**Vedlejší účinky:** Testovací soubory a import helperu při skutečném běhu; bez pip.

**Chyby a meze:** Assert/import/I/O chyby helperů nejsou přeloženy; nerozpoznaný požadavek vyhodnocuje vlastní helper.

**Volající a návaznosti:** Jednotkové testy verzí, názvů, komentářů a markerů v tomto modulu.

**Životní cyklus:** Každé volání zkouší konkrétní uložená metadata; nečte ambientní sys.path jako výchozí prostředí.

Otisk přesného uloženého zdrojového segmentu: `8facebcaf04f80389c29d6f2eddf7055817313eefa4eaf98674c517d391bc19e`.

<a id="symbol-83be1a2089b684d0"></a>
<a id="symbol-symbol-83be1a2089b684d0"></a>

### test_pyrage_chybi_vrati_ho_2026_10_24

`SYMBOL-83be1a2089b684d0` · řádky 64–66 · nová deterministická raw identita.

```python
def test_pyrage_chybi_vrati_ho_2026_10_24(tmp_path):
```

**Účel:** Specifikuje detekci chybějícího nového šifrovacího balíčku.

**Vstupy a předpoklady:** tmp_path; požadavky fastapi 0.116.2 a pyrage 1.4.0, metadata pouze FastAPI.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Po _nesplnene požaduje přesně [pyrage==1.4.0].

**Vedlejší účinky:** Vlastní tělo vytváří falešná dist-info a načítá helper.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nezkouší skutečnou importovatelnost pyrage ani celou bránu.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `857989b6d0fb9d6e723a5884f45fecd23dcfed3bbf2d2a14f175623cc9a73188`.

<a id="symbol-68ddb2d4e065262c"></a>
<a id="symbol-symbol-68ddb2d4e065262c"></a>

### test_vse_splnene_prazdne_2026_10_24

`SYMBOL-68ddb2d4e065262c` · řádky 69–71 · nová deterministická raw identita.

```python
def test_vse_splnene_prazdne_2026_10_24(tmp_path):
```

**Účel:** Specifikuje prázdný výsledek při shodě obou pinů.

**Vstupy a předpoklady:** tmp_path; oba požadavky a obě odpovídající distribuce.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Požaduje prázdný list nesplněných řádků.

**Vedlejší účinky:** Falešná metadata a načtení helperu.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Shoda metadata verze není ověření všech binárních a tranzitivních závislostí.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `7f5326691c7706d328e87a5d9a9d9c1e7e80ae2abbec5b62a95c77a44ed4be57`.

<a id="symbol-89063a1df251700f"></a>
<a id="symbol-symbol-89063a1df251700f"></a>

### test_jina_verze_pri_rovnosti_je_nesplnena_2026_10_24

`SYMBOL-89063a1df251700f` · řádky 74–75 · nová deterministická raw identita.

```python
def test_jina_verze_pri_rovnosti_je_nesplnena_2026_10_24(tmp_path):
```

**Účel:** Specifikuje odmítnutí jiné verze u přesného pinu.

**Vstupy a předpoklady:** pyrage==1.4.0 proti nainstalované testovací 1.3.0.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Očekává zachovaný řádek pyrage==1.4.0.

**Vedlejší účinky:** Vlastní tmp metadata a helper.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nedochází k instalaci nebo nahrazení skutečné verze.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `f425c1b6c2eb19c474e8bc1e22189c2c6b1afa0d84fd47f222840ebb55b893ba`.

<a id="symbol-ef9d8b46f339b479"></a>
<a id="symbol-symbol-ef9d8b46f339b479"></a>

### test_operatory_2026_10_24

`SYMBOL-ef9d8b46f339b479` · řádky 112–115 · nová deterministická raw identita.

```python
def test_operatory_2026_10_24(tmp_path, pozadavek, nainstalovano, splneno):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.parametrize(
    ("pozadavek", "nainstalovano", "splneno"),
    [
        ("cryptography>=48.0.1", "48.0.1", True),
        ("cryptography>=48.0.1", "49.0.0", True),
        ("cryptography>=48.0.1", "48.0.0", False),
        ("cryptography>=48.0.1", "48.0.1rc1", False),   # pre-release je PŘED vydáním
        ("scipy<=1.11.0", "1.11.0", True),
        ("scipy<=1.11.0", "1.11.1", False),
        ("scipy>1.11", "1.11.0", False),               # 1.11 == 1.11.0
        ("scipy>1.11", "1.11.1", True),
        ("scipy<2", "1.99", True),
        ("scipy<2", "2.0", False),
        ("x!=1.2.3", "1.2.3", False),
        ("x!=1.2.3", "1.2.4", True),
        ("x~=1.4.2", "1.4.9", True),                   # >=1.4.2, ==1.4.*
        ("x~=1.4.2", "1.5.0", False),
        ("x~=1.4.2", "1.4.1", False),
        ("x~=1.4", "1.9", True),                       # >=1.4, ==1.*
        ("x~=1.4", "2.0", False),
        ("x==1.4.*", "1.4.7", True),
        ("x==1.4.*", "1.5.0", False),
        ("x>=1.0,<2.0", "1.5", True),                  # víc specifikátorů
        ("x>=1.0,<2.0", "2.0", False),
        ("email-validator==2.1.0.post1", "2.1.0.post1", True),
        ("email-validator==2.1.0.post1", "2.1.0", False),
        ("x>=2.1.0", "2.1.0.post1", True),             # post je ZA vydáním
        ("x==1.0", "1.0.0", True),                     # nuly na konci
        ("x==1.0", "1.0+local.7", True),               # lokální část se ignoruje
        ("x>=1.0", "1.0.dev3", False),                 # dev je PŘED vydáním
    ],
)
```

**Účel:** Specifikuje porovnávací větve verzí na deklarovaných případech.

**Vstupy a předpoklady:** tmp_path, pozadavek/nainstalovano/splneno z 27 parametrů dekorátoru.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Regex vybere jméno požadavku a výsledek _nesplnene==[] musí být totožný s bool splneno; pokrývá rovnost, nerovnosti, ~=, wildcard, více podmínek, rc/post/dev/local a koncové nuly.

**Vedlejší účinky:** Falešná distribuce pro každý parametr.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nejde o úplné ověření podle PEP 440; === a všechny možné tvary zde nejsou každé samostatně otestovány.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `ea426fdf8ef1dc938a6d80e96b896d57705c4101f3234ff272108870ba8b60ee`.

<a id="symbol-5003fbcf9166ea28"></a>
<a id="symbol-symbol-5003fbcf9166ea28"></a>

### test_bez_verze_staci_ze_balik_je_2026_10_24

`SYMBOL-5003fbcf9166ea28` · řádky 118–119 · nová deterministická raw identita.

```python
def test_bez_verze_staci_ze_balik_je_2026_10_24(tmp_path):
```

**Účel:** Specifikuje požadavek bez verze.

**Vstupy a předpoklady:** tzdata existuje jako 2024.1, jméno chybi nemá metadata.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Vrací pouze chybi, zatímco libovolná přítomná tzdata verze stačí.

**Vedlejší účinky:** Tmp metadata a helper.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nedokládá načtení skutečných časových zón.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `67d7030d7754065ec15ff39c1ccfc3b6a2c1639aabec0aaff61655d595c9a503`.

<a id="symbol-c0da2f8846ef7126"></a>
<a id="symbol-symbol-c0da2f8846ef7126"></a>

### test_extras_se_porovnavaji_podle_zakladniho_balicku_2026_10_24

`SYMBOL-c0da2f8846ef7126` · řádky 124–126 · nová deterministická raw identita.

```python
def test_extras_se_porovnavaji_podle_zakladniho_balicku_2026_10_24(tmp_path):
```

**Účel:** Specifikuje ignorování extras pro základní porovnání přítomnosti.

**Vstupy a předpoklady:** uvicorn[standard] a python-jose[cryptography], pouze uvicorn metadata.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Očekává přesný chybějící python-jose řádek včetně extras.

**Vedlejší účinky:** Tmp metadata a helper.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neověřuje samostatné závislosti extras.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `2f60a6fbe9d806b075969ab1aba291fce695055231f63731e97730942a36fb49`.

<a id="symbol-f4a54f440d8ddf48"></a>
<a id="symbol-symbol-f4a54f440d8ddf48"></a>

### test_komentare_a_prazdne_radky_2026_10_24

`SYMBOL-f4a54f440d8ddf48` · řádky 129–135 · nová deterministická raw identita.

```python
def test_komentare_a_prazdne_radky_2026_10_24(tmp_path):
```

**Účel:** Specifikuje vynechání komentářů a prázdných řádků.

**Vstupy a předpoklady:** Multiline String s komentářem, whitespace a inline komentáři; přítomný FastAPI.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Zůstat má jen čistý pyrage pin bez komentáře.

**Vedlejší účinky:** Tmp metadata a helper.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nejde o parser libovolného pip requirements souboru.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `c6ce95670d97a39dce86db305b921e8ebfd49e373600cff52cd4fbbd860a31a4`.

<a id="symbol-33694cf3ea15f6db"></a>
<a id="symbol-symbol-33694cf3ea15f6db"></a>

### test_normalizace_jmen_2026_10_24

`SYMBOL-33694cf3ea15f6db` · řádky 148–150 · nová deterministická raw identita.

```python
def test_normalizace_jmen_2026_10_24(tmp_path, pozadavek, dist_jmeno):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.parametrize(
    ("pozadavek", "dist_jmeno"),
    [
        ("pyrage==1.4.0", "PyRage"),
        ("PyRage==1.4.0", "pyrage"),
        ("python_multipart==0.0.32", "python-multipart"),
        ("python-multipart==0.0.32", "python_multipart"),
        ("zope.interface==6.0", "zope-interface"),
    ],
)
```

**Účel:** Specifikuje ekvivalenci velikosti písmen a oddělovačů názvu.

**Vstupy a předpoklady:** Pět parametrů pro PyRage, python-multipart a zope.interface.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Extrahuje pin a založí metadata pod alternativním dist_jmeno; očekává [].

**Vedlejší účinky:** Tmp distribuce pro každý případ.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Pokrývá konkrétní ukázky normalizace, nikoli kolize všech možných názvů.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `f25f34b8a911f78012a9f5a6972ccb4d1efc4a2d75e27ea06807a93183646723`.

<a id="symbol-bad038951cb1d253"></a>
<a id="symbol-symbol-bad038951cb1d253"></a>

### test_volby_radku_ignoruje_s_varovanim_2026_10_24

`SYMBOL-bad038951cb1d253` · řádky 153–157 · nová deterministická raw identita.

```python
def test_volby_radku_ignoruje_s_varovanim_2026_10_24(tmp_path, capsys):
```

**Účel:** Specifikuje přeskočené pip volby a jejich varování.

**Vstupy a předpoklady:** -r, --index-url, -e a chybějící pyrage, capsys.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Výsledek má pouze pyrage; stderr musí zmínit -r a --index-url.

**Vedlejší účinky:** Tmp adresář; zachycený stderr helperu.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; -r se rekurzivně nenačítá; test nekontroluje obsah všech jednotlivých varování.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `3543ffb54d8fdc4d998b6cc3c5fa48c232a848e50b6cbf73b53f39befca2b3b4`.

<a id="symbol-8f899989b2309e82"></a>
<a id="symbol-symbol-8f899989b2309e82"></a>

### test_prvni_nalez_na_ceste_vyhrava_2026_10_24

`SYMBOL-8f899989b2309e82` · řádky 160–167 · nová deterministická raw identita.

```python
def test_prvni_nalez_na_ceste_vyhrava_2026_10_24(tmp_path):
```

**Účel:** Specifikuje přednost metadata cest.

**Vstupy a předpoklady:** Dva adresáře s pyrage 1.4.0 a 1.0.0.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Pořadí nová/stará dává [], obrácené pořadí vrátí nesplněný pin.

**Vedlejší účinky:** Dvě tmp dist-info a dynamicky načtený helper.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Jde o zvolené metadata cesty; ne o spuštění aplikačního importu.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `28099256481fadd187090cbfdf423e4418e030af4c93de2b66dc0c0d127db22c`.

<a id="symbol-5d0c6d203af95d4b"></a>
<a id="symbol-symbol-5d0c6d203af95d4b"></a>

### test_nerozpoznana_verze_je_nesplnena_2026_10_24

`SYMBOL-5d0c6d203af95d4b` · řádky 170–173 · nová deterministická raw identita.

```python
def test_nerozpoznana_verze_je_nesplnena_2026_10_24(tmp_path, capsys):
```

**Účel:** Specifikuje fail-closed výsledek pro neporovnatelnou verzi.

**Vstupy a předpoklady:** x>=1.0 proti testové neplatné verzi a capsys.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Očekává nezajištěný řádek a zmínku x na stderr.

**Vedlejší účinky:** Tmp metadata a stderr.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neznámé se nevydává za splněné, ale neprovádí se následná oprava prostředí.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `c5d3ddd7ef328551ae7f9f28f75bec1435d8209d3d9101f97040a2d13079bde7`.

<a id="symbol-396abcaadf251b4b"></a>
<a id="symbol-symbol-396abcaadf251b4b"></a>

### test_marker_se_preda_pipu_beze_zmeny_2026_10_24

`SYMBOL-396abcaadf251b4b` · řádky 176–178 · nová deterministická raw identita.

```python
def test_marker_se_preda_pipu_beze_zmeny_2026_10_24(tmp_path):
```

**Účel:** Specifikuje uchování markeru u chybějícího požadavku.

**Vstupy a předpoklady:** x==1.0 s markerem python_version>=3.8 a koncovým komentářem.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Výsledek zachová marker a odstraní komentář.

**Vedlejší účinky:** Tmp prostředí bez balíků.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Marker sám helper nevyhodnocuje; tento test nevolá pip.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `49ec4f9dcd877bfad45fb3558e4017ec08e82ae703ff7b31a5dcbdad3e7a76c7`.

<a id="symbol-b11b2e1f26cde098"></a>
<a id="symbol-symbol-b11b2e1f26cde098"></a>

### test_skutecny_requirements_se_da_cely_rozparsovat_2026_10_24

`SYMBOL-b11b2e1f26cde098` · řádky 181–188 · nová deterministická raw identita.

```python
def test_skutecny_requirements_se_da_cely_rozparsovat_2026_10_24(capsys):
```

**Účel:** Specifikuje rozpoznání skutečného seznamu běhových požadavků.

**Vstupy a předpoklady:** Zdrojový backend/requirements.txt, prázdné explicitní cesty a capsys.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Musí chybět pyrage pin, vrátit se alespoň 26 řádků a stderr být prázdný.

**Vedlejší účinky:** Čte zdrojový requirements, bez instalace.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neověřuje dostupnost balíků na síti ani výsledek instalace.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `0feffa589a943b5ddf62bc6d26b318e9d30e62edb88185eb84193456eb20388f`.

<a id="symbol-fc19832a0bca0ae9"></a>
<a id="symbol-symbol-fc19832a0bca0ae9"></a>

### test_cli_vypise_nesplnene_a_vidi_pythonpath_2026_10_24

`SYMBOL-fc19832a0bca0ae9` · řádky 193–204 · nová deterministická raw identita.

```python
def test_cli_vypise_nesplnene_a_vidi_pythonpath_2026_10_24(tmp_path):
```

**Účel:** Specifikuje samostatný proces CLI s vlastní metadata cestou.

**Vstupy a předpoklady:** Tmp requirements a jedna falešná distribuce; kopie prostředí s nahrazeným PYTHONPATH.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** subprocess.run spustí sys.executable/helper/requirements s timeout=60; požaduje exit 0 a přesně druhý chybějící pin na stdout.

**Vedlejší účinky:** Při skutečném testu vytváří soubory a spouští Python proces.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; OSError/TimeoutExpired propagují; tento test nedokládá kompletní hermetičnost děděného prostředí.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `c2ec7e5539f339ce190d9a166e5f9468d056bfdfd3edc257e90ae462eb33bed4`.

<a id="symbol-0b2a96c94f8706cd"></a>
<a id="symbol-symbol-0b2a96c94f8706cd"></a>

### test_cli_chybejici_soubor_je_chyba_2026_10_24

`SYMBOL-0b2a96c94f8706cd` · řádky 207–210 · nová deterministická raw identita.

```python
def test_cli_chybejici_soubor_je_chyba_2026_10_24(tmp_path):
```

**Účel:** Specifikuje návrat CLI při neexistujícím vstupu.

**Vstupy a předpoklady:** Tmp neexistující neni.txt.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Spustí Python -I s helperem a vyžaduje návrat 2.

**Vedlejší účinky:** Při běhu podproces s timeout=60.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Test nekontroluje celý chybový text; neočekávaná chyba procesu může propagovat.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `13620a9cfb1f4daaed2a511c9b81139dc7fc280f0db8adb8fa9d3868cd1b00da`.

<a id="symbol-05b982d43b845b1c"></a>
<a id="symbol-symbol-05b982d43b845b1c"></a>

### test_modul_nesaha_na_sit_ani_na_cizi_knihovny_2026_10_24

`SYMBOL-05b982d43b845b1c` · řádky 213–218 · nová deterministická raw identita.

```python
def test_modul_nesaha_na_sit_ani_na_cizi_knihovny_2026_10_24():
```

**Účel:** Specifikuje statický allowlist importních jmen helperu.

**Vstupy a předpoklady:** Text souboru _MODUL.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Regex import/from na začátcích řádků vytvoří set a porovná jej s devíti povolenými stdlib jmény.

**Vedlejší účinky:** Vlastní tělo pouze čte zdroj.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Není to analýza všech dynamických importů, síťových účinků ani vykonaných volání.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `335e7e1cf8c61dab0ff574b5306b0fcb20cb32e2ff62fad61d7a80b67157cb53`.

<a id="symbol-13283af5b158edd7"></a>
<a id="symbol-symbol-13283af5b158edd7"></a>

### _bez_komentaru

`SYMBOL-13283af5b158edd7` · řádky 223–224 · nová deterministická raw identita.

```python
def _bez_komentaru(kod: str) -> str:
```

**Účel:** Odstraní celookomentované shell řádky pro textové testy.

**Vstupy a předpoklady:** String kod.

**Výstup:** String spojený newline.

**Postup a rozhodování:** Ponechá řádky, jejichž lstrip nezačíná #.

**Vedlejší účinky:** Pouze nová hodnota v paměti.

**Chyby a meze:** Nefiltruje inline komentáře a nezná syntaxi řetězců/heredoců shellu.

**Volající a návaznosti:** _funkce_sh a test pořadí kroků.

**Životní cyklus:** Synchronní textová transformace bez vykonání shellu.

Otisk přesného uloženého zdrojového segmentu: `1cf6e9b31fb4da5f56a0d60c398fd90a4b89b5d5830a867b1ebb629430097b87`.

<a id="symbol-61b16bb1c3a714c8"></a>
<a id="symbol-symbol-61b16bb1c3a714c8"></a>

### _funkce_sh

`SYMBOL-61b16bb1c3a714c8` · řádky 227–231 · nová deterministická raw identita.

```python
def _funkce_sh(kod: str, jmeno: str) -> str:
```

**Účel:** Najde vybranou shell funkci v testovaném zdroji.

**Vstupy a předpoklady:** kod String a jmeno String.

**Výstup:** Text shodného bloku bez celookomentovaných řádků.

**Postup a rozhodování:** Regex kotví jmeno() { a první samostatnou závorku }; poté _bez_komentaru.

**Vedlejší účinky:** Jen paměťové čtení dodaného textu.

**Chyby a meze:** Assert při chybějící shodě; není plný parser vnořeného shell těla.

**Volající a návaznosti:** Test instalace běhových závislostí a test brana_env.

**Životní cyklus:** Na jednom snímku shell zdroje; změna formátování může změnit výsledek bez změny významu programu.

Otisk přesného uloženého zdrojového segmentu: `764b138941ce8f5a0d7dcd589f4979c92ef4154e9d0b12f9a86a89578fa1829f`.

<a id="symbol-4eae73fcf0a1fca0"></a>
<a id="symbol-symbol-4eae73fcf0a1fca0"></a>

### test_brana_ma_krok_doinstalace_do_docasne_slozky_2026_10_24

`SYMBOL-4eae73fcf0a1fca0` · řádky 234–244 · nová deterministická raw identita.

```python
def test_brana_ma_krok_doinstalace_do_docasne_slozky_2026_10_24():
```

**Účel:** Specifikuje textové pojistky instalační funkce brány.

**Vstupy a předpoklady:** Text _SPOLECNE a _funkce_sh.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Vyžaduje helper/requirements, --target/--no-deps/--no-cache-dir a tmp název; zakáže --break-system-packages v této funkci; dvě zmínky helperu, exit 2 a úspěšnou zprávu.

**Vedlejší účinky:** Čte shell text, žádný Docker/pip.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Výskyty textů neprokazují vykonání všech větví; zákaz se týká této funkce, nikoli instalace requirements-dev jinde.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `24ef35788d5178da9aa4b52bbb197a9904be5e3b9c47e07f1c34d009e3c4646d`.

<a id="symbol-832d72f3f7c1fbf8"></a>
<a id="symbol-symbol-832d72f3f7c1fbf8"></a>

### test_brana_env_ma_docasnou_slozku_za_kopii_backendu_2026_10_24

`SYMBOL-832d72f3f7c1fbf8` · řádky 247–250 · nová deterministická raw identita.

```python
def test_brana_env_ma_docasnou_slozku_za_kopii_backendu_2026_10_24():
```

**Účel:** Specifikuje pořadí PYTHONPATH v textu brana_env.

**Vstupy a předpoklady:** Text sdíleného shell souboru.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Po extrakci funkce vyžaduje doslovné PYTHONPATH=$SRCB:$SRC/.brana-zavislosti.

**Vedlejší účinky:** Jen čtení shell zdroje.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nevyhodnocuje skutečné proměnné prostředí nebo importní cesty procesu.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `8bc8b62ccf2d71f5bd9fd541ec0f98d6d4db34b0c94113dac7608254a3a84bfa`.

<a id="symbol-c8fd9196b565cfbc"></a>
<a id="symbol-symbol-c8fd9196b565cfbc"></a>

### test_obe_brany_krok_volaji_po_kopii_a_pred_testy_2026_10_24.lambda#1

`SYMBOL-c8fd9196b565cfbc` · řádky 253–253 · nová deterministická raw identita.

```python
lambda p:
```

**Účel:** Pojmenuje parametr podle souboru brány.

**Vstupy a předpoklady:** Path p z dvojice _FULL/_K2.

**Výstup:** String p.name.

**Postup a rozhodování:** Přečte vlastnost name pro pytest ids.

**Vedlejší účinky:** Žádný vlastní zápis ani spuštění souboru.

**Chyby a meze:** Jiný objekt bez name by vyvolal AttributeError; zde deklarovány Path.

**Volající a návaznosti:** Pytest parametrizace test_obe_brany_krok_volaji_po_kopii_a_pred_testy.

**Životní cyklus:** Stabilní role gate_script_parameter_label; uplatní se při parametrizaci, nikoli jako testovaná produktová funkce.

Otisk přesného uloženého zdrojového segmentu: `c30962e18273128e0a3dc3b21dc01dd5e211255bf3b962209253134adaa4de7c`.

<a id="symbol-3192302e88c92cde"></a>
<a id="symbol-symbol-3192302e88c92cde"></a>

### test_obe_brany_krok_volaji_po_kopii_a_pred_testy_2026_10_24

`SYMBOL-3192302e88c92cde` · řádky 254–258 · nová deterministická raw identita.

```python
def test_obe_brany_krok_volaji_po_kopii_a_pred_testy_2026_10_24(skript: Path):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.parametrize("skript", [_FULL, _K2], ids=lambda p: p.name)
```

**Účel:** Specifikuje pořadí nového kroku v obou bránách.

**Vstupy a předpoklady:** Parametr skript je Path full nebo K2; dekorátor má ID z názvu.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Odstraní celookomentované řádky; vyžaduje instalační volání mezi prvním brana_zkopiruj_repo newline a prvním python -m pytest.

**Vedlejší účinky:** Pouze čtení dvou shell souborů.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Textové indexy nemodelují skutečné shell větvení nebo výsledek příkazu.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `dab4bd82ca3cf864b988ca39e6232312bb143e2ddec0a4525bc448532665a8dd`.

<a id="symbol-da252ea4bba659fe"></a>
<a id="symbol-symbol-da252ea4bba659fe"></a>

### test_pocet_kroku_sedi_2026_10_24

`SYMBOL-da252ea4bba659fe` · řádky 262–263 · nová deterministická raw identita.

```python
def test_pocet_kroku_sedi_2026_10_24(skript: Path, kroku: int):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.parametrize(("skript", "kroku"), [(_FULL, 8), (_K2, 7)], ids=["full", "k2"])
```

**Účel:** Specifikuje deklarované počty kroků bran.

**Vstupy a předpoklady:** Dva parametry: full/8 a K2/7.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Hledá doslovný řádek _BRANA_KROKU=\<kroku> newline.

**Vedlejší účinky:** Pouze čtení shell textu.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neodvozuje dynamický počet všech volání krok().

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `531c37517e8af57876a8b6b9602feccbdbbfd45653167ca4c072ed0e59c2ff4d`.

<a id="symbol-a1db151c040d5566"></a>
<a id="symbol-symbol-a1db151c040d5566"></a>

### _bash

`SYMBOL-a1db151c040d5566` · řádky 266–272 · nová deterministická raw identita.

```python
def _bash() -> str | None:
```

**Účel:** Vybere dostupný bash pro nepovinnou syntaktickou kontrolu.

**Vstupy a předpoklady:** Existence pevné Git bash cesty a výsledek shutil.which.

**Výstup:** String cesty prvního existujícího kandidáta, jinak None.

**Postup a rozhodování:** Projde preferovanou Git cestu a poté ambientní which bash; vrátí první Path.exists.

**Vedlejší účinky:** Čte metadata filesystemu/PATH, bash sám nespustí.

**Chyby a meze:** Komentář doporučuje ne-WSL, ale fallback výslovně nefiltruje System32/WSL ani neověřuje spustitelnost.

**Volající a návaznosti:** Dekorátor skipif a test shell syntaxe.

**Životní cyklus:** Dekorátor volá při sběru testů; tělo testu hledá znovu a může získat později jiný stav.

Otisk přesného uloženého zdrojového segmentu: `f9437163f435ac4754ae2cefaad13f9e9ad2a413ceda0fcc39c65264e8052787`.

<a id="symbol-877048e7cd01acec"></a>
<a id="symbol-symbol-877048e7cd01acec"></a>

### test_brana_spolecne_ma_platnou_syntaxi_2026_10_24

`SYMBOL-877048e7cd01acec` · řádky 276–279 · nová deterministická raw identita.

```python
def test_brana_spolecne_ma_platnou_syntaxi_2026_10_24():
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.skipif(_bash() is None, reason="bash na stroji není")
```

Značky z komentářů kódu jsou v citacích vynechané.

**Účel:** Specifikuje syntaktickou kontrolu sdíleného shell souboru.

**Vstupy a předpoklady:** Dostupný _bash a cesta _SPOLECNE; skipif při nenalezení.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Spustí bash -n s timeout=60 a požaduje exit 0, stderr připojí k assertion.

**Vedlejší účinky:** Při skutečném testu spouští bash podproces; -n neprovede běžné shell tělo.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nenalezený bash znamená skip, nikoli provedené ověření syntaxe; timeout/procesové chyby propagují.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `decfe3d9f68d0fb62497aec68fb2f0d41b2ad7eb947b11ee8a1fe02e240833ce`.
