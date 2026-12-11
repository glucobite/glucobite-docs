# Migrace sacharidů, Oura, profilu a tlaku 0021–0025

[Technická příručka](README.md) · [Všech deset funkcí a katalog schématu](../reference/backend/migrace-sacharidy-oura-profil-tlak-0021-0025.md) · [Aktualizace backendu](../provoz/nasazeni-backendu.md) · [První server](../instalace/prvni-server.md)

Tento blok přidává místa pro dobrovolné sacharidové údaje a ICR, pověření a metriky Oura, profilové stravovací okno, preference zdrojů a krevní tlak. Uložení struktury je jiný krok než zadání hodnoty, připojení účtu, získání měření nebo klinický výpočet.

Popis je zdrojově ověřený. Skutečná databáze, tokeny, klíče, účty a pacientská data nebyly otevřeny; aplikace, SQL, migrace, synchronizace a testy nebyly spuštěny. Přítomnost těchto zdrojů není nový důkaz aplikované migrace, skutečného nastavení prostředí nebo úspěšného OAuth.

## Řetězec a spouštění

Alembic volí `0020 → 0021 → 0022 → 0023 → 0024 → 0025 → 0026` podle revizních deklarací a skutečného stavu DB. Dnešní startup používá `command.upgrade` v executoru pod svým `startup_migration_lock`; `env.py` poskytuje online transakční kontext nebo offline emitování SQL. Samostatné ruční procesy automaticky stejný startup zámek nepřebírají.

Všech deset funkcí má podpis bez formálních parametrů a návrat `None`. Potřebný kontext jim předává Alembic přes externí `op`. Vlastní existence guard, catch, retry, timer nebo mutex v těchto modulech nejsou. Případné chyby DDL a účinek transakce jsou vlastnosti skutečného prostředí; jeho rollback nebyl zde měřen.

| Revize | Přidaná struktura | Co tato funkce sama nedělá |
|---|---|---|
| 0021 | `meals.carbs_grams` a `user_profiles.icr` | Nepočítá ICR nebo sacharidy a nevkládá osobní léčebný pokyn |
| 0022 | Pověření Oura, denní spánek, připravenost a tepy | Neprovádí OAuth, šifrování nebo sync |
| 0023 | Začátek a konec stravovacího okna | Nezadává osobní hodiny a nemění čas jídel |
| 0024 | JSONB mapa preferencí s defaultem `{}` | Nezískává data ani nepřipojuje zařízení |
| 0025 | Krevní tlak, metadata, dedup identita | Neměří tlak a neprovádí diagnostiku |

Katalog má 69 sloupců, 19 constraintů/indexů, 32 modulových deklarací a 28 seřazených DDL kroků. Pět tabulek má celkem pět PK, pět FK a pět UNIQUE; navíc jsou čtyři výslovné indexy. Importy a pole nejsou nové vlastní funkce. Žádný z těchto modulů neobsahuje CHECK nebo explicitní datový UPDATE/backfill.

## 0021: katalogová gramáž a ICR mají odlišné jednotky

`carbs_grams` je dobrovolná gramáž na výchozí katalogovou porci podle dnešního modelu. SQL NULL znamená chybějící údaj a nula známou nulovou hodnotu. `icr` je samostatný dobrovolný poměr v g/U. Obě pole jsou Float bez serverového defaultu a bez CHECK kladnosti nebo rozsahu.

Dnešní `MealService` gramáž předává do repository a samostatně kontroluje aplikační limit. U změny katalogu rozlišuje vynechané pole od explicitního payload null: vynechání zachová starou hodnotu, explicitní absence ji vyčistí. To nejsou větve migračního `add_column`.

Dnešní `_get_user_icr` čte kladný individuální údaj a teprve jinak může za podmínek dostatečných TDD dat použít programový fallback. Historická zmínka `500/TDD` není serverový default v migraci ani automaticky provedený výpočet. Tato kapitola neurčuje osobní ICR. Aktuální ovládání popisuje [katalog jídel](../uzivatel/katalog-jidel.md) a [profil](../uzivatel/profil-a-mereni.md).

Při downgrade nejprve zaniká profilový ICR a potom katalogová gramáž. Nové přidání nullable polí nevrací ručně zadané hodnoty ani historické dávkové snapshoty; ty vznikaly jinými kroky.

## 0022: čtyři různé druhy Oura záznamu

`oura_tokens` uchovává identitu uživatele, oba credential řetězce, typ, expiraci, rozsahy a razítka. UNIQUE je jen nad `user_id`, tedy nejvýš jeden řádek pověření na uživatele. Textový typ sám token nešifruje. Dnešní `exchange_code` před uložením používá Fernet; skutečný klíč a dostupnost konfigurace se neověřovaly. Dnešní `get_valid_token` navíc kontroluje později přidané `is_active`. Tento sloupec původní 0022 ještě nevytváří.

`oura_daily_sleep` je jeden denní řádek podle dvojice uživatel–datum, ne tabulka každého spánkového úseku. Dnešní writer pracuje s výběrem session a ukládá délky fází, časy a další metriky. Skóre spánku dnes pochází z `daily_sleep`; historické readiness číslo ve stejném poli může být chráněné pro samostatnou opravu. Původní migrace obsah žádného skóre nevypočítá ani neopraví. Pozdější `score_legacy_readiness` do tohoto původního schématu nepatří.

`oura_daily_readiness` je jiný denní dokument. Celkové `score` a jednotlivé `contributors` se nesmějí zaměňovat s přímo měřenými veličinami. Dnešní `body_temperature` pochází z `contributors.body_temperature` a `resting_heart_rate` z `contributors.resting_heart_rate`; podle pouhého názvu se jim nesmí připsat absolutní °C nebo naměřené bpm. Pole jsou v katalogu rozlišená od spánkového HRV a samostatných tepů. Původní DDL nepopisuje jednotky všech poskytovatelových odchylek a škál; neověřená jednotka se nedoplňuje odhadem.

`oura_heartrate` ukládá jednotlivý čas a bpm se zdrojovým štítkem. UNIQUE chrání uživatele a timestamp. Není to záruka pevné pětiminutové kadence, i když ji uvádí obecný komentář modelu. Dnešní sync má vlastní skip/dedup větve. SpO2 zase doplňuje existující spánkový řádek; když pro den chybí, samotný sloupec nevyrobí měření.

Stejný uživatel–den nebo uživatel–timestamp může být indexovaný i chráněný UNIQUE; výslovný index a UNIQUE jsou v katalogu oddělené objekty. Ani jedno není oprávnění k cizím datům nebo univerzální obsluha všech závodů synchronizace.

Současný tok popisují [Oura pro uživatele](../uzivatel/oura.md), [pověření Oura](oura-provider-auth.md) a [synchronizace Oura](oura-synchronizace.md). Downgrade odstraňuje tepy, readiness, sleep a nakonec pověření. Nevolá vzdálenou revokaci OAuth, nemaže účet u Oury a negarantuje opětovné získání všech dat.

## Vynechané nullable není NOT NULL

Dvě původní deklarace mají default, ale vůbec nepředávají argument `nullable`: `oura_tokens.token_type` a `blood_pressure_readings.is_deleted`. Jde o běžné ne-PK sloupce. Přečtený místní SQLAlchemy `2.0.28` zdroj `Column` uvádí pro tento případ výchozí `nullable=True`; katalog odděluje argument nezadaný od jeho odvozené hodnoty. Default `bearer` nebo `false` proto sám nevytváří `NOT NULL`.

Je to podpůrný kontrakt lokálního knihovního zdroje, nikoli důkaz verze knihovny na běžícím serveru. Knihovna nebyla importovaná ani spuštěná a její definice se nepřičítají jako nové vlastní funkce. Stejně se odděluje explicitní `autoincrement=True` u ID od serverového defaultu. Současná ORM anotace není automatický důkaz původního nebo skutečně aplikovaného DDL.

## 0023: hodiny okna nejsou kalendář ani osobní doporučení

Oba konce jsou nullable Float bez defaultu. Desetinná hodina nenese datum ani časovou zónu. Migrace nevynucuje rozsah 0–24, začátek před koncem ani pravidlo pro okno přes půlnoc.

Dnešní profilové API má vstupní meze 0–24. Report pro profilové okno vyžaduje oba konce a `end > start`; jinak může postupovat svou odvozovací větví. Samostatný cíl posledního jídla však přijme jen `0 < end <= 24`. Export uloženou nulu zachová, ale tento reportový cíl z ní nevytvoří; chybění konce také cíl nevytvoří. Komentář modelu o obecném fallbacku 6/20 proto nelze vydávat za univerzální dnešní chování. Doplnění sloupce samo není rada praktikovat konkrétní stravovací režim.

## 0024: preference není získané měření

Mapa `data_source_preferences` je nullable JSONB s `server_default="{}"`. Je to ADD COLUMN s DEFAULT, nikoli sloupec bez výchozí hodnoty; výchozí výraz se může podle použité DB promítnout i do starších řádků. Tento přezkum nečetl jejich skutečný obsah. Explicitní SQL NULL, prázdný objekt a neplatný JSON tvar nejsou zaměnitelné. JSONB samo neověřuje známé klíče nebo že uložený dokument je očekávaná mapa.

Dnešní profilový writer provádí mělký merge. Zachovává ostatní top-level klíče a speciálně validuje vnořené CGM/ISF volby. Payload null znamená vyčištění mapy v aplikačním objektu; bez samostatného JSONB serializer kontraktu se to neprohlašuje za konkrétní fyzické SQL NULL.

`wearable_source_priority` čte ploché klíče pro rodiny metrik a preferovaný zdroj posune dopředu, další ponechá jako zálohu. `cgm_source_priority` má samostatný vnořený objekt. Vybrat zdroj není důkaz, že je připojený, že v daném dni data existují nebo že se právě provedl sync. Podrobnosti jsou v [prioritách zdrojů](priority-zdroju.md) a [uživatelském přehledu zdraví a zdrojů](../uzivatel/zdravi-a-zdroje.md).

Downgrade ruší celou sdílenou mapu, ne jen jednu metriku. Pozdější prázdný objekt neobnoví původní preference.

## 0025: evidence tlaku a validace jsou různé vrstvy

Tabulka obsahuje čas, systolu, diastolu, volitelný puls, popisky, poznámku, klientskou dedup identitu, soft-delete příznak a razítka. UNIQUE je nad uživatelem a idempotency klíčem; samostatný index pomáhá dotazu podle uživatele a času.

Původní migrace neobsahuje CHECK rozsahů nebo `systolic > diastolic`. Dnešní API je kontroluje v požadavku a při úpravě výsledného páru před změnou řádku. U již nalezené stejné dedup identity create vrací původní řádek. To není důkaz obsloužení každého souběhu dvou nových INSERT.

Běžné API mazání nastavuje `is_deleted` a aktualizační čas; downgrade naproti tomu ruší celou tabulku. Současný model má další sync indexy a změnovou sekvenci, které 0025 nevytváří. Insert `now()` původně nevytváří automatický on-update trigger; dnešní writer/model časují změny zvlášť. Samotné uložení tlaku není diagnóza a původní deklarace neposuzuje vhodnost léčby.

## Provoz a hranice důkazu

Při návratu přes pozdější revize je nutné sladit aplikaci se schématem. Drop může odstranit ruční údaje, pověření, historii Oura, tlak i volby; návrat obrazu nebo nový upgrade je automaticky neobnoví. Žádná z těchto funkcí neprovádí zálohu. Pro konkrétní postup použijte [nasazení](../provoz/nasazeni-backendu.md), [první server](../instalace/prvni-server.md) a [zálohy/obnovu](../provoz/backup-obnova-pruchod.md).

[Všech deset karet a katalogů](../reference/backend/migrace-sacharidy-oura-profil-tlak-0021-0025.md) doplňuje [36 syntetických scénářů](../reference/backend/migrace-sacharidy-oura-profil-tlak-0021-0025.md#neprovedene-priklady), vždy **NOT_EXECUTED**. Datum commitu v pracovní časové ose dokládá zdrojový vývoj, nikoli klinickou validaci nebo provedené nasazení.
