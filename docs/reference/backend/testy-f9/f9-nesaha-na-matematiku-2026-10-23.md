# Ochrana nezměněnosti matematiky

Sedm parametrizovaných souborových otisků je ukotveno v main a12ed529 před F9. Další test hledá nepřípustné textové importy výpočtových služeb v exportéru.

[Rozcestník této reference](README.md) · [Vývojová příručka](../../../vyvoj/testy-darovani-a-historie.md)

## Původ a způsob čtení

Celý zdroj `backend/tests/test_f9_nesaha_na_matematiku_2026_10_23.py` byl přečten ve stavu SHA-256 `bf209282cf9db619c906ca9ab8350f3109c2f7c02fc11079fd49114b93d864f9`. Rozsahy a prototypy níže odpovídají tomuto snímku z 25. 10. 2026. Jediná pasivní inventura byla převzata z již úspěšného výstupu; nový parser se neopakoval. Žádný zde popsaný test ani aplikační import nebyl vykonán.

Ve zdroji je 2 vlastních definic a 2 doplňkových module deklarací. Doplňkové konstanty se nepřičítají k počtu funkcí.

Sjednocení CRLF na LF chrání obsah bez závislosti na koncích řádků. Hash nedokládá klinickou správnost. Dokumentování nic v chráněných souborech ani baselines nemění a není souhlasem přepsat otisk, aby test prošel.

## Přehled definic

- [test_chraneny_soubor_beze_zmeny_2026_10_23](#symbol-symbol-af646560711e8f63) — Specifikuje ochranu bajtů sedmi matematických zdrojů proti historické kotvě.
- [test_darovani_neimportuje_vypocty_2026_10_23](#symbol-symbol-7623d6fd45cdba94) — Specifikuje textový zákaz přímých importů matematických služeb z darování.

## Deklarace a nastavení modulu

### _BACKEND

Řádky 20–20; FIELD-F9-TEST-017. Typ: Path ke kořeni backendu.

```python
_BACKEND = Path(__file__).resolve().parents[1]
```

**Hodnota a původ:** parents[1] od příslušného souboru

**Úloha:** Čtení kódu, modelů, migrací nebo consent textu pro tuto konkrétní sadu.

**Meze:** Samostatná konstanta tohoto modulu; stejný název v jiném modulu nemá stejnou identitu.

Zdrojová module deklarace; žádná změna během dokumentování. Případné mutace v testu jsou popsané u jeho karty.

### CHRANENE

Řádky 23–31; FIELD-F9-TEST-018. Typ: dict relativní cesta→SHA-256.

```python
CHRANENE = {
    "services/bolus_calculator_service.py": "9e9ba50dcab3f853a3efd8c13e0e86c036c42df18841784f1362889239997073",
    "services/isf_service.py": "be3f220598a2b742d580de7331e019397c51fdf14fd308fc9a79af834e6d8e42",
    "services/insulin_service.py": "36462b397e8726696e32e264e92d002490bb8d095706fdaa8b78c6e9c0722626",
    "utils/insulin_types.py": "a99c7ba5a18ba71d5753a273fc8ecac6cde4d7368b833c57010558781ac0bbc4",
    "services/iob_service.py": "678a744243e9ced6973441b532ec5916848c755b8bb23e3521695df710e638c2",
    "services/iob_nabeh.py": "b462a9c81be5396c52f800f5d97bb3949882170738e524e0af58b12bde3272db",
    "services/iob_parametry.py": "b61b10109dc73776942692be5d968cbbe2dcfbd7b442ba4fa5bfeb4759b75815",
}
```

**Hodnota a původ:** Sedm přesných hashů ze stavu a12ed529

**Úloha:** Parametrizovaná ochrana bajtů po sjednocení CRLF na LF.

**Meze:** Hash měří nezměněnost, ne správnost výpočtu dávky/IOB. Není oprávnění přepsat baseline.

Zdrojová module deklarace; žádná změna během dokumentování. Případné mutace v testu jsou popsané u jeho karty.

## Jednotlivé definice

<a id="symbol-af646560711e8f63"></a>
<a id="symbol-symbol-af646560711e8f63"></a>

### test_chraneny_soubor_beze_zmeny_2026_10_23

`SYMBOL-af646560711e8f63` · řádky 35–41 · nová deterministická raw identita.

```python
def test_chraneny_soubor_beze_zmeny_2026_10_23(cesta):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.parametrize("cesta", sorted(CHRANENE))
```

**Účel:** Specifikuje ochranu bajtů sedmi matematických zdrojů proti historické kotvě.

**Vstupy a předpoklady:** Parametr cesta z CHRANENE se sedmi SHA baseline main a12ed529.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Přečte bytes, nahradí CRLF→LF a porovná SHA-256 s uloženým otiskem.

**Vedlejší účinky:** Pouze čte zdrojové soubory; otisky ani výpočty nemění.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Chybějící soubor/I/O propaguje. Shoda není důkaz klinické správnosti, chování všech závislostí ani schválení budoucí změny.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `f847156df8bec57dc524eb8862d800bbb10afa6f938b07ba29c2dda9dabda498`.

<a id="symbol-7623d6fd45cdba94"></a>
<a id="symbol-symbol-7623d6fd45cdba94"></a>

### test_darovani_neimportuje_vypocty_2026_10_23

`SYMBOL-7623d6fd45cdba94` · řádky 44–50 · nová deterministická raw identita.

```python
def test_darovani_neimportuje_vypocty_2026_10_23():
```

**Účel:** Specifikuje textový zákaz přímých importů matematických služeb z darování.

**Vstupy a předpoklady:** Čtyři zakázaná jména a všechny services/donation/*.py.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Zakazuje substring import <jméno> a <jméno> import v každém textu.

**Vedlejší účinky:** Čte zdrojové soubory, nic nepočítá.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Není úplná analýza toku dat nebo tranzitivních importů; text může reagovat i na komentář.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `bd4708582d7bf61d9f61d1b52bbaee0eee660b1dbd1889a0ebb64aac95d5f04c`.
