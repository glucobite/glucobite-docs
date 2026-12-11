# CGM: úplná reference kvality a priority

[Reference](../README.md) · [Výklad a souvislosti](../../technika/cgm-zdroje-a-kvalita.md)

Vlastník: serverový příjem a výběr CGM. Platnost: statická kontrola zdroje 29. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Aktuální vestavěný registr má tři rodiny v pořadí Libre → Dexcom → Syai:

- `libre_linkup`: `libre_api`, `libre2`, `libre3`, `libre_ble`;
- `dexcom_share`: `dexcom_share`, `dexcom_g7`;
- `syai`: `syai_app`.

Při třech současných rodinách může porovnání projít tři dvojice: Libre–Dexcom, Libre–Syai a Dexcom–Syai. Vrací jednu průběžně vybranou kvalifikovanou dvojici, nikoli všechny rozpory. Protože nový nezaokrouhlený rozdíl porovnává s již zaokrouhleným `worst.delta`, nelze v pásmu setin slíbit striktní maximum původních rozdílů.

Dřívější sada 105 vykonaných kontrol patřila předchozí verzi registru bez Syai. Modul priorit je sice byte-identický, ale tehdejší běh nepokrýval jeho dnešní dynamickou závislost na tříčlenném registru. Současná revize B-3 je pouze statická: neběžel import aplikace, test, runtime, AST, databáze, SQL, HTTP, build, deploy ani zařízení. Dvě nové testové deklarace byly jen přečteny a mají stav NOT_EXECUTED.

Syai nemá serverový cloudový poller. Hodnotu `syai_app` zapisuje telefon a mobilní API nepřijímá `quality_flag`; aktuální serverový `GlucoseService` však po položkové validaci načte kontext stejného účtu a Syai aliasu, zavolá frozen guard a vypočtené příznaky předá `create_batch`. Telefon má vlastní liveness/prioritu, ale B-3 quality flag vzniká až na serveru. Libre a Dexcom se v této mobilní větvi nepřepočítávají, protože jejich guardy mají `server_poller=true`.

## `backend/services/cgm_ingest_guard.py` — celý modul

<a id="symbol-d76e7375046beafd"></a>

### `_ReadingLike`

**ID:** `SYMBOL-d76e7375046beafd`. Zdroj `backend/services/cgm_ingest_guard.py`, řádky 124–132.

```python
class _ReadingLike(Protocol):
```

**Účel:** Typový protokol měření s hodnotou v mmol/L a časem; quality guard přijímá i běžné objekty tohoto tvaru.

**Vstupy:** Objekt musí poskytovat value a timestamp.

**Výsledek:** Pouze strukturální typový kontrakt; nevytváří běhovou hodnotu.

**Postup:** Typový Protocol požaduje value v mmol/L a timestamp typu datetime; neobsahuje implementovanou validaci ani IO.

**Účinky:** Bez uložení, I/O nebo převodu časového pásma.

**Chyby a meze:** Typová anotace sama za běhu nic neověřuje.

**Souvislosti:** Používají jej evaluate a časové helpery serverového guardu.

**Životní cyklus:** Jednorázové synchronní vyhodnocení v kontextu volajícího, bez vlastního plánovače nebo automatického opakování.

<a id="symbol-eb58ae9a6f0447f8"></a>

### `SensorState`

**ID:** `SYMBOL-eb58ae9a6f0447f8`. Zdroj `backend/services/cgm_ingest_guard.py`, řádky 136–158.

```python
class SensorState:
```

**Účel:** Neměnný obal deklarovaného stavu senzoru včetně známé přítomnosti, expirace, identity a časů.

**Vstupy:** Pole known, present, expired, serial, activated_at, expires_at a absent_since.

**Výsledek:** Datová hodnota SensorState.

**Postup:** Frozen dataclass ukládá known=false a šest nullable údajů present, expired, serial, activated_at, expires_at, absent_since. Pole poskytují stav nebo hranice, sama nic nezjišťují.

**Účinky:** Konstrukce bez I/O.

**Chyby a meze:** Konstruktor neověřuje konzistenci ani časové pásmo; unknown nepotvrzuje přítomnost. known omezuje první stavový krok, ale per-item expires_at/activated_at se ve druhém kroku použijí i u přímo vytvořeného known=false objektu s vyplněnými časy.

**Souvislosti:** Libre dodává stav; Dexcom Share ani Syai broadcast jej nedodávají a telefonní Syai cesta guard nevolá.

**Životní cyklus:** Jednorázové synchronní vyhodnocení v kontextu volajícího, bez vlastního plánovače nebo automatického opakování.

<a id="symbol-2eff8aa755c3be60"></a>

### `SensorState.unknown`

**ID:** `SYMBOL-2eff8aa755c3be60`. Zdroj `backend/services/cgm_ingest_guard.py`, řádky 157–158.

```python
unknown(cls) -> 'SensorState'
```

**Účel:** Vytvoří výchozí neznámý SensorState s known=false a ostatními informacemi neznámými.

**Vstupy:** Bez vstupů mimo cls.

**Výsledek:** Nový SensorState.unknown.

**Postup:** Vrátí cls() se všemi výchozími údaji, tedy known=false a ostatními poli None.

**Účinky:** Čistá konstrukce bez dotazu na poskytovatele.

**Chyby a meze:** Neznámý stav není potvrzení přítomnosti ani nepřítomnosti.

**Souvislosti:** Výchozí stav evaluate a serverového Dexcomu; Syai konfigurace také stav nedeklaruje, a telefonní cesta nyní používá kontextový guard na serveru.

**Životní cyklus:** Jednorázové synchronní vyhodnocení v kontextu volajícího, bez vlastního plánovače nebo automatického opakování.

<a id="symbol-9ae34715d01bce9c"></a>

### `CgmSourceGuard`

**ID:** `SYMBOL-9ae34715d01bce9c`. Zdroj `backend/services/cgm_ingest_guard.py`, řádky 162–193.

```python
class CgmSourceGuard:
```

**Účel:** Konfigurace jedné CGM rodiny: ID, štítek, aliasy a meze zahřívání, zamrznutí a trendů. Nové pole server_poller rozlišuje serverově a telefonem plněné rodiny.

**Vstupy:** Konfigurační pole rodiny a jejích source_values. server_poller má default false; současné Libre/Dexcom jej nastavují true a Syai false.

**Výsledek:** Neměnný CgmSourceGuard.

**Postup:** Frozen dataclass nese deset konfiguračních polí včetně server_poller=false. Pole samo nespouští poller ani kontrolu; phone_ingest_guards filtruje negaci a service kontroluje kladné frozen meze.

**Účinky:** Bez I/O a registrace samotným konstruktorem.

**Chyby a meze:** Bez běhové validace; provider_reports_sensor_state a sensor_lifetime_days samy v evaluate další výpočet neřídí.

**Souvislosti:** Aktuální rodiny jsou Libre, Dexcom a Syai; Syai má alias syai_app a frozen 90 minut / 8 bodů, a telefonní cesta nyní používá kontextový guard na serveru.

**Životní cyklus:** Jednorázové synchronní vyhodnocení v kontextu volajícího, bez vlastního plánovače nebo automatického opakování.

<a id="symbol-a9d0eba321793189"></a>

### `GuardResult`

**ID:** `SYMBOL-a9d0eba321793189`. Zdroj `backend/services/cgm_ingest_guard.py`, řádky 197–209.

```python
class GuardResult:
```

**Účel:** Drží nejvýše jeden quality příznak pro každý vstupní index a souhrnné počty příznaků.

**Vstupy:** Seznam flags a mapa counts.

**Výsledek:** GuardResult zachovávající indexovou vazbu na vstup.

**Postup:** Sdružuje seznam flags a slovník počtů. Frozen obal nečiní obsah list/dict hluboce neměnným.

**Účinky:** Datový obal; frozen dataclass nezmrazí vnitřní list ani mapu.

**Chyby a meze:** None znamená bez označení, nikoli prokázanou správnost. Frozen obal nezmrazí vnitřní list flags a dict counts.

**Souvislosti:** Libre a Dexcom pollery předávají flags do zápisu; telefonní Syai quality_flags neposílá.

**Životní cyklus:** Zmrazené přiřazení polí, ale list a dict zůstávají mutovatelné.

<a id="symbol-da55f5de3624c767"></a>

### `GuardResult.flagged`

**ID:** `SYMBOL-da55f5de3624c767`. Zdroj `backend/services/cgm_ingest_guard.py`, řádky 208–209.

```python
flagged(self) -> int
```

**Účel:** Spočte počet položek flags odlišných od None.

**Vstupy:** Současný obsah self.flags.

**Výsledek:** Celé číslo označených položek.

**Postup:** Při každém přístupu sečte všechny položky flags různé od None; nečte hodnoty glykémie ani znovu nespouští guard.

**Účinky:** Čistý průchod; nečte counts.

**Chyby a meze:** Po případné mutaci vnitřního seznamu odráží nový stav.

**Souvislosti:** Souhrnná diagnostika výsledku quality guardu.

**Životní cyklus:** Odvozená vlastnost přepočtená nad aktuálním obsahem flags při každém čtení.

<a id="symbol-c17ee866b7b1e1b0"></a>

### `register_guard`

**ID:** `SYMBOL-c17ee866b7b1e1b0`. Zdroj `backend/services/cgm_ingest_guard.py`, řádky 289–297.

```python
register_guard(guard: CgmSourceGuard, *, replace: bool=False) -> None
```

**Účel:** Přidá nebo výslovně nahradí CGM guard pod jeho ID v procesním registru.

**Vstupy:** CgmSourceGuard a příznak replace.

**Výsledek:** None po úspěšné registraci.

**Postup:** Bez replace odmítne již existující ID ValueError. Jinak přiřadí guard pod jeho ID do procesového registru. Aliasy napříč rodinami neověřuje.

**Účinky:** Mutuje procesní registr.

**Chyby a meze:** Duplicitní ID bez replace vyvolá ValueError; kolize source aliasů mezi různými ID nekontroluje.

**Souvislosti:** Vestavěné konfigurace i rozšíření registru; nejde o trvalou DB.

**Životní cyklus:** Změna trvá po život procesu nebo do další registrace; bez zámku či automatického ukládání konfigurace.

<a id="symbol-1da455ca3ecd7ff6"></a>

### `get_guard_by_id`

**ID:** `SYMBOL-1da455ca3ecd7ff6`. Zdroj `backend/services/cgm_ingest_guard.py`, řádky 300–301.

```python
get_guard_by_id(source_id: str) -> Optional[CgmSourceGuard]
```

**Účel:** Vrátí guard přesného ID, jinak None.

**Vstupy:** Řetězec source_id.

**Výsledek:** CgmSourceGuard nebo None.

**Postup:** Přesný lookup _REGISTRY.get(source_id), případně None; neprovádí trim, normalizaci či hledání podle aliasu.

**Účinky:** Čisté čtení procesní mapy.

**Chyby a meze:** Neprovádí trim ani lower.

**Souvislosti:** Aktuální ID jsou libre_linkup, dexcom_share a syai.

**Životní cyklus:** Jednorázové synchronní vyhodnocení v kontextu volajícího, bez vlastního plánovače nebo automatického opakování.

<a id="symbol-0296708b697874c3"></a>

### `get_guard_for_source`

**ID:** `SYMBOL-0296708b697874c3`. Zdroj `backend/services/cgm_ingest_guard.py`, řádky 304–309.

```python
get_guard_for_source(source_value: str) -> Optional[CgmSourceGuard]
```

**Účel:** Vrátí první guard, jehož source_values obsahují přesný alias.

**Vstupy:** Řetězec source_value.

**Výsledek:** CgmSourceGuard nebo None.

**Postup:** Projde registrované guardy v pořadí a vrátí první, jehož source_values obsahuje přesný vstupní text. Bez shody vrátí None.

**Účinky:** Čistý průchod pořadím registru.

**Chyby a meze:** Neznámý text vrací None; kolidující aliasy nejsou odmítnuty a vyhraje první.

**Souvislosti:** Mapuje syai_app na syai a slučuje aliasy do rodin pro prioritu.

**Životní cyklus:** Jednorázové synchronní vyhodnocení v kontextu volajícího, bez vlastního plánovače nebo automatického opakování.

<a id="symbol-81fa93b071296e73"></a>

### `known_guards`

**ID:** `SYMBOL-81fa93b071296e73`. Zdroj `backend/services/cgm_ingest_guard.py`, řádky 312–314.

```python
known_guards() -> tuple[CgmSourceGuard, ...]
```

**Účel:** Vrátí tuple všech guardů v pořadí registru Libre, Dexcom, Syai.

**Vstupy:** Bez argumentů.

**Výsledek:** Nový tuple současných CgmSourceGuard.

**Postup:** Vytvoří tuple z aktuálních hodnot registru v pořadí vložení.

**Účinky:** Čisté čtení bez I/O.

**Chyby a meze:** Pořadí je součástí současného výstupu, ne nezávislý pevný seznam.

**Souvislosti:** Napájí katalog, známá ID a stabilní pořadí arbitráže.

**Životní cyklus:** Tuple zachytí aktuální reference; pozdější nahrazení položky registru nezmění už vrácený tuple.

<a id="symbol-610ae5e1c8990489"></a>

### `evaluate`

**ID:** `SYMBOL-610ae5e1c8990489`. Zdroj `backend/services/cgm_ingest_guard.py`, řádky 333–427.

```python
evaluate(guard: CgmSourceGuard, items: Sequence[_ReadingLike], *, sensor_state: Optional[SensorState]=None, extras: Optional[Sequence[Optional[Mapping]]]=None, now: Optional[datetime]=None) -> GuardResult
```

**Účel:** Vyhodnotí dávku jedné CGM rodiny a každému indexu přidělí nejvýše jeden quality příznak bez zahazování položek.

**Vstupy:** Guard, sekvence měření, volitelný SensorState, extras a now.

**Výsledek:** GuardResult se stejně dlouhým flags a souhrnem counts.

**Postup:** Vytvoří flags podle délky vstupu. Nejprve známá nepřítomnost/expirace; pak individuální hranice expirace a warm-upu, trend, frozen bloky a nakonec odznačení float(value)<=4,0 či chyb TypeError/ValueError. Z výsledných flags sestaví counts.

**Účinky:** Nemění vstupní měření a nepřistupuje k DB.

**Chyby a meze:** Neověřuje všechny tvary vstupů; například porovnání naivních a časově ukotvených dat může vyhodit nezachycenou výjimku. Pro telefonní syai_app není doložené volání evaluate. known omezuje první stavový krok, ale per-item expires_at/activated_at se ve druhém kroku použijí i u přímo vytvořeného known=false objektu s vyplněnými časy. Vlastní catch hypo převodu zachytí jen TypeError/ValueError. Guard nemá obecný catch; nekompatibilní časy či metadata mohou propagovat chybu.

**Souvislosti:** Serverové Libre a Dexcom pollery výsledek zachytí a předají quality_flags; pořadí pravidel ovlivňuje, který jediný příznak zůstane.

**Životní cyklus:** Jednorázové synchronní vyhodnocení v kontextu volajícího, bez vlastního plánovače nebo automatického opakování.

<a id="symbol-f8c44311c2cee1c3"></a>

### `_ts`

**ID:** `SYMBOL-f8c44311c2cee1c3`. Zdroj `backend/services/cgm_ingest_guard.py`, řádky 455–457.

```python
_ts(item: _ReadingLike) -> Optional[datetime]
```

**Účel:** Vrátí timestamp pouze tehdy, je-li datetime, jinak None.

**Vstupy:** Objekt odpovídající _ReadingLike.

**Výsledek:** datetime nebo None.

**Postup:** Přečte getattr(item,timestamp,None) a vrátí jej jen při isinstance(datetime); časové pásmo neupravuje.

**Účinky:** Čisté čtení atributu.

**Chyby a meze:** Naive datetime neopatří UTC.

**Souvislosti:** Časové hranice a třídění frozen řad; liší se od _aware v prioritách.

**Životní cyklus:** Jednorázové synchronní vyhodnocení v kontextu volajícího, bez vlastního plánovače nebo automatického opakování.

<a id="symbol-0804bb44fbe8c613"></a>

### `_key`

**ID:** `SYMBOL-0804bb44fbe8c613`. Zdroj `backend/services/cgm_ingest_guard.py`, řádky 460–472.

```python
_key(item: _ReadingLike)
```

**Účel:** Vytvoří klíč hodnoty pro frozen detekci z raw_value nebo z value zaokrouhlené na desetinu.

**Vstupy:** Měření s volitelným raw_value a value.

**Výsledek:** Klíč hodnoty nebo značka neplatnosti.

**Postup:** Int raw_value (včetně bool jako podtřídy int) má klíč mgdl. Jinak převádí value na float a round(...,1); TypeError/ValueError dává klíč na,None.

**Účinky:** Čistý převod.

**Chyby a meze:** bool splní test int; konečnost se zde nekontroluje.

**Souvislosti:** Používá jej _mark_frozen_runs pro shodnost hodnot v řadě.

**Životní cyklus:** Jednorázové synchronní vyhodnocení v kontextu volajícího, bez vlastního plánovače nebo automatického opakování.

<a id="symbol-5bc6251cc65a1875"></a>

### `_mark_frozen_runs`

**ID:** `SYMBOL-5bc6251cc65a1875`. Zdroj `backend/services/cgm_ingest_guard.py`, řádky 475–516.

```python
_mark_frozen_runs(guard: CgmSourceGuard, items: Sequence[_ReadingLike], flags: list[Optional[str]]) -> None
```

**Účel:** Najde chronologické běhy stejné hodnoty a doplní frozen na dosud neoznačené pozice při splnění počtu a rozpětí.

**Vstupy:** Guard, sekvence items a mutovatelný flags stejné indexové domény.

**Výsledek:** None; výsledek je v předaném flags.

**Postup:** Vybere indexy s datetime, stabilně je seřadí podle času a vytvoří sousední bloky stejných klíčů. Neplatný klíč či změna bloku vyvolá flush. Po posledním bodu ještě flushne zbytek.

**Účinky:** Mutuje flags, nikoli měření.

**Chyby a meze:** Neřeší maximální sousední mezeru, fyzické serial ani historii mimo dávku; telefonní Syai cesta helper nevolá.

**Souvislosti:** evaluate po něm může odznačit nízké hodnoty; Syai konfigurace má 90 minut a nejméně 8 bodů.

**Životní cyklus:** Jednorázové synchronní vyhodnocení v kontextu volajícího, bez vlastního plánovače nebo automatického opakování.

<a id="symbol-5fa291920627514d"></a>

### `_mark_frozen_runs.lambda#1`

**ID:** `SYMBOL-5fa291920627514d`. Zdroj `backend/services/cgm_ingest_guard.py`, řádky 487–487.

```python
lambda i
```

**Účel:** Vrací timestamp položky jako klíč řazení indexů pro frozen detekci.

**Vstupy:** Index i do items.

**Výsledek:** Timestamp položky.

**Postup:** Pro právě řazený index vrátí _ts(items[i]) jako časový klíč lokálního seznamu indexů.

**Účinky:** Čistý callback.

**Chyby a meze:** Stejné časy zůstávají ve vstupním pořadí.

**Souvislosti:** Řazení je chronologické, ale výsledné flags zůstávají v původních indexech.

**Životní cyklus:** Callback používá zachycené items pouze během řazení lokálních indexů.

<a id="symbol-3c0d7d7c410c9140"></a>

### `_mark_frozen_runs.flush`

**ID:** `SYMBOL-3c0d7d7c410c9140`. Zdroj `backend/services/cgm_ingest_guard.py`, řádky 495–503.

```python
flush() -> None
```

**Účel:** Uzavře aktuální frozen běh a při splnění inkluzivního počtu a rozpětí doplní chybějící příznaky.

**Vstupy:** Uzavřené proměnné run, items, flags a guard.

**Výsledek:** None.

**Postup:** Při počtu alespoň frozen_min_points a rozdílu poslední-první alespoň frozen_span_minutes doplní frozen jen na dosud prázdné pozice flags. Nemění pořadí items ani již jinak označené body.

**Účinky:** Mění flags na indexech run; existující příznaky nepřepisuje.

**Chyby a meze:** Vyhodnotí jen právě sestavený běh a sdílí omezení nadřazeného helperu.

**Souvislosti:** Volá se při změně nebo neplatnosti klíče a na konci průchodu.

**Životní cyklus:** Vnořená synchronní funkce sdílí run, flags, items, guard a span s jedním vyhodnocením.

<a id="symbol-26fb74bc48edc257"></a>

### `_is_num`

**ID:** `SYMBOL-26fb74bc48edc257`. Zdroj `backend/services/cgm_ingest_guard.py`, řádky 523–524.

```python
_is_num(x: object) -> bool
```

**Účel:** Rozpozná int nebo float s výslovným vyloučením bool.

**Vstupy:** Libovolný objekt x.

**Výsledek:** Boolean typové shody.

**Postup:** Vrátí true pro int/float kromě bool. Nekontroluje konečnost ani fyziologický rozsah.

**Účinky:** Čisté.

**Chyby a meze:** NaN a nekonečno typově přijme.

**Souvislosti:** Používá se jen při interpretaci Libre epochy, ne jako obecná validace CGM hodnoty.

**Životní cyklus:** Jednorázové synchronní vyhodnocení v kontextu volajícího, bez vlastního plánovače nebo automatického opakování.

<a id="symbol-16a93f79c0a432ae"></a>

### `libre_sensor_state`

**ID:** `SYMBOL-16a93f79c0a432ae`. Zdroj `backend/services/cgm_ingest_guard.py`, řádky 527–565.

```python
libre_sensor_state(connection: Mapping, now: datetime) -> SensorState
```

**Účel:** Převede Libre connection metadata na SensorState včetně odvozeného patnáctidenního konce při čitelné aktivaci.

**Vstupy:** Mapping connection a referenční aware datetime now.

**Výsledek:** SensorState přítomnosti, nepřítomnosti nebo neznámých časů.

**Postup:** Bez mapy sensor vrátí known/presentfalse. Získá dostupný textový serial a číselnou aktivaci bez bool. Z platné epochy v UTC vypočte expiraci za 15 dní a expired pomocí now>expires. Nečíselná či nepřevoditelná aktivace dává přítomný senzor bez těchto časů.

**Účinky:** Čistý převod bez doplnění absent_since.

**Chyby a meze:** Chyby epochy zachytí, další časové chyby mohou projít; pole w ignoruje. Přičtení životnosti k meznímu datetime a porovnání s nekompatibilním now jsou mimo catch epochového převodu.

**Souvislosti:** Libre poller drží čas první nepřítomnosti a předává stav do evaluate.

**Životní cyklus:** Jednorázové synchronní vyhodnocení v kontextu volajícího, bez vlastního plánovače nebo automatického opakování.

<a id="symbol-125a9c6edddf6651"></a>

### `dexcom_reading_extras`

**ID:** `SYMBOL-125a9c6edddf6651`. Zdroj `backend/services/cgm_ingest_guard.py`, řádky 568–586.

```python
dexcom_reading_extras(raw_reading: object) -> dict
```

**Účel:** Vytvoří per-reading Dexcom extras s trend_direction nebo textovým fallbackem trend_description.

**Vstupy:** Libovolný raw_reading s volitelnými atributy trendu.

**Výsledek:** Mapa s trend_direction nebo prázdná mapa.

**Postup:** Přečte trend_direction; jen není-li String, zkusí trend_description. Text vloží do mapy trend, jinak vrátí prázdnou mapu; prázdný String už další fallback nespustí.

**Účinky:** Čisté.

**Chyby a meze:** Prázdný text první vlastnosti blokuje fallback; Syai obdobný trendový seznam nemá.

**Souvislosti:** Serverový Dexcom poller předává extras do kroku nespolehlivého trendu evaluate.

**Životní cyklus:** Jednorázové synchronní vyhodnocení v kontextu volajícího, bez vlastního plánovače nebo automatického opakování.

<a id="symbol-eff74ded64d987f0"></a>

### `stats_exclusion_clause`

**ID:** `SYMBOL-eff74ded64d987f0`. Zdroj `backend/services/cgm_ingest_guard.py`, řádky 593–608.

```python
stats_exclusion_clause(column)
```

**Účel:** Sestaví SQL podmínku, která ponechá NULL nebo příznak mimo čtyři statisticky vyloučené quality hodnoty.

**Vstupy:** SQLAlchemy sloupec quality flagu.

**Výsledek:** SQL výraz, nikoli vykonaný dotaz.

**Postup:** Sestaví SQL výraz column IS NULL OR column NOT IN čtyř vylučovaných flags. trend_unreliable a jiné nevyloučené hodnoty projdou; sám dotaz nespustí.

**Účinky:** Pouze konstrukce podmínky.

**Chyby a meze:** trend_unreliable i neznámý příznak projdou; tato nezávislá kontrola SQL ani DB nespustila.

**Souvislosti:** Statistiky, report, ISF a jídelní protokol přidávají vlastní další filtry.

**Životní cyklus:** Jednorázové synchronní vyhodnocení v kontextu volajícího, bez vlastního plánovače nebo automatického opakování.

## B-3 doplnění modulu guardu

<a id="symbol-e89beb59ed7f545e"></a>

### `phone_ingest_guards`

**ID:** `SYMBOL-e89beb59ed7f545e`. Zdroj `backend/services/cgm_ingest_guard.py`, řádky 317–326.

```python
phone_ingest_guards() -> tuple[CgmSourceGuard, ...]
```

**Účel:** Vybere registrované CGM rodiny bez serverového polleru.

**Vstupy:** Aktuální procesový _REGISTRY.

**Výsledek:** Tuple guardů, dnes vestavěně Syai.

**Postup:** Zachová pořadí registru a vyfiltruje not g.server_poller.

**Účinky:** Pouze čtení registru.

**Chyby a meze:** Samotné zahrnutí neznamená spuštění kontroly: service navíc vyžaduje kladné frozen_span_minutes a frozen_min_points.

**Souvislosti:** GlucoseService._priznaky_telefonnich_zdroju.

**Životní cyklus:** Vrací snímek referencí při volání; pozdější registrace mění další volání.

<a id="symbol-fe045f60217a77f2"></a>

### `evaluate_with_context`

**ID:** `SYMBOL-fe045f60217a77f2`. Zdroj `backend/services/cgm_ingest_guard.py`, řádky 430–452.

```python
evaluate_with_context(guard: CgmSourceGuard, items: Sequence[_ReadingLike], context: Sequence[_ReadingLike], *, now: Optional[datetime]=None) -> list[Optional[str]]
```

**Účel:** Vrátí příznaky nové dávky po vyhodnocení spolu se starším kontextem.

**Vstupy:** Guard, items, context a now=None.

**Výsledek:** List nullable flags pouze délky items při úspěšném evaluate.

**Postup:** Spojí list(context)+list(items), zavolá evaluate se SensorState.unknown a bez extras; z flags vrátí konec od len(context).

**Účinky:** Pouze výpočet, žádný zápis do kontextových řádků.

**Chyby a meze:** Sám nenačítá DB, nevylučuje duplicity a nemá catch. Hypo výjimka platí v evaluate; starší uložený flag duplicity má odlišná pravidla create_batch.

**Souvislosti:** Telefonní service helper; statické testové deklarace.

**Životní cyklus:** Pořadí dávky zůstává zachované; historie se používá jen jako vstup tohoto výpočtu.

### Telefonní caller

`GlucoseService._priznaky_telefonnich_zdroju` používá pro každou relevantní rodinu body stejného `user_id` a `source in guard.source_values` mezi `min(batch)-frozen_span` a `max(batch)`, řazené sestupně a omezené na 3000. Stejné idempotency klíče jako dávka z kontextu vynechá. Dotaz dnes nemá filtry `is_deleted` ani `is_calibration`. Jakákoli výjimka vrací `None` pro celou pomocnou větev; uložení pak pokračuje bez nového B-3 příznaku.

### Statické testové deklarace

Dva nové soubory obsahují 17 pojmenovaných jednotek: pomocné tvary, čisté scénáře registru/90minutového kontextu/hypo výjimky a DB scénáře Syai, Dexcomu a oddělení zdrojů. V tomto auditu nebyly importovány ani spuštěny. Jejich docstringy obsahují časovou formulaci „dnes spadne / po opravě projde“, která se nesmí vydávat za aktuální výsledek. Stav všech těchto jednotek je **NOT_EXECUTED**.

Prahy B-3 jsou projektová heuristika. Označení `frozen`, absence příznaku ani hypo odznačení nejsou klinickým ověřením správnosti měření.

## Pole a výchozí hodnoty datových typů guardu

Automatické konstruktory dataclass odpovídají těmto polím. SensorState, CgmSourceGuard a GuardResult mají frozen obal; anotace nejsou kontrolou vstupních hodnot při běhu.

| Typ | Pole | Deklarace a default | Význam |
|---|---|---|---|
| `_ReadingLike` | `value` | `float, povinné` | mmol/L; typový požadavek, ne runtime validace |
| `_ReadingLike` | `timestamp` | `datetime, povinné` | Čas měření; anotace sama nevynucuje pásmo |
| `SensorState` | `known` | `bool = False` | Omezuje první stavový krok; vyplněné časové hranice má evaluate zvlášť |
| `SensorState` | `present` | `Optional[bool] = None` | True/False/neurčeno, ne výsledek fyzické zkoušky senzoru |
| `SensorState` | `expired` | `Optional[bool] = None` | Hlášená expirace; časová hranice má přednost, je-li k dispozici |
| `SensorState` | `serial` | `Optional[str] = None` | Dostupný identifikátor, bez vlastní validace |
| `SensorState` | `activated_at` | `Optional[datetime] = None` | Počátek zahřívacího intervalu |
| `SensorState` | `expires_at` | `Optional[datetime] = None` | Striktní horní hranice; přesná rovnost ještě není po expiraci |
| `SensorState` | `absent_since` | `Optional[datetime] = None` | Počátek hlášené nepřítomnosti; bez něj volající čas nebo aktuální UTC |
| `CgmSourceGuard` | `id` | `str, povinné` | Procesová identita rodiny, ne sériové číslo senzoru |
| `CgmSourceGuard` | `label` | `str, povinné` | Štítek pro člověka |
| `CgmSourceGuard` | `source_values` | `tuple[str,...], povinné` | Přesné aliasy zdrojů; jedinečnost napříč rodinami se nevynucuje |
| `CgmSourceGuard` | `provider_reports_sensor_state` | `bool = False` | Metadata adaptéru; samo není bránou evaluate |
| `CgmSourceGuard` | `sensor_lifetime_days` | `Optional[int] = None` | Dny deklarované životnosti; evaluate z tohoto čísla sám expiraci nepočítá |
| `CgmSourceGuard` | `warmup_minutes` | `int = 0` | Minuty zahřívání; v evaluate se používá jen při kladné hodnotě a dodané aktivaci |
| `CgmSourceGuard` | `frozen_span_minutes` | `int = 0` | Minimální časové rozpětí v minutách; nekladná hodnota vypne větev v evaluate a telefonní service |
| `CgmSourceGuard` | `frozen_min_points` | `int = 0` | Minimální počet bodů; nekladná hodnota vypne větev v evaluate a telefonní service |
| `CgmSourceGuard` | `unreliable_trends` | `frozenset = frozenset()` | Porovnávané texty trendu; vstupní trend se ořízne a převede na malá písmena |
| `CgmSourceGuard` | `server_poller` | `bool = False` | False zahrne do telefonního registru; service navíc vyžaduje kladné frozen meze |
| `GuardResult` | `flags` | `list[Optional[str]], povinné` | Jeden příznak nebo None na pozici; vnitřní list není hluboce zmrazený |
| `GuardResult` | `counts` | `dict[str,int], povinné` | Počty finálních neprázdných příznaků; dict není hluboce zmrazený |

## `backend/services/cgm_source_priority.py` — celý modul

<a id="symbol-af5bc1276cdfcc4b"></a>

### `_ReadingLike`

Identita `SYMBOL-af5bc1276cdfcc4b`.

```python
_ReadingLike(Protocol)
```

Typový protokol pro `value` v mmol/L, `timestamp` a `source`.

**Účinky, chyby a čas:** Bez běhové kontroly či ORM závislosti.

**Návaznosti a ověření:** `latest_per_source` vyžaduje tuto minimální strukturu a pomocí registru určí jednu ze tří rodin.

<a id="symbol-ef50f1511d574554"></a>

### `CgmSourcePreference`

Identita `SYMBOL-ef50f1511d574554`.

```python
CgmSourcePreference()
```

Neměnná hodnota `mode` a `preferred`; výchozí režim `latest`.

**Účinky, chyby a čas:** Konstruktor sám nevaliduje. Bezpečný převod uložených dat zajišťuje `parse_preference`.

**Návaznosti a ověření:** Volba aktuálního bodu a alarmu; SQL volající může požadovat aliasy preference. Preferované ID může být Libre, Dexcom nebo Syai.

<a id="symbol-9ef31e81477b1163"></a>

### `CgmSourcePreference.is_latest`

Identita `SYMBOL-9ef31e81477b1163`.

```python
is_latest(self) -> bool
```

Vrací `True`, když `mode` není přesně `prefer` nebo chybí `preferred`.

**Účinky, chyby a čas:** Čistý getter; neověřuje existenci ID v registru.

**Návaznosti a ověření:** Rozhodnutí výběrové větve včetně přímo zkonstruovaných nevalidovaných objektů.

<a id="symbol-5dc24cd43a98e4cb"></a>

### `CgmSourcePreference.to_json`

Identita `SYMBOL-5dc24cd43a98e4cb`.

```python
to_json(self) -> dict
```

Vrátí `mode` a jen při neprázdném `preferred` také toto pole.

**Účinky, chyby a čas:** Čistá serializace, nezakazuje `preferred` v režimu `latest`.

**Návaznosti a ověření:** Normalizovaný tvar pro klienta; význam zachovaného, ale nepoužívaného ID vysvětluje kapitola.

<a id="symbol-7c76d7e4a656f810"></a>

### `known_source_ids`

Identita `SYMBOL-7c76d7e4a656f810`.

```python
known_source_ids() -> tuple[str, ...]
```

Vrátí ID aktuálního registru kontroly kvality v jeho pořadí: `libre_linkup`, `dexcom_share`, `syai`.

**Účinky, chyby a čas:** Čisté čtení, žádný druhý pevný seznam.

**Návaznosti a ověření:** Validace preference, řazení rodin a katalog pro UI se rozšíří automaticky s registrem guardů.

<a id="symbol-f7a42096d324bd1e"></a>

### `source_catalog`

Identita `SYMBOL-f7a42096d324bd1e`.

```python
source_catalog() -> list[dict]
```

Převede každý adaptér na `id`, `label` a seznam `source_values`. Aktuální výstup má tři položky Libre, Dexcom a Syai.

**Účinky, chyby a čas:** Čisté nové mapy/seznamy, bez ověření dostupnosti připojení.

**Návaznosti a ověření:** Nabídka priority; existence Syai v katalogu neznamená připojený fyzický senzor ani aktivní quality guard telefonu.

<a id="symbol-2da24cade9439f8a"></a>

### `source_id_for_reading`

Identita `SYMBOL-2da24cade9439f8a`.

```python
source_id_for_reading(source_value: Optional[str]) -> Optional[str]
```

Převede neprázdný přesný alias na ID rodiny, jinak `None`. `syai_app` mapuje na `syai`.

**Účinky, chyby a čas:** Čisté; ruční a neznámé hodnoty ignoruje, nerozlišuje fyzické serial.

**Návaznosti a ověření:** Seskupení posledních bodů, trend stejného zdroje a reportové porovnání.

<a id="symbol-661484ca32bbea1a"></a>

### `preferred_source_values`

Identita `SYMBOL-661484ca32bbea1a`.

```python
preferred_source_values(preference: Optional[CgmSourcePreference]) -> Optional[tuple[str, ...]]
```

Pro nelatest preferenci vrátí aliasy nalezeného adaptéru, jinak `None` znamenající neomezení. Pro Syai vrací `('syai_app',)`.

**Účinky, chyby a čas:** Čisté; žádná kontrola stáří nebo skutečných měření.

**Návaznosti a ověření:** SQL revalidace návrhu dávky používá aliasy jako jeden ze vstupů svého dotazu.

<a id="symbol-2db601c874e24730"></a>

### `parse_preference`

Identita `SYMBOL-2db601c874e24730`.

```python
parse_preference(prefs: Optional[Mapping]) -> CgmSourcePreference
```

Z mapy profilu vyjme `cgm`, normalizuje `mode` a ID; neplatné podoby vrátí do `latest`. ID `syai` je nyní platné díky registru guardů.

**Účinky, chyby a čas:** Bez zápisu; neznámé neprázdné ID loguje. `mode` lower/strip, ID pouze strip.

**Návaznosti a ověření:** Čtení uložené preference je tolerantní; na rozdíl od normalizace příchozího zápisu neopakuje odmítnutí požadavku.

<a id="symbol-e580d95e147237a0"></a>

### `normalize_preference_payload`

Identita `SYMBOL-e580d95e147237a0`.

```python
normalize_preference_payload(raw: Any) -> Optional[dict]
```

Normalizuje příchozí mapu `cgm` nebo vrátí `None` při neznámém režimu/ID či `prefer` bez ID. Přijímá všechna tři aktuální ID včetně `syai`.

**Účinky, chyby a čas:** Čisté; chybějící nebo netextový `mode` chápe jako `latest`. Nemaže samo uložená data.

**Návaznosti a ověření:** Profilový merge zachová při odmítnutí starou volbu. Prázdná mapa platně přepíná na `latest`.

<a id="symbol-ec4cfbdbcd2b404b"></a>

### `SourceReading`

Identita `SYMBOL-ec4cfbdbcd2b404b`.

```python
SourceReading()
```

Neměnný obal posledního bodu rodiny s ID, štítkem, mmol/L, časem a původním objektem `reading`.

**Účinky, chyby a čas:** Bez validace a I/O; původní objekt není tímto zmrazen.

**Návaznosti a ověření:** Výběr i diagnostika mohou dál použít původní ORM řádek.

<a id="symbol-eee6fe8256d873f9"></a>

### `Discrepancy`

Identita `SYMBOL-eee6fe8256d873f9`.

```python
Discrepancy()
```

Drží vyšší a nižší poslední bod jedné dvojice s rozporem.

**Účinky, chyby a čas:** Datový obal s getterem rozdílu a omezeným JSON, nemění volbu zdroje.

**Návaznosti a ověření:** `detect_discrepancy` při třech rodinách může projít tři dvojice, ale vrátí jedinou průběžně vybranou dvojici; striktní maximum nezaokrouhlených rozdílů v pásmu setin zaručeno není.

<a id="symbol-c1ee0226a7218008"></a>

### `Discrepancy.delta`

Identita `SYMBOL-c1ee0226a7218008`.

```python
delta(self) -> float
```

Vrátí vyšší minus nižší mmol/L zaokrouhlené na dvě místa.

**Účinky, chyby a čas:** Čisté; nejde o uložený nezaokrouhlený rozdíl.

**Návaznosti a ověření:** Při třech rodinách se tento zaokrouhlený výsledek používá i při porovnání dosavadního maxima s další dvojicí.

<a id="symbol-de33331a6c51d3d8"></a>

### `Discrepancy.to_json`

Identita `SYMBOL-de33331a6c51d3d8`.

```python
to_json(self) -> dict
```

Vrátí rozdíl na dvě desetinná místa a ID, štítky a hodnoty obou zdrojů na jedno místo.

**Účinky, chyby a čas:** Čisté, časy ani celé původní objekty do JSON nevkládá.

**Návaznosti a ověření:** Vysvětlení jedné vybrané dvojice ve výstupu; serializace je popisná, ne kalibrace.

<a id="symbol-aff4c330ba14a7f7"></a>

### `Selection`

Identita `SYMBOL-aff4c330ba14a7f7`.

```python
Selection()
```

Drží zvolený bod, tuple posledních bodů všech rodin, informaci o fallbacku a případný průběžně vybraný kvalifikovaný rozpor.

**Účinky, chyby a čas:** Neměnný obal; prázdná volba má `chosen=None` a výchozí vypnutý fallback.

**Návaznosti a ověření:** `per_source` může nyní obsahovat až tři vestavěné rodiny. `get_current` a Garmin potřebují zvolenou hodnotu i její původ; stáří řeší také příjemce.

<a id="symbol-0e694e98559b9794"></a>

### `Selection.value`

Identita `SYMBOL-0e694e98559b9794`.

```python
value(self) -> Optional[float]
```

Vrátí `value` zvoleného bodu, při jeho chybění `None`.

**Účinky, chyby a čas:** Čistý getter; nikdy nevyrábí náhradní nulu.

**Návaznosti a ověření:** Odlišení skutečné číselné hodnoty a chybějícího údaje.

<a id="symbol-ac09c9b7ee79f2a6"></a>

### `_aware`

Identita `SYMBOL-ac09c9b7ee79f2a6`.

```python
_aware(ts: Optional[datetime]) -> Optional[datetime]
```

Přijme `datetime`, naive opatří UTC, netvarovaný vstup vrátí jako `None`.

**Účinky, chyby a čas:** Čisté; existující pásmo zachová a nepřepočítává obsah hodin.

**Návaznosti a ověření:** Časy v prioritách; odlišné od ingest guardu, který naive časy neupravuje.

<a id="symbol-9369ee7e4b74a6df"></a>

### `latest_per_source`

Identita `SYMBOL-9369ee7e4b74a6df`.

```python
latest_per_source(readings: Iterable[_ReadingLike]) -> list[SourceReading]
```

Pro každou známou rodinu vybere nejnovější bod s převoditelnou hodnotou a časem a vrátí rodiny podle registru. V současném registru může vrátit Libre, Dexcom a Syai.

**Účinky, chyby a čas:** Čisté vůči řádkům; shodný čas zachová první vstup. Nefiltruje kvalitu, smazání, kalibraci, konečnost, rozsah ani budoucnost.

**Návaznosti a ověření:** Základ všech výběrů; fyzické serial neodděluje. Negativní nebo NaN hodnotu musí řešit jiná vrstva.

<a id="symbol-c90c95c79b308d4a"></a>

### `latest_per_source.lambda#1`

Identita `SYMBOL-c90c95c79b308d4a`.

```python
lambda s
```

Klíč pořadí ID rodiny podle registru, neznámá pozice 99.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Stabilní aktuální pořadí je Libre, Dexcom, Syai.

<a id="symbol-f2bdf1f60a851eb5"></a>

### `detect_discrepancy`

Identita `SYMBOL-f2bdf1f60a851eb5`.

```python
detect_discrepancy(per_source: Sequence[SourceReading], *, now: Optional[datetime]=None) -> Optional[Discrepancy]
```

Z posledních bodů vybere čerstvé do 15 minut a nejvýše minutu v budoucnosti. Každou dvojici měřenou nejvýše 10 minut od sebe porovná s prahem `max(1,7 mmol/L; 15 % nižší hodnoty)`. Se třemi rodinami jsou možné tři dvojice a funkce vrátí jednu průběžně vybranou kvalifikovanou dvojici. Nový nezaokrouhlený rozdíl porovnává s `worst.delta` zaokrouhleným na dvě místa, takže v pásmu setin nemusí vybrat striktní maximum původních rozdílů.

**Účinky, chyby a čas:** Čisté, žádná změna preference či kvality. Porovnání dalšího kandidáta používá zaokrouhlenou `delta` dosavadního výsledku.

**Návaznosti a ověření:** Výstup popisuje neshodu; nevynucuje nižší hodnotu v nastavené preferenci. Současná statická revize třízdrojovou kombinaci nevykonala.

<a id="symbol-1e53d163f3bf59c3"></a>

### `select_current`

Identita `SYMBOL-1e53d163f3bf59c3`.

```python
select_current(readings: Iterable[_ReadingLike], preference: Optional[CgmSourcePreference]=None, *, now: Optional[datetime]=None) -> Selection
```

Napříč až třemi rodinami vybere nejnovější bod, případně prioritní do stáří 15 minut; při chybějícím nebo starším prioritním bodu vrátí fallback na nejnovější a diagnostiku.

**Účinky, chyby a čas:** Čisté; může vrátit starý bod i budoucí čas, nemá vlastní horní časový filtr. Prázdný vstup nedává fallback flag.

**Návaznosti a ověření:** Běžné repository dodává filtrování času, kalibrací a smazání. Rozpor se počítá ze všech čerstvých rodin, nezávisle na tom, která byla zvolena.

<a id="symbol-a55254de0d702f2e"></a>

### `select_current.lambda#1`

Identita `SYMBOL-a55254de0d702f2e`.

```python
lambda s
```

Vrací `timestamp` pro maximum posledních bodů rodin.

**Účinky, chyby a čas:** Čistý callback; při shodě rozhoduje pořadí vstupu, které vychází z registru.

**Návaznosti a ověření:** Nejnovější bod pro režim `latest` a pro náhradní zdroj mezi Libre, Dexcom a Syai.

<a id="symbol-6fd7dfff1802899b"></a>

### `select_for_alarm`

Identita `SYMBOL-6fd7dfff1802899b`.

```python
select_for_alarm(readings: Iterable[_ReadingLike], preference: Optional[CgmSourcePreference]=None, *, now: Optional[datetime]=None) -> Optional[SourceReading]
```

Bez priority a při nejméně dvou čerstvých rodinách vrátí nejnižší hodnotu ze všech čerstvých rodin; při třech tedy minimum z Libre, Dexcomu a Syai. Jinak deleguje na aktuální volbu a odmítne stáří nad 15 minut.

**Účinky, chyby a čas:** Čisté; vstupní iterátor materializuje, budoucí bod jednostrannou kontrolou neodmítne. `None` z helperu nemusí ukončit nadřazený endpoint.

**Návaznosti a ověření:** Serverový hypo-risk má samostatný dotaz a fallback do 20 minut. Současná revize třízdrojový alarmový výběr pouze staticky přečetla.

<a id="symbol-c6ba1550927fd8a0"></a>

### `select_for_alarm.lambda#1`

Identita `SYMBOL-c6ba1550927fd8a0`.

```python
lambda s
```

Klíč minimum `value` a při shodě maximum `timestamp` vyjádřené zápornou epochou.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Výběr nejnižšího ze všech současně čerstvých zdrojů bez preference, nikoli jen z pevné dvojice.

<a id="symbol-dc5f6b14717ae40f"></a>

### `worst_case_per_source`

Identita `SYMBOL-dc5f6b14717ae40f`.

```python
worst_case_per_source(readings: Iterable[_ReadingLike], *, now: Optional[datetime]=None) -> Optional[SourceReading]
```

Vrátí nejnižší bod ze všech rodin do stáří 15 minut, při shodě novější; bez takového bodu `None`. V současném registru zahrnuje Libre, Dexcom i Syai.

**Účinky, chyby a čas:** Čisté, nemá preference ani horní časovou mez; nepatří automaticky do každé současné alarmové cesty.

**Návaznosti a ověření:** Diagnostika a kompatibilní repository metoda; aktuální alarmový helper má vlastní pravidla.

<a id="symbol-97752fdb6b624332"></a>

### `worst_case_per_source.lambda#1`

Identita `SYMBOL-97752fdb6b624332`.

```python
lambda s
```

Klíč hodnota a záporná epocha pro nejnižší, při shodě novější bod.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Stabilní diagnostické minimum napříč všemi třemi vestavěnými rodinami.


