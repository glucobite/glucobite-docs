# Migrace potravin, korekčních polí a vazeb 0026–0030

[Technická příručka](README.md) · [Všech deset funkcí a katalogy](../reference/backend/migrace-potraviny-korekce-vazby-0026-0030.md) · [Aktualizace backendu](../provoz/nasazeni-backendu.md) · [První server](../instalace/prvni-server.md)

Tento blok zakládá sdílenou potravinovou cache, přidává dva dobrovolné korekční údaje, jednorázově odvodí kontextové skupiny IOB a připravuje vazbu dávky na konkrétní jídlo. Migrace mění schéma a v jednom kroku také uložené odvozené pole. Neprovádí osobní léčbu, klinickou validaci nebo skutečné načtení výrobků.

Výklad je zdrojově ověřený. Aplikace, importy, SQL, DB, testy, sítě, zařízení, build a nasazení nebyly v dokumentační práci provedeny. Samotný soubor, SQL výpis nebo komentář není nový důkaz provedení na konkrétní instanci.

## Řetězec a typy účinků

Alembic řadí `0025 → 0026 → 0027 → 0028 → 0029 → 0030 → 0031` podle revizních metadat. Dnešní startup používá `command.upgrade` v executoru pod vlastním `startup_migration_lock`; `env.py` poskytuje online transakční kontext nebo offline emitování. Ruční spuštění automaticky nepřebírá každý startup zámek.

Všech deset funkcí má nula formálních parametrů a anotovaný návrat `None`. Používají implicitní `op` kontext. Modulové funkce nemají vlastní catch, retry nebo mutex; jen některé konkrétní SQL příkazy mají existenci guard. Žádná délka běhu, skutečný zámek nebo transakční návrat instance zde nebyly naměřeny.

| Revize | Strukturální/datový krok | Co sama neprovádí |
|---|---|---|
| 0026 | `pg_trgm`, `public_foods` a čtyři indexy | Nestahuje OFF/USDA/BLS, neseeduje a neověřuje výživu |
| 0027 | Nullable `target_postmeal` v profilu | Nevybírá osobní cíl ani nepočítá korekci |
| 0028 | Nullable `isf_manual` v profilu | Nenahrazuje klinické zjištění ISF a nevolí jeho prioritu |
| 0029 | Nullable bucket, skutečný SQL CASE backfill, index | Nevytváří průběžný trigger ani osobní dávku |
| 0030 | Nullable meal-event FK a index na dávce | Dávky nepáruje, nesnapshotuje sacharidy a nepočítá IOB |

Celkem 24 sloupců a osm constraintů/indexů: jedna PK, jedna FK, šest indexů. Žádný UNIQUE nebo CHECK tento blok nezavádí. Katalog má 30 revizních/importovaných deklarací a 26 přesně seřazených DDL/SQL kroků. Šest `op.execute` ve zdroji zahrnuje jednu extension žádost, čtyři raw indexové SQL kroky a jeden datový UPDATE. V rámci dokumentace nebyl vykonán žádný z nich.

## 0026: sdílená cache potravin a vyhledávací infrastruktura

`public_foods` je společná cache, nikoli osobní katalog uživatele. Nemá `user_id`. Povinné jsou základní jméno, zdroj a programový confidence štítek; ostatní výživové hodnoty mohou chybět. Sacharidy, tuk, bílkoviny, vláknina a cukry jsou na 100 g; energie v kcal na 100 g. Porce má zvláštní hmotnost a popis. Nula není chybějící gramáž a údaj na 100 g není automaticky hodnota celé porce.

Default `confidence="C"` je programová značka kvality, nikoli nezávislé ověření správnosti výrobku nebo vhodnosti pro osobní léčbu. `source` nemá serverový default ani enum. Dnešní writer může použít vlastní zdrojový fallback, ale ten není vlastností tohoto DDL. Razítka mají insert `now()`; aktualizační čas dnešní writer nastavuje zvlášť.

Upgrade nejprve požaduje `CREATE EXTENSION IF NOT EXISTS pg_trgm`. Komentář „if available“ není catch nebo alternativa: není-li vytvoření možné, chyba může propagovat před dalšími kroky. Potom vytvoří tabulku, částečný barcode index a source index. Dva další GIN indexy používají `gin_trgm_ops` nad `name` a `name_cs`; český má predicate `name_cs IS NOT NULL`.

Barcode index má predicate `barcode IS NOT NULL` a **není UNIQUE**. Samotné schéma tedy negarantuje jedinečný EAN/UPC. Dnešní `_upsert_food` vyhledává podle barcode nebo omezené kombinace jména, zdroje a source_id; jsou to aplikační větve, nikoli nová UNIQUE omezení. Stejný název není bez dalšího stejný výrobek.

Pouze extension a dvě raw GIN tvorby mají `IF NOT EXISTS`. Tabulka ani dva Alembic indexy tento guard nemají. Kód neporovnává definici objektu stejného existujícího jména. Celý upgrade se tím nestává obecně bezpečným opakováním.

Dnešní `_lokalni_hledani` používá ILIKE a další textové podmínky, takže popis současného readeru neznamená, že migrační extension žádost lze ignorovat. Čtecí endpointy jsou oddělené od administračního seed vstupu. Podrobný tok je v [cache potravin](cache-potravin.md), [serverových potravinách](potraviny-server.md) a [uživatelském vyhledávání](../uzivatel/potraviny-a-katalog.md).

Downgrade odstraňuje dva raw GIN indexy s `IF EXISTS`, potom source/barcode indexy a tabulku. **Nemaže `pg_trgm` extension.** Neobnovuje cache z providerů a negarantuje, že nové načtení nebo seed vrátí přesně dřívější obsah.

## 0027: historický název pole není současné časové omezení

`target_postmeal` je nullable Float bez serverového defaultu nebo CHECK. Samotná migrace nevyplňuje osobní cíl a nepočítá průměr dolní/horní hranice.

Dnešní `_vyber_korekce` používá toto pole jako korekční cíl pro korekce po jídle, nalačno i v noci. Historický komentář „2–3 h po jídle“ proto není poslední platný rozsah. Když je pole vyplněné, reader použije jeho hodnotu; jinak má vlastní aplikační výběr ze středu cílového rozmezí s fallbacky. To nejsou SQL defaulty přidaného sloupce.

Hodnota je v mmol/l. Současné profilové API má vlastní vstupní meze a partial update. Tyto meze nejsou CHECK v původní migraci. Doplnění pole nebo fallbacku není individuální léčebné doporučení. Viz [profil](../uzivatel/profil-a-mereni.md) a [korekce a pero](korekce-a-pero.md).

## 0028: ruční ISF není automaticky dnešní nejvyšší priorita

`isf_manual` je nullable Float v mmol/l na U, bez serverového defaultu, CHECK nebo výpočtu. Migrace neověřuje, kdo hodnotu stanovil, a neprovádí pravidlo 100/TDD. Nezadaná hodnota není nula.

Dnešní reader přeskočí nekladný ruční údaj. `vyber_isf` používá aktuální pořadí použitelný blok dne, použitelný celodenní odhad, ruční údaj a teprve podmíněný fallback; noční větev má další vlastní pravidlo. Staré commitové shrnutí „manual > computed“ se proto nepřenáší do aktivní příručky. Celý klinický algoritmus se touto migrační kapitolou znovu nedefinuje; navazuje na [ISF](../medicina/isf.md) a stávající dávkovací výklad.

Downgrade těchto dvou profilových polí je prosté odstranění sloupce. Nové přidání nepřinese původní osobní hodnotu ani doložení jejího původu.

## 0029: jednorázový backfill skupiny IOB

Tato migrace kromě schématu opravdu obsahuje datový UPDATE. Po přidání `iob_cluster_bucket String(10) NULL` vyhodnotí existující `iob_before`:

| Vstupní kontext IOB | Výsledek CASE |
|---|---|
| SQL NULL | SQL NULL |
| Méně než 0.5 U | `low` |
| Od 0.5 U včetně do méně než 2.0 U | `medium` |
| Od 2.0 U včetně | `high` |

Přesná hranice 2.0 patří **high**. Historické shrnutí „high > 2.0“ tuto rovnost nepopisuje správně. SQL nemá spodní mez, takže syntetické záporné IOB také spadá do low; tato skutečnost není léčebný pokyn ani fyziologická validace.

UPDATE nemá WHERE podle uživatele, LIMIT nebo dělení po dávkách. Při provedení požaduje odvození pro všechny tehdejší řádky tabulky a může zapisovat/zamykat mnoho dat. Skutečný počet řádků a délka běhu se zde nezjišťovaly. Není to trigger pro budoucí protokoly.

Nakonec se tvoří index `(meal_id,user_id,iob_cluster_bucket)`. Nejde o UNIQUE nebo enum. Dnešní `build_protocol` volá `_iob_skupina` se stejnými hranicemi; dávkovací reader používá skupinu pro vlastní podmíněný výběr historie. To je návaznost existujícího `CALC-DAVKA`, nikoli nový klinický algoritmus založený pouhým přepsáním migračního CASE.

Downgrade odstraní index a odvozené pole; `iob_before` a celé protokoly tím sám nemaže. Nový backfill nemusí rekonstruovat původní odvozený stav, pokud se vstupy mezitím změnily.

## 0030: FK připraví vazbu, párování provádí aplikace

`insulin_doses.meal_event_id` je nullable Integer. Upgrade nejprve přidá pole, potom pojmenovanou FK na `meal_events.id` s `ON DELETE SET NULL` a index tohoto pole. Žádná historická dávka se tím sama nenaváže.

SET NULL zachovává dávku při odstranění odkazované události; neznamená smazání dávky. FK není UNIQUE, takže sama nezakazuje více dávek k jednomu jídlu. A neověřuje, že událost patří témuž uživateli; to je podmínka aplikačních volajících.

Dnešní `set_dose_meal_link` nastavuje FK a současně později přidaný sacharidový snapshot. Automatické callery filtrují účet a podle větve používají linkovací zámky. Založení FK tyto současné aplikační podmínky neprovádí. Snapshot sloupce nevytváří původní 0030.

Aktuální matched IOB reader používá stejný `calculate_iob_at_time` a účinné parametry jako celkový IOB nad odpovídající podmnožinou dávek. Historický vlastní lineární výpočet z commitového popisu proto není dnešní model. Detailní význam doporučení a informativního rozpadu se řídí stávající [dokumentací IOB](../medicina/iob.md) a [omezením aktivního inzulinu](bolus-omezeni-iob.md); tato migrace nic nepočítá.

Downgrade ruší nejdřív index, pak přesně pojmenovanou FK a nakonec sloupec. Primární dávky a jídla tato funkce sama nezahazuje, ale jejich uložené vazby se mohou ztratit. Novější závislosti je nutno vrátit dříve v řetězci; starý modul je nezná.

## Provozní hranice a ověření

Strukturální návrat není obnova obsahu. Před konkrétní aktualizací nebo návratem se musí sladit aplikace a skutečný revizní stav a použít odpovídající [provozní postup](../provoz/nasazeni-backendu.md), [první server](../instalace/prvni-server.md) a [zálohy/obnova](../provoz/backup-obnova-pruchod.md). Návrat kontejnerového obrazu nevrací odstraněnou cache, osobní cíle nebo linky.

[Všech deset karet](../reference/backend/migrace-potraviny-korekce-vazby-0026-0030.md) doplňuje úplné katalogy včetně extension, raw SQL indexů a backfillu a [36 neprovedených příkladů](../reference/backend/migrace-potraviny-korekce-vazby-0026-0030.md#neprovedene-priklady). Všechny příklady jsou **NOT_EXECUTED**, bez skutečných dat. Git datum v pracovní časové ose je důkaz zdrojového vývoje, nikoli běhu migrace nebo klinické validace.
