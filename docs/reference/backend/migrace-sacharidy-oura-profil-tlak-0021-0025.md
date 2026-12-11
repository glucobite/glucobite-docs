# Reference migrací sacharidů, Oura, profilu a tlaku 0021–0025

[Technický tok](../../technika/migrace-sacharidu-oura-profilu-a-tlaku-0021-0025.md) · [Reference implementace](../README.md)

Všech deset původních raw funkcí má samostatnou kartu. Pole, importy, revizní metadata a knihovní callee nepřidávají nové vlastní funkce. Aplikace, SQL, DB, skutečné tokeny/klíče, migrace a testy **NOT_EXECUTED**.

## Primární otisky

| Soubor | Řádků | SHA-256 |
|---|---:|---|
| `backend/migrations/versions/0021_meals_carbs_grams_icr.py` | 29 | `4579dc6cb32a4ab53ea0428234860fa479959b1c91d508136acc33b909aacd08` |
| `backend/migrations/versions/0022_oura_tables.py` | 115 | `c7397c0b6835f1cabdb275d494a8681c4cf377609924fc2c97ba0334ba1b15b6` |
| `backend/migrations/versions/0023_eating_window_profile.py` | 24 | `69aad210fe6767e31c9cfafb19013c25155fa735e6cf5568417a78103f0b836d` |
| `backend/migrations/versions/0024_data_source_preferences.py` | 23 | `b262a0ffc473a142396bb2bd0a2dc514c7f4941b78f2be0e34175ce38dc2b116` |
| `backend/migrations/versions/0025_blood_pressure.py` | 41 | `8671e989c972b28749beee4a509552209653a897f0f24445ec9fbd574127bcd4` |

Celkem 232 řádků. Současné modely a writer výběry jsou podpůrný kontext, nikoli další samostatně popsané jednotky. Nezměněné celé dřívější čtení 0021 je převzaté s otiskem zdroje; další čtyři primární migrace byly nově přečteny celé.

<a id="symbol-1bb6010261f49bcb"></a>
## 0021 — upgrade

**ID:** `SYMBOL-1bb6010261f49bcb` · **Soubor:** `backend/migrations/versions/0021_meals_carbs_grams_icr.py` · **Rozsah:** 22–24 · **SHA-256:** `4579dc6cb32a4ab53ea0428234860fa479959b1c91d508136acc33b909aacd08`

```python
def upgrade() -> None:
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic poskytuje `op` kontext, cílové spojení nebo offline emitování a řetězec revizí. Není to argument s pacientskými údaji. Návrat je výslovně anotovaný `None`; normální konec nevrací měření ani stav účtu.

### Účel

Připraví dobrovolnou gramáž katalogového jídla a individuální ICR v profilu. Nevypočítá sacharidy ani osobní dávku.

### Vstupy a jejich význam

Bez formálních parametrů; Alembic op kontext po 0020 a existující meals a user_profiles. Pacientské hodnoty ani TDD se funkci nepředávají.

### Výstup

Anotovaný None; online dva nové nullable Float sloupce bez defaultů, offline může pouze emitovat DDL.

### Algoritmus a větve

Nejprve přidá meals.carbs_grams, pak user_profiles.icr. Oba nullable=True, bez server_default, CHECK, indexu nebo plnění starých hodnot.

### Možné účinky při volání

Online mění schéma, může získat DDL zámky; nepočítá žádný ICR fallback. Chybějící starší hodnoty se tímto kódem nepřevádějí na nulu.

### Chyby a meze

Žádný existence guard, catch/retry nebo fyziologický rozsah v DDL. Komentář 500/TDD je aplikační kontext, ne provedený výpočet v migraci. Null ICR není 0 g/U a nulová gramáž je jiná informace než absence.

### Skuteční volající a souvislosti

Alembic mezi 0020 a 0022. Dnešní MealService předává gramáž repository a při explicitní null v update zapisuje absenci; profilový writer dělá partial update. _get_user_icr čte profil a jen při splněných podmínkách může použít fallback z TDD. Není přímým callerem upgrade.

### Čas a souběh

Synchronní dva add_column ve zdrojovém pořadí; bez await, timeru, mutexu nebo idempotentního guardu. Zápis hodnot i jejich účinnost jsou práce následného writeru a revizní/transakční kontext zajišťuje okolí.

**Hranice důkazu:** zdrojově doloženo; app/import/SQL/DB/test **NOT_EXECUTED**. [Příklady](#neprovedene-priklady) jsou ruční očekávání, ne provedené testy.

<a id="symbol-636ca8043ae766b6"></a>
## 0021 — downgrade

**ID:** `SYMBOL-636ca8043ae766b6` · **Soubor:** `backend/migrations/versions/0021_meals_carbs_grams_icr.py` · **Rozsah:** 27–29 · **SHA-256:** `4579dc6cb32a4ab53ea0428234860fa479959b1c91d508136acc33b909aacd08`

```python
def downgrade() -> None:
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic poskytuje `op` kontext, cílové spojení nebo offline emitování a řetězec revizí. Není to argument s pacientskými údaji. Návrat je výslovně anotovaný `None`; normální konec nevrací měření ani stav účtu.

### Účel

Vrátí strukturální krok 0021 směrem dolů; data neobnovuje.

### Vstupy a jejich význam

Žádné formální parametry; Alembic op kontext v očekávaném stavu po návratu pozdějších revizí. Cílové objekty 0021 musí odpovídat zdroji.

### Výstup

Anotovaný None při normálním konci. Online mohou být odstraněny objekty; offline může vzniknout pouze DDL výstup. Žádné obnovené údaje v návratu.

### Algoritmus a větve

Nejdřív drop user_profiles.icr, potom meals.carbs_grams. Bez archivace, datového přenosu nebo existence guardu.

### Možné účinky při volání

Odstranit se mohou osobní ICR a katalogová gramáž; žádný export, odvození nebo zpětný seed zde není. Online DDL může získat zámky; aplikaci, síť, skutečné měření nebo účet neovládá.

### Chyby a meze

Při novém upgrade se hodnoty nevrátí; hlavičkový fallback nemůže rekonstruovat ručně zadaný ICR nebo neznámé sacharidy. Chybějící objekt nebo další závislost se propaguje bez místního catch; konkrétní rollback nebyl měřen.

### Skuteční volající a souvislosti

Alembic context.run_migrations při řízeném návratu přes 0021; běžný startup command.upgrade tuto downgrade funkci přímo nevolá. Aktuální model/writer nad odstraněným polem vyžaduje koordinovaný návrat aplikace.

### Čas a souběh

Synchronní přesné pořadí drop kroků podle zdroje, bez await, mutexu nebo retry. Transakční účinnost a koordinace spolupracujících startupů jsou vnější kontext, ne vlastní obnova dat.

**Hranice důkazu:** zdrojově doloženo; app/import/SQL/DB/test **NOT_EXECUTED**. [Příklady](#neprovedene-priklady) jsou ruční očekávání, ne provedené testy.

<a id="symbol-a013c9e0b1373b24"></a>
## 0022 — upgrade

**ID:** `SYMBOL-a013c9e0b1373b24` · **Soubor:** `backend/migrations/versions/0022_oura_tables.py` · **Rozsah:** 20–105 · **SHA-256:** `c7397c0b6835f1cabdb275d494a8681c4cf377609924fc2c97ba0334ba1b15b6`

```python
def upgrade() -> None:
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic poskytuje `op` kontext, cílové spojení nebo offline emitování a řetězec revizí. Není to argument s pacientskými údaji. Návrat je výslovně anotovaný `None`; normální konec nevrací měření ani stav účtu.

### Účel

Založí původní úložiště Oura pověření, denního spánku, připravenosti a jednotlivých tepů. Samotná migrace nepřipojí prsten ani nezíská data.

### Vstupy a jejich význam

Bez formálních parametrů; op kontext po 0021, users.id a nepřítomné čtyři cílové tabulky. Skutečné OAuth kódy/tokeny nebo soukromé konfigurace nejsou vstupem.

### Výstup

Anotovaný None; online čtyři tabulky o 9/20/17/5 sloupcích a tři výslovné indexy. Žádný token, měření nebo stav úspěšného OAuth v návratu.

### Algoritmus a větve

Pořadí: vytvoří oura_tokens; oura_daily_sleep a její index user/date; oura_daily_readiness a její index user/date; oura_heartrate a index user/timestamp. Každá má PK, FK users CASCADE a vlastní UNIQUE. Tokenový user_id je jedinečný, denní tabulky mají jedinečnost user/date a tepy user/timestamp.

### Možné účinky při volání

Online vytvoří schéma a DDL zámky; deklaruje budoucí referenční chování. Nešifruje tokeny, neprovádí OAuth, HTTP, sync nebo opravu historického skóre. Default bearer je insert literál, ne důkaz správného rozsahu oprávnění.

### Chyby a meze

Bez CHECK/enum/existence guard a catch. Nullable u token_type není předáno; místní SQLAlchemy 2.0.28 Column pro takový ne-PK sloupec defaultuje na true. JSONB neověřuje shape raw_json. Dnešní tokenový model má pozdější is_active a sleep model score_legacy_readiness. Původní schema není celé dnešní chování.

### Skuteční volající a souvislosti

Alembic mezi 0021 a 0023. Dnešní oura_auth_service.exchange_code ukládá zašifrované řetězce a get_valid_token kontroluje i aktivitu. _sync_sleep/_sync_daily_sleep/_sync_readiness/_sync_heartrate zapisují odpovídající modely; _sync_spo2 doplňuje sleep řádek. Tyto služby nejsou přímým voláním upgrade.

### Čas a souběh

Synchronní sedm DDL kroků bez await, lokálního zámku nebo retry. Unikátní klíče jsou podklad pro následné dedup/upsert větve, nikoli obecná idempotence dvou souběžných synců či opakovaného DDL. Migrace negarantuje periodu měření komentářem o 5 minutách.

**Hranice důkazu:** zdrojově doloženo; app/import/SQL/DB/test **NOT_EXECUTED**. [Příklady](#neprovedene-priklady) jsou ruční očekávání, ne provedené testy.

<a id="symbol-fccf52e57b7b8aaa"></a>
## 0022 — downgrade

**ID:** `SYMBOL-fccf52e57b7b8aaa` · **Soubor:** `backend/migrations/versions/0022_oura_tables.py` · **Rozsah:** 108–115 · **SHA-256:** `c7397c0b6835f1cabdb275d494a8681c4cf377609924fc2c97ba0334ba1b15b6`

```python
def downgrade() -> None:
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic poskytuje `op` kontext, cílové spojení nebo offline emitování a řetězec revizí. Není to argument s pacientskými údaji. Návrat je výslovně anotovaný `None`; normální konec nevrací měření ani stav účtu.

### Účel

Vrátí strukturální krok 0022 směrem dolů; data neobnovuje.

### Vstupy a jejich význam

Žádné formální parametry; Alembic op kontext v očekávaném stavu po návratu pozdějších revizí. Cílové objekty 0022 musí odpovídat zdroji.

### Výstup

Anotovaný None při normálním konci. Online mohou být odstraněny objekty; offline může vzniknout pouze DDL výstup. Žádné obnovené údaje v návratu.

### Algoritmus a větve

Drop index a tabulka heartrate; index a tabulka readiness; index a tabulka sleep; nakonec oura_tokens. Bez archivace, datového přenosu nebo existence guardu.

### Možné účinky při volání

Mohou zaniknout všechna pověření a uložené Oura řádky v těchto tabulkách. Online DDL může získat zámky; aplikaci, síť, skutečné měření nebo účet neovládá.

### Chyby a meze

Drop tokenové tabulky nevolá vzdálenou revokaci OAuth a nemaže účet u Oury. Nový upgrade nevrátí tokeny ani historická data; žádná garance úplného opětovného stažení. Chybějící objekt nebo další závislost se propaguje bez místního catch; konkrétní rollback nebyl měřen.

### Skuteční volající a souvislosti

Alembic context.run_migrations při řízeném návratu přes 0022; běžný startup command.upgrade tuto downgrade funkci přímo nevolá. Aktuální model/writer nad odstraněným polem vyžaduje koordinovaný návrat aplikace.

### Čas a souběh

Synchronní přesné pořadí drop kroků podle zdroje, bez await, mutexu nebo retry. Transakční účinnost a koordinace spolupracujících startupů jsou vnější kontext, ne vlastní obnova dat.

**Hranice důkazu:** zdrojově doloženo; app/import/SQL/DB/test **NOT_EXECUTED**. [Příklady](#neprovedene-priklady) jsou ruční očekávání, ne provedené testy.

<a id="symbol-e836b59a5541a090"></a>
## 0023 — upgrade

**ID:** `SYMBOL-e836b59a5541a090` · **Soubor:** `backend/migrations/versions/0023_eating_window_profile.py` · **Rozsah:** 17–19 · **SHA-256:** `69aad210fe6767e31c9cfafb19013c25155fa735e6cf5568417a78103f0b836d`

```python
def upgrade() -> None:
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic poskytuje `op` kontext, cílové spojení nebo offline emitování a řetězec revizí. Není to argument s pacientskými údaji. Návrat je výslovně anotovaný `None`; normální konec nevrací měření ani stav účtu.

### Účel

Založí volitelné začátkové a koncové hodiny stravovacího okna v profilu. Nenastavuje osobní stravovací režim.

### Vstupy a jejich význam

Bez formálních parametrů; Alembic op kontext po 0022 a existující user_profiles. Časové pásmo ani jídelní data nejsou argumenty.

### Výstup

Anotovaný None; online dva nullable Float sloupce bez defaultů, offline jen odpovídající DDL výstup.

### Algoritmus a větve

Add_column eating_window_start, potom eating_window_end; bez CHECK pro 0–24, pořadí, přechod přes půlnoc či návaznost na zónu. Žádný datový backfill.

### Možné účinky při volání

Online změní profilové schéma. Neuloží výchozí hodiny, nevytvoří připomínku, neposune jídla a nevyhodnotí přerušovaný půst.

### Chyby a meze

Žádný guard/catch. Float nevynucuje rozsah hodiny ani platnou dvojici. Dnešní API má meze 0–24. Report pro profilové okno vyžaduje oba konce a end > start; samostatný cíl posledního jídla však přijme jen 0 < end <= 24. Export uloženou nulu zachová, ale tento cíl z ní nevytvoří. Komentář modelu o fallbacku není univerzální současné pravidlo.

### Skuteční volající a souvislosti

Alembic mezi 0022 a 0024. Dnešní profile.update_profile zapisuje pole podle exclude_unset; report čte profilové okno pro vlastní interpretaci a konec pro cíl posledního jídla. To je oddělená aplikační logika.

### Čas a souběh

Synchronní dva add_column; bez await, timeru nebo časové konverze. Float hodina není SQL DateTime a sama nenese datum ani zónu. Účinnost po změně závisí na čtenáři, nikoli na běžícím plánovači této funkce.

**Hranice důkazu:** zdrojově doloženo; app/import/SQL/DB/test **NOT_EXECUTED**. [Příklady](#neprovedene-priklady) jsou ruční očekávání, ne provedené testy.

<a id="symbol-4844d6cd218ca395"></a>
## 0023 — downgrade

**ID:** `SYMBOL-4844d6cd218ca395` · **Soubor:** `backend/migrations/versions/0023_eating_window_profile.py` · **Rozsah:** 22–24 · **SHA-256:** `69aad210fe6767e31c9cfafb19013c25155fa735e6cf5568417a78103f0b836d`

```python
def downgrade() -> None:
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic poskytuje `op` kontext, cílové spojení nebo offline emitování a řetězec revizí. Není to argument s pacientskými údaji. Návrat je výslovně anotovaný `None`; normální konec nevrací měření ani stav účtu.

### Účel

Vrátí strukturální krok 0023 směrem dolů; data neobnovuje.

### Vstupy a jejich význam

Žádné formální parametry; Alembic op kontext v očekávaném stavu po návratu pozdějších revizí. Cílové objekty 0023 musí odpovídat zdroji.

### Výstup

Anotovaný None při normálním konci. Online mohou být odstraněny objekty; offline může vzniknout pouze DDL výstup. Žádné obnovené údaje v návratu.

### Algoritmus a větve

Nejdřív drop eating_window_end, potom eating_window_start z user_profiles. Bez archivace, datového přenosu nebo existence guardu.

### Možné účinky při volání

Mohou se ztratit oba konce osobního okna. Online DDL může získat zámky; aplikaci, síť, skutečné měření nebo účet neovládá.

### Chyby a meze

Znovu přidané nullable sloupce nevrátí původní hodnoty; aplikace musí být sladěná s odpovídající verzí schématu. Chybějící objekt nebo další závislost se propaguje bez místního catch; konkrétní rollback nebyl měřen.

### Skuteční volající a souvislosti

Alembic context.run_migrations při řízeném návratu přes 0023; běžný startup command.upgrade tuto downgrade funkci přímo nevolá. Aktuální model/writer nad odstraněným polem vyžaduje koordinovaný návrat aplikace.

### Čas a souběh

Synchronní přesné pořadí drop kroků podle zdroje, bez await, mutexu nebo retry. Transakční účinnost a koordinace spolupracujících startupů jsou vnější kontext, ne vlastní obnova dat.

**Hranice důkazu:** zdrojově doloženo; app/import/SQL/DB/test **NOT_EXECUTED**. [Příklady](#neprovedene-priklady) jsou ruční očekávání, ne provedené testy.

<a id="symbol-2abd5a66c5c31c38"></a>
## 0024 — upgrade

**ID:** `SYMBOL-2abd5a66c5c31c38` · **Soubor:** `backend/migrations/versions/0024_data_source_preferences.py` · **Rozsah:** 17–19 · **SHA-256:** `b262a0ffc473a142396bb2bd0a2dc514c7f4941b78f2be0e34175ce38dc2b116`

```python
def upgrade() -> None:
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic poskytuje `op` kontext, cílové spojení nebo offline emitování a řetězec revizí. Není to argument s pacientskými údaji. Návrat je výslovně anotovaný `None`; normální konec nevrací měření ani stav účtu.

### Účel

Přidá sdílené JSONB úložiště preferencí zdrojů v profilu. Nevolí skutečně dostupný senzor ani zařízení.

### Vstupy a jejich význam

Bez formálních parametrů; op kontext po 0023 a user_profiles. Žádná konkrétní mapa uživatele, token nebo aktivní prostředí se nečte.

### Výstup

Anotovaný None; online nullable JSONB s deklarovaným server_default {}, offline může vzniknout pouze SQL. Nevrací vybraný zdroj.

### Algoritmus a větve

Jediné add_column data_source_preferences JSONB, nullable=True, server_default="{}". Žádné CHECK shape či známých klíčů, SQL UPDATE nebo migrace aplikační preference v Pythonu.

### Možné účinky při volání

Online mění schéma s DEFAULT, ne neutrální sloupec bez výchozí hodnoty. Výchozí výraz se může promítnout do hodnot existujících řádků podle použité DB; konkrétní obsah instance se zde nečetl. Pozdější insert bez hodnoty má tento default; explicitní SQL NULL je odlišný.

### Chyby a meze

Žádný guard/catch. Nullable/default/JSON tvar jsou různé osy: {} není totéž co SQL NULL nebo neplatný dokument. API payload null mapuje na vyčištění mapy v aplikačním objektu; jeho fyzická reprezentace v SQLAlchemy JSONB se nesmí automaticky zaměnit za explicitní SQL NULL.

### Skuteční volající a souvislosti

Alembic mezi 0023 a 0025. Dnešní profilový writer provádí mělký merge s validací zvláštních CGM/ISF podklíčů. wearable_source_priority čte ploché volby, cgm_source_priority vnořený cgm objekt. Preference je výběrové pravidlo čtenáře, ne získání zdrojových dat.

### Čas a souběh

Synchronní jediné add_column bez await nebo vlastního mutexu. Ochrana před ztrátou cizích mapových klíčů je v dnešním writeru, ne v migraci. Serverový default se netýká každé následné aktualizace objektu.

**Hranice důkazu:** zdrojově doloženo; app/import/SQL/DB/test **NOT_EXECUTED**. [Příklady](#neprovedene-priklady) jsou ruční očekávání, ne provedené testy.

<a id="symbol-d18999fc57e66227"></a>
## 0024 — downgrade

**ID:** `SYMBOL-d18999fc57e66227` · **Soubor:** `backend/migrations/versions/0024_data_source_preferences.py` · **Rozsah:** 22–23 · **SHA-256:** `b262a0ffc473a142396bb2bd0a2dc514c7f4941b78f2be0e34175ce38dc2b116`

```python
def downgrade() -> None:
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic poskytuje `op` kontext, cílové spojení nebo offline emitování a řetězec revizí. Není to argument s pacientskými údaji. Návrat je výslovně anotovaný `None`; normální konec nevrací měření ani stav účtu.

### Účel

Vrátí strukturální krok 0024 směrem dolů; data neobnovuje.

### Vstupy a jejich význam

Žádné formální parametry; Alembic op kontext v očekávaném stavu po návratu pozdějších revizí. Cílové objekty 0024 musí odpovídat zdroji.

### Výstup

Anotovaný None při normálním konci. Online mohou být odstraněny objekty; offline může vzniknout pouze DDL výstup. Žádné obnovené údaje v návratu.

### Algoritmus a větve

Jediné drop_column user_profiles.data_source_preferences. Bez archivace, datového přenosu nebo existence guardu.

### Možné účinky při volání

Může zaniknout celá sdílená mapa včetně pozdějších CGM/ISF podklíčů, pokud zůstaly v poli. Online DDL může získat zámky; aplikaci, síť, skutečné měření nebo účet neovládá.

### Chyby a meze

Nevybírá jiný zdroj ani nesynchronizuje zařízení; další čtenář může přejít na vlastní fallback. Nové {} není obnova původní mapy. Chybějící objekt nebo další závislost se propaguje bez místního catch; konkrétní rollback nebyl měřen.

### Skuteční volající a souvislosti

Alembic context.run_migrations při řízeném návratu přes 0024; běžný startup command.upgrade tuto downgrade funkci přímo nevolá. Aktuální model/writer nad odstraněným polem vyžaduje koordinovaný návrat aplikace.

### Čas a souběh

Synchronní přesné pořadí drop kroků podle zdroje, bez await, mutexu nebo retry. Transakční účinnost a koordinace spolupracujících startupů jsou vnější kontext, ne vlastní obnova dat.

**Hranice důkazu:** zdrojově doloženo; app/import/SQL/DB/test **NOT_EXECUTED**. [Příklady](#neprovedene-priklady) jsou ruční očekávání, ne provedené testy.

<a id="symbol-3c6f429bb15db775"></a>
## 0025 — upgrade

**ID:** `SYMBOL-3c6f429bb15db775` · **Soubor:** `backend/migrations/versions/0025_blood_pressure.py` · **Rozsah:** 16–36 · **SHA-256:** `8671e989c972b28749beee4a509552209653a897f0f24445ec9fbd574127bcd4`

```python
def upgrade() -> None:
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic poskytuje `op` kontext, cílové spojení nebo offline emitování a řetězec revizí. Není to argument s pacientskými údaji. Návrat je výslovně anotovaný `None`; normální konec nevrací měření ani stav účtu.

### Účel

Založí původní tabulku ručně zadávaného krevního tlaku. Sama tlak neměří, neklasifikuje a nedoporučuje léčbu.

### Vstupy a jejich význam

Bez formálních parametrů; op kontext po 0024, users.id a vhodný stav cílového schématu. Hodnoty systoly/diastoly ani idempotency klíče se nepředávají.

### Výstup

Anotovaný None; online blood_pressure_readings se 13 sloupci, PK/FK/UNIQUE a časovým indexem. Žádná nová hodnota tlaku nebo úspěšný sync v návratu.

### Algoritmus a větve

Create_table s povinným časem,systolic,diastolic,idempotency_key a dalšími metadaty. PK id má explicitní autoincrement; FK users CASCADE; UNIQUE user_id,idempotency_key. Is_deleted má server_default false bez explicitního nullable; Column kontrakt jej zde nechává nullable. Potom index user_id,timestamp.

### Možné účinky při volání

Online vytvoří schéma a může získat DDL zámky. Neprovádí zápis měření, soft delete, synchronizaci nebo kontrolu páru tlaků. now() je insert default, ne automatický on-update trigger v tomto modulu.

### Chyby a meze

Bez CHECK systolic>diastolic nebo fyziologických mezí. Dnešní API ověřuje nový/výsledný pár zvlášť a filtruje is_deleted==false. Nullable původního DDL není totéž co dnešní typová anotace modelu; skutečné celé schéma instance se zde neověřuje. Unique klíč sám neobslouží každý select-then-insert souběh.

### Skuteční volající a souvislosti

Alembic mezi 0024 a 0026. Dnešní blood_pressure.create_bp vrací při nalezené stejné dvojici původní řádek, update_bp ověří výsledný tlak před změnou a delete_bp nastaví soft-delete/čas. Model má pozdější ChangeSeqMixin a sync indexy mimo 0025.

### Čas a souběh

Synchronní create_table→create_index bez await, vlastního timeru/mutexu/retry. Zámky a transakce řídí okolí. Současný writer mění updated_at explicitně, model má pozdější onupdate; původní server_default now() sám opakované změny nečasuje.

**Hranice důkazu:** zdrojově doloženo; app/import/SQL/DB/test **NOT_EXECUTED**. [Příklady](#neprovedene-priklady) jsou ruční očekávání, ne provedené testy.

<a id="symbol-2c6612aed9b0d475"></a>
## 0025 — downgrade

**ID:** `SYMBOL-2c6612aed9b0d475` · **Soubor:** `backend/migrations/versions/0025_blood_pressure.py` · **Rozsah:** 39–41 · **SHA-256:** `8671e989c972b28749beee4a509552209653a897f0f24445ec9fbd574127bcd4`

```python
def downgrade() -> None:
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic poskytuje `op` kontext, cílové spojení nebo offline emitování a řetězec revizí. Není to argument s pacientskými údaji. Návrat je výslovně anotovaný `None`; normální konec nevrací měření ani stav účtu.

### Účel

Vrátí strukturální krok 0025 směrem dolů; data neobnovuje.

### Vstupy a jejich význam

Žádné formální parametry; Alembic op kontext v očekávaném stavu po návratu pozdějších revizí. Cílové objekty 0025 musí odpovídat zdroji.

### Výstup

Anotovaný None při normálním konci. Online mohou být odstraněny objekty; offline může vzniknout pouze DDL výstup. Žádné obnovené údaje v návratu.

### Algoritmus a větve

Nejdřív drop ix_bp_user_ts s table_name, potom drop blood_pressure_readings. Bez archivace, datového přenosu nebo existence guardu.

### Možné účinky při volání

Může zaniknout historie tlaku včetně logicky smazaných řádků a idempotency identit. Online DDL může získat zámky; aplikaci, síť, skutečné měření nebo účet neovládá.

### Chyby a meze

Nejde o běžný soft delete v API; znovu vytvořená tabulka nemá původní měření. Novější sync závislosti je třeba nejprve řádně vrátit v řetězci. Chybějící objekt nebo další závislost se propaguje bez místního catch; konkrétní rollback nebyl měřen.

### Skuteční volající a souvislosti

Alembic context.run_migrations při řízeném návratu přes 0025; běžný startup command.upgrade tuto downgrade funkci přímo nevolá. Aktuální model/writer nad odstraněným polem vyžaduje koordinovaný návrat aplikace.

### Čas a souběh

Synchronní přesné pořadí drop kroků podle zdroje, bez await, mutexu nebo retry. Transakční účinnost a koordinace spolupracujících startupů jsou vnější kontext, ne vlastní obnova dat.

**Hranice důkazu:** zdrojově doloženo; app/import/SQL/DB/test **NOT_EXECUTED**. [Příklady](#neprovedene-priklady) jsou ruční očekávání, ne provedené testy.

## Úplný katalog 69 sloupců

Všech 69 deklarací je v upgrade větvích. Zadané `nullable` je oddělené od vynechaného argumentu. Dva ne-PK sloupce s defaultem mají nullable odvozené z připnutého místního Column kontraktu. PK/autoincrement nejsou server_default. Typ JSONB nevaliduje shape nebo serializer reprezentaci aplikačního None. Jednotka, kterou původní DDL ani přečtený writer výslovně nedokládají, zůstává označená jako neurčená, bez odhadu.

### 0021 — meals

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádek |
|---|---|---|---|
| `carbs_grams` / `Float` | povoleno / `žádný` | Volitelné sacharidy na výchozí katalogovou porci podle současného modelu; NULL neznámé, 0 známá nula. Jednotka: g na výchozí porci. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 23 |

### 0021 — user_profiles

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádek |
|---|---|---|---|
| `icr` / `Float` | povoleno / `žádný` | Individuální poměr sacharidy/inzulin; DDL nepočítá fallback a nevynucuje kladnost. Jednotka: g/U v aplikačním kontextu. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 24 |

### 0022 — oura_tokens

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádek |
|---|---|---|---|
| `id` / `Integer` | zakázáno / `žádný` | Identita řádku pověření; explicitní autoincrement je oddělený od server_default. Jednotka: ID. SQL NULL není podle deklarace povolen. Serverový default zde není. Explicitní autoincrement=True; ne server_default. | 24 |
| `user_id` / `Integer` | zakázáno / `žádný` | Vlastník; FK users CASCADE a UNIQUE zajišťuje nejvýš jeden řádek na uživatele. Jednotka: ID. SQL NULL není podle deklarace povolen. Serverový default zde není. | 25 |
| `access_token` / `Text` | zakázáno / `žádný` | Úložiště access credential; dnešní auth writer před zápisem šifruje Fernet. Samotný Text nic nešifruje. Jednotka: neprůhledný řetězec. SQL NULL není podle deklarace povolen. Serverový default zde není. | 26 |
| `refresh_token` / `Text` | zakázáno / `žádný` | Úložiště refresh credential; dnešní writer ukládá šifrovaný řetězec, nikoli instrukci obnovovat bez autentizace. Jednotka: neprůhledný řetězec. SQL NULL není podle deklarace povolen. Serverový default zde není. | 27 |
| `token_type` / `String(50)` | povoleno (argument neuveden; Column kontrakt) / `bearer (literal)` | Typ tokenu; nullable argument není předán, proto ne-PK Column defaultuje na nullable. Bearer default nepotvrzuje stav přihlášení. Jednotka: text typu pověření. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default se týká vynechané hodnoty; explicitní SQL NULL je jiný vstup. | 28 |
| `expires_at` / `DateTime(timezone=True)` | zakázáno / `žádný` | Expirace dodaná dnešním auth writerem z odpovědi; DDL nemá TTL nebo default. Jednotka: časový okamžik. SQL NULL není podle deklarace povolen. Serverový default zde není. | 29 |
| `scopes` / `Text` | povoleno / `žádný` | Text oprávnění dodaný providerem; nemá DDL enum nebo parser scope. Jednotka: text oprávnění. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 30 |
| `created_at` / `DateTime(timezone=True)` | zakázáno / `now() (SQL expression)` | Insert čas vzniku řádku; skutečný OAuth probíhá jinde. Jednotka: časový okamžik. SQL NULL není podle deklarace povolen. Serverový default se týká vynechané hodnoty; explicitní SQL NULL je jiný vstup. | 31 |
| `updated_at` / `DateTime(timezone=True)` | zakázáno / `now() (SQL expression)` | Insert počáteční čas; dnešní auth writer jej při změně nastavuje explicitně. Jednotka: časový okamžik. SQL NULL není podle deklarace povolen. Serverový default se týká vynechané hodnoty; explicitní SQL NULL je jiný vstup. | 32 |

### 0022 — oura_daily_sleep

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádek |
|---|---|---|---|
| `id` / `Integer` | zakázáno / `žádný` | Identita denního spánkového řádku s explicitním autoincrement. Jednotka: ID. SQL NULL není podle deklarace povolen. Serverový default zde není. Explicitní autoincrement=True; ne server_default. | 41 |
| `user_id` / `Integer` | zakázáno / `žádný` | Vlastník, FK users CASCADE. Jednotka: ID. SQL NULL není podle deklarace povolen. Serverový default zde není. | 42 |
| `date` / `Date` | zakázáno / `žádný` | Providerový den; spolu s uživatelem jedinečný, není timestamp začátku spánku. Jednotka: kalendářní den. SQL NULL není podle deklarace povolen. Serverový default zde není. | 43 |
| `oura_id` / `String(100)` | povoleno / `žádný` | Identita zvoleného providerového spánkového záznamu. Jednotka: textové provider ID. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 44 |
| `score` / `Integer` | povoleno / `žádný` | Dnes skóre spánku z daily_sleep; historické readiness číslo může vyžadovat samostatnou doloženou opravu. Samotná 0022 jej nenaplní. Jednotka: skóre poskytovatele. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 45 |
| `total_sleep_seconds` / `Integer` | povoleno / `žádný` | Celková délka spánku z vybrané session. Jednotka: s. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 46 |
| `deep_sleep_seconds` / `Integer` | povoleno / `žádný` | Délka hlubokého spánku z providerového pole. Jednotka: s. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 47 |
| `rem_sleep_seconds` / `Integer` | povoleno / `žádný` | Délka REM fáze. Jednotka: s. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 48 |
| `light_sleep_seconds` / `Integer` | povoleno / `žádný` | Délka lehkého spánku. Jednotka: s. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 49 |
| `awake_seconds` / `Integer` | povoleno / `žádný` | Doba bdění ve spánkovém záznamu, ne celodenní bdění. Jednotka: s. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 50 |
| `bedtime_start` / `DateTime(timezone=True)` | povoleno / `žádný` | Začátek vybrané session. Jednotka: časový okamžik. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 51 |
| `bedtime_end` / `DateTime(timezone=True)` | povoleno / `žádný` | Konec vybrané session; DDL neověřuje pořadí. Jednotka: časový okamžik. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 52 |
| `average_heart_rate` / `Float` | povoleno / `žádný` | Průměrný tep ve vybrané session z API. Jednotka: tep/min v doméně zdroje. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 53 |
| `lowest_heart_rate` / `Integer` | povoleno / `žádný` | Nejnižší tep ve vybrané session. Jednotka: tep/min v doméně zdroje. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 54 |
| `average_hrv` / `Float` | povoleno / `žádný` | Hodnota average_hrv od poskytovatele, bez převodu v přečteném writeru. Jednotka: zdrojová hodnota HRV; DDL jednotku neurčuje. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 55 |
| `temperature_deviation` / `Float` | povoleno / `žádný` | Odchylka z readiness podklíče sleep odpovědi; není absolutní měřená tělesná teplota. Jednotka: zdrojová odchylka; DDL jednotku neurčuje. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 56 |
| `temperature_trend_deviation` / `Float` | povoleno / `žádný` | Trendová teplotní odchylka z odpovědi; nikoli absolutní teplota. Jednotka: zdrojová odchylka; DDL jednotku neurčuje. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 57 |
| `spo2_average` / `Float` | povoleno / `žádný` | Dnešní samostatný SpO2 sync doplňuje existující sleep řádek, pokud jej najde. Jednotka: % podle zdrojového spo2_percentage. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 58 |
| `raw_json` / `JSONB` | povoleno / `žádný` | Surový providerový dokument; není DDL validace jeho shape a může obsahovat osobní data. Jednotka: JSON. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 59 |
| `created_at` / `DateTime(timezone=True)` | zakázáno / `now() (SQL expression)` | Čas založení při vynechané hodnotě; není den ani začátek spánku. Jednotka: časový okamžik. SQL NULL není podle deklarace povolen. Serverový default se týká vynechané hodnoty; explicitní SQL NULL je jiný vstup. | 60 |

### 0022 — oura_daily_readiness

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádek |
|---|---|---|---|
| `id` / `Integer` | zakázáno / `žádný` | Identita readiness řádku s explicitním autoincrement. Jednotka: ID. SQL NULL není podle deklarace povolen. Serverový default zde není. Explicitní autoincrement=True; ne server_default. | 70 |
| `user_id` / `Integer` | zakázáno / `žádný` | Vlastník, FK users CASCADE. Jednotka: ID. SQL NULL není podle deklarace povolen. Serverový default zde není. | 71 |
| `date` / `Date` | zakázáno / `žádný` | Den připravenosti; UNIQUE spolu s user_id. Jednotka: kalendářní den. SQL NULL není podle deklarace povolen. Serverový default zde není. | 72 |
| `oura_id` / `String(100)` | povoleno / `žádný` | Providerová identita denní připravenosti. Jednotka: textové provider ID. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 73 |
| `score` / `Integer` | povoleno / `žádný` | Celkové skóre připravenosti, ne skóre spánku. Jednotka: skóre poskytovatele. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 74 |
| `temperature_deviation` / `Float` | povoleno / `žádný` | Top-level odchylka teploty readiness odpovědi. Jednotka: zdrojová odchylka; DDL jednotku neurčuje. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 75 |
| `temperature_trend_deviation` / `Float` | povoleno / `žádný` | Top-level trendová odchylka teploty. Jednotka: zdrojová odchylka; DDL jednotku neurčuje. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 76 |
| `activity_balance` / `Float` | povoleno / `žádný` | Číslo z contributors.activity_balance; dílčí podklad skóre, nikoli doba pohybu. Jednotka: zdrojové contributor skóre. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 77 |
| `body_temperature` / `Float` | povoleno / `žádný` | Číslo z contributors.body_temperature; není automaticky měřená absolutní teplota. Jednotka: zdrojové contributor skóre. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 78 |
| `hrv_balance` / `Float` | povoleno / `žádný` | Číslo z contributors.hrv_balance; není average_hrv ve sleep tabulce. Jednotka: zdrojové contributor skóre. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 79 |
| `previous_day_activity` / `Float` | povoleno / `žádný` | Číslo z contributors.previous_day_activity. Jednotka: zdrojové contributor skóre. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 80 |
| `previous_night` / `Float` | povoleno / `žádný` | Číslo z contributors.previous_night. Jednotka: zdrojové contributor skóre. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 81 |
| `recovery_index` / `Float` | povoleno / `žádný` | Číslo z contributors.recovery_index, nikoli migrační index databáze. Jednotka: zdrojové contributor skóre. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 82 |
| `resting_heart_rate` / `Float` | povoleno / `žádný` | Číslo z contributors.resting_heart_rate; není zde přímo uložený klidový tep v bpm. Jednotka: zdrojové contributor skóre. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 83 |
| `sleep_balance` / `Float` | povoleno / `žádný` | Číslo z contributors.sleep_balance. Jednotka: zdrojové contributor skóre. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 84 |
| `raw_json` / `JSONB` | povoleno / `žádný` | Surový readiness dokument, bez DDL shape validace. Jednotka: JSON. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 85 |
| `created_at` / `DateTime(timezone=True)` | zakázáno / `now() (SQL expression)` | Čas založení řádku při vynechané hodnotě. Jednotka: časový okamžik. SQL NULL není podle deklarace povolen. Serverový default se týká vynechané hodnoty; explicitní SQL NULL je jiný vstup. | 86 |

### 0022 — oura_heartrate

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádek |
|---|---|---|---|
| `id` / `Integer` | zakázáno / `žádný` | Identita tepového řádku s explicitním autoincrement. Jednotka: ID. SQL NULL není podle deklarace povolen. Serverový default zde není. Explicitní autoincrement=True; ne server_default. | 96 |
| `user_id` / `Integer` | zakázáno / `žádný` | Vlastník, FK users CASCADE. Jednotka: ID. SQL NULL není podle deklarace povolen. Serverový default zde není. | 97 |
| `timestamp` / `DateTime(timezone=True)` | zakázáno / `žádný` | Providerový čas; jedinečnost user_id,timestamp neudává garantovanou kadenci. Jednotka: časový okamžik. SQL NULL není podle deklarace povolen. Serverový default zde není. | 98 |
| `bpm` / `Integer` | zakázáno / `žádný` | Zdrojový tep; DDL nemá kladnost nebo rozsah, dnešní writer přeskočí falsy 0. Jednotka: tep/min. SQL NULL není podle deklarace povolen. Serverový default zde není. | 99 |
| `source` / `String(50)` | povoleno / `žádný` | Text zdroje z API; bez defaultu nebo enum v migraci. Jednotka: zdrojový štítek. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 100 |

### 0023 — user_profiles

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádek |
|---|---|---|---|
| `eating_window_start` / `Float` | povoleno / `žádný` | Začátek osobního okna jako desetinná hodina; DDL nevkládá 6:00 ani časovou zónu. Jednotka: h dne. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 18 |
| `eating_window_end` / `Float` | povoleno / `žádný` | Konec osobního okna jako uložená hodina. Export zachová i 0, ale samostatný cíl posledního jídla v reportu vyžaduje 0 < end <= 24; chybění ani nula jej nevytvoří. Jednotka: h dne. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 19 |

### 0024 — user_profiles

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádek |
|---|---|---|---|
| `data_source_preferences` / `JSONB` | povoleno / `{} (literal)` | Sdílená mapa čtenářských preferencí; ploché wearable klíče a zvláštní podklíče mají dnešní aplikační validaci, nikoli DDL CHECK. Jednotka: JSON. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default se týká vynechané hodnoty; explicitní SQL NULL je jiný vstup. | 19 |

### 0025 — blood_pressure_readings

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádek |
|---|---|---|---|
| `id` / `Integer` | zakázáno / `žádný` | Identita měření s explicitním autoincrement a samostatnou PK. Jednotka: ID. SQL NULL není podle deklarace povolen. Serverový default zde není. Explicitní autoincrement=True; ne server_default. | 19 |
| `user_id` / `Integer` | zakázáno / `žádný` | Vlastník; FK users CASCADE. Jednotka: ID. SQL NULL není podle deklarace povolen. Serverový default zde není. | 20 |
| `timestamp` / `DateTime(timezone=True)` | zakázáno / `žádný` | Čas měření z requestu, nikoli čas vytvoření řádku. Jednotka: časový okamžik. SQL NULL není podle deklarace povolen. Serverový default zde není. | 21 |
| `systolic` / `Integer` | zakázáno / `žádný` | Systolická hodnota; rozsah a vztah k diastole ověřuje dnešní API, ne toto DDL. Jednotka: mmHg v doméně tlaku. SQL NULL není podle deklarace povolen. Serverový default zde není. | 22 |
| `diastolic` / `Integer` | zakázáno / `žádný` | Diastolická hodnota; DDL nevyžaduje nižší hodnotu než systolic. Jednotka: mmHg v doméně tlaku. SQL NULL není podle deklarace povolen. Serverový default zde není. | 23 |
| `pulse` / `Integer` | povoleno / `žádný` | Volitelný tep připojený k měření tlaku. Jednotka: tep/min. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 24 |
| `arm` / `String(10)` | povoleno / `žádný` | Zadaný popisek paže; žádný enum v DDL. Jednotka: text. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 25 |
| `position` / `String(20)` | povoleno / `žádný` | Zadaný popisek polohy. Jednotka: text. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 26 |
| `note` / `String(500)` | povoleno / `žádný` | Poznámka jako textové pole; deklarace sama nešifruje nebo nevaliduje její obsah. Jednotka: text. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default zde není. | 27 |
| `idempotency_key` / `String(36)` | zakázáno / `žádný` | Klientská identita záznamu; UNIQUE jen spolu s uživatelem. Jednotka: neprůhledný klíč. SQL NULL není podle deklarace povolen. Serverový default zde není. | 28 |
| `is_deleted` / `Boolean` | povoleno (argument neuveden; Column kontrakt) / `false (literal)` | Původní Column vynechává nullable; server_default false proto není NOT NULL. Dnešní modelová anotace není důkaz původního DDL. Jednotka: boolean. SQL NULL je povolená absence, ne naměřená nula nebo false. Serverový default se týká vynechané hodnoty; explicitní SQL NULL je jiný vstup. | 29 |
| `created_at` / `DateTime(timezone=True)` | zakázáno / `now() (SQL expression)` | Čas vytvoření řádku při vynechané hodnotě. Jednotka: časový okamžik. SQL NULL není podle deklarace povolen. Serverový default se týká vynechané hodnoty; explicitní SQL NULL je jiný vstup. | 30 |
| `updated_at` / `DateTime(timezone=True)` | zakázáno / `now() (SQL expression)` | Insert výchozí čas; dnešní writer/model časují změny zvlášť. Jednotka: časový okamžik. SQL NULL není podle deklarace povolen. Serverový default se týká vynechané hodnoty; explicitní SQL NULL je jiný vstup. | 31 |

## Constraints a indexy: 19 deklarací

Pět PK, pět FK, pět UNIQUE constraintů a čtyři výslovné indexy. Žádný z výslovných indexů nepředává unique=True. Bezejmenné PK/FK zůstávají bezejmenné; sloupce ani FK cíle se nevydávají za jejich jména. CHECK není v těchto pěti modulech.

| Revize / tabulka | Druh / jméno | Sloupce | FK cíl a mazání | Řádek |
|---|---|---|---|---|
| 0022 / `oura_tokens` | PK / `bez jména` | `id` | — | 33 |
| 0022 / `oura_tokens` | FK / `bez jména` | `user_id` | users.id; CASCADE | 34 |
| 0022 / `oura_tokens` | UNIQUE / `uq_oura_tokens_user` | `user_id` | — | 35 |
| 0022 / `oura_daily_sleep` | PK / `bez jména` | `id` | — | 61 |
| 0022 / `oura_daily_sleep` | FK / `bez jména` | `user_id` | users.id; CASCADE | 62 |
| 0022 / `oura_daily_sleep` | UNIQUE / `uq_oura_sleep_user_date` | `user_id, date` | — | 63 |
| 0022 / `oura_daily_readiness` | PK / `bez jména` | `id` | — | 87 |
| 0022 / `oura_daily_readiness` | FK / `bez jména` | `user_id` | users.id; CASCADE | 88 |
| 0022 / `oura_daily_readiness` | UNIQUE / `uq_oura_readiness_user_date` | `user_id, date` | — | 89 |
| 0022 / `oura_heartrate` | PK / `bez jména` | `id` | — | 101 |
| 0022 / `oura_heartrate` | FK / `bez jména` | `user_id` | users.id; CASCADE | 102 |
| 0022 / `oura_heartrate` | UNIQUE / `uq_oura_hr_user_ts` | `user_id, timestamp` | — | 103 |
| 0022 / `oura_daily_sleep` | INDEX / `ix_oura_sleep_user_date` | `user_id, date` | — | 65 |
| 0022 / `oura_daily_readiness` | INDEX / `ix_oura_readiness_user_date` | `user_id, date` | — | 91 |
| 0022 / `oura_heartrate` | INDEX / `ix_oura_hr_user_ts` | `user_id, timestamp` | — | 105 |
| 0025 / `blood_pressure_readings` | PK / `bez jména` | `id` | — | 32 |
| 0025 / `blood_pressure_readings` | FK / `bez jména` | `user_id` | users.id; CASCADE | 33 |
| 0025 / `blood_pressure_readings` | UNIQUE / `uq_bp_user_ikey` | `user_id, idempotency_key` | — | 34 |
| 0025 / `blood_pressure_readings` | INDEX / `ix_bp_user_ts` | `user_id, timestamp` | — | 36 |

## Přesné pořadí 28 DDL kroků

Pořadí odpovídá tělům funkcí. Příkazy nebyly vykonány. Default při ADD COLUMN není totéž co explicitní UPDATE backfill; účinek konkrétní instance se z tohoto soupisu nevymýšlí.

| Revize / směr | Pořadí | Operace | Cíl | Řádky |
|---|---:|---|---|---|
| 0021 / upgrade | 1 | `add_column` | `meals.carbs_grams` | 23–23 |
| 0021 / upgrade | 2 | `add_column` | `user_profiles.icr` | 24–24 |
| 0021 / downgrade | 1 | `drop_column` | `user_profiles.icr` | 28–28 |
| 0021 / downgrade | 2 | `drop_column` | `meals.carbs_grams` | 29–29 |
| 0022 / upgrade | 1 | `create_table` | `oura_tokens` | 22–36 |
| 0022 / upgrade | 2 | `create_table` | `oura_daily_sleep` | 39–64 |
| 0022 / upgrade | 3 | `create_index` | `ix_oura_sleep_user_date` | 65–65 |
| 0022 / upgrade | 4 | `create_table` | `oura_daily_readiness` | 68–90 |
| 0022 / upgrade | 5 | `create_index` | `ix_oura_readiness_user_date` | 91–91 |
| 0022 / upgrade | 6 | `create_table` | `oura_heartrate` | 94–104 |
| 0022 / upgrade | 7 | `create_index` | `ix_oura_hr_user_ts` | 105–105 |
| 0022 / downgrade | 1 | `drop_index` | `ix_oura_hr_user_ts` | 109–109 |
| 0022 / downgrade | 2 | `drop_table` | `oura_heartrate` | 110–110 |
| 0022 / downgrade | 3 | `drop_index` | `ix_oura_readiness_user_date` | 111–111 |
| 0022 / downgrade | 4 | `drop_table` | `oura_daily_readiness` | 112–112 |
| 0022 / downgrade | 5 | `drop_index` | `ix_oura_sleep_user_date` | 113–113 |
| 0022 / downgrade | 6 | `drop_table` | `oura_daily_sleep` | 114–114 |
| 0022 / downgrade | 7 | `drop_table` | `oura_tokens` | 115–115 |
| 0023 / upgrade | 1 | `add_column` | `user_profiles.eating_window_start` | 18–18 |
| 0023 / upgrade | 2 | `add_column` | `user_profiles.eating_window_end` | 19–19 |
| 0023 / downgrade | 1 | `drop_column` | `user_profiles.eating_window_end` | 23–23 |
| 0023 / downgrade | 2 | `drop_column` | `user_profiles.eating_window_start` | 24–24 |
| 0024 / upgrade | 1 | `add_column` | `user_profiles.data_source_preferences` | 18–19 |
| 0024 / downgrade | 1 | `drop_column` | `user_profiles.data_source_preferences` | 23–23 |
| 0025 / upgrade | 1 | `create_table` | `blood_pressure_readings` | 17–35 |
| 0025 / upgrade | 2 | `create_index` | `ix_bp_user_ts` | 36–36 |
| 0025 / downgrade | 1 | `drop_index` | `ix_bp_user_ts` | 40–40 |
| 0025 / downgrade | 2 | `drop_table` | `blood_pressure_readings` | 41–41 |

## Modulové deklarace: 32 záznamů

Dvacet revizních hodnot a dvanáct importovaných namespace. Dialektový postgresql poskytuje JSONB, není vlastní funkce nebo nový klinický algoritmus.

| Revize / deklarace | Hodnota | Význam | Řádek |
|---|---|---|---|
| 0021 / `revision` | `0021` | Uzel Alembic, ne verze aplikace nebo čas provozu. | 16 |
| 0021 / `down_revision` | `0020` | Přímý předchůdce pro revizní řetězec. | 17 |
| 0021 / `branch_labels` | `None` | Žádný další vlastní štítek větve. | 18 |
| 0021 / `depends_on` | `None` | Žádná další explicitní závislost mimo předchůdce. | 19 |
| 0021 / `op` | `alembic.op` | Externí operační fasáda Alembic. | 13 |
| 0021 / `sa` | `sqlalchemy` | Externí typy a constraint konstruktory SQLAlchemy. | 14 |
| 0022 / `revision` | `0022` | Uzel Alembic, ne verze aplikace nebo čas provozu. | 14 |
| 0022 / `down_revision` | `0021` | Přímý předchůdce pro revizní řetězec. | 15 |
| 0022 / `branch_labels` | `None` | Žádný další vlastní štítek větve. | 16 |
| 0022 / `depends_on` | `None` | Žádná další explicitní závislost mimo předchůdce. | 17 |
| 0022 / `op` | `alembic.op` | Externí operační fasáda Alembic. | 10 |
| 0022 / `sa` | `sqlalchemy` | Externí typy a constraint konstruktory SQLAlchemy. | 11 |
| 0022 / `postgresql` | `sqlalchemy.dialects.postgresql` | Externí dialektový namespace pro JSONB. | 12 |
| 0023 / `revision` | `0023` | Uzel Alembic, ne verze aplikace nebo čas provozu. | 11 |
| 0023 / `down_revision` | `0022` | Přímý předchůdce pro revizní řetězec. | 12 |
| 0023 / `branch_labels` | `None` | Žádný další vlastní štítek větve. | 13 |
| 0023 / `depends_on` | `None` | Žádná další explicitní závislost mimo předchůdce. | 14 |
| 0023 / `op` | `alembic.op` | Externí operační fasáda Alembic. | 8 |
| 0023 / `sa` | `sqlalchemy` | Externí typy a constraint konstruktory SQLAlchemy. | 9 |
| 0024 / `revision` | `0024` | Uzel Alembic, ne verze aplikace nebo čas provozu. | 11 |
| 0024 / `down_revision` | `0023` | Přímý předchůdce pro revizní řetězec. | 12 |
| 0024 / `branch_labels` | `None` | Žádný další vlastní štítek větve. | 13 |
| 0024 / `depends_on` | `None` | Žádná další explicitní závislost mimo předchůdce. | 14 |
| 0024 / `op` | `alembic.op` | Externí operační fasáda Alembic. | 7 |
| 0024 / `sa` | `sqlalchemy` | Externí typy a constraint konstruktory SQLAlchemy. | 8 |
| 0024 / `postgresql` | `sqlalchemy.dialects.postgresql` | Externí dialektový namespace pro JSONB. | 9 |
| 0025 / `revision` | `0025` | Uzel Alembic, ne verze aplikace nebo čas provozu. | 10 |
| 0025 / `down_revision` | `0024` | Přímý předchůdce pro revizní řetězec. | 11 |
| 0025 / `branch_labels` | `None` | Žádný další vlastní štítek větve. | 12 |
| 0025 / `depends_on` | `None` | Žádná další explicitní závislost mimo předchůdce. | 13 |
| 0025 / `op` | `alembic.op` | Externí operační fasáda Alembic. | 7 |
| 0025 / `sa` | `sqlalchemy` | Externí typy a constraint konstruktory SQLAlchemy. | 8 |

## Parametry, role a podpůrná knihovna

Deset vlastníků má nula formálních parametrů a žádnou vlastní callbackovou/lambda roli. Importované konstruktory `op/sa/postgresql` a SQL `now()` jsou externí callee. Pole se počítají odděleně od funkcí.

Podpůrné nullable pravidlo bylo ověřeno čtením místního `backend/.venv/Lib/site-packages/sqlalchemy/sql/schema.py`, rozsahy 1514–1530, 1822–1835 a 2074–2094. `sqlalchemy/__init__.py` řádek 272 deklaruje verzi `2.0.28`. Jde o lokální zdrojový kontrakt; ne důkaz nasazené verze, import nebo runtime knihovny. Její definice se nepřičítají do tohoto raw počtu.

<a id="neprovedene-priklady"></a>
## Neprovedené příklady

Všech 36 případů má stav **NOT_EXECUTED**. Jde o syntetický vstup a očekávání odvozené ze zdroje, nikoli pacientská data, doporučení léčby nebo integrační test.

| ID / revize | Syntetický vstup nebo stav | Očekávaný význam | Stav |
|---|---|---|---|
| <a id="mig0021-0025-not-01"></a>`MIG0021-0025-NOT-01` / 0021 | Upgrade po 0020 nad katalogem bez gramáže | Přibudou nullable Float pole; neznámé sacharidy nejsou automaticky 0 g. | NOT_EXECUTED |
| <a id="mig0021-0025-not-02"></a>`MIG0021-0025-NOT-02` / 0021 | carbs_grams SQL NULL proti 0 | Chybějící hodnota a známá nula jsou odlišné; DDL nemá vlastní CHECK rozsahu. | NOT_EXECUTED |
| <a id="mig0021-0025-not-03"></a>`MIG0021-0025-NOT-03` / 0021 | ICR nevyplněno | Migrace nepočítá 500/TDD; dnešní helper má samostatné podmínky dostupnosti fallbacku. | NOT_EXECUTED |
| <a id="mig0021-0025-not-04"></a>`MIG0021-0025-NOT-04` / 0021 | Explicitní null v dnešním update gramáže | MealService rozlišuje pole přítomné s null od vynechaného pole; vynechané nemění hodnotu. | NOT_EXECUTED |
| <a id="mig0021-0025-not-05"></a>`MIG0021-0025-NOT-05` / 0021 | Katalogová porce změněná po historickém záznamu | Samotná 0021 nezavádí dávkové sacharidové snapshoty; jejich historii nelze z tohoto sloupce dovodit. | NOT_EXECUTED |
| <a id="mig0021-0025-not-06"></a>`MIG0021-0025-NOT-06` / 0021 | Downgrade se zadaným ICR a gramáží | Nejprve zanikne profilový ICR, potom katalogová gramáž; nový upgrade je neobnoví. | NOT_EXECUTED |
| <a id="mig0021-0025-not-07"></a>`MIG0021-0025-NOT-07` / 0022 | První upgrade bez OAuth | Vzniknou čtyři tabulky, ne připojený účet nebo načtený prsten. | NOT_EXECUTED |
| <a id="mig0021-0025-not-08"></a>`MIG0021-0025-NOT-08` / 0022 | Vynechané token_type proti explicitnímu SQL NULL | Vynechání používá bearer default; nullable není předáno a podle Column kontraktu je zde povoleno SQL NULL. | NOT_EXECUTED |
| <a id="mig0021-0025-not-09"></a>`MIG0021-0025-NOT-09` / 0022 | Dva řádky pověření jednoho uživatele | UNIQUE user_id je schémový arbiter; neznamená obsluhu každého souběhu select-then-insert. | NOT_EXECUTED |
| <a id="mig0021-0025-not-10"></a>`MIG0021-0025-NOT-10` / 0022 | Dva spánkové záznamy stejného user/date | UNIQUE dovoluje nejvýš jednu takovou dvojici; dnešní sync vybírá session aplikačně. | NOT_EXECUTED |
| <a id="mig0021-0025-not-11"></a>`MIG0021-0025-NOT-11` / 0022 | Sleep score NULL proti score 0 | NULL je neznámá hodnota; 0 není absence. Dnešní zdroj score je daily_sleep, ne readiness. | NOT_EXECUTED |
| <a id="mig0021-0025-not-12"></a>`MIG0021-0025-NOT-12` / 0022 | Historický sleep score z readiness | Původní migrace jej neopravuje; dnešní dopředná synchronizace může chránit legacy řádek a oprava je samostatný doložený postup. | NOT_EXECUTED |
| <a id="mig0021-0025-not-13"></a>`MIG0021-0025-NOT-13` / 0022 | Readiness contributors.body_temperature=syntetické číslo | Je to zdrojový contributor, nelze jej automaticky označit za absolutní tělesnou teplotu. | NOT_EXECUTED |
| <a id="mig0021-0025-not-14"></a>`MIG0021-0025-NOT-14` / 0022 | Readiness contributors.resting_heart_rate=syntetické číslo | Není to přímo measured bpm ze samostatné heartrate tabulky. | NOT_EXECUTED |
| <a id="mig0021-0025-not-15"></a>`MIG0021-0025-NOT-15` / 0022 | SpO2 data pro den bez sleep řádku | Dnešní writer může den přeskočit; samotná přítomnost nullable spo2_average nevyrobí denní záznam. | NOT_EXECUTED |
| <a id="mig0021-0025-not-16"></a>`MIG0021-0025-NOT-16` / 0022 | Tep s 0 bpm v dnešním syncu | Falsy hodnota se přeskočí v aplikaci; DDL samo nemá kontrolu kladnosti. | NOT_EXECUTED |
| <a id="mig0021-0025-not-17"></a>`MIG0021-0025-NOT-17` / 0022 | Textový access_token sloupec | Text sám nešifruje; aktuální auth writer používá Fernet před zápisem, skutečné klíče ani řádky nebyly čtené. | NOT_EXECUTED |
| <a id="mig0021-0025-not-18"></a>`MIG0021-0025-NOT-18` / 0022 | Downgrade s uloženými pověřeními | Tabulky zanikají v pořadí tepy→readiness→sleep→tokeny; vzdálená OAuth revokace se nevolá. | NOT_EXECUTED |
| <a id="mig0021-0025-not-19"></a>`MIG0021-0025-NOT-19` / 0023 | Konec okna chybí nebo je výslovně 0 | DDL nevkládá výchozí 6/20. Export nulu zachová, ale reportový cíl posledního jídla vyžaduje 0 < end <= 24: pro chybějící i nulový konec nevznikne. | NOT_EXECUTED |
| <a id="mig0021-0025-not-20"></a>`MIG0021-0025-NOT-20` / 0023 | Začátek 16.75 | Float reprezentuje desetinnou hodinu; dnešní formátovací helper ji umí zobrazit jako 16:45, migrace neprovádí časovou konverzi. | NOT_EXECUTED |
| <a id="mig0021-0025-not-21"></a>`MIG0021-0025-NOT-21` / 0023 | Konec menší nebo stejný jako začátek | DDL dvojici nekontroluje; report vyžaduje end>start pro profilové okno a jinak použije svou větev. | NOT_EXECUTED |
| <a id="mig0021-0025-not-22"></a>`MIG0021-0025-NOT-22` / 0023 | Hodina mimo 0–24 | Samotné Float pole ji nevylučuje; dnešní API má samostatné meze. | NOT_EXECUTED |
| <a id="mig0021-0025-not-23"></a>`MIG0021-0025-NOT-23` / 0023 | Downgrade okna | Nejdřív odstraní konec, pak začátek; původní osobní volba se nearchivuje. | NOT_EXECUTED |
| <a id="mig0021-0025-not-24"></a>`MIG0021-0025-NOT-24` / 0024 | ADD COLUMN s DEFAULT {} | Není to stejná deklarace jako sloupec bez defaultu; konkrétní současné mapy v instanci z tohoto zdroje nevyplývají. | NOT_EXECUTED |
| <a id="mig0021-0025-not-25"></a>`MIG0021-0025-NOT-25` / 0024 | Explicitní SQL NULL proti {} | Nullable dovoluje SQL NULL; prázdný JSON objekt je jiná hodnota. | NOT_EXECUTED |
| <a id="mig0021-0025-not-26"></a>`MIG0021-0025-NOT-26` / 0024 | API update s incoming=None | Aplikační merge vyčistí mapu na None; fyzický SQL NULL proti JSON null se neodvozuje bez JSONB serializer kontraktu. | NOT_EXECUTED |
| <a id="mig0021-0025-not-27"></a>`MIG0021-0025-NOT-27` / 0024 | Update jen ploché wearable volby při existujícím cgm | Dnešní mělký merge zachovává ostatní top-level klíče; není to migrační operace. | NOT_EXECUTED |
| <a id="mig0021-0025-not-28"></a>`MIG0021-0025-NOT-28` / 0024 | Volba Oura pro wearable metriku | Dnešní priority_for posune zdroj dopředu a ponechá další fallback zdroje; není to důkaz nově získaných dat. | NOT_EXECUTED |
| <a id="mig0021-0025-not-29"></a>`MIG0021-0025-NOT-29` / 0024 | Downgrade sdílené preference | Odstraní celé pole včetně různých podklíčů; {} po novém přidání nevrací původní volby. | NOT_EXECUTED |
| <a id="mig0021-0025-not-30"></a>`MIG0021-0025-NOT-30` / 0025 | Dva záznamy tlaku se stejným user/idempotency klíčem | UNIQUE chrání dvojici; dnešní create při předem nalezeném řádku vrací původní záznam. | NOT_EXECUTED |
| <a id="mig0021-0025-not-31"></a>`MIG0021-0025-NOT-31` / 0025 | Diastola vyšší než systola v syntetickém requestu | API validuje nový/výsledný pár; samotná 0025 nemá takový CHECK. | NOT_EXECUTED |
| <a id="mig0021-0025-not-32"></a>`MIG0021-0025-NOT-32` / 0025 | is_deleted explicitně SQL NULL v původním schématu | Default false není NOT NULL; současný list s is_deleted==false NULL nevybere. Nejde o pozorovaný stav skutečných dat. | NOT_EXECUTED |
| <a id="mig0021-0025-not-33"></a>`MIG0021-0025-NOT-33` / 0025 | Dnešní soft delete proti downgrade | API nastavuje příznak a čas, downgrade ruší tabulku; jsou to odlišné účinky. | NOT_EXECUTED |
| <a id="mig0021-0025-not-34"></a>`MIG0021-0025-NOT-34` / 0025 | Downgrade s historií tlaku | Nejdřív drop index, pak tabulka; nový upgrade nevrátí měření ani dedup identity. | NOT_EXECUTED |
| <a id="mig0021-0025-not-35"></a>`MIG0021-0025-NOT-35` / chain | Offline Alembic cesta | Emitované SQL nebo přítomný zdroj neprokazují provedenou migraci nebo aktuální obsah instance. | NOT_EXECUTED |
| <a id="mig0021-0025-not-36"></a>`MIG0021-0025-NOT-36` / chain | Dva samostatné ruční migrační procesy | Tyto funkce nemají místní zámek ani retry; startup wrapper chrání pouze spolupracující cestu. | NOT_EXECUTED |

## Související současné postupy

[Katalog jídel](../../uzivatel/katalog-jidel.md) · [Profil a měření](../../uzivatel/profil-a-mereni.md) · [Oura](../../uzivatel/oura.md) · [Oura sync](../../technika/oura-synchronizace.md) · [Priority zdrojů](../../technika/priority-zdroju.md). DDL těchto revizí nedokládá úspěšnou synchronizaci, skutečnou dostupnost metrik nebo klinickou validaci.
