# Migrace parametrů a odhadů IOB 0101–0102

[Technická příručka](README.md) · [Šest funkcí a celé schéma](../reference/backend/migrace-iob-0101-0102.md) · [Parametry IOB](iob-parametry.md) · [Odhad nanečisto](iob-nabeh.md)

Tento řetězec rozlišuje tři věci: šablonu pro nové účty, skutečné nastavení jednotlivého účtu s historií a oddělené informativní odhady vrcholu účinku. DIA je modelová doba působení a peak modelový čas vrcholu, oba v minutách. Uložený odhad není automaticky použité nastavení a tabulka parametrů není samotný výpočet IOB. Uživatelské ovládání popisuje [nastavení IOB](../uzivatel/nastaveni-iob.md), rovnici a její meze [medicínská kapitola](../medicina/iob.md).

**Důkaz a platnost:** jde o staticky přečtený současný kód, přesné tematické diffy a uvedené modelové/zápisové vazby. Žádná migrace, SQL, DB, import aplikace, test, HTTP nebo zařízení zde neběžely. Přítomná revision není doklad aplikování nebo nasazení. Skutečné doklady vydání jsou ve [společné evidenci](../zmeny/vydani.md).

## Co vytvářejí obě revize

| Revize | Úložiště a účinek | Co samo neprovádí |
|---|---|---|
| 0101 | iob_parameter_sets: 9 polí, UNIQUE verze/subtyp; user_iob_settings: 10 polí, FK uživatele/aktéra a index. Kromě schématu skutečně obsahuje seed INSERT SELECT. | Nevolá kalkulačku, nezapisuje timeline a nemění již přítomné páry pomocí UPDATE. |
| 0102 | iob_nabeh_odhady: 21 polí, FK a index pro historii informativních odhadů. | Nevypočítá ani nevloží odhad, nespustí skript a nezmění user_iob_settings. |

V řetězci jde o 0100 → 0101 → 0102 → 0103; 0102 není dnešní head. Rozhodují revision/down_revision. Modely jsou registrované přes models.__init__. Startup po dostupnosti DB žádá Alembic upgrade head v executor pod vnějším session advisory lockem. Env přes do_run_migrations nebo offline větev volá alembic.context.run_migrations v transakčním obalu. Každá zdejší funkce je synchronní, bez vlastního await, commitu, catch, retry nebo zámku. Samotné guardy nejsou atomická rezervace názvu; ani offline větev neprokazuje, že reflexe funguje bez inspektovatelného bindu.

## Seed 0101: šablona a zachování dosavadních konstant

Migrace má pevné vlastní kopie hodnot, neimportuje budoucí aplikační modul. Každý pár je DIA / peak v minutách. Označení Loop a schvalovací poznámka jsou doslovné údaje zdrojových konstant, nikoli nové klinické doporučení nebo právní posouzení.

| Subtyp | Šablona v1 pro seed | Zachovávající seed DNESNI |
|---|---|---|
| fiasp | 360 / 55 | 240 / 55 |
| novorapid | 360 / 75 | 300 / 75 |
| humalog | 360 / 75 | 270 / 65 |
| apidra | 360 / 75 | 255 / 60 |
| lyumjev | 360 / 55 | 240 / 50 |
| other | 360 / 75 | 300 / 75 |

Nejdříve se podle přítomnosti jména připraví dvě tabulky; user index vzniká jen uvnitř větve vytvoření user tabulky. Potom se vždy provede šest šablonových a šest uživatelských parametrizovaných statementů. Tyto statementy se volají i tehdy, když obě tabulky existují.

Šablonový NOT EXISTS se ptá na dvojici version=1/subtyp; již uloženou jinou hodnotu neopravuje. Uživatelský INSERT SELECT čte všechny users bez filtru aktivní/admin a doplní podtyp jen tam, kde není **žádný** řádek user/subtyp. Existující odvolaný řádek proto také zabrání novému seed řádku. Počet skutečně vložených řádků závisí na obsahu a nebyl zjišťován. Šablona má UNIQUE páru, ale user historie nemá UNIQUE právě jednoho aktivního řádku. Samotný NOT EXISTS neřeší souběžné správce.

Zdroj uživatelského seedu je migrace, note pevná poznámka a created_at DB now(). Šablona dostává valid_from=now() a created_at serverovým defaultem now(). Jsou to časy zápisu parametrů, nikoli původních dávek. Podmínku používat nejstarší hodnotu i zpětně realizuje teprve služba. Zachování předchozích konstant neprokazuje skutečné individuální parametry každého historického dne.

Aktuální SQL text přetypovává bindy s/d/p/note/by explicitním CAST. Je to poslední doložená zdrojová oprava pozdější než původní zavedení 0101. Starší verze bez CAST zůstává jen v pracovní časové ose; žádný její postup se zde nepředkládá k použití. Nejde o tvrzení, že tato dokumentace opravu aplikovala na konkrétní databázi.

## NULL, defaulty a schémové meze

Tři id jsou Integer primary_key=True; jejich not-null vyplývá z PK. Migrace nemají explicitní argument autoincrement ani server_default pro id. Konkrétní sequence/identity mechanismus se zde nezkoušel a není vydáván za explicitní deklaraci.

created_at má ve všech třech tabulkách server_default now(). V 0102 mají n_korekci a n_dni server_default 0. Současný ORM u těchto dvou počtů deklaruje Python default=0, což je jiná vrstva; není to důkaz, že serverový default schází ve skutečné DB. Nulový počet není známý vrchol. Chybějící fit/interval/navrh_min mají NULL, nikoli automatické nuly. Detail a křivka jsou JSON bez databázové kontroly struktury.

Migrace nevytvářejí CHECK meze DIA/peak, povolených stavů/zdrojů, nezáporných počtů ani konzistence intervalu. Tyto případné podmínky musí být odlišeny od validace aplikace. FK user_id maže příslušné řádky po odstranění účtu; changed_by_user_id má SET NULL. Z toho se neodvozuje skutečné provedení výmazu nebo chování dalších služeb.

## Dnešní skuteční čtenáři a zapisovače

| Cesta | Současná role | Hranice vůči migraci |
|---|---|---|
| Registrace běžného i studijního účtu | zkopiruj_sablonu vezme nejvyšší verzi šablony a přidá šest vlastních řádků; commit dělá AuthService ve stejné transakci jako účet. | Migrace je nevolá a pro existující users používá jinou pevnou zachovávající tabulku. |
| Efektivní parametry | Historie je řazená created_at/id. Aktuálně se vybere poslední neodvolaný řádek; k času t platí created_at<=t a revoked_at>t nebo NULL. Před prvním řádkem může platit nejstarší i zpětně. | Schéma samo aktivitu ani výběr podle času nerealizuje. Při chybějícím podtypu existuje náhradní šablona; to není náhrada chybějící tabulky po drop. |
| Změna nastavení | uloz_nastaveni validuje, odvolá staré aktivní řádky a přidá nové se stejným okamžikem; router commitne a při změně objedná přepočet okna. | Tato validace a audit nejsou CHECK ani automatický trigger migrace. |
| Šablona | nejnovejsi_sablona volí max(version), doplňuje chybějící subtypy z konstanty v1; prázdné výsledky mají náhradní v1. | Přečtený výběr nefiltruje valid_from, přestože pole existuje. |
| Odhad nanečisto | Samostatný skript připraví výsledek a jen při apply přidá IobNabehOdhad; prázdný seznam nic nepřidá. Volající řídí commit/rollback. | upgrade 0102 nevypočítává fit/bootstrap a tento skript neimportuje ani nespouští. |
| Čtecí API odhadu | Řadí created_at/id sestupně, vezme nejvýš 60 řádků a až potom první řádek každého subtypu. Při zachycené query chybě po úspěšném rollback vrací dostupne=False. | Není zaručeno neomezené pokrytí každého subtypu ani úspěch rollbacku. Čtení odhadu nenabízí automatické přijetí parametru. |

Širší pravidla popisují [časová platnost parametrů](iob-parametry.md), [timeline](iob-timeline.md), [nanečisto odhad](iob-nabeh.md) a [API](../api/iob.md). Tato kapitola je neduplikuje jako nový klinický algoritmus.

## Guardy, downgrade a postup správce

_has_table ověřuje jen jméno. U 0101 existující tabulka nevede k opravě sloupců, UNIQUE nebo indexu; seed se přesto zkusí a může selhat na nekompatibilním schématu. U 0102 přítomná tabulka způsobí okamžitý return včetně přeskočení indexu. Zjištění existence není kontrola kompatibility.

Downgrade 0102 při přítomnosti tabulky zkusí drop index a potom celou tabulku odhadů. Downgrade 0101 nejdříve user index a user tabulku a potom šablony. Přítomná tabulka s chybějícím named indexem může vyvolat chybu před drop_table. Těla nemají vlastní catch nebo kompenzaci. Mohou být ztraceny osobní změny parametrů, historické časy i odhady; nový seed nevytvoří jejich původní obsah.

Správce musí odlišit skutečně zjištěnou revizi, kompatibilitu aplikace a schématu, stav objektů a transakce a použitelnost [zálohy](../provoz/zalohy.md). [Nasazení backendu](../provoz/nasazeni-backendu.md) není samo obnova sloupců či řádků po drop. Běžný startup žádá upgrade head, ne automatický downgrade. V této dokumentační práci se žádný takový zásah neprováděl.

<a id="migrace-iob-priklady"></a>
## Ručně odvozené příklady — NEPROVEDENO

Každý řádek má stav NOT_EXECUTED. Účty, hodnoty a katalogy jsou syntetické předpoklady, bez spuštění SQL, výpočtu nebo požadavku aplikace.

| Příklad | Revize a předpoklad | Očekávání podle zdroje |
|---|---|---|
| IOB-MIG-EX-01 | 0101 · Syntetický katalog hlásí hledané jméno přítomné. | Vrátí True podle has_table; neověří sloupce ani indexy. |
| IOB-MIG-EX-02 | 0101 · Syntetický katalog jméno neobsahuje. | Vrátí False; nerezervuje jméno pro následné DDL. |
| IOB-MIG-EX-03 | 0101 · Není platný bind nebo inspekce vyvolá chybu. | Chyba se propaguje, není převedena na False. |
| IOB-MIG-EX-04 | 0102 · Syntetický katalog hlásí hledané jméno přítomné. | Vrátí True podle has_table; neověří sloupce ani indexy. |
| IOB-MIG-EX-05 | 0102 · Syntetický katalog jméno neobsahuje. | Vrátí False; nerezervuje jméno pro následné DDL. |
| IOB-MIG-EX-06 | 0102 · Není platný bind nebo inspekce vyvolá chybu. | Chyba se propaguje, není převedena na False. |
| IOB-MIG-EX-07 | 0101 · Obě tabulky chybí; dva syntetické účty, žádná historie. | Při úspěšném průchodu deklaruje obě tabulky a index. Šest šablonových a šest uživatelských statementů může vložit 6 šablonových a 12 uživatelských řádků. Je to ruční odvození, nikoli provedený seed. |
| IOB-MIG-EX-08 | 0101 · Tabulky a všech šest v1 párů i uživatelských subtypů už existují. | DDL skip; všech 12 seed statementů se stále volá, ale NOT EXISTS může zabránit přidání řádků; nic se neUPDATEuje. |
| IOB-MIG-EX-09 | 0101 · User/subtyp má pouze odvolaný historický řádek. | User NOT EXISTS se nesplní; migrace nevytvoří nový aktivní řádek jen proto, že starý je revoked. |
| IOB-MIG-EX-10 | 0101 · Šablonový pár verze 1/subtyp má jiné číselné hodnoty. | Stejný klíč brání seed insertu; hodnota se neopravuje. |
| IOB-MIG-EX-11 | 0101 · user_iob_settings existuje, její index chybí. | Guard tabulky přeskočí celý create včetně indexu; následný seed se stále zkusí. |
| IOB-MIG-EX-12 | 0101 · Dva správci současně projdou NOT EXISTS pro stejný chybějící pár. | Není tu místní mutex. Šablona má UNIQUE, uživatelská historie nemá aktivní UNIQUE; konkrétní race/rollback nebyl proveden ani pozorován. |
| IOB-MIG-EX-13 | 0101 · Aktuální revize binduje s,d,p,note,by v seed SELECT. | Používá explicitní CAST z opravy 13:54; původní verze bez CAST je jen historie. |
| IOB-MIG-EX-14 | 0101 · Obě tabulky a user index jsou přítomné. | Pořadí user index, user table, template table; jejich obsah může být ztracen bez zálohy. |
| IOB-MIG-EX-15 | 0101 · User tabulka existuje, named index chybí. | Drop index se nekontroluje zvlášť a může selhat před odstraněním tabulky. |
| IOB-MIG-EX-16 | 0101 · Obě tabulky už chybí. | Obě větve se přeskočí; None není obnovená historie. |
| IOB-MIG-EX-17 | 0101 · Před drop měla historie vlastní změnu; následně se znovu spustí upgrade. | Nový seed neobnoví přesné vlastní řádky ani původní časy a zdroje. |
| IOB-MIG-EX-18 | 0102 · Tabulka odhadů existuje, ale index chybí. | Časný return přeskočí index i všechny jiné opravy. |
| IOB-MIG-EX-19 | 0102 · Tabulka odhadů chybí a users je kompatibilní. | Vytvoří 21 polí a index; nevypočítá ani nevloží jediný odhad. |
| IOB-MIG-EX-20 | 0102 · Budoucí insert neuvádí n_korekci a n_dni. | DDL deklaruje serverové 0 pro počty; to není známý fit. ORM default=0 je jiná vrstva. |
| IOB-MIG-EX-21 | 0102 · Budoucí odhad nemá fit vrcholu nebo interval. | Nullable sloupce dovolují NULL, migrace jim nedosadí nulu. |
| IOB-MIG-EX-22 | 0102 · Připravené tabulky, žádný běh skriptu. | Samotná migrace nespustí fit/bootstrap ani GET a nezmění nastavení IOB. |
| IOB-MIG-EX-23 | 0102 · Tabulka a index existují. | Nejprve drop index, pak tabulka; user_iob_settings a timeline tělo nezasahuje. |
| IOB-MIG-EX-24 | 0102 · Tabulka existuje bez indexu. | Může selhat drop_index; nelze slíbit následující drop_table. |
| IOB-MIG-EX-25 | 0102 · Po ztrátě odhadů se tabulka znovu vytvoří. | Nové prázdné schéma neobsahuje původní historii, křivky nebo verze výpočtu. |
