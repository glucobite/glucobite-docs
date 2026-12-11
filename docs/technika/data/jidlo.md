# Katalog, jídla a návrhy

[Datový model](README.md) · [Technická příručka](../README.md) · [API](../../api/README.md)

Vlastník: správce backendových dat. Platnost: [zdrojový snímek V1](../../zmeny/vydani.md). Role tabulek, význam polí a ORM deklarace byly přečteny; nebyla otevřena skutečná databáze. SQL schéma existující instalace závisí také na provedených migracích. Pole ve schématu samo nedokládá aktivní uživatelskou funkci; neaktivní, historické a výpočty nanečisto jsou označené v kontextu.

<a id="db-bolus-suggestions"></a>
## Návrh a přijetí dávky — `bolus_suggestions`

Uchovává kontext a výsledek kalkulačky. suggested_dose je návrh, actual_dose přijatý plán, observed_dose samostatné pozdější pozorování. Ani název actual_dose nedělá z řádku měření podaného inzulinu: skutečný záznam má tabulku insulin_doses a vlastní vazbu. Null actual_dose a nula nejsou totéž. Hodnoty nanečisto a historické sloupce nejsou automaticky aktivními vstupy návrhu.

Zdroj: `backend/models/bolus_suggestion.py::BolusSuggestion`. ID: `DB-bolus_suggestions`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `meal_protocol_id` | INTEGER; NULL ano | Vazba návrhu na kontextový protokol jídelní epizody. Vazba: `meal_protocols.id`; při DELETE `SET NULL`. | Bez deklarovaného defaultu/onupdate. |
| `meal_id` | INTEGER; NULL ano | Volitelná či povinná vazba na katalogové jídlo; není identifikátor konkrétní snědené události. Vazba: `meals.id`; při DELETE `SET NULL`. | Bez deklarovaného defaultu/onupdate. |
| `current_cgm` | FLOAT; NULL ano | Glykémie v mmol/l v roli popsané názvem; odvození a časové okno určuje příslušný výpočet. | Bez deklarovaného defaultu/onupdate. |
| `current_iob` | FLOAT; NULL ano | Modelovaný aktivní inzulin v U v příslušném okamžiku; není změřenou koncentrací inzulinu. | Bez deklarovaného defaultu/onupdate. |
| `current_trend` | VARCHAR(20); NULL ano | Slovní trend glykémie v okamžiku kontextu/výpočtu; není jeho číselná rychlost. | Bez deklarovaného defaultu/onupdate. |
| `midi_avg` | FLOAT; NULL ano | Použitý historický základ z podobných jídel v U; interpretace a filtry jsou v kalkulačce. | Bez deklarovaného defaultu/onupdate. |
| `midi_count` | INTEGER; NULL ano | Počet historických případů přijatých do daného základu MIDI. | Bez deklarovaného defaultu/onupdate. |
| `correction_dose` | FLOAT; NULL ano | Korekční složka návrhu/protokolu v U; pořadí omezení určuje kalkulačka. | Bez deklarovaného defaultu/onupdate. |
| `iob_adjustment` | FLOAT; NULL ano | Složka zohlednění IOB v U; znaménko a odečtení se musí číst podle konkrétního výpočtu. | Bez deklarovaného defaultu/onupdate. |
| `trend_adjustment` | FLOAT; NULL ano | Složka úpravy podle trendu v U. | Bez deklarovaného defaultu/onupdate. |
| `suggested_dose` | FLOAT; NULL ne | Původní návrh dávky v U. | Bez deklarovaného defaultu/onupdate. |
| `actual_dose` | FLOAT; NULL ano | Přijatý plán v U; null znamená dosud nepřijato a 0 přijatou nulovou hodnotu. Není dokladem injekce. | Bez deklarovaného defaultu/onupdate. |
| `override_amount` | FLOAT; NULL ano | Rozdíl přijatého plánu a návrhu v U podle potvrzovací cesty. | Bez deklarovaného defaultu/onupdate. |
| `observed_dose` | FLOAT; NULL ano | Pozdější pozorovaná dávka v U zaznamenaná odděleně od přijatého plánu; nepřepisuje actual_dose. | Bez deklarovaného defaultu/onupdate. |
| `strop_odkryt_at` | DATETIME (s pásmem); NULL ano | Čas explicitního odkrytí informace za stropem v návrhu. | Bez deklarovaného defaultu/onupdate. |
| `isf_used` | FLOAT; NULL ano | Citlivost použitá/odhadnutá v mmol/l/U; algoritmus a původ jsou v kartě ISF. | Bez deklarovaného defaultu/onupdate. |
| `target_used` | FLOAT; NULL ano | Glykemický cíl v mmol/l uložený u konkrétního výpočtu. | Bez deklarovaného defaultu/onupdate. |
| `midi_avg_new` | FLOAT; NULL ano | Alternativní základ MIDI uložený pro výpočet nanečisto; nezaměňovat s automaticky aktivním základem. | Bez deklarovaného defaultu/onupdate. |
| `kdy_pichnout_kod` | VARCHAR(16); NULL ano | Kód slovního výsledku doporučeného načasování aplikace u jídla. | Bez deklarovaného defaultu/onupdate. |
| `kdy_pichnout_min` | INTEGER; NULL ano | Časový údaj doprovázející výsledek načasování v minutách; význam kódu určuje směr/akci. | Bez deklarovaného defaultu/onupdate. |
| `kontext_aktivity` | JSONB; NULL ano | Strukturovaný JSONB snímek okolností aktivity použitých pro výklad návrhu nebo protokolu. | Bez deklarovaného defaultu/onupdate. |
| `davka_bplus` | FLOAT; NULL ano | Výsledek větve B+ nanečisto v U. | Bez deklarovaného defaultu/onupdate. |
| `iob_jidlo_pouzity` | FLOAT; NULL ano | IOB v U přiřazené jídelní a korekční části výpočtu podle příslušné větve. | Bez deklarovaného defaultu/onupdate. |
| `iob_korekce_pouzity` | FLOAT; NULL ano | IOB v U přiřazené jídelní a korekční části výpočtu podle příslušné větve. | Bez deklarovaného defaultu/onupdate. |
| `pen_dose_u` | FLOAT; NULL ano | Hodnota převedená na krok pera v U, uložená z výsledku na_pero. | Bez deklarovaného defaultu/onupdate. |
| `druh` | VARCHAR(16); NULL ano | Druh návrhu; default jidlo, samostatná korekce má vlastní cestu. | SQL: jidlo |
| `delayed_absorption` | BOOLEAN; NULL ano | Označení detekované či deklarované pozdní absorpce při návrhu. | SQL: false |
| `delayed_absorption_source` | VARCHAR(12); NULL ano | Původ rozhodnutí o pozdní absorpci v daném návrhu. | Bez deklarovaného defaultu/onupdate. |
| `suggested_second_dose` | FLOAT; NULL ano | Uložená navržená či potvrzená druhá dávka v U podle názvu. Samotný sloupec nepotvrzuje existenci aktuálního ovládacího prvku ani injekci. | Bez deklarovaného defaultu/onupdate. |
| `suggested_second_delay_min` | INTEGER; NULL ano | Uložený navržený odstup druhé dávky v minutách; použití závisí na současné větvi kalkulačky. | Bez deklarovaného defaultu/onupdate. |
| `actual_second_dose` | FLOAT; NULL ano | Uložená navržená či potvrzená druhá dávka v U podle názvu. Samotný sloupec nepotvrzuje existenci aktuálního ovládacího prvku ani injekci. | Bez deklarovaného defaultu/onupdate. |
| `confidence` | VARCHAR(20); NULL ano | Projektová kategorie důvěry výsledku či katalogového zdroje; škála a účel se liší podle tabulky, nejde o obecnou pravděpodobnost. | Bez deklarovaného defaultu/onupdate. |
| `guardrails_triggered` | JSONB; NULL ano | JSON seznam uplatněných omezení a vysvětlení podle kalkulačky. | SQL: [] |
| `outcome` | JSONB; NULL ano | JSON následného výsledku, nikoli samo potvrzení přijetí nebo podání. | Bez deklarovaného defaultu/onupdate. |
| `outcome_evaluated_at` | DATETIME (s pásmem); NULL ano | Čas následného vyhodnocení výsledku návrhu. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |

### Omezení a vazby

Model nemá samostatný blok `__table_args__`. PK, FK a omezení deklarovaná přímo na sloupcích nadále platí.

Odkazy na jiné tabulky: [meal_protocols](jidlo.md#db-meal-protocols), [meals](jidlo.md#db-meals), [users](ucet.md#db-users).

Odkazují sem: [insulin_doses](udalosti.md#db-insulin-doses).

<a id="db-meal-aliases"></a>
## Alternativní názvy jídla — `meal_aliases`

Pomáhá vyhledat jednu katalogovou položku více jmény. Vlastníka dědí přes meal_id; vlastní user_id nemá. Fyzický výmaz rodiče smaže aliasy kaskádou. Index normalizovaného aliasu není unikátní omezení a model sám nezakazuje stejný alias u více jídel.

Zdroj: `backend/models/meal_alias.py::MealAlias`. ID: `DB-meal_aliases`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `meal_id` | INTEGER; NULL ne | Volitelná či povinná vazba na katalogové jídlo; není identifikátor konkrétní snědené události. Vazba: `meals.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `alias` | VARCHAR(255); NULL ne | Alternativní název katalogové položky, případně jeho normalizovaná podoba pro hledání. | Bez deklarovaného defaultu/onupdate. |
| `alias_normalized` | VARCHAR(255); NULL ne | Alternativní název katalogové položky, případně jeho normalizovaná podoba pro hledání. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |

### Omezení a vazby

- `Index('ix_meal_aliases_meal_id', 'meal_id')`.
- `Index('ix_meal_aliases_normalized', 'alias_normalized')`.

Odkazy na jiné tabulky: [meals](jidlo.md#db-meals).

Odkazují sem: žádné deklarované FK.

<a id="db-meal-categories"></a>
## Kategorie katalogu — `meal_categories`

Osobní klasifikace jídel s normalizovaným názvem, barvou, ikonou a pořadím. Unikátnost je po účtu a normalizovaném názvu. is_active umožňuje stav neaktivní položky; fyzické odstranění kategorie nastaví vazbu položek katalogu na null. Uchovaný category_snapshot má jiný účel než živá vazba.

Zdroj: `backend/models/meal_category.py::MealCategory`. ID: `DB-meal_categories`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `name` | VARCHAR(100); NULL ne | Zobrazovaný název dané položky, nikoli automaticky unikátní technický klíč. | Bez deklarovaného defaultu/onupdate. |
| `name_normalized` | VARCHAR(100); NULL ne | Normalizovaná podoba názvu pro vyhledávání či unikátnost podle konkrétního modelu. | Bez deklarovaného defaultu/onupdate. |
| `color` | VARCHAR(7); NULL ano | Uživatelská barva kategorie nebo pera ve formátu příslušného API; není zdravotní klasifikace. | Bez deklarovaného defaultu/onupdate. |
| `icon` | VARCHAR(50); NULL ano | Označení ikony kategorie v uživatelském rozhraní. | Bez deklarovaného defaultu/onupdate. |
| `sort_order` | INTEGER; NULL ne | Číselné pořadí zobrazení. | Python: 0 |
| `is_active` | BOOLEAN; NULL ne | Příznak aktivního záznamu; není potvrzením posledního úspěšného spojení či odborné platnosti. | Python: True |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now(); při změně: func.now() |

### Omezení a vazby

- `Index('ix_meal_categories_user_id', 'user_id')`.
- `UniqueConstraint('user_id', 'name_normalized', name='uq_categories_user_name')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: [meals](jidlo.md#db-meals).

<a id="db-meal-events"></a>
## Konkrétní jídlo v deníku — `meal_events`

Záznam snědené porce s časem, snapshotem názvu a volitelným odkazem na katalog. deleted_at je čas logického smazání, nikoli booleovský is_deleted. Výživový snímek nutrition_* je za zaznamenanou porci. Přítomnost rezervních AI sloupců v ORM neznamená dostupnou analýzu fotografie. CheckConstraint výživy chrání nezápornost známých hodnot, nikoli úplnost všech živin.

Zdroj: `backend/models/meal_event.py::MealEvent`. ID: `DB-meal_events`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `meal_id` | INTEGER; NULL ano | Volitelná či povinná vazba na katalogové jídlo; není identifikátor konkrétní snědené události. Vazba: `meals.id`; při DELETE `SET NULL`. | Bez deklarovaného defaultu/onupdate. |
| `meal_name_snapshot` | VARCHAR(255); NULL ne | Název uložený na události pro zachování historie při změně katalogu. | Bez deklarovaného defaultu/onupdate. |
| `category_snapshot` | VARCHAR(100); NULL ano | Název kategorie zachovaný u události. | Bez deklarovaného defaultu/onupdate. |
| `idempotency_key` | VARCHAR(36); NULL ne | Klientský identifikátor opakované operace. Rozsah unikátnosti určuje konkrétní index/omezení. | Bez deklarovaného defaultu/onupdate. |
| `timestamp` | DATETIME (s pásmem); NULL ne | Čas události nebo měření, nikoli automaticky čas přijetí serverem. | Bez deklarovaného defaultu/onupdate. |
| `portion_value` | FLOAT; NULL ne | Počet/velikost porce v portion_unit, DB 0,01–2000. | Bez deklarovaného defaultu/onupdate. |
| `portion_unit` | VARCHAR(50); NULL ne | Jednotka porce; shoda s katalogem je podmínkou některých přepočtů. | Bez deklarovaného defaultu/onupdate. |
| `note` | VARCHAR(1000); NULL ano | Volitelná textová poznámka. Omezení délky je součástí struktury a příslušného API. | Bez deklarovaného defaultu/onupdate. |
| `photo_path` | VARCHAR(500); NULL ano | Reference souboru fotografie; obsah a oprávnění souboru řeší úložiště/služba. | Bez deklarovaného defaultu/onupdate. |
| `source` | VARCHAR(50); NULL ne | Označení původu dat nebo operace; konkrétní hodnoty a jejich prioritu určuje příslušná služba. | Python: web |
| `deleted_at` | DATETIME (s pásmem); NULL ano | Čas logického odstranění události. Null znamená bez zaznamenaného smazání. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now(); při změně: func.now() |
| `nutrition_carbs_g` | FLOAT; NULL ano | Snapshot sacharidů v g za zaznamenanou snědenou porci. | Bez deklarovaného defaultu/onupdate. |
| `nutrition_kcal` | FLOAT; NULL ano | Snapshot energie v kcal za snědenou porci. | Bez deklarovaného defaultu/onupdate. |
| `nutrition_protein_g` | FLOAT; NULL ano | Snapshot bílkovin v g za snědenou porci. | Bez deklarovaného defaultu/onupdate. |
| `nutrition_fat_g` | FLOAT; NULL ano | Snapshot tuků v g za snědenou porci. | Bez deklarovaného defaultu/onupdate. |
| `nutrition_fiber_g` | FLOAT; NULL ano | Snapshot vlákniny v g za snědenou porci. | Bez deklarovaného defaultu/onupdate. |
| `nutrition_snapshot_at` | DATETIME (s pásmem); NULL ano | Čas pořízení výživového snímku. | Bez deklarovaného defaultu/onupdate. |
| `nutrition_source` | VARCHAR(12); NULL ano | Původ výživového snímku: client nebo catalog; null pokud snímek chybí. | Bez deklarovaného defaultu/onupdate. |
| `post_meal_notified` | BOOLEAN; NULL ne | Příznak zpracování navazující kontroly po jídle; není potvrzením přečtení upozornění. | SQL: false |
| `post_meal_alert_level` | VARCHAR(16); NULL ano | Uložený stav kontroly po jídle. | Bez deklarovaného defaultu/onupdate. |
| `post_meal_cgm_at_check` | FLOAT; NULL ano | CGM mmol/l použité při této kontrole. | Bez deklarovaného defaultu/onupdate. |
| `estimated_carbs` | FLOAT; NULL ano | Rezervní pole modelu; samotná deklarace nedokládá aktivní AI funkci. V běžné zapisující cestě zde nebylo doloženo naplňování; benchmark není produkční ingest. | Bez deklarovaného defaultu/onupdate. |
| `ai_confidence` | FLOAT; NULL ano | Rezervní pole modelu; samotná deklarace nedokládá aktivní AI funkci. V běžné zapisující cestě zde nebylo doloženo naplňování; benchmark není produkční ingest. | Bez deklarovaného defaultu/onupdate. |
| `photo_analysis_status` | VARCHAR(50); NULL ano | Rezervní pole modelu; samotná deklarace nedokládá aktivní AI funkci. V běžné zapisující cestě zde nebylo doloženo naplňování; benchmark není produkční ingest. | Bez deklarovaného defaultu/onupdate. |
| `pre_meal_glucose` | FLOAT; NULL ano | Rezervní pole modelu; samotná deklarace nedokládá aktivní AI funkci. V běžné zapisující cestě zde nebylo doloženo naplňování; benchmark není produkční ingest. | Bez deklarovaného defaultu/onupdate. |
| `post_meal_peak_glucose` | FLOAT; NULL ano | Rezervní pole modelu; samotná deklarace nedokládá aktivní AI funkci. V běžné zapisující cestě zde nebylo doloženo naplňování; benchmark není produkční ingest. | Bez deklarovaného defaultu/onupdate. |
| `glycemic_response_score` | FLOAT; NULL ano | Rezervní pole modelu; samotná deklarace nedokládá aktivní AI funkci. V běžné zapisující cestě zde nebylo doloženo naplňování; benchmark není produkční ingest. | Bez deklarovaného defaultu/onupdate. |
| `linked_insulin_event_ids` | JSON; NULL ano | Rezervní pole modelu; samotná deklarace nedokládá aktivní AI funkci. V běžné zapisující cestě zde nebylo doloženo naplňování; benchmark není produkční ingest. | Bez deklarovaného defaultu/onupdate. |
| `change_txid` | BIGINT; NULL ne | 64bitové pořadí transakce zápisu pro change feed, plněné PostgreSQL triggerem. | PostgreSQL: pg_current_xact_id()::text::bigint; jiný dialekt: 0; při změně: PostgreSQL BEFORE INSERT/UPDATE trigger |
| `change_seq` | BIGINT; NULL ne | Pořadí zápisu z globální sekvence; společně s change_txid slouží kurzoru, ne času měření. | PostgreSQL: nextval('sync_change_seq'); jiný dialekt: 0; při změně: PostgreSQL BEFORE INSERT/UPDATE trigger |

### Omezení a vazby

- `Index('ix_meal_events_user_change_seq', 'user_id', 'change_txid', 'change_seq')`.
- `Index('ix_meal_events_user_id', 'user_id')`.
- `Index('ix_meal_events_timestamp', 'timestamp')`.
- `Index('ix_meal_events_user_timestamp', 'user_id', 'timestamp')`.
- `Index('ix_meal_events_deleted_at', 'deleted_at')`.
- `Index('ix_meal_events_meal_id', 'meal_id')`.
- `UniqueConstraint('user_id', 'idempotency_key', name='uq_meal_events_idempotency')`.
- `CheckConstraint('portion_value >= 0.01 AND portion_value <= 2000', name='ck_events_portion_range')`.
- `CheckConstraint('char_length(note) <= 1000', name='ck_events_note_max')`.
- `CheckConstraint('(nutrition_carbs_g IS NULL OR nutrition_carbs_g >= 0) AND (nutrition_kcal IS NULL OR nutrition_kcal >= 0) AND (nutrition_protein_g IS NULL OR nutrition_protein_g >= 0) AND (nutrition_fat_g IS NULL OR nutrition_fat_g >= 0) AND (nutrition_fiber_g IS NULL OR nutrition_fiber_g >= 0)', name='ck_events_nutrition_nonneg')`.

Odkazy na jiné tabulky: [meals](jidlo.md#db-meals), [users](ucet.md#db-users).

Odkazují sem: [insulin_doses](udalosti.md#db-insulin-doses), [meal_protocols](jidlo.md#db-meal-protocols), [meal_responses](jidlo.md#db-meal-responses), [missed_bolus_events](jidlo.md#db-missed-bolus-events).

<a id="db-meal-protocols"></a>
## Kontext a výsledek jídelní epizody — `meal_protocols`

Propojuje kontext před jídlem, seznam akcí a následný výsledek s katalogem a událostí. Všechna čísla nemusí být známá při vytvoření. outcome_evaluated a success rozlišují vyhodnocení a hodnocení; null není neúspěch. Rozdělení meal/correction/IOB/trend v U pomáhá interpretovat historii, JSONB kontext aktivity doplňuje okolnosti. Model neomezuje meal_event_id na jediný protokol.

Zdroj: `backend/models/meal_protocol.py::MealProtocol`. ID: `DB-meal_protocols`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `meal_id` | INTEGER; NULL ano | Volitelná či povinná vazba na katalogové jídlo; není identifikátor konkrétní snědené události. Vazba: `meals.id`; při DELETE `SET NULL`. | Bez deklarovaného defaultu/onupdate. |
| `meal_event_id` | INTEGER; NULL ano | Vazba na konkrétní událost jídla v deníku. Vazba: `meal_events.id`; při DELETE `SET NULL`. | Bez deklarovaného defaultu/onupdate. |
| `cgm_before` | FLOAT; NULL ano | Glykémie v mmol/l v roli popsané názvem; odvození a časové okno určuje příslušný výpočet. | Bez deklarovaného defaultu/onupdate. |
| `cgm_trend` | VARCHAR(20); NULL ano | Slovní trend glykémie v okamžiku kontextu/výpočtu; není jeho číselná rychlost. | Bez deklarovaného defaultu/onupdate. |
| `cgm_trend_rate` | FLOAT; NULL ano | Rychlost změny glykémie v mmol/l/min podle výpočtu trendu. | Bez deklarovaného defaultu/onupdate. |
| `iob_before` | FLOAT; NULL ano | Modelovaný aktivní inzulin v U v příslušném okamžiku; není změřenou koncentrací inzulinu. | Bez deklarovaného defaultu/onupdate. |
| `time_of_day` | VARCHAR(20); NULL ano | Místní časový blok jídelní epizody pro kontext/podobnost. | Bez deklarovaného defaultu/onupdate. |
| `stress_level` | INTEGER; NULL ano | Průměr, maximum či bodové skóre stresu podle názvu a zdroje; není laboratorní měření nebo klinická diagnóza. | Bez deklarovaného defaultu/onupdate. |
| `heart_rate` | INTEGER; NULL ano | Tepová frekvence v min⁻¹; průměr/minimum jen tam, kde jej uvádí název pole. | Bez deklarovaného defaultu/onupdate. |
| `body_battery` | INTEGER; NULL ano | Hodnota nebo denní maximum/minimum Body Battery na škále poskytovatele; nejde o procento nabití baterie hodinek. | Bez deklarovaného defaultu/onupdate. |
| `steps_today` | INTEGER; NULL ano | Počet kroků. Zda je hodnota kumulativní nebo denní, určuje tabulka a její zdroj. | Bez deklarovaného defaultu/onupdate. |
| `hours_since_last_meal` | FLOAT; NULL ano | Čas od předchozího zaznamenaného jídla v hodinách; nezapsané jídlo z něj nelze odhalit. | Bez deklarovaného defaultu/onupdate. |
| `day_type` | VARCHAR(20); NULL ano | Kategorie dne použitá jako kontext epizody. | Bez deklarovaného defaultu/onupdate. |
| `actions` | JSONB; NULL ne | JSONB seznam akcí v protokolu; prázdný seznam není totéž co neexistující protokol. | SQL: [] |
| `peak_cgm` | FLOAT; NULL ano | Glykémie v mmol/l v roli popsané názvem; odvození a časové okno určuje příslušný výpočet. | Bez deklarovaného defaultu/onupdate. |
| `peak_time_min` | INTEGER; NULL ano | Čas od začátku sledované epizody k nalezenému vrcholu v minutách. | Bez deklarovaného defaultu/onupdate. |
| `nadir_cgm` | FLOAT; NULL ano | Glykémie v mmol/l v roli popsané názvem; odvození a časové okno určuje příslušný výpočet. | Bez deklarovaného defaultu/onupdate. |
| `time_in_range_pct` | FLOAT; NULL ano | Podíl času v hodnoceném glykemickém pásmu v procentech; pásmo a okno určuje algoritmus protokolu. | Bez deklarovaného defaultu/onupdate. |
| `auc` | FLOAT; NULL ano | Plocha glykemické odezvy podle algoritmu protokolu; nulování baseline a časové okno je třeba číst v příslušné kartě. | Bez deklarovaného defaultu/onupdate. |
| `tar_episode` | BOOLEAN; NULL ano | Příznak zachycené epizody nad/pod hodnoceným pásmem podle pravidel protokolu. | SQL: false |
| `tbr_episode` | BOOLEAN; NULL ano | Příznak zachycené epizody nad/pod hodnoceným pásmem podle pravidel protokolu. | SQL: false |
| `rescue_needed` | BOOLEAN; NULL ano | Označení souvisejícího rescue v hodnocení protokolu; nenahrazuje skutečnou rescue událost a její gramy. | SQL: false |
| `second_rise_detected` | BOOLEAN; NULL ano | Příznak odvozeného druhého vzestupu v této epizodě. | SQL: false |
| `second_rise_time_min` | INTEGER; NULL ano | Čas druhého vzestupu vůči začátku epizody v minutách. | Bez deklarovaného defaultu/onupdate. |
| `success` | BOOLEAN; NULL ano | Projektové slovní/číselné hodnocení výsledku epizody; null znamená bez hodnoty, ne automaticky neúspěch. | Bez deklarovaného defaultu/onupdate. |
| `success_score` | FLOAT; NULL ano | Projektové slovní/číselné hodnocení výsledku epizody; null znamená bez hodnoty, ne automaticky neúspěch. | Bez deklarovaného defaultu/onupdate. |
| `meal_part_u` | FLOAT; NULL ano | Jídelní složka rozdělení zaznamenaná v protokolu v U. | Bez deklarovaného defaultu/onupdate. |
| `correction_part_u` | FLOAT; NULL ano | Korekční složka návrhu/protokolu v U; pořadí omezení určuje kalkulačka. | Bez deklarovaného defaultu/onupdate. |
| `iob_part_u` | FLOAT; NULL ano | Složka zohlednění IOB v U; znaménko a odečtení se musí číst podle konkrétního výpočtu. | Bez deklarovaného defaultu/onupdate. |
| `trend_part_u` | FLOAT; NULL ano | Složka úpravy podle trendu v U. | Bez deklarovaného defaultu/onupdate. |
| `split_source` | VARCHAR(16); NULL ano | Původ rozdělení dávky na složky v protokolu. | Bez deklarovaného defaultu/onupdate. |
| `split_isf` | FLOAT; NULL ano | Citlivost použitá/odhadnutá v mmol/l/U; algoritmus a původ jsou v kartě ISF. | Bez deklarovaného defaultu/onupdate. |
| `split_target` | FLOAT; NULL ano | Glykemický cíl v mmol/l uložený u konkrétního výpočtu. | Bez deklarovaného defaultu/onupdate. |
| `prvni_davka_offset_min` | INTEGER; NULL ano | Časový posun první dávky vůči jídlu v minutách. | Bez deklarovaného defaultu/onupdate. |
| `kontext_aktivity` | JSONB; NULL ano | Strukturovaný JSONB snímek okolností aktivity použitých pro výklad návrhu nebo protokolu. | Bez deklarovaného defaultu/onupdate. |
| `shared_bolus` | BOOLEAN; NULL ano | Příznak, že interpretace bolusu zahrnuje sdílení mezi událostmi; nelze s ním bez pravidel zacházet jako s čistou samostatnou epizodou. | SQL: false |
| `outcome_evaluated` | BOOLEAN; NULL ano | Zda byl uložen výsledek vyhodnocení; False se liší od výsledku success=False. | SQL: false |
| `iob_cluster_bucket` | VARCHAR(10); NULL ano | Kategorie počátečního IOB používaná pro porovnávání epizod. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now() |

### Omezení a vazby

Model nemá samostatný blok `__table_args__`. PK, FK a omezení deklarovaná přímo na sloupcích nadále platí.

Odkazy na jiné tabulky: [meal_events](jidlo.md#db-meal-events), [meals](jidlo.md#db-meals), [users](ucet.md#db-users).

Odkazují sem: [bolus_suggestions](jidlo.md#db-bolus-suggestions).

<a id="db-meal-responses"></a>
## Vypočtená odezva jídla — `meal_responses`

Nejvýše jeden souhrn po uživateli a meal_event_id. Uchovává baseline, vrchol, čas vrcholu, AUC, pokrytí, čistotu epizody a časování bolusu. Vzniká z následných měření, není uživatelským zadáním ani predikcí před jídlem. Fyzické odstranění události jej smaže kaskádou; logické smazání vyžaduje respektovat stav události v dotazech a přepočtech.

Zdroj: `backend/models/meal_response.py::MealResponse`. ID: `DB-meal_responses`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `meal_event_id` | INTEGER; NULL ne | Vazba na konkrétní událost jídla v deníku. Vazba: `meal_events.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `baseline_cgm` | FLOAT; NULL ano | Glykémie v mmol/l v roli popsané názvem; odvození a časové okno určuje příslušný výpočet. | Bez deklarovaného defaultu/onupdate. |
| `auc_value` | FLOAT; NULL ano | Plocha odezvy podle algoritmu jídla; význam baseline a jednotky určují jeho pravidla. | Bez deklarovaného defaultu/onupdate. |
| `peak_value` | FLOAT; NULL ano | Glykémie v mmol/l v roli popsané názvem; odvození a časové okno určuje příslušný výpočet. | Bez deklarovaného defaultu/onupdate. |
| `peak_time_min` | INTEGER; NULL ano | Čas od začátku sledované epizody k nalezenému vrcholu v minutách. | Bez deklarovaného defaultu/onupdate. |
| `cgm_coverage_pct` | FLOAT; NULL ano | Pokrytí sledovaného okna v procentech 0–100; jiná škála než isf_korekce.cgm_coverage. | Bez deklarovaného defaultu/onupdate. |
| `is_clean` | BOOLEAN; NULL ne | Kvalifikace čisté epizody podle výpočetních filtrů, ne medicínská záruka. | SQL: true |
| `bolus_timing_min` | INTEGER; NULL ano | Časový odstup bolusu od jídla v minutách. | Bez deklarovaného defaultu/onupdate. |
| `calculated_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření či přepočtu odvozeného výsledku, ne měření všech jeho vstupů. | SQL: now() |

### Omezení a vazby

- `UniqueConstraint('user_id', 'meal_event_id', name='uq_meal_response')`.

Odkazy na jiné tabulky: [meal_events](jidlo.md#db-meal-events), [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-meals"></a>
## Osobní katalog jídel — `meals`

Znovupoužitelná položka, nikoli konkrétní snědená událost. Obsahuje výchozí porci, výživu pro tuto porci, fotografii, oblíbenost a nastavení pozdního vzestupu. Změna katalogu není automatickým přepisem již uloženého výživového snímku události. Klíč je unikátní po uživateli, má omezený znakový tvar a liší se od zobrazovaného názvu. Kategorie je volitelná.

Zdroj: `backend/models/meal.py::Meal`. ID: `DB-meals`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `category_id` | INTEGER; NULL ano | Vazba katalogové položky na osobní kategorii, případně null. Vazba: `meal_categories.id`; při DELETE `SET NULL`. | Bez deklarovaného defaultu/onupdate. |
| `category_snapshot` | VARCHAR(100); NULL ano | Název kategorie uchovaný jako snímek odděleně od živé vazby. | Bez deklarovaného defaultu/onupdate. |
| `key` | VARCHAR(100); NULL ne | Stabilní osobní klíč katalogového jídla v omezeném znakovém tvaru. | Bez deklarovaného defaultu/onupdate. |
| `name` | VARCHAR(255); NULL ne | Zobrazovaný název dané položky, nikoli automaticky unikátní technický klíč. | Bez deklarovaného defaultu/onupdate. |
| `name_normalized` | VARCHAR(255); NULL ne | Normalizovaná podoba názvu pro vyhledávání či unikátnost podle konkrétního modelu. | Bez deklarovaného defaultu/onupdate. |
| `default_portion_unit` | VARCHAR(50); NULL ne | Výchozí jednotka a velikost porce katalogové položky; vůči nim se přepočítává zaznamenaná porce. | Python: porce |
| `default_portion_value` | FLOAT; NULL ne | Výchozí jednotka a velikost porce katalogové položky; vůči nim se přepočítává zaznamenaná porce. | Python: 1.0 |
| `notes` | VARCHAR(1000); NULL ano | Volitelná textová poznámka. Omezení délky je součástí struktury a příslušného API. | Bez deklarovaného defaultu/onupdate. |
| `carbs_grams` | FLOAT; NULL ano | Sacharidy v g pro jednotku definovanou tabulkou: katalogová výchozí porce nebo rescue událost; událost má vlastní upřesnění. | Bez deklarovaného defaultu/onupdate. |
| `kcal` | FLOAT; NULL ano | Energie v kcal pro výchozí katalogovou porci. | Bez deklarovaného defaultu/onupdate. |
| `protein_g` | FLOAT; NULL ano | Bílkoviny, tuky nebo vláknina v g pro výchozí katalogovou porci podle názvu pole. | Bez deklarovaného defaultu/onupdate. |
| `fat_g` | FLOAT; NULL ano | Bílkoviny, tuky nebo vláknina v g pro výchozí katalogovou porci podle názvu pole. | Bez deklarovaného defaultu/onupdate. |
| `fiber_g` | FLOAT; NULL ano | Bílkoviny, tuky nebo vláknina v g pro výchozí katalogovou porci podle názvu pole. | Bez deklarovaného defaultu/onupdate. |
| `portion_grams` | FLOAT; NULL ano | Hmotnost výchozí katalogové porce v g; umožňuje přepočty proti hodnotám na 100 g. | Bez deklarovaného defaultu/onupdate. |
| `source` | VARCHAR(20); NULL ano | Označení původu dat nebo operace; konkrétní hodnoty a jejich prioritu určuje příslušná služba. | Bez deklarovaného defaultu/onupdate. |
| `second_rise_declared` | BOOLEAN; NULL ano | Uživatelské označení pozdního druhého vzestupu; null není totéž jako výslovné Ne. | Bez deklarovaného defaultu/onupdate. |
| `second_rise_delay_min` | INTEGER; NULL ano | Zadané zpoždění druhého vzestupu v minutách; DB rozsah 20–300, je-li hodnota přítomna. | Bez deklarovaného defaultu/onupdate. |
| `second_rise_source` | VARCHAR(12); NULL ano | Původ nastavení druhého vzestupu: declared nebo detected. | Bez deklarovaného defaultu/onupdate. |
| `second_rise_declared_at` | DATETIME (s pásmem); NULL ano | Čas uživatelského označení pozdního vzestupu. | Bez deklarovaného defaultu/onupdate. |
| `second_rise_reviewed_delay_min` | INTEGER; NULL ano | Hodnota zpoždění, ke které se vztahuje uložené uživatelské posouzení. | Bez deklarovaného defaultu/onupdate. |
| `second_rise_reviewed_at` | DATETIME (s pásmem); NULL ano | Čas zaznamenaného posouzení nastavení pozdního vzestupu. | Bez deklarovaného defaultu/onupdate. |
| `photo_path` | VARCHAR(500); NULL ano | Reference souboru fotografie; obsah a oprávnění souboru řeší úložiště/služba. | Bez deklarovaného defaultu/onupdate. |
| `is_favorite` | BOOLEAN; NULL ne | Příznak oblíbeného jídla v katalogu. | Python: False |
| `is_active` | BOOLEAN; NULL ne | Příznak aktivního záznamu; není potvrzením posledního úspěšného spojení či odborné platnosti. | Python: True |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now(); při změně: func.now() |

### Omezení a vazby

- `Index('ix_meals_user_id', 'user_id')`.
- `Index('ix_meals_name_normalized', 'name_normalized')`.
- `Index('ix_meals_category_id', 'category_id')`.
- `UniqueConstraint('user_id', 'key', name='uq_meals_user_key')`.
- `CheckConstraint('char_length(name) >= 2', name='ck_meals_name_min')`.
- `CheckConstraint('char_length(name) <= 255', name='ck_meals_name_max')`.
- `CheckConstraint("key ~ '^[a-z0-9_]+$'", name='ck_meals_key_format')`.
- `CheckConstraint('default_portion_value >= 0.01 AND default_portion_value <= 2000', name='ck_meals_portion_range')`.
- `CheckConstraint("second_rise_source IS NULL OR second_rise_source IN ('declared', 'detected')", name='ck_meals_second_rise_source')`.
- `CheckConstraint('second_rise_delay_min IS NULL OR (second_rise_delay_min >= 20 AND second_rise_delay_min <= 300)', name='ck_meals_second_rise_delay_range')`.
- `CheckConstraint('kcal IS NULL OR kcal >= 0', name='ck_meals_kcal_nonneg')`.
- `CheckConstraint('protein_g IS NULL OR protein_g >= 0', name='ck_meals_protein_nonneg')`.
- `CheckConstraint('fat_g IS NULL OR fat_g >= 0', name='ck_meals_fat_nonneg')`.
- `CheckConstraint('fiber_g IS NULL OR fiber_g >= 0', name='ck_meals_fiber_nonneg')`.
- `CheckConstraint('portion_grams IS NULL OR portion_grams > 0', name='ck_meals_portion_grams_pos')`.

Odkazy na jiné tabulky: [meal_categories](jidlo.md#db-meal-categories), [users](ucet.md#db-users).

Odkazují sem: [bolus_suggestions](jidlo.md#db-bolus-suggestions), [meal_aliases](jidlo.md#db-meal-aliases), [meal_events](jidlo.md#db-meal-events), [meal_protocols](jidlo.md#db-meal-protocols).

<a id="db-missed-bolus-events"></a>
## Odhad vynechaného bolusu — `missed_bolus_events`

Odvozený záznam po jídle s časem, vzestupem CGM, závažností a příznakem potvrzení. Unikátnost je po účtu a jídle; odstranění jídla jej fyzicky smaže kaskádou. Jde o výsledek detekce z dostupných záznamů, nikoli přímý důkaz, že člověk inzulin nepodal. Chybějící synchronizace může změnit interpretaci.

Zdroj: `backend/models/missed_bolus_event.py::MissedBolusEvent`. ID: `DB-missed_bolus_events`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `meal_event_id` | INTEGER; NULL ne | Vazba na konkrétní událost jídla v deníku. Vazba: `meal_events.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `timestamp` | DATETIME (s pásmem); NULL ne | Čas události nebo měření, nikoli automaticky čas přijetí serverem. | Bez deklarovaného defaultu/onupdate. |
| `cgm_rise_mmol` | FLOAT; NULL ne | Vzestup glykémie v mmol/l použitý v detekci vynechaného bolusu. | Bez deklarovaného defaultu/onupdate. |
| `severity` | VARCHAR(10); NULL ne | Slovní závažnost podle pravidel daného typu události; diagnostika a vynechaný bolus nemají automaticky stejnou škálu. | Bez deklarovaného defaultu/onupdate. |
| `confirmed` | BOOLEAN; NULL ne | Příznak potvrzení odvozené události vynechaného bolusu, výchozí False. | SQL: false |
| `calculated_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření či přepočtu odvozeného výsledku, ne měření všech jeho vstupů. | SQL: now() |

### Omezení a vazby

- `UniqueConstraint('user_id', 'meal_event_id', name='uq_missed_bolus')`.

Odkazy na jiné tabulky: [meal_events](jidlo.md#db-meal-events), [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-public-foods"></a>
## Sdílená databáze potravin — `public_foods`

Katalog bez osobního user_id; hodnoty jsou na 100 g, zatímco serving_size_g popisuje případnou porci. Zdroj, jeho identifikátor, čas stažení a confidence slouží původu dat. Nejde o osobní jídelníček. Metoda to_dict vrací katalogové hodnoty a původ, vynechává časová metadata; nedopočítává sacharidy ani neprovádí síťový dotaz.

Zdroj: `backend/models/public_food.py::PublicFood`. ID: `DB-public_foods`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `barcode` | VARCHAR(20); NULL ano | Čárový kód externí potraviny, pokud existuje. | Bez deklarovaného defaultu/onupdate. |
| `name` | VARCHAR(500); NULL ne | Zobrazovaný název dané položky, nikoli automaticky unikátní technický klíč. | Bez deklarovaného defaultu/onupdate. |
| `name_cs` | VARCHAR(500); NULL ano | Doplňkový český název externí potraviny. | Bez deklarovaného defaultu/onupdate. |
| `brand` | VARCHAR(300); NULL ano | Značka potraviny podle externího katalogu. | Bez deklarovaného defaultu/onupdate. |
| `carbs_per_100g` | FLOAT; NULL ano | Sacharidy, bílkoviny, tuky, vláknina nebo cukry v g na 100 g podle názvu pole. Nejde o živiny snědené porce. | Bez deklarovaného defaultu/onupdate. |
| `fat_per_100g` | FLOAT; NULL ano | Sacharidy, bílkoviny, tuky, vláknina nebo cukry v g na 100 g podle názvu pole. Nejde o živiny snědené porce. | Bez deklarovaného defaultu/onupdate. |
| `protein_per_100g` | FLOAT; NULL ano | Sacharidy, bílkoviny, tuky, vláknina nebo cukry v g na 100 g podle názvu pole. Nejde o živiny snědené porce. | Bez deklarovaného defaultu/onupdate. |
| `energy_kcal_per_100g` | FLOAT; NULL ano | Energie v kcal na 100 g potraviny. | Bez deklarovaného defaultu/onupdate. |
| `fiber_per_100g` | FLOAT; NULL ano | Sacharidy, bílkoviny, tuky, vláknina nebo cukry v g na 100 g podle názvu pole. Nejde o živiny snědené porce. | Bez deklarovaného defaultu/onupdate. |
| `sugar_per_100g` | FLOAT; NULL ano | Sacharidy, bílkoviny, tuky, vláknina nebo cukry v g na 100 g podle názvu pole. Nejde o živiny snědené porce. | Bez deklarovaného defaultu/onupdate. |
| `serving_size_g` | FLOAT; NULL ano | Hmotnost popsané porce externí potraviny v g. | Bez deklarovaného defaultu/onupdate. |
| `serving_description` | VARCHAR(200); NULL ano | Textový popis porce od zdroje. | Bez deklarovaného defaultu/onupdate. |
| `source` | VARCHAR(20); NULL ne | Označení původu dat nebo operace; konkrétní hodnoty a jejich prioritu určuje příslušná služba. | Bez deklarovaného defaultu/onupdate. |
| `source_id` | VARCHAR(100); NULL ano | Identifikátor položky v původním externím katalogu. | Bez deklarovaného defaultu/onupdate. |
| `confidence` | VARCHAR(1); NULL ne | Projektová kategorie důvěry výsledku či katalogového zdroje; škála a účel se liší podle tabulky, nejde o obecnou pravděpodobnost. | SQL: C |
| `category` | VARCHAR(200); NULL ano | Textová kategorie externí potraviny, bez vazby na osobní meal_categories. | Bez deklarovaného defaultu/onupdate. |
| `last_fetched_at` | DATETIME (s pásmem); NULL ano | Čas posledního evidovaného načtení položky od poskytovatele. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now() |

### Omezení a vazby

Model nemá samostatný blok `__table_args__`. PK, FK a omezení deklarovaná přímo na sloupcích nadále platí.

Odkazy na jiné tabulky: žádné deklarované FK.

Odkazují sem: žádné deklarované FK.

