# Průvodce V2: všech 21 definic termínu kontroly

[Technický tok](../../technika/pruvodce-termin-kontroly.md) · [První nastavení](../../uzivatel/prvni-spusteni.md#termin-kontroly-v-pruvodci) · [Navigace](../../technika/pruvodce-navigace.md) · [Připomínky](pripominky-zivotni-cyklus.md) · [Místní nastavení](mistni-nastaveni.md) · [Profilový klient](profil-klient-a-stav.md)

Celý vlastní soubor `mobile/lib/presentation/pages/wizard/v2/steps/appointment_step.dart` o 180 řádcích byl doslovně přečten 5. listopadu 2026. Má 21 existujících identit: tři třídy, dva explicitní konstruktory, dva gettery, devět metod a pět callbacků. Dvě datová pole jsou součástí karty State; implicitní konstruktor State nemá novou identitu. Neproběhl nový analyzér, parser ani běh aplikace.

Zobrazené datum, místní zápis, serverový profil a doručená připomínka jsou různé výsledky. Datum není rezervací v ordinaci. Všech 31 příkladů jsou očekávání `NOT_EXECUTED`, nikoli provedené testy nebo osobní doporučení.

## Pole a závislosti

| Vlastník a typ | Počáteční stav / význam |
|---|---|
| `_AppointmentStepBodyState._appt`, `DateTime?` | Výchozí `null`; poslední datum držené v UI. |
| `_AppointmentStepBodyState._loading`, `bool` | Výchozí `true`; první načítání, nikoli save. |
| `UserSettingsService` | DI singleton; mirror epochového termínu. `null` maže klíč. |
| `ProfileRepository` | DI singleton nad klientem GET/PUT `/api/v1/profile`. |
| `AppointmentReminderService` | Krok vytvoří instanci; služba znovu čte sdílený mirror. |

Zděděné `showFor` je `true`, `optional` je `true`, vlastní gate není. Navigaci vlastní shell. Krok nemá vlastní `WizardCubit`, stream, timer, automatický retry ani obnovu při resume. Načtení začíná při init State.

## Rozcestník

- [`AppointmentStep`](#symbol-37f7f01b3a94d65b)
- [`AppointmentStep.new`](#symbol-5cc1b104f2b3ee4b)
- [`AppointmentStep.id`](#symbol-7fc1d8f9e55d951c)
- [`AppointmentStep.optional`](#symbol-6969fac240f24d1d)
- [`AppointmentStep.title`](#symbol-f24b0dd97ca95117)
- [`AppointmentStep.build`](#symbol-42f8cbfb6e6e2b78)
- [`_AppointmentStepBody`](#symbol-5834584a627bb913)
- [`_AppointmentStepBody.new`](#symbol-8f3b0b2279618152)
- [`_AppointmentStepBody.createState`](#symbol-23c37934ea61e60e)
- [`_AppointmentStepBodyState`](#symbol-2781063facacabc0)
- [`_AppointmentStepBodyState.initState`](#symbol-5b3428fd5898b2a0)
- [`_AppointmentStepBodyState._load`](#symbol-f11f56805cc9f41d)
- [`_AppointmentStepBodyState._load.@setState:1`](#symbol-15a7f164b3071224)
- [`_AppointmentStepBodyState._load.@setState:2`](#symbol-c0b7b120325a8565)
- [`_AppointmentStepBodyState._save`](#symbol-a09a0d4009e74271)
- [`_AppointmentStepBodyState._save.@setState:1`](#symbol-7343aaeadeba8016)
- [`_AppointmentStepBodyState._save.@catchError:1`](#symbol-a3b6d9cfc9c9810f)
- [`_AppointmentStepBodyState._pick`](#symbol-96b635c2d10f687d)
- [`_AppointmentStepBodyState._fmt`](#symbol-83e2b425f9c25d61)
- [`_AppointmentStepBodyState.build`](#symbol-857a5e32dcfb35aa)
- [`_AppointmentStepBodyState.build.@onPressed:1`](#symbol-60003d7550bf82b6)

<a id="symbol-37f7f01b3a94d65b"></a>

## `AppointmentStep`

**Smlouva:** `class AppointmentStep extends WizardStep`

**Parametry a typy:** Konstruktor nemá parametry. Třída dědí kontrakt WizardStep.

**Účel:** Popisuje nepovinný krok termínu kontroly a odděluje jeho navigační identitu od datového State.

**Rozhodování:** Vlastní explicitní konstruktor, gettery id/optional, lokalizovaný title a továrnu těla build. showFor nepřepisuje; zděděná implementace vrací true.

**Výstup:** Popis kroku, nikoli uložený termín nebo dokončení průvodce.

**Účinky:** Sama nečte úložiště ani server a nedrží datum.

**Chyby a chybějící data:** Dostupnost těla nezaručuje přítomnost služeb a lokalizací pro další metody.

**Čas, souběh a životnost:** Konstantní objekt není singleton datového stavu; jeho tělo vytváří vlastní StatefulWidget.

**Skuteční volající:** buildWizardV2Steps jej vkládá po SuppliesStep a před WearablesStep; showFor filtr je samostatný.

**Neprovedený příklad `APPT-01`:** V2 registr obsahuje AppointmentStep: krok má ID appointment, ale samotné vložení neuloží žádnou kontrolu.

Doslovný aktuální výřez (u třídy pouze začátek, členové mají vlastní karty):

```dart
class AppointmentStep extends WizardStep {
  const AppointmentStep();

  @override
```

<a id="symbol-5cc1b104f2b3ee4b"></a>

## `AppointmentStep.new`

**Smlouva:** `const AppointmentStep();`

**Parametry a typy:** Žádné argumenty.

**Účel:** Vytvoří neměnný popis kroku bez vlastní konfigurace.

**Rozhodování:** Použije výchozí superkonstruktor WizardStep; neprovádí asynchronní práci.

**Výstup:** Instance AppointmentStep.

**Účinky:** Bez místního nebo serverového zápisu.

**Chyby a chybějící data:** Nevynucuje DI, datum ani oprávnění; ty se řeší později.

**Čas, souběh a životnost:** Konstantní konstrukce nesdílí _appt mezi různými State objekty.

**Skuteční volající:** buildWizardV2Steps používá const AppointmentStep().

**Neprovedený příklad `APPT-02`:** Dvě použití const AppointmentStep neznamenají dvě uložené návštěvy lékaře ani dva plány oznámení.

Doslovný aktuální výřez (u třídy pouze začátek, členové mají vlastní karty):

```dart
  const AppointmentStep();
```

<a id="symbol-7fc1d8f9e55d951c"></a>

## `AppointmentStep.id`

**Smlouva:** `String get id => 'appointment';`

**Parametry a typy:** Žádné argumenty.

**Účel:** Poskytne stabilní navigační identitu kroku.

**Rozhodování:** Vrátí doslovné appointment; nečte datum ani stav služeb.

**Výstup:** String appointment.

**Účinky:** Bez vedlejších účinků.

**Chyby a chybějící data:** Není validací dokončení formuláře.

**Čas, souběh a životnost:** Hodnota je stálá při všech přestavbách.

**Skuteční volající:** WizardController a navigační registr pracují s ID pro pozici/progres.

**Neprovedený příklad `APPT-03`:** Uložená navigační pozice appointment může obnovit krok, i když termín nebyl vyplněn.

Doslovný aktuální výřez (u třídy pouze začátek, členové mají vlastní karty):

```dart
  @override
  String get id => 'appointment';
```

<a id="symbol-6969fac240f24d1d"></a>

## `AppointmentStep.optional`

**Smlouva:** `bool get optional => true;`

**Parametry a typy:** Žádné argumenty.

**Účel:** Označí krok jako nepovinný pro navigační rámec.

**Rozhodování:** Vrací true bez ohledu na _appt. Modul sám neregistruje bránu požadující datum.

**Výstup:** Bool true; nikoli serverový výsledek.

**Účinky:** Bez ukládání.

**Chyby a chybějící data:** Nepřítomný termín není tímto getterem chybou.

**Čas, souběh a životnost:** Getter nečeká na _load ani _save.

**Skuteční volající:** Shell používá optional hranici a své vlastní navigační akce.

**Neprovedený příklad `APPT-04`:** Prázdný termín neblokuje pokračování jen kvůli tomuto kroku; dokončení stále vlastní shell.

Doslovný aktuální výřez (u třídy pouze začátek, členové mají vlastní karty):

```dart
  /// Nepovinný — termín u lékaře s během aplikace nesouvisí.
  @override
  bool get optional => true;
```

<a id="symbol-f24b0dd97ca95117"></a>

## `AppointmentStep.title`

**Smlouva:** `String title(BuildContext context)`

**Parametry a typy:** BuildContext context pro AppLocalizations.of(context).

**Účel:** Vybere lokalizovaný nadpis kroku.

**Rozhodování:** Vyžádá AppLocalizations a operátorem ! předpokládá nenull výsledek; vrátí wizardV2ApptTitle.

**Výstup:** String, například Kontrola u lékaře.

**Účinky:** Pouze čtení lokalizačního kontextu.

**Chyby a chybějící data:** Chybějící lokalizace není ošetřena fallbackem v metodě.

**Čas, souběh a životnost:** Synchronní čtení při sestavení názvu; neprovádí I/O.

**Skuteční volající:** Navigační shell potřebuje název WizardStep.

**Neprovedený příklad `APPT-05`:** V českém lokalizovaném kontextu je nadpis Kontrola u lékaře; není to oznámení o skutečné rezervaci.

Doslovný aktuální výřez (u třídy pouze začátek, členové mají vlastní karty):

```dart
  @override
  String title(BuildContext context) =>
      AppLocalizations.of(context)!.wizardV2ApptTitle;
```

<a id="symbol-42f8cbfb6e6e2b78"></a>

## `AppointmentStep.build`

**Smlouva:** `Widget build(BuildContext context)`

**Parametry a typy:** BuildContext context je přijat, v těle se nepoužije.

**Účel:** Vrátí vlastní stavové tělo kroku.

**Rozhodování:** Vytvoří const _AppointmentStepBody bez předání data nebo cubitu.

**Výstup:** Widget _AppointmentStepBody.

**Účinky:** Samotná metoda neukládá; načtení zahájí lifecycle nového State.

**Chyby a chybějící data:** Metoda neověřuje dostupnost UserSettingsService ani ProfileRepository.

**Čas, souběh a životnost:** Data patří životnosti těla, nikoli parametru context.

**Skuteční volající:** PageView/renderování zvoleného WizardStep v shellu.

**Neprovedený příklad `APPT-06`:** Zavolání build ještě nedokládá úspěšné načtení uloženého termínu.

Doslovný aktuální výřez (u třídy pouze začátek, členové mají vlastní karty):

```dart
  @override
  Widget build(BuildContext context) => const _AppointmentStepBody();
```

<a id="symbol-5834584a627bb913"></a>

## `_AppointmentStepBody`

**Smlouva:** `class _AppointmentStepBody extends StatefulWidget`

**Parametry a typy:** Žádná vlastní pole nebo argumenty konstruktoru.

**Účel:** Drží identitu stavového těla; data deleguje do _AppointmentStepBodyState.

**Rozhodování:** Má konstantní konstruktor a createState. Nenabízí vstupní datum ani callback úspěchu.

**Výstup:** StatefulWidget s novým State při jeho skutečném vytvoření.

**Účinky:** Sama bez I/O.

**Chyby a chybějící data:** Bez validace služeb a formuláře.

**Čas, souběh a životnost:** Přestavba widgetu a nové vytvoření State nejsou totéž; Flutter určuje zachování State.

**Skuteční volající:** AppointmentStep.build.

**Neprovedený příklad `APPT-07`:** Opakovaný build stejného připojeného těla sám nevyvolá nové _load; načtení zahajuje initState.

Doslovný aktuální výřez (u třídy pouze začátek, členové mají vlastní karty):

```dart
class _AppointmentStepBody extends StatefulWidget {
  const _AppointmentStepBody();

  @override
```

<a id="symbol-8f3b0b2279618152"></a>

## `_AppointmentStepBody.new`

**Smlouva:** `const _AppointmentStepBody();`

**Parametry a typy:** Žádné argumenty, v této deklaraci ani explicitní key.

**Účel:** Vytvoří widget těla bez parametrizace termínu.

**Rozhodování:** Použije zděděnou konstrukci StatefulWidget.

**Výstup:** Instance _AppointmentStepBody.

**Účinky:** Bez čtení úložiště nebo volání sítě.

**Chyby a chybějící data:** Nevynucuje platný termín.

**Čas, souběh a životnost:** Konstantní widget nemění interní datum existujícího State.

**Skuteční volající:** AppointmentStep.build.

**Neprovedený příklad `APPT-08`:** Vytvoření widgetu ponechá teprve následnému State výchozí loading=true a datum null.

Doslovný aktuální výřez (u třídy pouze začátek, členové mají vlastní karty):

```dart
  const _AppointmentStepBody();
```

<a id="symbol-23c37934ea61e60e"></a>

## `_AppointmentStepBody.createState`

**Smlouva:** `State<_AppointmentStepBody> createState()`

**Parametry a typy:** Žádné argumenty.

**Účel:** Vytvoří stav formuláře termínu.

**Rozhodování:** Vrátí _AppointmentStepBodyState(). Konstruktor State je implicitní, není novou samostatně inventarizovanou jednotkou.

**Výstup:** `State<_AppointmentStepBody>`.

**Účinky:** Vytvoření instancí paměťových polí; I/O začíná v initState.

**Chyby a chybějící data:** Není zde catch ani kontrola DI.

**Čas, souběh a životnost:** Každý nově vytvořený State začíná vlastním _appt=null a _loading=true.

**Skuteční volající:** Lifecycle StatefulWidget.

**Neprovedený příklad `APPT-09`:** Nové tělo začíná čekajícím načítáním; nepřebírá automaticky datum z předchozího State.

Doslovný aktuální výřez (u třídy pouze začátek, členové mají vlastní karty):

```dart
  @override
  State<_AppointmentStepBody> createState() => _AppointmentStepBodyState();
```

<a id="symbol-2781063facacabc0"></a>

## `_AppointmentStepBodyState`

**Smlouva:** `class _AppointmentStepBodyState extends State<_AppointmentStepBody>`

**Parametry a typy:** Dvě vlastní pole: DateTime? _appt, implicitně null; bool _loading = true.

**Účel:** Řídí jediný viditelný termín, načtení, volbu, odstranění a zobrazení.

**Rozhodování:** Vlastní initState, _load, _save, _pick, _fmt, build a pět individuálních callbacků. Neobsahuje vlastní dispose, stream, časovač ani didUpdateWidget.

**Výstup:** Paměťový UI stav; nepředstavuje potvrzení serverového profilu.

**Účinky:** Zprostředkuje lokální mirror, přeplánování a profilový GET/PUT.

**Chyby a chybějící data:** Pouze _load má vnější catch. Chyby _save/_pick mohou uniknout; není vlastní chybový text ani rollback.

**Čas, souběh a životnost:** Bez busy latch, account-generation, rušení probíhajících Future a společné transakce. Mounted je kontrolováno v _load před UI zápisem, nikoli ve všech dalších metodách.

**Skuteční volající:** _AppointmentStepBody.createState a lifecycle; jednotlivé akce vlastní build.

**Neprovedený příklad `APPT-10`:** Po změně se karta může hned přepnout na nové datum, zatímco lokální uložení nebo server ještě nejsou hotové.

Doslovný aktuální výřez (u třídy pouze začátek, členové mají vlastní karty):

```dart
class _AppointmentStepBodyState extends State<_AppointmentStepBody> {
  DateTime? _appt;
  bool _loading = true;

```

<a id="symbol-5b3428fd5898b2a0"></a>

## `_AppointmentStepBodyState.initState`

**Smlouva:** `void initState()`

**Parametry a typy:** Žádné argumenty.

**Účel:** Spustí počáteční načtení po základní inicializaci State.

**Rozhodování:** Zavolá super.initState() a _load(); vrácený Future nečeká.

**Výstup:** void; nejde o výsledek _load.

**Účinky:** Zahájí asynchronní čtení, případně serverový fallback.

**Chyby a chybějící data:** Běžné chyby čekaných kroků zpracuje _load; zde vlastní catch není.

**Čas, souběh a životnost:** Zahájení je jednorázové pro vytvoření State. Neexistuje zde opakování při návratu aplikace.

**Skuteční volající:** Flutter lifecycle.

**Neprovedený příklad `APPT-11`:** Po initState se může stále zobrazovat průběhový indikátor; vrácení metody neznamená načtené datum.

Doslovný aktuální výřez (u třídy pouze začátek, členové mají vlastní karty):

```dart
  @override
  void initState() {
    super.initState();
    _load();
  }
```

<a id="symbol-f11f56805cc9f41d"></a>

## `_AppointmentStepBodyState._load`

**Smlouva:** `Future<void> _load()`

**Parametry a typy:** Žádné argumenty; závisí na getIt službách.

**Účel:** Předvyplní termín nejprve z telefonu a pouze při null zkusí server.

**Rozhodování:** Awaituje getNextAppointmentAt. Jen null vede do vnitřního try s GET profilu, nullable castem next_appointment_at na String, neprázdností, tryParse a toLocal. Při platném parse nejdřív přiřadí v, pak awaituje mirror a připomínky. Vnitřní chyba se zaloguje. Při mounted nastaví _appt=v a loading=false; vnější chyba pouze zaloguje a při mounted vypne loading.

**Výstup:** `Future<void>`; žádné bool potvrzení. Neprázdný lokální termín neprověřuje čerstvým GET ani testem budoucnosti.

**Účinky:** Čtení mirroru; podmíněně GET, zápis mirroru a plánování připomínek; debugPrint na chybových cestách.

**Chyby a chybějící data:** Chybný typ raw vyvolá vnitřní chybu. Null/prázdno/neparsovatelné raw prostě nepředvyplní. Selhání po v=parsed může nechat zobrazené datum i bez dokončeného mirroru/připomínek. Vnější chyba nepřidá uživatelskou chybovou zprávu.

**Čas, souběh a životnost:** Nemá vlastní timeout, account-generation ani zrušení GET po unmount. Mounted chrání až koncový setState; dřívější úložné/plánovací účinky mohou pokračovat po opuštění kroku.

**Skuteční volající:** initState; uvnitř dva pojmenované setState callbacky.

**Neprovedený příklad `APPT-12`:** Telefon má datum A a server B: GET se přeskočí a ukáže se A. Při null mirroru a platném serverovém B se nejdřív zkusí doplnění mirroru a připomínek.

Doslovný aktuální výřez (u třídy pouze začátek, členové mají vlastní karty):

```dart
  Future<void> _load() async {
    try {
      var v = await getIt<UserSettingsService>().getNextAppointmentAt();
      // Nový telefon: lokální mirror je prázdný (sync ho neplní), ale termín
      // může existovat na serveru v profilu. Fallback z profilu, ať wizard
      // nezobrazí „nenastaveno", když už termín máš. Naplní i lokální mirror,
      // aby ho viděl i dashboard a připomínky.
      if (v == null) {
        try {
          final profile = await getIt<ProfileRepository>().getProfile();
          final raw = profile?['next_appointment_at'] as String?;
          if (raw != null && raw.isNotEmpty) {
            final parsed = DateTime.tryParse(raw)?.toLocal();
            if (parsed != null) {
              v = parsed;
              await getIt<UserSettingsService>().setNextAppointmentAt(parsed);
              await AppointmentReminderService().checkAndReschedule();
            }
          }
        } catch (e) {
          debugPrint('[WizardTermin] fallback z profilu selhal: $e');
        }
      }
      if (mounted) {
        setState(() {
          _appt = v;
          _loading = false;
        });
      }
    } catch (e) {
      debugPrint('[WizardTermin] prefill selhal: $e');
      if (mounted) setState(() => _loading = false);
    }
  }
```

<a id="symbol-15a7f164b3071224"></a>

## `_AppointmentStepBodyState._load.@setState:1`

**Smlouva:** `() { _appt = v; _loading = false; }`; kontextový typ `void Function()`

**Parametry a typy:** Bez parametrů; kontextový typ void Function(), zachycuje lokální DateTime? v.

**Účel:** Zveřejní výsledek načtení ve State.

**Rozhodování:** V jednom synchronním callbacku nastaví datum i konec loading.

**Výstup:** void; není výsledkem serverového nebo lokálního zápisu.

**Účinky:** Dvě paměťová přiřazení pro následující rebuild.

**Chyby a chybějící data:** Volající před tím zkontroluje mounted. Nenahrazuje kontrolu úspěchu dřívějších kroků.

**Čas, souběh a životnost:** Použije v v okamžiku callbacku; sám nemá revizi ani generační kontrolu.

**Skuteční volající:** Úspěšně doběhnutá vnější cesta _load po případném zachycení vnitřní chyby.

**Neprovedený příklad `APPT-13`:** Vnitřní plánování selhalo po parse: callback může přesto ukázat parsed datum a odstranit spinner.

Doslovný aktuální výřez (u třídy pouze začátek, členové mají vlastní karty):

```dart
        setState(() {
          _appt = v;
          _loading = false;
        });
```

<a id="symbol-c0b7b120325a8565"></a>

## `_AppointmentStepBodyState._load.@setState:2`

**Smlouva:** `() => _loading = false`; kontextový typ `void Function()`

**Parametry a typy:** Bez parametrů; kontextový typ void Function(). Výsledek přiřazení není samostatným API výsledkem.

**Účel:** Odblokuje UI po zachycené vnější chybě načtení.

**Rozhodování:** Změní jen _loading na false, nedosazuje _appt ani náhradní datum.

**Výstup:** void v kontextu setState.

**Účinky:** Paměťový příznak načítání.

**Chyby a chybějící data:** Nezobrazí chybovou větu a neprovede retry.

**Čas, souběh a životnost:** Volající má mounted guard; žádná další kontrola identity.

**Skuteční volající:** Vnější catch _load.

**Neprovedený příklad `APPT-14`:** Čtení místního mirroru selže: loading skončí a počáteční null může vypadat stejně jako skutečně nenastavený termín.

Doslovný aktuální výřez (u třídy pouze začátek, členové mají vlastní karty):

```dart
      if (mounted) setState(() => _loading = false);
```

<a id="symbol-a09a0d4009e74271"></a>

## `_AppointmentStepBodyState._save`

**Smlouva:** `Future<void> _save(DateTime? value)`

**Parametry a typy:** DateTime? value; null znamená zrušení termínu.

**Účel:** Promítne volbu do karty, místního mirroru, připomínek a zahájí serverové zrcadlení.

**Rozhodování:** Nejdříve setState _appt=value. Pak najde UserSettingsService, awaituje zápis hodnoty a checkAndReschedule. Teprve potom zavolá updateProfile s next_appointment_at jako UTC ISO nebo null a připojí catchError; tuto serverovou Future neawaituje.

**Výstup:** `Future<void>` dokončuje zdejší čekané kroky a zahájení serverové části; nečeká na potvrzení PUT.

**Účinky:** Optimistické UI, write/delete mirroru, změna plánů oznámení, zahájení PUT /api/v1/profile.

**Chyby a chybějící data:** Při chybě lookupu, lokálního zápisu nebo plánování chybí vlastní catch/rollback a PUT může vůbec nezačít. Serverová Future má jen logovací handler. Absence odpovědi neprokazuje neprovedený commit.

**Čas, souběh a životnost:** Bez loading/busy zámku a account-generation. Další volba či zrušení se mohou překrýt; pořadí koncových účinků není zajištěné. setState nemá vlastní mounted guard.

**Skuteční volající:** _pick po nenull výběru; build clear callback s null.

**Neprovedený příklad `APPT-15`:** Zrušení termínu hned odstraní datum z karty. Selže-li přeplánování, lokální klíč už může být smazán, ale serverový PUT se ještě nepošle.

Doslovný aktuální výřez (u třídy pouze začátek, členové mají vlastní karty):

```dart
  Future<void> _save(DateTime? value) async {
    setState(() => _appt = value);
    final settings = getIt<UserSettingsService>();
    await settings.setNextAppointmentAt(value);
    await AppointmentReminderService().checkAndReschedule();
    // Server mirror (fire-and-forget jako completeWizard u cílů).
    getIt<ProfileRepository>().updateProfile({
      'next_appointment_at': value?.toUtc().toIso8601String(),
    }).catchError((Object e) {
      debugPrint('[WizardTermin] sync termínu selhal: $e');
      return <String, dynamic>{};
    });
  }
```

<a id="symbol-7343aaeadeba8016"></a>

## `_AppointmentStepBodyState._save.@setState:1`

**Smlouva:** `() => _appt = value`; kontextový typ `void Function()`

**Parametry a typy:** Bez parametrů; kontextový typ void Function(), zachycuje DateTime? value.

**Účel:** Okamžitě vykreslí požadovanou změnu termínu.

**Rozhodování:** Přiřadí _appt=value před prvním čekaným uložením.

**Výstup:** void v kontextu setState.

**Účinky:** Mění jen UI datum; _loading nemění.

**Chyby a chybějící data:** Neobsahuje mounted guard ani obnovu původní hodnoty.

**Čas, souběh a životnost:** Další save může datum přepsat dříve, než doběhne první zápis.

**Skuteční volající:** První příkaz _save.

**Neprovedený příklad `APPT-16`:** Save s datem B okamžitě ukáže B, i když následný zápis do telefonu selže.

Doslovný aktuální výřez (u třídy pouze začátek, členové mají vlastní karty):

```dart
    setState(() => _appt = value);
```

<a id="symbol-a3b6d9cfc9c9810f"></a>

## `_AppointmentStepBodyState._save.@catchError:1`

**Smlouva:** `(Object e)`; kontextový typ `Map<String, dynamic> Function(Object e)`

**Parametry a typy:** Object e; jeden parametr. Vrací `Map<String, dynamic>` pro chybovou větev `Future<Map<String, dynamic>>`.

**Účel:** Pohltí chybu serverové Future do diagnostiky bez změny UI.

**Rozhodování:** Vypíše text s chybou a vrátí prázdnou mapu. Žádný navazující kód v kroku tuto mapu nečte.

**Výstup:** Prázdná mapa jako náhradní výsledek zachycené Future, nikoli potvrzený profil.

**Účinky:** debugPrint; nepřidává retry, frontu ani nové datum.

**Chyby a chybějící data:** Nechrání synchronní chybu DI lookupu před vznikem řetězené Future a nevrací místní zápis zpět.

**Čas, souběh a životnost:** Proběhne nezávisle po tom, co _save už mohlo skončit nebo widget zaniknout; sám nepoužívá setState.

**Skuteční volající:** Chybová větev updateProfile(...).catchError v _save.

**Neprovedený příklad `APPT-17`:** PUT vrátí chybu: karta může dál ukazovat datum B, log obsahuje chybu a nikde se neukáže stav synchronizace.

Doslovný aktuální výřez (u třídy pouze začátek, členové mají vlastní karty):

```dart
    }).catchError((Object e) {
      debugPrint('[WizardTermin] sync termínu selhal: $e');
      return <String, dynamic>{};
    });
```

<a id="symbol-96b635c2d10f687d"></a>

## `_AppointmentStepBodyState._pick`

**Smlouva:** `Future<void> _pick()`

**Parametry a typy:** Žádné argumenty; bere aktuální _appt, DateTime.now a context.

**Účel:** Otevře výběr kalendářního data a předá nenull výsledek uložení.

**Rozhodování:** Zachytí now; lastDate=now+Duration(days:365*3). Initial je _appt jen pokud je po now, jinak now+90dnů; hodnotu nad lastDate omezí na lastDate. Awaituje showDatePicker s firstDate=now. Null návrat nic neukládá, nenull awaituje _save.

**Výstup:** `Future<void>`; nevrací vybrané datum volajícímu.

**Účinky:** Dialog a případně všechny účinky _save. Neotevírá samostatný time picker.

**Chyby a chybějící data:** Nemá vlastní catch ani mounted guard po dialogu. Přesná dolní/vrchní pravidla frameworku nejsou novým vykonaným testem.

**Čas, souběh a životnost:** Pevný Duration 1095 dnů není konstrukce stejného kalendářního dne za tři roky; lokální DST může ovlivnit hodinu. Bez zámku proti jiným save.

**Skuteční volající:** onPressed tlačítka Vybrat/Změnit v build.

**Neprovedený příklad `APPT-18`:** Existující budoucí termín za horní hranicí použije initial=lastDate; zrušení dialogu nezmění datum ani plány.

Doslovný aktuální výřez (u třídy pouze začátek, členové mají vlastní karty):

```dart
  Future<void> _pick() async {
    final now = DateTime.now();
    final lastDate = now.add(const Duration(days: 365 * 3));
    var initial = (_appt != null && _appt!.isAfter(now))
        ? _appt!
        : now.add(const Duration(days: 90));
    if (initial.isAfter(lastDate)) initial = lastDate;
    final picked = await showDatePicker(
      context: context,
      initialDate: initial,
      firstDate: now,
      lastDate: lastDate,
    );
    if (picked != null) await _save(picked);
  }
```

<a id="ui-97b9dce13e21303f"></a>
**Otevření dialogu `UI-97b9dce13e21303f`** (`showDatePicker`, `appointment_step.dart:108`, vlastník `_AppointmentStepBodyState._pick`): Kalendář termínu kontroly v průvodci (`showDatePicker`) od nynějška do tří let (365 × 3 dní). Výchozí je uložený budoucí termín, jinak za 90 dní, nejvýš horní mez. Vybraný den se uloží přes `_save`, včetně synchronizace na server; zrušení nic nemění.

<a id="symbol-83e2b425f9c25d61"></a>

## `_AppointmentStepBodyState._fmt`

**Smlouva:** `String _fmt(DateTime d) => '${d.day}. ${d.month}. ${d.year}';`

**Parametry a typy:** DateTime d, nenull.

**Účel:** Připraví pevný číselný text dne, měsíce a roku.

**Rozhodování:** Interpoluje tři DateTime komponenty v pořadí den.měsíc.rok s mezerami. Nevolá toLocal ani lokalizační formatter.

**Výstup:** String bez času a bez nulového doplnění.

**Účinky:** Bez I/O a změny argumentu.

**Chyby a chybějící data:** Neověřuje budoucnost ani původ data.

**Čas, souběh a životnost:** Synchronní a bez stavu. Komponenty odpovídají právě předanému DateTime.

**Skuteční volající:** build při nenull appt.

**Neprovedený příklad `APPT-19`:** DateTime s komponentami 5.11.2026 se zobrazí 5. 11. 2026 i v anglickém UI; čas není vidět.

Doslovný aktuální výřez (u třídy pouze začátek, členové mají vlastní karty):

```dart
  String _fmt(DateTime d) => '${d.day}. ${d.month}. ${d.year}';
```

<a id="symbol-857a5e32dcfb35aa"></a>

## `_AppointmentStepBodyState.build`

**Smlouva:** `Widget build(BuildContext context)`

**Parametry a typy:** BuildContext context; čte AppLocalizations, Theme, _appt a _loading.

**Účel:** Skládá nadpis, vysvětlení, loading nebo kartu data a dvě akce.

**Rozhodování:** Vždy ukáže nadpis a how-kartu. Při loading jen indikátor místo datových ovladačů. Jinak ukáže Termín nenastaven nebo _fmt, připomínkový podtitulek jen pro nenull. Vybrat/Změnit odkazuje na _pick; clear je přítomný jen při nenull a volá _save(null).

**Výstup:** Widget Column. Podtitulek slibující připomenutí není sonda fronty, oprávnění ani doručení.

**Účinky:** Samo sestavení nespouští nové čtení, ukládání nebo HTTP; účinky spouštějí callbacky.

**Chyby a chybějící data:** AppLocalizations.of(context)! předpokládá lokalizace. Nenabízí explicitní error/saving/retry UI.

**Čas, souběh a životnost:** Tlačítka se při save nezamykají, protože _loading se save nemění. Rebuild neprovádí automatické _load.

**Skuteční volající:** Flutter framework; datové změny přes setState.

**Neprovedený příklad `APPT-20`:** _loading=false a _appt=null ukáže Termín nenastaven a Vybrat termín, bez mazacího tlačítka; příčina null nemusí být úspěšně ověřené prázdno.

Doslovný aktuální výřez (u třídy pouze začátek, členové mají vlastní karty):

```dart
  @override
  Widget build(BuildContext context) {
    final l10n = AppLocalizations.of(context)!;
    final textTheme = Theme.of(context).textTheme;
    final appt = _appt;
    return Column(
      crossAxisAlignment: CrossAxisAlignment.stretch,
      children: [
        const SizedBox(height: 8),
        Text(
          l10n.wizardV2ApptTitle,
          style: textTheme.headlineSmall,
          textAlign: TextAlign.center,
        ),
        const SizedBox(height: 16),
        WizardHowItWorksCard(text: l10n.wizardV2ApptHow),
        const SizedBox(height: 20),
        if (_loading)
          const Center(
            child: Padding(
              padding: EdgeInsets.all(16),
              child: CircularProgressIndicator(),
            ),
          )
        else ...[
          Card(
            child: ListTile(
              leading: const Icon(Icons.event_available),
              title: Text(appt == null ? l10n.wizardV2ApptNone : _fmt(appt)),
              subtitle:
                  appt == null ? null : Text(l10n.wizardV2ApptReminders),
            ),
          ),
          const SizedBox(height: 12),
          Row(
            children: [
              Expanded(
                child: FilledButton.tonalIcon(
                  onPressed: _pick,
                  icon: const Icon(Icons.edit_calendar),
                  label: Text(
                    appt == null
                        ? l10n.wizardV2ApptPick
                        : l10n.wizardV2ApptChange,
                  ),
                ),
              ),
              if (appt != null) ...[
                const SizedBox(width: 8),
                IconButton(
                  onPressed: () => _save(null),
                  icon: const Icon(Icons.clear),
                  tooltip: l10n.wizardV2ApptClear,
                ),
              ],
            ],
          ),
        ],
      ],
    );
  }
```

<a id="symbol-60003d7550bf82b6"></a>

## `_AppointmentStepBodyState.build.@onPressed:1`

**Smlouva:** `() => _save(null)`; kontextový typ `void Function()`

**Parametry a typy:** Bez parametrů; efektivní UI typ void Function(), výraz zahájí `Future<void>` _save(null).

**Účel:** Zruší termín přes stejnou ukládací cestu jako volba data.

**Rozhodování:** Předá null; callback sám neawaituje Future ani neotevírá potvrzovací dialog.

**Výstup:** UI callback neposkytuje potvrzení dokončení serveru.

**Účinky:** Spustí optimistické vymazání data, mirroru, připomínek a případný PUT null.

**Chyby a chybějící data:** Bez vlastního catch; chyba dřívějších await kroků není přeložena na snackbar.

**Čas, souběh a životnost:** Tlačítko je vykreslené při nenull appt, nikoli podle čekajícího serverového požadavku.

**Skuteční volající:** IconButton clear ve větvi build pro nenull appt.

**Neprovedený příklad `APPT-21`:** Stisk Zrušit termín bez další otázky spustí _save(null); chyba serveru může ponechat starý serverový termín pro pozdější fallback.

Doslovný aktuální výřez (u třídy pouze začátek, členové mají vlastní karty):

```dart
                  onPressed: () => _save(null),
```

## Další neprovedené příklady a společné meze

- **`APPT-22`, `NOT_EXECUTED`:** Mirror je null a server vrátí číslo místo řetězce: vnitřní cast selže a log nestačí k odlišení chyby od skutečně nenastaveného termínu.
- **`APPT-23`, `NOT_EXECUTED`:** Po parse serverového B selže místní write: v už je B, takže karta jej může zobrazit i bez dokončeného mirroru.
- **`APPT-24`, `NOT_EXECUTED`:** Serverové B se zapíše do mirroru, ale plánování selže: datum může zůstat místně i na kartě, úplný plán není potvrzený.
- **`APPT-25`, `NOT_EXECUTED`:** State zanikne během GET: závěrečný UI zápis se přeskočí, probíhající mirror a připomínky se tím automaticky neruší.
- **`APPT-26`, `NOT_EXECUTED`:** Volba B změní UI a místní write vyhodí chybu: plánování a PUT nemusí vůbec začít; UI se samo nevrátí.
- **`APPT-27`, `NOT_EXECUTED`:** Zrušení smaže mirror a plánování selže: PUT nezačne, pozdější fallback může převzít starý serverový termín.
- **`APPT-28`, `NOT_EXECUTED`:** Místní write a plánování skončí, PUT selže: handler jen loguje a vrací prázdnou mapu, karta zůstane změněná.
- **`APPT-29`, `NOT_EXECUTED`:** Dvě save po načtení se překryjí: karta sleduje pozdější přiřazení, ale pořadí dalších účinků nemá zdejší záruku.
- **`APPT-30`, `NOT_EXECUTED`:** Picker vrátí null: žádné uložení se nezahájí a staré datum se nemaže. Nejde o stisk Zrušit termín na kartě.
- **`APPT-31`, `NOT_EXECUTED`:** Cleanup obsahuje klíč mirroru, ale State nehlídá generaci účtu kolem již běžícího save. Je to podmíněná mez, ne zaznamenaný incident.

Chybějící odpověď neprokazuje neprovedený serverový commit. Podtitulek o připomenutí nečte oprávnění nebo frontu a nedokládá doručení. Intervaly jsou softwarové nastavení, nikoli frekvence doporučených lékařských kontrol. [Připomínky](../../technika/pripominky-zivotni-cyklus.md#termin-kontroly) a [evidence vydání](../../zmeny/vydani.md) mají vlastní důkazní meze.
