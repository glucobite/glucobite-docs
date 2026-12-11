# Migrace reakcí jídel, reportu, léčby a profilu 0011–0015

[Technická příručka](README.md) · [Všech deset funkcí a celý katalog schématu](../reference/backend/migrace-vysledku-a-profilu-0011-0015.md) · [Aktualizace backendu](../provoz/nasazeni-backendu.md) · [První server](../instalace/prvni-server.md)

Tento řetězec vysvětluje, jak vznikla úložiště výsledků a profilu. Migrace je program pro změnu databázové struktury; výpočet, který do ní později uloží výsledek, je jiný program. Samotná existence těchto souborů ani výstup offline SQL nepotvrzují provedení na konkrétní instanci. Následující výklad je zdrojově doložený; v rámci dokumentace nebyla otevřena skutečná databáze, proveden příkaz SQL ani spuštěna aplikace.

## Místo v řetězci a spuštění

Alembic podle revizního stavu vybere pořadí `0010 → 0011 → 0012 → 0013 → 0014 → 0015 → 0016`. Každý z pěti modulů obsahuje vlastní `upgrade()` a `downgrade()` bez formálních argumentů. Kontext operací předává Alembic přes importované `op`; datové typy a konstrukce omezení jsou importované `sqlalchemy`. Nejde o HTTP API a uživatel v telefonu tyto funkce přímo nevolá.

Dnešní `main.py` při startu volá synchronní `command.upgrade` v executoru pod `startup_migration_lock`. `env.py` v online cestě přes `connection.run_sync(do_run_migrations)` a `context.run_migrations` používá transakční obal. Offline větev může pouze emitovat SQL. Startup zámek na samostatném PostgreSQL spojení koordinuje pouze procesy používající tentýž obal; samostatné ruční spuštění jej automaticky nepřebírá. Jednotlivé zde popsané moduly nemají vlastní mutex, retry nebo `IF NOT EXISTS`. Délka zámků ani úspěšný rollback konkrétní instance zde nebyly měřeny.

| Revize | Předchůdce | Co zavádí | Návrat směrem dolů |
|---|---|---|---|
| 0011 | 0010 | `meal_responses` a `missed_bolus_events`; 19 sloupců | Nejprve zahodí podezření, potom reakce na jídla |
| 0012 | 0011 | `isf_estimates`; 10 sloupců | Zahodí tabulku snímků |
| 0013 | 0012 | `report_tokens`; 7 původních sloupců | Zahodí tokenovou tabulku |
| 0014 | 0013 | `rescue_events`; 8 původních sloupců | Nejprve zahodí pojmenovaný index, pak tabulku |
| 0015 | 0014 | `user_profiles`; 13 původních sloupců | Zahodí tabulku profilu |

Celkem jde o šest tabulek a 57 sloupců. Šest PK, osm FK, pět UNIQUE a šest výslovných indexů tvoří 25 katalogových záznamů. Katalog odděluje názvy constraintů od názvů sloupců a FK cílů. Žádný z těchto pěti modulů nemá CHECK ani datový backfill.

U šesti celočíselných primárních identit je třeba odlišit nepředaný argument od skutečné knihovní výchozí vlastnosti: SQLAlchemy Column používá implicitní `autoincrement="auto"`. U tohoto jediného Integer PK se generování řídí databázovým dialektem; absence explicitního `server_default` proto neznamená, že každý INSERT musí dodat vlastní id. Konkrétní sekvence ani běh databáze zde nebyly ověřeny.

## 0011: odvozený výsledek patří konkrétnímu jídlu

`meal_responses` ukládá baseline CGM, plochu nad baseline, vrchol, minuty do vrcholu, časové pokrytí a čas navázané rychlé dávky vůči jídlu. Hodnoty CGM jsou v mmol/l, plocha v mmol/l × min, časové rozdíly v minutách. U nullable metrik chybějící hodnota neznamená naměřenou nulu.

`missed_bolus_events` je samostatná odvozená událost s růstem CGM, slovní závažností a příznakem `confirmed`. Výchozí `confirmed=false` není uživatelovo právě provedené rozhodnutí; je to programový insert default. Podobně `is_clean=true` u reakce není potvrzení kvality klinických dat. Migrace neobsahuje pravidlo, které tyto výsledky vypočítá.

Obě tabulky mají FK na uživatele i jídlo s `ON DELETE CASCADE` a každá zvlášť UNIQUE na dvojici uživatel–jídlo. To dovoluje dnešnímu `run_daily_meal_calculations` provést `ON CONFLICT DO UPDATE` na odpovídajícím klíči. Writer obnovuje vypočtená pole a `calculated_at`, ale při konfliktním update podezření nepřepisuje `confirmed`. Také cíleně maže odvozené výsledky, které přestaly splňovat podmínky. Tyto aplikační větve nevytváří samotná migrace.

Samostatné FK neprokazují, že uvedené jídlo patří stejnému uživateli; to musí zajistit aplikační rozsah dotazů. UNIQUE není oprávnění ke čtení. Podrobnosti výpočtu zůstávají v [AUC a odezvě jídla](../medicina/auc-odezva-jidla.md) a [referenci meal AUC](../reference/backend/meal-auc.md).

## 0012: snímek ISF není další nezávislá korekce

Klíčem jedinečnosti `isf_estimates` je uživatel, den a blok dne. `date` nemá časovou zónu jako součást typu; dnešní writer jej vytváří z místního data uživatele. Textové `time_block` a `confidence_score` mají omezenou délku, ale tato migrace nevytváří enum povolených hodnot. `sample_count` je Integer bez CHECK nezápornosti.

Dnešní `calculate_isf_from_corrections` nejprve pracuje se samostatnými `isf_korekce`, které vznikly až další revizí. Potom upsertuje denní snímek: medián ISF v bloku, počet různých korekcí a průměry poklesu a dávky. Snímky z různých dnů mohou znovu zahrnovat stejné korekce, proto jejich počty nejsou nezávislé a nelze je prostě sčítat. Migrace 0012 tento algoritmus ani použitelnost odhadu neověřuje. Viz [ISF](../medicina/isf.md) a [současná reference služby](../reference/backend/isf.md).

## 0013: původní schéma není dnešní úplný tokenový kontrakt

Původní `token String(64)` je povinný a má inline `unique=True`. Toto nepojmenované UNIQUE se v katalogu vede odděleně od výslovně vytvářeného `ix_report_tokens_token`. Druhý index míří na `expires_at`. `period_days` je rozsah obsahu zprávy; není to životnost odkazu. `expires_at` je povinný okamžik bez defaultu. Příznak `pdf_cached=false` neprokazuje existenci ani doručení PDF.

Dnešní model už má nullable legacy `token`, `token_hash`, revokaci a další pozdější pole. `generate_report` vytváří náhodný token, ukládá jeho SHA-256 hash a vypočte expiraci podle `settings.report_token_ttl_hours`; skutečné nastavení konkrétního prostředí tímto čtením zjištěno nebylo. `_validate_token` podle hashe vyžaduje `expires_at > now` a `revoked_at IS NULL`, jinak vrací chybu. Tyto kontroly nejsou DDL z roku zavedení 0013. Celý dnešní tok je v [životním cyklu reportu](reporty.md) a [uživatelském návodu sdílení](../uzivatel/report-a-sdileni.md).

Zrušení tabulky není zrušení všech již stažených kopií zpráv. Migrace ani její downgrade neprovádějí souborový cleanup nebo kontaktování držitelů odkazů.

## 0014: původní pseudojednotka a dnešní gramový snapshot

Původní tabulka obsahuje čas, popisek jednotky, počet kusů, poznámku a logické `hypo_event_id`. Na toto hypo číslo není FK; FK je pouze na uživatele. `Numeric(4,1)` u množství je typ s přesností a měřítkem, nikoli kontrola kladnosti nebo vhodného množství léčby. V migraci není převod na sacharidy.

Historická hlavička „nikdy gramy“ nepopisuje dnešní aplikaci. Současný model výslovně obsahuje `carbs_grams`, původ gramáže, typ sacharidu, klíč katalogové položky i pozdější sync a idempotency pole. Dnešní `_resolve_carbs` dává přednost explicitní gramáži, pak katalogovému výpočtu a pak legacy odhadu; pokud gramáž zjistit nelze, vrátí absenci. `log_rescue` uloží snapshot spolu s původními poli, commitne a zavolá následné zpracování. Žádná z těchto pozdějších hodnot nevznikne pouhým spuštěním 0014.

Zachování popisku původního záznamu a výpočetní gramáž jsou různé věci. Současný uživatelský postup vysvětlují [léčba hypo](../uzivatel/lecba-hypo.md) a [katalog](../uzivatel/katalog-lecby-hypo.md); technický tok je v [serverové evidenci](lecba-hypo-server.md). Tato kapitola nemění léčebné dávkování.

## 0015: dobrovolné údaje, povinná identita a programové defaulty

`user_profiles` má UNIQUE na `user_id`, tedy nejvýš jeden profil na uživatele. Hmotnost, výška, data, původní `insulin_type`, cíle a laboratorní údaje jsou nullable. Přes obecný komentář jsou však `id`, `user_id`, `created_at` a `updated_at` povinné. Řídí se skutečnou deklarací, nikoli větou v hlavičce.

Cíle `target_low=3.9` a `target_high=10.0` jsou serverové literály pro budoucí insert, pokud hodnotu vynechá. V kontextu profilu jde o mmol/l. Nejsou osobním doporučením léčby. Nullable explicitní SQL NULL je jiný stav než vynechaný sloupec s defaultem a nula je jiná hodnota než NULL. DDL nevynucuje pořadí cílů, kladnou hmotnost ani věcnou správnost dat. Dnešní API má samostatné vstupní validace.

Časová razítka mají insert default `now()`; tento modul nedefinuje on-update trigger. Současný `update_profile` používá `exclude_unset=True`, mění pouze přijatá pole, čas aktualizace nastavuje sám a commitne. Původní společný `insulin_type` odstraní už revize 0016. Její downgrade přidá nullable sloupec, ale nevrátí jeho dřívější obsah. Aktuální profil a práci s pery proto čtěte podle [současné profilové příručky](../uzivatel/profil-a-mereni.md), nikoli podle názvu historického sloupce.

## Provozní rozhodnutí a meze návratu

Při posuzování aktualizace správce rozlišuje verzi zdrojů, skutečně zaznamenanou revizi DB a související aplikační verzi. Tento dokument nevytváří nový protokol aplikované migrace. K vlastnímu postupu patří [nasazení backendu](../provoz/nasazeni-backendu.md), [první server](../instalace/prvni-server.md) a [zálohy a obnova](../provoz/backup-obnova-pruchod.md).

V těchto upgrade funkcích nejsou data backfillována. Downgrade ruší tabulky a může ztratit i údaje, které nelze znovu odvodit: potvrzení podezření, historii snímků, tokenové záznamy, ruční léčbu a profil. Návrat kontejnerového obrazu není obnova databázového obsahu. Nepřítomný index u 0014 může přerušit downgrade ještě před odstraněním tabulky. Žádná z pěti funkcí neprovádí zálohu nebo catch s opravou. Případné transakční zachování při konkrétní chybě závisí na skutečné cestě a DB; není zde naměřeným výsledkem.

## Rozsah důkazu a příklady

Všechny zdroje, SHA, rozsahy, parametry, deklarace, defaulty a omezení jsou v [úplné referenci](../reference/backend/migrace-vysledku-a-profilu-0011-0015.md). Její [32 syntetických scénářů](../reference/backend/migrace-vysledku-a-profilu-0011-0015.md#neprovedene-priklady) je statický očekávaný výklad a má stav NOT_EXECUTED. Nejde o integrační test, pacientská data ani důkaz klinické validace. Pracovní časová osa zachovává historické zdrojové změny; aktivní výklad zde popisuje poslední doložené vztahy.
