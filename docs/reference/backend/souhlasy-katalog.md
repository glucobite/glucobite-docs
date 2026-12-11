# Katalog textů souhlasů

[Reference](../README.md) · [Souhlasy](../../technika/souhlasy.md) · [Přesné serverové chování](../../technika/souhlasy-server.md) · [API](../../api/souhlasy.md)

Úplná významová reference uvedených modulů, dohromady 57 symbolů v šesti souborech. Ověřeno 96 izolovanými scénáři původních těl s výslovnými nosiči prostředí; přesné časové hranice s pevnými hodinami. HTTP/auth/SQL server se nespouštěl.

## Modul `backend/services/consent_katalog.py`

<a id="symbol-7d7feef96c2eb3d1"></a>
### `StavTextu`

**ID:** `SYMBOL-7d7feef96c2eb3d1` · **Umístění:** `backend/services/consent_katalog.py:106`

```python
StavTextu()
```

Objekt výsledku pro jediný účel: ucel, locale, ma_text a duvod. Odděluje chybějící text od nečitelného katalogu.

**Vstupy, výsledek, účinky a meze:** Používá slots, ne datovou validaci. Je nosičem výsledku, nikoli právním posouzením textu; vytváří jej stav_textu a čtou služba, seed, API a dohled.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-8c51ea3c5a96cb01"></a>
### `StavTextu.__init__`

**ID:** `SYMBOL-8c51ea3c5a96cb01` · **Umístění:** `backend/services/consent_katalog.py:111`

```python
__init__(self, ucel: str, locale: str, ma_text: bool, duvod: str | None) -> None
```

Přiřadí čtyři předané hodnoty do objektu. Žádné převody, I/O, kontrola enum ani vynucení ma_text↔duvod.

**Vstupy, výsledek, účinky a meze:** Konzistenci zajišťuje volající stav_textu. locale v tomto výsledku označuje předaný jazyk, nemusí samo být důkazem skutečného náhradního znění.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-0f3151183fffcde9"></a>
### `StavTextu.__repr__`

**ID:** `SYMBOL-0f3151183fffcde9` · **Umístění:** `backend/services/consent_katalog.py:121`

```python
__repr__(self) -> str
```

Vrátí ladicí text s účelem, ma_text a důvodem.

**Vstupy, výsledek, účinky a meze:** Bez zápisu či rozhodování; locale v textu nevypisuje. Pro diagnostiku objektu, ne pro text souhlasu uživateli.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-85734451829f9571"></a>
### `nacti_katalog`

**ID:** `SYMBOL-85734451829f9571` · **Umístění:** `backend/services/consent_katalog.py:125`

```python
nacti_katalog() -> dict[str, Any] | None
```

Z pevné cesty backend/consent_texts.json načte UTF-8 a JSON; vyžaduje slovník jako kořen.

**Vstupy, výsledek, účinky a meze:** OSError, UnicodeDecodeError nebo JSONDecodeError loguje a vrátí None; stejný výsledek pro jiný kořenový typ. Vnořené locales a položky zde nekontroluje, neudržuje cache. Každé volání čte znovu; syntetický test použil jinou cestu uvnitř dokumentace.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-f83a6dd344011575"></a>
### `_polozka`

**ID:** `SYMBOL-f83a6dd344011575` · **Umístění:** `backend/services/consent_katalog.py:147`

```python
_polozka(data: dict[str, Any] | None, ucel: str, locale: str) -> Any
```

Z předaného katalogu vezme slovník locales a požadovaný jazyk; pokud jazyková hodnota není slovník, použije cs. Vrátí položku účelu nebo None.

**Vstupy, výsledek, účinky a meze:** Fallback je na úrovni celého jazykového slovníku, nikoli chybějícího účelu v existujícím jazyce. Prázdný jazykový slovník je platný výběr. Nečte soubor a nic nemění.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-cabda07bc2798b1e"></a>
### `pouzity_locale`

**ID:** `SYMBOL-cabda07bc2798b1e` · **Umístění:** `backend/services/consent_katalog.py:166`

```python
pouzity_locale(locale: str | None, data: dict[str, Any] | None=...) -> str
```

Určí textový klíč použitého jazyka: None/prázdný/ořezaně prázdný požadavek znamená cs. Existující slovník požadovaného jazyka zachová, jinak cs.

**Vstupy, výsledek, účinky a meze:** Ellipsis v data znamená načíst soubor, explicitní None znamená nečitelný katalog. Funkce neurčuje dostupnost konkrétního textu: i prázdný slovník jazyka se vrátí jako použitý. Neprovádí lowercase ani normalizaci regionálních kódů.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-2743da36c0b361f0"></a>
### `_je_zastupne`

**ID:** `SYMBOL-2743da36c0b361f0` · **Umístění:** `backend/services/consent_katalog.py:201`

```python
_je_zastupne(text: str) -> bool
```

Převede text na lowercase a hledá kterýkoli z pevných podřetězců: tbd, todo, to-do, doplnit, doplní právnička, doplni pravnicka, zástupný text, zastupny text, placeholder, lorem ipsum, xxx, ### a <<.

**Vstupy, výsledek, účinky a meze:** Jde o prostý podřetězec, ne tokeny; diakritiku neodstraňuje. Může odmítnout i řetězec, v němž se úlomek vyskytne uvnitř jiného slova. Bez I/O; toto síto nenahrazuje obsahovou revizi.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-aeb869b5f258371a"></a>
### `stav_textu`

**ID:** `SYMBOL-aeb869b5f258371a` · **Umístění:** `backend/services/consent_katalog.py:212`

```python
stav_textu(ucel: str, locale: str='cs', data: dict[str, Any] | None=...) -> StavTextu
```

Načte nebo použije katalog, vybere položku, ověří slovníkový tvar, neprázdný textový title, neprázdný textový body, absenci zástupných úlomků a nakonec alespoň 120 znaků ořezaného těla.

**Vstupy, výsledek, účinky a meze:** První neúspěch vrací StavTextu s konkrétním důvodem; None katalog má katalog_necitelny. Přesně 120 znaků projde, xxx se odmítne ještě před kontrolou délky. Text nevrací, nemění ani právně nehodnotí. Účel s libovolným názvem může při přímém volání projít, je-li v katalogu.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-e8d02c83a722be15"></a>
### `ma_text`

**ID:** `SYMBOL-e8d02c83a722be15` · **Umístění:** `backend/services/consent_katalog.py:247`

```python
ma_text(ucel: str, locale: str='cs') -> bool
```

Vrátí pouze bool ze stav_textu pro předaný účel a jazyk.

**Vstupy, výsledek, účinky a meze:** Každé volání bez dat katalog znovu načte; nezachovává důvod. Používá jej API, včetně jednotlivých položek veřejného seznamu a mutačních odpovědí.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-590603817ec8e004"></a>
### `verze_ucelu`

**ID:** `SYMBOL-590603817ec8e004` · **Umístění:** `backend/services/consent_katalog.py:252`

```python
verze_ucelu(ucel: str, locale: str='cs', data: dict[str, Any] | None=...) -> int | None
```

Upřednostní kladnou celočíselnou verzi položky mimo bool. Jinak použije stejným pravidlem globální version, jinak None.

**Vstupy, výsledek, účinky a meze:** Neplatná vlastní verze nebo chybějící položka neblokuje fallback na globální verzi. Neověřuje současně použitelnost textu. Ellipsis načítá katalog; předané data jej šetří. Číslo z JSON je oddělené od aktivních verzí v DB.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-4cad09e8edf3e8ff"></a>
### `verze_ucelu_prehled`

**ID:** `SYMBOL-4cad09e8edf3e8ff` · **Umístění:** `backend/services/consent_katalog.py:297`

```python
verze_ucelu_prehled(locale: str='cs') -> dict[str, int | None]
```

Jedním načtením katalogu vytvoří mapu všech kanonických účelů na verze určené verze_ucelu.

**Vstupy, výsledek, účinky a meze:** Zahrnuje i účely bez textu; verze není důkazem jeho přítomnosti. Bez databáze a změn. Nelze z mapy samotné rozhodnout, co smí UI nabídnout.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-accd8738a610ece7"></a>
### `prehled`

**ID:** `SYMBOL-accd8738a610ece7` · **Umístění:** `backend/services/consent_katalog.py:307`

```python
prehled(locale: str='cs') -> dict[str, StavTextu]
```

Jednou načte katalog a v pořadí CONSENT_PURPOSES vyhodnotí všechny účely přes stav_textu.

**Vstupy, výsledek, účinky a meze:** Vrací mapu StavTextu, tedy bool i důvod; nové libovolné klíče JSONu nad rámec enum nejsou touto mapou automaticky publikovány. Bez zápisu.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-926b8aeb38c1c480"></a>
### `ucely_s_textem`

**ID:** `SYMBOL-926b8aeb38c1c480` · **Umístění:** `backend/services/consent_katalog.py:318`

```python
ucely_s_textem(locale: str='cs') -> frozenset[str]
```

Z prehled vybere frozenset účelů s ma_text=True.

**Vstupy, výsledek, účinky a meze:** Výsledkem je množina dostupných textů, ne množina udělených souhlasů. Čte katalog, ne účty; pořadí nemá garantovaný uživatelský význam.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-656a001dea578179"></a>
### `ucely_bez_textu`

**ID:** `SYMBOL-656a001dea578179` · **Umístění:** `backend/services/consent_katalog.py:323`

```python
ucely_bez_textu(locale: str='cs') -> list[dict[str, str]]
```

Vrátí seznam objektů purpose/duvod pro účely s nepoužitelným textem, v kanonickém pořadí.

**Vstupy, výsledek, účinky a meze:** Chybějící důvod doplní chybi_uplne. Neobsahuje osobní identifikátory. Volá prehled, tedy znovu čte katalog; používá veřejný endpoint i kontrola startupu.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-40e5441d90dc9f58"></a>
### `zkontroluj_a_zaloguj`

**ID:** `SYMBOL-40e5441d90dc9f58` · **Umístění:** `backend/services/consent_katalog.py:337`

```python
zkontroluj_a_zaloguj(locale: str='cs') -> list[dict[str, str]]
```

Zjistí chybějící texty. Při úplnosti loguje info a vrací []; jinak loguje error s účely a důvody a vrátí seznam.

**Vstupy, výsledek, účinky a meze:** Počty a soupisy převádí na text pro redakci logů. Chybějící text sám startup nezastaví; grant má vlastní odmítací větev. Funkce nezajišťuje, že právní či obsahová revize textu proběhla.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

