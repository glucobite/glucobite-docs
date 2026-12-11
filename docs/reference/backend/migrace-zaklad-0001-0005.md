# Reference prvních pěti migrací serveru

[Reference](../README.md) · [Modulový výklad](../../technika/migrace-zaklad-0001-0005.md) · [Schéma a příklady](migrace-zaklad-schema-0001-0005.md)

Každá z deseti současných vlastních funkcí má samostatnou kartu. Dvacet revizních deklarací a 134 schémových polí nejsou další funkce. Explicitních parametrů je 0; Alembic Operations používají implicitně vázaný migrační kontext. Karty popisují účinek při skutečném zavolání, nikoli tvrzení, že se při přípravě dokumentace provedl SQL nebo import aplikace.

<a id="symbol-c6880ab1df1802f8"></a>

## 0001 · `upgrade`

ID `SYMBOL-c6880ab1df1802f8`. Zdroj `backend/migrations/versions/0001_initial_schema.py`, řádky 25–246, SHA256 `bbd0fca29d7fcd4616bd95aac75cc1fcf98d73e2363c5ab838d449db872f313e`.

```python
def upgrade() -> None:
```

**Účel:** Vytvořit kořenové schéma účtů, obnovovacích tokenů, katalogu jídel, událostí a auditních záznamů.

**Vstupy a předpoklady:** Nemá explicitní parametry. Potřebuje vázaný Alembic kontext a schéma schopné vytvořit sedm dosud neexistujících tabulek; nečte konfiguraci účtu nebo pacientská data.

**Výstup:** Při úspěchu vrací None; přidá sedm tabulek, 77 sloupců, 18 výslovných indexů, 7 PK, 6 UNIQUE, 8 FK a 6 CHECK. Nevrací nového uživatele ani počty dat.

**Postup a větve:** V pořadí users→refresh_tokens→meal_categories→meals→meal_aliases→meal_events→audit_logs deklaruje sloupce a omezení a po každé tabulce její indexy. FK používají CASCADE nebo SET NULL podle vztahu; serverové defaulty se uplatní při budoucím vkládání.

**Účinky při skutečném vyvolání:** Při skutečném vyvolání mění DDL databáze. Nevytváří seed účty, neposílá e-mail, nespouští AI, nehashuje heslo a nemá datový backfill; vytvoření audit_logs samo neaudituje všechny požadavky.

**Chyby a omezení:** Nemá IF NOT EXISTS, vlastní catch, retry ani lokální commit. Existující stejné objekty, chybějící oprávnění nebo DDL chyba mohou vyhodit. Historický komentář no downgrade risk neplatí jako dnešní záruka; počáteční AI/photo sloupce nedokládají dnešní hotovou funkci.

**Volající a souvislosti:** Alembic při postupu z base přes 0001; současný startup volá command.upgrade(head) v executoru a pod startup_migration_lock. Již aplikovanou revizi vybírá evidence Alembicu, nikoli tato funkce. Seed je následná samostatná operace.

**Čas a souběh:** Je to synchronní posloupnost DDL bez vlastního zámku. Aktuální env.py otevírá migrační transakční kontext; rozsah a výsledek řídí Alembic/DB. Startup blokující session lock 4205/0 se týká této startovací cesty, nepřidává se automaticky libovolnému CLI. now() je default vložení řádku, ne změřená délka migrace.

**Parametry:** Žádné explicitní Python parametry. U nepopsaných signatur 0003–0005 není doplněna vymyšlená návratová anotace; implicitní None je vysvětlením úspěšného dokončení těla.

**Návazná data:** [Katalog polí a omezení](migrace-zaklad-schema-0001-0005.md#revize-0001) a [konkrétní neprovedená očekávání](migrace-zaklad-schema-0001-0005.md#migrace-zaklad-priklady). Ověření je source-only, bez SQL/DB/app běhu.

<a id="symbol-b4d16e972e5fc7f1"></a>

## 0001 · `downgrade`

ID `SYMBOL-b4d16e972e5fc7f1`. Zdroj `backend/migrations/versions/0001_initial_schema.py`, řádky 249–257, SHA256 `bbd0fca29d7fcd4616bd95aac75cc1fcf98d73e2363c5ab838d449db872f313e`.

```python
def downgrade() -> None:
```

**Účel:** Odstranit sedm kořenových tabulek při návratu z revize 0001 do base.

**Vstupy a předpoklady:** Bez explicitních parametrů; vázaný Alembic kontext a stav po vrácení navazujících revizí, se sedmi očekávanými tabulkami.

**Výstup:** Při úspěchu None; tabulky audit_logs,meal_events,meal_aliases,meals,meal_categories,refresh_tokens a users přestanou existovat. Nevrací archiv nebo zachráněné řádky.

**Postup a větve:** Sedm op.drop_table v opačném pořadí FK závislostí: audit_logs→meal_events→meal_aliases→meals→meal_categories→refresh_tokens→users. Nevolá samostatný drop_index a nemá export před mazáním.

**Účinky při skutečném vyvolání:** Skutečně provedené odstranění tabulek odstraňuje jejich obsah; nejde o měkké smazání účtu, obnovu zálohy ani bezpečnou reverzi všech uživatelských akcí.

**Chyby a omezení:** Chybějící tabulka, oprávnění nebo dosud přítomná další FK závislost mohou selhat. Bez guardu, catch, zálohy, kopií nebo lokálního rollbacku. Pořadí uvnitř 0001 nenahrazuje nejprve downgrade pozdějších revizí.

**Volající a souvislosti:** Alembic downgrade přes 0001 směrem k base při výslovně zvoleném návratu. Současný startup volá upgrade(head), nikoli tuto destruktivní návratovou cestu.

**Čas a souběh:** Synchronní DDL bez vlastního zámku, čekání nebo časové politiky. Transakční kontext dodává Alembic env; tato funkce nezajišťuje izolaci proti běžnému provozu ani koordinaci zálohy.

**Parametry:** Žádné explicitní Python parametry. U nepopsaných signatur 0003–0005 není doplněna vymyšlená návratová anotace; implicitní None je vysvětlením úspěšného dokončení těla.

**Návazná data:** [Katalog polí a omezení](migrace-zaklad-schema-0001-0005.md#revize-0001) a [konkrétní neprovedená očekávání](migrace-zaklad-schema-0001-0005.md#migrace-zaklad-priklady). Ověření je source-only, bez SQL/DB/app běhu.

<a id="symbol-1441da95bcc68096"></a>

## 0002 · `upgrade`

ID `SYMBOL-1441da95bcc68096`. Zdroj `backend/migrations/versions/0002_glucose_insulin_tables.py`, řádky 23–100, SHA256 `270ab8707b2c0f45cd035c126f549dc79d6574ea78b4956da563ac7d716093bc`.

```python
def upgrade() -> None:
```

**Účel:** Přidat oddělené tabulky glykémií a inzulinových dávek navázané na účty.

**Vstupy a předpoklady:** Bez explicitních parametrů; Alembic kontext po 0001 s users a možností vytvořit glucose_readings a insulin_doses.

**Výstup:** None při úspěchu; dvě tabulky s 25 sloupci, 6 indexy, 2 PK, 2 UNIQUE, 2 FK a 3 CHECK. Nevytvoří měření, dávku, IOB ani připojení senzoru.

**Postup a větve:** Nejprve vytvoří glucose_readings s 12 sloupci a CHECK value 0.5–40.0 mmol/L a třemi indexy; potom insulin_doses s 13 sloupci, CHECK amount 0.1–300 U a note≤1000 a třemi indexy. Obě mají UNIQUE(user_id,idempotency_key) a FK CASCADE.

**Účinky při skutečném vyvolání:** Při vyvolání přidá DDL. Neprovádí deduplikační upsert, konverzi mg/dL, aktualizaci historie nebo algoritmus dávkování. Příznak is_deleted je pouze úložiště markeru; filtr a idempotentní HTTP chování patří aplikačním vrstvám.

**Chyby a omezení:** Obě nové tabulky obsahují NOT NULL pole bez explicitního serverového defaultu. Starý komentář všechny nové sloupce nullable/default nelze přepsat do návodu jako skutečný katalog. CHECK je hranice DB, nikoli osobní léčebné rozmezí. Bez existence guardů nebo catch.

**Volající a souvislosti:** Alembic při přechodu 0001→0002 a dále k `head`; startup executor je nepřímý současný caller. Konkrétní příjem měření/dávek po migraci používá jiné modely a služby.

**Čas a souběh:** Synchronní vytvoření, nikoli průběžný import dat; nemá vlastní retry, mutex nebo commit. timestamp má timezone=True a je odlišný od serverového created_at; migrace sama nevybírá lokální den nebo profilovou zónu.

**Parametry:** Žádné explicitní Python parametry. U nepopsaných signatur 0003–0005 není doplněna vymyšlená návratová anotace; implicitní None je vysvětlením úspěšného dokončení těla.

**Návazná data:** [Katalog polí a omezení](migrace-zaklad-schema-0001-0005.md#revize-0002) a [konkrétní neprovedená očekávání](migrace-zaklad-schema-0001-0005.md#migrace-zaklad-priklady). Ověření je source-only, bez SQL/DB/app běhu.

<a id="symbol-58b7377c5f5f5b29"></a>

## 0002 · `downgrade`

ID `SYMBOL-58b7377c5f5f5b29`. Zdroj `backend/migrations/versions/0002_glucose_insulin_tables.py`, řádky 103–105, SHA256 `270ab8707b2c0f45cd035c126f549dc79d6574ea78b4956da563ac7d716093bc`.

```python
def downgrade() -> None:
```

**Účel:** Odstranit tabulky dávek a glykémií při návratu z 0002 na 0001.

**Vstupy a předpoklady:** Bez explicitních parametrů; očekává vázaný Alembic kontext a nejprve vrácené pozdější revize.

**Výstup:** None při úspěchu; insulin_doses a glucose_readings jsou odstraněné včetně obsažených záznamů, nevrací soubor historie.

**Postup a větve:** Nejdříve op.drop_table(insulin_doses), potom op.drop_table(glucose_readings). Není zde delete vybraného účtu ani návrat jen nově přidaných řádků.

**Účinky při skutečném vyvolání:** Fyzicky odstraní obě úložiště, pokud je DDL vykonáno. Měkké mazání is_deleted a aplikační export tuto operaci nenahrazují.

**Chyby a omezení:** Historické no data in production yet není důkaz dnešní prázdnosti. Není záloha, guard, catch nebo kompenzační znovunaplnění; další FK a chybějící tabulka mohou vyhodit.

**Volající a souvislosti:** Alembic při výslovném downgrade z 0002 směrem na 0001, nikoli automatický aktuální startup upgrade.

**Čas a souběh:** Dvě synchronní DDL operace bez vlastního zámku a časového limitu. Výsledek případné chyby/rollbacku závisí na vnějším Alembic/DB kontextu, nikoli na vlastní rollback logice této funkce.

**Parametry:** Žádné explicitní Python parametry. U nepopsaných signatur 0003–0005 není doplněna vymyšlená návratová anotace; implicitní None je vysvětlením úspěšného dokončení těla.

**Návazná data:** [Katalog polí a omezení](migrace-zaklad-schema-0001-0005.md#revize-0002) a [konkrétní neprovedená očekávání](migrace-zaklad-schema-0001-0005.md#migrace-zaklad-priklady). Ověření je source-only, bez SQL/DB/app běhu.

<a id="symbol-fe6d4ab0499d9ba7"></a>

## 0003 · `upgrade`

ID `SYMBOL-fe6d4ab0499d9ba7`. Zdroj `backend/migrations/versions/0003_password_reset_tokens.py`, řádky 15–27, SHA256 `7c9a3feeb869e20664f9a0bea18ff3da3a4fa9d62cc8cb76926c9cd574fc3c95`.

```python
def upgrade():
```

**Účel:** Přidat úložiště jednorázových požadavků na obnovu hesla.

**Vstupy a předpoklady:** Nemá explicitní parametry; používá vázaný Alembic kontext po 0002 a existující users.

**Výstup:** Při úspěchu implicitně None; password_reset_tokens se 6 sloupci, 1 PK, 1 FK CASCADE, 1 jedinečností tokenu a 1 explicitním neunikátním tokenovým indexem.

**Postup a větve:** op.create_table vytvoří id,user_id,token,expires_at,used,created_at. token má Column(unique=True), used server_default false, created_at sa.text(now()). Potom přidá ix_password_reset_tokens_token.

**Účinky při skutečném vyvolání:** Při skutečném vyvolání mění DDL. Nevygeneruje token, neověří jeho expiraci, nepřepíše heslo, nezneplatní refresh session a neodešle e-mail.

**Chyby a omezení:** Bez IF NOT EXISTS, vlastního catch, retry nebo explicitního cleanupu prošlých tokenů. Délka a UNIQUE nevynucují kryptografickou kvalitu nebo jednorázové atomické uplatnění; expires_at nemá CHECK vůči now().

**Volající a souvislosti:** Alembic z 0002 přes 0003 při upgrade vybrané revize/head. Aplikační obnova hesla po vytvoření tabulky má vlastní runtime kontrakt, není voláním této migrace při každém požadavku.

**Čas a souběh:** Synchronní DDL bez vlastního zámku nebo lokálního commitu. expires_at a created_at jsou timezone-aware SQL sloupce; pouze created_at má serverový default. Lhůtu tokenu tato migrace neurčuje.

**Parametry:** Žádné explicitní Python parametry. U nepopsaných signatur 0003–0005 není doplněna vymyšlená návratová anotace; implicitní None je vysvětlením úspěšného dokončení těla.

**Návazná data:** [Katalog polí a omezení](migrace-zaklad-schema-0001-0005.md#revize-0003) a [konkrétní neprovedená očekávání](migrace-zaklad-schema-0001-0005.md#migrace-zaklad-priklady). Ověření je source-only, bez SQL/DB/app běhu.

<a id="symbol-136367e2309f4b75"></a>

## 0003 · `downgrade`

ID `SYMBOL-136367e2309f4b75`. Zdroj `backend/migrations/versions/0003_password_reset_tokens.py`, řádky 29–31, SHA256 `7c9a3feeb869e20664f9a0bea18ff3da3a4fa9d62cc8cb76926c9cd574fc3c95`.

```python
def downgrade():
```

**Účel:** Odstranit explicitní tokenový index a tabulku obnovy hesla při návratu na 0002.

**Vstupy a předpoklady:** Bez explicitních parametrů; očekává existující ix_password_reset_tokens_token a password_reset_tokens po vrácení pozdějších závislostí.

**Výstup:** Implicitně None při úspěchu; přestane existovat index i tabulka, nevrací seznam zneplatněných tokenů.

**Postup a větve:** Nejprve op.drop_index(ix_password_reset_tokens_token), potom op.drop_table(password_reset_tokens). Jedinečnost tokenu je součástí odstraněné tabulky, ne druhý explicitní drop_index v těle.

**Účinky při skutečném vyvolání:** Při vykonání odstraní uložené záznamy obnovy; nemění hashed_password v users a není standardním resetem hesla uživatele.

**Chyby a omezení:** Bez IF EXISTS nebo catch; selhání prvního kroku zastaví další Python krok. Žádný export, datová obnova nebo vlastní kompenzace.

**Volající a souvislosti:** Alembic při zvoleném downgrade přes 0003 na 0002; současný automatický startup upgrade ji nevolá.

**Čas a souběh:** Synchronní DDL, transakce je vnější. Nevyčkává na dokončení rozpracovaných obnov hesla a nevlastní samostatný provozní zámek.

**Parametry:** Žádné explicitní Python parametry. U nepopsaných signatur 0003–0005 není doplněna vymyšlená návratová anotace; implicitní None je vysvětlením úspěšného dokončení těla.

**Návazná data:** [Katalog polí a omezení](migrace-zaklad-schema-0001-0005.md#revize-0003) a [konkrétní neprovedená očekávání](migrace-zaklad-schema-0001-0005.md#migrace-zaklad-priklady). Ověření je source-only, bez SQL/DB/app běhu.

<a id="symbol-4efac608762023de"></a>

## 0004 · `upgrade`

ID `SYMBOL-4efac608762023de`. Zdroj `backend/migrations/versions/0004_garmin.py`, řádky 16–48, SHA256 `10afd4c0e6a4ad6952b1946d8cb90f78cdeb422fe50ff7d8322b2419b7536c61`.

```python
def upgrade():
```

**Účel:** Přidat účetní připojení Garmin Connect a jeho nullable souhrnná pole.

**Vstupy a předpoklady:** Bez explicitních parametrů; Alembic kontext po 0003, users a právo vytvořit garmin_connections.

**Výstup:** Implicitně None při úspěchu; 1 tabulka s 25 sloupci, 1 PK, 1 FK CASCADE a 1 unique indexem user_id. Žádný Garmin účet nebo session tím nevznikne.

**Postup a větve:** Vytvoří id,user_id,garmin_email,garmin_token_json,is_active,last_sync_at,17 volitelných souhrnných metrik a created_at/updated_at. Po tabulce přidá ix_garmin_connections_user_id unique=True; metriky nemají default ani CHECK.

**Účinky při skutečném vyvolání:** Při vyvolání vytvoří DDL úložiště. Nespojí se s Garminem, nečte heslo nebo token, nestáhne metriky a nepáruje Connect IQ widget; jde o odlišnou integraci.

**Chyby a omezení:** Textový název token_json neříká, že dnešní data jsou plaintext. Vybrané současné GarminService._encrypt_token/connect používají Fernet ciphertext; migrace sama nešifruje ani nezaručuje konfiguraci klíče. Nullable metrika není nula a jeden řádek na účet není rodinný přístup. Bez guardů/catch.

**Volající a souvislosti:** Alembic při upgrade 0003→0004 a dále; aktuální GarminConnection a konkrétní GarminService zapisovatelé jsou následní uživatelé schématu, ne důkaz aktivního spojení v konkrétní instalaci.

**Čas a souběh:** Synchronní DDL bez vlastního locku/retry/commitu. last_sync_at je samostatný nullable čas, created_at/updated_at mají insert default now(); v této migraci není automatický update trigger ani každodenní plánovač.

**Parametry:** Žádné explicitní Python parametry. U nepopsaných signatur 0003–0005 není doplněna vymyšlená návratová anotace; implicitní None je vysvětlením úspěšného dokončení těla.

**Návazná data:** [Katalog polí a omezení](migrace-zaklad-schema-0001-0005.md#revize-0004) a [konkrétní neprovedená očekávání](migrace-zaklad-schema-0001-0005.md#migrace-zaklad-priklady). Ověření je source-only, bez SQL/DB/app běhu.

<a id="symbol-4caf1e17691d92ac"></a>

## 0004 · `downgrade`

ID `SYMBOL-4caf1e17691d92ac`. Zdroj `backend/migrations/versions/0004_garmin.py`, řádky 51–53, SHA256 `10afd4c0e6a4ad6952b1946d8cb90f78cdeb422fe50ff7d8322b2419b7536c61`.

```python
def downgrade():
```

**Účel:** Odstranit jedinečný index účtu a celé úložiště Garmin Connect při návratu na 0003.

**Vstupy a předpoklady:** Bez explicitních parametrů; vázaný Alembic kontext, existující unique index/tabulka a již vrácené pozdější revize včetně sloupce 0005.

**Výstup:** Implicitně None při úspěchu; index a garmin_connections se odstraní, nevytvoří export ani revokační odpověď poskytovatele.

**Postup a větve:** op.drop_index(ix_garmin_connections_user_id), potom op.drop_table(garmin_connections). Není zde mazání jen jednoho uživatele nebo pouze nullable metrik.

**Účinky při skutečném vyvolání:** Pokud je vykonáno, odstraní místně uložené spojení a souhrnná pole všech řádků této tabulky. Nevolá externí Garmin odvolání session a není běžné tlačítko Odpojit.

**Chyby a omezení:** Bez existence guardu, catch, zachování ciphertextu nebo exportu. Nelze z označení downgrade vyvozovat zachování dat. Chybějící index může selhat ještě před drop_table.

**Volající a souvislosti:** Alembic při výslovném downgrade přes 0004 na 0003; běžná služba disconnect mění is_active/token a je odlišná od této migrace.

**Čas a souběh:** Synchronní dvě DDL operace bez koordinace běžící synchronizace. Vnější Alembic/DB kontext určuje transakci, funkce nemá vlastní wait nebo kompenzační rollback.

**Parametry:** Žádné explicitní Python parametry. U nepopsaných signatur 0003–0005 není doplněna vymyšlená návratová anotace; implicitní None je vysvětlením úspěšného dokončení těla.

**Návazná data:** [Katalog polí a omezení](migrace-zaklad-schema-0001-0005.md#revize-0004) a [konkrétní neprovedená očekávání](migrace-zaklad-schema-0001-0005.md#migrace-zaklad-priklady). Ověření je source-only, bez SQL/DB/app běhu.

<a id="symbol-399f66e6c8c3e9c2"></a>

## 0005 · `upgrade`

ID `SYMBOL-399f66e6c8c3e9c2`. Zdroj `backend/migrations/versions/0005_garmin_rate_limit.py`, řádky 16–20, SHA256 `7a07dd157c380fa6628bb1960a11f38af95020f7ee71d7e42c5f4bdbd0af85f1`.

```python
def upgrade():
```

**Účel:** Přidat místo pro čas ukončení omezení požadavků Garmin Connect.

**Vstupy a předpoklady:** Bez explicitních parametrů; vázaný Alembic kontext po 0004 a existující garmin_connections bez tohoto sloupce.

**Výstup:** Implicitně None při úspěchu; přibude jeden nullable DateTime(timezone=True) sloupec rate_limited_until bez serverového defaultu, indexu nebo CHECK.

**Postup a větve:** Jediné op.add_column(garmin_connections,Column(rate_limited_until,DateTime(timezone=True),nullable=True)); není UPDATE, vytvoření spojení nebo naplnění deadline.

**Účinky při skutečném vyvolání:** Při vykonání změní strukturu existující tabulky. Nezavolá Garmin API, nevyvolá čekání 24 hodin ani neplánuje automatické opakování.

**Chyby a omezení:** Bez guardu na existenci sloupce/tabulky, vlastního catch nebo opravy neodpovídajícího schématu. Default hodin 24 je teprve parametr současné _set_rate_limit, nikoli DDL. Nullable deadline není ověřené připojení a minulý deadline se v getteru nezmění automaticky na null.

**Volající a souvislosti:** Alembic při upgrade 0004→0005. Aktuální GarminService._set_rate_limit ukládá UTCnow+hours a commit při existujícím řádku, _check_rate_limit/get_rate_limit_until čtou now<deadline; _clear_rate_limit nastaví None bez vlastního commitu.

**Čas a souběh:** DDL je synchronní a nemá vlastní zámek nebo retry. Runtime kontrola je přísně now<deadline, rovnost již není aktivním omezením; nejde o změřený běh. Hodiny a timezone politika patří službě a jejím callerům.

**Parametry:** Žádné explicitní Python parametry. U nepopsaných signatur 0003–0005 není doplněna vymyšlená návratová anotace; implicitní None je vysvětlením úspěšného dokončení těla.

**Návazná data:** [Katalog polí a omezení](migrace-zaklad-schema-0001-0005.md#revize-0005) a [konkrétní neprovedená očekávání](migrace-zaklad-schema-0001-0005.md#migrace-zaklad-priklady). Ověření je source-only, bez SQL/DB/app běhu.

<a id="symbol-54bac3a049c9ab7d"></a>

## 0005 · `downgrade`

ID `SYMBOL-54bac3a049c9ab7d`. Zdroj `backend/migrations/versions/0005_garmin_rate_limit.py`, řádky 23–24, SHA256 `7a07dd157c380fa6628bb1960a11f38af95020f7ee71d7e42c5f4bdbd0af85f1`.

```python
def downgrade():
```

**Účel:** Odstranit pouze sloupec rate_limited_until při návratu na 0004.

**Vstupy a předpoklady:** Bez explicitních parametrů; vázaný Alembic kontext a přítomný sloupec rate_limited_until v garmin_connections.

**Výstup:** Implicitně None při úspěchu; zůstane tabulka připojení bez deadline, nevrátí původní hodnoty.

**Postup a větve:** Jediné op.drop_column(garmin_connections,rate_limited_until), žádný drop celé tabulky nebo explicitního indexu.

**Účinky při skutečném vyvolání:** Při skutečném vykonání odstraní uložené deadline hodnoty, neodvolá účet Garmin a nemění garmin_token_json.

**Chyby a omezení:** Bez IF EXISTS, catch nebo náhrady ztracených deadline. Současný ORM/služba očekávají tento sloupec, proto návrat schématu bez odpovídající kompatibility kódu není doložený funkční provoz.

**Volající a souvislosti:** Alembic při výslovném downgrade 0005→0004; běžné zrušení cooldownu je _clear_rate_limit s hodnotou None a je odlišná operace.

**Čas a souběh:** Synchronní odstranění schématu bez čekání na aktivní API/scheduler. Vnější Alembic/DB kontext řídí transakční chování; funkce nezachovává časovou historii pro opětovný upgrade.

**Parametry:** Žádné explicitní Python parametry. U nepopsaných signatur 0003–0005 není doplněna vymyšlená návratová anotace; implicitní None je vysvětlením úspěšného dokončení těla.

**Návazná data:** [Katalog polí a omezení](migrace-zaklad-schema-0001-0005.md#revize-0005) a [konkrétní neprovedená očekávání](migrace-zaklad-schema-0001-0005.md#migrace-zaklad-priklady). Ověření je source-only, bez SQL/DB/app běhu.
