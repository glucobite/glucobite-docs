# Domácnost, pozvánky a první správce

[API domácnosti](../api/domacnost.md) · [Datový model](../api/schema/HouseholdInvite.md) · [Úplná reference implementace](../reference/backend/domacnost-pozvanky.md) · [Provozní postup](../provoz/prvni-spravce-a-pozvanky.md)

**Časový kontext (5. listopadu 2026):** [Přijatá evidence vydání](../zmeny/vydani.md#run5-nenasazeno) dokládá backend 1.53.0 a majitelem hlášenou instalaci APK 1.42.0+56 z 1. listopadu; od 4. listopadu backend 1.54.0 a hlášenou instalaci APK 1.43.0+57. Případné zmínky o APK 1.41.0+55 a backendu 1.52.0 označují starší srovnávací stavy. Datum a rozsah původního zdrojového přezkumu zůstávají zachované. Doklad instalace nepotvrzuje všechny popsané větve, zařízení ani nasazení pozdějšího pracovního stromu run7.

Tato implementace používá slovo **domácnost** pro správu registračních pozvánek na jedné instanci serveru. Nezakládá společný datový prostor: každý pozvaný dostane vlastní `User`, profil, kategorie jídel a IOB nastavení. Správce nevidí heslo člena, nepřihlašuje se jeho jménem a tento router nesdílí zdravotní data.

## První účet

Při každé registraci se nejprve zjišťuje, zda tabulka `users` nemá žádný řádek. Rychlá kontrola běžný server ihned vyřadí. U prázdné tabulky služba získá PostgreSQL `pg_advisory_xact_lock` a zkontroluje prázdnost podruhé. V popsaném kódu run5 (R3-8) potom ověří jednorázový [instalační kód](../reference/backend/instalacni-kod.md) z pole `invite_code`. Bez platného kódu odmítne 403, nebo při zapnuté veřejné či studijní registraci předá žádost běžné cestě bez role správce. S platným kódem po heslové policy porovná neprázdné FIRST_ADMIN_EMAIL pomocí trim/lower. Nesoulad vede po odmítacím auditu a commitu na 403; při prázdné či shodné rezervaci vytváří účet `is_admin=true`, `created_via=first_admin`, `email_verified=false`. Explicitní commit je až po uživateli, profilu, kategoriích, IOB nastavení a auditním záznamu; současně ukončí transaction lock. Potom se instalační kód zneplatní. Starší backend 1.52.0 kód ještě neověřuje ([stav vydání](../zmeny/vydani.md#run5-nenasazeno)). [Úplný operátorský postup a omezení rezervace](../provoz/prvni-spravce-a-pozvanky.md#vyhrazeny-prvni-spravce).

Zámek je PostgreSQL-specifický. Statický test kontroluje pořadí „kontrola – zámek – kontrola“, ale nespouští dvě skutečně souběžné registrace. Session dependency pouze otevře a po požadavku zavře session; dokumentace proto netvrdí více o rollbacku než to, co plyne z jedné otevřené transakce a jediného explicitního commitu.

`ADMIN_PASSWORD` rozhoduje o startovní větvi:

- neprázdná hodnota dovolí na prázdné DB dosavadní seed správce z `ADMIN_EMAIL`; slabá nastavená hodnota zůstává v production zakázaná,
- prázdná nebo pouze whitespace hodnota seed ukončí bez zápisu a bez commitu; startup v současném kódu repozitáře vypíše instalační kód a prvním správcem se stane první registrace s ním,
- pokud už v `users` něco je, startup seed celý přeskočí; pozdější změna hodnoty existující účet ani heslo neupraví.

## Vydání a životnost kódu

Jen aktivní přihlášený správce může vytvořit, vypsat nebo odvolat pozvánku. Vygeneruje se 16 znaků z abecedy bez `0/O/1/I/L`, zobrazených jako čtyři skupiny. Normalizace zahodí všechny nealfanumerické znaky a převede zbytek na velká písmena. Ukládá se deterministický SHA-256 otisk normalizovaného kódu s `jwt_secret_key` jako serverovým pepperem. Plaintext a deep link se vracejí pouze v odpovědi na vytvoření.

Řádek expiruje za sedm dní. `expires_at <= now` už znamená `expired`. Naivní čas z DB se interpretuje jako UTC. Deep link je vždy `glucobite://register?invite_code=…`; parametr `server` se doplní jen při neprázdném `PUBLIC_BASE_URL`, po trimu a odstranění koncového lomítka.

Počet aktivních pozvánek se počítá pro konkrétního autora a zahrnuje pouze nepoužité, nezrušené a ještě neprošlé řádky. Sekvenční požadavek nad 20 vrátí 409. Kontrola je ale samostatný `COUNT` před vložením, bez per-admin zámku či DB constraintu, takže souběžné create požadavky mohou limit překročit. Unikátní index hashe chrání kolizi; zdroj nemá retry při vzácné kolizi generátoru.

## Registrace člena

Router `/auth/register` vyhodnocuje větve v tomto pořadí:

1. první-admin větev na prázdném serveru (s kódem i bez něj; v současném kódu repozitáře rozhoduje instalační kód),
2. s kódem zkusí household pozvánku,
3. potom teprve veřejnou registraci nebo studijní režim,
4. pokud jsou oba režimy vypnuté, neplatný zadaný kód vrátí 403 a chybějící kód 404.

Validní household kód tedy funguje nezávisle na `ENABLE_REGISTRATION` a `STUDY_MODE`. Neplatný household kód není vždy konečný: při veřejné registraci pokračuje běžná registrace, která `invite_code` nepoužívá; při studijním režimu se tentýž vstup zkusí jako studijní kód.

Vyhledání household pozvánky zamkne řádek `FOR UPDATE`. Přijme jej jen jako aktivní a jen pokud autor stále existuje, je aktivní a má `is_admin=true`. Nový účet dostane `is_admin=false`, `created_via=household_invite` a `email_verified=false`; následují profil s předaným `locale`/`timezone`, výchozí kategorie, kopie IOB šablony, označení pozvánky jako použité a audit. Explicitní commit je až potom. `timezone` je zde pouze řetězec délky nejvýše 64, ne ověřená IANA zóna. Po commitu služba naplánuje ověřovací zprávu; registrace na SMTP nečeká. [Token, webový výsledek a úklid po výmazu](overeni-emailu-a-vymaz-pozvanek.md) popisují další kroky.

Při existujícím e-mailu se kvůli neenumeraci vrátí stejná 202, provede dummy hash a audit, ale další účet nevznikne a pozvánka se nespotřebuje. Souběžné použití stejného kódu serializuje row lock; skutečný výsledek stále závisí na databázové transakci a unikátních omezeních účtu. Tato duplicitní větev také neposílá nový ověřovací e-mail.

## Stav a odvolání

Stav má prioritu `used`, potom `revoked`, potom `expired`, jinak `active`. Seznam je společný všem správcům této serverové instance, řazený nejnovějším vytvořením a ID. Nevrací kód ani hash. Pro used nyní stačí used_by_user_id nebo used_at; čas tak chrání použitý kód i po odstranění vazby smazaného účtu.

Odvolání zamkne konkrétní řádek. Neexistující ID vrátí 404, použitá pozvánka 409, první odvolání zapíše UTC čas a správce, opakované odvolání vrací idempotentní 204. Odvolání pozvánky nemaže již založený účet. Tento rozsah nemá operaci „upravit člena“ ani „odebrat člena“; účet a data mají jiné životní cykly.

## Schéma a migrace

Migrace 0107 navazuje na 0106 a pouze přidává `household_invites` plus unikátní index `code_hash`. Neobsahuje foreign keys: smazání autora nebo použivatele invitation řádek samo nemaže. Service chybějícího či již neadminního autora při registraci odmítne.

Existence guard kontroluje jen jméno tabulky. Pokud tabulka existuje neúplná, upgrade ji nedoplní. Downgrade nejprve shodí index a potom tabulku, tedy ztratí všechny invitation řádky; při částečném stavu s tabulkou bez indexu může selhat. Migrace 0107 nebyla v tomto auditu vykonána.

## Časová platnost důkazu

Tabulku pozvánek a schéma **0107 (head)** přinesl backend **1.50.0**, nasazený 29. října 2026 v 15:21. PC spojení tehdy skončilo kódem 255 a řádek serverové evidence byl doplněn ručně z projektové potvrzenky G5. Backend **1.51.0** od 30. října ve 12:39 přidal ověření e-mailu pozvaných, rezervaci `FIRST_ADMIN_EMAIL` a anonymizaci pozvánek po smazání účtu. Další historický provozní doklad je backend **1.52.0** od 30. října ve 20:35 se stejným schématem 0107, bez migrace. Projekt po startech 1.51.0 i 1.52.0 hlásí zapnuté moduly včetně `household_invites`; plná brána G5 tehdejší nasazené revize hlásí 7 431 prošlo, 0 padlo a 9 přeskočených. Jde o převzaté projektové doklady, nikoli nový test dokumentátora. Majitel po instalaci APK 1.39.0+53 dne 29. října v 19:54 otevřel prázdný seznam pozvánek a žádnou nevytvořil; při nasazení 1.51.0 se pozvánky nevydávaly. Tato evidence nedokládá úplný provozní průchod novou registrací, vytvořením či odvoláním kódu. Run5 přidal jednorázový instalační kód prvního správce a podle přijaté evidence byl nasazen 1. listopadu s backendem 1.53.0. Jeho zdrojový popis je výše; tento časový dodatek není nový průchod registrací. [Aktuální vydání a meze důkazu](../zmeny/vydani.md) rozlišují převzatý záznam od vlastního testu dokumentátora.