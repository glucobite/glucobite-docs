# Časování Dexcomu: nové helpery a původní časové testy

[Technický průchod](../../technika/dexcom-zarovnani.md) · [původní tři vstupy modulu](sber-planovane-ulohy.md) · [reference](../README.md)

Dvě nové produkční definice a devět definic původních časových testů/helperu. Těla byla vykonaná v explicitně izolovaném Python/SQL/RAM rozsahu; vlastní cloud, aplikace, původní pytest/conftest nebo produkční databáze nebyly importované/spuštěné. Tato část původního W-CIF2souboru nezahrnuje sedm zbývajících bolusových definic.

<a id="symbol-7489669d822c7526"></a>
### `next_sleep_seconds`

**ID:** `SYMBOL-7489669d822c7526` · **Umístění:** `backend/tasks/dexcom_sync.py:67`

```python
next_sleep_seconds(newest: list, now: datetime, extra_polls: Dict[tuple, int] | None=None) -> int
```

Vypočítá společnou prodlevu dalšího Dexcom průchodu z posledních časů čtení.

**Vstupy, výsledek, účinky a meze:** Vstupem je seznam datetime nebo dvojic (uživatel, datetime), referenční now a volitelný stav extra_polls; běžný volající předává aware UTC now. Naivní čtení označí jako UTC, aware offset ponechá se stejným okamžikem. Pro age<0 nebo age>900 s kandidáta přeskočí. Jinak wait=300+45−age; best začíná na 300. Pravidlo pro wait pod 60 s (pokusy navíc, K-F9D-1) popisuje odstavec Současný kód. Výsledek ještě omezí na 60..300. Bez způsobilého času vrací 300, přesně 900 s je ještě způsobilých. U kladného zlomku čekání může int žádat probuzení až téměř sekundu před vypočteným cílem. Neprovádí SQL, netvoří zvláštní časovač každého uživatele a neposílá dotaz na Dexcom. Nevaliduje obecné cizí typy; kombinace naive now/aware čtení může vyvolat TypeError. Je to vlastní projektový odhad s 45 s rezervou, nikoli změřená dostupnost nebo garantovaná kadence výrobce.

**Současný kód** (HEAD `b035f4456`; je i v backendu 1.55.1, revize `d240ba394`, nasazeném 12. 11. 2026): Položka `newest` je `datetime`, nebo dvojice `(uživatel, datetime)`. Pro způsobilý čas (0 ≤ age ≤ 900 s) spočte wait = 300 + 45 − age. Je-li wait ≥ 60, vezme minimum s `int(wait)` (zarovnaný tik). Jinak je hodnota na řadě nebo mešká: pokud klíč `(uživatel, čas)` má v `extra_polls` méně než `ALIGN_MAX_EXTRA_POLLS` = 2 pokusů, zvýší jej o 1 a vezme 60 s; jinak tuto hodnotu pro výpočet přeskočí. Klíče, které v `newest` už nejsou, ze stavu smaže. Výsledek omezí na 60–300 s. `extra_polls=None` znamená jedno volání bez paměti; smyčka předává modulový `_extra_polls` a ten se mění na místě (K-F9D-1).

**Volající a použití:** Volá jej `schedule_dexcom_sync` po dokončení hlavního tiku.

**Souvislosti:** [Časování, výběr účtů a rozsah 29 případů](../../technika/dexcom-zarovnani.md) · [ostatní plánované úlohy](../../technika/sber-planovane-ulohy.md) · [souhlasové brány](../../technika/souhlasove-brany.md).

<a id="symbol-f432c7076bad2203"></a>
### `_newest_dexcom_readings`

**ID:** `SYMBOL-f432c7076bad2203` · **Umístění:** `backend/tasks/dexcom_sync.py:108`

```python
_newest_dexcom_readings() -> list[tuple]
```

Vrátí nejnovější uložený čas pro každý účet s aktivním Dexcom připojením.

**Vstupy, výsledek, účinky a meze:** Ve vlastní databázové relaci vykoná SELECT user_id, MAX(GlucoseReading.timestamp), JOIN přes user_id s DexcomConnection a GROUP BY uživatele. Filtruje aktivní připojení, source přesně dexcom_share a is_deleted=False. Nejoinuje User.is_active, neomezuje budoucí timestamp a nepřidává vlastní filtr kalibrace či kvality. Vrací dvojice (user_id, nejnovější čas) jen s neprázdným časem (K-F9D-1, počítadlo pokusů je per uživatel); pořadí výsledků není určené ORDER BY a další helper jej nepotřebuje. Nevrací seznam všech starších bodů: budoucí skupinové maximum tak může zastínit starší použitelný bod, ačkoli následující helper budoucnost přeskočí. Nemá vlastní catch/timeout a nic nezapisuje. Skutečný původní SQL výraz byl proveden přes SQLAlchemy 2.0.28 v paměťové SQLite s výslovnými zúženými nosiči, nikoli s aplikačním ORM nebo PostgreSQL.

**Volající a použití:** Volá jej `schedule_dexcom_sync` po dokončení hlavního tiku.

**Souvislosti:** [Časování, výběr účtů a rozsah 29 případů](../../technika/dexcom-zarovnani.md) · [ostatní plánované úlohy](../../technika/sber-planovane-ulohy.md) · [souhlasové brány](../../technika/souhlasove-brany.md).

<a id="symbol-1d37289d6673695c"></a>
### `_pred`

**ID:** `SYMBOL-1d37289d6673695c` · **Umístění:** `backend/tests/test_wcif2_bolus_a_zarovnani_2026_10_23.py:119`

```python
_pred(sec: int) -> datetime
```

Vytvoří syntetický čas před pevným NOW původního testu.

**Vstupy, výsledek, účinky a meze:** Vrací NOW−timedelta(seconds=sec); NOW je v tomto původním souboru pevný UTC čas 23. října 2026. Parametr neomezuje, takže záporný sec by vytvořil budoucnost. Nečte systémové hodiny nebo databázi. Přesné původní tělo skutečně používají vybrané časové testy.

**Volající a použití:** Helper používá osm časových testů téhož souboru.

**Souvislosti:** [Časování, výběr účtů a rozsah 29 případů](../../technika/dexcom-zarovnani.md) · [ostatní plánované úlohy](../../technika/sber-planovane-ulohy.md) · [souhlasové brány](../../technika/souhlasove-brany.md).

<a id="symbol-c0a74d76c89cf126"></a>
### `test_ceka_na_prichod_dalsi_hodnoty_2026_10_23`

**ID:** `SYMBOL-c0a74d76c89cf126` · **Umístění:** `backend/tests/test_wcif2_bolus_a_zarovnani_2026_10_23.py:123`

```python
test_ceka_na_prichod_dalsi_hodnoty_2026_10_23() -> None
```

Hlídá odhad čekání pro čtení staré dvě minuty.

**Vstupy, výsledek, účinky a meze:** Předá jediný čas NOW−120 s a očekává 225 s, tedy 300+45−120. Byl vykonán původní test i helper nad přesným původním výpočtem. Není to měření skutečného zpoždění Share nebo hodinek.

**Volající a použití:** Jde o původní vývojový test, nikoli volání běhové aplikace; používá `next_sleep_seconds` a časový helper `_pred`.

**Souvislosti:** [Časování, výběr účtů a rozsah 29 případů](../../technika/dexcom-zarovnani.md) · [ostatní plánované úlohy](../../technika/sber-planovane-ulohy.md) · [souhlasové brány](../../technika/souhlasove-brany.md).

<a id="symbol-106b6ae21555232c"></a>
### `test_meskajici_hodnota_zkusi_za_minutu_2026_10_23`

**ID:** `SYMBOL-106b6ae21555232c` · **Umístění:** `backend/tests/test_wcif2_bolus_a_zarovnani_2026_10_23.py:128`

```python
test_meskajici_hodnota_zkusi_za_minutu_2026_10_23() -> None
```

Hlídá spodní mez při opožděném čtení.

**Vstupy, výsledek, účinky a meze:** Pro čtení staré 330 s požaduje 60 s. Nekontroluje počet pokusů konkrétního účtu ve skutečném cloudu; ověřuje návrat čistého helperu.

**Volající a použití:** Jde o původní vývojový test, nikoli volání běhové aplikace; používá `next_sleep_seconds` a časový helper `_pred`.

**Souvislosti:** [Časování, výběr účtů a rozsah 29 případů](../../technika/dexcom-zarovnani.md) · [ostatní plánované úlohy](../../technika/sber-planovane-ulohy.md) · [souhlasové brány](../../technika/souhlasove-brany.md).

<a id="symbol-91303bd94c47eccd"></a>
### `test_dlouho_nic_klidnych_5_min_2026_10_23`

**ID:** `SYMBOL-91303bd94c47eccd` · **Umístění:** `backend/tests/test_wcif2_bolus_a_zarovnani_2026_10_23.py:132`

```python
test_dlouho_nic_klidnych_5_min_2026_10_23() -> None
```

Hlídá návrat k základní prodlevě při dlouho starých datech.

**Vstupy, výsledek, účinky a meze:** Pro stáří 1200 s očekává 300 s. Tento původní případ neověřuje přesnou hranici 900 s; tu pokrývají další samostatné vykonané hraniční případy.

**Volající a použití:** Jde o původní vývojový test, nikoli volání běhové aplikace; používá `next_sleep_seconds` a časový helper `_pred`.

**Souvislosti:** [Časování, výběr účtů a rozsah 29 případů](../../technika/dexcom-zarovnani.md) · [ostatní plánované úlohy](../../technika/sber-planovane-ulohy.md) · [souhlasové brány](../../technika/souhlasove-brany.md).

<a id="symbol-628652b317d3e641"></a>
### `test_bez_dat_klidnych_5_min_2026_10_23`

**ID:** `SYMBOL-628652b317d3e641` · **Umístění:** `backend/tests/test_wcif2_bolus_a_zarovnani_2026_10_23.py:137`

```python
test_bez_dat_klidnych_5_min_2026_10_23() -> None
```

Hlídá výsledek pro prázdný seznam časů.

**Vstupy, výsledek, účinky a meze:** Předá[] a očekává 300 s. Neprovádí databázový dotaz; prázdný výsledek skutečného nového SQL má navazující samostatnou kontrolu.

**Volající a použití:** Jde o původní vývojový test, nikoli volání běhové aplikace; používá `next_sleep_seconds` a časový helper `_pred`.

**Souvislosti:** [Časování, výběr účtů a rozsah 29 případů](../../technika/dexcom-zarovnani.md) · [ostatní plánované úlohy](../../technika/sber-planovane-ulohy.md) · [souhlasové brány](../../technika/souhlasove-brany.md).

<a id="symbol-474c0a94e1300133"></a>
### `test_cerstve_cteni_nikdy_vic_nez_5_min_2026_10_23`

**ID:** `SYMBOL-474c0a94e1300133` · **Umístění:** `backend/tests/test_wcif2_bolus_a_zarovnani_2026_10_23.py:141`

```python
test_cerstve_cteni_nikdy_vic_nez_5_min_2026_10_23() -> None
```

Hlídá horní mez u právě nového čtení.

**Vstupy, výsledek, účinky a meze:** Pro age 0 se odhad 345 s omezí na 300 s. Název testu se týká požadované prodlevy helperu, nikoli celé skutečné doby mezi průchody včetně práce a čekání platformy.

**Volající a použití:** Jde o původní vývojový test, nikoli volání běhové aplikace; používá `next_sleep_seconds` a časový helper `_pred`.

**Souvislosti:** [Časování, výběr účtů a rozsah 29 případů](../../technika/dexcom-zarovnani.md) · [ostatní plánované úlohy](../../technika/sber-planovane-ulohy.md) · [souhlasové brány](../../technika/souhlasove-brany.md).

<a id="symbol-21051829614d492c"></a>
### `test_vic_uzivatelu_bere_nejblizsi_2026_10_23`

**ID:** `SYMBOL-21051829614d492c` · **Umístění:** `backend/tests/test_wcif2_bolus_a_zarovnani_2026_10_23.py:145`

```python
test_vic_uzivatelu_bere_nejblizsi_2026_10_23() -> None
```

Hlídá minimum čekání pro více vstupních časů.

**Vstupy, výsledek, účinky a meze:** Pro stáří 30 a 240 s očekává 105 s. Výstup je jediná společná prodleva, nevytváří oddělené per-user plány a neověřuje aktivitu účtu; tu musí určit vlastní SQL výběr.

**Volající a použití:** Jde o původní vývojový test, nikoli volání běhové aplikace; používá `next_sleep_seconds` a časový helper `_pred`.

**Souvislosti:** [Časování, výběr účtů a rozsah 29 případů](../../technika/dexcom-zarovnani.md) · [ostatní plánované úlohy](../../technika/sber-planovane-ulohy.md) · [souhlasové brány](../../technika/souhlasove-brany.md).

<a id="symbol-b7fcd564cd81e008"></a>
### `test_cas_z_budoucnosti_se_ignoruje_2026_10_23`

**ID:** `SYMBOL-b7fcd564cd81e008` · **Umístění:** `backend/tests/test_wcif2_bolus_a_zarovnani_2026_10_23.py:149`

```python
test_cas_z_budoucnosti_se_ignoruje_2026_10_23() -> None
```

Hlídá ignorování budoucího jediného kandidáta.

**Vstupy, výsledek, účinky a meze:** Předá NOW+3 min a očekává 300 s. Samotný test neřeší, který bod vybral předchozí GROUP MAX; složení budoucího maxima a staršího bodu má vlastní SQL/časový scénář.

**Volající a použití:** Jde o původní vývojový test, nikoli volání běhové aplikace; používá `next_sleep_seconds` a časový helper `_pred`.

**Souvislosti:** [Časování, výběr účtů a rozsah 29 případů](../../technika/dexcom-zarovnani.md) · [ostatní plánované úlohy](../../technika/sber-planovane-ulohy.md) · [souhlasové brány](../../technika/souhlasove-brany.md).

<a id="symbol-6c5987e27a5283d7"></a>
### `test_naivni_cas_z_db_je_utc_2026_10_23`

**ID:** `SYMBOL-6c5987e27a5283d7` · **Umístění:** `backend/tests/test_wcif2_bolus_a_zarovnani_2026_10_23.py:153`

```python
test_naivni_cas_z_db_je_utc_2026_10_23() -> None
```

Hlídá UTC interpretaci časového údaje bez pásma.

**Vstupy, výsledek, účinky a meze:** Od NOW−120 s odstraní tzinfo a očekává 225 s. Nejde o ověření časových pásem PostgreSQL driveru nebo skutečné databáze. Nový SQL nosič SQLite má vlastní výslovný rozsah a používá syntetické UTC vstupy.

**Volající a použití:** Jde o původní vývojový test, nikoli volání běhové aplikace; používá `next_sleep_seconds` a časový helper `_pred`.

**Souvislosti:** [Časování, výběr účtů a rozsah 29 případů](../../technika/dexcom-zarovnani.md) · [ostatní plánované úlohy](../../technika/sber-planovane-ulohy.md) · [souhlasové brány](../../technika/souhlasove-brany.md).
