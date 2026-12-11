# Migrace 0036–0040: historie měření, průtok pera, spojení a diagnostika



[Technická příručka](README.md) · [Úplná reference a deset funkcí](../reference/backend/migrace-zdravi-prutok-dexcom-logovani-0036-0040.md) · [Současné modely](../reference/backend/modely.md) · [ISF](../reference/backend/isf.md) · [Start serveru](start-serveru.md)



Tato kapitola vysvětluje původ konkrétních databázových struktur a datového úklidu. Popisuje, co by doslovná těla migrací provedla v odpovídajícím migračním kontextu. Jejich SQL, databáze, backend ani testy zde neběžely; skutečný nasazený stav ani zdravotní správnost z tohoto popisu neplynou.



## Pořadí a společná smlouva



Alembic řetězec je `0035` → `0036` → `0037` → `0038` → `0039` → `0040`. Každý z pěti modulů má `upgrade() -> None` a `downgrade() -> None` bez formálních parametrů; vstupem je okolní Alembic `op` kontext, existující schéma a případně jeho data. Funkce nevracejí seznam změn nebo počty ovlivněných řádků. Konstanty revize, předchůdce a prázdné větvení/závislosti jsou vlastností modulu, nikoli další spustitelné funkce.



Pořadí volání je synchronní. Vlastní funkce nemají existence guardy, vlastní catch/retry, zámek ani explicitní transakční blok. Odpovědnost za vnější transakci, oprávnění a zpracování chyb patří migračnímu prostředí; source-only čtení nepotvrzuje rollback konkrétního živého běhu nebo atomické dokončení všech kroků. [Reference](../reference/backend/migrace-zdravi-prutok-dexcom-logovani-0036-0040.md) rozepisuje všech 43 sloupcových deklarací, vazby, indexy a každý návratový krok.



## 0036: z profilové cache do historie měření



Vzniknou `hba1c_readings` a `weight_readings`, každá s devíti sloupci. Vlastník je povinný odkaz na uživatele s kaskádovým mazáním. Unikátní dvojice uživatel/idempotency klíč brání duplicitě daného klíče, nikoli libovolným opakovaným hodnotám; časový index je uživatel/čas měření. Příznak `is_deleted` má serverový default false, ale samotná migrace žádné pozdější soft-delete API nespouští.



Po vytvoření obou tabulek následují dva `INSERT ... SELECT`. Nenulové profilové HbA1c se přenese s časem `COALESCE(lab_hba1c_date::timestamptz,created_at)` a klíčem vzniklým z prefixu `seed-hba1c-` a `user_id`. Nenulová váha se přenese s profilovým `updated_at` a prefixem `seed-weight-`. To jsou pravidla výběru historické cache, nikoli nová klinická měření. Časový cast ani schema deklarace nejsou důkazem skutečně použité zóny konkrétní databáze; data a její nastavení se nečetly.



`ON CONFLICT(user_id,idempotency_key) DO NOTHING` řeší daný konflikt při seed vložení. Nečiní opakovaně spustitelným celé `create_table`/`create_index`, nefiltruje out-of-range hodnoty a nepohlcuje nesplněné `CHECK`, `NOT NULL`, FK nebo provozní chyby. Projektové rozsahy ve schématu jsou v referenci popsané jako DB omezení, bez nového odborného schválení. `created_at` a `updated_at` mají serverový default, ale žádný zdejší automatický hook při každé pozdější aktualizaci.



Downgrade odstraní nejdřív váhový index/tabulku a potom HbA1c index/tabulku. Obsah neexportuje ani nepřevádí zpět do `user_profiles`. Současná uživatelská historie HbA1c a váhy má vlastní již přijaté API, mobilní a modelové významy; vznik tabulek sám nedokládá jejich běh, synchronizaci nebo úplnost.



## 0037: marker průtoku není nový filtr výpočtu



Jediná změna je `insulin_doses.is_prime`, typ `Boolean`, `nullable=False`, serverový default `false`. Migrace neodvozuje skutečný účel historické dávky a nedělá selekci podle množství či uživatele. Komentář o následném re-push a vyloučení z reportů/TDD/IOB není algoritmus v tomto těle. Přijaté aplikační výběry a ISF pravidla zůstávají jejich vlastními zdroji; novou tabulkovou deklarací se neobnovují.



Downgrade pouze odstraní sloupec. Nevrací marker do telefonu, nemění hodnotu dávky a nevytváří audit dřívějších průtoků.



## 0038: úložiště připojení Dexcom



Tabulka `dexcom_connections` má devět sloupců, FK na uživatele a unikátní index na `user_id`. `enc_username` a `enc_password` jsou povinné `Text` sloupce; jejich název a historický komentář neprovádějí šifrování. Vlastní migrace neobsahuje volání Fernet, přihlášení k poskytovateli ani stahování glykemie. `region` má default `ous`, `is_active` default `true`, zatímco `last_sync_at` smí být `NULL`. Žádný z těchto defaultů nepotvrzuje platnost účtu nebo čerstvý CGM bod.



Downgrade odstraní index a tabulku. Není to providerové odpojení, změna přihlašovacích údajů nebo rušení serverového polleru. Současný model spojení a navazující služba mají vlastní již přijaté významy; tato kapitola pouze určuje schémový původ.



## 0039: vazby a tabulky diagnostiky



Dávka získá nullable `bolus_suggestion_id`, FK na návrh s `ON DELETE SET NULL` a neunikátní index. Mazání odkazovaného návrhu podle deklarace ponechá dávku s hodnotou `NULL` v poli `bolus_suggestion_id`. FK samotná není složená kontrola shodného uživatele; skutečné vlastnické kontroly zapisovačů zůstávají samostatným aplikačním tématem.



Návrh bolusu získá nullable `outcome` typu `JSONB` a nullable čas `outcome_evaluated_at`. Funkce nic nevyhodnocuje ani tyto hodnoty nedoplňuje. `user_app_settings` obsahuje pět sloupců, povinné JSONB `settings` s defaultem prázdného objektu a unique index na uživatele. To nevytváří úplnou kopii nastavení z telefonu. `app_event_log` má sedm sloupců, unique dvojici uživatel/idempotency klíč a index uživatel/čas události. Tím nevzniká automatický záznam každé akce nebo validace struktury JSON payloadu.



Návrat postupně ruší event index/tabulku, settings index/tabulku, dvě outcome pole, index dávky, FK a poslední přidané pole dávky. Bez exportu obsahu nebo rekonstrukce dat. Komentář o round-trip testu neznamená, že v tomto běhu prošel test nebo návrat skutečné DB.



## 0040: globální datové vyčištění s prázdným návratem



`upgrade` obsahuje `DELETE FROM isf_estimates` bez `WHERE`. Rozsah příkazu je celá tabulka, nikoli jen určitý uživatel, datum nebo přímo doložená kontaminace průtokem. Funkce nevrací počet řádků a předem nevytváří jejich zálohu. Žádný tento příkaz se při tvorbě dokumentace neodeslal do databáze.



`downgrade` je pouze `pass`. Smazané odhady neobnovuje a sám nevolá přepočet. Zdrojový komentář o přepočtu do 12 hodin a bezpečném fallbacku je historické tvrzení o širší aplikaci; tato migrace nedokládá dnešní plánovač, dostupnost nových dat, dokončení přepočtu ani klinickou bezpečnost výběru ISF. Současná pravidla ISF zůstávají ve vlastní [referenci](../reference/backend/isf.md).



## Co zůstává oddělené



Původní schéma se liší od jeho skutečné aplikace do databáze a od pozdějšího ORM či API. Přijaté modely a Alembic prostředí byly v této práci použity jen přes shodné source piny a uložené významy; jejich těla, testy a algoritmy se znovu neposuzovaly. Každá z deseti funkcí má samostatnou kartu, přesný source pin a konkrétní `NOT_EXECUTED` příklad. Žádný provozní, telefonní, DB nebo klinický stav se tím nepovyšuje.

