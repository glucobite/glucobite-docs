# Laboratoř, dokumenty a report

[Datový model](README.md) · [Technická příručka](../README.md) · [API](../../api/README.md)

Vlastník: správce backendových dat. Platnost: [zdrojový snímek V1](../../zmeny/vydani.md). Role tabulek, význam polí a ORM deklarace byly přečteny; nebyla otevřena skutečná databáze. SQL schéma existující instalace závisí také na provedených migracích. Pole ve schématu samo nedokládá aktivní uživatelskou funkci; neaktivní, historické a výpočty nanečisto jsou označené v kontextu.

<a id="db-lab-results"></a>
## Strukturovaný laboratorní výsledek — `lab_results`

Jeden typ vyšetření, číselná hodnota, explicitní jednotka, čas odběru a volitelné referenční meze. Meze nejsou univerzální zdravotní cíle a hodnota null neznamená patologii. Laboratorní hodnota je oddělena od uloženého dokumentu; více dokumentů se může vztahovat ke stejnému výsledku. Zápis je dotazovatelná zdravotní informace.

Zdroj: `backend/models/lab_result.py::LabResult`. ID: `DB-lab_results`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `test_code` | VARCHAR(50); NULL ne | Kód laboratorního vyšetření podle katalogu aplikace. | Bez deklarovaného defaultu/onupdate. |
| `value` | FLOAT; NULL ne | Číslo konkrétního test_code v explicitní unit. | Bez deklarovaného defaultu/onupdate. |
| `unit` | VARCHAR(30); NULL ne | Jednotka konkrétní laboratorní hodnoty; bez ní se číslo nesmí interpretovat. | Bez deklarovaného defaultu/onupdate. |
| `ref_low` | FLOAT; NULL ano | Volitelná dolní/horní referenční mez pro daný výsledek a jednotku; není univerzální glykemický cíl. | Bez deklarovaného defaultu/onupdate. |
| `ref_high` | FLOAT; NULL ano | Volitelná dolní/horní referenční mez pro daný výsledek a jednotku; není univerzální glykemický cíl. | Bez deklarovaného defaultu/onupdate. |
| `taken_at` | DATETIME (s pásmem); NULL ne | Čas odběru/vyšetření s časovým pásmem. | Bez deklarovaného defaultu/onupdate. |
| `source` | VARCHAR(20); NULL ne | Označení původu dat nebo operace; konkrétní hodnoty a jejich prioritu určuje příslušná služba. | SQL: manual |
| `note` | VARCHAR(500); NULL ano | Volitelná textová poznámka. Omezení délky je součástí struktury a příslušného API. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now(); při změně: func.now() |

### Omezení a vazby

- `Index('ix_lab_results_user_id', 'user_id')`.
- `Index('ix_lab_results_user_code_taken', 'user_id', 'test_code', 'taken_at')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: [medical_documents](dokumenty.md#db-medical-documents).

<a id="db-medical-documents"></a>
## Metadata zdravotního dokumentu — `medical_documents`

Popis souboru, jeho vnitřní reference, původní jméno, typ, velikost a volitelné datum/druh/vazba na laboratorní výsledek. Obsah souboru není uložen přímo v této tabulce. Fyzické smazání laboratorního výsledku nastaví linked_lab_id na null; nepředstavuje smazání dokumentu. Oprávnění, šifrování a úklid souboru řeší služba.

Zdroj: `backend/models/medical_document.py::MedicalDocument`. ID: `DB-medical_documents`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `kind` | VARCHAR(20); NULL ne | Uživatelská kategorie zdravotního dokumentu. | SQL: other |
| `file_ref` | VARCHAR(255); NULL ne | Vnitřní reference uloženého souboru; není automaticky veřejná URL. | Bez deklarovaného defaultu/onupdate. |
| `original_name` | VARCHAR(255); NULL ne | Původní název nahraného souboru. | Bez deklarovaného defaultu/onupdate. |
| `content_type` | VARCHAR(100); NULL ano | Uložený MIME typ souboru; samotný řetězec není bezpečnostní kontrola obsahu. | Bez deklarovaného defaultu/onupdate. |
| `size_bytes` | INTEGER; NULL ano | Velikost souboru v bytech. | Bez deklarovaného defaultu/onupdate. |
| `taken_at` | DATE; NULL ano | Kalendářní datum dokumentu/vyšetření, SQL DATE. | Bez deklarovaného defaultu/onupdate. |
| `linked_lab_id` | INTEGER; NULL ano | Volitelná vazba dokumentu na strukturovaný laboratorní výsledek. Vazba: `lab_results.id`; při DELETE `SET NULL`. | Bez deklarovaného defaultu/onupdate. |
| `uploaded_at` | DATETIME (s pásmem); NULL ne | Čas nahrání metadat/souboru podle zapisující cesty. | SQL: now() |

### Omezení a vazby

- `Index('ix_medical_documents_user_id', 'user_id')`.
- `Index('ix_medical_documents_linked_lab_id', 'linked_lab_id')`.

Odkazy na jiné tabulky: [lab_results](dokumenty.md#db-lab-results), [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-report-snapshots"></a>
## Denní snímky metrik reportu — `report_snapshots`

Jeden JSONB souhrn po uživateli, datu vytvoření a délce období. generated_at je DATE, nikoli přesný okamžik; ten poskytuje created_at. metrics není uložené PDF ani přístupový token. Srovnání snímků musí respektovat stejné definice metrik a dokumentovanou verzi výpočtu.

Zdroj: `backend/models/report_snapshot.py::ReportSnapshot`. ID: `DB-report_snapshots`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `generated_at` | DATE; NULL ne | Den vytvoření snímku, SQL DATE. | Bez deklarovaného defaultu/onupdate. |
| `period_days` | INTEGER; NULL ne | Počet dnů reportového období; hranice a minimální data určuje sestavení reportu. | Bez deklarovaného defaultu/onupdate. |
| `metrics` | JSONB; NULL ne | JSONB metrik za period_days; není uložený PDF dokument. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |

### Omezení a vazby

- `Index('ix_report_snapshots_user_generated', 'user_id', 'generated_at')`.
- `UniqueConstraint('user_id', 'generated_at', 'period_days', name='uq_report_snapshots_user_date_period')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-report-tokens"></a>
## Přístupové odkazy reportu — `report_tokens`

Propojuje držitele odkazu s účtem, obdobím, exspirací a stavem odvolání. Současné vydávání používá token_hash; legacy token slouží kompatibilitě. Eviduje přístupy, vyloučené zdroje a potvrzení sdílení. pdf_cached je metadata příznak, nikoli důkaz existence a aktuálnosti celé cache. Cache a jobs mají i stav mimo tuto tabulku.

Zdroj: `backend/models/report_token.py::ReportToken`. ID: `DB-report_tokens`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `token` | VARCHAR(64); NULL ano | Legacy čitelná hodnota pro kompatibilitu; současný nový token se ukládá hashem. | Bez deklarovaného defaultu/onupdate. |
| `token_hash` | VARCHAR(64); NULL ano | Hash přístupového tajemství reportu. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `period_days` | INTEGER; NULL ne | Počet dnů reportového období; hranice a minimální data určuje sestavení reportu. | Bez deklarovaného defaultu/onupdate. |
| `expires_at` | DATETIME (s pásmem); NULL ne | Okamžik expirace. Přesnou nerovnost a možnost null určuje konkrétní služba a kontrakt. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `pdf_cached` | BOOLEAN; NULL ne | Pomocný příznak cache; neověřuje sám existenci souboru. | SQL: false |
| `revoked_at` | DATETIME (s pásmem); NULL ano | Čas odvolání; null znamená, že zde není odvolání zaznamenáno. | Bez deklarovaného defaultu/onupdate. |
| `last_accessed_at` | DATETIME (s pásmem); NULL ano | Poslední zaznamenaný přístup držitele odkazu. | Bez deklarovaného defaultu/onupdate. |
| `access_count` | INTEGER; NULL ne | Počet zaznamenaných přístupů podle zapisující cesty. | SQL: 0 |
| `excluded_sources` | JSONB; NULL ano | Zdroje dat vyloučené z daného reportu. | Bez deklarovaného defaultu/onupdate. |
| `sharing_acknowledged_at` | DATETIME (s pásmem); NULL ano | Čas explicitního potvrzení sdílení. | Bez deklarovaného defaultu/onupdate. |
| `sharing_ack_client` | VARCHAR(32); NULL ano | Identifikace klienta potvrzení. | Bez deklarovaného defaultu/onupdate. |

### Omezení a vazby

Model nemá samostatný blok `__table_args__`. PK, FK a omezení deklarovaná přímo na sloupcích nadále platí.

Přímo na sloupcích: `token`: unique=True; `token_hash`: index=True.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

