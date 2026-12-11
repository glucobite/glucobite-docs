# Migrace korekcí, idempotence, záloh a kotev 0090–0094

[Technická příručka](README.md) · [17 vlastních migračních funkcí](../reference/backend/migrace-korekce-idempotence-0090-0094.md) · [Start serveru](start-serveru.md) · [Nasazení backendu](../provoz/nasazeni-backendu.md)

Migrace mění databázový tvar, nikoli sama funkční chování telefonu nebo výpočetní úlohu. Řetězec **0090 → 0094** zakládá úložiště jednotlivých odvozených ISF korekcí, klientské identity rescue událostí, účtenky zásob a pomocná pole Oury, Libre a modelového stínu. Přítomný soubor nebo nový sloupec není důkaz aplikované migrace konkrétní instance.

Všechny níže popsané funkce byly posouzeny staticky podle celých pěti zdrojů. **Nebyl vykonán SQL, DB, import aplikace, parser, test, opravný skript, inference nebo telefonní průchod.** Příklady mají stav NOT_EXECUTED. [Matice vydání](../zmeny/vydani.md) odděluje aktuální zdroj a provozní doklady; staré verze APK nebo údaj „malá tabulka, rychlé“ z migračního komentáře nejsou dnešní zjištěný stav.

## Přehled změn a ztrát při návratu

| Revize | Upgrade | Downgrade | Co samo nenastane |
|---|---|---|---|
| 0090 | Nová `isf_korekce`: 14 polí, PK, dva FK CASCADE, UNIQUE dávky a index vlastníka/času | DROP index a tabulka, jen pokud tabulka existuje | Nevypočítá ISF, nesnímá klinická data a nenaplní historii. Znovuzaložení není záruka stejného přepočtu. |
| 0091 | Nullable `rescue_events.idempotency_key` a nezávisle unique index `(user_id, idempotency_key)` | Nezávisle index, pak sloupec; události zůstanou | Nenahradí chybějící klientské klíče a samo nevrací HTTP replay. |
| 0092 | Prázdné `supply_operation_receipts`: 6 polí, FK k zásobě a UNIQUE zásoba/klíč | DROP účtenková tabulka pokud je přítomná | Nemění quantity a nevrací dřívější odečet nebo doplnění. |
| 0093 | Nullable `score_legacy_readiness` u Oury, pak `sensor_absent_since` u Libre, každý po guardu | Nejprve Libre čas, potom Oura záložní číslo, každý po guardu | Nezálohuje score, nespouští opravu, nečte API a nezjišťuje přítomnost senzoru. |
| 0094 | Šest nullable polí `anchor_*` v modelovém stínu, každý po guardu | Šest polí v obráceném pořadí | Nevybírá CGM zdroj, nepočítá hash/max času a nedoplňuje realitu. |

## Tři druhy existence guardu

**Tabulka v 0090 a 0092:** `_table_exists()` kontroluje jen jméno. Přítomná tabulka vede k návratu celého upgrade, takže chybějící index nebo constraint na neúplné tabulce neopravil. U 0090 downgrade při přítomné tabulce rovnou zkusí DROP očekávaného indexu; pokud index chybí, může selhat před DROP TABLE. U 0092 není zvláštní DROP indexu, tabulka nese constraint sama.

**Sloupec a index v 0091:** `_insp()` poskytne inspektor. `_column_exists()` čte sloupce, `_index_exists()` indexy; každý nejprve prověří existenci tabulky. Dva guardy upgradu jsou nezávislé. Pokud sloupec existuje a index chybí, index se přesto vytvoří. Pokud stejnojmenný index existuje s jinými sloupci nebo bez unique, kontrola to nerozpozná a neopraví. CREATE indexu nemusí uspět nad již duplicitními neprázdnými klíči; funkce data nepředčistí.

**Parametrický sloupec v 0093 a 0094:** `_column_exists(table: str, column: str)` má dva povinné argumenty bez defaultů a vlastní validace. Smyčka dodává konkrétní názvy z deklarací. Chybějící tabulka dává False a následný ADD COLUMN se zkusí; tabulku helper nezakládá. Existující pole špatného typu vede k přeskočení podle jména. 0093 prochází dvě tabulky, 0094 šest polí jedné tabulky. Upgrade jde dopředu, downgrade obráceně.

Existence není atomická rezervace objektu ani kontrola obsahu. Všechna těla jsou synchronní, bez vlastního await, commitu, retry, catch nebo startup zámku. Při chybě pozdější položky už mohly být vystaveny dřívější operace, ale jejich commit/rollback nelze bez vnějšího kontextu tvrdit. Vlastní délku DDL nebo čekání na lock tyto funkce neomezují; CREATE indexu zde nemá výslovný concurrent režim.

Alembic řadí revision/down_revision z 0089 přes tento celek do následujícího uzlu. Standardní startup volá upgrade head ve vlákně pod samostatným advisory lockem `(4205, 0)` a env.py má transakční obal. To je již připnutý same-SHA kontext, nikoli nový běh. Samostatná ruční správa automaticky nezískává aplikační lock a inspekční helper potřebuje inspektovatelný bind; existence offline větve sama není ověřený provoz bez DB. [Start](start-serveru.md) a [nasazení](../provoz/nasazeni-backendu.md) mají vlastní průchod.

## Odvozená korekce není ruční parametr ani denní snímek

`isf_korekce` v 0090 je řádek jedné uložené čisté korekce s unikátním `insulin_dose_id`. Nejde o ruční nastavení ISF a není to tabulka denních snímků `isf_estimates`. Dvě FK jsou samostatné: existence dávky a účtu sama nevyjadřuje shodu jejich vlastnictví. Dnešní `odhad_isf` ve vymezeném dotazu kontroluje vlastníka korekce i připojené dávky a vylučuje smazané/prostřikové dávky.

`calculate_isf_from_corrections` teprve v pozdějším běhu vyhodnotí vstupy, provede upsert podle dávky a v přepočítaném okně odstraní odvozené řádky, které už pravidly neprošly. Migrace žádný takový běh nezakládá. `calculated_at` má DB INSERT default `now()`, nikoli důkaz zde uskutečněného výpočtu. Float pole nemají v tomto DDL CHECK prahů nebo finity. Výpočtová pravidla a jejich meze patří ke [stávající kartě ISF](../medicina/isf.md), nikoli k novému algoritmu vytvořenému přejmenováním migrace.

Downgrade ztratí odvozené hodnoty včetně jejich kontextu. Možnost pozdějšího přepočtu závisí na zachovaných dávkách, jídlech, CGM, parametrech a aktuálních pravidlech; není automaticky zaručená a nemusí vrátit shodnou historickou sadu. Odvozený charakter dat není důkaz anonymity nebo neomezené obnovitelnosti.

## Jedinečný klíč není celá aplikační idempotence

V 0091 klíč platí v rámci uživatele, v 0092 v rámci jedné zásoby. Rescue klíč je nullable a zpětně se nedoplňuje. Současný rescue router ořízne klientský řetězec a prázdný/příliš dlouhý nebo neřetězcový údaj převede na None; při None nejde keyed replay cestou. S neprázdným klíčem vrací dřívější vlastní událost včetně soft-smazané. Při souběhu používá savepoint a po kolizi hledá původní záznam. Tuto politiku nevykonává migrace indexu. [API rescue](../api/operace/rescue.md) popisuje skutečný kontrakt.

Zásobový `_apply_supply_operation` nejprve ověří a zamkne vlastní zásobu, zkontroluje účtenku, porovná operation a amount a teprve bez replay provede pohyb a vloží účtenku se společným commitem. Jiná operace nebo částka se stejným klíčem může dát 409. Bez klíče se účtenka neukládá. DDL pouze definuje tabulku a UNIQUE, nemá CHECK `consume/restock`, nezajišťuje doménovou kladnost amount a nezamyká zásobu. [Zásoby](zasoby.md) a [API](../api/operace/supplies.md) mají vlastní funkční výklad.

Odstraněním účtenek se provedený pohyb zásob neodvolá. Opětovné vytvoření prázdné tabulky neobnoví doklad, že dřívější klíč už byl použit. Stejně ztráta rescue klíčů neodstraňuje léčebné události, ale ztrácí identitu pro opakování požadavků. Tento list není tvrzením o pozorovaném zdvojení konkrétního uživatele.

## Záložní skóre a senzorový čas

0093 pouze přidá nullable místo bez defaultu. Oprava skóre není součástí migrace: vymezený opravný skript může nejprve vytvořit vlastní zálohový soubor a potom podmíněným UPDATE zapsat původní score do záložního pole a nové skóre do score. **Dnešní průběžný sync navíc má `_zalohuj_historickou_pripravenost`**, který při svých podmínkách vyplní dosud prázdnou zálohu před dalšími změnami; původní modelový komentář o jediném zapisovači se proto nebere jako úplný seznam současných cest. Žádný opravný skript, zálohový JSON nebo Oura API se zde nespouštěl/nečetl. [Oura synchronizace](oura-synchronizace.md).

Libre `_with_absence` při neznámém stavu čas nemění, při prvním známém „není“ nastaví now, při pokračujícím „není“ jej neposune a při známém návratu senzoru jej v objektu vymaže. Caller první nově zjištěnou absenci commitne ještě před načtením grafu; následný rollback chyby grafu tento dřívější commit nevrací. Vymazání při návratu senzoru samo tento časný commit nevyvolává: čeká na pozdější úspěšný commit a chyba grafu je může rollbacknout. NULL proto není samo důkaz přítomného senzoru. Migrace sama žádnou z těchto větví nespouští. [Serverové Libre](libre-server.md) vykládá vlastní guardy a poller.

Downgrade jde nejprve přes Libre čas a potom zahodí Oura zálohu. **Neprovádí obnovovací UPDATE score ze zálohy** a nemá kontrolu, že existuje jiná použitelná kopie. Při odstranění jediné záložní hodnoty se tento doklad ztratí; nejde o zde pozorovaný incident. Návrat aplikace nebo pozdější nullable ADD takovou hodnotu nevytvoří.

## Kotva stínu není nový výběr zdroje

Šest polí v 0094 uchovává důvod rozhodnutí, textové ID bodu, zdroj, čas měření, odvozený čas dostupnosti a textový otisk klíče senzoru. Žádný nový FK na reading, HASH CHECK nebo generated výraz `max(...)` se nedeklaruje. Typ String(64) neověřuje, že uvnitř je právě SHA-256 hex nebo že odkaz existuje. Samotné pole nezaručuje anonymizaci.

Dnešní `_anchor_columns` vytváří tyto hodnoty ze zvoleného kontraktu; bez selected má důvod a ostatní položky None. Následující část `run_shadow_cycle` může doplnit available_at jako max času měření a created_at příjmu. `_construct_anchored_label` bez kotvy vrací `legacy_no_anchor`, bez reading ID vrací abstenci a při nejednoznačné/změněné kotvě vrací neznámý výsledek. Tato aplikační logika není vykonána přidáním sloupce. [Model A](model-a.md) má již vlastní rozsah, verze a omezení.

Po downgrade shadow řádky zůstanou, ale původní kotevní fakta jsou pryč. Znovupřidání nullable polí nevytvoří původní rozhodnutí a nedokládá nový správný label. Migrace neslibuje dostupnou inferenci, aktuální aktivaci modelu nebo klinickou validitu.

## Příprava změny a význam úspěchu

Správce určí skutečný migrační uzel a kompatibilní kód podle [instalace](../instalace/prvni-server.md) nebo [nasazení](../provoz/nasazeni-backendu.md). Připraví odpovídající vlastní [zálohu a obnovovací plán](../provoz/zalohy.md); před destruktivním návratem rozliší konkrétní ztrácené údaje a skutečně zachovanou kopii. Tady se žádný takový provozní průchod neprovedl.

Existující tabulka či stejné jméno pole není přejímka její struktury. Při chybě je třeba určit skutečnou fázi a transakční stav; slepé opakování těla nebo posun čísla Alembicu nejsou obecná oprava. Úspěšné schéma a úspěšný následný výpočet, API replay nebo doplnění reality jsou různé důkazy. Smazané hodnoty návrat image nevrací.

<a id="migrace-ci-priklady"></a>
## Čtyřicet čtyři syntetických příkladů — NEPROVEDENO

Všechny příklady jsou ručně odvozené, mají stav **NOT_EXECUTED** a žádný symbolický katalog nebo zástupná hodnota nevznikla ve skutečné DB.

| Příklad / revize | Syntetický vstup | Očekávání podle zdroje |
|---|---|---|
| MIG-CI-01 / 0090 | {"explicit_arguments": {}, "schema": "Inspector.has_table(\"isf_korekce\") by v hypotetickém podporovaném online bindu vrátil True; tabulka je přítomná."} | True, protože has_table("isf_korekce") vrací True. |
| MIG-CI-02 / 0090 | Tabulka chybí. | False, žádné DDL. |
| MIG-CI-03 / 0090 | {"explicit_arguments": {}, "schema": "isf_korekce chybí; users.id a insulin_doses.id existují a jsou použitelné pro FK. Hypotetický online bind dovoluje uvedené DDL."} | None po uvedených krocích: Pokud _table_exists vrátí True, návrat bez opravy. Jinak CREATE TABLE se 14 poli, PK, dvěma FK CASCADE a UNIQUE insulin_dose_id; nakonec index ix_isf_korekce_user_ts na user_id,dose_timestamp. |
| MIG-CI-04 / 0090 | Tabulka stejného jména existuje, ale nemá index nebo má jiný sloupec. | Návrat bez opravy struktury. |
| MIG-CI-05 / 0090 | {"explicit_arguments": {}, "schema": "isf_korekce i ix_isf_korekce_user_ts jsou přítomné; hypotetické DROP nejsou odmítnuty závislostí ani oprávněním."} | None po uvedených krocích: Při nepřítomné tabulce return. Jinak DROP pojmenovaného indexu a potom DROP TABLE isf_korekce. |
| MIG-CI-06 / 0090 | Tabulka existuje, očekávaný index chybí. | Pokus DROP INDEX může vyvolat výjimku před DROP TABLE; trvalost řeší vnější transakce. |
| MIG-CI-07 / 0091 | {"explicit_arguments": {}, "schema": "op.get_bind by předal podporovaný hypotetický SQLAlchemy Connection do sa.inspect; nejde o None ani skutečné otevřené spojení."} | Objekt inspektoru nad podporovaným bindem, ne Boolean nebo událost. |
| MIG-CI-08 / 0091 | Bind není podporovaný pro inspekci. | Knihovní chyba propaguje bez náhradního inspektoru. |
| MIG-CI-09 / 0091 | {"explicit_arguments": {}, "schema": "rescue_events existuje; get_columns(\"rescue_events\") obsahuje mapu {\"name\":\"idempotency_key\"}."} | True, protože jméno idempotency_key je v get_columns přítomné. |
| MIG-CI-10 / 0091 | rescue_events tabulka chybí. | False před get_columns. |
| MIG-CI-11 / 0091 | {"explicit_arguments": {}, "schema": "rescue_events existuje; get_indexes(\"rescue_events\") obsahuje mapu {\"name\":\"uq_rescue_events_user_idempotency_key\"}."} | True, protože pojmenovaný index je v get_indexes přítomný; jeho definice se neověřuje. |
| MIG-CI-12 / 0091 | Index stejného jména existuje, ale má jiný seznam nebo není unique. | True podle jména, vlastnosti nejsou porovnány. |
| MIG-CI-13 / 0091 | {"explicit_arguments": {}, "schema": "rescue_events s user_id existuje, ale idempotency_key a index uq_rescue_events_user_idempotency_key chybějí. Hypotetický bind dovoluje ADD a CREATE."} | None po uvedených krocích: První nezávislý guard: pokud sloupec chybí, ADD idempotency_key String(100) NULL s komentářem. Druhý guard: pokud index chybí, CREATE UNIQUE index na user_id,idempotency_key. Nejde o návrat celého těla při existujícím sloupci. |
| MIG-CI-14 / 0091 | Sloupec existuje, pojmenovaný index chybí. | První ADD se přeskočí, CREATE UNIQUE index se přesto zkusí. |
| MIG-CI-15 / 0091 | {"explicit_arguments": {}, "schema": "rescue_events má idempotency_key i uq_rescue_events_user_idempotency_key; hypotetické DROP nejsou odmítnuty závislostí ani oprávněním."} | None po uvedených krocích: Pokud _index_exists, DROP INDEX. Potom nezávisle pokud _column_exists, DROP COLUMN idempotency_key. V obou guardech se zvlášť získává inspektor. |
| MIG-CI-16 / 0091 | Index chybí, sloupec existuje. | DROP INDEX se přeskočí, sloupec se samostatně odstraní. |
| MIG-CI-17 / 0092 | {"explicit_arguments": {}, "schema": "Inspector.has_table(\"supply_operation_receipts\") by v hypotetickém podporovaném bindu vrátil True."} | True, protože has_table("supply_operation_receipts") vrací True. |
| MIG-CI-18 / 0092 | Účtenková tabulka chybí. | False bez datové operace. |
| MIG-CI-19 / 0092 | {"explicit_arguments": {}, "schema": "supply_operation_receipts chybí; user_supplies.id existuje a je použitelná pro FK. Hypotetický bind dovoluje CREATE TABLE."} | None po uvedených krocích: Při existující tabulce návrat; jinak CREATE šest polí, PK id, FK supply_id na user_supplies s CASCADE a UNIQUE(supply_id,idempotency_key). |
| MIG-CI-20 / 0092 | Existuje stejnojmenná neúplná účtenková tabulka. | Návrat bez doplnění chybějícího constraintu/pole. |
| MIG-CI-21 / 0092 | {"explicit_arguments": {}, "schema": "supply_operation_receipts existuje; hypotetický DROP není odmítnut další závislostí ani oprávněním."} | None po uvedených krocích: Pokud has_table vrátí True, op.drop_table(TABLE); jinak jen návrat. Constraints se odstraňují s tabulkou, není zvláštní DROP INDEX. |
| MIG-CI-22 / 0092 | Tabulka neexistuje. | Návrat bez DROP. |
| MIG-CI-23 / 0093 | {"explicit_arguments": {"table": "oura_daily_sleep", "column": "score_legacy_readiness"}, "schema": "oura_daily_sleep existuje; get_columns(\"oura_daily_sleep\") obsahuje mapu {\"name\":\"score_legacy_readiness\"}."} | True, protože score_legacy_readiness je ve sloupcích oura_daily_sleep. |
| MIG-CI-24 / 0093 | table=oura_daily_sleep, column=score_legacy_readiness, tabulka existuje bez pole. | False, bez validace skóre. |
| MIG-CI-25 / 0093 | {"explicit_arguments": {}, "schema": "oura_daily_sleep a libre_connections existují, ale chybí score_legacy_readiness i sensor_absent_since. Hypotetický bind dovoluje oba ADD."} | None po uvedených krocích: COLUMNS prochází dopředu: nejprve oura_daily_sleep.score_legacy_readiness Integer, potom libre_connections.sensor_absent_since DateTime(timezone=True). Pro každou dvojici table/column po vlastním guardu případně ADD nullable pole s komentářem. |
| MIG-CI-26 / 0093 | Oura záložní pole existuje, Libre čas chybí, obě tabulky existují. | Oura se přeskočí a přidá se pouze Libre čas. |
| MIG-CI-27 / 0093 | {"explicit_arguments": {}, "schema": "oura_daily_sleep.score_legacy_readiness a libre_connections.sensor_absent_since jsou přítomné; hypotetický bind dovoluje oba DROP."} | None po uvedených krocích: Projde reversed(COLUMNS): nejdřív Libre sensor_absent_since, potom Oura score_legacy_readiness; každé pole odstraní jen při shodě jména. |
| MIG-CI-28 / 0093 | Libre čas chybí, Oura záloha existuje. | První položka se přeskočí, poté se zahodí Oura záloha bez obnovy score. |
| MIG-CI-29 / 0094 | {"explicit_arguments": {"table": "model_a_shadow_predictions", "column": "anchor_decision"}, "schema": "model_a_shadow_predictions existuje; get_columns obsahuje mapu {\"name\":\"anchor_decision\"}."} | True, protože anchor_decision je ve sloupcích model_a_shadow_predictions. |
| MIG-CI-30 / 0094 | table=model_a_shadow_predictions je nepřítomná. | False; následný upgrade by tabulku sám nevytvořil. |
| MIG-CI-31 / 0094 | {"explicit_arguments": {}, "schema": "model_a_shadow_predictions existuje, ale chybí všech šest anchor_* polí COLUMNS. Hypotetický bind dovoluje všechny ADD."} | None po uvedených krocích: COLUMNS dopředu: anchor_decision, anchor_reading_id, anchor_source, anchor_timestamp, anchor_available_at, anchor_sensor_key_sha256. Pro každé pole samostatný helper(TABLE,column); chybějící přidá nullable s typem a komentářem. |
| MIG-CI-32 / 0094 | anchor_decision existuje, dalších pět polí ne. | První přeskočí, doplní dalších pět po pořadí deklarace, bez výpočtu kotev. |
| MIG-CI-33 / 0094 | {"explicit_arguments": {}, "schema": "model_a_shadow_predictions má všech šest anchor_* polí COLUMNS; hypotetický bind dovoluje všechny DROP."} | None po uvedených krocích: reversed(COLUMNS): hash senzoru, available_at, timestamp, source, reading_id a decision; každé jen pokud je jméno nalezeno. |
| MIG-CI-34 / 0094 | Žádné ze šesti polí není přítomné. | Všechny guardy vedou k přeskočení, bez DROP COLUMN. |
| MIG-CI-35 / 0090 | Tabulka odvozených korekcí byla odstraněna a znovu založena. | Je prázdné úložiště bez seed; migrace neprojde žádné historické okno. Budoucí přepočet vyžaduje dostupné vstupy a platná pravidla. |
| MIG-CI-36 / 0090 | Existuje účet A a dávka účtu B, obě FK identity jsou samostatně platné. | DDL dvěma oddělenými FK nevynucuje shodu vlastnictví; aktuální odhad dotazuje obě user_id podmínky. Tady se žádný řádek nevkládal. |
| MIG-CI-37 / 0091 | Před CREATE UNIQUE už existují dvě stejné neprázdné dvojice user_id/klíč. | Tělo nepředčistí data; index může selhat. Původní komentář o samých NULL není obecný důkaz každého částečného schématu. |
| MIG-CI-38 / 0091 | Klient klíč neposlal nebo poslal prázdný/příliš dlouhý. | Dnešní router normalizuje na None a neprovádí keyed replay. Migrace starým řádkům klíče nevymyslí. |
| MIG-CI-39 / 0092 | Stejná vlastní zásoba a klíč dorazí s jiným operation nebo amount. | DDL ukládá unikátní pár; dnešní aplikační cesta může vrátit 409 podle účtenky. Migrace HTTP/operaci nevykoná. |
| MIG-CI-40 / 0092 | Předchozí consume změnil quantity; smaže se pouze účtenková tabulka. | Quantity se tímto tělem nevrátí. Po opětovném CREATE chybí původní důkaz replay. |
| MIG-CI-41 / 0093 | Oura row score=83 existuje před upgrade. | Nové záložní pole je nullable bez backfillu; samotný upgrade do něj 83 nezkopíruje. |
| MIG-CI-42 / 0093 | Záložní pole obsahuje jedinou zachovanou starou hodnotu a přijde downgrade. | Tělo ji nevrátí do score ani neexportuje; odstraní ji. Je to zdrojově podmíněná ztráta, ne pozorovaný incident. |
| MIG-CI-43 / 0093 | sensor_absent_since je NULL. | Nelze z toho samotného rozhodnout přítomen vs neznámo. Poller má samostatnou tříhodnotovou logiku a čas zde nezjišťovala migrace. |
| MIG-CI-44 / 0094 | Starý shadow řádek dostane po upgrade šest NULL. | Migrace nevybírá nový bod. Dnešní vymezený label helper bez rozhodovací kotvy vrací legacy_no_anchor místo vymyšlené reality; běh fillu se neprovedl. |
