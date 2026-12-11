# Migrace 0072–0076: deklarace jídla, zdroj předpovědi, OAuth a Garmin

[Reference implementace](../README.md) · [Schéma a souvislosti](../../technika/migrace-0072-0076-jidlo-oauth-garmin.md)

Tato kapitola popisuje deset skutečných funkcí pěti migračních souborů podle současného bezpečně přečteného zdroje z 5. listopadu 2026. Počet nevychází z předpokladu dvou funkcí na soubor: celý vlastní vykonatelný text byl ručně přečten a další helper v něm není. Modulové konstanty a SQL poddotazy nejsou další funkce. Žádná migrace, SQL nebo databáze se při tvorbě dokumentace nespustila.

Všech deset funkcí má návratovou anotaci `-> None` a žádné formální parametry. Nepřímým vstupem je migrační kontext a předchozí schéma. Řetězec návaznosti je `0071 → 0072 → 0073 → 0074 → 0075 → 0076`; sám neprokazuje, že jím konkrétní server prošel. Hlavičková a komentářová próza byla konzervativně vynechaná kvůli pevným identifikátorům a připnutá otisky. Výklad vychází z doslova přečtených vykonatelných deklarací.

Defaulty, časové typy, označení zdroje a deklarované rozsahy jsou úložné smlouvy. Nejsou dokladem léčebné správnosti, proběhlého OAuth toku, párování či synchronizace. Všechny uvedené příklady jsou **NOT_EXECUTED**.

<a id="symbol-8770afc25f9138ad"></a>

## 0072 — Deklarace druhého vzestupu a původu opožděného vstřebávání

**Identita:** `SYMBOL-8770afc25f9138ad` · **Zdroj:** `backend/migrations/versions/0072_meal_second_rise_declaration.py:89–135`

```python
def upgrade() -> None:
```

**Parametry a vstupy:** Předchozí tabulky meals a bolus_suggestions v migračním kontextu; revize navazuje na 0071. Žádné formální parametry.

**Návrat:** Po normálním dokončení None; nevrací počet řádků, API odpověď ani potvrzení nasazení. Výjimka může zabránit normálnímu návratu.

**Pořadí a větve:** Přidá šest nullable sloupců do meals: deklaraci Boolean, zpoždění Integer, zdroj String(12), čas deklarace a dvě pole následného přezkumu. Vytvoří CHECK zdroje NULL/declared/detected a CHECK second_rise_delay_min NULL nebo včetně 20–300 minut. Pak přidá nullable delayed_absorption_source do bolus_suggestions a jeho CHECK NULL/declared/detected/both.

**Výsledek a význam:** Sedm nových sloupců a tři pojmenované CHECK. Žádný serverový default ani datový backfill. Meze se vztahují pouze na second_rise_delay_min, nikoli second_rise_reviewed_delay_min; samotná deklarace nepočítá bolus ani nedetekuje fyziologický vzestup.

**Vedlejší účinky:** Při skutečném běhu by volání Alembic op měnila schéma nebo podle těla data. Tato dokumentace žádnou migraci ani SQL nevykonala.

**Chyby a opakování:** Funkce nemá vlastní try/catch, retry nebo guard IF EXISTS. Chyby DB, DDL či nesplněných předpokladů se mohou propagovat; skutečné prostředí se při tomto přezkumu nespouštělo.

**Transakce a návrat:** Tělo neotevírá vlastní explicitní transakci. Effective Alembic/DB atomicita, izolace a rollback nebyly ověřeny; downgrade není automatický rollback chybné transakce.

**Čas:** DateTime(timezone=True) a now() jsou pouze deklarované typy/defaulty tam, kde jsou uvedeny. Žádné vlastní čekání, timeout nebo cache; skutečné časy zařízení a serveru se nečetly.

**Volající a návaznosti:** Migrační vrstva používající revision/down_revision. Skutečný migrační běh, serverová revize a aplikační čtenáři nejsou touto funkcí nově runtime ověřeni.

**Další souvislosti:** Přesné [sloupce a omezení](../../technika/migrace-0072-0076-jidlo-oauth-garmin.md#sloupce-a-vychozi-hodnoty) rozlišují typ, nullable, default a samostatné indexy.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář:20 i 300 jsou uvnitř deklarovaného intervalu, 19 a 301 mimo; NULL je samostatně dovolen. Reviewed delay není tímto CHECK omezen. Zdroj both je v CHECK povolen jen u bolus_suggestions, nikoli u meals. Žádný řádek se nezapsal.

<a id="symbol-9c0e565f15ef2240"></a>

## 0072 — Odstranění polí deklarace a jejich omezení

**Identita:** `SYMBOL-9c0e565f15ef2240` · **Zdroj:** `backend/migrations/versions/0072_meal_second_rise_declaration.py:138–151`

```python
def downgrade() -> None:
```

**Parametry a vstupy:** Existující sedm sloupců a tři CHECK z 0072. Bez formálních parametrů.

**Návrat:** Po normálním dokončení None; nevrací počet řádků, API odpověď ani potvrzení nasazení. Výjimka může zabránit normálnímu návratu.

**Pořadí a větve:** Nejprve zruší CHECK a sloupec delayed_absorption_source v bolus_suggestions. Potom zruší oba meals CHECK a šest meals sloupců v opačném pořadí od reviewed_at po declared.

**Výsledek a význam:** Odstraní deklarované úložné údaje a jejich omezení. Nepočítá náhradní deklaraci, nemaže samotné řádky jídel či návrhů a nearchivuje původní hodnoty.

**Vedlejší účinky:** Při skutečném běhu by volání Alembic op měnila schéma nebo podle těla data. Tato dokumentace žádnou migraci ani SQL nevykonala.

**Chyby a opakování:** Funkce nemá vlastní try/catch, retry nebo guard IF EXISTS. Chyby DB, DDL či nesplněných předpokladů se mohou propagovat; skutečné prostředí se při tomto přezkumu nespouštělo.

**Transakce a návrat:** Tělo neotevírá vlastní explicitní transakci. Effective Alembic/DB atomicita, izolace a rollback nebyly ověřeny; downgrade není automatický rollback chybné transakce.

**Čas:** DateTime(timezone=True) a now() jsou pouze deklarované typy/defaulty tam, kde jsou uvedeny. Žádné vlastní čekání, timeout nebo cache; skutečné časy zařízení a serveru se nečetly.

**Volající a návaznosti:** Migrační vrstva používající revision/down_revision. Skutečný migrační běh, serverová revize a aplikační čtenáři nejsou touto funkcí nově runtime ověřeni.

**Další souvislosti:** Přesné [sloupce a omezení](../../technika/migrace-0072-0076-jidlo-oauth-garmin.md#sloupce-a-vychozi-hodnoty) rozlišují typ, nullable, default a samostatné indexy.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář: po úspěšném deklarovaném pořadí nemá meals druhou sadu declaration fields; existující meal řádek není cílem DELETE. Ztracený přezkoumaný čas se zpětně nedopočítává.

<a id="symbol-4763f9e6ecd085fc"></a>

## 0073 — Unikátnost shadow předpovědi podle zdroje

**Identita:** `SYMBOL-4763f9e6ecd085fc` · **Zdroj:** `backend/migrations/versions/0073_model_a_shadow_unique_per_source.py:135–162`

```python
def upgrade() -> None:
```

**Parametry a vstupy:** Existující model_a_shadow_predictions se starým unikátem user_id/decision_at a sloupcem sensor_source. Navazuje na 0072; bez parametrů.

**Návrat:** Po normálním dokončení None; nevrací počet řádků, API odpověď ani potvrzení nasazení. Výjimka může zabránit normálnímu návratu.

**Pořadí a větve:** UPDATE doplní unknown jen do NULL sensor_source. Alter_column předá existing_type=String(50), nastaví nullable=False a serverový default unknown. Potom vytvoří nový UNIQUE nad user_id, decision_at, sensor_source a až následujícím voláním odstraní starý dvousloupcový UNIQUE.

**Výsledek a význam:** Změní povinnost/default existujícího sloupce a rozšíří klíč unikátnosti o zdroj. Prázdné či whitespace nenulové řetězce se tímto UPDATE nenormalizují. Model_id ani contract_version nejsou součástí nového klíče. Nejde o běh predikce, upsert ani slučování zdrojů.

**Vedlejší účinky:** Při skutečném běhu by volání Alembic op měnila schéma nebo podle těla data. Tato dokumentace žádnou migraci ani SQL nevykonala.

**Chyby a opakování:** Funkce nemá vlastní try/catch, retry nebo guard IF EXISTS. Chyby DB, DDL či nesplněných předpokladů se mohou propagovat; skutečné prostředí se při tomto přezkumu nespouštělo.

**Transakce a návrat:** Tělo neotevírá vlastní explicitní transakci. Effective Alembic/DB atomicita, izolace a rollback nebyly ověřeny; downgrade není automatický rollback chybné transakce.

**Čas:** DateTime(timezone=True) a now() jsou pouze deklarované typy/defaulty tam, kde jsou uvedeny. Žádné vlastní čekání, timeout nebo cache; skutečné časy zařízení a serveru se nečetly.

**Volající a návaznosti:** Migrační vrstva používající revision/down_revision. Skutečný migrační běh, serverová revize a aplikační čtenáři nejsou touto funkcí nově runtime ověřeni.

**Další souvislosti:** Přesné [sloupce a omezení](../../technika/migrace-0072-0076-jidlo-oauth-garmin.md#sloupce-a-vychozi-hodnoty) rozlišují typ, nullable, default a samostatné indexy.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář:NULL source se má podle UPDATE stát unknown, prázdný nenulový řetězec zůstává. Dva různé zdroje se stejným uživatelem a decision_at se mohou lišit novým klíčem až po odstranění starého omezení. Nejde o provedený souběžný INSERT.

<a id="symbol-2c33a3bc922e933c"></a>

## 0073 — Kontrolovaný návrat k unikátnosti bez zdroje

**Identita:** `SYMBOL-2c33a3bc922e933c` · **Zdroj:** `backend/migrations/versions/0073_model_a_shadow_unique_per_source.py:165–199`

```python
def downgrade() -> None:
```

**Parametry a vstupy:** Stejná shadow tabulka a migrační DB bind. Funkce nemá parametry; čte počet skupin možných kolizí.

**Návrat:** Po normálním dokončení None; nevrací počet řádků, API odpověď ani potvrzení nasazení. Výjimka může zabránit normálnímu návratu.

**Pořadí a větve:** SELECT count(*) obaluje skupiny user_id/decision_at s HAVING count(*)>1. Při truthy collisions vyhodí RuntimeError před jakoukoli vlastní změnou omezení. Jinak vytvoří starý UNIQUE user_id/decision_at, zruší nový třísloupcový UNIQUE a nastaví sensor_source nullable=True, server_default=None při předaném existing_type=String(50).

**Výsledek a význam:** Kolizní větev sama žádná data nemaže ani nearchivuje. Počet je počet kolizních skupin, nikoli počet jejich řádků. Bezkolizní větev mění omezení/default; dřívější backfill unknown nevrátí na NULL. Text výjimky nabízí ruční rozhodnutí, neprovádí je.

**Vedlejší účinky:** Při skutečném běhu by volání Alembic op měnila schéma nebo podle těla data. Tato dokumentace žádnou migraci ani SQL nevykonala.

**Chyby a opakování:** Funkce nemá vlastní try/catch, retry nebo guard IF EXISTS. Chyby DB, DDL či nesplněných předpokladů se mohou propagovat; skutečné prostředí se při tomto přezkumu nespouštělo. Navíc explicitně vyhazuje RuntimeError při truthy počtu kolizních skupin, před vlastní DDL; nejde o automatickou opravu nebo mazání.

**Transakce a návrat:** Tělo neotevírá vlastní explicitní transakci. Effective Alembic/DB atomicita, izolace a rollback nebyly ověřeny; downgrade není automatický rollback chybné transakce.

**Čas:** DateTime(timezone=True) a now() jsou pouze deklarované typy/defaulty tam, kde jsou uvedeny. Žádné vlastní čekání, timeout nebo cache; skutečné časy zařízení a serveru se nečetly.

**Volající a návaznosti:** Migrační vrstva používající revision/down_revision. Skutečný migrační běh, serverová revize a aplikační čtenáři nejsou touto funkcí nově runtime ověřeni.

**Další souvislosti:** Přesné [sloupce a omezení](../../technika/migrace-0072-0076-jidlo-oauth-garmin.md#sloupce-a-vychozi-hodnoty) rozlišují typ, nullable, default a samostatné indexy.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář: dvě různé source u téhož user/decision tvoří jednu kolizní skupinu a truthy výsledek zastaví směr dolů. Nulový výsledek dovolí deklarovanou DDL větev. Příkaz DELETE se v této funkci nevyskytuje.

<a id="symbol-a201ff7bf615d345"></a>

## 0074 — Úložiště OAuth state otisků

**Identita:** `SYMBOL-a201ff7bf615d345` · **Zdroj:** `backend/migrations/versions/0074_oauth_states.py:58–85`

```python
def upgrade() -> None:
```

**Parametry a vstupy:** Migrační kontext a existující users pro deklarovaný FK; návaznost0073. Žádný skutečný OAuth state nebo parametr.

**Návrat:** Po normálním dokončení None; nevrací počet řádků, API odpověď ani potvrzení nasazení. Výjimka může zabránit normálnímu návratu.

**Pořadí a větve:** Vytvoří oauth_states se šesti sloupci, PK id a pojmenovaným user FK ON DELETE CASCADE. Potom vytvoří unique index state_hash a index expires_at.

**Výsledek a význam:** Schéma pro hash, provider, uživatele a časy. String(64) nepočítá hash ani nevynucuje hex formát; provider String(32) není zdejší enum. Expiry je non-null bez serverového defaultu; index sám neprovádí expiraci, spotřebu state nebo callback.

**Vedlejší účinky:** Při skutečném běhu by volání Alembic op měnila schéma nebo podle těla data. Tato dokumentace žádnou migraci ani SQL nevykonala.

**Chyby a opakování:** Funkce nemá vlastní try/catch, retry nebo guard IF EXISTS. Chyby DB, DDL či nesplněných předpokladů se mohou propagovat; skutečné prostředí se při tomto přezkumu nespouštělo.

**Transakce a návrat:** Tělo neotevírá vlastní explicitní transakci. Effective Alembic/DB atomicita, izolace a rollback nebyly ověřeny; downgrade není automatický rollback chybné transakce.

**Čas:** DateTime(timezone=True) a now() jsou pouze deklarované typy/defaulty tam, kde jsou uvedeny. Žádné vlastní čekání, timeout nebo cache; skutečné časy zařízení a serveru se nečetly.

**Volající a návaznosti:** Migrační vrstva používající revision/down_revision. Skutečný migrační běh, serverová revize a aplikační čtenáři nejsou touto funkcí nově runtime ověřeni.

**Další souvislosti:** Přesné [sloupce a omezení](../../technika/migrace-0072-0076-jidlo-oauth-garmin.md#sloupce-a-vychozi-hodnoty) rozlišují typ, nullable, default a samostatné indexy.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář: dva stejné state_hash podléhají globálnímu unique indexu i při různých providerech. Přítomnost expires_at a jeho indexu sama nemaže propadlé řádky. Žádný skutečný state ani síťový OAuth tok se nepoužil.

<a id="symbol-3d7d401e78c9bba0"></a>

## 0074 — Odstranění OAuth state evidence

**Identita:** `SYMBOL-3d7d401e78c9bba0` · **Zdroj:** `backend/migrations/versions/0074_oauth_states.py:88–91`

```python
def downgrade() -> None:
```

**Parametry a vstupy:** Existující oauth_states a oba její indexy. Bez parametrů.

**Návrat:** Po normálním dokončení None; nevrací počet řádků, API odpověď ani potvrzení nasazení. Výjimka může zabránit normálnímu návratu.

**Pořadí a větve:** Zruší index expires_at, potom unique index state_hash a nakonec tabulku.

**Výsledek a význam:** Odstraní uložené řádky state evidence, neodvolává externí relaci ani neposílá požadavek providerovi. Původní hodnoty neobnoví.

**Vedlejší účinky:** Při skutečném běhu by volání Alembic op měnila schéma nebo podle těla data. Tato dokumentace žádnou migraci ani SQL nevykonala.

**Chyby a opakování:** Funkce nemá vlastní try/catch, retry nebo guard IF EXISTS. Chyby DB, DDL či nesplněných předpokladů se mohou propagovat; skutečné prostředí se při tomto přezkumu nespouštělo.

**Transakce a návrat:** Tělo neotevírá vlastní explicitní transakci. Effective Alembic/DB atomicita, izolace a rollback nebyly ověřeny; downgrade není automatický rollback chybné transakce.

**Čas:** DateTime(timezone=True) a now() jsou pouze deklarované typy/defaulty tam, kde jsou uvedeny. Žádné vlastní čekání, timeout nebo cache; skutečné časy zařízení a serveru se nečetly.

**Volající a návaznosti:** Migrační vrstva používající revision/down_revision. Skutečný migrační běh, serverová revize a aplikační čtenáři nejsou touto funkcí nově runtime ověřeni.

**Další souvislosti:** Přesné [sloupce a omezení](../../technika/migrace-0072-0076-jidlo-oauth-garmin.md#sloupce-a-vychozi-hodnoty) rozlišují typ, nullable, default a samostatné indexy.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář: deklarované drop_index proběhnou před drop_table. V těle není síťové logout volání ani export původních state řádků.

<a id="symbol-41a898f8bb18d1fa"></a>

## 0075 — Tabulky zařízení, párovacích kódů a CIQ vzorků

**Identita:** `SYMBOL-41a898f8bb18d1fa` · **Zdroj:** `backend/migrations/versions/0075_garmin_widget_v2.py:65–159`

```python
def upgrade() -> None:
```

**Parametry a vstupy:** Migrační kontext, existující users a návaznost0074; bez formálních parametrů.

**Návrat:** Po normálním dokončení None; nevrací počet řádků, API odpověď ani potvrzení nasazení. Výjimka může zabránit normálnímu návratu.

**Pořadí a větve:** Vytvoří device_tokens s 10 sloupci a indexy unique jti a user_id. Dále vytvoří garmin_pair_codes se 6 sloupci a indexy unique code_hash a expires_at. Nakonec vytvoří garmin_ciq_samples se 7 sloupci a indexy unique user_id/device_id/metric/timestamp a timestamp. Každá tabulka má PK id a pojmenovaný user FK CASCADE.

**Výsledek a význam:** Tři tabulky, 23 sloupců a šest indexů. Default device_type je label garmin_ciq. Sloupce jti a code_hash samy nepočítají ani nevalidují JWT či hash, kód se negeneruje a párování neprobíhá. Nullable expires_at u zařízení neznamená automatickou kontrolu platnosti; pair code jej naopak deklaruje non-null.

**Vedlejší účinky:** Při skutečném běhu by volání Alembic op měnila schéma nebo podle těla data. Tato dokumentace žádnou migraci ani SQL nevykonala.

**Chyby a opakování:** Funkce nemá vlastní try/catch, retry nebo guard IF EXISTS. Chyby DB, DDL či nesplněných předpokladů se mohou propagovat; skutečné prostředí se při tomto přezkumu nespouštělo.

**Transakce a návrat:** Tělo neotevírá vlastní explicitní transakci. Effective Alembic/DB atomicita, izolace a rollback nebyly ověřeny; downgrade není automatický rollback chybné transakce.

**Čas:** DateTime(timezone=True) a now() jsou pouze deklarované typy/defaulty tam, kde jsou uvedeny. Žádné vlastní čekání, timeout nebo cache; skutečné časy zařízení a serveru se nečetly.

**Volající a návaznosti:** Migrační vrstva používající revision/down_revision. Skutečný migrační běh, serverová revize a aplikační čtenáři nejsou touto funkcí nově runtime ověřeni.

**Další souvislosti:** Přesné [sloupce a omezení](../../technika/migrace-0072-0076-jidlo-oauth-garmin.md#sloupce-a-vychozi-hodnoty) rozlišují typ, nullable, default a samostatné indexy.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář: stejný user/device/metric/timestamp s jiným value stále sdílí unikátní klíč vzorku. Jti a code_hash mají vlastní globální unique indexy. Žádný token, kód nebo vzorek nebyl vytvořen a nebyl ověřen jeho formát či zdravotní význam.

<a id="symbol-817ba849cc8ffdc4"></a>

## 0075 — Odstranění CIQ, párovací a zařízení evidence

**Identita:** `SYMBOL-817ba849cc8ffdc4` · **Zdroj:** `backend/migrations/versions/0075_garmin_widget_v2.py:162–179`

```python
def downgrade() -> None:
```

**Parametry a vstupy:** Tři tabulky a šest indexů z0075; bez parametrů.

**Návrat:** Po normálním dokončení None; nevrací počet řádků, API odpověď ani potvrzení nasazení. Výjimka může zabránit normálnímu návratu.

**Pořadí a větve:** Nejprve zruší dva sample indexy a garmin_ciq_samples, potom oba pair code indexy a garmin_pair_codes a nakonec oba device token indexy a device_tokens.

**Výsledek a význam:** Odstraní uložené vazby a vzorky bez archivace. Nečistí cache skutečných hodinek, neprovádí vzdálené odvolání tokenu a neobnovuje data pozdějším vytvořením prázdných tabulek.

**Vedlejší účinky:** Při skutečném běhu by volání Alembic op měnila schéma nebo podle těla data. Tato dokumentace žádnou migraci ani SQL nevykonala.

**Chyby a opakování:** Funkce nemá vlastní try/catch, retry nebo guard IF EXISTS. Chyby DB, DDL či nesplněných předpokladů se mohou propagovat; skutečné prostředí se při tomto přezkumu nespouštělo.

**Transakce a návrat:** Tělo neotevírá vlastní explicitní transakci. Effective Alembic/DB atomicita, izolace a rollback nebyly ověřeny; downgrade není automatický rollback chybné transakce.

**Čas:** DateTime(timezone=True) a now() jsou pouze deklarované typy/defaulty tam, kde jsou uvedeny. Žádné vlastní čekání, timeout nebo cache; skutečné časy zařízení a serveru se nečetly.

**Volající a návaznosti:** Migrační vrstva používající revision/down_revision. Skutečný migrační běh, serverová revize a aplikační čtenáři nejsou touto funkcí nově runtime ověřeni.

**Další souvislosti:** Přesné [sloupce a omezení](../../technika/migrace-0072-0076-jidlo-oauth-garmin.md#sloupce-a-vychozi-hodnoty) rozlišují typ, nullable, default a samostatné indexy.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář: pořadí fází je samples→pair codes→device tokens, uvnitř vždy indexy před tabulkou. V těle není příkaz pro zařízení ani síťová revokace.

<a id="symbol-9b1a038039233a26"></a>

## 0076 — Úložiště Garmin aktivit

**Identita:** `SYMBOL-9b1a038039233a26` · **Zdroj:** `backend/migrations/versions/0076_garmin_activities.py:73–122`

```python
def upgrade() -> None:
```

**Parametry a vstupy:** Migrační kontext, users a návaznost0075; žádná skutečná aktivita ani parametr.

**Návrat:** Po normálním dokončení None; nevrací počet řádků, API odpověď ani potvrzení nasazení. Výjimka může zabránit normálnímu návratu.

**Pořadí a větve:** Vytvoří garmin_activities s 12 sloupci a user FK CASCADE. Potom vytvoří unique index user_id/device_id/started_at a neunikátní index user_id/started_at.

**Výsledek a význam:** Jedna tabulka a dva indexy. Sport a sub_sport mají SmallInteger, ne zdejší enum; duration_s, ended_at a started_at nejsou svázány CHECK rovnosti nebo pořadí. Volitelná distance_m nemá zdejší CHECK rozsahu. Source default ciq_widget je label, ne doklad skutečného původu dat.

**Vedlejší účinky:** Při skutečném běhu by volání Alembic op měnila schéma nebo podle těla data. Tato dokumentace žádnou migraci ani SQL nevykonala.

**Chyby a opakování:** Funkce nemá vlastní try/catch, retry nebo guard IF EXISTS. Chyby DB, DDL či nesplněných předpokladů se mohou propagovat; skutečné prostředí se při tomto přezkumu nespouštělo.

**Transakce a návrat:** Tělo neotevírá vlastní explicitní transakci. Effective Alembic/DB atomicita, izolace a rollback nebyly ověřeny; downgrade není automatický rollback chybné transakce.

**Čas:** DateTime(timezone=True) a now() jsou pouze deklarované typy/defaulty tam, kde jsou uvedeny. Žádné vlastní čekání, timeout nebo cache; skutečné časy zařízení a serveru se nečetly.

**Volající a návaznosti:** Migrační vrstva používající revision/down_revision. Skutečný migrační běh, serverová revize a aplikační čtenáři nejsou touto funkcí nově runtime ověřeni.

**Další souvislosti:** Přesné [sloupce a omezení](../../technika/migrace-0072-0076-jidlo-oauth-garmin.md#sloupce-a-vychozi-hodnoty) rozlišují typ, nullable, default a samostatné indexy.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář: stejný uživatel, zařízení a start s odlišným sport nebo koncem stále sdílí unique klíč. Jiný device_id je jiná kombinace. Žádná aktivita se nestáhla ani fyziologicky nehodnotila.

<a id="symbol-0dbea7cab9e75054"></a>

## 0076 — Odstranění Garmin aktivit

**Identita:** `SYMBOL-0dbea7cab9e75054` · **Zdroj:** `backend/migrations/versions/0076_garmin_activities.py:125–130`

```python
def downgrade() -> None:
```

**Parametry a vstupy:** Existující tabulka aktivit a její dva indexy. Bez parametrů.

**Návrat:** Po normálním dokončení None; nevrací počet řádků, API odpověď ani potvrzení nasazení. Výjimka může zabránit normálnímu návratu.

**Pořadí a větve:** Zruší nejprve user/started index, potom unique key index a nakonec garmin_activities.

**Výsledek a význam:** Odstraní uloženou evidenci aktivit bez obnovy. Neodstraňuje aktivitu ze skutečného zařízení, neprovádí import ani přepočet statistik.

**Vedlejší účinky:** Při skutečném běhu by volání Alembic op měnila schéma nebo podle těla data. Tato dokumentace žádnou migraci ani SQL nevykonala.

**Chyby a opakování:** Funkce nemá vlastní try/catch, retry nebo guard IF EXISTS. Chyby DB, DDL či nesplněných předpokladů se mohou propagovat; skutečné prostředí se při tomto přezkumu nespouštělo.

**Transakce a návrat:** Tělo neotevírá vlastní explicitní transakci. Effective Alembic/DB atomicita, izolace a rollback nebyly ověřeny; downgrade není automatický rollback chybné transakce.

**Čas:** DateTime(timezone=True) a now() jsou pouze deklarované typy/defaulty tam, kde jsou uvedeny. Žádné vlastní čekání, timeout nebo cache; skutečné časy zařízení a serveru se nečetly.

**Volající a návaznosti:** Migrační vrstva používající revision/down_revision. Skutečný migrační běh, serverová revize a aplikační čtenáři nejsou touto funkcí nově runtime ověřeni.

**Další souvislosti:** Přesné [sloupce a omezení](../../technika/migrace-0072-0076-jidlo-oauth-garmin.md#sloupce-a-vychozi-hodnoty) rozlišují typ, nullable, default a samostatné indexy.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář: dvě indexové operace předcházejí drop_table. Znovuvytvoření schématu neposkytuje původní sport, vzdálenost nebo časy.
