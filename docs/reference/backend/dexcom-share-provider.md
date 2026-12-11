# Reference vlastních definic backend Dexcom Share

Vlastník oblasti: backend a integrace CGM. Zdrojový přezkum aktuálního kódu 24. 10. 2026. Přesně 23 původních ID ve třech modulech, čtyři třídy a devatenáct funkcí nebo metod. [Technické návaznosti](../../technika/dexcom-share-provider.md) · [API](../../api/operace/dexcom.md) · [Samostatná reference časování](dexcom-zarovnani.md). Nové vykonané HTTP, SQL nebo poskytovatelské případy: žádné. Byte offsety jsou UTF-8 nad LF textem zdrojového blobu (bez CR); koncový offset je výlučný.

<a id="SYMBOL-67d4bd819a26c784"></a>
## `_upstream_http_status`

ID: `SYMBOL-67d4bd819a26c784`. Druh: `function`. Zdroj `backend/services/dexcom_share_service.py:106–133`; SHA-256 `57340a7af72ce48e0991500d5314809d52d343d6a57fcfa7b95c4bb79efa1617`. Byte rozsah `[4950,6278)`.

```python
def _upstream_http_status(e: BaseException) -> Optional[int]:
```

**Účel.** Vyčte upstream HTTP stav z nejvýše pěti výjimek, aby polling mohl rozlišit známý přechodný stav.

**Vstupy a předpoklady.** BaseException e; případné response.status_code, doc, __cause__ a __context__.

**Výstup a návrat.** Optional[int]: první nalezený celočíselný status nebo tříciferný kód z textu error code:, jinak None.

**Postup a pravidla.** V každé vrstvě nejdříve zkouší response.status_code přes isinstance(int), potom regex v řetězci doc. Pokračuje přes __cause__ nebo __context__. Po pěti vrstvách skončí i při cyklu. Textový regex neověřuje legitimitu HTTP rozsahu.

**Vedlejší účinky.** Pouze čtení atributů výjimek; bez importu pydexcom a bez sítě.

**Chyby a prázdné hodnoty.** Chybějící atributy znamenají pokračování nebo None. Nezachytává výjimky případných vlastních property/getattr objektů. Python bool splňuje isinstance(int), takže striktní rozlišení bool/int zde není.

**Skuteční volající.** _is_transient_fetch_error a DexcomShareService.sync_from_db.

**Čas a souběh.** Bez čekání, persistentního stavu nebo rekurze; limit zahrnuje počáteční výjimku.

**Závislosti.** _CAUSE_CHAIN_MAX=5; _RE_GATEWAY_ERROR_CODE; standardní řetězení výjimek.

Event role: žádná; jde o přímou Python definici. Evidence je statická, nikoli spuštění této funkce.

<a id="SYMBOL-419971bcdfb0bb4b"></a>
## `_is_transient_fetch_error`

ID: `SYMBOL-419971bcdfb0bb4b`. Druh: `function`. Zdroj `backend/services/dexcom_share_service.py:136–180`; SHA-256 `57340a7af72ce48e0991500d5314809d52d343d6a57fcfa7b95c4bb79efa1617`. Byte rozsah `[6281,8753)`.

```python
def _is_transient_fetch_error(e: BaseException) -> bool:
```

**Účel.** Zvolí, zda fetch chyba patří ve vlastním polleru do přechodné warning větve, nebo do ERROR větve.

**Vstupy a předpoklady.** BaseException e; typ a jméno typu, enum.name a případný stav z řetězce příčin.

**Výstup a návrat.** bool; True mění závažnost logování, není potvrzením zotavení služby.

**Postup a pravidla.** Nejdříve přijímá vestavěné ConnectionError/TimeoutError/OSError nebo konkrétní jména včetně SessionError. INVALID_JSON je přechodné. Jakékoliv jiné přítomné enum.name kromě UNEXPECTED vrací False ještě před HTTP kontrolou. Teprve pak porovnává vyčtený status s 429/500/502/503/504.

**Vedlejší účinky.** Bez logu a provider importu; čte atributy a může volat _upstream_http_status.

**Chyby a prázdné hodnoty.** 401/403 nejsou v HTTP allowlistu. Typové větve mají přednost, takže například SessionError je True bez ohledu na enum či HTTP stav. Výjimky z nestandardních atributů nejsou zachyceny.

**Skuteční volající.** DexcomShareService.sync_from_db; připojovací connect používá odlišné mapování jmen výjimek.

**Čas a souběh.** Žádné opakování, backoff ani Retry-After; další pokus je věcí scheduleru. Jméno SessionError je zde přechodné, zatímco connect stejné jméno mapuje na BAD_CREDENTIALS.

**Závislosti.** _TRANSIENT_HTTP_STATUSES; _upstream_http_status; Python isinstance/type/getattr.

Event role: žádná; jde o přímou Python definici. Evidence je statická, nikoli spuštění této funkce.

<a id="SYMBOL-274bff86cbf1e6df"></a>
## `_reading_epoch_s`

ID: `SYMBOL-274bff86cbf1e6df`. Druh: `function`. Zdroj `backend/services/dexcom_share_service.py:183–194`; SHA-256 `57340a7af72ce48e0991500d5314809d52d343d6a57fcfa7b95c4bb79efa1617`. Byte rozsah `[8756,9376)`.

```python
def _reading_epoch_s(dt: datetime) -> int:
```

**Účel.** Vytvoří celočíselnou epochu společnou pro UTC razítko a deduplikační klíč serverového čtení.

**Vstupy a předpoklady.** datetime dt vystavený knihovnou; skutečná funkce neověřuje tzinfo ani typ.

**Výstup a návrat.** int(dt.timestamp()), tedy celočíselné sekundy od epochy s odříznutím zlomku směrem k nule.

**Postup a pravidla.** Jediný výraz int(dt.timestamp()). Aware datetime respektuje offset; naivní datetime podle kontraktu Pythonu interpretuje systémové lokální pásmo. Nepřipojuje UTC pomocí replace.

**Vedlejší účinky.** Žádný zápis ani síť; u naivního data závislost na lokálním časovém nastavení procesu.

**Chyby a prázdné hodnoty.** Chyby atributu, timestamp nebo int propagují. Caller _readings_to_items zachytí TypeError/ValueError/OSError, ale nikoli OverflowError. Z komentáře o WT nelze odvodit univerzální kontrakt všech verzí pydexcom.

**Skuteční volající.** DexcomShareService._readings_to_items.

**Čas a souběh.** Výsledek určuje dexcom_{epoch_s}; nesprávný výklad naivního času se promítne do razítka i identity. Dokumentace aktuálního upstreamu naopak ukazuje aware DT; instalovaná verze není ověřena.

**Závislosti.** datetime.timestamp; int; externí provenance uvedena v technickém popisu a seznamu zdrojů.

Event role: žádná; jde o přímou Python definici. Evidence je statická, nikoli spuštění této funkce.

<a id="SYMBOL-882b2c0764e70488"></a>
## `DexcomShareService`

ID: `SYMBOL-882b2c0764e70488`. Druh: `class`. Zdroj `backend/services/dexcom_share_service.py:197–486`; SHA-256 `57340a7af72ce48e0991500d5314809d52d343d6a57fcfa7b95c4bb79efa1617`. Byte rozsah `[9379,23288)`.

```python
class DexcomShareService:
```

**Účel.** Zapouzdřuje připojení Dexcom Share pro jedno uživatelské propojení a převod serverového fetch do společného glucose ingestu.

**Vstupy a předpoklady.** Konstruktor dostává AsyncSession a Fernet klíč; veřejné metody dostávají user_id a případně přihlašovací údaje/region/fetch okno.

**Výstup a návrat.** Instance s db a _fernet; connect/disconnect vrací bool, get_status dict a sync_from_db stavový dict.

**Postup a pravidla.** Odděluje šifrování, SELECT propojení, synchronní knihovnu, normalizaci a asynchronní persistenci. Nemá vlastní cache provider session ani vlastní plánovací smyčku.

**Vedlejší účinky.** Podle volané metody provider login/fetch, DB čtení/zápisy/commit a technické logy. Samotná definice třídy nic z toho nespouští.

**Chyby a prázdné hodnoty.** Překlady chyb jsou lokální jednotlivým metodám; třída nemá společný catch, rollback nebo transakční obálku. Nejde o klinické ověření měření.

**Skuteční volající.** routers.dexcom._service pro HTTP connect/disconnect; tasks.dexcom_sync._sync_user pro polling. Servisní get_status nemá nalezeného aktivního volajícího.

**Čas a souběh.** Provider fetch běží přes asyncio.to_thread; instance nenese generační ochranu proti souběžnému disconnect/reconnect. Scheduler koordinuje vlastní tiky mimo tuto třídu.

**Závislosti.** DexcomConnection; Fernet; pydexcom načítaný líně; GlucoseReadingItem; cgm_ingest_guard; GlucoseService.

Event role: žádná; jde o přímou Python definici. Evidence je statická, nikoli spuštění této funkce.

<a id="SYMBOL-d1515731c0f7ddb7"></a>
## `DexcomShareService.__init__`

ID: `SYMBOL-d1515731c0f7ddb7`. Druh: `function`. Zdroj `backend/services/dexcom_share_service.py:200–204`; SHA-256 `57340a7af72ce48e0991500d5314809d52d343d6a57fcfa7b95c4bb79efa1617`. Byte rozsah `[9493,9712)`.

```python
def __init__(self, db: AsyncSession, encryption_key: str) -> None:
```

**Účel.** Uloží DB session a vytvoří Fernet objekt pro šifrování uložených přihlašovacích údajů.

**Vstupy a předpoklady.** AsyncSession db; encryption_key deklarovaný str, implementace přijímá i již bytový klíč.

**Výstup a návrat.** None; nastaví self.db a self._fernet.

**Postup a pravidla.** Řetězcový klíč převede encode(), ostatní předá přímo Fernet konstruktoru. Neukládá plaintext heslo ani username.

**Vedlejší účinky.** Změna dvou atributů instance; bez DB dotazu a provider volání.

**Chyby a prázdné hodnoty.** Neplatný formát/typ klíče nebo Fernet chyba propagují. Router _get_encryption_key ověřuje jen neprázdnost, nikoli validitu Fernet.

**Skuteční volající.** routers.dexcom._service a tasks.dexcom_sync._sync_user.

**Čas a souběh.** Klíč zůstává v paměti Fernet instance po dobu jejího života; zde není rotace ani výběr klíče podle verze ciphertextu.

**Závislosti.** cryptography.fernet.Fernet; AsyncSession.

Event role: žádná; jde o přímou Python definici. Evidence je statická, nikoli spuštění této funkce.

<a id="SYMBOL-4058f9c37c5d3cf4"></a>
## `DexcomShareService._encrypt`

ID: `SYMBOL-4058f9c37c5d3cf4`. Druh: `function`. Zdroj `backend/services/dexcom_share_service.py:208–209`; SHA-256 `57340a7af72ce48e0991500d5314809d52d343d6a57fcfa7b95c4bb79efa1617`. Byte rozsah `[9802,9901)`.

```python
def _encrypt(self, plain: str) -> str:
```

**Účel.** Převede jeden plaintext přihlašovací údaj na textový Fernet ciphertext pro DB.

**Vstupy a předpoklady.** str plain; self._fernet vytvořený v konstruktoru.

**Výstup a návrat.** str: dekódovaný výsledek Fernet.encrypt.

**Postup a pravidla.** plain.encode() → Fernet.encrypt → decode(). Šifruje username a heslo odděleně; není to hash hesla ani provider token.

**Vedlejší účinky.** Vytvoření ciphertextu v paměti; samo neprovádí DB zápis ani log.

**Chyby a prázdné hodnoty.** Encode/encrypt/decode chyby propagují; funkce nekontroluje délku nebo prázdnost vstupu.

**Skuteční volající.** DexcomShareService.connect, dvakrát po úspěšném testovacím fetchi.

**Čas a souběh.** Bez persistentní cache a zamykání; životnost uloženého ciphertextu řídí connect/disconnect a model.

**Závislosti.** Fernet.encrypt; výchozí str.encode/decode.

Event role: žádná; jde o přímou Python definici. Evidence je statická, nikoli spuštění této funkce.

<a id="SYMBOL-f82aec058c06ded6"></a>
## `DexcomShareService._decrypt`

ID: `SYMBOL-f82aec058c06ded6`. Druh: `function`. Zdroj `backend/services/dexcom_share_service.py:211–216`; SHA-256 `57340a7af72ce48e0991500d5314809d52d343d6a57fcfa7b95c4bb79efa1617`. Byte rozsah `[9907,10185)`.

```python
def _decrypt(self, enc: str) -> str:
```

**Účel.** Dešifruje uložený údaj a sjednotí neplatný Fernet token na ValueError bez přidávání údaje do logu.

**Vstupy a předpoklady.** str enc; self._fernet a jeho klíč.

**Výstup a návrat.** str plaintext z decrypt(enc.encode()).decode().

**Postup a pravidla.** Dešifruje a dekóduje. Pouze InvalidToken zachytí, zapíše událost dexcom.creds.decrypt_failed a vyhodí ValueError s obecnou zprávou a původní příčinou.

**Vedlejší účinky.** Plaintext v paměti; při InvalidToken technický ERROR bez hodnoty credentials.

**Chyby a prázdné hodnoty.** InvalidToken → ValueError; jiné encode/decode/typové chyby propagují. Nesprávný klíč, poškozený token a prázdný ciphertext zde nejsou rozlišeny.

**Skuteční volající.** DexcomShareService.sync_from_db pro username i heslo.

**Čas a souběh.** Bez TTL argumentu pro Fernet a bez automatického přešifrování nebo deaktivace propojení.

**Závislosti.** Fernet.decrypt; InvalidToken; logger.error.

Event role: žádná; jde o přímou Python definici. Evidence je statická, nikoli spuštění této funkce.

<a id="SYMBOL-f4cf259114db87de"></a>
## `DexcomShareService._get_connection`

ID: `SYMBOL-f4cf259114db87de`. Druh: `async-function`. Zdroj `backend/services/dexcom_share_service.py:218–222`; SHA-256 `57340a7af72ce48e0991500d5314809d52d343d6a57fcfa7b95c4bb79efa1617`. Byte rozsah `[10191,10440)`.

```python
async def _get_connection(self, user_id: int) -> Optional[DexcomConnection]:
```

**Účel.** Načte propojení Dexcom patřící zadanému uživateli včetně neaktivního řádku.

**Vstupy a předpoklady.** int user_id; self.db AsyncSession.

**Výstup a návrat.** Optional[DexcomConnection] z scalar_one_or_none().

**Postup a pravidla.** SELECT DexcomConnection WHERE user_id == user_id, bez filtru is_active a bez FOR UPDATE.

**Vedlejší účinky.** Jedno DB čtení; bez commitu a změny propojení.

**Chyby a prázdné hodnoty.** Nenalezený řádek → None. DB chyby a případné víceřádkové porušení předpokladu scalar_one_or_none propagují; model má unikátní user_id.

**Skuteční volající.** connect, disconnect, servisní get_status a sync_from_db.

**Čas a souběh.** Žádný řádkový zámek ani generační kontrola; načtený stav může během await/provider fetch zastarat.

**Závislosti.** SQLAlchemy select; DexcomConnection.user_id unique.

Event role: žádná; jde o přímou Python definici. Evidence je statická, nikoli spuštění této funkce.

<a id="SYMBOL-74c5baf536212633"></a>
## `DexcomShareService._build_client`

ID: `SYMBOL-74c5baf536212633`. Druh: `function`. Zdroj `backend/services/dexcom_share_service.py:227–255`; SHA-256 `57340a7af72ce48e0991500d5314809d52d343d6a57fcfa7b95c4bb79efa1617`. Byte rozsah `[10550,11916)`.

```python
def _build_client(username: str, password: str, region: str):
```

Dekorátory: `staticmethod`.

**Účel.** Vytvoří synchronního pydexcom klienta a rozliší UUID Account ID od běžného username.

**Vstupy a předpoklady.** str username/password/region; prázdný region má fallback ous. UUID regex je přesná hex UUID struktura bez trimování.

**Výstup a návrat.** Objekt Dexcom z prvního úspěšného konstruktoru.

**Postup a pravidla.** Líně importuje Dexcom. Pro UUID zvolí account_id, jinak username. Nejprve předá region, po TypeError zkusí legacy ous=(region!=us), po dalším TypeError positional username/password s ous.

**Vedlejší účinky.** Konstruktor knihovny může založit HTTP session a autentizovat; wrapper klienta necacheuje a nepředává vlastní timeout. V async cestách se volá uvnitř threadu.

**Chyby a prázdné hodnoty.** Import i konstrukční chyby propagují kromě dvou TypeError fallbacků. Catch nerozlišuje nepodporovanou signaturu od vnitřního TypeError. Legacy ous neumí samostatně jp a poslední fallback ztrácí account_id keyword.

**Skuteční volající.** classmethod _fetch_readings; nikdy přímo HTTP router.

**Čas a souběh.** Nový klient pro každý fetch, bez vlastního refresh/cache lifecycle. Počet interních autentizačních requestů závisí na skutečné knihovně; instalovaná verze není z requirements>=0.5.0 určena.

**Závislosti.** pydexcom.Dexcom; _ACCOUNT_ID_RE; oficiální dokumentace správce knihovny jako kontext, nikoli ověření běžící služby.

Event role: žádná; jde o přímou Python definici. Evidence je statická, nikoli spuštění této funkce.

<a id="SYMBOL-cc697a6c757aa9b7"></a>
## `DexcomShareService._fetch_readings`

ID: `SYMBOL-cc697a6c757aa9b7`. Druh: `function`. Zdroj `backend/services/dexcom_share_service.py:258–261`; SHA-256 `57340a7af72ce48e0991500d5314809d52d343d6a57fcfa7b95c4bb79efa1617`. Byte rozsah `[11939,12205)`.

```python
def _fetch_readings(cls, username: str, password: str, region: str,
                        minutes: int, max_count: int):
```

Dekorátory: `classmethod`.

**Účel.** Provede jeden synchronní knihovní fetch přes nového klienta.

**Vstupy a předpoklady.** classmethod cls; username/password/region; int minutes a max_count.

**Výstup a návrat.** Přímo návrat client.get_glucose_readings(minutes=..., max_count=...).

**Postup a pravidla.** Zavolá cls._build_client a potom knihovní get_glucose_readings. Nepřevádí položky ani neskládá více oken nebo stránky.

**Vedlejší účinky.** Provider autentizace a čtení skrze knihovnu. Vlastní wrapper nevolá close/context manager.

**Chyby a prázdné hodnoty.** Chyby importu, loginu, knihovní validace a HTTP propagují do connect/sync_from_db. Sám nemá retry, ale aktuální veřejná knihovní dokumentace ukazuje jediné opakování po SessionError; nejde o potvrzení instalované verze.

**Skuteční volající.** connect přes asyncio.to_thread s 60 min/1 bodem a sync_from_db přes to_thread s výchozími 1440 min/288 body.

**Čas a souběh.** Synchronní funkce běží mimo event loop pouze díky callerům. Wrapper nepředává timeout ani nepřerušuje již běžící thread při změně propojení.

**Závislosti.** _build_client; pydexcom.Dexcom.get_glucose_readings.

Event role: žádná; jde o přímou Python definici. Evidence je statická, nikoli spuštění této funkce.

<a id="SYMBOL-933803e2f58a0ea5"></a>
## `DexcomShareService._readings_to_items`

ID: `SYMBOL-933803e2f58a0ea5`. Druh: `function`. Zdroj `backend/services/dexcom_share_service.py:264–321`. Statický přezkum změněné definice 29. 10. 2026; bez spuštění aplikace.

```python
def _readings_to_items(raw) -> tuple[list[GlucoseReadingItem], list[dict]]:
```

Dekorátory: `staticmethod`.

**Účel.** Normalizuje jednotlivá knihovní čtení do validovaných mmol/L položek a indexově odpovídajících trend metadat.

**Vstupy a předpoklady.** raw je iterovatelná kolekce objektů čtených přes atributy; raw=None se chová jako prázdný seznam. Bod potřebuje datetime a alespoň jeden podklad hodnoty. Atribut value má přednost; mg_dl se přečte pouze tehdy, je-li value None. mmol_l je záloha pouze při absenci obou raw atributů. Nejde o obecný parser JSON slovníků.

**Výstup a návrat.** tuple[list[GlucoseReadingItem], list[dict]]; úspěšné návraty mají shodné délky a pořadí.

**Postup a pravidla.** Zachytí now UTC jednou. Přeskočí chybějící datetime nebo současně chybějící mmol_l i raw hodnotu. Epochu získá jako int(datetime.timestamp()) a rekonstruuje aware UTC. Přítomný raw převede float(raw)/MGDL_PER_MMOL se sdílenou konstantou 18.0, bez round; pouze pokud raw chybí, použije round(float(mmol_l),2). Až po zvolené konverzi odmítne hodnoty mimo 0.5–40 mmol/L včetně mezí a časy striktně nad now+5 min. Vytvoří finite validované schema se source dexcom_share, raw_value=int(raw) nebo None, is_calibration=False a dexcom_{epoch_s}; následně přidá metadata trendu.

**Vedlejší účinky.** Nové modely a seznamy v paměti; warning pro budoucí čas nebo schema rejection. Nezapisuje do DB, neřadí a nededuplikuje vstup.

**Chyby a prázdné hodnoty.** První konverze zachytí TypeError/ValueError/OSError, obecně však ne AttributeError/OverflowError. Neplatný přítomný raw nepřepne na mg_dl ani mmol_l. Široký catch kryje jen konstrukci schema/raw_value: například text "180.0" projde float, ale selže int(raw), takže se celý bod přeskočí s warning. Číselný float raw může mít raw_value odříznuté na celé číslo, zatímco value vychází z původního float/18. Gettery, iterátor a následné dexcom_reading_extras jsou mimo tento catch. NaN nezastaví samotná porovnání rozsahu. V záložní větvi mmol_l jej odmítne finite schéma; při raw NaN může dříve selhat int(raw) v konstrukčním catch. Selhání metadata helperu může přerušit celé volání; shodné délky seznamů platí při normálním návratu.

**Skuteční volající.** DexcomShareService.sync_from_db po provider fetchi; connect tento převod neprovádí. Caller poté vyhodnotí trend metadata s guardem dexcom_share a SensorState.unknown(), předá položky GlucoseService.create_batch a u neprázdného normalizovaného vstupu posune last_sync_at a commitne. Počet normalizovaných bodů není počet finálně přijatých bodů ani potvrzení čerstvosti či aktivace senzoru.

**Čas a souběh.** Budoucí limit 5 min je přísnější než obecné glucose schema 15 min; rovnost zachycené now+5 min vlastním filtrem projde. Zde není dolní časový limit, zámek ani validace senzorové životnosti. datetime.timestamp() u naivního vstupu používá lokální čas procesu, nikoli automatické UTC. Zlomky epochy odřízne int; stejná sekunda dává stejný text idempotency_key. Round2 se týká jen záložní mmol_l větve, ne raw/18.

**Závislosti.** _reading_epoch_s; datetime.fromtimestamp(tz=UTC); GlucoseReadingItem/FiniteFloatModel; sdílená MGDL_PER_MMOL z services.glucose_stats; cgm_guard.dexcom_reading_extras; _FUTURE_SKEW. [Převod a odvozené příklady](../../technika/dexcom-share-provider.md#calc-dexcom-normalization-guards).

Event role: žádná; jde o přímou Python definici. Evidence je statická, nikoli spuštění této funkce.

<a id="SYMBOL-2077e1144002f589"></a>
## `DexcomShareService.connect`

ID: `SYMBOL-2077e1144002f589`. Druh: `async-function`. Zdroj `backend/services/dexcom_share_service.py:325–361`; SHA-256 `57340a7af72ce48e0991500d5314809d52d343d6a57fcfa7b95c4bb79efa1617`. Byte rozsah `[15241,17068)`.

```python
async def connect(self, user_id: int, username: str, password: str,
                      region: str = "ous") -> bool:
```

**Účel.** Ověří login+fetch a poté uloží nebo nahradí šifrované propojení uživatele.

**Vstupy a předpoklady.** user_id, username, password; region výchozí ous. Router vstup omezuje samostatným Pydantic modelem.

**Výstup a návrat.** True po commitu; žádná přijatá glykémie se při connect neukládá.

**Postup a pravidla.** Ve threadu fetchne 60 min/max1; i prázdný úspěšný výsledek stačí. Jen tento fetch je v catch bloku. Šifruje oba údaje, SELECTem najde řádek a aktualizuje credentials/region/active/updated_at nebo přidá nový, pak commit a info log.

**Vedlejší účinky.** Provider login/fetch, Fernet šifrování, DB upsert a commit. Reconnect nemaže dřívější last_sync_at.

**Chyby a prázdné hodnoty.** Fetch exception mapuje podle podřetězců jména Account/Argument/Credential/Session na ValueError BAD_CREDENTIALS, ostatní na DEXCOM_UNAVAILABLE. Šifrování/SELECT/commit jsou mimo tento catch a mohou propagovat. Nejde o jednoznačnou klasifikaci provider auth chyby.

**Skuteční volající.** routers.dexcom.connect.

**Čas a souběh.** Bez locku/generace a bez synchronizace s rozběhnutým pollerem. Síťový fetch proběhne před uložením nových údajů; nezaručuje budoucí dostupnost ani přítomnost validního měření.

**Závislosti.** asyncio.to_thread; _fetch_readings; _encrypt; _get_connection; DexcomConnection; db.commit.

Event role: žádná; jde o přímou Python definici. Evidence je statická, nikoli spuštění této funkce.

<a id="SYMBOL-aa1e8978b24867d2"></a>
## `DexcomShareService.disconnect`

ID: `SYMBOL-aa1e8978b24867d2`. Druh: `async-function`. Zdroj `backend/services/dexcom_share_service.py:363–373`; SHA-256 `57340a7af72ce48e0991500d5314809d52d343d6a57fcfa7b95c4bb79efa1617`. Byte rozsah `[17074,17477)`.

```python
async def disconnect(self, user_id: int) -> bool:
```

**Účel.** Deaktivuje lokální propojení a vyprázdní uložené přihlašovací ciphertexty.

**Vstupy a předpoklady.** int user_id; self.db.

**Výstup a návrat.** False, pokud řádek chybí; jinak True po commitu.

**Postup a pravidla.** Načte i neaktivní propojení, nastaví is_active=False, enc_username="", enc_password="", updated_at=now UTC a commitne. Prázdné řetězce nejsou Fernet šifrovaným prázdným heslem.

**Vedlejší účinky.** DB změna a info log; řádek, region, last_sync_at i historická měření zůstávají.

**Chyby a prázdné hodnoty.** DB/commit chyby propagují. Neodvolává vzdálenou Share session nebo účet a neruší již běžící thread fetch.

**Skuteční volající.** routers.dexcom.disconnect; route ignoruje návratový bool a vrací 204 i bez řádku.

**Čas a souběh.** Zastaví výběr v dalších tikách podle is_active; probíhající sync znovu stav po fetchi nekontroluje. Odvolání souhlasu má odlišný cleanup: deaktivuje, ale ciphertexty ponechá.

**Závislosti.** _get_connection; DexcomConnection; datetime.now(timezone.utc); db.commit.

Event role: žádná; jde o přímou Python definici. Evidence je statická, nikoli spuštění této funkce.

<a id="SYMBOL-29db683835778a4d"></a>
## `DexcomShareService.get_status`

ID: `SYMBOL-29db683835778a4d`. Druh: `async-function`. Zdroj `backend/services/dexcom_share_service.py:375–383`; SHA-256 `57340a7af72ce48e0991500d5314809d52d343d6a57fcfa7b95c4bb79efa1617`. Byte rozsah `[17483,17881)`.

```python
async def get_status(self, user_id: int) -> dict:
```

**Účel.** Vrátí servisní stav založený jen na existenci a aktivaci lokálního propojení.

**Vstupy a předpoklady.** int user_id; _get_connection v self.db.

**Výstup a návrat.** dict connected/region/last_sync; při chybějícím či neaktivním řádku False/None/None, jinak True, region a ISO last_sync_at nebo None.

**Postup a pravidla.** Jeden SELECT; nekontroluje ciphertext, provider login, věk dat ani použitelnost šifrovacího klíče.

**Vedlejší účinky.** Pouze DB čtení.

**Chyby a prázdné hodnoty.** DB/isoformat chyby propagují. connected=True zde neznamená nedávný úspěšný fetch ani čerstvé měření.

**Skuteční volající.** Nenalezen aktivní volající v backend vlastním kódu; HTTP routers.dexcom.get_status implementuje vlastní přímý SELECT a tuto metodu nevolá.

**Čas a souběh.** last_sync pochází z uložené kotvy service sync; původní stará kotva může přežít reconnect. Samotné vytvoření service vyžaduje Fernet klíč, ale HTTP status service nevytváří.

**Závislosti.** _get_connection; DexcomConnection.is_active/region/last_sync_at.

Event role: žádná; jde o přímou Python definici. Evidence je statická, nikoli spuštění této funkce.

<a id="SYMBOL-a221095851d5983a"></a>
## `DexcomShareService.sync_from_db`

ID: `SYMBOL-a221095851d5983a`. Druh: `async-function`. Zdroj `backend/services/dexcom_share_service.py:387–486`; SHA-256 `57340a7af72ce48e0991500d5314809d52d343d6a57fcfa7b95c4bb79efa1617`. Byte rozsah `[17967,23288)`.

```python
async def sync_from_db(self, user_id: int, minutes: int = 1440,
                           max_count: int = 288) -> dict:
```

**Účel.** Stáhne překrývající se Share okno pro propojeného uživatele, normalizuje a označí kvalitu a předá body společnému deduplikačnímu ingestu.

**Vstupy a předpoklady.** user_id; minutes=1440, max_count=288; uložené šifrované údaje a region. Přímé volání samo neověřuje User.is_active ani souhlas; tyto hranice řeší scheduler/callers.

**Výstup a návrat.** dict: disabled/not_connected, error/decrypt_failed, error s názvem fetch výjimky, nebo ok s počty. Prázdná větev vrací fetched/accepted/duplicates/flagged=0 bez rejected/quality; neprázdná také rejected/quality.

**Postup a pravidla.** Načte propojení a kontroluje existenci/active/neprázdný enc_username; dešifruje oba údaje a fetchne ve threadu. Převede položky; prázdné ihned vrátí. Pro dexcom_share guard použije SensorState.unknown a trend extras, při guard evaluate chybě pokračuje bez flags. create_batch řeší dedup po user+key včetně tombstones, savepointy a per-item rejects. Potom vždy pro neprázdné normalizované položky zapíše last_sync_at=now a commitne.

**Vedlejší účinky.** Provider síť, DB čtení a zápisy, batch audit/logy a až dva oddělené commity (create_batch může commitnout body, další commit ukládá kotvu). Flagged počítá nenulové vstupní flags, ne jen nově uložené řádky.

**Chyby a prázdné hodnoty.** ValueError dešifrování → error/decrypt_failed. Fetch chyby vrací error; classifier určuje warning telemetry=False nebo ERROR, nikoli návratový status. Konverze, guard lookup, create_batch a závěrečný commit mohou propagovat. ok dovoluje rejected>0 i accepted=0. Chyba druhého commitu nemusí vrátit již uložené body.

**Skuteční volající.** tasks.dexcom_sync._sync_user, kde vnější catch zachytí uniklé výjimky a _last_run se posune i po selhání.

**Čas a souběh.** Každý tik bere znovu stejné poslední okno, bez persistentního cursoru, exponenciálního backoff nebo zdrojové preference. Empty valid batch neposune last_sync. Neprázdné samé duplicity či rejects kotvu posunout mohou; nejde o čas nejnovějšího měření. Bez zámku/generace po fetchi.

**Závislosti.** _get_connection; _decrypt; _fetch_readings; _is_transient_fetch_error/_upstream_http_status; _readings_to_items; cgm_guard; GlucoseService.create_batch; db.commit.

Event role: žádná; jde o přímou Python definici. Evidence je statická, nikoli spuštění této funkce.

<a id="SYMBOL-c930220eb50c263b"></a>
## `_get_encryption_key`

ID: `SYMBOL-c930220eb50c263b`. Druh: `function`. Zdroj `backend/routers/dexcom.py:47–57`; SHA-256 `1789d2ddddbd9afb6399603c4ebc4aa16fa84dc64c189144d646f4d99a42bee4`. Byte rozsah `[1800,2282)`.

```python
def _get_encryption_key() -> str:
```

**Účel.** Zprostředkuje neprázdný společný klíč pro konstrukci Dexcom service.

**Vstupy a předpoklady.** settings.cred_encryption_key načtený existující konfigurací; skutečná hodnota nebyla při revizi čtena.

**Výstup a návrat.** str key nebo HTTPException 500 s detail Dexcom encryption key not configured.

**Postup a pravidla.** Přečte property settings a testuje truthiness. Nekontroluje Fernet formát ani soulad s uloženým ciphertextem.

**Vedlejší účinky.** Žádný DB zápis ani provider kontakt.

**Chyby a prázdné hodnoty.** Chybějící klíč → HTTP 500. Chyby config property mohou propagovat. Jméno DEXCOM_ENCRYPTION_KEY v komentářích jiných modulů není skutečná použitá property.

**Skuteční volající.** FastAPI dependency _service pro POST connect i DELETE disconnect; GET status tuto dependency nemá.

**Čas a souběh.** Vyhodnocuje se při řešení request dependencies; zde není fallback výpočet, cache ani rotace klíče.

**Závislosti.** config.settings.cred_encryption_key (pouze odkaz ze zdroje, config nebyl importován); FastAPI HTTPException/status.

Event role: žádná; jde o přímou Python definici. Evidence je statická, nikoli spuštění této funkce.

<a id="SYMBOL-c8e252ab7e1545fb"></a>
## `_service`

ID: `SYMBOL-c8e252ab7e1545fb`. Druh: `function`. Zdroj `backend/routers/dexcom.py:60–64`; SHA-256 `1789d2ddddbd9afb6399603c4ebc4aa16fa84dc64c189144d646f4d99a42bee4`. Byte rozsah `[2285,2447)`.

```python
def _service(
    db: AsyncSession = Depends(get_db),
    key: str = Depends(_get_encryption_key),
) -> DexcomShareService:
```

**Účel.** Poskládá DexcomShareService z requestové DB session a získaného klíče.

**Vstupy a předpoklady.** db=Depends(get_db), key=Depends(_get_encryption_key).

**Výstup a návrat.** DexcomShareService instance.

**Postup a pravidla.** Jedno volání konstruktoru s db a key; neprovádí login, SELECT ani ověření uložených údajů.

**Vedlejší účinky.** Vytvoření service/Fernet v paměti; životnost DB session řídí get_db mimo scope.

**Chyby a prázdné hodnoty.** HTTP chyba závislosti a chyby neplatného Fernet klíče mohou skončit před tělem route. Zde nejsou zachyceny.

**Skuteční volající.** FastAPI service dependency v router connect/disconnect, nikoli router get_status.

**Čas a souběh.** Instance pro vyřešenou závislost requestu; nevytváří globální klient nebo session cache.

**Závislosti.** get_db; _get_encryption_key; DexcomShareService.__init__.

Event role: žádná; jde o přímou Python definici. Evidence je statická, nikoli spuštění této funkce.

<a id="SYMBOL-f2365b101a14cbce"></a>
## `connect`

ID: `SYMBOL-f2365b101a14cbce`. Druh: `async-function`. Zdroj `backend/routers/dexcom.py:77–92`; SHA-256 `1789d2ddddbd9afb6399603c4ebc4aa16fa84dc64c189144d646f4d99a42bee4`. Byte rozsah `[2800,3479)`.

```python
async def connect(
    data: DexcomConnectRequest,
    current_user=Depends(get_current_user),
    service: DexcomShareService = Depends(_service),
) -> DexcomConnectResponse:
```

Dekorátory: `router.post('/connect', response_model=DexcomConnectResponse, summary='Connect Dexcom Share account', description='Uloží Dexcom Share přihlašovací údaje (Fernet-šifrované). Ověří je testovacím fetchem. Heslo se NIKDY neloguje ani neukládá v plaintextu.', dependencies=[_CONSENT_GATE])`.

**Účel.** Obslouží autentizovaný POST /api/v1/dexcom/connect a přeloží servisní ValueError na veřejný HTTP kontrakt.

**Vstupy a předpoklady.** DexcomConnectRequest data, current_user=Depends(get_current_user), service=Depends(_service); route dependency souhlasu THIRD_PARTY_INTEGRATIONS.

**Výstup a návrat.** DexcomConnectResponse(connected=True,message="Dexcom Share připojen") po úspěchu; HTTP 401 BAD_CREDENTIALS nebo 502 DEXCOM_UNAVAILABLE pro zachycený ValueError.

**Postup a pravidla.** await service.connect(current_user.id, data.username,password,region). Zachytí libovolný ValueError: obsahuje-li jeho text BAD_CREDENTIALS, 401, jinak 502. Návratový bool nekontroluje.

**Vedlejší účinky.** Provider login/fetch a DB commit se dějí v service; route sama sestaví odpověď.

**Chyby a prázdné hodnoty.** Pydantic/dependency/auth chyby jsou mimo tento try. Souhlas gate blokuje jen při settings.consent_enforced=True; aktuální runtime flag nebyl zjišťován. Jiný typ chyby service propaguje.

**Skuteční volající.** FastAPI route registrovaná v main přes dexcom router /api/v1; mobilní klient je HTTP spotřebitel, nikoli přímé Python volání.

**Čas a souběh.** Síťové ověření je await thread fetch. Žádný background task se tu nevytváří; již existující scheduler později načte aktivní propojení.

**Závislosti.** DexcomConnectRequest/Response; get_current_user; _service; require_consent; DexcomShareService.connect.

Event role: žádná; jde o přímou Python definici. Evidence je statická, nikoli spuštění této funkce.

<a id="SYMBOL-290cbfc1aa2035d0"></a>
## `disconnect`

ID: `SYMBOL-290cbfc1aa2035d0`. Druh: `async-function`. Zdroj `backend/routers/dexcom.py:100–105`; SHA-256 `1789d2ddddbd9afb6399603c4ebc4aa16fa84dc64c189144d646f4d99a42bee4`. Byte rozsah `[3610,3793)`.

```python
async def disconnect(
    current_user=Depends(get_current_user),
    service: DexcomShareService = Depends(_service),
):
```

Dekorátory: `router.delete('/disconnect', status_code=status.HTTP_204_NO_CONTENT, summary='Disconnect Dexcom Share account')`.

**Účel.** Obslouží autentizovaný DELETE /api/v1/dexcom/disconnect jako lokální odpojení s odpovědí 204.

**Vstupy a předpoklady.** current_user=Depends(get_current_user), service=Depends(_service). Route nemá souhlasovou dependency.

**Výstup a návrat.** None při HTTP 204 i pokud service.disconnect vrátí False.

**Postup a pravidla.** await service.disconnect(current_user.id), návratovou hodnotu zahodí a vrátí None.

**Vedlejší účinky.** Deaktivace a vyprázdnění ciphertextů přes service; žádné smazání historických měření.

**Chyby a prázdné hodnoty.** Chyby závislostí/service propagují. Přestože route nemá consent gate, _service vyžaduje neprázdný a platný Fernet klíč i pro operaci, která údaje nedešifruje.

**Skuteční volající.** FastAPI DELETE route pod /api/v1; vzdálený provider logout se zde nevolá.

**Čas a souběh.** Probíhající provider fetch nečeká na nový stav a není touto routou rušen. Opakované volání s existujícím řádkem znovu commitne updated_at.

**Závislosti.** get_current_user; _service/_get_encryption_key; DexcomShareService.disconnect; status.HTTP_204_NO_CONTENT.

Event role: žádná; jde o přímou Python definici. Evidence je statická, nikoli spuštění této funkce.

<a id="SYMBOL-1b52db982ba30d90"></a>
## `get_status`

ID: `SYMBOL-1b52db982ba30d90`. Druh: `async-function`. Zdroj `backend/routers/dexcom.py:113–128`; SHA-256 `1789d2ddddbd9afb6399603c4ebc4aa16fa84dc64c189144d646f4d99a42bee4`. Byte rozsah `[3913,4553)`.

```python
async def get_status(
    current_user=Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
) -> DexcomStatusResponse:
```

Dekorátory: `router.get('/status', response_model=DexcomStatusResponse, summary='Dexcom Share connection status')`.

**Účel.** Obslouží autentizovaný GET /api/v1/dexcom/status bez požadavku na šifrovací klíč.

**Vstupy a předpoklady.** current_user=Depends(get_current_user); db=Depends(get_db).

**Výstup a návrat.** DexcomStatusResponse: connected=False s nullable defaulty, nebo True/region/ISO last_sync_at.

**Postup a pravidla.** Přímý SELECT DexcomConnection podle current_user.id a scalar_one_or_none. Žádný service, decrypt ani provider fetch. Neaktivní řádek vrací totéž jako chybějící.

**Vedlejší účinky.** Jediné DB čtení.

**Chyby a prázdné hodnoty.** DB a serializační chyby propagují; auth dependency může odmítnout request. connected pouze odpovídá lokálnímu is_active, nikoli platnosti hesla nebo stáří měření.

**Skuteční volající.** FastAPI GET route pod /api/v1; nevolá stejnojmennou servisní get_status.

**Čas a souběh.** last_sync je volitelná kotva poslední neprázdné normalizované synchronizace. Route její věk nevyhodnocuje a při reconnect může ukazovat starší kotvu.

**Závislosti.** get_db/get_current_user; DexcomConnection; SQLAlchemy select; DexcomStatusResponse.

Event role: žádná; jde o přímou Python definici. Evidence je statická, nikoli spuštění této funkce.

<a id="SYMBOL-a76a2b505866e9f9"></a>
## `DexcomConnectRequest`

ID: `SYMBOL-a76a2b505866e9f9`. Druh: `class`. Zdroj `backend/schemas/dexcom.py:7–13`; SHA-256 `2966cf1c9951bb60cac81ae7f8119791d83e33a87ae6ffe3a8b03bd023c1ff2c`. Byte rozsah `[122,518)`.

```python
class DexcomConnectRequest(BaseModel):
```

**Účel.** Vymezuje veřejný vstup pro POST připojení Share účtu.

**Vstupy a předpoklady.** Pole username a password jako str délky 1–255; region str s regexem ^(us|ous|jp)$, výchozí ous.

**Výstup a návrat.** Pydantic instance předaná router connect; při nesplněné validaci framework odmítne request.

**Postup a pravidla.** Deklarativní Field omezení bez vlastního validatoru. Žádný trim, rozlišení email/telefon/UUID nebo přihlášení; UUID rozlišuje až _build_client.

**Vedlejší účinky.** Pouze validace/model v paměti. Model sám nešifruje, nepersistuje a nemaže heslo z paměti.

**Chyby a prázdné hodnoty.** ValidationError při nevyhovujícím tvaru; přesný FastAPI error envelope řídí framework mimo scope. Řetězec složený z mezer splňuje délku a není zde odstraněn.

**Skuteční volající.** routers.dexcom.connect jako request body.

**Čas a souběh.** Region platí pro nové připojení; jeho deklarace nepotvrzuje funkčnost legacy pydexcom fallbacku pro jp. Default je aplikační volba, nikoli automatická detekce geografické oblasti.

**Závislosti.** Pydantic BaseModel/Field; router DexcomShareService.connect a _build_client.

Event role: žádná; jde o přímou Python definici. Evidence je statická, nikoli spuštění této funkce.

<a id="SYMBOL-f3b7ecd6d61334ec"></a>
## `DexcomConnectResponse`

ID: `SYMBOL-f3b7ecd6d61334ec`. Druh: `class`. Zdroj `backend/schemas/dexcom.py:16–18`; SHA-256 `2966cf1c9951bb60cac81ae7f8119791d83e33a87ae6ffe3a8b03bd023c1ff2c`. Byte rozsah `[521,597)`.

```python
class DexcomConnectResponse(BaseModel):
```

**Účel.** Vymezuje úspěšnou odpověď připojení pro mobilního klienta.

**Vstupy a předpoklady.** Povinné connected:bool a message:str.

**Výstup a návrat.** Pydantic model použitý jako response_model POST connect.

**Postup a pravidla.** Dvě deklarativní povinná pole; bez vlastní metody nebo logiky ověření provideru.

**Vedlejší účinky.** Pouze konstrukce a serializace odpovědi; neobsahuje přihlašovací údaje.

**Chyby a prázdné hodnoty.** Při nevalidních datech model/framework validace; chybové HTTP odpovědi router vytváří zvlášť a do tohoto modelu je nebalí.

**Skuteční volající.** routers.dexcom.connect vytváří connected=True a pevnou českou message.

**Čas a souběh.** connected je výsledek konkrétního dokončeného connect, ne trvalá garance dostupnosti dat.

**Závislosti.** Pydantic BaseModel; FastAPI response_model; routers.dexcom.connect.

Event role: žádná; jde o přímou Python definici. Evidence je statická, nikoli spuštění této funkce.

<a id="SYMBOL-83cb56222f76356a"></a>
## `DexcomStatusResponse`

ID: `SYMBOL-83cb56222f76356a`. Druh: `class`. Zdroj `backend/schemas/dexcom.py:21–24`; SHA-256 `2966cf1c9951bb60cac81ae7f8119791d83e33a87ae6ffe3a8b03bd023c1ff2c`. Byte rozsah `[600,727)`.

```python
class DexcomStatusResponse(BaseModel):
```

**Účel.** Vymezuje lokální stav propojení v odpovědi GET status.

**Vstupy a předpoklady.** Povinné connected:bool; region:Optional[str]=None a last_sync:Optional[str]=None.

**Výstup a návrat.** Pydantic model se třemi poli; last_sync je řetězec nebo null.

**Postup a pravidla.** Deklarativní pole bez vlastní validace region enumu, ISO formátu, pásma nebo čerstvosti last_sync. ISO text sestavuje router z DB datetime.

**Vedlejší účinky.** Pouze konstrukce a serializace modelu, bez DB nebo sítě.

**Chyby a prázdné hodnoty.** Obecné typové validační chyby Pydantic; absence nullable polí není chyba. Model neodmítne starou kotvu ani region mimo request regex.

**Skuteční volající.** routers.dexcom.get_status jako response_model a explicitní konstruktor.

**Čas a souběh.** Chybějící či neaktivní propojení schová uložený region i last_sync za null; null není potvrzení absence historických glykémií.

**Závislosti.** Pydantic BaseModel; Optional; routers.dexcom.get_status; DexcomConnection.

Event role: žádná; jde o přímou Python definici. Evidence je statická, nikoli spuštění této funkce.
