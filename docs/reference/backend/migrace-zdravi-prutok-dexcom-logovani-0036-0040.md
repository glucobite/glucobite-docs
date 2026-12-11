# Reference migrací 0036–0040

[Technická kapitola](../../technika/migrace-zdravotnich-mereni-a-diagnostiky-0036-0040.md) · [Reference](../README.md) · [Přijaté modely](modely.md) · [Životní cyklus serveru](zivotni-cyklus.md)

Těchto pět historických migrací zavádí historii měření, marker průtoku, úložiště Dexcom spojení a diagnostické vazby; poslední maže odhady ISF. Následuje přesný source-only výklad deseti funkcí, nikoli návod ke spuštění nebo potvrzení živého schématu. Všechny příklady jsou `NOT_EXECUTED`.

## Zdroj a řetězec

`0035` → `0036` → `0037` → `0038` → `0039` → `0040`. Každý soubor deklaruje `branch_labels = None` a `depends_on = None`. Číslo v řetězci je revize zdroje, nikoli čas nasazení.

| Revize | Soubor | SHA256 | Řádky |
|---|---|---|---:|
| `0036` | `backend/migrations/versions/0036_health_readings.py` | `f42c3759421359ad1f899612a94f22f8b26f50307174af6978674bc1ab532f4a` | 93 |
| `0037` | `backend/migrations/versions/0037_insulin_is_prime.py` | `adbdfe2fd9a40d9e8eed6644c05c0750ee3a740cb681baad43f69867896f9fcc` | 33 |
| `0038` | `backend/migrations/versions/0038_dexcom_connection.py` | `980307cd1fa75de13b4bd8a28b7e525c30d2a35baf93e931ef8d24fb2e1bad45` | 51 |
| `0039` | `backend/migrations/versions/0039_logging_feature.py` | `c84fab3d6009515e43d6336ae01c1ffb65cf213fd69ad1f814e9e44e52f25a6b` | 134 |
| `0040` | `backend/migrations/versions/0040_isf_invalidate_prime_contaminated.py` | `5073291bf040a70b3468981c4df1dac08e585d2d2eafc5df8590597db311560d` | 37 |

## Všechny deklarované sloupce

Tabulka zahrnuje 43 sloupcových deklarací: 39 v 5 nových tabulkách a 4 přidané do existujících tabulek. Je to stav původního zdroje těchto revizí; pozdější modely a změny mají vlastní výklad. `NULL` je povolené jen tam, kde zdroj deklaruje nullable; serverový default se liší od aplikačního defaultu a neprokazuje skutečné měření nebo síťové spojení.

| Revize | Tabulka / pole | Typ | Nullable | Server default | Vazba / význam |
|---|---|---|---|---|---|
| `0036` | `hba1c_readings.id` | `sa.Integer()` | `False` | `—` | autoincrement=True; PK |
| `0036` | `hba1c_readings.user_id` | `sa.Integer()` | `False` | `—` | FK users.id ON DELETE CASCADE |
| `0036` | `hba1c_readings.measured_at` | `sa.DateTime(timezone=True)` | `False` | `—` | Čas převzatý seedem; nejde o důkaz času skutečného měření |
| `0036` | `hba1c_readings.value` | `sa.Float()` | `False` | `—` | CHECK 3.0 ≤ value ≤ 20.0 |
| `0036` | `hba1c_readings.note` | `sa.String(500)` | `True` | `—` | Volitelný text |
| `0036` | `hba1c_readings.idempotency_key` | `sa.String(36)` | `False` | `—` | UNIQUE(user_id,idempotency_key) |
| `0036` | `hba1c_readings.is_deleted` | `sa.Boolean()` | `False` | `"false"` | Soft-delete marker, bez aplikační logiky |
| `0036` | `hba1c_readings.created_at` | `sa.DateTime(timezone=True)` | `False` | `sa.func.now()` | Serverový default |
| `0036` | `hba1c_readings.updated_at` | `sa.DateTime(timezone=True)` | `False` | `sa.func.now()` | Bez onupdate v této migraci |
| `0036` | `weight_readings.id` | `sa.Integer()` | `False` | `—` | autoincrement=True; PK |
| `0036` | `weight_readings.user_id` | `sa.Integer()` | `False` | `—` | FK users.id ON DELETE CASCADE |
| `0036` | `weight_readings.measured_at` | `sa.DateTime(timezone=True)` | `False` | `—` | Čas převzatý seedem; nejde o důkaz času skutečného měření |
| `0036` | `weight_readings.value` | `sa.Float()` | `False` | `—` | CHECK 20 ≤ value ≤ 300 |
| `0036` | `weight_readings.note` | `sa.String(500)` | `True` | `—` | Volitelný text |
| `0036` | `weight_readings.idempotency_key` | `sa.String(36)` | `False` | `—` | UNIQUE(user_id,idempotency_key) |
| `0036` | `weight_readings.is_deleted` | `sa.Boolean()` | `False` | `"false"` | Soft-delete marker, bez aplikační logiky |
| `0036` | `weight_readings.created_at` | `sa.DateTime(timezone=True)` | `False` | `sa.func.now()` | Serverový default |
| `0036` | `weight_readings.updated_at` | `sa.DateTime(timezone=True)` | `False` | `sa.func.now()` | Bez onupdate v této migraci |
| `0037` | `insulin_doses.is_prime` | `sa.Boolean()` | `False` | `"false"` | Nenastavuje zpětně pravý význam dávky |
| `0038` | `dexcom_connections.id` | `sa.Integer()` | `False` | `—` | primary_key=True;autoincrement=True |
| `0038` | `dexcom_connections.user_id` | `sa.Integer()` | `False` | `—` | FK users.id CASCADE; unique user index |
| `0038` | `dexcom_connections.enc_username` | `sa.Text()` | `False` | `—` | Pouze datový sloupec, žádné šifrování v těle |
| `0038` | `dexcom_connections.enc_password` | `sa.Text()` | `False` | `—` | Pouze datový sloupec, žádné heslo zde není |
| `0038` | `dexcom_connections.region` | `sa.String(length=10)` | `False` | `"ous"` | Výchozí zdrojový kód regionu |
| `0038` | `dexcom_connections.is_active` | `sa.Boolean()` | `False` | `"true"` | DBdefault není doklad úspěšného spojení |
| `0038` | `dexcom_connections.last_sync_at` | `sa.DateTime(timezone=True)` | `True` | `—` | NULL je povolené, čerstvý CGM bod neprokazuje |
| `0038` | `dexcom_connections.created_at` | `sa.DateTime(timezone=True)` | `False` | `sa.text("now()")` | Serverový default |
| `0038` | `dexcom_connections.updated_at` | `sa.DateTime(timezone=True)` | `False` | `sa.text("now()")` | Bez onupdate v této migraci |
| `0039` | `insulin_doses.bolus_suggestion_id` | `sa.Integer()` | `True` | `—` | FK bolus_suggestions.id ON DELETE SET NULL; neunikátní index |
| `0039` | `bolus_suggestions.outcome` | `postgresql.JSONB()` | `True` | `—` | Migrace neprovádí vyhodnocení výsledku |
| `0039` | `bolus_suggestions.outcome_evaluated_at` | `sa.DateTime(timezone=True)` | `True` | `—` | Migrace nedoplňuje čas vyhodnocení |
| `0039` | `user_app_settings.id` | `sa.Integer()` | `False` | `—` | primary_key=True;autoincrement=True |
| `0039` | `user_app_settings.user_id` | `sa.Integer()` | `False` | `—` | FK users.id CASCADE |
| `0039` | `user_app_settings.settings` | `postgresql.JSONB()` | `False` | `"{}"` | Unique index user_id; migrace nečte lokální nastavení |
| `0039` | `user_app_settings.created_at` | `sa.DateTime(timezone=True)` | `False` | `sa.text("now()")` | Serverový default |
| `0039` | `user_app_settings.updated_at` | `sa.DateTime(timezone=True)` | `False` | `sa.text("now()")` | Bez onupdate v této migraci |
| `0039` | `app_event_log.id` | `sa.Integer()` | `False` | `—` | primary_key=True;autoincrement=True |
| `0039` | `app_event_log.user_id` | `sa.Integer()` | `False` | `—` | FK users.id CASCADE |
| `0039` | `app_event_log.event_type` | `sa.String(length=60)` | `False` | `—` | Typ bez enumCHECK v této migraci |
| `0039` | `app_event_log.event_ts` | `sa.DateTime(timezone=True)` | `False` | `—` | Bez serverdefault |
| `0039` | `app_event_log.payload` | `postgresql.JSONB()` | `True` | `—` | Libovolný JSONB bez zdejší payloadvalidace |
| `0039` | `app_event_log.idempotency_key` | `sa.String(length=64)` | `False` | `—` | UNIQUE(user_id,idempotency_key) |
| `0039` | `app_event_log.created_at` | `sa.DateTime(timezone=True)` | `False` | `sa.text("now()")` | Serverový default |

## Constraints a indexy

Nové tabulky mají pět primárních klíčů. Šest cizích klíčů tvoří pět vazeb na `users.id` s `ON DELETE CASCADE` a vazba `insulin_doses.bolus_suggestion_id` na `bolus_suggestions.id` s `ON DELETE SET NULL`. Ta poslední neobsahuje složený vlastnický klíč; sama migrace tím nepotvrzuje tenantovou kontrolu pozdějších zapisovačů.

Dvě tabulky měření mají každá `UNIQUE(user_id,idempotency_key)` a `CHECK` hodnoty. `app_event_log` má třetí tabulkový `UNIQUE(user_id,idempotency_key)`. Mezi šesti explicitními indexy jsou dva unikátní na samotné `user_id` (Dexcom spojení a nastavení); ostatní indexují dvojice uživatel/čas měření či události a samostatnou vazbu dávky na návrh. Default `updated_at` v těchto deklaracích nezavádí automatické přepisování času při každé pozdější změně.

Projektové DB meze HbA1c 3–20 a hmotnosti 20–300 zde slouží popisu omezení schématu. Nejde o nově posouzené zdravotní cíle nebo obecné medicínské limity. Jejich překročení není v seed SELECT předem odfiltrováno.

## Jednotlivé funkce

<a id="symbol-6469b7d1a4b87c07"></a>

### `0036.upgrade() -> None`

**ID:** `SYMBOL-6469b7d1a4b87c07` · **Zdroj:** `backend/migrations/versions/0036_health_readings.py:21–86`

```python
def upgrade() -> None:
```

**Účel:** Vytvoří historii HbA1c a hmotnosti a přenese nenulovou profilovou cache.

**Vstupy:** Alembic kontext po 0035, existující users/user_profiles a schopnost cílové DB vyhodnotit použité typy/cast/ONCONFLICT. Bez formálních parametrů a bez předání konkrétních pacientských hodnot.

**Výstup:** Dvě tabulky po 9 sloupcích, jejich 2 indexy a 2 INSERT SELECT seed kroky; anotovaný návrat None, žádný počet vložených řádků.

**Postup a větve:** create_table hba1c→index; create_table weight→index; HbA1c INSERT s COALESCE(lab_hba1c_date::timestamptz,created_at); weight INSERT s updated_at. Jen nenulové hodnoty; key prefix+user_id, ONCONFLICT(user_id,idempotency_key)DO NOTHING.

**Vedlejší účinky při provedení:** Změna schématu a případné vložení historických cache řádků. Tyto časy jsou vybrané cache časy, nikoli nově změřená skutečnost.

**Chyby a meze:** Bez IF EXISTS, catch, retry a filtrování nových CHECK mezí. Opakovatelný konfliktový seed nečiní idempotentním celé CREATE. Nesplněné CHECK/NOT NULL/FK nebo chybějící oprávnění mohou skončit chybou. Výjimky databázového/migračního prostředí propagují bez vlastního catch; běh zde NOT_EXECUTED.

**Volající a návaznosti:** Alembic upgrade/downgrade v doslovném chain 0035–0040. Přijatý migrations/env.py a navazující modely jsou pouze matchingpin reuse; současná aplikační chování zůstávají ve vlastních referencích.

**Čas, pořadí a souběh:** Synchronní pořadí operací, žádný await/mutex nebo vlastní explicitní transakční wrapper. Celková atomicita a rollback závisejí na vnějším Alembic/DB prostředí, nejsou touto source-only recenzí potvrzeny.

**Příklad MIG36-40-01 (`NOT_EXECUTED`):** Profilová nenulová hodnota mimo deklarovaný CHECK se zde předem nefiltruje; ONCONFLICT není obecný převod takového řádku na úspěch.

<a id="symbol-79e798eaad30bb9d"></a>

### `0036.downgrade() -> None`

**ID:** `SYMBOL-79e798eaad30bb9d` · **Zdroj:** `backend/migrations/versions/0036_health_readings.py:89–93`

```python
def downgrade() -> None:
```

**Účel:** Odstraní obě tabulky měření z 0036.

**Vstupy:** Alembic kontext a existující schema objekty revize 0036.

**Výstup:** None; odstraněné 2 indexy a 2 tabulky.

**Postup a větve:** drop weight index→weight table→hba1c index→hba1c table.

**Vedlejší účinky při provedení:** Při provedení by zanikla jejich uložená měření; data se nevracejí do profilové cache.

**Chyby a meze:** Bez exportu, existence guardu, catch či obnovy obsahu. Pozdější závislosti musí řešit správné pořadí vnější migrace. Výjimky databázového/migračního prostředí propagují bez vlastního catch; běh zde NOT_EXECUTED.

**Volající a návaznosti:** Alembic upgrade/downgrade v doslovném chain 0035–0040. Přijatý migrations/env.py a navazující modely jsou pouze matchingpin reuse; současná aplikační chování zůstávají ve vlastních referencích.

**Čas, pořadí a souběh:** Synchronní pořadí operací, žádný await/mutex nebo vlastní explicitní transakční wrapper. Celková atomicita a rollback závisejí na vnějším Alembic/DB prostředí, nejsou touto source-only recenzí potvrzeny.

**Příklad MIG36-40-02 (`NOT_EXECUTED`):** Zdroj nejprve odstraňuje váhu a až potom HbA1c, bez kopírování obsahu.

<a id="symbol-1fadb443a411630e"></a>

### `0037.upgrade() -> None`

**ID:** `SYMBOL-1fadb443a411630e` · **Zdroj:** `backend/migrations/versions/0037_insulin_is_prime.py:25–29`

```python
def upgrade() -> None:
```

**Účel:** Přidá serverový marker průtoku pera.

**Vstupy:** Alembic po 0036 a existující insulin_doses.

**Výstup:** None; Boolean is_prime NOT NULL DEFAULT false.

**Postup a větve:** Jediné op.add_column.

**Vedlejší účinky při provedení:** Změna schématu/výchozího markeru; žádný dotaz na skutečný úmysl historických dávek a žádný nový filtr výpočtu.

**Chyby a meze:** DB false default není důkaz, že každá historická dávka byla terapeutická. Source komentáře o re-push/statistikách nejsou tělem této funkce. Výjimky databázového/migračního prostředí propagují bez vlastního catch; běh zde NOT_EXECUTED.

**Volající a návaznosti:** Alembic upgrade/downgrade v doslovném chain 0035–0040. Přijatý migrations/env.py a navazující modely jsou pouze matchingpin reuse; současná aplikační chování zůstávají ve vlastních referencích.

**Čas, pořadí a souběh:** Synchronní pořadí operací, žádný await/mutex nebo vlastní explicitní transakční wrapper. Celková atomicita a rollback závisejí na vnějším Alembic/DB prostředí, nejsou touto source-only recenzí potvrzeny.

**Příklad MIG36-40-03 (`NOT_EXECUTED`):** Zdroj pro nový sloupec deklaruje false; neodvozuje historické průtoky podle množství.

<a id="symbol-8c894f5c8ca3ad81"></a>

### `0037.downgrade() -> None`

**ID:** `SYMBOL-8c894f5c8ca3ad81` · **Zdroj:** `backend/migrations/versions/0037_insulin_is_prime.py:32–33`

```python
def downgrade() -> None:
```

**Účel:** Odstraní marker průtoku.

**Vstupy:** Alembic a sloupec insulin_doses.is_prime.

**Výstup:** None; sloupec odstraněn.

**Postup a větve:** Jediné drop_column.

**Vedlejší účinky při provedení:** Při provedení by zanikla uložená informace markeru; dávky se nepřepočítávají.

**Chyby a meze:** Bez obnovy hodnot nebo převodu do jiného pole; chybějící sloupec se neřeší. Výjimky databázového/migračního prostředí propagují bez vlastního catch; běh zde NOT_EXECUTED.

**Volající a návaznosti:** Alembic upgrade/downgrade v doslovném chain 0035–0040. Přijatý migrations/env.py a navazující modely jsou pouze matchingpin reuse; současná aplikační chování zůstávají ve vlastních referencích.

**Čas, pořadí a souběh:** Synchronní pořadí operací, žádný await/mutex nebo vlastní explicitní transakční wrapper. Celková atomicita a rollback závisejí na vnějším Alembic/DB prostředí, nejsou touto source-only recenzí potvrzeny.

**Příklad MIG36-40-04 (`NOT_EXECUTED`):** Odstranění markeru neobsahuje algoritmus změny hodnoty dávky.

<a id="symbol-85d1aa1c8d98a9e7"></a>

### `0038.upgrade() -> None`

**ID:** `SYMBOL-85d1aa1c8d98a9e7` · **Zdroj:** `backend/migrations/versions/0038_dexcom_connection.py:21–46`

```python
def upgrade() -> None:
```

**Účel:** Vytvoří tabulku serverové konfigurace spojení Dexcom.

**Vstupy:** Alembic po 0037 a existující users.id.

**Výstup:** None;9 sloupců a unique index user_id.

**Postup a větve:** create_table dexcom_connections; create_index ix_dexcom_connections_user_id unique=True.

**Vedlejší účinky při provedení:** Připraví úložiště a DB jedinečnost pro uživatele; neukládá přihlašovací údaje ani nestahuje bod.

**Chyby a meze:** Typ Text ve sloupcích enc_* sám nevolá šifrování; výchozí is_active = true není připojení. FK/unique neověřuje funkčnost služby. Žádný onupdate pro updated_at. Výjimky databázového/migračního prostředí propagují bez vlastního catch; běh zde NOT_EXECUTED.

**Volající a návaznosti:** Alembic upgrade/downgrade v doslovném chain 0035–0040. Přijatý migrations/env.py a navazující modely jsou pouze matchingpin reuse; současná aplikační chování zůstávají ve vlastních referencích.

**Čas, pořadí a souběh:** Synchronní pořadí operací, žádný await/mutex nebo vlastní explicitní transakční wrapper. Celková atomicita a rollback závisejí na vnějším Alembic/DB prostředí, nejsou touto source-only recenzí potvrzeny.

**Příklad MIG36-40-05 (`NOT_EXECUTED`):** Dva hypotetické záznamy se stejným user_id by odporovaly deklarovanému unikátnímu indexu; žádné takové záznamy se nevytvářely.

<a id="symbol-333cf6e4f0c0d708"></a>

### `0038.downgrade() -> None`

**ID:** `SYMBOL-333cf6e4f0c0d708` · **Zdroj:** `backend/migrations/versions/0038_dexcom_connection.py:49–51`

```python
def downgrade() -> None:
```

**Účel:** Odstraní úložiště spojení Dexcom.

**Vstupy:** Alembic a index/tabulka dexcom_connections.

**Výstup:** None; index a tabulka odstraněny.

**Postup a větve:** drop_index se zadaným table_name, potom drop_table.

**Vedlejší účinky při provedení:** Při provedení by zanikl uložený obsah této tabulky, nikoli providerový účet.

**Chyby a meze:** Není zde odhlášení, vzdálené odpojení, rušení polleru ani obnova dat. Výjimky databázového/migračního prostředí propagují bez vlastního catch; běh zde NOT_EXECUTED.

**Volající a návaznosti:** Alembic upgrade/downgrade v doslovném chain 0035–0040. Přijatý migrations/env.py a navazující modely jsou pouze matchingpin reuse; současná aplikační chování zůstávají ve vlastních referencích.

**Čas, pořadí a souběh:** Synchronní pořadí operací, žádný await/mutex nebo vlastní explicitní transakční wrapper. Celková atomicita a rollback závisejí na vnějším Alembic/DB prostředí, nejsou touto source-only recenzí potvrzeny.

**Příklad MIG36-40-06 (`NOT_EXECUTED`):** Nejprve se odstraní index a poté tabulka; žádné síťové volání neobsahuje.

<a id="symbol-19231ee6156893ea"></a>

### `0039.upgrade() -> None`

**ID:** `SYMBOL-19231ee6156893ea` · **Zdroj:** `backend/migrations/versions/0039_logging_feature.py:30–111`

```python
def upgrade() -> None:
```

**Účel:** Přidá původ schématu propojení dávky s návrhem, výsledku bolusu, nastavení a událostí.

**Vstupy:** Alembic po 0038 a existující insulin_doses,bolus_suggestions,users.

**Výstup:** None; 3 přidané sloupce a 2 nové tabulky s celkem 12 sloupci, jejich FK/unique/indexy.

**Postup a větve:** add bolus_suggestion_id→FK SET NULL→index; add outcome JSONB→outcome_evaluated_at; create user_app_settings→unikátní index uživatele; create app_event_log→user/timeindex.

**Vedlejší účinky při provedení:** Připraví strukturu; žádný log, lokální nastavení ani post-dose výsledek sám nevytváří.

**Chyby a meze:** bolusFK jen na id není složený ownercheck. JSONB nemá zde payloadschema. Výchozí {} ani uniqueuser nezajistí úplný mirror nastavení; komentář logovat všechno není garance skutečné telemetrie. Výjimky databázového/migračního prostředí propagují bez vlastního catch; běh zde NOT_EXECUTED.

**Volající a návaznosti:** Alembic upgrade/downgrade v doslovném chain 0035–0040. Přijatý migrations/env.py a navazující modely jsou pouze matchingpin reuse; současná aplikační chování zůstávají ve vlastních referencích.

**Čas, pořadí a souběh:** Synchronní pořadí operací, žádný await/mutex nebo vlastní explicitní transakční wrapper. Celková atomicita a rollback závisejí na vnějším Alembic/DB prostředí, nejsou touto source-only recenzí potvrzeny.

**Příklad MIG36-40-07 (`NOT_EXECUTED`):** Při smazání odkazovaného návrhu deklarované FK SET NULL zachovává dávku s hodnotou `NULL` v poli `bolus_suggestion_id`; migrace sama návrh nemaže.

<a id="symbol-b80681b18b0d895a"></a>

### `0039.downgrade() -> None`

**ID:** `SYMBOL-b80681b18b0d895a` · **Zdroj:** `backend/migrations/versions/0039_logging_feature.py:114–134`

```python
def downgrade() -> None:
```

**Účel:** Odstraní schema objekty vytvořené 0039 v opačném zapsaném pořadí.

**Vstupy:** Alembic a schéma po 0039.

**Výstup:** None; zrušené tabulky logu/nastavení a tři přidané sloupce s navazujícími indexy/FK.

**Postup a větve:** drop eventindex/table→settingsindex/table→outcometime→outcome→doseindex→doseFK→dosecolumn.

**Vedlejší účinky při provedení:** Při provedení by se odstranily příslušné uložené payloady/výsledky/nastavení a vazby.

**Chyby a meze:** Bez zálohy/exportu či obnovy. Komentář o testu návratu není jeho zdejší průchod. Výjimky databázového/migračního prostředí propagují bez vlastního catch; běh zde NOT_EXECUTED.

**Volající a návaznosti:** Alembic upgrade/downgrade v doslovném chain 0035–0040. Přijatý migrations/env.py a navazující modely jsou pouze matchingpin reuse; současná aplikační chování zůstávají ve vlastních referencích.

**Čas, pořadí a souběh:** Synchronní pořadí operací, žádný await/mutex nebo vlastní explicitní transakční wrapper. Celková atomicita a rollback závisejí na vnějším Alembic/DB prostředí, nejsou touto source-only recenzí potvrzeny.

**Příklad MIG36-40-08 (`NOT_EXECUTED`):** Přesné source pořadí odstraňuje FK před sloupcem dávky; uložené hodnoty žádná funkce nevrací.

<a id="symbol-2f33261a42a06967"></a>

### `0040.upgrade() -> None`

**ID:** `SYMBOL-2f33261a42a06967` · **Zdroj:** `backend/migrations/versions/0040_isf_invalidate_prime_contaminated.py:30–32`

```python
def upgrade() -> None:
```

**Účel:** Vyčistí celou tabulku uložených odhadů ISF.

**Vstupy:** Alembic po 0039 a existující isf_estimates.

**Výstup:** None; jediný DELETE FROM isf_estimates, bez vrácení počtu.

**Postup a větve:** op.execute s neomezeným DELETE bez WHERE.

**Vedlejší účinky při provedení:** Při provedení by smazal všechny řádky všech uživatelů, ne pouze prokázaně kontaminované odhady.

**Chyby a meze:** Žádný filtr/catch/backup/retry. Přepočet do 12 h a bezpečnost fallbacku jsou komentovaný záměr; nynější scheduler nebo klinická platnost se touto funkcí neprokazují. Výjimky databázového/migračního prostředí propagují bez vlastního catch; běh zde NOT_EXECUTED.

**Volající a návaznosti:** Alembic upgrade/downgrade v doslovném chain 0035–0040. Přijatý migrations/env.py a navazující modely jsou pouze matchingpin reuse; současná aplikační chování zůstávají ve vlastních referencích.

**Čas, pořadí a souběh:** Synchronní pořadí operací, žádný await/mutex nebo vlastní explicitní transakční wrapper. Celková atomicita a rollback závisejí na vnějším Alembic/DB prostředí, nejsou touto source-only recenzí potvrzeny.

**Příklad MIG36-40-09 (`NOT_EXECUTED`):** Hypotetické odhady dvou uživatelů nemají v příkazu rozlišující WHERE; nic se do DB neposlalo.

<a id="symbol-d3b28e2f58943727"></a>

### `0040.downgrade() -> None`

**ID:** `SYMBOL-d3b28e2f58943727` · **Zdroj:** `backend/migrations/versions/0040_isf_invalidate_prime_contaminated.py:35–37`

```python
def downgrade() -> None:
```

**Účel:** Poskytuje prázdný návratový krok po datovém vyčištění.

**Vstupy:** Bez formálních parametrů; Alembic by volal při návratu z 0040.

**Výstup:** Implicitní None, žádný SQL příkaz.

**Postup a větve:** Pouze pass.

**Vedlejší účinky při provedení:** Žádný vlastní zápis; předchozí DELETE se tím nevrátí.

**Chyby a meze:** Není zde rekonstrukce odhadů ani volání recalc; automatický přepočet v komentáři není vykonaná větev. Samotné pass nevolá databázový engine; chybu konkrétního SQL příkazu proto tato funkce neprodukuje. Selhání vnějšího migračního prostředí zůstává samostatným kontextem; běh zde NOT_EXECUTED.

**Volající a návaznosti:** Alembic upgrade/downgrade v doslovném chain 0035–0040. Přijatý migrations/env.py a navazující modely jsou pouze matchingpin reuse; současná aplikační chování zůstávají ve vlastních referencích.

**Čas, pořadí a souběh:** Synchronní pořadí operací, žádný await/mutex nebo vlastní explicitní transakční wrapper. Celková atomicita a rollback závisejí na vnějším Alembic/DB prostředí, nejsou touto source-only recenzí potvrzeny.

**Příklad MIG36-40-10 (`NOT_EXECUTED`):** Pro prázdnou funkci je očekávaný návrat None; žádná uložená hodnota se neobnovuje.

## Jak číst historické komentáře

Komentář 0037 o následném re-push,0038 o šifrování či polleru,0039 o zachycení všeho a 0040 o přepočtu do 12 hodin jsou tvrzení nebo záměr ve zdroji. Vlastní migrační těla sama neprovádějí tyto širší aplikační funkce. Přijaté aktuální modely se vážou přes své samostatné reference a shodné source piny; jejich starší QA se při této práci neopakovalo. Žádný prohlížeč, aplikace, SQL, DB, migrace ani test neběžel.
