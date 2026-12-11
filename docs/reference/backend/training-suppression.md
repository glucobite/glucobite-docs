# Potlačení tréninku a výmaz evidovaných artefaktů

[Reference](../README.md) · [Výklad výmazu a deníku](../../technika/denik-odvolani.md) · [Obnova](../../provoz/obnova.md)

Úplný významový přezkum uvedených modulů. Dokumentační ověření má 87 izolovaných kontrol: původní těla a skutečné syntetické soubory, databázové a provozní závislosti jsou výslovné náhrady. CLI main je pouze staticky přezkoumán.

## Modul `backend/services/training_suppression.py`

<a id="symbol-8d6a1ed4cd62af63"></a>
### `suppress_subject`

**ID:** `SYMBOL-8d6a1ed4cd62af63` · **Umístění:** `backend/services/training_suppression.py:36`

```python
suppress_subject(db: AsyncSession, subject_id: str, reason: str='consent_revoked') -> TrainingSuppression
```

Zapíše potlačení pseudonymního subjektu pro další výzkumné datové sady. Podle subject_id načte jeden řádek; nový vytvoří s důvodem consent_revoked nebo předaným reason, existujícímu zruší superseded, vymaže čas nahrazení, změní důvod a updated_at.

**Vstupy, výsledek, účinky a meze:** Po flush zapíše audit training.suppressed bez user_id a log, vrátí ORM řádek; necommituje. Výjimky dotazu, flush i auditu se šíří. Opakování drží jeden řádek, ale znovu audituje; souběžné první vložení spoléhá na jedinečný index, není zde upsert se zámkem. Volá revoke tréninku, hard_delete a přehrání deníku.

**Souvislosti:** [Deník a potlačení](../../technika/denik-odvolani.md) spojují tyto funkce s odvoláním souhlasu, výmazem účtu, exportem datasetu a následným úklidem. Úplné SQL transakce, souběh, skutečná obnova a provozní převzetí nejsou izolovanými kontrolami prokázané.

<a id="symbol-b9ef7abed22414ec"></a>
### `supersede_suppression`

**ID:** `SYMBOL-b9ef7abed22414ec` · **Umístění:** `backend/services/training_suppression.py:68`

```python
supersede_suppression(db: AsyncSession, subject_id: str) -> bool
```

Výslovné nové udělení souhlasu ruší účinnost existujícího potlačení: nastaví superseded=True a aktuální aware UTC superseded_at. Chybějící nebo už nahrazený řádek vrací False bez zápisu.

**Vstupy, výsledek, účinky a meze:** Při změně provede flush, audit training.suppression_superseded a log, vrátí True; commit patří volajícímu ConsentService.grant. Samo nezmění souhlas ani neobnoví smazaný soubor. Chyby se šíří. Přehrávač deníku tuto funkci při pozdějším regrantu nevolá.

**Souvislosti:** [Deník a potlačení](../../technika/denik-odvolani.md) spojují tyto funkce s odvoláním souhlasu, výmazem účtu, exportem datasetu a následným úklidem. Úplné SQL transakce, souběh, skutečná obnova a provozní převzetí nejsou izolovanými kontrolami prokázané.

<a id="symbol-c36e80c150f484a2"></a>
### `active_suppressed_subject_ids`

**ID:** `SYMBOL-c36e80c150f484a2` · **Umístění:** `backend/services/training_suppression.py:94`

```python
active_suppressed_subject_ids(db: AsyncSession) -> set[str]
```

Načte subject_id všech řádků se superseded IS FALSE a vrátí množinu textových pseudonymů bez duplicit.

**Vstupy, výsledek, účinky a meze:** Pouze SELECT bez zápisu, bez časové nebo důvodové filtrace. Prázdná množina je platný výsledek, chyba DB se šíří. Druhá brána build_deid_dataset a výběr artefaktů pro opakovaný výmaz.

**Souvislosti:** [Deník a potlačení](../../technika/denik-odvolani.md) spojují tyto funkce s odvoláním souhlasu, výmazem účtu, exportem datasetu a následným úklidem. Úplné SQL transakce, souběh, skutečná obnova a provozní převzetí nejsou izolovanými kontrolami prokázané.

<a id="symbol-73ad1ff8c44302c1"></a>
### `register_artifact`

**ID:** `SYMBOL-73ad1ff8c44302c1` · **Umístění:** `backend/services/training_suppression.py:108`

```python
register_artifact(db: AsyncSession, artifact_id: str, path: str, subject_ids: Iterable[str], row_count: int=0) -> DatasetArtifact
```

Zaeviduje dokončený datasetový soubor: artifact_id, path, materializovaný seznam subject_ids a row_count, výchozí 0. Vrací nový DatasetArtifact po add/flush.

**Vstupy, výsledek, účinky a meze:** Necommituje a nevytváří vlastní audit. Nekontroluje existenci/obsah/cestu souboru, unikátnost pseudonymů ani nezápornost počtu. Počet znamená to, co předá volající; exportní CLI sem dává počet subjektů, nikoli součet datových řádků. Absolutní cestu zajišťuje toto CLI, ne helper.

**Souvislosti:** [Deník a potlačení](../../technika/denik-odvolani.md) spojují tyto funkce s odvoláním souhlasu, výmazem účtu, exportem datasetu a následným úklidem. Úplné SQL transakce, souběh, skutečná obnova a provozní převzetí nejsou izolovanými kontrolami prokázané.

<a id="symbol-8a1619d7c24d68f9"></a>
### `_smaz_soubor_artefaktu`

**ID:** `SYMBOL-8a1619d7c24d68f9` · **Umístění:** `backend/services/training_suppression.py:128`

```python
_smaz_soubor_artefaktu(path: Optional[str]) -> bool
```

Synchronně odstraní jedinou předanou cestu přes os.remove. True vrací po úspěchu, při FileNotFoundError i při chybějící/prázdné cestě.

**Vstupy, výsledek, účinky a meze:** Ostatní OSError loguje a vrátí False; jiné výjimky nejsou zachyceny. Neprovádí rekurzivní mazání ani omezení kořene, důvěřuje internímu registru. Prázdná cesta je považována za nic k mazání; adresář obvykle skončí OSError. Volá _purge_rows.

**Souvislosti:** [Deník a potlačení](../../technika/denik-odvolani.md) spojují tyto funkce s odvoláním souhlasu, výmazem účtu, exportem datasetu a následným úklidem. Úplné SQL transakce, souběh, skutečná obnova a provozní převzetí nejsou izolovanými kontrolami prokázané.

<a id="symbol-aa7178cd3f3b1062"></a>
### `_purge_rows`

**ID:** `SYMBOL-aa7178cd3f3b1062` · **Umístění:** `backend/services/training_suppression.py:150`

```python
_purge_rows(db: AsyncSession, rows, subject_id: Optional[str]) -> tuple[int, int]
```

Projde předané artefakty a u každého zkusí odstranit celý soubor. Jediné UTC now ze začátku přiřadí do deleted_at pouze při úspěchu helperu; vrací dvojici počet potvrzených a počet selhání.

**Vstupy, výsledek, účinky a meze:** Počítá řádky artefaktů, včetně již chybějících souborů, nikoli nově odstraněné bajty. Při neprázdném výsledku flush a audit s oběma počty; selhání má error log. Necommituje. Při následné chybě auditu/commitu již odstraněný soubor nevrátí; ve smyčce není souborový koš ani transakce.

**Souvislosti:** [Deník a potlačení](../../technika/denik-odvolani.md) spojují tyto funkce s odvoláním souhlasu, výmazem účtu, exportem datasetu a následným úklidem. Úplné SQL transakce, souběh, skutečná obnova a provozní převzetí nejsou izolovanými kontrolami prokázané.

<a id="symbol-a04c6336af1a11ed"></a>
### `purge_artifacts_for_subject`

**ID:** `SYMBOL-a04c6336af1a11ed` · **Umístění:** `backend/services/training_suppression.py:184`

```python
purge_artifacts_for_subject(db: AsyncSession, subject_id: str) -> int
```

Vybere všechny dosud neoznačené artefakty (deleted_at IS NULL), potom v Pythonu ponechá ty, jejichž subject_ids obsahují zadaný pseudonym. Deleguje _purge_rows a vrací jen počet potvrzených.

**Vstupy, výsledek, účinky a meze:** Pokud soubor obsahuje více subjektů, smaže se celý. subject_ids=None je prázdný seznam. Počet selhání není návratovou hodnotou, je v auditu/logu; neoznačené řádky zůstávají pro další pokus. Bez commitu, chyby DB/auditu se šíří. Volá odvolání souhlasu a výmaz účtu.

**Souvislosti:** [Deník a potlačení](../../technika/denik-odvolani.md) spojují tyto funkce s odvoláním souhlasu, výmazem účtu, exportem datasetu a následným úklidem. Úplné SQL transakce, souběh, skutečná obnova a provozní převzetí nejsou izolovanými kontrolami prokázané.

<a id="symbol-f63e393dab6d476b"></a>
### `opakuj_nedokonceny_vymaz`

**ID:** `SYMBOL-f63e393dab6d476b` · **Umístění:** `backend/services/training_suppression.py:201`

```python
opakuj_nedokonceny_vymaz(db: AsyncSession) -> dict
```

Načte aktivní potlačení, pak živé artefakty a vybere průnik jejich pseudonymů. Bez potlačení nebo cílových řádků vrací purged=0, failed=0; jinak deleguje _purge_rows s subject_id=None.

**Vstupy, výsledek, účinky a meze:** Vrací oba počty; necommituje. Volají úklidová úloha a některé průchody deníku. Nulový výsledek neprokazuje, že mimo registr nejsou další kopie. Přehrávač tuto funkci zavolá jen při nově plánovaném potlačení, nikoli automaticky při každém spuštění.

**Souvislosti:** [Deník a potlačení](../../technika/denik-odvolani.md) spojují tyto funkce s odvoláním souhlasu, výmazem účtu, exportem datasetu a následným úklidem. Úplné SQL transakce, souběh, skutečná obnova a provozní převzetí nejsou izolovanými kontrolami prokázané.

