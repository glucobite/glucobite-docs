# Garmin: původní bolusové testy a jejich paměťové podklady

[Výklad](../../technika/garmin-posledni-bolus.md) · [původní časové testy téhož souboru](dexcom-zarovnani.md) · [reference](../README.md)

Tato stránka vysvětluje sedm zbývajících definic původního W-CIF2 testu. Spolu s devíti časovými definicemi jsou pokryté všechny jeho vlastní definice. Vykonání přesných těl se odlišuje od spuštění původní pytest sady: app, env, conftest a frameworkové dekorátory neběžely.

<a id="symbol-ef8876078a2eea42"></a>
### `setup_schema`

**ID:** `SYMBOL-ef8876078a2eea42` · **Umístění:** `backend/tests/test_wcif2_bolus_a_zarovnani_2026_10_23.py:40`

```python
setup_schema()
```

Záměrně potlačí společné testové vytváření aplikačního schématu.

**Vstupy, výsledek, účinky, volající a meze:** Původní session fixture bez parametrů jednou yieldne None. Nemá vlastní SQL, konfiguraci, účet ani síť. Ve vybraném ověření bylo přesné tělo provedeno jako obyčejný generátor a ověřen jeho konec; frameworkový dekorátor a původní conftest neběžely. Je to součást samostatných původních bolusových testů.

**Souvislosti:** [Čas bolusu, SQL a složení odpovědi](../../technika/garmin-posledni-bolus.md) · [společný přenos](../../technika/garmin-ciq-prenos.md) · [API](../../api/operace/garmin_ciq.md).

<a id="symbol-64892574579499ca"></a>
### `db`

**ID:** `SYMBOL-64892574579499ca` · **Umístění:** `backend/tests/test_wcif2_bolus_a_zarovnani_2026_10_23.py:50`

```python
db()
```

Připraví jednu izolovanou paměťovou SQL relaci pro původní bolusové testy.

**Vstupy, výsledek, účinky, volající a meze:** Vytvoří sqlite+aiosqlite:///:memory:, ve vlastní begin relaci tabulku insulin_doses se sloupci id/user_id/timestamp/insulin_type/is_prime/is_deleted a vydá AsyncSession s expire_on_commit=False. Po použití vždy awaituje session.close a engine.dispose. Nejde o produkční migraci nebo plný PostgreSQL model. Dokumentační poskytovatel navíc vynutil memory URL a temp_store=MEMORY; frameworkový dekorátor byl vynechán, celé původní tělo včetně finally zachováno. Rovnost vytvořených a zavřených engine byla před uložením výsledků ověřena, číselné čítače se po pozdější chybě diagnostického zápisu nezachovaly.

**Souvislosti:** [Čas bolusu, SQL a složení odpovědi](../../technika/garmin-posledni-bolus.md) · [společný přenos](../../technika/garmin-ciq-prenos.md) · [API](../../api/operace/garmin_ciq.md).

<a id="symbol-b737d5be584c287b"></a>
### `_davka`

**ID:** `SYMBOL-b737d5be584c287b` · **Umístění:** `backend/tests/test_wcif2_bolus_a_zarovnani_2026_10_23.py:68`

```python
_davka(db, min_ago: int, typ: str, *, prime: bool=False, deleted: bool=False) -> None
```

Vloží a commitne jednu syntetickou dávku do relace původního testu.

**Vstupy, výsledek, účinky, volající a meze:** Přijímá db, min_ago, typ a přepínače prime/deleted, implicitně False. Použije pevné USER=1 a NOW původního souboru, odečte timedelta(minutes=min_ago), odstraní tzinfo a provede parametrizovaný INSERT pěti hodnot. Každé volání samostatně commitne. Nezapisuje skutečný ledger ani množství inzulínu; tabulka má pouze šest sloupců potřebných pro dotaz. Volají jej původní bolusové testy i vybrané syntetické celé builder scénáře.

**Souvislosti:** [Čas bolusu, SQL a složení odpovědi](../../technika/garmin-posledni-bolus.md) · [společný přenos](../../technika/garmin-ciq-prenos.md) · [API](../../api/operace/garmin_ciq.md).

<a id="symbol-2bdfd99366c440a7"></a>
### `test_posledni_bolus_jen_rychly_inzulin_2026_10_23`

**ID:** `SYMBOL-2bdfd99366c440a7` · **Umístění:** `backend/tests/test_wcif2_bolus_a_zarovnani_2026_10_23.py:78`

```python
test_posledni_bolus_jen_rychly_inzulin_2026_10_23(db) -> None
```

Ověří, že novější dlouhodobá, prostřiková a smazaná dávka nezastíní poslední platný rychlý inzulín.

**Vstupy, výsledek, účinky, volající a meze:** Vloží long před 30 minutami, rapid prime před 10, smazaný rapid před 5 a platný rapid před 135 minutami. Původní helper s insulin_type="rapid" musí vrátit 8100 sekund. Běželo přesné původní tělo, _davka a kontrolovaná původní db fixture se skutečným SQL. Není to důkaz fyzické aplikace dávky nebo úplnosti synchronizace.

**Souvislosti:** [Čas bolusu, SQL a složení odpovědi](../../technika/garmin-posledni-bolus.md) · [společný přenos](../../technika/garmin-ciq-prenos.md) · [API](../../api/operace/garmin_ciq.md).

<a id="symbol-14995a6657e6a082"></a>
### `test_bez_bolusu_je_null_nikdy_nula_2026_10_23`

**ID:** `SYMBOL-14995a6657e6a082` · **Umístění:** `backend/tests/test_wcif2_bolus_a_zarovnani_2026_10_23.py:89`

```python
test_bez_bolusu_je_null_nikdy_nula_2026_10_23(db) -> None
```

Ověří chybějící bolus při ledgeru obsahujícím pouze dlouhodobý inzulín.

**Vstupy, výsledek, účinky, volající a meze:** Vloží long před 20 minutami a požaduje None pro rapid-only dotaz. Název zakazuje falešnou nulu za neznámý bolus; neprokazuje, že platná právě zaznamenaná dávka nemůže mít věk 0 sekund. Ten byl ověřen dalším samostatným případem. Původní tělo bylo vykonané nad paměťovým SQL.

**Souvislosti:** [Čas bolusu, SQL a složení odpovědi](../../technika/garmin-posledni-bolus.md) · [společný přenos](../../technika/garmin-ciq-prenos.md) · [API](../../api/operace/garmin_ciq.md).

<a id="symbol-9fe053a7da9c6926"></a>
### `test_bez_parametru_beze_zmeny_vsechny_typy_2026_10_23`

**ID:** `SYMBOL-9fe053a7da9c6926` · **Umístění:** `backend/tests/test_wcif2_bolus_a_zarovnani_2026_10_23.py:97`

```python
test_bez_parametru_beze_zmeny_vsechny_typy_2026_10_23(db) -> None
```

Hlídá zachování původního významu stáří podkladů IOB.

**Vstupy, výsledek, účinky, volající a meze:** Vloží long před 30 a rapid před 135 minutami. Bez parametru insulin_type očekává 1800 sekund, tedy novější dlouhodobou dávku. Nejde o čas výpočtu nebo stažení IOB, věk jen rychlého inzulínu ani důkaz, že server zná všechny skutečné dávky. Původní test i SQL byly provedené.

**Souvislosti:** [Čas bolusu, SQL a složení odpovědi](../../technika/garmin-posledni-bolus.md) · [společný přenos](../../technika/garmin-ciq-prenos.md) · [API](../../api/operace/garmin_ciq.md).

<a id="symbol-7bb0aad742f77e4d"></a>
### `test_odpoved_ma_pole_last_bolus_ago_s_volitelne_2026_10_23`

**ID:** `SYMBOL-7bb0aad742f77e4d` · **Umístění:** `backend/tests/test_wcif2_bolus_a_zarovnani_2026_10_23.py:105`

```python
test_odpoved_ma_pole_last_bolus_ago_s_volitelne_2026_10_23() -> None
```

Hlídá aditivní volitelnost nového pole v odpovědi.

**Vstupy, výsledek, účinky, volající a meze:** Z model_fields ověří, že last_bolus_ago_s není required, a sestaví minimální původní CurrentResponse s jednotkou/trendem/šipkou/server_time/stale; očekává default None. Běželo přesné původní tělo a model v Pydantic 2.6.3, žádná aplikace nebo HTTP server. Strukturální model neurčuje klinickou interpretaci ani skutečné doručení na hodinky.

**Souvislosti:** [Čas bolusu, SQL a složení odpovědi](../../technika/garmin-posledni-bolus.md) · [společný přenos](../../technika/garmin-ciq-prenos.md) · [API](../../api/operace/garmin_ciq.md).
