# Reference migrací potravin, korekčních polí a vazeb 0026–0030

[Technický tok](../../technika/migrace-potravin-korekcnich-poli-a-vazeb-0026-0030.md) · [Reference implementace](../README.md)

Všech deset původních raw funkcí má samostatnou kartu. Pole, importované namespace a raw SQL CASE nejsou další vlastní funkce. Aplikace, SQL, DB, testy a migrace **NOT_EXECUTED**.

## Primární otisky

| Soubor | Řádků | SHA-256 |
|---|---:|---|
| `backend/migrations/versions/0026_public_foods.py` | 69 | `b2a5922f83aec5398ba269d57b2fb8ffe0e61ee1b15293ad8c08229faa925da8` |
| `backend/migrations/versions/0027_target_postmeal.py` | 25 | `8fb67c814b9ea26c8eff057230c57af34a71c7b0a9d6f3017192d2c967f16dfd` |
| `backend/migrations/versions/0028_isf_manual.py` | 24 | `cef0e220d8629afef79889d31da4930e781aa71c5f4ba5667a4f7fe876970c63` |
| `backend/migrations/versions/0029_iob_cluster_bucket.py` | 39 | `77f2e2bfbcede1b47ac8211185288a4a8519d1e4e86dec2bce06546687c7d7a6` |
| `backend/migrations/versions/0030_insulin_dose_meal_event_id.py` | 46 | `1c1d267c02676e07a1cc3b970f7b5487f4600db9f33ebf8de40298d709725e4d` |

Celkem 203 řádků. Z 0026 se převzalo dřívější přesné čtení řádků 1–20 při stejné SHA a zbytek byl nově dočten; další čtyři primaries jsou celé nově přečtené. Současné writery a modely jsou podpůrný kontext, nikoli další nově popsané jednotky této reference.

<a id="symbol-98178f4095018903"></a>
## 0026 — upgrade

**ID:** `SYMBOL-98178f4095018903` · **Soubor:** `backend/migrations/versions/0026_public_foods.py` · **Rozsah:** 16–61 · **SHA-256:** `b2a5922f83aec5398ba269d57b2fb8ffe0e61ee1b15293ad8c08229faa925da8`

```python
def upgrade() -> None:
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic předává `op` kontext a cílový/revizní stav; nejde o argument s pacientskými hodnotami. Návrat je anotovaný `None`, nikoli počet změněných řádků nebo potvrzení provedeného nasazení.

### Účel

Založí sdílenou cache veřejných potravin a její vyhledávací infrastrukturu. Nejde o osobní jídelní katalog, stažení výživových dat nebo klinické ověření potraviny.

### Vstupy a jejich význam

Bez formálních argumentů; Alembic op kontext po 0025 a PostgreSQL schopný vytvořit nebo již obsahující pg_trgm. Potřebná oprávnění a možnost rozšíření jsou vlastnost cílového prostředí, nikoli ověřený živý stav.

### Výstup

Anotovaný None; online public_foods s 20 sloupci, PK a čtyřmi indexy plus vytvořené/přítomné pg_trgm. Offline může pouze emitovat SQL. Nevkládá položky ani seed.

### Algoritmus a větve

Nejdřív op.execute CREATE EXTENSION IF NOT EXISTS pg_trgm; pak create_table s výživovými poli na 100 g, porcí a metadata. Následuje částečný barcode index, source index a dva GIN trigramové indexy přes raw SQL IF NOT EXISTS; český název má WHERE name_cs IS NOT NULL. Barcode index není unique.

### Možné účinky při volání

Online může změnit rozšíření databáze, tabulku a indexy a získat DDL zámky. Confidence C je serverový insert literál, ne ověření gramáže. Funkce nevolá OFF/USDA/BLS ani nic nevytěžuje ze skutečných účtů.

### Chyby a meze

Komentář if available neznamená zachycené selhání: extension SQL se skutečně požaduje bez try/catch. Částečně guardované indexy nedělají celý upgrade idempotentní; create_table a Alembic indexy nemají existence guard. Žádný CHECK/UNIQUE pro výživu, zdroj nebo barcode; text C není nezávislá klinická záruka.

### Skuteční volající a souvislosti

Alembic mezi 0025 a 0027. Dnešní food_lookup_service._upsert_food zapisuje PublicFood podle vlastních identitních pravidel; _lokalni_hledani čte cache přes ILIKE a další podmínky, i bez povinného použití trigramového dotazu. Foods API je registrované v main.py; není přímým callerem upgrade.

### Čas a souběh

Synchronní šest kroků včetně tří op.execute. Žádný await, lokální mutex, retry nebo timer expirace cache. IF NOT EXISTS u extension/GIN jmen nezaručuje porovnání definice již existujícího objektu; skutečný čas a blokování se zde neměřily.

**Hranice důkazu:** zdrojově doloženo; runtime/app/import/SQL/DB/test **NOT_EXECUTED**. [Příklady](#neprovedene-priklady) jsou ruční očekávání, ne provedené testy.

<a id="symbol-07850acb1cc03867"></a>
## 0026 — downgrade

**ID:** `SYMBOL-07850acb1cc03867` · **Soubor:** `backend/migrations/versions/0026_public_foods.py` · **Rozsah:** 64–69 · **SHA-256:** `b2a5922f83aec5398ba269d57b2fb8ffe0e61ee1b15293ad8c08229faa925da8`

```python
def downgrade() -> None:
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic předává `op` kontext a cílový/revizní stav; nejde o argument s pacientskými hodnotami. Návrat je anotovaný `None`, nikoli počet změněných řádků nebo potvrzení provedeného nasazení.

### Účel

Vrátí strukturální krok 0026 směrem dolů; neobnovuje původní data.

### Vstupy a jejich význam

Žádné formální parametry; Alembic op kontext po řádném návratu novějších revizí, s očekávanými objekty 0026.

### Výstup

Anotovaný None při normálním konci; online mohou zaniknout schémové objekty nebo pole, offline vznikne pouze DDL výstup. Žádné obnovené údaje v návratu.

### Algoritmus a větve

Drop raw GIN index name_cs IF EXISTS, pak name IF EXISTS; potom Alembic index source, barcode a nakonec public_foods. Bez datového exportu nebo rekonstrukční větve.

### Možné účinky při volání

Může ztratit celou cache s původem, gramážemi a metadaty. pg_trgm extension se výslovně nemaže. Online operace mohou získat DDL zámky; funkce nevyvolává HTTP ani skutečnou léčbu.

### Chyby a meze

SQL IF EXISTS u dvou GIN jmen není guard všech kroků. Nový upgrade ani znovunaplnění cache negarantuje přesnou rekonstrukci tehdejších položek; vzdálená data nebo seed se mohou lišit. Chybějící neguardovaný objekt nebo další závislost může propagovat chybu bez catch; konkrétní rollback nebyl zde zjištěn.

### Skuteční volající a souvislosti

Alembic context.run_migrations při řízeném návratu přes 0026; běžný startup command.upgrade přímo nevolá downgrade. Aktuální ORM/writer vyžaduje koordinovanou verzi aplikace a schématu.

### Čas a souběh

Synchronní drop kroky v přesném pořadí zdroje, bez await, vlastního mutexu nebo retry. Transakční účinek určuje okolní env/dialekt; odstraněný obsah nový upgrade automaticky nevrací.

**Hranice důkazu:** zdrojově doloženo; runtime/app/import/SQL/DB/test **NOT_EXECUTED**. [Příklady](#neprovedene-priklady) jsou ruční očekávání, ne provedené testy.

<a id="symbol-89e25d355677dd97"></a>
## 0027 — upgrade

**ID:** `SYMBOL-89e25d355677dd97` · **Soubor:** `backend/migrations/versions/0027_target_postmeal.py` · **Rozsah:** 19–21 · **SHA-256:** `8fb67c814b9ea26c8eff057230c57af34a71c7b0a9d6f3017192d2c967f16dfd`

```python
def upgrade() -> None:
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic předává `op` kontext a cílový/revizní stav; nejde o argument s pacientskými hodnotami. Návrat je anotovaný `None`, nikoli počet změněných řádků nebo potvrzení provedeného nasazení.

### Účel

Přidá volitelný korekční cíl glykémie do profilu pod historickým názvem target_postmeal. Sama dávku ani osobní cíl nevolí.

### Vstupy a jejich význam

Žádné formální parametry; op kontext po 0026 a existující user_profiles. Glykémie nebo profilové cíle nejsou vstupní argumenty.

### Výstup

Anotovaný None; online nullable Float bez serverového defaultu, offline odpovídající DDL. Žádný vypočtený průměr cílů v návratu.

### Algoritmus a větve

Jediné add_column target_postmeal Float nullable=True. Žádný UPDATE, CHECK, index, seed nebo změna jiného cílového pole.

### Možné účinky při volání

Online mění schéma; nevyplňuje osobní hodnotu ani nepřepočítává návrhy. SQL NULL je absence uloženého cíle, nula je odlišná číselná hodnota.

### Chyby a meze

Žádný guard/catch. Float nevynucuje meze nebo pořadí. Historická hlavička jen 2–3 h po jídle není současný rozsah použití; dnešní cíl platí pro korekce po jídle, nalačno i v noci. Aktuální API validace je samostatná a nemá se vydávat za DDL CHECK.

### Skuteční volající a souvislosti

Alembic mezi 0026 a 0028. Dnešní profilový writer provádí partial update. _vyber_korekce čte target_postmeal při is not None, jinak používá aplikační střed target_low/high s vlastními fallbacky; toto nepočítá migrace.

### Čas a souběh

Synchronní jedno add_column bez await, časovače nebo lokálního zámku. Název sloupce sám neznamená dvouhodinový trigger, účinnost nebo omezení na čas po jídle.

**Hranice důkazu:** zdrojově doloženo; runtime/app/import/SQL/DB/test **NOT_EXECUTED**. [Příklady](#neprovedene-priklady) jsou ruční očekávání, ne provedené testy.

<a id="symbol-846c883a0607f09c"></a>
## 0027 — downgrade

**ID:** `SYMBOL-846c883a0607f09c` · **Soubor:** `backend/migrations/versions/0027_target_postmeal.py` · **Rozsah:** 24–25 · **SHA-256:** `8fb67c814b9ea26c8eff057230c57af34a71c7b0a9d6f3017192d2c967f16dfd`

```python
def downgrade() -> None:
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic předává `op` kontext a cílový/revizní stav; nejde o argument s pacientskými hodnotami. Návrat je anotovaný `None`, nikoli počet změněných řádků nebo potvrzení provedeného nasazení.

### Účel

Vrátí strukturální krok 0027 směrem dolů; neobnovuje původní data.

### Vstupy a jejich význam

Žádné formální parametry; Alembic op kontext po řádném návratu novějších revizí, s očekávanými objekty 0027.

### Výstup

Anotovaný None při normálním konci; online mohou zaniknout schémové objekty nebo pole, offline vznikne pouze DDL výstup. Žádné obnovené údaje v návratu.

### Algoritmus a větve

Jediné drop_column user_profiles.target_postmeal. Bez datového exportu nebo rekonstrukční větve.

### Možné účinky při volání

Může odstranit uložený korekční cíl; nic nevrací nebo nevypočítá do jiného pole. Online operace mohou získat DDL zámky; funkce nevyvolává HTTP ani skutečnou léčbu.

### Chyby a meze

Nové nullable pole po upgrade není obnova osobní volby. Případný aplikační fallback je samostatný čtenářský kontrakt. Chybějící neguardovaný objekt nebo další závislost může propagovat chybu bez catch; konkrétní rollback nebyl zde zjištěn.

### Skuteční volající a souvislosti

Alembic context.run_migrations při řízeném návratu přes 0027; běžný startup command.upgrade přímo nevolá downgrade. Aktuální ORM/writer vyžaduje koordinovanou verzi aplikace a schématu.

### Čas a souběh

Synchronní drop kroky v přesném pořadí zdroje, bez await, vlastního mutexu nebo retry. Transakční účinek určuje okolní env/dialekt; odstraněný obsah nový upgrade automaticky nevrací.

**Hranice důkazu:** zdrojově doloženo; runtime/app/import/SQL/DB/test **NOT_EXECUTED**. [Příklady](#neprovedene-priklady) jsou ruční očekávání, ne provedené testy.

<a id="symbol-807602ac4c97078d"></a>
## 0028 — upgrade

**ID:** `SYMBOL-807602ac4c97078d` · **Soubor:** `backend/migrations/versions/0028_isf_manual.py` · **Rozsah:** 18–20 · **SHA-256:** `cef0e220d8629afef79889d31da4930e781aa71c5f4ba5667a4f7fe876970c63`

```python
def upgrade() -> None:
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic předává `op` kontext a cílový/revizní stav; nejde o argument s pacientskými hodnotami. Návrat je anotovaný `None`, nikoli počet změněných řádků nebo potvrzení provedeného nasazení.

### Účel

Přidá volitelnou ruční hodnotu ISF do profilu. Neověřuje lékařský původ ani nenastavuje absolutní přednost ručního údaje v dnešní kalkulaci.

### Vstupy a jejich význam

Bez formálních parametrů; Alembic op kontext po 0027 a user_profiles. Skutečný ISF, dávky ani TDD nejsou argumenty funkce.

### Výstup

Anotovaný None; online nullable Float sloupec isf_manual, offline DDL výstup. Žádná vybraná citlivost nebo dávka.

### Algoritmus a větve

Jediné add_column isf_manual Float nullable=True bez defaultu, CHECK nebo datového plnění. Rule of 100 v hlavičce není SQL výpočet.

### Možné účinky při volání

Online může změnit profilové schéma a získat DDL zámek. Neprovádí měření citlivosti, příjem lékařského doporučení nebo aplikaci inzulinu.

### Chyby a meze

Žádný guard/catch. Nulový/nekladný Float není v DDL vyloučený, dnešní čtenář takový ruční údaj přeskočí. Historické manual>computed z commitového popisu není dnešní pořadí. Záznam ve sloupci sám nepotvrzuje klinickou validaci nebo to, kdo jej schválil.

### Skuteční volající a souvislosti

Alembic mezi 0027 a 0029. Dnešní profile.update_profile pole zapisuje; _vyber_korekce načte kladnou ruční hodnotu a předá vyber_isf. Ten má aktuální pořadí použitelný blok→den→ruční→podmíněné 100/TDD, s vlastním nočním pravidlem. Úplný klinický výklad této služby se zde neopakuje.

### Čas a souběh

Synchronní jediné add_column; bez await, triggeru nebo vlastního mutexu. Účinnost aktuálního ručního údaje a historie výběru je věcí aplikačního čtenáře, nikoli časové migrace této funkce.

**Hranice důkazu:** zdrojově doloženo; runtime/app/import/SQL/DB/test **NOT_EXECUTED**. [Příklady](#neprovedene-priklady) jsou ruční očekávání, ne provedené testy.

<a id="symbol-d1e46d8ebc0681ea"></a>
## 0028 — downgrade

**ID:** `SYMBOL-d1e46d8ebc0681ea` · **Soubor:** `backend/migrations/versions/0028_isf_manual.py` · **Rozsah:** 23–24 · **SHA-256:** `cef0e220d8629afef79889d31da4930e781aa71c5f4ba5667a4f7fe876970c63`

```python
def downgrade() -> None:
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic předává `op` kontext a cílový/revizní stav; nejde o argument s pacientskými hodnotami. Návrat je anotovaný `None`, nikoli počet změněných řádků nebo potvrzení provedeného nasazení.

### Účel

Vrátí strukturální krok 0028 směrem dolů; neobnovuje původní data.

### Vstupy a jejich význam

Žádné formální parametry; Alembic op kontext po řádném návratu novějších revizí, s očekávanými objekty 0028.

### Výstup

Anotovaný None při normálním konci; online mohou zaniknout schémové objekty nebo pole, offline vznikne pouze DDL výstup. Žádné obnovené údaje v návratu.

### Algoritmus a větve

Jediné drop_column user_profiles.isf_manual. Bez datového exportu nebo rekonstrukční větve.

### Možné účinky při volání

Může ztratit ručně zadané ISF; nejde o odstranění vypočtené historie jinými tabulkami. Online operace mohou získat DDL zámky; funkce nevyvolává HTTP ani skutečnou léčbu.

### Chyby a meze

Znovu přidaný sloupec nedokládá ani neobnoví původní lékařský nebo uživatelský vstup. Chybějící neguardovaný objekt nebo další závislost může propagovat chybu bez catch; konkrétní rollback nebyl zde zjištěn.

### Skuteční volající a souvislosti

Alembic context.run_migrations při řízeném návratu přes 0028; běžný startup command.upgrade přímo nevolá downgrade. Aktuální ORM/writer vyžaduje koordinovanou verzi aplikace a schématu.

### Čas a souběh

Synchronní drop kroky v přesném pořadí zdroje, bez await, vlastního mutexu nebo retry. Transakční účinek určuje okolní env/dialekt; odstraněný obsah nový upgrade automaticky nevrací.

**Hranice důkazu:** zdrojově doloženo; runtime/app/import/SQL/DB/test **NOT_EXECUTED**. [Příklady](#neprovedene-priklady) jsou ruční očekávání, ne provedené testy.

<a id="symbol-2307154e595d9d25"></a>
## 0029 — upgrade

**ID:** `SYMBOL-2307154e595d9d25` · **Soubor:** `backend/migrations/versions/0029_iob_cluster_bucket.py` · **Rozsah:** 19–34 · **SHA-256:** `77f2e2bfbcede1b47ac8211185288a4a8519d1e4e86dec2bce06546687c7d7a6`

```python
def upgrade() -> None:
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic předává `op` kontext a cílový/revizní stav; nejde o argument s pacientskými hodnotami. Návrat je anotovaný `None`, nikoli počet změněných řádků nebo potvrzení provedeného nasazení.

### Účel

Přidá textovou skupinu IOB kontextu k protokolu, jednorázově ji odvodí z existujícího iob_before a přidá index pro výběr historie.

### Vstupy a jejich význam

Bez formálních parametrů; op kontext po 0028 a meal_protocols s iob_before. Tělo čte při SQL UPDATE všechny existující řádky tabulky, ne pouze účet předaný argumentem.

### Výstup

Anotovaný None; online nový nullable String(10), naplněný bucket podle CASE a index meal_id,user_id,bucket. Funkce nevrací počet přepsaných řádků nebo osobní dávku.

### Algoritmus a větve

Add_column, potom jediný neomezený UPDATE: NULL IOB→NULL; iob_before<0.5→low; jinak<2.0→medium; jinak high. Pak create_index ix_meal_protocols_iob_bucket na meal_id,user_id,iob_cluster_bucket. Hranice 2.0 patří high, nikoli medium.

### Možné účinky při volání

Online mění schéma a skutečně požaduje datový backfill odvozeného pole napříč tabulkou. Může zapisovat/uzamykat mnoho řádků; neobsahuje dávkování po částech. Nepodává inzulin a nečiní klinický závěr o nízké/vysoké glykémii.

### Chyby a meze

Žádný guard/catch/default/enum/CHECK pro bucket či iob_before. Záporné nenulové IOB projde CASE do low, protože SQL nemá dolní mez. Jde o programovou kontextovou klasifikaci v U, ne osobní léčebné doporučení. Nové řádky se po této jednorázové funkci netřídí automatickým triggerem.

### Skuteční volající a souvislosti

Alembic mezi 0028 a 0030. Dnešní build_protocol počítá aktuální kontext a používá _iob_skupina se stejnými hranicemi; suggest_dose nejprve filtruje stejný bucket a další fallback závisí na podmínkách žádosti. To není automatické pokračování backfillu.

### Čas a souběh

Synchronní add→UPDATE→index. Bez await, lokálního zámku, chunku nebo retry; transakční obal a koordinace startů jsou vnější. Neomezené UPDATE nemá místní limit/WHERE a doba běhu ani konkrétní zámky nebyly měřené.

**Hranice důkazu:** zdrojově doloženo; runtime/app/import/SQL/DB/test **NOT_EXECUTED**. [Příklady](#neprovedene-priklady) jsou ruční očekávání, ne provedené testy.

<a id="symbol-1b561600be8a52b8"></a>
## 0029 — downgrade

**ID:** `SYMBOL-1b561600be8a52b8` · **Soubor:** `backend/migrations/versions/0029_iob_cluster_bucket.py` · **Rozsah:** 37–39 · **SHA-256:** `77f2e2bfbcede1b47ac8211185288a4a8519d1e4e86dec2bce06546687c7d7a6`

```python
def downgrade() -> None:
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic předává `op` kontext a cílový/revizní stav; nejde o argument s pacientskými hodnotami. Návrat je anotovaný `None`, nikoli počet změněných řádků nebo potvrzení provedeného nasazení.

### Účel

Vrátí strukturální krok 0029 směrem dolů; neobnovuje původní data.

### Vstupy a jejich význam

Žádné formální parametry; Alembic op kontext po řádném návratu novějších revizí, s očekávanými objekty 0029.

### Výstup

Anotovaný None při normálním konci; online mohou zaniknout schémové objekty nebo pole, offline vznikne pouze DDL výstup. Žádné obnovené údaje v návratu.

### Algoritmus a větve

Nejdřív drop_index ix_meal_protocols_iob_bucket, potom drop_column iob_cluster_bucket. Bez datového exportu nebo rekonstrukční větve.

### Možné účinky při volání

Odstraní odvozené skupiny a jejich index, ale tato funkce nemaže iob_before nebo celé protokoly. Online operace mohou získat DDL zámky; funkce nevyvolává HTTP ani skutečnou léčbu.

### Chyby a meze

Není inverzní UPDATE do původních hodnot bucketu; původní stav sloupce před přidáním ani neexistoval. Případný nový backfill má jiný časový kontext a nemusí zachovat mezitím změněné vstupy. Chybějící neguardovaný objekt nebo další závislost může propagovat chybu bez catch; konkrétní rollback nebyl zde zjištěn.

### Skuteční volající a souvislosti

Alembic context.run_migrations při řízeném návratu přes 0029; běžný startup command.upgrade přímo nevolá downgrade. Aktuální ORM/writer vyžaduje koordinovanou verzi aplikace a schématu.

### Čas a souběh

Synchronní drop kroky v přesném pořadí zdroje, bez await, vlastního mutexu nebo retry. Transakční účinek určuje okolní env/dialekt; odstraněný obsah nový upgrade automaticky nevrací.

**Hranice důkazu:** zdrojově doloženo; runtime/app/import/SQL/DB/test **NOT_EXECUTED**. [Příklady](#neprovedene-priklady) jsou ruční očekávání, ne provedené testy.

<a id="symbol-9302a6f5f8066cf1"></a>
## 0030 — upgrade

**ID:** `SYMBOL-9302a6f5f8066cf1` · **Soubor:** `backend/migrations/versions/0030_insulin_dose_meal_event_id.py` · **Rozsah:** 21–38 · **SHA-256:** `1c1d267c02676e07a1cc3b970f7b5487f4600db9f33ebf8de40298d709725e4d`

```python
def upgrade() -> None:
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic předává `op` kontext a cílový/revizní stav; nejde o argument s pacientskými hodnotami. Návrat je anotovaný `None`, nikoli počet změněných řádků nebo potvrzení provedeného nasazení.

### Účel

Přidá volitelnou vazbu konkrétní dávky na jídelní událost. Sama dávky nepáruje a nepočítá jejich aktivní inzulin.

### Vstupy a jejich význam

Bez formálních parametrů; op kontext po 0029, insulin_doses a meal_events.id. Identita konkrétní dávky, události nebo uživatele není argumentem.

### Výstup

Anotovaný None; online nullable Integer pole, pojmenovaná FK SET NULL a index meal_event_id. Bez počtu navázaných dávek nebo propojených jídel.

### Algoritmus a větve

Nejdřív add_column meal_event_id, pak create_foreign_key fk_insulin_doses_meal_event_id na meal_events.id s ON DELETE SET NULL, potom create_index ix_insulin_doses_meal_event_id. Žádný auto-link nebo backfill.

### Možné účinky při volání

Online změní schéma a referenční chování budoucích zápisů/mazání. Při odstranění odkazované události může FK vynulovat odkaz a zachovat dávku; samotná migrace žádnou událost nemaže. Starší dávky automaticky nevytvoří link.

### Chyby a meze

Žádný guard/catch. FK na id neověřuje shodného vlastníka uživatele a není UNIQUE, proto není zákaz více dávek na jídlo. Původní komentář o odečtu jen volného IOB a historický lineární model nejsou úplný dnešní algoritmus doporučení.

### Skuteční volající a souvislosti

Alembic mezi 0029 a 0031. Dnešní dose_enrichment.set_dose_meal_link nastavuje FK a pozdější sacharidový snapshot; auto-link callery filtrují uživatele a podle větve používají zámky. Aktuální matched IOB reader používá stejný IOB model jako celkový, rozpad je oddělená aplikační informace. Vlastní snapshot sloupce vznikly později, ne v 0030.

### Čas a souběh

Synchronní add column→FK→index, bez await nebo vlastního mutexu. Dnešní párování probíhá později v aplikačních transakcích; konstrukce FK neposkytuje sama všechny concurrency invarianty linkovacích cest.

**Hranice důkazu:** zdrojově doloženo; runtime/app/import/SQL/DB/test **NOT_EXECUTED**. [Příklady](#neprovedene-priklady) jsou ruční očekávání, ne provedené testy.

<a id="symbol-f44fad49827ab66b"></a>
## 0030 — downgrade

**ID:** `SYMBOL-f44fad49827ab66b` · **Soubor:** `backend/migrations/versions/0030_insulin_dose_meal_event_id.py` · **Rozsah:** 41–46 · **SHA-256:** `1c1d267c02676e07a1cc3b970f7b5487f4600db9f33ebf8de40298d709725e4d`

```python
def downgrade() -> None:
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic předává `op` kontext a cílový/revizní stav; nejde o argument s pacientskými hodnotami. Návrat je anotovaný `None`, nikoli počet změněných řádků nebo potvrzení provedeného nasazení.

### Účel

Vrátí strukturální krok 0030 směrem dolů; neobnovuje původní data.

### Vstupy a jejich význam

Žádné formální parametry; Alembic op kontext po řádném návratu novějších revizí, s očekávanými objekty 0030.

### Výstup

Anotovaný None při normálním konci; online mohou zaniknout schémové objekty nebo pole, offline vznikne pouze DDL výstup. Žádné obnovené údaje v návratu.

### Algoritmus a větve

Drop ix_insulin_doses_meal_event_id, potom drop_constraint fk_insulin_doses_meal_event_id typu foreignkey, nakonec drop_column meal_event_id. Bez datového exportu nebo rekonstrukční větve.

### Možné účinky při volání

Může ztratit vazbu dávka–jídlo, ale samotné řádky dávek a jídel tato funkce nemaže. Online operace mohou získat DDL zámky; funkce nevyvolává HTTP ani skutečnou léčbu.

### Chyby a meze

Žádné archivování ani opětovné párování. Novější snapshot/vazbové závislosti musí být vrácené v revizním řetězci; tento starý modul je nezná. Chybějící neguardovaný objekt nebo další závislost může propagovat chybu bez catch; konkrétní rollback nebyl zde zjištěn.

### Skuteční volající a souvislosti

Alembic context.run_migrations při řízeném návratu přes 0030; běžný startup command.upgrade přímo nevolá downgrade. Aktuální ORM/writer vyžaduje koordinovanou verzi aplikace a schématu.

### Čas a souběh

Synchronní drop kroky v přesném pořadí zdroje, bez await, vlastního mutexu nebo retry. Transakční účinek určuje okolní env/dialekt; odstraněný obsah nový upgrade automaticky nevrací.

**Hranice důkazu:** zdrojově doloženo; runtime/app/import/SQL/DB/test **NOT_EXECUTED**. [Příklady](#neprovedene-priklady) jsou ruční očekávání, ne provedené testy.

## Úplný katalog 24 sloupců

Všech 24 deklarací je v upgrade větvích. Nullable je předáno výslovně. PK/autoincrement se neoznačuje za server_default; explicitní SQL NULL se nezaměňuje s vynecháním hodnoty nebo známou nulou. Programové defaulty a jednotky nejsou osobní léčebné doporučení.

### 0026 — public_foods

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádek |
|---|---|---|---|
| `id` / `Integer` | zakázáno / `žádný` | Identita sdílené potravinové položky; explicitní autoincrement a samostatná PK nejsou server_default. Jednotka: ID. SQL NULL není podle této deklarace povolen. Serverový default zde není. Explicitní autoincrement=True; ne server_default. | 22 |
| `barcode` / `String(20)` | povoleno / `žádný` | EAN/UPC identita výrobku jako text; částečný index není UNIQUE a neověřuje kontrolní číslici. Jednotka: textový kód. SQL NULL je povolená absence, ne známá nula nebo false. Serverový default zde není. | 24 |
| `name` / `String(500)` | zakázáno / `žádný` | Povinný základní název sdílené položky. Jednotka: text. SQL NULL není podle této deklarace povolen. Serverový default zde není. | 25 |
| `name_cs` / `String(500)` | povoleno / `žádný` | Volitelný český název; GIN index má vlastní predicate pro nenulové hodnoty. Jednotka: text. SQL NULL je povolená absence, ne známá nula nebo false. Serverový default zde není. | 26 |
| `brand` / `String(300)` | povoleno / `žádný` | Volitelná značka; současné lokální hledání ji může zohlednit. Jednotka: text. SQL NULL je povolená absence, ne známá nula nebo false. Serverový default zde není. | 27 |
| `carbs_per_100g` / `Float` | povoleno / `žádný` | Sacharidy na 100 g, nikoli automaticky na celou balenou nebo katalogovou porci. Jednotka: g/100g. SQL NULL je povolená absence, ne známá nula nebo false. Serverový default zde není. | 29 |
| `fat_per_100g` / `Float` | povoleno / `žádný` | Tuk na 100 g; DDL nemá CHECK nezápornosti nebo validity výživy. Jednotka: g/100g. SQL NULL je povolená absence, ne známá nula nebo false. Serverový default zde není. | 30 |
| `protein_per_100g` / `Float` | povoleno / `žádný` | Bílkoviny na 100 g. Jednotka: g/100g. SQL NULL je povolená absence, ne známá nula nebo false. Serverový default zde není. | 31 |
| `energy_kcal_per_100g` / `Float` | povoleno / `žádný` | Energie na 100 g v kcal; není automaticky kJ ani energie celé porce. Jednotka: kcal/100g. SQL NULL je povolená absence, ne známá nula nebo false. Serverový default zde není. | 32 |
| `fiber_per_100g` / `Float` | povoleno / `žádný` | Vláknina na 100 g; migrace neprovádí přepočet definice sacharidů podle zdroje. Jednotka: g/100g. SQL NULL je povolená absence, ne známá nula nebo false. Serverový default zde není. | 33 |
| `sugar_per_100g` / `Float` | povoleno / `žádný` | Cukry na 100 g; nejde o všechny sacharidy jen podle názvu pole. Jednotka: g/100g. SQL NULL je povolená absence, ne známá nula nebo false. Serverový default zde není. | 34 |
| `serving_size_g` / `Float` | povoleno / `žádný` | Hmotnost popisované porce, pokud je známa. Jednotka: g. SQL NULL je povolená absence, ne známá nula nebo false. Serverový default zde není. | 36 |
| `serving_description` / `String(200)` | povoleno / `žádný` | Textový popis porce; sám neřeší její přepočet. Jednotka: text. SQL NULL je povolená absence, ne známá nula nebo false. Serverový default zde není. | 37 |
| `source` / `String(20)` | zakázáno / `žádný` | Povinný původ položky; žádný default/enum v tomto DDL. Dnešní upsert může mít vlastní off fallback. Jednotka: zdrojový štítek. SQL NULL není podle této deklarace povolen. Serverový default zde není. | 39 |
| `source_id` / `String(100)` | povoleno / `žádný` | Identita položky v daném zdroji; žádná UNIQUE deklarace. Jednotka: textové zdrojové ID. SQL NULL je povolená absence, ne známá nula nebo false. Serverový default zde není. | 40 |
| `confidence` / `String(1)` | zakázáno / `C (literal)` | Programový štítek kvality; výchozí C není garantovaná správnost gramáže ani pravděpodobnost. Jednotka: kategorie kvality. SQL NULL není podle této deklarace povolen. Serverový default se týká vynechané hodnoty; explicitní SQL NULL je jiný vstup. | 41 |
| `category` / `String(200)` | povoleno / `žádný` | Volitelný zdrojový popis kategorie, bez FK na osobní katalog. Jednotka: text. SQL NULL je povolená absence, ne známá nula nebo false. Serverový default zde není. | 43 |
| `last_fetched_at` / `DateTime(timezone=True)` | povoleno / `žádný` | Čas doplněný dnešním writerem při načtení/aktualizaci; migrace nic nenačítá. Jednotka: časový okamžik. SQL NULL je povolená absence, ne známá nula nebo false. Serverový default zde není. | 45 |
| `created_at` / `DateTime(timezone=True)` | zakázáno / `now() (SQL expression)` | Insert čas vytvoření řádku při vynechané hodnotě. Jednotka: časový okamžik. SQL NULL není podle této deklarace povolen. Serverový default se týká vynechané hodnoty; explicitní SQL NULL je jiný vstup. | 46 |
| `updated_at` / `DateTime(timezone=True)` | zakázáno / `now() (SQL expression)` | Insert výchozí čas; dnešní writer jej při změně nastavuje zvlášť. Jednotka: časový okamžik. SQL NULL není podle této deklarace povolen. Serverový default se týká vynechané hodnoty; explicitní SQL NULL je jiný vstup. | 47 |

### 0027 — user_profiles

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádek |
|---|---|---|---|
| `target_postmeal` / `Float` | povoleno / `žádný` | Historický název současného korekčního cíle pro všechny korekce, ne pouze 2–3 h po jídle. DDL nevytváří osobní cíl ani fallback. Jednotka: mmol/l. SQL NULL je povolená absence, ne známá nula nebo false. Serverový default zde není. | 21 |

### 0028 — user_profiles

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádek |
|---|---|---|---|
| `isf_manual` / `Float` | povoleno / `žádný` | Ruční ISF; dnešní čtenář přeskočí nekladný údaj a má vlastní pořadí výběru, nikoli absolutní manual override. Jednotka: mmol/l na U. SQL NULL je povolená absence, ne známá nula nebo false. Serverový default zde není. | 20 |

### 0029 — meal_protocols

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádek |
|---|---|---|---|
| `iob_cluster_bucket` / `String(10)` | povoleno / `žádný` | Kontextová skupina odvozená z IOB: NULL → NULL, < 0.5 → low, < 2 → medium, jinak high. SQL CASE nemá nižší mez ani enum pro budoucí zápisy. Jednotka: kategorie z IOB v U. SQL NULL je povolená absence, ne známá nula nebo false. Serverový default zde není. | 21 |

### 0030 — insulin_doses

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádek |
|---|---|---|---|
| `meal_event_id` / `Integer` | povoleno / `žádný` | Volitelná vazba dávky na konkrétní jídelní událost; FK SET NULL zachová dávku po zániku události. Migrace nesnapshotuje sacharidy. Jednotka: ID. SQL NULL je povolená absence, ne známá nula nebo false. Serverový default zde není. | 24 |

## Constraints a indexy: osm deklarací

Jedna PK, jedna FK a šest indexů. UNIQUE/CHECK zde není. Bezejmenná PK zůstává bez jména. Predicate, metoda GIN a operator class jsou oddělené od klíčových sloupců; částečný index není automaticky unique.

| Revize / tabulka | Druh / jméno | Klíčové sloupce | Predicate / FK / metoda / guard | Řádky |
|---|---|---|---|---|
| 0026 / `public_foods` | PK / `bez jména` | `id` | — | 48–48 |
| 0026 / `public_foods` | INDEX / `ix_public_foods_barcode` | `barcode` | WHERE barcode IS NOT NULL | 52–53 |
| 0026 / `public_foods` | INDEX / `ix_public_foods_source` | `source` | — | 54–54 |
| 0026 / `public_foods` | INDEX / `ix_public_foods_name_trgm` | `name` | USING gin / gin_trgm_ops; IF NOT EXISTS | 57–58 |
| 0026 / `public_foods` | INDEX / `ix_public_foods_name_cs_trgm` | `name_cs` | WHERE name_cs IS NOT NULL; USING gin / gin_trgm_ops; IF NOT EXISTS | 59–61 |
| 0029 / `meal_protocols` | INDEX / `ix_meal_protocols_iob_bucket` | `meal_id, user_id, iob_cluster_bucket` | — | 33–34 |
| 0030 / `insulin_doses` | FK / `fk_insulin_doses_meal_event_id` | `meal_event_id` | meal_events.id; SET NULL | 26–33 |
| 0030 / `insulin_doses` | INDEX / `ix_insulin_doses_meal_event_id` | `meal_event_id` | — | 34–38 |

## Rozšíření a datový backfill

`pg_trgm` se v 0026 požaduje přes `CREATE EXTENSION IF NOT EXISTS` před tabulkou. Funkce nemá catch pro nedostupnost/oprávnění; downgrade extension nemaže. To je odlišný objekt od čtyř indexů public_foods.

0029 obsahuje skutečné SQL UPDATE odvozeného pole. Pořadí CASE je: SQL NULL → SQL NULL; méně než 0.5 U → low; méně než 2.0 U → medium; jinak high. Hranice 0.5 patří medium, 2.0 high. Záporný vstup nemá zvláštní guard. UPDATE nemá WHERE nebo chunk a nejde o trigger. Tento uložištní původ navazuje na existující `CALC-DAVKA`; nepřidává nový klinický algoritmus.

## Přesné pořadí 26 DDL/SQL kroků

Katalog záměrně zahrnuje i datový UPDATE a extension operaci. SQL texty v důkazech nebyly vykonány.

| Revize / směr | Pořadí | Operace / SQL druh | Cíl | Řádky |
|---|---:|---|---|---|
| 0026 / upgrade | 1 | `execute` / CREATE_EXTENSION | `pg_trgm` | 18–18 |
| 0026 / upgrade | 2 | `create_table` / — | `public_foods` | 20–49 |
| 0026 / upgrade | 3 | `create_index` / — | `ix_public_foods_barcode` | 52–53 |
| 0026 / upgrade | 4 | `create_index` / — | `ix_public_foods_source` | 54–54 |
| 0026 / upgrade | 5 | `execute` / CREATE_INDEX | `ix_public_foods_name_trgm` | 57–58 |
| 0026 / upgrade | 6 | `execute` / CREATE_INDEX | `ix_public_foods_name_cs_trgm` | 59–61 |
| 0026 / downgrade | 1 | `execute` / DROP_INDEX | `ix_public_foods_name_cs_trgm` | 65–65 |
| 0026 / downgrade | 2 | `execute` / DROP_INDEX | `ix_public_foods_name_trgm` | 66–66 |
| 0026 / downgrade | 3 | `drop_index` / — | `ix_public_foods_source` | 67–67 |
| 0026 / downgrade | 4 | `drop_index` / — | `ix_public_foods_barcode` | 68–68 |
| 0026 / downgrade | 5 | `drop_table` / — | `public_foods` | 69–69 |
| 0027 / upgrade | 1 | `add_column` / — | `user_profiles.target_postmeal` | 20–21 |
| 0027 / downgrade | 1 | `drop_column` / — | `user_profiles.target_postmeal` | 25–25 |
| 0028 / upgrade | 1 | `add_column` / — | `user_profiles.isf_manual` | 19–20 |
| 0028 / downgrade | 1 | `drop_column` / — | `user_profiles.isf_manual` | 24–24 |
| 0029 / upgrade | 1 | `add_column` / — | `meal_protocols.iob_cluster_bucket` | 20–21 |
| 0029 / upgrade | 2 | `execute` / DATA_UPDATE | `meal_protocols` | 24–31 |
| 0029 / upgrade | 3 | `create_index` / — | `ix_meal_protocols_iob_bucket` | 33–34 |
| 0029 / downgrade | 1 | `drop_index` / — | `ix_meal_protocols_iob_bucket` | 38–38 |
| 0029 / downgrade | 2 | `drop_column` / — | `meal_protocols.iob_cluster_bucket` | 39–39 |
| 0030 / upgrade | 1 | `add_column` / — | `insulin_doses.meal_event_id` | 22–25 |
| 0030 / upgrade | 2 | `create_foreign_key` / — | `fk_insulin_doses_meal_event_id` | 26–33 |
| 0030 / upgrade | 3 | `create_index` / — | `ix_insulin_doses_meal_event_id` | 34–38 |
| 0030 / downgrade | 1 | `drop_index` / — | `ix_insulin_doses_meal_event_id` | 42–42 |
| 0030 / downgrade | 2 | `drop_constraint` / — | `fk_insulin_doses_meal_event_id` | 43–45 |
| 0030 / downgrade | 3 | `drop_column` / — | `insulin_doses.meal_event_id` | 46–46 |

## Modulové deklarace: 30 záznamů

Dvacet revizních hodnot a deset importovaných namespace. SQL CASE není Python closure a importované `sa/op` konstruktory nejsou vlastní funkce.

| Revize / deklarace | Hodnota | Význam | Řádek |
|---|---|---|---|
| 0026 / `revision` | `0026` | Uzel Alembic, nikoli verze aplikace nebo čas provozu. | 10 |
| 0026 / `down_revision` | `0025` | Přímý předchůdce řetězce. | 11 |
| 0026 / `branch_labels` | `None` | Žádné vlastní větvové označení. | 12 |
| 0026 / `depends_on` | `None` | Žádná další explicitní závislost mimo předchůdce. | 13 |
| 0026 / `op` | `alembic.op` | Externí operační fasáda Alembic. | 7 |
| 0026 / `sa` | `sqlalchemy` | Externí namespace typů, výrazů a omezení SQLAlchemy. | 8 |
| 0027 / `revision` | `0027` | Uzel Alembic, nikoli verze aplikace nebo čas provozu. | 13 |
| 0027 / `down_revision` | `0026` | Přímý předchůdce řetězce. | 14 |
| 0027 / `branch_labels` | `None` | Žádné vlastní větvové označení. | 15 |
| 0027 / `depends_on` | `None` | Žádná další explicitní závislost mimo předchůdce. | 16 |
| 0027 / `op` | `alembic.op` | Externí operační fasáda Alembic. | 10 |
| 0027 / `sa` | `sqlalchemy` | Externí namespace typů, výrazů a omezení SQLAlchemy. | 11 |
| 0028 / `revision` | `0028` | Uzel Alembic, nikoli verze aplikace nebo čas provozu. | 12 |
| 0028 / `down_revision` | `0027` | Přímý předchůdce řetězce. | 13 |
| 0028 / `branch_labels` | `None` | Žádné vlastní větvové označení. | 14 |
| 0028 / `depends_on` | `None` | Žádná další explicitní závislost mimo předchůdce. | 15 |
| 0028 / `op` | `alembic.op` | Externí operační fasáda Alembic. | 9 |
| 0028 / `sa` | `sqlalchemy` | Externí namespace typů, výrazů a omezení SQLAlchemy. | 10 |
| 0029 / `revision` | `0029` | Uzel Alembic, nikoli verze aplikace nebo čas provozu. | 13 |
| 0029 / `down_revision` | `0028` | Přímý předchůdce řetězce. | 14 |
| 0029 / `branch_labels` | `None` | Žádné vlastní větvové označení. | 15 |
| 0029 / `depends_on` | `None` | Žádná další explicitní závislost mimo předchůdce. | 16 |
| 0029 / `op` | `alembic.op` | Externí operační fasáda Alembic. | 10 |
| 0029 / `sa` | `sqlalchemy` | Externí namespace typů, výrazů a omezení SQLAlchemy. | 11 |
| 0030 / `revision` | `0030` | Uzel Alembic, nikoli verze aplikace nebo čas provozu. | 15 |
| 0030 / `down_revision` | `0029` | Přímý předchůdce řetězce. | 16 |
| 0030 / `branch_labels` | `None` | Žádné vlastní větvové označení. | 17 |
| 0030 / `depends_on` | `None` | Žádná další explicitní závislost mimo předchůdce. | 18 |
| 0030 / `op` | `alembic.op` | Externí operační fasáda Alembic. | 12 |
| 0030 / `sa` | `sqlalchemy` | Externí namespace typů, výrazů a omezení SQLAlchemy. | 13 |

## Parametry a role

Deset vlastníků má nula formálních parametrů a žádnou vlastní callbackovou/lambda roli. Všechna pole a pomocné deklarace jsou katalogované odděleně. Potenciální SQL/DDL účinky při volání jsou popsány v kartách; stav NOT_EXECUTED popisuje zdejší důkazní mez.

<a id="neprovedene-priklady"></a>
## Neprovedené příklady

Všech 36 případů je **NOT_EXECUTED**: syntetické stavy a očekávání odvozené ze zdroje, nikoli pacientská data, klinická validace nebo pokyn k provedení SQL.

| ID / revize | Syntetický vstup nebo stav | Očekávaný význam | Stav |
|---|---|---|---|
| <a id="mig0026-0030-not-01"></a>`MIG0026-0030-NOT-01` / 0026 | Upgrade s chybějícím/nepovoleným pg_trgm | CREATE EXTENSION se požaduje před tabulkou a není zachycené alternativní pokračování; komentář if available není fallback. | NOT_EXECUTED |
| <a id="mig0026-0030-not-02"></a>`MIG0026-0030-NOT-02` / 0026 | Rozšíření už existuje, public_foods ještě ne | IF NOT EXISTS se vztahuje na extension SQL; samotná create_table je jiný neguardovaný krok. | NOT_EXECUTED |
| <a id="mig0026-0030-not-03"></a>`MIG0026-0030-NOT-03` / 0026 | Dva produkty se stejným barcode | Tento částečný index není UNIQUE, takže samotná 0026 nevymezuje jedinečný EAN. | NOT_EXECUTED |
| <a id="mig0026-0030-not-04"></a>`MIG0026-0030-NOT-04` / 0026 | Existující GIN index stejného jména | Raw SQL má IF NOT EXISTS; kód samostatně neporovnává definici existujícího indexu. | NOT_EXECUTED |
| <a id="mig0026-0030-not-05"></a>`MIG0026-0030-NOT-05` / 0026 | NULL carbs_per_100g proti 0 | Neznámá hodnota je jiná než známá nula. Jednotka je na 100 g, ne automaticky na porci. | NOT_EXECUTED |
| <a id="mig0026-0030-not-06"></a>`MIG0026-0030-NOT-06` / 0026 | Vynechaný confidence při budoucím insertu | Default C je programový štítek, ne ověření potraviny nebo osobního léčebného použití. | NOT_EXECUTED |
| <a id="mig0026-0030-not-07"></a>`MIG0026-0030-NOT-07` / 0026 | Čtení cache bez trigramového dotazu | Dnešní _lokalni_hledani používá ILIKE a další podmínky; současný fallback reader neznamená, že SQL extension v migraci je nepovinný krok. | NOT_EXECUTED |
| <a id="mig0026-0030-not-08"></a>`MIG0026-0030-NOT-08` / 0026 | Downgrade public_foods | Ruší čtyři indexy a tabulku; pg_trgm extension tento modul nemaže. | NOT_EXECUTED |
| <a id="mig0026-0030-not-09"></a>`MIG0026-0030-NOT-09` / 0027 | target_postmeal SQL NULL | Migrace nevyplní průměr; dnešní _vyber_korekce má samostatný fallback. | NOT_EXECUTED |
| <a id="mig0026-0030-not-10"></a>`MIG0026-0030-NOT-10` / 0027 | target_postmeal=0 vložené mimo API | Samotné nullable Float nemá CHECK rozsahu; dnešní API validace je jiná vrstva a číslo není doporučená hodnota. | NOT_EXECUTED |
| <a id="mig0026-0030-not-11"></a>`MIG0026-0030-NOT-11` / 0027 | Korekce nalačno nebo v noci | Historický název/komentář 2–3 h neomezuje současný korekční cíl jen na po-jídelní situaci. | NOT_EXECUTED |
| <a id="mig0026-0030-not-12"></a>`MIG0026-0030-NOT-12` / 0027 | Downgrade vyplněného cíle | Drop sloupce může ztratit osobní volbu; nový upgrade ji neobnoví. | NOT_EXECUTED |
| <a id="mig0026-0030-not-13"></a>`MIG0026-0030-NOT-13` / 0028 | Ruční ISF nezadané | Dnešní čtenář pole přeskočí; nepředstavuje automaticky 0 nebo provedený 100/TDD. | NOT_EXECUTED |
| <a id="mig0026-0030-not-14"></a>`MIG0026-0030-NOT-14` / 0028 | Použitelný vypočtený blok dne a také kladné ruční ISF | U běžného nenocního bloku aktuální vyber_isf preferuje použitelný blok, ne historické manual>computed. | NOT_EXECUTED |
| <a id="mig0026-0030-not-15"></a>`MIG0026-0030-NOT-15` / 0028 | Ruční ISF nekladné v syntetickém řádku | DDL je samo nevylučuje; dnešní _vyber_korekce je před výběrem převádí na absenci ruční volby. | NOT_EXECUTED |
| <a id="mig0026-0030-not-16"></a>`MIG0026-0030-NOT-16` / 0028 | Bez použitelného ručního ani vypočteného ISF | 100/TDD má dnešní podmínky dostupnosti/pokrytí a tato migrace jej nepočítá. | NOT_EXECUTED |
| <a id="mig0026-0030-not-17"></a>`MIG0026-0030-NOT-17` / 0028 | Downgrade se zadaným ručním ISF | Odstraní jeho pole; nevytvoří automatickou obnovu od lékaře nebo ze statistik. | NOT_EXECUTED |
| <a id="mig0026-0030-not-18"></a>`MIG0026-0030-NOT-18` / 0029 | iob_before SQL NULL | CASE zapíše NULL bucket; NULL není low. | NOT_EXECUTED |
| <a id="mig0026-0030-not-19"></a>`MIG0026-0030-NOT-19` / 0029 | iob_before= -1 U | CASE jej klasifikuje low; není zde spodní mez nebo fyziologický CHECK. | NOT_EXECUTED |
| <a id="mig0026-0030-not-20"></a>`MIG0026-0030-NOT-20` / 0029 | iob_before= 0.49 U | CASE zapíše low. | NOT_EXECUTED |
| <a id="mig0026-0030-not-21"></a>`MIG0026-0030-NOT-21` / 0029 | iob_before= 0.5 U | CASE už nepoužije první větev, zapíše medium. | NOT_EXECUTED |
| <a id="mig0026-0030-not-22"></a>`MIG0026-0030-NOT-22` / 0029 | iob_before= 1.99 U | CASE zapíše medium. | NOT_EXECUTED |
| <a id="mig0026-0030-not-23"></a>`MIG0026-0030-NOT-23` / 0029 | iob_before= 2.0 U | CASE zapíše high; commitové shrnutí s >2.0 není přesná dolní hranice high. | NOT_EXECUTED |
| <a id="mig0026-0030-not-24"></a>`MIG0026-0030-NOT-24` / 0029 | iob_before= 99 U | CASE zapíše high; jde o syntetickou hranici bez léčebného doporučení. | NOT_EXECUTED |
| <a id="mig0026-0030-not-25"></a>`MIG0026-0030-NOT-25` / 0029 | Tabulka s řádky více uživatelů | UPDATE nemá WHERE nebo dávkový limit; požaduje odvození pro všechny tehdejší řádky. | NOT_EXECUTED |
| <a id="mig0026-0030-not-26"></a>`MIG0026-0030-NOT-26` / 0029 | Nový protokol po dokončené migraci | Jednorázový UPDATE není trigger; dnešní build_protocol používá vlastní _iob_skupina. | NOT_EXECUTED |
| <a id="mig0026-0030-not-27"></a>`MIG0026-0030-NOT-27` / 0030 | Staré dávky při přidání meal_event_id | Přibude nullable pole, ale žádná dávka se touto migrací automaticky nenaváže. | NOT_EXECUTED |
| <a id="mig0026-0030-not-28"></a>`MIG0026-0030-NOT-28` / 0030 | Odstranění odkazované meal_event při platné FK | SET NULL má zachovat dávkový řádek a vynulovat FK; nikoli smazat dávku. | NOT_EXECUTED |
| <a id="mig0026-0030-not-29"></a>`MIG0026-0030-NOT-29` / 0030 | Odkaz na událost jiného vlastníka | FK na id sama nekontroluje shodného uživatele; dnešní aplikační callery mají vlastní tenant filtr. | NOT_EXECUTED |
| <a id="mig0026-0030-not-30"></a>`MIG0026-0030-NOT-30` / 0030 | Více dávek se stejným meal_event_id | Není zde UNIQUE omezení; samotná FK nevyžaduje jedinou dávku na jídlo. | NOT_EXECUTED |
| <a id="mig0026-0030-not-31"></a>`MIG0026-0030-NOT-31` / 0030 | Dnešní set_dose_meal_link | Nastaví i pozdější sacharidový snapshot; jeho sloupce tato původní 0030 ještě nevytváří. | NOT_EXECUTED |
| <a id="mig0026-0030-not-32"></a>`MIG0026-0030-NOT-32` / 0030 | Downgrade při vyplněných vazbách | Nejdřív index, pak FK constraint, pak sloupec; primární dávky/jídla tato funkce sama nemaže. | NOT_EXECUTED |
| <a id="mig0026-0030-not-33"></a>`MIG0026-0030-NOT-33` / chain | Offline emitování SQL | Výstup nebo přítomný zdroj nejsou důkazem aplikované migrace na konkrétní instanci. | NOT_EXECUTED |
| <a id="mig0026-0030-not-34"></a>`MIG0026-0030-NOT-34` / chain | Opakování pouze částečně guardovaného upgrade | IF NOT EXISTS v některých raw SQL neznamená guard všech Alembic kroků nebo garantovaný retry. | NOT_EXECUTED |
| <a id="mig0026-0030-not-35"></a>`MIG0026-0030-NOT-35` / chain | Historické tvrzení o lineárním matched IOB | Dnešní reader používá calculate_iob_at_time se stejným modelem/parametry jako celkový IOB; migrace samotná nic z toho nepočítá. | NOT_EXECUTED |
| <a id="mig0026-0030-not-36"></a>`MIG0026-0030-NOT-36` / chain | Číselné příklady bucketu a ručního ISF | Jde o zdrojové podmínky programu a NOT_EXECUTED očekávání, ne individuální léčebný pokyn nebo klinickou validaci. | NOT_EXECUTED |

## Současné souvislosti

[Cache potravin](../../technika/cache-potravin.md) · [Profil](../../uzivatel/profil-a-mereni.md) · [ISF](../../medicina/isf.md) · [IOB](../../medicina/iob.md) · [Korekce a pero](../../technika/korekce-a-pero.md). Současné čtenářské výpočty nejsou nahrazené historickým DDL nebo shrnutím commitu.
