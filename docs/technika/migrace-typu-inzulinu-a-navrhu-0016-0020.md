# Migrace typu inzulinu a návrhů dávky 0016–0020

[Technická příručka](README.md) · [Všech deset funkcí a úplný katalog](../reference/backend/migrace-typ-inzulinu-protokoly-0016-0020.md) · [Aktualizace backendu](../provoz/nasazeni-backendu.md) · [První server](../instalace/prvni-server.md)

Tento řetězec ukazuje tři různé druhy informace: společnou volbu v profilu, aktuální mapování podle jména pera a typ zaznamenaný u konkrétní dávky. Poté zakládá úložiště jídelních protokolů a návrhů inzulinu. Migrace mění schéma; neprokazuje skutečný obsah kazety, neprovádí klinický výpočet a nic pacientovi nepodává.

Výklad je staticky ověřený proti zdrojům. Nebyla otevřena skutečná databáze ani provedeno SQL, upgrade/downgrade, aplikace nebo test. Samotný migrační soubor neprokazuje aplikování na konkrétní server. Doložené vydání a provozní postup jsou oddělené od této reference struktury.

## Revizní řetězec a kdo jej spouští

Alembic rozlišuje `0015 → 0016 → 0017 → 0018 → 0019 → 0020 → 0021` podle `revision/down_revision`. Dnešní startup spouští `command.upgrade` v executoru pod spolupracujícím `startup_migration_lock`; `env.py` volá `context.run_migrations` v online transakčním obalu nebo offline emitování. Startup zámek se automaticky nevztahuje na každý samostatný ruční proces.

Každá zde popsaná funkce má nula formálních parametrů a používá implicitní Alembic `op` kontext. Jednotlivé moduly nemají vlastní `IF EXISTS/IF NOT EXISTS`, retry, catch, mutex ani práci s pacientskými soubory. Chybu nebo případný částečný stav je nutné hodnotit podle skutečné cesty, transakce a DB; v tomto dokumentačním běhu nebyly měřeny.

| Revize | Strukturální změna při upgrade | Co neprovede |
|---|---|---|
| 0016 | Odebere `user_profiles.insulin_type` | Neuloží odstraněné hodnoty jinam |
| 0017 | Přidá nullable `rapid_insulin_subtype` do profilu | Nevybere typ ani nenaplní historii |
| 0018 | Vytvoří `insulin_pen_subtypes` a odstraní globální profilovou volbu | Nezkopíruje globální hodnotu do mapy per |
| 0019 | Přidá nullable `insulin_doses.insulin_subtype` | Nespustí SQL backfill z komentáře |
| 0020 | Vytvoří `meal_protocols` a `bolus_suggestions` se čtyřmi indexy | Nevypočítá protokol ani bezpečnou osobní dávku |

Katalog má 64 sloupcových deklarací: 62 v upgrade funkcích a dvě strukturální přidání při downgrade. Nejde o 64 nových současných sloupců; zahrnuje i stejný historický profilový sloupec v různých revizních stavech. Samostatně vede 16 constraintů/indexů a přesné pořadí všech 24 DDL kroků. Tři PK, sedm FK, jeden UNIQUE constraint a pět výslovných indexů nejsou další funkce. Jeden z pěti indexů je unique index. V těchto pěti modulech není CHECK ani vykonaný backfill.

## 0016 a 0017: společná profilová volba je historická mezifáze

`0016.upgrade` odstraní `insulin_type` z profilu. Jeho downgrade přidá nullable `String(50)` stejného jména, ale nemá zdroj původního obsahu. Nullable neznamená prázdné a strukturálně reverzibilní neznamená obnovu uložených hodnot. Věta v historické hlavičce proto není zárukou návratu bez ztráty dat.

`0017` na chvíli zavádí společný `rapid_insulin_subtype`. Seznam typů a minutových DIA/peak parametrů v hlavičce je historický kontext, nikoli SQL enum, vykonaný seed, současné osobní nastavení nebo léčebná rada. Samotná funkce pouze přidá nullable text bez defaultu. Následující 0018 jej odstraní; dnešní profil jej již nepoužívá.

Současné nastavení popisují [správa per](../uzivatel/sprava-inzulinovych-per.md), [nastavení IOB](../uzivatel/nastaveni-iob.md) a [význam IOB](../medicina/iob.md). Starý název profilového sloupce není aktuální ovládací postup.

## 0018: aktuální mapa pera není historický záznam kazety

Tabulka `insulin_pen_subtypes` má šest polí: identitu, uživatele, jméno pera, subtype a dvě razítka. UNIQUE chrání dvojici `user_id,insulin_name`; nejde o `pen_serial` ani FK na jinou tabulku fyzického pera. FK na uživatele má `ON DELETE CASCADE` a navíc je vytvořen index `user_id`. Samotné DDL neověřuje, že vybraný subtype odpovídá fyzickému obsahu pera.

Upgrade nejprve vytvoří tabulku a index a až pak zahodí `user_profiles.rapid_insulin_subtype`. Ve funkci není `INSERT SELECT` ani převod staré hodnoty. Slovo „přesun“ v historickém komentáři tedy znamená změnu architektury, ne provedený přenos dat.

Dnešní `pens.upsert_pen_subtype` má vlastní validaci: trim/lower, povolený seznam a převod aliasů `aspart→novorapid`, `lispro→humalog`, `glulisine→apidra`. Toto není constraint v migraci. Writer načte existující řádek, potom vloží nebo změní hodnotu a při úpravě výslovně nastaví `updated_at`. UNIQUE samo není univerzální obsluha závodu dvou procesů mezi SELECT a INSERT. Insert default `now()` není on-update trigger.

Skutečné pořadí downgrade je nejprve přidání nullable profilového sloupce, potom odstranění perového indexu a tabulky. Nekopíruje přitom více perových voleb do jedné globální hodnoty. Po downgrade proto nelze automaticky tvrdit zachování konfigurace.

## 0019: typ dávky a dnešní fallback jsou rozdílné důkazy

Přidané `insulin_doses.insulin_subtype` je nullable `String(50)` bez serverového defaultu nebo CHECK. SQL UPDATE v docstringu je ruční historický návrh; `upgrade` nevolá `op.execute` ani jiné plnění řádků. Historické NULL tedy tato migrace automaticky nemění.

Dnešní `InsulinService` a `SyncService` před zápisem nové dávky volají `resolve_insulin_subtype`. Resolver používá `item_subtype or pen_subtypes.get(insulin_name)`: neprázdná položková hodnota má přednost, prázdný řetězec se může opřít o mapu pera. Výsledek předají repository, která jej uloží spolu s dávkou.

Při dnešním výpočtu IOB má neprázdný subtype dávky přednost před aktuální mapou, potom následuje detekce názvu a legacy Fiasp větev. Parametrický helper případně použije default tabulky; neznámý neprázdný subtype proto není totéž co absence a nový průchod detekcí názvu. Minutové DIA/peak parametry mohou pocházet z účinné uživatelské tabulky k danému okamžiku. Přidání textového sloupce samo žádné takové parametry nenastavuje.

U staré dávky s NULL může do výpočtu vstoupit dnešní mapa pera. Její pozdější změna ale nedokazuje tehdejší kazetu. Ani označení „snapshot“ neznamená SQL zákaz všech následných úprav sloupce. Downgrade odstraní historickou informaci o typu; nový upgrade ji bez zálohy neobnoví.

## 0020: protokol jídla a záznam návrhu mají odlišnou úlohu

`meal_protocols` má 32 původních polí. Zachytí kontext před jídlem, JSON akce a pozdější výsledek. Vazby na katalogové jídlo a jídelní událost mají `SET NULL`, vlastník `CASCADE`. Unique index je pouze nad `meal_event_id`, nikoli dvojicí s uživatelem. Ověření vlastnictví musí dělat aplikační kód, samostatná FK není autorizace.

`bolus_suggestions` má 22 původních polí: vstupní CGM/IOB/trend, uložené složky výpočtu, výstup návrhu a další metadata. Vazby na protokol a katalog mají `SET NULL`; odstranění odkazovaného řádku proto není automatické smazání návrhu touto vazbou. Povinná `suggested_dose` nemá default. Uložená nula je konkrétní hodnota, nikoli chybějící návrh.

Obě `id` mají explicitní `autoincrement=True` a samostatné PK. To se nevydává za explicitní `server_default`; u perové tabulky argument autoincrement není výslovně předán, což se zase nemá číst jako jeho výslovné vypnutí. Katalog rozlišuje deklarovaný argument, PK a default.

`actions` je NOT NULL JSONB s defaultem `[]`. Dnešní writer ukládá seznam, ale SQL typ JSONB sám nepředepisuje, že každý uložený dokument je pole správných akcí. `guardrails_triggered` je nullable přes svůj default `[]`. Podobně nullable boolean s defaultem `false` může mít explicitní NULL. NULL, false a dosud nevyhodnocený výsledek nejsou zaměnitelné.

Dnešní `build_protocol` vytváří nebo aktualizuje protokol a při novém řádku nastavuje `created_at=meal_ts`, tedy čas jídla. Výchozí `now()` proto není vždy faktický čas sestavení. Aktivní cesta po vytvoření jídla jde inline po commitu přes `po_zalozeni_jidel` a `prestav_jidla`; starý privátní fire-and-forget helper je ponechaný pro externí volající a nevystihuje dnešní create tok.

Dnešní vyhodnocení může označit nedostatek dat a ponechat metriky NULL. Uložený `time_in_range_pct` v přečteném evaluatoru je podíl vybraných bodů v hodnotícím rozmezí; neprohlašuje se za všechny časové TIR metriky systému. Časová integrace AUC je jiná veličina. Původní migrace žádné takové hodnocení neprovádí. Podrobný tok je v [protokolu jídla](protokol-jidla.md) a [současné referenci](../reference/backend/protokoly-jidel.md).

Dnešní `suggest_dose` zapisuje návrh; `confirm_suggestion` ukládá do `actual_dose` přijatý plán. Pozdější `observed_dose` je samostatné pole pro nahlášenou dávku a tato původní migrace je ještě nezakládá. Z pouhé existence návrhu nebo plánu nelze tvrdit fyzické podání inzulinu ani klinickou validaci.

## Návrat schématu není obnova obsahu

Downgrade 0020 nejprve zahodí index a tabulku návrhů, potom unique index a dva další indexy protokolů a nakonec protokoly. Zaniknout může kontext, posloupnost akcí, přijaté plány i výsledky. Nižší downgrade mohou navíc ztratit per-dose typy a perová mapování. Žádný z těchto kroků nearchivuje data a nevrací již provedenou léčbu.

Správce musí respektovat řetězec všech novějších revizí a odpovídající verzi aplikace. Starý modul nezná dnešní pozdější vazby. Návrat obrazu sám není obnova DB. Pro konkrétní provozní kroky slouží [nasazení](../provoz/nasazeni-backendu.md), [první server](../instalace/prvni-server.md) a [zálohy a obnova](../provoz/backup-obnova-pruchod.md).

## Rozsah ověření

[Všech deset samostatných karet](../reference/backend/migrace-typ-inzulinu-protokoly-0016-0020.md) obsahuje účel, vstupy, výstup, algoritmus, účinky, chyby, skutečné volající a čas/souběh. Součástí je úplný katalog deklarací a [40 konkrétních příkladů](../reference/backend/migrace-typ-inzulinu-protokoly-0016-0020.md#neprovedene-priklady), vždy **NOT_EXECUTED**. Datum commitu v pracovní časové ose není důkaz aplikování migrace nebo osobního léčebného výsledku.
