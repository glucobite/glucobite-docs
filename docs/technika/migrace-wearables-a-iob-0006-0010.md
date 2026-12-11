# Původní schéma wearables a IOB — migrace 0006 až 0010

[Technický rozcestník](README.md) · [Úplná reference funkcí a schématu](../reference/backend/migrace-wearables-iob-0006-0010.md) · [První server](../instalace/prvni-server.md) · [Nasazení](../provoz/nasazeni-backendu.md)

Tento řetězec zakládá pět serverových tabulek. Denní souhrny, jednotlivé tepové/CIQ vzorky a vypočtená časová osa IOB mají odlišnou granularitu i pravidla jedinečnosti. Vytvoření tabulky samo nepřenese data z telefonu, nespočítá denní agregaci nebo IOB a neprokazuje, že daná migrace již proběhla na konkrétním serveru.

## Pořadí a předpoklady

Revizní vazba je `0005 → 0006 → 0007 → 0008 → 0009 → 0010 → 0011`. Všech pět souborů má `branch_labels=None` a `depends_on=None`; rozhodující předchůdce je `down_revision`. Předchozí 0005 přidává rate-limit čas Garmin spojení, následující 0011 zakládá jiné jídelní tabulky. Jejich funkce nejsou součástí zdejších deseti karet.

Každá tabulka má vlastní `id` a `user_id` s cizím klíčem na `users.id` a `ON DELETE CASCADE`. Identita uživatele proto musí v cílovém schématu existovat. Tento referenční vztah není náhradou přihlášení a uživatelského filtru runtime API. Samotné funkce nemají parametry, vlastní kontrolu existence, retry nebo zachycení chyb; Alembic jim poskytuje vnější kontext.

## Co jednotlivé revize vytvářejí

| Revize | Tabulka | Sloupce | Jedinečnost navíc k PK | Samostatný index |
|---|---|---:|---|---|
| 0006 | `garmin_daily_data` | 20 | `user_id,date` | žádný create_index |
| 0007 | `health_connect_daily` | 16 | `user_id,date` | `ix_health_connect_daily_user_date` |
| 0008 | `health_connect_hr_readings` | 6 | `user_id,timestamp` | `ix_hc_hr_user_timestamp` |
| 0009 | `garmin_realtime_readings` | 9 | v této revizi není deklarovaný UNIQUE dvojice | `ix_garmin_rt_user_timestamp` |
| 0010 | `iob_timeline` | 8 | `user_id,timestamp` | `ix_iob_user_timestamp` |

Úplných 59 sloupců, samostatných 18 PK/FK/UNIQUE/index deklarací a 30 nefunkčních modulových deklarací uvádí [referenční katalog](../reference/backend/migrace-wearables-iob-0006-0010.md#katalog-schematu). U bezejmenných PK/FK je jméno v deklaraci chybějící; není nahrazeno názvem sloupce nebo cílové tabulky.

## NULL, nula a výchozí hodnoty

Denní metriky mohou chybět. `NULL` není automaticky nulový počet kroků, nulový spánek nebo nulová saturace. Migrace tyto hodnoty nedoplňují. V HC tepových vzorcích je `heart_rate` povinný; čtyři původní metriky Garmin RT jsou nullable. V IOB je `iob_value` povinný, ale `cgm_value` a `active_doses` mohou chybět. Nulový odhad IOB a chybějící glykémie jsou rozdílné informace.

Textové server defaulty jsou `flutter_direct`, `health_connect`, `garmin_ciq` a u základu IOB `pen_scan`. Platí pro vynechaný sloupec podle skutečného insert kontextu; samy nedokládají ověřený původ zařízení nebo provedený výpočet. Volitelný `source` v HC tepu nemá tento povinný default. DDL tu nevytváří enum nebo CHECK dovolených názvů.

`created_at`, případně `updated_at`, mají počáteční SQL default `now()`. To není timestamp měření. U denních tabulek tato migrace **nevytváří automatický aktualizační trigger**. Současné ORM může mít `onupdate=func.now()` a writer může čas poslat výslovně; to jsou jiné vrstvy než původní create_table.

U `id` je Integer a samostatná PRIMARY KEY. Argumenty `server_default` ani `autoincrement` v Column nejsou explicitně uvedeny. Katalog z této deklarace nevytváří smyšlený server default „autoincrement“ a nedokládá konkrétní sekvenci reálné databáze. Připnuté API SQLAlchemy 2.0.28 ale pro Column používá implicitní `autoincrement="auto"`; pro tento jediný celočíselný PK se automatická generace řídí dialektem. Nepřítomnost explicitního argumentu proto neznamená požadavek, aby každý INSERT musel dodat vlastní id.

## Datový den a přesný čas

`Date` u denního souhrnu nemá hodinu ani vlastní časové pásmo. Výběr kalendářního dne provádí writer, nikoli migrace. `DateTime(timezone=True)` u vzorku označuje časový typ; sám nezaokrouhlí timestamp na minutu, neurčí frekvenci měření a nevytvoří pětiminutovou řadu.

UNIQUE u HC tepu a IOB zahrnuje uživatele a **přesný uložený timestamp**. Neobsahuje source ani calculation_basis. Popis „jeden bod za minutu“ nebo „pětiminutová řada“ proto patří konkrétnímu runtime zpracování, nikoli časovému CHECK této migrace.

Ve všech pěti souborech je **CHECK 0** a datový backfill 0. Typ Float/Integer a NOT NULL nevynucují fyziologické meze, nezápornost, vztah denního minima/maxima nebo klinickou platnost. Neznamená to, že stejné kontroly chybějí na každém aplikačním vstupu; ty se posuzují ve svých schématech a API.

## Současní zapisovači a dnešní modely

| Oblast | Přesně přečtená současná návaznost | Co se nesmí připsat původní migraci |
|---|---|---|
| Garmin den | `routers/garmin.py::push_garmin_data` vyhledá uživatele/den a mění jen non-None pole; `GarminService._upsert_daily` používá také zdroj backend_backfill | Přenos telefonu, backfill a agregace nejsou op.create_table |
| HC den | `save_daily` má PostgreSQL ON CONFLICT DO UPDATE a pro nullable pole COALESCE | Merge, dnešní souhlasový gate a výslovný updated_at nejsou DDL defaulty |
| HC tep | `save_hr_batch` deduplikuje vstup a dělá ON CONFLICT DO NOTHING pro uživatele/čas | Rozhodnutí vítěze, UTC normalizace a počty uložených bodů nejsou migrace |
| Garmin RT | `_upsert_realtime_rows` sdílí dnešní legacy/batch zápis a COALESCE metrik | Dnešní unikátní arbiter pochází z pozdějšího schématu, nikoli 0009 |
| IOB | `recalculate_iob_timeline` odstraní dané uživatelské okno, počítá body, případně páruje CGM a commitne; GET čte časovou osu uživatele | Výpočet, současné parametry a pětiminutové kroky nejsou tělo 0010 |

Dnešní Garmin denní model obsahuje další metriky mimo původních 20 sloupců. Dnešní Garmin RT model uvádí unikátní `ux_garmin_rt_user_timestamp`, index created_at a retenční index. Celá přečtená návazná 0063 nejprve deduplikuje podle nejvyššího id, původní neunikátní index odstraní a vytvoří unikátní. Její downgrade duplicitní řádky neobnovuje. Tím se pozdější stav výslovně odděluje od původní 0009.

Současný ORM `IOBTimeline` naopak neuvádí `__table_args__` s původním UNIQUE/indexem, přesto jejich deklarace v 0010 zůstává. Není proto správné z jednoho ORM souboru vyvozovat úplný stav migrovaného schématu nebo výsledek případného create_all. Skutečná DB zde nebyla dotazována.

Historický commit 0010 popisoval tehdejší lineární IOB. Aktivní návod z toho neodvozuje dnešní vzorec nebo parametry. Pro výpočet a volby pokračujte v [nastavení IOB](../uzivatel/nastaveni-iob.md), pro pozdější schéma v [migracích parametrů a odhadů IOB](migrace-parametru-a-odhadu-iob-0101-0102.md).

## Spouštění, souběh a chyby

Aktuální `main.py` pod `startup_migration_lock` volá synchronní `command.upgrade(alembic_cfg,"head")` v executoru. Lock helper používá blokující session-level PostgreSQL advisory lock na vyhrazeném spojení a explicitní unlock ve finally. Chrání účastníky tohoto wrapperu; původní upgrade funkce sama takový zámek nemá a ruční cesta jej automaticky nepřebírá.

`alembic.ini` určuje adresář migrations. `env.py` má online/offline větev, metadata registrovaných modelů a `context.run_migrations` uvnitř `begin_transaction`. Online cesta přes `connection.run_sync(do_run_migrations)` je jiná než generování SQL offline. V tomto běhu nebyla použita ani jedna.

Uvnitř každé z deseti funkcí je synchronní pořadí operací, žádný await ani vlastní rollback/catch. Chybějící objekt, kolize existující tabulky/indexu nebo další závislost může selhat. Transakční výsledek, konkrétní blokace a doba skutečného DDL závisejí na vnějším kontextu; nejsou zde naměřené ani garantované.

## Návrat revize a provozní použití

0006 při downgrade přímo odstraní tabulku. Ostatní čtyři nejprve odstraní svůj pojmenovaný index a potom tabulku. Data se neexportují ani neregenerují. Nové vytvoření tabulky není obnovení předchozích řádků; případná obnova zálohy nebo nový runtime přepočet je samostatný postup.

Nespouštějte starý soubor izolovaně jen podle názvu. Z pozdějšího schématu je třeba respektovat celý revizní řetězec; například 0063 mění index, který původní 0009 při downgrade očekává. Pro skutečnou přípravu a návrat použijte [instalační](../instalace/prvni-server.md) a [provozní postup](../provoz/nasazeni-backendu.md) s jejich vlastními důkazy a omezeními.

**Důkaz a platnost:** celé zdroje a tematická historie byly přečtené, same-SHA AST je převzatá. Všech [32 konkrétních scénářů](../reference/backend/migrace-wearables-iob-0006-0010.md#neprovedene-scenare) je **NOT_EXECUTED**. Neproběhl import, SQL, DB, test, aplikace, skutečné údaje, HTTP, build, deploy nebo zařízení. Předměty historických commitů nejsou nové doklady nasazení; jejich plná pracovní časová osa je zachována odděleně.
