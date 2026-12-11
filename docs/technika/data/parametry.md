# Parametry a odvozené výpočty

[Datový model](README.md) · [Technická příručka](../README.md) · [API](../../api/README.md)

Vlastník: správce backendových dat. Platnost: [zdrojový snímek V1](../../zmeny/vydani.md). Role tabulek, význam polí a ORM deklarace byly přečteny; nebyla otevřena skutečná databáze. SQL schéma existující instalace závisí také na provedených migracích. Pole ve schématu samo nedokládá aktivní uživatelskou funkci; neaktivní, historické a výpočty nanečisto jsou označené v kontextu.

<a id="db-insulin-pen-subtypes"></a>
## Přiřazení podtypu názvu inzulinu — `insulin_pen_subtypes`

Osobní mapování názvu inzulinu na podtyp používaný ve výpočtech; unikátní po uživateli a názvu. Liší se od konfigurace konkrétního pera i od podtypu zachyceného na jedné dávce. updated_at má SQL default, nikoli ORM onupdate. Změna mapování nemusí znamenat zpětné přepsání všech historických dávek.

Zdroj: `backend/models/insulin_pen_subtype.py::InsulinPenSubtype`. ID: `DB-insulin_pen_subtypes`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `insulin_name` | VARCHAR(200); NULL ne | Název inzulinu uváděný zdrojem nebo konfigurací. | Bez deklarovaného defaultu/onupdate. |
| `insulin_subtype` | VARCHAR(50); NULL ne | Přesnější podtyp inzulinu používaný při výběru parametrů účinku. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now() |

### Omezení a vazby

- `UniqueConstraint('user_id', 'insulin_name', name='uq_insulin_pen_subtypes_user_name')`.
- `Index('ix_insulin_pen_subtypes_user_id', 'user_id')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-iob-nabeh-odhady"></a>
## Odhad náběhu nanečisto — `iob_nabeh_odhady`

Uchovává pokus odhadu z korekcí včetně stavu/odmítnutí, počtu korekcí a dnů, fitu, intervalu, bootstrapu, chyby SSE, křivky, detailu a verze výpočtu. Zápis s navrh_min není automatickou změnou user_iob_settings. Null u výsledku může doprovázet konkrétní důvod odmítnutí; ten je součástí výsledku, nikoli chyba při serializaci.

Zdroj: `backend/models/iob_parametry.py::IobNabehOdhad`. ID: `DB-iob_nabeh_odhady`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `insulin_subtype` | VARCHAR(50); NULL ne | Přesnější podtyp inzulinu používaný při výběru parametrů účinku. | Bez deklarovaného defaultu/onupdate. |
| `stav` | VARCHAR(20); NULL ne | Stav pokusu odhadu a konkrétní důvod dostupnosti/odmítnutí výsledku. | Bez deklarovaného defaultu/onupdate. |
| `duvod` | VARCHAR(50); NULL ano | Stav pokusu odhadu a konkrétní důvod dostupnosti/odmítnutí výsledku. | Bez deklarovaného defaultu/onupdate. |
| `dia_min` | INTEGER; NULL ne | Délka modelovaného účinku inzulinu v minutách. | Bez deklarovaného defaultu/onupdate. |
| `peak_aktualni_min` | INTEGER; NULL ne | Dosud použitý vrchol účinku v minutách zachycený pro tento pokus. | Bez deklarovaného defaultu/onupdate. |
| `zdroj_nastaveni` | VARCHAR(20); NULL ano | Původ parametrů, vůči kterým proběhl pokus odhadu. | Bez deklarovaného defaultu/onupdate. |
| `n_korekci` | INTEGER; NULL ne | Počet přijatých korekcí a dnů použitých pro pokus. | Python: 0 |
| `n_dni` | INTEGER; NULL ne | Počet přijatých korekcí a dnů použitých pro pokus. | Python: 0 |
| `nabeh_fit_min` | INTEGER; NULL ano | Hodnota náběhu/vrcholu získaná fitem v minutách podle verze algoritmu. | Bez deklarovaného defaultu/onupdate. |
| `interval_od_min` | INTEGER; NULL ano | Dolní a horní mez odhadnutého intervalu v minutách. | Bez deklarovaného defaultu/onupdate. |
| `interval_do_min` | INTEGER; NULL ano | Dolní a horní mez odhadnutého intervalu v minutách. | Bez deklarovaného defaultu/onupdate. |
| `navrh_min` | INTEGER; NULL ano | Případný návrh parametru v minutách; u této cesty jde o výsledek nanečisto. | Bez deklarovaného defaultu/onupdate. |
| `na_hrane_mrizky` | BOOLEAN; NULL ano | Zda fit leží na hraně prohledávané mřížky; součást hodnocení spolehlivosti. | Bez deklarovaného defaultu/onupdate. |
| `sse` | FLOAT; NULL ano | Součet čtvercových chyb hodnoticí funkce fitu; interpretace závisí na definici residuí algoritmu. | Bez deklarovaného defaultu/onupdate. |
| `bootstrap_platnych` | INTEGER; NULL ano | Počet platných bootstrap opakování pro interval. | Bez deklarovaného defaultu/onupdate. |
| `krivka` | JSON; NULL ano | JSON diagnostické křivky hodnoticí funkce. | Bez deklarovaného defaultu/onupdate. |
| `detail` | JSON; NULL ano | Strukturované podrobnosti výsledku nebo chyby; jejich schéma a případné šifrování určuje příslušná služba. | Bez deklarovaného defaultu/onupdate. |
| `verze_vypoctu` | VARCHAR(30); NULL ne | Identifikace konkrétní verze algoritmu odhadu. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |

### Omezení a vazby

- `Index('ix_iob_nabeh_odhady_user_subtype', 'user_id', 'insulin_subtype', 'created_at')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-iob-parameter-sets"></a>
## Verzované výchozí parametry IOB — `iob_parameter_sets`

Sdílené šablony bez user_id, unikátní kombinace verze a podtypu. DIA a peak jsou v minutách; valid_from určuje časovou účinnost pro výběr implementovaný službou. source_note a approved_by jsou evidenční texty, jejich vyplnění samo nedokazuje odborné schválení. Nejde o uživatelovu historii vlastních změn.

Zdroj: `backend/models/iob_parametry.py::IobParameterSet`. ID: `DB-iob_parameter_sets`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `version` | INTEGER; NULL ne | Číslo verze daného textu nebo sady parametrů, nikoli verze celé aplikace. | Bez deklarovaného defaultu/onupdate. |
| `insulin_subtype` | VARCHAR(50); NULL ne | Přesnější podtyp inzulinu používaný při výběru parametrů účinku. | Bez deklarovaného defaultu/onupdate. |
| `dia_min` | INTEGER; NULL ne | Délka modelovaného účinku inzulinu v minutách. | Bez deklarovaného defaultu/onupdate. |
| `peak_min` | INTEGER; NULL ne | Čas vrcholu modelované aktivity inzulinu v minutách od dávky. | Bez deklarovaného defaultu/onupdate. |
| `source_note` | TEXT; NULL ano | Textový podklad k původu parametrů. | Bez deklarovaného defaultu/onupdate. |
| `approved_by` | VARCHAR(100); NULL ano | Evidovaný autor schválení; textové pole samo nedokazuje odbornou revizi. | Bez deklarovaného defaultu/onupdate. |
| `valid_from` | DATETIME (s pásmem); NULL ano | Okamžik účinnosti sady parametrů podle výběrové logiky služby. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |

### Omezení a vazby

- `UniqueConstraint('version', 'insulin_subtype', name='uq_iob_parameter_sets_version_subtype')`.

Odkazy na jiné tabulky: žádné deklarované FK.

Odkazují sem: žádné deklarované FK.

<a id="db-iob-timeline"></a>
## Uložený bod IOB — `iob_timeline`

Záznam vypočteného aktivního inzulinu v čase, případně CGM a počtu aktivních dávek. calculation_basis označuje základ výpočtu. Není to nový záznam aplikace inzulinu ani záruka současné úplnosti per; skutečný výpočet a nedostupnost bazálu vysvětluje karta IOB. Model nemá unikátní omezení po čase uživatele.

Zdroj: `backend/models/iob_timeline.py::IOBTimeline`. ID: `DB-iob_timeline`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `timestamp` | DATETIME (s pásmem); NULL ne | Čas události nebo měření, nikoli automaticky čas přijetí serverem. | Bez deklarovaného defaultu/onupdate. |
| `iob_value` | FLOAT; NULL ne | Modelovaný aktivní inzulin v U v příslušném okamžiku; není změřenou koncentrací inzulinu. | Bez deklarovaného defaultu/onupdate. |
| `cgm_value` | FLOAT; NULL ano | Glykémie v mmol/l v roli popsané názvem; odvození a časové okno určuje příslušný výpočet. | Bez deklarovaného defaultu/onupdate. |
| `active_doses` | INTEGER; NULL ano | Počet dávek s modelovaným zbývajícím účinkem ve výpočtu IOB. | Bez deklarovaného defaultu/onupdate. |
| `calculation_basis` | VARCHAR(20); NULL ne | Označení základu výpočtu uloženého bodu IOB; default pen_scan není samostatný důkaz úspěšného skenu. | SQL: pen_scan |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |

### Omezení a vazby

Model nemá samostatný blok `__table_args__`. PK, FK a omezení deklarovaná přímo na sloupcích nadále platí.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-isf-estimates"></a>
## Denní snímek ISF podle bloku — `isf_estimates`

Unikátní po účtu, místním dni a bloku. Ukládá hodnotu, počet vzorků, slovní confidence a pomocné průměry. Aktivní výběr ISF může pracovat přímo s kvalifikovanými korekcemi; tato tabulka není jediným zdrojem pravdy kalkulačky. confidence_score je kategorie implementace, nikoli kalibrovaná pravděpodobnost.

Zdroj: `backend/models/isf_estimate.py::ISFEstimate`. ID: `DB-isf_estimates`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `date` | DATE; NULL ne | Kalendářní den souhrnu. Časové pásmo a přiřazení dne určuje zdroj/zapisující cesta. | Bez deklarovaného defaultu/onupdate. |
| `time_block` | VARCHAR(20); NULL ne | Časový blok pro odhad citlivosti: ráno, odpoledne, večer nebo noc podle algoritmu. | Bez deklarovaného defaultu/onupdate. |
| `isf_value` | FLOAT; NULL ne | Citlivost použitá/odhadnutá v mmol/l/U; algoritmus a původ jsou v kartě ISF. | Bez deklarovaného defaultu/onupdate. |
| `confidence_score` | VARCHAR(10); NULL ne | Slovní kategorie důvěry podle počtu vzorků; není statisticky kalibrovaná pravděpodobnost. | Bez deklarovaného defaultu/onupdate. |
| `sample_count` | INTEGER; NULL ne | Počet kvalifikovaných vzorků zahrnutých do uloženého výsledku. | Bez deklarovaného defaultu/onupdate. |
| `avg_cgm_drop` | FLOAT; NULL ano | Průměr poklesu glykémie kvalifikovaných korekcí v mmol/l. | Bez deklarovaného defaultu/onupdate. |
| `avg_dose` | FLOAT; NULL ano | Průměr původních dávek v U v kvalifikovaných korekcích. | Bez deklarovaného defaultu/onupdate. |
| `calculated_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření či přepočtu odvozeného výsledku, ne měření všech jeho vstupů. | SQL: now() |

### Omezení a vazby

- `UniqueConstraint('user_id', 'date', 'time_block', name='uq_isf_user_date_block')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-isf-korekce"></a>
## Kvalifikovaná korekce pro odhad ISF — `isf_korekce`

Nejvýše jeden odvozený vzorek na insulin_dose_id. Obsahuje ISF v mmol/l/U, pokles CGM, modelovaný účinek v U, původní dávku, krajní hodnoty CGM, podíl pokrytí a zvolený zdroj. Fyzické smazání dávky jej odstraní; logický tombstone se musí filtrovat. Není to obecný seznam všech korekčních dávek, ale jen korekcí přijatých algoritmem.

Zdroj: `backend/models/isf_estimate.py::ISFKorekce`. ID: `DB-isf_korekce`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | BIGINT; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `insulin_dose_id` | INTEGER; NULL ne | Konkrétní dávka, unikátní v tabulce korekcí. Vazba: `insulin_doses.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `dose_timestamp` | DATETIME (s pásmem); NULL ne | Čas dávky, vůči kterému se kvalifikuje okno. | Bez deklarovaného defaultu/onupdate. |
| `time_block` | VARCHAR(20); NULL ne | Časový blok pro odhad citlivosti: ráno, odpoledne, večer nebo noc podle algoritmu. | Bez deklarovaného defaultu/onupdate. |
| `isf_value` | FLOAT; NULL ne | Citlivost použitá/odhadnutá v mmol/l/U; algoritmus a původ jsou v kartě ISF. | Bez deklarovaného defaultu/onupdate. |
| `cgm_drop` | FLOAT; NULL ne | Pokles baseline minus koncová glykémie v mmol/l. | Bez deklarovaného defaultu/onupdate. |
| `insulin_acted` | FLOAT; NULL ne | Modelovaný účinek inzulinu v tříhodinovém okně v U, jmenovatel ISF. | Bez deklarovaného defaultu/onupdate. |
| `dose_amount` | FLOAT; NULL ne | Původní zaznamenaná dávka v U; může se lišit od insulin_acted. | Bez deklarovaného defaultu/onupdate. |
| `baseline_cgm` | FLOAT; NULL ne | Glykémie v mmol/l v roli popsané názvem; odvození a časové okno určuje příslušný výpočet. | Bez deklarovaného defaultu/onupdate. |
| `end_cgm` | FLOAT; NULL ne | Glykémie v mmol/l v roli popsané názvem; odvození a časové okno určuje příslušný výpočet. | Bez deklarovaného defaultu/onupdate. |
| `cgm_coverage` | FLOAT; NULL ne | Podíl časového pokrytí 0–1, nikoli procenta 0–100. | Bez deklarovaného defaultu/onupdate. |
| `cgm_source` | VARCHAR(50); NULL ano | Označení vybraného zdroje CGM pro daný výsledek nebo monitoring. | Bez deklarovaného defaultu/onupdate. |
| `calculated_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření či přepočtu odvozeného výsledku, ne měření všech jeho vstupů. | SQL: now() |

### Omezení a vazby

- `UniqueConstraint('insulin_dose_id', name='uq_isf_korekce_dose')`.
- `Index('ix_isf_korekce_user_ts', 'user_id', 'dose_timestamp')`.

Odkazy na jiné tabulky: [insulin_doses](udalosti.md#db-insulin-doses), [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-user-iob-settings"></a>
## Historie parametrů IOB člověka — `user_iob_settings`

Více záznamů po uživateli a podtypu zachycuje DIA/peak, původ, autora změny, čas vytvoření a odvolání. Není zde unikátní omezení na jediný aktivní řádek; výběr účinného nastavení řídí služba. changed_by_user_id má SET NULL, zatímco vlastník má CASCADE. Časová historie je důležitá při zpětném výpočtu IOB.

Zdroj: `backend/models/iob_parametry.py::UserIobSetting`. ID: `DB-user_iob_settings`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `insulin_subtype` | VARCHAR(50); NULL ne | Přesnější podtyp inzulinu používaný při výběru parametrů účinku. | Bez deklarovaného defaultu/onupdate. |
| `dia_min` | INTEGER; NULL ne | Délka modelovaného účinku inzulinu v minutách. | Bez deklarovaného defaultu/onupdate. |
| `peak_min` | INTEGER; NULL ne | Čas vrcholu modelované aktivity inzulinu v minutách od dávky. | Bez deklarovaného defaultu/onupdate. |
| `source` | VARCHAR(20); NULL ne | Označení původu dat nebo operace; konkrétní hodnoty a jejich prioritu určuje příslušná služba. | Bez deklarovaného defaultu/onupdate. |
| `changed_by_user_id` | INTEGER; NULL ano | Účet autora změny; po jeho fyzickém výmazu může být null, zatímco vlastník nastavení zůstává. Vazba: `users.id`; při DELETE `SET NULL`. | Bez deklarovaného defaultu/onupdate. |
| `note` | TEXT; NULL ano | Volitelná textová poznámka. Omezení délky je součástí struktury a příslušného API. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `revoked_at` | DATETIME (s pásmem); NULL ano | Čas odvolání; null znamená, že zde není odvolání zaznamenáno. | Bez deklarovaného defaultu/onupdate. |

### Omezení a vazby

- `Index('ix_user_iob_settings_user_subtype', 'user_id', 'insulin_subtype', 'created_at')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.


Návazné [funkce a časový výběr parametrů](../iob-parametry.md) vysvětlují, jak se tyto tabulky promítají do aktuálních i historických výpočtů a API.
