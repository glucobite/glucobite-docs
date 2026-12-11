# Reference starších testů matice verzí

[Reference](../README.md) · [Co testy dokládají](../../vyvoj/testy-starsi-matice.md)

88 významových karet patnácti celých modulů. Stav přezkoumán proti zdroji 18. října 2026; původní testy nebyly při tvorbě dokumentace spuštěny. Historická čísla jsou vstupy a textové podmínky scénářů, nikoli dnešní doporučení k instalaci.

## Modul `admin-dashboard/tests/test_b6_matice_2026_09_30.py`

<a id="symbol-36d7a24c20a5fd5a"></a>
### `test_widget_1_28_0_nikdy_nenasazeny_neni_zeleny`

**ID:** `SYMBOL-36d7a24c20a5fd5a` · **Umístění:** `admin-dashboard/tests/test_b6_matice_2026_09_30.py:29`

```python
test_widget_1_28_0_nikdy_nenasazeny_neni_zeleny()
```

Chrání záporné označení widgetu 1.28.0.

**Vstupy, výsledek, účinky a meze:** Vyžaduje known_issue, slova nikdy nenasazeno a 1.28.1 v poznámce; widget_version_verdict s neznámým backendem nesmí mít zelenou ikonu a musí zmiňovat závadu. Neověřuje skutečný build, paměť hodinek ani historii nasazení. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-5efd7d8e4c21dfd0"></a>
### `test_widget_1_28_1_je_cilova_verze`

**ID:** `SYMBOL-5efd7d8e4c21dfd0` · **Umístění:** `admin-dashboard/tests/test_b6_matice_2026_09_30.py:40`

```python
test_widget_1_28_1_je_cilova_verze()
```

Hlídá zachování nezávadového hodnocení widgetu 1.28.1 a dolní mez současného cíle.

**Vstupy, výsledek, účinky a meze:** Číselná trojice CURRENT_WIDGET_VERSION musí být nejméně (1, 28, 1); řádek 1.28.1 připouští ok nebo older_ok. Název je historický a už netvrdí, že 1.28.1 je dnešní cíl. Nezkouší instalované zařízení. Změněné tělo bylo přezkoumáno staticky 25. října a nebylo znovu vykonáno.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-36c04b8a68fcffeb"></a>
### `test_widget_1_26_a_1_27_posilaji_na_1_28_1`

**ID:** `SYMBOL-36c04b8a68fcffeb` · **Umístění:** `admin-dashboard/tests/test_b6_matice_2026_09_30.py:51`

```python
test_widget_1_26_a_1_27_posilaji_na_1_28_1()
```

Kontroluje texty náhrady dvou vadných widgetů.

**Vstupy, výsledek, účinky a meze:** Pro 1.26.0 a 1.27.0 požaduje known_issue, Out Of Memory a Nahrajte 1.28.1; odmítá Nahrajte 1.28.0. Jde o slovník, ne reprodukci nedostatku paměti. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-54c393fcf35f24f4"></a>
### `test_zadna_poznamka_widgetu_neposila_na_nevydanou_1_28_0`

**ID:** `SYMBOL-54c393fcf35f24f4` · **Umístění:** `admin-dashboard/tests/test_b6_matice_2026_09_30.py:61`

```python
test_zadna_poznamka_widgetu_neposila_na_nevydanou_1_28_0()
```

Zakazuje dva doslovné pokyny k widgetu 1.28.0.

**Vstupy, výsledek, účinky a meze:** Projde všechny poznámky a odmítne Nahrajte 1.28.0 i oprava 1.28.0. Neposkytuje obecné jazykové rozpoznání jinak formulovaného doporučení. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-9868af554e8942f5"></a>
### `test_apk_1_19_0_je_starsi_vydani_a_rika_co_chybi`

**ID:** `SYMBOL-9868af554e8942f5` · **Umístění:** `admin-dashboard/tests/test_b6_matice_2026_09_30.py:67`

```python
test_apk_1_19_0_je_starsi_vydani_a_rika_co_chybi()
```

Hlídá zachovaný historický řádek APK 1.19.0.

**Vstupy, výsledek, účinky a meze:** Připouští older_ok i known_issue; prestava_fungovat nesmí být doslova nic, ale chybějící pole se prázdným defaultem tímto assertem neodmítne. Poznámka musí obsahovat pera, IOB a 1.20.0. Neověřuje účinek těchto funkcí. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-b118bea5a14fa4b0"></a>
### `test_apk_1_20_0_je_aktualni_a_1_19_0_potrebuje_novou`

**ID:** `SYMBOL-b118bea5a14fa4b0` · **Umístění:** `admin-dashboard/tests/test_b6_matice_2026_09_30.py:77`

```python
test_apk_1_20_0_je_aktualni_a_1_19_0_potrebuje_novou()
```

Porovná dvě verze proti pevnému historickému cíli.

**Vstupy, výsledek, účinky a meze:** Pouze existence řádku 1.20.0; proti cíli 1.20.0 má 1.19.0+27 needs_update true a 1.20.0+28 false. Název netvrdí, že 1.20.0 je aktuálním vydáním dnes. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-b43b36efad122cb2"></a>
### `test_zadne_doporuceni_apk_neposila_na_1_19_0`

**ID:** `SYMBOL-b43b36efad122cb2` · **Umístění:** `admin-dashboard/tests/test_b6_matice_2026_09_30.py:86`

```python
test_zadne_doporuceni_apk_neposila_na_1_19_0()
```

Zakazuje doslovný starý pokyn k APK 1.19.0.

**Vstupy, výsledek, účinky a meze:** Ve všech poznámkách hledá přesný řetězec pošlete člověku APK **1.19.0**. Nevylučuje každou jinou formulaci nebo samotnou historickou zmínku. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-abea145109ef83b6"></a>
### `test_backend_1_34_0_ma_radek_s_migraci_0095`

**ID:** `SYMBOL-abea145109ef83b6` · **Umístění:** `admin-dashboard/tests/test_b6_matice_2026_09_30.py:91`

```python
test_backend_1_34_0_ma_radek_s_migraci_0095()
```

Hlídá metadata historického backendu 1.34.0.

**Vstupy, výsledek, účinky a meze:** Řádek musí mít ok a v poznámce 0095 i 1.20.0. Migraci ani API neprovádí. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-780623b999a26859"></a>
### `test_dohled_1_15_4`

**ID:** `SYMBOL-780623b999a26859` · **Umístění:** `admin-dashboard/tests/test_b6_matice_2026_09_30.py:100`

```python
test_dohled_1_15_4()
```

Požaduje nejméně dohled 1.15.4 ve zdroji.

**Vstupy, výsledek, účinky a meze:** Rozdělí DASHBOARD_VERSION podle teček, části převede int a lexikograficky porovná tuple >= (1,15,4). Nejde o test přesné aktuální nebo nasazené verze; chybný číselný text vyhodí ValueError. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

## Modul `admin-dashboard/tests/test_b7_matice_2026_09_30.py`

<a id="symbol-508c6cbd47582deb"></a>
### `test_apk_1_21_0_je_aktualni`

**ID:** `SYMBOL-508c6cbd47582deb` · **Umístění:** `admin-dashboard/tests/test_b7_matice_2026_09_30.py:21`

```python
test_apk_1_21_0_je_aktualni()
```

Zachovává metadata APK 1.21.0 a srovnání se sebou.

**Vstupy, výsledek, účinky a meze:** Poznámka obsahuje 1.34 a beze změny; app_update_verdict(1.21.0+29,1.21.0) má needs_update false. Samotný verdikt kompatibility tohoto řádku test nekontroluje. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-256f1f07398db314"></a>
### `test_apk_1_20_0_je_starsi_vydani_a_rika_co_chybi`

**ID:** `SYMBOL-256f1f07398db314` · **Umístění:** `admin-dashboard/tests/test_b7_matice_2026_09_30.py:31`

```python
test_apk_1_20_0_je_starsi_vydani_a_rika_co_chybi()
```

Kontroluje důvody omezení APK 1.20.0.

**Vstupy, výsledek, účinky a meze:** Verdikt older_ok nebo known_issue; pole s defaultem prázdného řetězce není nic. Poznámka obsahuje prostřik, zobrazení, IOB, alarmy, **1.23.0**, 1.21.0 a 1.22.0. Proti historickému cíli 1.21.0 má 1.20.0+28 needs_update. Nezkouší aktuální alarmy. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-d5b60705280064d6"></a>
### `test_zadne_doporuceni_apk_neposila_na_1_20_0`

**ID:** `SYMBOL-d5b60705280064d6` · **Umístění:** `admin-dashboard/tests/test_b7_matice_2026_09_30.py:45`

```python
test_zadne_doporuceni_apk_neposila_na_1_20_0()
```

Zakazuje přesný pokyn k distribuci APK 1.20.0.

**Vstupy, výsledek, účinky a meze:** Prochází všechny poznámky a odmítá pošlete člověku APK **1.20.0**; samotné uvedení verze nebo jiná formulace testem neprojde jako stejná shoda. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-3fcd10bd0a20f184"></a>
### `test_backend_1_34_1_bez_migrace`

**ID:** `SYMBOL-3fcd10bd0a20f184` · **Umístění:** `admin-dashboard/tests/test_b7_matice_2026_09_30.py:50`

```python
test_backend_1_34_1_bez_migrace()
```

Hlídá metadata backendu 1.34.1.

**Vstupy, výsledek, účinky a meze:** Řádek ok; poznámka obsahuje Bez migrace, 0095, Health Connect a 1.21.0. Přítomnost textu není ověření schématu nebo integrace. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-2fe72fe482d88fb6"></a>
### `test_dohled_1_15_5`

**ID:** `SYMBOL-2fe72fe482d88fb6` · **Umístění:** `admin-dashboard/tests/test_b7_matice_2026_09_30.py:60`

```python
test_dohled_1_15_5()
```

Požaduje zdrojovou verzi dohledu alespoň 1.15.5.

**Vstupy, výsledek, účinky a meze:** Tuple int částí DASHBOARD_VERSION musí být >= (1,15,5); nekontroluje přesné dnešní číslo nebo nasazení. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

## Modul `admin-dashboard/tests/test_b7_nejnovejsi_apk_2026_09_30.py`

<a id="symbol-3cad3a76e5ca74a1"></a>
### `_backend_blok`

**ID:** `SYMBOL-3cad3a76e5ca74a1` · **Umístění:** `admin-dashboard/tests/test_b7_nejnovejsi_apk_2026_09_30.py:49`

```python
_backend_blok(latest=_LATEST)
```

Sestaví testová metadata backendu a nejnovější APK.

**Vstupy, výsledek, účinky a meze:** Vrací nový dict version 1.34.1, latest_app_version z argumentu s defaultem CURRENT_APP_VERSION zachyceným při definici a app_update_url_set false. Není to požadavek na server. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-abde0ec0343976f2"></a>
### `test_stav_platformy_neschova_nejnovejsi_apk`

**ID:** `SYMBOL-abde0ec0343976f2` · **Umístění:** `admin-dashboard/tests/test_b7_nejnovejsi_apk_2026_09_30.py:54`

```python
test_stav_platformy_neschova_nejnovejsi_apk(state)
```

Odděluje agregovaný stav platformy od hlášeného cíle APK.

**Vstupy, výsledek, účinky a meze:** Parametrizace ok/degraded/stale/unknown; freshness stale pouze pro stale, jinak fresh. Syntetická obálka obsahuje backend blok a parser musí vrátit _LATEST. Neověřuje čtyři skutečné stavy infrastruktury. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-1760b1f214b5257c"></a>
### `test_obalka_ktera_nedorazila_je_porad_nevime`

**ID:** `SYMBOL-1760b1f214b5257c` · **Umístění:** `admin-dashboard/tests/test_b7_nejnovejsi_apk_2026_09_30.py:61`

```python
test_obalka_ktera_nedorazila_je_porad_nevime()
```

Odmítá číslo APK v chybné nebo neúplné obálce.

**Vstupy, výsledek, účinky a meze:** Timeout s data None, http_5xx i přes přítomná data, chybějící latest_app_version a pouze mezery musí vrátit None. Pole error_code má v testu přednost před jinak platným číslem. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-99b263cb9d535c10"></a>
### `test_stranka_patients_ukaze_cislo_i_kdyz_je_platforma_stale`

**ID:** `SYMBOL-99b263cb9d535c10` · **Umístění:** `admin-dashboard/tests/test_b7_nejnovejsi_apk_2026_09_30.py:74`

```python
test_stranka_patients_ukaze_cislo_i_kdyz_je_platforma_stale(admin_client, fake_api)
```

Kontroluje vykreslený řádek cílové APK při stale platformě.

**Vstupy, výsledek, účinky a meze:** Přes admin_client a fake_api hluboce zkopíruje /system, vyžaduje výchozí stale a vloží backend blok i jedno syntetické hlášení telefonu. GET /patients má 200; text mezi Nejnovější vydané APK a prvním \</p> obsahuje cílové číslo a má aktuální, nikoli nedorazilo nic/nevíme. Nezkouší DOM prohlížeče ani skutečný backend. Chybějící textový oddělovač způsobí chybu testu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-51816803d1f5283e"></a>
### `_Client`

**ID:** `SYMBOL-51816803d1f5283e` · **Umístění:** `admin-dashboard/tests/test_b7_nejnovejsi_apk_2026_09_30.py:94`

```python
_Client()
```

Dodá hlídači připravený systém a seznam syntetických pacientů.

**Vstupy, výsledek, účinky a meze:** Synchronní náhrada přihlášení a API metod; skutečné přihlašovací údaje neposílá. Jiné metody klienta nepokrývá. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-cf372b022e48cf86"></a>
### `_Client.__init__`

**ID:** `SYMBOL-cf372b022e48cf86` · **Umístění:** `admin-dashboard/tests/test_b7_nejnovejsi_apk_2026_09_30.py:95`

```python
__init__(self, *, system, patients)
```

Uloží dvě připravené odpovědi bez kopírování.

**Vstupy, výsledek, účinky a meze:** Povinné keyword argumenty system/patients; pozdější mutace těchto objektů jsou náhradnímu klientovi viditelné. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-0a343a52797adf7f"></a>
### `_Client.login`

**ID:** `SYMBOL-0a343a52797adf7f` · **Umístění:** `admin-dashboard/tests/test_b7_nejnovejsi_apk_2026_09_30.py:99`

```python
login(self, username, password)
```

Vrátí nefunkční testové credentials.

**Vstupy, výsledek, účinky a meze:** Username/password ignoruje a vrací BackendCredentials se zástupnými řetězci jwt a refresh; neověřuje autentizaci. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-cba3372cbc7a5728"></a>
### `_Client.get`

**ID:** `SYMBOL-cba3372cbc7a5728` · **Umístění:** `admin-dashboard/tests/test_b7_nejnovejsi_apk_2026_09_30.py:102`

```python
get(self, endpoint, token, *, window=None)
```

Napodobí vybrané souhrnné odpovědi.

**Vstupy, výsledek, účinky a meze:** /overview vrací obálku s prázdným system, /system předanou obálku, ostatní endpointy obálku s prázdným dict. Token a window ignoruje, bez IO. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-55892cdd6a956626"></a>
### `_Client.get_patient_ops`

**ID:** `SYMBOL-55892cdd6a956626` · **Umístění:** `admin-dashboard/tests/test_b7_nejnovejsi_apk_2026_09_30.py:106`

```python
get_patient_ops(self, token)
```

Zabalí uložený seznam do testové odpovědi pacientů.

**Vstupy, výsledek, účinky a meze:** Použije patient_ops_data a envelope z conftest; token ignoruje. Neprovádí kontrolu oprávnění ani živé čtení. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-e3283fbf0e4b2c65"></a>
### `test_poplach_stara_apk_chodi_i_kdyz_je_platforma_stale`

**ID:** `SYMBOL-e3283fbf0e4b2c65` · **Umístění:** `admin-dashboard/tests/test_b7_nejnovejsi_apk_2026_09_30.py:110`

```python
test_poplach_stara_apk_chodi_i_kdyz_je_platforma_stale()
```

Požaduje událost aktualizace i při stale souhrnu platformy.

**Vstupy, výsledek, účinky a meze:** Vybere první řádek older_ok nebo known_issue v pořadí aktuální matice, syntetickou APK s buildem +3 a stale /system. Původní HAAlertWatcher má fake klienta, sender a pevný čas 30.9.7:00 UTC. Po jednom asyncio.run(run_cycle) filtruje APK_OUTDATED_PREFIX a požaduje právě P-cccc33. Nekontroluje všechny ostatní odeslané komponenty, doručení do HA ani plánování opakování. Výběr next může při absenci kandidáta selhat už při importu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-9ef40e3af2f51168"></a>
### `test_poplach_stara_apk_chodi_i_kdyz_je_platforma_stale.sender`

**ID:** `SYMBOL-9ef40e3af2f51168` · **Umístění:** `admin-dashboard/tests/test_b7_nejnovejsi_apk_2026_09_30.py:115`

```python
sender(url, payload)
```

Zachytí payload místo webhooku.

**Vstupy, výsledek, účinky a meze:** Async funkce přidá původní payload objekt do sent, URL ignoruje; nic neposílá a nepřipravuje kopii payloadu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-ef5d1ed2b68cfe55"></a>
### `test_poplach_stara_apk_chodi_i_kdyz_je_platforma_stale.lambda#1`

**ID:** `SYMBOL-ef5d1ed2b68cfe55` · **Umístění:** `admin-dashboard/tests/test_b7_nejnovejsi_apk_2026_09_30.py:129`

```python
lambda
```

Dodá hlídači pevný čas scénáře.

**Vstupy, výsledek, účinky a meze:** Bezargumentová lambda vrací datetime 30.9.2026 7:00 UTC; nepostupuje mezi voláními. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

## Modul `admin-dashboard/tests/test_b8_matice_2026_10_01.py`

<a id="symbol-04f5f06087be5382"></a>
### `test_apk_1_22_0_je_aktualni`

**ID:** `SYMBOL-04f5f06087be5382` · **Umístění:** `admin-dashboard/tests/test_b8_matice_2026_10_01.py:22`

```python
test_apk_1_22_0_je_aktualni()
```

Zachovává údaje APK 1.22.0 bez tvrzení, že je dnes nejnovější.

**Vstupy, výsledek, účinky a meze:** Poznámka obsahuje 1.34.x,1.35.0,beze změny a BLS; proti cíli 1.22.0 má build +30 needs_update false. Samostatný řádkový verdikt se nekontroluje. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-5d83985b2e7f5174"></a>
### `test_apk_1_21_0_je_starsi_vydani_a_rika_co_chybi`

**ID:** `SYMBOL-5d83985b2e7f5174` · **Umístění:** `admin-dashboard/tests/test_b8_matice_2026_10_01.py:35`

```python
test_apk_1_21_0_je_starsi_vydani_a_rika_co_chybi()
```

Kontroluje zachovaný důvod aktualizace APK 1.21.0.

**Vstupy, výsledek, účinky a meze:** older_ok nebo known_issue; prestava_fungovat není nic a obsahuje přepnutí účtu. Poznámka obsahuje přepnutí účtu,IOB,alarmy,**1.23.0** a1.22.0. Proti 1.22.0 má 1.21.0+29 needs_update. Nezkouší izolaci účtů. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-13822faebe6590a1"></a>
### `test_zadne_doporuceni_apk_neposila_na_1_21_0`

**ID:** `SYMBOL-13822faebe6590a1` · **Umístění:** `admin-dashboard/tests/test_b8_matice_2026_10_01.py:50`

```python
test_zadne_doporuceni_apk_neposila_na_1_21_0()
```

Odmítá přesný starý distribuční pokyn APK 1.21.0.

**Vstupy, výsledek, účinky a meze:** Před hledáním ve všech poznámkách odstraní doslovnou dvojici uvozovka a nový řádek; odmítne pošlete člověku APK **1.21.0**. Jiné formulace nepokrývá. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-7bc484c7567c0698"></a>
### `test_backend_1_35_0_bez_migrace_s_bls`

**ID:** `SYMBOL-7bc484c7567c0698` · **Umístění:** `admin-dashboard/tests/test_b8_matice_2026_10_01.py:56`

```python
test_backend_1_35_0_bez_migrace_s_bls()
```

Hlídá popis backendu 1.35.0 a zdrojů potravin.

**Vstupy, výsledek, účinky a meze:** Řádek ok, text Bez migrace/0095/BLS/import_bls/OFF_CONTACT,/api/v1/foods/ops/not-found,kos_neoveren a1.22.0. Nespouští import katalogu, kontrolu endpointu ani migraci. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-e83b0bd515bf7fca"></a>
### `test_dohled_1_15_6`

**ID:** `SYMBOL-e83b0bd515bf7fca` · **Umístění:** `admin-dashboard/tests/test_b8_matice_2026_10_01.py:70`

```python
test_dohled_1_15_6()
```

Požaduje nejméně dohled 1.15.6 ve zdroji.

**Vstupy, výsledek, účinky a meze:** Tuple int částí DASHBOARD_VERSION >= (1,15,6); nikoli přesná kontrola dnešního buildu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

## Modul `admin-dashboard/tests/test_noc_3_10_matice_2026_10_03.py`

<a id="symbol-b6450b25ef9e0a78"></a>
### `test_apk_1_24_0_je_aktualni_2026_10_03`

**ID:** `SYMBOL-b6450b25ef9e0a78` · **Umístění:** `admin-dashboard/tests/test_noc_3_10_matice_2026_10_03.py:20`

```python
test_apk_1_24_0_je_aktualni_2026_10_03()
```

Chrání historický popis APK 1.24.0.

**Vstupy, výsledek, účinky a meze:** CURRENT_APP_VERSION číselně >=1.24.0; řádek připouští ok/older_ok/known_issue, obsahuje Vyžaduje backend ≥1.36.0 se skutečnou mezerou v řetězci, R2/R3. Proti cíli 1.24.0 má build+33 needs_update false. Není dnešním hodnocením funkčních alarmů. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-be5b4ed3d75aa1cd"></a>
### `test_apk_1_23_x_starsi_vydani_rika_co_chybi_2026_10_03`

**ID:** `SYMBOL-be5b4ed3d75aa1cd` · **Umístění:** `admin-dashboard/tests/test_noc_3_10_matice_2026_10_03.py:32`

```python
test_apk_1_23_x_starsi_vydani_rika_co_chybi_2026_10_03()
```

Požaduje konkrétní historické důvody aktualizace obou APK 1.23.x.

**Vstupy, výsledek, účinky a meze:** Pro 1.23.1 a1.23.0:older_ok/known_issue; nenulový význam pole není kontrolován obecně, pouze odlišnost od nic a přítomnost B27.2,B25.4,R7,C2,C3,alarmy fungují. Poznámka obsahuje **1.24.0** a proti tomuto cíli oba buildy+31 vycházejí needs_update. Slova alarmy fungují se pouze hledají v textu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-f48b36a331ad1204"></a>
### `test_backend_1_37_0_bez_migrace_2026_10_03`

**ID:** `SYMBOL-f48b36a331ad1204` · **Umístění:** `admin-dashboard/tests/test_noc_3_10_matice_2026_10_03.py:44`

```python
test_backend_1_37_0_bez_migrace_2026_10_03()
```

Kontroluje zachovanou poznámku backendu 1.37.0.

**Vstupy, výsledek, účinky a meze:** Očekávaná verze nejméně1.37.0; řádek ok, poznámka0102/BEZ migrace/R2/R3/1.24.0/--dry-run. Žádný provozní příkaz se neprovádí. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-ddfb691563bf4e3b"></a>
### `test_dohled_1_15_9_2026_10_03`

**ID:** `SYMBOL-ddfb691563bf4e3b` · **Umístění:** `admin-dashboard/tests/test_noc_3_10_matice_2026_10_03.py:56`

```python
test_dohled_1_15_9_2026_10_03()
```

Požaduje dolní mez verze dohledu z vydání 3. října.

**Vstupy, výsledek, účinky a meze:** Převede tečkované části na int a vyžaduje >=(1,15,9); novější hodnoty jsou přípustné. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

## Modul `admin-dashboard/tests/test_noc_audit_matice_2026_10_02.py`

<a id="symbol-c9c458421062e721"></a>
### `test_apk_1_23_0_je_aktualni_2026_10_02`

**ID:** `SYMBOL-c9c458421062e721` · **Umístění:** `admin-dashboard/tests/test_noc_audit_matice_2026_10_02.py:25`

```python
test_apk_1_23_0_je_aktualni_2026_10_02()
```

Kontroluje zachované údaje o vydání APK 1.23.0.

**Vstupy, výsledek, účinky a meze:** Zdrojová aktuální verze>=1.23.0, řádek ok/older_ok/known_issue. Poznámka obsahuje 1.36.0,Vyžaduje backend,30 U,40 % TDD,Korekce,Na pero,beze změny. Proti cíli 1.23.0 je build+31 current ve smyslu needs_update false. Číselné stropy pouze hledá, nepočítá je. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-3bdf8be1fd097371"></a>
### `test_apk_1_22_0_je_starsi_vydani_a_rika_co_chybi_2026_10_02`

**ID:** `SYMBOL-3bdf8be1fd097371` · **Umístění:** `admin-dashboard/tests/test_noc_audit_matice_2026_10_02.py:41`

```python
test_apk_1_22_0_je_starsi_vydani_a_rika_co_chybi_2026_10_02()
```

Kontroluje textový důvod aktualizace APK 1.22.0.

**Vstupy, výsledek, účinky a meze:** older_ok/known_issue, prestava_fungovat není nic a obsahuje Korekce. Poznámka: Dávku jsem upravil,B2-6,Na pero,Korekce,Z-1,Z-5,IOB,alarmy,**1.23.0**. Proti 1.23.0 potřebuje 1.22.0+30 novou. Neověřuje algoritmus ani aktuální text mobilu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-1de16e276372c4c5"></a>
### `test_zadne_doporuceni_apk_neposila_na_1_22_0_2026_10_02`

**ID:** `SYMBOL-1de16e276372c4c5` · **Umístění:** `admin-dashboard/tests/test_noc_audit_matice_2026_10_02.py:56`

```python
test_zadne_doporuceni_apk_neposila_na_1_22_0_2026_10_02()
```

Odmítá doslovný starý pokyn k APK 1.22.0.

**Vstupy, výsledek, účinky a meze:** Ve všech poznámkách po odstranění dvojice uvozovka/nový řádek nesmí být pošlete člověku APK **1.22.0**. Nejde o úplnou analýzu doporučení. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-eff9bf746793ae5a"></a>
### `test_backend_1_36_0_migrace_0102_2026_10_02`

**ID:** `SYMBOL-eff9bf746793ae5a` · **Umístění:** `admin-dashboard/tests/test_noc_audit_matice_2026_10_02.py:62`

```python
test_backend_1_36_0_migrace_0102_2026_10_02()
```

Hlídá historický text migrace a následných skriptů.

**Vstupy, výsledek, účinky a meze:** BACKEND_VERSION_EXPECTED>=1.36.0; řádek ok; text0096–0102,0102,zálohou,1.23.0,--dry-run,prestavba_rozpadu_historie,prepocet_nabehu_inzulinu. Není to zkouška zálohy, obnovy nebo skriptů. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-5b7875bbf878a9ea"></a>
### `test_dohled_1_15_7_2026_10_02`

**ID:** `SYMBOL-5b7875bbf878a9ea` · **Umístění:** `admin-dashboard/tests/test_noc_audit_matice_2026_10_02.py:77`

```python
test_dohled_1_15_7_2026_10_02()
```

Požaduje nejméně dohled 1.15.7.

**Vstupy, výsledek, účinky a meze:** Číselně převedený tuple verze musí být >=(1,15,7); nečte nasazenou aplikaci. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

## Modul `admin-dashboard/tests/test_poplach_znama_zavada_2026_09_26.py`

<a id="symbol-ff3cc0c57a810add"></a>
### `_zprava`

**ID:** `SYMBOL-ff3cc0c57a810add` · **Umístění:** `admin-dashboard/tests/test_poplach_znama_zavada_2026_09_26.py:37`

```python
_zprava(verze: str) -> str
```

Vrátí jednu zprávu o potřebě nové APK ze syntetického cyklu.

**Vstupy, výsledek, účinky a meze:** Pro předanou verzi sestaví P-dddd44 s buildem+1, připravený /system, importovaného fake klienta, hodiny a watcher. asyncio.run jednoho cyklu, filtr _o_apk a assert právě jedné události; vrátí message. Vyžaduje okolní fixture synthetic older_ok při jeho použití; neodesílá reálný webhook. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-3295d7efd0a3e385"></a>
### `test_znama_zavada_rika_zavadu_a_co_s_tim`

**ID:** `SYMBOL-3295d7efd0a3e385` · **Umístění:** `admin-dashboard/tests/test_poplach_znama_zavada_2026_09_26.py:46`

```python
test_znama_zavada_rika_zavadu_a_co_s_tim()
```

Kontroluje výrazný text známé závady v připravené události.

**Vstupy, výsledek, účinky a meze:** _ZAVADA je první known_issue v pořadí matice při importu. Vyžaduje známá závada,pošlete novou APK,pseudonym,zdrojovou i cílovou verzi; odmítá funguje jen s omezeními,@ ahttp. Absence dvou podřetězců není obecný audit anonymizace. Historický docstring Dnes spadne není aktuální výsledek. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-88bb34e70e45fe65"></a>
### `test_starsi_s_omezenimi_text_beze_zmeny`

**ID:** `SYMBOL-88bb34e70e45fe65` · **Umístění:** `admin-dashboard/tests/test_poplach_znama_zavada_2026_09_26.py:57`

```python
test_starsi_s_omezenimi_text_beze_zmeny()
```

Udržuje odlišné znění pro syntetický older_ok.

**Vstupy, výsledek, účinky a meze:** Importovaná autouse monkeypatch fixture přidá 0.9.9 pouze během testu. Požaduje funguje jen s omezeními a pošlete mu APK, odmítá známá závada. Neprokazuje existenci reálné vydané older_ok verze. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

## Modul `admin-dashboard/tests/test_u2_matice_2026_10_07.py`

<a id="symbol-fa6a3f41c4bc31ca"></a>
### `_verze`

**ID:** `SYMBOL-fa6a3f41c4bc31ca` · **Umístění:** `admin-dashboard/tests/test_u2_matice_2026_10_07.py:21`

```python
_verze(t: str) -> tuple[int, ...]
```

Převede tečkované číslo pro lokální porovnání verzí.

**Vstupy, výsledek, účinky a meze:** Vrací tuple(int(x) for x in t.split(".")); nepřidává nuly, neořezává build příponu a nevynucuje tři části. Nečíselná část vyvolá ValueError. Jde o helper testu, nikoli tolerantní parser produktu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-5c4d9712b23f3b34"></a>
### `test_apk_1_25_0_je_aktualni_2026_10_07`

**ID:** `SYMBOL-5c4d9712b23f3b34` · **Umístění:** `admin-dashboard/tests/test_u2_matice_2026_10_07.py:25`

```python
test_apk_1_25_0_je_aktualni_2026_10_07()
```

Zachovává historický popis APK 1.25.0.

**Vstupy, výsledek, účinky a meze:** CURRENT_APP_VERSION přes _verze musí být nejméně 1.25.0. Řádek 1.25.0 připouští ok,older_ok i known_issue. Požaduje textové fragmenty: Vyžaduje backend ≥1.36.0 a ≥1.37.8; U2-1 až U2-4 a beze změny. Syntetické srovnání 1.25.0+34 proti pevnému cíli 1.25.0 má needs_update false. Netvrdí aktuálnost dnešní instalace, funkční alarmy ani správnost zmíněného výpočtu; mezery v této shrnující větě nejsou doslovným přepisem každého assertu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-e1256818f3c22547"></a>
### `test_apk_1_24_0_starsi_vydani_rika_co_chybi_2026_10_07`

**ID:** `SYMBOL-e1256818f3c22547` · **Umístění:** `admin-dashboard/tests/test_u2_matice_2026_10_07.py:40`

```python
test_apk_1_24_0_starsi_vydani_rika_co_chybi_2026_10_07()
```

Hlídá zachovaný důvod aktualizace APK 1.24.0.

**Vstupy, výsledek, účinky a meze:** Řádek 1.24.0 má older_ok nebo known_issue. prestava_fungovat nesmí být nic a musí obsahovat U2-1 až U2-4 a alarmy fungují. Poznámka obsahuje **1.25.0**. app_update_verdict(1.24.0+33,1.25.0) má verdict needs_update. Není to zkouška vykonání uváděných funkcí; věta alarmy fungují je jen hledaný historický text. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-d3022369b1e14551"></a>
### `test_apk_1_23_x_doporuceni_1_25_0_2026_10_07`

**ID:** `SYMBOL-d3022369b1e14551` · **Umístění:** `admin-dashboard/tests/test_u2_matice_2026_10_07.py:51`

```python
test_apk_1_23_x_doporuceni_1_25_0_2026_10_07()
```

Požaduje zachování historického doporučení APK 1.25.0.

**Vstupy, výsledek, účinky a meze:** Pro přesnou množinu 1.23.1, 1.23.0 ověří older_ok/known_issue a podřetězec **1.25.0** v note. Nekontroluje pořadí doporučení ani to, zda je 1.25.0 dnes nejnovější. Test tedy umožňuje přítomnost více postupně doplněných doporučení. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-16e4f80c4bbd37c4"></a>
### `test_backend_1_37_8_u2_r2_2026_10_07`

**ID:** `SYMBOL-16e4f80c4bbd37c4` · **Umístění:** `admin-dashboard/tests/test_u2_matice_2026_10_07.py:58`

```python
test_backend_1_37_8_u2_r2_2026_10_07()
```

Hlídá historická metadata backendu 1.37.8.

**Vstupy, výsledek, účinky a meze:** _verze(BACKEND_VERSION_EXPECTED)>=1.37.8. Řádek 1.37.8 ok;0102,BEZ migrace,Výpočet dávky **beze změny**,historie_nabidka,U2-1,R2-a až R2-d,gb024-v25,1.25.0 a1.15.17. Kontrola slovníku nesestavuje server, neověřuje migraci ani skutečnou dostupnost API. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-17bd7194b9aa73e2"></a>
### `test_dohled_1_15_17_2026_10_07`

**ID:** `SYMBOL-17bd7194b9aa73e2` · **Umístění:** `admin-dashboard/tests/test_u2_matice_2026_10_07.py:72`

```python
test_dohled_1_15_17_2026_10_07()
```

Požaduje verzi dohledu nejméně 1.15.17.

**Vstupy, výsledek, účinky a meze:** Pomocí _verze číselně porovná DASHBOARD_VERSION >=1.15.17; novější verze vyhoví. Neporovnává souborové změny, skutečný build ani nasazenou službu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

## Modul `admin-dashboard/tests/test_u2_f1_matice_2026_10_07.py`

<a id="symbol-75154a282387a69d"></a>
### `_verze`

**ID:** `SYMBOL-75154a282387a69d` · **Umístění:** `admin-dashboard/tests/test_u2_f1_matice_2026_10_07.py:25`

```python
_verze(t: str) -> tuple[int, ...]
```

Převede tečkované číslo pro lokální porovnání verzí.

**Vstupy, výsledek, účinky a meze:** Vrací tuple(int(x) for x in t.split(".")); nepřidává nuly, neořezává build příponu a nevynucuje tři části. Nečíselná část vyvolá ValueError. Jde o helper testu, nikoli tolerantní parser produktu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-252d239fa4577e37"></a>
### `test_apk_1_25_1_je_aktualni_2026_10_07`

**ID:** `SYMBOL-252d239fa4577e37` · **Umístění:** `admin-dashboard/tests/test_u2_f1_matice_2026_10_07.py:29`

```python
test_apk_1_25_1_je_aktualni_2026_10_07()
```

Zachovává historický popis APK 1.25.1.

**Vstupy, výsledek, účinky a meze:** CURRENT_APP_VERSION přes _verze musí být nejméně 1.25.1. Řádek 1.25.1 připouští ok,older_ok i known_issue. Požaduje textové fragmenty: Vyžaduje backend,≥1.36.0,≥1.37.8,≥1.37.9; F1-1,F1-2,F1-3,F1-5,F1-6,beze změny,strop aktivního a léčená hypoglykémie. Syntetické srovnání 1.25.1+35 proti pevnému cíli 1.25.1 má needs_update false. Netvrdí aktuálnost dnešní instalace, funkční alarmy ani správnost zmíněného výpočtu; mezery v této shrnující větě nejsou doslovným přepisem každého assertu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-d86415ce8d9929f4"></a>
### `test_apk_1_25_0_starsi_vydani_rika_co_chybi_2026_10_07`

**ID:** `SYMBOL-d86415ce8d9929f4` · **Umístění:** `admin-dashboard/tests/test_u2_f1_matice_2026_10_07.py:45`

```python
test_apk_1_25_0_starsi_vydani_rika_co_chybi_2026_10_07()
```

Hlídá zachovaný důvod aktualizace APK 1.25.0.

**Vstupy, výsledek, účinky a meze:** Řádek 1.25.0 má older_ok nebo known_issue. prestava_fungovat nesmí být nic a musí obsahovat F1-1,F1-3,F1-5,F1-6,stropu aktivního inzulinu,léčené hypoglykémie,alarmy fungují. Poznámka obsahuje **1.25.1**. Zachovává i dřívější fragmenty: U2-1 až U2-4. app_update_verdict(1.25.0+34,1.25.1) má verdict needs_update. Není to zkouška vykonání uváděných funkcí; věta alarmy fungují je jen hledaný historický text. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-cca8db1f35a0e2ba"></a>
### `test_apk_starsi_doporuceni_1_25_1_2026_10_07`

**ID:** `SYMBOL-cca8db1f35a0e2ba` · **Umístění:** `admin-dashboard/tests/test_u2_f1_matice_2026_10_07.py:60`

```python
test_apk_starsi_doporuceni_1_25_1_2026_10_07()
```

Požaduje zachování historického doporučení APK 1.25.1.

**Vstupy, výsledek, účinky a meze:** Pro přesnou množinu 1.24.0, 1.23.1, 1.23.0 ověří older_ok/known_issue a podřetězec **1.25.1** v note. Nekontroluje pořadí doporučení ani to, zda je 1.25.1 dnes nejnovější. Test tedy umožňuje přítomnost více postupně doplněných doporučení. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-103d167b7363cf08"></a>
### `test_backend_1_37_9_u2_f1_2026_10_07`

**ID:** `SYMBOL-103d167b7363cf08` · **Umístění:** `admin-dashboard/tests/test_u2_f1_matice_2026_10_07.py:67`

```python
test_backend_1_37_9_u2_f1_2026_10_07()
```

Hlídá historická metadata backendu 1.37.9.

**Vstupy, výsledek, účinky a meze:** _verze(BACKEND_VERSION_EXPECTED)>=1.37.9. Řádek 1.37.9 ok;0102,BEZ migrace,Výpočet dávky **beze změny**,F1-2,F1-4,Zmrzlina 404,gb024-v25,beze změny,**1.25.1**,dotazů 8 / 10 a1.15.18. Kontrola slovníku nesestavuje server, neověřuje migraci ani skutečnou dostupnost API. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-09ef5553fcd4e8a0"></a>
### `test_dohled_1_15_18_2026_10_07`

**ID:** `SYMBOL-09ef5553fcd4e8a0` · **Umístění:** `admin-dashboard/tests/test_u2_f1_matice_2026_10_07.py:79`

```python
test_dohled_1_15_18_2026_10_07()
```

Požaduje verzi dohledu nejméně 1.15.18.

**Vstupy, výsledek, účinky a meze:** Pomocí _verze číselně porovná DASHBOARD_VERSION >=1.15.18; novější verze vyhoví. Neporovnává souborové změny, skutečný build ani nasazenou službu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

## Modul `admin-dashboard/tests/test_u3_matice_2026_10_08.py`

<a id="symbol-260feba750357890"></a>
### `_verze`

**ID:** `SYMBOL-260feba750357890` · **Umístění:** `admin-dashboard/tests/test_u3_matice_2026_10_08.py:22`

```python
_verze(t: str) -> tuple[int, ...]
```

Převede tečkované číslo pro lokální porovnání verzí.

**Vstupy, výsledek, účinky a meze:** Vrací tuple(int(x) for x in t.split(".")); nepřidává nuly, neořezává build příponu a nevynucuje tři části. Nečíselná část vyvolá ValueError. Jde o helper testu, nikoli tolerantní parser produktu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-aebeba56d400e091"></a>
### `test_apk_1_26_0_je_aktualni_2026_10_08`

**ID:** `SYMBOL-aebeba56d400e091` · **Umístění:** `admin-dashboard/tests/test_u3_matice_2026_10_08.py:26`

```python
test_apk_1_26_0_je_aktualni_2026_10_08()
```

Zachovává historický popis APK 1.26.0.

**Vstupy, výsledek, účinky a meze:** CURRENT_APP_VERSION přes _verze musí být nejméně 1.26.0. Řádek 1.26.0 připouští ok,older_ok i known_issue. Požaduje textové fragmenty: Vyžaduje backend,≥1.36.0; U3-1 až U3-5,Ruční glykémie v Deníku,vyká,beze změny,Jan / Novák. Syntetické srovnání 1.26.0+36 proti pevnému cíli 1.26.0 má needs_update false. Netvrdí aktuálnost dnešní instalace, funkční alarmy ani správnost zmíněného výpočtu; mezery v této shrnující větě nejsou doslovným přepisem každého assertu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-4dde004a62192e3f"></a>
### `test_apk_1_25_1_starsi_vydani_rika_co_chybi_2026_10_08`

**ID:** `SYMBOL-4dde004a62192e3f` · **Umístění:** `admin-dashboard/tests/test_u3_matice_2026_10_08.py:41`

```python
test_apk_1_25_1_starsi_vydani_rika_co_chybi_2026_10_08()
```

Hlídá zachovaný důvod aktualizace APK 1.25.1.

**Vstupy, výsledek, účinky a meze:** Řádek 1.25.1 má older_ok nebo known_issue. prestava_fungovat nesmí být nic a musí obsahovat U3-1 až U3-5,Deníku,alarmy fungují. Poznámka obsahuje **1.26.0**. Zachovává i dřívější fragmenty: F1-1,F1-2,F1-3,F1-5,F1-6. app_update_verdict(1.25.1+35,1.26.0) má verdict needs_update. Není to zkouška vykonání uváděných funkcí; věta alarmy fungují je jen hledaný historický text. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-8b8165af0fb748c0"></a>
### `test_apk_starsi_doporuceni_1_26_0_2026_10_08`

**ID:** `SYMBOL-8b8165af0fb748c0` · **Umístění:** `admin-dashboard/tests/test_u3_matice_2026_10_08.py:56`

```python
test_apk_starsi_doporuceni_1_26_0_2026_10_08()
```

Požaduje zachování historického doporučení APK 1.26.0.

**Vstupy, výsledek, účinky a meze:** Pro přesnou množinu 1.25.0, 1.24.0, 1.23.1, 1.23.0 ověří older_ok/known_issue a podřetězec **1.26.0** v note. Nekontroluje pořadí doporučení ani to, zda je 1.26.0 dnes nejnovější. Test tedy umožňuje přítomnost více postupně doplněných doporučení. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-05661f4891d6e73c"></a>
### `test_backend_beze_zmeny_1_37_9_2026_10_08`

**ID:** `SYMBOL-05661f4891d6e73c` · **Umístění:** `admin-dashboard/tests/test_u3_matice_2026_10_08.py:63`

```python
test_backend_beze_zmeny_1_37_9_2026_10_08()
```

Hlídá historická metadata backendu 1.37.9.

**Vstupy, výsledek, účinky a meze:** _verze(BACKEND_VERSION_EXPECTED)>=1.37.9. Pouze řádek1.37.9 má ok. Žádná kontrola rovnosti očekávané verze, obsahu poznámky ani nepřítomnosti změn backendu. Kontrola slovníku nesestavuje server, neověřuje migraci ani skutečnou dostupnost API. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-8a823722e636bae0"></a>
### `test_dohled_1_15_19_2026_10_08`

**ID:** `SYMBOL-8a823722e636bae0` · **Umístění:** `admin-dashboard/tests/test_u3_matice_2026_10_08.py:69`

```python
test_dohled_1_15_19_2026_10_08()
```

Požaduje verzi dohledu nejméně 1.15.19.

**Vstupy, výsledek, účinky a meze:** Pomocí _verze číselně porovná DASHBOARD_VERSION >=1.15.19; novější verze vyhoví. Neporovnává souborové změny, skutečný build ani nasazenou službu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

## Modul `admin-dashboard/tests/test_u4_matice_2026_10_11.py`

<a id="symbol-d2dad8299ea92758"></a>
### `_verze`

**ID:** `SYMBOL-d2dad8299ea92758` · **Umístění:** `admin-dashboard/tests/test_u4_matice_2026_10_11.py:24`

```python
_verze(t: str) -> tuple[int, ...]
```

Převede tečkované číslo pro lokální porovnání verzí.

**Vstupy, výsledek, účinky a meze:** Vrací tuple(int(x) for x in t.split(".")); nepřidává nuly, neořezává build příponu a nevynucuje tři části. Nečíselná část vyvolá ValueError. Jde o helper testu, nikoli tolerantní parser produktu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-782dbe24f5e33272"></a>
### `test_apk_1_27_0_je_aktualni_2026_10_11`

**ID:** `SYMBOL-782dbe24f5e33272` · **Umístění:** `admin-dashboard/tests/test_u4_matice_2026_10_11.py:28`

```python
test_apk_1_27_0_je_aktualni_2026_10_11()
```

Zachovává historický popis APK 1.27.0.

**Vstupy, výsledek, účinky a meze:** CURRENT_APP_VERSION přes _verze musí být nejméně 1.27.0. Řádek 1.27.0 připouští ok,older_ok i known_issue. Požaduje textové fragmenty: Vyžaduje backend,≥1.36.0;U4,U4-K,Vykání,(odhad),odhad_ai,jednou přenasadí,beze změny. Syntetické srovnání 1.27.0+37 proti pevnému cíli 1.27.0 má needs_update false. Netvrdí aktuálnost dnešní instalace, funkční alarmy ani správnost zmíněného výpočtu; mezery v této shrnující větě nejsou doslovným přepisem každého assertu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-6b9727d9636f9619"></a>
### `test_apk_1_26_0_starsi_vydani_rika_co_chybi_2026_10_11`

**ID:** `SYMBOL-6b9727d9636f9619` · **Umístění:** `admin-dashboard/tests/test_u4_matice_2026_10_11.py:45`

```python
test_apk_1_26_0_starsi_vydani_rika_co_chybi_2026_10_11()
```

Hlídá zachovaný důvod aktualizace APK 1.26.0.

**Vstupy, výsledek, účinky a meze:** Řádek 1.26.0 má older_ok nebo known_issue. prestava_fungovat nesmí být nic a musí obsahovat U4,U4-K,tyká,alarmy fungují. Poznámka obsahuje **1.27.0**. Zachovává i dřívější fragmenty: U3-1 až U3-5. app_update_verdict(1.26.0+36,1.27.0) má verdict needs_update. Není to zkouška vykonání uváděných funkcí; věta alarmy fungují je jen hledaný historický text. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-526f76e2676da3ac"></a>
### `test_apk_starsi_doporuceni_1_27_0_2026_10_11`

**ID:** `SYMBOL-526f76e2676da3ac` · **Umístění:** `admin-dashboard/tests/test_u4_matice_2026_10_11.py:59`

```python
test_apk_starsi_doporuceni_1_27_0_2026_10_11()
```

Požaduje zachování historického doporučení APK 1.27.0.

**Vstupy, výsledek, účinky a meze:** Pro přesnou množinu 1.25.1, 1.25.0, 1.24.0, 1.23.1, 1.23.0 ověří older_ok/known_issue a podřetězec **1.27.0** v note. Nekontroluje pořadí doporučení ani to, zda je 1.27.0 dnes nejnovější. Test tedy umožňuje přítomnost více postupně doplněných doporučení. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-b0b4baeb382a8ce8"></a>
### `test_backend_beze_zmeny_1_37_9_2026_10_11`

**ID:** `SYMBOL-b0b4baeb382a8ce8` · **Umístění:** `admin-dashboard/tests/test_u4_matice_2026_10_11.py:66`

```python
test_backend_beze_zmeny_1_37_9_2026_10_11()
```

Hlídá historická metadata backendu 1.37.9.

**Vstupy, výsledek, účinky a meze:** _verze(BACKEND_VERSION_EXPECTED)>=1.37.9. Pouze řádek1.37.9 má ok. Neporovnává celý backend ani jeho nasazení a nevyžaduje rovnost čísla. Kontrola slovníku nesestavuje server, neověřuje migraci ani skutečnou dostupnost API. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-9ae7453c3046ea3c"></a>
### `test_dohled_1_15_20_2026_10_11`

**ID:** `SYMBOL-9ae7453c3046ea3c` · **Umístění:** `admin-dashboard/tests/test_u4_matice_2026_10_11.py:72`

```python
test_dohled_1_15_20_2026_10_11()
```

Požaduje verzi dohledu nejméně 1.15.20.

**Vstupy, výsledek, účinky a meze:** Pomocí _verze číselně porovná DASHBOARD_VERSION >=1.15.20; novější verze vyhoví. Neporovnává souborové změny, skutečný build ani nasazenou službu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

## Modul `admin-dashboard/tests/test_u5_matice_2026_10_12.py`

<a id="symbol-ab518f296301f07a"></a>
### `_verze`

**ID:** `SYMBOL-ab518f296301f07a` · **Umístění:** `admin-dashboard/tests/test_u5_matice_2026_10_12.py:25`

```python
_verze(t: str) -> tuple[int, ...]
```

Převede tečkované číslo pro lokální porovnání verzí.

**Vstupy, výsledek, účinky a meze:** Vrací tuple(int(x) for x in t.split(".")); nepřidává nuly, neořezává build příponu a nevynucuje tři části. Nečíselná část vyvolá ValueError. Jde o helper testu, nikoli tolerantní parser produktu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-0c66677bf2e2238d"></a>
### `test_apk_1_28_0_je_aktualni_2026_10_12`

**ID:** `SYMBOL-0c66677bf2e2238d` · **Umístění:** `admin-dashboard/tests/test_u5_matice_2026_10_12.py:29`

```python
test_apk_1_28_0_je_aktualni_2026_10_12()
```

Zachovává historický popis APK 1.28.0.

**Vstupy, výsledek, účinky a meze:** CURRENT_APP_VERSION přes _verze musí být nejméně 1.28.0. Řádek 1.28.0 připouští ok,older_ok i known_issue. Požaduje textové fragmenty: Vyžaduje backend ≥1.36.0,**≥1.38.0**;U5,Sign in with ChatGPT,Zeptat se ChatGPT,jen do náhledu importu,50 dotazů / 24 h,Potvrdit hodnoty,U5-8 zrušen,beze změny,source=ai,uloží jako běžný import. Syntetické srovnání 1.28.0+38 proti pevnému cíli 1.28.0 má needs_update false. Netvrdí aktuálnost dnešní instalace, funkční alarmy ani správnost zmíněného výpočtu; mezery v této shrnující větě nejsou doslovným přepisem každého assertu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-f4199d12881d9e46"></a>
### `test_apk_1_27_0_starsi_vydani_rika_co_chybi_2026_10_12`

**ID:** `SYMBOL-f4199d12881d9e46` · **Umístění:** `admin-dashboard/tests/test_u5_matice_2026_10_12.py:49`

```python
test_apk_1_27_0_starsi_vydani_rika_co_chybi_2026_10_12()
```

Hlídá zachovaný důvod aktualizace APK 1.27.0.

**Vstupy, výsledek, účinky a meze:** Řádek 1.27.0 má older_ok nebo known_issue. prestava_fungovat nesmí být nic a musí obsahovat U5,Sign in with ChatGPT,Potvrdit hodnoty,alarmy fungují. Poznámka obsahuje **1.28.0**. Zachovává i dřívější fragmenty: U4,U4-K,odhad_ai. app_update_verdict(1.27.0+37,1.28.0) má verdict needs_update. Není to zkouška vykonání uváděných funkcí; věta alarmy fungují je jen hledaný historický text. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-b614a59976bfb4b7"></a>
### `test_apk_starsi_doporuceni_1_28_0_2026_10_12`

**ID:** `SYMBOL-b614a59976bfb4b7` · **Umístění:** `admin-dashboard/tests/test_u5_matice_2026_10_12.py:64`

```python
test_apk_starsi_doporuceni_1_28_0_2026_10_12()
```

Požaduje zachování historického doporučení APK 1.28.0.

**Vstupy, výsledek, účinky a meze:** Pro přesnou množinu 1.26.0, 1.25.1, 1.25.0, 1.24.0, 1.23.1, 1.23.0 ověří older_ok/known_issue a podřetězec **1.28.0** v note. Nekontroluje pořadí doporučení ani to, zda je 1.28.0 dnes nejnovější. Test tedy umožňuje přítomnost více postupně doplněných doporučení. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-9a0c27c0bf1cb47d"></a>
### `test_backend_1_38_0_u5_1_2026_10_12`

**ID:** `SYMBOL-9a0c27c0bf1cb47d` · **Umístění:** `admin-dashboard/tests/test_u5_matice_2026_10_12.py:71`

```python
test_backend_1_38_0_u5_1_2026_10_12()
```

Hlídá historická metadata backendu 1.38.0.

**Vstupy, výsledek, účinky a meze:** _verze(BACKEND_VERSION_EXPECTED)>=1.38.0. Řádek 1.38.0 ok;0102,BEZ migrace,Výpočet dávky **beze změny**,U5-1,source=ai,meal.ai_confirmed,gb024-v25,**1.28.0**,1.15.21; také řádek1.37.9 stále ok. Kontrola slovníku nesestavuje server, neověřuje migraci ani skutečnou dostupnost API. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-80aef9a3b9bb9a0c"></a>
### `test_dohled_1_15_21_2026_10_12`

**ID:** `SYMBOL-80aef9a3b9bb9a0c` · **Umístění:** `admin-dashboard/tests/test_u5_matice_2026_10_12.py:85`

```python
test_dohled_1_15_21_2026_10_12()
```

Požaduje verzi dohledu nejméně 1.15.21.

**Vstupy, výsledek, účinky a meze:** Pomocí _verze číselně porovná DASHBOARD_VERSION >=1.15.21; novější verze vyhoví. Neporovnává souborové změny, skutečný build ani nasazenou službu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

## Modul `admin-dashboard/tests/test_u6_matice_2026_10_13.py`

<a id="symbol-4f54c95e1de8724b"></a>
### `_verze`

**ID:** `SYMBOL-4f54c95e1de8724b` · **Umístění:** `admin-dashboard/tests/test_u6_matice_2026_10_13.py:28`

```python
_verze(t: str) -> tuple[int, ...]
```

Převede tečkované číslo pro lokální porovnání verzí.

**Vstupy, výsledek, účinky a meze:** Vrací tuple(int(x) for x in t.split(".")); nepřidává nuly, neořezává build příponu a nevynucuje tři části. Nečíselná část vyvolá ValueError. Jde o helper testu, nikoli tolerantní parser produktu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-2e71ea9ed5efc57a"></a>
### `test_apk_1_29_0_je_aktualni_2026_10_13`

**ID:** `SYMBOL-2e71ea9ed5efc57a` · **Umístění:** `admin-dashboard/tests/test_u6_matice_2026_10_13.py:32`

```python
test_apk_1_29_0_je_aktualni_2026_10_13()
```

Zachovává historický popis APK 1.29.0.

**Vstupy, výsledek, účinky a meze:** CURRENT_APP_VERSION přes _verze musí být nejméně 1.29.0. Řádek 1.29.0 připouští ok,older_ok i known_issue. Požaduje textové fragmenty: Vyžaduje backend ≥1.36.0,**≥1.38.1**;U6,300 dotazů / 24 h,K-U5-1,bez diagnózy,1,5 MB,jen v paměti,jen v jednom dotazu,fotku kterou sám přiloží (ve zdroji s čárkou),Zobrazit / Skrýt,beze změny,staré texty serveru. Syntetické srovnání 1.29.0+39 proti pevnému cíli 1.29.0 má needs_update false. Netvrdí aktuálnost dnešní instalace, funkční alarmy ani správnost zmíněného výpočtu; mezery v této shrnující větě nejsou doslovným přepisem každého assertu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-69adc65a55fa8059"></a>
### `test_apk_1_28_0_starsi_vydani_rika_co_chybi_2026_10_13`

**ID:** `SYMBOL-69adc65a55fa8059` · **Umístění:** `admin-dashboard/tests/test_u6_matice_2026_10_13.py:50`

```python
test_apk_1_28_0_starsi_vydani_rika_co_chybi_2026_10_13()
```

Hlídá zachovaný důvod aktualizace APK 1.28.0.

**Vstupy, výsledek, účinky a meze:** Řádek 1.28.0 má older_ok nebo known_issue. prestava_fungovat nesmí být nic a musí obsahovat U6,K-U5-1,diabetes,fotku,50 dotazů / 24 h,alarmy fungují. Poznámka obsahuje **1.29.0**. Zachovává i dřívější fragmenty: U5,Sign in with ChatGPT,source=ai; navíc K-U5-1 je přítomno a věta AI vidí jen název potraviny a porci je výslovně zakázána. app_update_verdict(1.28.0+38,1.29.0) má verdict needs_update. Není to zkouška vykonání uváděných funkcí; věta alarmy fungují je jen hledaný historický text. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-4bac26bceb2fa97e"></a>
### `test_apk_starsi_doporuceni_1_29_0_2026_10_13`

**ID:** `SYMBOL-4bac26bceb2fa97e` · **Umístění:** `admin-dashboard/tests/test_u6_matice_2026_10_13.py:69`

```python
test_apk_starsi_doporuceni_1_29_0_2026_10_13()
```

Požaduje zachování historického doporučení APK 1.29.0.

**Vstupy, výsledek, účinky a meze:** Pro přesnou množinu 1.27.0, 1.26.0, 1.25.1, 1.25.0, 1.24.0, 1.23.1, 1.23.0 ověří older_ok/known_issue a podřetězec **1.29.0** v note. Nekontroluje pořadí doporučení ani to, zda je 1.29.0 dnes nejnovější. Test tedy umožňuje přítomnost více postupně doplněných doporučení. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-d8c03e69338846a6"></a>
### `test_backend_1_38_1_u6_6_2026_10_13`

**ID:** `SYMBOL-d8c03e69338846a6` · **Umístění:** `admin-dashboard/tests/test_u6_matice_2026_10_13.py:77`

```python
test_backend_1_38_1_u6_6_2026_10_13()
```

Hlídá historická metadata backendu 1.38.1.

**Vstupy, výsledek, účinky a meze:** _verze(BACKEND_VERSION_EXPECTED)>=1.38.1. Řádek 1.38.1 ok;0102,BEZ migrace,Výpočet dávky **beze změny**,U6-6,bolus.*,gb024-v25,**1.29.0**,1.15.22; také 1.38.0 zůstává ok. Kontrola slovníku nesestavuje server, neověřuje migraci ani skutečnou dostupnost API. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-02c07e882e4e525c"></a>
### `test_dohled_1_15_22_2026_10_13`

**ID:** `SYMBOL-02c07e882e4e525c` · **Umístění:** `admin-dashboard/tests/test_u6_matice_2026_10_13.py:91`

```python
test_dohled_1_15_22_2026_10_13()
```

Požaduje verzi dohledu nejméně 1.15.22.

**Vstupy, výsledek, účinky a meze:** Pomocí _verze číselně porovná DASHBOARD_VERSION >=1.15.22; novější verze vyhoví. Neporovnává souborové změny, skutečný build ani nasazenou službu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

## Modul `admin-dashboard/tests/test_u6_f2_matice_2026_10_13.py`

<a id="symbol-c4ae2cad133e38b0"></a>
### `_verze`

**ID:** `SYMBOL-c4ae2cad133e38b0` · **Umístění:** `admin-dashboard/tests/test_u6_f2_matice_2026_10_13.py:26`

```python
_verze(t: str) -> tuple[int, ...]
```

Převede tečkované číslo pro lokální porovnání verzí.

**Vstupy, výsledek, účinky a meze:** Vrací tuple(int(x) for x in t.split(".")); nepřidává nuly, neořezává build příponu a nevynucuje tři části. Nečíselná část vyvolá ValueError. Jde o helper testu, nikoli tolerantní parser produktu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-1b22c1968fb308d4"></a>
### `test_apk_1_29_1_je_aktualni_2026_10_13`

**ID:** `SYMBOL-1b22c1968fb308d4` · **Umístění:** `admin-dashboard/tests/test_u6_f2_matice_2026_10_13.py:30`

```python
test_apk_1_29_1_je_aktualni_2026_10_13()
```

Zachovává historický popis APK 1.29.1.

**Vstupy, výsledek, účinky a meze:** CURRENT_APP_VERSION přes _verze musí být nejméně 1.29.1. Řádek 1.29.1 připouští ok,older_ok i known_issue. Požaduje textové fragmenty: Vyžaduje backend ≥1.36.0,**≥1.38.1**;U6-F2,Zobrazit / ,Skrýt výpočet,onPrimaryContainer,≥4,5 : 1,„0.0“,„+-0.0“,beze změny. Nejde o měření kontrastu. Syntetické srovnání 1.29.1+40 proti pevnému cíli 1.29.1 má needs_update false. Netvrdí aktuálnost dnešní instalace, funkční alarmy ani správnost zmíněného výpočtu; mezery v této shrnující větě nejsou doslovným přepisem každého assertu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-c7a4dac099fdb6b0"></a>
### `test_apk_1_29_0_starsi_vydani_rika_co_chybi_2026_10_13`

**ID:** `SYMBOL-c7a4dac099fdb6b0` · **Umístění:** `admin-dashboard/tests/test_u6_f2_matice_2026_10_13.py:46`

```python
test_apk_1_29_0_starsi_vydani_rika_co_chybi_2026_10_13()
```

Hlídá zachovaný důvod aktualizace APK 1.29.0.

**Vstupy, výsledek, účinky a meze:** Řádek 1.29.0 má older_ok nebo known_issue. prestava_fungovat nesmí být nic a musí obsahovat U6-F2,Zobrazit / Skrýt výpočet,není vidět,+-0.0,alarmy fungují. Poznámka obsahuje **1.29.1**. Zachovává i dřívější fragmenty: U6-1,U6-5,U6-6,U6-7,K-U5-1. app_update_verdict(1.29.0+39,1.29.1) má verdict needs_update. Není to zkouška vykonání uváděných funkcí; věta alarmy fungují je jen hledaný historický text. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-37db043b4d75b57d"></a>
### `test_apk_starsi_doporuceni_1_29_1_2026_10_13`

**ID:** `SYMBOL-37db043b4d75b57d` · **Umístění:** `admin-dashboard/tests/test_u6_f2_matice_2026_10_13.py:62`

```python
test_apk_starsi_doporuceni_1_29_1_2026_10_13()
```

Požaduje zachování historického doporučení APK 1.29.1.

**Vstupy, výsledek, účinky a meze:** Pro přesnou množinu 1.28.0, 1.27.0, 1.26.0, 1.25.1, 1.25.0, 1.24.0, 1.23.1, 1.23.0 ověří older_ok/known_issue a podřetězec **1.29.1** v note. Nekontroluje pořadí doporučení ani to, zda je 1.29.1 dnes nejnovější. Test tedy umožňuje přítomnost více postupně doplněných doporučení. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-45cb4659f0f21226"></a>
### `test_backend_beze_zmeny_1_38_1_2026_10_13`

**ID:** `SYMBOL-45cb4659f0f21226` · **Umístění:** `admin-dashboard/tests/test_u6_f2_matice_2026_10_13.py:70`

```python
test_backend_beze_zmeny_1_38_1_2026_10_13()
```

Hlídá historická metadata backendu 1.38.1.

**Vstupy, výsledek, účinky a meze:** _verze(BACKEND_VERSION_EXPECTED)>=1.38.1. Pouze řádek1.38.1 má ok. Neporovnává nepřítomnost skutečných změn ani přesnou rovnost očekávané verze. Kontrola slovníku nesestavuje server, neověřuje migraci ani skutečnou dostupnost API. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-2f3f421d246b78ea"></a>
### `test_dohled_1_15_23_2026_10_13`

**ID:** `SYMBOL-2f3f421d246b78ea` · **Umístění:** `admin-dashboard/tests/test_u6_f2_matice_2026_10_13.py:77`

```python
test_dohled_1_15_23_2026_10_13()
```

Požaduje verzi dohledu nejméně 1.15.23.

**Vstupy, výsledek, účinky a meze:** Pomocí _verze číselně porovná DASHBOARD_VERSION >=1.15.23; novější verze vyhoví. Neporovnává souborové změny, skutečný build ani nasazenou službu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

## Modul `admin-dashboard/tests/test_ux_korekce_matice_2026_10_02.py`

<a id="symbol-1565ec77cf4c4e68"></a>
### `test_apk_1_23_1_je_aktualni_2026_10_02`

**ID:** `SYMBOL-1565ec77cf4c4e68` · **Umístění:** `admin-dashboard/tests/test_ux_korekce_matice_2026_10_02.py:18`

```python
test_apk_1_23_1_je_aktualni_2026_10_02()
```

Zachovává historickou informaci o korekčním UI APK 1.23.1.

**Vstupy, výsledek, účinky a meze:** Aktuální zdrojová verze nejméně1.23.1; řádek ok/older_ok/known_issue, text 1.36.0,Vyžaduje backend,Korekce,křížek,beze změny. Build+32 proti pevnému cíli 1.23.1 má needs_update false. UI nevykresluje. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-fd796e31c04f64d0"></a>
### `test_apk_1_23_0_zustava_ok_2026_10_02`

**ID:** `SYMBOL-fd796e31c04f64d0` · **Umístění:** `admin-dashboard/tests/test_ux_korekce_matice_2026_10_02.py:31`

```python
test_apk_1_23_0_zustava_ok_2026_10_02()
```

Připouští zachovaný řádek1.23.0 v jednom ze tří známých stavů.

**Vstupy, výsledek, účinky a meze:** Pouze entry.verdict in(ok,older_ok,known_issue). Navzdory názvu není požadováno ok; neověřuje poznámku, aktualizaci nebo chování telefonu. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).

<a id="symbol-2aea1fad74ae8cc3"></a>
### `test_dohled_1_15_8_backend_beze_zmeny_2026_10_02`

**ID:** `SYMBOL-2aea1fad74ae8cc3` · **Umístění:** `admin-dashboard/tests/test_ux_korekce_matice_2026_10_02.py:38`

```python
test_dohled_1_15_8_backend_beze_zmeny_2026_10_02()
```

Požaduje dolní meze dvou čísel zdroje.

**Vstupy, výsledek, účinky a meze:** Tuple int částí DASHBOARD_VERSION >=1.15.8 a BACKEND_VERSION_EXPECTED >=1.36.0. Název backend beze změny se neověřuje porovnáním kódu ani přesnou rovností. Pouze významový přezkum zdroje; test se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Rozsah a meze testů](../../vyvoj/testy-starsi-matice.md), [pravidla dohledu](../../technika/dohled-verze.md), [aktuální matice](../dohled/matice-verzi.md).
