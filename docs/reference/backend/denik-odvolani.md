# Deník odvolání a odvozování pseudonymů

[Reference](../README.md) · [Výklad výmazu a deníku](../../technika/denik-odvolani.md) · [Obnova](../../provoz/obnova.md)

Úplný významový přezkum uvedených modulů. Dokumentační ověření má 87 izolovaných kontrol: původní těla a skutečné syntetické soubory, databázové a provozní závislosti jsou výslovné náhrady. CLI main je pouze staticky přezkoumán.

## Modul `backend/services/erasure_ledger.py`

<a id="symbol-68c68a10ded86984"></a>
### `cesta_deniku`

**ID:** `SYMBOL-68c68a10ded86984` · **Umístění:** `backend/services/erasure_ledger.py:60`

```python
cesta_deniku() -> Path
```

Odvodí Path(settings.upload_dir).parent / erasure_ledger.jsonl. Deník je sourozenec uploadů, takže není součástí mazání osobního adresáře ani přepisu samotného uploadového archivu.

**Vstupy, výsledek, účinky a meze:** Pouze výpočet cesty bez I/O. Nevytváří vlastní konfigurační přepínač a cestu nezískává z uživatelského HTTP vstupu. Změna upload_dir může změnit umístění deníku; relativní nastavení zůstává relativní.

**Souvislosti:** [Deník a potlačení](../../technika/denik-odvolani.md) spojují tyto funkce s odvoláním souhlasu, výmazem účtu, exportem datasetu a následným úklidem. Úplné SQL transakce, souběh, skutečná obnova a provozní převzetí nejsou izolovanými kontrolami prokázané.

<a id="symbol-8b22a16085e86910"></a>
### `_cas_iso`

**ID:** `SYMBOL-8b22a16085e86910` · **Umístění:** `backend/services/erasure_ledger.py:73`

```python
_cas_iso(cas: Optional[datetime]) -> str
```

Volitelný datetime převede na ISO text v UTC; None nahradí aktuálním UTC. Naivní datetime vyloží jako UTC, nikoli jako místní čas.

**Vstupy, výsledek, účinky a meze:** Bez zápisu; chybný typ/čas může vyvolat výjimku. Volá zapis_udalost ještě před svým try blokem. Ověřena konverze offsetu, naivní čas a skutečnost, že nepovolený typ nevede k False, ale k chybě.

**Souvislosti:** [Deník a potlačení](../../technika/denik-odvolani.md) spojují tyto funkce s odvoláním souhlasu, výmazem účtu, exportem datasetu a následným úklidem. Úplné SQL transakce, souběh, skutečná obnova a provozní převzetí nejsou izolovanými kontrolami prokázané.

<a id="symbol-0849c1b7ada7b42c"></a>
### `zapis_udalost`

**ID:** `SYMBOL-0849c1b7ada7b42c` · **Umístění:** `backend/services/erasure_ledger.py:80`

```python
zapis_udalost(subject_id: str, duvod: str, *, ucel: Optional[str]=None, cas: Optional[datetime]=None) -> bool
```

Zkonstruuje JSON řádek v=1, at, subject_id, reason, purpose s řazenými klíči a UTF-8. Vytvoří rodiče cesty, otevře O_WRONLY|O_CREAT|O_APPEND s režimem 0640, provede jediný os.write, fsync a vždy close. Volající jej mají spouštět až po úspěšném commitu souhlasu/výmazu.

**Vstupy, výsledek, účinky a meze:** Vrací True po tomto průchodu, zachycenou chybu souborového bloku loguje a vrací False. Samo commit neověří. Návratový počet os.write nekontroluje: vložený krátký zápis může skončit True a vadným řádkem. Chyba fsync může vrátit False i s již zapsaným řádkem. Konstrukce času/JSON/cesty je před try; slib nikdy nevyhodí výjimku není absolutní. Souběžná trvanlivost a OS oprávnění nebyly integračně ověřeny.

**Souvislosti:** [Deník a potlačení](../../technika/denik-odvolani.md) spojují tyto funkce s odvoláním souhlasu, výmazem účtu, exportem datasetu a následným úklidem. Úplné SQL transakce, souběh, skutečná obnova a provozní převzetí nejsou izolovanými kontrolami prokázané.

<a id="symbol-3a80341537286a3b"></a>
### `nacti_denik`

**ID:** `SYMBOL-3a80341537286a3b` · **Umístění:** `backend/services/erasure_ledger.py:117`

```python
nacti_denik(cesta: Optional[Path]=None) -> tuple[list[dict], list[int]]
```

Čte explicitní cestu, jinak výchozí deník. Chybějící soubor vrátí dva prázdné seznamy; prázdné řádky přeskočí. Každý další řádek parsuje jako JSON, načte at přes fromisoformat, naivní čas označí UTC a vyžaduje textový subject_id a pravdivý reason.

**Vstupy, výsledek, účinky a meze:** Platným událostem přidá _at a číslo řádku _radek; vadné řádky vrací čísly, zbytek zpracuje dál. Verzi v, neprázdnost subject_id ani enum reason/purpose neověřuje. Chyby otevření/čtení souboru nejsou zachyceny stejným per-row blokem. Výsledek seřadí časem a řádkem; neověřuje podpis ani integritu souboru.

**Souvislosti:** [Deník a potlačení](../../technika/denik-odvolani.md) spojují tyto funkce s odvoláním souhlasu, výmazem účtu, exportem datasetu a následným úklidem. Úplné SQL transakce, souběh, skutečná obnova a provozní převzetí nejsou izolovanými kontrolami prokázané.

<a id="symbol-c71f93fb2c0d206f"></a>
### `nacti_denik.lambda#1`

**ID:** `SYMBOL-c71f93fb2c0d206f` · **Umístění:** `backend/services/erasure_ledger.py:141`

```python
lambda z
```

Řadicí klíč (_at, _radek) upřednostní čas události před fyzickým pořadím souboru. Při stejném čase rozhodne pozdější řádek.

**Vstupy, výsledek, účinky a meze:** Bez vlastního zápisu; spoléhá na hodnoty doplněné parserem. Umožňuje výběr poslední události přehrávačem i po sloučení kopií deníku. Duplicity neodstraňuje.

**Souvislosti:** [Deník a potlačení](../../technika/denik-odvolani.md) spojují tyto funkce s odvoláním souhlasu, výmazem účtu, exportem datasetu a následným úklidem. Úplné SQL transakce, souběh, skutečná obnova a provozní převzetí nejsou izolovanými kontrolami prokázané.

<a id="symbol-a3773c9fcb7fd989"></a>
### `_je_treninkova`

**ID:** `SYMBOL-a3773c9fcb7fd989` · **Umístění:** `backend/services/erasure_ledger.py:145`

```python
_je_treninkova(z: dict) -> bool
```

Vrací True pro account_deleted bez ohledu na purpose; jinak vyžaduje purpose=model_training a reason consent_revoked nebo consent_regranted.

**Vstupy, výsledek, účinky a meze:** Bez I/O či mutace. Neznámé důvody se nepočítají do poslední tréninkové vůle. Vstup musí mít reason; chybějící klíč při přímém volání vyvolá KeyError.

**Souvislosti:** [Deník a potlačení](../../technika/denik-odvolani.md) spojují tyto funkce s odvoláním souhlasu, výmazem účtu, exportem datasetu a následným úklidem. Úplné SQL transakce, souběh, skutečná obnova a provozní převzetí nejsou izolovanými kontrolami prokázané.

<a id="symbol-f57254768f4cfe6e"></a>
### `prehrat_denik`

**ID:** `SYMBOL-f57254768f4cfe6e` · **Umístění:** `backend/services/erasure_ledger.py:153`

```python
prehrat_denik(db: AsyncSession, *, cesta: Optional[Path]=None, ostre: bool=False) -> dict
```

Nad seřazeným deníkem sestaví poslední tréninkovou událost pro každý pseudonym, zvlášť poslední smazání a jiná odvolání. Načte všechny účty (ID, created_at, is_active), odvodí pseudonymy a načte potlačení. Pozdější regrant z deníku přeskočí, ale existující tombstone neruší. Nově potlačí jen chybějící/nahrazený záznam, pokud účet nevznikl později a DB nemá ještě novější superseded_at. Smazaný obnovený účet blokuje jen tehdy, je-li nyní aktivní a nevznikl až po události.

**Vstupy, výsledek, účinky a meze:** Výchozí ostre=False dělá pouze čtení a vrací plán, vadné řádky, nová ID a jiná odvolání pro ruční kontrolu. Ostře zavolá suppress_subject pro plán, opakovaný výmaz artefaktů pouze při neprázdném plánu potlacit a pro aktivní blokované účty UPDATE is_active=False, odpojení integrací, odvolání refresh tokenů a audit. Pak commitne i prázdný plán a loguje. Jiné účely nepřehrává, účet fyzicky nemaže. Výjimky DB/služeb se šíří. Již neaktivní účet nepodstoupí odpojení/tokenovou větev; žádná automatická úplná oprava všech vedlejších účinků. Aplikační služba sama nevyžaduje zálohu, tuto podmínku kontroluje CLI.

**Souvislosti:** [Deník a potlačení](../../technika/denik-odvolani.md) spojují tyto funkce s odvoláním souhlasu, výmazem účtu, exportem datasetu a následným úklidem. Úplné SQL transakce, souběh, skutečná obnova a provozní převzetí nejsou izolovanými kontrolami prokázané.

<a id="symbol-a4804d81884d5640"></a>
### `prehrat_denik._novy_ucet`

**ID:** `SYMBOL-a4804d81884d5640` · **Umístění:** `backend/services/erasure_ledger.py:193`

```python
_novy_ucet(sid: str, z: dict) -> Optional[int]
```

Z mapy pseudonymů zjistí, zda vytvoření současného účtu je striktně pozdější než událost. Naivní created_at vyloží jako UTC; při splnění vrátí ID, jinak None.

**Vstupy, výsledek, účinky a meze:** Rovnost času novým účtem není. Chybějící účet nebo created_at=None vrací None, tedy neposkytne ochranu založenou na datu. Žádný zápis. Chrání před záměnou znovu použitého číselného ID pouze při dostupných správných časech a stejném pseudonymizačním klíči.

**Souvislosti:** [Deník a potlačení](../../technika/denik-odvolani.md) spojují tyto funkce s odvoláním souhlasu, výmazem účtu, exportem datasetu a následným úklidem. Úplné SQL transakce, souběh, skutečná obnova a provozní převzetí nejsou izolovanými kontrolami prokázané.

<a id="symbol-fe18204f50ddd1a6"></a>
### `prehrat_denik.lambda#1`

**ID:** `SYMBOL-fe18204f50ddd1a6` · **Umístění:** `backend/services/erasure_ledger.py:240`

```python
lambda t
```

Řadí deduplikované dvojice (user_id, purpose) jiných odvolání: známé účty před neznámými, pak ID a text účelu.

**Vstupy, výsledek, účinky a meze:** Pouze prezentační pořadí. Chybějící účet zůstane user_id=None; nezmění se automaticky na splněné odvolání. Tyto seznamy nevykonávají vypnutí sběru.

**Souvislosti:** [Deník a potlačení](../../technika/denik-odvolani.md) spojují tyto funkce s odvoláním souhlasu, výmazem účtu, exportem datasetu a následným úklidem. Úplné SQL transakce, souběh, skutečná obnova a provozní převzetí nejsou izolovanými kontrolami prokázané.

## Modul `backend/utils/pseudonym.py`

<a id="symbol-34923b156aeebf4a"></a>
### `_dataset_salt`

**ID:** `SYMBOL-34923b156aeebf4a` · **Umístění:** `backend/utils/pseudonym.py:20`

```python
_dataset_salt() -> bytes
```

Vrátí UTF-8 bajty prvního pravdivého settings.data_encryption_key, jinak jwt_secret_key, jinak pevného glucobite-deid.

**Vstupy, výsledek, účinky a meze:** Konfiguraci pouze čte; tajnou hodnotu nikam neloguje. Helper sám nevaliduje délku či sílu klíče. Testy použily pouze předem dané syntetické řetězce; skutečné nastavení se nečetlo. Změna vybraného řetězce mění vazbu všech pseudonymů.

**Souvislosti:** [Deník a potlačení](../../technika/denik-odvolani.md) spojují tyto funkce s odvoláním souhlasu, výmazem účtu, exportem datasetu a následným úklidem. Úplné SQL transakce, souběh, skutečná obnova a provozní převzetí nejsou izolovanými kontrolami prokázané.

<a id="symbol-81eb007ef46457f6"></a>
### `pseudonymous_subject_id`

**ID:** `SYMBOL-81eb007ef46457f6` · **Umístění:** `backend/utils/pseudonym.py:28`

```python
pseudonymous_subject_id(user_id: int) -> str
```

Pro řetězec user:{user_id} vypočte HMAC-SHA256 s klíčem _dataset_salt, z digestu vezme prvních 16 hex znaků a přidá gb-. Výsledek má 19 znaků; digestová část je 64bitová.

**Vstupy, výsledek, účinky a meze:** Deterministické pro stejné ID a klíč, bez databáze/zápisu. Neobsahuje čas vytvoření účtu, proto znovu použité ID se stejným klíčem dává stejný pseudonym. Služba deníku přidává ochranu podle created_at. Pseudonym není důkazem anonymity ani unikátnosti bez kolize; volající jej používají pro vazbu datasetu, potlačení a obnovy.

**Souvislosti:** [Deník a potlačení](../../technika/denik-odvolani.md) spojují tyto funkce s odvoláním souhlasu, výmazem účtu, exportem datasetu a následným úklidem. Úplné SQL transakce, souběh, skutečná obnova a provozní převzetí nejsou izolovanými kontrolami prokázané.

