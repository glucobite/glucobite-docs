# České validační zprávy a strojová pole

[Reference](../README.md) · [Validační odpověď API](../../api/validacni-chyby.md) · [Start a společné handlery](../../technika/start-serveru.md)

Celý čistý modul 13 symbolů a86 izolovaných kontrol včetně původního vybraného 422 handleru bez importu aplikace. [Platnost](../../zmeny/vydani.md).

## Modul `backend/utils/validation_messages.py`

<a id="symbol-748f2bb276a61cd7"></a>
### `field_label`

**ID:** `SYMBOL-748f2bb276a61cd7` · **Umístění:** `backend/utils/validation_messages.py:116`

```python
field_label(field: str) -> str
```

Převede jméno chybného pole na lidský český popisek.

**Vstupy, výsledek, účinky a meze:** Pevná FIELD_LABELS mapa, jinak Pole s názvem v uvozovkách; prázdný název→Vstup. Klíčem je celé předané jméno, takže items.0.portions nenajde ploché portions. Funkce nevyhledává schema, překlady ani kontext endpointu.

**Souvislosti:** [Tvar a meze 422 odpovědi](../../api/validacni-chyby.md), [společný start serveru](../../technika/start-serveru.md), [diagnostika pro uživatele](../../uzivatel/diagnostika.md).

<a id="symbol-49090faff9d2f029"></a>
### `field_action`

**ID:** `SYMBOL-49090faff9d2f029` · **Umístění:** `backend/utils/validation_messages.py:120`

```python
field_action(field: str) -> str
```

Vybere opravný pokyn pro konkrétní pole.

**Vstupy, výsledek, účinky a meze:** FIELD_ACTIONS nebo obecné Zkontrolujte zadanou hodnotu a zkuste to znovu. Mapa je doménově zaměřená na dávkovou kalkulačku, ale helper neomezuje použití na její endpointy. Nehodnotí skutečný důvod chyby ani klinickou platnost dat.

**Souvislosti:** [Tvar a meze 422 odpovědi](../../api/validacni-chyby.md), [společný start serveru](../../technika/start-serveru.md), [diagnostika pro uživatele](../../uzivatel/diagnostika.md).

<a id="symbol-74e91fab2e46fb1c"></a>
### `_fmt_number`

**ID:** `SYMBOL-74e91fab2e46fb1c` · **Umístění:** `backend/utils/validation_messages.py:124`

```python
_fmt_number(value: Any) -> str
```

Zkrátí číslo do podoby vhodné pro hlášku.

**Vstupy, výsledek, účinky a meze:** Pokusí se float(value). TypeError/ValueError→str(value), NaN/inf také str. Celá čísla s abs<1e15 bez desetinné nuly, ostatní obecný formát g. Nejde o přesnou bezztrátovou serializaci všech integerů; převod velmi velkého integeru může vyvolat nezachycený OverflowError.

**Souvislosti:** [Tvar a meze 422 odpovědi](../../api/validacni-chyby.md), [společný start serveru](../../technika/start-serveru.md), [diagnostika pro uživatele](../../uzivatel/diagnostika.md).

<a id="symbol-bb39277c800c4d93"></a>
### `_znaky`

**ID:** `SYMBOL-bb39277c800c4d93` · **Umístění:** `backend/utils/validation_messages.py:137`

```python
_znaky(count: Any) -> str
```

Zvolí český tvar slova znak pro délkový limit.

**Vstupy, výsledek, účinky a meze:** int(count):1 znak,2–4 znaky,ostatní znaků. TypeError/ValueError→znaků. Desetinná čísla se ořezávají, nevalidují; inf vyvolá OverflowError. Běžné délkové limity Pydantic jsou celá čísla.

**Souvislosti:** [Tvar a meze 422 odpovědi](../../api/validacni-chyby.md), [společný start serveru](../../technika/start-serveru.md), [diagnostika pro uživatele](../../uzivatel/diagnostika.md).

<a id="symbol-a5b994bf10323e3a"></a>
### `format_value`

**ID:** `SYMBOL-a5b994bf10323e3a` · **Umístění:** `backend/utils/validation_messages.py:150`

```python
format_value(value: Any) -> str
```

Vytvoří krátký zobrazovaný popis přijaté hodnoty.

**Vstupy, výsledek, účinky a meze:** None→nic(chybí), boolean→ano/ne, číslo přes _fmt_number. Ostatní str, nejvýše 80 znaků a případná výpustka; prázdný text má zvláštní označení. Tento limit platí pro textový výklad, nikoli automaticky pro raw value/detail odpovědi. Neprovádí odstraňování osobních údajů.

**Souvislosti:** [Tvar a meze 422 odpovědi](../../api/validacni-chyby.md), [společný start serveru](../../technika/start-serveru.md), [diagnostika pro uživatele](../../uzivatel/diagnostika.md).

<a id="symbol-8eb4f16bb8c4f4da"></a>
### `jsonable`

**ID:** `SYMBOL-8eb4f16bb8c4f4da` · **Umístění:** `backend/utils/validation_messages.py:164`

```python
jsonable(value: Any) -> Any
```

Převede jednotlivou hodnotu do tvaru přijatelného pro JSON odpověď.

**Vstupy, výsledek, účinky a meze:** None/bool/int/str ponechá; konečný float ponechá, nekonečno/NaN převede na text. Ostatní objekty včetně list/dict převede celé přes str; nepřevádí je rekurzivně a neomezuje délku. Řetězec může dál obsahovat původní citlivý obsah. Název neznamená sanitizaci.

**Souvislosti:** [Tvar a meze 422 odpovědi](../../api/validacni-chyby.md), [společný start serveru](../../technika/start-serveru.md), [diagnostika pro uživatele](../../uzivatel/diagnostika.md).

<a id="symbol-bee65533b495e649"></a>
### `error_field`

**ID:** `SYMBOL-bee65533b495e649` · **Umístění:** `backend/utils/validation_messages.py:173`

```python
error_field(err: dict) -> str
```

Sestaví tečkovanou cestu z Pydantic loc.

**Vstupy, výsledek, účinky a meze:** Chybějící/nepravdivé loc→prázdný název. Každý prvek převede na str a vyřadí přesné body/query/path/header bez ohledu na jejich pozici, zbytek spojí tečkou. Indexy seznamů zachová. Výstup není pouze poslední jméno pole; proto může minout ploché mapy popisků/akcí.

**Souvislosti:** [Tvar a meze 422 odpovědi](../../api/validacni-chyby.md), [společný start serveru](../../technika/start-serveru.md), [diagnostika pro uživatele](../../uzivatel/diagnostika.md).

<a id="symbol-a759698e936569bd"></a>
### `error_limit`

**ID:** `SYMBOL-a759698e936569bd` · **Umístění:** `backend/utils/validation_messages.py:180`

```python
error_limit(err: dict) -> Any
```

Vybere mez omezení z kontextu chyby.

**Vstupy, výsledek, účinky a meze:** Pouze dict ctx. Vrátí první existující klíč v pevném pořadí ge,gt,le,lt,min_length,max_length,multiple_of,max_digits,decimal_places; pak obecný limit; jinak None. Nerozhoduje podle typu chyby a nepoužívá pořadí klíčů ve vstupním dict. Hodnotu převede až volající jsonable.

**Souvislosti:** [Tvar a meze 422 odpovědi](../../api/validacni-chyby.md), [společný start serveru](../../technika/start-serveru.md), [diagnostika pro uživatele](../../uzivatel/diagnostika.md).

<a id="symbol-6e48a7091c348389"></a>
### `_builtin_problem`

**ID:** `SYMBOL-6e48a7091c348389` · **Umístění:** `backend/utils/validation_messages.py:193`

```python
_builtin_problem(err: dict, value_text: str) -> str | None
```

Přeloží podporované Pydantic chybové kódy do českého problému.

**Vstupy, výsledek, účinky a meze:** Pokrývá absenci, číselné meze/typy/konečnost, násobky, bool, formát a délku textu, časy/zóny, enum/literal, zakázané pole a tvar těla. Čte původní ctx pro limit nebo allowed options. Pro value_error/assertion_error a každý neznámý kód vrátí None. Proto ne všechny budoucí nebo dnes nepokryté vestavěné chyby musejí být české; následná větev je považuje za vlastní text.

**Souvislosti:** [Tvar a meze 422 odpovědi](../../api/validacni-chyby.md), [společný start serveru](../../technika/start-serveru.md), [diagnostika pro uživatele](../../uzivatel/diagnostika.md).

<a id="symbol-dc9c9acde940c69b"></a>
### `_builtin_problem.limit`

**ID:** `SYMBOL-dc9c9acde940c69b` · **Umístění:** `backend/utils/validation_messages.py:202`

```python
limit(key: str) -> str
```

Zformátuje konkrétní mez uvnitř textu chyby.

**Vstupy, výsledek, účinky a meze:** Z aktuálního ctx vybere požadovaný klíč a předá _fmt_number. Chybějící klíč tedy může vést k textu None, ne k dohledání skutečné meze ze schématu. Používají jej větve číselných a délkových omezení.

**Souvislosti:** [Tvar a meze 422 odpovědi](../../api/validacni-chyby.md), [společný start serveru](../../technika/start-serveru.md), [diagnostika pro uživatele](../../uzivatel/diagnostika.md).

<a id="symbol-a8601bf1ada7c71d"></a>
### `_own_message`

**ID:** `SYMBOL-a8601bf1ada7c71d` · **Umístění:** `backend/utils/validation_messages.py:274`

```python
_own_message(err: dict) -> str
```

Odstraní známý prefix Pydantic z vlastní validační věty.

**Vstupy, výsledek, účinky a meze:** Není-li msg string, vrátí obecnou českou větu. Jinak postupně odstraní úvodní Value error, a Assertion failed, a ořízne okraje. Prázdný nebo jen bílý string zůstane prázdný; nepřekládá angličtinu a nevkládá vlastní klinický výklad.

**Souvislosti:** [Tvar a meze 422 odpovědi](../../api/validacni-chyby.md), [společný start serveru](../../technika/start-serveru.md), [diagnostika pro uživatele](../../uzivatel/diagnostika.md).

<a id="symbol-c6b76e0f64c962ca"></a>
### `describe_error`

**ID:** `SYMBOL-c6b76e0f64c962ca` · **Umístění:** `backend/utils/validation_messages.py:291`

```python
describe_error(err: dict) -> dict
```

Vytvoří jednu lidskou zprávu a strojová pole pro validační chybu.

**Vstupy, výsledek, účinky a meze:** Pro typy s celým tělem vinput nastaví místní valueNone. U známého builtin spojí label, problém, akci a společný dovětek o dávce inzulinu; u ostatních ponechá vlastní text. Sjednotí whitespace. Vrací message/field/constraint/value/limit. Field může býtNone; raw value a limit projdou jsonable, nezkrátí se na 80. Potlačení místního value nedokládá odstranění input ze seznamu detail vyššího handleru.

**Souvislosti:** [Tvar a meze 422 odpovědi](../../api/validacni-chyby.md), [společný start serveru](../../technika/start-serveru.md), [diagnostika pro uživatele](../../uzivatel/diagnostika.md).

<a id="symbol-aa6bc8109342ad17"></a>
### `describe_validation_errors`

**ID:** `SYMBOL-aa6bc8109342ad17` · **Umístění:** `backend/utils/validation_messages.py:314`

```python
describe_validation_errors(errors: list[dict] | None) -> dict
```

Vybere hlavní chybu pro souhrnnou odpověď.

**Vstupy, výsledek, účinky a meze:** Prázdné/None chyby→obecná věta a čtyřiNone. Jinak přednost první chybě, kterou _builtin_problem nezná a která má msg typu str; to zahrnuje i prázdný string nebo neznámý vestavěný anglický kód. Pokud taková není, vezme první vstupní chybu. describe_error vytvoří výstup; při více chybách doplní počet a odkaz na detail. Nepřekládá ani nepřeskupuje celý seznam detail a neopravuje vstup.

**Souvislosti:** [Tvar a meze 422 odpovědi](../../api/validacni-chyby.md), [společný start serveru](../../technika/start-serveru.md), [diagnostika pro uživatele](../../uzivatel/diagnostika.md).

**Přezkum 22. října 2026:** celý příslušný změněný zdroj porovnán s přesnou starší revizí. Předchozí identity a doklady zachovány; nové cílené kontroly textů a identity oddělené od původních algoritmických kontrol. [Rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-kratke-zmeny-20261022).
