# Životnost senzoru na Přehledu

[Jak číst Přehled](../../uzivatel/prehled-obnova-a-karty.md) · [Technické souvislosti](../../technika/prehled-karty-a-obnova.md) · [Úplná mapa oblasti](prehled-reference.md)

Tato stránka vysvětluje vlastní jednotky současného zdroje včetně pomocných funkcí a callbacků. Prototypy zachovávají deklarované typy; neodvozené typy anonymních parametrů se nedoplňují odhadem. Čtení zdroje a analytické příklady nejsou novým spuštěním aplikace.

## Odpovědnost modulu

Karta kombinuje uživatelskou evidenci nasazení a zjištěné živé rodiny. Životnost, průběh a texty deleguje společným helperům.

## Jednotky

<a id="symbol-c30278e6ae160fc6"></a>
### `sensorSessionNeedsAttention`

**ID:** `SYMBOL-c30278e6ae160fc6`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:52`.

```dart
bool sensorSessionNeedsAttention(SensorSession s)
```

**Účel:** Určí varovnou životnost zaznamenaného senzoru.

**Vstupy:** SensorSession s.

**Výstup:** bool evaluate(s).state!=SensorState.ok.

**Postup:** Deleguje společné evaluate a porovná stav.

**Účinky:** Čisté posouzení nad časem služby.

**Chyby a meze:** Neověřuje, zda senzor skutečně posílá data; to má oddělená live filtrace.

**Volající a návaznosti:** SensorStatusCard.onlyWhenWarning přes any.

**Životní cyklus a souběh:** Opakovaná volání mohou použít jiný aktuální čas služby.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-d773f5fc72428bdc"></a>
### `textDneNasazeniSenzoru`

**ID:** `SYMBOL-d773f5fc72428bdc`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:58`.

```dart
String textDneNasazeniSenzoru(DateTime d, AppLocalizations l10n)
```

**Účel:** Lokalizuje den nasazení senzoru.

**Vstupy:** DateTime d a AppLocalizations.

**Výstup:** Text dne/měsíce podle jazyka.

**Postup:** Předá d.day, d.month do sensorStatusDayMonth.

**Účinky:** Bez I/O.

**Chyby a meze:** Nezahrnuje hodinu, rok ani převod UTC; širší komentář o času nasazení není jeho skutečný výstup.

**Volající a návaznosti:** Overdue větev _row a původní jazykové kontroly.

**Životní cyklus a souběh:** Starší runtime důkaz ponechat připnutý k původnímu SHA, nikoli vydávat za nový běh.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-1df292c7162e0ad5"></a>
### `SensorStatusCard`

**ID:** `SYMBOL-1df292c7162e0ad5`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:61`.

```dart
class SensorStatusCard extends StatefulWidget
```

**Účel:** Zobrazuje evidované používání a životnost senzorů.

**Vstupy:** onlyWhenWarning a aktivní sessions ze State.

**Výstup:** StatefulWidget SensorStatusCard.

**Postup:** State načte sessions a živé rodiny; build filtruje přebité staré senzory a vykreslí řádky.

**Účinky:** Načítání vlastní State.

**Chyby a meze:** Evidence nasazení a aktuální tok CGM jsou různé zdroje.

**Volající a návaznosti:** Sensor větev Přehledu.

**Životní cyklus a souběh:** Obnova při revision i po společném návratovém signálu.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-eb9695738ecc7f03"></a>
### `SensorStatusCard.new`

**ID:** `SYMBOL-eb9695738ecc7f03`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:62`.

```dart
const SensorStatusCard({super.key, this.onlyWhenWarning = false})
```

**Účel:** Nastaví běžné nebo varovné zobrazení životnosti senzorů.

**Vstupy:** Key a onlyWhenWarning s default false.

**Výstup:** Konstantní SensorStatusCard.

**Postup:** Uloží flag a key.

**Účinky:** Bez I/O.

**Chyby a meze:** Flag neskrývá vypršelý senzor automaticky; platí i live supersession pravidlo.

**Volající a návaznosti:** _DashboardContent._movableCard.

**Životní cyklus a souběh:** Volba pochází z layout.renderOf, ne přepínače v této kartě.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-47220f1210604b34"></a>
### `SensorStatusCard.createState`

**ID:** `SYMBOL-47220f1210604b34`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:70`.

```dart
State<SensorStatusCard> createState()
```

**Účel:** Vytvoří vlastní cache senzorové karty.

**Vstupy:** Implicitní SensorStatusCard.

**Výstup:** _SensorStatusCardState.

**Postup:** Nový State.

**Účinky:** Alokace prázdných sessions/liveFamilies.

**Chyby a meze:** Prázdno před dokončením načítání neprokazuje absenci senzoru v úložišti.

**Volající a návaznosti:** Flutter createState.

**Životní cyklus a souběh:** InitState připojí oba zdroje obnovy.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-4292e37a39b95232"></a>
### `_SensorStatusCardState`

**ID:** `SYMBOL-4292e37a39b95232`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:73`.

```dart
class _SensorStatusCardState extends State<SensorStatusCard>
    with ObnovaPrehleduMixin<SensorStatusCard>
```

**Účel:** Drží evidované sessions a poslední živé rodiny.

**Vstupy:** SensorSessionService, liveSensorFamilies a mixin.

**Výstup:** State s dvěma cache kolekcemi.

**Postup:** Init/revision/resume načítají, build používá společné životnostní helpery.

**Účinky:** Čtení služby a UI cache.

**Chyby a meze:** Propagovaná výjimka zachová obě cache. Výchozí SensorSessionService.getAll však při storage/JSON chybě vrátí []; jestli následné liveness čtení uspěje, nové prázdné sessions nahradí staré. Souběh se negeneruje ani neřadí.

**Volající a návaznosti:** SensorStatusCard.createState.

**Životní cyklus a souběh:** Dispose odebere revision i mixin listener.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-d625f54c65b0db8b"></a>
### `_SensorStatusCardState.naObnovuPrehledu`

**ID:** `SYMBOL-d625f54c65b0db8b`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:78`.

```dart
void naObnovuPrehledu()
```

**Účel:** Předá návratový signál do existující senzorové obnovy.

**Vstupy:** Implicitní mounted State.

**Výstup:** void.

**Postup:** Zavolá _onRevision.

**Účinky:** Může odstartovat _load.

**Chyby a meze:** Nezvyšuje revision služby a nezapisuje novou výměnu senzoru.

**Volající a návaznosti:** ObnovaPrehleduMixin hook.

**Životní cyklus a souběh:** _onRevision obsahuje vlastní mounted guard.

<a id="symbol-b8422854705e1118"></a>
### `_SensorStatusCardState.initState`

**ID:** `SYMBOL-b8422854705e1118`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:86`.

```dart
void initState()
```

**Účel:** Přihlásí změny sessions a načte kartu při vzniku.

**Vstupy:** SensorSessionService.revision a _load.

**Výstup:** void.

**Postup:** Super init, přidá _onRevision listener a spustí _load.

**Účinky:** Registrace a čtení údajů.

**Chyby a meze:** Revision se registruje i pokud DI vlastní služby chybí; loader poté bezpečně skončí.

**Volající a návaznosti:** Framework initState senzorové karty.

**Životní cyklus a souběh:** Super připojí společnou obnovu a posune její čas.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-024919e91e8d6b09"></a>
### `_SensorStatusCardState.dispose`

**ID:** `SYMBOL-024919e91e8d6b09`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:93`.

```dart
void dispose()
```

**Účel:** Odhlásí změny senzorových sessions při zániku karty.

**Vstupy:** Revision notifier a callback _onRevision.

**Výstup:** void.

**Postup:** removeListener a super.dispose.

**Účinky:** Úklid revision a mixin odběru.

**Chyby a meze:** Nerozpracované requesty nezruší.

**Volající a návaznosti:** Framework dispose senzorové karty.

**Životní cyklus a souběh:** Loader chrání setState pomocí mounted.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-76717ecf9fcdcedc"></a>
### `_SensorStatusCardState._onRevision`

**ID:** `SYMBOL-76717ecf9fcdcedc`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:98`.

```dart
void _onRevision()
```

**Účel:** Reaguje na revizi senzorové evidence.

**Vstupy:** mounted a vlastní _load.

**Výstup:** void; při mounted spustí _load.

**Postup:** Jediný guard a delegace.

**Účinky:** Asynchronní čtení sessions/live rodin.

**Chyby a meze:** Nezabraňuje souběžnému requestu již běžícího loaderu.

**Volající a návaznosti:** Revision listener a naObnovuPrehledu.

**Životní cyklus a souběh:** Nevyžaduje 60s brzdu pro revision událost; tu má jen mixin cesta.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-60fe60b576fad2c1"></a>
### `_SensorStatusCardState._load`

**ID:** `SYMBOL-60fe60b576fad2c1`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:102`.

```dart
Future<void> _load()
```

**Účel:** Načte evidenci všech aktivních senzorů a aktuální živé rodiny.

**Vstupy:** Volitelná DI SensorSessionService a liveSensorFamilies helper.

**Výstup:** Future\<void>.

**Postup:** Chybí-li registrace skončí; await getActive, await live rodiny; po obou úspěších mounted setState.

**Účinky:** Čtení služeb a aktualizace dvou UI cache.

**Chyby a meze:** Catch ponechá poslední stav při propagované výjimce; selhání druhého čtení neuloží ani nové sessions. GetActive však může úspěšně vrátit [] po fallbacku getAll při storage/JSON chybě; po úspěšném liveness čtení se pak staré sessions vymažou.

**Volající a návaznosti:** Init a _onRevision.

**Životní cyklus a souběh:** Bez generation guardu; getActive záměrně není jen getCurrent.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-a37276ad127834b3"></a>
### `_SensorStatusCardState._load.@setState:1`

**ID:** `SYMBOL-a37276ad127834b3`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:110`.

```dart
()
```

**Účel:** Uloží společně sessions a liveness snapshot.

**Vstupy:** Seznam s a Set\<String> live.

**Výstup:** void; obě cache nahrazeny.

**Postup:** Dvě přiřazení v jediném setState.

**Účinky:** Přestavba senzorové karty.

**Chyby a meze:** Nezapisuje data do SensorSessionService.

**Volající a návaznosti:** _load po úspěšných awaitech a mounted.

**Životní cyklus a souběh:** Vstupy pocházejí ze sekvenčních čtení, nikoli atomického snapshotu. Sessions mohou být prázdné také kvůli zachycené storage/JSON chybě v getAll; takový výsledek přesto nahradí starou cache.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-6170e2438fae5ebe"></a>
### `_SensorStatusCardState.build`

**ID:** `SYMBOL-6170e2438fae5ebe`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:121`.

```dart
Widget build(BuildContext context)
```

**Účel:** Zobrazí relevantní senzorové životnosti.

**Vstupy:** _sessions, _liveFamilies, onlyWhenWarning a theme.

**Výstup:** Shrink nebo Card s jedním/více řádky, případně hidden note.

**Postup:** Filtruje !isSupersededByLiveSensor; empty skončí; hidden vyžaduje any attention; multi přidá názvy/oddělovače; onTap /sensor.

**Účinky:** Jen zobrazení a navigační callback.

**Chyby a meze:** Any varování odkryje všechny zbylé sessions; nemá vlastní průběžný timer liveness.

**Volající a návaznosti:** Flutter build _SensorStatusCardState.

**Životní cyklus a souběh:** Používá poslední úspěšně načtené kolekce, ale evaluate se počítá znovu při buildu.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-ef1ab8a82c7c9d02"></a>
### `_SensorStatusCardState.build.@where:1`

**ID:** `SYMBOL-ef1ab8a82c7c9d02`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:127`.

```dart
(s)
```

**Účel:** Zachová sessions, které nemají být potlačeny jiným živým senzorem.

**Vstupy:** SensorSession s a zachycené _liveFamilies.

**Výstup:** bool negace isSupersededByLiveSensor.

**Postup:** Deleguje sdílenému helperu.

**Účinky:** Bez zápisu.

**Chyby a meze:** Sám neskrývá všechny overdue senzory; přesná kombinace závisí na společném pravidlu.

**Volající a návaznosti:** where v senzorovém buildu.

**Životní cyklus a souběh:** Není to nový výpočet životnosti ani nová definice živých dat.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-2922726e19b0fe62"></a>
### `_SensorStatusCardState.build.@onTap:1`

**ID:** `SYMBOL-2922726e19b0fe62`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:163`.

```dart
()
```

**Účel:** Otevře evidenci a nastavení senzoru.

**Vstupy:** context.

**Výstup:** Future navigace bez vlastní výsledkové sekvence.

**Postup:** push('/sensor').

**Účinky:** Navigace do skutečné položky Menu→Senzor.

**Chyby a meze:** Nezaznamená automaticky výměnu senzoru.

**Volající a návaznosti:** InkWell.onTap SensorStatusCard.

**Životní cyklus a souběh:** Změna evidence může po návratu vyvolat revision i další obnovovací cestu.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-e2a8fb16da78e821"></a>
### `_SensorStatusCardState._row`

**ID:** `SYMBOL-e2a8fb16da78e821`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:189`.

```dart
Widget _row(
    BuildContext context,
    SensorSession session, {
    required bool showLabel,
  })
```

**Účel:** Vykreslí životnost jedné senzorové session.

**Vstupy:** context, SensorSession, showLabel; durationDays a startedAt.

**Výstup:** Column se stavem, ubývajícím progress a koncem.

**Postup:** evaluate; ok green, ending/overdue warn; status helper; remainingFraction; overdue text spojí den nasazení s ends helperem.

**Účinky:** Jen zobrazení.

**Chyby a meze:** Den nasazení není hodina; overdue žlutá je přiznaná nejistota evidence, ne samostatný červený alarm.

**Volající a návaznosti:** Loop sessions v senzorové kartě.

**Životní cyklus a souběh:** Všechny životnostní číselné hodnoty deleguje existující službě, nepřidává nový CALC.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

## Datová pole a konstanty

Pole nejsou nové spustitelné symboly. Typy, nullability a deklarované inicializátory pocházejí z jediného uloženého syntaktického inventáře. Konstruktorové defaulty a praktický význam doplňují jednotlivé kontrakty.

### `SensorStatusCard.onlyWhenWarning`

**Typ:** `bool`. Inicializace je popsána v kontraktu.

Senzorová karta se má při skrytém layoutu vrátit jen s varováním.

Final bool defaultfalse; testuje any attention po live filtraci a pak kreslí všechny zbylé sessions.

### `_SensorStatusCardState._sessions`

**Typ:** `List<SensorSession>`. **Deklarovaný inicializátor:** `const <SensorSession>[]`.

Poslední úspěšně načtené aktivní senzorové sessions.

Mutable seznam, zpočátku prázdný; mění se s liveFamilies až po obou vrácených výsledcích. Prázdný fallback getAll při storage/JSON chybě může po úspěšném liveness čtení nahradit staré sessions.

### `_SensorStatusCardState._liveFamilies`

**Typ:** `Set<String>`. **Deklarovaný inicializátor:** `const <String>{}`.

Poslední úspěšně zjištěné živé rodiny CGM.

Mutable Set\<String> defaultprázdná; není to samostatný stream nebo timer uvnitř karty.
