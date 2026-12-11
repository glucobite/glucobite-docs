# Reference měření nenalezených potravin

[Reference](../README.md) · [Provozní výklad](../../provoz/potraviny-nenalezeno.md) · [HTTP kontrakt](../../api/potraviny-nenalezeno.md)

19 karet:18 symbolů agregace včetně uzávěrů a jeden provozní handler.112 izolovaných kontrol původních těl, skutečné lokální JSON soubory jen v dokumentaci a FastAPI ASGI bez sítě. Ostatní části služby potravin mají samostatný rozsah.

## Modul `backend/services/food_lookup_service.py`

<a id="symbol-f974f0dae9ef9c91"></a>
### `_nenalezeno_cesta`

**ID:** `SYMBOL-f974f0dae9ef9c91` · **Umístění:** `backend/services/food_lookup_service.py:740`

```python
_nenalezeno_cesta() -> Path
```

Určí umístění souboru s agregovanými nenalezenými položkami.

**Vstupy, výsledek, účinky a meze:** Líně načte settings a vrátí Path(upload_dir).parent / food_not_found.json. Bez vytvoření adresáře či otevření souboru. Cesta vychází z konfigurace uploads; nemá samostatnou proměnnou. Používá ji čtení i zápis, takže testy musí přesměrovat upload_dir před prvním použitím.

**Souvislosti:** [Význam jmenovatelů a uložení](../../provoz/potraviny-nenalezeno.md), [provozní API](../../api/potraviny-nenalezeno.md) a [skener](../../technika/skener-potravin.md).

<a id="symbol-3850efe9d99f5d2a"></a>
### `_dnes`

**ID:** `SYMBOL-3850efe9d99f5d2a` · **Umístění:** `backend/services/food_lookup_service.py:745`

```python
_dnes() -> str
```

Vrátí den měření pro první a poslední výskyt položky.

**Vstupy, výsledek, účinky a meze:** Bez argumentů; datetime.now(timezone.utc).date().isoformat(). Jde o UTC den, nikoli časové pásmo člověka či serverové shell session. Nevytváří přesný čas události.

**Souvislosti:** [Význam jmenovatelů a uložení](../../provoz/potraviny-nenalezeno.md), [provozní API](../../api/potraviny-nenalezeno.md) a [skener](../../technika/skener-potravin.md).

<a id="symbol-237fa3ba12f9f46b"></a>
### `_prazdny_stav`

**ID:** `SYMBOL-237fa3ba12f9f46b` · **Umístění:** `backend/services/food_lookup_service.py:749`

```python
_prazdny_stav() -> dict
```

Připraví počáteční strukturu provozního počítadla.

**Vstupy, výsledek, účinky a meze:** Vrací nový dict verze=1, od=_dnes(), celkem se sken/hledani=0 a dvě prázdné mapy. Bez I/O. Při načtení chybějícího či vadného souboru tvoří základ, nikoli důkaz nulové skutečné poptávky.

**Souvislosti:** [Význam jmenovatelů a uložení](../../provoz/potraviny-nenalezeno.md), [provozní API](../../api/potraviny-nenalezeno.md) a [skener](../../technika/skener-potravin.md).

<a id="symbol-4ca46feca315af9b"></a>
### `ean_platny`

**ID:** `SYMBOL-4ca46feca315af9b` · **Umístění:** `backend/services/food_lookup_service.py:754`

```python
ean_platny(kod) -> str | None
```

Pustí do seznamu kód se správnou délkou a kontrolní číslicí.

**Vstupy, výsledek, účinky a meze:** Přijímá pouze str; trim a délka 8/12/13/14, isdigit. Tělo od konce váží střídavě3 a1, kontrola (10-sum%10)%10. Vrací trimovaný kód nebo None. Neověřuje existenci výrobku, vydání GTIN ani ASCII: celé nuly a převoditelné Unicode číslice projdou. Některé isdigit znaky nejsou int a vyvolají ValueError; obálka záznamu skenu ji zachytí.

**Souvislosti:** [Význam jmenovatelů a uložení](../../provoz/potraviny-nenalezeno.md), [provozní API](../../api/potraviny-nenalezeno.md) a [skener](../../technika/skener-potravin.md).

<a id="symbol-56617d16cc92f750"></a>
### `normalizuj_dotaz`

**ID:** `SYMBOL-56617d16cc92f750` · **Umístění:** `backend/services/food_lookup_service.py:766`

```python
normalizuj_dotaz(dotaz) -> str | None
```

Sjednotí textový klíč metriky a vyřadí některé podezřelé vstupy.

**Vstupy, výsledek, účinky a meze:** Str→NFC→lower→sloučení whitespace a trim. Délka pod 2 odmítnuta. Přítomnost @ nebo posloupnost 6+ číslic po odstranění whitespace, tečky, lomítka a pomlčky odmítne celý vstup. Teprve potom vezme prvních 60 znaků a trim. Zachová diakritiku i běžná jména/adresní texty; není úplnou anonymizací. Truncation může spojit odlišné dotazy.

**Souvislosti:** [Význam jmenovatelů a uložení](../../provoz/potraviny-nenalezeno.md), [provozní API](../../api/potraviny-nenalezeno.md) a [skener](../../technika/skener-potravin.md).

<a id="symbol-4af62819d0aee96a"></a>
### `_ocisti_polozku`

**ID:** `SYMBOL-4af62819d0aee96a` · **Umístění:** `backend/services/food_lookup_service.py:780`

```python
_ocisti_polozku(p) -> dict | None
```

Vybere podporovaná pole jednoho uloženého čítače.

**Vstupy, výsledek, účinky a meze:** Vstup musí být dict. Pocet/off_neodpovedel se převedou int; TypeError/ValueError→None, pocet<=0→None. Prvni/posledni musí být str, zkrátí se na 10 znaků bez validace data. Neodpovězené omezí do 0..pocet, neznámá pole zahodí. Float se truncuje, string číslo přijme, bool také; OverflowError z nekonečna tato funkce nechytá.

**Souvislosti:** [Význam jmenovatelů a uložení](../../provoz/potraviny-nenalezeno.md), [provozní API](../../api/potraviny-nenalezeno.md) a [skener](../../technika/skener-potravin.md).

<a id="symbol-7de662af5bb82996"></a>
### `_nenalezeno_stav`

**ID:** `SYMBOL-7de662af5bb82996` · **Umístění:** `backend/services/food_lookup_service.py:796`

```python
_nenalezeno_stav() -> dict
```

Na první použití načte soubor a potom vrací stejný stav z paměti.

**Vstupy, výsledek, účinky a meze:** Je-li globální stav nenull, vrátí jej bez I/O. Jinak základ _prazdny_stav, případný JSON dict: od string[:10], celkem int>=0, oba druhy jen dict. Klíč musí být platný a již normalizovaný, položka očištěná; prvních 2000 platných podle pořadí souboru, ne top podle četnosti. Verzi ze souboru neověřuje. Široká výjimka vytvoří varování jen s typem a ponechá dosud načtenou část. Nastaví stav i monotonic last-write; další čtení souboru do resetu/restartu není.

**Souvislosti:** [Význam jmenovatelů a uložení](../../provoz/potraviny-nenalezeno.md), [provozní API](../../api/potraviny-nenalezeno.md) a [skener](../../technika/skener-potravin.md).

<a id="symbol-0b349f0c164c4ab6"></a>
### `nenalezeno_zapis`

**ID:** `SYMBOL-0b349f0c164c4ab6` · **Umístění:** `backend/services/food_lookup_service.py:831`

```python
nenalezeno_zapis(vynutit: bool=False) -> bool
```

Uloží změněný stav výměnou dočasného souboru s omezením četnosti.

**Vstupy, výsledek, účinky a meze:** Vynutit defaultFalse. Bez načteného stavu nebo dirty vrátíFalse, stejně tak při uplynutí méně než 60s a bez force. Vytvoří rodič, zapíše JSON ensure_ascii=False/sort_keys=True do názvu.tmp, os.replace do cíle. Úspěch maže dirty a ukládá monotonic, vracíTrue. Chyba pouze varuje typem, dirty ponechá, ale čas posune a vrátíFalse. Force obchází interval, nikoli dirty. Není fsync ani zámek; selhání replace může nechat tmp. Volá se při záznamu, bez doloženého periodického/shutdown flush.

**Souvislosti:** [Význam jmenovatelů a uložení](../../provoz/potraviny-nenalezeno.md), [provozní API](../../api/potraviny-nenalezeno.md) a [skener](../../technika/skener-potravin.md).

<a id="symbol-803c85807f9e1f9b"></a>
### `_vyhod_nejslabsi`

**ID:** `SYMBOL-803c85807f9e1f9b` · **Umístění:** `backend/services/food_lookup_service.py:855`

```python
_vyhod_nejslabsi(tabulka: dict) -> None
```

Uvolní jednu položku při dosažení stropu seznamu.

**Vstupy, výsledek, účinky a meze:** Mění předanou mapu in-place: odstraní minimum podle pocet, posledni, klíč. Data porovnává lexikograficky; při shodě počtu a dne rozhoduje klíč. Prázdná mapa vyvolá ValueError. Celkové počítadlo požadavků se nezmenší; historie odstraněné položky je ztracena.

**Souvislosti:** [Význam jmenovatelů a uložení](../../provoz/potraviny-nenalezeno.md), [provozní API](../../api/potraviny-nenalezeno.md) a [skener](../../technika/skener-potravin.md).

<a id="symbol-5430d08db200a357"></a>
### `_vyhod_nejslabsi.lambda#1`

**ID:** `SYMBOL-5430d08db200a357` · **Umístění:** `backend/services/food_lookup_service.py:856`

```python
lambda k
```

Sestaví stabilní klíč pro výběr položky k odstranění.

**Vstupy, výsledek, účinky a meze:** Vstup k z vnější tabulky; tuple(tab[k].pocet,tab[k].posledni,k). Vzestupné minimum zvýhodní odstranění nejméně četného a nejstaršího záznamu; chybějící pole se neobnovují. Bez samostatného I/O.

**Souvislosti:** [Význam jmenovatelů a uložení](../../provoz/potraviny-nenalezeno.md), [provozní API](../../api/potraviny-nenalezeno.md) a [skener](../../technika/skener-potravin.md).

<a id="symbol-ecc99da1a7188e57"></a>
### `_zapocti`

**ID:** `SYMBOL-ecc99da1a7188e57` · **Umístění:** `backend/services/food_lookup_service.py:860`

```python
_zapocti(druh: str, klic: str | None, *, nenalezeno: bool, off_odpovedel: bool) -> None
```

Zvýší jmenovatel a případně čítač nenalezené položky.

**Vstupy, výsledek, účinky a meze:** Druh určuje mapu a jmenovatel; klic může býtNone. Celkem se zvýší vždy a dirty=True. Pouze nenalezeno AND klic založí/aktualizuje řádek, před novým při stropu vyřadí nejslabší. Nastaví první/poslední UTC den, zvýší pocet a při !off_odpovedel také neodpovězené. Nakonec zkusí intervalový zápis. Nevaliduje druh ani normalizaci; to dělají veřejné obálky. Nemá transakční rollback při výjimce.

**Souvislosti:** [Význam jmenovatelů a uložení](../../provoz/potraviny-nenalezeno.md), [provozní API](../../api/potraviny-nenalezeno.md) a [skener](../../technika/skener-potravin.md).

<a id="symbol-1b1f8315bcc7bc66"></a>
### `zaznamenej_sken`

**ID:** `SYMBOL-1b1f8315bcc7bc66` · **Umístění:** `backend/services/food_lookup_service.py:880`

```python
zaznamenej_sken(ean: str, stav: str) -> None
```

Zaznamená výsledek dokončeného skenu bez uživatelské identity.

**Vstupy, výsledek, účinky a meze:** Stav limit okamžitě vynechá včetně jmenovatele. Jinak normalizuje EAN a zavolá _zapocti; nenalezeno jsou stavy nenalezeno/off_neodpovedel, potvrzená odpověď jen nenalezeno. Cache/off a jiné stavy zvýší pouze celkem. Neplatný kód s návratemNone zvýší jmenovatel, výjimka převodu před _zapocti nikoli. Catch Exception varuje typem; logger samotný nemá zvláštní ochranu.

**Souvislosti:** [Význam jmenovatelů a uložení](../../provoz/potraviny-nenalezeno.md), [provozní API](../../api/potraviny-nenalezeno.md) a [skener](../../technika/skener-potravin.md).

<a id="symbol-be417107a3be3c9a"></a>
### `zaznamenej_hledani`

**ID:** `SYMBOL-be417107a3be3c9a` · **Umístění:** `backend/services/food_lookup_service.py:896`

```python
zaznamenej_hledani(dotaz: str, pocet_vysledku: int, off_stav: str) -> None
```

Zaznamená nulu výsledků po úplném serverovém hledání včetně doplňku USDA.

**Vstupy, výsledek, účinky a meze:** Normalizuje dotaz a vždy volá _zapocti. Nenalezeno je přesně pocet_vysledku==0; potvrzená odpověď jen off_stav==odpovedel. Limit hledání se na rozdíl od limitu skenu počítá do celkem i nenalezené položky s neodpovězením. Filtrovaný dotaz se do seznamu neuloží, jmenovatel se zvýší. Chyby zachytí a varuje typem.

**Souvislosti:** [Význam jmenovatelů a uložení](../../provoz/potraviny-nenalezeno.md), [provozní API](../../api/potraviny-nenalezeno.md) a [skener](../../technika/skener-potravin.md).

<a id="symbol-a584c81a84352f50"></a>
### `nenalezeno_prehled`

**ID:** `SYMBOL-a584c81a84352f50` · **Umístění:** `backend/services/food_lookup_service.py:906`

```python
nenalezeno_prehled(top: int=50) -> dict
```

Vytvoří čtecí souhrn paměťových čítačů a nejčastější položky.

**Vstupy, výsledek, účinky a meze:** Top default 50, zde bez validace; může být 0 nebo záporné Python slice. Vrací od, kopii celkem, počty unikátních uchovaných klíčů, součty jejich výskytů, seznamy sken/hledani, strop 2000 a poznámku. Top omezuje seznamy, nikoli součty. Smazané nejslabší položky v součtech chybí. Nezapisuje, ale první volání může načíst soubor. Každá položka je nová plochá mapa, takže změna odpovědi nemění původní čítače.

**Souvislosti:** [Význam jmenovatelů a uložení](../../provoz/potraviny-nenalezeno.md), [provozní API](../../api/potraviny-nenalezeno.md) a [skener](../../technika/skener-potravin.md).

<a id="symbol-3e6443b4d2a036f5"></a>
### `nenalezeno_prehled._seznam`

**ID:** `SYMBOL-3e6443b4d2a036f5` · **Umístění:** `backend/services/food_lookup_service.py:910`

```python
_seznam(druh: str, pole: str) -> list[dict]
```

Sestaví jeden seřazený výřez pro kódy nebo dotazy.

**Vstupy, výsledek, účinky a meze:** Uzávěr používá stav/top; druh a název identifikačního pole ean/dotaz. Pořadí četnost sestupně, novější poslední den první, klíč vzestupně. Vezme [:top] a přidá pocet_off_odpovedel=pocet-off_neodpovedel. Jde o potvrzené odpovědi v nenalezené podmnožině, nikoli všechny úspěšné nálezy.

**Souvislosti:** [Význam jmenovatelů a uložení](../../provoz/potraviny-nenalezeno.md), [provozní API](../../api/potraviny-nenalezeno.md) a [skener](../../technika/skener-potravin.md).

<a id="symbol-9359061c43344316"></a>
### `nenalezeno_prehled._seznam.lambda#1`

**ID:** `SYMBOL-9359061c43344316` · **Umístění:** `backend/services/food_lookup_service.py:912`

```python
lambda k
```

Určí pořadí položek provozního přehledu.

**Vstupy, výsledek, účinky a meze:** Tuple(-pocet,_neg_den(posledni),k) se řadí vzestupně. Negované znaky dne obracejí lexikografické pořadí ISO textu. Neprobíhá parsování kalendáře ani řazení podle prvního výskytu.

**Souvislosti:** [Význam jmenovatelů a uložení](../../provoz/potraviny-nenalezeno.md), [provozní API](../../api/potraviny-nenalezeno.md) a [skener](../../technika/skener-potravin.md).

<a id="symbol-64e97b4107d9d6b5"></a>
### `_neg_den`

**ID:** `SYMBOL-64e97b4107d9d6b5` · **Umístění:** `backend/services/food_lookup_service.py:932`

```python
_neg_den(den: str) -> tuple
```

Převede text dne na obrácený lexikografický řadicí klíč.

**Vstupy, výsledek, účinky a meze:** Vrací tuple(-ord(c) for c in den). Neověřuje datum ani pásmo a není aritmetickým počtem dnů. Platný ISO YYYY-MM-DD tak řadí novější první; neplatné texty se pouze mechanicky seřadí.

**Souvislosti:** [Význam jmenovatelů a uložení](../../provoz/potraviny-nenalezeno.md), [provozní API](../../api/potraviny-nenalezeno.md) a [skener](../../technika/skener-potravin.md).

<a id="symbol-3c5fd58bdb98c227"></a>
### `_nenalezeno_reset`

**ID:** `SYMBOL-3c5fd58bdb98c227` · **Umístění:** `backend/services/food_lookup_service.py:937`

```python
_nenalezeno_reset() -> None
```

Zapomene pracovní stav pro izolované ověření.

**Vstupy, výsledek, účinky a meze:** Globální stav=None, dirty=False, last-write=0.0. Soubor nemaže ani nepřepisuje; další použití jej znovu načte. Neuložené změny v paměti tím zaniknou. Není veřejná operace resetování statistiky.

**Souvislosti:** [Význam jmenovatelů a uložení](../../provoz/potraviny-nenalezeno.md), [provozní API](../../api/potraviny-nenalezeno.md) a [skener](../../technika/skener-potravin.md).

## Modul `backend/routers/foods.py`

<a id="symbol-1b6fb166635c6203"></a>
### `food_not_found_report`

**ID:** `SYMBOL-1b6fb166635c6203` · **Umístění:** `backend/routers/foods.py:150`

```python
food_not_found_report(top: int=Query(default=50, ge=1, le=500, description='Kolik položek na druh'), x_api_key: str | None=Header(None, alias='X-API-Key')) -> dict
```

Vrátí provozní souhrn jen držiteli správného stavového API klíče.

**Vstupy, výsledek, účinky a meze:** GET /api/v1/foods/ops/not-found. Top query default 50,1..500; hlavička X-API-Key formálně nepovinná, za běhu však požadovaná neprázdná a rovná nakonfigurovanému STATUS_API_KEY. Nenastavený klíč odmítá. Porovnání compare_digest nad UTF-8bytes zabrání TypeError pro neASCII; neplatný klíč 401 invalid_api_key, vadné query 422. Vrací přímo nenalezeno_prehled bez DB, osobního Bearer nebo admin dependency. Sám nepřidává no-store ani obálku freshness a nezachytí neočekávanou výjimku přehledu. Odlišná nová cesta dohledu používá service+admin.

**Souvislosti:** [Význam jmenovatelů a uložení](../../provoz/potraviny-nenalezeno.md), [provozní API](../../api/potraviny-nenalezeno.md) a [skener](../../technika/skener-potravin.md).


**Platnost dotčených modulů:** kompletní změněné zdroje byly porovnány 22. října 2026. Starší nezměněné větve mají zachovaný rozsah a důkazy; [nové cílené výsledky](../../vyvoj/overeni-dokumentace.md#overeni-hledani-omezovac) se nepovažují za celý Flutter ani úplný projektový test.
