# Reference migrací jídel a bolusu 0095–0100

[Reference](../README.md) · [Technický průchod](../../technika/migrace-jidla-a-bolusu-0095-0100.md) · [Start serveru](../../technika/start-serveru.md)

Šest celých zdrojů má 20 starých inventurních identit a 160 konkrétních významových os. Doplňkových 36 polí, 6 CHECK, 34 deklarací, 14 explicitních parametrů a 7 generátorových rolí se nepřičítá k počtu funkcí.

**Druh důkazu:** celé zdroje a historie, vymezené dnešní modelové/caller vazby a ruční rozbor. Žádný parser, import, migrace, SQL, DB, test, HTTP nebo zařízení se nespouštěly. Přítomný soubor není důkazem aplikovaného schématu.

## Revize 0095

Zdroj `backend/migrations/versions/0095_makra_jidel_a_snimek.py`, 136 řádků, SHA256 `d01c6743ca025fe9f0241feb7356163bfb3792605e2467a7a62d3bf67ea27c62`.

<a id="symbol-6ecbae0cb6d24410"></a>
### 0095 · `_insp`

ID `SYMBOL-6ecbae0cb6d24410`, rozsah 96–97.

```python
def _insp():
```

**Účel:** Získá SQLAlchemy Inspector pro právě svázaný Alembic kontext revize 0095.

**Vstupy a předpoklady:** Bez explicitních parametrů; op.get_bind() vyžaduje aktivní migrační kontext.

**Výstup:** Objekt inspektoru z sa.inspect, nikoli bool nebo ověření správnosti schématu.

**Postup a větve:** Přímý return sa.inspect(op.get_bind()).

**Potenciální účinky:** Nevykonává create/drop nebo UPDATE; získává DB-kontextový objekt pro následnou reflexi.

**Chyby a meze:** Chyby bindu/inspect propagují; objekt není doklad dostupné/správně migrované tabulky.

**Volající a následné použití:** Pouze místní _column_exists a _check_exists revize 0095.

**Čas a souběh:** Synchronní získání; každý helper si volá _insp znovu, žádná sdílená trvalá cache nebo mutex v těle.

**Parametry:** Žádné explicitní. Implicitně aktivní Alembic bind přes op.get_bind(); tělo samo nečte deklarace modulu ani katalog tabulek.

**Neprovedené příklady:** MEAL-MIG-EX-01; viz [syntetická očekávání](../../technika/migrace-jidla-a-bolusu-0095-0100.md#migrace-jidla-bolus-priklady).

<a id="symbol-1199a72cf4b1b862"></a>
### 0095 · `_column_exists`

ID `SYMBOL-1199a72cf4b1b862`, rozsah 100–104.

```python
def _column_exists(table: str, column: str) -> bool:
```

**Účel:** Zjistí podle názvu sloupec pro presence guard revize 0095.

**Vstupy a předpoklady:** Parametry table:str a column:str; callery předávají konkrétní meals.kcal, meals.protein_g, meals.fat_g, meals.fiber_g, meals.portion_grams, meals.source, meal_events.nutrition_carbs_g, meal_events.nutrition_kcal, meal_events.nutrition_protein_g, meal_events.nutrition_fat_g, meal_events.nutrition_fiber_g, meal_events.nutrition_snapshot_at, meal_events.nutrition_source. Aktivní Alembic bind, nikoli předaná data pacienta.

**Výstup:** bool: False při absenci celé tabulky nebo názvu, True při shodě názvu; ne validace definice.

**Postup a větve:** Získá inspector přes místní _insp; has_table(table) == False vrací False; jinak any(c["name"] == column for c in insp.get_columns(table)).

**Potenciální účinky:** Potenciální čtení DB katalogu přes Inspector.get_columns; žádné DDL/DML ani změna hodnot řádků.

**Chyby a meze:** Neověřuje typ/default/nullability/komentář. Chyby inspekce propagují. Chybějící tabulka vrací False a upgrade ji potom neumí vytvořit.

**Volající a následné použití:** Pouze vlastní upgrade a downgrade revize 0095; _insp je callee, ne běžný API endpoint.

**Čas a souběh:** Synchronní katalogová kontrola s krátkým průchodem any; není atomický check-and-DDL ani vlastní zámek. Konkrétní katalog nebyl čten.

**Parametry:** `table: str` — Název tabulky aktivního katalogu.; `column: str` — Přesné jméno sloupce, nikoli typ/hodnota.

**Neprovedené příklady:** MEAL-MIG-EX-02; viz [syntetická očekávání](../../technika/migrace-jidla-a-bolusu-0095-0100.md#migrace-jidla-bolus-priklady).

<a id="symbol-33e261255863295e"></a>
### 0095 · `_check_exists`

ID `SYMBOL-33e261255863295e`, rozsah 107–111.

```python
def _check_exists(table: str, name: str) -> bool:
```

**Účel:** Zjistí podle názvu CHECK omezení pro presence guard revize 0095.

**Vstupy a předpoklady:** Parametry table:str a name:str; callery předávají konkrétní šest CHECK jmen nad meals/meal_events. Aktivní Alembic bind, nikoli předaná data pacienta.

**Výstup:** bool: False při absenci celé tabulky nebo názvu, True při shodě názvu; ne validace definice.

**Postup a větve:** Získá inspector přes místní _insp; has_table(table) == False vrací False; jinak any(c.get("name") == name for c in insp.get_check_constraints(table)).

**Potenciální účinky:** Potenciální čtení DB katalogu přes Inspector.get_check_constraints; žádné DDL/DML ani změna hodnot řádků.

**Chyby a meze:** Neověřuje výraz CHECK. Chyby inspekce propagují. Chybějící tabulka vrací False a upgrade ji potom neumí vytvořit.

**Volající a následné použití:** Pouze vlastní upgrade a downgrade revize 0095; _insp je callee, ne běžný API endpoint.

**Čas a souběh:** Synchronní katalogová kontrola s krátkým průchodem any; není atomický check-and-DDL ani vlastní zámek. Konkrétní katalog nebyl čten.

**Parametry:** `table: str` — Název tabulky aktivního katalogu.; `name: str` — Přesné jméno CHECK, nikoli výraz.

**Neprovedené příklady:** MEAL-MIG-EX-03; viz [syntetická očekávání](../../technika/migrace-jidla-a-bolusu-0095-0100.md#migrace-jidla-bolus-priklady).

<a id="symbol-2c01da2151551c7e"></a>
### 0095 · `upgrade`

ID `SYMBOL-2c01da2151551c7e`, rozsah 114–123.

```python
def upgrade() -> None:
```

**Účel:** Připraví 13 výživových a původových polí ve dvou tabulkách a 6 pojmenovaných CHECK podmínek.

**Vstupy a předpoklady:** Bez explicitních parametrů; aktivní op bind a existující cílové tabulky. Konkrétní cíle: meals.kcal, meals.protein_g, meals.fat_g, meals.fiber_g, meals.portion_grams, meals.source, meal_events.nutrition_carbs_g, meal_events.nutrition_kcal, meal_events.nutrition_protein_g, meal_events.nutrition_fat_g, meal_events.nutrition_fiber_g, meal_events.nutrition_snapshot_at, meal_events.nutrition_source.

**Výstup:** Implicitní None při skip i po dokončení. Cílové deklarace jsou nullable=True; bez server_default a bez backfillu.

**Postup a větve:** V pořadí COLUMNS přidá chybějících 13 sloupců, pak v pořadí CHECKS vytvoří chybějících 6 CHECK podle jména. Nevytváří cílové tabulky.

**Potenciální účinky:** Mění schéma/komentáře/CHECK omezení; neprovádí výpočet dávky, snímku, klasifikace, UPDATE historických dat nebo fyzické podání inzulinu.

**Chyby a meze:** Jméno existujícího CHECK/sloupce stačí ke skip; vadný typ nebo jiný výraz neopraví. Nové CHECK mohou odmítnout již existující nevyhovující hodnoty. Chybějící tabulka → helper False → add_column může selhat. Žádný catch/retry nebo kompenzace.

**Volající a následné použití:** Alembic upgrade 0095 po 0094, env.py::do_run_migrations / run_migrations_offline → alembic.context.run_migrations(); startup žádá head přes executor pod vnějším advisory lockem. Současné Meal/MealEvent, MealService.create/update, meal_nutrition.snapshot_fields a MealEventRepository.create zapisují makra/snímky až mimo migraci. Úprava události může snímek přeškálovat nebo přepočítat podle druhu změny; není neměnný navždy.

**Čas a souběh:** Synchronní guard→DDL v pořadí revizí, bez vlastního mutexu. Vnější env má transaction context, ale doba DDL/commit/rollback konkrétní DB nejsou ověřeny. Přidání pole nevytvoří jeho historické časové hodnoty.

**Parametry:** Žádné explicitní. Implicitně Alembic bind a deklarace modulu.

**Neprovedené příklady:** MEAL-MIG-EX-04, MEAL-MIG-EX-21, MEAL-MIG-EX-27, MEAL-MIG-EX-28, MEAL-MIG-EX-29; viz [syntetická očekávání](../../technika/migrace-jidla-a-bolusu-0095-0100.md#migrace-jidla-bolus-priklady).

<a id="symbol-1a945a4dafc555d9"></a>
### 0095 · `downgrade`

ID `SYMBOL-1a945a4dafc555d9`, rozsah 126–132.

```python
def downgrade() -> None:
```

**Účel:** Odstraní schémové rozšíření revize 0095 a hodnoty v jejích polích.

**Vstupy a předpoklady:** Bez parametrů; aktuální katalog a případně přítomné objekty meals.kcal, meals.protein_g, meals.fat_g, meals.fiber_g, meals.portion_grams, meals.source, meal_events.nutrition_carbs_g, meal_events.nutrition_kcal, meal_events.nutrition_protein_g, meal_events.nutrition_fat_g, meal_events.nutrition_fiber_g, meal_events.nutrition_snapshot_at, meal_events.nutrition_source.

**Výstup:** Implicitní None; chybějící tabulky/pole podle guardů vedou k no-op, ne k obnově.

**Postup a větve:** Nejprve reversed(CHECKS) podmíněně drop_constraint(type_=check), pak reversed(COLUMNS) podmíněně drop_column.

**Potenciální účinky:** Ztrácí makra katalogu, hmotnost/původ a uložené výživové snímky včetně času a zdroje; staré jídelní řádky tělo neDELETEuje.

**Chyby a meze:** Presence guard není obnova obsahu ani převod současného ORM na starší schéma. Chyby inspekce/drop propagují; nemá vlastní catch/retry. Dnešní modely mohou nad odebraným polem selhávat.

**Volající a následné použití:** Alembic downgrade 0095→0094. Startup upgrade(head) tuto sestupnou funkci nevybírá. Aplikační čtenáři nejsou jejími callery. Současné Meal/MealEvent, MealService.create/update, meal_nutrition.snapshot_fields a MealEventRepository.create zapisují makra/snímky až mimo migraci. Úprava události může snímek přeškálovat nebo přepočítat podle druhu změny; není neměnný navždy.

**Čas a souběh:** Synchronní kontroly a drop v daném/obráceném pořadí. Nečeká na doběh API zapisovačů a nemá jejich aplikační zámek; nový upgrade nevrátí původní obsah.

**Parametry:** Žádné explicitní. Implicitně Alembic bind a deklarace modulu.

**Neprovedené příklady:** MEAL-MIG-EX-05, MEAL-MIG-EX-36; viz [syntetická očekávání](../../technika/migrace-jidla-a-bolusu-0095-0100.md#migrace-jidla-bolus-priklady).

## Revize 0096

Zdroj `backend/migrations/versions/0096_strop_odkryt.py`, 67 řádků, SHA256 `29aed44ef68d1584ec9455f9aefd088c7627c5a495b8c00d42776e95464492f5`.

<a id="symbol-9425afa3c051be8d"></a>
### 0096 · `_column_exists`

ID `SYMBOL-9425afa3c051be8d`, rozsah 40–44.

```python
def _column_exists(table: str, column: str) -> bool:
```

**Účel:** Zjistí podle názvu sloupec pro presence guard revize 0096.

**Vstupy a předpoklady:** Parametry table:str a column:str; callery předávají konkrétní bolus_suggestions.strop_odkryt_at. Aktivní Alembic bind, nikoli předaná data pacienta.

**Výstup:** bool: False při absenci celé tabulky nebo názvu, True při shodě názvu; ne validace definice.

**Postup a větve:** Získá inspector sa.inspect(op.get_bind()); has_table(table) == False vrací False; jinak any(c["name"] == column for c in insp.get_columns(table)).

**Potenciální účinky:** Potenciální čtení DB katalogu přes Inspector.get_columns; žádné DDL/DML ani změna hodnot řádků.

**Chyby a meze:** Neověřuje typ/default/nullability/komentář. Chyby inspekce propagují. Chybějící tabulka vrací False a upgrade ji potom neumí vytvořit.

**Volající a následné použití:** Pouze vlastní upgrade a downgrade revize 0096; sa.inspect a op.get_bind jsou callee, ne běžný API endpoint.

**Čas a souběh:** Synchronní katalogová kontrola s krátkým průchodem any; není atomický check-and-DDL ani vlastní zámek. Konkrétní katalog nebyl čten.

**Parametry:** `table: str` — Název tabulky aktivního katalogu.; `column: str` — Přesné jméno sloupce, nikoli typ/hodnota.

**Neprovedené příklady:** MEAL-MIG-EX-06; viz [syntetická očekávání](../../technika/migrace-jidla-a-bolusu-0095-0100.md#migrace-jidla-bolus-priklady).

<a id="symbol-b7e19b87f4f9c91c"></a>
### 0096 · `upgrade`

ID `SYMBOL-b7e19b87f4f9c91c`, rozsah 47–58.

```python
def upgrade() -> None:
```

**Účel:** Připraví nullable čas zaznamenaného odkrytí nestropovaného čísla u návrhu.

**Vstupy a předpoklady:** Bez explicitních parametrů; aktivní op bind a existující cílové tabulky. Konkrétní cíle: bolus_suggestions.strop_odkryt_at.

**Výstup:** Implicitní None při skip i po dokončení. Cílové deklarace jsou nullable=True; bez server_default a bez backfillu.

**Postup a větve:** Při nenalezeném názvu sloupce provede jediný add_column; jinak skončí bez DDL. Nevytváří cílové tabulky.

**Potenciální účinky:** Mění schéma/komentáře; neprovádí výpočet dávky, snímku, klasifikace, UPDATE historických dat nebo fyzické podání inzulinu.

**Chyby a meze:** Guard kontroluje jen jméno sloupce; existující špatný typ/default/nullability neopraví. Chybějící tabulka → helper False → add_column může selhat. Žádný catch/retry nebo kompenzace.

**Volající a následné použití:** Alembic upgrade 0096 po 0095, env.py::do_run_migrations / run_migrations_offline → alembic.context.run_migrations(); startup žádá head přes executor pod vnějším advisory lockem. BolusSuggestion a router strop_odkryt→zaznamenat_odkryti_stropu čtou/zapisují timestamp až po požadavku; běžný opakovaný zápis vrací první uložený údaj. Migrační pole není samo atomická pojistka prvního souběžného klepnutí.

**Čas a souběh:** Synchronní guard→DDL v pořadí revizí, bez vlastního mutexu. Vnější env má transaction context, ale doba DDL/commit/rollback konkrétní DB nejsou ověřeny. Přidání pole nevytvoří jeho historické časové hodnoty.

**Parametry:** Žádné explicitní. Implicitně Alembic bind a deklarace modulu.

**Neprovedené příklady:** MEAL-MIG-EX-07, MEAL-MIG-EX-22, MEAL-MIG-EX-30; viz [syntetická očekávání](../../technika/migrace-jidla-a-bolusu-0095-0100.md#migrace-jidla-bolus-priklady).

<a id="symbol-24ce9d1acc06a9af"></a>
### 0096 · `downgrade`

ID `SYMBOL-24ce9d1acc06a9af`, rozsah 61–63.

```python
def downgrade() -> None:
```

**Účel:** Odstraní schémové rozšíření revize 0096 a hodnoty v jejích polích.

**Vstupy a předpoklady:** Bez parametrů; aktuální katalog a případně přítomné objekty bolus_suggestions.strop_odkryt_at.

**Výstup:** Implicitní None; chybějící tabulky/pole podle guardů vedou k no-op, ne k obnově.

**Postup a větve:** Je-li název sloupce přítomný, drop_column; jinak žádná změna.

**Potenciální účinky:** Ztrácí časy odkrytí; nové NULL po upgrade nedokládá, že člověk nikdy neklepl.

**Chyby a meze:** Presence guard není obnova obsahu ani převod současného ORM na starší schéma. Chyby inspekce/drop propagují; nemá vlastní catch/retry. Dnešní modely mohou nad odebraným polem selhávat.

**Volající a následné použití:** Alembic downgrade 0096→0095. Startup upgrade(head) tuto sestupnou funkci nevybírá. Aplikační čtenáři nejsou jejími callery. BolusSuggestion a router strop_odkryt→zaznamenat_odkryti_stropu čtou/zapisují timestamp až po požadavku; běžný opakovaný zápis vrací první uložený údaj. Migrační pole není samo atomická pojistka prvního souběžného klepnutí.

**Čas a souběh:** Synchronní kontroly a drop v daném/obráceném pořadí. Nečeká na doběh API zapisovačů a nemá jejich aplikační zámek; nový upgrade nevrátí původní obsah.

**Parametry:** Žádné explicitní. Implicitně Alembic bind a deklarace modulu.

**Neprovedené příklady:** MEAL-MIG-EX-08; viz [syntetická očekávání](../../technika/migrace-jidla-a-bolusu-0095-0100.md#migrace-jidla-bolus-priklady).

## Revize 0097

Zdroj `backend/migrations/versions/0097_pizza_label.py`, 68 řádků, SHA256 `919052586746845d63c9e87e11b394d46f0b25f1e0c49e64fcaa14c0c11e6680`.

<a id="symbol-9daf54f4feb37a74"></a>
### 0097 · `_column_exists`

ID `SYMBOL-9daf54f4feb37a74`, rozsah 41–45.

```python
def _column_exists(table: str, column: str) -> bool:
```

**Účel:** Zjistí podle názvu sloupec pro presence guard revize 0097.

**Vstupy a předpoklady:** Parametry table:str a column:str; callery předávají konkrétní insulin_doses.pizza_label. Aktivní Alembic bind, nikoli předaná data pacienta.

**Výstup:** bool: False při absenci celé tabulky nebo názvu, True při shodě názvu; ne validace definice.

**Postup a větve:** Získá inspector sa.inspect(op.get_bind()); has_table(table) == False vrací False; jinak any(c["name"] == column for c in insp.get_columns(table)).

**Potenciální účinky:** Potenciální čtení DB katalogu přes Inspector.get_columns; žádné DDL/DML ani změna hodnot řádků.

**Chyby a meze:** Neověřuje typ/default/nullability/komentář. Chyby inspekce propagují. Chybějící tabulka vrací False a upgrade ji potom neumí vytvořit.

**Volající a následné použití:** Pouze vlastní upgrade a downgrade revize 0097; sa.inspect a op.get_bind jsou callee, ne běžný API endpoint.

**Čas a souběh:** Synchronní katalogová kontrola s krátkým průchodem any; není atomický check-and-DDL ani vlastní zámek. Konkrétní katalog nebyl čten.

**Parametry:** `table: str` — Název tabulky aktivního katalogu.; `column: str` — Přesné jméno sloupce, nikoli typ/hodnota.

**Neprovedené příklady:** MEAL-MIG-EX-09; viz [syntetická očekávání](../../technika/migrace-jidla-a-bolusu-0095-0100.md#migrace-jidla-bolus-priklady).

<a id="symbol-22ad1c718199c0b4"></a>
### 0097 · `upgrade`

ID `SYMBOL-22ad1c718199c0b4`, rozsah 48–59.

```python
def upgrade() -> None:
```

**Účel:** Připraví nullable text označení pizza dávky u inzulinového záznamu.

**Vstupy a předpoklady:** Bez explicitních parametrů; aktivní op bind a existující cílové tabulky. Konkrétní cíle: insulin_doses.pizza_label.

**Výstup:** Implicitní None při skip i po dokončení. Cílové deklarace jsou nullable=True; bez server_default a bez backfillu.

**Postup a větve:** Při nenalezeném názvu sloupce provede jediný add_column; jinak skončí bez DDL. Nevytváří cílové tabulky.

**Potenciální účinky:** Mění schéma/komentáře; neprovádí výpočet dávky, snímku, klasifikace, UPDATE historických dat nebo fyzické podání inzulinu.

**Chyby a meze:** Guard kontroluje jen jméno sloupce; existující špatný typ/default/nullability neopraví. Chybějící tabulka → helper False → add_column může selhat. Žádný catch/retry nebo kompenzace.

**Volající a následné použití:** Alembic upgrade 0097 po 0096, env.py::do_run_migrations / run_migrations_offline → alembic.context.run_migrations(); startup žádá head přes executor pod vnějším advisory lockem. InsulinDose a update_pizza_label zapisují volbu a po commitu mohou přestavět protokol; API Literal ano/ne/None je užší než String4 v DB.

**Čas a souběh:** Synchronní guard→DDL v pořadí revizí, bez vlastního mutexu. Vnější env má transaction context, ale doba DDL/commit/rollback konkrétní DB nejsou ověřeny. Přidání pole nevytvoří jeho historické časové hodnoty.

**Parametry:** Žádné explicitní. Implicitně Alembic bind a deklarace modulu.

**Neprovedené příklady:** MEAL-MIG-EX-10, MEAL-MIG-EX-23, MEAL-MIG-EX-31; viz [syntetická očekávání](../../technika/migrace-jidla-a-bolusu-0095-0100.md#migrace-jidla-bolus-priklady).

<a id="symbol-cebb4d91fea01cb9"></a>
### 0097 · `downgrade`

ID `SYMBOL-cebb4d91fea01cb9`, rozsah 62–64.

```python
def downgrade() -> None:
```

**Účel:** Odstraní schémové rozšíření revize 0097 a hodnoty v jejích polích.

**Vstupy a předpoklady:** Bez parametrů; aktuální katalog a případně přítomné objekty insulin_doses.pizza_label.

**Výstup:** Implicitní None; chybějící tabulky/pole podle guardů vedou k no-op, ne k obnově.

**Postup a větve:** Je-li název sloupce přítomný, drop_column; jinak žádná změna.

**Potenciální účinky:** Ztrácí uložené ano/ne a jejich vliv na pozdější interpretaci; nové NULL neobnovuje původní odpověď.

**Chyby a meze:** Presence guard není obnova obsahu ani převod současného ORM na starší schéma. Chyby inspekce/drop propagují; nemá vlastní catch/retry. Dnešní modely mohou nad odebraným polem selhávat.

**Volající a následné použití:** Alembic downgrade 0097→0096. Startup upgrade(head) tuto sestupnou funkci nevybírá. Aplikační čtenáři nejsou jejími callery. InsulinDose a update_pizza_label zapisují volbu a po commitu mohou přestavět protokol; API Literal ano/ne/None je užší než String4 v DB.

**Čas a souběh:** Synchronní kontroly a drop v daném/obráceném pořadí. Nečeká na doběh API zapisovačů a nemá jejich aplikační zámek; nový upgrade nevrátí původní obsah.

**Parametry:** Žádné explicitní. Implicitně Alembic bind a deklarace modulu.

**Neprovedené příklady:** MEAL-MIG-EX-11; viz [syntetická očekávání](../../technika/migrace-jidla-a-bolusu-0095-0100.md#migrace-jidla-bolus-priklady).

## Revize 0098

Zdroj `backend/migrations/versions/0098_rozpad_davky_jidla.py`, 102 řádků, SHA256 `66b30c26f5fcc314aa14e1004a35286fe6f76f40417f30cc6e180d9e894aee8e`.

<a id="symbol-9ff7830730d2cb68"></a>
### 0098 · `_column_exists`

ID `SYMBOL-9ff7830730d2cb68`, rozsah 79–83.

```python
def _column_exists(table: str, column: str) -> bool:
```

**Účel:** Zjistí podle názvu sloupec pro presence guard revize 0098.

**Vstupy a předpoklady:** Parametry table:str a column:str; callery předávají konkrétní bolus_suggestions.isf_used, bolus_suggestions.target_used, bolus_suggestions.midi_avg_new, bolus_suggestions.kdy_pichnout_kod, bolus_suggestions.kdy_pichnout_min, bolus_suggestions.kontext_aktivity, bolus_suggestions.davka_bplus, bolus_suggestions.iob_jidlo_pouzity, bolus_suggestions.iob_korekce_pouzity, meal_protocols.meal_part_u, meal_protocols.correction_part_u, meal_protocols.iob_part_u, meal_protocols.trend_part_u, meal_protocols.split_source, meal_protocols.split_isf, meal_protocols.split_target, meal_protocols.prvni_davka_offset_min, meal_protocols.kontext_aktivity. Aktivní Alembic bind, nikoli předaná data pacienta.

**Výstup:** bool: False při absenci celé tabulky nebo názvu, True při shodě názvu; ne validace definice.

**Postup a větve:** Získá inspector sa.inspect(op.get_bind()); has_table(table) == False vrací False; jinak any(c["name"] == column for c in insp.get_columns(table)).

**Potenciální účinky:** Potenciální čtení DB katalogu přes Inspector.get_columns; žádné DDL/DML ani změna hodnot řádků.

**Chyby a meze:** Neověřuje typ/default/nullability/komentář. Chyby inspekce propagují. Chybějící tabulka vrací False a upgrade ji potom neumí vytvořit.

**Volající a následné použití:** Pouze vlastní upgrade a downgrade revize 0098; sa.inspect a op.get_bind jsou callee, ne běžný API endpoint.

**Čas a souběh:** Synchronní katalogová kontrola s krátkým průchodem any; není atomický check-and-DDL ani vlastní zámek. Konkrétní katalog nebyl čten.

**Parametry:** `table: str` — Název tabulky aktivního katalogu.; `column: str` — Přesné jméno sloupce, nikoli typ/hodnota.

**Neprovedené příklady:** MEAL-MIG-EX-12; viz [syntetická očekávání](../../technika/migrace-jidla-a-bolusu-0095-0100.md#migrace-jidla-bolus-priklady).

<a id="symbol-af4689850639be65"></a>
### 0098 · `upgrade`

ID `SYMBOL-af4689850639be65`, rozsah 86–92.

```python
def upgrade() -> None:
```

**Účel:** Připraví 18 nullable polí rozpadu, vedlejších návrhů a časového/pohybového kontextu ve dvou tabulkách.

**Vstupy a předpoklady:** Bez explicitních parametrů; aktivní op bind a existující cílové tabulky. Konkrétní cíle: bolus_suggestions.isf_used, bolus_suggestions.target_used, bolus_suggestions.midi_avg_new, bolus_suggestions.kdy_pichnout_kod, bolus_suggestions.kdy_pichnout_min, bolus_suggestions.kontext_aktivity, bolus_suggestions.davka_bplus, bolus_suggestions.iob_jidlo_pouzity, bolus_suggestions.iob_korekce_pouzity, meal_protocols.meal_part_u, meal_protocols.correction_part_u, meal_protocols.iob_part_u, meal_protocols.trend_part_u, meal_protocols.split_source, meal_protocols.split_isf, meal_protocols.split_target, meal_protocols.prvni_davka_offset_min, meal_protocols.kontext_aktivity.

**Výstup:** Implicitní None při skip i po dokončení. Cílové deklarace jsou nullable=True; bez server_default a bez backfillu.

**Postup a větve:** Projde _SLOUPCE v deklarovaném pořadí a každý chybějící sloupec přidá. Nevytváří cílové tabulky.

**Potenciální účinky:** Mění schéma/komentáře; neprovádí výpočet dávky, snímku, klasifikace, UPDATE historických dat nebo fyzické podání inzulinu.

**Chyby a meze:** Guard kontroluje jen jméno sloupce; existující špatný typ/default/nullability neopraví. Chybějící tabulka → helper False → add_column může selhat. Žádný catch/retry nebo kompenzace.

**Volající a následné použití:** Alembic upgrade 0098 po 0097, env.py::do_run_migrations / run_migrations_offline → alembic.context.run_migrations(); startup žádá head přes executor pod vnějším advisory lockem. Bolus kalkulačka ukládá zaznamenané složky na návrh; nastav_rozpad a rozpad_pro_protokol plní protokol později. Samostatný skript má apply/dry-run a commit/rollback; migrace jej neimportuje ani nevolá.

**Čas a souběh:** Synchronní guard→DDL v pořadí revizí, bez vlastního mutexu. Vnější env má transaction context, ale doba DDL/commit/rollback konkrétní DB nejsou ověřeny. Přidání pole nevytvoří jeho historické časové hodnoty.

**Parametry:** Žádné explicitní. Implicitně Alembic bind a deklarace modulu.

**Neprovedené příklady:** MEAL-MIG-EX-13, MEAL-MIG-EX-24, MEAL-MIG-EX-32; viz [syntetická očekávání](../../technika/migrace-jidla-a-bolusu-0095-0100.md#migrace-jidla-bolus-priklady).

<a id="symbol-7a4072b70a30f471"></a>
### 0098 · `downgrade`

ID `SYMBOL-7a4072b70a30f471`, rozsah 95–98.

```python
def downgrade() -> None:
```

**Účel:** Odstraní schémové rozšíření revize 0098 a hodnoty v jejích polích.

**Vstupy a předpoklady:** Bez parametrů; aktuální katalog a případně přítomné objekty bolus_suggestions.isf_used, bolus_suggestions.target_used, bolus_suggestions.midi_avg_new, bolus_suggestions.kdy_pichnout_kod, bolus_suggestions.kdy_pichnout_min, bolus_suggestions.kontext_aktivity, bolus_suggestions.davka_bplus, bolus_suggestions.iob_jidlo_pouzity, bolus_suggestions.iob_korekce_pouzity, meal_protocols.meal_part_u, meal_protocols.correction_part_u, meal_protocols.iob_part_u, meal_protocols.trend_part_u, meal_protocols.split_source, meal_protocols.split_isf, meal_protocols.split_target, meal_protocols.prvni_davka_offset_min, meal_protocols.kontext_aktivity.

**Výstup:** Implicitní None; chybějící tabulky/pole podle guardů vedou k no-op, ne k obnově.

**Postup a větve:** Projde reversed(_SLOUPCE) a odstraní nalezené sloupce.

**Potenciální účinky:** Ztrácí rozpad a zaznamenaný kontext; nové přidání polí nic nepřepočítá. Přestavba má vlastní podmínky a není záruka identické historické obnovy.

**Chyby a meze:** Presence guard není obnova obsahu ani převod současného ORM na starší schéma. Chyby inspekce/drop propagují; nemá vlastní catch/retry. Dnešní modely mohou nad odebraným polem selhávat.

**Volající a následné použití:** Alembic downgrade 0098→0097. Startup upgrade(head) tuto sestupnou funkci nevybírá. Aplikační čtenáři nejsou jejími callery. Bolus kalkulačka ukládá zaznamenané složky na návrh; nastav_rozpad a rozpad_pro_protokol plní protokol později. Samostatný skript má apply/dry-run a commit/rollback; migrace jej neimportuje ani nevolá.

**Čas a souběh:** Synchronní kontroly a drop v daném/obráceném pořadí. Nečeká na doběh API zapisovačů a nemá jejich aplikační zámek; nový upgrade nevrátí původní obsah.

**Parametry:** Žádné explicitní. Implicitně Alembic bind a deklarace modulu.

**Neprovedené příklady:** MEAL-MIG-EX-14; viz [syntetická očekávání](../../technika/migrace-jidla-a-bolusu-0095-0100.md#migrace-jidla-bolus-priklady).

## Revize 0099

Zdroj `backend/migrations/versions/0099_na_pero.py`, 70 řádků, SHA256 `76e3e983b4c8fb902c89cb8c929c708393093d16595b63b959831e97e640db3a`.

<a id="symbol-db723b93cac9dc1a"></a>
### 0099 · `_column_exists`

ID `SYMBOL-db723b93cac9dc1a`, rozsah 47–51.

```python
def _column_exists(table: str, column: str) -> bool:
```

**Účel:** Zjistí podle názvu sloupec pro presence guard revize 0099.

**Vstupy a předpoklady:** Parametry table:str a column:str; callery předávají konkrétní bolus_suggestions.pen_dose_u, user_pen_configs.dose_step_u. Aktivní Alembic bind, nikoli předaná data pacienta.

**Výstup:** bool: False při absenci celé tabulky nebo názvu, True při shodě názvu; ne validace definice.

**Postup a větve:** Získá inspector sa.inspect(op.get_bind()); has_table(table) == False vrací False; jinak any(c["name"] == column for c in insp.get_columns(table)).

**Potenciální účinky:** Potenciální čtení DB katalogu přes Inspector.get_columns; žádné DDL/DML ani změna hodnot řádků.

**Chyby a meze:** Neověřuje typ/default/nullability/komentář. Chyby inspekce propagují. Chybějící tabulka vrací False a upgrade ji potom neumí vytvořit.

**Volající a následné použití:** Pouze vlastní upgrade a downgrade revize 0099; sa.inspect a op.get_bind jsou callee, ne běžný API endpoint.

**Čas a souběh:** Synchronní katalogová kontrola s krátkým průchodem any; není atomický check-and-DDL ani vlastní zámek. Konkrétní katalog nebyl čten.

**Parametry:** `table: str` — Název tabulky aktivního katalogu.; `column: str` — Přesné jméno sloupce, nikoli typ/hodnota.

**Neprovedené příklady:** MEAL-MIG-EX-15; viz [syntetická očekávání](../../technika/migrace-jidla-a-bolusu-0095-0100.md#migrace-jidla-bolus-priklady).

<a id="symbol-f44bfcf5a73f9214"></a>
### 0099 · `upgrade`

ID `SYMBOL-f44bfcf5a73f9214`, rozsah 54–60.

```python
def upgrade() -> None:
```

**Účel:** Připraví dvě nullable pole pro zobrazenou hodnotu Na pero a zálohu nahlášeného kroku.

**Vstupy a předpoklady:** Bez explicitních parametrů; aktivní op bind a existující cílové tabulky. Konkrétní cíle: bolus_suggestions.pen_dose_u, user_pen_configs.dose_step_u.

**Výstup:** Implicitní None při skip i po dokončení. Cílové deklarace jsou nullable=True; bez server_default a bez backfillu.

**Postup a větve:** Projde _SLOUPCE v deklarovaném pořadí a každý chybějící sloupec přidá. Nevytváří cílové tabulky.

**Potenciální účinky:** Mění schéma/komentáře; neprovádí výpočet dávky, snímku, klasifikace, UPDATE historických dat nebo fyzické podání inzulinu.

**Chyby a meze:** Guard kontroluje jen jméno sloupce; existující špatný typ/default/nullability neopraví. Chybějící tabulka → helper False → add_column může selhat. Žádný catch/retry nebo kompenzace.

**Volající a následné použití:** Alembic upgrade 0099 po 0098, env.py::do_run_migrations / run_migrations_offline → alembic.context.run_migrations(); startup žádá head přes executor pod vnějším advisory lockem. Router /suggest a /korekce uloží pen_dose_u zvláštním podmíněným UPDATE/commit s catch/rollback. Pen config upsert mění dose_step_u jen při přítomném poli; krok pro kartu se předává requestem, ne migračním defaultem.

**Čas a souběh:** Synchronní guard→DDL v pořadí revizí, bez vlastního mutexu. Vnější env má transaction context, ale doba DDL/commit/rollback konkrétní DB nejsou ověřeny. Přidání pole nevytvoří jeho historické časové hodnoty.

**Parametry:** Žádné explicitní. Implicitně Alembic bind a deklarace modulu.

**Neprovedené příklady:** MEAL-MIG-EX-16, MEAL-MIG-EX-25, MEAL-MIG-EX-33; viz [syntetická očekávání](../../technika/migrace-jidla-a-bolusu-0095-0100.md#migrace-jidla-bolus-priklady).

<a id="symbol-1975a517982226ca"></a>
### 0099 · `downgrade`

ID `SYMBOL-1975a517982226ca`, rozsah 63–66.

```python
def downgrade() -> None:
```

**Účel:** Odstraní schémové rozšíření revize 0099 a hodnoty v jejích polích.

**Vstupy a předpoklady:** Bez parametrů; aktuální katalog a případně přítomné objekty bolus_suggestions.pen_dose_u, user_pen_configs.dose_step_u.

**Výstup:** Implicitní None; chybějící tabulky/pole podle guardů vedou k no-op, ne k obnově.

**Postup a větve:** Projde reversed(_SLOUPCE) a odstraní nalezené sloupce.

**Potenciální účinky:** Ztrácí zobrazovanou dávku a zálohu kroku; nový údaj může vzniknout až dalším kompatibilním hlášením.

**Chyby a meze:** Presence guard není obnova obsahu ani převod současného ORM na starší schéma. Chyby inspekce/drop propagují; nemá vlastní catch/retry. Dnešní modely mohou nad odebraným polem selhávat.

**Volající a následné použití:** Alembic downgrade 0099→0098. Startup upgrade(head) tuto sestupnou funkci nevybírá. Aplikační čtenáři nejsou jejími callery. Router /suggest a /korekce uloží pen_dose_u zvláštním podmíněným UPDATE/commit s catch/rollback. Pen config upsert mění dose_step_u jen při přítomném poli; krok pro kartu se předává requestem, ne migračním defaultem.

**Čas a souběh:** Synchronní kontroly a drop v daném/obráceném pořadí. Nečeká na doběh API zapisovačů a nemá jejich aplikační zámek; nový upgrade nevrátí původní obsah.

**Parametry:** Žádné explicitní. Implicitně Alembic bind a deklarace modulu.

**Neprovedené příklady:** MEAL-MIG-EX-17; viz [syntetická očekávání](../../technika/migrace-jidla-a-bolusu-0095-0100.md#migrace-jidla-bolus-priklady).

## Revize 0100

Zdroj `backend/migrations/versions/0100_druh_navrhu_korekce.py`, 66 řádků, SHA256 `ca825afe96bd44983e32e97d820190bf6d8fdf870b27d2331c321bc79eec4130`.

<a id="symbol-1548332ca09d2384"></a>
### 0100 · `_column_exists`

ID `SYMBOL-1548332ca09d2384`, rozsah 41–45.

```python
def _column_exists(table: str, column: str) -> bool:
```

**Účel:** Zjistí podle názvu sloupec pro presence guard revize 0100.

**Vstupy a předpoklady:** Parametry table:str a column:str; callery předávají konkrétní bolus_suggestions.druh. Aktivní Alembic bind, nikoli předaná data pacienta.

**Výstup:** bool: False při absenci celé tabulky nebo názvu, True při shodě názvu; ne validace definice.

**Postup a větve:** Získá inspector sa.inspect(op.get_bind()); has_table(table) == False vrací False; jinak any(c["name"] == column for c in insp.get_columns(table)).

**Potenciální účinky:** Potenciální čtení DB katalogu přes Inspector.get_columns; žádné DDL/DML ani změna hodnot řádků.

**Chyby a meze:** Neověřuje typ/default/nullability/komentář. Chyby inspekce propagují. Chybějící tabulka vrací False a upgrade ji potom neumí vytvořit.

**Volající a následné použití:** Pouze vlastní upgrade a downgrade revize 0100; sa.inspect a op.get_bind jsou callee, ne běžný API endpoint.

**Čas a souběh:** Synchronní katalogová kontrola s krátkým průchodem any; není atomický check-and-DDL ani vlastní zámek. Konkrétní katalog nebyl čten.

**Parametry:** `table: str` — Název tabulky aktivního katalogu.; `column: str` — Přesné jméno sloupce, nikoli typ/hodnota.

**Neprovedené příklady:** MEAL-MIG-EX-18; viz [syntetická očekávání](../../technika/migrace-jidla-a-bolusu-0095-0100.md#migrace-jidla-bolus-priklady).

<a id="symbol-12fb72ad18197075"></a>
### 0100 · `upgrade`

ID `SYMBOL-12fb72ad18197075`, rozsah 48–57.

```python
def upgrade() -> None:
```

**Účel:** Připraví nullable druh návrhu se serverovým defaultem jidlo.

**Vstupy a předpoklady:** Bez explicitních parametrů; aktivní op bind a existující cílové tabulky. Konkrétní cíle: bolus_suggestions.druh.

**Výstup:** Implicitní None při skip i po dokončení. Cílové deklarace jsou nullable=True; jen druh má server_default sa.text("'jidlo'").

**Postup a větve:** Při nenalezeném názvu sloupce provede jediný add_column; jinak skončí bez DDL. Nevytváří cílové tabulky.

**Potenciální účinky:** Mění schéma/komentář a deklaruje serverový default jidlo pro jeho databázové uplatnění; neprovádí samostatné UPDATE, rozpoznání historických korekcí, volání kalkulačky nebo fyzické podání inzulinu.

**Chyby a meze:** Guard kontroluje jen jméno sloupce; existující špatný typ/default/nullability neopraví. Chybějící tabulka → helper False → add_column může selhat. Žádný catch/retry nebo kompenzace.

**Volající a následné použití:** Alembic upgrade 0100 po 0099, env.py::do_run_migrations / run_migrations_offline → alembic.context.run_migrations(); startup žádá head přes executor pod vnějším advisory lockem. Současný BolusSuggestion má server_default jidlo a korekce_dose při ukládání výslovně druh=korekce a meal_id=None. Migrace nerozpoznává staré korekce ani nevolá kalkulačku.

**Čas a souběh:** Synchronní guard→DDL v pořadí revizí, bez vlastního mutexu. Vnější env má transaction context, ale doba DDL/commit/rollback konkrétní DB nejsou ověřeny. Default jidlo je deklarace schématu, nikoli pozorování účtů; explicitní NULL je stále dovoleno.

**Parametry:** Žádné explicitní. Implicitně Alembic bind a deklarace modulu.

**Neprovedené příklady:** MEAL-MIG-EX-19, MEAL-MIG-EX-26, MEAL-MIG-EX-34; viz [syntetická očekávání](../../technika/migrace-jidla-a-bolusu-0095-0100.md#migrace-jidla-bolus-priklady).

<a id="symbol-719746450075619b"></a>
### 0100 · `downgrade`

ID `SYMBOL-719746450075619b`, rozsah 60–62.

```python
def downgrade() -> None:
```

**Účel:** Odstraní schémové rozšíření revize 0100 a hodnoty v jejích polích.

**Vstupy a předpoklady:** Bez parametrů; aktuální katalog a případně přítomné objekty bolus_suggestions.druh.

**Výstup:** Implicitní None; chybějící tabulky/pole podle guardů vedou k no-op, ne k obnově.

**Postup a větve:** Je-li název sloupce přítomný, drop_column; jinak žádná změna.

**Potenciální účinky:** Ztrácí rozlišení jidlo/korekce; nový default jidlo neumí obnovit původní korekční hodnoty.

**Chyby a meze:** Presence guard není obnova obsahu ani převod současného ORM na starší schéma. Chyby inspekce/drop propagují; nemá vlastní catch/retry. Dnešní modely mohou nad odebraným polem selhávat.

**Volající a následné použití:** Alembic downgrade 0100→0099. Startup upgrade(head) tuto sestupnou funkci nevybírá. Aplikační čtenáři nejsou jejími callery. Současný BolusSuggestion má server_default jidlo a korekce_dose při ukládání výslovně druh=korekce a meal_id=None. Migrace nerozpoznává staré korekce ani nevolá kalkulačku.

**Čas a souběh:** Synchronní kontroly a drop v daném/obráceném pořadí. Nečeká na doběh API zapisovačů a nemá jejich aplikační zámek; nový upgrade nevrátí původní obsah.

**Parametry:** Žádné explicitní. Implicitně Alembic bind a deklarace modulu.

**Neprovedené příklady:** MEAL-MIG-EX-20, MEAL-MIG-EX-35; viz [syntetická očekávání](../../technika/migrace-jidla-a-bolusu-0095-0100.md#migrace-jidla-bolus-priklady).

## Schémová pole

Všech 36 polí je nullable. Žádný default znamená absenci explicitního server_default v dané migraci. Jen druh má default jidlo; explicitní NULL zůstává dovoleno. Pole není provedený výpočet nebo pořízení snímku.

| Revize / tabulka.pole | Typ | Server default | Význam a jednotka | Deklarace |
|---|---|---|---|---|
| 0095 / `meals.kcal` | `Float` | Žádný | Energetická hodnota na výchozí porci. Jednotka: kcal. | 52–53 |
| 0095 / `meals.protein_g` | `Float` | Žádný | Bílkoviny na výchozí porci. Jednotka: g. | 54–55 |
| 0095 / `meals.fat_g` | `Float` | Žádný | Tuky na výchozí porci. Jednotka: g. | 56–57 |
| 0095 / `meals.fiber_g` | `Float` | Žádný | Vláknina na výchozí porci. Jednotka: g. | 58–59 |
| 0095 / `meals.portion_grams` | `Float` | Žádný | Hmotnost výchozí porce; není další snědená porce. Jednotka: g. | 60–61 |
| 0095 / `meals.source` | `String(20)` | Žádný | Původ katalogové položky; text není DB enum. Jednotka: bez jednotky. | 62–63 |
| 0095 / `meal_events.nutrition_carbs_g` | `Float` | Žádný | Snímek sacharidů za snědenou porci. Jednotka: g. | 64–65 |
| 0095 / `meal_events.nutrition_kcal` | `Float` | Žádný | Snímek energie za snědenou porci. Jednotka: kcal. | 66–67 |
| 0095 / `meal_events.nutrition_protein_g` | `Float` | Žádný | Snímek bílkovin za snědenou porci. Jednotka: g. | 68–69 |
| 0095 / `meal_events.nutrition_fat_g` | `Float` | Žádný | Snímek tuků za snědenou porci. Jednotka: g. | 70–71 |
| 0095 / `meal_events.nutrition_fiber_g` | `Float` | Žádný | Snímek vlákniny za snědenou porci. Jednotka: g. | 72–73 |
| 0095 / `meal_events.nutrition_snapshot_at` | `DateTime(timezone=True)` | Žádný | Čas vytvoření snímku, nikoli automaticky čas jídla. Jednotka: čas s pásmem. | 74–75 |
| 0095 / `meal_events.nutrition_source` | `String(12)` | Žádný | Původ snímku catalog/client podle služby; DB nemá enum. Jednotka: bez jednotky. | 76–77 |
| 0096 / `bolus_suggestions.strop_odkryt_at` | `DateTime(timezone=True)` | Žádný | Zaznamenané odkrytí čísla bez IOB stropu; NULL nerozliší starý klient a nezaznamenané klepnutí. Jednotka: čas s pásmem. | 51–57 |
| 0097 / `insulin_doses.pizza_label` | `String(4)` | Žádný | Odpověď ano/ne nebo neoznačeno NULL; DB nemá CHECK povolených textů. Jednotka: bez jednotky. | 52–58 |
| 0098 / `bolus_suggestions.isf_used` | `Float` | Žádný | ISF zaznamenaný u návrhu. Jednotka: mmol/l na 1 U; aplikační význam, samotné DDL pouze Float. | 54–54 |
| 0098 / `bolus_suggestions.target_used` | `Float` | Žádný | Korekční cíl zaznamenaný u návrhu. Jednotka: mmol/l; aplikační význam, samotné DDL pouze Float. | 55–55 |
| 0098 / `bolus_suggestions.midi_avg_new` | `Float` | Žádný | Vedlejší nový základ historie nanečisto. Jednotka: U. | 56–57 |
| 0098 / `bolus_suggestions.kdy_pichnout_kod` | `String(16)` | Žádný | Kód časové rady, bez DB výčtu hodnot. Jednotka: bez jednotky. | 58–58 |
| 0098 / `bolus_suggestions.kdy_pichnout_min` | `Integer` | Žádný | Odstup rady v minutách před jídlem; bez DB mezí. Jednotka: min. | 59–59 |
| 0098 / `bolus_suggestions.kontext_aktivity` | `JSONB` | Žádný | Kontext pohybu k návrhu; JSONB bez kontroly tvaru. Jednotka: JSON. | 60–60 |
| 0098 / `bolus_suggestions.davka_bplus` | `Float` | Žádný | Vedlejší dávka B+ nanečisto, není podaná dávka. Jednotka: U. | 61–62 |
| 0098 / `bolus_suggestions.iob_jidlo_pouzity` | `Float` | Žádný | Zaznamenaná použitá jídelní složka IOB. Jednotka: U. | 63–63 |
| 0098 / `bolus_suggestions.iob_korekce_pouzity` | `Float` | Žádný | Zaznamenaná použitá korekční složka IOB. Jednotka: U. | 64–64 |
| 0098 / `meal_protocols.meal_part_u` | `Float` | Žádný | Část první dávky připsaná jídlu. Jednotka: U. | 65–65 |
| 0098 / `meal_protocols.correction_part_u` | `Float` | Žádný | Korekční část rozpadu. Jednotka: U. | 66–66 |
| 0098 / `meal_protocols.iob_part_u` | `Float` | Žádný | Kladně zaznamenaný odečet kvůli IOB. Jednotka: U. | 67–67 |
| 0098 / `meal_protocols.trend_part_u` | `Float` | Žádný | Trendová část rozpadu. Jednotka: U. | 68–68 |
| 0098 / `meal_protocols.split_source` | `String(16)` | Žádný | Původ rozpadu včetně dopocet_bez_cgm; text není DB enum. Jednotka: bez jednotky. | 69–70 |
| 0098 / `meal_protocols.split_isf` | `Float` | Žádný | ISF použitý v rozkladu. Jednotka: mmol/l na 1 U; aplikační význam, samotné DDL pouze Float. | 71–71 |
| 0098 / `meal_protocols.split_target` | `Float` | Žádný | Korekční cíl použitý v rozkladu. Jednotka: mmol/l; aplikační význam, samotné DDL pouze Float. | 72–72 |
| 0098 / `meal_protocols.prvni_davka_offset_min` | `Integer` | Žádný | Čas první dávky vůči jídlu; záporné číslo je před jídlem. Jednotka: min. | 73–74 |
| 0098 / `meal_protocols.kontext_aktivity` | `JSONB` | Žádný | Kontext pohybu kolem protokolu; bez DB kontroly struktury. Jednotka: JSON. | 75–75 |
| 0099 / `bolus_suggestions.pen_dose_u` | `Float` | Žádný | Hodnota Na pero vypočtená pro odpověď a případně dodatečně uložená; sama nedokládá vykreslení karty, podání nebo změnu suggested_dose. Jednotka: U. | 40–41 |
| 0099 / `user_pen_configs.dose_step_u` | `Float` | Žádný | Záloha nahlášeného kroku pera; chybějící není implicitní 1 U. Jednotka: U. | 42–43 |
| 0100 / `bolus_suggestions.druh` | `String(16)` | `'jidlo'` | Druh návrhu jidlo/korekce dle aplikace; default není DB enum a NULL je dovolen. Jednotka: bez jednotky. | 52–56 |

## Šest CHECK omezení revize 0095

Přítomnost se kontroluje podle jména, ne shody výrazu. Podmínky nevypočítávají ani neopravují data a nenahrazují celou aplikační validaci.

| Tabulka | Explicitní jméno | Podmínka |
|---|---|---|
| `meals` | `ck_meals_kcal_nonneg` | `kcal IS NULL OR kcal >= 0` |
| `meals` | `ck_meals_protein_nonneg` | `protein_g IS NULL OR protein_g >= 0` |
| `meals` | `ck_meals_fat_nonneg` | `fat_g IS NULL OR fat_g >= 0` |
| `meals` | `ck_meals_fiber_nonneg` | `fiber_g IS NULL OR fiber_g >= 0` |
| `meals` | `ck_meals_portion_grams_pos` | `portion_grams IS NULL OR portion_grams > 0` |
| `meal_events` | `ck_events_nutrition_nonneg` | `(nutrition_carbs_g IS NULL OR nutrition_carbs_g >= 0) AND (nutrition_kcal IS NULL OR nutrition_kcal >= 0) AND (nutrition_protein_g IS NULL OR nutrition_protein_g >= 0) AND (nutrition_fat_g IS NULL OR nutrition_fat_g >= 0) AND (nutrition_fiber_g IS NULL OR nutrition_fiber_g >= 0)` |

## Modulové deklarace

COLUMNS/_SLOUPCE a CHECKS jsou v předchozích tabulkách ve zdrojovém pořadí. Jde o typovanou dokumentační projekci, nikoli importované SQLAlchemy objekty.

| Revize | Deklarace | Hodnota / role |
|---|---|---|
| 0095 | `revision` | `"0095"` Registrační metadata, nikoli pozorovaný stav instance. |
| 0095 | `down_revision` | `"0094"` Registrační metadata, nikoli pozorovaný stav instance. |
| 0095 | `branch_labels` | `null` Registrační metadata, nikoli pozorovaný stav instance. |
| 0095 | `depends_on` | `null` Registrační metadata, nikoli pozorovaný stav instance. |
| 0095 | `COLUMNS` | 13 uspořádaných položek, viz předchozí tabulky. Konkrétní cíl nebo uspořádaná projekce; komentáře zachovává celý zdroj. |
| 0095 | `CHECKS` | 6 uspořádaných položek, viz předchozí tabulky. Konkrétní cíl nebo uspořádaná projekce; komentáře zachovává celý zdroj. |
| 0096 | `revision` | `"0096"` Registrační metadata, nikoli pozorovaný stav instance. |
| 0096 | `down_revision` | `"0095"` Registrační metadata, nikoli pozorovaný stav instance. |
| 0096 | `branch_labels` | `null` Registrační metadata, nikoli pozorovaný stav instance. |
| 0096 | `depends_on` | `null` Registrační metadata, nikoli pozorovaný stav instance. |
| 0096 | `TABLE` | `"bolus_suggestions"` Konkrétní cíl nebo uspořádaná projekce; komentáře zachovává celý zdroj. |
| 0096 | `COLUMN` | `"strop_odkryt_at"` Konkrétní cíl nebo uspořádaná projekce; komentáře zachovává celý zdroj. |
| 0097 | `revision` | `"0097"` Registrační metadata, nikoli pozorovaný stav instance. |
| 0097 | `down_revision` | `"0096"` Registrační metadata, nikoli pozorovaný stav instance. |
| 0097 | `branch_labels` | `null` Registrační metadata, nikoli pozorovaný stav instance. |
| 0097 | `depends_on` | `null` Registrační metadata, nikoli pozorovaný stav instance. |
| 0097 | `TABLE` | `"insulin_doses"` Konkrétní cíl nebo uspořádaná projekce; komentáře zachovává celý zdroj. |
| 0097 | `COLUMN` | `"pizza_label"` Konkrétní cíl nebo uspořádaná projekce; komentáře zachovává celý zdroj. |
| 0098 | `revision` | `"0098"` Registrační metadata, nikoli pozorovaný stav instance. |
| 0098 | `down_revision` | `"0097"` Registrační metadata, nikoli pozorovaný stav instance. |
| 0098 | `branch_labels` | `null` Registrační metadata, nikoli pozorovaný stav instance. |
| 0098 | `depends_on` | `null` Registrační metadata, nikoli pozorovaný stav instance. |
| 0098 | `_SLOUPCE` | 18 uspořádaných položek, viz předchozí tabulky. Konkrétní cíl nebo uspořádaná projekce; komentáře zachovává celý zdroj. |
| 0099 | `revision` | `"0099"` Registrační metadata, nikoli pozorovaný stav instance. |
| 0099 | `down_revision` | `"0098"` Registrační metadata, nikoli pozorovaný stav instance. |
| 0099 | `branch_labels` | `null` Registrační metadata, nikoli pozorovaný stav instance. |
| 0099 | `depends_on` | `null` Registrační metadata, nikoli pozorovaný stav instance. |
| 0099 | `_SLOUPCE` | 2 uspořádaných položek, viz předchozí tabulky. Konkrétní cíl nebo uspořádaná projekce; komentáře zachovává celý zdroj. |
| 0100 | `revision` | `"0100"` Registrační metadata, nikoli pozorovaný stav instance. |
| 0100 | `down_revision` | `"0099"` Registrační metadata, nikoli pozorovaný stav instance. |
| 0100 | `branch_labels` | `null` Registrační metadata, nikoli pozorovaný stav instance. |
| 0100 | `depends_on` | `null` Registrační metadata, nikoli pozorovaný stav instance. |
| 0100 | `_TABULKA` | `"bolus_suggestions"` Konkrétní cíl nebo uspořádaná projekce; komentáře zachovává celý zdroj. |
| 0100 | `_SLOUPEC` | `"druh"` Konkrétní cíl nebo uspořádaná projekce; komentáře zachovává celý zdroj. |

## Sedm vnitřních generátorových rolí

Predikát dostane jednu reflektovanou položku a vrátí Boolean pro any. První shoda ukončí průchod. Porovnání nemění DB; katalogové čtení provádí inspector. Nejde o další raw funkce nebo async callbacky.

| Vlastník | Řádek | Predikát |
|---|---|---|
| `SYMBOL-1199a72cf4b1b862` | 104 | `c["name"] == column`; zachycená hodnota `column` |
| `SYMBOL-33e261255863295e` | 111 | `c.get("name") == name`; zachycená hodnota `name` |
| `SYMBOL-9425afa3c051be8d` | 44 | `c["name"] == column`; zachycená hodnota `column` |
| `SYMBOL-9daf54f4feb37a74` | 45 | `c["name"] == column`; zachycená hodnota `column` |
| `SYMBOL-9ff7830730d2cb68` | 83 | `c["name"] == column`; zachycená hodnota `column` |
| `SYMBOL-db723b93cac9dc1a` | 51 | `c["name"] == column`; zachycená hodnota `column` |
| `SYMBOL-1548332ca09d2384` | 45 | `c["name"] == column`; zachycená hodnota `column` |
