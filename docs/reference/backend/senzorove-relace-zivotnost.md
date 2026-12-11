# Reference serverových senzorových relací a životnosti

Vlastník oblasti: backend a evidence senzorů. [Platnost vydání](../../zmeny/vydani.md) · [Technické návaznosti](../../technika/senzorove-relace-zivotnost.md) · [API](../../api/operace/sensor_sessions.md) · [Model](modely.md#symbol-db35ed847b0245a9). Karty uvádějí vlastní rozsah zdrojové kontroly. Výchozí mapa, `family_of` a `default_duration_days` zahrnují aktuální podporu Syai; jde o ruční statický přezkum bez nových runtime/SQL případů. Generované konstruktory nejsou další vlastní definice. U nezměněných karet zůstává dřívější evidence; jejich staré offsety nejsou nově regenerované.



<a id="symbol-b989ec4af15c3b27"></a>
### `DEFAULT_DURATION_DAYS`

**ID:** `SYMBOL-b989ec4af15c3b27` · **Zdroj:** `backend/services/sensor_lifetime.py:30–46`.

Drží aplikační výchozí očekávanou délku senzoru podle přesného klíče typu.

**Vstupy a výstup:** Deset položek modelů nebo zdrojových voleb; Syai model syai_tag i volba syai mají 14 dnů. Nejde o hodnotu z fyzického senzoru či cloudu. dict[str,int] s dny: libre2plus/libre3plus15, libre3/libre2/syai_tag/syai14, dexcom_one_plus/dexcom_g6/dexcom_g7/dexcom10.

**Postup:** default_duration_days provede strip/lower a přesný get; neznámý/None vrací oddělený FALLBACK_DURATION_DAYS14. Prefixové family_of není lookup této mapy.

**Účinky a meze:** Samotný literál bez I/O; volající čte programovou editovatelnou předvolbu. Uloženou session, hardware ani skutečný konec tato konstanta nemění. 14 dní pro Syai je výchozí softwarový kontrakt, nikoli nové medicínské doporučení nebo nezávisle ověřená specifikace výrobce. Neznámý klíč může také dostat fallback 14 bez rozpoznání Syai.

**Volající a návaznosti:** default_duration_days; serverový detected_sensor volá výslovně libre2plus a vrací 15, nikoli automatický model Syai. Mobil má samostatný Dart protějšek, jeho všechny UI větve se zde znovu neověřují.

**Životní cyklus a ověření:** Konstanta je načtena v procesu. Není to serverový env přepínač ani dynamické čtení nastavení účtu. Ruční statický přezkum aktuální jednotky, bez běhu aplikace, testů, produkčních dat nebo klinické revize.

<a id="SYMBOL-a05be9545cc4ea04"></a>
## `family_of`

ID `SYMBOL-a05be9545cc4ea04`; druh `function`. Zdroj `backend/services/sensor_lifetime.py:74–98`. Aktuální byte offsety nebyly regenerovány; starý rozsah zůstává jen v interní historické evidenci.

```python
def family_of(sensor_type: Optional[str]) -> Optional[str]:
```

**Účel.** Rozliší rodinu modelu nebo typu senzoru pro toleranční match aktivace Libre.

**Vstupy a předpoklady.** Optional[str] sensor_type; přímé volání neprovádí validaci typu.

**Výstup a návrat.** libre, dexcom, syai nebo None.

**Postup a pravidla.** Nepravdivý vstup vrací None. Trim/lower; prázdné nebo přesné none vrací None; předpony libre, dexcom a syai určují příslušnou rodinu. I neznámý text začínající syai se tedy zařadí do rodiny syai; nejde o seznam podporovaných modelů nebo potvrzení hardware.

**Vedlejší účinky.** Bez DB, sítě a zápisů.

**Chyby a prázdné hodnoty.** Neznámý text →None; truthy neřetězcový objekt může selhat na strip/lower.

**Skuteční volající.** `routers.sensor_sessions.detected_sensor` pro časovou větev shody aktivace Libre: známou rodinu Syai přeskočí. Přesná shoda neprázdného sériového čísla se ale zkouší dříve bez ohledu na rodinu. Mobil má samostatný Dart protějšek, nikoli Python volání.

**Čas a souběh.** Bez hodin a stavu; neověřuje současnou aktivitu, expiraci nebo kvalitu měření.

**Závislosti.** str.strip/lower/startswith; pravidlo rodin v sensor_lifetime.

Event role: žádná samostatná callback role. Evidence je statická, tato definice se nespouštěla.

<a id="SYMBOL-d5f921d8a7fc7989"></a>
## `default_duration_days`

ID `SYMBOL-d5f921d8a7fc7989`; druh `function`. Zdroj `backend/services/sensor_lifetime.py:101–105`. Aktuální byte offsety nebyly regenerovány.

```python
def default_duration_days(sensor_type: Optional[str]) -> int:
```

**Účel.** Najde aplikační výchozí počet dní pro pojmenovaný typ, případně fallback.

**Vstupy a předpoklady.** Optional[str] sensor_type; DEFAULT_DURATION_DAYS.

**Výstup a návrat.** int, z mapy nebo FALLBACK_DURATION_DAYS=14.

**Postup a pravidla.** Pro nepravdivý vstup vrátí 14, jinak hledá trim/lower přesný klíč. Mapa má libre2plus/libre3plus 15; libre3/libre2/syai_tag/syai 14; dexcom_one_plus/dexcom_g6/dexcom_g7/dexcom 10 dní. Není to prefixová `family_of`: například syai_neznamy_model nemá vlastní položku, ačkoli dostane stejných 14 dní přes obecný fallback.

**Vedlejší účinky.** Čtení konstanty bez DB/sítě.

**Chyby a prázdné hodnoty.** Neznámý klíč →14, ale truthy neřetězcový vstup může vyhodit chybu atributu. Defaulty nejsou ověřenou výrobní specifikací každého konkrétního senzoru.

**Skuteční volající.** detected_sensor výslovně s libre2plus; přímý server caller podle skutečného sensor_type nebyl nalezen.

**Čas a souběh.** Default není dynamické načtení cloudu nebo zbývající životnost; uživatelská session nese svou vlastní délku.

**Závislosti.** DEFAULT_DURATION_DAYS; FALLBACK_DURATION_DAYS.

Event role: žádná samostatná callback role. Evidence je statická, tato definice se nespouštěla.

<a id="SYMBOL-8b2fda03c16fe3f7"></a>
## `clamp_duration_days`

ID `SYMBOL-8b2fda03c16fe3f7`; druh `function`. Zdroj `backend/services/sensor_lifetime.py:108–120`, SHA256 `3f8612d8db94a0ac6a6913258afbd34b48e3c09d174df71fd18428ee6ada4d53`; byte rozsah `[4617,5140)`.

```python
def clamp_duration_days(days: Optional[float]) -> int:
```

**Účel.** Převede interní vstup délky na celé dny v aplikačních mezích 1–30.

**Vstupy a předpoklady.** Optional[float] days; funkce přijme i hodnoty převoditelné float, nikoli jen anotovaný typ.

**Výstup a návrat.** int v 1–30 pro úspěšný převod; fallback 14 pro None/TypeError/ValueError.

**Postup a pravidla.** None →14. float→round bez ndigits→int a potom min/max. Round používá Python nejbližší sudé při půlce; nejde o truncation ani zaokrouhlení vždy nahoru.

**Vedlejší účinky.** Bez persistentních účinků.

**Chyby a prázdné hodnoty.** NaN vede při round k ValueError a fallback; infinity/některé přetečené převody mohou vyhodit OverflowError, který zde zachycen není. Docstring nikdy nevyhodí proto platí užší než implementace.

**Skuteční volající.** evaluate, notification_times a routers.sensor_sessions.upsert_sensor_sessions. HTTP request předtím validuje int 1–30, takže interní float fallback není plný veřejný HTTP kontrakt.

**Čas a souběh.** Bez času; hodnota znamená celé 24h bloky v pozdějším výpočtu.

**Závislosti.** float, round, int, min/max; MIN_DURATION_DAYS=1;MAX_DURATION_DAYS=30;fallback 14.

Event role: žádná samostatná callback role. Evidence je statická, tato definice se nespouštěla.

<a id="SYMBOL-64c6d87057cb8de7"></a>
## `_as_utc`

ID `SYMBOL-64c6d87057cb8de7`; druh `function`. Zdroj `backend/services/sensor_lifetime.py:123–127`, SHA256 `3f8612d8db94a0ac6a6913258afbd34b48e3c09d174df71fd18428ee6ada4d53`; byte rozsah `[5143,5375)`.

```python
def _as_utc(dt: datetime) -> datetime:
```

**Účel.** Sjednotí povinný datetime výpočtu do aware UTC.

**Vstupy a předpoklady.** datetime dt; None není deklarovaný ani ošetřený vstup.

**Výstup a návrat.** datetime s UTC pásmem.

**Postup a pravidla.** tzinfo is None →replace(tzinfo=UTC), jinak astimezone(UTC). Naivní čas označuje UTC a nemění jeho hodiny.

**Vedlejší účinky.** Nový datetime bez DB a sítě.

**Chyby a prázdné hodnoty.** Chyby typu, časového rozsahu či nestandardního tzinfo propagují; nepřekládá je na fallback.

**Skuteční volající.** evaluate pro started_at/now a notification_times pro started_at. Router má vlastní nullable helper stejného jména.

**Čas a souběh.** Toto pravidlo je jiné než Dexcom dt.timestamp(): zde naivní hodiny znamenají UTC. Nepoužívá lokální čas serveru k odhadu pásma.

**Závislosti.** datetime.replace/astimezone; timezone.utc.

Event role: žádná samostatná callback role. Evidence je statická, tato definice se nespouštěla.

<a id="SYMBOL-121a95308e7ec972"></a>
## `SensorLifetime`

ID `SYMBOL-121a95308e7ec972`; druh `class`. Zdroj `backend/services/sensor_lifetime.py:131–156`, SHA256 `3f8612d8db94a0ac6a6913258afbd34b48e3c09d174df71fd18428ee6ada4d53`; byte rozsah `[5402,6506)`.

```python
class SensorLifetime:
```

Dekorátory: `dataclass(frozen=True)`.

**Účel.** Nese odvozený stav jedné očekávané životnosti jako frozen dataclass.

**Vstupy a předpoklady.** started_at,duration_days,ends_at,remaining_seconds,remaining_days,remaining_hours,overdue_days,state; vše povinné deklarované field.

**Výstup a návrat.** Instance SensorLifetime s property is_overdue; dataclass konstruktor je generovaný, nikoli další vlastní definice.

**Postup a pravidla.** Deklaruje datové pole a odvozený boolean. Výpočet a clamp dělá evaluate, přímý konstruktor neověřuje hodnoty nebo povolený state.

**Vedlejší účinky.** Objekt v paměti; frozen omezuje běžné přepisování atributů.

**Chyby a prázdné hodnoty.** Chybějící field při konstrukci je chyba; neexistuje Pydantic ani business validace konzistence.

**Skuteční volající.** evaluate vytváří obě větve, router _to_response čte výsledná pole.

**Čas a souběh.** remaining_seconds může být záporné; remaining_days/hours a overdue_days vytvořené evaluate jsou nezáporné. Pole nevyjadřují zjištěnou životnost hardware.

**Závislosti.** dataclasses.dataclass(frozen=True); datetime; evaluate; property is_overdue.

Event role: žádná samostatná callback role. Evidence je statická, tato definice se nespouštěla.

<a id="SYMBOL-535a0fdba729c3b2"></a>
## `SensorLifetime.is_overdue`

ID `SYMBOL-535a0fdba729c3b2`; druh `function`. Zdroj `backend/services/sensor_lifetime.py:155–156`, SHA256 `3f8612d8db94a0ac6a6913258afbd34b48e3c09d174df71fd18428ee6ada4d53`; byte rozsah `[6438,6506)`.

```python
def is_overdue(self) -> bool:
```

Dekorátory: `property`.

**Účel.** Vrátí, zda explicitní stav datového výsledku je overdue.

**Vstupy a předpoklady.** self.state, bez použití ends_at nebo hodin.

**Výstup a návrat.** bool výsledku state==overdue.

**Postup a pravidla.** Jedno porovnání řetězce; nezávisí na remaining_seconds a nic nepřepočítává.

**Vedlejší účinky.** Bez účinků.

**Chyby a prázdné hodnoty.** Jiný stav vrací False; případná ručně nekonzistentní dataclass se neopravuje.

**Skuteční volající.** Nenalezen aktivní serverový vlastní caller mimo samotnou deklaraci; router používá life.state přímo.

**Čas a souběh.** Nečte now, takže po čase sám nepřejde do overdue. Výsledek je snapshot z evaluate.

**Závislosti.** Python property; SensorLifetime.state.

Event role: žádná samostatná callback role. Evidence je statická, tato definice se nespouštěla.

<a id="SYMBOL-bcf47ad4cde2eb7f"></a>
## `evaluate`

ID `SYMBOL-bcf47ad4cde2eb7f`; druh `function`. Zdroj `backend/services/sensor_lifetime.py:159–218`, SHA256 `3f8612d8db94a0ac6a6913258afbd34b48e3c09d174df71fd18428ee6ada4d53`; byte rozsah `[6509,9254)`.

```python
def evaluate(
    started_at: datetime,
    duration_days: Optional[float],
    now: Optional[datetime] = None,
) -> SensorLifetime:
```

**Účel.** Spočítá očekávaný konec a zobrazitelný stav ručně vedené session.

**Vstupy a předpoklady.** started_at:datetime;duration_days:Optional[float];now:Optional[datetime]=None.

**Výstup a návrat.** SensorLifetime s UTC started/ends_at, clamped duration a snapshotem času.

**Postup a pravidla.** Převede UTC, clampne délku, končí started+timedelta(days). r=(ends-reference).total_seconds(). Pro r<=0 vrátí overdue, days/hours 0, overdue_days=ceil(-r/86400). Pro r>0: days=floor(r/86400),hours=floor(r/3600),overdue 0; state ending pokud r<=2*86400, jinak ok.

**Vedlejší účinky.** Jen výpočet a případné čtení hodin.

**Chyby a prázdné hodnoty.** Nehlídá started v budoucnu ani skutečnou aktivaci senzoru. Chyby datetime arithmetic/clamp propagují; žádný obecný catch. DEXCOM_GRACE_HOURS se nepřičítá.

**Skuteční volající.** routers.sensor_sessions._to_response pro aktivní i ukončené řádky.

**Čas a souběh.** N×24h v UTC, nikoli kalendářní den a lokální půlnoc. Přesně při expiraci overdue a overdue_days 0. Budoucí started dovolí remaining větší než celou délku. Now se pro každý caller výpočet bere samostatně.

**Závislosti.** _as_utc;clamp_duration_days;SensorLifetime;math.ceil;WARN_DAYS=2;datetime.now(UTC).

Event role: žádná samostatná callback role. Evidence je statická, tato definice se nespouštěla.

<a id="SYMBOL-db96a64aa918a8be"></a>
## `notification_times`

ID `SYMBOL-db96a64aa918a8be`; druh `function`. Zdroj `backend/services/sensor_lifetime.py:221–240`, SHA256 `3f8612d8db94a0ac6a6913258afbd34b48e3c09d174df71fd18428ee6ada4d53`; byte rozsah `[9257,10148)`.

```python
def notification_times(
    started_at: datetime, duration_days: Optional[float]
) -> list[tuple[int, datetime]]:
```

**Účel.** Vypočte kalendář očekávaných připomínek bez jejich naplánování nebo odeslání.

**Vstupy a předpoklady.** started_at:datetime;duration_days:Optional[float];NOTIFY_DAYS_BEFORE=(2,1).

**Výstup a návrat.** Chronologický list[(int dní_předem,datetime UTC)]; může být prázdný.

**Postup a pravidla.** UTC/clamp,ends=started+days. Pro každý before vynechá before>=days, jinak přidá ends-before dní; sort pomocí vlastní lambda podle datetime.

**Vedlejší účinky.** Seznam v paměti; žádné plánování, push, DB nebo síť.

**Chyby a prázdné hodnoty.** Nevyřazuje minulé termíny a nečte now. Chyby vstupů, clamp nebo datetime propagují. Délka 1 nemá žádný termín.

**Skuteční volající.** Nenalezen aktivní server caller/import kromě definice. Router tuto funkci nevolá a nevrací její seznam; mobil řeší své připomínky samostatně.

**Čas a souběh.** Předstih přesně celého trvání je vynechán; pro délku 2 zůstane pouze 1 den. Termíny jsou absolutní 24h odstupy; grace 12h se nepřidává.

**Závislosti.** _as_utc;clamp_duration_days;timedelta;NOTIFY_DAYS_BEFORE;notification_times.lambda#1.

Event role: žádná samostatná callback role. Evidence je statická, tato definice se nespouštěla.

<a id="SYMBOL-e685e64cbb31f945"></a>
## `notification_times.lambda#1`

ID `SYMBOL-e685e64cbb31f945`; druh `callback`. Zdroj `backend/services/sensor_lifetime.py:239–239`, SHA256 `3f8612d8db94a0ac6a6913258afbd34b48e3c09d174df71fd18428ee6ada4d53`; byte rozsah `[10112,10132)`.

```python
lambda item: item[1]
```

**Účel.** Vrátí čas jako klíč chronologického seřazení vytvořených připomínek.

**Vstupy a předpoklady.** item tuple(before_days,notification_datetime) z lokálního out.

**Výstup a návrat.** item[1], tedy datetime, nikoli počet dní předem.

**Postup a pravidla.** Pouze index 1; list.sort key řadí termíny vzestupně.

**Vedlejší účinky.** Žádný vlastní zápis; vnější sort přeuspořádá lokální seznam.

**Chyby a prázdné hodnoty.** Nesprávný tuple by mohl vyhodit IndexError/TypeError, ale vlastní producer dává dvouprvkové tuple.

**Skuteční volající.** notification_times v out.sort(key=...).

**Čas a souběh.** Nesahá na now; řadí i termíny v minulosti. Nejde o callback doručení notifikace.

**Závislosti.** list.sort;tuple index 1; event role sort_notification_instants.

Stabilní role callbacku: `notification_times.sort_notification_instants`; jde o sort key, nikoli notifikační dispatch.

<a id="SYMBOL-bb6c77e1e5118864"></a>
## `_as_utc`

ID `SYMBOL-bb6c77e1e5118864`; druh `function`. Zdroj `backend/routers/sensor_sessions.py:86–96`, SHA256 `e08fbf21d3bfbfd58d218d05c45b0cb56e8df5233eaa35e1e40ceb31ff8559ee`; byte rozsah `[3686,4119)`.

```python
def _as_utc(dt: Optional[datetime]) -> Optional[datetime]:
```

**Účel.** Převede volitelný čas z requestu či DB na aware UTC.

**Vstupy a předpoklady.** Optional[datetime] dt.

**Výstup a návrat.** None pro None, jinak datetime UTC.

**Postup a pravidla.** None vrátí; naive označí UTC bez posunu hodin, aware převede astimezone UTC.

**Vedlejší účinky.** Bez DB změny a bez sítě.

**Chyby a prázdné hodnoty.** Nesprávný typ/časový rozsah propaguje; nejde o parser textového času. Pydantic parsing je před tímto helperem.

**Skuteční volající.** detected_sensor pro aktivaci a started;upsert_sensor_sessions pro started a ended.

**Čas a souběh.** Naivní input se považuje za UTC, ne lokální zónu uživatele. Odlišuje se od povinného stejnojmenného helperu service nullable kontraktem.

**Závislosti.** datetime.replace/astimezone;timezone.utc.

Event role: žádná samostatná callback role. Evidence je statická, tato definice se nespouštěla.

<a id="SYMBOL-a77b7599e607f20d"></a>
## `SensorSessionIn`

ID `SYMBOL-a77b7599e607f20d`; druh `class`. Zdroj `backend/routers/sensor_sessions.py:100–128`, SHA256 `e08fbf21d3bfbfd58d218d05c45b0cb56e8df5233eaa35e1e40ceb31ff8559ee`; byte rozsah `[4203,5393)`.

```python
class SensorSessionIn(BaseModel):
```

**Účel.** Vymezuje jednu uživatelskou session přijímanou do serverové zálohy.

**Vstupy a předpoklady.** client_session_id str 1–64;started_at datetime;expected_duration_days int 1–30;sensor_type nullable str <=50;source str <=20 default manual;serial nullable str <=100;ended_at optional datetime;supply_deducted bool default False.

**Výstup a návrat.** Pydantic model v SensorSessionsPut.sessions; neověřuje existenci senzoru nebo UUID formát ID.

**Postup a pravidla.** Délky a int meze Field, vlastní after validátory normalizují type a source. started není omezen na minulost a ended není porovnán se started.

**Vedlejší účinky.** Pouze validace v paměti; supply flag nemění zásoby.

**Chyby a prázdné hodnoty.** Validační chyby pole mohou odmítnout celý request před route. Neznámý sensor_type je povolen. Délkový limit se uplatní před after normalizací.

**Skuteční volající.** SensorSessionsPut v PUT; následně upsert_sensor_sessions.

**Čas a souběh.** Datetime může být naive a route ho označí UTC. Source auto_llu není důkaz potvrzení nebo skutečné detekce; server věří klientskému štítku.

**Závislosti.** Pydantic BaseModel/Field/field_validator;MIN/MAX_DURATION_DAYS;_norm_type/_norm_source.

Event role: žádná samostatná callback role. Evidence je statická, tato definice se nespouštěla.

<a id="SYMBOL-9f555e8fdc7d63da"></a>
## `SensorSessionIn._norm_type`

ID `SYMBOL-9f555e8fdc7d63da`; druh `function`. Zdroj `backend/routers/sensor_sessions.py:116–120`, SHA256 `e08fbf21d3bfbfd58d218d05c45b0cb56e8df5233eaa35e1e40ceb31ff8559ee`; byte rozsah `[4880,5036)`.

```python
def _norm_type(cls, v: Optional[str]) -> Optional[str]:
```

Dekorátory: `field_validator("sensor_type")`, `classmethod`.

**Účel.** Normalizuje volitelný text sensor_type a ponechá i neznámý model.

**Vstupy a předpoklady.** classmethod cls;Optional[str] v po základní Pydantic validaci pole.

**Výstup a návrat.** None nebo trim/lower str.

**Postup a pravidla.** None ponechá, jinak strip/lower a prázdný výsledek→None. Nehledá v katalogu a neprovádí family match.

**Vedlejší účinky.** Změna normalizované hodnoty v modelu, bez DB.

**Chyby a prázdné hodnoty.** Vlastní přímé volání s chybným typem může selhat na strip; automaticky je to after validator.

**Skuteční volající.** Pydantic field_validator(sensor_type) při konstrukci SensorSessionIn.

**Čas a souběh.** Žádné hodiny; normalizace není rozhodnutí o nové či ukončené session.

**Závislosti.** classmethod;field_validator;str.strip/lower.

Event role: žádná samostatná callback role. Evidence je statická, tato definice se nespouštěla.

<a id="SYMBOL-db1ada699a415aa9"></a>
## `SensorSessionIn._norm_source`

ID `SYMBOL-db1ada699a415aa9`; druh `function`. Zdroj `backend/routers/sensor_sessions.py:124–128`, SHA256 `e08fbf21d3bfbfd58d218d05c45b0cb56e8df5233eaa35e1e40ceb31ff8559ee`; byte rozsah `[5090,5393)`.

```python
def _norm_source(cls, v: str) -> str:
```

Dekorátory: `field_validator("source")`, `classmethod`.

**Účel.** Sjednotí zdroj session na manual nebo auto_llu.

**Vstupy a předpoklady.** str v po Field validaci;classmethod cls.

**Výstup a návrat.** manual nebo auto_llu.

**Postup a pravidla.** (v or empty).strip().lower(); jiný text→manual. Neověřuje detekci, souhlas ani žádnou provider odpověď.

**Vedlejší účinky.** Pouze normalizace pole v paměti.

**Chyby a prázdné hodnoty.** Nesprávný typ nebo překročená délka může selhat už před after validátorem; None není deklarovaným povoleným request polem. Přímý v=None by přes or dal manual.

**Skuteční volající.** Pydantic field_validator(source) pro SensorSessionIn.

**Čas a souběh.** Bez časových pravidel; source je klientský štítek, nikoli audit uživatelského potvrzení.

**Závislosti.** field_validator;classmethod;str.strip/lower.

Event role: žádná samostatná callback role. Evidence je statická, tato definice se nespouštěla.

<a id="SYMBOL-cdcabc7798192543"></a>
## `SensorSessionsPut`

ID `SYMBOL-cdcabc7798192543`; druh `class`. Zdroj `backend/routers/sensor_sessions.py:131–132`, SHA256 `e08fbf21d3bfbfd58d218d05c45b0cb56e8df5233eaa35e1e40ceb31ff8559ee`; byte rozsah `[5396,5517)`.

```python
class SensorSessionsPut(BaseModel):
```

**Účel.** Obaluje dávku upsertů do maximálně 50 validovaných session.

**Vstupy a předpoklady.** Povinný List[SensorSessionIn] sessions, max_length 50; není deklarováno min_length.

**Výstup a návrat.** Pydantic request model; prázdný list je přípustný.

**Postup a pravidla.** Field omezuje počet a validuje každou položku. Neověřuje unikátnost client_session_id uvnitř seznamu a nepředstavuje úplný snapshot historie.

**Vedlejší účinky.** Pouze validace v paměti.

**Chyby a prázdné hodnoty.** Chybná položka nebo více než 50 odmítne request před route; žádné per-item rejects zde nejsou.

**Skuteční volající.** upsert_sensor_sessions jako body.

**Čas a souběh.** Pořadí položek může při opakovaném ID určit finální podobu téhož řádku. Nepřítomná session se na serveru nemaže.

**Závislosti.** BaseModel/Field;SensorSessionIn;MAX_SESSIONS_PER_REQUEST=50.

Event role: žádná samostatná callback role. Evidence je statická, tato definice se nespouštěla.

<a id="SYMBOL-f3c390b7e6cb9258"></a>
## `SensorSessionResponse`

ID `SYMBOL-f3c390b7e6cb9258`; druh `class`. Zdroj `backend/routers/sensor_sessions.py:135–155`, SHA256 `e08fbf21d3bfbfd58d218d05c45b0cb56e8df5233eaa35e1e40ceb31ff8559ee`; byte rozsah `[5520,6460)`.

```python
class SensorSessionResponse(BaseModel):
```

**Účel.** Vymezuje zálohovaná pole a odvozený odpočet v odpovědích list/PUT.

**Vstupy a předpoklady.** client_session_id,started_at,expected_duration_days,source,ends_at,remaining_days,overdue_days,state povinné; nullable type/serial/ended/updated, supply False a remaining_hours 0 default.

**Výstup a návrat.** Pydantic response model; state je volný str, nikoli Literal enum.

**Postup a pravidla.** Nevypočítává stav sám; _to_response předá uložené hodnoty a výsledek evaluate. Neobsahuje remaining_seconds, server ID ani tombstone flag.

**Vedlejší účinky.** Serializace response v paměti.

**Chyby a prázdné hodnoty.** Obecné validační chyby; nevaliduje vztah started/ended/ends nebo konzistenci čísel a state.

**Skuteční volající.** _to_response v GET list a PUT; FastAPI response_model list tohoto typu.

**Čas a souběh.** remaining_days/hours jsou celé 24h/1h bloky, ne kalendář. Stav ended vytváří router navíc k ok/ending/overdue z evaluate.

**Závislosti.** BaseModel;datetime;_to_response;SensorLifetime.

Event role: žádná samostatná callback role. Evidence je statická, tato definice se nespouštěla.

<a id="SYMBOL-f7be49b0bc2ded1e"></a>
## `DetectedSensorResponse`

ID `SYMBOL-f7be49b0bc2ded1e`; druh `class`. Zdroj `backend/routers/sensor_sessions.py:158–169`, SHA256 `e08fbf21d3bfbfd58d218d05c45b0cb56e8df5233eaa35e1e40ceb31ff8559ee`; byte rozsah `[6463,7018)`.

```python
class DetectedSensorResponse(BaseModel):
```

**Účel.** Popisuje návrh aktivace z uloženého Libre propojení.

**Vstupy a předpoklady.** available povinnýbool;nullable sensor_serial/activated_at/reason;already_tracked False;suggested_duration_days 14 default.

**Výstup a návrat.** Pydantic odpověď GET sessions/detected; nic nezakládá.

**Postup a pravidla.** Jen deklarace polí. False větev může přidat diagnostický reason, true explicitně nastaví sugerovaný default 15 pro libre2plus.

**Vedlejší účinky.** Pouze model/serializace.

**Chyby a prázdné hodnoty.** Model neověřuje stáří aktivace, důvěryhodnost serialu nebo stav propojení. Chybějící reason u available True je normální.

**Skuteční volající.** detected_sensor; mobil SensorSessionService.fetchDetected bere jen available True s parsovatelným aktivovaným časem.

**Čas a souběh.** Default 14 je schématický fallback; úspěšný router výslovně předává 15. Žádná expirace nebo sensor.w zde není odvozována.

**Závislosti.** BaseModel;detected_sensor;default_duration_days.

Event role: žádná samostatná callback role. Evidence je statická, tato definice se nespouštěla.

<a id="SYMBOL-cd49a2e85fcf68b2"></a>
## `_to_response`

ID `SYMBOL-cd49a2e85fcf68b2`; druh `function`. Zdroj `backend/routers/sensor_sessions.py:172–201`, SHA256 `e08fbf21d3bfbfd58d218d05c45b0cb56e8df5233eaa35e1e40ceb31ff8559ee`; byte rozsah `[7021,8203)`.

```python
def _to_response(row: SensorSession) -> SensorSessionResponse:
```

**Účel.** Převede uložený řádek do odpovědi a rozliší běžící od ručně ukončené session.

**Vstupy a předpoklady.** SensorSession row; started/duration/ended a zálohovaná metadata.

**Výstup a návrat.** SensorSessionResponse.

**Postup a pravidla.** ended_at!=None: evaluate s now=ended_at jen pro expected ends_at, state ended, všechny zbývající/overdue počty 0. Jinak evaluate s aktuálním now a použije jeho stav/počty. Vrací původní expected_duration_days přes int, source or manual a supply přes bool.

**Vedlejší účinky.** Výpočet a model v paměti; žádný DB dotaz/zápis.

**Chyby a prázdné hodnoty.** Výjimky evaluate/int/response validace propagují. U ručně nekonzistentní DB délky by evaluate clampnul, ale expected_duration_days v odpovědi zůstává původní int; route vstup 1–30 tuto běžnou cestu omezuje.

**Skuteční volající.** list_sensor_sessions a upsert_sensor_sessions pro každý výsledný řádek.

**Čas a souběh.** ended je určen pouhou nenulovostí ended_at i při budoucím/nelogickém času. ends_at zůstává očekávaný started+duration, není přepsán na skutečný ended_at. Jednotlivé aktivní řádky zachytí now zvlášť.

**Závislosti.** services.sensor_lifetime.evaluate;SensorSessionResponse;int/bool.

Event role: žádná samostatná callback role. Evidence je statická, tato definice se nespouštěla.

<a id="SYMBOL-be4bf80a3e44857c"></a>
## `list_sensor_sessions`

ID `SYMBOL-be4bf80a3e44857c`; druh `async-function`. Zdroj `backend/routers/sensor_sessions.py:210–225`, SHA256 `e08fbf21d3bfbfd58d218d05c45b0cb56e8df5233eaa35e1e40ceb31ff8559ee`; byte rozsah `[8443,9094)`.

```python
async def list_sensor_sessions(
    limit: int = Query(DEFAULT_LIST_LIMIT, ge=1, le=MAX_LIST_LIMIT),
    current_user=Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
) -> List[SensorSessionResponse]:
```

Dekorátory: `router.get(
    "/sessions",
    response_model=List[SensorSessionResponse],
    summary="Životnost senzoru — seznam sessions (nejnovější první)",
)`.

**Účel.** Vrátí omezený seznam nesmazaných session přihlášeného uživatele.

**Vstupy a předpoklady.** limit Query default 20, ge1, le100;current_user auth;AsyncSession db.

**Výstup a návrat.** List[SensorSessionResponse], může být prázdný.

**Postup a pravidla.** SELECT user_id a is_deleted=False, pořadí started_at DESC,id DESC, LIMIT. Všechny výsledky projde _to_response. Bez filtru ended_at, rodiny nebo expirace.

**Vedlejší účinky.** Jeden DB SELECT, pak výpočet odpovědí.

**Chyby a prázdné hodnoty.** DB a konverzní chyby propagují. Auth a limit validation před route; žádný per-row catch nebo stránkovací cursor.

**Skuteční volající.** FastAPI GET /api/v1/sensors/sessions; mobil SensorSessionsApiClient.list a pullIfEmpty (výchozí 20).

**Čas a souběh.** Stejné started_at má stabilizaci id DESC. Více běžících senzorů je povoleno; list nedokazuje jeden aktivní senzor. Odpočet se počítá při GET, neukládá se.

**Závislosti.** SensorSession;SQLAlchemy select;_to_response;get_current_user/get_db.

Event role: žádná samostatná callback role. Evidence je statická, tato definice se nespouštěla.

<a id="SYMBOL-01d0c3af77592702"></a>
## `detected_sensor`

ID `SYMBOL-01d0c3af77592702`; druh `async-function`. Zdroj `backend/routers/sensor_sessions.py:233–303`, SHA256 `e08fbf21d3bfbfd58d218d05c45b0cb56e8df5233eaa35e1e40ceb31ff8559ee`; byte rozsah `[9258,12385)`.

```python
async def detected_sensor(
    current_user=Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
) -> DetectedSensorResponse:
```

Dekorátory: `router.get(
    "/sessions/detected",
    response_model=DetectedSensorResponse,
    summary="Životnost senzoru — NÁVRH z LibreLinkUp (nic nezakládá)",
)`.

**Účel.** Nabídne uloženou aktivaci Libre jako návrh a heuristicky zjistí, zda už je sledovaná.

**Vstupy a předpoklady.** current_user auth;AsyncSession db;LibreConnection.sensor_serial/sensor_activated_at;vlastní nesmazané session.

**Výstup a návrat.** DetectedSensorResponse available False s no_libre_connection/no_activation_timestamp nebo available True s activated/serial/already_tracked/default15.

**Postup a pravidla.** SELECT LibreConnection jen podle user_id bez active filtru. Chybí řádek →False, chybí aktivace →False. Pak čte všechny nesmazané session včetně ended. Neprázdný shodný serial určí already i přes rodinu. Jinak známou jinou rodinu než libre přeskočí; stejná či neurčená rodina s |started-activated|<=12h určí already. Vrátí návrh bez zápisu.

**Vedlejší účinky.** Dvě DB čtení podle větve; žádný Abbott request, session insert nebo stock odečet.

**Chyby a prázdné hodnoty.** DB/normalizační chyby propagují; žádné ověření dostupnosti cloudu, aktivního propojení nebo čerstvosti metadat. Časový match se zkouší i při dvou přítomných, ale odlišných sériích.

**Skuteční volající.** FastAPI GET /api/v1/sensors/sessions/detected; SensorSessionsApiClient.detected→SensorSessionService.fetchDetected.

**Čas a souběh.** Časové okno 12h je oboustranné a včetně hranice; neomezuje stáří vůči now. Historická ukončená session může určit already. Suggested duration je libre2plus 15 dní, nikoli sensor.w.

**Závislosti.** LibreConnection;SensorSession;router _as_utc;family_of;default_duration_days;_DETECT_MATCH_WINDOW.

Event role: žádná samostatná callback role. Evidence je statická, tato definice se nespouštěla.

<a id="SYMBOL-24cd088eeb43300b"></a>
## `upsert_sensor_sessions`

ID `SYMBOL-24cd088eeb43300b`; druh `async-function`. Zdroj `backend/routers/sensor_sessions.py:312–370`, SHA256 `e08fbf21d3bfbfd58d218d05c45b0cb56e8df5233eaa35e1e40ceb31ff8559ee`; byte rozsah `[12590,14635)`.

```python
async def upsert_sensor_sessions(
    body: SensorSessionsPut,
    current_user=Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
) -> List[SensorSessionResponse]:
```

Dekorátory: `router.put(
    "/sessions",
    response_model=List[SensorSessionResponse],
    summary="Životnost senzoru — upsert sady (idempotentně dle client_session_id)",
    dependencies=[_CONSENT_GATE],
)`.

**Účel.** Uloží klientskou sadu jako upserty a případně obnoví dřívější tombstone.

**Vstupy a předpoklady.** SensorSessionsPut body;current_user auth;db;podmíněná consent gate CARE_ANALYTICS.

**Výstup a návrat.** List[SensorSessionResponse] pro každou dotčenou vstupní položku v pořadí; prázdný body→[].

**Postup a pravidla.** Neprázdná dávka SELECTne všechny uživatelovy řádky včetně smazaných do mapy ID. Pro každý input najde/vytvoří row a vloží do mapy, UTC/clamp/metadata plně přepíše, ended_at nullable, is_deleted=False a společné updated_at=now. Commit jednou, refresh každého touched a potom konverze. Chybějící ID nemaže.

**Vedlejší účinky.** DB čtení, insert/update, commit, N refresh a info count/created. supply_deducted se pouze kopíruje, zásoby se zde nemění.

**Chyby a prázdné hodnoty.** Bez per-item catch/rollback nebo OptimisticLock. Commit/refresh/konverze může selhat; po commitu už selhání odpovědi nezaručuje nezapsaná data. Souběžný create může narazit na unique(user,id).

**Skuteční volající.** FastAPI PUT /api/v1/sensors/sessions; mobil putAll, push s vlastní sériovou frontou.

**Čas a souběh.** Bez kontroly client updated_at/verze; poslední zpracovaná položka téhož ID přepíše tentýž objekt a opakované reference v response mají finální hodnoty. Opakovaný PUT mění updated_at a může oživit tombstone. Neuzavírá další běžící session.

**Závislosti.** SensorSessionsPut;SensorSession;_as_utc;clamp_duration_days;_to_response;require_consent CARE_ANALYTICS;db.commit/refresh.

Event role: žádná samostatná callback role. Evidence je statická, tato definice se nespouštěla.

<a id="SYMBOL-34a8c00e7ca8e889"></a>
## `delete_sensor_session`

ID `SYMBOL-34a8c00e7ca8e889`; druh `async-function`. Zdroj `backend/routers/sensor_sessions.py:378–402`, SHA256 `e08fbf21d3bfbfd58d218d05c45b0cb56e8df5233eaa35e1e40ceb31ff8559ee`; byte rozsah `[14799,15691)`.

```python
async def delete_sensor_session(
    client_session_id: str = Path(..., min_length=1, max_length=64),
    current_user=Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
):
```

Dekorátory: `router.delete(
    "/sessions/{client_session_id}",
    status_code=status.HTTP_204_NO_CONTENT,
    summary="Životnost senzoru — soft delete (tombstone)",
)`.

**Účel.** Označí vlastní session za smazanou a zamezí jejímu vydání v běžném GET listu.

**Vstupy a předpoklady.** client_session_id Path str 1–64,current_user auth,db.

**Výstup a návrat.** None/HTTP204 pro chybějící, cizí, již smazaný i nově smazaný záznam.

**Postup a pravidla.** SELECT user_id + client_session_id bez is_deleted filtru. Není row nebo už smazán→return. Jinak is_deleted=True,updated_at=now UTC,commit a log ID.

**Vedlejší účinky.** Soft delete a commit, bez smazání řádku/stock změny nebo provider akce.

**Chyby a prázdné hodnoty.** DB chyby propagují; žádný 404 ani odhalení cizího ID. Auth/path validace před route, consent gate nemá.

**Skuteční volající.** FastAPI DELETE /api/v1/sensors/sessions/{id};mobil api.delete a fronta čekajících smazání.

**Čas a souběh.** Opakované smazání nemění updated_at. Následující PUT téhož ID resetuje is_deleted; server zde nemá prioritu tombstone proti upsertu. Souběžné requesty nemají verzování.

**Závislosti.** SensorSession;SQLAlchemy select;datetime.now UTC;db.commit;get_current_user/get_db.

Event role: žádná samostatná callback role. Evidence je statická, tato definice se nespouštěla.
