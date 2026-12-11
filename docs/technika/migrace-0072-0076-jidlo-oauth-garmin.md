# Jak migrace 0072–0076 mění úložné smlouvy

[Technická příručka](README.md) · [Deset funkcí a konkrétní příklady](../reference/backend/migrace-0072-0076-jidlo-oauth-garmin.md)

Pro první orientaci slouží [základní výklad migrací a obou směrů](migrace-zaklad-0001-0005.md) a [databázové pojmy](../zacatek/slovnik.md#migrace-a-databazove-pojmy). Zde se mění úložiště údajů o jídle, předpovědích, přihlášení a Garminu. Jak tyto oblasti souvisejí s aplikací, ukazuje [datový model](data/README.md); podrobné úložné smlouvy následují níže.

Pět migračních zdrojů má 750 fyzických řádků. Bezpečný průchod z 5. listopadu 2026 doslova přečetl všechny vlastní vykonatelné deklarace a vynechal hlavičkovou a komentářovou prózu. Nebyl proveden import, test, SQL, připojení k DB ani samotná migrace. Následující popis proto stanoví, co kód požaduje; neoznamuje nově nasazené či runtime ověřené schéma.

## Návaznost a odpovědnost

| Revize | Předchůdce | Vlastní změna |
|---|---|---|
| `0072` | `0071` | Sedm volitelných polí deklarace a tři CHECK. |
| `0073` | `0072` | Doplnění NULL zdroje, změna jeho nullable/default a unikátnosti; kolizní guard při návratu. |
| `0074` | `0073` | Tabulka OAuth state otisků a dva indexy. |
| `0075` | `0074` | Tabulky zařízení, párovacích kódů a CIQ vzorků se šesti indexy. |
| `0076` | `0075` | Tabulka aktivit se dvěma indexy. |

Konstanty tabulek, názvů omezení a mezí patří pod vlastní migrační modul. Nezakládají další callable identity. Aplikační [datové modely](../reference/backend/modely.md) a [shadow model](../reference/backend/model-a-interval-90.md) mají vlastní dříve přijaté smlouvy. Tady byly použity jen jejich aktuálně shodné zdrojové a významové otisky, nikoli nové čtení jejich těl nebo obnovení starých testů.

<a id="sloupce-a-vychozi-hodnoty"></a>

## Sloupce a výchozí hodnoty

Jde o **41 sloupců pěti nových tabulek a sedm přidaných sloupců**. Samostatně se v 0073 mění již existující `sensor_source`; není to nový sloupec. `Nullable` uvádí explicitní zdrojový argument. U primárního `id` není tento argument napsán; výslovně je uvedeno `primary_key=True, autoincrement=True`. „Bez defaultu v těle“ není požadavek zapsat SQL NULL, ale absence `server_default` v tomto volání.

### `meals` — přidané sloupce

| Sloupec | Typ ve zdroji | Nullable argument | Server default | Další deklarace |
|---|---|---|---|---|
| `second_rise_declared` | `Boolean` | True | bez defaultu v těle | — |
| `second_rise_delay_min` | `Integer` | True | bez defaultu v těle | — |
| `second_rise_source` | `String(12)` | True | bez defaultu v těle | — |
| `second_rise_declared_at` | `DateTime(timezone=True)` | True | bez defaultu v těle | — |
| `second_rise_reviewed_delay_min` | `Integer` | True | bez defaultu v těle | — |
| `second_rise_reviewed_at` | `DateTime(timezone=True)` | True | bez defaultu v těle | — |

### `bolus_suggestions` — přidané sloupce

| Sloupec | Typ ve zdroji | Nullable argument | Server default | Další deklarace |
|---|---|---|---|---|
| `delayed_absorption_source` | `String(12)` | True | bez defaultu v těle | — |

### `oauth_states`

| Sloupec | Typ ve zdroji | Nullable argument | Server default | Další deklarace |
|---|---|---|---|---|
| `id` | `Integer` | neuvedeno (PK) | bez defaultu v těle | PK; autoincrement=True |
| `state_hash` | `String(64)` | False | bez defaultu v těle | — |
| `provider` | `String(32)` | False | bez defaultu v těle | — |
| `user_id` | `Integer` | False | bez defaultu v těle | FK users.id ON DELETE CASCADE |
| `expires_at` | `DateTime(timezone=True)` | False | bez defaultu v těle | — |
| `created_at` | `DateTime(timezone=True)` | False | `now()` | — |

### `device_tokens`

| Sloupec | Typ ve zdroji | Nullable argument | Server default | Další deklarace |
|---|---|---|---|---|
| `id` | `Integer` | neuvedeno (PK) | bez defaultu v těle | PK; autoincrement=True |
| `jti` | `String(64)` | False | bez defaultu v těle | — |
| `user_id` | `Integer` | False | bez defaultu v těle | FK users.id ON DELETE CASCADE |
| `device_id` | `String(64)` | True | bez defaultu v těle | — |
| `device_model` | `String(64)` | True | bez defaultu v těle | — |
| `device_type` | `String(32)` | False | `garmin_ciq` | — |
| `created_at` | `DateTime(timezone=True)` | False | `now()` | — |
| `last_seen_at` | `DateTime(timezone=True)` | True | bez defaultu v těle | — |
| `revoked_at` | `DateTime(timezone=True)` | True | bez defaultu v těle | — |
| `expires_at` | `DateTime(timezone=True)` | True | bez defaultu v těle | — |

### `garmin_pair_codes`

| Sloupec | Typ ve zdroji | Nullable argument | Server default | Další deklarace |
|---|---|---|---|---|
| `id` | `Integer` | neuvedeno (PK) | bez defaultu v těle | PK; autoincrement=True |
| `code_hash` | `String(64)` | False | bez defaultu v těle | — |
| `user_id` | `Integer` | False | bez defaultu v těle | FK users.id ON DELETE CASCADE |
| `expires_at` | `DateTime(timezone=True)` | False | bez defaultu v těle | — |
| `created_at` | `DateTime(timezone=True)` | False | `now()` | — |
| `note` | `String(120)` | True | bez defaultu v těle | — |

### `garmin_ciq_samples`

| Sloupec | Typ ve zdroji | Nullable argument | Server default | Další deklarace |
|---|---|---|---|---|
| `id` | `Integer` | neuvedeno (PK) | bez defaultu v těle | PK; autoincrement=True |
| `user_id` | `Integer` | False | bez defaultu v těle | FK users.id ON DELETE CASCADE |
| `device_id` | `String(64)` | False | bez defaultu v těle | — |
| `metric` | `String(24)` | False | bez defaultu v těle | — |
| `timestamp` | `DateTime(timezone=True)` | False | bez defaultu v těle | — |
| `value` | `Float` | False | bez defaultu v těle | — |
| `created_at` | `DateTime(timezone=True)` | False | `now()` | — |

### `garmin_activities`

| Sloupec | Typ ve zdroji | Nullable argument | Server default | Další deklarace |
|---|---|---|---|---|
| `id` | `Integer` | neuvedeno (PK) | bez defaultu v těle | PK; autoincrement=True |
| `user_id` | `Integer` | False | bez defaultu v těle | FK users.id ON DELETE CASCADE |
| `device_id` | `String(64)` | False | bez defaultu v těle | — |
| `started_at` | `DateTime(timezone=True)` | False | bez defaultu v těle | — |
| `ended_at` | `DateTime(timezone=True)` | False | bez defaultu v těle | — |
| `duration_s` | `Integer` | False | bez defaultu v těle | — |
| `sport` | `SmallInteger` | False | bez defaultu v těle | — |
| `sub_sport` | `SmallInteger` | True | bez defaultu v těle | — |
| `distance_m` | `Integer` | True | bez defaultu v těle | — |
| `source` | `String(24)` | False | `ciq_widget` | — |
| `created_at` | `DateTime(timezone=True)` | False | `now()` | — |
| `updated_at` | `DateTime(timezone=True)` | False | `now()` | — |

## Co skutečně vynucuje 0072

`meals.second_rise_source` připouští NULL nebo dvě hodnoty `declared` a `detected`. `second_rise_delay_min` má samostatný CHECK: NULL nebo interval **20 až 300 minut včetně**. Obě meze se berou z konstant `DELAY_MIN_MINUTES` a `DELAY_MAX_MINUTES`; v dokumentaci se tento kód nespouští.

CHECK tohoto zpoždění se **nevztahuje na `second_rise_reviewed_delay_min`**. Není tu ani společná podmínka, která by vynucovala soulad Boolean deklarace, času, zdroje a obou zpoždění. Boolean je nullable, takže nesmí být v popisu automaticky ztotožněn s výchozím false. Zdroj u `bolus_suggestions.delayed_absorption_source` má vlastní CHECK s NULL nebo třemi hodnotami `declared`, `detected`, `both`.

Tato migrace žádnou deklaraci nevyhodnocuje, neodvozuje zpoždění z CGM a nenavrhuje dávku. [Aplikační sladění deklarace](../medicina/druha-davka.md) je oddělený přijatý kontext. Samotný SQL interval nepředstavuje novou klinickou validaci ani nové posouzení všech pravidel této kapitoly. Žádný datový backfill či server default zde přidán není.

## Zdrojová unikátnost a guard 0073

První UPDATE míří jen na řádky s `sensor_source IS NULL` a zapisuje label `unknown`. Prázdné nebo whitespace nenulové řetězce nepřepisuje. `alter_column` předává `existing_type=String(50)` a nastavuje `nullable=False` a default `unknown`; argument nové změny typu zde není. Následuje vytvoření nového unikátu `(user_id, decision_at, sensor_source)` a až potom odstranění starého `(user_id, decision_at)`. Mezi těmito vlastními voláními tedy ještě existuje staré omezení; kód nedokládá bezkolizní souběžné zápisy. Model ani verze kontraktu nejsou částí nového klíče.

Směr dolů přes `op.get_bind()` vyžádá počet skupin `(user_id, decision_at)` s více než jedním řádkem. Vrácená hodnota se testuje jako `if collisions`. Truthy výsledek vyvolá **RuntimeError před vlastní změnou omezení**. Počítají se skupiny, nikoli celkový počet jejich řádků. Chybová zpráva nabízí ruční rozhodnutí o archivaci či setrvání na revizi; funkce sama nearchivuje ani nemaže.

Teprve při falsy výsledku vytvoří starý unikát, zruší nový a nastaví sloupec opět nullable s předaným `server_default=None`. Dřívější textové labely `unknown` se nevracejí na NULL. Návrat tedy není úplná obnova původních hodnot. Bezpečnost ručního řešení kolizí nebo skutečná transakční atomicita zde nebyla zkoušena.

## OAuth a párování jsou jiné vrstvy

`oauth_states.state_hash` je String(64) s globálním unique indexem. Schéma samo nepočítá hash, neověřuje hex formát, negeneruje náhodu ani nekonzumuje state při callbacku. `provider` je obecný String(32), nikoli DB enum. Non-null `expires_at` a jeho index samy neimplementují dobu platnosti ani úklid.

`device_tokens` ukládá identifikátor `jti`, uživatele, volitelné údaje zařízení a časy. Label `device_type=garmin_ciq` není omezení na jediný typ. `last_seen_at`, `revoked_at` a `expires_at` jsou nullable; přítomnost polí neznamená, že migrace provádí průběžné ověřování, obnovu či vzdálenou revokaci. Unique `jti` není výpočet podpisu tokenu.

`garmin_pair_codes.code_hash` je rovněž globálně unique. Kód se v tomto těle nevytváří, nehashuje ani neodesílá. Jeho `expires_at` je non-null, na rozdíl od volitelného času u zařízení. Skutečné použití či jednorázová spotřeba kódu se musí rozlišovat od této DDL deklarace.

## Vzorky a aktivity nejsou vyhodnocení

CIQ vzorek má unique klíč `(user_id, device_id, metric, timestamp)`. Jiná hodnota `value` sama nerozliší dva řádky stejné kombinace. `metric` je String(24), `value` je Float bez zdejšího CHECK rozsahu, jednotek či klinické správnosti. Migrace žádnou hodnotu nezískává ani nepřevádí.

Aktivita má unique klíč `(user_id, device_id, started_at)`, který neobsahuje konec, sport ani vzdálenost. `duration_s`, `distance_m` a časová pole mají názvy určující zamýšlený význam, ale tento kód nevynucuje nezápornost, rovnost délky s rozdílem časů nebo pořadí začátku a konce. `sport` a `sub_sport` jsou SmallInteger, nikoli zde deklarovaný enum či ověření konkrétního sportovního profilu. Default `source=ciq_widget` je úložný label.

Všech pět nových tabulek deklaruje user FK s ON DELETE CASCADE a vlastní primární id. To je deklarace vazby; migrace samotná žádný účet nemaže a neprokazuje úplné vymazání dat v ostatních systémech. Default `now()` u vložení není automatické obnovování `updated_at` při každé pozdější změně.

## Indexové operace

Zdroj má deset výslovných volání `create_index`, z nichž pět předává `unique=True`. To není celkový fyzický počet všech indexů výsledné DB: primární a unikátní omezení jsou samostatné deklarace.

| Index | Tabulka | Pořadí sloupců | Výslovně unique=True |
|---|---|---|---|
| `ix_oauth_states_state_hash` | `oauth_states` | `state_hash` | ano |
| `ix_oauth_states_expires_at` | `oauth_states` | `expires_at` | argument neuveden |
| `ix_device_tokens_jti` | `device_tokens` | `jti` | ano |
| `ix_device_tokens_user_id` | `device_tokens` | `user_id` | argument neuveden |
| `ix_garmin_pair_codes_code_hash` | `garmin_pair_codes` | `code_hash` | ano |
| `ix_garmin_pair_codes_expires_at` | `garmin_pair_codes` | `expires_at` | argument neuveden |
| `ux_garmin_ciq_samples_key` | `garmin_ciq_samples` | `user_id`, `device_id`, `metric`, `timestamp` | ano |
| `ix_garmin_ciq_samples_timestamp` | `garmin_ciq_samples` | `timestamp` | argument neuveden |
| `ux_garmin_activities_key` | `garmin_activities` | `user_id`, `device_id`, `started_at` | ano |
| `ix_garmin_activities_user_started` | `garmin_activities` | `user_id`, `started_at` | argument neuveden |

## Chyby a oba směry

Vlastní funkce nemají catch, retry, guard `IF EXISTS` ani kompenzační archiv. 0073 má navíc svůj explicitní kolizní RuntimeError. Chyby kontextu, DB a DDL se mohou propagovat; samotná podmínka v jedné funkci není zárukou idempotence celého řetězce. Efektivní transakce a oprávnění prostředí nebyly nově přezkoumané.

Downgrade 0072 odstraňuje přidané sloupce a CHECK, 0074 oba indexy a tabulku, 0075 postupně vzorky, párovací kódy a zařízení a 0076 indexy a aktivity. Případné hodnoty v těchto tabulkách se nearchivují. Tyto kroky nejsou logout do externího provideru, příkaz fyzickým hodinkám, přenos dat zpět do telefonu ani automatický rollback neúspěšné transakce.

Všech deset [konkrétních referenčních příkladů](../reference/backend/migrace-0072-0076-jidlo-oauth-garmin.md) zůstává **NOT_EXECUTED**. Nejde o nově ověřené dávkování, predikci, OAuth, Garmin integraci, obnovu nebo nasazení.
