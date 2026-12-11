# Politika a vyhodnocení lhůty

[Reference](../README.md) · [Souhlasy](../../technika/souhlasy.md) · [Přesné serverové chování](../../technika/souhlasy-server.md) · [API](../../api/souhlasy.md)

Úplná významová reference uvedených modulů, dohromady 57 symbolů v šesti souborech. Ověřeno 96 izolovanými scénáři původních těl s výslovnými nosiči prostředí; přesné časové hranice s pevnými hodinami. HTTP/auth/SQL server se nespouštěl.

## Modul `backend/services/reconsent_policy.py`

<a id="symbol-bffcb1f609d6c0a5"></a>

### `smi_se_zastavit`

Úplný aktuální osmipolový popis se zachovaným ID je v [referenci údajů a účelů](darovani-udaje-a-ucely.md#symbol-bffcb1f609d6c0a5).

<a id="symbol-d301b5a50b97be41"></a>

### `duvod`

Úplný aktuální osmipolový popis se zachovaným ID je v [referenci údajů a účelů](darovani-udaje-a-ucely.md#symbol-d301b5a50b97be41).

<a id="symbol-7340cef02b488f9b"></a>

### `prehled`

Úplný aktuální osmipolový popis se zachovaným ID je v [referenci údajů a účelů](darovani-udaje-a-ucely.md#symbol-7340cef02b488f9b).


## Modul `backend/services/reconsent_stav.py`

<a id="symbol-a1a8253f9a06d847"></a>
### `StavZastaveni`

**ID:** `SYMBOL-a1a8253f9a06d847` · **Umístění:** `backend/services/reconsent_stav.py:83`

```python
StavZastaveni()
```

Neměnná dataclass: zastaveno, volitelný důvod a dnu_po_lhute. Výchozí pomocná konstanta znamená nezastaveno.

**Vstupy, výsledek, účinky a meze:** Nerozlišuje vlastním polem vypnutou funkci od chyby jejího výpočtu; obojí může vrátit NEZASTAVENO. Nevaliduje medicínskou ani právní správnost nastavené lhůty.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-18908fa38ee76ae2"></a>
### `_vypnuto`

**ID:** `SYMBOL-18908fa38ee76ae2` · **Umístění:** `backend/services/reconsent_stav.py:98`

```python
_vypnuto() -> bool
```

Vrátí negaci settings.reconsent_zastavit_po_lhute.

**Vstupy, výsledek, účinky a meze:** Bez SQL; brány ji volají před dotazy. Ověření používá explicitní syntetické nastavení, ne aktuální konfiguraci instance.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-57f4db905a7466ee"></a>
### `je_zastaveny`

**ID:** `SYMBOL-57f4db905a7466ee` · **Umístění:** `backend/services/reconsent_stav.py:103`

```python
je_zastaveny(db: AsyncSession, user_id: int, purpose: str) -> StavZastaveni
```

Nejdříve zkontroluje přepínač, povolený účel a nenulovou konfiguraci lhůty. Pak spočte zastavení pro jediný účel a vrátí jeho stav nebo NEZASTAVENO.

**Vstupy, výsledek, účinky a meze:** Výjimku výpočtové větve zachytí, loguje a zpracování touto cestou nezastaví. Nevkládá revoked do DB; výsledek používá has_consent. Hodnota False sama neprokazuje úspěšný dotaz.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-04c9bd387044d7b1"></a>
### `zastavene_ucely`

**ID:** `SYMBOL-04c9bd387044d7b1` · **Umístění:** `backend/services/reconsent_stav.py:130`

```python
zastavene_ucely(db: AsyncSession, user_id: int) -> dict[str, StavZastaveni]
```

Při aktivní konfiguraci vyhodnotí všechny povolené účely a vrátí mapu pouze skutečně zastavených.

**Vstupy, výsledek, účinky a meze:** Vypnutí, chybějící lhůta nebo zachycená chyba vrací {}. Chyba má varovný log. Bez zápisu, používá GET souhlasů a dohled.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-f658a491e0067200"></a>
### `LhutaPrehled`

**ID:** `SYMBOL-f658a491e0067200` · **Umístění:** `backend/services/reconsent_stav.py:150`

```python
LhutaPrehled()
```

Neměnný nosič zapnuto, lhuta_dnu, seznam zastavitelných, seznam nikdy a mapa zbyva_dnu.

**Vstupy, výsledek, účinky a meze:** zbyva_dnu může být None; struktura sama obsah mapy nemrazí. LHUTA_NEAKTIVNI má zapnuto=False; chybový fallback používá tentýž tvar.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-67d2e390a61baf3b"></a>
### `lhuta_prehled`

**ID:** `SYMBOL-67d2e390a61baf3b` · **Umístění:** `backend/services/reconsent_stav.py:189`

```python
lhuta_prehled(db: AsyncSession, user_id: int) -> LhutaPrehled
```

Při vypnutém přepínači či None lhůtě vrátí neaktivní přehled. Jinak získá zbytky dnů a přidá abecedně seřazené seznamy politiky.

**Vstupy, výsledek, účinky a meze:** Chyba výpočtu vrací neaktivní přehled s logem, takže zapnuto=False nemusí být důkazem skutečně vypnuté konfigurace. Nezastavuje a neukládá souhlasy. Volá API stavu.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-7c9c218ee252e798"></a>
### `_zbyva_dnu`

**ID:** `SYMBOL-7c9c218ee252e798` · **Umístění:** `backend/services/reconsent_stav.py:215`

```python
_zbyva_dnu(db: AsyncSession, user_id: int) -> dict[str, int]
```

Pro povolené účely najde nejvyšší aktivní číslo verze a první nalezené datum této verze, potom poslední vlastní souhlas podle ID vzestupně přepisované mapy. Počítá jen granted se starší/neznámou verzí a známým datem textu.

**Vstupy, výsledek, účinky a meze:** Čas bez pásma je UTC. dnu=floor((now-created_at)/86400), výsledek max(0,lhuta-dnu). Budoucí text může vrátit více než nastavenou lhůtu. Stejně vysoké jazykové verze první datum nepřepisují; opačný helper zastavení bere poslední datum. Výjimky zde propadnou do obálky.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-380855d52c4fddcd"></a>
### `_zastavene_bez_kontroly_prepinace`

**ID:** `SYMBOL-380855d52c4fddcd` · **Umístění:** `backend/services/reconsent_stav.py:287`

```python
_zastavene_bez_kontroly_prepinace(db: AsyncSession, user_id: int, ucely: tuple[str, ...]) -> dict[str, StavZastaveni]
```

Filtruje zadané účely pozitivní politikou, zjistí max aktivní verze, jejich data a poslední vlastní souhlasy podle ID. Vyhodnotí jen granted se starší či None verzí a známým datem nové verze.

**Vstupy, výsledek, účinky a meze:** Při více řádcích stejné nejvyšší verze přepíše datum posledním vráceným neprázdným datem, bez ORDER BY jazyků. Naivní čas je UTC; zastaví až pokud celé dnu>lhuta, rovnost ne. Vrací důvod a dnu-lhuta, nepíše do DB. Přepínač sám nekontroluje a výjimky nezachytává.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

Aktuální zdrojové snímky přezkoumané 25. října 2026: `backend/services/reconsent_policy.py` SHA-256 `2f3d0b24fd2cbfe8a9f7a4044d49d83c3c4e8d311d3d19aa126d30e12b25b197`. Původní vykonané důkazy si zachovávají vlastní otisk a časový rozsah.

## Rozsah nového přezkumu

Aktuální přehled obsahuje sedm účelů a pozitivní seznam pět. Rozšíření o data_donation a jeho důvod byly staticky porovnány 25. října 2026. Uvedených 96 izolovaných scénářů se vztahuje k uloženému původnímu zdroji; nejde o nové vykonání F9.
