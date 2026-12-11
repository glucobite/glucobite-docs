# Rozcestník senzorů a ruční glykémie: úplná reference

[Reference](../README.md) · [Návod](../../uzivatel/senzory.md) · [Technický průchod](../../technika/cgm-vstupni-obrazovky.md)

Výklad obou celých modulů, 26 karet. Osmnáct kontrol se týká původních metod v explicitním nosiči; skutečné widgety ani DB se nespouštěly.

## mobile/lib/presentation/pages/cgm/manual_glucose_entry_page.dart

<a id="symbol-f5beb85246040a2e"></a>

### ManualGlucoseEntryPage

Identita SYMBOL-f5beb85246040a2e.

```dart
class ManualGlucoseEntryPage
```

Formulář založí samostatné měření glykémie označené manual.

**Účinky, chyby a čas:** Zapisuje místně pro následnou synchronizaci. Není kalibrací ani úpravou existujícího bodu CGM.

**Návaznosti:** [Modul a průchod](../../technika/cgm-vstupni-obrazovky.md); navigace → stav → DAO nebo služba připojení. Statický výklad celého zdroje, bez spuštění widgetu.

<a id="symbol-fba863e3857b2ed9"></a>

### ManualGlucoseEntryPage.new

Identita SYMBOL-fba863e3857b2ed9.

```dart
const ManualGlucoseEntryPage({super.key})
```

Vytvoří stránku s nepovinným key.

**Účinky, chyby a čas:** Bez zápisu a sítě v konstruktoru.

**Návaznosti:** [Modul a průchod](../../technika/cgm-vstupni-obrazovky.md); navigace → stav → DAO nebo služba připojení. Statický výklad celého zdroje, bez spuštění widgetu.

<a id="symbol-51931de7f8c33e8c"></a>

### ManualGlucoseEntryPage.createState

Identita SYMBOL-51931de7f8c33e8c.

```dart
@override
  State<ManualGlucoseEntryPage> createState()
```

Vytvoří stav hodnoty a času měření.

**Účinky, chyby a čas:** Vlastní životní cyklus řídí Flutter; úplný widget se v testech nevykresloval.

**Návaznosti:** [Modul a průchod](../../technika/cgm-vstupni-obrazovky.md); navigace → stav → DAO nebo služba připojení. Statický výklad celého zdroje, bez spuštění widgetu.

<a id="symbol-b7d24c04ead0cedf"></a>

### _ManualGlucoseEntryPageState

Identita SYMBOL-b7d24c04ead0cedf.

```dart
class _ManualGlucoseEntryPageState
```

Vlastní výchozí hodnotu 5,5 mmol/l, čas vytvoření stavu a šest rychlých hodnot.

**Účinky, chyby a čas:** Výchozí hodnota není měření. Nemá saving/loading příznak ani controller pro volný text; opakované save neblokuje.

**Návaznosti:** [Modul a průchod](../../technika/cgm-vstupni-obrazovky.md); navigace → stav → DAO nebo služba připojení. Statický výklad celého zdroje, bez spuštění widgetu.

<a id="symbol-0267eb57e5706dba"></a>

### _ManualGlucoseEntryPageState._save

Identita SYMBOL-0267eb57e5706dba.

```dart
Future<void> _save()
```

**Současný kontrakt k 6. 11. 2026:** Aktuální umístění: `mobile/lib/presentation/pages/cgm/manual_glucose_entry_page.dart:28–51`. Vytvoří nové UUID a předá `GlucoseReadingDao.insertReading` hodnotu, čas a identitu zachycené před `await`. Předává `source: manual`, stav `pending` a dva samostatně získané časy `createdAtLocal` a `updatedAtLocal`. Vrácené `Future<int>` vyčká, jeho číselný výsledek nepoužije.

**Po dokončení:** Jen pokud je stav stále `mounted`, ukáže lokalizované potvrzení a zavře formulář pomocí `Navigator.pop`. Tato posloupnost dokládá dokončení volaného místního kroku; sama není potvrzením serveru nebo synchronizace.

**Identita a chyby:** `AccountScope.userId` je synchronní getter, který používá cache nebo zdrojovou náhradu `1`. Formulář zde nečte `activeAccountUserId`, generaci účtu ani totožnost znovu po `await`; konkrétní účet nebo běžící relace nebyly ověřeny. Tělo nemá vlastní `catch`, nové ověření rozsahu/času ani ochranu před souběžným opakováním. Každé vyvolání vytvoří nové UUID a další volání DAO. Zánik stránky po vyvolání operace není doloženou obnovou nebo zrušením zápisu.

**Ověření a návaznosti:** Aktuální jednotka je posouzena jen ze zdroje; příklady jsou **NOT_EXECUTED**. [Modul a průchod](../../technika/cgm-vstupni-obrazovky.md) uvádí širší souvislosti. Původní důkazy jiných epoch zůstávají samostatné.

<a id="symbol-20d3d2f5341d4472"></a>

### _ManualGlucoseEntryPageState._vyberDatumACas

Identita SYMBOL-20d3d2f5341d4472.

```dart
  Future<void> _vyberDatumACas()
```

**Současný kontrakt k 6. 11. 2026:** Aktuální umístění: `mobile/lib/presentation/pages/cgm/manual_glucose_entry_page.dart:72–109`. Otevře datum s rozsahem od zachyceného dneška minus 30 dní do dneška a potom čas. Pro počáteční datum použije zachycený dnešek, pokud je `_time` v budoucnosti; počáteční hodinu a minutu přebírá z původního `_time`.

**Zrušení a kontrola:** Po každém dialogu při `null` nebo `!mounted` skončí beze změny `_time`. Z vybraných složek sestaví `DateTime`. Pokud je výsledek pozdější než nově načtený `DateTime.now()`, ukáže vysvětlení a stav nezmění. Teprve přijatý výsledek předá do `setState`. Tato metoda nic neukládá do DAO.

**Meze:** Omezující okno a kontrola budoucnosti patří tomuto výběru; `_save` je znovu neprovádí. V tomto souboru není převod na UTC. Chybějící lokalizace nebo případné chyby dialogů nemají vlastní `catch`; nejde o klinické omezení měření.

**Ověření a návaznosti:** Aktuální jednotka je posouzena jen ze zdroje; příklady jsou **NOT_EXECUTED**. [Modul a průchod](../../technika/cgm-vstupni-obrazovky.md) uvádí širší souvislosti. Původní důkazy jiných epoch zůstávají samostatné.

<a id="ui-7f9771fcf760a12f"></a>

**Místo otevření (výběr data)** `UI-7f9771fcf760a12f` · `showDatePicker` · `mobile/lib/presentation/pages/cgm/manual_glucose_entry_page.dart:77`: výběr času ručního měření nejdřív otevře kalendář s nadpisem „Kdy jste měřili?“ v okně posledních 30 dnů do dneška. Zrušení nebo zánik obrazovky skončí beze změny; zvolený den vede na výběr času.

<a id="ui-e46a841a6e550f79"></a>

**Místo otevření (výběr času)** `UI-e46a841a6e550f79` · `showTimePicker` · `mobile/lib/presentation/pages/cgm/manual_glucose_entry_page.dart:86`: následuje výběr času s nadpisem „V kolik hodin?“. Zrušení nic nezmění; potvrzený čas v budoucnosti ukáže vysvětlující hlášku a stav ponechá, jinak se čas měření převezme do formuláře. Ukládá až tlačítko formuláře.

<a id="symbol-9c32af5a38b74a40"></a>

### _ManualGlucoseEntryPageState._vyberDatumACas.@setState:1

Identita SYMBOL-9c32af5a38b74a40.

```dart
()
```

**Současný kontrakt k 6. 11. 2026:** Aktuální umístění: `mobile/lib/presentation/pages/cgm/manual_glucose_entry_page.dart:108`. Callback bez parametrů má cílový typ `VoidCallback` a přiřadí zachycený `DateTime vysledek` do `_time`.

**Pořadí a účinky:** Volá se až po obou dialogových návratech, kontrolách `mounted` a odmítnutí budoucího času. Mění jen stav formuláře, neprovádí uložení měření.

**Ověření a návaznosti:** Aktuální jednotka je posouzena jen ze zdroje; příklady jsou **NOT_EXECUTED**. [Modul a průchod](../../technika/cgm-vstupni-obrazovky.md) uvádí širší souvislosti. Původní důkazy jiných epoch zůstávají samostatné.

<a id="symbol-c48b36b156d421a0"></a>

### _ManualGlucoseEntryPageState.build

Identita SYMBOL-c48b36b156d421a0.

```dart
@override
  Widget build(BuildContext context)
```

**Současný kontrakt k 6. 11. 2026:** Aktuální umístění: `mobile/lib/presentation/pages/cgm/manual_glucose_entry_page.dart:112–199`. Metoda `Widget build(BuildContext context)` sestaví hodnotu s jednotkou `mmol/L`, posuvník, šest rychlých voleb, datum s časem a tlačítko Uložit. Posuvník má meze `1.0` až `25.0` a `240` dílků. Předvyplněných `5.5` je stav formuláře, nikoli naměřená hodnota.

**Zobrazení a akce:** `mmolUi` používá jedno desetinné místo; pro jazyk `en` tečku a pro ostatní čárku, při chybějícím UI jazyku zdrojově volí `en`. Posuvník ukládá hodnotu přes `double.parse(v.toStringAsFixed(1))`; rychlá volba přiřadí své číslo přímo. Klepnutí na čas spustí samostatný výběr a Uložit volá `_save`.

**Meze:** Tlačítko má stále neprázdný obslužný callback, tělo zde nezavádí blokování během ukládání. Barvu získá přes samostatný `_glucoseColor`; uvedená číselná nastavení jsou softwarové hodnoty rozhraní. Vykreslení widgetu, dostupnost konkrétního APK ani klinická interpretace nebyly tímto čtením ověřeny.

**Ověření a návaznosti:** Aktuální jednotka je posouzena jen ze zdroje; příklady jsou **NOT_EXECUTED**. [Modul a průchod](../../technika/cgm-vstupni-obrazovky.md) uvádí širší souvislosti. Původní důkazy jiných epoch zůstávají samostatné.

<a id="symbol-82f51d84aef4399b"></a>

### _ManualGlucoseEntryPageState.build.@onChanged:1

Identita SYMBOL-82f51d84aef4399b.

```dart
(v)
```

**Současný kontrakt k 6. 11. 2026:** Aktuální umístění: `mobile/lib/presentation/pages/cgm/manual_glucose_entry_page.dart:143`. Callback posuvníku přijímá `v` typu `double` podle cíle `ValueChanged<double>` a vyvolá `setState`. Vnořené přiřazení používá `double.parse(v.toStringAsFixed(1))`.

**Meze a účinky:** Mění stav zobrazené hodnoty. Vlastní kontrolu rozsahu ani `catch` nemá; meze jsou nastavené na posuvníku. Nevolá DAO ani síť.

**Ověření a návaznosti:** Aktuální jednotka je posouzena jen ze zdroje; příklady jsou **NOT_EXECUTED**. [Modul a průchod](../../technika/cgm-vstupni-obrazovky.md) uvádí širší souvislosti. Původní důkazy jiných epoch zůstávají samostatné.

<a id="symbol-9dc544b281021304"></a>

### _ManualGlucoseEntryPageState.build.@onChanged:1.@setState:1

Identita SYMBOL-9dc544b281021304.

```dart
()
```

**Současný kontrakt k 6. 11. 2026:** Aktuální umístění: `mobile/lib/presentation/pages/cgm/manual_glucose_entry_page.dart:143`. Callback bez parametrů s cílem `VoidCallback` přiřadí `double.parse(v.toStringAsFixed(1))` do `_value`.

**Účinky:** Zachycuje `v` z nadřazené změny posuvníku a mění jen stav formuláře. Tímto krokem se měření neukládá.

**Ověření a návaznosti:** Aktuální jednotka je posouzena jen ze zdroje; příklady jsou **NOT_EXECUTED**. [Modul a průchod](../../technika/cgm-vstupni-obrazovky.md) uvádí širší souvislosti. Původní důkazy jiných epoch zůstávají samostatné.

<a id="symbol-2bd223ba12f93c83"></a>

### _ManualGlucoseEntryPageState.build.@map:1

Identita SYMBOL-2bd223ba12f93c83.

```dart
(v)
```

**Současný kontrakt k 6. 11. 2026:** Aktuální umístění: `mobile/lib/presentation/pages/cgm/manual_glucose_entry_page.dart:152–152`. Z jedné hodnoty seznamu vytvoří `ChoiceChip`. Seznam obsahuje `3.9`, `5.0`, `5.5`, `7.0`, `8.0` a `10.0`; jde o společná data, nikoli šest dalších funkcí.

**Výběr a účinky:** Čip označí jako vybraný pouze pro `(_value - v).abs() < 0.05`. Popisek formátuje pomocí `mmolUi`; při výběrové události se předá přiřazení konkrétního `v`. Tělo samo nic neukládá. Přesná hranice `0.05` podmínku nesplňuje.

**Ověření a návaznosti:** Aktuální jednotka je posouzena jen ze zdroje; příklady jsou **NOT_EXECUTED**. [Modul a průchod](../../technika/cgm-vstupni-obrazovky.md) uvádí širší souvislosti. Původní důkazy jiných epoch zůstávají samostatné.

<a id="symbol-d759b37478fce0cf"></a>

### _ManualGlucoseEntryPageState.build.@map:1.@onSelected:1

Identita SYMBOL-d759b37478fce0cf.

```dart
(_)
```

**Současný kontrakt k 6. 11. 2026:** Aktuální umístění: `mobile/lib/presentation/pages/cgm/manual_glucose_entry_page.dart:159`. Callback má podle `ChoiceChip` cíl `ValueChanged<bool>`, ale předaný argument `_` nepoužije. Vždy vyvolá `setState(() => _value = v)`.

**Důsledek:** Ani událost s hodnotou `false` nenastaví prázdnou glykémii a nesmaže měření; přiřadí stejnou zachycenou hodnotu čipu. DAO se zde nevolá.

**Ověření a návaznosti:** Aktuální jednotka je posouzena jen ze zdroje; příklady jsou **NOT_EXECUTED**. [Modul a průchod](../../technika/cgm-vstupni-obrazovky.md) uvádí širší souvislosti. Původní důkazy jiných epoch zůstávají samostatné.

<a id="symbol-e1ebc4c69938e4bb"></a>

### _ManualGlucoseEntryPageState.build.@map:1.@onSelected:1.@setState:1

Identita SYMBOL-e1ebc4c69938e4bb.

```dart
()
```

**Současný kontrakt k 6. 11. 2026:** Aktuální umístění: `mobile/lib/presentation/pages/cgm/manual_glucose_entry_page.dart:159`. Callback bez parametrů s cílem `VoidCallback` přiřadí zachycenou hodnotu čipu `v` do `_value`.

**Účinky:** Změna proběhne pouze v paměti formuláře. Nové měření vzniká až odděleným ukládacím krokem.

**Ověření a návaznosti:** Aktuální jednotka je posouzena jen ze zdroje; příklady jsou **NOT_EXECUTED**. [Modul a průchod](../../technika/cgm-vstupni-obrazovky.md) uvádí širší souvislosti. Původní důkazy jiných epoch zůstávají samostatné.

<a id="symbol-5fd181345c914689"></a>

### _ManualGlucoseEntryPageState._glucoseColor

Identita SYMBOL-5fd181345c914689.

```dart
Color _glucoseColor()
```

**Současný kontrakt k 6. 11. 2026:** Aktuální umístění: `mobile/lib/presentation/pages/cgm/manual_glucose_entry_page.dart:203–205`. Metoda deklaruje výsledek `Color` a vrací `context.gb.forGlucose(_value, low: 3.9, high: 10.0)`.

**Rozsah:** Toto čtení potvrzuje předané číselné meze a delegaci. Implementace palety, přesné výsledné barvy nebo účinky getteru tématu se zde nově nepřezkoumávají. Z wrapperu nevzniká doporučení individuálního cílového pásma.

**Ověření a návaznosti:** Aktuální jednotka je posouzena jen ze zdroje; příklady jsou **NOT_EXECUTED**. [Modul a průchod](../../technika/cgm-vstupni-obrazovky.md) uvádí širší souvislosti. Původní důkazy jiných epoch zůstávají samostatné.

## mobile/lib/presentation/pages/cgm/sensor_hub_page.dart

<a id="symbol-99958b944a3096a7"></a>

### SensorHubPage

Identita SYMBOL-99958b944a3096a7.

```dart
class SensorHubPage
```

Rozcestník propojuje připojení Libre/Dexcom, prioritu CGM a ruční evidenci životnosti.

**Účinky, chyby a čas:** Sám nevyhodnocuje alarmy ani nestahuje měření; zobrazuje stav služeb a vložené samostatné sekce.

**Návaznosti:** [Modul a průchod](../../technika/cgm-vstupni-obrazovky.md); navigace → stav → DAO nebo služba připojení. Statický výklad celého zdroje, bez spuštění widgetu.

<a id="symbol-9a5e55d46f11f717"></a>

### SensorHubPage.new

Identita SYMBOL-9a5e55d46f11f717.

```dart
const SensorHubPage({super.key})
```

Vytvoří stránku se standardním nepovinným key.

**Účinky, chyby a čas:** Bez síťových či úložných účinků konstruktoru.

**Návaznosti:** [Modul a průchod](../../technika/cgm-vstupni-obrazovky.md); navigace → stav → DAO nebo služba připojení. Statický výklad celého zdroje, bez spuštění widgetu.

<a id="symbol-20c0a79cbd07d1d3"></a>

### SensorHubPage.createState

Identita SYMBOL-20c0a79cbd07d1d3.

```dart
@override
  State<SensorHubPage> createState()
```

Vytvoří stav načítání a tří příznaků připojení/pollingu.

**Účinky, chyby a čas:** Před prvním výsledkem jsou všechny false a loading=true.

**Návaznosti:** [Modul a průchod](../../technika/cgm-vstupni-obrazovky.md); navigace → stav → DAO nebo služba připojení. Statický výklad celého zdroje, bez spuštění widgetu.

<a id="symbol-96c67caa12b1c770"></a>

### _SensorHubPageState

Identita SYMBOL-96c67caa12b1c770.

```dart
class _SensorHubPageState
```

Nese posledně načtený stav služby Libre, připojení Dexcom a stav Syai (`SyaiStavPripojeni`, výchozí `vypnuto`).

**Účinky, chyby a čas:** Neobsahuje poslední timestamp měření ani serverový stav. Pozdější změny se do uložených bool nepromítnou samy.

**Návaznosti:** [Modul a průchod](../../technika/cgm-vstupni-obrazovky.md); navigace → stav → DAO nebo služba připojení. Statický výklad celého zdroje, bez spuštění widgetu.

<a id="symbol-6879e21165943276"></a>

### _SensorHubPageState.initState

Identita SYMBOL-6879e21165943276.

```dart
@override
  void initState()
```

Po inicializaci spustí načtení stavu.

**Účinky, chyby a čas:** Future se nevyčkává a není tu vlastní obsluha chyby.

**Návaznosti:** [Modul a průchod](../../technika/cgm-vstupni-obrazovky.md); navigace → stav → DAO nebo služba připojení. Statický výklad celého zdroje, bez spuštění widgetu.

<a id="symbol-a11b810f7713b4f0"></a>

### _SensorHubPageState._loadStatus

Identita SYMBOL-a11b810f7713b4f0.

```dart
Future<void> _loadStatus()
```

Získá Libre službu, vyčká bool připojení Dexcom, načte stav Syai (`SharedPreferences.reload` a `SyaiNastaveni.stav`) a při mounted uloží všechny čtyři stavy.

**Účinky, chyby a čas:** Libre gettery čte až po čekání na Dexcom. Kromě čtení Syai (vlastní catch ponechá `vypnuto`) bez catch, timeoutu nebo generace účtu; chyba prvního načtení může nechat loading=true a tři tečky. Není to ověření dostupnosti poskytovatele.

**Návaznosti:** [Modul a průchod](../../technika/cgm-vstupni-obrazovky.md); navigace → stav → DAO nebo služba připojení. Původní metoda vykonána v explicitním nosiči.

<a id="symbol-7f6a3c34063e1587"></a>

### _SensorHubPageState._loadStatus.@setState:1

Identita SYMBOL-7f6a3c34063e1587.

```dart
()
```

Převezme isLoggedIn/isPolling Libre, předaný Dexcom bool a stav Syai a ukončí loading.

**Účinky, chyby a čas:** Jen při mounted; bez čtení databáze a čerstvosti CGM.

**Návaznosti:** [Modul a průchod](../../technika/cgm-vstupni-obrazovky.md); navigace → stav → DAO nebo služba připojení. Původní metoda vykonána v explicitním nosiči.

<a id="symbol-1606a2eb5b95a652"></a>

### _SensorHubPageState._libreSubtitle

Identita SYMBOL-1606a2eb5b95a652.

```dart
  String _libreSubtitle(AppLocalizations l10n)
```

Nejdřív zkontroluje připojení; při něm rozliší polling a pouhé připojení.

**Účinky, chyby a čas:** Nepřipojeno má přednost před případným zbytkovým true pollingu. Vrací lokalizovaný text, nikoli poslední čas dat.

**Návaznosti:** [Modul a průchod](../../technika/cgm-vstupni-obrazovky.md); navigace → stav → DAO nebo služba připojení. Původní metoda vykonána v explicitním nosiči.

<a id="symbol-8c319ab30610f0f7"></a>

### _SensorHubPageState.build

Identita SYMBOL-8c319ab30610f0f7.

```dart
@override
  Widget build(BuildContext context)
```

Vytvoří tři navigační dlaždice (Libre, Dexcom, Syai s podtitulem `_syaiSubtitle` a barvou `_syaiColor`), sekci priority a SensorSessionHubCard pro životnost. Barvy bere z tématu.

**Účinky, chyby a čas:** Během loading zobrazuje v podtitulu tři tečky. Žádný samostatný retry/refresh zde není; stav znovu čte po návratu z detailu. Starý komentář „alarmy to neovlivňuje“ neplatí pro vloženou prioritu.

**Návaznosti:** [Modul a průchod](../../technika/cgm-vstupni-obrazovky.md); navigace → stav → DAO nebo služba připojení. Statický výklad celého zdroje, bez spuštění widgetu.

<a id="symbol-7e84b9fcee769731"></a>

### _SensorHubPageState.build.@onTap:1

Identita SYMBOL-7e84b9fcee769731.

```dart
()
```

Otevře /sensor-libre, vyčká návrat a při mounted požádá o nové načtení stavu.

**Účinky, chyby a čas:** Na následný _loadStatus již callback nečeká. Chyba detailu nebo nového čtení nemá vlastní obsluhu v tomto callbacku.

**Návaznosti:** [Modul a průchod](../../technika/cgm-vstupni-obrazovky.md); navigace → stav → DAO nebo služba připojení. Statický výklad celého zdroje, bez spuštění widgetu.

<a id="symbol-59387fe45f4c5ed2"></a>

### _SensorHubPageState.build.@onTap:2

Identita SYMBOL-59387fe45f4c5ed2.

```dart
()
```

Otevře /sensor-dexcom a po návratu obnoví stav, pokud hub ještě existuje.

**Účinky, chyby a čas:** Symetrická navigace k Libre, bez změny preference nebo připojení v samotném callbacku.

**Návaznosti:** [Modul a průchod](../../technika/cgm-vstupni-obrazovky.md); navigace → stav → DAO nebo služba připojení. Statický výklad celého zdroje, bez spuštění widgetu.

<a id="symbol-4a66155fa6b3bf72"></a>

### _SensorHubPageState._menuCard

Identita SYMBOL-4a66155fa6b3bf72.

```dart
  static Widget _menuCard(BuildContext context, List<Widget> rows)
```

Složí předané řádky do AppCard a mezi ně vloží dělicí linku.

**Účinky, chyby a čas:** Nevkládá linku před první řádek ani po posledním. Bez datové logiky; zdrojově ověřeno.

**Návaznosti:** [Modul a průchod](../../technika/cgm-vstupni-obrazovky.md); navigace → stav → DAO nebo služba připojení. Statický výklad celého zdroje, bez spuštění widgetu.
