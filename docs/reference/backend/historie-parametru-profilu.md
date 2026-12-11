# Historie parametrů profilu: úplná reference

[Technické souvislosti](../../technika/historie-parametru-profilu.md) · [Profil a parametry](../../uzivatel/profil-a-mereni.md)

Čtrnáct vlastních definic modelu, čtečky a migrace 0104 má samostatný význam. Generované dataclass/ORM metody nejsou přičítány jako vlastní napsané funkce. Přezkum je statický; databáze, migrace a listener se tím nespouštějí. Aktuální modelová delta zachovává všech osm původních modelových ID a přidává filtr 36 klíčů budoucí historie nastavení; zbývajících šest definic čtečky/migrace se nepřebírá podruhé. [Přesná pole, klíče a hranice filtru](historie-parametru-allowlist.md).

<a id="symbol-c4ec2c2a91d8ec56"></a>
## `UserProfileHistory`

**ID:** `SYMBOL-c4ec2c2a91d8ec56` · **Zdroj:** `backend/models/user_profile_history.py:104`

```python
class UserProfileHistory(Base):
```

**Účel:** Uchovává jednu pozorovanou změnu nebo počáteční stav jednoho pole uživatelského profilu či nastavení.

**Vstupy:** 14 mapovaných sloupců; vlastník user_id, entita a field, stará/nová JSONB hodnota, druh změny, původ, aktér a časové údaje.

**Výstup:** ORM objekt tabulky user_profile_history; nemá vlastní explicitní konstruktor.

**Postup a větve:** Deklaruje BigInteger PK, vlastnickou FK s CASCADE, actor FK se SET NULL a neunikátní index user_id/entity/field/changed_at. JSONB používá none_as_null=True.

**Vedlejší účinky:** Samotná konstrukce neprovádí SQL; při flush může vzniknout historický řádek v téže Session.

**Chyby a meze:** Typy, délky a FK ověřuje také pozdější DB zápis; model sám nezaručuje úplnou historii nebo platnost klinického nastavení.

**Skutečné návaznosti:** _radek a ORM before_flush; čtení profile_history, export darování a registr vlastnických dat pro export/výmaz.

**Čas a souběh:** changed_at má serverový default nynějšího času, avšak zachytávač předává vlastní UTC čas; append-only je aplikační konvence, nikoli trigger nebo zákaz SQL UPDATE.

<a id="symbol-3918915410bd5f5c"></a>
## `json_hodnota`

**ID:** `SYMBOL-3918915410bd5f5c` · **Zdroj:** `backend/models/user_profile_history.py:142`

```python
def json_hodnota(v: Any) -> Any:
```

**Účel:** Převádí hodnotu na strukturu použitou v historických JSONB polích.

**Vstupy:** Any: skalár, Decimal, datum/čas, dict, list, tuple nebo jiný objekt.

**Výstup:** Rekurzivně upravená hodnota; None, bool, int, float a str projdou.

**Postup a větve:** Decimal převede float; datum isoformat; klíče dict na str a hodnoty rekurzivně; tuple/list na list; ostatní na str.

**Vedlejší účinky:** Nezapisuje DB; pro kolekce vytváří nové obaly, původní datum nepřepočítává do jiného pásma.

**Chyby a meze:** Nemá catch, depth limit nebo finite filtr; str/rekurze mohou selhat. Převod Decimal na float není univerzální bezeztrátovost. Kolize str klíčů přepíše dřívější hodnotu.

**Skutečné návaznosti:** _radek a porovnání změn v _rozdil_profilu/_rozdil_nastaveni.

**Čas a souběh:** Synchronní rekurze; nevytváří časové pořadí a nechává již přítomný float NaN/inf bez zvláštní kontroly.

<a id="symbol-0a7a60b237405182"></a>
## `_server_default`

**ID:** `SYMBOL-0a7a60b237405182` · **Zdroj:** `backend/models/user_profile_history.py:158`

```python
def _server_default(model_cls, pole: str) -> Any:
```

**Účel:** Zkusí získat podporovaný deklarovaný serverový default sloupce pro nový profil.

**Vstupy:** Modelová třída a jméno pole; přistupuje k __table__.c[pole].server_default a python_type.

**Výstup:** float, int nebo výsledek json.loads pro sloupec s deklarovaným python_type dict; None při neznámém či nepodporovaném výsledku. Samotný json.loads nevynucuje, že výsledek je mapa.

**Postup a větve:** Přečte text arg/text; vyžaduje str. Podle přesné identity python_type zvolí float, int nebo json.loads pro dict; ostatní vrátí None.

**Vedlejší účinky:** Čte modelová metadata; default na serveru nespouští ani nedotazuje skutečnou hodnotu řádku.

**Chyby a meze:** Exception včetně chybějícího sloupce, převodu nebo JSON se změní na None; nerozlišuje její příčinu.

**Skutečné návaznosti:** _rozdil_profilu při je_novy a atributu None.

**Čas a souběh:** Synchronní odhad z DDL definice modelu, nikoli časově ověřená hodnota běžící DB.

<a id="symbol-3adca389e513e8f6"></a>
## `_verze_backendu`

**ID:** `SYMBOL-3adca389e513e8f6` · **Zdroj:** `backend/models/user_profile_history.py:181`

```python
def _verze_backendu() -> Optional[str]:
```

**Účel:** Připojuje dostupnou zdrojovou identitu backendu k novému historickému řádku.

**Vstupy:** Pokus o import BACKEND_VERSION z build_info při volání.

**Výstup:** str verze omezený na 20 znaků; při Exception None.

**Postup a větve:** Lokálně importuje konstantu, převede str a vezme prvních 20 znaků.

**Vedlejší účinky:** Při skutečném běhu může importovat build_info; dokumentace jej neimportuje.

**Chyby a meze:** Exception je potlačena a ztrácí se důvod neznámé verze.

**Skutečné návaznosti:** _radek.

**Čas a souběh:** Zachycuje konstantu procesu v okamžiku konstrukce; nečte samostatně commit nebo nasazený kontejner.

<a id="symbol-bbff8f904c45b2f7"></a>
## `_radek`

**ID:** `SYMBOL-bbff8f904c45b2f7` · **Zdroj:** `backend/models/user_profile_history.py:190`

```python
def _radek(user_id, entity, field, old, new, kind, zdroj, actor, ted, reason=None):
```

**Účel:** Sestaví jeden historický ORM záznam se společnými pravidly původu a času.

**Vstupy:** user_id/entity/field, old/new, kind, zdroj, actor, ted a volitelný reason.

**Výstup:** Nový UserProfileHistory, dosud nepřidaný do Session.

**Postup a větve:** Serializuje old/new; zdroj mimo ZDROJE nahradí jine; actor None nahradí user_id; changed_at i valid_from nastaví ted a přidá verzi backendu. known_valid_since explicitně nenastavuje.

**Vedlejší účinky:** Vytvoří objekt a zavolá verzový helper; sám nemění Session ani nevykoná SQL.

**Chyby a meze:** Nekontroluje actor vztah k přihlášení, existenci FK, konečnost hodnot nebo délku field; chyby serializace/konstrukce propagují do vnějšího zachytávače.

**Skutečné návaznosti:** Obě funkce rozdílů profilu a nastavení.

**Čas a souběh:** Čas je argument, nikoli uvnitř nově odečtené hodiny; stejný ted používají řádky jedné detekce flush.

<a id="symbol-89a29ecc24e1c46e"></a>
## `_rozdil_profilu`

**ID:** `SYMBOL-89a29ecc24e1c46e` · **Zdroj:** `backend/models/user_profile_history.py:207`

```python
def _rozdil_profilu(obj, je_novy: bool, zdroj, actor, ted) -> list:
```

**Účel:** Vybere historické řádky pro jeden nový nebo změněný UserProfile.

**Vstupy:** Profil, bool je_novy, původ, aktér a společný čas; pevný seznam 11 polí.

**Výstup:** Seznam nesaved ORM objektů; při user_id None prázdný.

**Postup a větve:** U nového objektu čte atribut, při None zkusí serverový default; None a {} vynechá a ostatní označí zalozeni. U změny vyžaduje history.added; použije první added a první deleted, nebo old=None s důvodem stara_hodnota_nenactena. Známé stejné serializované hodnoty vynechá.

**Vedlejší účinky:** Inspektuje ORM stav a konstruuje řádky; původní profil nepřepisuje.

**Chyby a meze:** Bez vlastního catch; chybějící atribut, inspekování či serializace mohou selhat. Neznámá stará hodnota se nedopočítává a None není automaticky rekonstruovaný předchozí stav.

**Skutečné návaznosti:** _zachyt pouze pro UserProfile; UserProfile import je lokální.

**Čas a souběh:** Zachycuje to, co ORM history v tomto flush zná; raw SQL a změna bez odpovídajícího dirty/history stavu nejsou tímto kódem garantované.

<a id="symbol-848dca2191c56b48"></a>
## `_rozdil_nastaveni`

**ID:** `SYMBOL-848dca2191c56b48` · **Zdroj:** `backend/models/user_profile_history.py:241`

```python
def _rozdil_nastaveni(obj, je_novy: bool, zdroj, actor, ted) -> list:
```

**Účel:** Rozepíše změny top-level klíčů JSON nastavení do historie.

**Vstupy:** UserAppSettings, je_novy, původ, aktér a společný čas; settings se předpokládá mapové. Způsobilá jména určuje explicitní sada 36 klíčů SLEDOVANE_KLICE_NASTAVENI.

**Výstup:** Seznam řádků; user_id None nebo žádná history.added dává prázdno.

**Postup a větve:** Nový objekt projde seřazené přítomné klíče pouze ze sady. Bez načtené staré hodnoty stejně filtruje jen nové klíče a přidá důvod. Se známou starou hodnotou vezme průnik sjednocení starých/nových klíčů se sadou, porovná serializované hodnoty i přítomnost. field je stále str(k)[:64].

**Vedlejší účinky:** Konstruuje historické objekty pouze pro povolená jména; původní settings blob ani profil nemění a historicky uložené řádky nemaže. Samotné hodnoty povolených klíčů obecně nesanitizuje.

**Chyby a meze:** Nemá vlastní catch; ne-mapové vstupy či serializace mohou selhat. Současných 36 jmen má nejvýše 32 znaků, proto běžný tento výběr nevytváří kolize kvůli ořezu 64. Chybějící klíč versus explicitní null rozliší při rozhodování, ale old/new sloupce samy příznak přítomnosti neukládají.

**Skutečné návaznosti:** _zachyt pouze pro UserAppSettings.

**Čas a souběh:** Změny vnořených struktur tvoří jednu top-level hodnotu; bez ORM detekce změny se nic negarantuje. Rekonstrukce neznámých odstraněných klíčů se neprovádí.

<a id="symbol-7790ee32c7a93afc"></a>
## `_zachyt`

**ID:** `SYMBOL-7790ee32c7a93afc` · **Zdroj:** `backend/models/user_profile_history.py:272`

```python
def _zachyt(session: Session, flush_context, instances) -> None:
```

**Účel:** Připojí rozpoznané historické řádky ke stejnému flush jako profil/nastavení.

**Vstupy:** Sync Session a frameworkové flush_context/instances; dvě poslední hodnoty nepoužívá.

**Výstup:** None; při vhodných kandidátech přidá vytvořené UserProfileHistory přes session.add.

**Postup a větve:** Vezme UserProfile/UserAppSettings ze session.new a session.dirty, zdroj/actor ze session.info a jeden UTC ted. Nejdříve sestaví seznam všech řádků, potom je přidává. Při Exception zkusí zalogovat pouze typ chyby; i chyba loggeru je potlačená. Nynější rozdílový helper nastavení propouští pouze 36 výslovných jmen; původní profilová sada 11 zůstává samostatná.

**Vedlejší účinky:** Mění obsah Session, nikoli hodnoty sledovaných objektů. Vytvořené řádky se účastní následného flush, samostatný commit nebo savepoint zde není.

**Chyby a meze:** Catch pokrývá vlastní detekci/přidávání/log, nikoli všechny pozdější SQL chyby. Tvrzení, že historie nikdy nezablokuje uložení, není tímto samotným catch zaručeno.

**Skutečné návaznosti:** Registrace before_flush na Session při importu models/user_profile_history; root models/__init__ tento modul importuje.

**Čas a souběh:** Jeden čas pro tuto detekci; neobsahuje zámek nebo zvláštní posloupnost proti jiným Session. event.contains ověřuje konkrétní funkční objekt, není obecný důkaz idempotence importlib.reload.

<a id="symbol-6c1453f91f506985"></a>
## `IntervalParametru`

**ID:** `SYMBOL-6c1453f91f506985` · **Zdroj:** `backend/services/profile_history.py:31`

```python
class IntervalParametru:
```

**Účel:** Předává jeden snímek známých profilových hodnot s časovým původem.

**Vstupy:** Volitelný start, hodnoty dict, known_valid_since, reason a tuple nezname.

**Výstup:** Dataclass objekt; hodnoty má vlastní default_factory=dict, neznámá pole výchozí prázdná tuple.

**Postup a větve:** Pouze deklaruje data; konec intervalu neukládá a žádnou klinickou hodnotu nevypočítává.

**Vedlejší účinky:** Samotná konstrukce nezapisuje úložiště a neověřuje databázi.

**Chyby a meze:** Typové anotace nejsou samostatná běhová validace, objekt není frozen.

**Skutečné návaznosti:** intervaly_z_radku, parametry_v_case a exportní služba darování.

**Čas a souběh:** Start může být None; known_valid_since je jiný důkaz než přesný počátek. Následující start je pouze navazující interpretační hranice.

<a id="symbol-80a73a83b9ae2c82"></a>
## `intervaly_z_radku`

**ID:** `SYMBOL-80a73a83b9ae2c82` · **Zdroj:** `backend/services/profile_history.py:42`

```python
def intervaly_z_radku(radky: list) -> list[IntervalParametru]:
```

**Účel:** Vytvoří postupné profilové snímky ze seřazených historických řádků.

**Vstupy:** List řádků s entity/field/changed_at/new_value/change_kind/valid_from/reason/known_valid_since.

**Výstup:** List IntervalParametru; bez podporovaných řádků prázdný.

**Postup a větve:** Přijme jen user_profiles a 11 sledovaných polí. Seskupí sousední shodné changed_at, bez vlastního třídění. Postupně nastaví new_value do stavu a označí pole za známé. Seed bere dostupné valid_from/první reason/known; běžná změna valid_from nebo changed_at. Přidá mělkou kopii stavu a tuple dosud neviděných polí. reason ponechá jen při start None.

**Vedlejší účinky:** Vytváří nové seznamy/mapové obaly; nemění vstupní řádky a nevolá DB. Vnořené hodnoty nejsou hluboce kopírované.

**Chyby a meze:** Chybějící atributy nebo nevhodné hodnoty nejsou catchované. Netříděný list, stejný timestamp různých událostí a smíšená skupina seed/change se neopravují dodatečnou domněnkou.

**Skutečné návaznosti:** parametry_v_case; samostatný čistý helper lze volat i s jiným listem, proto je pořadí součástí vstupního kontraktu.

**Čas a souběh:** Známé pole s new_value=None je zahrnuté ve stavu a není nezname. Žádný end, interval clipping, doplnění minulého ISF nebo jiný klinický dopočet.

<a id="symbol-de43eec0ba5d9d45"></a>
## `parametry_v_case`

**ID:** `SYMBOL-de43eec0ba5d9d45` · **Zdroj:** `backend/services/profile_history.py:80`

```python
async def parametry_v_case(db: AsyncSession, user_id: int) -> list[IntervalParametru]:
```

**Účel:** Načte profilovou historii jednoho uživatele pro časové snímky.

**Vstupy:** AsyncSession a user_id int.

**Výstup:** Awaitovaný list IntervalParametru.

**Postup a větve:** SELECT UserProfileHistory filtruje user_id a entity=user_profiles, řadí changed_at ASC a id ASC, vezme scalars().all a deleguje intervaly_z_radku.

**Vedlejší účinky:** Provádí DB SELECT; nezapisuje, necommitne a nekontroluje token/identity mimo předané user_id.

**Chyby a meze:** DB a helper chyby propagují; samostatná autorizace je odpovědností konkrétního calleru.

**Skutečné návaznosti:** Darovací reader profile history; nikoli samostatný veřejný HTTP endpoint.

**Čas a souběh:** Pořadí stabilizuje id při stejném čase; nepředává časové from/to a neomezuje rozsah podle zvoleného exportního okna.

<a id="symbol-f39b0f874f0d930c"></a>
## `_has_table`

**ID:** `SYMBOL-f39b0f874f0d930c` · **Zdroj:** `backend/migrations/versions/0104_historie_parametru.py:67`

```python
def _has_table(name: str) -> bool:
```

**Účel:** Zjistí přítomnost pojmenované tabulky v aktuálním migračním spojení.

**Vstupy:** Jméno tabulky str a bind z Alembic op.get_bind.

**Výstup:** Bool z Inspector.has_table.

**Postup a větve:** Vytvoří sa.inspect(bind) a zavolá has_table; nekontroluje shodu celého DDL nebo indexu.

**Vedlejší účinky:** Čte databázová metadata při skutečném běhu migrace.

**Chyby a meze:** Bez catch, problémy spojení/inspektoru propagují.

**Skutečné návaznosti:** upgrade a downgrade migrace 0104.

**Čas a souběh:** Výsledek platí pro dotazovaný okamžik a kontext spojení; nemá vlastní souběhový zámek.

<a id="symbol-52a6a6802669c938"></a>
## `upgrade`

**ID:** `SYMBOL-52a6a6802669c938` · **Zdroj:** `backend/migrations/versions/0104_historie_parametru.py:71`

```python
def upgrade() -> None:
```

**Účel:** Přidá tabulku historie a pokusí se doplnit stav při jejím zavedení.

**Vstupy:** Alembic bind; pevná jména a seznam 11 profilových sloupců, existující user_profiles/user_app_settings.

**Výstup:** None; DDL a vložené seed řádky v kontextu migrace.

**Postup a větve:** Při chybějící tabulce vytvoří sloupce/FK/index. Potom pro existující profilovou tabulku vloží každé pole včetně NULL přes to_jsonb; pro app settings pouze top-level klíče JSON object. NOT EXISTS omezuje opakovaný seed podle user/entity/field/kind. valid_from=created_at jen při rovnosti updated_at a created_at, jinak None+důvod; known_valid_since=updated_at.

**Vedlejší účinky:** Provádí DDL a INSERT SELECT; neimportuje aplikační modely a neaktualizuje starší profilové hodnoty.

**Chyby a meze:** Bez catch a vlastní rollback smyčky. Existující tabulka se neporovnává s očekávaným DDL a chybějící index se v této větvi neopraví. App settings klíče se zkracují na 64 znaků.

**Skutečné návaznosti:** Alembic revize 0104 po 0103 a před0105; projektový deploy doklad uvádí pozdější head 0105.

**Čas a souběh:** Shoda dvou časových sloupců je vlastní pravidlo počátečního datování, ne nezávislý důkaz neměnnosti minulosti. Migrace netvrdí zpětné dopočítání nezaznamenaných změn.

<a id="symbol-084af946cef802d2"></a>
## `downgrade`

**ID:** `SYMBOL-084af946cef802d2` · **Zdroj:** `backend/migrations/versions/0104_historie_parametru.py:142`

```python
def downgrade() -> None:
```

**Účel:** Odstraní uloženou historii při návratu před0104.

**Vstupy:** Alembic bind a pevná jména tabulky/indexu.

**Výstup:** None; při přítomné tabulce odstranění indexu pokud nalezen a potom tabulky.

**Postup a větve:** Nejdříve _has_table; inspektorem ověří jméno indexu v get_indexes; op.drop_index a op.drop_table.

**Vedlejší účinky:** Destruktivní DDL odstraní i historické řádky; nemění původní user_profiles nebo user_app_settings.

**Chyby a meze:** Bez catch; nevytváří zálohu a nedokáže později obnovit smazanou časovou historii.

**Skutečné návaznosti:** Alembic downgrade; v dokumentačním běhu se nikdy nespouští.

**Čas a souběh:** Idempotence zde znamená kontrolu přítomnosti, nikoli bezpečné zachování dat při opakovaném downgrade/upgrade.

## Doplňkové datové kontrakty

| Vlastník | Pole | Význam |
|---|---|---|
| `UserProfileHistory` | `id` | Primární klíč BigInteger s autoincrement; není časové pořadí všech Session. |
| `UserProfileHistory` | `user_id` | Vlastník; povinná FK users s ondelete CASCADE. |
| `UserProfileHistory` | `entity` | Řetězec 32; zachytávač používá user_profiles nebo user_app_settings. |
| `UserProfileHistory` | `field` | Řetězec 64; profil má pevná jména, app settings zkracuje top-level klíče. |
| `UserProfileHistory` | `old_value` | Nullable JSONB; Python None se ukládá jako SQL NULL. Chybějící znalost rozlišuje případně reason. |
| `UserProfileHistory` | `new_value` | Nullable JSONB serializované nově pozorované hodnoty; samo nepopisuje důvod změny. |
| `UserProfileHistory` | `change_kind` | Řetězec 24; vlastní hodnoty zalozeni,zmena,stav_pri_zavedeni. |
| `UserProfileHistory` | `source` | Řetězec 32; kontrolovaný seznam s fallbackem jine v _radek. |
| `UserProfileHistory` | `changed_by_user_id` | Nullable actor FK users se SET NULL; None při _radek nahrazuje vlastník. |
| `UserProfileHistory` | `changed_at` | Povinný čas s pásmem/server_default now; zachytávač předává jeden UTC ted. |
| `UserProfileHistory` | `valid_from` | Nullable přesnější počátek; unknown backfill ponechá NULL. |
| `UserProfileHistory` | `known_valid_since` | Nullable datum známého stavu; není automaticky přesný počátek. |
| `UserProfileHistory` | `reason` | Nullable řetězec 64 pro nezaznamenanou minulost nebo nenačtenou starou hodnotu. |
| `UserProfileHistory` | `backend_version` | Nullable řetězec 20, zkrácená provozní konstanta zdroje. |
| `IntervalParametru` | `start` | Optional datetime; None vyjadřuje neurčený počátek. |
| `IntervalParametru` | `hodnoty` | Dict s vlastní default_factory; snapshot známých polí, mělká kopie. |
| `IntervalParametru` | `known_valid_since` | Optional datetime z počátečních řádků; není konec intervalu. |
| `IntervalParametru` | `reason` | Optional str; helper ponechá důvod jen při start None. |
| `IntervalParametru` | `nezname` | Tuple jmen dosud neviděných profilových polí; známé None sem nepatří. |
