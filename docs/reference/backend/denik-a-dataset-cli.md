# Provozní CLI deníku a datasetových souborů

[Reference](../README.md) · [Výklad výmazu a deníku](../../technika/denik-odvolani.md) · [Obnova](../../provoz/obnova.md)

Úplný významový přezkum uvedených modulů. Dokumentační ověření má 87 izolovaných kontrol: původní těla a skutečné syntetické soubory, databázové a provozní závislosti jsou výslovné náhrady. CLI main je pouze staticky přezkoumán.

## Modul `backend/scripts/prehraj_denik_odvolani.py`

<a id="symbol-96b290e6fdf1ab9d"></a>
### `_zaloha`

**ID:** `SYMBOL-96b290e6fdf1ab9d` · **Umístění:** `backend/scripts/prehraj_denik_odvolani.py:69`

```python
_zaloha(db) -> list[str]
```

Pro šest předem vyjmenovaných tabulek vytvoří kopie s UTC razítkem na sekundy. training_suppressions kopíruje celou; users a čtyři tabulky připojení jen ID a příznak aktivity (u připojení také vlastníka).

**Vstupy, výsledek, účinky a meze:** Provádí CREATE TABLE AS SELECT a vlastní commit, vrací vytvořená jména. Není to úplná záloha účtu ani tokenů/auditu/artefaktových souborů. Bez IF NOT EXISTS: souběh nebo opakování ve stejné sekundě může kolidovat. Chyby se šíří. Test použil jen nosič SQL příkazů, žádné skutečné tabulky nevytvářel.

**Souvislosti:** [Deník a potlačení](../../technika/denik-odvolani.md) spojují tyto funkce s odvoláním souhlasu, výmazem účtu, exportem datasetu a následným úklidem. Úplné SQL transakce, souběh, skutečná obnova a provozní převzetí nejsou izolovanými kontrolami prokázané.

<a id="symbol-f1fd9f4711d44cb0"></a>
### `_run`

**ID:** `SYMBOL-f1fd9f4711d44cb0` · **Umístění:** `backend/scripts/prehraj_denik_odvolani.py:80`

```python
_run(args: argparse.Namespace) -> int
```

Zvolí explicitní deník nebo výchozí cestu, neexistující ohlásí a vrátí 2 před session. V session případně zavolá _zaloha a potom prehrat_denik; vytiskne souhrn a upozornění na vadné řádky, nová ID, jiná odvolání a blokované účty.

**Vstupy, výsledek, účinky a meze:** Za běžný průchod vrací 0 i s vadnými řádky. --zaloha může zapsat tabulky i při ostre=False; koncová věta NANEČISTO — nic se nezapsalo proto nepopisuje tuto kombinaci přesně. Chyby přehrání se šíří. Výstup obsahuje pseudonymy/ID a je interním provozním podkladem.

**Souvislosti:** [Deník a potlačení](../../technika/denik-odvolani.md) spojují tyto funkce s odvoláním souhlasu, výmazem účtu, exportem datasetu a následným úklidem. Úplné SQL transakce, souběh, skutečná obnova a provozní převzetí nejsou izolovanými kontrolami prokázané.

<a id="symbol-ec3e7f50a37be02b"></a>
### `main`

**ID:** `SYMBOL-ec3e7f50a37be02b` · **Umístění:** `backend/scripts/prehraj_denik_odvolani.py:121`

```python
main() -> None
```

Parsuje --denik, --zaloha a --ostre. Kombinaci ostre bez zaloha odmítne přes sys.exit(2); jinak asyncio.run(_run(args)) a výstupní kód předá sys.exit.

**Vstupy, výsledek, účinky a meze:** Spuštění modulu má navíc import všech ORM modelů a databázového prostředí. V dokumentačním testu byl celý main přečten, ale nebyl spuštěn: vykonané byly původní _run/_zaloha s explicitním kontextem session. Skutečnou opravu instance ani obnovu dokumentace neprovedla.

**Souvislosti:** [Deník a potlačení](../../technika/denik-odvolani.md) spojují tyto funkce s odvoláním souhlasu, výmazem účtu, exportem datasetu a následným úklidem. Úplné SQL transakce, souběh, skutečná obnova a provozní převzetí nejsou izolovanými kontrolami prokázané.

## Modul `backend/scripts/export_deid_dataset.py`

<a id="symbol-ed0483d10bf29112"></a>
### `_run`

**ID:** `SYMBOL-ed0483d10bf29112` · **Umístění:** `backend/scripts/export_deid_dataset.py:23`

```python
_run(apply: bool, out: str) -> None
```

V session získá build_deid_dataset a počty. Bez apply nevytvoří soubor ani necommitne. S apply nejprve zapíše JSON do out, potom registruje UUID artefaktu s absolutní cestou, pseudonymy ze subjects a row_count=counts.subjects, nakonec commitne.

**Vstupy, výsledek, účinky a meze:** Po uzavření session tiskne souhrn subjektů/CGM/inzulinu/jídel a režim. Běžné open w může přepsat existující výstup; neexistuje atomický rename ani kompenzace souboru při chybě registrace/commitu. V syntetickém běhu soubor po vložené chybě commitu skutečně zůstal. Builder byl explicitní náhradou, tento test neověřuje výběr kohorty ani zákonnost použití dat.

**Souvislosti:** [Deník a potlačení](../../technika/denik-odvolani.md) spojují tyto funkce s odvoláním souhlasu, výmazem účtu, exportem datasetu a následným úklidem. Úplné SQL transakce, souběh, skutečná obnova a provozní převzetí nejsou izolovanými kontrolami prokázané.

<a id="symbol-b6a8314a6d5e6113"></a>
### `main`

**ID:** `SYMBOL-b6a8314a6d5e6113` · **Umístění:** `backend/scripts/export_deid_dataset.py:50`

```python
main() -> None
```

Parsuje příznak --apply a --out s výchozím deid_dataset.json a spustí _run přes asyncio.run. Bez apply je výchozí režim bez zápisu exportu.

**Vstupy, výsledek, účinky a meze:** Staticky přečtený vstup CLI; při této dokumentaci nebyl spuštěn nad databází. Skutečné načítání prostředí, souhlasy a tvorba datasetu patří samostatnému průchodu deid_dataset.

**Souvislosti:** [Deník a potlačení](../../technika/denik-odvolani.md) spojují tyto funkce s odvoláním souhlasu, výmazem účtu, exportem datasetu a následným úklidem. Úplné SQL transakce, souběh, skutečná obnova a provozní převzetí nejsou izolovanými kontrolami prokázané.

