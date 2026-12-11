# Průvodce V2 — pole a callback role profilu a shrnutí

[Profil](pruvodce-profil.md) · [Shrnutí](pruvodce-shrnuti.md) · [Uživatelský průchod](../../uzivatel/profil-a-shrnuti-v-pruvodci.md) · [Technika](../../technika/pruvodce-profil-a-shrnuti.md)

33 deklarovaných polí a 39 samostatných callback rolí doplňují 109 individuálních významů. Pole nejsou novými funkcemi a callback role nepřičítají další definice k již popsaným callbackům. Nullable, required a mutable jsou odlišné vlastnosti: například required `onFix` se musí předat, ale smí být null.

## Deklarovaná pole

<a id="pole-1"></a>

### `_ProfileStepBodyState._prefIsfChoice`

```dart
static const String _prefIsfChoice = 'wizard_profile_isf_choice';
```

**Typ:** `static const String`. **Počáteční hodnota:** `wizard_profile_isf_choice`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

Místní String enum name, ne číslo ISF; bez account namespace a bez potvrzení serveru.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, deklarace na řádku 189. SHA-256 `6230825d5343c94d6af19860960c57d1b0f64f7eb1539807e3b482e56580e892`.

<a id="pole-2"></a>

### `_ProfileStepBodyState._prefIcrChoice`

```dart
static const String _prefIcrChoice = 'wizard_profile_icr_choice';
```

**Typ:** `static const String`. **Počáteční hodnota:** `wizard_profile_icr_choice`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

Místní String enum name pro ICR; neprokazuje uloženou hodnotu ani volbu současného účtu.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, deklarace na řádku 190. SHA-256 `6230825d5343c94d6af19860960c57d1b0f64f7eb1539807e3b482e56580e892`.

<a id="pole-3"></a>

### `_ProfileStepBodyState._prefIcrAck`

```dart
static const String _prefIcrAck = 'wizard_profile_icr_ack';
```

**Typ:** `static const String`. **Počáteční hodnota:** `wizard_profile_icr_ack`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

Místní bool vědomého potvrzení; neukládá se na server a není diagnostický právní souhlas.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, deklarace na řádku 197. SHA-256 `6230825d5343c94d6af19860960c57d1b0f64f7eb1539807e3b482e56580e892`.

<a id="pole-4"></a>

### `_ProfileStepBodyState._firstName`

```dart
final TextEditingController _firstName = TextEditingController();
```

**Typ:** `final TextEditingController`. **Počáteční hodnota:** `TextEditingController()`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

Jméno trim; prázdné se vynechá, takže nevyčistí server.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, deklarace na řádku 199. SHA-256 `6230825d5343c94d6af19860960c57d1b0f64f7eb1539807e3b482e56580e892`.

<a id="pole-5"></a>

### `_ProfileStepBodyState._lastName`

```dart
final TextEditingController _lastName = TextEditingController();
```

**Typ:** `final TextEditingController`. **Počáteční hodnota:** `TextEditingController()`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

Příjmení trim; prázdné se vynechá, server max. 100 znaků.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, deklarace na řádku 200. SHA-256 `6230825d5343c94d6af19860960c57d1b0f64f7eb1539807e3b482e56580e892`.

<a id="pole-6"></a>

### `_ProfileStepBodyState._weight`

```dart
final TextEditingController _weight = TextEditingController();
```

**Typ:** `final TextEditingController`. **Počáteční hodnota:** `TextEditingController()`. **Jednotka:** kg

Text váhy; parse v pending bez finite/range, server 20..300.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, deklarace na řádku 201. SHA-256 `6230825d5343c94d6af19860960c57d1b0f64f7eb1539807e3b482e56580e892`.

<a id="pole-7"></a>

### `_ProfileStepBodyState._height`

```dart
final TextEditingController _height = TextEditingController();
```

**Typ:** `final TextEditingController`. **Počáteční hodnota:** `TextEditingController()`. **Jednotka:** cm

Text výšky; parse v pending bez finite/range, server 50..250.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, deklarace na řádku 202. SHA-256 `6230825d5343c94d6af19860960c57d1b0f64f7eb1539807e3b482e56580e892`.

<a id="pole-8"></a>

### `_ProfileStepBodyState._isf`

```dart
final TextEditingController _isf = TextEditingController();
```

**Typ:** `final TextEditingController`. **Počáteční hodnota:** `TextEditingController()`. **Jednotka:** mmol/L/U

Ruční hodnota bez vazby na zvolenou mg/dL jednotku; prefill fixed1, server 0.5..10.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, deklarace na řádku 203. SHA-256 `6230825d5343c94d6af19860960c57d1b0f64f7eb1539807e3b482e56580e892`.

<a id="pole-9"></a>

### `_ProfileStepBodyState._icr`

```dart
final TextEditingController _icr = TextEditingController();
```

**Typ:** `final TextEditingController`. **Počáteční hodnota:** `TextEditingController()`. **Jednotka:** g sacharidů/U

Ruční kladný finite text, lokální gate nemá horní mez; server 0.1..50, prefill fixed1.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, deklarace na řádku 204. SHA-256 `6230825d5343c94d6af19860960c57d1b0f64f7eb1539807e3b482e56580e892`.

<a id="pole-10"></a>

### `_ProfileStepBodyState._onsetDate`

```dart
DateTime? _onsetDate;
```

**Typ:** `DateTime?`. **Počáteční hodnota:** `null`. **Jednotka:** kalendářní datum

Picker1950..dnes; payload date ISO, server striktně před dneškem. Bez mazacího UI.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, deklarace na řádku 205. SHA-256 `6230825d5343c94d6af19860960c57d1b0f64f7eb1539807e3b482e56580e892`.

<a id="pole-11"></a>

### `_ProfileStepBodyState._isfChoice`

```dart
_ValueChoice _isfChoice = _ValueChoice.undecided;
```

**Typ:** `_ValueChoice`. **Počáteční hodnota:** `undecided`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

Místní rozhodnutí; serverová hodnota může přepnout fromDoctor, notNow může vymazat ruční serverový parametr.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, deklarace na řádku 206. SHA-256 `6230825d5343c94d6af19860960c57d1b0f64f7eb1539807e3b482e56580e892`.

<a id="pole-12"></a>

### `_ProfileStepBodyState._icrChoice`

```dart
_ValueChoice _icrChoice = _ValueChoice.undecided;
```

**Typ:** `_ValueChoice`. **Počáteční hodnota:** `undecided`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

Místní rozhodnutí; serverová hodnota může přepnout fromDoctor, notNow může vymazat ruční serverový parametr.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, deklarace na řádku 207. SHA-256 `6230825d5343c94d6af19860960c57d1b0f64f7eb1539807e3b482e56580e892`.

<a id="pole-13"></a>

### `_ProfileStepBodyState._icrAck`

```dart
bool _icrAck = false;
```

**Typ:** `bool`. **Počáteční hodnota:** `false`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

Živé potvrzení pro ICR gate; přepnutí hodnoty choice jej samo nečistí.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, deklarace na řádku 210. SHA-256 `6230825d5343c94d6af19860960c57d1b0f64f7eb1539807e3b482e56580e892`.

<a id="pole-14"></a>

### `_ProfileStepBodyState._dirty`

```dart
bool _dirty = false;
```

**Typ:** `bool`. **Počáteční hodnota:** `false`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

Neodeslané změny; po failed/partial zůstává true. Není trvalá fronta.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, deklarace na řádku 211. SHA-256 `6230825d5343c94d6af19860960c57d1b0f64f7eb1539807e3b482e56580e892`.

<a id="pole-15"></a>

### `_ProfileStepBodyState._brana`

```dart
String? Function()? _brana;
```

**Typ:** `String? Function()?`. **Počáteční hodnota:** `null`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

Přesná callback identita pro registraci a bezpečné odhlášení controller gate.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, deklarace na řádku 215. SHA-256 `6230825d5343c94d6af19860960c57d1b0f64f7eb1539807e3b482e56580e892`.

<a id="pole-16"></a>

### `_ProfileStepBodyState._wizard`

```dart
WizardController? _wizard;
```

**Typ:** `WizardController?`. **Počáteční hodnota:** `null`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

Controller připojený přes WizardScope, není vlastníkem profilových dat.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, deklarace na řádku 216. SHA-256 `6230825d5343c94d6af19860960c57d1b0f64f7eb1539807e3b482e56580e892`.

<a id="pole-17"></a>

### `_ProfileStepBodyState._profileLoaded`

```dart
bool _profileLoaded = false;
```

**Typ:** `bool`. **Počáteční hodnota:** `false`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

Ochrana clinical payloadu; úspěšný null profil je known. Flag se nastavuje před casty/merge.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, deklarace na řádku 226. SHA-256 `6230825d5343c94d6af19860960c57d1b0f64f7eb1539807e3b482e56580e892`.

<a id="pole-18"></a>

### `_ProfileStepBodyState._debounce`

```dart
Timer? _debounce;
```

**Typ:** `Timer?`. **Počáteční hodnota:** `null`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

Časovač 1200ms; ruší se při touch/persist/dispose, nikoli již běžící PUT.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, deklarace na řádku 227. SHA-256 `6230825d5343c94d6af19860960c57d1b0f64f7eb1539807e3b482e56580e892`.

<a id="pole-19"></a>

### `_ProfileStepBodyState._saveState`

```dart
_SaveState _saveState = _SaveState.idle;
```

**Typ:** `_SaveState`. **Počáteční hodnota:** `idle`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

UI stav zápisu; touch jej sám nenuluje, dispose výsledek nezobrazuje.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, deklarace na řádku 228. SHA-256 `6230825d5343c94d6af19860960c57d1b0f64f7eb1539807e3b482e56580e892`.

<a id="pole-20"></a>

### `_ProfileStepBodyState._rev`

```dart
int _rev = 0;
```

**Typ:** `int`. **Počáteční hodnota:** `0`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

Revize editace zvýšená touch; chrání dokončení běžného persist proti starší revizi.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, deklarace na řádku 235. SHA-256 `6230825d5343c94d6af19860960c57d1b0f64f7eb1539807e3b482e56580e892`.

<a id="pole-21"></a>

### `_ProfileStepBodyState._inFlight`

```dart
bool _inFlight = false;
```

**Typ:** `bool`. **Počáteční hodnota:** `false`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

Latch pouze _persist; přímý dispose PUT a jiné State instance jej obcházejí.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, deklarace na řádku 239. SHA-256 `6230825d5343c94d6af19860960c57d1b0f64f7eb1539807e3b482e56580e892`.

<a id="pole-22"></a>

### `_ProfileStepBodyState._debounceDelay`

```dart
static const Duration _debounceDelay = Duration(milliseconds: 1200);
```

**Typ:** `static const Duration`. **Počáteční hodnota:** `1200ms`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

Doba klidu po editaci, nikoli garantovaná doba doručení nebo offline uchování.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, deklarace na řádku 244. SHA-256 `6230825d5343c94d6af19860960c57d1b0f64f7eb1539807e3b482e56580e892`.

<a id="pole-23"></a>

### `SummaryStep.statusLoader`

```dart
final WizardSetupStatusLoader? statusLoader;
```

**Typ:** `final WizardSetupStatusLoader?`. **Počáteční hodnota:** `null`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

Null zvolí produkční loadWizardSetupStatus; vložený callback jen testová či konfigurační náhrada.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, deklarace na řádku 49. SHA-256 `623dc1b71c1202b5076747346b561726a88d67033a73f69e1ff49edce513a4c9`.

<a id="pole-24"></a>

### `_SummaryChecklist.sensorType`

```dart
final String sensorType;
```

**Typ:** `final String`. **Počáteční hodnota:** `required`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

Zvolený zdroj, nikoli aktuální měření.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, deklarace na řádku 144. SHA-256 `623dc1b71c1202b5076747346b561726a88d67033a73f69e1ff49edce513a4c9`.

<a id="pole-25"></a>

### `_SummaryChecklist.loader`

```dart
final WizardSetupStatusLoader loader;
```

**Typ:** `final WizardSetupStatusLoader`. **Počáteční hodnota:** `required`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

Asynchronní status, bez vlastního timeoutu nebo rušení v checklistu.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, deklarace na řádku 145. SHA-256 `623dc1b71c1202b5076747346b561726a88d67033a73f69e1ff49edce513a4c9`.

<a id="pole-26"></a>

### `_SummaryChecklistState._status`

```dart
WizardSetupStatus? _status;
```

**Typ:** `WizardSetupStatus?`. **Počáteční hodnota:** `null`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

Poslední úspěšný status; chyba zachová null spinner nebo starý status. Bez timestamp/generation.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, deklarace na řádku 152. SHA-256 `623dc1b71c1202b5076747346b561726a88d67033a73f69e1ff49edce513a4c9`.

<a id="pole-27"></a>

### `_ChecklistRow.ok`

```dart
final bool? ok;
```

**Typ:** `final bool?`. **Počáteční hodnota:** `required nullable`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

True/check, false/warning, null/help; neobsahuje datum ověření.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, deklarace na řádku 296. SHA-256 `623dc1b71c1202b5076747346b561726a88d67033a73f69e1ff49edce513a4c9`.

<a id="pole-28"></a>

### `_ChecklistRow.text`

```dart
final String text;
```

**Typ:** `final String`. **Počáteční hodnota:** `required`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

Zobrazený popisek od rodiče; není samostatná kontrola faktické správnosti.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, deklarace na řádku 297. SHA-256 `623dc1b71c1202b5076747346b561726a88d67033a73f69e1ff49edce513a4c9`.

<a id="pole-29"></a>

### `_ChecklistRow.fixLabel`

```dart
final String fixLabel;
```

**Typ:** `final String`. **Počáteční hodnota:** `required`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

Lokalizované Dodělat pro tlačítko.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, deklarace na řádku 298. SHA-256 `623dc1b71c1202b5076747346b561726a88d67033a73f69e1ff49edce513a4c9`.

<a id="pole-30"></a>

### `_ChecklistRow.onFix`

```dart
final VoidCallback? onFix;
```

**Typ:** `final VoidCallback?`. **Počáteční hodnota:** `required nullable`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

Null skryje tlačítko; existenci cílového kroku zde nekontroluje.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, deklarace na řádku 299. SHA-256 `623dc1b71c1202b5076747346b561726a88d67033a73f69e1ff49edce513a4c9`.

<a id="pole-31"></a>

### `_DiagnosticsOptInCardState._purpose`

```dart
static const String _purpose = 'analytics_diagnostics';
```

**Typ:** `static const String`. **Počáteční hodnota:** `analytics_diagnostics`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

Jediný měněný účel; není crash_reports, model_training ani darování dat.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, deklarace na řádku 372. SHA-256 `623dc1b71c1202b5076747346b561726a88d67033a73f69e1ff49edce513a4c9`.

<a id="pole-32"></a>

### `_DiagnosticsOptInCardState._granted`

```dart
bool _granted = false; // opt-in: výchozí = vypnuto
```

**Typ:** `bool`. **Počáteční hodnota:** `false`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

Optimistické UI a best-effort počáteční load; defaultfalse není serverový revoke.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, deklarace na řádku 374. SHA-256 `623dc1b71c1202b5076747346b561726a88d67033a73f69e1ff49edce513a4c9`.

<a id="pole-33"></a>

### `_DiagnosticsOptInCardState._busy`

```dart
bool _busy = false;
```

**Typ:** `bool`. **Počáteční hodnota:** `false`. **Jednotka:** Žádná samostatná fyzikální jednotka; případná jednotka hodnot je součástí kontraktu.

Blokuje další toggle; neblokuje init load ani dokončení průvodce.

**Rozsah:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, deklarace na řádku 375. SHA-256 `623dc1b71c1202b5076747346b561726a88d67033a73f69e1ff49edce513a4c9`.

## Callback role

<a id="role-symbol-0404c3427aba4318"></a>

### `profile.edit.debounceElapsed`

[Individuální význam](pruvodce-profil.md#symbol-0404c3427aba4318). Původní jméno: `_ProfileStepBodyState._touch.@Timer:1`.

**Podpis:** `void Function()`. **Vlastník:** `_ProfileStepBodyState._touch`.

**Parametry a zachycení:** Uzavírá tento State; nepřebírá nový text jako parametr.

**Účinek:** Případná síť a save state až v _persist.

**Chyby:** Nemá vlastní catch nebo retry; úspěch timeru není potvrzením uložení.

**Životnost:** Timer se ruší dalším touch, persist a dispose; pokud už běží, Future není jeho zrušením zastavena.

<a id="role-symbol-65942a8c386ebc44"></a>

### `profile.prefill.known`

[Individuální význam](pruvodce-profil.md#symbol-65942a8c386ebc44). Původní jméno: `_ProfileStepBodyState._load.@setState:1`.

**Podpis:** `void Function()`. **Vlastník:** `_ProfileStepBodyState._load`.

**Parametry a zachycení:** Bezparametrová closure, uzavřený State.

**Účinek:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby:** Closure nemá vlastní catch. Flag neznamená dokončení všech následných castů nebo uložení.

**Životnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="role-symbol-663f115a952e92a8"></a>

### `profile.prefill.fields`

[Individuální význam](pruvodce-profil.md#symbol-663f115a952e92a8). Původní jméno: `_ProfileStepBodyState._load.@setState:2`.

**Podpis:** `void Function()`. **Vlastník:** `_ProfileStepBodyState._load`.

**Parametry a zachycení:** Uzavírá nenull data a controllery.

**Účinek:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby:** Closure nemá vlastní catch. Cast může selhat a první prefill nechrání rozpracovaný text/rev.

**Životnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="role-symbol-ef097490e9b7ac05"></a>

### `profile.choices.restored`

[Individuální význam](pruvodce-profil.md#symbol-ef097490e9b7ac05). Původní jméno: `_ProfileStepBodyState._loadRememberedChoices.@setState:1`.

**Podpis:** `void Function()`. **Vlastník:** `_ProfileStepBodyState._loadRememberedChoices`.

**Parametry a zachycení:** Uzavírá přeložené isf/icr enumy a ack bool.

**Účinek:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby:** Closure nemá vlastní catch. Neprokazuje serverový stav ani vlastnictví tohoto rozhodnutí současným účtem.

**Životnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="role-symbol-7146798967bbbbef"></a>

### `profile.icr.ackChanged.state`

[Individuální význam](pruvodce-profil.md#symbol-7146798967bbbbef). Původní jméno: `_ProfileStepBodyState._setIcrAck.@setState:1`.

**Podpis:** `void Function()`. **Vlastník:** `_ProfileStepBodyState._setIcrAck`.

**Parametry a zachycení:** Uzavírá value bool.

**Účinek:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby:** Closure nemá vlastní catch. Nemění dirty/rev ani server; best-effort preference zapisuje rodič až poté.

**Životnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="role-symbol-17e0290e911e88c9"></a>

### `profile.prefill.lateMerge`

[Individuální význam](pruvodce-profil.md#symbol-17e0290e911e88c9). Původní jméno: `_ProfileStepBodyState._reloadProfileForWrite.@setState:1`.

**Podpis:** `void Function()`. **Vlastník:** `_ProfileStepBodyState._reloadProfileForWrite`.

**Parametry a zachycení:** Uzavírá nullable data a aktuální klinická pole/volby.

**Účinek:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby:** Closure nemá vlastní catch. Sloučení může přepnout notNow na fromDoctor; chyba může přijít po loaded flag.

**Životnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="role-symbol-b4db5676ead03aef"></a>

### `profile.save.started`

[Individuální význam](pruvodce-profil.md#symbol-b4db5676ead03aef). Původní jméno: `_ProfileStepBodyState._persist.@setState:1`.

**Podpis:** `void Function()`. **Vlastník:** `_ProfileStepBodyState._persist`.

**Parametry a zachycení:** Uzavírá _saveState a State.

**Účinek:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby:** Closure nemá vlastní catch. Neprokazuje, že server payload přijal; nejde o nový request vytvořený setterem.

**Životnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="role-symbol-a087dd40a6332f85"></a>

### `profile.save.failed`

[Individuální význam](pruvodce-profil.md#symbol-a087dd40a6332f85). Původní jméno: `_ProfileStepBodyState._persist.@setState:2`.

**Podpis:** `void Function()`. **Vlastník:** `_ProfileStepBodyState._persist`.

**Parametry a zachycení:** Uzavírá State; původní výjimku neloguje tato closure.

**Účinek:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby:** Closure nemá vlastní catch. Dirty zůstává mimo closure; sama chybu neopravuje ani nevrací serverové změny.

**Životnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="role-symbol-2d576f1f8c3d8a29"></a>

### `profile.save.partial`

[Individuální význam](pruvodce-profil.md#symbol-2d576f1f8c3d8a29). Původní jméno: `_ProfileStepBodyState._persist.@setState:3`.

**Podpis:** `void Function()`. **Vlastník:** `_ProfileStepBodyState._persist`.

**Parametry a zachycení:** Uzavírá State; clinicalSkipped vyhodnotil rodič.

**Účinek:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby:** Closure nemá vlastní catch. Text v UI nedokládá přítomnost jména/váhy v konkrétním payloadu; dirty zůstává.

**Životnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="role-symbol-cdbaaf898f220e1e"></a>

### `profile.save.saved`

[Individuální význam](pruvodce-profil.md#symbol-cdbaaf898f220e1e). Původní jméno: `_ProfileStepBodyState._persist.@setState:4`.

**Podpis:** `void Function()`. **Vlastník:** `_ProfileStepBodyState._persist`.

**Parametry a zachycení:** Uzavírá State; rodič již vyhodnotil shodnou rev a nevynechané clinical.

**Účinek:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby:** Closure nemá vlastní catch. Není to GET ověření ani potvrzení osobních hodnot na jiném zařízení; další touch tento stav ihned nemění.

**Životnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="role-symbol-19662881a9560ea4"></a>

### `profile.onset.selected.state`

[Individuální význam](pruvodce-profil.md#symbol-19662881a9560ea4). Původní jméno: `_ProfileStepBodyState._pickOnset.@setState:1`.

**Podpis:** `void Function()`. **Vlastník:** `_ProfileStepBodyState._pickOnset`.

**Parametry a zachycení:** Uzavírá nenull picked DateTime.

**Účinek:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby:** Closure nemá vlastní catch. Rodič zde po await nekontroluje mounted; serverové striktní minulé datum není ověřené.

**Životnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="role-symbol-eb48b0fa0335c6ff"></a>

### `profile.icr.choiceChanged.state`

[Individuální význam](pruvodce-profil.md#symbol-eb48b0fa0335c6ff). Původní jméno: `_ProfileStepBodyState.build.@onChoice:1.@setState:1`.

**Podpis:** `void Function()`. **Vlastník:** `_ProfileStepBodyState.build`.

**Parametry a zachycení:** Uzavírá c:_ValueChoice.

**Účinek:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby:** Closure nemá vlastní catch. Nečistí ack, nevymaže samo text a neprokazuje serverové uložení.

**Životnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="role-symbol-76674a005daca97f"></a>

### `profile.isf.choiceChanged.state`

[Individuální význam](pruvodce-profil.md#symbol-76674a005daca97f). Původní jméno: `_ProfileStepBodyState.build.@onChoice:2.@setState:1`.

**Podpis:** `void Function()`. **Vlastník:** `_ProfileStepBodyState.build`.

**Parametry a zachycení:** Uzavírá c:_ValueChoice.

**Účinek:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby:** Closure nemá vlastní catch. Nečistí text a nevytváří ICR gate ani potvrzení léčebné vhodnosti.

**Životnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="role-symbol-eb6f08dd2a4fbdf0"></a>

### `summary.checklist.loaded.state`

[Individuální význam](pruvodce-shrnuti.md#symbol-eb6f08dd2a4fbdf0). Původní jméno: `_SummaryChecklistState._load.@setState:1`.

**Podpis:** `void Function()`. **Vlastník:** `_SummaryChecklistState._load`.

**Parametry a zachycení:** Uzavírá lokální nenull s:WizardSetupStatus.

**Účinek:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby:** Closure nemá vlastní catch. Neověřuje request generation; starší dokončený dotaz může přepsat novější.

**Životnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="role-symbol-f0a1bcac65735a67"></a>

### `summary.diagnostics.loaded.state`

[Individuální význam](pruvodce-shrnuti.md#symbol-f0a1bcac65735a67). Původní jméno: `_DiagnosticsOptInCardState._loadCurrentState.@setState:1`.

**Podpis:** `void Function()`. **Vlastník:** `_DiagnosticsOptInCardState._loadCurrentState`.

**Parametry a zachycení:** Uzavírá mapu a _purpose analytics_diagnostics.

**Účinek:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby:** Closure nemá vlastní catch. Nehlídá busy ani mezitím změněnou volbu; chybějící položka se zobrazuje false.

**Životnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="role-symbol-14c68f85ab866f72"></a>

### `summary.diagnostics.toggle.optimistic`

[Individuální význam](pruvodce-shrnuti.md#symbol-14c68f85ab866f72). Původní jméno: `_DiagnosticsOptInCardState._toggle.@setState:1`.

**Podpis:** `void Function()`. **Vlastník:** `_DiagnosticsOptInCardState._toggle`.

**Parametry a zachycení:** Uzavírá value bool.

**Účinek:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby:** Closure nemá vlastní catch. Optimistická změna ještě není serverové potvrzení; shell navigaci neblokuje.

**Životnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="role-symbol-272cdb86c28a5e3a"></a>

### `summary.diagnostics.toggle.reverted`

[Individuální význam](pruvodce-shrnuti.md#symbol-272cdb86c28a5e3a). Původní jméno: `_DiagnosticsOptInCardState._toggle.@setState:2`.

**Podpis:** `void Function()`. **Vlastník:** `_DiagnosticsOptInCardState._toggle`.

**Parametry a zachycení:** Uzavírá previous bool zachycený před toggle.

**Účinek:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby:** Closure nemá vlastní catch. Vrácení UI není rollback serveru, cache ani účinků už provedeného requestu.

**Životnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="role-symbol-a3f322b6ce55528a"></a>

### `summary.diagnostics.toggle.finished`

[Individuální význam](pruvodce-shrnuti.md#symbol-a3f322b6ce55528a). Původní jméno: `_DiagnosticsOptInCardState._toggle.@setState:3`.

**Podpis:** `void Function()`. **Vlastník:** `_DiagnosticsOptInCardState._toggle`.

**Parametry a zachycení:** Uzavírá _busy a State.

**Účinek:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby:** Closure nemá vlastní catch. Uvolnění neznamená úspěch serveru ani čisté provedení všech repository zrcadel.

**Životnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="role-symbol-5451edada71bdfb9"></a>

### `profile.dispose.finalSaveSucceeded`

[Individuální význam](pruvodce-profil.md#symbol-5451edada71bdfb9). Původní jméno: `_ProfileStepBodyState.dispose.@then:1`.

**Podpis:** `void Function(Map<String, dynamic>)`. **Vlastník:** `_ProfileStepBodyState.dispose`.

**Parametry a zachycení:** Parametr _ je ignorovaná serverová mapa.

**Účinek:** Žádné nové UI, log ani zápis.

**Chyby:** Nezobrazuje úspěch a nesrovnává serverový výsledek s novější revizí.

**Životnost:** Běží po síťovém dokončení i po zániku formuláře; záměrný no-op se nepočítá jako potvrzený průchod UI.

<a id="role-symbol-df15597c57e94b2c"></a>

### `profile.dispose.finalSaveFailed`

[Individuální význam](pruvodce-profil.md#symbol-df15597c57e94b2c). Původní jméno: `_ProfileStepBodyState.dispose.@onError:1`.

**Podpis:** `void Function(Object)`. **Vlastník:** `_ProfileStepBodyState.dispose`.

**Parametry a zachycení:** e:Object, původní chyba updateProfile.

**Účinek:** Logování, bez snackbar a bez nového pokusu.

**Chyby:** Neobnoví formulář, nevrací změny serveru a nemá uloženou offline frontu.

**Životnost:** Asynchronní odpověď už není spojena s viditelným save indicator.

<a id="role-symbol-20414a8bc9b0121b"></a>

### `profile.first_name.textChanged`

[Individuální význam](pruvodce-profil.md#symbol-20414a8bc9b0121b). Původní jméno: `_ProfileStepBodyState.build.@onChanged:1`.

**Podpis:** `void Function(String)`. **Vlastník:** `_ProfileStepBodyState.build`.

**Parametry a zachycení:** String nový text je v parametru _ ignorován; controller již obsahuje živou hodnotu.

**Účinek:** Dirty/rev a debounce timer přes rodičovský helper.

**Chyby:** Změna není okamžitý serverový zápis; konkrétní parse a backend limity se vyhodnotí později.

**Životnost:** Každá uživatelská editace obnovuje 1200ms debounce; programové prefill controller.text tuto callback cestu samo nepředstavuje.

<a id="role-symbol-de2f81ab2180ba6d"></a>

### `profile.last_name.textChanged`

[Individuální význam](pruvodce-profil.md#symbol-de2f81ab2180ba6d). Původní jméno: `_ProfileStepBodyState.build.@onChanged:2`.

**Podpis:** `void Function(String)`. **Vlastník:** `_ProfileStepBodyState.build`.

**Parametry a zachycení:** String nový text je v parametru _ ignorován; controller již obsahuje živou hodnotu.

**Účinek:** Dirty/rev a debounce timer přes rodičovský helper.

**Chyby:** Změna není okamžitý serverový zápis; konkrétní parse a backend limity se vyhodnotí později.

**Životnost:** Každá uživatelská editace obnovuje 1200ms debounce; programové prefill controller.text tuto callback cestu samo nepředstavuje.

<a id="role-symbol-04e13bebbe6b05f0"></a>

### `profile.weight_kg.textChanged`

[Individuální význam](pruvodce-profil.md#symbol-04e13bebbe6b05f0). Původní jméno: `_ProfileStepBodyState.build.@onChanged:3`.

**Podpis:** `void Function(String)`. **Vlastník:** `_ProfileStepBodyState.build`.

**Parametry a zachycení:** String nový text je v parametru _ ignorován; controller již obsahuje živou hodnotu.

**Účinek:** Dirty/rev a debounce timer přes rodičovský helper.

**Chyby:** Změna není okamžitý serverový zápis; konkrétní parse a backend limity se vyhodnotí později.

**Životnost:** Každá uživatelská editace obnovuje 1200ms debounce; programové prefill controller.text tuto callback cestu samo nepředstavuje.

<a id="role-symbol-e2266eb11c1831e9"></a>

### `profile.height_cm.textChanged`

[Individuální význam](pruvodce-profil.md#symbol-e2266eb11c1831e9). Původní jméno: `_ProfileStepBodyState.build.@onChanged:4`.

**Podpis:** `void Function(String)`. **Vlastník:** `_ProfileStepBodyState.build`.

**Parametry a zachycení:** String nový text je v parametru _ ignorován; controller již obsahuje živou hodnotu.

**Účinek:** Dirty/rev a debounce timer přes rodičovský helper.

**Chyby:** Změna není okamžitý serverový zápis; konkrétní parse a backend limity se vyhodnotí později.

**Životnost:** Každá uživatelská editace obnovuje 1200ms debounce; programové prefill controller.text tuto callback cestu samo nepředstavuje.

<a id="role-symbol-698b32b7b1b2fd7a"></a>

### `profile.icr.choiceChanged`

[Individuální význam](pruvodce-profil.md#symbol-698b32b7b1b2fd7a). Původní jméno: `_ProfileStepBodyState.build.@onChoice:1`.

**Podpis:** `void Function(_ValueChoice)`. **Vlastník:** `_ProfileStepBodyState.build`.

**Parametry a zachycení:** c:_ValueChoice a příslušný preference klíč wizard_profile_icr_choice.

**Účinek:** Místní volba, preference zápis a debounce PUT přes oddělené cesty.

**Chyby:** Číslo může být dosud neplatné nebo prázdné; selhání preference nevrací UI zpět a zápis null nastává jen podle _pendingFields.

**Životnost:** Preference a server nejsou jedna transakce; rev roste až touch, ack se při přepnutí automaticky nečistí.

<a id="role-symbol-aa268d67def04e30"></a>

### `profile.isf.choiceChanged`

[Individuální význam](pruvodce-profil.md#symbol-aa268d67def04e30). Původní jméno: `_ProfileStepBodyState.build.@onChoice:2`.

**Podpis:** `void Function(_ValueChoice)`. **Vlastník:** `_ProfileStepBodyState.build`.

**Parametry a zachycení:** c:_ValueChoice a příslušný preference klíč wizard_profile_isf_choice.

**Účinek:** Místní volba, preference zápis a debounce PUT přes oddělené cesty.

**Chyby:** Číslo může být dosud neplatné nebo prázdné; selhání preference nevrací UI zpět a zápis null nastává jen podle _pendingFields.

**Životnost:** Preference a server nejsou jedna transakce; rev roste až touch, ack se při přepnutí automaticky nečistí.

<a id="role-symbol-57eb3468314f85dd"></a>

### `profile.clinical.haveSelected`

[Individuální význam](pruvodce-profil.md#symbol-57eb3468314f85dd). Původní jméno: `_ProfileStepBodyState._valueSection.@onTap:1`.

**Podpis:** `void Function()`. **Vlastník:** `_ProfileStepBodyState._valueSection`.

**Parametry a zachycení:** Uzavírá generický onChoice callback pro ICR nebo ISF.

**Účinek:** Delegovaná lokální volba/prefs/debounce; žádné automatické číslo.

**Chyby:** Nekontroluje vyplnění pole ani serverový rozsah; gate je samostatná a jen pro ICR.

**Životnost:** Stejné tělo je instancováno pro obě klinické sekce podle předaného callbacku.

<a id="role-symbol-0f3609b7c9129712"></a>

### `profile.clinical.valueTextChanged`

[Individuální význam](pruvodce-profil.md#symbol-0f3609b7c9129712). Původní jméno: `_ProfileStepBodyState._valueSection.@onChanged:1`.

**Podpis:** `void Function(String)`. **Vlastník:** `_ProfileStepBodyState._valueSection`.

**Parametry a zachycení:** String nový text ignoruje; používá controller příslušné sekce.

**Účinek:** Revize a debounce, nikoli okamžité smazání neplatné hodnoty.

**Chyby:** Prázdné fromDoctor pole se později vynechá; ICR gate může blokovat přechod, ISF vlastní gate nemá.

**Životnost:** Stejná closure pro ICR i ISF; skutečné pole určuje rodičovská sekce.

<a id="role-symbol-563fa0dcb42bf644"></a>

### `profile.clinical.notNowSelected`

[Individuální význam](pruvodce-profil.md#symbol-563fa0dcb42bf644). Původní jméno: `_ProfileStepBodyState._valueSection.@onTap:2`.

**Podpis:** `void Function()`. **Vlastník:** `_ProfileStepBodyState._valueSection`.

**Parametry a zachycení:** Uzavírá onChoice pro ICR nebo ISF.

**Účinek:** Deleguje místní volbu a možnost následného explicitního null v payloadu.

**Chyby:** Neodesílá null samo a neuděluje ICR acknowledgement; to je samostatný checkbox.

**Životnost:** Při známém profilu může následné ukládání smazat ruční hodnotu na serveru; pozdní merge neznámého profilu může volbu přehodnotit.

<a id="role-symbol-ef55786ae21fe9df"></a>

### `profile.icr.ackCheckboxChanged`

[Individuální význam](pruvodce-profil.md#symbol-ef55786ae21fe9df). Původní jméno: `_ProfileStepBodyState._valueSection.@onChanged:2`.

**Podpis:** `void Function(bool?)`. **Vlastník:** `_ProfileStepBodyState._valueSection`.

**Parametry a zachycení:** v:bool? a nenull onAck zachycený pod podmínkou zobrazení.

**Účinek:** Přes _setIcrAck mění živou gate a best-effort preference.

**Chyby:** Checkbox není právní souhlas k diagnostice, není uložený na server a nevaliduje číslo.

**Životnost:** Zrušení/odškrtnutí vede false; při návratu může být hodnota načtena z preference.

<a id="role-symbol-ea26e4f321f0235d"></a>

### `profile.save.partialRetry`

[Individuální význam](pruvodce-profil.md#symbol-ea26e4f321f0235d). Původní jméno: `_ProfileStepBodyState._saveIndicator.@onPressed:1`.

**Podpis:** `void Function()`. **Vlastník:** `_ProfileStepBodyState._saveIndicator`.

**Parametry a zachycení:** Bez parametrů, živý State a jeho dirty/inFlight.

**Účinek:** Případný GET/PUT a save indicator; žádná nová dávka nebo alarm.

**Chyby:** Callback nemá vlastní catch; inFlight může znamenat okamžitý návrat a bez dirty se nic neposílá.

**Životnost:** Nemá vlastní latch; sdílí _persist ochranu stejného State.

<a id="role-symbol-d45d4e9a56c1204d"></a>

### `profile.save.failedRetry`

[Individuální význam](pruvodce-profil.md#symbol-d45d4e9a56c1204d). Původní jméno: `_ProfileStepBodyState._saveIndicator.@onPressed:2`.

**Podpis:** `void Function()`. **Vlastník:** `_ProfileStepBodyState._saveIndicator`.

**Parametry a zachycení:** Bez parametrů, živý State a jeho dirty/inFlight.

**Účinek:** Případný GET/PUT a save indicator; žádná nová dávka nebo alarm.

**Chyby:** Callback nemá vlastní catch; inFlight může znamenat okamžitý návrat a bez dirty se nic neposílá.

**Životnost:** Nemá vlastní latch; sdílí _persist ochranu stejného State.

<a id="role-symbol-b3704d4ecd915ca2"></a>

### `summary.wizardState.render`

[Individuální význam](pruvodce-shrnuti.md#symbol-b3704d4ecd915ca2). Původní jméno: `SummaryStep.build.@builder:1`.

**Podpis:** `Widget Function(BuildContext, WizardState)`. **Vlastník:** `SummaryStep.build`.

**Parametry a zachycení:** context:BuildContext, state:WizardState, theme a statusLoader descriptoru.

**Účinek:** Sám jen sestavuje widgety; mount vnořených State může zahájit samostatné dotazy.

**Chyby:** Neověřuje čísla, systémové oprávnění ani serverové uložení targetu. Přepočet recap neobnoví automaticky checklist stejného sensorType.

**Životnost:** Reaguje na Cubit změny; diagnostický a checklist State mají vlastní asynchronní lifecycle.

<a id="role-symbol-6215d4dc417f82cc"></a>

### `summary.cgm.none.fix`

[Individuální význam](pruvodce-shrnuti.md#symbol-6215d4dc417f82cc). Původní jméno: `_SummaryChecklistState.build.@onFix:1`.

**Podpis:** `Future<void> Function()`. **Vlastník:** `_SummaryChecklistState.build`.

**Parametry a zachycení:** Uzavírá State a pevné stepId cgm_source.

**Účinek:** Změna navigace a uložení postupu přes controller.

**Chyby:** Není vlastní catch, ověření připojení ani návrat na Shrnutí. Neexistující cíl může být tiše ignorován.

**Životnost:** Skok ovlivní navigaci; neprovádí opravu za uživatele a nespouští automaticky nové měření.

<a id="role-symbol-0159baae7bda8457"></a>

### `summary.cgm.connection.fix`

[Individuální význam](pruvodce-shrnuti.md#symbol-0159baae7bda8457). Původní jméno: `_SummaryChecklistState.build.@callback:1`.

**Podpis:** `Future<void> Function()`. **Vlastník:** `_SummaryChecklistState.build`.

**Parametry a zachycení:** Uzavírá State a pevné stepId cgm_connect.

**Účinek:** Změna navigace a uložení postupu přes controller.

**Chyby:** Není vlastní catch, ověření připojení ani návrat na Shrnutí. Neexistující cíl může být tiše ignorován.

**Životnost:** Skok ovlivní navigaci; neprovádí opravu za uživatele a nespouští automaticky nové měření.

<a id="role-symbol-8a195c27ab91dbab"></a>

### `summary.notifications.fix`

[Individuální význam](pruvodce-shrnuti.md#symbol-8a195c27ab91dbab). Původní jméno: `_SummaryChecklistState.build.@callback:2`.

**Podpis:** `Future<void> Function()`. **Vlastník:** `_SummaryChecklistState.build`.

**Parametry a zachycení:** Uzavírá State a pevné stepId battery.

**Účinek:** Změna navigace a uložení postupu přes controller.

**Chyby:** Není vlastní catch, ověření připojení ani návrat na Shrnutí. Neexistující cíl může být tiše ignorován.

**Životnost:** Skok ovlivní navigaci; neprovádí opravu za uživatele a nespouští automaticky nové měření.

<a id="role-symbol-2c1042717f11ffb7"></a>

### `summary.battery.fix`

[Individuální význam](pruvodce-shrnuti.md#symbol-2c1042717f11ffb7). Původní jméno: `_SummaryChecklistState.build.@callback:3`.

**Podpis:** `Future<void> Function()`. **Vlastník:** `_SummaryChecklistState.build`.

**Parametry a zachycení:** Uzavírá State a pevné stepId battery.

**Účinek:** Změna navigace a uložení postupu přes controller.

**Chyby:** Není vlastní catch, ověření připojení ani návrat na Shrnutí. Neexistující cíl může být tiše ignorován.

**Životnost:** Skok ovlivní navigaci; neprovádí opravu za uživatele a nespouští automaticky nové měření.

<a id="role-symbol-7f4684bd2f9375e6"></a>

### `summary.dnd.fix`

[Individuální význam](pruvodce-shrnuti.md#symbol-7f4684bd2f9375e6). Původní jméno: `_SummaryChecklistState.build.@callback:4`.

**Podpis:** `Future<void> Function()`. **Vlastník:** `_SummaryChecklistState.build`.

**Parametry a zachycení:** Uzavírá State a pevné stepId dnd.

**Účinek:** Změna navigace a uložení postupu přes controller.

**Chyby:** Není vlastní catch, ověření připojení ani návrat na Shrnutí. Neexistující cíl může být tiše ignorován.

**Životnost:** Skok ovlivní navigaci; neprovádí opravu za uživatele a nespouští automaticky nové měření.

<a id="role-symbol-9cad07c29a7b14c3"></a>

### `summary.icr.fix`

[Individuální význam](pruvodce-shrnuti.md#symbol-9cad07c29a7b14c3). Původní jméno: `_SummaryChecklistState.build.@callback:5`.

**Podpis:** `Future<void> Function()`. **Vlastník:** `_SummaryChecklistState.build`.

**Parametry a zachycení:** Uzavírá State a pevné stepId profile.

**Účinek:** Změna navigace a uložení postupu přes controller.

**Chyby:** Není vlastní catch, ověření připojení ani návrat na Shrnutí. Neexistující cíl může být tiše ignorován.

**Životnost:** Skok ovlivní navigaci; neprovádí opravu za uživatele a nespouští automaticky nové měření.
