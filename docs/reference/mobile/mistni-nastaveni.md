# Místní nastavení: úplná reference služby

[Reference](../README.md) · [Modulový výklad](../../technika/mistni-nastaveni.md) · [Návod](../../uzivatel/nastaveni.md)

Všech 165 symbolů UserSettingsService. Původní služba byla vykonána s výslovnými paměťovými náhradami úložišť; žádné skutečné hodnoty telefonu se nečetly ani neměnily.

## Modul `mobile/lib/core/services/user_settings_service.dart`

<a id="symbol-9a14c3b6f142674a"></a>
### `UserSettingsService`

**ID:** `SYMBOL-9a14c3b6f142674a` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:11`

```dart
class UserSettingsService
```

Uchovává místní volby, přihlášení integrací, synchronizační značky a pomocný stav per.

**Vstupy, výsledek, účinky a meze:** Vlastní FlutterSecureStorage; alarmová zrcadla, migrace a práh po jídle používají také SharedPreferences. Průvodce, SettingsCubit, synchronizace, senzory a penové služby ji používají bez přímého síťového spojení v této třídě. Čtení trezoru zachytí výjimky, zápisy obvykle nikoli. Není jediným úložištěm nastavení. Od commitu `5bc4eda02` (APK 1.48.0+64) třída nemá getter, setter, klíč ani výchozí hodnotu odkladu `alarm_snooze_minutes`; starou hodnotu v trezoru dál maže úklid při přepnutí účtu.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-afd16b2e667ad84a"></a>
### `UserSettingsService.new`

**ID:** `SYMBOL-afd16b2e667ad84a` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:17`

```dart
UserSettingsService({FlutterSecureStorage? storage})
      : _storage = storage ?? const FlutterSecureStorage()
```

Připraví službu nad injektovaným nebo výchozím trezorem.

**Vstupy, výsledek, účinky a meze:** Nepovinný storage; konstruktor nic nečte ani nemigruje.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-c67d4dab5d66e7e7"></a>
### `UserSettingsService._safeRead`

**ID:** `SYMBOL-c67d4dab5d66e7e7` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:22`

```dart
Future<String?> _safeRead(String key)
```

Přečte klíč a převede libovolnou chybu trezoru na null.

**Vstupy, výsledek, účinky a meze:** Vrací String nebo null. Diagnostika obsahuje klíč a text výjimky; nedokazuje poškození šifrování. Gettery nerozliší nedostupnost od nepřítomnosti hodnoty.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-cb86041b77654405"></a>
### `UserSettingsService.mgdlToMmol`

**ID:** `SYMBOL-cb86041b77654405` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:188`

```dart
static double mgdlToMmol(double mgdl)
```

Převede mg/dL na kanonické mmol/L.

**Vstupy, výsledek, účinky a meze:** Dělí 18 a zaokrouhlí toStringAsFixed/parse na jedno desetinné místo. Bez validace rozsahu a konečnosti; používá vstupní UI a oprava starších cílů.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-444ef44e5beb5351"></a>
### `UserSettingsService.mmolToMgdl`

**ID:** `SYMBOL-444ef44e5beb5351` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:192`

```dart
static double mmolToMgdl(double mmol)
```

Převede mmol/L na celé mg/dL pro zobrazení.

**Vstupy, výsledek, účinky a meze:** Násobí 18 a roundToDouble. Nezapisuje a není přesnou inverzí zaokrouhleného převodu zpět; nevytváří doporučený cíl.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-96348f4dfbbc8aac"></a>
### `UserSettingsService._healTargetToMmol`

**ID:** `SYMBOL-96348f4dfbbc8aac` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:202`

```dart
static double _healTargetToMmol(double stored)
```

Rozpozná domnělou starší jednotku cíle podle hranice 20.

**Vstupy, výsledek, účinky a meze:** stored>20 přepočte jako mg/dL, jinak zachová mmol/L; bez zápisu. 20,1 tak vrátí 1,1. Číslo samo původní jednotku nedokazuje.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-24f0f8bd7304a2b8"></a>
### `UserSettingsService.isWizardCompleted`

**ID:** `SYMBOL-24f0f8bd7304a2b8` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:207`

```dart
Future<bool> isWizardCompleted()
```

Načte dokončení průvodce.

**Vstupy, výsledek, účinky a meze:** Trezor wizard_completed: jen přesný text true → true, jinak false. Navigace prvního spuštění; nejde o důkaz fungujících zdrojů. _safeRead chyba působí jako null.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-8735f84605a961b2"></a>
### `UserSettingsService.setWizardCompleted`

**ID:** `SYMBOL-8735f84605a961b2` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:212`

```dart
Future<void> setWizardCompleted(bool value)
```

Uloží dokončení průvodce.

**Vstupy, výsledek, účinky a meze:** Textový zápis klíče wizard_completed. Navigace prvního spuštění; nejde o důkaz fungujících zdrojů. Bez další validace, automatického UI oznámení či serverové synchronizace; chyba zápisu se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-129957b61e821e3a"></a>
### `UserSettingsService.getWizardProgressStepId`

**ID:** `SYMBOL-129957b61e821e3a` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:221`

```dart
Future<String?> getWizardProgressStepId()
```

Vrátí bod navázání rozpracovaného průvodce.

**Vstupy, výsledek, účinky a meze:** wizard_progress_step: null/prázdný text → null; ostatní přesně, včetně starého čísla. WizardController.resolveSavedProgress řeší interpretaci a migraci.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-9a657fe947d9cd05"></a>
### `UserSettingsService.setWizardProgressStepId`

**ID:** `SYMBOL-9a657fe947d9cd05` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:236`

```dart
Future<void> setWizardProgressStepId(String id)
```

Zapíše stabilní ID rozpracovaného kroku.

**Vstupy, výsledek, účinky a meze:** Text do wizard_progress_step bez ověření existence; ani číselný index není odmítnut. Správné ID dodává WizardController.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-1cb2021c081ec3c1"></a>
### `UserSettingsService.getLanguage`

**ID:** `SYMBOL-1cb2021c081ec3c1` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:248`

```dart
Future<String> getLanguage()
```

Načte jazyk rozhraní.

**Vstupy, výsledek, účinky a meze:** Trezor user_language: null → cs, ostatní text zachován. AppSettingsNotifier vytváří Locale; podporu kódu řeší UI. _safeRead chyba působí jako null.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-93f03e0c03ba078a"></a>
### `UserSettingsService.setLanguage`

**ID:** `SYMBOL-93f03e0c03ba078a` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:252`

```dart
Future<void> setLanguage(String lang)
```

Uloží jazyk rozhraní.

**Vstupy, výsledek, účinky a meze:** Textový zápis klíče user_language. AppSettingsNotifier vytváří Locale; podporu kódu řeší UI. Bez další validace, automatického UI oznámení či serverové synchronizace; chyba zápisu se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-ac9778cd12da724a"></a>
### `UserSettingsService.getGlucoseUnit`

**ID:** `SYMBOL-ac9778cd12da724a` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:258`

```dart
Future<String> getGlucoseUnit()
```

Načte jednotku zobrazení glykémie.

**Vstupy, výsledek, účinky a meze:** Trezor glucose_unit: null → mmol/L, ostatní text zachován. Kanonicita dat zůstává mmol/L; obnovovací služba používá raw getter. _safeRead chyba působí jako null.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-4f7d725632fe702f"></a>
### `UserSettingsService.getGlucoseUnitRaw`

**ID:** `SYMBOL-4f7d725632fe702f` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:262`

```dart
Future<String?> getGlucoseUnitRaw()
```

Načte syrovou volbu jednotky glykémie pro obnovovací službu.

**Vstupy, výsledek, účinky a meze:** _safeRead glucose_unit vrátí text včetně prázdného, nebo null při absenci/chybě; žádný default. AppSettingsSyncService tak pozná chybějící místní hodnotu, ne důvod chybění.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-044d9e475a3fac62"></a>
### `UserSettingsService.setGlucoseUnit`

**ID:** `SYMBOL-044d9e475a3fac62` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:272`

```dart
Future<void> setGlucoseUnit(String unit)
```

Uloží jednotku zobrazení glykémie.

**Vstupy, výsledek, účinky a meze:** Textový zápis klíče glucose_unit. Kanonicita dat zůstává mmol/L; obnovovací služba používá raw getter. Bez další validace, automatického UI oznámení či serverové synchronizace; chyba zápisu se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-e11c151d457cdbe8"></a>
### `UserSettingsService.getGlucoseTargetLow`

**ID:** `SYMBOL-e11c151d457cdbe8` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:278`

```dart
Future<double> getGlucoseTargetLow()
```

Načte dolní cíl glykémie v mmol/L.

**Vstupy, výsledek, účinky a meze:** glucose_target_low: double.tryParse, chyba/null →3,9, pak _healTargetToMmol pro >20. NaN, záporná čísla a pořadí hranic nekontroluje. Používají přehled, průvodce a synchronizace.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-1010b9b055fa5f81"></a>
### `UserSettingsService.setGlucoseTargetLow`

**ID:** `SYMBOL-1010b9b055fa5f81` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:287`

```dart
Future<void> setGlucoseTargetLow(double value)
```

Uloží dolní cíl v kanonických mmol/L.

**Vstupy, výsledek, účinky a meze:** glucose_target_low jako text bez převodu/validace. UI převádí mg/dL předem; není to setter alarmového prahu a nezrcadlí notif_*.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-a1ce41ec8ace1fec"></a>
### `UserSettingsService.getGlucoseTargetHigh`

**ID:** `SYMBOL-a1ce41ec8ace1fec` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:294`

```dart
Future<double> getGlucoseTargetHigh()
```

Načte horní cíl glykémie v mmol/L.

**Vstupy, výsledek, účinky a meze:** glucose_target_high: double.tryParse, chyba/null →10,0, pak _healTargetToMmol pro >20. NaN, záporná čísla a pořadí hranic nekontroluje. Používají přehled, průvodce a synchronizace.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-668b97dc1c3959fc"></a>
### `UserSettingsService.setGlucoseTargetHigh`

**ID:** `SYMBOL-668b97dc1c3959fc` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:303`

```dart
Future<void> setGlucoseTargetHigh(double value)
```

Uloží horní cíl v kanonických mmol/L.

**Vstupy, výsledek, účinky a meze:** glucose_target_high jako text bez převodu/validace. UI převádí mg/dL předem; není to setter alarmového prahu a nezrcadlí notif_*.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-5f8230e5e1884c01"></a>
### `UserSettingsService.getNextAppointmentAt`

**ID:** `SYMBOL-5f8230e5e1884c01` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:314`

```dart
Future<DateTime?> getNextAppointmentAt()
```

Načte místní zrcadlo lékařského termínu.

**Vstupy, výsledek, účinky a meze:** next_appointment_at_ms: int.tryParse → lokální DateTime epochových ms; null/nečíslo →null. Extrémní int může DateTime vyhodit. Používají přehled a připomínky.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-61c9052d135a2f65"></a>
### `UserSettingsService.setNextAppointmentAt`

**ID:** `SYMBOL-61c9052d135a2f65` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:321`

```dart
Future<void> setNextAppointmentAt(DateTime? value)
```

Uloží nebo odstraní místní lékařský termín.

**Vstupy, výsledek, účinky a meze:** DateTime → epochové ms v textu, null → delete. Bez kontroly minulosti a bez serverového zápisu; chyba úložiště se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-9de32ae73b6bf9b8"></a>
### `UserSettingsService.getPenType`

**ID:** `SYMBOL-9de32ae73b6bf9b8` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:334`

```dart
Future<String> getPenType()
```

Načte obecný typ pera.

**Vstupy, výsledek, účinky a meze:** Trezor pen_type: null → none, ostatní text zachován. Průvodce; konkrétní pera jsou samostatně v pen_configs. _safeRead chyba působí jako null.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-5ae3dcd63d2967ad"></a>
### `UserSettingsService.getPenTypeRaw`

**ID:** `SYMBOL-5ae3dcd63d2967ad` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:338`

```dart
Future<String?> getPenTypeRaw()
```

Načte syrovou volbu typu pera pro obnovovací službu.

**Vstupy, výsledek, účinky a meze:** _safeRead pen_type vrátí text včetně prázdného, nebo null při absenci/chybě; žádný default. AppSettingsSyncService tak pozná chybějící místní hodnotu, ne důvod chybění.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-f0b7bb348eea6717"></a>
### `UserSettingsService.setPenType`

**ID:** `SYMBOL-f0b7bb348eea6717` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:341`

```dart
Future<void> setPenType(String type)
```

Uloží obecný typ pera.

**Vstupy, výsledek, účinky a meze:** Textový zápis klíče pen_type. Průvodce; konkrétní pera jsou samostatně v pen_configs. Bez další validace, automatického UI oznámení či serverové synchronizace; chyba zápisu se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-759edaa5da6f64c6"></a>
### `UserSettingsService.getSensorType`

**ID:** `SYMBOL-759edaa5da6f64c6` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:347`

```dart
Future<String> getSensorType()
```

Načte obecný typ senzoru.

**Vstupy, výsledek, účinky a meze:** Trezor sensor_type: null → none, ostatní text zachován. Volba sama nepotvrzuje CGM spojení ani čerstvá data. _safeRead chyba působí jako null.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-9b9bec7a94f887bf"></a>
### `UserSettingsService.getSensorTypeRaw`

**ID:** `SYMBOL-9b9bec7a94f887bf` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:351`

```dart
Future<String?> getSensorTypeRaw()
```

Načte syrovou volbu typu senzoru pro obnovovací službu.

**Vstupy, výsledek, účinky a meze:** _safeRead sensor_type vrátí text včetně prázdného, nebo null při absenci/chybě; žádný default. AppSettingsSyncService tak pozná chybějící místní hodnotu, ne důvod chybění.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-b0aa8470422f78bc"></a>
### `UserSettingsService.setSensorType`

**ID:** `SYMBOL-b0aa8470422f78bc` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:354`

```dart
Future<void> setSensorType(String type)
```

Uloží obecný typ senzoru.

**Vstupy, výsledek, účinky a meze:** Textový zápis klíče sensor_type. Volba sama nepotvrzuje CGM spojení ani čerstvá data. Bez další validace, automatického UI oznámení či serverové synchronizace; chyba zápisu se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-1b2e2a3269aeff20"></a>
### `UserSettingsService.getThemeMode`

**ID:** `SYMBOL-1b2e2a3269aeff20` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:360`

```dart
Future<String> getThemeMode()
```

Načte uložený režim vzhledu.

**Vstupy, výsledek, účinky a meze:** Trezor theme_mode: null → dark, ostatní text zachován. AppSettingsNotifier dnes účinně použije dark pro všechny hodnoty. _safeRead chyba působí jako null.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-df4b4149751d525f"></a>
### `UserSettingsService.setThemeMode`

**ID:** `SYMBOL-df4b4149751d525f` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:364`

```dart
Future<void> setThemeMode(String mode)
```

Uloží uložený režim vzhledu.

**Vstupy, výsledek, účinky a meze:** Textový zápis klíče theme_mode. AppSettingsNotifier dnes účinně použije dark pro všechny hodnoty. Bez další validace, automatického UI oznámení či serverové synchronizace; chyba zápisu se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-c2a0d12a685a6687"></a>
### `UserSettingsService.isCrashReportingEnabled`

**ID:** `SYMBOL-c2a0d12a685a6687` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:387`

```dart
Future<bool> isCrashReportingEnabled()
```

Ověří verzované místní povolení hlášení pádů.

**Vstupy, výsledek, účinky a meze:** true jen pro přesný souhlas_crash_reports_v1 v crash_reporting_enabled. Staré true nestačí, null/chyba →false. Další serverové souhlasové brány zůstávají nezávislé.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-6260f86963dbd222"></a>
### `UserSettingsService.setCrashReportingEnabled`

**ID:** `SYMBOL-6260f86963dbd222` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:392`

```dart
Future<void> setCrashReportingEnabled(bool value)
```

Zapíše místní volbu hlášení pádů.

**Vstupy, výsledek, účinky a meze:** true uloží souhlas_crash_reports_v1, false text false. Sama nevede souhlasový dialog ani neposílá hlášení; zápis může selhat.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-70896fda016a0ee5"></a>
### `UserSettingsService.isBiometricAuthEnabled`

**ID:** `SYMBOL-70896fda016a0ee5` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:403`

```dart
Future<bool> isBiometricAuthEnabled()
```

Načte zapnutí místního biometrického vstupu.

**Vstupy, výsledek, účinky a meze:** Trezor biometric_auth_enabled: jen přesný text true → true, jinak false. LoginPage potřebuje také uložené údaje a místní ověření. _safeRead chyba působí jako null.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-6c6b625560b2bbc0"></a>
### `UserSettingsService.setBiometricAuthEnabled`

**ID:** `SYMBOL-6c6b625560b2bbc0` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:408`

```dart
Future<void> setBiometricAuthEnabled(bool value)
```

Uloží zapnutí místního biometrického vstupu.

**Vstupy, výsledek, účinky a meze:** Textový zápis klíče biometric_auth_enabled. LoginPage potřebuje také uložené údaje a místní ověření. Bez další validace, automatického UI oznámení či serverové synchronizace; chyba zápisu se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-5a581d0ea0d78bcf"></a>
### `UserSettingsService.isPostMealCheckEnabled`

**ID:** `SYMBOL-5a581d0ea0d78bcf` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:413`

```dart
Future<bool> isPostMealCheckEnabled()
```

Načte kontrolu po jídle.

**Vstupy, výsledek, účinky a meze:** Trezor post_meal_check_enabled: jen přesný text false → false, jinak true. PostMealCheckService; nejde o globální povolení Android oznámení. _safeRead chyba působí jako null.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-647aed19c95cdeed"></a>
### `UserSettingsService.setPostMealCheckEnabled`

**ID:** `SYMBOL-647aed19c95cdeed` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:418`

```dart
Future<void> setPostMealCheckEnabled(bool value)
```

Uloží kontrolu po jídle.

**Vstupy, výsledek, účinky a meze:** Textový zápis klíče post_meal_check_enabled. PostMealCheckService; nejde o globální povolení Android oznámení. Bez další validace, automatického UI oznámení či serverové synchronizace; chyba zápisu se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-700395d0b28466a7"></a>
### `UserSettingsService.isUpozorneniKorekceEnabled`

**ID:** `SYMBOL-700395d0b28466a7` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:437`

```dart
Future<bool> isUpozorneniKorekceEnabled()
```

Načte zapnutí upozornění korekce a aktualizuje živý přepínač.

**Vstupy, výsledek, účinky a meze:** Jen přesné false vypíná. Vždy nastaví statický ValueNotifier upozorneniKorekceZapnuto, i čtení tedy mění stav UI. Nemění číselný výpočet korekce.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-128cd4f8e566ba0b"></a>
### `UserSettingsService.setUpozorneniKorekceEnabled`

**ID:** `SYMBOL-128cd4f8e566ba0b` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:444`

```dart
Future<void> setUpozorneniKorekceEnabled(bool value)
```

Změní živý přepínač upozornění korekce a potom jej uloží.

**Vstupy, výsledek, účinky a meze:** Nejdříve ValueNotifier, pak secure write upozorneni_korekce_enabled. Při výjimce zůstane paměť změněná bez rollbacku; notifier sdílejí instance.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-c23852d5f43c4019"></a>
### `UserSettingsService.isAlarmHypoEnabled`

**ID:** `SYMBOL-c23852d5f43c4019` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:454`

```dart
Future<bool> isAlarmHypoEnabled()
```

Načte trezorový přepínač AlarmHypo.

**Vstupy, výsledek, účinky a meze:** Klíč alarm_hypo_enabled: přesný false vypíná, vše ostatní včetně chyby/null zapíná. Nečte kanonické prefs notifLowEnabled a nezískává Android oprávnění.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-759e2a6ab4872c9f"></a>
### `UserSettingsService.setAlarmHypoEnabled`

**ID:** `SYMBOL-759e2a6ab4872c9f` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:459`

```dart
Future<void> setAlarmHypoEnabled(bool value)
```

Zapíše přepínač AlarmHypo a alarmové zrcadlo.

**Vstupy, výsledek, účinky a meze:** Nejprve secure alarm_hypo_enabled, potom prefs PrefKeys.notifLowEnabled. Výjimka se šíří, false prefs se ignoruje; bez transakce mohou zůstat odlišné hodnoty.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-e612ef1173266aeb"></a>
### `UserSettingsService.getAlarmHypoThreshold`

**ID:** `SYMBOL-e612ef1173266aeb` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:466`

```dart
Future<double> getAlarmHypoThreshold()
```

Načte trezorový práh pro nízkou glykémii.

**Vstupy, výsledek, účinky a meze:** double.tryParse alarm_hypo_threshold, chyba/null →3,9 mmol/L. Nevaliduje NaN ani rozsah. BackgroundCgmService čte jiné kanonické úložiště prefs notifLowThreshold.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-e27004562b520f7c"></a>
### `UserSettingsService.setAlarmHypoThreshold`

**ID:** `SYMBOL-e27004562b520f7c` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:473`

```dart
Future<void> setAlarmHypoThreshold(double value)
```

Uloží práh pro nízkou glykémii do obou místních úložišť.

**Vstupy, výsledek, účinky a meze:** mmol/L bez validace; secure alarm_hypo_threshold, potom prefs PrefKeys.notifLowThreshold. Netransakční: první chyba zastaví zrcadlení, druhá ponechá secure zápis, false prefs se ignoruje.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-595a676215810b5c"></a>
### `UserSettingsService.isAlarmHyperEnabled`

**ID:** `SYMBOL-595a676215810b5c` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:486`

```dart
Future<bool> isAlarmHyperEnabled()
```

Načte trezorový přepínač AlarmHyper.

**Vstupy, výsledek, účinky a meze:** Klíč alarm_hyper_enabled: přesný false vypíná, vše ostatní včetně chyby/null zapíná. Nečte kanonické prefs notifHighEnabled a nezískává Android oprávnění.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-6462248a65799f90"></a>
### `UserSettingsService.setAlarmHyperEnabled`

**ID:** `SYMBOL-6462248a65799f90` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:491`

```dart
Future<void> setAlarmHyperEnabled(bool value)
```

Zapíše přepínač AlarmHyper a alarmové zrcadlo.

**Vstupy, výsledek, účinky a meze:** Nejprve secure alarm_hyper_enabled, potom prefs PrefKeys.notifHighEnabled. Výjimka se šíří, false prefs se ignoruje; bez transakce mohou zůstat odlišné hodnoty.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-1a712c06c7fb9b7c"></a>
### `UserSettingsService.getAlarmHyperThreshold`

**ID:** `SYMBOL-1a712c06c7fb9b7c` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:498`

```dart
Future<double> getAlarmHyperThreshold()
```

Načte trezorový práh pro vysokou glykémii.

**Vstupy, výsledek, účinky a meze:** double.tryParse alarm_hyper_threshold, chyba/null →10,0 mmol/L. Nevaliduje NaN ani rozsah. BackgroundCgmService čte jiné kanonické úložiště prefs notifHighThreshold.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-5e743ee3415c799f"></a>
### `UserSettingsService.setAlarmHyperThreshold`

**ID:** `SYMBOL-5e743ee3415c799f` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:505`

```dart
Future<void> setAlarmHyperThreshold(double value)
```

Uloží práh pro vysokou glykémii do obou místních úložišť.

**Vstupy, výsledek, účinky a meze:** mmol/L bez validace; secure alarm_hyper_threshold, potom prefs PrefKeys.notifHighThreshold. Netransakční: první chyba zastaví zrcadlení, druhá ponechá secure zápis, false prefs se ignoruje.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-d9aa5efbe798f32a"></a>
### `UserSettingsService.isAlarmRapidRiseEnabled`

**ID:** `SYMBOL-d9aa5efbe798f32a` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:518`

```dart
Future<bool> isAlarmRapidRiseEnabled()
```

Načte trezorový přepínač AlarmRapidRise.

**Vstupy, výsledek, účinky a meze:** Klíč alarm_rapid_rise_enabled: přesný false vypíná, vše ostatní včetně chyby/null zapíná. Nečte kanonické prefs notifRapidRiseEnabled a nezískává Android oprávnění.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-e8c5931e2a993332"></a>
### `UserSettingsService.setAlarmRapidRiseEnabled`

**ID:** `SYMBOL-e8c5931e2a993332` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:523`

```dart
Future<void> setAlarmRapidRiseEnabled(bool value)
```

Zapíše přepínač AlarmRapidRise a alarmové zrcadlo.

**Vstupy, výsledek, účinky a meze:** Nejprve secure alarm_rapid_rise_enabled, potom prefs PrefKeys.notifRapidRiseEnabled. Výjimka se šíří, false prefs se ignoruje; bez transakce mohou zůstat odlišné hodnoty.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-38c31a15079c0fcc"></a>
### `UserSettingsService.isAlarmRapidFallEnabled`

**ID:** `SYMBOL-38c31a15079c0fcc` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:533`

```dart
Future<bool> isAlarmRapidFallEnabled()
```

Načte trezorový přepínač AlarmRapidFall.

**Vstupy, výsledek, účinky a meze:** Klíč alarm_rapid_fall_enabled: přesný false vypíná, vše ostatní včetně chyby/null zapíná. Nečte kanonické prefs notifRapidFallEnabled a nezískává Android oprávnění.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-4590be49357b2a99"></a>
### `UserSettingsService.setAlarmRapidFallEnabled`

**ID:** `SYMBOL-4590be49357b2a99` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:538`

```dart
Future<void> setAlarmRapidFallEnabled(bool value)
```

Zapíše přepínač AlarmRapidFall a alarmové zrcadlo.

**Vstupy, výsledek, účinky a meze:** Nejprve secure alarm_rapid_fall_enabled, potom prefs PrefKeys.notifRapidFallEnabled. Výjimka se šíří, false prefs se ignoruje; bez transakce mohou zůstat odlišné hodnoty.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-c23596a0f0764702"></a>
### `UserSettingsService.getAlarmSnoozeMinutes`

**ID:** `SYMBOL-c23596a0f0764702` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:547`

```dart
Future<int> getAlarmSnoozeMinutes()
```

Vyřazená jednotka: v repozitáři už neexistuje.

**Vstupy, výsledek, účinky a meze:** Platí pro APK 1.47.0+63 a starší (zdroj `527494428`): z trezoru načte klíč `alarm_snooze_minutes` přes `int.tryParse`; chybějící nebo neplatná hodnota i chyba čtení dají 15 minut. Hodnotu četly `SettingsCubit` a mock vstup `NotificationService.checkGlucoseReading`; žádná obrazovka ji nenastavovala. Commit `5bc4eda02` (19. 11. 2026, APK 1.48.0+64) getter smazal: mock vstup má místní konstantu 15 minut a záloha nastavení posílá na server pevnou hodnotu 15. ID zůstává kvůli dohledatelnosti.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-25d5d078f396c216"></a>
### `UserSettingsService.setAlarmSnoozeMinutes`

**ID:** `SYMBOL-25d5d078f396c216` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:554`

```dart
Future<void> setAlarmSnoozeMinutes(int value)
```

Vyřazená jednotka: v repozitáři už neexistuje.

**Vstupy, výsledek, účinky a meze:** Platí pro APK 1.47.0+63 a starší (zdroj `527494428`): zapíše minuty jako text pod klíč `alarm_snooze_minutes` bez validace; chyba zápisu se šíří. Volal ho jen `SettingsCubit.setAlarmSnoozeMinutes`, který žádná obrazovka nepoužívala. Commit `5bc4eda02` (19. 11. 2026, APK 1.48.0+64) setter smazal; starou hodnotu v trezoru dál maže úklid při přepnutí účtu. ID zůstává kvůli dohledatelnosti.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-77303cea2da51aeb"></a>
### `UserSettingsService.resetWizard`

**ID:** `SYMBOL-77303cea2da51aeb` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:552`

```dart
Future<void> resetWizard()
```

Smaže příznak dokončení a rozpracovaný krok.

**Vstupy, výsledek, účinky a meze:** Dva sekvenční delete wizard_completed/progress_step. První chyba přeruší druhý; ostatní volby i zdravotní data zachová.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-ea7553de7b340ee8"></a>
### `UserSettingsService.getLastSyncTimestamp`

**ID:** `SYMBOL-ea7553de7b340ee8` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:561`

```dart
Future<DateTime?> getLastSyncTimestamp()
```

Vrátí čas pro dokončený cyklus včetně částečného.

**Vstupy, výsledek, účinky a meze:** Trezor last_sync_timestamp přes _safeRead a DateTime.tryParse; chybějící/vadný text →null, bez kontroly budoucnosti. SyncService/diagnostika; hodnota se neodvozuje z ostatních značek.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-ed73e5f3ea403c6d"></a>
### `UserSettingsService.setLastSyncTimestamp`

**ID:** `SYMBOL-ed73e5f3ea403c6d` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:567`

```dart
Future<void> setLastSyncTimestamp(DateTime value)
```

Zaznamená čas pro dokončený cyklus včetně částečného.

**Vstupy, výsledek, účinky a meze:** DateTime → UTC ISO8601 text v last_sync_timestamp. Bez monotónní kontroly nebo transakce s daty; správné pořadí zajišťuje volající synchronizace. Zápis může vyhodit.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-b9728855b8f45ed5"></a>
### `UserSettingsService.getLastFullSync`

**ID:** `SYMBOL-b9728855b8f45ed5` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:579`

```dart
Future<DateTime?> getLastFullSync()
```

Vrátí čas pro cyklus se všemi úspěšnými doménami.

**Vstupy, výsledek, účinky a meze:** Trezor last_full_sync_timestamp přes _safeRead a DateTime.tryParse; chybějící/vadný text →null, bez kontroly budoucnosti. SyncService/diagnostika; hodnota se neodvozuje z ostatních značek.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-b102f326f9305457"></a>
### `UserSettingsService.setLastFullSync`

**ID:** `SYMBOL-b102f326f9305457` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:585`

```dart
Future<void> setLastFullSync(DateTime value)
```

Zaznamená čas pro cyklus se všemi úspěšnými doménami.

**Vstupy, výsledek, účinky a meze:** DateTime → UTC ISO8601 text v last_full_sync_timestamp. Bez monotónní kontroly nebo transakce s daty; správné pořadí zajišťuje volající synchronizace. Zápis může vyhodit.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-6600ca643f88890a"></a>
### `UserSettingsService.getLastInsulinPull`

**ID:** `SYMBOL-6600ca643f88890a` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:594`

```dart
Future<DateTime?> getLastInsulinPull()
```

Vrátí čas pro kurzor stahování inzulínu.

**Vstupy, výsledek, účinky a meze:** Trezor last_insulin_pull_timestamp přes _safeRead a DateTime.tryParse; chybějící/vadný text →null, bez kontroly budoucnosti. SyncService/diagnostika; hodnota se neodvozuje z ostatních značek.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-fa128b9bc4a62110"></a>
### `UserSettingsService.setLastInsulinPull`

**ID:** `SYMBOL-fa128b9bc4a62110` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:599`

```dart
Future<void> setLastInsulinPull(DateTime value)
```

Zaznamená čas pro kurzor stahování inzulínu.

**Vstupy, výsledek, účinky a meze:** DateTime → UTC ISO8601 text v last_insulin_pull_timestamp. Bez monotónní kontroly nebo transakce s daty; správné pořadí zajišťuje volající synchronizace. Zápis může vyhodit.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-6ed4381254393962"></a>
### `UserSettingsService.getLastGlucosePull`

**ID:** `SYMBOL-6ed4381254393962` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:606`

```dart
Future<DateTime?> getLastGlucosePull()
```

Vrátí čas pro kurzor stahování glykémií.

**Vstupy, výsledek, účinky a meze:** Trezor last_glucose_pull_timestamp přes _safeRead a DateTime.tryParse; chybějící/vadný text →null, bez kontroly budoucnosti. SyncService/diagnostika; hodnota se neodvozuje z ostatních značek.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-487b52f76c0cedd7"></a>
### `UserSettingsService.setLastGlucosePull`

**ID:** `SYMBOL-487b52f76c0cedd7` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:611`

```dart
Future<void> setLastGlucosePull(DateTime value)
```

Zaznamená čas pro kurzor stahování glykémií.

**Vstupy, výsledek, účinky a meze:** DateTime → UTC ISO8601 text v last_glucose_pull_timestamp. Bez monotónní kontroly nebo transakce s daty; správné pořadí zajišťuje volající synchronizace. Zápis může vyhodit.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-5ffdf4b1abbdcc84"></a>
### `UserSettingsService.getLastMealEventBackfill`

**ID:** `SYMBOL-5ffdf4b1abbdcc84` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:622`

```dart
Future<DateTime?> getLastMealEventBackfill()
```

Vrátí čas pro hlubší doplnění historie jídel.

**Vstupy, výsledek, účinky a meze:** Trezor last_meal_event_backfill_timestamp přes _safeRead a DateTime.tryParse; chybějící/vadný text →null, bez kontroly budoucnosti. SyncService/diagnostika; hodnota se neodvozuje z ostatních značek.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-d0f4aa7dff0f1c72"></a>
### `UserSettingsService.setLastMealEventBackfill`

**ID:** `SYMBOL-d0f4aa7dff0f1c72` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:627`

```dart
Future<void> setLastMealEventBackfill(DateTime value)
```

Zaznamená čas pro hlubší doplnění historie jídel.

**Vstupy, výsledek, účinky a meze:** DateTime → UTC ISO8601 text v last_meal_event_backfill_timestamp. Bez monotónní kontroly nebo transakce s daty; správné pořadí zajišťuje volající synchronizace. Zápis může vyhodit.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-49942ee61c0b371a"></a>
### `UserSettingsService.getLastBpPull`

**ID:** `SYMBOL-49942ee61c0b371a` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:638`

```dart
Future<DateTime?> getLastBpPull()
```

Vrátí čas pro kurzor krevního tlaku.

**Vstupy, výsledek, účinky a meze:** Trezor last_bp_pull_timestamp přes _safeRead a DateTime.tryParse; chybějící/vadný text →null, bez kontroly budoucnosti. SyncService/diagnostika; hodnota se neodvozuje z ostatních značek.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-52f7be98452f4fdc"></a>
### `UserSettingsService.setLastBpPull`

**ID:** `SYMBOL-52f7be98452f4fdc` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:643`

```dart
Future<void> setLastBpPull(DateTime value)
```

Zaznamená čas pro kurzor krevního tlaku.

**Vstupy, výsledek, účinky a meze:** DateTime → UTC ISO8601 text v last_bp_pull_timestamp. Bez monotónní kontroly nebo transakce s daty; správné pořadí zajišťuje volající synchronizace. Zápis může vyhodit.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-96b0301cc113579c"></a>
### `UserSettingsService.getLastHba1cPull`

**ID:** `SYMBOL-96b0301cc113579c` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:650`

```dart
Future<DateTime?> getLastHba1cPull()
```

Vrátí čas pro kurzor HbA1c.

**Vstupy, výsledek, účinky a meze:** Trezor last_hba1c_pull_timestamp přes _safeRead a DateTime.tryParse; chybějící/vadný text →null, bez kontroly budoucnosti. SyncService/diagnostika; hodnota se neodvozuje z ostatních značek.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-1a39f93bc67e81de"></a>
### `UserSettingsService.setLastHba1cPull`

**ID:** `SYMBOL-1a39f93bc67e81de` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:655`

```dart
Future<void> setLastHba1cPull(DateTime value)
```

Zaznamená čas pro kurzor HbA1c.

**Vstupy, výsledek, účinky a meze:** DateTime → UTC ISO8601 text v last_hba1c_pull_timestamp. Bez monotónní kontroly nebo transakce s daty; správné pořadí zajišťuje volající synchronizace. Zápis může vyhodit.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-99c688bacd6dde5e"></a>
### `UserSettingsService.getLastWeightPull`

**ID:** `SYMBOL-99c688bacd6dde5e` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:662`

```dart
Future<DateTime?> getLastWeightPull()
```

Vrátí čas pro kurzor hmotnosti.

**Vstupy, výsledek, účinky a meze:** Trezor last_weight_pull_timestamp přes _safeRead a DateTime.tryParse; chybějící/vadný text →null, bez kontroly budoucnosti. SyncService/diagnostika; hodnota se neodvozuje z ostatních značek.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-ec62853fff762290"></a>
### `UserSettingsService.setLastWeightPull`

**ID:** `SYMBOL-ec62853fff762290` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:667`

```dart
Future<void> setLastWeightPull(DateTime value)
```

Zaznamená čas pro kurzor hmotnosti.

**Vstupy, výsledek, účinky a meze:** DateTime → UTC ISO8601 text v last_weight_pull_timestamp. Bez monotónní kontroly nebo transakce s daty; správné pořadí zajišťuje volající synchronizace. Zápis může vyhodit.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-ce6b33d38c39ad9d"></a>
### `UserSettingsService.getLastRescuePull`

**ID:** `SYMBOL-ce6b33d38c39ad9d` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:676`

```dart
Future<DateTime?> getLastRescuePull()
```

Vrátí čas pro kurzor záchranných událostí.

**Vstupy, výsledek, účinky a meze:** Trezor last_rescue_pull_timestamp přes _safeRead a DateTime.tryParse; chybějící/vadný text →null, bez kontroly budoucnosti. SyncService/diagnostika; hodnota se neodvozuje z ostatních značek.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-d0a6595c41831ba4"></a>
### `UserSettingsService.setLastRescuePull`

**ID:** `SYMBOL-d0a6595c41831ba4` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:681`

```dart
Future<void> setLastRescuePull(DateTime value)
```

Zaznamená čas pro kurzor záchranných událostí.

**Vstupy, výsledek, účinky a meze:** DateTime → UTC ISO8601 text v last_rescue_pull_timestamp. Bez monotónní kontroly nebo transakce s daty; správné pořadí zajišťuje volající synchronizace. Zápis může vyhodit.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-65ba06c4db4a76f7"></a>
### `UserSettingsService.getSyncPullV2Cursor`

**ID:** `SYMBOL-65ba06c4db4a76f7` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:693`

```dart
Future<String?> getSyncPullV2Cursor()
```

Načte neprůhledný kurzor změnového kanálu v2.

**Vstupy, výsledek, účinky a meze:** sync_pull_v2_cursor: null/prázdný text →null, jinak přesný řetězec včetně mezer. Není timestamp, služba jej nedekóduje; předává jej SyncService.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-df67e62e49c7edfc"></a>
### `UserSettingsService.setSyncPullV2Cursor`

**ID:** `SYMBOL-df67e62e49c7edfc` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:699`

```dart
Future<void> setSyncPullV2Cursor(String cursor)
```

Uloží kurzor potvrzené stránky synchronizace v2.

**Vstupy, výsledek, účinky a meze:** Text verbatim do sync_pull_v2_cursor; bez vazby na databázovou transakci. Pořadí datového commitu a kurzoru řídí volající.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-6f9e01e1a64e02ef"></a>
### `UserSettingsService.clearSyncPullV2Cursor`

**ID:** `SYMBOL-6f9e01e1a64e02ef` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:703`

```dart
Future<void> clearSyncPullV2Cursor()
```

Smaže pouze kurzor v2 pro opětovné načtení change-feedu.

**Vstupy, výsledek, účinky a meze:** Delete sync_pull_v2_cursor, ostatní značky zachová. Výjimku nezachytí; sama data nemaže ani nestahuje.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-f38f26ad1aac628f"></a>
### `UserSettingsService.clearSyncCursors`

**ID:** `SYMBOL-f38f26ad1aac628f` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:709`

```dart
Future<void> clearSyncCursors()
```

Smaže třináct značek pro opětovné doplnění dat.

**Vstupy, výsledek, účinky a meze:** Dokončení/plný úspěch, insulin/glucose/backfill/BP/HbA1c/weight/rescue, v2 cursor, pokus/částečný sync a pen_dose_watermarks. Sekvenční delete, první výjimka přeruší zbytek. last_sync_error, pen_pending_deduct i data zůstávají.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-230d27e72992e044"></a>
### `UserSettingsService.saveBiometricCredentials`

**ID:** `SYMBOL-230d27e72992e044` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:742`

```dart
Future<void> saveBiometricCredentials({
    required String email,
    required String password,
  })
```

Uloží email a heslo pro příští místně ověřené přihlášení.

**Vstupy, výsledek, účinky a meze:** Dva sekvenční secure zápisy biometric_email/password, včetně prázdných textů. Selhání druhého může spojit nový email a staré heslo. Ruční LoginPage volá i při vypnuté biometrii.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-dceb158260783871"></a>
### `UserSettingsService.getBiometricCredentials`

**ID:** `SYMBOL-dceb158260783871` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:750`

```dart
Future<({String email, String password})?> getBiometricCredentials()
```

Načte dvojici uložených přihlašovacích údajů.

**Vstupy, výsledek, účinky a meze:** Dvě _safeRead; jedno null →null, jinak record email/password včetně prázdných textů. Neověří serverovou platnost ani hardware.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-1167f9a91b91d50c"></a>
### `UserSettingsService.clearBiometricCredentials`

**ID:** `SYMBOL-1167f9a91b91d50c` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:757`

```dart
Future<void> clearBiometricCredentials()
```

Odstraní místní dvojici přihlašovacích údajů.

**Vstupy, výsledek, účinky a meze:** Dva sekvenční delete, první chyba přeruší druhý. Sama nemění biometric_auth_enabled ani neodvolá serverové tokeny.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-dba1850dea76841a"></a>
### `UserSettingsService.getDefaultChartRangeHours`

**ID:** `SYMBOL-dba1850dea76841a` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:764`

```dart
Future<int> getDefaultChartRangeHours()
```

Načte rozsah grafu.

**Vstupy, výsledek, účinky a meze:** Trezor default_chart_range_hours: int.tryParse, null/chyba →3. Hodiny; přehled/SettingsCubit, bez omezení podporovaných rozsahů. _safeRead chyba působí jako null.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-a65799ff784e2ee4"></a>
### `UserSettingsService.setDefaultChartRangeHours`

**ID:** `SYMBOL-a65799ff784e2ee4` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:771`

```dart
Future<void> setDefaultChartRangeHours(int value)
```

Uloží rozsah grafu.

**Vstupy, výsledek, účinky a meze:** Textový zápis klíče default_chart_range_hours. Hodiny; přehled/SettingsCubit, bez omezení podporovaných rozsahů. Bez další validace, automatického UI oznámení či serverové synchronizace; chyba zápisu se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-d89a79bdf72fb16e"></a>
### `UserSettingsService.getAlertRisingThreshold`

**ID:** `SYMBOL-d89a79bdf72fb16e` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:777`

```dart
Future<double> getAlertRisingThreshold()
```

Načte trezorový práh pro hranici při stoupání.

**Vstupy, výsledek, účinky a meze:** double.tryParse alert_rising_threshold, chyba/null →6,5 mmol/L. Nevaliduje NaN ani rozsah. BackgroundCgmService čte jiné kanonické úložiště prefs notifRisingThreshold.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-42eddadf66fb46ae"></a>
### `UserSettingsService.setAlertRisingThreshold`

**ID:** `SYMBOL-42eddadf66fb46ae` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:784`

```dart
Future<void> setAlertRisingThreshold(double value)
```

Uloží práh pro hranici při stoupání do obou místních úložišť.

**Vstupy, výsledek, účinky a meze:** mmol/L bez validace; secure alert_rising_threshold, potom prefs PrefKeys.notifRisingThreshold. Netransakční: první chyba zastaví zrcadlení, druhá ponechá secure zápis, false prefs se ignoruje.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-65e62298e0d877c3"></a>
### `UserSettingsService.getAlertFallingThreshold`

**ID:** `SYMBOL-65e62298e0d877c3` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:795`

```dart
Future<double> getAlertFallingThreshold()
```

Načte trezorový práh pro hranici při klesání.

**Vstupy, výsledek, účinky a meze:** double.tryParse alert_falling_threshold, chyba/null →4,5 mmol/L. Nevaliduje NaN ani rozsah. BackgroundCgmService čte jiné kanonické úložiště prefs notifFallingThreshold.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-6de416f7f332dc27"></a>
### `UserSettingsService.setAlertFallingThreshold`

**ID:** `SYMBOL-6de416f7f332dc27` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:802`

```dart
Future<void> setAlertFallingThreshold(double value)
```

Uloží práh pro hranici při klesání do obou místních úložišť.

**Vstupy, výsledek, účinky a meze:** mmol/L bez validace; secure alert_falling_threshold, potom prefs PrefKeys.notifFallingThreshold. Netransakční: první chyba zastaví zrcadlení, druhá ponechá secure zápis, false prefs se ignoruje.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-88f9a924f02f6c43"></a>
### `UserSettingsService.wasLoggedIn`

**ID:** `SYMBOL-88f9a924f02f6c43` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:817`

```dart
Future<bool> wasLoggedIn()
```

Načte paměť předchozího přihlášení.

**Vstupy, výsledek, účinky a meze:** Trezor was_logged_in: jen přesný text true → true, jinak false. Pomocná značka přihlášení, ne platnost tokenu nebo dostupnost serveru. _safeRead chyba působí jako null.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-589124c1a14e2010"></a>
### `UserSettingsService.setWasLoggedIn`

**ID:** `SYMBOL-589124c1a14e2010` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:822`

```dart
Future<void> setWasLoggedIn(bool value)
```

Uloží paměť předchozího přihlášení.

**Vstupy, výsledek, účinky a meze:** Textový zápis klíče was_logged_in. Pomocná značka přihlášení, ne platnost tokenu nebo dostupnost serveru. Bez další validace, automatického UI oznámení či serverové synchronizace; chyba zápisu se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-9041e17d82c97e03"></a>
### `UserSettingsService.isNotificationsEnabled`

**ID:** `SYMBOL-9041e17d82c97e03` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:828`

```dart
Future<bool> isNotificationsEnabled()
```

Načte globální místní volbu oznámení.

**Vstupy, výsledek, účinky a meze:** Trezor notifications_enabled: jen přesný text true → true, jinak false. Trezorový klíč; stejnojmenné prefs jsou jiné úložiště. Tento setter je nezrcadlí a nezískává oprávnění Androidu. _safeRead chyba působí jako null.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-2e9affaad2888724"></a>
### `UserSettingsService.setNotificationsEnabled`

**ID:** `SYMBOL-2e9affaad2888724` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:833`

```dart
Future<void> setNotificationsEnabled(bool value)
```

Uloží globální místní volbu oznámení.

**Vstupy, výsledek, účinky a meze:** Textový zápis klíče notifications_enabled. Trezorový klíč; stejnojmenné prefs jsou jiné úložiště. Tento setter je nezrcadlí a nezískává oprávnění Androidu. Bez další validace, automatického UI oznámení či serverové synchronizace; chyba zápisu se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-3a74094de1bfe519"></a>
### `UserSettingsService.isPostMealThresholdPending`

**ID:** `SYMBOL-3a74094de1bfe519` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:860`

```dart
static bool isPostMealThresholdPending(SharedPreferences prefs)
```

Zjistí, zda práh po jídle čeká na odeslání.

**Vstupy, výsledek, účinky a meze:** Z předaných prefs čte post_meal_threshold_pending, absence →false. Chybný typ může vyhodit. Používají UI notifikací, PostMealCheckService a AppSettingsSyncService.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-5358475d5152d779"></a>
### `UserSettingsService.pushPostMealThreshold`

**ID:** `SYMBOL-5358475d5152d779` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:863`

```dart
static Future<bool> pushPostMealThreshold(
    SharedPreferences prefs,
    double value,
    Future<void> Function(Map<String, dynamic> fields) put,
  )
```

Uloží lokální práh po jídle, označí čekání a pokusí se odeslat změnu.

**Vstupy, výsledek, účinky a meze:** Hodnotu mmol/L zapíše do post_meal_threshold, pending=true, pak _sendPostMealThreshold přes callback put. Nevaliduje číslo, ignoruje false prefs; výjimky lokálních zápisů se šíří navzdory komentáři nikdy nehází.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-9d39b10c91e7fae6"></a>
### `UserSettingsService.flushPendingPostMealThreshold`

**ID:** `SYMBOL-9d39b10c91e7fae6` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:879`

```dart
static Future<bool> flushPendingPostMealThreshold(
    SharedPreferences prefs,
    Future<void> Function(Map<String, dynamic> fields) put,
  )
```

Odešle uloženou čekající hodnotu prahu po jídle.

**Vstupy, výsledek, účinky a meze:** Bez pending vrací false bez práce. Pending bez hodnoty smaže značku a vrátí false; jinak _sendPostMealThreshold. Chyby prefs se nezachytí. false tedy nemusí znamenat selhání sítě.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-4243b79620ee32b6"></a>
### `UserSettingsService._sendPostMealThreshold`

**ID:** `SYMBOL-4243b79620ee32b6` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:895`

```dart
static Future<bool> _sendPostMealThreshold(
    SharedPreferences prefs,
    double value,
    Future<void> Function(Map<String, dynamic> fields) put,
  )
```

Odešle práh a odstraní čekání jen při stále stejné místní hodnotě.

**Vstupy, výsledek, účinky a meze:** put mapy post_meal_threshold:value; výjimka put →false a diagnostika. Po úspěchu rozdíl současné local vůči value <1e-9 →remove pending, jinak novější změnu zachová. true potvrzuje callback, ne úspěch prefs remove; výjimka prefs se šíří. Bez revize, zámku či generace účtu.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-00548818765296c0"></a>
### `UserSettingsService.resolvePostMealThreshold`

**ID:** `SYMBOL-00548818765296c0` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:915`

```dart
static double resolvePostMealThreshold(
    SharedPreferences prefs, {
    double? serverValue,
  })
```

Vybere práh pro zobrazení bez zahození čekající místní změny.

**Vstupy, výsledek, účinky a meze:** Pending a local!=null →local, jinak serverValue ?? local ??10 mmol/L. Bez validace NaN/nuly a bez zápisu; používá loader stránky notifikací.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-35300dcbcbcc675d"></a>
### `UserSettingsService.getLastSyncError`

**ID:** `SYMBOL-35300dcbcbcc675d` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:931`

```dart
Future<String> getLastSyncError()
```

Načte chybový text poslední synchronizace.

**Vstupy, výsledek, účinky a meze:** Trezor last_sync_error: null → prázdný text. Bez redakce a expirace; clearSyncCursors jej nemaže. _safeRead chyba působí jako null.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-0f0dabae23180cfc"></a>
### `UserSettingsService.setLastSyncError`

**ID:** `SYMBOL-0f0dabae23180cfc` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:935`

```dart
Future<void> setLastSyncError(String error)
```

Uloží chybový text poslední synchronizace.

**Vstupy, výsledek, účinky a meze:** Textový zápis klíče last_sync_error. Bez redakce a expirace; clearSyncCursors jej nemaže. Bez další validace, automatického UI oznámení či serverové synchronizace; chyba zápisu se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-e08102921ddb6762"></a>
### `UserSettingsService.getLastSyncAttempt`

**ID:** `SYMBOL-e08102921ddb6762` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:943`

```dart
Future<DateTime?> getLastSyncAttempt()
```

Vrátí čas pro pokus synchronizace bez ohledu na výsledek.

**Vstupy, výsledek, účinky a meze:** Trezor last_sync_attempt přes _safeRead a DateTime.tryParse; chybějící/vadný text →null, bez kontroly budoucnosti. SyncService/diagnostika; hodnota se neodvozuje z ostatních značek.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-6013c1dfaf99910e"></a>
### `UserSettingsService.setLastSyncAttempt`

**ID:** `SYMBOL-6013c1dfaf99910e` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:948`

```dart
Future<void> setLastSyncAttempt(DateTime value)
```

Zaznamená čas pro pokus synchronizace bez ohledu na výsledek.

**Vstupy, výsledek, účinky a meze:** DateTime → UTC ISO8601 text v last_sync_attempt. Bez monotónní kontroly nebo transakce s daty; správné pořadí zajišťuje volající synchronizace. Zápis může vyhodit.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-c0ada082cfb6744a"></a>
### `UserSettingsService.getLastPartialSync`

**ID:** `SYMBOL-c0ada082cfb6744a` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:955`

```dart
Future<DateTime?> getLastPartialSync()
```

Vrátí čas pro částečně neúspěšný dokončený cyklus.

**Vstupy, výsledek, účinky a meze:** Trezor last_partial_sync přes _safeRead a DateTime.tryParse; chybějící/vadný text →null, bez kontroly budoucnosti. SyncService/diagnostika; hodnota se neodvozuje z ostatních značek.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-a1994d51b9198b26"></a>
### `UserSettingsService.setLastPartialSync`

**ID:** `SYMBOL-a1994d51b9198b26` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:960`

```dart
Future<void> setLastPartialSync(DateTime value)
```

Zaznamená čas pro částečně neúspěšný dokončený cyklus.

**Vstupy, výsledek, účinky a meze:** DateTime → UTC ISO8601 text v last_partial_sync. Bez monotónní kontroly nebo transakce s daty; správné pořadí zajišťuje volající synchronizace. Zápis může vyhodit.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-c8c3de45a179ea13"></a>
### `UserSettingsService.setLibre3SensorUid`

**ID:** `SYMBOL-c8c3de45a179ea13` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:969`

```dart
Future<void> setLibre3SensorUid(String uidHex)
```

Uloží UID Libre 3 v hexadecimálním textu.

**Vstupy, výsledek, účinky a meze:** Text verbatim do libre3_sensor_uid bez kontroly hex/JSON/adresy či přihlášení. Žádná síť; chyby trezoru se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-1f751da16eb336f0"></a>
### `UserSettingsService.getLibre3SensorUid`

**ID:** `SYMBOL-1f751da16eb336f0` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:973`

```dart
Future<String?> getLibre3SensorUid()
```

Načte UID Libre 3 v hexadecimálním textu.

**Vstupy, výsledek, účinky a meze:** Trezor libre3_sensor_uid přes _safeRead; text včetně prázdného, null při absenci/chybě. Formát a platnost neověřuje; interpretaci řeší senzorová služba nebo DashboardLayoutStore.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-ee6e0d451a45bc7c"></a>
### `UserSettingsService.setLibre3PatchInfo`

**ID:** `SYMBOL-ee6e0d451a45bc7c` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:977`

```dart
Future<void> setLibre3PatchInfo(String patchInfoHex)
```

Uloží patch informace Libre 3.

**Vstupy, výsledek, účinky a meze:** Text verbatim do libre3_patch_info bez kontroly hex/JSON/adresy či přihlášení. Žádná síť; chyby trezoru se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-47fce6fc6a9390ab"></a>
### `UserSettingsService.getLibre3PatchInfo`

**ID:** `SYMBOL-47fce6fc6a9390ab` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:981`

```dart
Future<String?> getLibre3PatchInfo()
```

Načte patch informace Libre 3.

**Vstupy, výsledek, účinky a meze:** Trezor libre3_patch_info přes _safeRead; text včetně prázdného, null při absenci/chybě. Formát a platnost neověřuje; interpretaci řeší senzorová služba nebo DashboardLayoutStore.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-e5aff7f584a9c490"></a>
### `UserSettingsService.getOrCreateLibre3AccountId`

**ID:** `SYMBOL-e5aff7f584a9c490` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:987`

```dart
Future<int> getOrCreateLibre3AccountId()
```

Načte nebo vytvoří číselnou identitu místní vazby Libre 3.

**Vstupy, výsledek, účinky a meze:** Existující text přes int.parse (vadný vyhodí); null → DateTime.now().microsecondsSinceEpoch & 0xFFFFFFFF, uloží a vrátí. Není kryptograficky náhodné ani ID účtu backendu. Souběh a chyba _safeRead mohou vytvořit novou hodnotu.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-a7c66102bc54e9be"></a>
### `UserSettingsService.getLibre3AccountId`

**ID:** `SYMBOL-a7c66102bc54e9be` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1002`

```dart
Future<int?> getLibre3AccountId()
```

Vrátí uložené ID Libre 3 bez vytváření.

**Vstupy, výsledek, účinky a meze:** null →null, jinak int.parse bez kontroly 32bitového rozsahu; vadný text vyhodí FormatException.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-ab35beb4335668a7"></a>
### `UserSettingsService.setLibre3AccountId`

**ID:** `SYMBOL-ab35beb4335668a7` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1007`

```dart
Future<void> setLibre3AccountId(int accountId)
```

Zapíše místní ID vazby Libre 3.

**Vstupy, výsledek, účinky a meze:** Int jako text bez kontroly rozsahu, sítě nebo vlastnictví senzoru; zápis může selhat.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-d5525ccc6d662d16"></a>
### `UserSettingsService.setLibre3BlePin`

**ID:** `SYMBOL-d5525ccc6d662d16` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1015`

```dart
Future<void> setLibre3BlePin(String blePinHex)
```

Uloží BLE PIN Libre 3.

**Vstupy, výsledek, účinky a meze:** Text verbatim do libre3_ble_pin bez kontroly hex/JSON/adresy či přihlášení. Žádná síť; chyby trezoru se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-9b9d44803883ee58"></a>
### `UserSettingsService.getLibre3BlePin`

**ID:** `SYMBOL-9b9d44803883ee58` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1020`

```dart
Future<String?> getLibre3BlePin()
```

Načte BLE PIN Libre 3.

**Vstupy, výsledek, účinky a meze:** Trezor libre3_ble_pin přes _safeRead; text včetně prázdného, null při absenci/chybě. Formát a platnost neověřuje; interpretaci řeší senzorová služba nebo DashboardLayoutStore.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-4708a3aea4082549"></a>
### `UserSettingsService.setLibre3BleAddress`

**ID:** `SYMBOL-4708a3aea4082549` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1024`

```dart
Future<void> setLibre3BleAddress(String bleAddress)
```

Uloží BLE adresu Libre 3.

**Vstupy, výsledek, účinky a meze:** Text verbatim do libre3_ble_address bez kontroly hex/JSON/adresy či přihlášení. Žádná síť; chyby trezoru se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-40ca4e1cde034a0c"></a>
### `UserSettingsService.getLibre3BleAddress`

**ID:** `SYMBOL-40ca4e1cde034a0c` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1029`

```dart
Future<String?> getLibre3BleAddress()
```

Načte BLE adresu Libre 3.

**Vstupy, výsledek, účinky a meze:** Trezor libre3_ble_address přes _safeRead; text včetně prázdného, null při absenci/chybě. Formát a platnost neověřuje; interpretaci řeší senzorová služba nebo DashboardLayoutStore.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-375aac96e57c0123"></a>
### `UserSettingsService.setLibre2PlusSensorUid`

**ID:** `SYMBOL-375aac96e57c0123` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1035`

```dart
Future<void> setLibre2PlusSensorUid(String uidHex)
```

Uloží UID Libre 2 Plus.

**Vstupy, výsledek, účinky a meze:** Text verbatim do libre2plus_sensor_uid bez kontroly hex/JSON/adresy či přihlášení. Žádná síť; chyby trezoru se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-85d4c50ebb4231d0"></a>
### `UserSettingsService.getLibre2PlusSensorUid`

**ID:** `SYMBOL-85d4c50ebb4231d0` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1039`

```dart
Future<String?> getLibre2PlusSensorUid()
```

Načte UID Libre 2 Plus.

**Vstupy, výsledek, účinky a meze:** Trezor libre2plus_sensor_uid přes _safeRead; text včetně prázdného, null při absenci/chybě. Formát a platnost neověřuje; interpretaci řeší senzorová služba nebo DashboardLayoutStore.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-f7c61f278ea4f77d"></a>
### `UserSettingsService.setLibre2PlusPatchInfo`

**ID:** `SYMBOL-f7c61f278ea4f77d` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1043`

```dart
Future<void> setLibre2PlusPatchInfo(String patchInfoHex)
```

Uloží patch informace Libre 2 Plus.

**Vstupy, výsledek, účinky a meze:** Text verbatim do libre2plus_patch_info bez kontroly hex/JSON/adresy či přihlášení. Žádná síť; chyby trezoru se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-f8ba241a8369d0ea"></a>
### `UserSettingsService.getLibre2PlusPatchInfo`

**ID:** `SYMBOL-f8ba241a8369d0ea` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1047`

```dart
Future<String?> getLibre2PlusPatchInfo()
```

Načte patch informace Libre 2 Plus.

**Vstupy, výsledek, účinky a meze:** Trezor libre2plus_patch_info přes _safeRead; text včetně prázdného, null při absenci/chybě. Formát a platnost neověřuje; interpretaci řeší senzorová služba nebo DashboardLayoutStore.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-88adb9c585ea600d"></a>
### `UserSettingsService.setLibre2PlusBleAddress`

**ID:** `SYMBOL-88adb9c585ea600d` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1051`

```dart
Future<void> setLibre2PlusBleAddress(String bleAddress)
```

Uloží BLE adresu Libre 2 Plus.

**Vstupy, výsledek, účinky a meze:** Text verbatim do libre2plus_ble_address bez kontroly hex/JSON/adresy či přihlášení. Žádná síť; chyby trezoru se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-c7da97611da4ad30"></a>
### `UserSettingsService.getLibre2PlusBleAddress`

**ID:** `SYMBOL-c7da97611da4ad30` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1055`

```dart
Future<String?> getLibre2PlusBleAddress()
```

Načte BLE adresu Libre 2 Plus.

**Vstupy, výsledek, účinky a meze:** Trezor libre2plus_ble_address přes _safeRead; text včetně prázdného, null při absenci/chybě. Formát a platnost neověřuje; interpretaci řeší senzorová služba nebo DashboardLayoutStore.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-5293c14ac068d6a6"></a>
### `UserSettingsService.getPenConfigs`

**ID:** `SYMBOL-5293c14ac068d6a6` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1074`

```dart
Future<List<PenConfig>> getPenConfigs()
```

Načte úplný seznam místně přiřazených per.

**Vstupy, výsledek, účinky a meze:** pen_configs JSON List, každý prvek přes PenConfig.fromJson. Absence/prázdný/vadný vstup či jediný vadný prvek → celý prázdný seznam. NFC, zásoby, UI a PenConfigSyncService tak nepoznají nečitelnost od žádných per.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-edf53a108821f5cd"></a>
### `UserSettingsService.getPenConfigs.@map:1`

**ID:** `SYMBOL-edf53a108821f5cd` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1080`

```dart
(e)
```

Převede prvek seznamu na penovou konfiguraci.

**Vstupy, výsledek, účinky a meze:** Cast Map<String,dynamic> a PenConfig.fromJson; chyba jednoho záznamu vede přes catch nadřazené metody k zahození celého seznamu.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-e99e722ffa554eaa"></a>
### `UserSettingsService.setPenConfigs`

**ID:** `SYMBOL-e99e722ffa554eaa` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1087`

```dart
Future<void> setPenConfigs(List<PenConfig> configs)
```

Uloží seznam per a ohlásí změnu zálohovací službě.

**Vstupy, výsledek, účinky a meze:** toJson seznam →jsonEncode→await secure write. Pak synchronní onPenConfigsChanged, jeho synchronní chybu zachytí. Chyba serializace/zápisu se šíří. Void hook nepotvrzuje dokončenou serverovou synchronizaci.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-fde95a345bf42d17"></a>
### `UserSettingsService.setPenConfigs.@map:1`

**ID:** `SYMBOL-fde95a345bf42d17` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1088`

```dart
(c)
```

Serializuje jednu místní konfiguraci pera.

**Vstupy, výsledek, účinky a meze:** Volá PenConfig.toJson, nikoli serverové PenConfigSyncService.toWire; místní pole nejsou automaticky všechna obnovitelná ze serveru.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-917cddd41cbd8a2a"></a>
### `UserSettingsService.addPenConfig`

**ID:** `SYMBOL-917cddd41cbd8a2a` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1099`

```dart
Future<void> addPenConfig(PenConfig config)
```

Nahradí všechna pera stejného ID a vloží nové na konec.

**Vstupy, výsledek, účinky a meze:** Načtení celého seznamu, removeWhere penId, add config, setPenConfigs. Bez zámku/revize; souběžné změny se mohou přepsat.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-bd9fcd9d92adcc2d"></a>
### `UserSettingsService.addPenConfig.@removeWhere:1`

**ID:** `SYMBOL-bd9fcd9d92adcc2d` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1102`

```dart
(c)
```

Vybere konfigurace stejného ID pro nahrazení.

**Vstupy, výsledek, účinky a meze:** Přesná rovnost c.penId==config.penId; bez normalizace, odstraní i více duplicit.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-98a0970898ca187a"></a>
### `UserSettingsService.removePenConfig`

**ID:** `SYMBOL-98a0970898ca187a` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1107`

```dart
Future<void> removePenConfig(String penId)
```

Odstraní místní pero, zkusí uklidit automatický prostřik a ohlásí tombstone.

**Vstupy, výsledek, účinky a meze:** Po filtrování setPenConfigs včetně change hooku; pak odděleně catch removePenAutoPrimeSettings a onPenConfigRemoved. Chyba prvního zápisu ukončí vše. Watermark, dluh a značky dávek zde nemaže; hook není potvrzená serverová operace.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-3b3c088c0bc4f328"></a>
### `UserSettingsService.removePenConfig.@removeWhere:1`

**ID:** `SYMBOL-3b3c088c0bc4f328` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1109`

```dart
(c)
```

Vybere všechna přesně shodná penId k odstranění.

**Vstupy, výsledek, účinky a meze:** Přesná rovnost bez normalizace; nemaže dávky, pouze filtruje paměťový seznam.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-8e306f80b5907d10"></a>
### `UserSettingsService.getPenDoseWatermarks`

**ID:** `SYMBOL-8e306f80b5907d10` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1135`

```dart
Future<Map<String, int>> getPenDoseWatermarks()
```

Načte hranice inkrementálního NFC čtení jednotlivých per.

**Vstupy, výsledek, účinky a meze:** JSON mapa serial→epoch ms, int či celočíselný text přijme, jiné hodnoty přeskočí. Záporné/budoucí časy a prázdné klíče neomezuje; vadná mapa →{}.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-dfcb8e99565a48b9"></a>
### `UserSettingsService.getPenDoseWatermarks.@forEach:1`

**ID:** `SYMBOL-dfcb8e99565a48b9` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1142`

```dart
(serial, value)
```

Vybere parsovatelnou hranici jednoho pera.

**Vstupy, výsledek, účinky a meze:** Int přímo, jinak int.tryParse interpolovaného textu; nenulový výsledek zapíše do výsledku. Neprokazuje skutečný import dávek.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-59796a5e5b35ee83"></a>
### `UserSettingsService.setPenDoseWatermark`

**ID:** `SYMBOL-59796a5e5b35ee83` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1152`

```dart
Future<void> setPenDoseWatermark(String serial, int doseTsMs)
```

Posune hranici NFC čtení vpřed při sekvenčních zápisech.

**Vstupy, výsledek, účinky a meze:** Prázdné serial →nic. Načte mapu, existing default 0; doseTsMs<=existing ignoruje, jinak uloží. Volat až po uložení dávek. Bez zámku: souběžný starší zápis může snížit hranici nebo přepsat jiné pero.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-890d49d2db146a30"></a>
### `UserSettingsService.getPenPendingDeducts`

**ID:** `SYMBOL-890d49d2db146a30` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1176`

```dart
Future<Map<String, double>> getPenPendingDeducts()
```

Načte kladné dluhy skladového odečtu náplní.

**Vstupy, výsledek, účinky a meze:** pen_pending_deduct mapa serial→U. Num/text převede double a přijme >0, bez isFinite; vadná celá mapa →{}. Nejde o další podanou dávku.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-5dd48c069ff6504b"></a>
### `UserSettingsService.getPenPendingDeducts.@forEach:1`

**ID:** `SYMBOL-5dd48c069ff6504b` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1183`

```dart
(serial, value)
```

Ponechá kladné parsovatelné jednotky dluhu.

**Vstupy, výsledek, účinky a meze:** Num.toDouble nebo double.tryParse; >0 přijme i kladné nekonečno, vyřadí NaN/0/záporné. Další JSON zápis nemusí nekonečno přijmout.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-34bdb3752cfaee63"></a>
### `UserSettingsService.getPenPendingDeduct`

**ID:** `SYMBOL-34bdb3752cfaee63` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1193`

```dart
Future<double> getPenPendingDeduct(String serial)
```

Vrátí dluh odečtu pro jedno pero.

**Vstupy, výsledek, účinky a meze:** Prázdný serial nebo chybějící položka →0 U, jinak getPenPendingDeducts. Nejde o aktuální obsah náplně.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-91446977957bd442"></a>
### `UserSettingsService.setPenPendingDeduct`

**ID:** `SYMBOL-91446977957bd442` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1200`

```dart
Future<void> setPenPendingDeduct(String serial, double units)
```

Nastaví nebo odstraní dluh odečtu pera.

**Vstupy, výsledek, účinky a meze:** Prázdné serial ignoruje; units<=0 odstraní, ostatní do celé JSON mapy. NaN/nekonečno mohou způsobit chybu serializace. Bez zámku a atomické vazby na dávku/náplň.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-3f57de11119cdae5"></a>
### `UserSettingsService.addPenPendingDeduct`

**ID:** `SYMBOL-3f57de11119cdae5` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1215`

```dart
Future<void> addPenPendingDeduct(String serial, double deltaUnits)
```

Přičte neprovedené jednotky skladového odečtu.

**Vstupy, výsledek, účinky a meze:** Prázdné serial/delta<=0 ignoruje, jinak čte cur a volá setPenPendingDeduct(cur+delta). Neatomický součet; NFC/InsulinCartridgeService řídí výsledek původního odečtu.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-aec6b6186c1359dd"></a>
### `UserSettingsService.getAllPenAutoPrimeSettings`

**ID:** `SYMBOL-aec6b6186c1359dd` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1227`

```dart
Future<Map<String, PenAutoPrimeSettings>> getAllPenAutoPrimeSettings()
```

Načte místní pravidla automatického prostřiku per.

**Vstupy, výsledek, účinky a meze:** JSON mapa pen_auto_prime; prázdné serial/nemapovou hodnotu přeskočí, jinak fromJson normalizuje. Jediná výjimka parseru zahodí celý výsledek na {}; další getter pak vrátí off.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-8a1c78219e908400"></a>
### `UserSettingsService.getAllPenAutoPrimeSettings.@forEach:1`

**ID:** `SYMBOL-8a1c78219e908400` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1234`

```dart
(serial, value)
```

Převede jedno pravidlo pera z JSON mapy.

**Vstupy, výsledek, účinky a meze:** Prázdné serial/nemapovou hodnotu přeskočí, jinak Map<String,dynamic>.from a PenAutoPrimeSettings.fromJson. Catch je až kolem celé mapy.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-3e8a34adde746b57"></a>
### `UserSettingsService.getPenAutoPrimeSettings`

**ID:** `SYMBOL-3e8a34adde746b57` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1246`

```dart
Future<PenAutoPrimeSettings> getPenAutoPrimeSettings(String serial)
```

Vrátí pravidlo konkrétního pera nebo vypnutý default.

**Vstupy, výsledek, účinky a meze:** Prázdný/neznámý serial →PenAutoPrimeSettings.off; jinak načtené normalizované pravidlo. Používá automatický prostřik; volba sama není klinickým doporučením.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-e0edf4085e081c89"></a>
### `UserSettingsService.setPenAutoPrimeSettings`

**ID:** `SYMBOL-e0edf4085e081c89` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1253`

```dart
Future<void> setPenAutoPrimeSettings(
    String serial,
    PenAutoPrimeSettings settings,
  )
```

Uloží normalizované pravidlo prostřiku jednoho pera.

**Vstupy, výsledek, účinky a meze:** Prázdné serial ignoruje, settings.normalized vloží do celé načtené JSON mapy. Jen trezor, bez serverové zálohy, zámku nebo change hooku; chyba zápisu se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-4f51250fbd1382a6"></a>
### `UserSettingsService.setPenAutoPrimeSettings.@map:1`

**ID:** `SYMBOL-4f51250fbd1382a6` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1264`

```dart
(k, v)
```

Převede pravidla per do map pro uložení.

**Vstupy, výsledek, účinky a meze:** MapEntry stejného serial a v.toJson; nově přidaná hodnota již normalized. Neoznačuje žádné dávky.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-bda835bbbaff9019"></a>
### `UserSettingsService.removePenAutoPrimeSettings`

**ID:** `SYMBOL-bda835bbbaff9019` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1269`

```dart
Future<void> removePenAutoPrimeSettings(String serial)
```

Zapomene pravidlo prostřiku odebraného pera.

**Vstupy, výsledek, účinky a meze:** Prázdné/neexistující serial →bez zápisu; jinak celou zbylou mapu uloží. Volá removePenConfig; při chybě může původní pravidlo zůstat.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-5a445b79ac266c62"></a>
### `UserSettingsService.removePenAutoPrimeSettings.@map:1`

**ID:** `SYMBOL-5a445b79ac266c62` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1278`

```dart
(k, v)
```

Serializuje zbylá pravidla per po odstranění.

**Vstupy, výsledek, účinky a meze:** MapEntry serial/toJson bez dalších účinků nebo změny dávkových záznamů.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-aca9aa2f4a950d3e"></a>
### `UserSettingsService.getPenAutoPrimeMarks`

**ID:** `SYMBOL-aca9aa2f4a950d3e` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1283`

```dart
Future<Map<String, String>> getPenAutoPrimeMarks()
```

Načte značky automatického prostřiku a ručního vrácení dávek.

**Vstupy, výsledek, účinky a meze:** pen_auto_prime_marks: neprázdné UUID a libovolné String, bez kontroly enum auto/reverted a bez limitu při čtení. Vadná mapa →{}.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-b485c825c097a4b1"></a>
### `UserSettingsService.getPenAutoPrimeMarks.@forEach:1`

**ID:** `SYMBOL-b485c825c097a4b1` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1290`

```dart
(uuid, value)
```

Filtruje tvar značky dávky.

**Vstupy, výsledek, účinky a meze:** Neprázdné UUID a String včetně prázdného/neznámého stavu přijme; význam řeší spotřebitel pravidla.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-58b27b08178b1a2e"></a>
### `UserSettingsService.setPenAutoPrimeMark`

**ID:** `SYMBOL-58b27b08178b1a2e` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1299`

```dart
Future<void> setPenAutoPrimeMark(String localUuid, String? state)
```

Uloží nebo smaže značku dávky a omezí mapu na 500 položek.

**Vstupy, výsledek, účinky a meze:** Prázdné UUID ignoruje; klíč odstraní, nenulový state vloží na konec, nad 500 odstraní první klíče. Pořadí zápisů, nikoli čas dávky. Bez validace stavu/zámku; staré reverted se mohou vytlačit.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-307a2ef09b4cb0e7"></a>
### `UserSettingsService.getLluEmail`

**ID:** `SYMBOL-307a2ef09b4cb0e7` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1317`

```dart
Future<String?> getLluEmail()
```

Načte email LibreLinkUp.

**Vstupy, výsledek, účinky a meze:** Trezor llu_email přes _safeRead; text včetně prázdného, null při absenci/chybě. Formát a platnost neověřuje; interpretaci řeší senzorová služba nebo DashboardLayoutStore.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-b2a3bc20371e1e82"></a>
### `UserSettingsService.setLluEmail`

**ID:** `SYMBOL-b2a3bc20371e1e82` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1319`

```dart
Future<void> setLluEmail(String email)
```

Uloží email LibreLinkUp.

**Vstupy, výsledek, účinky a meze:** Text verbatim do llu_email bez kontroly hex/JSON/adresy či přihlášení. Žádná síť; chyby trezoru se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-076e33f8a678dbce"></a>
### `UserSettingsService.getLluPassword`

**ID:** `SYMBOL-076e33f8a678dbce` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1322`

```dart
Future<String?> getLluPassword()
```

Načte heslo LibreLinkUp.

**Vstupy, výsledek, účinky a meze:** Trezor llu_password přes _safeRead; text včetně prázdného, null při absenci/chybě. Formát a platnost neověřuje; interpretaci řeší senzorová služba nebo DashboardLayoutStore.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-a286264a05a86abc"></a>
### `UserSettingsService.setLluPassword`

**ID:** `SYMBOL-a286264a05a86abc` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1325`

```dart
Future<void> setLluPassword(String password)
```

Uloží heslo LibreLinkUp.

**Vstupy, výsledek, účinky a meze:** Text verbatim do llu_password bez kontroly hex/JSON/adresy či přihlášení. Žádná síť; chyby trezoru se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-2527732b98a97d27"></a>
### `UserSettingsService.getConnectionMode`

**ID:** `SYMBOL-2527732b98a97d27` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1328`

```dart
Future<String> getConnectionMode()
```

Načte režim spojení senzoru.

**Vstupy, výsledek, účinky a meze:** Trezor connection_mode: null → auto. auto/ble/libreApi jsou konvence, ne zde kontrolovaný whitelist. LLU úklid režim zachová. _safeRead chyba působí jako null.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-1451803548cc27dc"></a>
### `UserSettingsService.setConnectionMode`

**ID:** `SYMBOL-1451803548cc27dc` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1334`

```dart
Future<void> setConnectionMode(String mode)
```

Uloží režim spojení senzoru.

**Vstupy, výsledek, účinky a meze:** Textový zápis klíče connection_mode. auto/ble/libreApi jsou konvence, ne zde kontrolovaný whitelist. LLU úklid režim zachová. Bez další validace, automatického UI oznámení či serverové synchronizace; chyba zápisu se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-5664b0f9c8664f53"></a>
### `UserSettingsService.clearLluCredentials`

**ID:** `SYMBOL-5664b0f9c8664f53` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1337`

```dart
Future<void> clearLluCredentials()
```

Smaže místní přihlášení LibreLinkUp.

**Vstupy, výsledek, účinky a meze:** Sekvenční delete email/password, první chyba přeruší druhý. ConnectionMode i senzorová data zachová; nezastaví sama polling ani neodvolá vzdálenou relaci.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-5a7144de5414316c"></a>
### `UserSettingsService.getDexcomUsername`

**ID:** `SYMBOL-5a7144de5414316c` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1346`

```dart
Future<String?> getDexcomUsername()
```

Načte přihlašovací jméno Dexcom Share.

**Vstupy, výsledek, účinky a meze:** Trezor dexcom_username přes _safeRead; text včetně prázdného, null při absenci/chybě. Formát a platnost neověřuje; interpretaci řeší senzorová služba nebo DashboardLayoutStore.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-5a6b64e415d60696"></a>
### `UserSettingsService.setDexcomUsername`

**ID:** `SYMBOL-5a6b64e415d60696` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1348`

```dart
Future<void> setDexcomUsername(String username)
```

Uloží přihlašovací jméno Dexcom Share.

**Vstupy, výsledek, účinky a meze:** Text verbatim do dexcom_username bez kontroly hex/JSON/adresy či přihlášení. Žádná síť; chyby trezoru se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-e0be9ae689a64efa"></a>
### `UserSettingsService.getDexcomPassword`

**ID:** `SYMBOL-e0be9ae689a64efa` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1351`

```dart
Future<String?> getDexcomPassword()
```

Načte heslo Dexcom Share.

**Vstupy, výsledek, účinky a meze:** Trezor dexcom_password přes _safeRead; text včetně prázdného, null při absenci/chybě. Formát a platnost neověřuje; interpretaci řeší senzorová služba nebo DashboardLayoutStore.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-01964c382e7798eb"></a>
### `UserSettingsService.setDexcomPassword`

**ID:** `SYMBOL-01964c382e7798eb` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1354`

```dart
Future<void> setDexcomPassword(String password)
```

Uloží heslo Dexcom Share.

**Vstupy, výsledek, účinky a meze:** Text verbatim do dexcom_password bez kontroly hex/JSON/adresy či přihlášení. Žádná síť; chyby trezoru se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-39e96dc42a4d8a4e"></a>
### `UserSettingsService.getDexcomRegion`

**ID:** `SYMBOL-39e96dc42a4d8a4e` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1357`

```dart
Future<String> getDexcomRegion()
```

Načte oblast Dexcom Share.

**Vstupy, výsledek, účinky a meze:** Trezor dexcom_region: null → ous. ous/us/jp zde nejsou vynuceny; používá Dexcom připojení. _safeRead chyba působí jako null.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-2815a715f23e2fd0"></a>
### `UserSettingsService.setDexcomRegion`

**ID:** `SYMBOL-2815a715f23e2fd0` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1361`

```dart
Future<void> setDexcomRegion(String region)
```

Uloží oblast Dexcom Share.

**Vstupy, výsledek, účinky a meze:** Textový zápis klíče dexcom_region. ous/us/jp zde nejsou vynuceny; používá Dexcom připojení. Bez další validace, automatického UI oznámení či serverové synchronizace; chyba zápisu se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-6977d4e5e2629251"></a>
### `UserSettingsService.isDexcomConnected`

**ID:** `SYMBOL-6977d4e5e2629251` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1364`

```dart
Future<bool> isDexcomConnected()
```

Načte příznak připojení Dexcom.

**Vstupy, výsledek, účinky a meze:** Trezor dexcom_connected: jen přesný text true → true, jinak false. Lifecycle podle něj spouští polling; neprokazuje čerstvá měření. _safeRead chyba působí jako null.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-a257c1f4a0017649"></a>
### `UserSettingsService.setDexcomConnected`

**ID:** `SYMBOL-a257c1f4a0017649` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1368`

```dart
Future<void> setDexcomConnected(bool connected)
```

Uloží příznak připojení Dexcom.

**Vstupy, výsledek, účinky a meze:** Textový zápis klíče dexcom_connected. Lifecycle podle něj spouští polling; neprokazuje čerstvá měření. Bez další validace, automatického UI oznámení či serverové synchronizace; chyba zápisu se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-0de6835e1a94d115"></a>
### `UserSettingsService.clearDexcomCredentials`

**ID:** `SYMBOL-0de6835e1a94d115` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1373`

```dart
Future<void> clearDexcomCredentials()
```

Smaže místní přihlášení Dexcom a nastaví odpojení.

**Vstupy, výsledek, účinky a meze:** Delete username/password/region, pak write connected=false. První chyba přeruší další kroky; sama nepotvrzuje vzdálené odhlášení.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-5409d9a559da6c7e"></a>
### `UserSettingsService.isCgmSmoothingEnabled`

**ID:** `SYMBOL-5409d9a559da6c7e` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1382`

```dart
Future<bool> isCgmSmoothingEnabled()
```

Načte vyhlazení CGM grafu.

**Vstupy, výsledek, účinky a meze:** Trezor cgm_smoothing_enabled: jen přesný text false → false, jinak true. Prezentační volba, sama nemění záznamy glykémie ani alarmy. _safeRead chyba působí jako null.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-a6c31f6aa86b87c8"></a>
### `UserSettingsService.setCgmSmoothingEnabled`

**ID:** `SYMBOL-a6c31f6aa86b87c8` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1387`

```dart
Future<void> setCgmSmoothingEnabled(bool value)
```

Uloží vyhlazení CGM grafu.

**Vstupy, výsledek, účinky a meze:** Textový zápis klíče cgm_smoothing_enabled. Prezentační volba, sama nemění záznamy glykémie ani alarmy. Bez další validace, automatického UI oznámení či serverové synchronizace; chyba zápisu se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-03d36880ef9a5aaa"></a>
### `UserSettingsService.getDashboardLayoutRaw`

**ID:** `SYMBOL-03d36880ef9a5aaa` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1400`

```dart
Future<String?> getDashboardLayoutRaw()
```

Načte syrový JSON uspořádání přehledu.

**Vstupy, výsledek, účinky a meze:** Trezor dashboard_layout_v1 přes _safeRead; text včetně prázdného, null při absenci/chybě. Formát a platnost neověřuje; interpretaci řeší senzorová služba nebo DashboardLayoutStore.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-9949aaf598c2a4c8"></a>
### `UserSettingsService.setDashboardLayoutRaw`

**ID:** `SYMBOL-9949aaf598c2a4c8` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1403`

```dart
Future<void> setDashboardLayoutRaw(String value)
```

Uloží syrový JSON uspořádání přehledu.

**Vstupy, výsledek, účinky a meze:** Text verbatim do dashboard_layout_v1 bez kontroly hex/JSON/adresy či přihlášení. Žádná síť; chyby trezoru se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-99b36bc74d7fda01"></a>
### `UserSettingsService.getDashboardGarminSlotsRaw`

**ID:** `SYMBOL-99b36bc74d7fda01` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1407`

```dart
Future<String?> getDashboardGarminSlotsRaw()
```

Načte syrový JSON metrik Garmin v přehledu.

**Vstupy, výsledek, účinky a meze:** Trezor dashboard_garmin_slots_v1 přes _safeRead; text včetně prázdného, null při absenci/chybě. Formát a platnost neověřuje; interpretaci řeší senzorová služba nebo DashboardLayoutStore.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-5980ac86e463a783"></a>
### `UserSettingsService.setDashboardGarminSlotsRaw`

**ID:** `SYMBOL-5980ac86e463a783` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1411`

```dart
Future<void> setDashboardGarminSlotsRaw(String value)
```

Uloží syrový JSON metrik Garmin v přehledu.

**Vstupy, výsledek, účinky a meze:** Text verbatim do dashboard_garmin_slots_v1 bez kontroly hex/JSON/adresy či přihlášení. Žádná síť; chyby trezoru se šíří.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-da702f73d6ea0034"></a>
### `UserSettingsService.migrateLegacyThresholdKeys`

**ID:** `SYMBOL-da702f73d6ea0034` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1417`

```dart
Future<void> migrateLegacyThresholdKeys()
```

Jednorázově přenese starší prahy do kanonických alarmových předvoleb.

**Vstupy, výsledek, účinky a meze:** Hotový flag →nic. LOW secure→legacy prefs; HIGH secure alarm→secure target→legacy prefs; rising/falling jen secure. Filtr secure 2–30 mmol/L propustí NaN, legacy hodnoty nemají filtr. Přepíše i dnešní kanonickou hodnotu, pak flag hotovo. Výjimky zachytí, false zápisy ignoruje; _safeRead chyba může skončit hotovo bez obnovy. Neřeší enables ani signal loss.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

<a id="symbol-4013142b97c00820"></a>
### `UserSettingsService.migrateLegacyThresholdKeys.parseMmol`

**ID:** `SYMBOL-4013142b97c00820` · **Umístění:** `mobile/lib/core/services/user_settings_service.dart:1443`

```dart
double? parseMmol(String? raw)
```

Vybere parsovatelný starší práh v rozsahu 2–30 mmol/L.

**Vstupy, výsledek, účinky a meze:** null/nečíslo/<2/>30 →null, hranice přijme. NaN obejde obě srovnání a projde; mg/dL nepřepočítává. Jen helper migrace.

**Souvislosti:** [Úložiště, zrcadla, kurzory a souběh](../../technika/mistni-nastaveni.md); [serverová záloha](../../technika/obnova-nastaveni.md).

