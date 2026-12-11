# Migrace 0067–0071 v souvislostech

Nový čtenář tu najde rozdíl mezi uložitelným sloupcem, jednorázovým přepisem starých dat a průběžným DB triggerem. Tyto vrstvy mají odlišné účinky. Zdroj sám nedokládá, že migrace proběhla na konkrétním serveru, a nepředstavuje klinické schválení gramáže nebo kvality glukózy.

Pokud s migracemi začínáte, přečtěte nejprve [jejich základní výklad a oba směry](migrace-zaklad-0001-0005.md) a [databázové pojmy](../zacatek/slovnik.md#migrace-a-databazove-pojmy). Tato skupina propojuje evidenci technických chyb, měření, synchronizačních změn a záchranných sacharidů. Rozcestník jejich významu v aplikaci nabízí [datový model](data/README.md); technické podrobnosti změn jsou níže.

[Úplné kontrakty dvanácti funkcí](../reference/backend/migrace-0067-0071-diagnostika-kurzory-rescue.md) · [Technická příručka](README.md)

## Pořadí a hranice vrstev

| Revize | Předchůdce | Vlastní změna |
|---|---|---|
| `0067` | `0066` | Dva volitelné údaje o zařízení v chybovém záznamu. |
| `0068` | `0067` | Volitelný vlastník chyby a dva diagnostické indexy. |
| `0069` | `0068` | Volitelný text `quality_flag` u glukózy. |
| `0070` | `0069` | Sdílená sekvence, triggerová funkce a kurzorové značky šesti tabulek. |
| `0071` | `0070` | Gramáž starších záchranných záznamů, vlastní katalog a rescue kurzor. |

`upgrade` a `downgrade` nemají explicitní argumenty a mají návratovou anotaci `None`. Alembic a SQLAlchemy zprostředkují vnější DB kontext. Ve funkcích není vlastní `try/catch`, retry nebo kompenzační archiv. Pokud DB odmítne změnu kvůli schématu, duplicitám, závislostem nebo datům, vlastní funkce nemění chybu na úspěch. Transakční atomicitu, oprávnění a současný provoz určuje vnější prostředí; zde se neověřovaly.

<a id="schema-a-navratnost"></a>

## Přehled schématu a návratnosti

Celkem zdroj deklaruje jednu novou tabulku se 14 sloupci, 21 přidaných sloupců existujících tabulek, změnu nullable jednoho sloupce, deset indexů a jeden samostatný unique constraint. Tyto počty nejsou inventářem živé DB. Sedm kurzorových tabulek sdílí jednu sekvenci a jednu triggerovou funkci; deklarace `CREATE OR REPLACE FUNCTION` se v řetězci vyskytuje v `0070` i `0071`.

### Diagnostika a text kvality

| Místo | Deklarace | Výchozí hodnota a doplnění starých dat |
|---|---|---|
| `app_error_log.device_manufacturer` | `String(40)`, nullable | Bez defaultu a bez backfillu. |
| `app_error_log.os_sdk` | `SmallInteger`, nullable | Bez defaultu a bez backfillu. |
| `app_error_log.user_id` | existující `Integer`, po `0068` nullable | Nevytváří náhradní účet a nemění hodnoty user_id odlišné od SQL NULL. |
| `glucose_readings.quality_flag` | `String(32)`, nullable | Bez defaultu, backfillu, enum nebo CHECK. |

Údaj o výrobci či SDK sám nepotvrzuje původ zařízení. `quality_flag` je ukládací text, nikoli nová funkce, která by sama rozhodovala o validitě glukózy. Původní modelová karta glukózy má jiný otisk celého souboru než dnešní model; proto se zde nepovyšuje na čerstvou kontrolu jeho těla. Samotná migrace `0069` byla čtena samostatně v celém vlastním rozsahu.

`uq_app_error_log_system_idem` je unique index pouze nad `idempotency_key` a pouze pro řádky splňující `user_id IS NULL`. Nevynucuje stejnou podmínku u uživatelských řádků. Bez samostatného dokazování DB pravidel nelze z názvu indexu odvodit zvláštní zacházení s NULL klíčem ani bezpečnost serverových záznamů. Druhý index `ix_app_error_log_source_occurred` má klíče `source, occurred_at` a `unique=False`; nic neověřuje o pravdivosti textu `source`.

Návrat `0068` nejprve odstraní oba indexy, potom provede `DELETE FROM app_error_log WHERE user_id IS NULL` a teprve poté obnoví `NOT NULL` pro `user_id`. Smazání není omezené na konkrétní `source`. To je skutečná datová ztráta podle napsaného SQL, nikoli archivace nebo přesun záznamů pod jiný účet. Návraty `0067` a `0069` odstraňují své sloupce bez zálohy jejich hodnot.

### Jak vzniká změnový kurzor

Migrace `0070` pracuje s pevnou šesticí tabulek: `glucose_readings`, `insulin_doses`, `meal_events`, `blood_pressure_readings`, `hba1c_readings` a `weight_readings`. Pro každou přidá `change_txid` a `change_seq` jako zpočátku nullable `BigInteger`.

Backfill nastaví `change_txid=0`. `change_seq` vezme z `row_number() OVER (ORDER BY updated_at, id)` a přiřazuje jen řádkům s dosud NULL `change_seq`. Pořadí se tvoří napříč celou příslušnou tabulkou, bez `PARTITION BY user_id`; nejde o číslování zvlášť pro každého uživatele a není to společná časová řada napříč všemi tabulkami.

Pak se nastaví defaulty `pg_current_xact_id()::text::bigint` a `nextval('sync_change_seq')` a oba sloupce na `NOT NULL`. Sdílená PL/pgSQL funkce `sync_change_stamp` má tento vlastní kontrakt vložený do `upgrade`:

```sql
NEW.change_txid := pg_current_xact_id()::text::bigint;
NEW.change_seq := nextval('sync_change_seq');
RETURN NEW;
```

Pro každou tabulku se nahradí trigger `trg_<table>_change_stamp` typu `BEFORE INSERT OR UPDATE`, `FOR EACH ROW`. Neunique index `ix_<table>_user_change_seq` obsahuje přesně `user_id, change_txid, change_seq` v tomto pořadí. Slovo `seq` v názvu indexu neznamená, že obsahuje pouze jediný sloupec. Helpery `_trigger(table: str) -> str` a `_index(table: str) -> str` jen vkládají interní jméno do šablony; necitují ani nevalidují libovolné SQL identifikátory.

Ve zdroji není `setval` ani jiný posun sekvence na maximum čísel doplněných přes `row_number`. Nelze proto z této migrace slíbit, že první nová sekvenční hodnota překročí všechna stará čísla. `nextval` je napsán v defaultu i v triggerové funkci; samotné statické čtení se nevydává za změřený počet volání při konkrétním SQL příkazu. Nejde o důkaz souvislé řady bez mezer, pořadí commitů, času události ani doručení synchronizace.

`CREATE SEQUENCE IF NOT EXISTS` a `DROP TRIGGER IF EXISTS` chrání pouze jednotlivé příkazy. Nečiní celý `upgrade` opakovatelným: sloupce a indexy se přidávají bez všeobecného guardu. PostgreSQL funkce a typové převody se nepředstavují jako přenositelný SQLite algoritmus.

Návrat `0070` nejprve zruší šest indexů a triggerů, pak společnou funkci, v šesti tabulkách sloupce `change_seq` a `change_txid` a nakonec sekvenci. Při obvyklém opačném směru řetězce se nejdříve vrací `0071`; ruční změna pořadí a závislosti na DB objektech nejsou touto dokumentací ověřeny.

<a id="historicka-gramaz"></a>

## Historická gramáž záchranného záznamu

`0071` přidá do `rescue_events` čtyři nullable sloupce bez defaultu: `carbs_grams: Numeric(5,1)`, `carbs_source: String(12)`, `carb_type: String(12)` a `rescue_item_key: String(64)`. Jednorázový backfill má všechny tři podmínky současně:

1. `carbs_grams IS NULL`.
2. `amount IS NOT NULL`.
3. `unit_type IN ('kostky', 'lzicky')`.

Pro tyto řádky nastaví `ROUND(amount * 5.0, 1)`, zdroj `estimated` a mapu `kostky → sucrose`, `lzicky → mixed`. Převod není omezen na určitého uživatele. `amount=0` splní podmínku `amount IS NOT NULL`; záporné číslo není tímto tělem odfiltrované. Neznámá jednotka nebo již vyplněná gramáž se tímto příkazem nepřepisuje. Z číselných typů a mezí sloupců neplyne vlastní zachycení případné DB chyby nebo ověření všech historických dat.

Faktor 5 g již patří k [existujícímu pravidlu záchranných sacharidů](../medicina/zachranne-sacharidy.md). Zde je pouze popsán jeho historický migrační kontext s SQL zaokrouhlením na jedno desetinné místo. Neobnovuje se současná runtime priorita explicitní gramáže, katalogu a starých jednotek ani klinické posouzení. Migrace nedoporučuje léčebnou dávku a zpětně nepotvrzuje správnost záznamu.

## Vlastní katalog položek

Tabulka `user_rescue_items` obsahuje následující deklarace. „Nezadáno (PK)“ u `id` znamená, že zdroj předává `primary_key=True, autoincrement=True`, ale nepíše argument `nullable`. Nejde o nové měření výsledného schématu. Katalog je samostatné úložiště: toto tělo nevkládá žádné položky ani neprovádí API, UI nebo seed.

| Sloupec | Typ | Argument nullable | Serverový default | Další deklarace nebo mez |
|---|---|---|---|---|
| `id` | `Integer` | nezadáno (PK) | bez explicitního server_default | primary_key=True; autoincrement=True |
| `user_id` | `Integer` | False | bez defaultu | ForeignKey users.id, ondelete=CASCADE |
| `item_key` | `String(64)` | False | bez defaultu | součást unique(user_id,item_key) |
| `name` | `String(80)` | False | prázdný řetězec |  |
| `unit_label` | `String(20)` | False | `ks` |  |
| `grams_per_unit` | `Float` | True | bez defaultu | gramáž může zůstat NULL |
| `carb_type` | `String(12)` | False | `other` | bez CHECK hodnot |
| `grams_verified` | `Boolean` | False | `false` | nejde o doložené ověření gramáže |
| `is_default` | `Boolean` | False | `false` | bez partial unique default položky |
| `sort_order` | `Integer` | False | `0` | bez CHECK nezápornosti |
| `note` | `String(200)` | True | bez defaultu |  |
| `is_deleted` | `Boolean` | False | `false` | samo nespouští DELETE |
| `created_at` | `DateTime(timezone=True)` | False | `now()` |  |
| `updated_at` | `DateTime(timezone=True)` | False | `now()` | bez automatického onupdate pro tento katalog |

`uq_user_rescue_items_user_key` omezuje dvojici `user_id, item_key`; samo neomezuje jednu výchozí položku na uživatele. `ix_user_rescue_items_user_id` je běžný neunique index. Vazba `user_id → users.id` výslovně deklaruje `ON DELETE CASCADE`. Žádný další CHECK na kladnost gramáže nebo platnost textového typu není v tomto těle. Default `grams_verified=false` není důkazem ověřené nutriční hodnoty. Default `updated_at=now()` sám neznamená automatické přepsání při každé budoucí změně.

## Rescue připojení ke kurzoru a návrat

Po vytvoření katalogu `0071` provede `CREATE SEQUENCE IF NOT EXISTS`, přidá do `rescue_events` dvě nullable `BigInteger` změnové značky a doplní je stejným postupem `txid=0`, `row_number` podle `updated_at,id` při NULL `change_seq`. Nastaví tytéž defaulty a `NOT NULL`, znovu deklaruje sdílenou triggerovou funkci a vytvoří rescue `BEFORE INSERT OR UPDATE` trigger a neunique index `user_id,change_txid,change_seq`.

Návrat `0071` nejprve ruší rescue kurzorový index a trigger a oba změnové sloupce. Pak ruší katalogový index, jeho unique constraint a celou tabulku. Nakonec odstraní `rescue_item_key`, `carb_type`, `carbs_source` a `carbs_grams`. **Sdílenou sekvenci ani funkci neruší**; patří k předchozí migraci `0070` a zůstávají pro ostatní tabulky. Řádky katalogu ani vypočtená historická gramáž nemají v tomto návratu archiv nebo opačný výpočet.

Celý řetězec obsahuje osm zdrojových UPDATE po rozvinutí šestice tabulek: šest kurzorových backfillů v `0070`, jeden gramážový a jeden rescue kurzorový v `0071`. Jediný DELETE je v návratu `0068`. To vysvětluje rozdíl mezi návratem schématu a obnovou dat. Všechny konkrétní scénáře v referenci mají stav **NOT_EXECUTED**; nebyla ověřena DB transakce, nasazení, skutečný přenos ani klinický výsledek.
