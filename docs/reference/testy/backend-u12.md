# Reference serverových testů U12

[Reference](../README.md) · [Výklad testů a jejich mezí](../../vyvoj/testy-backendu-u12.md)

122 významových karet pěti celých testových modulů. Pouze statický přezkum; žádný nový pytest běh ani DB fixture. Každý helper má vlastní kartu, včetně náhrad a anonymních callbacků.

## Modul `backend/tests/test_u12_suggest_meal_id_2026_10_18.py`

<a id="symbol-87f486f011729a9d"></a>
### `_bez_volatilnich`

**ID:** `SYMBOL-87f486f011729a9d` · **Umístění:** `backend/tests/test_u12_suggest_meal_id_2026_10_18.py:41`

```python
_bez_volatilnich(x)
```

Odstraní proměnlivá pole pro porovnání odpovědí návrhu.

**Vstupy, výsledek, účinky a meze:** Rekurzivně projde dict a list; v každém dict vyřadí suggestion_id, generated_at, expires_at, id a created_at. Ostatní hodnoty vrátí beze změny. Vytváří nové kontejnery, neporovnává typy nebo toleranci čísel. Volá závěrečný test shody variant; vyřazení ID v libovolné hloubce rozšiřuje rozsah ignorovaných rozdílů. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-442c603e2167fb52"></a>
### `_telo`

**ID:** `SYMBOL-442c603e2167fb52` · **Umístění:** `backend/tests/test_u12_suggest_meal_id_2026_10_18.py:49`

```python
_telo(meal_id: int) -> dict
```

Sestaví syntetický požadavek návrhu s určeným ID jídla.

**Vstupy, výsledek, účinky a meze:** Vrátí meal_id, porci 1, sacharidy 40g, CGM7mmol/L, IOB0U, stable a cgm_fresh true; čas je skutečné nyní v UTC. Každé volání může mít jiný čas, neexistuje zde zmrazený clock. Používají všechny čtyři API testy; nejde o doporučené vstupy pro člověka. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-6239c3eee28abb80"></a>
### `_profil`

**ID:** `SYMBOL-6239c3eee28abb80` · **Umístění:** `backend/tests/test_u12_suggest_meal_id_2026_10_18.py:58`

```python
_profil(db, user_id: int) -> None
```

Přidá jednoduchý profil testovaného účtu.

**Vstupy, výsledek, účinky a meze:** Do dodané session vloží UserProfile s user_id, ICR10g/U a manuálním ISF2mmol/L/U; await flush, bez vlastního commitu nebo úklidu. Opírá se o izolaci vnější fixture. Hodnoty jsou syntetické. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-a2c9ab56c80dc9fe"></a>
### `_jidlo`

**ID:** `SYMBOL-a2c9ab56c80dc9fe` · **Umístění:** `backend/tests/test_u12_suggest_meal_id_2026_10_18.py:63`

```python
_jidlo(db, user_id: int, nazev: str) -> Meal
```

Vytvoří kategorii a jídlo vlastněné určeným testovým uživatelem.

**Vstupy, výsledek, účinky a meze:** Nejdřív přidá aktivní kategorii s názvem od nazev a flush kvůli ID. Pak jídlo s náhodným krátkým UUID klíčem, jednou porcí,40g sacharidů a kategorií/snapshotem; druhý flush a vrátí ORM objekt. Neprovádí commit ani výmaz. Používá se pro vlastní i cizí účet. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-f99a8e5210259933"></a>
### `_cizi_uzivatel`

**ID:** `SYMBOL-f99a8e5210259933` · **Umístění:** `backend/tests/test_u12_suggest_meal_id_2026_10_18.py:82`

```python
_cizi_uzivatel(db) -> User
```

Vloží druhý aktivní neadministrátorský účet do testové session.

**Vstupy, výsledek, účinky a meze:** Náhodné krátké UUID odlišuje e-mail a username, heslo projde původním hash_password. Add a flush bez commitu, vrací User. Tento helper zapisuje, proto nebyl spuštěn proti skutečnému prostředí a nelze jej považovat za čistou datovou konstantu. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-782b1220498de252"></a>
### `_ulozene_meal_id`

**ID:** `SYMBOL-782b1220498de252` · **Umístění:** `backend/tests/test_u12_suggest_meal_id_2026_10_18.py:94`

```python
_ulozene_meal_id(db, suggestion_id)
```

Přečte vazbu uloženého návrhu na jídlo.

**Vstupy, výsledek, účinky a meze:** Neprázdné suggestion_id vynutí assert, potom SELECT BolusSuggestion.meal_id WHERE id a scalar_one. Vyžaduje právě jeden řádek; null sloupce vrací jako None, chybějící/duplicitní řádek je chyba. Ověřuje databázovou vazbu vedle HTTP odpovědi. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-e5686734ed2ef0e8"></a>
### `test_suggest_neexistujici_jidlo_200_varovani_a_null_2026_10_18`

**ID:** `SYMBOL-e5686734ed2ef0e8` · **Umístění:** `backend/tests/test_u12_suggest_meal_id_2026_10_18.py:102`

```python
test_suggest_neexistujici_jidlo_200_varovani_a_null_2026_10_18(client: AsyncClient, auth_headers, db, test_user)
```

Požaduje výpočet bez připojení neexistujícího jídla.

**Vstupy, výsledek, účinky a meze:** Založí profil, POST s pevným vzdáleným ID. Očekává 200, meal_not_found přesně true, české varování a NULL ve skutečné vazbě návrhu přes helper. Závisí na client/auth_headers/db/test_user fixture; nedokládá se pouhým čtením názvu. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-55746ac33a1db65b"></a>
### `test_suggest_cizi_jidlo_200_varovani_a_null_2026_10_18`

**ID:** `SYMBOL-55746ac33a1db65b` · **Umístění:** `backend/tests/test_u12_suggest_meal_id_2026_10_18.py:115`

```python
test_suggest_cizi_jidlo_200_varovani_a_null_2026_10_18(client: AsyncClient, auth_headers, db, test_user)
```

Požaduje odmítnutí vazby na jídlo jiného účtu bez zrušení návrhu.

**Vstupy, výsledek, účinky a meze:** Založí profil i druhého uživatele a jeho jídlo. POST musí dát 200/flag/varování, nesmí obsahovat zvolený tajný název jídla a uložená vazba má být NULL. Absence jednoho názvu není univerzální kontrolou každého možného úniku. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-cc189fa9204e3e0a"></a>
### `test_suggest_vlastni_jidlo_beze_zmeny_2026_10_18`

**ID:** `SYMBOL-cc189fa9204e3e0a` · **Umístění:** `backend/tests/test_u12_suggest_meal_id_2026_10_18.py:131`

```python
test_suggest_vlastni_jidlo_beze_zmeny_2026_10_18(client: AsyncClient, auth_headers, db, test_user)
```

Chrání zachování vazby na vlastní existující jídlo.

**Vstupy, výsledek, účinky a meze:** Založí profil a vlastní jídlo, očekává 200, meal_not_found false, absenci daného varování a přesné ID ve vazbě návrhu. Neověřuje celou matematiku ani úpravy jídla v souběhu. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-dbe54881aa329263"></a>
### `test_suggest_cisla_stejna_se_spatnym_meal_id_i_bez_jidla_2026_10_18`

**ID:** `SYMBOL-dbe54881aa329263` · **Umístění:** `backend/tests/test_u12_suggest_meal_id_2026_10_18.py:145`

```python
test_suggest_cisla_stejna_se_spatnym_meal_id_i_bez_jidla_2026_10_18(client: AsyncClient, auth_headers, db, test_user)
```

Porovná odpověď s chybným ID proti variantě bez katalogového jídla.

**Vstupy, výsledek, účinky a meze:** Základ meal_id0 musí mít flag false a nenull dávku. Pro neexistující i cizí ID vyžaduje varování jako poslední položku, odstraní jej a sjednotí flag; po rekurzivním odstranění volatilních polí musí být celá odpověď rovna základu. Dávku i confidence porovná ještě samostatně. Není to nezávislý důkaz správnosti vzorce, ale regresní ekvivalence těchto variant. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

## Modul `backend/tests/test_u12_hledani_off_nedostupne_2026_10_18.py`

<a id="symbol-c1d0c450f0c41e73"></a>
### `_Vysledek`

**ID:** `SYMBOL-c1d0c450f0c41e73` · **Umístění:** `backend/tests/test_u12_hledani_off_nedostupne_2026_10_18.py:37`

```python
_Vysledek()
```

Napodobí prázdný výsledek místního katalogu.

**Vstupy, výsledek, účinky a meze:** scalars vrací self, all nový prázdný seznam. Neprovádí filtrování podle dotazu ani řádkové typování; používá _FakeDB.execute. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-9c5d091defab4556"></a>
### `_Vysledek.scalars`

**ID:** `SYMBOL-9c5d091defab4556` · **Umístění:** `backend/tests/test_u12_hledani_off_nedostupne_2026_10_18.py:38`

```python
scalars(self)
```

Poskytne fluent rozhraní falešného výsledku.

**Vstupy, výsledek, účinky a meze:** Bez argumentů vrátí stejný objekt. Následující all vždy vrací prázdno; nedokládá SQL scalars skutečné session. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-85cebfb86f319649"></a>
### `_Vysledek.all`

**ID:** `SYMBOL-85cebfb86f319649` · **Umístění:** `backend/tests/test_u12_hledani_off_nedostupne_2026_10_18.py:41`

```python
all(self)
```

Vrátí prázdný katalog.

**Vstupy, výsledek, účinky a meze:** Nový prázdný list bez I/O. Tím testy nemají položky z této místní DB větve. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-f8b7f9922cfe1fa3"></a>
### `_FakeDB`

**ID:** `SYMBOL-f8b7f9922cfe1fa3` · **Umístění:** `backend/tests/test_u12_hledani_off_nedostupne_2026_10_18.py:45`

```python
_FakeDB()
```

Zastoupí katalogovou session bez ukládání.

**Vstupy, výsledek, účinky a meze:** execute vždy _Vysledek, add/commit no-op. Nemá transakce, souběh, skutečné cache řádky ani rollback; nepokrývá chybu DB. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-5f9127d9e9b4192e"></a>
### `_FakeDB.execute`

**ID:** `SYMBOL-5f9127d9e9b4192e` · **Umístění:** `backend/tests/test_u12_hledani_off_nedostupne_2026_10_18.py:48`

```python
execute(self, *a, **k)
```

Ignoruje SQL a vrátí prázdný výsledek.

**Vstupy, výsledek, účinky a meze:** Přijme libovolné args/kwargs, vrátí novou _Vysledek. Netestuje správnost WHERE ani parametrů. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-3c6ec63574b8c5ae"></a>
### `_FakeDB.add`

**ID:** `SYMBOL-3c6ec63574b8c5ae` · **Umístění:** `backend/tests/test_u12_hledani_off_nedostupne_2026_10_18.py:51`

```python
add(self, o)
```

Pohltí pokus přidat katalogový objekt.

**Vstupy, výsledek, účinky a meze:** Vstup o ignoruje, neuchovává objekt a vrací None. Testy tedy nedokládají cache write. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-b8931c2031391dd7"></a>
### `_FakeDB.commit`

**ID:** `SYMBOL-b8931c2031391dd7` · **Umístění:** `backend/tests/test_u12_hledani_off_nedostupne_2026_10_18.py:54`

```python
commit(self)
```

Poskytne asynchronní no-op commit.

**Vstupy, výsledek, účinky a meze:** Vrací None bez trvalého účinku, chyby nebo počítadla. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-d216fcb5177ff7e5"></a>
### `_Odp`

**ID:** `SYMBOL-d216fcb5177ff7e5` · **Umístění:** `backend/tests/test_u12_hledani_off_nedostupne_2026_10_18.py:58`

```python
_Odp()
```

Nese připravený status a JSON tělo falešného OFF přenosu.

**Vstupy, výsledek, účinky a meze:** Nejde o httpx.Response; nemá hlavičky ani raise_for_status. Používá ji vnořený HTTP klient. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-b4129474c9be491f"></a>
### `_Odp.__init__`

**ID:** `SYMBOL-b4129474c9be491f` · **Umístění:** `backend/tests/test_u12_hledani_off_nedostupne_2026_10_18.py:59`

```python
__init__(self, status_code, body)
```

Uloží status a tělo odpovědi.

**Vstupy, výsledek, účinky a meze:** status_code a _body přejme přímo, bez validace a kopie. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-fdf893528d92872f"></a>
### `_Odp.json`

**ID:** `SYMBOL-fdf893528d92872f` · **Umístění:** `backend/tests/test_u12_hledani_off_nedostupne_2026_10_18.py:63`

```python
json(self)
```

Vrátí připravené tělo bez dekódování.

**Vstupy, výsledek, účinky a meze:** Vrací původní _body, takže netestuje neplatné JSON nebo selhání dekódování. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-2dd4a5fe3fc9a529"></a>
### `_off`

**ID:** `SYMBOL-2dd4a5fe3fc9a529` · **Umístění:** `backend/tests/test_u12_hledani_off_nedostupne_2026_10_18.py:67`

```python
_off(*, chyba=None, status=200, produkty=())
```

Vytvoří třídu klienta pro úspěch či chybu OFF.

**Vstupy, výsledek, účinky a meze:** Keyword chyba, status default 200 a produkty default prázdné uzavře ve třídě _K. Vrací třídu, kterou monkeypatch dosadí za AsyncClient. Žádná síť se v této náhradě nevolá. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-a0927b553a0d1149"></a>
### `_off._K`

**ID:** `SYMBOL-a0927b553a0d1149` · **Umístění:** `backend/tests/test_u12_hledani_off_nedostupne_2026_10_18.py:68`

```python
_K()
```

Napodobí async HTTP klienta s jediným připraveným výsledkem.

**Vstupy, výsledek, účinky a meze:** Konstruktor ignoruje konfiguraci, context manager vrací self/nepotlačí chyby, get vrátí seznam produktů nebo vyhodí dodanou chybu. Neověřuje URL a skutečný timeout. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-73af610035e4ae2a"></a>
### `_off._K.__init__`

**ID:** `SYMBOL-73af610035e4ae2a` · **Umístění:** `backend/tests/test_u12_hledani_off_nedostupne_2026_10_18.py:69`

```python
__init__(self, *a, **k)
```

Pohltí konfiguraci náhradního klienta.

**Vstupy, výsledek, účinky a meze:** Libovolné args/kwargs ignoruje. Není testem nastaveného timeoutu nebo limitu spojení. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-13d6ec7fa060523b"></a>
### `_off._K.__aenter__`

**ID:** `SYMBOL-13d6ec7fa060523b` · **Umístění:** `backend/tests/test_u12_hledani_off_nedostupne_2026_10_18.py:72`

```python
__aenter__(self)
```

Zpřístupní náhradního klienta v async with.

**Vstupy, výsledek, účinky a meze:** Asynchronně vrátí self bez otevírání spojení. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-adcd24a108f5f362"></a>
### `_off._K.__aexit__`

**ID:** `SYMBOL-adcd24a108f5f362` · **Umístění:** `backend/tests/test_u12_hledani_off_nedostupne_2026_10_18.py:75`

```python
__aexit__(self, *a)
```

Ukončí náhradní HTTP kontext bez potlačení chyby.

**Vstupy, výsledek, účinky a meze:** Vrací False, argumenty ignoruje, nic nezavírá. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-6f26a5f8d0f74b64"></a>
### `_off._K.get`

**ID:** `SYMBOL-6f26a5f8d0f74b64` · **Umístění:** `backend/tests/test_u12_hledani_off_nedostupne_2026_10_18.py:78`

```python
get(self, url, params=None, headers=None)
```

Vrátí připravené produkty nebo přesnou injektovanou výjimku.

**Vstupy, výsledek, účinky a meze:** URL, params a headers nevyhodnocuje. Pokud chyba není None, vyhodí ji; jinak vrátí _Odp(status,{products:list(produkty)}). Nekontroluje čas, rate limit ani autentizaci. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-a0c52ba9d7f69b8b"></a>
### `_cisty_stav`

**ID:** `SYMBOL-a0c52ba9d7f69b8b` · **Umístění:** `backend/tests/test_u12_hledani_off_nedostupne_2026_10_18.py:87`

```python
_cisty_stav(monkeypatch)
```

Připraví vybrané globální podmínky hledání pro každý test.

**Vstupy, výsledek, účinky a meze:** Autouse fixture resetuje _off_search_times na nový list, odstraní USDA_API_KEY a nahradí zaznamenej_hledani no-opem. Monkeypatch obnoví zásahy; fixture sama nečistí všechny možné katalogové cache nebo konfigurace importovaného procesu. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-6574d08c5a58becb"></a>
### `_cisty_stav.lambda#1`

**ID:** `SYMBOL-6574d08c5a58becb` · **Umístění:** `backend/tests/test_u12_hledani_off_nedostupne_2026_10_18.py:90`

```python
lambda *a, **k
```

Vypne ukládání evidence hledání.

**Vstupy, výsledek, účinky a meze:** Přijímá libovolné args/kwargs a vrátí None; neověřuje metriky nenalezených potravin. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-7cf4330dd13977d6"></a>
### `_hledej`

**ID:** `SYMBOL-7cf4330dd13977d6` · **Umístění:** `backend/tests/test_u12_hledani_off_nedostupne_2026_10_18.py:93`

```python
_hledej(q='rohlík')
```

Vyvolá routerový handler přímo nad prázdnou session.

**Vstupy, výsledek, účinky a meze:** Použije q s výchozím rohlík, limit 20 a _FakeDB. Není HTTP požadavek a neprovádí validaci query ani dependency FastAPI. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-e1e9df8b7fdddcc0"></a>
### `test_off_timeout_hlasi_nedostupny_zdroj_2026_10_18`

**ID:** `SYMBOL-e1e9df8b7fdddcc0` · **Umístění:** `backend/tests/test_u12_hledani_off_nedostupne_2026_10_18.py:97`

```python
test_off_timeout_hlasi_nedostupny_zdroj_2026_10_18(monkeypatch)
```

Požaduje výslovný příznak při timeoutu OFF.

**Vstupy, výsledek, účinky a meze:** Dosadí ReadTimeout; výsledky mají být prázdné/total0, source_unavailable true a reason off_unavailable; základní tři klíče musí zůstat. Netestuje zde skutečný síťový timeout ani HTTP 200, protože volá tělo handleru přímo. Původní tělo tohoto projektového testu bylo při přezkumu 22. října vykonané s výslovnými paměťovými náhradami importů, sítě a DB; nejde o úplný běh projektu přes pytest.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-1d62fdd449bba262"></a>
### `test_off_503_hlasi_nedostupny_zdroj_2026_10_18`

**ID:** `SYMBOL-1d62fdd449bba262` · **Umístění:** `backend/tests/test_u12_hledani_off_nedostupne_2026_10_18.py:106`

```python
test_off_503_hlasi_nedostupny_zdroj_2026_10_18(monkeypatch)
```

Požaduje stejný příznak při odpovědi OFF 503.

**Vstupy, výsledek, účinky a meze:** Fake status 503; kontroluje flag a reason. Nezahrnuje všechny kódy 4xx/5xx nebo částečné lokální výsledky. Původní tělo tohoto projektového testu bylo při přezkumu 22. října vykonané s výslovnými paměťovými náhradami importů, sítě a DB; nejde o úplný běh projektu přes pytest.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-9de57175f423622d"></a>
### `test_off_odpovedel_prazdne_tvar_beze_zmeny_2026_10_18`

**ID:** `SYMBOL-9de57175f423622d` · **Umístění:** `backend/tests/test_u12_hledani_off_nedostupne_2026_10_18.py:112`

```python
test_off_odpovedel_prazdne_tvar_beze_zmeny_2026_10_18(monkeypatch)
```

Odlišuje prázdný úspěch OFF od výpadku.

**Vstupy, výsledek, účinky a meze:** Fake 200 s prázdnými produkty; přesná množina klíčů musí být results,total,sources. Samostatně neověřuje všechny jejich hodnoty. Původní tělo tohoto projektového testu bylo při přezkumu 22. října vykonané s výslovnými paměťovými náhradami importů, sítě a DB; nejde o úplný běh projektu přes pytest.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).


<a id="symbol-bb5ddb87497dde66"></a>
### `test_vlastni_omezovac_hlasi_duvod_2026_10_18.lambda#1`

**ID:** `SYMBOL-bb5ddb87497dde66` · **Umístění:** `backend/tests/test_u12_hledani_off_nedostupne_2026_10_18.py:125`

```python
lambda
```

Vynutí zamítnutí místního pokusu OFF.

**Vstupy, výsledek, účinky a meze:** Bez argumentů vrátí False; nezkouší skutečné počítadlo 10/min. Původní tělo tohoto projektového testu bylo při přezkumu 22. října vykonané s výslovnými paměťovými náhradami importů, sítě a DB; nejde o úplný běh projektu přes pytest.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

## Modul `backend/tests/test_u12_consent_seed_pri_startu_2026_10_18.py`

<a id="symbol-c2770a3ef927968a"></a>
### `_radky_jako_produkce`

**ID:** `SYMBOL-c2770a3ef927968a` · **Umístění:** `backend/tests/test_u12_consent_seed_pri_startu_2026_10_18.py:47`

```python
_radky_jako_produkce() -> list[dict]
```

Vytvoří očekávané aktivní řádky z veřejného katalogu souhlasů.

**Vstupy, výsledek, účinky a meze:** Volá chk.ocekavane_radky(DATA), vyžaduje neprázdný výsledek a přidá is_active true. Název neznamená čtení produkční databáze; jde o syntetický seznam podle katalogu. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-d4fa5f19a2dc5d48"></a>
### `_radky_cista_instalace`

**ID:** `SYMBOL-d4fa5f19a2dc5d48` · **Umístění:** `backend/tests/test_u12_consent_seed_pri_startu_2026_10_18.py:53`

```python
_radky_cista_instalace() -> list[dict]
```

Připraví model starých řádků pro test automatického doplnění.

**Vstupy, výsledek, účinky a meze:** Pro očekávané položky jiné než verze 1 vytvoří verzi 1 s nulovým 64znakovým hashem a aktivitou true. Nepřebírá skutečné SQL migrací ani všechny historické texty. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-e0832d45ceefb93f"></a>
### `_Session`

**ID:** `SYMBOL-e0832d45ceefb93f` · **Umístění:** `backend/tests/test_u12_consent_seed_pri_startu_2026_10_18.py:60`

```python
_Session()
```

Zastoupí session sdíleným slovníkem počtů a řádků.

**Vstupy, výsledek, účinky a meze:** Kontext vrací self, chyby nepotlačí, commit pouze zvýší počítadlo; rollback no-op. Neprovádí SQL ani atomickou transakci. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-6656c2cb3578426a"></a>
### `_Session.__init__`

**ID:** `SYMBOL-6656c2cb3578426a` · **Umístění:** `backend/tests/test_u12_consent_seed_pri_startu_2026_10_18.py:61`

```python
__init__(self, stav: dict)
```

Připojí sdílený scénářový slovník.

**Vstupy, výsledek, účinky a meze:** stav uloží přímo; všechny instance od fixture používají tentýž objekt. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-767465183d1c7906"></a>
### `_Session.__aenter__`

**ID:** `SYMBOL-767465183d1c7906` · **Umístění:** `backend/tests/test_u12_consent_seed_pri_startu_2026_10_18.py:64`

```python
__aenter__(self)
```

Vrátí připravenou testovou session.

**Vstupy, výsledek, účinky a meze:** Asynchronní self bez připojení. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-3559f4d1df6d31a5"></a>
### `_Session.__aexit__`

**ID:** `SYMBOL-3559f4d1df6d31a5` · **Umístění:** `backend/tests/test_u12_consent_seed_pri_startu_2026_10_18.py:67`

```python
__aexit__(self, *a)
```

Nechá chybu projít z testového kontextu.

**Vstupy, výsledek, účinky a meze:** Vrací False, bez zavírání či rollbacku. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-8215d2148cf64ff9"></a>
### `_Session.commit`

**ID:** `SYMBOL-8215d2148cf64ff9` · **Umístění:** `backend/tests/test_u12_consent_seed_pri_startu_2026_10_18.py:70`

```python
commit(self)
```

Započte požadavek commitu.

**Vstupy, výsledek, účinky a meze:** Zvýší stav[commity]; není fyzické uložení a nezkouší chybu. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-e85da43dfa0be81e"></a>
### `_Session.rollback`

**ID:** `SYMBOL-e85da43dfa0be81e` · **Umístění:** `backend/tests/test_u12_consent_seed_pri_startu_2026_10_18.py:73`

```python
rollback(self)
```

Poskytne nečinný rollback.

**Vstupy, výsledek, účinky a meze:** Asynchronní None, nevrací změny slovníku. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-5d80125af987b655"></a>
### `svet`

**ID:** `SYMBOL-5d80125af987b655` · **Umístění:** `backend/tests/test_u12_consent_seed_pri_startu_2026_10_18.py:78`

```python
svet(monkeypatch)
```

Připraví RAM svět pro orchestraci doplnění souhlasů.

**Vstupy, výsledek, účinky a meze:** Fixture monkeypatch nahrazuje chk.nacti_radky a seed.upsert_texty; stav má řádky a dva čítače, tovarna vyrábí _Session. Zkoumá orchestraci cs.zajisti_texty_souhlasu; skutečný upsert je nahrazen a jeho pravidla tím nejsou testována. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-2d3ec69d6ace393b"></a>
### `svet._nacti`

**ID:** `SYMBOL-2d3ec69d6ace393b` · **Umístění:** `backend/tests/test_u12_consent_seed_pri_startu_2026_10_18.py:83`

```python
_nacti(db)
```

Přečte kopii aktuálního seznamu falešných řádků.

**Vstupy, výsledek, účinky a meze:** db ignoruje a vrací mělkou kopii stav[radky]; neprovádí dotaz ani filtr. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-7df3516407b7d83c"></a>
### `svet._upsert`

**ID:** `SYMBOL-7df3516407b7d83c` · **Umístění:** `backend/tests/test_u12_consent_seed_pri_startu_2026_10_18.py:86`

```python
_upsert(db, data)
```

Napodobí seed úplným nahrazením řádků očekávaným seznamem.

**Vstupy, výsledek, účinky a meze:** db/data ignoruje, upserty+1, stav[radky]=_radky_jako_produkce, vrací počet a prázdné rozdělení. Nechrání existující vyšší verze jako skutečný upsert; tuto vlastnost je nutné testovat samostatně. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-83635159af83bb45"></a>
### `svet.lambda#1`

**ID:** `SYMBOL-83635159af83bb45` · **Umístění:** `backend/tests/test_u12_consent_seed_pri_startu_2026_10_18.py:93`

```python
lambda
```

Vytvoří session pro sdílený testový svět.

**Vstupy, výsledek, účinky a meze:** Bez argumentů vrátí _Session(stav), nepřipojuje DB. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-6887b20c77606d9a"></a>
### `test_produkce_se_souladem_je_no_op_2026_10_18`

**ID:** `SYMBOL-6887b20c77606d9a` · **Umístění:** `backend/tests/test_u12_consent_seed_pri_startu_2026_10_18.py:97`

```python
test_produkce_se_souladem_je_no_op_2026_10_18(svet)
```

Požaduje nulový zápis při souladu katalogu.

**Vstupy, výsledek, účinky a meze:** Předá syntetické očekávané řádky, očekává STAV_OK a nulu upsertů i commitů. Nejde o průchod skutečnou produkcí. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-b40070211da3646e"></a>
### `test_cista_instalace_se_naseeduje_2026_10_18`

**ID:** `SYMBOL-b40070211da3646e` · **Umístění:** `backend/tests/test_u12_consent_seed_pri_startu_2026_10_18.py:104`

```python
test_cista_instalace_se_naseeduje_2026_10_18(svet)
```

Ověřuje doplnění modelu staré instalace a opakovaný no-op.

**Vstupy, výsledek, účinky a meze:** S řádky verze 1 očekává NASEEDOVANO, jeden upsert a commit. Druhé volání má OK a stále jen jeden upsert; druhý počet commitů zde výslovně neporovnává. Neprovádí migrace ani skutečný seed. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-fec34778ff7f5718"></a>
### `test_prazdna_tabulka_se_naseeduje_2026_10_18`

**ID:** `SYMBOL-fec34778ff7f5718` · **Umístění:** `backend/tests/test_u12_consent_seed_pri_startu_2026_10_18.py:114`

```python
test_prazdna_tabulka_se_naseeduje_2026_10_18(svet)
```

Požaduje doplnění při prázdném modelu tabulky.

**Vstupy, výsledek, účinky a meze:** Prázdný seznam, výsledek NASEEDOVANO. Samotný assert neověřuje konkrétní vložené řádky a jejich DB omezení. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-88cad7b2d03549a2"></a>
### `test_zmeneny_text_bez_nove_verze_se_neprepise_sam_2026_10_18`

**ID:** `SYMBOL-88cad7b2d03549a2` · **Umístění:** `backend/tests/test_u12_consent_seed_pri_startu_2026_10_18.py:119`

```python
test_zmeneny_text_bez_nove_verze_se_neprepise_sam_2026_10_18(svet)
```

Chrání odmítnutí změny hashe stejné verze.

**Vstupy, výsledek, účinky a meze:** První očekávaný řádek dostane hash f×64; očekává NESOULAD a žádný upsert ani commit. Nezkouší souběh vyšší aktivní verze s chybějící očekávanou verzí. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-ed4b14eca295a159"></a>
### `test_chyba_db_nezastavi_start_2026_10_18`

**ID:** `SYMBOL-ed4b14eca295a159` · **Umístění:** `backend/tests/test_u12_consent_seed_pri_startu_2026_10_18.py:130`

```python
test_chyba_db_nezastavi_start_2026_10_18(monkeypatch, svet)
```

Požaduje chybový stav služby místo propagace čtecí chyby.

**Vstupy, výsledek, účinky a meze:** nacti_radky vyhazuje ConnectionError, výsledek STAV_CHYBA. Nevykonává skutečný main startup ani jeho další kroky. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-f30c66c44d5710b4"></a>
### `test_chyba_db_nezastavi_start_2026_10_18._spadne`

**ID:** `SYMBOL-f30c66c44d5710b4` · **Umístění:** `backend/tests/test_u12_consent_seed_pri_startu_2026_10_18.py:131`

```python
_spadne(db)
```

Vytvoří simulovanou chybu čtení DB.

**Vstupy, výsledek, účinky a meze:** db ignoruje, vždy ConnectionError; nezkouší timeout spojení. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-2b9c883eebad552b"></a>
### `test_pomala_db_nezdrzi_start_2026_10_18`

**ID:** `SYMBOL-2b9c883eebad552b` · **Umístění:** `backend/tests/test_u12_consent_seed_pri_startu_2026_10_18.py:139`

```python
test_pomala_db_nezdrzi_start_2026_10_18(monkeypatch, svet)
```

Požaduje omezení čekání na pomalé čtení uvnitř služby.

**Vstupy, výsledek, účinky a meze:** Nahrazuje čtení coroutine spící5s, zavolá limit_s0,05 a očekává CHYBA. Neměří maximální celkovou dobu startupu ani synchronní načítání JSON před async timeoutem. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-c89944535603755c"></a>
### `test_pomala_db_nezdrzi_start_2026_10_18._visi`

**ID:** `SYMBOL-c89944535603755c` · **Umístění:** `backend/tests/test_u12_consent_seed_pri_startu_2026_10_18.py:140`

```python
_visi(db)
```

Simuluje dlouhé asynchronní čtení.

**Vstupy, výsledek, účinky a meze:** Await asyncio.sleep(5), potom prázdný seznam; zrušení během sleep se nezachytává. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-4c661978312757e3"></a>
### `test_necitelny_json_je_nevime_ne_chyba_startu_2026_10_18`

**ID:** `SYMBOL-4c661978312757e3` · **Umístění:** `backend/tests/test_u12_consent_seed_pri_startu_2026_10_18.py:149`

```python
test_necitelny_json_je_nevime_ne_chyba_startu_2026_10_18(svet)
```

Požaduje stav nevíme pro neúplnou strukturu katalogu.

**Vstupy, výsledek, účinky a meze:** Předává již vytvořený dict bez locales, očekává NEVIME a žádný upsert. Přes název netestuje FileNotFound, poškozené JSON bajty ani oprávnění souboru. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-a9db11777104bdcd"></a>
### `test_start_backendu_vola_seed_fail_safe_2026_10_18`

**ID:** `SYMBOL-a9db11777104bdcd` · **Umístění:** `backend/tests/test_u12_consent_seed_pri_startu_2026_10_18.py:155`

```python
test_start_backendu_vola_seed_fail_safe_2026_10_18()
```

Hlídá zdrojové pořadí volání seedu ve startupu.

**Vstupy, výsledek, účinky a meze:** Hledá první texty startup_migration_lock, await zajisti_texty_souhlasu a migrate_seed.done; vyžaduje pořadí a try/except v600znakovém okolí. Není AST analýza scope ani provedení zámku. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-11da36ef47bd86b6"></a>
### `test_seed_skript_a_start_sdili_jednu_logiku_2026_10_18`

**ID:** `SYMBOL-11da36ef47bd86b6` · **Umístění:** `backend/tests/test_u12_consent_seed_pri_startu_2026_10_18.py:167`

```python
test_seed_skript_a_start_sdili_jednu_logiku_2026_10_18()
```

Hlídá textové delegování na jeden upsert a porovnání.

**Vstupy, výsledek, účinky a meze:** Ve skriptu hledá await upsert_texty, ve službě import upsertu a nacti_radky/vyhodnot a absenci ConsentVersion(. Neprokazuje všechny možnosti duplicitní logiky nebo výsledné SQL. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

## Modul `backend/tests/test_oura_sync_if_stale_2026_10_18.py`

<a id="symbol-47a13d7da487e192"></a>
### `_Vysledek`

**ID:** `SYMBOL-47a13d7da487e192` · **Umístění:** `backend/tests/test_oura_sync_if_stale_2026_10_18.py:43`

```python
_Vysledek()
```

Nese jednu falešnou skalární odpověď existence tokenu.

**Vstupy, výsledek, účinky a meze:** Objekt s _s a scalar, bez SQL/ORM pravidel. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-24996f03dbdf7961"></a>
### `_Vysledek.__init__`

**ID:** `SYMBOL-24996f03dbdf7961` · **Umístění:** `backend/tests/test_oura_sync_if_stale_2026_10_18.py:44`

```python
__init__(self, skalar)
```

Uloží připravenou skalární hodnotu.

**Vstupy, výsledek, účinky a meze:** skalar přijme přímo; slouží _DB.execute. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-caf18615d2ed7ad7"></a>
### `_Vysledek.scalar`

**ID:** `SYMBOL-caf18615d2ed7ad7` · **Umístění:** `backend/tests/test_oura_sync_if_stale_2026_10_18.py:47`

```python
scalar(self)
```

Vrátí připravený skalár.

**Vstupy, výsledek, účinky a meze:** Neověřuje počet řádků ani sloupců. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-17dcadf403858d6b"></a>
### `_DB`

**ID:** `SYMBOL-17dcadf403858d6b` · **Umístění:** `backend/tests/test_oura_sync_if_stale_2026_10_18.py:51`

```python
_DB()
```

Simuluje připojený či nepřipojený účet a počet rollbacků.

**Vstupy, výsledek, účinky a meze:** Bool _ma_token určuje výsledek libovolného execute; rollbacky začínají 0. Žádné skutečné tokeny, expirace ani filtry účtu. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-d375483e8e98e59e"></a>
### `_DB.__init__`

**ID:** `SYMBOL-d375483e8e98e59e` · **Umístění:** `backend/tests/test_oura_sync_if_stale_2026_10_18.py:52`

```python
__init__(self, ma_token: bool)
```

Nastaví existenci tokenu v testu.

**Vstupy, výsledek, účinky a meze:** Uloží ma_token a vynuluje rollbacky. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-a87bfd91c121e5a7"></a>
### `_DB.execute`

**ID:** `SYMBOL-a87bfd91c121e5a7` · **Umístění:** `backend/tests/test_oura_sync_if_stale_2026_10_18.py:56`

```python
execute(self, *a, **k)
```

Vrátí 7 nebo None podle přepínače tokenu.

**Vstupy, výsledek, účinky a meze:** Ignoruje SQL i parametry, vrátí _Vysledek. Neprokazuje skutečný WHERE user_id nebo aktivitu tokenu. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-ee61a6cab795ac9e"></a>
### `_DB.rollback`

**ID:** `SYMBOL-ee61a6cab795ac9e` · **Umístění:** `backend/tests/test_oura_sync_if_stale_2026_10_18.py:59`

```python
rollback(self)
```

Zvýší počítadlo rollbacků.

**Vstupy, výsledek, účinky a meze:** Neobnovuje stav ani nevytváří databázovou transakci. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-202fe21ffc2ac987"></a>
### `_cisty_stav`

**ID:** `SYMBOL-202fe21ffc2ac987` · **Umístění:** `backend/tests/test_oura_sync_if_stale_2026_10_18.py:75`

```python
_cisty_stav()
```

Vyčistí procesní cache dokončení před a po testu.

**Vstupy, výsledek, účinky a meze:** Autouse generator clear oss._last_sync_ts, yield, clear. Předchozí obsah neobnovuje; je určen izolovanému testovému procesu. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-09a56efbc497635b"></a>
### `volani`

**ID:** `SYMBOL-09a56efbc497635b` · **Umístění:** `backend/tests/test_oura_sync_if_stale_2026_10_18.py:82`

```python
volani(monkeypatch)
```

Nahradí stahování Oury zapisovačem parametrů.

**Vstupy, výsledek, účinky a meze:** Fixture vytvoří list, monkeypatch oura_router.sync_oura_data a vrátí seznam. Neskutečná služba neukládá čas dokončení ani data. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-3b2e683cab55cd7e"></a>
### `volani._sync`

**ID:** `SYMBOL-3b2e683cab55cd7e` · **Umístění:** `backend/tests/test_oura_sync_if_stale_2026_10_18.py:85`

```python
_sync(db, user_id, days_back=3, force=False, **kw)
```

Zachytí účet, okno a force a vrátí připravené počty.

**Vstupy, výsledek, účinky a meze:** db/ostatní keyword ignoruje; default days_back3/forcefalse, vrací completed se sleep 1/readiness1/heartrate12/spo2=1 a pevnou ISO značkou. Jde o umělý výsledek bez cloudu. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-2d47d3ba2b9d2ce6"></a>
### `_zavolej`

**ID:** `SYMBOL-2d47d3ba2b9d2ce6` · **Umístění:** `backend/tests/test_oura_sync_if_stale_2026_10_18.py:94`

```python
_zavolej(db)
```

Vyvolá původní handler bez HTTP vrstvy.

**Vstupy, výsledek, účinky a meze:** Předává dodanou DB a SimpleNamespace uživatele 42. Obchází dependency, middleware a serializaci FastAPI; test s názvem 200 proto nezkouší skutečný HTTP status. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-d83b01332dd87143"></a>
### `test_sync_if_stale_bez_oury_not_connected_2026_10_18`

**ID:** `SYMBOL-d83b01332dd87143` · **Umístění:** `backend/tests/test_oura_sync_if_stale_2026_10_18.py:98`

```python
test_sync_if_stale_bez_oury_not_connected_2026_10_18(volani)
```

Požaduje nepřipojený stav bez stahování.

**Vstupy, výsledek, účinky a meze:** Fake token false, přesně {status:not_connected}, prázdný seznam volání. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-74aa812558014519"></a>
### `test_sync_if_stale_cerstva_data_neztahuje_2026_10_18`

**ID:** `SYMBOL-74aa812558014519` · **Umístění:** `backend/tests/test_oura_sync_if_stale_2026_10_18.py:104`

```python
test_sync_if_stale_cerstva_data_neztahuje_2026_10_18(volani)
```

Ověřuje přeskočení při dokončení před pěti minutami.

**Vstupy, výsledek, účinky a meze:** Do procesní cache vloží now−5min; očekává fresh a stejné ISO datum, žádné volání služby. Nezkouší přesnou hranici 20min ani budoucí čas. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-460ba0668f0d89c9"></a>
### `test_sync_if_stale_stara_data_stahne_dva_dny_force_2026_10_18`

**ID:** `SYMBOL-460ba0668f0d89c9` · **Umístění:** `backend/tests/test_oura_sync_if_stale_2026_10_18.py:112`

```python
test_sync_if_stale_stara_data_stahne_dva_dny_force_2026_10_18(volani)
```

Požaduje vynucené dvoudenní stažení po 25 minutách.

**Vstupy, výsledek, účinky a meze:** Cache now−25min, token ano; očekává přesně jeden call uživatel 42/days_back2/force true a výsledek completed/heartrate12. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-e8e6ada64c4a2072"></a>
### `test_sync_if_stale_bez_predchoziho_syncu_stahne_2026_10_18`

**ID:** `SYMBOL-e8e6ada64c4a2072` · **Umístění:** `backend/tests/test_oura_sync_if_stale_2026_10_18.py:120`

```python
test_sync_if_stale_bez_predchoziho_syncu_stahne_2026_10_18(volani)
```

Ověřuje pokus při prázdné procesní paměti.

**Vstupy, výsledek, účinky a meze:** Existující falešný token bez značky; kontroluje jeden call a completed. Simuluje ztrátu cache, nikoli skutečný restart serveru. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-95ded746bd02528a"></a>
### `test_sync_if_stale_chyba_je_200_s_duvodem_2026_10_18`

**ID:** `SYMBOL-95ded746bd02528a` · **Umístění:** `backend/tests/test_oura_sync_if_stale_2026_10_18.py:126`

```python
test_sync_if_stale_chyba_je_200_s_duvodem_2026_10_18(monkeypatch)
```

Požaduje převod chyby stahování na chybový slovník.

**Vstupy, výsledek, účinky a meze:** Nahrazená sync vyhodí RuntimeError; přímý handler má vrátit error/reasonRuntimeError a jednou rollback. Název 200 není samostatným HTTP testem a nevylučuje chyby dependency. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-3aec41b4d4edce41"></a>
### `test_sync_if_stale_chyba_je_200_s_duvodem_2026_10_18._spadne`

**ID:** `SYMBOL-3aec41b4d4edce41` · **Umístění:** `backend/tests/test_oura_sync_if_stale_2026_10_18.py:127`

```python
_spadne(*a, **k)
```

Vytvoří chybu náhradního stahování.

**Vstupy, výsledek, účinky a meze:** Všechny argumenty ignoruje a vyhodí RuntimeError. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-cfb8eaa00eadb52a"></a>
### `test_sync_if_stale_chyba_tokenu_projde_beze_zmeny_2026_10_18`

**ID:** `SYMBOL-cfb8eaa00eadb52a` · **Umístění:** `backend/tests/test_oura_sync_if_stale_2026_10_18.py:137`

```python
test_sync_if_stale_chyba_tokenu_projde_beze_zmeny_2026_10_18(monkeypatch)
```

Ověřuje předání chybového výsledku služby.

**Vstupy, výsledek, účinky a meze:** Náhrada vrací error/token_invalid/message; assert kontroluje pouze status a reason, nikoli úplnou rovnost všech polí nebo text message. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-5169b19bda3f3705"></a>
### `test_sync_if_stale_chyba_tokenu_projde_beze_zmeny_2026_10_18._token_invalid`

**ID:** `SYMBOL-5169b19bda3f3705` · **Umístění:** `backend/tests/test_oura_sync_if_stale_2026_10_18.py:139`

```python
_token_invalid(*a, **k)
```

Vrátí připravený stav neplatného připojení Oury.

**Vstupy, výsledek, účinky a meze:** Ignoruje argumenty, vrací nový slovník s reason token_invalid a českým message. Neověřuje skutečnou expiraci. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-d82c9112a7164961"></a>
### `test_sync_if_stale_routa_post_bez_tela_se_zamkem_jako_sync_2026_10_18`

**ID:** `SYMBOL-d82c9112a7164961` · **Umístění:** `backend/tests/test_oura_sync_if_stale_2026_10_18.py:148`

```python
test_sync_if_stale_routa_post_bez_tela_se_zamkem_jako_sync_2026_10_18()
```

Porovná místní registraci nové trasy a deklarovanou dependency.

**Vstupy, výsledek, účinky a meze:** V router.routes hledá POST/oura/sync-if-stale; seznam route.dependencies má být roven /oura/sync, body_field None, konstanta 1200s. Nevykonává bránu souhlasu, neověřuje uživatele a srovnává explicitní route dependencies, nikoli všechny vnořené požadavky. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

## Modul `backend/tests/test_oura_rychla_smycka_2026_10_18.py`

<a id="symbol-a571167ed079363c"></a>
### `_Vysledek`

**ID:** `SYMBOL-a571167ed079363c` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:51`

```python
_Vysledek()
```

Nese tři nezávislé podoby fake výsledku pro větve scheduleru.

**Vstupy, výsledek, účinky a meze:** Mělké listy řádků/tokenů a skalár; fetchall/all vracejí nové listy, scalars self. Není skutečný SQL výsledek a neaplikuje filtry. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-b318bc3ba7a4755f"></a>
### `_Vysledek.__init__`

**ID:** `SYMBOL-b318bc3ba7a4755f` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:52`

```python
__init__(self, radky=(), tokeny=(), skalar=None)
```

Uloží řádky, tokeny a skalár.

**Vstupy, výsledek, účinky a meze:** radky/tokeny převede na list, skalar ponechá; výchozí prázdné kolekce a None. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-7b813dc887c10917"></a>
### `_Vysledek.fetchall`

**ID:** `SYMBOL-7b813dc887c10917` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:57`

```python
fetchall(self)
```

Vrátí kopii řádků pro plný průchod účty.

**Vstupy, výsledek, účinky a meze:** Bez dotazování, s mělkým kopírováním seznamu. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-6aed296aaf4ad6b3"></a>
### `_Vysledek.scalars`

**ID:** `SYMBOL-6aed296aaf4ad6b3` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:60`

```python
scalars(self)
```

Umožní následné all nad testovým výsledkem.

**Vstupy, výsledek, účinky a meze:** Vrací self, nikoli skutečný ScalarResult. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-e958bb647d0fa2f9"></a>
### `_Vysledek.all`

**ID:** `SYMBOL-e958bb647d0fa2f9` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:63`

```python
all(self)
```

Vrátí kopii tokenů rychlého průchodu.

**Vstupy, výsledek, účinky a meze:** Neověří is_active, vlastnictví ani SQL filtr expirace. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-b8c8aa3828b0eb77"></a>
### `_Vysledek.scalar`

**ID:** `SYMBOL-b8c8aa3828b0eb77` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:66`

```python
scalar(self)
```

Vrátí připravený skalár.

**Vstupy, výsledek, účinky a meze:** Bez kontroly multiplicity řádků. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-99df97c40c8d3209"></a>
### `_Session`

**ID:** `SYMBOL-99df97c40c8d3209` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:70`

```python
_Session()
```

Zastoupí async session konstantním výsledkem.

**Vstupy, výsledek, účinky a meze:** Kontext self, execute stejný _v pro libovolný dotaz, commit/rollback no-op. Neprovádí izolaci ani trvalé zápisy. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-e7bf93204bcbacc5"></a>
### `_Session.__init__`

**ID:** `SYMBOL-e7bf93204bcbacc5` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:71`

```python
__init__(self, vysledek: _Vysledek)
```

Připojí falešný výsledek k session.

**Vstupy, výsledek, účinky a meze:** Uloží vysledek jako _v přímo. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-5e410afe1d1be926"></a>
### `_Session.__aenter__`

**ID:** `SYMBOL-5e410afe1d1be926` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:74`

```python
__aenter__(self)
```

Vrátí session pro async with.

**Vstupy, výsledek, účinky a meze:** Bez otevření DB. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-cfc71ad642d45f4d"></a>
### `_Session.__aexit__`

**ID:** `SYMBOL-cfc71ad642d45f4d` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:77`

```python
__aexit__(self, *a)
```

Nechá výjimku projít ven.

**Vstupy, výsledek, účinky a meze:** Vrací False, nepřidává rollback. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-af07f5a84857d059"></a>
### `_Session.execute`

**ID:** `SYMBOL-af07f5a84857d059` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:80`

```python
execute(self, *a, **k)
```

Vrátí předem určený výsledek.

**Vstupy, výsledek, účinky a meze:** Libovolné argumenty ignoruje, nesleduje SQL pořadí. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-2084a04d7aa10072"></a>
### `_Session.commit`

**ID:** `SYMBOL-2084a04d7aa10072` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:83`

```python
commit(self)
```

Napodobí úspěšné dokončení zápisu.

**Vstupy, výsledek, účinky a meze:** No-op bez počítadla a možnosti chyby. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-f16f135abd5e86e7"></a>
### `_Session.rollback`

**ID:** `SYMBOL-f16f135abd5e86e7` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:86`

```python
rollback(self)
```

Napodobí dokončení rollbacku.

**Vstupy, výsledek, účinky a meze:** No-op bez obnovení dat. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-b2942521298ef871"></a>
### `_tovarna`

**ID:** `SYMBOL-b2942521298ef871` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:90`

```python
_tovarna(vysledek: _Vysledek)
```

Vrátí factory session pro patch AsyncSessionLocal.

**Vstupy, výsledek, účinky a meze:** Uzavře vysledek v lambda, nová session sdílí tentýž výsledek. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-d474f69c5d25ce41"></a>
### `_tovarna.lambda#1`

**ID:** `SYMBOL-d474f69c5d25ce41` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:91`

```python
lambda
```

Vytvoří náhradní session.

**Vstupy, výsledek, účinky a meze:** Bez parametrů vrátí _Session(vysledek); žádné spojení. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-a53828fafb784b4e"></a>
### `_token`

**ID:** `SYMBOL-a53828fafb784b4e` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:94`

```python
_token(user_id: int, *, expires_in: timedelta) -> SimpleNamespace
```

Připraví jednoduchý token s relativní expirací.

**Vstupy, výsledek, účinky a meze:** Vrací namespace user_id a expires_at=skutečnéUTCnyní+expires_in. Neobsahuje tokenový sekret ani is_active; nestačí k ověření SQL filtrů aktivního účtu. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-7e1b4c267c9ad78f"></a>
### `_cisty_stav`

**ID:** `SYMBOL-7e1b4c267c9ad78f` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:100`

```python
_cisty_stav()
```

Připraví procesní cache scheduleru.

**Vstupy, výsledek, účinky a meze:** Před yield čistí _last_sync_ts a tři oura watchdog slovníky; po yield čistí už jen _last_sync_ts. Nevrací předchozí stav, watchdog se znovu čistí při dalším setup. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-52172ed8b5263e0d"></a>
### `test_oura_se_stahuje_nejpozdeji_po_30_minutach_2026_10_18`

**ID:** `SYMBOL-52172ed8b5263e0d` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:112`

```python
test_oura_se_stahuje_nejpozdeji_po_30_minutach_2026_10_18(monkeypatch)
```

Porovná pořadí třinácti řízených tiků scheduleru.

**Vstupy, výsledek, účinky a meze:** Patch stop/sleep/lock a obou sync; vyžaduje interval<=1800s, každé požadované čekání<=1800s a pořadí plný+11rychlých+plný. Náhradní práce nemá reálnou dobu, takže název nejpozději nezaručuje čas v provozu; skutečný interval zahrnuje práci i čekání. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-fc87a5c955600849"></a>
### `test_oura_se_stahuje_nejpozdeji_po_30_minutach_2026_10_18._stopping`

**ID:** `SYMBOL-fc87a5c955600849` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:118`

```python
_stopping()
```

Ukončí náhradní smyčku po třinácti čekáních.

**Vstupy, výsledek, účinky a meze:** Vrací pocet[n]>=13; nečte skutečný signal shutdown. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-5d526a21471610a3"></a>
### `test_oura_se_stahuje_nejpozdeji_po_30_minutach_2026_10_18._sleep`

**ID:** `SYMBOL-5d526a21471610a3` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:121`

```python
_sleep(sec)
```

Zaznamená žádanou prodlevu bez čekání.

**Vstupy, výsledek, účinky a meze:** Přidá sec do spanky, zvýší počet; okamžitý async návrat. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-c5de4f854641c278"></a>
### `test_oura_se_stahuje_nejpozdeji_po_30_minutach_2026_10_18._lock`

**ID:** `SYMBOL-c5de4f854641c278` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:126`

```python
_lock(_name)
```

Vždy udělí testový zámek.

**Vstupy, výsledek, účinky a meze:** Async context manager yield True, jméno ignoruje; neověřuje obsazený zámek nebo PostgreSQL. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-ec61b53357d26c19"></a>
### `test_oura_se_stahuje_nejpozdeji_po_30_minutach_2026_10_18._plny`

**ID:** `SYMBOL-ec61b53357d26c19` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:129`

```python
_plny()
```

Zaznamená plný tik.

**Vstupy, výsledek, účinky a meze:** Přidá plny do tiky a vrátí 1 bez skutečné práce. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-b7ad098b13bd35c3"></a>
### `test_oura_se_stahuje_nejpozdeji_po_30_minutach_2026_10_18._rychly`

**ID:** `SYMBOL-b7ad098b13bd35c3` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:133`

```python
_rychly()
```

Zaznamená rychlý tik.

**Vstupy, výsledek, účinky a meze:** Přidá rychly do tiky a vrátí 1 bez skutečné práce. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-0f70ba5cca03cac9"></a>
### `test_plny_tik_zustava_a_6_hodin_2026_10_18`

**ID:** `SYMBOL-0f70ba5cca03cac9` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:150`

```python
test_plny_tik_zustava_a_6_hodin_2026_10_18()
```

Požaduje deklarovaný poměr plného a rychlého tiku.

**Vstupy, výsledek, účinky a meze:** FULL_TICK_EVERY×CHECK_INTERVAL_SEC=6h, je_plny_tik pro 0/12/24 true a1–11 false. Nezkouší zmeškané sloty při obsazeném zámku ani skutečnou hodinovou dobu. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-03fc3f76ab1c1d8a"></a>
### `test_oura_rychly_tik_bere_kratke_okno_dva_dny_2026_10_18`

**ID:** `SYMBOL-03fc3f76ab1c1d8a` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:161`

```python
test_oura_rychly_tik_bere_kratke_okno_dva_dny_2026_10_18(monkeypatch)
```

Porovná okna a force rychlého a plného průchodu.

**Vstupy, výsledek, účinky a meze:** Fake token účtu 1 platný+1h a účtu 2 starý−7h; rychlý výsledek 1 a call 2d/forcefalse/cooldownkonstanta pouze účet 1. Pak vyčistí záznam, nahradí Garmin a watchdog a zavolá plnou práci účtu 1, očekává 7d se stejným cooldown. Neověřuje SQL aktivitu účtů ani cloud. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-c1b902eed95d351e"></a>
### `test_oura_rychly_tik_bere_kratke_okno_dva_dny_2026_10_18._sync`

**ID:** `SYMBOL-c1b902eed95d351e` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:164`

```python
_sync(db, user_id, days_back=3, force=False, cooldown_sec=3600)
```

Zachytí předané parametry Oura práce.

**Vstupy, výsledek, účinky a meze:** Uloží user_id,days_back,force,cooldown_sec a vrátí completed s počty 1/1/1/0 a neznámým latest_measurement_at. Nepřistupuje ke cloudu a neaktualizuje časovou cache. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-7f1960097d9054bd"></a>
### `test_oura_rychly_tik_bere_kratke_okno_dva_dny_2026_10_18._Garmin`

**ID:** `SYMBOL-7f1960097d9054bd` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:187`

```python
_Garmin()
```

Zastoupí Garmin v plném průchodu.

**Vstupy, výsledek, účinky a meze:** Nemá vlastní stav, constructor ignoruje vstupy a agregace vrací nulové days_written. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-29b44ca3e2eba869"></a>
### `test_oura_rychly_tik_bere_kratke_okno_dva_dny_2026_10_18._Garmin.__init__`

**ID:** `SYMBOL-29b44ca3e2eba869` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:188`

```python
__init__(self, *a, **k)
```

Pohltí závislosti náhradního Garminu.

**Vstupy, výsledek, účinky a meze:** Args/kwargs ignoruje, bez session nebo sítě. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-3d18e922630d935b"></a>
### `test_oura_rychly_tik_bere_kratke_okno_dva_dny_2026_10_18._Garmin.aggregate_realtime_to_daily`

**ID:** `SYMBOL-3d18e922630d935b` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:191`

```python
aggregate_realtime_to_daily(self, user_id)
```

Vrátí nulový výsledek náhradní agregace.

**Vstupy, výsledek, účinky a meze:** user_id ignoruje, vrací days_written0 bez skutečných souhrnů. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-8aa1c1da768c4c9e"></a>
### `test_oura_rychly_tik_bere_kratke_okno_dva_dny_2026_10_18._garmin_watchdog`

**ID:** `SYMBOL-8aa1c1da768c4c9e` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:196`

```python
_garmin_watchdog(*a, **k)
```

Vypne skutečné hodnocení Garmin ingestu.

**Vstupy, výsledek, účinky a meze:** Libovolné vstupy ignoruje, vrací not_connected; nejde o diagnózu spojení. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-0e552b6e6c691569"></a>
### `_sync_bez_tokenu`

**ID:** `SYMBOL-0e552b6e6c691569` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:209`

```python
_sync_bez_tokenu(monkeypatch, *, pred: timedelta, **kw) -> dict
```

Oddělí rozhodnutí cooldownu od skutečného stahování.

**Vstupy, výsledek, účinky a meze:** Nahradí get_valid_token vracejícím None, nastaví cache účtu 7 na now−pred, zavolá původní sync_oura_data s fake session a předanými kw. Pokud throttle propustí, má následovat not_connected; žádné skutečné Oura volání. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-4ad772a305c8330e"></a>
### `_sync_bez_tokenu._zadny_token`

**ID:** `SYMBOL-4ad772a305c8330e` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:213`

```python
_zadny_token(db, user_id)
```

Vynutí nepřipojené Oura v pomocném scénáři.

**Vstupy, výsledek, účinky a meze:** db/user_id ignoruje a vrací None. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-4debaf237202044b"></a>
### `test_oura_cooldown_nebrani_tiku_po_30_minutach_2026_10_18`

**ID:** `SYMBOL-4debaf237202044b` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:221`

```python
test_oura_cooldown_nebrani_tiku_po_30_minutach_2026_10_18(monkeypatch)
```

Požaduje, aby 20min cooldown propustil30min odstup.

**Vstupy, výsledek, účinky a meze:** Přes helper předá 2d a auto cooldown; kontroluje status není skipped a cooldown<interval. Výslovně neověřuje celý tvar not_connected. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-7aa646434d9ce2dc"></a>
### `test_oura_cooldown_dal_brzdi_tesne_po_syncu_2026_10_18`

**ID:** `SYMBOL-7aa646434d9ce2dc` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:228`

```python
test_oura_cooldown_dal_brzdi_tesne_po_syncu_2026_10_18(monkeypatch)
```

Požaduje potlačení po 10 minutách.

**Vstupy, výsledek, účinky a meze:** Helper2d/auto cooldown; status skipped a přesný reason cooldown(20min). Nezkouší rovnost 1200s. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-6b97abbafddbdf86"></a>
### `test_oura_vychozi_cooldown_beze_zmeny_2026_10_18`

**ID:** `SYMBOL-6b97abbafddbdf86` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:236`

```python
test_oura_vychozi_cooldown_beze_zmeny_2026_10_18(monkeypatch)
```

Chrání hodinový default volání bez nového parametru.

**Vstupy, výsledek, účinky a meze:** Poslední dokončení 30min, days_back3 bez cooldown_sec; přesný slovník skipped/cooldown(1h). Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-a6e54e93dd72bc4a"></a>
### `test_oura_rucni_sync_cooldown_obchazi_2026_10_18`

**ID:** `SYMBOL-a6e54e93dd72bc4a` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:242`

```python
test_oura_rucni_sync_cooldown_obchazi_2026_10_18(monkeypatch)
```

Požaduje obejití cooldownu při force.

**Vstupy, výsledek, účinky a meze:** Dokončení před 1min, force true a3d; musí dojít k náhradní kontrole tokenu a vrátit error/not_connected. Není skutečná synchronizace. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-ab0bc6eefa9833c5"></a>
### `test_kontrola_souhlasu_jen_v_plnem_tiku_2026_10_18`

**ID:** `SYMBOL-ab0bc6eefa9833c5` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:253`

```python
test_kontrola_souhlasu_jen_v_plnem_tiku_2026_10_18(monkeypatch)
```

Porovná volání provozní evidence souhlasu rychlé a plné větve.

**Vstupy, výsledek, účinky a meze:** Nahrazuje oba pracovní syncy, kontrolu souhlasu i session. Rychlý průchod nad jedním tokenem nesmí logovat souhlas; plný nad řádky 1/2 musí mít právě dvě dvojice účet/wearables_sync. Nevykonává skutečnou consent policy ani blokování přenosu. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-111621157858a370"></a>
### `test_kontrola_souhlasu_jen_v_plnem_tiku_2026_10_18._nahlas`

**ID:** `SYMBOL-111621157858a370` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:258`

```python
_nahlas(db, user_id, uloha)
```

Zaznamená pokus o kontrolu souhlasu.

**Vstupy, výsledek, účinky a meze:** Přidá tuple(user_id,uloha), db ignoruje a vrací None; neověřuje udělený/odvolaný souhlas. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-983e991952a70340"></a>
### `test_kontrola_souhlasu_jen_v_plnem_tiku_2026_10_18._nic`

**ID:** `SYMBOL-983e991952a70340` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:261`

```python
_nic(*a, **k)
```

Vyřadí skutečnou práci wearable sync ze scénáře souhlasu.

**Vstupy, výsledek, účinky a meze:** Přijímá libovolné args/kwargs a vrátí prázdný dict; sdílená náhrada obou pracovních větví. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-0d5f3b162fd81758"></a>
### `_pocet_erroru`

**ID:** `SYMBOL-0d5f3b162fd81758` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:283`

```python
_pocet_erroru(monkeypatch, krok: timedelta, hodin: int) -> int
```

Spočítá watchdog error události nad pevnou syntetickou stagnací.

**Vstupy, výsledek, účinky a meze:** Vyčistí tři watchdog cache, patchuje logger.error, t0=18.10.6UTC a watermark=t0−1h. Včetně koncové hranice opakuje původní _check_oura_ingest_health s completed/sleep2 až do hodin po t0; posouvá o krok. Vrací počet událostí. Krok nevaliduje; nula/záporný může vytvořit nekončící smyčku. Použité testy mají kladné kroky. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-c38f3a4b94474257"></a>
### `_pocet_erroru.lambda#1`

**ID:** `SYMBOL-c38f3a4b94474257` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:287`

```python
lambda ev, **kw
```

Zachytí jen jméno watchdog error události.

**Vstupy, výsledek, účinky a meze:** Přidá ev do chyby, keyword metadata ignoruje; neověřuje obsah logu nebo jeho doručení. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-8d3d16ee05cc2f6c"></a>
### `test_watchdog_oura_nespami_pri_tiku_30_minut_2026_10_18`

**ID:** `SYMBOL-8d3d16ee05cc2f6c` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:298`

```python
test_watchdog_oura_nespami_pri_tiku_30_minut_2026_10_18(monkeypatch)
```

Porovná četnost errorů při dvou hustotách kontroly.

**Vstupy, výsledek, účinky a meze:** 72h stagnace; krok6h má dát 3 chyby, krok30min stejný počet. Nevyhodnocuje jiné profily výpadku ani skutečné logovací prostředí. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-2be81f36096027c2"></a>
### `test_watchdog_oura_do_48_hodin_mlci_2026_10_18`

**ID:** `SYMBOL-2be81f36096027c2` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:306`

```python
test_watchdog_oura_do_48_hodin_mlci_2026_10_18(monkeypatch)
```

Požaduje žádný error v kratším syntetickém okně.

**Vstupy, výsledek, účinky a meze:** Helper krok30min po 47h má 0. Watermark byl již v počátku hodinu starý; test sám nevymezuje každou přesnou 48h hranici. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-53e9317b501fed78"></a>
### `test_oura_smycka_neimportuje_davku_ani_alarmy_2026_10_18`

**ID:** `SYMBOL-53e9317b501fed78` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:314`

```python
test_oura_smycka_neimportuje_davku_ani_alarmy_2026_10_18()
```

Hlídá absenci čtyř přímých textových odkazů.

**Vstupy, výsledek, účinky a meze:** V task a sync service hledá zakázaná slova bolus_calculator_service,risk_monitor,hypo_alarm,iob_parametry. Absence řetězců není obecný důkaz absence všech tranzitivních účinků. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-7e8c32f6dff3601a"></a>
### `test_oura_smycka_dal_preruzitelna_2026_10_18`

**ID:** `SYMBOL-7e8c32f6dff3601a` · **Umístění:** `backend/tests/test_oura_rychla_smycka_2026_10_18.py:322`

```python
test_oura_smycka_dal_preruzitelna_2026_10_18()
```

Hlídá deklarovaný vzor přerušitelné smyčky ve zdroji.

**Vstupy, výsledek, účinky a meze:** Požaduje scheduler_sleep(CHECK_INTERVAL_SEC), while not scheduler_stopping a absenci asyncio.sleep se stejným argumentem. Nevykonává shutdown, timeout ani skutečné čekání. Statický přezkum původního testového zdroje, který se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Vrstvy důkazu U12](../../vyvoj/testy-backendu-u12.md), [souhrn API](../../api/puvod-kontraktu.md) a [provedené ověření](../../vyvoj/overeni-dokumentace.md).



<a id="symbol-a57ed516a3021e15"></a>
<a id="symbol-692e407a59e57a30"></a>
### `test_vlastni_omezovac_hlasi_duvod_2026_10_18`

**ID:** `SYMBOL-692e407a59e57a30` · **Umístění:** `backend/tests/test_u12_hledani_off_nedostupne_2026_10_18.py:119`

```python
test_vlastni_omezovac_hlasi_duvod_2026_10_18(monkeypatch)
```

Ověří, že vlastní omezovač hledání přizná neúplnost odpovědi.

**Vstupy, výsledek, účinky a meze:** Přes totožnou false-returning fixture zastaví vlastní pokus OFF. Požaduje pět přesných klíčů odpovědi, source_unavailable=true a reason=off_rate_limited. Původní tělo bylo vykonané s původní službou a routerovým tělem, ale s explicitními RAM SQL/HTTP a importními náhradami. Samotná lambda neověřuje časové okno; samostatný cílený případ použil skutečný procesní limiter. Historický komentář „Dnes padá“ odkazuje na starší HEAD a není výsledkem této kontroly.

**Souvislosti:** [Kontrakt hledání](../../api/potraviny-hledani.md) · [Přesný doklad a meze](../../vyvoj/overeni-dokumentace.md#overeni-hledani-omezovac).


**Platnost dotčených modulů:** kompletní změněné zdroje byly porovnány 22. října 2026. Starší nezměněné větve mají zachovaný rozsah a důkazy; [nové cílené výsledky](../../vyvoj/overeni-dokumentace.md#overeni-hledani-omezovac) se nepovažují za celý Flutter ani úplný projektový test.
