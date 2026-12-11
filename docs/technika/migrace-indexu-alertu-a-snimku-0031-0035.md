# Migrace 0031–0035: indexy, kontrola po jídle, archiv upozornění a reportové snímky

[Technická příručka](README.md) · [Přesná reference](../reference/backend/migrace-indexy-alerty-snimky-0031-0035.md) · [Současné IOB](bolus-omezeni-iob.md) · [Současné alerty po jídle](alerty-server.md) · [Současný archiv notifikací](notifikace-archiv-historie.md) · [Současné reportové snímky](report-datova-cache-a-snapshot.md)

Tato kapitola popisuje původ schématu v migracích 0031 až 0035. Je source-only: migrace, SQL, databáze, backend, tasky, HTTP, build ani klinická validace při jejím vzniku neběžely. Dnešní chování je připojené pouze tam, kde byl přečten aktuální model nebo konkrétní reader/writer; nepřenáší se zpětně na historickou migraci.

## Souvislý řetězec

`0030` → `0031` → `0032` → `0033` → `0034` → `0035` → `0036`

Pět zdrojů má dohromady deset funkcí `upgrade`/`downgrade`. Upgrade zavádí 22 sloupců, dvě primární a dvě cizí klíčové vazby, jeden UNIQUE constraint a čtyři indexy. CHECK constraint ani datový backfill v tomto bloku není. Z deseti top-level upgrade kroků je jediný raw SQL krok: vytvoření částečného indexu v 0031. Jeho downgrade je druhý raw SQL krok.

## Migrace 0031: částečný index pro navázané dávky

0030 už vytvořila nullable FK `insulin_doses.meal_event_id`, samostatný index na toto pole a `ON DELETE SET NULL`. 0031 přidává další, neunikátní index:

```sql
CREATE INDEX IF NOT EXISTS ix_insulin_doses_user_meal_event
ON insulin_doses (user_id, meal_event_id)
WHERE meal_event_id IS NOT NULL
```

Index je omezený jen na dávky s vazbou na jídlo. `IF NOT EXISTS` kontroluje jméno, ne shodu definice: stejně pojmenovaný, ale jinak sestavený index by příkaz nevyměnil. Zdroj neobsahuje ověření definice, reindex ani fallback.

Dnešní `_compute_matched_iob_with_detail` nejprve provádí count probe pro účet, non-null vazbu a časové okno. Následný dotaz navíc filtruje smazané a priming dávky. Migrační komentář o „effectively constant time“ je výkonnostní záměr, nikoli zde provedený EXPLAIN nebo důkaz složitosti. Současný ORM model má pole `meal_event_id`, ale tento složený částečný index v `__table_args__` nedeklaruje; Alembic historie a ORM metadata proto nejsou úplně totožný katalog indexů.

Downgrade 0031 pouze provede `DROP INDEX IF EXISTS`. Vazbu ani data dávky neodstraní.

## Migrace 0032 a 0033: stav kontroly po jídle

0032 přidává na `meal_events`:

| Pole | Typ a null | Význam ve zdroji migrace |
|---|---|---|
| `post_meal_notified` | Boolean, NOT NULL, server default false | zda serverová úloha událost vyhodnotila |
| `post_meal_alert_level` | String(16), nullable | `high`, `hypo`, `low` nebo null |
| `post_meal_cgm_at_check` | Float, nullable | glykémie použitá při rozhodnutí |

Příznak `post_meal_notified` neprokazuje, že telefon upozornění zobrazil, přehrál nebo že je člověk četl. Dnešní task nastavuje true i při běžné hodnotě s nulovým alert levelem. Přesné současné časové okno, čerstvost a klasifikace patří už existující kartě `CALC-POSTMEAL-SERVER-CHECK`, nikoli nové migrační identitě.

Index `ix_meal_events_post_meal_pending(user_id, post_meal_notified)` není částečný, přestože zdrojový komentář používá slovní spojení „Partial-ish“. Nemá `WHERE post_meal_notified=false`. Dnešní ORM model ho v `__table_args__` nedeklaruje; nelze z toho usoudit stav živé DB.

0033 přidává nullable Float `user_profiles.post_meal_threshold` se server defaultem 10.0. Migrace nemá CHECK constraint. Dnešní API writer přijímá 5.0 až 15.0, task používá 10.0 při chybějícím profilu/null/nepřevoditelné hodnotě a migrace 0104 připojuje toto pole k historii profilu. To jsou pozdější aplikační a historizační vrstvy, ne omezení původní DDL.

Downgrade 0033 sloupec odstraní. Downgrade 0032 potom odstraní index a tři stavová pole v opačném pořadí. Zapsané prahy, stavy, levely i uložená CGM se tím ztratí; návrat binárky je neobnoví.

<a id="migrace-0034-zaklad-serveroveho-archivu"></a>
## Migrace 0034: základ serverového archivu

0034 vytváří tabulku `notification_log` s původními 12 sloupci: identita, účet, typ, klientský čas vyvolání, čtyři číselné signály, JSONB `extra`, nullable outcome/evaluated_at a serverový created_at. FK na `users.id` má `ON DELETE CASCADE`. Index `(user_id, fired_at)` podporuje výběr historie účtu podle času.

Původní 0034 neobsahuje text notifikace, klientské ID, kanál, actionable příznak ani idempotency key. Ty přidala až 0063 spolu s částečným UNIQUE indexem a indexem created_at. Současný model je tedy nadmnožinou původní tabulky. Šifrování title/body a pozdější šifrovaná JSON obálka jiných tabulek jsou aplikační pravidla; PostgreSQL typy 0034 samy šifrování nezajišťují.

`outcome` a `evaluated_at` jsou už v 0034, ale migrace je nevyplňuje a nevymezuje jejich hodnoty constraintem. Dnešní `CALC-NOTIFICATION-OUTCOME` zůstává samostatnou výpočtovou kartou. Archivní řádek neprokazuje push, doručení, přečtení ani akci.

Downgrade nejprve odstraní index a potom celou tabulku. Ztratí všechny původní i později přidané sloupce a záznamy, pokud se downgraduje přes dnešní pozdější schéma; samotný zdroj 0034 žádnou exportní nebo obnovovací cestu nemá.

## Migrace 0035: reportové snímky

0035 vytváří `report_snapshots` se šesti sloupci. `metrics` je povinné JSONB. UNIQUE constraint nad `(user_id, generated_at, period_days)` stanoví jeden řádek pro účet, kalendářní datum a délku období. Samostatný index `(user_id, generated_at)` podporuje časové čtení účtu. FK na uživatele maže snímky kaskádou.

Migrace sama neurčuje obsah JSONB, šifrování, minimální počet CGM, UPSERT ani časovou zónu, v níž vznikne `generated_at`. Tyto podmínky jsou v dnešním writeru a kartě `CALC-REPORT-SNAPSHOT-PAYLOAD`. Současný writer používá reportovou zónu uživatele s fallbackem Praha a při konfliktu mění pouze `metrics`. Starší modelový docstring stále mluví o pražském datu; pro dnešní zápis má vyšší autoritu aktuální writer.

Downgrade odstraní index a celou tabulku. Historické snímky nejsou původní CGM, inzulinová data ani HTML report a jejich odstranění nejde z této migrace rekonstruovat.

## Pořadí návratu a data

Alembic chain předpokládá návrat v opačném pořadí: 0035, 0034, 0033, 0032, 0031. Jednotlivé `downgrade()` funkce neověřují, zda na odstraňované tabulky nebo sloupce neodkazuje pozdější schéma či aplikace. Pouze 0031 používá `IF EXISTS`; zbývající drop operace nemají vlastní guard ve zdroji.

| Revize | Destruktivní důsledek downgrade |
|---|---|
| 0035 | odstranění všech reportových snímků |
| 0034 | odstranění celého archivu notifikací |
| 0033 | odstranění osobního horního prahu po jídle |
| 0032 | odstranění tří polí vyhodnocení po jídle |
| 0031 | jen odstranění pomocného indexu |

„Downgrade existuje“ proto neznamená „návrat je bezeztrátový“.

## Časová platnost a současné vazby

| Migrační původ | Dnešní registrovaný význam | Autoritativní současná kapitola |
|---|---|---|
| 0031 partial index | `CALC-IOB-SERVER-SELECTION` | [omezení IOB](bolus-omezeni-iob.md) |
| 0032–0033 pole/práh | `CALC-POSTMEAL-SERVER-CHECK` | [serverové alerty](alerty-server.md) |
| 0034 tabulka/outcome | `FEATURE-NOTIFICATION-SERVER-ARCHIVE`, `CALC-PROACTIVE-SCHEDULE-WINDOWS`, `CALC-NOTIFICATION-OUTCOME` | [archiv notifikací](notifikace-archiv-historie.md) |
| 0035 tabulka/klíč | `CALC-REPORT-SNAPSHOT-PAYLOAD` | [cache a snímky](report-datova-cache-a-snapshot.md) |

Tyto odkazy jsou deduplikace: migrační kapitola nevytváří nové produktové nebo klinické identity a nezvyšuje stav ověření existujících karet.

## Co tento důkaz ze zdroje potvrzuje

- přesný text pěti migrací a jejich lineární návaznost;
- 22 zavedených sloupců a devět constraints/indexů v původním bloku;
- deset upgrade a deset downgrade top-level operací;
- dva raw SQL indexové příkazy, žádný datový backfill;
- rozdíl mezi původním schématem a dnešními modely/readery;
- destruktivní meze downgrade.

Nepotvrzuje aplikaci migrace, živé schéma, query plan, data, scheduler, API, telefon, notifikaci, report, šifrovací klíč, build, deploy ani klinickou vhodnost. Přesné zdrojové hash piny a časová osa jsou vedeny v interní evidenci dokumentace.
