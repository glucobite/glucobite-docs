# Skripty Python nástroje stěhování (`deploy/stehovani`)

Nástroj na stěhování a obnovu serveru ve složce `deploy/stehovani/` je napsaný v shellu. Dva malé programy Python, `pomocnik.py` a `over_sifrovani.py`, se ale nespouštějí na hostiteli: skripty předají jejich text interpretu Pythonu uvnitř kontejneru backendu, takže server nepotřebuje vlastní Python a programy vidí nastavení a databázi backendu. Tato stránka popisuje všech 6 jejich definic. Shellové skripty (`zabal.sh`, `rozbal.sh`, `over.sh`, `zaloha.sh`, `obnov_ze_zalohy.sh`, `spolecne.sh`) zde rozepsané nejsou; jejich přehled je v tabulce obsahu složky na stránce pomocníka.

[Reference](../README.md) · [Pomocník vlastního serveru a obsah složky `deploy/`](deploy-glucobite.md) · **Skripty stěhování** · [Provozní testy](deploy-testy-provoz.md) · [Testy RUN9 pomocníka, obnovy a záloh](deploy-testy-run9.md) · [Testy návodů a podkladů webu](deploy-testy-navody.md)

## Původ a způsob čtení

Celý zdroj souborů byl přečten ve stavu HEAD `bee0ab97b`.

| Soubor | Řádků | Definic | SHA-256 (po převodu konců řádků na LF) | Přibyl commitem |
|---|---|---|---|---|
| `deploy/stehovani/over_sifrovani.py` | 110 | 3 | `933f4c1a0715e8d1729f3c548b55860c1655580c5a7d8bf60c94c9b17cc9b3cc` | `2217c0396` |
| `deploy/stehovani/pomocnik.py` | 87 | 3 | `2a3381716dce802ccf7b6f0fcefdd3932edf62c447474603a92ebab4e78bdbfe` | `2217c0396` |

Řádky všech definic pocházejí z commitů `2217c0396` (git blame). Všechny jsou předky revize `d240ba394`, ze které projekt podle evidence nasadil backend 1.55.1. Skripty stěhování ale běží z klonu repozitáře na hostiteli, ne z obrazu backendu, takže nasazení backendu o jejich verzi na konkrétním serveru nic nedokládá.

Hranice definic určila syntaktická analýza textu blobu (`ast.parse`); nic se neimportovalo ani nevykonalo. Definicí se rozumí funkce, třída, metoda i vnořená funkce nebo třída. Konstanty modulu jsou popsané seskupeně u souboru (D8) a anonymní funkce v kartě definice, ve které leží. **Žádný zde popsaný program, test ani import nebyl vykonán (NOT_EXECUTED).** Hodnoty tajemství, adresy, porty, zkušební e-maily a domény ani vymyšlené otisky z testů se na stránce neuvádějí.

## Přehled definic

**`deploy/stehovani/over_sifrovani.py`**

- [`_f`](#symbol-a1728af6cd4ac82d) — Z klíče v nastavení vyrobí objekt Fernet, nebo vrátí None, když klíč chybí.
- [`_sloupce`](#symbol-5e309d7bd1b2d24b) — Zjistí, které z očekávaných šifrovaných sloupců tabulka v databázi skutečně má.
- [`main`](#symbol-9a60a3cf3d78e8b8) — Projde šifrovaná pole a soubory a vypíše počty úspěšně a neúspěšně rozšifrovaných hodnot.

**`deploy/stehovani/pomocnik.py`**

- [`_env`](#symbol-37fcee5e731456b5) — Rozebere text `.env` na slovník názvů a hodnot.
- [`_url`](#symbol-523040c5e634cb22) — Vrátí rozebranou adresu databáze z `DATABASE_URL`, nebo ukončí program, když chybí.
- [`main`](#symbol-f9c44516a84a2a92) — Provede akci zadanou prvním argumentem.

## `deploy/stehovani/over_sifrovani.py`

Kontrola K4 skriptu `over.sh` po stěhování nebo obnově: ověří, že šifrovaná pole v databázi a šifrované soubory v `uploads` jdou rozšifrovat klíči, které má nový server v `.env`. Program se nespouští na hostiteli: `over.sh` předá jeho text interpretu Pythonu uvnitř běžícího kontejneru backendu (`backend_exec_py`), kde importuje `config.settings` a `database.engine` backendu a používá tytéž klíče jako aplikace (`cred_encryption_key` pro přihlášení k Dexcom, LibreLinkUp, Garmin a Oura; `data_encryption_key` pro `notification_log` a soubory). Vypisuje jen počty, nikdy obsah ani klíč. Návratový kód: 0 vše rozšifrováno, 1 něco nejde rozšifrovat, 2 klíč chybí, ačkoli šifrovaná data existují.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `PREFIX` (ř. 24): začátek šifrovaného tokenu Fernet (`gAAAAA`), podle kterého se hledají šifrované hodnoty a soubory.
- `CRED` (ř. 25–30): čtyři tabulky přihlášení k externím službám a jejich šifrované sloupce (Dexcom, LibreLinkUp, Garmin, Oura).
- `DATA` (ř. 31): tabulka `notification_log` se sloupci `title` a `body`.
- `UPLOADS` (ř. 32): složka nahraných souborů: proměnná prostředí `GB_UPLOAD_DIR`, jinak `settings.upload_dir`, jinak výchozí cesta v kontejneru.
- `MAX_SOUBORU` (ř. 33): horní mez 500 zkontrolovaných šifrovaných souborů.

<a id="symbol-a1728af6cd4ac82d"></a>

### `_f`

`SYMBOL-a1728af6cd4ac82d` · zdrojové řádky 36–39 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _f(key: str):
```

**Účel:** Z klíče v nastavení vyrobí objekt Fernet, nebo vrátí None, když klíč chybí.

**Vstupy a předpoklady:** `key`: řetězec nebo bajty klíče z `settings`.

**Výstup:** Instance `Fernet`, nebo None pro prázdný klíč.

**Postup a rozhodování:** Prázdná hodnota vrátí None. Řetězec převede na bajty a předá konstruktoru `Fernet`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Klíč ve špatném tvaru (ne 32 bajtů v base64) vyhodí `ValueError` z konstruktoru; volající ji nechytá, takže program skončí výpisem výjimky a nenulovým kódem místo řádku s počty.

**Volající a návaznosti:** `main` (dvakrát: klíč přihlášení a datový klíč).

**Životní cyklus:** Text programu se čte z klonu repozitáře na hostiteli a vykoná se v kontejneru backendu; nasazení backendu o verzi tohoto souboru na konkrétním serveru nic nedokládá. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `2217c0396` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 36–39 (spojených znakem LF, bez dekorátorů): `4a8bc676300f750626abfe386cf5d0c30f3434dfbac69cfd9338a4d5e59d3dc5`.

<a id="symbol-5e309d7bd1b2d24b"></a>

### `_sloupce`

`SYMBOL-5e309d7bd1b2d24b` · zdrojové řádky 42–48 · stav **NEPROVEDENO** · nová deterministická identita.

```python
async def _sloupce(conn, tabulka: str, sloupce: list[str]) -> list[str]:
```

**Účel:** Zjistí, které z očekávaných šifrovaných sloupců tabulka v databázi skutečně má.

**Vstupy a předpoklady:** Otevřené asynchronní spojení `conn`, název tabulky a seznam názvů sloupců.

**Výstup:** Seznam sloupců ze vstupu, které existují ve schématu `public` (v pořadí vstupu).

**Postup a rozhodování:** Jeden dotaz do `information_schema.columns` s parametrem názvu tabulky; průnik s očekávanými sloupci.

**Vedlejší účinky:** Jen čtení katalogu databáze.

**Chyby a meze:** Chyby databáze propouští. Chybějící tabulka dá prázdný seznam, takže starší schéma bez některé tabulky kontrolu neshodí.

**Volající a návaznosti:** `main`.

**Životní cyklus:** Text programu se čte z klonu repozitáře na hostiteli a vykoná se v kontejneru backendu; nasazení backendu o verzi tohoto souboru na konkrétním serveru nic nedokládá. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `2217c0396` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 42–48 (spojených znakem LF, bez dekorátorů): `312ac298987dd986b7cf4fd04aba2b4d9cab77d83a35ae940e7e254120a7f66d`.

<a id="symbol-9a60a3cf3d78e8b8"></a>

### `main`

`SYMBOL-9a60a3cf3d78e8b8` · zdrojové řádky 51–106 · stav **NEPROVEDENO** · nová deterministická identita.

```python
async def main() -> int:
```

**Účel:** Projde šifrovaná pole a soubory a vypíše počty úspěšně a neúspěšně rozšifrovaných hodnot.

**Vstupy a předpoklady:** Nastavení backendu (`settings`: oba klíče), databázové spojení `engine`, složka `UPLOADS`.

**Výstup:** Celé číslo 0, 1 nebo 2 (nejhorší zjištěný stav); `sys.exit` ho předá jako návratový kód.

**Postup a rozhodování:** Pro skupiny `CRED` (klíč přihlášení) a `DATA` (datový klíč) a každý existující sloupec načte hodnoty začínající `PREFIX`. Bez hodnot vypíše „sifrovanych 0“. Bez klíče vypíše, že klíč chybí, a nastaví aspoň 2. Jinak každou hodnotu zkusí rozšifrovat a vypíše počty ok a chyba; chyba nastaví aspoň 1. Pak uzavře `engine`, projde `UPLOADS` (nejvýš `MAX_SOUBORU` souborů začínajících `PREFIX`) a souborům bez datového klíče přičte chybu; vypíše souhrn a chyby u souborů zvýší výsledek na 1, nebo na 2, když datový klíč chybí.

**Vedlejší účinky:** Čtení databáze a souborů; výpis jen názvů tabulek a sloupců a počtů na standardní výstup. Nic nezapisuje.

**Chyby a meze:** Neplatný token i chybný tvar hodnoty (`InvalidToken`, `ValueError`) se počítají jako chyba. Nečitelný soubor (`OSError`) se přeskočí bez započtení. Mez `MAX_SOUBORU` ukončí jen vnitřní smyčku, další složky se procházejí dál, ale nic dalšího se nezapočte. Pořadí souborů je dané `os.walk`, takže při víc než 500 šifrovaných souborech se nezkontrolují všechny.

**Volající a návaznosti:** Blok `__main__` přes `asyncio.run`; `deploy/stehovani/over.sh` (krok K4) ho pouští v kontejneru backendu a nenulový kód hlásí jako CHYBU (stejně pro 1 i 2).

**Životní cyklus:** Text programu se čte z klonu repozitáře na hostiteli a vykoná se v kontejneru backendu; nasazení backendu o verzi tohoto souboru na konkrétním serveru nic nedokládá. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `2217c0396` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 51–106 (spojených znakem LF, bez dekorátorů): `1c977db158d96f88e2ae681d7dd61cbf7a407682191c30e41674399b2dc04dc0`.

## `deploy/stehovani/pomocnik.py`

Pomocník nástroje pro stěhování a obnovu. Skripty `rozbal.sh`, `obnov_ze_zalohy.sh` a `over.sh` předávají jeho text interpretu Pythonu v jednorázovém nebo běžícím kontejneru backendu (`backend_py`, `backend_exec_py`), takže hostitel nepotřebuje vlastní Python. Čte `.env` ze standardního vstupu a tajné hodnoty posílá jen do roury nebo do souboru, ne na terminál. Má čtyři akce: `identita`, `heslo-sql`, `doplnit-db-password` a `revize`.

Modul nemá deklarace na úrovni modulu.

<a id="symbol-37fcee5e731456b5"></a>

### `_env`

`SYMBOL-37fcee5e731456b5` · zdrojové řádky 22–32 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _env(text: str) -> dict[str, str]:
```

**Účel:** Rozebere text `.env` na slovník názvů a hodnot.

**Vstupy a předpoklady:** `text`: celý obsah `.env`.

**Výstup:** Slovník; při opakování názvu platí poslední výskyt.

**Postup a rozhodování:** Pro každý řádek tvaru `NAZEV=hodnota` (volitelně s předponou `export`) ořízne mezery kolem hodnoty a odstraní jeden pár shodných uvozovek (jednoduchých nebo dvojitých) na krajích.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Komentáře za hodnotou ani escapované znaky nezpracovává; řádky bez rovnítka a komentářové řádky přeskočí, protože nesplní vzor.

**Volající a návaznosti:** `main`.

**Životní cyklus:** Text programu se čte z klonu repozitáře na hostiteli a vykoná se v kontejneru backendu; nasazení backendu o verzi tohoto souboru na konkrétním serveru nic nedokládá. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `2217c0396` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 22–32 (spojených znakem LF, bez dekorátorů): `ea7e1108c3c800af5832bee9c8a2d04beddd0093851dbaa2ff267217fa68d2b4`.

<a id="symbol-523040c5e634cb22"></a>

### `_url`

`SYMBOL-523040c5e634cb22` · zdrojové řádky 35–40 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _url(env: dict[str, str]):
```

**Účel:** Vrátí rozebranou adresu databáze z `DATABASE_URL`, nebo ukončí program, když chybí.

**Vstupy a předpoklady:** Slovník `.env` z `_env`.

**Výstup:** Výsledek `urlsplit` (uživatel, heslo, hostitel, port, cesta).

**Postup a rozhodování:** Prázdná nebo chybějící hodnota: hláška „v .env chybi DATABASE_URL“ na chybový výstup a `sys.exit(2)`.

**Vedlejší účinky:** Při chybě zápis na chybový výstup a ukončení procesu kódem 2.

**Chyby a meze:** Tvar adresy nekontroluje; neplatná adresa vrátí prázdné části.

**Volající a návaznosti:** `main` (akce `identita`, `heslo-sql`, `doplnit-db-password`).

**Životní cyklus:** Text programu se čte z klonu repozitáře na hostiteli a vykoná se v kontejneru backendu; nasazení backendu o verzi tohoto souboru na konkrétním serveru nic nedokládá. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `2217c0396` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 35–40 (spojených znakem LF, bez dekorátorů): `eefec726d036f3acc5a31430a1cbc25f0600ecfb9e98b7c552fb7aacdc99d4e7`.

<a id="symbol-f9c44516a84a2a92"></a>

### `main`

`SYMBOL-f9c44516a84a2a92` · zdrojové řádky 43–83 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def main() -> int:
```

**Účel:** Provede akci zadanou prvním argumentem.

**Vstupy a předpoklady:** `sys.argv[1]` (akce), u `revize` i `sys.argv[2]`; u ostatních akcí `.env` na standardním vstupu. Akce `revize` potřebuje `alembic.ini` a migrace backendu v pracovní složce kontejneru.

**Výstup:** Návratový kód 0, nebo 2 pro chybějící heslo a neznámou akci (chybějící `DATABASE_URL` končí kódem 2 v `_url`).

**Postup a rozhodování:** `revize`: přes `ScriptDirectory` z Alembicu vypíše „zna“ nebo „nezna“ (každá výjimka znamená „nezna“) a řádek `heads=` se seřazenými hlavami migrací. `identita`: vypíše uživatele, hostitele, port (výchozí 5432) a název databáze oddělené tabulátorem, bez hesla. `heslo-sql`: z hesla v adrese sestaví příkaz `ALTER ROLE` se zdvojenými uvozovkami; bez hesla hláška a kód 2. `doplnit-db-password`: vypíše vstupní `.env` (doplní koncový znak nového řádku) a když v něm chybí neprázdné `DB_PASSWORD`, připojí komentář a řádek `DB_PASSWORD` s heslem z `DATABASE_URL`. Jiná akce: „neznama akce“ a kód 2.

**Vedlejší účinky:** Standardní výstup nese u `heslo-sql` a `doplnit-db-password` heslo databáze; volající ho podle docstringu posílá jen do roury `psql` nebo do souboru. Nic jiného nezapisuje.

**Chyby a meze:** `revize` bez druhého argumentu skončí `IndexError` (volající skripty argument vždy předávají, i prázdný). Heslo se do `.env` zapisuje bez uvozovek. Uživatel a heslo se dekódují z procentového kódování.

**Volající a návaznosti:** Blok `__main__` (`sys.exit`). Volají ho `rozbal.sh` (`revize`, `doplnit-db-password`, `identita`, `heslo-sql`), `obnov_ze_zalohy.sh` (`revize`) a `over.sh` (krok K2, `revize`).

**Životní cyklus:** Text programu se čte z klonu repozitáře na hostiteli a vykoná se v kontejneru backendu; nasazení backendu o verzi tohoto souboru na konkrétním serveru nic nedokládá. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `2217c0396` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 43–83 (spojených znakem LF, bez dekorátorů): `11db5389d86704a4afcbf370eff040aa25b57f4c84c74b85d1289d64a2945973`.
