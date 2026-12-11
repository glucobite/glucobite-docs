# Reference relací a konfigurace dohledu

[Reference](../README.md) · [Relace dohledu](../../technika/dohled-relace.md) · [Konfigurace](../../instalace/konfigurace-dohledu.md)

Vlastník: vývoj a provoz dohledu. Platnost podle [matice vydání](../../zmeny/vydani.md). Zde zůstává devět symbolů relací. Původní společná sada 64 kontrol má zachovaný historický rozsah; současných 17 definic konfigurace je v samostatné úplné referenci. Bez skutečných účtů, tajných hodnot, HTTP nebo prohlížeče.

## Modul `admin-dashboard/app/security.py`

<a id="symbol-81eacd8632ba9e8e"></a>
### `SessionRecord`

**ID:** `SYMBOL-81eacd8632ba9e8e` · **Umístění:** `admin-dashboard/app/security.py:12`

```python
SessionRecord()
```

Uchovává přístupové údaje a časy jedné prohlížečové relace na serveru dohledu.

**Vstupy, výsledek, účinky a meze:** Měnitelná dataclass obsahuje credentials:BackendCredentials, csrf_token:str a created_at/touched_at/validated_at:datetime. Hodnoty vytváří InMemorySessionStore.create; main je čte při přístupu, CSRF kontrole a obnově tokenu. Dataclass sama nevaliduje typ, podpis tokenu, roli ani časové pásmo; nemá persistence nebo vlastní I/O. Objekt se vrací volajícímu přímo, takže reference mimo slovník může přežít jeho odstranění. Do prohlížeče se předává pouze náhodný identifikátor relace a formulářový CSRF podle konkrétního použití, nikoli serializovaný SessionRecord.

**Souvislosti:** [Životní cyklus relace](../../technika/dohled-relace.md), [30 polí konfigurace a tajné podklady](../../instalace/konfigurace-dohledu.md), [návod správce](../../dohled/ovladani.md), [API klient](api-klient.md).

<a id="symbol-41fd699f87d4a1f4"></a>
### `InMemorySessionStore`

**ID:** `SYMBOL-41fd699f87d4a1f4` · **Umístění:** `admin-dashboard/app/security.py:20`

```python
InMemorySessionStore()
```

Spravuje přihlášené relace v paměti jednoho procesu dohledu.

**Vstupy, výsledek, účinky a meze:** Vlastní slovník identifikátorů a záznamů, dvě doby expirace a threading.Lock. create/get/rotate/destroy představují jeho rozhraní; main vytvoří jednu instanci při create_app a uzavře ji do obsluhy požadavků. Nevede databázi, nesdílí relace mezi procesy a nemá pravidelný úklid. Restart ztratí slovník. Zámek chrání jednotlivé operace nad slovníkem, nikoli celý síťový refresh více souběžných požadavků.

**Souvislosti:** [Životní cyklus relace](../../technika/dohled-relace.md), [30 polí konfigurace a tajné podklady](../../instalace/konfigurace-dohledu.md), [návod správce](../../dohled/ovladani.md), [API klient](api-klient.md).

<a id="symbol-514c079515542dec"></a>
### `InMemorySessionStore.__init__`

**ID:** `SYMBOL-514c079515542dec` · **Umístění:** `admin-dashboard/app/security.py:23`

```python
__init__(self, idle_seconds: int, absolute_seconds: int) -> None
```

Připraví časová omezení a prázdné úložiště relací.

**Vstupy, výsledek, účinky a meze:** idle_seconds a absolute_seconds převádí na timedelta, vytvoří dict a Lock; vrací None. Počet sekund neověřuje na kladnost. Chyby nepodporovaného typu nebo rozsahu timedelta propagují. Bez čtení účtů, souborů nebo sítě. Volá create_app s konfigurací; intervaly potom používá get.

**Souvislosti:** [Životní cyklus relace](../../technika/dohled-relace.md), [30 polí konfigurace a tajné podklady](../../instalace/konfigurace-dohledu.md), [návod správce](../../dohled/ovladani.md), [API klient](api-klient.md).

<a id="symbol-b5345915ae915afd"></a>
### `InMemorySessionStore._now`

**ID:** `SYMBOL-b5345915ae915afd` · **Umístění:** `admin-dashboard/app/security.py:30`

```python
_now() -> datetime
```

Dodá čas UTC pro operace s relací.

**Vstupy, výsledek, účinky a meze:** Statická metoda bez parametrů vrátí datetime.now(timezone.utc), tedy čas s pásmem. Volají create, get a rotate_access_token. Nemění úložiště a nevolá síť. Není to monotónní časovač; změna systémových hodin se může projevit v rozdílech časů. V izolovaném ověření byly hodiny výslovně nahrazeny.

**Souvislosti:** [Životní cyklus relace](../../technika/dohled-relace.md), [30 polí konfigurace a tajné podklady](../../instalace/konfigurace-dohledu.md), [návod správce](../../dohled/ovladani.md), [API klient](api-klient.md).

<a id="symbol-d32cbb1519616073"></a>
### `InMemorySessionStore.create`

**ID:** `SYMBOL-d32cbb1519616073` · **Umístění:** `admin-dashboard/app/security.py:33`

```python
create(self, credentials: BackendCredentials) -> tuple[str, SessionRecord]
```

Založí novou relaci a nezávislý formulářový CSRF token.

**Vstupy, výsledek, účinky a meze:** Přijme BackendCredentials; při stejném nyní vytvoří SessionRecord se všemi třemi časy. Dvakrát volá token_urlsafe(32), pro identifikátor a CSRF. Pod zámkem vloží záznam a vrátí dvojici identifikátor, původní objekt záznamu. Samotná metoda neověřuje token či administrátorskou roli a nezapisuje cookie; to řeší main.login. Každé volání zakládá další relaci. Chyby generátoru propagují, samostatná detekce kolize klíče není.

**Souvislosti:** [Životní cyklus relace](../../technika/dohled-relace.md), [30 polí konfigurace a tajné podklady](../../instalace/konfigurace-dohledu.md), [návod správce](../../dohled/ovladani.md), [API klient](api-klient.md).

<a id="symbol-93236a9c3c562690"></a>
### `InMemorySessionStore.get`

**ID:** `SYMBOL-93236a9c3c562690` · **Umístění:** `admin-dashboard/app/security.py:47`

```python
get(self, session_id: str | None) -> SessionRecord | None
```

Vyhledá relaci, zkontroluje její stáří a zaznamená aktivitu.

**Vstupy, výsledek, účinky a meze:** session_id je text nebo None; nepravdivý či nenalezený klíč vrací None. Čas získá před vstupem do zámku. Pokud nyní−created_at > absolute nebo nyní−touched_at > idle, odstraní položku a vrátí None; přesná rovnost je povolena. Při úspěchu změní touched_at na nyní a vrátí tentýž objekt. Expirované credentials v dříve držené referenci nevyprázdní. Bez periodického volání se nepoužívané záznamy samy neodstraní. Volá main.session_for pro stránku i logout; samotné ověření přístupu tedy posouvá nečinnost.

**Souvislosti:** [Životní cyklus relace](../../technika/dohled-relace.md), [30 polí konfigurace a tajné podklady](../../instalace/konfigurace-dohledu.md), [návod správce](../../dohled/ovladani.md), [API klient](api-klient.md).

<a id="symbol-46e6abe9a7265513"></a>
### `InMemorySessionStore.rotate_access_token`

**ID:** `SYMBOL-46e6abe9a7265513` · **Umístění:** `admin-dashboard/app/security.py:61`

```python
rotate_access_token(self, session_id: str | None, access_token: str) -> SessionRecord | None
```

Nahradí přístupový token relace po úspěšné obnově na backendu.

**Vstupy, výsledek, účinky a meze:** session_id:str|None a access_token:str musí být pravdivé; nenalezená položka vrací None. Pod zámkem vytvoří nové BackendCredentials s novým access tokenem a původní refresh cookie, aktualizuje validated_at a vrátí původní SessionRecord. created_at ani touched_at se nemění. Sama neověřuje expiraci relace, platnost tokenu či úspěšnost předchozího HTTP volání. Hlavní web ji volá po get a refresh; přímá obnova již staré relace nezabrání odmítnutí následným get.

**Souvislosti:** [Životní cyklus relace](../../technika/dohled-relace.md), [30 polí konfigurace a tajné podklady](../../instalace/konfigurace-dohledu.md), [návod správce](../../dohled/ovladani.md), [API klient](api-klient.md).

<a id="symbol-f9c1cbf0770cbd76"></a>
### `InMemorySessionStore.destroy`

**ID:** `SYMBOL-f9c1cbf0770cbd76` · **Umístění:** `admin-dashboard/app/security.py:84`

```python
destroy(self, session_id: str | None) -> None
```

Odstraní místní relaci a vyprázdní přístupové údaje v jejím záznamu.

**Vstupy, výsledek, účinky a meze:** Pro None/prázdný klíč nedělá nic. Pod zámkem popne položku; existujícímu objektu následně mimo zámek přiřadí BackendCredentials s prázdným access tokenem a None refresh cookie. CSRF a časy nemění. Opakované volání je neškodné. Neprovádí HTTP odhlášení ani serverové odvolání tokenů; platnost backendové relace se tím nemění. Main ji používá při odhlášení, chybě obnovy a odmítnutí administrátorského přístupu.

**Souvislosti:** [Životní cyklus relace](../../technika/dohled-relace.md), [30 polí konfigurace a tajné podklady](../../instalace/konfigurace-dohledu.md), [návod správce](../../dohled/ovladani.md), [API klient](api-klient.md).

<a id="symbol-2224784c9c9b7fb8"></a>
### `constant_time_equal`

**ID:** `SYMBOL-2224784c9c9b7fb8` · **Umístění:** `admin-dashboard/app/security.py:94`

```python
constant_time_equal(left: str, right: str) -> bool
```

Porovná dvě řetězcové hodnoty pomocí compare_digest nad jejich UTF-8 bajty.

**Vstupy, výsledek, účinky a meze:** left/right:str zakóduje do UTF-8, vrátí bool secrets.compare_digest. Neprovádí normalizaci Unicode, trim nebo kontrolu neprázdnosti: dva prázdné řetězce jsou shodné, None způsobí AttributeError. Bez vlastní změny stavu či I/O. Main.login ověřuje neprázdné cookie/form zvlášť; logout porovnává formulář s uloženým náhodným CSRF. Samotný helper nepotvrzuje původ HTTP požadavku ani oprávnění.

**Souvislosti:** [Životní cyklus relace](../../technika/dohled-relace.md), [30 polí konfigurace a tajné podklady](../../instalace/konfigurace-dohledu.md), [návod správce](../../dohled/ovladani.md), [API klient](api-klient.md).

## Současná úplná konfigurace

[Celých 17 definic konfigurace](konfigurace.md). Starší odkazy mají zachované vstupy; historický alerting callback byl dříve lambda#1 a nyní má identitu svého pole.

<a id="symbol-a781b6816a3cdd8e"></a>

- [`SecretUnavailable`](konfigurace.md#symbol-a781b6816a3cdd8e).

<a id="symbol-5b6c379d1c88e198"></a>

- [`read_runtime_secret`](konfigurace.md#symbol-5b6c379d1c88e198).

<a id="symbol-135483fcc0d8cc1e"></a>

- [`_env_bool`](konfigurace.md#symbol-135483fcc0d8cc1e).

<a id="symbol-e1322b2c3557d07c"></a>

- [`_env_interval`](konfigurace.md#symbol-e1322b2c3557d07c).

<a id="symbol-53758644497c6caf"></a>

- [`_env_reminder_hours`](konfigurace.md#symbol-53758644497c6caf).

<a id="symbol-331d1dff45768866"></a>

- [`DashboardSettings`](konfigurace.md#symbol-331d1dff45768866).

<a id="symbol-7d2ad5dfd95c5cea"></a>

- [`DashboardSettings.alerting_enabled.default_factory`](konfigurace.md#symbol-7d2ad5dfd95c5cea).
