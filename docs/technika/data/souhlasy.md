# Souhlasy a výzkumná evidence

[Datový model](README.md) · [Technická příručka](../README.md) · [API](../../api/README.md)

Vlastník: správce backendových dat. Platnost: [zdrojový snímek V1](../../zmeny/vydani.md). Role tabulek, význam polí a ORM deklarace byly přečteny; nebyla otevřena skutečná databáze. SQL schéma existující instalace závisí také na provedených migracích. Pole ve schématu samo nedokládá aktivní uživatelskou funkci; neaktivní, historické a výpočty nanečisto jsou označené v kontextu.

<a id="db-consent-versions"></a>
## Verze textů souhlasu — `consent_versions`

Globální metadata účelu, verze, jazyka, hashe textu a aktivního stavu. Unikátní trojice neurčuje sama jedinou aktivní verzi; výběr řeší služba. V tabulce není plné znění souhlasu. Text_hash může být null, takže jeho přítomnost a shoda se musí posuzovat při publikaci konkrétního znění.

Zdroj: `backend/models/consent_version.py::ConsentVersion`. ID: `DB-consent_versions`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `purpose` | VARCHAR(50); NULL ne | Účel zpracování podle katalogu souhlasů; nejde o jediný souhlas pro celý systém. | Bez deklarovaného defaultu/onupdate. |
| `version` | INTEGER; NULL ne | Číslo verze daného textu nebo sady parametrů, nikoli verze celé aplikace. | Bez deklarovaného defaultu/onupdate. |
| `text_hash` | VARCHAR(64); NULL ano | Otisk konkrétního znění souhlasu; není samotným textem. | Bez deklarovaného defaultu/onupdate. |
| `locale` | VARCHAR(10); NULL ne | Kód jazyka/locale záznamu; odlište od časového pásma a skutečně zobrazeného jazyka shown_locale. | SQL: cs |
| `is_active` | BOOLEAN; NULL ne | Příznak aktivního záznamu; není potvrzením posledního úspěšného spojení či odborné platnosti. | SQL: true |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |

### Omezení a vazby

- `UniqueConstraint('purpose', 'version', 'locale', name='uq_consent_versions_purpose_version_locale')`.
- `Index('ix_consent_versions_purpose', 'purpose')`.

Odkazy na jiné tabulky: žádné deklarované FK.

Odkazují sem: žádné deklarované FK.

<a id="db-dataset-artifacts"></a>
## Evidence datových artefaktů — `dataset_artifacts`

Registr souborových kopií s identitou, cestou, seznamem pseudonymních subjektů, počtem řádků a časem označeného výmazu. Nemá FK k účtu ani automatickou databázovou kaskádu na skutečné soubory. Purge musí dohledat dotčené artefakty a řešit úložiště. deleted_at v DB samo není ověřením fyzické nepřítomnosti všech kopií.

Zdroj: `backend/models/dataset_artifact.py::DatasetArtifact`. ID: `DB-dataset_artifacts`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `artifact_id` | VARCHAR(64); NULL ne | Identifikátor evidovaného datasetového artefaktu; model jej samostatně neoznačuje UNIQUE. | Bez deklarovaného defaultu/onupdate. |
| `path` | VARCHAR(1024); NULL ne | Cesta evidovaného datového artefaktu, nikoli samotný jeho obsah. | Bez deklarovaného defaultu/onupdate. |
| `subject_ids` | JSONB; NULL ne | Seznam pseudonymních subjektů obsažených v datovém artefaktu. | Python: callable |
| `row_count` | INTEGER; NULL ne | Počet datových řádků vykázaný při evidenci artefaktu. | SQL: 0 |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `deleted_at` | DATETIME (s pásmem); NULL ano | Čas označeného výmazu artefaktu; nenahrazuje kontrolu fyzického souboru. | Bez deklarovaného defaultu/onupdate. |

### Omezení a vazby

Model nemá samostatný blok `__table_args__`. PK, FK a omezení deklarovaná přímo na sloupcích nadále platí.

Odkazy na jiné tabulky: žádné deklarované FK.

Odkazují sem: žádné deklarované FK.

<a id="db-model-a-shadow-predictions"></a>
## Predikce modelu A nanečisto — `model_a_shadow_predictions`

Jeden výsledek po účtu, okamžiku rozhodnutí a senzorovém zdroji. Zachycuje identitu modelu/kontraktu, cíl, predikci a interval, stav/odmítnutí i latenci. Následná skutečná CGM hodnota se doplňuje odděleně. Anchor pole umožňují zkoumat dostupnost vstupu v okamžiku rozhodnutí. Přítomnost řádku není důkaz, že model ovlivnil dávku nebo alarm.

Zdroj: `backend/models/model_shadow_prediction.py::ModelAShadowPrediction`. ID: `DB-model_a_shadow_predictions`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `model_id` | VARCHAR(100); NULL ano | Identita modelového artefaktu a datového kontraktu použitého pro tento pokus. | Bez deklarovaného defaultu/onupdate. |
| `contract_version` | VARCHAR(50); NULL ano | Identita modelového artefaktu a datového kontraktu použitého pro tento pokus. | Bez deklarovaného defaultu/onupdate. |
| `sensor_source` | VARCHAR(50); NULL ne | CGM zdroj predikce, součást unikátního klíče. | SQL: unknown |
| `decision_at` | DATETIME (s pásmem); NULL ne | Okamžik, ke kterému vznikla predikce s tehdy dostupnými vstupy. | Bez deklarovaného defaultu/onupdate. |
| `target_at` | DATETIME (s pásmem); NULL ne | Budoucí časový bod cíle predikce. | Bez deklarovaného defaultu/onupdate. |
| `predicted_value` | FLOAT; NULL ano | Predikovaná glykémie v mmol/l, null při nedostupném výsledku. | Bez deklarovaného defaultu/onupdate. |
| `interval_low` | FLOAT; NULL ano | Dolní a horní predikční mez v mmol/l; jejich kalibraci musí doložit modelová karta. | Bez deklarovaného defaultu/onupdate. |
| `interval_high` | FLOAT; NULL ano | Dolní a horní predikční mez v mmol/l; jejich kalibraci musí doložit modelová karta. | Bez deklarovaného defaultu/onupdate. |
| `interval_90_low` | FLOAT; null ano | Dolní/horní mez nominálního 90% intervalu v mmol/l. Od schématu 0103, nullable bez defaultu/backfillu; null = dvojice není doložena. Platné vnoření kontroluje zapisující cesta, nikoli samotný ORM typ. | Bez defaultu a onupdate. |
| `interval_90_high` | FLOAT; null ano | Dolní/horní mez nominálního 90% intervalu v mmol/l. Od schématu 0103, nullable bez defaultu/backfillu; null = dvojice není doložena. Platné vnoření kontroluje zapisující cesta, nikoli samotný ORM typ. | Bez defaultu a onupdate. |
| `status` | VARCHAR(20); NULL ne | Stav predikce/abstence a důvod, který může později zahrnout nedostupný skutečný cíl. | Bez deklarovaného defaultu/onupdate. |
| `reason` | VARCHAR(255); NULL ne | Stav predikce/abstence a důvod, který může později zahrnout nedostupný skutečný cíl. | SQL:  |
| `latency_ms` | FLOAT; NULL ano | Zaznamenaná doba výpočtu v milisekundách. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `actual_cgm` | FLOAT; NULL ano | Následně doplněná skutečná cílová hodnota dle label kontraktu, v mmol/l. | Bez deklarovaného defaultu/onupdate. |
| `actual_filled_at` | DATETIME (s pásmem); NULL ano | Čas uzavření pokusu o doplnění skutečného cíle; může být vyplněn i při chybějící actual_cgm. | Bez deklarovaného defaultu/onupdate. |
| `is_rapid_change` | BOOLEAN; NULL ano | Označení rychlé změny pro následné hodnocení modelu. | Bez deklarovaného defaultu/onupdate. |
| `anchor_decision` | VARCHAR(64); NULL ano | Rozhodnutí výběru vstupní kotvy zaznamenané při predikci. | Bez deklarovaného defaultu/onupdate. |
| `anchor_reading_id` | VARCHAR(64); NULL ano | Identita a zdroj zvolené CGM kotvy. | Bez deklarovaného defaultu/onupdate. |
| `anchor_source` | VARCHAR(50); NULL ano | Identita a zdroj zvolené CGM kotvy. | Bez deklarovaného defaultu/onupdate. |
| `anchor_timestamp` | DATETIME (s pásmem); NULL ano | Čas měření kotvy. | Bez deklarovaného defaultu/onupdate. |
| `anchor_available_at` | DATETIME (s pásmem); NULL ano | Čas, kdy byla kotva dostupná pro rozhodnutí; není automaticky stejný jako čas měření. | Bez deklarovaného defaultu/onupdate. |
| `anchor_sensor_key_sha256` | VARCHAR(64); NULL ano | Hash senzorového klíče kotvy pro kontrolu návaznosti bez ukládání původního klíče. | Bez deklarovaného defaultu/onupdate. |

### Omezení a vazby

- `UniqueConstraint('user_id', 'decision_at', 'sensor_source', name='uq_model_a_shadow_user_decision_source')`.
- `Index('ix_model_a_shadow_fill', 'user_id', 'target_at', postgresql_where=text('actual_filled_at IS NULL'))`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-training-suppressions"></a>
## Zákaz zahrnutí subjektu do tréninku — `training_suppressions`

Globální evidence pseudonymního subject_id bez FK users, záměrně může přežít účet. Unikátní subjekt má důvod, příznak nahrazení a jeho čas. Pseudonym není důkaz nevratné anonymizace. Stav se musí respektovat při tvorbě dat a navazuje na samostatný deník potlačení používaný při obnově.

Zdroj: `backend/models/training_suppression.py::TrainingSuppression`. ID: `DB-training_suppressions`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `subject_id` | VARCHAR(64); NULL ne | Pseudonymní identifikátor subjektu, bez FK na users; není důkaz anonymizace. | Bez deklarovaného defaultu/onupdate. |
| `reason` | VARCHAR(50); NULL ne | Důvod vyloučení pseudonymního subjektu, například odvolaný souhlas nebo smazaný účet. | SQL: consent_revoked |
| `superseded` | BOOLEAN; NULL ne | Zda byl zákaz zahrnutí subjektu označen jako nahrazený; interpretaci řeší souhlasová služba. | SQL: false |
| `superseded_at` | DATETIME (s pásmem); NULL ano | Čas označení nahrazení zákazu. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now(); při změně: func.now() |

### Omezení a vazby

- `Index('ix_training_suppressions_subject', 'subject_id', unique=True)`.

Odkazy na jiné tabulky: žádné deklarované FK.

Odkazují sem: žádné deklarované FK.

<a id="db-user-consents"></a>
## Záznam rozhodnutí o účelu — `user_consents`

Řádky účtu a účelu obsahují status, verzi, požadovaný i zobrazený jazyk, původ a časy udělení/odvolání. Model nemá unikátní omezení uživatel–účel; aktuální stav musí vybrat služba. Jediný záznam souhlasu nelze vykládat jako oprávnění ke všem účelům ani jako systémové oprávnění Androidu.

Zdroj: `backend/models/user_consent.py::UserConsent`. ID: `DB-user_consents`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `purpose` | VARCHAR(50); NULL ne | Účel zpracování podle katalogu souhlasů; nejde o jediný souhlas pro celý systém. | Bez deklarovaného defaultu/onupdate. |
| `status` | VARCHAR(20); NULL ne | Zaznamenané rozhodnutí k účelu zpracování podle souhlasové služby. | Bez deklarovaného defaultu/onupdate. |
| `consent_version` | INTEGER; NULL ano | Číslo znění souhlasu zaznamenané u rozhodnutí uživatele. | Bez deklarovaného defaultu/onupdate. |
| `locale` | VARCHAR(10); NULL ano | Kód jazyka/locale záznamu; odlište od časového pásma a skutečně zobrazeného jazyka shown_locale. | Bez deklarovaného defaultu/onupdate. |
| `shown_locale` | VARCHAR(10); NULL ano | Jazyk skutečně zobrazeného znění souhlasu, může se lišit od požadovaného locale. | Bez deklarovaného defaultu/onupdate. |
| `source` | VARCHAR(20); NULL ano | Označení původu dat nebo operace; konkrétní hodnoty a jejich prioritu určuje příslušná služba. | Bez deklarovaného defaultu/onupdate. |
| `granted_at` | DATETIME (s pásmem); NULL ano | Čas zaznamenaného udělení souhlasu. | Bez deklarovaného defaultu/onupdate. |
| `revoked_at` | DATETIME (s pásmem); NULL ano | Čas odvolání; null znamená, že zde není odvolání zaznamenáno. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now(); při změně: func.now() |

### Omezení a vazby

- `Index('ix_user_consents_user_id', 'user_id')`.
- `Index('ix_user_consents_user_purpose', 'user_id', 'purpose')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.
