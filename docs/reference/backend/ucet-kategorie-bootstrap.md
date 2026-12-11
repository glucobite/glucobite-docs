# Reference uživatele a výchozích kategorií

Vlastník oblasti: backend. Stav: úplný zdrojový a významový přezkum 24.10.2026. Deset zachovaných raw ID a deset nových individuálních významů, žádné callback/event role. [Technický kontext](../../technika/ucet-kategorie-bootstrap.md).

<a id="SYMBOL-60df0f6f5895b404"></a>

## `UserRepository`

`SYMBOL-60df0f6f5895b404` · `backend/repositories/user_repo.py:9–52` · SHA256 `71338ea61d8e079717492e7d178e3610325662a9fa520d5729f5dc8ffb3fc582`

```python
class UserRepository:
```

**Účel:** Seskupuje základní vyhledání, vytvoření a počet uživatelů pro AuthService.

**Vstupy:** Sdílená AsyncSession db; metody přijímají explicitní ID, email, username a již vytvořený hash.

**Výstup:** Instance s db; návraty jednotlivých metod User/None nebo int.

**Postup:** Používá SQLAlchemy select pro tři lookupy a count; create dělá add, flush a refresh. Třída sama nepřidává auth dependency, vlastnictví calleru ani is_active filtr.

**Vedlejší účinky:** Metody mohou číst a měnit sdílenou session; commit/rollback zde není. Konstrukce sama DB nevolá.

**Chyby a meze:** Docstring all SQL only here není globální záruka: současné jiné moduly rovněž obsahují User select/update/delete. Nejde o autentizační, validační nebo password-hashing službu.

**Volající:** AuthService.__init__ vytváří repository, login/register/register_study/refresh/get_current_user_from_token používají konkrétní metody.

**Čas a souběh:** Bez cache, hodin nebo vlastního zámku; transakční životní cyklus řídí caller. Nepřisuzovat izolaci dat pouze přítomnosti repository třídy.

**Závislosti:** User; AsyncSession; select; metody get_by_id/email/username/create/count.

<a id="SYMBOL-5e6a4beab3e7b6c3"></a>

## `UserRepository.__init__`

`SYMBOL-5e6a4beab3e7b6c3` · `backend/repositories/user_repo.py:12–13` · SHA256 `71338ea61d8e079717492e7d178e3610325662a9fa520d5729f5dc8ffb3fc582`

```python
def __init__(self, db: AsyncSession) -> None:
```

**Účel:** Uloží session, kterou budou používat všechny další operace repository.

**Vstupy:** self a AsyncSession db od calleru.

**Výstup:** None; self.db odkazuje na předaný objekt.

**Postup:** Jedno přiřazení self.db=db, bez vytvoření nové session nebo spojení.

**Vedlejší účinky:** Změna instance v paměti; bez dotazu/commitu.

**Chyby a meze:** Bez kontroly typu, stavu transakce nebo identity uživatele. Nepřevádí session na samostatnou transakci.

**Volající:** AuthService.__init__ ř.75.

**Čas a souběh:** Synchronní; stejný předaný objekt se sdílí s dalšími repository službami AuthService. Žádné vlastnictví nebo souběhová záruka navíc.

**Závislosti:** AsyncSession typová anotace; předaná db.

<a id="SYMBOL-0c39fb732a9867e0"></a>

## `UserRepository.get_by_id`

`SYMBOL-0c39fb732a9867e0` · `backend/repositories/user_repo.py:15–17` · SHA256 `71338ea61d8e079717492e7d178e3610325662a9fa520d5729f5dc8ffb3fc582`

```python
async def get_by_id(self, user_id: int) -> Optional[User]:
```

**Účel:** Vyhledá uživatelský ORM řádek podle explicitního ID.

**Vstupy:** user_id:int a self.db.

**Výstup:** User nebo None přes scalar_one_or_none.

**Postup:** SELECT User WHERE User.id==user_id, await db.execute, scalar_one_or_none. Nefiltruje is_active.

**Vedlejší účinky:** DB čtení sdílenou session; podle její konfigurace mu může předcházet autoflush. Bez vlastního commitu.

**Chyby a meze:** DB/typové chyby propagují bez rollback/catch. Výsledek sám nepotvrzuje platný token, aktivní účet ani oprávnění calleru.

**Volající:** AuthService.refresh ř.323; AuthService.get_current_user_from_token ř.513. Oba následně odmítají chybějící/neaktivní User.

**Čas a souběh:** Bez stáří nebo pořadového stavu; přesné čtení ID, žádný uživatelský seznam nebo tenant filtr odlišný od explicitního klíče.

**Závislosti:** User.id; SQLAlchemy select; AsyncSession.execute; Result.scalar_one_or_none.

<a id="SYMBOL-1dce417c197e4a99"></a>

## `UserRepository.get_by_email`

`SYMBOL-1dce417c197e4a99` · `backend/repositories/user_repo.py:19–23` · SHA256 `71338ea61d8e079717492e7d178e3610325662a9fa520d5729f5dc8ffb3fc582`

```python
async def get_by_email(self, email: str) -> Optional[User]:
```

**Účel:** Najde uživatelský řádek podle lowercase vstupního emailu.

**Vstupy:** email:str a self.db.

**Výstup:** User nebo None; inactive řádek je také přípustný výsledek.

**Postup:** Porovná User.email==email.lower(), provede SELECT a scalar_one_or_none. Nedělá strip, casefold, ověření formátu ani potvrzení vlastnictví adresy.

**Vedlejší účinky:** DB čtení přes předanou session; bez tokenů, logování nebo commitu v metodě.

**Chyby a meze:** None/cizí typ může selhat na lower; DB chyba nebo více výsledků propaguje. Lowercase vstupu není normalizace starších uložených smíšených adres přímo v dotazu.

**Volající:** AuthService.login ř.91 a register/register_study ř.163/253. Login dále kontroluje hash a is_active; registrační duplicate větev používá existenci i neaktivního účtu.

**Čas a souběh:** Bez čerstvosti nebo účtové dependency. Tato metoda sama neslibuje neenumeraci; stejnou odpověď/dummy hash řeší konkrétní registrační caller.

**Závislosti:** User.email; str.lower; select; scalar_one_or_none.

<a id="SYMBOL-1d15b363ffa5ffd3"></a>

## `UserRepository.get_by_username`

`SYMBOL-1d15b363ffa5ffd3` · `backend/repositories/user_repo.py:25–29` · SHA256 `71338ea61d8e079717492e7d178e3610325662a9fa520d5729f5dc8ffb3fc582`

```python
async def get_by_username(self, username: str) -> Optional[User]:
```

**Účel:** Vyhledá uživatelský řádek podle lowercase uživatelského jména.

**Vstupy:** username:str a self.db.

**Výstup:** User nebo None přes scalar_one_or_none.

**Postup:** SELECT User WHERE username==username.lower(); bez trimu, Unicode casefold nebo is_active filtru.

**Vedlejší účinky:** DB čtení, bez změny přihlašovacího stavu nebo commitu.

**Chyby a meze:** Chyby lower/execute/scalar_one_or_none nejsou zachyceny. Případná unikátnost je deklarace modelu, nikoli validační guard této metody.

**Volající:** V cíleném hledání backend router/service/repository source nebylo nalezeno přímé aktivní vlastní volání. Aktuální login je přes email.

**Čas a souběh:** Deklarovaný dostupný helper bez vlastního časového stavu; jeho existence nedokládá aktivní username přihlášení.

**Závislosti:** User.username; select; str.lower; AsyncSession.

<a id="SYMBOL-6ca0bf0b092ed0fd"></a>

## `UserRepository.create`

`SYMBOL-6ca0bf0b092ed0fd` · `backend/repositories/user_repo.py:31–47` · SHA256 `71338ea61d8e079717492e7d178e3610325662a9fa520d5729f5dc8ffb3fc582`

```python
async def create(
        self,
        email: str,
        username: str,
        hashed_password: str,
        is_admin: bool = False,
    ) -> User:
```

**Účel:** Přidá nový User z předaných identifikačních polí a hashe a zpřístupní jeho DB hodnoty calleru.

**Vstupy:** email:str, username:str, hashed_password:str, is_admin:bool=False; sdílená session.

**Výstup:** User po flush a refresh, dosud bez vlastního commitu.

**Postup:** Vytvoří User s email.lower a username.lower, hash a is_admin předá beze změny; db.add, await flush, await refresh a návrat.

**Vedlejší účinky:** Zápis do session a DB flush, následné DB čtení. Nemění hash, nevytváří profil/kategorie ani token sám.

**Chyby a meze:** Nevyhledává duplicitu, neověřuje formát/hash/heslovou politiku ani oprávnění nastavit is_admin. Unique a další DB chyby propagují; vlastní rollback/catch není. Flush/refresh není potvrzení trvalého dokončení registrace.

**Volající:** AuthService.register ř.180 a register_study ř.267 předají hash z hash_password_async a is_admin=False. Poté přejmenují username, přidají profil/kategorie/parametry/audit a commitují vlastní celek.

**Čas a souběh:** Bez časového argumentu; timestamps/defaulty pocházejí z User modelu/DB. Sdílí caller transakci a nechrání check-existing/create závod vlastním lockem nebo upsertem.

**Závislosti:** User; str.lower; db.add/flush/refresh; AuthService registrační workflow.

<a id="SYMBOL-b843cb278d270c89"></a>

## `UserRepository.count`

`SYMBOL-b843cb278d270c89` · `backend/repositories/user_repo.py:49–52` · SHA256 `71338ea61d8e079717492e7d178e3610325662a9fa520d5729f5dc8ffb3fc582`

```python
async def count(self) -> int:
```

**Účel:** Vrátí celkový počet řádků users.

**Vstupy:** Pouze self.db.

**Výstup:** int podle anotace, vrácená scalar_one hodnota COUNT(*).

**Postup:** Lokálně importuje func a select jako sa_select; SELECT count() FROM User; await execute a scalar_one.

**Vedlejší účinky:** DB agregace ve sdílené session; bez commitu nebo změny řádků vlastní logikou.

**Chyby a meze:** Bez catch, filtru aktivních účtů, owneru nebo práv. Celkový počet není počet aktivních/ověřených uživatelů.

**Volající:** V cíleném backend hledání nebyl nalezen přímý aktivní vlastní caller UserRepository.count.

**Čas a souběh:** Okamžik/count odpovídá transakčnímu snapshotu caller session; není trvalý čítač, cache ani počet za časové období.

**Závislosti:** SQLAlchemy func.count; lokální alias sa_select; User; Result.scalar_one.

<a id="SYMBOL-0731a5bace585248"></a>

## `build_default_meal_categories`

`SYMBOL-0731a5bace585248` · `backend/services/user_bootstrap_service.py:42–54` · SHA256 `fca1495051bb33981641bc5f425f96a1a3d2a3505a8951c0802afaf61143f9d4`

```python
def build_default_meal_categories(user_id: int) -> list[MealCategory]:
```

**Účel:** Sestaví šest nových ORM objektů výchozích kategorií pro zadaného uživatele.

**Vstupy:** user_id:int; modulová DEFAULT_MEAL_CATEGORIES s šesti štítky a pevnými normalizovanými názvy/barvami/ikonami/pořadím1..6.

**Výstup:** list[MealCategory] délky 6 při současné konstantě; objekty nejsou touto funkcí přidány do session.

**Postup:** List comprehension pro každý dict vytvoří MealCategory(user_id,name,name_normalized,color,icon,sort_order). Žádné lookupy, normalizace textu za běhu nebo vytvoření jídel.

**Vedlejší účinky:** Alokace ORM objektů v paměti; žádné execute/add/flush/commit.

**Chyby a meze:** Neověřuje existenci uživatele, duplicity nebo konzistenci upravené konstanty. Chyby konstrukce/klíčů propagují. Štítek Rychlé CU není vložené jídlo nebo sacharidová dávka.

**Volající:** add_default_meal_categories; další přímý aktivní caller nenalezen.

**Čas a souběh:** Každé volání vytváří novou sadu objektů bez hodin; případné defaulty is_active/timestamp/ID se uplatní podle modelu až v příslušné ORM/DB fázi.

**Závislosti:** DEFAULT_MEAL_CATEGORIES; MealCategory konstruktor/model defaulty.

<a id="SYMBOL-83bf8939708f065c"></a>

## `add_default_meal_categories`

`SYMBOL-83bf8939708f065c` · `backend/services/user_bootstrap_service.py:57–66` · SHA256 `fca1495051bb33981641bc5f425f96a1a3d2a3505a8951c0802afaf61143f9d4`

```python
def add_default_meal_categories(db: AsyncSession, user_id: int) -> int:
```

**Účel:** Zařadí výchozí kategorie do callerovy otevřené session bez vlastního potvrzení transakce.

**Vstupy:** AsyncSession db, explicitní user_id:int.

**Výstup:** int len(cats), nyní 6; počet zařazených objektů, nikoli zde commitnutých řádků.

**Postup:** Zavolá build_default_meal_categories a pro každý cat db.add; vrátí délku seznamu. Nemá existenci/count guard.

**Vedlejší účinky:** Pending ORM objekty v téže session; bez await/flush/commit/rollback nebo query.

**Chyby a meze:** Není sám idempotentní upsert. Opakované přidání pro stejného uživatele může později skončit unique chybou. Chyby konstrukce/add propagují bez vlastního catch.

**Volající:** AuthService.register ř.203, register_study ř.290 a ensure_default_meal_categories ř.86. Registrace commitují po dalších součástích účtu.

**Čas a souběh:** Synchronní sestavení pending sady; neizoluje svou práci od ostatních změn session a nerozhoduje čas potvrzení.

**Závislosti:** build_default_meal_categories; db.add; caller commit.

<a id="SYMBOL-b9223b3f97008aec"></a>

## `ensure_default_meal_categories`

`SYMBOL-b9223b3f97008aec` · `backend/services/user_bootstrap_service.py:69–98` · SHA256 `fca1495051bb33981641bc5f425f96a1a3d2a3505a8951c0802afaf61143f9d4`

```python
async def ensure_default_meal_categories(db: AsyncSession, user_id: int) -> int:
```

**Účel:** Doplní výchozí sadu pouze uživateli, který nemá žádný řádek kategorií, a pokusí se ji commitnout.

**Vstupy:** AsyncSession db a explicitní user_id:int; započítávají se i inactive kategorie.

**Výstup:** 0 pokud existuje alespoň jedna kategorie nebo commit vyhodil zachycený IntegrityError; jinak len(DEFAULT_MEAL_CATEGORIES), nyní 6 po commitu a info logu.

**Postup:** SELECT count meal_categories WHERE user_id; při (scalar or0)>0 return 0. Jinak add_default_meal_categories mimo try; v try jen await commit. IntegrityError→await rollback, info race a return 0. Úspěch→info backfilled a návrat 6; bez refresh.

**Vedlejší účinky:** SELECT a případné přidání/commit celé sdílené session; při zachycené integritě rollback celé session, nikoli savepoint jen kategorií. Info logování technické události.

**Chyby a meze:** Fail-open je úzké: chytá jen IntegrityError z commit bloku. SELECT, případný autoflush, konstrukce/add, jiné commit chyby, rollback a logger chyby nejsou zde potlačeny. Zachycená integrita se nerozlišuje podle constraintu/tables a není výhradně potvrzený závod kategorií.

**Volající:** MealCategoryService.list_active ř.30 pouze pokud jeho aktivní list byl prázdný. Při kladném výsledku znovu list načte; při 0 vrací původní list.

**Čas a souběh:** Sekvenčně neobnoví smazané/inactive ani nedoplní částečnou sadu s alespoň jedním řádkem. SELECT/add není atomický; unique(user_id,name_normalized) z modelu je případná souběhová hranice. Nemá vlastní zámek nebo oddělenou transakci.

**Závislosti:** MealCategory; func.count/select; add_default_meal_categories; IntegrityError; db.commit/rollback; logger.info.

[Index reference](../README.md). Všech deset definic je přezkoumáno zdrojově;registrace,DB a autentizační scénáře se v tomto bloku nevykonávaly.
