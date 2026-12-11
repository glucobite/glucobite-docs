# Testy deklarací verzí U12

[Reference](../README.md) · [Verze dohledu](verze.md) · [Výklad](../../technika/dohled-verze.md)

Sedm významových karet U12 včetně D2: šest testů a jeden helper. D2 přidalo 22 izolovaných kontrol napříč maticí a změněnými staršími testy; fyzické alarmy, sestavení a nasazení tímto ověřeny nejsou.

## Modul `admin-dashboard/tests/test_u12_matice_2026_10_18.py`

<a id="symbol-a0aa0fe8f77d8f3d"></a>
### `_v`

**ID:** `SYMBOL-a0aa0fe8f77d8f3d` · **Umístění:** `admin-dashboard/tests/test_u12_matice_2026_10_18.py:24`

```python
_v(text: str) -> tuple[int, ...]
```

Převede text verze na číselnou n-tici pro dolní mez testů.

**Vstupy, výsledek, účinky a meze:** Rozdělí str tečkami a každou část převede int. Bez doplňování nul či odstranění buildu; nevhodný formát může vyvolat ValueError. Používají tři zdejší testy konstant. Není produkční parser a nemá I/O.

**Souvislosti:** [Matice a algoritmus](../../technika/dohled-verze.md), [původní reference](verze.md) a [doložená vydání](../../zmeny/vydani.md).

<a id="symbol-393b6b7329c293bc"></a>
### `test_apk_1_32_0_je_aktualni_2026_10_18`

**ID:** `SYMBOL-393b6b7329c293bc` · **Umístění:** `admin-dashboard/tests/test_u12_matice_2026_10_18.py:28`

```python
test_apk_1_32_0_je_aktualni_2026_10_18()
```

Hlídá aktuální deklaraci APK U12 a texty jejích změn.

**Vstupy, výsledek, účinky a meze:** CURRENT_APP_VERSION musí být alespoň 1.32.0. Jen při přesné rovnosti vyžaduje verdict ok a prestava_fungovat=nic. Poznámka má obsahovat K-U11-1, BackgroundCgmService, ruční zápis, Na pero, absenci automatického uložení, sync-if-stale, nedostupnost databáze, minima backendu, beze změny a baterii. Update 1.32.0+46 proti 1.32.0 nesmí vyžadovat aktualizaci. Texty nejsou zkouškou služby na pozadí. Funkce běží bez parametrů, vrací None; nesoulad vyvolá AssertionError. Původní tělo vykonáno přímo, bez pytest/conftest, síťového volání a zařízení. Úspěch dokládá deklarace, nikoli popsanou produktovou funkci či nasazení.

**Souvislosti:** [Matice a algoritmus](../../technika/dohled-verze.md), [původní reference](verze.md) a [doložená vydání](../../zmeny/vydani.md).

<a id="symbol-6786e4c3ff2fe2c1"></a>
### `test_apk_1_31_2_starsi_chybi_u12_2026_10_18`

**ID:** `SYMBOL-6786e4c3ff2fe2c1` · **Umístění:** `admin-dashboard/tests/test_u12_matice_2026_10_18.py:43`

```python
test_apk_1_31_2_starsi_chybi_u12_2026_10_18()
```

Hlídá přechod předchozí APK na starší vydání s omezením U12.

**Vstupy, výsledek, účinky a meze:** Řádek 1.31.2 má known_issue; prestava_fungovat obsahuje U12, K-U11-1, WorkManager, dvě akce karty, Oura a zachování výpočtu dávky/IOB. Note doporučuje 1.32.0 a zachovává U10; update 1.31.2+45 proti 1.32.0 je needs_update. Nejde o nový matematický důkaz IOB. Funkce běží bez parametrů, vrací None; nesoulad vyvolá AssertionError. Původní tělo vykonáno přímo, bez pytest/conftest, síťového volání a zařízení. Úspěch dokládá deklarace, nikoli popsanou produktovou funkci či nasazení. V aktuální změně D2 byl původní test znovu vykonán; změnily se přípustné verdikty. Test neověřuje alarmy historického APK.

**Souvislosti:** [Matice a algoritmus](../../technika/dohled-verze.md), [původní reference](verze.md) a [doložená vydání](../../zmeny/vydani.md).

<a id="symbol-f03f7c9d7e531408"></a>
### `test_apk_starsi_doporuceni_1_32_0_2026_10_18`

**ID:** `SYMBOL-f03f7c9d7e531408` · **Umístění:** `admin-dashboard/tests/test_u12_matice_2026_10_18.py:57`

```python
test_apk_starsi_doporuceni_1_32_0_2026_10_18()
```

Kontroluje doporučení U12 ve čtrnácti vyjmenovaných starších řádcích.

**Vstupy, výsledek, účinky a meze:** Pro konkrétní seznam 1.31.1 až 1.23.0 vyžaduje known_issue, zvýrazněnou 1.32.0 a U12 v note i zachované doporučení U10 1.31.2. Neprochází každou existující starší verzi a neporovnává skutečný obsah jejich APK. Funkce běží bez parametrů, vrací None; nesoulad vyvolá AssertionError. Původní tělo vykonáno přímo, bez pytest/conftest, síťového volání a zařízení. Úspěch dokládá deklarace, nikoli popsanou produktovou funkci či nasazení. V aktuální změně D2 byl původní test znovu vykonán; změnily se přípustné verdikty. Test neověřuje alarmy historického APK.

**Souvislosti:** [Matice a algoritmus](../../technika/dohled-verze.md), [původní reference](verze.md) a [doložená vydání](../../zmeny/vydani.md).

<a id="symbol-571fcc50311b4754"></a>
### `test_d2_vsechna_starsi_a_omezena_apk_jsou_znama_zavada_2026_10_18`

**ID:** `SYMBOL-571fcc50311b4754` · **Umístění:** `admin-dashboard/tests/test_u12_matice_2026_10_18.py:74`

```python
test_d2_vsechna_starsi_a_omezena_apk_jsou_znama_zavada_2026_10_18()
```

Hlídá deklarovaný důvod K-U11-1 u starších řádků mimo výjimky ok.

**Vstupy, výsledek, účinky a meze:** Prochází APP_COMPATIBILITY, ale přeskočí verze >=1.32.0 a každý řádek s verdict ok. U zbývajících vyžaduje known_issue a přesný text důvodu služby na pozadí, přibližného intervalu a aktualizace 1.32.0. Dále ověří zachování AUD-03 v1.3.0 a starého textu opravy v1.6.1; update 1.31.2+45 proti 1.32.0 musí vyžadovat novou APK. Neověřuje fyzické alarmy ani všechna starší APK: pět starších ok řádků výslovně vynechává. Původní tělo vykonáno přímo; návratNone neboAssertionError, bez síťového I/O.

**Souvislosti:** [Matice a algoritmus](../../technika/dohled-verze.md), [původní reference](verze.md) a [doložená vydání](../../zmeny/vydani.md).

<a id="symbol-af703bfa0f718c94"></a>
### `test_backend_1_41_0_2026_10_18`

**ID:** `SYMBOL-af703bfa0f718c94` · **Umístění:** `admin-dashboard/tests/test_u12_matice_2026_10_18.py:90`

```python
test_backend_1_41_0_2026_10_18()
```

Hlídá deklaraci backendu s rozhraním Oura a stavem hledání.

**Vstupy, výsledek, účinky a meze:** Očekávaná verze alespoň 1.41.0; řádek 1.41.0 má ok a slova sync-if-stale a source_unavailable. Předchozí 1.40.1 zůstává ok. Samotný test nevolá 404 větev mobilu ani hledání potravin, přestože je komentář zmiňuje. Funkce běží bez parametrů, vrací None; nesoulad vyvolá AssertionError. Původní tělo vykonáno přímo, bez pytest/conftest, síťového volání a zařízení. Úspěch dokládá deklarace, nikoli popsanou produktovou funkci či nasazení.

**Souvislosti:** [Matice a algoritmus](../../technika/dohled-verze.md), [původní reference](verze.md) a [doložená vydání](../../zmeny/vydani.md).

<a id="symbol-5bc00907c7e113ff"></a>
### `test_dohled_1_16_5_2026_10_18`

**ID:** `SYMBOL-5bc00907c7e113ff` · **Umístění:** `admin-dashboard/tests/test_u12_matice_2026_10_18.py:100`

```python
test_dohled_1_16_5_2026_10_18()
```

Hlídá dolní mez deklarované verze dohledu pro U12.

**Vstupy, výsledek, účinky a meze:** Jediné porovnání _v(DASHBOARD_VERSION)>=_v(1.16.5). Nezjišťuje verzi běžícího serveru. Funkce běží bez parametrů, vrací None; nesoulad vyvolá AssertionError. Původní tělo vykonáno přímo, bez pytest/conftest, síťového volání a zařízení. Úspěch dokládá deklarace, nikoli popsanou produktovou funkci či nasazení.

**Souvislosti:** [Matice a algoritmus](../../technika/dohled-verze.md), [původní reference](verze.md) a [doložená vydání](../../zmeny/vydani.md).

