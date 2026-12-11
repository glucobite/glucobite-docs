# Migrace jídel, snímků a auditních polí bolusu 0095–0100

[Technická příručka](README.md) · [Všech 20 funkcí a schéma](../reference/backend/migrace-jidla-bolus-0095-0100.md) · [Nasazení](../provoz/nasazeni-backendu.md)

Řetězec připravuje místa pro výživu jídla, čas odkrytí čísla, označení dávky, rozpad historie a hodnotu Na pero. Migrace mění schéma; sama nevypočítává dávku, nesnímá výživu a neopravuje historii. Všech 36 polí připouští NULL; 35 nemá serverový default, pouze druh z 0100 má default jidlo.

**Druh důkazu:** celé zdroje a šest path diffů, současné modely a přesně vymezené zápisové vazby. Žádný import, migrace, DB, SQL, app, test, HTTP nebo zařízení neběžely. Historické zprávy o testech, nasazení či číselných rezervacích nejsou nové důkazy. Skutečný stav instance patří do [evidence vydání](../zmeny/vydani.md).

## Řetězec a volání

Revize navazují 0094 → 0095 → 0096 → 0097 → 0098 → 0099 → 0100 → 0101. Rozhodují revision/down_revision. Všech šest modulů má branch_labels=None a depends_on=None. Revize 0100 není současný head.

Startup čeká na DB a pod vnějším session advisory lockem volá ve vláknovém executor Alembic upgrade(head). Env registruje Base.metadata a spouští run_migrations v transaction kontextu. Migrační funkce nemají vlastní await, commit, catch, retry nebo mutex; startup nevybírá downgrade. Okolní zdroje jsou vlastní dřívější čtení se shodným currentSHA. [Start serveru](start-serveru.md) popisuje širší průchod. Transaction kontext není zkouškou skutečného rollbacku nebo doby zámků. Ani offline větev neprokazuje funkci reflektujícího helperu bez inspektovatelného bindu; SQL se zde negenerovalo.

## Změny a ztráty

| Revize | Upgrade | Downgrade a mez obnovy |
|---|---|---|
| 0095 | 13 nullable polí: 6 katalogových a 7 snímku; pak 6 pojmenovaných CHECK. | Nejdřív CHECK opačným pořadím, potom pole opačným pořadím. Ztratí makra/původy i historické snímky. Dnešní katalog není původní snímek. |
| 0096 | Nullable strop_odkryt_at bez defaultu. | Ztratí časy odkrytí. Nové NULL nedokládá, že člověk nikdy neklepl. |
| 0097 | Nullable pizza_label String(4), bez enum/CHECK. | Ztratí ano/ne. Nové NULL původní odpověď neobnoví. |
| 0098 | 18 nullable polí návrhu a protokolu. | Odstraní je opačným pořadím. Nový upgrade nebo přestavba nejsou automatická obnova identického historického kontextu. |
| 0099 | Nullable pen_dose_u a dose_step_u, oba bez defaultu. | Ztratí zobrazenou hodnotu a zálohu kroku; nevrátí pero nebo podanou dávku. |
| 0100 | Nullable String(16) druh s defaultem jidlo. | Ztratí jidlo/korekce. Nový default neví, které řádky dříve byly korekce. |

Žádný krok výslovně nemaže celé jídelní/dávkové řádky. DROP COLUMN přesto ztrácí uložené údaje. Dnešní modely tato pole mapují; samotný downgrade nedokládá použitelnost nové aplikace nad starým schématem.

## Guard ověřuje jméno

Column helper ověří has_table a hledá jméno v get_columns. Revize 0095 navíc hledá jméno CHECK v get_check_constraints; výraz neporovnává. _insp pouze získá inspector, nepotvrzuje úplnost schématu.

| Katalog | Upgrade | Downgrade |
|---|---|---|
| Tabulka chybí | Helper False, pak ADD COLUMN; tabulka se nevytvoří a operace může selhat. | Příslušné položky přeskočí. |
| Stejné jméno pole, vadný typ/default/nullability | Přeskočí bez opravy. | Může odstranit podle jména. |
| Stejné jméno CHECK, jiná podmínka | 0095 přeskočí bez porovnání výrazu. | Může odstranit podle jména. |
| Nový CHECK a nevyhovující uložená data | Může selhat; žádné opravné UPDATE zde není. | Drop není sám postup obnovy. |

Check a DDL nejsou atomický mutex vůči jinému správci. Chyby inspekce/DDL se šíří. Nullable sloupec nebo starší poznámka o PostgreSQL není záruka okamžitosti a nulového blokování.

## NULL, nula, default a pravidlo aplikace

NULL je neznámý nebo nezaznamenaný údaj; 0 je jiné známé číslo. Výživové CHECK dovolují NULL i 0, ale vyplněné portion_grams musí být >0. Default 0 se nedosazuje. Source a nutrition_source nemají DB enum. Pizza_label má DB délku 4, zatímco HTTP vstup dovoluje pouze ano/ne/None; to jsou různé vrstvy.

Druh z 0100 má při přidání deklarovaný default jidlo. Konkrétní řádky jsme nečetli. Nullable sloupec dál dovoluje NULL a nemá CHECK na jidlo/korekce. Default není detekce historických korekcí, pravidelný přepis nebo důkaz nasazení. Žádný krok tohoto řetězce neobsahuje explicitní UPDATE/backfill.

0099 nedeklaruje pro krok pera NOT NULL DEFAULT 1.0. Pen config API pole mění jen tehdy, když jej klient poslal. Vynechané pole a výslovné NULL jsou různé aplikační požadavky, nikoli trigger migrace.

## Kdy se pole skutečně plní

| Oblast | Dnešní přečtená vazba | Co migrace neprovádí |
|---|---|---|
| Výživa 0095 | MealService zapisuje katalog; MealEventService → snapshot_fields → repository vytvoří klientský snímek nebo jej přepočte z katalogu při shodě jednotek. Editace porce může snímek přeškálovat, změna jednotky použít dnešní katalog. | Nezakládá jídlo ani nedoplňuje staré NULL; nezaručuje snímek neměnný po vědomé editaci události. [Výživa a záznamy](vyziva-a-zaznamy.md). |
| Odkrytí 0096 | Router strop-odkryt volá tenant-scoped zaznamenat_odkryti_stropu. Běžné opakování vrátí již uložený čas. | Nevytváří klepnutí nebo atomickou DB pojistku prvního souběžného zápisu. [Stropy](bolus-omezeni-iob.md). |
| Označení 0097 | update_pizza_label uloží volbu a commitne; změna může spustit přestavbu protokolu. | Nevyptává se ani neklasifikuje dávku. [Připomínky](pizza-pripominky.md). |
| Rozpad 0098 | Kalkulačka ukládá ISF/cíl a vedlejší složky. rozpad_pro_protokol a nastav_rozpad plní protokol. Samostatný skript má apply/dry-run a commit/rollback. | Skript neimportuje ani nevolá; žádný rozpad sama nespočítá. [Přestavba](prestavba-historie-jidel.md). |
| Na pero 0099 | Router po výsledku provede podmíněný tenant-scoped UPDATE a zvláštní commit; chybu může zachytit a rollbacknout. Pen config uchovává nahlášený krok. | Nemění hlavní suggested_dose. Úspěch hlavního návrhu sám nedokládá perzistenci tohoto pole. Ani uložené číslo není potvrzení, že telefon kartu skutečně vykreslil. [Korekce a pero](korekce-a-pero.md). |
| Druh 0100 | Korekce_dose ukládá druh=korekce a meal_id=None; model má default jidlo. | Korekci nespočítá ani nezjistí správný historický druh z dnešní domněnky. [Router](bolus-router.md). |

## Příprava a ověření správce

Správce potřebuje skutečně zjištěnou revizi, kompatibilní schéma/aplikaci a [zálohu](../provoz/zalohy.md). [Nasazení](../provoz/nasazeni-backendu.md) nepřevádí návrat image na obnovu smazaných sloupců. Při chybě rozhoduje konkrétní stav objektů a transakce. Slepé přehrání těla nebo přepsání revize není obecná oprava.

Příklady nejsou provedením tohoto postupu, měřením výkonu nebo klinickým převzetím. Po nasazení se migrační průchod a aplikační čtení/zápis ověřují samostatně.

<a id="migrace-jidla-bolus-priklady"></a>
## 36 ručně odvozených příkladů — NEPROVEDENO

Každý řádek má NOT_EXECUTED. Syntetický katalog je předpoklad rozboru; žádný původní kód, SQL, DB nebo request nebyl kvůli němu spuštěn.

| Příklad | Revize a syntetický předpoklad | Očekávání podle zdroje |
|---|---|---|
| MEAL-MIG-EX-01 | 0095 · Aktivní syntetický migrační kontext. | Inspector objekt. Přímý return sa.inspect(op.get_bind()). |
| MEAL-MIG-EX-02 | 0095 · Syntetický katalog s existující tabulkou a shodným názvem. | True podle shody názvu. Získá inspector přes místní _insp; has_table(table) == False vrací False; jinak any(c["name"] == column for c in insp.get_columns(table)). |
| MEAL-MIG-EX-03 | 0095 · Syntetický katalog s existující tabulkou a shodným názvem. | True podle shody názvu. Získá inspector přes místní _insp; has_table(table) == False vrací False; jinak any(c.get("name") == name for c in insp.get_check_constraints(table)). |
| MEAL-MIG-EX-04 | 0095 · Kompatibilní syntetické schéma; cílová pole/CHECK chybí. | Při dokončení větve implicitní None; není to doklad commitu. V pořadí COLUMNS přidá chybějících 13 sloupců, pak v pořadí CHECKS vytvoří chybějících 6 CHECK podle jména. Nevytváří cílové tabulky. |
| MEAL-MIG-EX-05 | 0095 · Kompatibilní syntetické schéma s cílovými poli/CHECK. | Při dokončení větve implicitní None; není to doklad commitu. Nejprve reversed(CHECKS) podmíněně drop_constraint(type_=check), pak reversed(COLUMNS) podmíněně drop_column. |
| MEAL-MIG-EX-06 | 0096 · Syntetický katalog s existující tabulkou a shodným názvem. | True podle shody názvu. Získá inspector sa.inspect(op.get_bind()); has_table(table) == False vrací False; jinak any(c["name"] == column for c in insp.get_columns(table)). |
| MEAL-MIG-EX-07 | 0096 · Kompatibilní syntetické schéma; cílová pole/CHECK chybí. | Při dokončení větve implicitní None; není to doklad commitu. Při nenalezeném názvu sloupce provede jediný add_column; jinak skončí bez DDL. Nevytváří cílové tabulky. |
| MEAL-MIG-EX-08 | 0096 · Kompatibilní syntetické schéma s cílovými poli/CHECK. | Při dokončení větve implicitní None; není to doklad commitu. Je-li název sloupce přítomný, drop_column; jinak žádná změna. |
| MEAL-MIG-EX-09 | 0097 · Syntetický katalog s existující tabulkou a shodným názvem. | True podle shody názvu. Získá inspector sa.inspect(op.get_bind()); has_table(table) == False vrací False; jinak any(c["name"] == column for c in insp.get_columns(table)). |
| MEAL-MIG-EX-10 | 0097 · Kompatibilní syntetické schéma; cílová pole/CHECK chybí. | Při dokončení větve implicitní None; není to doklad commitu. Při nenalezeném názvu sloupce provede jediný add_column; jinak skončí bez DDL. Nevytváří cílové tabulky. |
| MEAL-MIG-EX-11 | 0097 · Kompatibilní syntetické schéma s cílovými poli/CHECK. | Při dokončení větve implicitní None; není to doklad commitu. Je-li název sloupce přítomný, drop_column; jinak žádná změna. |
| MEAL-MIG-EX-12 | 0098 · Syntetický katalog s existující tabulkou a shodným názvem. | True podle shody názvu. Získá inspector sa.inspect(op.get_bind()); has_table(table) == False vrací False; jinak any(c["name"] == column for c in insp.get_columns(table)). |
| MEAL-MIG-EX-13 | 0098 · Kompatibilní syntetické schéma; cílová pole/CHECK chybí. | Při dokončení větve implicitní None; není to doklad commitu. Projde _SLOUPCE v deklarovaném pořadí a každý chybějící sloupec přidá. Nevytváří cílové tabulky. |
| MEAL-MIG-EX-14 | 0098 · Kompatibilní syntetické schéma s cílovými poli/CHECK. | Při dokončení větve implicitní None; není to doklad commitu. Projde reversed(_SLOUPCE) a odstraní nalezené sloupce. |
| MEAL-MIG-EX-15 | 0099 · Syntetický katalog s existující tabulkou a shodným názvem. | True podle shody názvu. Získá inspector sa.inspect(op.get_bind()); has_table(table) == False vrací False; jinak any(c["name"] == column for c in insp.get_columns(table)). |
| MEAL-MIG-EX-16 | 0099 · Kompatibilní syntetické schéma; cílová pole/CHECK chybí. | Při dokončení větve implicitní None; není to doklad commitu. Projde _SLOUPCE v deklarovaném pořadí a každý chybějící sloupec přidá. Nevytváří cílové tabulky. |
| MEAL-MIG-EX-17 | 0099 · Kompatibilní syntetické schéma s cílovými poli/CHECK. | Při dokončení větve implicitní None; není to doklad commitu. Projde reversed(_SLOUPCE) a odstraní nalezené sloupce. |
| MEAL-MIG-EX-18 | 0100 · Syntetický katalog s existující tabulkou a shodným názvem. | True podle shody názvu. Získá inspector sa.inspect(op.get_bind()); has_table(table) == False vrací False; jinak any(c["name"] == column for c in insp.get_columns(table)). |
| MEAL-MIG-EX-19 | 0100 · Kompatibilní syntetické schéma; cílová pole/CHECK chybí. | Při dokončení větve implicitní None; není to doklad commitu. Při nenalezeném názvu sloupce provede jediný add_column; jinak skončí bez DDL. Nevytváří cílové tabulky. |
| MEAL-MIG-EX-20 | 0100 · Kompatibilní syntetické schéma s cílovými poli/CHECK. | Při dokončení větve implicitní None; není to doklad commitu. Je-li název sloupce přítomný, drop_column; jinak žádná změna. |
| MEAL-MIG-EX-21 | 0095 · Cílová tabulka v syntetickém katalogu chybí. | Helper vrátí False a upgrade přesto zkusí ADD COLUMN. Tabulku nevytvoří a může selhat; nic se zde neprovedlo. |
| MEAL-MIG-EX-22 | 0096 · Cílová tabulka v syntetickém katalogu chybí. | Helper vrátí False a upgrade přesto zkusí ADD COLUMN. Tabulku nevytvoří a může selhat; nic se zde neprovedlo. |
| MEAL-MIG-EX-23 | 0097 · Cílová tabulka v syntetickém katalogu chybí. | Helper vrátí False a upgrade přesto zkusí ADD COLUMN. Tabulku nevytvoří a může selhat; nic se zde neprovedlo. |
| MEAL-MIG-EX-24 | 0098 · Cílová tabulka v syntetickém katalogu chybí. | Helper vrátí False a upgrade přesto zkusí ADD COLUMN. Tabulku nevytvoří a může selhat; nic se zde neprovedlo. |
| MEAL-MIG-EX-25 | 0099 · Cílová tabulka v syntetickém katalogu chybí. | Helper vrátí False a upgrade přesto zkusí ADD COLUMN. Tabulku nevytvoří a může selhat; nic se zde neprovedlo. |
| MEAL-MIG-EX-26 | 0100 · Cílová tabulka v syntetickém katalogu chybí. | Helper vrátí False a upgrade přesto zkusí ADD COLUMN. Tabulku nevytvoří a může selhat; nic se zde neprovedlo. |
| MEAL-MIG-EX-27 | 0095 · CHECK stejného jména má jiný výraz. | Název stačí pro skip; výraz se neporovná ani neopraví. |
| MEAL-MIG-EX-28 | 0095 · Existující kcal má záporná data a CHECK chybí. | Sloupec se přeskočí; vytvoření kcal>=0 CHECK může selhat na uložených datech. Migrace je neopravuje. |
| MEAL-MIG-EX-29 | 0095 · Jeden údaj je NULL a jiný je známých 0 g. | Migrace nesnímuje ani nenahrazuje NULL nulou. CHECK dovoluje NULL i 0 s rozdílným významem. |
| MEAL-MIG-EX-30 | 0096 · strop_odkryt_at je NULL. | Neodliší se nekliknutí, starý klient nebo nezapsaná informace. Pole nevytvoří datum. |
| MEAL-MIG-EX-31 | 0097 · Jiný jednoznakový text než ano/ne. | DDL nemá enum/CHECK na ano/ne. API Literal je oddělená validace; vložení se nezkoušelo. |
| MEAL-MIG-EX-32 | 0098 · Starý protokol nemá rozpad. | Nové sloupce rozpad nevypočtou. Migrace neimportuje ani nevolá skript přestavby. |
| MEAL-MIG-EX-33 | 0099 · Mobil krok pera nenahlásil. | Po novém přidání pole nebo u nového řádku bez nahlášeného kroku může být dose_step_u NULL bez defaultu; nevymýšlí se 1 U. Při pozdějším upsert vynechané pole dříve uložený krok zachová, není to příkaz nastavit NULL. Pole nemění suggested_dose ani neukládá podanou dávku. |
| MEAL-MIG-EX-34 | 0100 · Insert výslovně uvádí druh=NULL. | Nullable deklarace NULL připouští; server_default není zákaz NULL ani enum. Insert se neprovedl. |
| MEAL-MIG-EX-35 | 0100 · Před drop je druh=korekce; pak se pole znovu přidá. | Klasifikace se ztrácí. Default jidlo nemá historii původních korekcí a neobnoví ji. |
| MEAL-MIG-EX-36 | 0095 · Snímek vznikl před pozdější opravou katalogu. | Drop snímek smaže. Dnešní katalog a přepočet nejsou obnovou původního historického tvrzení. |
