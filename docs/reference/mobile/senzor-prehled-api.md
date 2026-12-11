# API senzorových relací a karta přehledu

Přípravný source-only návrh 22nových individuálních významů a5rolí;1původní časový helper beze změny. [Technický tok](../../technika/senzor-prehled-api.md).

Dva celé zdroje mají 317řádků. Raw23ID/signatur/spanů zachováno,skutečné deklarace oddělené od dokumentace/anotací. Aplikace se nespouštěla.

<a id="symbol-ae19a13fd3906a47"></a>
## SensorSessionsApiClient

`SYMBOL-ae19a13fd3906a47` · `class` · `mobile/lib/data/remote/sensor_sessions_api_client.dart`:9–62.

```dart
class SensorSessionsApiClient
```

**Účel:** Zpřístupní čtyři REST operace zálohy relací.

**Vstupy:** Injektovaný Dio.

**Výstup:** Klient vracející raw mapy místo modelů.

**Postup:** GET list,PUT sessions,DELETE encodedid,GET detected;modelový převod dělá služba.

**Vedlejší účinky:** HTTP při volání metod,sám nemá místní cache.

**Chyby a meze:** Nemá catch/retry/schéma/generation nebo vlastní autentizační implementaci;spoléhá na Dio a server.

**Volající a souvislosti:** Injection singleton a SensorSessionService.

**Čas,účty a souběh:** Žádné cursor/TTL/merge;účetní tenant filtr patří serveru,síťové prostředí přichází přes Dio.

<a id="symbol-ed92fe53d9d3e361"></a>
## SensorSessionsApiClient.new

`SYMBOL-ed92fe53d9d3e361` · `constructor` · `mobile/lib/data/remote/sensor_sessions_api_client.dart`:10–10.

```dart
SensorSessionsApiClient({required this.dio})
```

**Účel:** Uloží klientovo HTTP rozhraní.

**Vstupy:** Required Dio dio.

**Výstup:** Nová instance klienta.

**Postup:** Přímé final přiřazení.

**Vedlejší účinky:** Nevytváří request ani připojení samo.

**Chyby a meze:** Bez validace nastavení Dio.

**Volající a souvislosti:** Injection se sdíleným apiClient.dio.

**Čas,účty a souběh:** Sám nezachytí identitu ani generaci účtu.

<a id="symbol-257740564b3bd5fb"></a>
## SensorSessionsApiClient.list

`SYMBOL-257740564b3bd5fb` · `method` · `mobile/lib/data/remote/sensor_sessions_api_client.dart`:16–28.

```dart
/// GET /api/v1/sensors/sessions → sessions (nejnovější první, bez smazaných).
  Future<List<Map<String, dynamic>>> list({int limit = 20})
```

**Účel:** Načte raw seznam serverových relací.

**Vstupy:** Int limit default 20.

**Výstup:** List<Map<String,dynamic>>,neList response→const[].

**Postup:** GET _path s querylimit;nonMap drop;Map.from;toList.

**Vedlejší účinky:** Jeden HTTP GET.

**Chyby a meze:** Limit neověřuje proti serverovým 1–100;HTTP/cast chyby propagují. Malformovaný response není vlastní error stav.

**Volající a souvislosti:** Service.pullIfEmpty volá bez argumentu,tedy 20.

**Čas,účty a souběh:** Sama neřadí ani nepaginuje;server DESC a limit určí obsah,snapshot není live stream.

<a id="symbol-5bd1f9772eeffa5f"></a>
## SensorSessionsApiClient.list.@map:1

`SYMBOL-5bd1f9772eeffa5f` · `callback` · `mobile/lib/data/remote/sensor_sessions_api_client.dart`:26–26.

```dart
(e)
```

Stabilní role: `sensor-status-api.list.copy-map`.

**Účel:** Vytvoří String-key mapu jedné GET položky.

**Vstupy:** Map e po whereType.

**Výstup:** Map<String,dynamic>.from(e).

**Postup:** Kopie položky.

**Vedlejší účinky:** Bez dalšího HTTP.

**Chyby a meze:** NeString klíč může vyhodit;hodnoty zůstávají dynamic.

**Volající a souvislosti:** List.map.

**Čas,účty a souběh:** Pořadí položky zachová,no per-item catch.

<a id="symbol-25af09722dddd6f4"></a>
## SensorSessionsApiClient.putAll

`SYMBOL-25af09722dddd6f4` · `method` · `mobile/lib/data/remote/sensor_sessions_api_client.dart`:30–45.

```dart
/// PUT /api/v1/sensors/sessions → upsert sady (idempotentně dle
  /// `client_session_id`). Session, která v těle chybí, se NEMAŽE.
  Future<List<Map<String, dynamic>>> putAll(
    List<Map<String, dynamic>> sessions,
  )
```

**Účel:** Odešle předanou sadu pro serverový upsert.

**Vstupy:** List map sessions.

**Výstup:** Response list map,neList→[].

**Postup:** PUT _path body sessions;nonMap drop;Map.from.

**Vedlejší účinky:** HTTP PUT může provést serverový commit.

**Chyby a meze:** Bez validace počtu 50,polí,UUID nebo catcher;parse může selhat po commitu.

**Volající a souvislosti:** Service._pushBezZamku,jehož kód response řádky ignoruje.

**Čas,účty a souběh:** Klient sám nemaže nepřítomné;upsert/updatedAt/tenant řeší server,bez klientského porovnání revizí.

<a id="symbol-f19a3c2dee23a294"></a>
## SensorSessionsApiClient.putAll.@map:1

`SYMBOL-f19a3c2dee23a294` · `callback` · `mobile/lib/data/remote/sensor_sessions_api_client.dart`:43–43.

```dart
(e)
```

Stabilní role: `sensor-status-api.put.copy-response-map`.

**Účel:** Převede jednu PUT response položku.

**Vstupy:** Map e po type filtru.

**Výstup:** String-key Map kopie.

**Postup:** Map.from bez modelové deserializace.

**Vedlejší účinky:** Bez nového requestu.

**Chyby a meze:** NeString klíč může vyhodit po serverovém zápisu.

**Volající a souvislosti:** PUT response.map.

**Čas,účty a souběh:** Responseparse není atomický se servercommit.

<a id="symbol-886805d096b7c5c5"></a>
## SensorSessionsApiClient.delete

`SYMBOL-886805d096b7c5c5` · `method` · `mobile/lib/data/remote/sensor_sessions_api_client.dart`:47–52.

```dart
/// DELETE /api/v1/sensors/sessions/{client_session_id} → soft delete.
  Future<void> delete(String clientSessionId)
```

**Účel:** Požádá o explicitní odstranění jedné serverové identity.

**Vstupy:** String clientSessionId.

**Výstup:** Future\<void>.

**Postup:** URI.encodeComponent id do segmentu _path/id;await dio.delete.

**Vedlejší účinky:** HTTP DELETE.

**Chyby a meze:** Id nevaliduje;vlastní 404 handling není zde,chyby propagují na službu.

**Volající a souvislosti:** Service vnitřní tombstone flush při své práci ve frontě.

**Čas,účty a souběh:** Response body ignoruje;není zde skladový odečet ani místní mazání.

<a id="symbol-0c7101b91fc7ffd1"></a>
## SensorSessionsApiClient.detected

`SYMBOL-0c7101b91fc7ffd1` · `method` · `mobile/lib/data/remote/sensor_sessions_api_client.dart`:54–61.

```dart
/// GET /api/v1/sensors/sessions/detected → NÁVRH z LibreLinkUp.
  /// Server jen čte, co poller zapsal do `libre_connections` — nic nezakládá.
  Future<Map<String, dynamic>?> detected()
```

**Účel:** Načte raw návrh Libre aktivace.

**Vstupy:** Žádné parametry;_path/detected.

**Výstup:** Map?;neMap→null.

**Postup:** GET a Map.from.

**Vedlejší účinky:** HTTP GET,bez založení session.

**Chyby a meze:** HTTP/cast chyby propagují;available/time/serial zde neověřuje.

**Volající a souvislosti:** Service.fetchDetected,teprve tam kontrola návrhu.

**Čas,účty a souběh:** Nekontroluje stáří ani generation;nejde o volání Abbott ani fyzickou detekci přímo tímto klientem.

<a id="symbol-c30278e6ae160fc6"></a>
### `sensorSessionNeedsAttention`

**ID:** `SYMBOL-c30278e6ae160fc6`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:52`.

Určí varovnou životnost zaznamenaného senzoru.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-zivotnost-senzoru.md#symbol-c30278e6ae160fc6).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
## sensorSessionNeedsAttention

`SYMBOL-c30278e6ae160fc6` · `function` · `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart`:49–52.

```dart
/// T2-A (O2b A): varování senzoru = končí (≤ 2 dny) nebo je po životnosti
/// (žlutá / oranžová řádka). Stejné vyhodnocení jako barva řádku.
bool sensorSessionNeedsAttention(SensorSession s)
```

**Účel:** Určí způsobilost skryté karty kvůli konci životnosti.

**Vstupy:** SensorSession s.

**Výstup:** Bool evaluate.state!=ok.

**Postup:** Nové evaluate bez explicitního now;ending/overdue true.

**Vedlejší účinky:** Čistý výpočet.

**Chyby a meze:** Nejde o glukózovou závažnost ani kontrolu živosti.

**Volající a souvislosti:** Build.any až po superseded filtru.

**Čas,účty a souběh:** Vlastní<=2d/overdue odhad služby;jednotlivá evaluate mají vlastní now.

<a id="symbol-1df292c7162e0ad5"></a>
### `SensorStatusCard`

**ID:** `SYMBOL-1df292c7162e0ad5`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:61`.

Zobrazuje evidované používání a životnost senzorů.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-zivotnost-senzoru.md#symbol-1df292c7162e0ad5).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
## SensorStatusCard

`SYMBOL-1df292c7162e0ad5` · `class` · `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart`:60–70.

```dart
class SensorStatusCard
```

**Účel:** Ukáže kompaktní senzorovou evidenci na přehledu.

**Vstupy:** Key,onlyWhenWarning defaultfalse.

**Výstup:** StatefulWidget.

**Postup:** Vlastní State načítá aktivní a live rodiny,filtruje a vykreslí.

**Vedlejší účinky:** Listener/čtení až ve State.

**Chyby a meze:** Červený signálový banner ani připojení CGM neřídí.

**Volající a souvislosti:** DashboardPage._movableCard pro sensor id předává warningOnly.

**Čas,účty a souběh:** Skrytá karta může projít při alespoň jednom varování;nejde o notifikační plán.

<a id="symbol-eb9695738ecc7f03"></a>
### `SensorStatusCard.new`

**ID:** `SYMBOL-eb9695738ecc7f03`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:62`.

Nastaví běžné nebo varovné zobrazení životnosti senzorů.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-zivotnost-senzoru.md#symbol-eb9695738ecc7f03).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
## SensorStatusCard.new

`SYMBOL-eb9695738ecc7f03` · `constructor` · `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart`:61–61.

```dart
const SensorStatusCard({super.key, this.onlyWhenWarning = false})
```

**Účel:** Uloží režim kompaktní karty.

**Vstupy:** Optional key,onlyWhenWarningfalse.

**Výstup:** Const widget.

**Postup:** Final přiřazení a key rodiči.

**Vedlejší účinky:** Bez datového čtení.

**Chyby a meze:** Bez kontroly dostupnosti služby.

**Volající a souvislosti:** DashboardPage se skutečným render režimem.

**Čas,účty a souběh:** Změna widget flagu ovlivní build,nemá zde samostatný didUpdate reload.

<a id="symbol-47220f1210604b34"></a>
### `SensorStatusCard.createState`

**ID:** `SYMBOL-47220f1210604b34`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:70`.

Vytvoří vlastní cache senzorové karty.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-zivotnost-senzoru.md#symbol-47220f1210604b34).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
## SensorStatusCard.createState

`SYMBOL-47220f1210604b34` · `method` · `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart`:68–69.

```dart
@override
  State<SensorStatusCard> createState()
```

**Účel:** Vytvoří vlastní načítací stav karty.

**Vstupy:** Widget instance.

**Výstup:** _SensorStatusCardState.

**Postup:** Nová instance.

**Vedlejší účinky:** Zatím žádná subscription.

**Chyby a meze:** DI se řeší v load.

**Volající a souvislosti:** Flutter lifecycle.

**Čas,účty a souběh:** Počáteční seznam/live prázdné,bez spinner flagu.

<a id="symbol-4292e37a39b95232"></a>
### `_SensorStatusCardState`

**ID:** `SYMBOL-4292e37a39b95232`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:73`.

Drží evidované sessions a poslední živé rodiny.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-zivotnost-senzoru.md#symbol-4292e37a39b95232).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
## _SensorStatusCardState

`SYMBOL-4292e37a39b95232` · `class` · `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart`:72–255.

```dart
class _SensorStatusCardState
```

**Účel:** Drží místní aktivní snapshot a live rodiny pro filtr.

**Vstupy:** Revision a dvě čtecí cesty.

**Výstup:** Skrytá nebo vykreslená karta.

**Postup:** Init/load,revision/load,dispose;build podle filtrů.

**Vedlejší účinky:** Čtení,případně navigace na tap.

**Chyby a meze:** Catch nemění pole,takže opakovaná chyba může zachovat stará data;žádná epoch.

**Volající a souvislosti:** State SensorStatusCard.

**Čas,účty a souběh:** Nemá timer ani DAO stream;mounted není ochrana účtu/pořadí load.

<a id="symbol-b8422854705e1118"></a>
### `_SensorStatusCardState.initState`

**ID:** `SYMBOL-b8422854705e1118`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:86`.

Přihlásí změny sessions a načte kartu při vzniku.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-zivotnost-senzoru.md#symbol-b8422854705e1118).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
## _SensorStatusCardState.initState

`SYMBOL-b8422854705e1118` · `method` · `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart`:78–83.

```dart
@override
  void initState()
```

**Účel:** Přihlásí revision a spustí první načtení.

**Vstupy:** Počáteční State.

**Výstup:** void.

**Postup:** Super→addListener→_load bez await.

**Vedlejší účinky:** Listener a async čtení.

**Chyby a meze:** Load chyby tlumí.

**Volající a souvislosti:** Flutter init.

**Čas,účty a souběh:** Není periodický refresh odpočtu.

<a id="symbol-024919e91e8d6b09"></a>
### `_SensorStatusCardState.dispose`

**ID:** `SYMBOL-024919e91e8d6b09`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:93`.

Odhlásí změny senzorových sessions při zániku karty.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-zivotnost-senzoru.md#symbol-024919e91e8d6b09).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
## _SensorStatusCardState.dispose

`SYMBOL-024919e91e8d6b09` · `method` · `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart`:85–89.

```dart
@override
  void dispose()
```

**Účel:** Odstraní revision listener.

**Vstupy:** State.

**Výstup:** void.

**Postup:** RemoveListener→super.

**Vedlejší účinky:** Subscription zanikne.

**Chyby a meze:** Rozběhlé čtení nezruší.

**Volající a souvislosti:** Flutter dispose.

**Čas,účty a souběh:** Mounted chrání pozdní commit,nikoli dobu dokončení I/O.

<a id="symbol-76717ecf9fcdcedc"></a>
### `_SensorStatusCardState._onRevision`

**ID:** `SYMBOL-76717ecf9fcdcedc`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:98`.

Reaguje na revizi senzorové evidence.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-zivotnost-senzoru.md#symbol-76717ecf9fcdcedc).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
## _SensorStatusCardState._onRevision

`SYMBOL-76717ecf9fcdcedc` · `method` · `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart`:91–93.

```dart
void _onRevision()
```

**Účel:** Obnoví data po změně evidence.

**Vstupy:** Událost notifieru.

**Výstup:** void.

**Postup:** Mounted→_load.

**Vedlejší účinky:** Nové čtení active/live.

**Chyby a meze:** Bez debounce.

**Volající a souvislosti:** Revision listener.

**Čas,účty a souběh:** Překryté load nejsou seřazené ani generačně hlídané.

<a id="symbol-60fe60b576fad2c1"></a>
### `_SensorStatusCardState._load`

**ID:** `SYMBOL-60fe60b576fad2c1`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:102`.

Načte evidenci všech aktivních senzorů a aktuální živé rodiny.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-zivotnost-senzoru.md#symbol-60fe60b576fad2c1).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
## _SensorStatusCardState._load

`SYMBOL-60fe60b576fad2c1` · `method` · `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart`:95–111.

```dart
Future<void> _load()
```

**Účel:** Načte všechny aktivní relace a live rodiny.

**Vstupy:** Registrovaná služba a liveSensorFamilies.

**Výstup:** Future\<void>,případně UI snapshot.

**Postup:** Bez služby return;await getActive→live;mounted commit.

**Vedlejší účinky:** Čtení prefs a deklarovaný DAO dotaz přes helper.

**Chyby a meze:** Catch ponechá stará pole,bez error zprávy;první chyba prázdná karta.

**Volající a souvislosti:** Init a revision.

**Čas,účty a souběh:** Žádný request epoch/generation,pomalé starší načtení může přepsat novější. Čtení nejsou jedna transakce.

<a id="symbol-a37276ad127834b3"></a>
### `_SensorStatusCardState._load.@setState:1`

**ID:** `SYMBOL-a37276ad127834b3`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:110`.

Uloží společně sessions a liveness snapshot.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-zivotnost-senzoru.md#symbol-a37276ad127834b3).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
## _SensorStatusCardState._load.@setState:1

`SYMBOL-a37276ad127834b3` · `callback` · `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart`:103–106.

```dart
()
```

Stabilní role: `sensor-status-api.card.load.commit`.

**Účel:** Zapíše načtený snapshot do UI.

**Vstupy:** Zachycený s list a live set.

**Výstup:** void.

**Postup:** Přiřadí sessions a liveFamilies.

**Vedlejší účinky:** Rebuild.

**Chyby a meze:** Neověří znovu revision/účet.

**Volající a souvislosti:** Load po mounted.

**Čas,účty a souběh:** Nemá loading/error flag.

<a id="symbol-6170e2438fae5ebe"></a>
### `_SensorStatusCardState.build`

**ID:** `SYMBOL-6170e2438fae5ebe`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:121`.

Zobrazí relevantní senzorové životnosti.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-zivotnost-senzoru.md#symbol-6170e2438fae5ebe).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
## _SensorStatusCardState.build

`SYMBOL-6170e2438fae5ebe` · `method` · `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart`:113–175.

```dart
@override
  Widget build(BuildContext context)
```

**Účel:** Rozhodne viditelnost celé karty a vykreslí zbylé řádky.

**Vstupy:** State a onlyWhenWarning.

**Výstup:** Shrink nebo Card,případně s poznámkou.

**Postup:** Nejdřív vyřadí superseded;prázdno shrink;warningOnly bez anyattention shrink;jinak všechny zbylé řádky,včetněok.

**Vedlejší účinky:** Tap callback vede na /sensor;build sám nezapisuje.

**Chyby a meze:** Varovná gate není filtr pouze varovných řádků. Jen mounted load nestačí aktuálnosti.

**Volající a souvislosti:** Flutter a DashboardPage render mode.

**Čas,účty a souběh:** Multi label určuje počet až po live filtru;evaluate pro filtr/gate/řádek nemá společný now.

<a id="symbol-ef1ab8a82c7c9d02"></a>
### `_SensorStatusCardState.build.@where:1`

**ID:** `SYMBOL-ef1ab8a82c7c9d02`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:127`.

Zachová sessions, které nemají být potlačeny jiným živým senzorem.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-zivotnost-senzoru.md#symbol-ef1ab8a82c7c9d02).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
## _SensorStatusCardState.build.@where:1

`SYMBOL-ef1ab8a82c7c9d02` · `callback` · `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart`:120–123.

```dart
(s)
```

Stabilní role: `sensor-status-api.card.filter-visible-session`.

**Účel:** Ponechá relaci,jejíž výzva není ztlumená jiným živým senzorem.

**Vstupy:** Session s a snapshot liveFamilies.

**Výstup:** Bool negace isSupersededByLiveSensor.

**Postup:** Služba evaluate+rodinná heuristika.

**Vedlejší účinky:** Bez mutace relace.

**Chyby a meze:** Dodaná živá sada není fyzický důkaz. Prázdná sada výzvu nepotlačí; při chybě celého načtení může zůstat dřívější sada i filtr.

**Volající a souvislosti:** Where před warningOnly gate.

**Čas,účty a souběh:** Jen overdue může vypadnout;rodinná3h pravidla přicházejí přes helper.

<a id="symbol-2922726e19b0fe62"></a>
### `_SensorStatusCardState.build.@onTap:1`

**ID:** `SYMBOL-2922726e19b0fe62`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:163`.

Otevře evidenci a nastavení senzoru.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-zivotnost-senzoru.md#symbol-2922726e19b0fe62).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
## _SensorStatusCardState.build.@onTap:1

`SYMBOL-2922726e19b0fe62` · `callback` · `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart`:156–156.

```dart
()
```

Stabilní role: `sensor-status-api.card.open-sensor-hub`.

**Účel:** Otevře senzorový hub z celé karty.

**Vstupy:** BuildContext.

**Výstup:** Future z context.push předaný callbackem.

**Postup:** Push /sensor bez argumentu relace.

**Vedlejší účinky:** Navigace.

**Chyby a meze:** Výsledek route se neawaituje,po návratu zde není explicitní _load.

**Volající a souvislosti:** InkWell onTap.

**Čas,účty a souběh:** Obnovu později vyvolá revision nebo nový State,nikoli samotný return z route.

<a id="symbol-e2a8fb16da78e821"></a>
### `_SensorStatusCardState._row`

**ID:** `SYMBOL-e2a8fb16da78e821`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:189`.

Vykreslí životnost jedné senzorové session.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-zivotnost-senzoru.md#symbol-e2a8fb16da78e821).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
## _SensorStatusCardState._row

`SYMBOL-e2a8fb16da78e821` · `method` · `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart`:177–254.

```dart
/// Jeden běžící senzor. [showLabel] = předřaď název modelu (běží jich víc,
  /// jinak by nebylo poznat, kterému senzoru odpočet patří).
  ///
  /// ⚠️ Odpočet ani formulace se tu NEPOČÍTAJÍ — jde to přes
  /// `SensorSessionService.evaluate/statusText/endsText`, jediné místo pravdy.
  Widget _row(
    BuildContext context,
    SensorSession session, {
    required bool showLabel,
  })
```

**Účel:** Zobrazí jeden odhad stavu a jeho ubývající plnost.

**Vstupy:** Context,session,required showLabel.

**Výstup:** Column stav/progress/přesný konec.

**Postup:** Evaluate;okgood,ending/overduewarn;first label jen showLabel;footer overdue start+ends,jinaklabel+ends.

**Vedlejší účinky:** Pouze render,bez odečtu/sync.

**Chyby a meze:** L10n! předpokládána;barvy nejsou klinický stav.

**Volající a souvislosti:** Build pro všechny po filtru.

**Čas,účty a souběh:** RemainingFraction je snapshot;samostatný časový timer chybí. Jedenoverdue řádek bezshowLabel nemusí obsahovat modelový název.

## Zachované původní definice a kontexty

| ID | Definice | Původní karta |
|---|---|---|
| `SYMBOL-d773f5fc72428bdc` | `textDneNasazeniSenzoru` | [Kontext](rucni-glykemie-a-texty.md) |
| `SYMBOL-99958b944a3096a7` | `SensorHubPage` | [Kontext](cgm-hub-a-rucni-mereni.md) |
| `SYMBOL-9a5e55d46f11f717` | `SensorHubPage.new` | [Kontext](cgm-hub-a-rucni-mereni.md) |
| `SYMBOL-20c0a79cbd07d1d3` | `SensorHubPage.createState` | [Kontext](cgm-hub-a-rucni-mereni.md) |
| `SYMBOL-96c67caa12b1c770` | `_SensorHubPageState` | [Kontext](cgm-hub-a-rucni-mereni.md) |
| `SYMBOL-6879e21165943276` | `_SensorHubPageState.initState` | [Kontext](cgm-hub-a-rucni-mereni.md) |
| `SYMBOL-a11b810f7713b4f0` | `_SensorHubPageState._loadStatus` | [Kontext](cgm-hub-a-rucni-mereni.md) |
| `SYMBOL-7f6a3c34063e1587` | `_SensorHubPageState._loadStatus.@setState:1` | [Kontext](cgm-hub-a-rucni-mereni.md) |
| `SYMBOL-1606a2eb5b95a652` | `_SensorHubPageState._libreSubtitle` | [Kontext](cgm-hub-a-rucni-mereni.md) |
| `SYMBOL-8c319ab30610f0f7` | `_SensorHubPageState.build` | [Kontext](cgm-hub-a-rucni-mereni.md) |
| `SYMBOL-7e84b9fcee769731` | `_SensorHubPageState.build.@onTap:1` | [Kontext](cgm-hub-a-rucni-mereni.md) |
| `SYMBOL-59387fe45f4c5ed2` | `_SensorHubPageState.build.@onTap:2` | [Kontext](cgm-hub-a-rucni-mereni.md) |
| `SYMBOL-4a66155fa6b3bf72` | `_SensorHubPageState._menuCard` | [Kontext](cgm-hub-a-rucni-mereni.md) |
| `SYMBOL-be4bf80a3e44857c` | `list_sensor_sessions` | [Kontext](../backend/senzorove-relace-zivotnost.md) |
| `SYMBOL-01d0c3af77592702` | `detected_sensor` | [Kontext](../backend/senzorove-relace-zivotnost.md) |
| `SYMBOL-24cd088eeb43300b` | `upsert_sensor_sessions` | [Kontext](../backend/senzorove-relace-zivotnost.md) |
| `SYMBOL-34a8c00e7ca8e889` | `delete_sensor_session` | [Kontext](../backend/senzorove-relace-zivotnost.md) |
