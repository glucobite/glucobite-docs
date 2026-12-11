# Reference testů poplachů a aktualizace APK

[Reference](../README.md) · [Výklad testových scénářů](../../vyvoj/testy-poplachu-dohledu.md)

67 karet dvou celých testových modulů. Statický přezkum současného zdroje; žádné nové spuštění pytest nebo skutečné odesílání. Data, čas a credentials jsou výslovné testové náhrady.


**Platnost testu starší APK:** všech 37 jeho identit zachováno při celém AST porovnání 23. října. Změněný je pouze zdroj syntetické verze a její fixture; původní testy nebyly vykonány. [Meze kontroly](../../vyvoj/overeni-dokumentace.md#overeni-dohled-test-starsi-apk-20261023). Další soubory na této stránce nejsou tímto nově převzaté.

## Modul `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py`

<a id="symbol-8600bdbad44ca570"></a>
### `_synteticky_radek_older_ok`

**ID:** `SYMBOL-8600bdbad44ca570` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:72`

```python
_synteticky_radek_older_ok(monkeypatch)
```

Dočasně přidá testový řádek chybějícího stavu older_ok.

**Vstupy, výsledek, účinky a meze:** Autouse pytest fixture používá monkeypatch.setitem nad APP_COMPATIBILITY pro nevydanou 0.9.9, verdict older_ok, prestava_fungovat s funkcí X a odpovídající poznámku. Žádný soubor nemění; návrat původního slovníku zajišťuje životní cyklus monkeypatch, nikoli vlastní finally této funkce. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

**Současná fixture:** po dobu příslušného testu přidává dva syntetické řádky:0.9.9 s verdiktem older_ok a0.9.8 s verdiktem ok, textem nic a vlastním syntetickým popisem. Žádná skutečná vydaná verze se tím nestává kompatibilní. Záměrem je udržet obě větve testovatelné i bez staršího reálného zeleného řádku. Tato dokumentace fixture ani hlídač nespouštěla.


<a id="symbol-28f58ca8ce6237e3"></a>
### `test_ma_aktualni_je_zelene`

**ID:** `SYMBOL-28f58ca8ce6237e3` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:90`

```python
test_ma_aktualni_je_zelene()
```

Požaduje current pro hlášenou aktuální verzi.

**Vstupy, výsledek, účinky a meze:** CURRENT_APP_VERSION zachycené při importu s buildem +22 proti stejnému cíli musí mít verdict current, ikonu ✅ a needs_update false. Neověřuje samostatnou kompatibilitu ani skutečný build. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-d399f3006e08267d"></a>
### `test_novejsi_nez_server_je_taky_aktualni`

**ID:** `SYMBOL-d399f3006e08267d` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:96`

```python
test_novejsi_nez_server_je_taky_aktualni()
```

Požaduje current pro číselně novější testovou APK.

**Vstupy, výsledek, účinky a meze:** Pevná 1.99.0+1 proti _LATEST má current a needs_update false. Jde o hypotetické číslo; neprokazuje existenci nebo kompatibilitu takového vydání a může zestárnout, pokud cíl tuto mez přesáhne. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-15df731850d4e15f"></a>
### `test_starsi_ale_kompatibilni_je_varovani_bez_poplachu`

**ID:** `SYMBOL-15df731850d4e15f` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:102`

```python
test_starsi_ale_kompatibilni_je_varovani_bez_poplachu()
```

Rozlišuje starší ok řádek od nutné aktualizace.

**Vstupy, výsledek, účinky a meze:** _STARSI_OK je syntetická verze 0.9.8 vložená fixture pomocí monkeypatch; už nevybírá existující starší ok řádek z reálné matice. Pro něj s buildem +9 požaduje older_fine, ⚠️, needs_update false a text obou verzí i nespěchá. Test zde přímo nevolá hlídač, takže slovo bez poplachu pokrývá jen vstupní rozhodnutí. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-0c7c074b219a5768"></a>
### `test_starsi_s_omezenimi_potrebuje_novou`

**ID:** `SYMBOL-0c7c074b219a5768` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:110`

```python
test_starsi_s_omezenimi_potrebuje_novou()
```

Požaduje červenou aktualizaci syntetického older_ok.

**Vstupy, výsledek, účinky a meze:** 0.9.9+3 proti _LATEST má needs_update verdict, 🔴 a bool true; note obsahuje pošlete mu nové APK. Závisí na autouse fixture, není vydanou verzí. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-0680c9da18bf4991"></a>
### `test_nevime_neni_nikdy_zelene`

**ID:** `SYMBOL-0680c9da18bf4991` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:131`

```python
test_nevime_neni_nikdy_zelene(reported, latest)
```

Ověřuje neznámý výsledek pro osm připravených dvojic.

**Vstupy, výsledek, účinky a meze:** Reported None/prázdný/nightly/neznámá 0.0.1+1 proti _LATEST; syntetická starší APK proti latest None/prázdnému; aktuální APK proti None/garbage. Vždy unknown, ikona otazníku, přesná css flag-unknown bez ok a needs_update false. Není úplnou enumerací neplatných dat. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-590772c0f82a2489"></a>
### `test_nevime_rika_proc`

**ID:** `SYMBOL-590772c0f82a2489` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:139`

```python
test_nevime_rika_proc()
```

Kontroluje tři konkrétní vysvětlení neznámé aktualizace.

**Vstupy, výsledek, účinky a meze:** Při chybějícím cíli hledá Backend neposlal, při chybějící hlášené verzi neposlal a při neznámé 0.0.1 název APP_COMPATIBILITY. Neověřuje celý překlad ani jiný jazyk. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-50efdf765ddcbe87"></a>
### `test_nikdy_nevyhazuje`

**ID:** `SYMBOL-50efdf765ddcbe87` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:146`

```python
test_nikdy_nevyhazuje(raw)
```

Zkouší toleranci sedmi neobvyklých vstupů parseru.

**Vstupy, výsledek, účinky a meze:** Raw None,42,3.14,[],{},object() a 10000 znaků x; každý proti stejnému raw, _LATEST a None. Výsledek musí být jedním ze čtyř verdiktů. Žádný assert konkrétního verdiktu pro každou dvojici; název nikdy nelze rozšířit na libovolný objekt nebo vstup. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-dbfa3bd7a74a1a0c"></a>
### `test_verdikt_neni_status_badge`

**ID:** `SYMBOL-dbfa3bd7a74a1a0c` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:154`

```python
test_verdikt_neni_status_badge()
```

Odděluje CSS verze od agregovaného stavu.

**Vstupy, výsledek, účinky a meze:** Pro aktuální, syntetickou starší a chybějící verzi požaduje prefix flag- a odmítá state-. Žádný browser render nebo kontrola výsledné barvy. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-d2e8a278b66dc6d8"></a>
### `test_nejnovejsi_se_cte_z_obalky_system`

**ID:** `SYMBOL-d2e8a278b66dc6d8` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:164`

```python
test_nejnovejsi_se_cte_z_obalky_system()
```

Hlídá zdroj cíle APK a vybrané chybějící hodnoty.

**Vstupy, výsledek, účinky a meze:** Platný backend.latest_app_version se vrátí i ve stale obálce; chybějící pole, prázdná data, timeout dict a None vrací None. Nečte skutečný endpoint; stale není automaticky neplatnost konstanty cíle. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-f720f4e74e66af03"></a>
### `_system_s_apk`

**ID:** `SYMBOL-f720f4e74e66af03` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:188`

```python
_system_s_apk(latest=_LATEST, url_set=False)
```

Sestaví testový systém s cílovou APK a provozními stavy.

**Vstupy, výsledek, účinky a meze:** Default latest zachycuje _LATEST při definici, url_set false. Obálka obsahuje backend 1.28.0, předaný cíl a příznak URL; api/database/migrations/schedulers/storage ok, DB čas 1 ms, current/head 0088, match true, prázdný ingest. Čísla jsou fixture, nikoli živý stav. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-28efa5d1f35ad689"></a>
### `test_stranka_ukaze_ctyri_stavy`

**ID:** `SYMBOL-28efa5d1f35ad689` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:200`

```python
test_stranka_ukaze_ctyri_stavy(admin_client, fake_api)
```

Vloží čtyři druhy hlášení APK do testové stránky pacientů.

**Vstupy, výsledek, účinky a meze:** Fake system a čtyři pseudonymy: aktuální, starší ok, syntetická older_ok, chybějící verze. GET /patients musí mít 200; hledá záhlaví Nová APK?, tři známé popisky, flag-outdated, Nejnovější vydané APK a distribuční text. Přes název výslovně neassertuje popisek nevíme pro čtvrtý řádek ani přiřazení všech textů ke konkrétním buňkám. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-33ddec3d4f0b7f11"></a>
### `test_stranka_bez_udaje_ze_serveru_je_nevime_ne_zelena`

**ID:** `SYMBOL-33ddec3d4f0b7f11` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:223`

```python
test_stranka_bez_udaje_ze_serveru_je_nevime_ne_zelena(admin_client, fake_api)
```

Požaduje neznámý stav bez cílové verze backendu.

**Vstupy, výsledek, účinky a meze:** Spoléhá na výchozí fake /system bez latest a vloží aktuální APK. GET 200, v celé stránce nesmí být má aktuální; řádek vyříznutý textovými oddělovači má nevíme bez flag-ok, stránka vysvětluje chybějící údaj. Není browser ani skutečný výpadek. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-90fbf27693bdadec"></a>
### `_Clock`

**ID:** `SYMBOL-90fbf27693bdadec` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:242`

```python
_Clock()
```

Zastoupí skutečný čas řiditelnými hodinami scénáře.

**Vstupy, výsledek, účinky a meze:** Drží jednu timezone-aware datetime hodnotu. Volání pouze čte, advance ji explicitně posune; nepoužívá skutečné čekání nebo scheduler. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-ee429ab0a455da22"></a>
### `_Clock.__init__`

**ID:** `SYMBOL-ee429ab0a455da22` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:243`

```python
__init__(self)
```

Nastaví pevný začátek modelového času.

**Vstupy, výsledek, účinky a meze:** Při konstrukci uloží 24. září 2026 v 7:00 UTC. Žádný čas zařízení se nemění. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-58d6c983794b6ea0"></a>
### `_Clock.__call__`

**ID:** `SYMBOL-58d6c983794b6ea0` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:246`

```python
__call__(self)
```

Vrátí právě nastavený čas scénáře.

**Vstupy, výsledek, účinky a meze:** Bez parametrů a bez změny stavu vrací self.value; opakované volání samo čas neposouvá. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-ab84f721c48ce85e"></a>
### `_Clock.advance`

**ID:** `SYMBOL-ab84f721c48ce85e` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:249`

```python
advance(self, **kwargs)
```

Posune hodiny podle předaného timedelta.

**Vstupy, výsledek, účinky a meze:** Libovolné keyword argumenty předá timedelta a přičte k value. Nevaliduje kladnost, tedy může i vrátit čas; chyby argumentů timedelta propagují. Návrat None, žádný spánek. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-7c885cbe6d3d709a"></a>
### `_Client`

**ID:** `SYMBOL-7c885cbe6d3d709a` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:253`

```python
_Client()
```

Napodobí vymezené odpovědi backendu pro hlídač.

**Vstupy, výsledek, účinky a meze:** V paměti nese system a patients; get a get_patient_ops připravují testové obálky, přihlášení vrací zástupné credentials. Není skutečnou HTTP autentizací nebo ověřením všech endpointů. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-6e4294789eda69fa"></a>
### `_Client.__init__`

**ID:** `SYMBOL-6e4294789eda69fa` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:256`

```python
__init__(self, *, system, patients)
```

Uloží system a patients předané jako povinné keyword argumenty.

**Vstupy, výsledek, účinky a meze:** Přímé reference bez kopie, validace nebo inicializace sítě; mutace mezi cykly jsou viditelné. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-40e5e32852bf2e3d"></a>
### `_Client.login`

**ID:** `SYMBOL-40e5e32852bf2e3d` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:260`

```python
login(self, username, password)
```

Napodobí úspěšné přihlášení.

**Vstupy, výsledek, účinky a meze:** Username/password ignoruje; vrací BackendCredentials s nefunkčními testovými řetězci jwt/refresh. Bez logování nebo sítě. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-29fc81a58fa3b828"></a>
### `_Client.get`

**ID:** `SYMBOL-29fc81a58fa3b828` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:263`

```python
get(self, endpoint, token, *, window=None)
```

Vrátí připravenou odpověď jednoho z osmi endpointů.

**Vstupy, výsledek, účinky a meze:** /overview má prázdný system, /system uloženou obálku; /models,/system/ingest-health,/model-a/status,/model-a/shadow,/errors/top,/accounts-consents prázdnou obálku. Přístup dictionary indexem pro jiný endpoint vyvolá KeyError. Token/window ignoruje. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-612d05765be2c1e1"></a>
### `_Client.get_patient_ops`

**ID:** `SYMBOL-612d05765be2c1e1` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:276`

```python
get_patient_ops(self, token)
```

Zabalí aktuální paměťový seznam pacientů.

**Vstupy, výsledek, účinky a meze:** Předá patients do importovaných patient_ops_data a envelope, token ignoruje; neověřuje data skutečných osob ani API oprávnění. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-a792709ef66307e9"></a>
### `_pacient`

**ID:** `SYMBOL-a792709ef66307e9` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:280`

```python
_pacient(label, version)
```

Sestaví syntetické hlášení Androidu pro jeden pseudonym.

**Vstupy, výsledek, účinky a meze:** Předá label a version fixture patient; os android, sdk 36, widget_version a widget_version_at None. Nelze z toho odvodit skutečné zařízení nebo podporu OS. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-fe39f7f48a7bc424"></a>
### `_watcher`

**ID:** `SYMBOL-fe39f7f48a7bc424` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:287`

```python
_watcher(client, sent, clock)
```

Zapojí původní hlídač do paměťového testového prostředí.

**Vstupy, výsledek, účinky a meze:** Předá fake klienta, sender a hodiny, nefunkční credentials a testové URL; interval_seconds 1 a reminder_hours 3. Funkce pouze konstruuje watcher, sama nespouští cyklus. Adresa uložená ve zdroji se nepoužívá pro živý přístup. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-f22f6ba938fe3778"></a>
### `_watcher.sender`

**ID:** `SYMBOL-f22f6ba938fe3778` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:288`

```python
sender(url, payload)
```

Zachytí payload místo odeslání.

**Vstupy, výsledek, účinky a meze:** Async append payloadu do předaného sent; url ignoruje, žádný webhook. Ukládá referenci, nikoli hlubokou kopii. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-30c177dd10484efb"></a>
### `_o_apk`

**ID:** `SYMBOL-30c177dd10484efb` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:304`

```python
_o_apk(sent)
```

Vybere záznamy podle prefixu komponenty aktualizace APK.

**Vstupy, výsledek, účinky a meze:** Vrací nový seznam původních payload objektů s component.startswith(APK_OUTDATED_PREFIX). Chybějící klíč nebo neřetězec není zachycen; nefiltruje severity nebo pseudonym. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-4e6fcd3480a8117a"></a>
### `test_poplach_jen_u_cervene`

**ID:** `SYMBOL-4e6fcd3480a8117a` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:308`

```python
test_poplach_jen_u_cervene()
```

Požaduje jednu událost APK pro stav needs_update.

**Vstupy, výsledek, účinky a meze:** Ve třech připravených pacientech je aktuální, starší ok a syntetická older_ok. Jeden cyklus má po filtraci APK pouze P-cccc33, critical, pseudonym a obě verze, pokyn pošlete mu APK/distribuce je ruční a URL končící /patients. Není to automatická distribuce ani fyzický poplach. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-5d3d96989c04a4de"></a>
### `test_zprava_rekne_ze_appka_nabidne_odkaz_kdyz_je_nastaveny`

**ID:** `SYMBOL-5d3d96989c04a4de` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:330`

```python
test_zprava_rekne_ze_appka_nabidne_odkaz_kdyz_je_nastaveny()
```

Ověřuje text odlišné cesty distribuce při příznaku URL.

**Vstupy, výsledek, účinky a meze:** Synthetic older_ok a url_set true; první APK message obsahuje appka mu ho nabídne sama a neobsahuje http. Nekontroluje samotné otevření odkazu, jeho existenci nebo počet všech událostí. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-62ce828a9fd8594f"></a>
### `test_neposila_se_dokola`

**ID:** `SYMBOL-62ce828a9fd8594f` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:342`

```python
test_neposila_se_dokola()
```

Požaduje jediné oznámení o stále stejné starší APK.

**Vstupy, výsledek, účinky a meze:** Dvanáct cyklů stejného watcheru s posunem hodin o 4 h po každém; cykly tedy proběhnou v časech 0 až 44 h, hodiny skončí na 48 h. Po filtraci APK očekává jen jednu critical. Není to 48 h běhu procesu ani zkouška restartu. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-91ccfb8b57e0e3ec"></a>
### `test_zotaveni_az_kdyz_heartbeat_prinese_novou`

**ID:** `SYMBOL-91ccfb8b57e0e3ec` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:356`

```python
test_zotaveni_az_kdyz_heartbeat_prinese_novou()
```

Požaduje jediné zotavení po změně nahlášené APK na aktuální.

**Vstupy, výsledek, účinky a meze:** Po prvním critical posune hodiny o 30 h, nahradí patients aktuální verzí, provede cyklus a po dalších 30 h ještě jeden. APK severity přesně critical/recovery; recovery obsahuje pseudonym a novou verzi, nesmí obsahovat zdrav. Nový heartbeat se simuluje výměnou objektu. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-20c4becd4c8b207e"></a>
### `test_starsi_ale_staci_je_taky_zotaveni`

**ID:** `SYMBOL-20c4becd4c8b207e` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:377`

```python
test_starsi_ale_staci_je_taky_zotaveni()
```

Připouští zotavení i na starší ok verzi.

**Vstupy, výsledek, účinky a meze:** Po cyklu syntetické older_ok přepíše tentýž pseudonym na _STARSI_OK a ihned znovu zavolá watcher bez posunu hodin. Očekává critical/recovery. Nevyžaduje nejnovější APK. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-b3082ff30c9da479"></a>
### `test_bez_udaje_ze_serveru_ani_poplach_ani_zotaveni`

**ID:** `SYMBOL-b3082ff30c9da479` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:390`

```python
test_bez_udaje_ze_serveru_ani_poplach_ani_zotaveni()
```

Zachovává poslední problém při neznámých následných datech.

**Vstupy, výsledek, účinky a meze:** Po jednom critical postupně chybí latest, přichází timeout obálka a pak chybí verze telefonu. Po třech dalších cyklech je seznam APK stále jen critical. Neprokazuje všechny možné chyby parseru, skutečný timeout ani změnu stavu jiné komponenty. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-f0425ed48476979c"></a>
### `test_bez_udaje_ze_serveru_se_nikdy_nezacne`

**ID:** `SYMBOL-f0425ed48476979c` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:417`

```python
test_bez_udaje_ze_serveru_se_nikdy_nezacne()
```

Požaduje žádnou novou APK událost bez známého cíle.

**Vstupy, výsledek, účinky a meze:** Od prvního cyklu /system bez latest a telefon s older_ok; filtrovaný seznam APK prázdný. Název nikdy se vztahuje na tento jediný cyklus. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-54be88a9a5060d03"></a>
### `test_kazdy_pacient_ma_vlastni_zpravu`

**ID:** `SYMBOL-54be88a9a5060d03` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:426`

```python
test_kazdy_pacient_ma_vlastni_zpravu()
```

Odděluje stav aktualizace dvou pseudonymů.

**Vstupy, výsledek, účinky a meze:** Po prvním cyklu P-cccc33 přidá druhý P-eeee55 se stejnou syntetickou verzí a provede druhý cyklus. Seřazené APK komponenty musí obsahovat přesně oba prefixované pseudonymy. Nezkouší větší množinu nebo skutečné účty. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-b0f8616fc08b5374"></a>
### `test_ve_zprave_je_pseudonym_ne_email`

**ID:** `SYMBOL-b0f8616fc08b5374` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:441`

```python
test_ve_zprave_je_pseudonym_ne_email()
```

Hlídá absenci zavináče v připravených APK zprávách.

**Vstupy, výsledek, účinky a meze:** Po syntetickém cyklu kontroluje každý filtrovaný message a component bez @. Neassertuje jejich neprázdnost ani explicitní přítomnost pseudonymu a není úplným auditem osobních údajů; prázdný výběr by for cyklem prošel. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-ecad957632f990f6"></a>
### `test_apk_je_bez_pripominky_ale_staticky_seznam_se_nezmenil`

**ID:** `SYMBOL-ecad957632f990f6` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:451`

```python
test_apk_je_bez_pripominky_ale_staticky_seznam_se_nezmenil()
```

Rozlišuje prefixovou výjimku a pevný seznam bez připomínek.

**Vstupy, výsledek, účinky a meze:** bez_pripominky pro APK_OUTDATED_PREFIX+P-cccc33 true, pro backup a patient:P-cccc33 false. Žádná položka BEZ_PRIPOMINKY nesmí začínat APK prefixem. Nevyžaduje přesnou rovnost celého statického seznamu navzdory názvu. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-c15edfc3eab63bfc"></a>
### `test_stara_apk_nepredbehne_pacienta_ve_fronte`

**ID:** `SYMBOL-c15edfc3eab63bfc` · **Umístění:** `admin-dashboard/tests/test_stara_apk_poplach_2026_09_24.py:460`

```python
test_stara_apk_nepredbehne_pacienta_ve_fronte()
```

Požaduje přednost události pacientské telemetrie před APK.

**Vstupy, výsledek, účinky a meze:** Připraví starší APK u dvou pseudonymů, druhý má critical/cgm_stale. Index patient:P-ffff66 v celkovém pořadí musí být menší než nejmenší index APK komponent. Neřeší všechny typy priorit ani dobu skutečného doručení. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

## Modul `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py`

<a id="symbol-e51084a05231f2ad"></a>
### `_synteticky_radek_older_ok`

**ID:** `SYMBOL-e51084a05231f2ad` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:55`

```python
_synteticky_radek_older_ok(monkeypatch)
```

Dočasně přidá testový řádek chybějícího stavu older_ok.

**Vstupy, výsledek, účinky a meze:** Autouse pytest fixture používá monkeypatch.setitem nad APP_COMPATIBILITY pro nevydanou 0.9.9, verdict older_ok, prestava_fungovat s funkcí X a odpovídající poznámku. Žádný soubor nemění; návrat původního slovníku zajišťuje životní cyklus monkeypatch, nikoli vlastní finally této funkce. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-a164649254d9f018"></a>
### `_Clock`

**ID:** `SYMBOL-a164649254d9f018` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:63`

```python
_Clock()
```

Zastoupí skutečný čas řiditelnými hodinami scénáře.

**Vstupy, výsledek, účinky a meze:** Drží jednu timezone-aware datetime hodnotu. Volání pouze čte, advance ji explicitně posune; nepoužívá skutečné čekání nebo scheduler. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-89607db221f0ce19"></a>
### `_Clock.__init__`

**ID:** `SYMBOL-89607db221f0ce19` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:64`

```python
__init__(self)
```

Nastaví pevný začátek modelového času.

**Vstupy, výsledek, účinky a meze:** Při konstrukci uloží 25. září 2026 v 1:00 UTC. Žádný čas zařízení se nemění. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-30df45f406a16298"></a>
### `_Clock.__call__`

**ID:** `SYMBOL-30df45f406a16298` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:67`

```python
__call__(self)
```

Vrátí právě nastavený čas scénáře.

**Vstupy, výsledek, účinky a meze:** Bez parametrů a bez změny stavu vrací self.value; opakované volání samo čas neposouvá. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-c0bb1b79be5ede6c"></a>
### `_Clock.advance`

**ID:** `SYMBOL-c0bb1b79be5ede6c` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:70`

```python
advance(self, **kwargs)
```

Posune hodiny podle předaného timedelta.

**Vstupy, výsledek, účinky a meze:** Libovolné keyword argumenty předá timedelta a přičte k value. Nevaliduje kladnost, tedy může i vrátit čas; chyby argumentů timedelta propagují. Návrat None, žádný spánek. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-143d220aad6e5bf5"></a>
### `_system`

**ID:** `SYMBOL-143d220aad6e5bf5` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:74`

```python
_system(latest=None)
```

Připraví jednoduchý zdravý systém s volitelným cílem APK.

**Vstupy, výsledek, účinky a meze:** Vždy database/migrations/schedulers ok. Backend 1.28.0 a latest_app_version přidá jen při truthy latest; None i prázdný řetězec vynechají celý backend blok. Vrací testovou envelope, bez živého dotazu. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-02664fa009c5fe73"></a>
### `_Client`

**ID:** `SYMBOL-02664fa009c5fe73` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:85`

```python
_Client()
```

Napodobí vymezené odpovědi backendu pro hlídač.

**Vstupy, výsledek, účinky a meze:** V paměti nese system a patients; get a get_patient_ops připravují testové obálky, přihlášení vrací zástupné credentials. Není skutečnou HTTP autentizací nebo ověřením všech endpointů. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-f64fbe1311ea922e"></a>
### `_Client.__init__`

**ID:** `SYMBOL-f64fbe1311ea922e` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:88`

```python
__init__(self, patients=None, *, system=None)
```

Inicializuje přepínatelné chyby paměťového klienta.

**Vstupy, výsledek, účinky a meze:** Patients None nahradí novým seznamem, jiný vstup uchová. System přes system or _system, tedy i prázdný dict nahrazuje defaultem. auth_fail false, login_error None, logins 0; bez IO. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-d9911c016a9bee14"></a>
### `_Client.login`

**ID:** `SYMBOL-d9911c016a9bee14` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:95`

```python
login(self, username, password)
```

Počítá pokusy a případně napodobí odmítnutí loginu.

**Vstupy, výsledek, účinky a meze:** Nejdřív logins+=1; truthy login_error vyvolá ApiError s daným kódem a HTTP 401. Jinak vrací testové credentials. Username/password se neověřují. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-f29b84e75ebe967d"></a>
### `_Client._401`

**ID:** `SYMBOL-f29b84e75ebe967d` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:102`

```python
_401()
```

Připraví chybnou obálku stejným helperem jako API klient.

**Vstupy, výsledek, účinky a meze:** Statická metoda lokálně importuje DashboardApiClient a volá _unknown_envelope(unauthenticated). Není HTTP 401 z reálného serveru; tato importovaná větev zde nebyla vykonána. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-5f00088929d1894b"></a>
### `_Client.get`

**ID:** `SYMBOL-5f00088929d1894b` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:108`

```python
get(self, endpoint, token, *, window=None)
```

Vrátí fake endpoint nebo unauthenticated obálku.

**Vstupy, výsledek, účinky a meze:** Při auth_fail vždy _401. Jinak /overview nese system.database ok, /system uloženou obálku a šest dalších endpointů prázdnou. Jiné jméno vyvolá KeyError, token/window ignoruje. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-b9edd1e737f17ed7"></a>
### `_Client.get_patient_ops`

**ID:** `SYMBOL-b9edd1e737f17ed7` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:123`

```python
get_patient_ops(self, token)
```

Napodobí platnou či odmítnutou odpověď pacientů.

**Vstupy, výsledek, účinky a meze:** Při auth_fail _401, jinak envelope(patient_ops_data(patients)); token ignoruje. Výsledek lze mezi cykly změnit přepsáním self.patients. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-4663309cb0c1fee7"></a>
### `_Sender`

**ID:** `SYMBOL-4663309cb0c1fee7` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:129`

```python
_Sender()
```

Zaznamená pokusy a simuluje selhávání vybraných kanálů.

**Vstupy, výsledek, účinky a meze:** Dva seznamy attempts/delivered drží dvojice URL a původního payloadu. Úspěch znamená přidání do seznamu; žádné skutečné potvrzení přijímače. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-20c2f7dd6a1931a4"></a>
### `_Sender.__init__`

**ID:** `SYMBOL-20c2f7dd6a1931a4` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:132`

```python
__init__(self, fail_first=0, *, fail_urls=None)
```

Nastaví počet nebo trvalé směrování syntetických chyb.

**Vstupy, výsledek, účinky a meze:** Default fail_first 0, fail_urls None, dva nové seznamy. Nenulové fail_first s explicitní množinou URL se při call nesnižuje, takže odpovídající kanál selhává až do ruční změny nastavení. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-2c7f27a8e40442b0"></a>
### `_Sender.__call__`

**ID:** `SYMBOL-2c7f27a8e40442b0` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:138`

```python
__call__(self, url, payload)
```

Přidá pokus a podle řízeného stavu vrátí nebo vyhodí.

**Vstupy, výsledek, účinky a meze:** Vždy append do attempts. Je-li fail_first>0 a fail_urls None nebo obsahuje url, vyhodí OSError; pouze při fail_urls None předtím sníží počítadlo. Jinak append do delivered. Payloady nekopíruje, případná pozdější mutace by se promítla i do evidence. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-5a4389bad2ac4feb"></a>
### `_watcher`

**ID:** `SYMBOL-5a4389bad2ac4feb` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:147`

```python
_watcher(client, sender, clock, *, secondary=None, pings=None)
```

Sestaví hlídač se dvěma volitelnými testovými cestami.

**Vstupy, výsledek, účinky a meze:** Fake klient/sender/hodiny, interval 1 s a reminder 3 h, zástupné credentials, HA URL a volitelná secondary. Deadman URL a pinger zapne jen pokud pings není None; prázdný seznam je tedy aktivní. Sama žádný cyklus ani síť nespouští. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-30ae639288b99f2d"></a>
### `_watcher.pinger`

**ID:** `SYMBOL-30ae639288b99f2d` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:148`

```python
pinger(url)
```

Zaznamená požadavek na potvrzení běhu bez síťového přenosu.

**Vstupy, výsledek, účinky a meze:** Async přidá url do uzavřeného pings seznamu. Pokud by byl callback přímo zavolán s pings None, selže; konstruktor ho v tomto případě watcheru nepředává. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-b0e243e812cf6b65"></a>
### `_komponenta`

**ID:** `SYMBOL-b0e243e812cf6b65` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:167`

```python
_komponenta(entries, component)
```

Vybere payloady jedné přesné komponenty.

**Vstupy, výsledek, účinky a meze:** Ze seznamu dvojic URL/payload vrací původní payloady s component==požadovaný text. URL zahazuje, prefix ani severity nevyhodnocuje; chybný tvar vstupu není zachycen. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-b5889d693d273a03"></a>
### `_pacient_mrtvy`

**ID:** `SYMBOL-b5889d693d273a03` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:171`

```python
_pacient_mrtvy()
```

Připraví syntetický kritický stav telemetrie.

**Vstupy, výsledek, účinky a meze:** Fixture patient pro P-000aaa se state critical a reason heartbeat_stale. Název helperu neoznačuje zdravotní stav člověka; jde o nedoručené provozní hlášení. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-20f3b6e7b7328110"></a>
### `test_noc_ha_vypadne_prave_kdyz_pacientovi_zamrzne_hlidani_poplach_prijde_za_5_min`

**ID:** `SYMBOL-20f3b6e7b7328110` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:180`

```python
test_noc_ha_vypadne_prave_kdyz_pacientovi_zamrzne_hlidani_poplach_prijde_za_5_min()
```

Požaduje opakování nedoručené kritické události v dalším ručním cyklu.

**Vstupy, výsledek, účinky a meze:** Sender selže jednou. V čase 0 první pokus bez delivered, po posunu 5 min druhý pokus a právě critical; po dalších 5 min stále jen dva pokusy dané pacientské komponenty. Název 5 min je řízený posun hodin, nikoli ověřený interval běžícího scheduleru; tříhodinovou připomínku test nedočká. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-dacbe44e938f8be7"></a>
### `test_bez_pripominky_komponenta_se_po_vypadku_ha_neztrati_navzdy`

**ID:** `SYMBOL-dacbe44e938f8be7` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:209`

```python
test_bez_pripominky_komponenta_se_po_vypadku_ha_neztrati_navzdy()
```

Požaduje retry selhání i pro APK bez připomínek.

**Vstupy, výsledek, účinky a meze:** Ověří prefix bez_pripominky, synthetic 0.9.9, jeden neúspěšný pokus, po 5 min druhý a právě critical. Následuje šest posunů po 4 h a cyklů, stále jen dva pokusy. Rozlišuje retry nedoručené události od opakování již doručené informace. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-b96cc51cbb2f0975"></a>
### `test_trvale_mrtvy_ha_zkousi_nejvys_jednou_za_cyklus_a_po_navratu_dorucí`

**ID:** `SYMBOL-b96cc51cbb2f0975` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:239`

```python
test_trvale_mrtvy_ha_zkousi_nejvys_jednou_za_cyklus_a_po_navratu_dorucí()
```

Požaduje jeden pokus na řízený cyklus při trvalejší chybě.

**Vstupy, výsledek, účinky a meze:** Sender fail_first10000, čtyři cykly po 5 min mají kumulativně 1–4 pokusy a žádné doručení pacientské komponenty. Poté fail_first ručně 0 a další cyklus doručí jedinou critical. Nečeká na 10000 pokusů ani nezkouší backoff v reálné síti. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-c783825225a3dae9"></a>
### `test_nedorucene_zotaveni_se_taky_zkusi_znovu`

**ID:** `SYMBOL-c783825225a3dae9` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:257`

```python
test_nedorucene_zotaveni_se_taky_zkusi_znovu()
```

Požaduje opakování nedoručené recovery události.

**Vstupy, výsledek, účinky a meze:** Nejdřív doručí critical, potom přepne stejného pacienta na ok a sender na jednu chybu. Po dvou cyklech s5min posuny je delivered critical/recovery. Neassertuje mezilehlý seznam attempts nebo konkrétní počet ostatních událostí. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-45c26cb8e8cd7aeb"></a>
### `test_staci_jeden_kanal_druhy_uz_se_neopakuje`

**ID:** `SYMBOL-45c26cb8e8cd7aeb` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:277`

```python
test_staci_jeden_kanal_druhy_uz_se_neopakuje()
```

Považuje jednu úspěšnou cestu za doručení události.

**Vstupy, výsledek, účinky a meze:** Sender trvale odmítá HA díky fail_urls, sekundární NTFY projde. Po dvou cyklech oddělených 5 min má pacientská komponenta attempts přesně HA,NTFY a delivered pouze NTFY. Dokládal by stav stroje v tomto nosiči, nikoli reálnou redundanci či doručení obou kanálů. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-05193a9351c0f1e1"></a>
### `_komponenta_s_url`

**ID:** `SYMBOL-05193a9351c0f1e1` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:291`

```python
_komponenta_s_url(entries, component)
```

Vybere události přesné komponenty a zachová adresu kanálu.

**Vstupy, výsledek, účinky a meze:** Vrací dvojice původního URL/payloadu, pokud payload.component odpovídá. Nemění pořadí, neprovádí kopii payloadu a neřeší neplatné vstupy. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-d4ab8c3df325c7c4"></a>
### `test_401_z_backendu_deadman_nepinguje_a_po_dvou_cyklech_prijde_watcher_auth`

**ID:** `SYMBOL-d4ab8c3df325c7c4` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:300`

```python
test_401_z_backendu_deadman_nepinguje_a_po_dvou_cyklech_prijde_watcher_auth()
```

Odděluje ztrátu oprávnění hlídače od výpadku backendu.

**Vstupy, výsledek, účinky a meze:** Úspěšný fake login, ale všechna čtení unauthenticated. Dva cykly po 5 min: žádné pings, právě watcher_auth critical a žádný backend alert. Po vypnutí auth_fail a dalším 5min cyklu watcher_auth critical/recovery a právě jeden ping. Nevykonává HTTP 401/403 ani skutečný refresh tokenu. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-e6805999db837ec3"></a>
### `test_jediny_401_cyklus_expirace_tokenu_nevyrobi_zadnou_zpravu`

**ID:** `SYMBOL-e6805999db837ec3` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:329`

```python
test_jediny_401_cyklus_expirace_tokenu_nevyrobi_zadnou_zpravu()
```

Požaduje tiché překlenutí jedné chybné auth obálky.

**Vstupy, výsledek, účinky a meze:** Tři cykly ok/unauthenticated/ok s5min posuny. Delivered musí zůstat prázdné a pings přesně dvakrát. Expiraci simuluje boolean, skutečnou životnost JWT nevyhodnocuje; počet loginů přestože jej fixture eviduje, test neassertuje. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-a6be03ad1c0a0da2"></a>
### `test_trvale_odmitnuty_login_je_taky_watcher_auth`

**ID:** `SYMBOL-a6be03ad1c0a0da2` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:348`

```python
test_trvale_odmitnuty_login_je_taky_watcher_auth()
```

Požaduje auth událost po dvou odmítnutých přihlášeních.

**Vstupy, výsledek, účinky a meze:** login_error unauthenticated vyvolá ApiError 401; dva cykly oddělené 5 min, žádný ping a jediný watcher_auth critical s textem přihlásit. Nezkouší obnovu tohoto konkrétního login_error ani živé oprávnění. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-b12b80f8314dcbf4"></a>
### `test_bez_platnych_dat_pacientu_se_nepinguje`

**ID:** `SYMBOL-b12b80f8314dcbf4` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:365`

```python
test_bez_platnych_dat_pacientu_se_nepinguje()
```

Nepotvrzuje běh při nečitelném pacientském řezu.

**Vstupy, výsledek, účinky a meze:** Přepíše get_patient_ops callbackem vracejícím chybnou obálku patient_ops_privacy_violation; jeden cyklus má pings prázdné. Nekontroluje přesný seznam odeslaných alertů ani všechny podoby porušených dat. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).

<a id="symbol-a864a063477c85e0"></a>
### `test_bez_platnych_dat_pacientu_se_nepinguje.rozbity_rez`

**ID:** `SYMBOL-a864a063477c85e0` · **Umístění:** `admin-dashboard/tests/test_poplach_opakovani_2026_09_25.py:371`

```python
rozbity_rez(token)
```

Vrátí připravený chybový stav soukromí kontraktu.

**Vstupy, výsledek, účinky a meze:** Token ignoruje, lokálně importuje DashboardApiClient a volá _unknown_envelope(patient_ops_privacy_violation). Nenese skutečné osobní údaje a neprovádí HTTP. Zdroj je zde pouze čten a vysvětlen; původní test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Výklad scénářů a omezení](../../vyvoj/testy-poplachu-dohledu.md), [pravidla hlídače](../../technika/dohled-hlidac.md) a [rozdělení důkazů](../../vyvoj/overeni-dokumentace.md).
