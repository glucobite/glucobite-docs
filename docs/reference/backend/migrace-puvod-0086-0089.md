# Reference migrací původu údajů 0086–0089

[Reference](../README.md) · [Technický průchod a neprovedené příklady](../../technika/migrace-puvodu-souhlasu-fotek-a-davek.md) · [Start serveru](../../technika/start-serveru.md)

Čtyři celé migrační zdroje obsahují 12 existujících raw funkcí, každou s vlastní osmiosou kartou. Čtyři schémová pole, 24 modulových deklarací a čtyři vnitřní generátorové role nejsou další funkce. Všech 12 prototypů nemá explicitní parametry; skutečné implicitní vstupy zahrnují Alembic bind, katalog a pevné deklarace. Žádný nový import, parser, SQL, DB nebo test nebyl proveden. Přítomný zdroj neprokazuje aplikovanou migraci konkrétní instance.

## Revize 0086

Zdroj `backend/migrations/versions/0086_user_consent_shown_locale.py`, celý 128 řádků, SHA256 `f790cac68d6d61f7842a60e4fdbd36fa8d41dc93f844ee3f2ce928ad8214a304`.

<a id="symbol-1c70a30b87a07ff7"></a>
### 0086 · `_column_exists`

ID `SYMBOL-1c70a30b87a07ff7` · rozsah 93–97.

```python
def _column_exists() -> bool:
```

**Účel:** Zjistí přítomnost pojmenovaného sloupce user_consents.shown_locale pro rozhodnutí obou směrů migrace 0086.

**Vstupy a předpoklady:** Žádné explicitní parametry; implicitní op.get_bind(), viditelný katalog, TABLE=user_consents a COLUMN=shown_locale.

**Výstup:** bool; False při chybějící tabulce nebo sloupci, True při shodě jména shown_locale. Nevrací aktuální hodnoty sloupce.

**Postup a větve:** sa.inspect(op.get_bind()) vytvoří inspektor. has_table(user_consents)==False vede k okamžitému False; jinak any(c["name"]==COLUMN for c in insp.get_columns(TABLE)). První shoda ukončí hledání.

**Potenciální účinky:** Při volání může číst systémový katalog aktivního bindu. Nemá DDL/DML, nemění user_consents.shown_locale nebo aplikační stav a neprovádí doménovou službu.

**Chyby a meze:** Chyba bindu, nepodporované inspekce nebo DB se propaguje bez catch. True nekontroluje String(10), délku, nullable, default, data ani správnost významu. False neznamená, že upgrade umí založit chybějící tabulku.

**Volající a návaznosti:** Lokální upgrade a downgrade revize 0086; závisí na op.get_bind, sa.inspect, Inspector.has_table/get_columns. Generátor c je vnitřní role téhož helperu, nikoli nová funkční identita.

**Čas a souběh:** Synchronní čtení právě viditelného katalogu, bez await/časovače/retry/commitu. Výsledek nezamyká objekt pro následující DDL; mezi kontrolou a použitím může jiný správce schéma změnit.

**Příklady a důkaz:** MIG-PUVOD-01, MIG-PUVOD-13, MIG-PUVOD-14, MIG-PUVOD-15, MIG-PUVOD-16, MIG-PUVOD-17 v [úplné tabulce neprovedených příkladů](../../technika/migrace-puvodu-souhlasu-fotek-a-davek.md#migrace-puvod-priklady). Důkaz je statický zdroj a ruční čtení, nikoli běh těchto příkladů nebo klinické posouzení.

<a id="symbol-a6b1a42cdd8b39ee"></a>
### 0086 · `upgrade`

ID `SYMBOL-a6b1a42cdd8b39ee` · rozsah 100–117.

```python
def upgrade() -> None:
```

**Účel:** Přidá místo pro user_consents.shown_locale. Jazyk zvolený serverovým katalogovým fallbackem pro text souhlasu; sousední locale zachovává klientem požadovaný jazyk. DDL nesnímá událost zobrazení nebo přečtení člověkem.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní Alembic Operations/bind, katalog a existující tabulka user_consents; COLUMN, String(10), nullable=True a DB komentář jsou pevné deklarace.

**Výstup:** None; při již přítomném jménu se vrátí bez DDL. Návrat neobsahuje počet řádků, důkaz naplnění nebo doklad úspěšného doménového úkonu.

**Postup a větve:** Zavolá _column_exists(); True => return. Jinak op.add_column(TABLE, sa.Column(COLUMN, String(10), nullable=True, comment=...)). Nemá server_default, CHECK, index nebo backfill.

**Potenciální účinky:** Může přidat user_consents.shown_locale do DB a uložit jeho komentář. Neuděluje ani neodvolává souhlas a nevyrábí historické cs.

**Chyby a meze:** Chybějící tabulka způsobí False a následný pokus ADD COLUMN, nikoli CREATE TABLE. Existující pole nesprávného typu se přeskočí. Výjimka inspektoru/op/driveru propaguje; žádná lokální kompenzace. NULL není dodatečně odvozený historický fakt.

**Volající a návaznosti:** Alembic dynamicky podle revision=0086, down_revision=0085; env.py::do_run_migrations → context.run_migrations. Startup volá command.upgrade(head). Pozdější používání: ConsentService.grant v backend/services/consent_service.py; pouzity_locale v services/consent_katalog.py; tato služba není přímý caller upgradu.

**Čas a souběh:** Synchronně inspekce → případný návrat, nebo jeden ADD COLUMN. Nečeká na první hodnotu shown_locale, nevytváří úlohu/await/retry a sama necommituje ani nezískává startup zámek. Existence check-and-add není atomická. Vnější transakce a startup lock jsou samostatný same-SHA doložený kontext; délka DDL/čekání zde nemá limit.

**Příklady a důkaz:** MIG-PUVOD-02, MIG-PUVOD-13, MIG-PUVOD-14, MIG-PUVOD-15, MIG-PUVOD-16, MIG-PUVOD-17 v [úplné tabulce neprovedených příkladů](../../technika/migrace-puvodu-souhlasu-fotek-a-davek.md#migrace-puvod-priklady). Důkaz je statický zdroj a ruční čtení, nikoli běh těchto příkladů nebo klinické posouzení.

<a id="symbol-6180d323e21319b4"></a>
### 0086 · `downgrade`

ID `SYMBOL-6180d323e21319b4` · rozsah 120–123.

```python
def downgrade() -> None:
```

**Účel:** Odstraní schémové pole user_consents.shown_locale při návratu této revize.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní bind a viditelný katalog; případně existující user_consents.shown_locale a oprávnění DROP COLUMN.

**Výstup:** None; při nepřítomné tabulce nebo sloupci návrat bez DROP. Ani dosažení konce nevrací smazané hodnoty.

**Postup a větve:** Zavolá _column_exists(); False => return. Jinak provede op.drop_column(TABLE, COLUMN). Žádný záložní export nebo obnovovací UPDATE.

**Potenciální účinky:** Odstraní uložený zvolený jazyk; nemění tímto tělem status, consent_version, locale nebo auditní tabulku.

**Chyby a meze:** Nepřítomnost je zpracována návratem, jiné chyby introspekce/DDL propagují bez retry nebo kompenzace. Opětovný upgrade vytvoří pouze nullable místo, původní hodnoty nedoplní. Aktuální ORM/čtenář očekávající sloupec může po návratu schématu selhat.

**Volající a návaznosti:** Alembic downgrade revize 0086; env.py migrační kontext. Standardní aplikační startup pouze upgraduje head, downgrade touto statickou kontrolou zdroje nebyl zjištěn jako samostatná startup akce. Dotčený model UserConsent a používající ConsentService.grant v backend/services/consent_service.py; pouzity_locale v services/consent_katalog.py.

**Čas a souběh:** Synchronní inspekce → případný návrat, nebo jeden DROP COLUMN. Nečeká na vypršení tokenů, dokončení nahrávání nebo doručení pozorování. Sama nemá vlastní zámek/commit/await; stav po chybě a návrat řeší vnější DB kontext, nikoli příslib této funkce.

**Příklady a důkaz:** MIG-PUVOD-03, MIG-PUVOD-13, MIG-PUVOD-14, MIG-PUVOD-15, MIG-PUVOD-16, MIG-PUVOD-17 v [úplné tabulce neprovedených příkladů](../../technika/migrace-puvodu-souhlasu-fotek-a-davek.md#migrace-puvod-priklady). Důkaz je statický zdroj a ruční čtení, nikoli běh těchto příkladů nebo klinické posouzení.

## Revize 0087

Zdroj `backend/migrations/versions/0087_meals_photo_path.py`, celý 104 řádků, SHA256 `7e918576e762cf13137f0b1a484d9bc655433be5fc9f253444001fc34196606f`.

<a id="symbol-60f3433930d1ea4a"></a>
### 0087 · `_column_exists`

ID `SYMBOL-60f3433930d1ea4a` · rozsah 70–74.

```python
def _column_exists() -> bool:
```

**Účel:** Zjistí přítomnost pojmenovaného sloupce meals.photo_path pro rozhodnutí obou směrů migrace 0087.

**Vstupy a předpoklady:** Žádné explicitní parametry; implicitní op.get_bind(), viditelný katalog, TABLE=meals a COLUMN=photo_path.

**Výstup:** bool; False při chybějící tabulce nebo sloupci, True při shodě jména photo_path. Nevrací aktuální hodnoty sloupce.

**Postup a větve:** sa.inspect(op.get_bind()) vytvoří inspektor. has_table(meals)==False vede k okamžitému False; jinak any(c["name"]==COLUMN for c in insp.get_columns(TABLE)). První shoda ukončí hledání.

**Potenciální účinky:** Při volání může číst systémový katalog aktivního bindu. Nemá DDL/DML, nemění meals.photo_path nebo aplikační stav a neprovádí doménovou službu.

**Chyby a meze:** Chyba bindu, nepodporované inspekce nebo DB se propaguje bez catch. True nekontroluje String(500), délku, nullable, default, data ani správnost významu. False neznamená, že upgrade umí založit chybějící tabulku.

**Volající a návaznosti:** Lokální upgrade a downgrade revize 0087; závisí na op.get_bind, sa.inspect, Inspector.has_table/get_columns. Generátor c je vnitřní role téhož helperu, nikoli nová funkční identita.

**Čas a souběh:** Synchronní čtení právě viditelného katalogu, bez await/časovače/retry/commitu. Výsledek nezamyká objekt pro následující DDL; mezi kontrolou a použitím může jiný správce schéma změnit.

**Příklady a důkaz:** MIG-PUVOD-04, MIG-PUVOD-18, MIG-PUVOD-19, MIG-PUVOD-20, MIG-PUVOD-21, MIG-PUVOD-22 v [úplné tabulce neprovedených příkladů](../../technika/migrace-puvodu-souhlasu-fotek-a-davek.md#migrace-puvod-priklady). Důkaz je statický zdroj a ruční čtení, nikoli běh těchto příkladů nebo klinické posouzení.

<a id="symbol-08a90f7250ec4947"></a>
### 0087 · `upgrade`

ID `SYMBOL-08a90f7250ec4947` · rozsah 77–93.

```python
def upgrade() -> None:
```

**Účel:** Přidá místo pro meals.photo_path. DB vazba fotografie položky katalogu pod upload_dir, odlišná od fotografie výskytu meal_events. Cesta není obsah souboru, důkaz existence nebo dešifrovatelnosti.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní Alembic Operations/bind, katalog a existující tabulka meals; COLUMN, String(500), nullable=True a DB komentář jsou pevné deklarace.

**Výstup:** None; při již přítomném jménu se vrátí bez DDL. Návrat neobsahuje počet řádků, důkaz naplnění nebo doklad úspěšného doménového úkonu.

**Postup a větve:** Zavolá _column_exists(); True => return. Jinak op.add_column(TABLE, sa.Column(COLUMN, String(500), nullable=True, comment=...)). Nemá server_default, CHECK, index nebo backfill.

**Potenciální účinky:** Může přidat meals.photo_path do DB a uložit jeho komentář. Nečte, nenahrává, nešifruje ani nemaže fotografii a neobnovuje ji z telefonu.

**Chyby a meze:** Chybějící tabulka způsobí False a následný pokus ADD COLUMN, nikoli CREATE TABLE. Existující pole nesprávného typu se přeskočí. Výjimka inspektoru/op/driveru propaguje; žádná lokální kompenzace. NULL není dodatečně odvozený historický fakt.

**Volající a návaznosti:** Alembic dynamicky podle revision=0087, down_revision=0086; env.py::do_run_migrations → context.run_migrations. Startup volá command.upgrade(head). Pozdější používání: routers/meals.py::upload_catalog_photo/get_catalog_photo/delete_catalog_photo a MealService.set_photo_path; tato služba není přímý caller upgradu.

**Čas a souběh:** Synchronně inspekce → případný návrat, nebo jeden ADD COLUMN. Nečeká na první hodnotu photo_path, nevytváří úlohu/await/retry a sama necommituje ani nezískává startup zámek. Existence check-and-add není atomická. Vnější transakce a startup lock jsou samostatný same-SHA doložený kontext; délka DDL/čekání zde nemá limit.

**Příklady a důkaz:** MIG-PUVOD-05, MIG-PUVOD-18, MIG-PUVOD-19, MIG-PUVOD-20, MIG-PUVOD-21, MIG-PUVOD-22 v [úplné tabulce neprovedených příkladů](../../technika/migrace-puvodu-souhlasu-fotek-a-davek.md#migrace-puvod-priklady). Důkaz je statický zdroj a ruční čtení, nikoli běh těchto příkladů nebo klinické posouzení.

<a id="symbol-01e11b589992f157"></a>
### 0087 · `downgrade`

ID `SYMBOL-01e11b589992f157` · rozsah 96–99.

```python
def downgrade() -> None:
```

**Účel:** Odstraní schémové pole meals.photo_path při návratu této revize.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní bind a viditelný katalog; případně existující meals.photo_path a oprávnění DROP COLUMN.

**Výstup:** None; při nepřítomné tabulce nebo sloupci návrat bez DROP. Ani dosažení konce nevrací smazané hodnoty.

**Postup a větve:** Zavolá _column_exists(); False => return. Jinak provede op.drop_column(TABLE, COLUMN). Žádný záložní export nebo obnovovací UPDATE.

**Potenciální účinky:** Odstraní uložené DB vazby na katalogové fotky. Nemá souborové mazání ani znovunapojení po pozdějším upgrade; ostatní katalogová pole tímto tělem nemění.

**Chyby a meze:** Nepřítomnost je zpracována návratem, jiné chyby introspekce/DDL propagují bez retry nebo kompenzace. Opětovný upgrade vytvoří pouze nullable místo, původní hodnoty nedoplní. Aktuální ORM/čtenář očekávající sloupec může po návratu schématu selhat.

**Volající a návaznosti:** Alembic downgrade revize 0087; env.py migrační kontext. Standardní aplikační startup pouze upgraduje head, downgrade touto statickou kontrolou zdroje nebyl zjištěn jako samostatná startup akce. Dotčený model Meal a používající routers/meals.py::upload_catalog_photo/get_catalog_photo/delete_catalog_photo a MealService.set_photo_path.

**Čas a souběh:** Synchronní inspekce → případný návrat, nebo jeden DROP COLUMN. Nečeká na vypršení tokenů, dokončení nahrávání nebo doručení pozorování. Sama nemá vlastní zámek/commit/await; stav po chybě a návrat řeší vnější DB kontext, nikoli příslib této funkce.

**Příklady a důkaz:** MIG-PUVOD-06, MIG-PUVOD-18, MIG-PUVOD-19, MIG-PUVOD-20, MIG-PUVOD-21, MIG-PUVOD-22 v [úplné tabulce neprovedených příkladů](../../technika/migrace-puvodu-souhlasu-fotek-a-davek.md#migrace-puvod-priklady). Důkaz je statický zdroj a ruční čtení, nikoli běh těchto příkladů nebo klinické posouzení.

## Revize 0088

Zdroj `backend/migrations/versions/0088_report_token_sharing_ack_client.py`, celý 118 řádků, SHA256 `99a92ca711c7b8f6e19fa8138ec89fcb9d1d77636da9faaf4862e0bfe5b9c408`.

<a id="symbol-2a3a07ff7a915233"></a>
### 0088 · `_column_exists`

ID `SYMBOL-2a3a07ff7a915233` · rozsah 82–86.

```python
def _column_exists() -> bool:
```

**Účel:** Zjistí přítomnost pojmenovaného sloupce report_tokens.sharing_ack_client pro rozhodnutí obou směrů migrace 0088.

**Vstupy a předpoklady:** Žádné explicitní parametry; implicitní op.get_bind(), viditelný katalog, TABLE=report_tokens a COLUMN=sharing_ack_client.

**Výstup:** bool; False při chybějící tabulce nebo sloupci, True při shodě jména sharing_ack_client. Nevrací aktuální hodnoty sloupce.

**Postup a větve:** sa.inspect(op.get_bind()) vytvoří inspektor. has_table(report_tokens)==False vede k okamžitému False; jinak any(c["name"]==COLUMN for c in insp.get_columns(TABLE)). První shoda ukončí hledání.

**Potenciální účinky:** Při volání může číst systémový katalog aktivního bindu. Nemá DDL/DML, nemění report_tokens.sharing_ack_client nebo aplikační stav a neprovádí doménovou službu.

**Chyby a meze:** Chyba bindu, nepodporované inspekce nebo DB se propaguje bez catch. True nekontroluje String(32), délku, nullable, default, data ani správnost významu. False neznamená, že upgrade umí založit chybějící tabulku.

**Volající a návaznosti:** Lokální upgrade a downgrade revize 0088; závisí na op.get_bind, sa.inspect, Inspector.has_table/get_columns. Generátor c je vnitřní role téhož helperu, nikoli nová funkční identita.

**Čas a souběh:** Synchronní čtení právě viditelného katalogu, bez await/časovače/retry/commitu. Výsledek nezamyká objekt pro následující DDL; mezi kontrolou a použitím může jiný správce schéma změnit.

**Příklady a důkaz:** MIG-PUVOD-07, MIG-PUVOD-23, MIG-PUVOD-24, MIG-PUVOD-25, MIG-PUVOD-26, MIG-PUVOD-27 v [úplné tabulce neprovedených příkladů](../../technika/migrace-puvodu-souhlasu-fotek-a-davek.md#migrace-puvod-priklady). Důkaz je statický zdroj a ruční čtení, nikoli běh těchto příkladů nebo klinické posouzení.

<a id="symbol-825744790300842d"></a>
### 0088 · `upgrade`

ID `SYMBOL-825744790300842d` · rozsah 89–107.

```python
def upgrade() -> None:
```

**Účel:** Přidá místo pro report_tokens.sharing_ack_client. Klientem hlášená verze vedle času potvrzení jednoho vydání reportu. Hodnota sama neověřuje pravost klienta nebo skutečně přečtené znění.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní Alembic Operations/bind, katalog a existující tabulka report_tokens; COLUMN, String(32), nullable=True a DB komentář jsou pevné deklarace.

**Výstup:** None; při již přítomném jménu se vrátí bez DDL. Návrat neobsahuje počet řádků, důkaz naplnění nebo doklad úspěšného doménového úkonu.

**Postup a větve:** Zavolá _column_exists(); True => return. Jinak op.add_column(TABLE, sa.Column(COLUMN, String(32), nullable=True, comment=...)). Nemá server_default, CHECK, index nebo backfill.

**Potenciální účinky:** Může přidat report_tokens.sharing_ack_client do DB a uložit jeho komentář. Nevydává ani nepotvrzuje report, neověřuje klientskou binárku a nedosazuje verzi serveru.

**Chyby a meze:** Chybějící tabulka způsobí False a následný pokus ADD COLUMN, nikoli CREATE TABLE. Existující pole nesprávného typu se přeskočí. Výjimka inspektoru/op/driveru propaguje; žádná lokální kompenzace. NULL není dodatečně odvozený historický fakt.

**Volající a návaznosti:** Alembic dynamicky podle revision=0088, down_revision=0087; env.py::do_run_migrations → context.run_migrations. Startup volá command.upgrade(head). Pozdější používání: backend/routers/export_report.py::_kdo_potvrdil a generate_report; tato služba není přímý caller upgradu.

**Čas a souběh:** Synchronně inspekce → případný návrat, nebo jeden ADD COLUMN. Nečeká na první hodnotu sharing_ack_client, nevytváří úlohu/await/retry a sama necommituje ani nezískává startup zámek. Existence check-and-add není atomická. Vnější transakce a startup lock jsou samostatný same-SHA doložený kontext; délka DDL/čekání zde nemá limit.

**Příklady a důkaz:** MIG-PUVOD-08, MIG-PUVOD-23, MIG-PUVOD-24, MIG-PUVOD-25, MIG-PUVOD-26, MIG-PUVOD-27 v [úplné tabulce neprovedených příkladů](../../technika/migrace-puvodu-souhlasu-fotek-a-davek.md#migrace-puvod-priklady). Důkaz je statický zdroj a ruční čtení, nikoli běh těchto příkladů nebo klinické posouzení.

<a id="symbol-3cec72353a0bcc05"></a>
### 0088 · `downgrade`

ID `SYMBOL-3cec72353a0bcc05` · rozsah 110–113.

```python
def downgrade() -> None:
```

**Účel:** Odstraní schémové pole report_tokens.sharing_ack_client při návratu této revize.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní bind a viditelný katalog; případně existující report_tokens.sharing_ack_client a oprávnění DROP COLUMN.

**Výstup:** None; při nepřítomné tabulce nebo sloupci návrat bez DROP. Ani dosažení konce nevrací smazané hodnoty.

**Postup a větve:** Zavolá _column_exists(); False => return. Jinak provede op.drop_column(TABLE, COLUMN). Žádný záložní export nebo obnovovací UPDATE.

**Potenciální účinky:** Odstraní hlášené verze klienta, ale nemění tímto tělem sharing_acknowledged_at ani token; neodvolává veřejný odkaz.

**Chyby a meze:** Nepřítomnost je zpracována návratem, jiné chyby introspekce/DDL propagují bez retry nebo kompenzace. Opětovný upgrade vytvoří pouze nullable místo, původní hodnoty nedoplní. Aktuální ORM/čtenář očekávající sloupec může po návratu schématu selhat.

**Volající a návaznosti:** Alembic downgrade revize 0088; env.py migrační kontext. Standardní aplikační startup pouze upgraduje head, downgrade touto statickou kontrolou zdroje nebyl zjištěn jako samostatná startup akce. Dotčený model ReportToken a používající backend/routers/export_report.py::_kdo_potvrdil a generate_report.

**Čas a souběh:** Synchronní inspekce → případný návrat, nebo jeden DROP COLUMN. Nečeká na vypršení tokenů, dokončení nahrávání nebo doručení pozorování. Sama nemá vlastní zámek/commit/await; stav po chybě a návrat řeší vnější DB kontext, nikoli příslib této funkce.

**Příklady a důkaz:** MIG-PUVOD-09, MIG-PUVOD-23, MIG-PUVOD-24, MIG-PUVOD-25, MIG-PUVOD-26, MIG-PUVOD-27 v [úplné tabulce neprovedených příkladů](../../technika/migrace-puvodu-souhlasu-fotek-a-davek.md#migrace-puvod-priklady). Důkaz je statický zdroj a ruční čtení, nikoli běh těchto příkladů nebo klinické posouzení.

## Revize 0089

Zdroj `backend/migrations/versions/0089_bolus_suggestion_observed_dose.py`, celý 103 řádků, SHA256 `b604006f679d90358b619433f282a89f1479ca27a92ad9e19b676af49d7c2b6e`.

<a id="symbol-0f21be2ec42fc84f"></a>
### 0089 · `_column_exists`

ID `SYMBOL-0f21be2ec42fc84f` · rozsah 67–71.

```python
def _column_exists() -> bool:
```

**Účel:** Zjistí přítomnost pojmenovaného sloupce bolus_suggestions.observed_dose pro rozhodnutí obou směrů migrace 0089.

**Vstupy a předpoklady:** Žádné explicitní parametry; implicitní op.get_bind(), viditelný katalog, TABLE=bolus_suggestions a COLUMN=observed_dose.

**Výstup:** bool; False při chybějící tabulce nebo sloupci, True při shodě jména observed_dose. Nevrací aktuální hodnoty sloupce.

**Postup a větve:** sa.inspect(op.get_bind()) vytvoří inspektor. has_table(bolus_suggestions)==False vede k okamžitému False; jinak any(c["name"]==COLUMN for c in insp.get_columns(TABLE)). První shoda ukončí hledání.

**Potenciální účinky:** Při volání může číst systémový katalog aktivního bindu. Nemá DDL/DML, nemění bolus_suggestions.observed_dose nebo aplikační stav a neprovádí doménovou službu.

**Chyby a meze:** Chyba bindu, nepodporované inspekce nebo DB se propaguje bez catch. True nekontroluje Float, délku, nullable, default, data ani správnost významu. False neznamená, že upgrade umí založit chybějící tabulku.

**Volající a návaznosti:** Lokální upgrade a downgrade revize 0089; závisí na op.get_bind, sa.inspect, Inspector.has_table/get_columns. Generátor c je vnitřní role téhož helperu, nikoli nová funkční identita.

**Čas a souběh:** Synchronní čtení právě viditelného katalogu, bez await/časovače/retry/commitu. Výsledek nezamyká objekt pro následující DDL; mezi kontrolou a použitím může jiný správce schéma změnit.

**Příklady a důkaz:** MIG-PUVOD-10, MIG-PUVOD-28, MIG-PUVOD-29, MIG-PUVOD-30, MIG-PUVOD-31, MIG-PUVOD-32 v [úplné tabulce neprovedených příkladů](../../technika/migrace-puvodu-souhlasu-fotek-a-davek.md#migrace-puvod-priklady). Důkaz je statický zdroj a ruční čtení, nikoli běh těchto příkladů nebo klinické posouzení.

<a id="symbol-e3adb928086f87a3"></a>
### 0089 · `upgrade`

ID `SYMBOL-e3adb928086f87a3` · rozsah 74–92.

```python
def upgrade() -> None:
```

**Účel:** Přidá místo pro bolus_suggestions.observed_dose. Dodatečně hlášená suma dávky vedle přijatého plánu actual_dose. NULL znamená neznámé pozorování, nikoli známou nulu. DDL neprokazuje skutečnou fyzickou aplikaci inzulinu.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní Alembic Operations/bind, katalog a existující tabulka bolus_suggestions; COLUMN, Float, nullable=True a DB komentář jsou pevné deklarace.

**Výstup:** None; při již přítomném jménu se vrátí bez DDL. Návrat neobsahuje počet řádků, důkaz naplnění nebo doklad úspěšného doménového úkonu.

**Postup a větve:** Zavolá _column_exists(); True => return. Jinak op.add_column(TABLE, sa.Column(COLUMN, Float, nullable=True, comment=...)). Nemá server_default, CHECK, index nebo backfill.

**Potenciální účinky:** Může přidat bolus_suggestions.observed_dose do DB a uložit jeho komentář. Nepočítá dávku, nepáruje dávku k návrhu, neprovádí historický dopočet a fyzicky nepodává inzulin.

**Chyby a meze:** Chybějící tabulka způsobí False a následný pokus ADD COLUMN, nikoli CREATE TABLE. Existující pole nesprávného typu se přeskočí. Výjimka inspektoru/op/driveru propaguje; žádná lokální kompenzace. Pravidlo prvního zápisu ani finitu/kladnost Float tento DDL nevynucuje.

**Volající a návaznosti:** Alembic dynamicky podle revision=0089, down_revision=0088; env.py::do_run_migrations → context.run_migrations. Startup volá command.upgrade(head). Pozdější používání: backend/services/bolus_calculator_service.py::confirm_suggestion; reportový _bolus_observed_summary, další exportní výběr je samostatný kontext F9; tato služba není přímý caller upgradu.

**Čas a souběh:** Synchronně inspekce → případný návrat, nebo jeden ADD COLUMN. Nečeká na první hodnotu observed_dose, nevytváří úlohu/await/retry a sama necommituje ani nezískává startup zámek. Existence check-and-add není atomická. Vnější transakce a startup lock jsou samostatný same-SHA doložený kontext; délka DDL/čekání zde nemá limit.

**Příklady a důkaz:** MIG-PUVOD-11, MIG-PUVOD-28, MIG-PUVOD-29, MIG-PUVOD-30, MIG-PUVOD-31, MIG-PUVOD-32 v [úplné tabulce neprovedených příkladů](../../technika/migrace-puvodu-souhlasu-fotek-a-davek.md#migrace-puvod-priklady). Důkaz je statický zdroj a ruční čtení, nikoli běh těchto příkladů nebo klinické posouzení.

<a id="symbol-1146fca15886e029"></a>
### 0089 · `downgrade`

ID `SYMBOL-1146fca15886e029` · rozsah 95–98.

```python
def downgrade() -> None:
```

**Účel:** Odstraní schémové pole bolus_suggestions.observed_dose při návratu této revize.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní bind a viditelný katalog; případně existující bolus_suggestions.observed_dose a oprávnění DROP COLUMN.

**Výstup:** None; při nepřítomné tabulce nebo sloupci návrat bez DROP. Ani dosažení konce nevrací smazané hodnoty.

**Postup a větve:** Zavolá _column_exists(); False => return. Jinak provede op.drop_column(TABLE, COLUMN). Žádný záložní export nebo obnovovací UPDATE.

**Potenciální účinky:** Odstraní pozorované hodnoty včetně případné známé nuly; actual_dose a override_amount tímto tělem nemění. Nevrací ztracené pozorování z insulin_doses.

**Chyby a meze:** Nepřítomnost je zpracována návratem, jiné chyby introspekce/DDL propagují bez retry nebo kompenzace. Opětovný upgrade vytvoří pouze nullable místo, původní hodnoty nedoplní. Aktuální ORM/čtenář očekávající sloupec může po návratu schématu selhat.

**Volající a návaznosti:** Alembic downgrade revize 0089; env.py migrační kontext. Standardní aplikační startup pouze upgraduje head, downgrade touto statickou kontrolou zdroje nebyl zjištěn jako samostatná startup akce. Dotčený model BolusSuggestion a používající backend/services/bolus_calculator_service.py::confirm_suggestion; reportový _bolus_observed_summary, další exportní výběr je samostatný kontext F9.

**Čas a souběh:** Synchronní inspekce → případný návrat, nebo jeden DROP COLUMN. Nečeká na vypršení tokenů, dokončení nahrávání nebo doručení pozorování. Sama nemá vlastní zámek/commit/await; stav po chybě a návrat řeší vnější DB kontext, nikoli příslib této funkce.

**Příklady a důkaz:** MIG-PUVOD-12, MIG-PUVOD-28, MIG-PUVOD-29, MIG-PUVOD-30, MIG-PUVOD-31, MIG-PUVOD-32 v [úplné tabulce neprovedených příkladů](../../technika/migrace-puvodu-souhlasu-fotek-a-davek.md#migrace-puvod-priklady). Důkaz je statický zdroj a ruční čtení, nikoli běh těchto příkladů nebo klinické posouzení.

## Čtyři schémové kontrakty

Všechna tato pole jsou nullable, bez serverového defaultu, backfillu, nového indexu nebo CHECK. Jméno používá v deklaraci konstantu `COLUMN`, jejíž konkrétní hodnota je uvedená níže. Návrat odstraňuje hodnoty; znovupřidání je nedopočítává.

| Revize a pole | Typ / jednotka | Význam a čtenář | Rozsah ADD | Příklad NOT_EXECUTED | Downgrade |
|---|---|---|---|---|---|
| 0086 / `user_consents.shown_locale` | `String(10)`; kód jazyka, bez číselné jednotky | Jazyk zvolený serverovým katalogovým fallbackem pro text souhlasu; sousední locale zachovává klientem požadovaný jazyk. DDL nesnímá událost zobrazení nebo přečtení člověkem. ConsentService.grant v backend/services/consent_service.py; pouzity_locale v services/consent_katalog.py | 103–117 | `"cs"` | Odstraní uložený zvolený jazyk; nemění tímto tělem status, consent_version, locale nebo auditní tabulku. |
| 0087 / `meals.photo_path` | `String(500)`; relativní souborová cesta, bez číselné jednotky | DB vazba fotografie položky katalogu pod upload_dir, odlišná od fotografie výskytu meal_events. Cesta není obsah souboru, důkaz existence nebo dešifrovatelnosti. routers/meals.py::upload_catalog_photo/get_catalog_photo/delete_catalog_photo a MealService.set_photo_path | 80–93 | `"123/meals/456.webp"` | Odstraní uložené DB vazby na katalogové fotky. Nemá souborové mazání ani znovunapojení po pozdějším upgrade; ostatní katalogová pole tímto tělem nemění. |
| 0088 / `report_tokens.sharing_ack_client` | `String(32)`; hlášená verze klienta, bez číselné jednotky | Klientem hlášená verze vedle času potvrzení jednoho vydání reportu. Hodnota sama neověřuje pravost klienta nebo skutečně přečtené znění. backend/routers/export_report.py::_kdo_potvrdil a generate_report | 92–107 | `"0.0.0+0"` | Odstraní hlášené verze klienta, ale nemění tímto tělem sharing_acknowledged_at ani token; neodvolává veřejný odkaz. |
| 0089 / `bolus_suggestions.observed_dose` | `Float`; U (jednotky inzulinu) | Dodatečně hlášená suma dávky vedle přijatého plánu actual_dose. NULL znamená neznámé pozorování, nikoli známou nulu. DDL neprokazuje skutečnou fyzickou aplikaci inzulinu. backend/services/bolus_calculator_service.py::confirm_suggestion; reportový _bolus_observed_summary, další exportní výběr je samostatný kontext F9 | 77–92 | `0.0` | Odstraní pozorované hodnoty včetně případné známé nuly; actual_dose a override_amount tímto tělem nemění. Nevrací ztracené pozorování z insulin_doses. |

## Modulové deklarace

| Revize | Deklarace | Hodnota | Význam |
|---|---|---|---|
| 0086 | `revision` | `"0086"` | Alembic identita uzlu, ne aplikační verze nebo aktuální DB stav. |
| 0086 | `down_revision` | `"0085"` | Přímý předchůdce, určuje řetězec. |
| 0086 | `branch_labels` | `null` | Žádná explicitní jmenovaná větev. |
| 0086 | `depends_on` | `null` | Žádná další explicitní Alembic závislost. |
| 0086 | `TABLE` | `"user_consents"` | Pevný SQL cíl, ne klientský parametr. |
| 0086 | `COLUMN` | `"shown_locale"` | Pevný název pro inspekci/ADD/DROP; stejná konstanta. |
| 0087 | `revision` | `"0087"` | Alembic identita uzlu, ne aplikační verze nebo aktuální DB stav. |
| 0087 | `down_revision` | `"0086"` | Přímý předchůdce, určuje řetězec. |
| 0087 | `branch_labels` | `null` | Žádná explicitní jmenovaná větev. |
| 0087 | `depends_on` | `null` | Žádná další explicitní Alembic závislost. |
| 0087 | `TABLE` | `"meals"` | Pevný SQL cíl, ne klientský parametr. |
| 0087 | `COLUMN` | `"photo_path"` | Pevný název pro inspekci/ADD/DROP; stejná konstanta. |
| 0088 | `revision` | `"0088"` | Alembic identita uzlu, ne aplikační verze nebo aktuální DB stav. |
| 0088 | `down_revision` | `"0087"` | Přímý předchůdce, určuje řetězec. |
| 0088 | `branch_labels` | `null` | Žádná explicitní jmenovaná větev. |
| 0088 | `depends_on` | `null` | Žádná další explicitní Alembic závislost. |
| 0088 | `TABLE` | `"report_tokens"` | Pevný SQL cíl, ne klientský parametr. |
| 0088 | `COLUMN` | `"sharing_ack_client"` | Pevný název pro inspekci/ADD/DROP; stejná konstanta. |
| 0089 | `revision` | `"0089"` | Alembic identita uzlu, ne aplikační verze nebo aktuální DB stav. |
| 0089 | `down_revision` | `"0088"` | Přímý předchůdce, určuje řetězec. |
| 0089 | `branch_labels` | `null` | Žádná explicitní jmenovaná větev. |
| 0089 | `depends_on` | `null` | Žádná další explicitní Alembic závislost. |
| 0089 | `TABLE` | `"bolus_suggestions"` | Pevný SQL cíl, ne klientský parametr. |
| 0089 | `COLUMN` | `"observed_dose"` | Pevný název pro inspekci/ADD/DROP; stejná konstanta. |

## Čtyři vnitřní generátorové role

Každý `_column_exists` má jeden lazy generátor porovnávající `c["name"]` s `COLUMN` pro `any`. Vstupem je jedna položka z `Inspector.get_columns(TABLE)`, výstupem Boolean; první True ukončí průchod. Predikát jen porovnává řetězce, katalogové I/O přísluší inspektoru. Při chybějící tabulce se get_columns vůbec nevolá. Nejde o další samostatné raw identity, async callbacky nebo vykonaný databázový test.
