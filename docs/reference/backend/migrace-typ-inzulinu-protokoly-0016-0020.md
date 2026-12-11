# Reference migrací typu inzulinu a protokolů 0016–0020

[Technický tok](../../technika/migrace-typu-inzulinu-a-navrhu-0016-0020.md) · [Reference implementace](../README.md)

Všech deset původních raw identit je jednotlivě vyloženo. Pole, revizní metadata, importy a externí konstruktory SQLAlchemy se nepočítají jako další vlastní funkce. Jde o zdrojový výklad: aplikace, SQL, DB, migrace a testy **NOT_EXECUTED**.

## Primární zdrojové otisky

| Soubor | Řádků | SHA-256 |
|---|---:|---|
| `backend/migrations/versions/0016_drop_insulin_type_from_user_profiles.py` | 29 | `dac55425da187a7b9c4029eb604dbdadabca34e23ce983ddf39cc7b68c919b08` |
| `backend/migrations/versions/0017_insulin_subtype_user_profiles.py` | 38 | `72ea9789f4e1db3134a425b7af299d85d6d51cb226be383f3dfbcc80539172ec` |
| `backend/migrations/versions/0018_insulin_pen_subtypes.py` | 85 | `daf7a3113a0b0cf4911ae13504e33b1002a68385459b078c9cd8e6e827c4c013` |
| `backend/migrations/versions/0019_insulin_dose_subtype.py` | 49 | `33a379038484071b23e3f85e6dd2ad98bdc9df8d5ba3cb71dc48879854a3fba0` |
| `backend/migrations/versions/0020_meal_protocols_bolus_suggestions.py` | 119 | `7f7387dd7744800c3361a45c6c14cc72a22ba7f87fcd204a822914fd9c504516` |

Celkem pět zdrojů / 320 řádků. Původní 0016 je převzata z dřívějšího celého čtení při stejné SHA; další primaries jsou celé nově přečtené. Aktuální modely a writery jsou podpůrné souvislosti, nikoli další nové funkce této reference.

<a id="symbol-9f199128a087b3b5"></a>
## 0016 — upgrade

**ID:** `SYMBOL-9f199128a087b3b5` · **Soubor:** `backend/migrations/versions/0016_drop_insulin_type_from_user_profiles.py` · **Rozsah:** 21–22 · **SHA-256:** `dac55425da187a7b9c4029eb604dbdadabca34e23ce983ddf39cc7b68c919b08`

```python
def upgrade():
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic poskytuje `op` kontext, cílové spojení nebo offline emitování a pořadí revizí. Nejde o argument s pacientskými hodnotami. U 0016–0019 návrat není anotován a běžný konec vrací implicitní `None`; u 0020 je návrat `None` také výslovně anotován.

### Účel

Odstraní původní společný insulin_type z profilu. Nenastavuje automaticky typ inzulinu pro dávky.

### Vstupy a jejich význam

Bez formálních argumentů; aktivní Alembic op kontext, tabulka user_profiles ve stavu po 0015 s původním sloupcem insulin_type.

### Výstup

Při normálním konci implicitně Python None. Online může být sloupec odstraněn; offline může jen vzniknout DDL výstup.

### Algoritmus a větve

Jediné op.drop_column(user_profiles,insulin_type), bez lookup, datového přesunu nebo dalších větví.

### Možné účinky při volání

Online může odstranit sloupec včetně jeho uložených hodnot a získat DDL zámek. Nečte dávky ani neposílá síťový požadavek.

### Chyby a meze

Nullable neznamená, že hodnoty nebyly vyplněné nebo nemohou být ztraceny. Chybějící sloupec či další závislost mohou způsobit propagovanou chybu; žádný guard, catch nebo záloha. Dnešní profil již toto pole nemá.

### Skuteční volající a souvislosti

Alembic context.run_migrations mezi 0015 a 0017. Dnešní UserProfile ani profilové API toto pole neukládají; IOB používá dávkové/perové údaje. Aplikační writer není přímý caller upgrade.

### Čas a souběh

Synchronní jeden DDL krok, bez await, retry nebo místního zámku. Transakci a koordinaci spolupracujících startupů řeší vnější env/startup wrapper; návrat po chybě konkrétní DB zde nebyl měřen.

**Důkazní hranice:** zdrojově ověřeno; app/import/SQL/DB/test **NOT_EXECUTED**. [Syntetické příklady](#neprovedene-priklady) jsou očekávání, ne provedené testy.

<a id="symbol-105c627e68f5dd64"></a>
## 0016 — downgrade

**ID:** `SYMBOL-105c627e68f5dd64` · **Soubor:** `backend/migrations/versions/0016_drop_insulin_type_from_user_profiles.py` · **Rozsah:** 25–29 · **SHA-256:** `dac55425da187a7b9c4029eb604dbdadabca34e23ce983ddf39cc7b68c919b08`

```python
def downgrade():
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic poskytuje `op` kontext, cílové spojení nebo offline emitování a pořadí revizí. Nejde o argument s pacientskými hodnotami. U 0016–0019 návrat není anotován a běžný konec vrací implicitní `None`; u 0020 je návrat `None` také výslovně anotován.

### Účel

Vrátí strukturu původního profilového insulin_type jako volitelného textu. Neobnovuje dřívější obsah.

### Vstupy a jejich význam

Žádné formální parametry; Alembic op kontext a user_profiles bez tohoto sloupce po řádném návratu pozdějších revizí.

### Výstup

Implicitní None; online přibude nullable VARCHAR(50), offline může vzniknout jen SQL. Žádný počet obnovených profilů.

### Algoritmus a větve

Jediné add_column s String(length=50), nullable=True; bez serverového defaultu, indexu, enum/CHECK a bez datového UPDATE.

### Možné účinky při volání

Online změní schéma. Původní hodnoty odstraněné upgradem nezrekonstruuje; pro existující řádky nemá tento kód zdroj typu.

### Chyby a meze

Komentář bezpečně bez ztráty dat se nemá číst jako garance obnovy. Opětovné přidání jména a typu nevrací hodnoty. Kolize již existujícího sloupce propaguje bez catch.

### Skuteční volající a souvislosti

Alembic při návratu přes 0016 směrem k 0015. Současné ORM pole nepoužívá; koordinaci s odpovídající verzí aplikace musí zajistit provozní postup.

### Čas a souběh

Synchronní jediný krok, bez await a reentry guard. Pořadí vůči ostatním downgrade určuje revizní řetězec, ne časové datum z hlavičky.

**Důkazní hranice:** zdrojově ověřeno; app/import/SQL/DB/test **NOT_EXECUTED**. [Syntetické příklady](#neprovedene-priklady) jsou očekávání, ne provedené testy.

<a id="symbol-8e151a1475083091"></a>
## 0017 — upgrade

**ID:** `SYMBOL-8e151a1475083091` · **Soubor:** `backend/migrations/versions/0017_insulin_subtype_user_profiles.py` · **Rozsah:** 30–34 · **SHA-256:** `72ea9789f4e1db3134a425b7af299d85d6d51cb226be383f3dfbcc80539172ec`

```python
def upgrade():
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic poskytuje `op` kontext, cílové spojení nebo offline emitování a pořadí revizí. Nejde o argument s pacientskými hodnotami. U 0016–0019 návrat není anotován a běžný konec vrací implicitní `None`; u 0020 je návrat `None` také výslovně anotován.

### Účel

Zavede přechodné společné rapid_insulin_subtype do profilu. Jde o historickou mezifázi před mapováním podle pera.

### Vstupy a jejich význam

Bez formálních parametrů; Alembic op kontext a user_profiles po 0016. Název inzulinu ani DIA/peak nejsou argumenty.

### Výstup

Implicitní None; online přidá volitelný text String(50), nikoli vybraný subtype pro uživatele.

### Algoritmus a větve

Jediné add_column rapid_insulin_subtype s nullable=True, bez defaultu, enum, CHECK nebo backfill.

### Možné účinky při volání

Online mění profilové schéma; nevyplňuje typ ani nepřepočítává IOB. Tabulka parametrů v docstringu není vykonané DDL ani osobní doporučení.

### Chyby a meze

Žádný guard/catch/retry. Typ String(50) neověřuje whitelist uvedený v komentáři. Současný profil už pole nemá; následující 0018 ho odstraní bez převodu hodnot.

### Skuteční volající a souvislosti

Alembic mezi 0016 a 0018. Dnešní pens API zapisuje jinou tabulku InsulinPenSubtype; není dnešním writerem tohoto historického profilového pole.

### Čas a souběh

Synchronní add_column, bez await či místního mutexu. Krátká vzdálenost zaváděcích commitů neprokazuje, že mezistav nebyl na žádné instanci používán.

**Důkazní hranice:** zdrojově ověřeno; app/import/SQL/DB/test **NOT_EXECUTED**. [Syntetické příklady](#neprovedene-priklady) jsou očekávání, ne provedené testy.

<a id="symbol-a80e1f83cd128129"></a>
## 0017 — downgrade

**ID:** `SYMBOL-a80e1f83cd128129` · **Soubor:** `backend/migrations/versions/0017_insulin_subtype_user_profiles.py` · **Rozsah:** 37–38 · **SHA-256:** `72ea9789f4e1db3134a425b7af299d85d6d51cb226be383f3dfbcc80539172ec`

```python
def downgrade():
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic poskytuje `op` kontext, cílové spojení nebo offline emitování a pořadí revizí. Nejde o argument s pacientskými hodnotami. U 0016–0019 návrat není anotován a běžný konec vrací implicitní `None`; u 0020 je návrat `None` také výslovně anotován.

### Účel

Odstraní přechodné rapid_insulin_subtype z profilu při návratu k 0016.

### Vstupy a jejich význam

Žádné formální parametry; Alembic op kontext s přítomným profilovým rapid_insulin_subtype po návratu 0018.

### Výstup

Implicitní None při dokončení; online může zaniknout sloupec i jeho obsah, offline se jen emituje odpovídající DDL.

### Algoritmus a větve

Jedno drop_column(user_profiles,rapid_insulin_subtype), bez čtení nebo přesunu nastavení do per.

### Možné účinky při volání

Online může smazat vyplněnou společnou volbu. Nemění existující per-dose snapshoty ani nevytváří export zanikajících hodnot.

### Chyby a meze

Nullable sloupec může obsahovat data. Chybějící objekt nebo závislosti vyvolají nezachycenou chybu. Označení bezpečné v hlavičce nenahrazuje zálohu.

### Skuteční volající a souvislosti

Alembic při řízeném návratu přes 0017. Při návratu z vyšší revize nejprve 0018.downgrade sloupec znovu přidá; tato funkce ho poté zase odebere.

### Čas a souběh

Synchronní jediný krok, bez await a vlastního zámku. Řetězec a transakční obal jsou vnější; neexistuje místní kontrola souběžného zápisu do profilu.

**Důkazní hranice:** zdrojově ověřeno; app/import/SQL/DB/test **NOT_EXECUTED**. [Syntetické příklady](#neprovedene-priklady) jsou očekávání, ne provedené testy.

<a id="symbol-14e23fd06204fca1"></a>
## 0018 — upgrade

**ID:** `SYMBOL-14e23fd06204fca1` · **Soubor:** `backend/migrations/versions/0018_insulin_pen_subtypes.py` · **Rozsah:** 40–74 · **SHA-256:** `daf7a3113a0b0cf4911ae13504e33b1002a68385459b078c9cd8e6e827c4c013`

```python
def upgrade():
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic poskytuje `op` kontext, cílové spojení nebo offline emitování a pořadí revizí. Nejde o argument s pacientskými hodnotami. U 0016–0019 návrat není anotován a běžný konec vrací implicitní `None`; u 0020 je návrat `None` také výslovně anotován.

### Účel

Zavede mapování názvu pera na subtype pro každého uživatele a odstraní přechodnou globální volbu z profilu.

### Vstupy a jejich význam

Bez formálních argumentů; op kontext po 0017, users.id, user_profiles.rapid_insulin_subtype a dosud nevytvořená insulin_pen_subtypes.

### Výstup

Implicitní None; online tabulka se šesti sloupci, FK/PK/UNIQUE a indexem a odstraněný profilový sloupec. Výstupem není automaticky vyplněná mapa.

### Algoritmus a větve

Vytvoří insulin_pen_subtypes s id,user_id,insulin_name,insulin_subtype,created_at,updated_at; named FK users CASCADE, named PK a UNIQUE(user_id,insulin_name). Pak index user_id a nakonec drop_column profilového rapid_insulin_subtype. Žádný INSERT SELECT nebo převod starých hodnot.

### Možné účinky při volání

Online přidá tabulku/index a může ztratit původní globální subtype odstraněním sloupce. Budoucí cascade na users je schémové pravidlo; funkce právě nemaže uživatele.

### Chyby a meze

Žádný IF NOT EXISTS, catch nebo datové ověření. Komentář přesouváme neznamená provedený datový přesun. DDL nevynucuje seznam subtype hodnot ani vazbu názvu na fyzické pero. Jméno je textový klíč s user_id, nikoli pen_serial nebo FK na konfiguraci pera.

### Skuteční volající a souvislosti

Alembic mezi 0017 a 0019. Dnešní pens.upsert_pen_subtype validuje/normalizuje aliasy a ukládá InsulinPenSubtype; load_pen_subtypes a resolve_insulin_subtype mapu čtou při zakládání dávek. IOB ji může použít jako fallback.

### Čas a souběh

Synchronní create_table→create_index→drop_column. Bez místního zámku nebo await, není vlastní idempotentní guard. Současný pens upsert typu select-then-insert není zaručeně bezkonfliktní jen existencí UNIQUE.

**Důkazní hranice:** zdrojově ověřeno; app/import/SQL/DB/test **NOT_EXECUTED**. [Syntetické příklady](#neprovedene-priklady) jsou očekávání, ne provedené testy.

<a id="symbol-079aa098384590cb"></a>
## 0018 — downgrade

**ID:** `SYMBOL-079aa098384590cb` · **Soubor:** `backend/migrations/versions/0018_insulin_pen_subtypes.py` · **Rozsah:** 77–85 · **SHA-256:** `daf7a3113a0b0cf4911ae13504e33b1002a68385459b078c9cd8e6e827c4c013`

```python
def downgrade():
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic poskytuje `op` kontext, cílové spojení nebo offline emitování a pořadí revizí. Nejde o argument s pacientskými hodnotami. U 0016–0019 návrat není anotován a běžný konec vrací implicitní `None`; u 0020 je návrat `None` také výslovně anotován.

### Účel

Vrátí profilový rapid_insulin_subtype a odstraní mapování podle pera. Obnoví strukturu, nikoli globální hodnotu nebo její historii.

### Vstupy a jejich význam

Bez formálních parametrů; op kontext s user_profiles bez globálního sloupce a s insulin_pen_subtypes/indexem po návratu 0019 a výše.

### Výstup

Implicitní None; online obnovený nullable text v profilu a odstraněná perová tabulka, offline pouze odpovídající DDL.

### Algoritmus a větve

Skutečné pořadí: nejdřív add_column user_profiles.rapid_insulin_subtype String(50) nullable, potom drop_index ix_insulin_pen_subtypes_user_id, nakonec drop_table insulin_pen_subtypes. Pořadí v souhrnné hlavičce není přesný algoritmus.

### Možné účinky při volání

Online může ztratit všechna perová mapování; žádný řádek nepřevádí do nového globálního pole. Existující per-dose hodnoty jsou jiná data a tento modul je neupravuje.

### Chyby a meze

Žádná archivace či rekonstrukce; více per s různými typy ani nejde bez pravidla převést do jedné volby. Kolize sloupce/chybějící index propagují. Transakční částečný stav při konkrétní chybě není zde zjištěn.

### Skuteční volající a souvislosti

Alembic při návratu z 0018 do 0017. Aktuální writer pens by nad odstraněnou tabulkou bez odpovídající verze aplikace nefungoval.

### Čas a souběh

Synchronní tři kroky v pořadí add→drop index→drop table, bez await/retry/mutex. Vnější transakční kontext může být podstatný; funkce sama není automatická obnova dat.

**Důkazní hranice:** zdrojově ověřeno; app/import/SQL/DB/test **NOT_EXECUTED**. [Syntetické příklady](#neprovedene-priklady) jsou očekávání, ne provedené testy.

<a id="symbol-8761206e636af912"></a>
## 0019 — upgrade

**ID:** `SYMBOL-8761206e636af912` · **Soubor:** `backend/migrations/versions/0019_insulin_dose_subtype.py` · **Rozsah:** 40–45 · **SHA-256:** `33a379038484071b23e3f85e6dd2ad98bdc9df8d5ba3cb71dc48879854a3fba0`

```python
def upgrade():
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic poskytuje `op` kontext, cílové spojení nebo offline emitování a pořadí revizí. Nejde o argument s pacientskými hodnotami. U 0016–0019 návrat není anotován a běžný konec vrací implicitní `None`; u 0020 je návrat `None` také výslovně anotován.

### Účel

Přidá nullable subtype přímo k insulin_doses, aby nově zapisovaná dávka mohla zachovat zvolený typ nezávisle na pozdější změně pera.

### Vstupy a jejich význam

Bez formálních parametrů; Alembic op kontext po 0018 a existující insulin_doses. Skutečné dávky, jejich typy nebo perová mapa se sem nepředávají.

### Výstup

Implicitní None; online nový nullable String(50) sloupec, bez počtu aktualizovaných historických dávek.

### Algoritmus a větve

Jediné add_column insulin_subtype. SQL UPDATE v docstringu je pouze ruční historický návrh, ve funkci není op.execute, spojení ani automatický backfill.

### Možné účinky při volání

Online změní schéma a může získat DDL zámek. Historickým řádkům nepřiřadí typ; následné nové hodnoty vytvářejí až aplikační writery.

### Chyby a meze

Žádný enum/CHECK/default/catch/guard. Chybějící subtype není bezpečně odvoditelná skutečnost o tehdejší kazetě. Pozdější použití aktuálního perového fallbacku pro starou NULL dávku není důkaz původně použitého inzulinu.

### Skuteční volající a souvislosti

Alembic mezi 0018 a 0020. InsulinService a SyncService volají resolve_insulin_subtype(item_subtype,insulin_name,mapa) a předávají výsledek InsulinDoseRepository.create. IOB dává neprázdné per-dose hodnotě prioritu před perovou mapou a detekcí názvu.

### Čas a souběh

Synchronní add_column bez await a časového triggeru. Snapshot vzniká až při pozdějším zápisu dávky. Samotný sloupec nezakazuje jeho následnou explicitní úpravu; není to databázový immutable atribut.

**Důkazní hranice:** zdrojově ověřeno; app/import/SQL/DB/test **NOT_EXECUTED**. [Syntetické příklady](#neprovedene-priklady) jsou očekávání, ne provedené testy.

<a id="symbol-63f41b37d396c314"></a>
## 0019 — downgrade

**ID:** `SYMBOL-63f41b37d396c314` · **Soubor:** `backend/migrations/versions/0019_insulin_dose_subtype.py` · **Rozsah:** 48–49 · **SHA-256:** `33a379038484071b23e3f85e6dd2ad98bdc9df8d5ba3cb71dc48879854a3fba0`

```python
def downgrade():
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic poskytuje `op` kontext, cílové spojení nebo offline emitování a pořadí revizí. Nejde o argument s pacientskými hodnotami. U 0016–0019 návrat není anotován a běžný konec vrací implicitní `None`; u 0020 je návrat `None` také výslovně anotován.

### Účel

Odstraní per-dose subtype z insulin_doses při návratu k 0018.

### Vstupy a jejich význam

Žádné formální parametry; Alembic kontext s přítomným insulin_doses.insulin_subtype po návratu pozdějších revizí.

### Výstup

Implicitní None; online může zaniknout sloupec se všemi uloženými typy, offline se může emitovat jen DDL.

### Algoritmus a větve

Jediné drop_column insulin_doses.insulin_subtype; dávkové řádky se nezahazují a žádný typ se nekopíruje jinam.

### Možné účinky při volání

Online může ztratit informaci o historickém typu kazety. Následný starší výpočet může záviset na aktuální mapě nebo názvu, ale tato funkce žádný výpočet nespouští.

### Chyby a meze

Bez zálohy, existence guard a catch. Opětovný upgrade vytvoří NULL pole, ne původní snapshoty. Reversible v hlavičce znamená nejvýše strukturu.

### Skuteční volající a souvislosti

Alembic při řízeném návratu přes 0019. Dnešní ORM/writery pole používají, proto je třeba koordinovat návrat aplikace; nejde o přímý API request.

### Čas a souběh

Synchronní jeden krok bez await nebo místního zámku. Revizní řetězec a DDL transakci řídí okolí; souběžné zápisy do dávkové tabulky tato funkce nekoordinuje.

**Důkazní hranice:** zdrojově ověřeno; app/import/SQL/DB/test **NOT_EXECUTED**. [Syntetické příklady](#neprovedene-priklady) jsou očekávání, ne provedené testy.

<a id="symbol-7e62e66bf2f0f96a"></a>
## 0020 — upgrade

**ID:** `SYMBOL-7e62e66bf2f0f96a` · **Soubor:** `backend/migrations/versions/0020_meal_protocols_bolus_suggestions.py` · **Rozsah:** 25–110 · **SHA-256:** `7f7387dd7744800c3361a45c6c14cc72a22ba7f87fcd204a822914fd9c504516`

```python
def upgrade() -> None:
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic poskytuje `op` kontext, cílové spojení nebo offline emitování a pořadí revizí. Nejde o argument s pacientskými hodnotami. U 0016–0019 návrat není anotován a běžný konec vrací implicitní `None`; u 0020 je návrat `None` také výslovně anotován.

### Účel

Vytvoří úložiště kontextu, akcí a výsledku jídla a samostatný záznam návrhů dávky. DDL nevypočítá ani neaplikuje inzulin.

### Vstupy a jejich význam

Bez formálních parametrů; Alembic op kontext po 0019 a existující users,meals,meal_events. Kontextové hodnoty CGM, dávky a JSON akce dodávají až pozdější writery.

### Výstup

Anotovaný návrat None; online dvě tabulky o 32 a 22 sloupcích a čtyři indexy. Nevrací klinický návrh, výsledek léčby ani protokol konkrétního pacienta.

### Algoritmus a větve

Vytvoří meal_protocols s PK a třemi FK, pak index user/meal, user/created a UNIQUE index samotného meal_event_id. Vytvoří bolus_suggestions s PK a třemi FK a index user/created. ID má explicitní autoincrement=True. Actions je NOT NULL JSONB s defaultem [], ostatní JSON/false defaulty a typy jsou v katalogu; bez backfillu nebo kontrol výpočtu.

### Možné účinky při volání

Online DDL vytvoří schéma a může blokovat jiné DB operace. FK uživatelů mají CASCADE, ostatní vazby SET NULL pro budoucí referenční změny. Nevytváří akce, nedává pacientovi dávku a nepotvrzuje skutečné podání.

### Chyby a meze

Bez existence guard, catch, CHECK a klinických rozsahů. JSONB samotný neověřuje tvar seznamu akcí; nullable boolean s default false může mít explicitní NULL. Dnešní actual_dose je přijatý plán, pozdější observed_dose je jiný údaj a původní 0020 ho nevytváří. Autoincrement není server_default. Unique index obsahuje meal_event_id, ne user_id.

### Skuteční volající a souvislosti

Alembic mezi 0019 a 0021. Dnešní build_protocol zapisuje MealProtocol; po_zalozeni_jidel/prestav_jidla je aktivní návaznost po commitu jídla, nikoli starý nepoužívaný fire-and-forget helper. suggest_dose zapisuje BolusSuggestion, confirm_suggestion plán a odlišné pozdější observed pole. Vyhodnocení protokolu je aplikační logika mimo migraci.

### Čas a souběh

Synchronní šest kroků create/index/index/unique-index/create/index, bez await a místního zámku. Default now() je insert výraz; dnešní build_protocol může created_at výslovně nastavit na čas jídla a updated_at aktualizovat sám. DDL samo nečeká na čtyřhodinový CGM výsledek.

**Důkazní hranice:** zdrojově ověřeno; app/import/SQL/DB/test **NOT_EXECUTED**. [Syntetické příklady](#neprovedene-priklady) jsou očekávání, ne provedené testy.

<a id="symbol-4ef9e2dc67068ef7"></a>
## 0020 — downgrade

**ID:** `SYMBOL-4ef9e2dc67068ef7` · **Soubor:** `backend/migrations/versions/0020_meal_protocols_bolus_suggestions.py` · **Rozsah:** 113–119 · **SHA-256:** `7f7387dd7744800c3361a45c6c14cc72a22ba7f87fcd204a822914fd9c504516`

```python
def downgrade() -> None:
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Alembic poskytuje `op` kontext, cílové spojení nebo offline emitování a pořadí revizí. Nejde o argument s pacientskými hodnotami. U 0016–0019 návrat není anotován a běžný konec vrací implicitní `None`; u 0020 je návrat `None` také výslovně anotován.

### Účel

Odstraní návrhy dávky a jídelní protokoly v pořadí, které nejprve odstraňuje závislou tabulku.

### Vstupy a jejich význam

Bez formálních parametrů; Alembic kontext s oběma tabulkami a pojmenovanými indexy po řádném návratu novějších revizí.

### Výstup

Anotovaný None; online mohou zaniknout obě tabulky, jejich data a indexy. Žádná obnova výsledků nebo přijatých plánů.

### Algoritmus a větve

Drop index ix_bolus_suggestions_user, drop bolus_suggestions; pak drop uq_meal_protocols_meal_event, ix_meal_protocols_user_created, ix_meal_protocols_user_meal a nakonec drop meal_protocols.

### Možné účinky při volání

Online může ztratit vstupní kontext, posloupnosti akcí, hodnocení výsledků i návrhy a přijaté plány. Neexportuje je a nevrací již podané léčivo. Nejde o smazání primárních jídel či dávek touto funkcí.

### Chyby a meze

Chybějící index nebo jiné závislosti mohou selhat bez catch. Recreate tabulek neobnoví JSON akce ani metriky. Současné pozdější vazby je nutno vrátit v řetězci před tímto krokem; samotný starý modul je nezná.

### Skuteční volající a souvislosti

Alembic při návratu přes 0020 k 0019. Aktuální suggest/build/outcome writery nejsou přímými volajícími downgrade a nad odstraněným schématem by nefungovaly.

### Čas a souběh

Synchronní šest kroků přesně podle zdroje, bez await, retry nebo vlastní koordinace. Závislá bolus_suggestions se ruší před meal_protocols. Skutečné transakční dokončení/rollback zůstává vlastností vybraného env a DB, nikoli zde měřeným výsledkem.

**Důkazní hranice:** zdrojově ověřeno; app/import/SQL/DB/test **NOT_EXECUTED**. [Syntetické příklady](#neprovedene-priklady) jsou očekávání, ne provedené testy.

## Úplný katalog 64 sloupcových deklarací

Jde o 62 deklarací v upgrade a dvě strukturální přidání při downgrade. Číslo neznamená 64 nových současných sloupců. Sloupec obnovený v downgrade nemá automaticky původní obsah. PK a argument autoincrement jsou oddělené od server_default; absence výslovného argumentu se nevydává za jeho výslovné vypnutí. Typy a názvy samy nejsou klinická validace.

### 0016 / downgrade — user_profiles

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádky |
|---|---|---|---|
| `insulin_type` / `String(50)` | povoleno / `žádný` | Návratem znovu přidaný historický společný typ inzulinu; původní obsah se nevrací. Jednotka: historický text. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 28–28 |

### 0017 / upgrade — user_profiles

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádky |
|---|---|---|---|
| `rapid_insulin_subtype` / `String(50)` | povoleno / `žádný` | Přechodná globální volba rychlého inzulinu; odstraní ji 0018 bez datového převodu. Jednotka: textový subtype. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 33–33 |

### 0018 / upgrade — insulin_pen_subtypes

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádky |
|---|---|---|---|
| `id` / `Integer` | zakázáno / `žádný` | Identita řádku mapování; samostatná pojmenovaná PK. Jednotka: ID. SQL NULL není podle této deklarace povolen. Serverový default zde není. | 44–44 |
| `user_id` / `Integer` | zakázáno / `žádný` | Vlastník mapování; pojmenovaná FK na users.id. Jednotka: ID. SQL NULL není podle této deklarace povolen. Serverový default zde není. | 45–45 |
| `insulin_name` / `String(200)` | zakázáno / `žádný` | Textové jméno pera podle dávkového insulin_name; klíč spolu s uživatelem, ne pen_serial. Jednotka: název. SQL NULL není podle této deklarace povolen. Serverový default zde není. | 46–46 |
| `insulin_subtype` / `String(50)` | zakázáno / `žádný` | Volba typu pro pero; whitelist a normalizaci zajišťuje dnešní API, ne DDL. Jednotka: textový subtype. SQL NULL není podle této deklarace povolen. Serverový default zde není. | 47–47 |
| `created_at` / `DateTime(timezone=True)` | zakázáno / `now() (SQL expression)` | Insert čas vytvoření mapy, je-li hodnota vynechána. Jednotka: časový okamžik. SQL NULL není podle této deklarace povolen. Serverový default se týká vynechané hodnoty, ne explicitního SQL NULL. | 48–51 |
| `updated_at` / `DateTime(timezone=True)` | zakázáno / `now() (SQL expression)` | Počáteční čas aktualizace; samotný server_default není on-update trigger. Jednotka: časový okamžik. SQL NULL není podle této deklarace povolen. Serverový default se týká vynechané hodnoty, ne explicitního SQL NULL. | 52–55 |

### 0018 / downgrade — user_profiles

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádky |
|---|---|---|---|
| `rapid_insulin_subtype` / `String(50)` | povoleno / `žádný` | Obnovený globální sloupec; mapa více per se do něj nekopíruje. Jednotka: textový subtype. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 81–81 |

### 0019 / upgrade — insulin_doses

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádky |
|---|---|---|---|
| `insulin_subtype` / `String(50)` | povoleno / `žádný` | Typ uložený na konkrétní dávce; NULL historie zůstane bez backfillu. Není SQL enum ani immutable omezení. Jednotka: textový subtype. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 44–44 |

### 0020 / upgrade — meal_protocols

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádky |
|---|---|---|---|
| `id` / `Integer` | zakázáno / `žádný` | Identita protokolu; explicitní autoincrement a samostatná PK, bez server_default argumentu. Jednotka: ID. SQL NULL není podle této deklarace povolen. Serverový default zde není. Explicitní autoincrement=True; není server_default. | 28–28 |
| `user_id` / `Integer` | zakázáno / `žádný` | Vlastník protokolu; FK users CASCADE. Jednotka: ID. SQL NULL není podle této deklarace povolen. Serverový default zde není. | 29–29 |
| `meal_id` / `Integer` | povoleno / `žádný` | Volitelný odkaz na katalog jídla; FK meals SET NULL. Jednotka: ID. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 30–30 |
| `meal_event_id` / `Integer` | povoleno / `žádný` | Volitelná jídelní událost; FK SET NULL a samostatný unique index jen nad tímto sloupcem. Jednotka: ID. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 31–31 |
| `cgm_before` / `Float` | povoleno / `žádný` | Kontextová CGM před jídlem; není sama vyhodnocením výsledku. Jednotka: mmol/l. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 33–33 |
| `cgm_trend` / `String(20)` | povoleno / `žádný` | Textový směr trendu; délka není enum. Jednotka: kategorie trendu. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 34–34 |
| `cgm_trend_rate` / `Float` | povoleno / `žádný` | Rychlost trendu podle dnešního trend_pred_jidlem. Jednotka: mmol/l/min. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 35–35 |
| `iob_before` / `Float` | povoleno / `žádný` | Kontextový aktivní inzulin v okamžiku jídla podle writeru. Jednotka: U. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 36–36 |
| `time_of_day` / `String(20)` | povoleno / `žádný` | Textový blok dne použitý pro kontext. Jednotka: kategorie dne. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 37–37 |
| `stress_level` / `Integer` | povoleno / `žádný` | Převzatá hodnota stresu ze zdroje; DDL nevymezuje škálu ani mez. Jednotka: zdrojové skóre. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 38–38 |
| `heart_rate` / `Integer` | povoleno / `žádný` | Kontextový tep ze zdroje; žádná fyziologická mez v DDL. Jednotka: tep/min v doméně zdroje. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 39–39 |
| `body_battery` / `Integer` | povoleno / `žádný` | Kontextová Body Battery; SQL typ nekontroluje rozsah. Jednotka: zdrojové skóre. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 40–40 |
| `steps_today` / `Integer` | povoleno / `žádný` | Zdrojový počet kroků pro kontext dne. Jednotka: kroky. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 41–41 |
| `hours_since_last_meal` / `Float` | povoleno / `žádný` | Časový odstup od předchozího jídla podle writeru. Jednotka: h. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 42–42 |
| `day_type` / `String(20)` | povoleno / `žádný` | Textový kontext typu dne; bez DDL enum. Jednotka: kategorie dne. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 43–43 |
| `actions` / `JSONB` | zakázáno / `[] (literal)` | Snapshot posloupnosti akcí; současný writer používá seznam, ale JSONB samo nevynucuje shape seznamu ani jeho položek. Jednotka: JSON; offset akcí v min dle writeru. SQL NULL není podle této deklarace povolen. Serverový default se týká vynechané hodnoty, ne explicitního SQL NULL. | 45–45 |
| `peak_cgm` / `Float` | povoleno / `žádný` | Nejvyšší CGM ve vyhodnoceném okně, pokud lze posoudit. Jednotka: mmol/l. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 47–47 |
| `peak_time_min` / `Integer` | povoleno / `žádný` | Offset maxima od času jídla. Jednotka: min. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 48–48 |
| `nadir_cgm` / `Float` | povoleno / `žádný` | Nejnižší CGM ve vyhodnoceném okně. Jednotka: mmol/l. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 49–49 |
| `time_in_range_pct` / `Float` | povoleno / `žádný` | Dnešní podíl vybraných CGM bodů v hodnotícím rozmezí; není automaticky časový TIR všech statistik. Jednotka: % bodů v dnešním evaluatoru. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 50–50 |
| `auc` / `Float` | povoleno / `žádný` | Dnešní plocha nad baseline přes časové úseky; DDL ji nepočítá. Jednotka: mmol/l × min. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 51–51 |
| `tar_episode` / `Boolean` | povoleno / `false (literal)` | Indikátor epizody nad rozmezím; default false není měření a explicitní NULL je odlišné. Jednotka: boolean. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default se týká vynechané hodnoty, ne explicitního SQL NULL. | 52–52 |
| `tbr_episode` / `Boolean` | povoleno / `false (literal)` | Indikátor epizody pod rozmezím. Jednotka: boolean. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default se týká vynechané hodnoty, ne explicitního SQL NULL. | 53–53 |
| `rescue_needed` / `Boolean` | povoleno / `false (literal)` | Dnešní evaluator jej odvozuje z evidovaných rescue záznamů v okně; neprokazuje nepozorovanou skutečnou léčbu. Jednotka: boolean. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default se týká vynechané hodnoty, ne explicitního SQL NULL. | 54–54 |
| `second_rise_detected` / `Boolean` | povoleno / `false (literal)` | Příznak zjištěného druhého vzestupu; migrace nic nedetekuje. Jednotka: boolean. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default se týká vynechané hodnoty, ne explicitního SQL NULL. | 55–55 |
| `second_rise_time_min` / `Integer` | povoleno / `žádný` | Offset druhého vzestupu při dostupném výsledku. Jednotka: min. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 56–56 |
| `success` / `Boolean` | povoleno / `žádný` | Aplikační hodnocení protokolu; NULL nelze zaměnit s neúspěchem nebo úspěchem. Jednotka: boolean. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 57–57 |
| `success_score` / `Float` | povoleno / `žádný` | Programové skóre výsledku; samotný typ nezaručuje škálu ani klinickou validaci. Jednotka: programové skóre. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 58–58 |
| `shared_bolus` / `Boolean` | povoleno / `false (literal)` | Příznak sdílené dávky mezi jídly podle writeru. Jednotka: boolean. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default se týká vynechané hodnoty, ne explicitního SQL NULL. | 60–60 |
| `outcome_evaluated` / `Boolean` | povoleno / `false (literal)` | Stav, zda bylo zpracováno vyhodnocení; true samo neznamená úspěch. Jednotka: boolean. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default se týká vynechané hodnoty, ne explicitního SQL NULL. | 61–61 |
| `created_at` / `DateTime(timezone=True)` | zakázáno / `now() (SQL expression)` | Insert default now(), ale dnešní build_protocol explicitně používá čas jídla. Jednotka: časový okamžik. SQL NULL není podle této deklarace povolen. Serverový default se týká vynechané hodnoty, ne explicitního SQL NULL. | 63–63 |
| `updated_at` / `DateTime(timezone=True)` | zakázáno / `now() (SQL expression)` | Počáteční timestamp; dnešní writer jej mění explicitně. Jednotka: časový okamžik. SQL NULL není podle této deklarace povolen. Serverový default se týká vynechané hodnoty, ne explicitního SQL NULL. | 64–64 |

### 0020 / upgrade — bolus_suggestions

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádky |
|---|---|---|---|
| `id` / `Integer` | zakázáno / `žádný` | Identita návrhu; explicitní autoincrement a samostatná PK nejsou server_default. Jednotka: ID. SQL NULL není podle této deklarace povolen. Serverový default zde není. Explicitní autoincrement=True; není server_default. | 77–77 |
| `user_id` / `Integer` | zakázáno / `žádný` | Vlastník návrhu; FK users CASCADE. Jednotka: ID. SQL NULL není podle této deklarace povolen. Serverový default zde není. | 78–78 |
| `meal_protocol_id` / `Integer` | povoleno / `žádný` | Volitelný odkaz na jídelní protokol; při jeho smazání SET NULL. Jednotka: ID. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 79–79 |
| `meal_id` / `Integer` | povoleno / `žádný` | Volitelný katalogový odkaz; SET NULL. Jednotka: ID. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 80–80 |
| `current_cgm` / `Float` | povoleno / `žádný` | CGM kontext při návrhu podle writeru. Jednotka: mmol/l. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 82–82 |
| `current_iob` / `Float` | povoleno / `žádný` | Aktivní inzulin v kontextu návrhu. Jednotka: U. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 83–83 |
| `current_trend` / `String(20)` | povoleno / `žádný` | Textový směr trendu. Jednotka: kategorie trendu. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 84–84 |
| `midi_avg` / `Float` | povoleno / `žádný` | Uložený historický základ MIDI používaný writerem; migrace ho nepočítá. Jednotka: U v dávkovém kontextu. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 86–86 |
| `midi_count` / `Integer` | povoleno / `žádný` | Počet použitých historických vzorků; bez CHECK nezápornosti. Jednotka: počet. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 87–87 |
| `correction_dose` / `Float` | povoleno / `žádný` | Uložená korekční složka výpočtu. Jednotka: U. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 88–88 |
| `iob_adjustment` / `Float` | povoleno / `žádný` | Uložená úprava podle aktivního inzulinu; znaménko určuje writer. Jednotka: U. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 89–89 |
| `trend_adjustment` / `Float` | povoleno / `žádný` | Uložená trendová úprava návrhu. Jednotka: U. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 90–90 |
| `suggested_dose` / `Float` | zakázáno / `žádný` | Výstup návrhu, povinný bez defaultu; nula je možný samostatný výsledek, ne absence. Jednotka: U. SQL NULL není podle této deklarace povolen. Serverový default zde není. | 92–92 |
| `actual_dose` / `Float` | povoleno / `žádný` | Dnes přijatý plán v confirm_suggestion; není sám doklad fyzicky podané dávky. Jednotka: U. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 93–93 |
| `override_amount` / `Float` | povoleno / `žádný` | Dnešní rozdíl přijatého plánu minus suggested_dose, zaokrouhlený writerem. Jednotka: U. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 94–94 |
| `delayed_absorption` / `Boolean` | povoleno / `false (literal)` | Příznak související s pozdním vstřebáním; zdroj příznaku přibyl později. Jednotka: boolean. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default se týká vynechané hodnoty, ne explicitního SQL NULL. | 96–96 |
| `suggested_second_dose` / `Float` | povoleno / `žádný` | Volitelný výstup druhé dávky podle dnešního writeru; samotná migrace ji nenavrhuje. Jednotka: U. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 97–97 |
| `suggested_second_delay_min` / `Integer` | povoleno / `žádný` | Volitelný časový odstup druhého připomenutí/návrhu. Jednotka: min. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 98–98 |
| `actual_second_dose` / `Float` | povoleno / `žádný` | Volitelný uložený údaj druhé dávky; přítomnost pole neprokazuje způsob ověření skutečného podání. Jednotka: U. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 99–99 |
| `confidence` / `String(20)` | povoleno / `žádný` | Textový štítek jistoty; není číselné skóre jen podle názvu. Jednotka: kategorie. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default zde není. | 101–101 |
| `guardrails_triggered` / `JSONB` | povoleno / `[] (literal)` | Uložené informativní podklady guardrails; JSONB nemá DDL validaci shape a NULL není []. Jednotka: JSON. NULL je povolená absence; není to nula, false ani prázdný seznam. Serverový default se týká vynechané hodnoty, ne explicitního SQL NULL. | 102–102 |
| `created_at` / `DateTime(timezone=True)` | zakázáno / `now() (SQL expression)` | Čas založení při vynechané hodnotě. Jednotka: časový okamžik. SQL NULL není podle této deklarace povolen. Serverový default se týká vynechané hodnoty, ne explicitního SQL NULL. | 103–103 |

## Constraints a indexy: 16 deklarací

Tři PK, sedm FK, jeden UNIQUE constraint a pět výslovných indexů. Mezi indexy je jeden s unique=True. Bezejmenné PK/FK zůstávají bezejmenné; názvy sloupců a cílových tabulek se nevydávají za jejich jména. CHECK se v tomto řetězci nedeklaruje. FK sama nezajišťuje ověření vlastníka aplikačního requestu.

| Revize / tabulka | Druh / jméno | Sloupce | Odkaz / mazání / jedinečnost | Řádky |
|---|---|---|---|---|
| 0018 / `insulin_pen_subtypes` | FK / `fk_insulin_pen_subtypes_user_id` | `user_id` | users.id; CASCADE | 56–60 |
| 0018 / `insulin_pen_subtypes` | PK / `pk_insulin_pen_subtypes` | `id` | — | 61–61 |
| 0018 / `insulin_pen_subtypes` | UNIQUE / `uq_insulin_pen_subtypes_user_name` | `user_id, insulin_name` | — | 62–65 |
| 0018 / `insulin_pen_subtypes` | INDEX / `ix_insulin_pen_subtypes_user_id` | `user_id` | unique=False | 67–71 |
| 0020 / `meal_protocols` | PK / `bez jména` | `id` | — | 66–66 |
| 0020 / `meal_protocols` | FK / `bez jména` | `user_id` | users.id; CASCADE | 67–67 |
| 0020 / `meal_protocols` | FK / `bez jména` | `meal_id` | meals.id; SET NULL | 68–68 |
| 0020 / `meal_protocols` | FK / `bez jména` | `meal_event_id` | meal_events.id; SET NULL | 69–69 |
| 0020 / `bolus_suggestions` | PK / `bez jména` | `id` | — | 105–105 |
| 0020 / `bolus_suggestions` | FK / `bez jména` | `user_id` | users.id; CASCADE | 106–106 |
| 0020 / `bolus_suggestions` | FK / `bez jména` | `meal_protocol_id` | meal_protocols.id; SET NULL | 107–107 |
| 0020 / `bolus_suggestions` | FK / `bez jména` | `meal_id` | meals.id; SET NULL | 108–108 |
| 0020 / `meal_protocols` | INDEX / `ix_meal_protocols_user_meal` | `user_id, meal_id` | unique=False | 71–71 |
| 0020 / `meal_protocols` | INDEX / `ix_meal_protocols_user_created` | `user_id, created_at` | unique=False | 72–72 |
| 0020 / `meal_protocols` | INDEX / `uq_meal_protocols_meal_event` | `meal_event_id` | unique=True | 73–73 |
| 0020 / `bolus_suggestions` | INDEX / `ix_bolus_suggestions_user` | `user_id, created_at` | unique=False | 110–110 |

## Přesné pořadí 24 DDL kroků

Pořadí je podle těl funkcí, nikoli podle souhrnné věty v docstringu. Tato tabulka je popis, příkazy nebyly vykonány.

| Revize / směr | Pořadí | Operace | Cíl | Řádky |
|---|---:|---|---|---|
| 0016 / upgrade | 1 | `drop_column` | `user_profiles.insulin_type` | 22–22 |
| 0016 / downgrade | 1 | `add_column` | `user_profiles.insulin_type` | 26–29 |
| 0017 / upgrade | 1 | `add_column` | `user_profiles.rapid_insulin_subtype` | 31–34 |
| 0017 / downgrade | 1 | `drop_column` | `user_profiles.rapid_insulin_subtype` | 38–38 |
| 0018 / upgrade | 1 | `create_table` | `insulin_pen_subtypes` | 42–66 |
| 0018 / upgrade | 2 | `create_index` | `ix_insulin_pen_subtypes_user_id` | 67–71 |
| 0018 / upgrade | 3 | `drop_column` | `user_profiles.rapid_insulin_subtype` | 74–74 |
| 0018 / downgrade | 1 | `add_column` | `user_profiles.rapid_insulin_subtype` | 79–82 |
| 0018 / downgrade | 2 | `drop_index` | `ix_insulin_pen_subtypes_user_id` | 84–84 |
| 0018 / downgrade | 3 | `drop_table` | `insulin_pen_subtypes` | 85–85 |
| 0019 / upgrade | 1 | `add_column` | `insulin_doses.insulin_subtype` | 42–45 |
| 0019 / downgrade | 1 | `drop_column` | `insulin_doses.insulin_subtype` | 49–49 |
| 0020 / upgrade | 1 | `create_table` | `meal_protocols` | 26–70 |
| 0020 / upgrade | 2 | `create_index` | `ix_meal_protocols_user_meal` | 71–71 |
| 0020 / upgrade | 3 | `create_index` | `ix_meal_protocols_user_created` | 72–72 |
| 0020 / upgrade | 4 | `create_index` | `uq_meal_protocols_meal_event` | 73–73 |
| 0020 / upgrade | 5 | `create_table` | `bolus_suggestions` | 75–109 |
| 0020 / upgrade | 6 | `create_index` | `ix_bolus_suggestions_user` | 110–110 |
| 0020 / downgrade | 1 | `drop_index` | `ix_bolus_suggestions_user` | 114–114 |
| 0020 / downgrade | 2 | `drop_table` | `bolus_suggestions` | 115–115 |
| 0020 / downgrade | 3 | `drop_index` | `uq_meal_protocols_meal_event` | 116–116 |
| 0020 / downgrade | 4 | `drop_index` | `ix_meal_protocols_user_created` | 117–117 |
| 0020 / downgrade | 5 | `drop_index` | `ix_meal_protocols_user_meal` | 118–118 |
| 0020 / downgrade | 6 | `drop_table` | `meal_protocols` | 119–119 |

## Revizní deklarace a importy: 31 záznamů

Dvacet revizních hodnot a jedenáct importovaných namespace. Dialektový postgresql slouží pro JSONB, není vlastní funkce nebo další medicínský algoritmus.

| Revize / deklarace | Hodnota | Význam | Řádek |
|---|---|---|---|
| 0016 / `revision` | `0016` | Revizní uzel Alembic, ne verze celé aplikace nebo čas nasazení. | 15 |
| 0016 / `down_revision` | `0015` | Přímý předchůdce řetězce. | 16 |
| 0016 / `branch_labels` | `None` | Žádné vlastní větvové označení. | 17 |
| 0016 / `depends_on` | `None` | Žádná další explicitní závislost mimo předchůdce. | 18 |
| 0016 / `op` | `alembic.op` | Externí Alembic operační fasáda. | 12 |
| 0016 / `sa` | `sqlalchemy` | Externí namespace typů a omezení SQLAlchemy. | 13 |
| 0017 / `revision` | `0017` | Revizní uzel Alembic, ne verze celé aplikace nebo čas nasazení. | 24 |
| 0017 / `down_revision` | `0016` | Přímý předchůdce řetězce. | 25 |
| 0017 / `branch_labels` | `None` | Žádné vlastní větvové označení. | 26 |
| 0017 / `depends_on` | `None` | Žádná další explicitní závislost mimo předchůdce. | 27 |
| 0017 / `op` | `alembic.op` | Externí Alembic operační fasáda. | 21 |
| 0017 / `sa` | `sqlalchemy` | Externí namespace typů a omezení SQLAlchemy. | 22 |
| 0018 / `revision` | `0018` | Revizní uzel Alembic, ne verze celé aplikace nebo čas nasazení. | 34 |
| 0018 / `down_revision` | `0017` | Přímý předchůdce řetězce. | 35 |
| 0018 / `branch_labels` | `None` | Žádné vlastní větvové označení. | 36 |
| 0018 / `depends_on` | `None` | Žádná další explicitní závislost mimo předchůdce. | 37 |
| 0018 / `op` | `alembic.op` | Externí Alembic operační fasáda. | 31 |
| 0018 / `sa` | `sqlalchemy` | Externí namespace typů a omezení SQLAlchemy. | 32 |
| 0019 / `revision` | `0019` | Revizní uzel Alembic, ne verze celé aplikace nebo čas nasazení. | 34 |
| 0019 / `down_revision` | `0018` | Přímý předchůdce řetězce. | 35 |
| 0019 / `branch_labels` | `None` | Žádné vlastní větvové označení. | 36 |
| 0019 / `depends_on` | `None` | Žádná další explicitní závislost mimo předchůdce. | 37 |
| 0019 / `op` | `alembic.op` | Externí Alembic operační fasáda. | 31 |
| 0019 / `sa` | `sqlalchemy` | Externí namespace typů a omezení SQLAlchemy. | 32 |
| 0020 / `revision` | `0020` | Revizní uzel Alembic, ne verze celé aplikace nebo čas nasazení. | 19 |
| 0020 / `down_revision` | `0019` | Přímý předchůdce řetězce. | 20 |
| 0020 / `branch_labels` | `None` | Žádné vlastní větvové označení. | 21 |
| 0020 / `depends_on` | `None` | Žádná další explicitní závislost mimo předchůdce. | 22 |
| 0020 / `op` | `alembic.op` | Externí Alembic operační fasáda. | 14 |
| 0020 / `sa` | `sqlalchemy` | Externí namespace typů a omezení SQLAlchemy. | 15 |
| 0020 / `postgresql` | `sqlalchemy.dialects.postgresql` | Externí dialektový namespace pro JSONB, nikoli vlastní funkce. | 16 |

## Parametry, pole a role

Deset funkcí má dohromady nula formálních parametrů. Každý vlastník je vypsaný ve své kartě. Vlastní callbackové, lambda nebo zachycené role zde nejsou. `sa.Column`, `sa.text`, `sa.func.now` a constraint konstruktory jsou externí callee. Sloupcové a modulové deklarace výše nenavyšují počet vlastních raw funkcí.

<a id="neprovedene-priklady"></a>
## Neprovedené příklady

Všech 40 scénářů je **NOT_EXECUTED**. Vstupy jsou syntetické; nejde o pacientská data, instrukce k provedení SQL na skutečné instanci nebo potvrzení léčebné vhodnosti.

| ID / revize | Syntetický vstup nebo stav | Očekávaný význam | Stav |
|---|---|---|---|
| <a id="mig0016-0020-not-01"></a>`MIG0016-0020-NOT-01` / 0016 | Profil má před upgradem vyplněný insulin_type | Drop sloupce může hodnotu odstranit; nullable není důkaz prázdného pole. | NOT_EXECUTED |
| <a id="mig0016-0020-not-02"></a>`MIG0016-0020-NOT-02` / 0016 | Řetězec 0015→0016→0015 | Downgrade přidá nullable String(50), ne původní uložený text. | NOT_EXECUTED |
| <a id="mig0016-0020-not-03"></a>`MIG0016-0020-NOT-03` / 0016 | Downgrade nad již přítomným insulin_type | Funkce nemá existence guard; kolize se nezachytává. | NOT_EXECUTED |
| <a id="mig0016-0020-not-04"></a>`MIG0016-0020-NOT-04` / 0016 | Offline kontext | Emitování DDL samo nepotvrzuje odstranění na skutečné DB. | NOT_EXECUTED |
| <a id="mig0016-0020-not-05"></a>`MIG0016-0020-NOT-05` / 0016 | Současný profil po všech novějších revizích | Neobsahuje historický insulin_type; aktuální typ se nečte z tohoto profilového pole. | NOT_EXECUTED |
| <a id="mig0016-0020-not-06"></a>`MIG0016-0020-NOT-06` / 0016 | Starý komentář bez ztráty dat | Vykládat jen strukturální přidání; žádná záloha ani obnovení obsahu není ve funkci. | NOT_EXECUTED |
| <a id="mig0016-0020-not-07"></a>`MIG0016-0020-NOT-07` / 0017 | Upgrade do přechodné revize 0017 | Přibude nullable rapid_insulin_subtype bez defaultu; žádná osobní volba se automaticky nezapíše. | NOT_EXECUTED |
| <a id="mig0016-0020-not-08"></a>`MIG0016-0020-NOT-08` / 0017 | Jiný text než seznam v docstringu | Samotné String(50) jej doménově nevylučuje; není DDL enum/CHECK. | NOT_EXECUTED |
| <a id="mig0016-0020-not-09"></a>`MIG0016-0020-NOT-09` / 0017 | Downgrade s vyplněnou globální volbou | Drop_column může její hodnotu ztratit; nevytvoří perové mapování. | NOT_EXECUTED |
| <a id="mig0016-0020-not-10"></a>`MIG0016-0020-NOT-10` / 0017 | Průchod 0017→0018 | Následující revize odstraní globální sloupec; 0017 není dnešní endpoint pro nastavení pera. | NOT_EXECUTED |
| <a id="mig0016-0020-not-11"></a>`MIG0016-0020-NOT-11` / 0018 | Upgrade s globální volbou v profilu | Vytvoří mapovací tabulku a odstraní sloupec bez jeho datového kopírování. | NOT_EXECUTED |
| <a id="mig0016-0020-not-12"></a>`MIG0016-0020-NOT-12` / 0018 | Dvě pera stejného uživatele s různými názvy | UNIQUE(user_id,insulin_name) dovoluje různé názvy; DDL nevybírá fyzický sériový kód. | NOT_EXECUTED |
| <a id="mig0016-0020-not-13"></a>`MIG0016-0020-NOT-13` / 0018 | Dva řádky se stejným user_id a insulin_name | Constraint nepřipustí druhou shodnou dvojici; select-then-insert API musí případný souběh obsloužit samo. | NOT_EXECUTED |
| <a id="mig0016-0020-not-14"></a>`MIG0016-0020-NOT-14` / 0018 | Příchozí API subtype aspart | Dnešní API trimuje/lower a normalizuje alias na novorapid; nevykonává to migrace. | NOT_EXECUTED |
| <a id="mig0016-0020-not-15"></a>`MIG0016-0020-NOT-15` / 0018 | Smazání aktuální mapy pera | Nemění uložený per-dose subtype touto migrací; fallback může být důležitý pro staré NULL dávky. | NOT_EXECUTED |
| <a id="mig0016-0020-not-16"></a>`MIG0016-0020-NOT-16` / 0018 | Downgrade tabulky s dvěma různými mapováními | Nejprve se přidá nullable profilový sloupec, pak index/table drop; žádné pravidlo sloučení map do jednoho textu není. | NOT_EXECUTED |
| <a id="mig0016-0020-not-17"></a>`MIG0016-0020-NOT-17` / 0018 | Update řádku bez explicitního updated_at | Insert server_default now() sám není on-update trigger; dnešní API čas mění výslovně. | NOT_EXECUTED |
| <a id="mig0016-0020-not-18"></a>`MIG0016-0020-NOT-18` / 0019 | Upgrade nad historickými dávkami | Přibude nullable subtype; komentářové UPDATE se samo neprovede. | NOT_EXECUTED |
| <a id="mig0016-0020-not-19"></a>`MIG0016-0020-NOT-19` / 0019 | Nový item s neprázdným subtype a jinou mapou pera | resolve_insulin_subtype vrací první truthy item hodnotu před mapou. | NOT_EXECUTED |
| <a id="mig0016-0020-not-20"></a>`MIG0016-0020-NOT-20` / 0019 | Item subtype prázdný řetězec | Resolver použije or a může vzít mapu pera; nejde o kontrolu pouze is not None. | NOT_EXECUTED |
| <a id="mig0016-0020-not-21"></a>`MIG0016-0020-NOT-21` / 0019 | Starší NULL dávka po změně aktuální mapy | IOB může číst aktuální perový fallback; není to důkaz historicky použitého typu. | NOT_EXECUTED |
| <a id="mig0016-0020-not-22"></a>`MIG0016-0020-NOT-22` / 0019 | Dávka s neznámým neprázdným subtype | Při IOB se vybere tento subtype před mapou; parametrický helper pak může použít default tabulky, ne znovu detekovat název. | NOT_EXECUTED |
| <a id="mig0016-0020-not-23"></a>`MIG0016-0020-NOT-23` / 0019 | Downgrade s vyplněnými snapshoty | Odstraní sloupec a jeho informaci; zbytek dávkových řádků tato funkce nemaže. | NOT_EXECUTED |
| <a id="mig0016-0020-not-24"></a>`MIG0016-0020-NOT-24` / 0019 | Opětovný upgrade po downgrade | Bez zálohy se původní subtype nezrekonstruuje; nový nullable sloupec není obnovený obsah. | NOT_EXECUTED |
| <a id="mig0016-0020-not-25"></a>`MIG0016-0020-NOT-25` / 0020 | První upgrade po 0019 | Vyžádá dvě tabulky a čtyři indexy; nevytvoří pacientský protokol nebo dávku. | NOT_EXECUTED |
| <a id="mig0016-0020-not-26"></a>`MIG0016-0020-NOT-26` / 0020 | Dva protokoly stejného nenulového meal_event_id | unique=True index je jen nad meal_event_id; user_id není další část jeho klíče. | NOT_EXECUTED |
| <a id="mig0016-0020-not-27"></a>`MIG0016-0020-NOT-27` / 0020 | Chybějící katalogové jídlo odstraněné přes FK | SET NULL chrání existenci protokolu/návrhu vůči smazání odkazovaného katalogového řádku; neprokazuje autorizaci. | NOT_EXECUTED |
| <a id="mig0016-0020-not-28"></a>`MIG0016-0020-NOT-28` / 0020 | actions vynechané proti explicitnímu SQL NULL | Serverový default [] se týká vynechání; explicitní SQL NULL odporuje NOT NULL. | NOT_EXECUTED |
| <a id="mig0016-0020-not-29"></a>`MIG0016-0020-NOT-29` / 0020 | guardrails_triggered explicitně SQL NULL | Pole je nullable i přes default []; NULL nelze zaměnit s prázdným seznamem. | NOT_EXECUTED |
| <a id="mig0016-0020-not-30"></a>`MIG0016-0020-NOT-30` / 0020 | tar_episode explicitně NULL proti false | Oba stavy je třeba rozlišit; výchozí false není doložené měření. | NOT_EXECUTED |
| <a id="mig0016-0020-not-31"></a>`MIG0016-0020-NOT-31` / 0020 | suggested_dose=0 | Povinný Float nemá default; nula je konkrétní výsledek, ne chybějící hodnota. | NOT_EXECUTED |
| <a id="mig0016-0020-not-32"></a>`MIG0016-0020-NOT-32` / 0020 | Přijatý plán actual_dose bez pozdějšího observed_dose | Nelze z něj tvrdit fyzicky aplikovanou dávku. observed_dose je až pozdější oddělené pole. | NOT_EXECUTED |
| <a id="mig0016-0020-not-33"></a>`MIG0016-0020-NOT-33` / 0020 | Dnešní nový build_protocol se starším jídlem | Writer explicitně nastaví created_at=meal_ts; insert default now() proto není vždy čas sestavení. | NOT_EXECUTED |
| <a id="mig0016-0020-not-34"></a>`MIG0016-0020-NOT-34` / 0020 | Downgrade se všemi indexy | Nejdřív index a tabulka návrhů, potom tři indexy a tabulka protokolů; obsah se nearchivuje. | NOT_EXECUTED |
| <a id="mig0016-0020-not-35"></a>`MIG0016-0020-NOT-35` / chain | Dva ruční migrační procesy | Tyto moduly nemají místní zámek ani retry; startup wrapper koordinuje pouze spolupracující procesy. | NOT_EXECUTED |
| <a id="mig0016-0020-not-36"></a>`MIG0016-0020-NOT-36` / chain | Hlavičkové DIA/peak a skutečná dnešní konfigurace | Čísla v historickém komentáři se nevykonávají migrací a nejsou osobní léčebný pokyn ani důkaz aktuálních parametrů uživatele. | NOT_EXECUTED |
| <a id="mig0016-0020-not-37"></a>`MIG0016-0020-NOT-37` / 0020 | Dva protokoly s `meal_event_id=NULL` | PostgreSQL unique index bez `NULLS NOT DISTINCT` dovoluje více NULL; jedinečnost se týká shodných nenulových hodnot. | NOT_EXECUTED |
| <a id="mig0016-0020-not-38"></a>`MIG0016-0020-NOT-38` / 0018 | Nové perové mapování s neexistujícím `user_id` | FK na `users.id` má vložení odmítnout; CASCADE popisuje pozdější smazání vlastníka, ne vytvoření osiřelého řádku. | NOT_EXECUTED |
| <a id="mig0016-0020-not-39"></a>`MIG0016-0020-NOT-39` / 0020 | Vložení `bolus_suggestions` bez `suggested_dose` | Povinný Float bez defaultu vede při skutečném online zápisu k NOT NULL chybě; migrace žádnou náhradní dávku nedopočítá. | NOT_EXECUTED |
| <a id="mig0016-0020-not-40"></a>`MIG0016-0020-NOT-40` / 0020 | Smazání `meal_protocols` řádku, na který odkazuje návrh | FK `meal_protocol_id` používá SET NULL: návrh se touto vazbou automaticky nesmaže a odkaz se uvolní. | NOT_EXECUTED |

## Současné navazující chování

Pens API dnes normalizuje aliasy a ukládá aktuální mapu pera. Dávkové služby resolverem volí item→map a repository ukládá per-dose text. IOB má samostatnou prioritu i účinné parametry. U protokolu je aktivní inline návaznost po commitu; vyhodnocení může zapsat NULL jako nelze posoudit. Návrh, přijatý plán a pozdější observed dávka jsou různé záznamy. Tato reference tím nedokumentuje celé klinické algoritmy znovu.

Viz [správa per](../../uzivatel/sprava-inzulinovych-per.md), [nastavení IOB](../../uzivatel/nastaveni-iob.md), [IOB](../../medicina/iob.md), [protokol jídla](../../technika/protokol-jidla.md) a [technický tok tohoto řetězce](../../technika/migrace-typu-inzulinu-a-navrhu-0016-0020.md).
