# Pera, senzory a zásoby

[Datový model](README.md) · [Technická příručka](../README.md) · [API](../../api/README.md)

Vlastník: správce backendových dat. Platnost: [zdrojový snímek V1](../../zmeny/vydani.md). Role tabulek, význam polí a ORM deklarace byly přečteny; nebyla otevřena skutečná databáze. SQL schéma existující instalace závisí také na provedených migracích. Pole ve schématu samo nedokládá aktivní uživatelskou funkci; neaktivní, historické a výpočty nanečisto jsou označené v kontextu.

<a id="db-sensor-sessions"></a>
## Životnost senzoru — `sensor_sessions`

Senzorová relace má klientský identifikátor unikátní po účtu, začátek, očekávané trvání, případný konec, typ/sérii a stav odpočtu zásoby. Očekávaná životnost není zaručená dostupnost měření. supply_deducted chrání návaznost na zásoby; is_deleted odlišuje odstraněný záznam. Aktuální přenos CGM se ověřuje jinde než existencí relace.

Zdroj: `backend/models/sensor_session.py::SensorSession`. ID: `DB-sensor_sessions`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `client_session_id` | VARCHAR(64); NULL ne | Klientský identifikátor senzoru/relace pro deduplikaci po uživateli. | Bez deklarovaného defaultu/onupdate. |
| `started_at` | DATETIME (s pásmem); NULL ne | Začátek/konec relace či aktivity. Null konec znamená chybějící zaznamenané ukončení tam, kde jej model dovoluje. | Bez deklarovaného defaultu/onupdate. |
| `expected_duration_days` | INTEGER; NULL ne | Očekávaná délka senzorové relace v dnech, ne garance výrobce pro každou situaci. | Bez deklarovaného defaultu/onupdate. |
| `sensor_type` | VARCHAR(50); NULL ano | Označení typu senzoru. | Bez deklarovaného defaultu/onupdate. |
| `source` | VARCHAR(20); NULL ne | Označení původu dat nebo operace; konkrétní hodnoty a jejich prioritu určuje příslušná služba. | SQL: manual |
| `sensor_serial` | VARCHAR(100); NULL ano | Sériové označení senzoru, pokud je známo. | Bez deklarovaného defaultu/onupdate. |
| `ended_at` | DATETIME (s pásmem); NULL ano | Začátek/konec relace či aktivity. Null konec znamená chybějící zaznamenané ukončení tam, kde jej model dovoluje. | Bez deklarovaného defaultu/onupdate. |
| `supply_deducted` | BOOLEAN; NULL ne | Zda se k relaci eviduje již provedený odpočet zásoby, pro ochranu před opakováním. | SQL: false |
| `is_deleted` | BOOLEAN; NULL ne | Logický tombstone. Řádek fyzicky existuje, čtecí a výpočtové cesty musí stav respektovat. | SQL: false |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now(); při změně: func.now() |

### Omezení a vazby

- `UniqueConstraint('user_id', 'client_session_id', name='uq_sensor_sessions_user_client')`.
- `Index('ix_sensor_sessions_user_id', 'user_id')`.
- `Index('ix_sensor_sessions_user_started', 'user_id', 'started_at')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-supply-operation-receipts"></a>
## Idempotentní operace zásoby — `supply_operation_receipts`

Dítě konkrétní zásoby bez vlastního user_id. Unikátní dvojice supply_id a klíč dovoluje rozpoznat opakovaný odpočet/doplnění. Uchovává druh a velikost operace, nikoli kompletní historii každého stavu quantity. Při výmazu rodiče mizí kaskádou; pro export/vlastnictví se dohledává uživatel přes zásobu.

Zdroj: `backend/models/supply_operation_receipt.py::SupplyOperationReceipt`. ID: `DB-supply_operation_receipts`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `supply_id` | INTEGER; NULL ne | Vlastněná zásoba, ke které patří idempotentní účtenka operace. Vazba: `user_supplies.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `idempotency_key` | VARCHAR(100); NULL ne | Klientský identifikátor opakované operace. Rozsah unikátnosti určuje konkrétní index/omezení. | Bez deklarovaného defaultu/onupdate. |
| `operation` | VARCHAR(20); NULL ne | Typ změny zásoby, například doplnění nebo odpočet podle API. | Bez deklarovaného defaultu/onupdate. |
| `amount` | FLOAT; NULL ne | Velikost evidované operace ve stejných zásobních jednotkách jako parent quantity. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |

### Omezení a vazby

- `UniqueConstraint('supply_id', 'idempotency_key', name='uq_supply_operation_receipts_supply_key')`.

Odkazy na jiné tabulky: [user_supplies](pomucky.md#db-user-supplies).

Odkazují sem: žádné deklarované FK.

<a id="db-user-pen-configs"></a>
## Konfigurace konkrétního pera — `user_pen_configs`

Unikátní po účtu a pen_id. Obsahuje vzhled a typ/podtyp inzulinu, náplň, prahy, sledování jehly a krok dávky. Množství náplně je evidence aplikace, ne přímé měření obsahu pera. Řádek se zálohuje/synchronizuje samostatně od dávkových událostí. is_deleted umožňuje označené odstranění konfigurace.

Zdroj: `backend/models/user_pen_config.py::UserPenConfig`. ID: `DB-user_pen_configs`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `pen_id` | VARCHAR(100); NULL ne | Klíč konkrétního pera v konfiguraci účtu. | Bez deklarovaného defaultu/onupdate. |
| `name` | VARCHAR(100); NULL ne | Zobrazovaný název dané položky, nikoli automaticky unikátní technický klíč. | SQL:  |
| `insulin_type` | VARCHAR(20); NULL ne | Skupina inzulinu pro daný záznam; není totéž co přesnější podtyp křivky. | SQL: rapid |
| `color` | VARCHAR(20); NULL ne | Uživatelská barva kategorie nebo pera ve formátu příslušného API; není zdravotní klasifikace. | SQL: none |
| `insulin_subtype` | VARCHAR(50); NULL ano | Přesnější podtyp inzulinu používaný při výběru parametrů účinku. | Bez deklarovaného defaultu/onupdate. |
| `cartridge_full_u` | FLOAT; NULL ano | Kapacita plné náplně v U podle konfigurace. | Bez deklarovaného defaultu/onupdate. |
| `cartridge_remaining_u` | FLOAT; NULL ano | Evidovaný zbývající inzulin v náplni v U; jde o odpočet aplikace, ne senzorové měření. | Bez deklarovaného defaultu/onupdate. |
| `low_threshold_u` | FLOAT; NULL ano | Práh nízké náplně v U. | Bez deklarovaného defaultu/onupdate. |
| `cartridge_changed_at` | DATETIME (s pásmem); NULL ano | Čas zaznamenané výměny náplně. | Bez deklarovaného defaultu/onupdate. |
| `tracking_enabled` | BOOLEAN; NULL ne | Zda je zapnuto sledování náplně pera. | SQL: false |
| `needle_tracking_enabled` | BOOLEAN; NULL ne | Zda je zapnuto sledování použití jehly. | SQL: false |
| `needle_injection_count` | INTEGER; NULL ne | Počet evidovaných použití od poslední změny jehly podle implementované logiky. | SQL: 0 |
| `needle_changed_at` | DATETIME (s pásmem); NULL ano | Čas zaznamenané výměny jehly. | Bez deklarovaného defaultu/onupdate. |
| `needle_max_injections` | INTEGER; NULL ano | Uživatelský práh počtu použití jehly; není sám návodem výrobce pro opakované použití. | Bez deklarovaného defaultu/onupdate. |
| `dose_step_u` | FLOAT; NULL ano | Krok dávkování pera v U pro převod návrhu na nastavitelnou hodnotu. | Bez deklarovaného defaultu/onupdate. |
| `is_deleted` | BOOLEAN; NULL ne | Logický tombstone. Řádek fyzicky existuje, čtecí a výpočtové cesty musí stav respektovat. | SQL: false |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now(); při změně: func.now() |

### Omezení a vazby

- `UniqueConstraint('user_id', 'pen_id', name='uq_user_pen_configs_user_pen')`.
- `Index('ix_user_pen_configs_user_id', 'user_id')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-user-rescue-items"></a>
## Osobní rescue katalog — `user_rescue_items`

Položka popisuje název, jednotku, gramy na jednotku, typ sacharidu a ověření gramáže. Nejde o událost příjmu. item_key je unikátní po uživateli; is_default, pořadí a tombstone ovlivňují nabídku. Chybějící grams_per_unit neznamená nulové sacharidy. Změna katalogové gramáže nemá být zaměněna za doložení již zaznamenaného příjmu.

Zdroj: `backend/models/rescue_item.py::UserRescueItem`. ID: `DB-user_rescue_items`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `item_key` | VARCHAR(64); NULL ne | Stabilní klíč položky osobního rescue katalogu. | Bez deklarovaného defaultu/onupdate. |
| `name` | VARCHAR(80); NULL ne | Zobrazovaný název dané položky, nikoli automaticky unikátní technický klíč. | SQL:  |
| `unit_label` | VARCHAR(20); NULL ne | Zobrazovaná jednotka rescue položky, například ks. | SQL: ks |
| `grams_per_unit` | FLOAT; NULL ano | Gramáž sacharidů jedné rescue jednotky; null znamená neznámou gramáž. | Bez deklarovaného defaultu/onupdate. |
| `carb_type` | VARCHAR(12); NULL ne | Typ sacharidu rescue položky/události, nikoli automatická rychlost účinku u konkrétního člověka. | SQL: other |
| `grams_verified` | BOOLEAN; NULL ne | Příznak uživatelsky ověřené gramáže, ne laboratorního stanovení. | SQL: false |
| `is_default` | BOOLEAN; NULL ne | Zda je položka zvolena jako výchozí v rescue nabídce. | SQL: false |
| `sort_order` | INTEGER; NULL ne | Číselné pořadí zobrazení. | SQL: 0 |
| `note` | VARCHAR(200); NULL ano | Volitelná textová poznámka. Omezení délky je součástí struktury a příslušného API. | Bez deklarovaného defaultu/onupdate. |
| `is_deleted` | BOOLEAN; NULL ne | Logický tombstone. Řádek fyzicky existuje, čtecí a výpočtové cesty musí stav respektovat. | SQL: false |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now(); při změně: func.now() |

### Omezení a vazby

- `UniqueConstraint('user_id', 'item_key', name='uq_user_rescue_items_user_key')`.
- `Index('ix_user_rescue_items_user_id', 'user_id')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-user-supplies"></a>
## Zásoba materiálu — `user_supplies`

Samostatná zásoba daného druhu s množstvím, jednotkami na kus, délkou použití a prahem. quantity nemá jeden univerzální fyzikální význam pro všechny kind; interpretace vychází z druhu zásoby. auto_track řídí automatický odpočet, ne doručování nového materiálu. Model nevyžaduje unikátní kombinaci uživatele a druhu, takže může existovat více položek.

Zdroj: `backend/models/user_supplies.py::UserSupply`. ID: `DB-user_supplies`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `kind` | VARCHAR(20); NULL ne | Druh sledované zásoby; určuje smysl quantity a pomocných kapacit. | Bez deklarovaného defaultu/onupdate. |
| `label` | VARCHAR(100); NULL ano | Volitelné zobrazované označení zásoby. | Bez deklarovaného defaultu/onupdate. |
| `quantity` | FLOAT; NULL ne | Evidované množství zásoby v jednotce určené kind a ostatní konfigurací. | SQL: 0 |
| `units_per_item` | FLOAT; NULL ano | Počet jednotek inzulinu v jednom evidovaném kusu zásoby, je-li pro druh relevantní. | Bez deklarovaného defaultu/onupdate. |
| `days_per_item` | INTEGER; NULL ano | Očekávaný počet dnů na jeden kus, je-li pro druh relevantní. | Bez deklarovaného defaultu/onupdate. |
| `insulin_type` | VARCHAR(20); NULL ano | Skupina inzulinu pro daný záznam; není totéž co přesnější podtyp křivky. | Bez deklarovaného defaultu/onupdate. |
| `low_threshold` | FLOAT; NULL ne | Práh nízké zásoby ve stejné evidenční jednotce jako quantity. | SQL: 2 |
| `auto_track` | BOOLEAN; NULL ne | Zapnutí automatického odpočtu zásoby podle konkrétních událostí. | SQL: true |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now(); při změně: func.now() |

### Omezení a vazby

- `Index('ix_user_supplies_user_id', 'user_id')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: [supply_operation_receipts](pomucky.md#db-supply-operation-receipts).

