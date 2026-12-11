# Řídicí stav Nastavení: úplná reference

[Reference](../README.md) · [Modulový výklad](../../technika/nastaveni-stav.md) · [Nastavení](../../uzivatel/nastaveni.md)

Všech 47 symbolů SettingsCubit a SettingsState. Původní moduly vykonány ve 35 scénářích s výslovnou náhradou Cubit/GetIt, LLU, profilu, autentizace, logování a úložišť; skutečný Flutter ani síť nebyly spuštěny.

## Modul `mobile/lib/presentation/pages/settings/settings_cubit.dart`

<a id="symbol-9aa49a8e695f4403"></a>
### `SettingsCubit`

**ID:** `SYMBOL-9aa49a8e695f4403` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:19`

```dart
class SettingsCubit
```

Řídí načítání a změny nastavení a propojuje je s místním uložením, zálohou a LLU.

**Vstupy, výsledek, účinky a meze:** Vlastní SettingsState a dočasnou dvojici LLU přihlášení; závislosti jsou injektované. Většina setterů nejdříve emituje stav, pak ukládá, bez rollbacku. Část metod je kompatibilní rozhraní bez ovladače v dnešní SettingsPage. Od commitu `5bc4eda02` (APK 1.48.0+64) nemá metodu odkladu upozornění.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-cca6ba8ce144248f"></a>
### `SettingsCubit.new`

**ID:** `SYMBOL-cca6ba8ce144248f` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:20`

```dart
SettingsCubit({
    required UserSettingsService settingsService,
    required AuthRepository authRepository,
    required AppSettingsNotifier appSettingsNotifier,
    required LibreLinkUpService lluService,
    required ProfileRepository profileRepository,
  })  : _settings = settingsService,
        _auth = authRepository,
        _appNotifier = appSettingsNotifier,
        _lluService = lluService,
        _profileRepo = profileRepository,
        super(const SettingsState())
```

Propojí službu nastavení, účet, vzhled, LLU a profil.

**Vstupy, výsledek, účinky a meze:** Pět povinných závislostí, počáteční const SettingsState. Konstruktor sám nenačítá; poskytovatel stránky následně volá loadSettings.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-eeb74ef638e88b9e"></a>
### `SettingsCubit.onChange`

**ID:** `SYMBOL-eeb74ef638e88b9e` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:39`

```dart
void onChange(Change<SettingsState> change)
```

Při změně nenačítajícího stavu naplánuje serverovou zálohu nastavení.

**Vstupy, výsledek, účinky a meze:** Volá super; nextState.isLoading=true přeskočí. Jinak při registrované AppSettingsSyncService zavolá pushDebounced, synchronní chybu zachytí. I konec loadSettings spouští plánování; sám nepotvrzuje úspěch zálohy.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-7c185e02ded07f52"></a>
### `SettingsCubit._logSettingChanged`

**ID:** `SYMBOL-7c185e02ded07f52` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:55`

```dart
void _logSettingChanged(String key, Object? value)
```

Předá vybrané diskrétní změny do aplikačního logu.

**Vstupy, výsledek, účinky a meze:** Při registrovaném AppEventLogger spustí unawaited log settings_changed s key/value. Catch pokrývá synchronní získání/spuštění, nikoli pozdější Future chybu. Používají hypo/hyper enabled, notifications_enabled a connection_mode. Současný AppEventLogger.log vlastní chyby insertu zachytí; není tím doložen produkční pád loggeru.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-712be6d4a73d0f2c"></a>
### `SettingsCubit.loadSettings`

**ID:** `SYMBOL-712be6d4a73d0f2c` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:72`

```dart
Future<void> loadSettings()
```

Sekvenčně načte místní hodnoty a sestaví kompletní stav formuláře.

**Vstupy, výsledek, účinky a meze:** Nejdříve isLoading=true, pak gettery UserSettingsService a aktuální lluService.isLoggedIn; nakonec nový SettingsState isLoading=false. Výjimky této metody nemají catch/finally, loading může zůstat. Bez generace účtu, isClosed kontrol a ochrany souběžných načtení. Od commitu `5bc4eda02` (APK 1.48.0+64) už nenačítá délku odkladu upozornění.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-b58c48d8ccbb2d17"></a>
### `SettingsCubit.setLanguage`

**ID:** `SYMBOL-b58c48d8ccbb2d17` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:130`

```dart
Future<void> setLanguage(String lang)
```

Změní jazyk rozhraní v řídicím stavu a požádá o uložení.

**Vstupy, výsledek, účinky a meze:** Nejdříve emit copyWith(language), potom await AppSettingsNotifier.setLocale. Bez validace a rollbacku; onChange může zálohu naplánovat před uložením. 

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-79db13e3be04d1ab"></a>
### `SettingsCubit.setThemeMode`

**ID:** `SYMBOL-79db13e3be04d1ab` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:135`

```dart
Future<void> setThemeMode(String mode)
```

Změní uložený text vzhledu v řídicím stavu a požádá o uložení.

**Vstupy, výsledek, účinky a meze:** Nejdříve emit copyWith(themeMode), potom await AppSettingsNotifier.setThemeMode. Bez validace a rollbacku; onChange může zálohu naplánovat před uložením. Aktuální UI místo této starší volby nabízí akcent; účinný režim notifieru vždy dark.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-155aa3c3eefd1887"></a>
### `SettingsCubit.setGlucoseUnit`

**ID:** `SYMBOL-155aa3c3eefd1887` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:142`

```dart
Future<void> setGlucoseUnit(String unit)
```

Změní jednotku zobrazení v řídicím stavu a požádá o uložení.

**Vstupy, výsledek, účinky a meze:** Nejdříve emit copyWith(glucoseUnit), potom await UserSettingsService.setGlucoseUnit. Bez validace a rollbacku; onChange může zálohu naplánovat před uložením. Cílová čísla ani uložená měření nepřevádí.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-dfc343cb2f70d4ab"></a>
### `SettingsCubit.setGlucoseTargetLow`

**ID:** `SYMBOL-dfc343cb2f70d4ab` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:150`

```dart
Future<void> setGlucoseTargetLow(double value)
```

Zpracuje kompatibilní setter dolního cíle ze zobrazovací jednotky.

**Vstupy, výsledek, účinky a meze:** Do stavu emituje původní value, při přesném mg/dL ji převede na mmol/L pro trezor a ProfileRepository.updateProfile target_low. Profilový Future neawaituje; chyba jen diagnostika. Dnešní SettingsPage úpravu cílů přesunula do Profilu, tato metoda není současný samostatný slider nastavení.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-65723bdf05fe7967"></a>
### `SettingsCubit.setGlucoseTargetLow.@catchError:1`

**ID:** `SYMBOL-65723bdf05fe7967` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:161`

```dart
(Object e)
```

Zaznamená chybu odeslání cíle profilu a ukončí ji prázdnou mapou.

**Vstupy, výsledek, účinky a meze:** Vypíše target_low s kanonickou hodnotou a výjimkou; vrátí <String,dynamic>{}. Nevrací UI do původního stavu a neoznačí čekající profilový zápis.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-3128c5457edf37fd"></a>
### `SettingsCubit.setGlucoseTargetHigh`

**ID:** `SYMBOL-3128c5457edf37fd` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:167`

```dart
Future<void> setGlucoseTargetHigh(double value)
```

Zpracuje kompatibilní setter horního cíle ze zobrazovací jednotky.

**Vstupy, výsledek, účinky a meze:** Do stavu emituje původní value, při přesném mg/dL ji převede na mmol/L pro trezor a ProfileRepository.updateProfile target_high. Profilový Future neawaituje; chyba jen diagnostika. Dnešní SettingsPage úpravu cílů přesunula do Profilu, tato metoda není současný samostatný slider nastavení.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-b543b95c5a6b084c"></a>
### `SettingsCubit.setGlucoseTargetHigh.@catchError:1`

**ID:** `SYMBOL-b543b95c5a6b084c` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:176`

```dart
(Object e)
```

Zaznamená chybu odeslání cíle profilu a ukončí ji prázdnou mapou.

**Vstupy, výsledek, účinky a meze:** Vypíše target_high s kanonickou hodnotou a výjimkou; vrátí <String,dynamic>{}. Nevrací UI do původního stavu a neoznačí čekající profilový zápis.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-888f3f7c63947810"></a>
### `SettingsCubit.setCgmSmoothingEnabled`

**ID:** `SYMBOL-888f3f7c63947810` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:184`

```dart
Future<void> setCgmSmoothingEnabled(bool value)
```

Přepne kreslení CGM křivky a upozorní posluchače po uložení.

**Vstupy, výsledek, účinky a meze:** Emit stavu →await secure setter →pingListeners. Chyba nechá optimistický stav, ale ping neproběhne; naměřené body zde nemění.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-58593caa14e89ad7"></a>
### `SettingsCubit.setSensorType`

**ID:** `SYMBOL-58593caa14e89ad7` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:193`

```dart
Future<void> setSensorType(String type)
```

Změní obecný typ senzoru v řídicím stavu a požádá o uložení.

**Vstupy, výsledek, účinky a meze:** Nejdříve emit copyWith(sensorType), potom await UserSettingsService.setSensorType. Bez validace a rollbacku; onChange může zálohu naplánovat před uložením. 

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-726990d03c1a6f25"></a>
### `SettingsCubit.setPenType`

**ID:** `SYMBOL-726990d03c1a6f25` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:198`

```dart
Future<void> setPenType(String type)
```

Změní obecný typ pera v řídicím stavu a požádá o uložení.

**Vstupy, výsledek, účinky a meze:** Nejdříve emit copyWith(penType), potom await UserSettingsService.setPenType. Bez validace a rollbacku; onChange může zálohu naplánovat před uložením. 

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-ed75eec67da8b6ef"></a>
### `SettingsCubit.setAlarmHypoEnabled`

**ID:** `SYMBOL-ed75eec67da8b6ef` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:205`

```dart
Future<void> setAlarmHypoEnabled(bool value)
```

Změní zapnutí nízké glykémie v řídicím stavu a požádá o uložení.

**Vstupy, výsledek, účinky a meze:** Nejdříve emit copyWith(alarmHypoEnabled), potom await UserSettingsService.setAlarmHypoEnabled. Bez validace a rollbacku; onChange může zálohu naplánovat před uložením. Po úspěšném zápisu _logSettingChanged(alarm_hypo_enabled). 

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-730ecdd744785604"></a>
### `SettingsCubit.setAlarmHypoThreshold`

**ID:** `SYMBOL-730ecdd744785604` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:211`

```dart
Future<void> setAlarmHypoThreshold(double value)
```

Změní práh nízké glykémie v mmol/L v řídicím stavu a požádá o uložení.

**Vstupy, výsledek, účinky a meze:** Nejdříve emit copyWith(alarmHypoThreshold), potom await UserSettingsService.setAlarmHypoThreshold. Bez validace a rollbacku; onChange může zálohu naplánovat před uložením. 

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-84a8dfd5b644e6aa"></a>
### `SettingsCubit.setAlarmHyperEnabled`

**ID:** `SYMBOL-84a8dfd5b644e6aa` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:216`

```dart
Future<void> setAlarmHyperEnabled(bool value)
```

Změní zapnutí vysoké glykémie v řídicím stavu a požádá o uložení.

**Vstupy, výsledek, účinky a meze:** Nejdříve emit copyWith(alarmHyperEnabled), potom await UserSettingsService.setAlarmHyperEnabled. Bez validace a rollbacku; onChange může zálohu naplánovat před uložením. Po úspěšném zápisu _logSettingChanged(alarm_hyper_enabled). 

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-383df7ac0dd8b28d"></a>
### `SettingsCubit.setAlarmHyperThreshold`

**ID:** `SYMBOL-383df7ac0dd8b28d` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:222`

```dart
Future<void> setAlarmHyperThreshold(double value)
```

Změní práh vysoké glykémie v mmol/L v řídicím stavu a požádá o uložení.

**Vstupy, výsledek, účinky a meze:** Nejdříve emit copyWith(alarmHyperThreshold), potom await UserSettingsService.setAlarmHyperThreshold. Bez validace a rollbacku; onChange může zálohu naplánovat před uložením. 

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-d34e4ab8e4c2f251"></a>
### `SettingsCubit.setAlarmRapidRiseEnabled`

**ID:** `SYMBOL-d34e4ab8e4c2f251` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:227`

```dart
Future<void> setAlarmRapidRiseEnabled(bool value)
```

Změní rychlý vzestup v řídicím stavu a požádá o uložení.

**Vstupy, výsledek, účinky a meze:** Nejdříve emit copyWith(alarmRapidRiseEnabled), potom await UserSettingsService.setAlarmRapidRiseEnabled. Bez validace a rollbacku; onChange může zálohu naplánovat před uložením. 

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-e0c50482d9e26005"></a>
### `SettingsCubit.setAlarmRapidFallEnabled`

**ID:** `SYMBOL-e0c50482d9e26005` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:232`

```dart
Future<void> setAlarmRapidFallEnabled(bool value)
```

Změní rychlý pokles v řídicím stavu a požádá o uložení.

**Vstupy, výsledek, účinky a meze:** Nejdříve emit copyWith(alarmRapidFallEnabled), potom await UserSettingsService.setAlarmRapidFallEnabled. Bez validace a rollbacku; onChange může zálohu naplánovat před uložením. 

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-05018894ebfc51a8"></a>
### `SettingsCubit.setAlarmSnoozeMinutes`

**ID:** `SYMBOL-05018894ebfc51a8` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:239`

```dart
Future<void> setAlarmSnoozeMinutes(int value)
```

Vyřazená jednotka: v repozitáři už neexistuje.

**Vstupy, výsledek, účinky a meze:** Platí pro APK 1.47.0+63 a starší (zdroj `527494428`): nejdřív vydala stav s novým `alarmSnoozeMinutes`, potom čekala na `UserSettingsService.setAlarmSnoozeMinutes`; bez validace a vrácení změny. Žádná obrazovka metodu nevolala. Commit `5bc4eda02` (19. 11. 2026, APK 1.48.0+64) metodu i pole stavu smazal. ID zůstává kvůli dohledatelnosti.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-90480ae2a22eb19c"></a>
### `SettingsCubit.setBiometricAuthEnabled`

**ID:** `SYMBOL-90480ae2a22eb19c` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:247`

```dart
Future<void> setBiometricAuthEnabled(bool value)
```

Změní místní biometrický vstup v řídicím stavu a požádá o uložení.

**Vstupy, výsledek, účinky a meze:** Nejdříve emit copyWith(biometricAuthEnabled), potom await UserSettingsService.setBiometricAuthEnabled. Bez validace a rollbacku; onChange může zálohu naplánovat před uložením. 

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-8625d8a0a2d57d65"></a>
### `SettingsCubit.setAlertRisingThreshold`

**ID:** `SYMBOL-8625d8a0a2d57d65` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:254`

```dart
Future<void> setAlertRisingThreshold(double value)
```

Změní absolutní glykémii pro stoupání v mmol/L v řídicím stavu a požádá o uložení.

**Vstupy, výsledek, účinky a meze:** Nejdříve emit copyWith(alertRisingThreshold), potom await UserSettingsService.setAlertRisingThreshold. Bez validace a rollbacku; onChange může zálohu naplánovat před uložením. 

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-92f5a9530242a1de"></a>
### `SettingsCubit.setAlertFallingThreshold`

**ID:** `SYMBOL-92f5a9530242a1de` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:259`

```dart
Future<void> setAlertFallingThreshold(double value)
```

Změní absolutní glykémii pro klesání v mmol/L v řídicím stavu a požádá o uložení.

**Vstupy, výsledek, účinky a meze:** Nejdříve emit copyWith(alertFallingThreshold), potom await UserSettingsService.setAlertFallingThreshold. Bez validace a rollbacku; onChange může zálohu naplánovat před uložením. 

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-f982b7584b058eac"></a>
### `SettingsCubit.setDefaultChartRangeHours`

**ID:** `SYMBOL-f982b7584b058eac` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:269`

```dart
Future<void> setDefaultChartRangeHours(int value)
```

Změní výchozí rozsah grafu v hodinách v řídicím stavu a požádá o uložení.

**Vstupy, výsledek, účinky a meze:** Nejdříve emit copyWith(defaultChartRangeHours), potom await UserSettingsService.setDefaultChartRangeHours. Bez validace a rollbacku; onChange může zálohu naplánovat před uložením. 

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-37074ecb465070a9"></a>
### `SettingsCubit.setNotificationsEnabled`

**ID:** `SYMBOL-37074ecb465070a9` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:276`

```dart
Future<void> setNotificationsEnabled(bool value)
```

Změní trezorový přepínač oznámení v řídicím stavu a požádá o uložení.

**Vstupy, výsledek, účinky a meze:** Nejdříve emit copyWith(notificationsEnabled), potom await UserSettingsService.setNotificationsEnabled. Bez validace a rollbacku; onChange může zálohu naplánovat před uložením. Po úspěšném zápisu _logSettingChanged(notifications_enabled). 

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-1e460603c403ef2f"></a>
### `SettingsCubit.addPenConfig`

**ID:** `SYMBOL-1e460603c403ef2f` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:284`

```dart
Future<void> addPenConfig(PenConfig config)
```

Provede přidání pera a znovu načte seznam pro UI.

**Vstupy, výsledek, účinky a meze:** Nejdříve await UserSettingsService.addPenConfig(config), potom getPenConfigs a emit. Oproti běžným setterům až po zápisu. Chyba zápisu ponechá starý stav; tolerantní prázdný výsledek čtení může seznam vyprázdnit. Serverový penový hook je samostatná cesta.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-b75e9201789185e6"></a>
### `SettingsCubit.removePenConfig`

**ID:** `SYMBOL-b75e9201789185e6` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:290`

```dart
Future<void> removePenConfig(String penId)
```

Provede odstranění pera a znovu načte seznam pro UI.

**Vstupy, výsledek, účinky a meze:** Nejdříve await UserSettingsService.removePenConfig(penId), potom getPenConfigs a emit. Oproti běžným setterům až po zápisu. Chyba zápisu ponechá starý stav; tolerantní prázdný výsledek čtení může seznam vyprázdnit. Serverový penový hook je samostatná cesta.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-f1bef21a55fc2ec2"></a>
### `SettingsCubit.updatePenConfig`

**ID:** `SYMBOL-f1bef21a55fc2ec2` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:296`

```dart
Future<void> updatePenConfig(PenConfig config)
```

Provede nahrazení konfigurace pera a znovu načte seznam pro UI.

**Vstupy, výsledek, účinky a meze:** Nejdříve await UserSettingsService.addPenConfig(config), potom getPenConfigs a emit. Oproti běžným setterům až po zápisu. Chyba zápisu ponechá starý stav; tolerantní prázdný výsledek čtení může seznam vyprázdnit. Serverový penový hook je samostatná cesta.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-46644ed2469d6a56"></a>
### `SettingsCubit.setConnectionMode`

**ID:** `SYMBOL-46644ed2469d6a56` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:304`

```dart
Future<void> setConnectionMode(String mode)
```

Změní režim spojení senzoru v řídicím stavu a požádá o uložení.

**Vstupy, výsledek, účinky a meze:** Nejdříve emit copyWith(connectionMode), potom await UserSettingsService.setConnectionMode. Bez validace a rollbacku; onChange může zálohu naplánovat před uložením. Po úspěšném zápisu _logSettingChanged(connection_mode). 

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-a4da6dfb53888f0e"></a>
### `SettingsCubit.lluPatientStatus`

**ID:** `SYMBOL-a4da6dfb53888f0e` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:314`

```dart
LluPatientStatus get lluPatientStatus
```

Zpřístupní stav výběru člověka z LLU služby.

**Vstupy, výsledek, účinky a meze:** Přímý synchronní getter bez kopie do SettingsState; samotná změna služby zde automaticky neemituje nový stav.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-cc9c3d8646580c72"></a>
### `SettingsCubit.lluPatientOptions`

**ID:** `SYMBOL-cc9c3d8646580c72` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:317`

```dart
List<LluPatientOption> get lluPatientOptions
```

Zpřístupní seznam lidí z posledního načtení z LLU služby.

**Vstupy, výsledek, účinky a meze:** Přímý synchronní getter bez kopie do SettingsState; samotná změna služby zde automaticky neemituje nový stav.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-23678769f34a5647"></a>
### `SettingsCubit.lluPatientConfirmationNeeded`

**ID:** `SYMBOL-23678769f34a5647` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:320`

```dart
bool get lluPatientConfirmationNeeded
```

Zpřístupní nutnost potvrdit starší výběr z LLU služby.

**Vstupy, výsledek, účinky a meze:** Přímý synchronní getter bez kopie do SettingsState; samotná změna služby zde automaticky neemituje nový stav.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-5dce3e8da41224d0"></a>
### `SettingsCubit.lluLogin`

**ID:** `SYMBOL-5dce3e8da41224d0` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:324`

```dart
Future<LluConnectResult> lluLogin(
    String email,
    String password, {
    String? patientId,
  })
```

Připojí LLU a podle výsledku uchová výběr člověka nebo uloží přihlášení.

**Vstupy, výsledek, účinky a meze:** Zachytí generaci před connectWithResult, potom accountChanged/neaktuální generace vymaže pending a guarded emit false. SelectionRequired i patientNotFound nechají email/heslo jen v _pendingLlu. Ostatní výsledky uloží oba údaje i při neúspěchu; ok emituje email/true a awaituje historii, jinak false bez aktualizace emailu stavu. Po await zápisů znovu neověří generaci/isClosed, bez single-flight. Chyba historie může přijít po oznámeném připojení. Skutečná služba běžné chyby síťové/databázové fáze historie zachytí a vrací 0; Cubit návratový počet ignoruje. Vyhazující nosič dokládá jen hranici Cubitu.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-c78d8cc67e5155f8"></a>
### `SettingsCubit.lluChoosePatient`

**ID:** `SYMBOL-c78d8cc67e5155f8` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:372`

```dart
Future<LluConnectResult> lluChoosePatient(String patientId)
```

Naváže připojení s výslovným ID vybraného člověka.

**Vstupy, výsledek, účinky a meze:** Bere pending dvojici, jinak secure email/password. Chybějící nebo prázdná hodnota vrací loginFailed se zprávou o chybějících přihlašovacích údajích LibreLinkUp; od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) ji bere z ARB `lluMissingCredentialsMessage` přes `l10nBezKontextu()` v jazyce aplikace (česky beze změny), APK 1.46.2+62 (nainstalované 17. 11. 2026) ji má pevně česky. Jinak volá lluLogin s patientId; potvrzení se teprve provede ve službě.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-bbbc8d750149041b"></a>
### `SettingsCubit.lluCancelPatientChoice`

**ID:** `SYMBOL-bbbc8d750149041b` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:393`

```dart
void lluCancelPatientChoice()
```

Zapomene pouze dočasné LLU přihlášení čekající na volbu.

**Vstupy, výsledek, účinky a meze:** Nastaví _pendingLlu=null, nic nemaže v trezoru, neemituje stav a neodpojí již existující LLU relaci.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-f0b85d156730514d"></a>
### `SettingsCubit.lluLogout`

**ID:** `SYMBOL-f0b85d156730514d` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:398`

```dart
Future<bool> lluLogout()
```

Odpojí LLU službu, smaže místní údaje a vrátí výsledek serverového odpojení.

**Vstupy, výsledek, účinky a meze:** Pending=null →await disconnect→await clearLluCredentials→emit email prázdný/false. False serveru nebrání lokálnímu úklidu; výjimka jej přeruší a může ponechat starý UI stav. Generaci ani isClosed zde nehlídá.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-433b7b40c8379e53"></a>
### `SettingsCubit.lluRetryServerDisconnect`

**ID:** `SYMBOL-433b7b40c8379e53` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:411`

```dart
Future<bool> lluRetryServerDisconnect()
```

Zkusí znovu výhradně serverové odpojení LLU.

**Vstupy, výsledek, účinky a meze:** Přímo deleguje Future\<bool> retryServerDisconnect; žádný další místní úklid ani emit.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-3c3e8b61e2fe4b0e"></a>
### `SettingsCubit.resetWizard`

**ID:** `SYMBOL-3c3e8b61e2fe4b0e` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:417`

```dart
Future<void> resetWizard()
```

Odstraní místní značky průvodce pro nové spuštění.

**Vstupy, výsledek, účinky a meze:** Jen await UserSettingsService.resetWizard. Nenaviguje, nemaže zdravotní data a nepřestavuje SettingsState; pokračování řídí stránka.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-244cf3150c96e67f"></a>
### `SettingsCubit.logout`

**ID:** `SYMBOL-244cf3150c96e67f` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_cubit.dart:423`

```dart
Future<void> logout()
```

Zapíše paměť přihlášení a následně požádá repository o odhlášení.

**Vstupy, výsledek, účinky a meze:** Nejdříve setWasLoggedIn(true), potom AuthRepository.logout. První chyba zabrání odhlášení, druhá nevrátí flag. Tato metoda sama nečistí biometrickou dvojici; skutečné širší účinky určuje repository, nikoli komentář.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

## Modul `mobile/lib/presentation/pages/settings/settings_state.dart`

<a id="symbol-59d4a636843208af"></a>
### `SettingsState`

**ID:** `SYMBOL-59d4a636843208af` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_state.dart:4`

```dart
class SettingsState
```

Nese hodnoty a stav načítání obrazovky Nastavení.

**Vstupy, výsledek, účinky a meze:** Pole final, ale penConfigs není zkopírovaný ani neměnný seznam. Počáteční defaulty se liší od úložiště; během isLoading nejsou potvrzenými uživatelskými nastaveními. Od commitu `5bc4eda02` (APK 1.48.0+64) stav nenese pole `alarmSnoozeMinutes` (ani v `copyWith`, `==` a `hashCode`).

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-5faba3aa645aa38d"></a>
### `SettingsState.new`

**ID:** `SYMBOL-5faba3aa645aa38d` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_state.dart:6`

```dart
const SettingsState({
    this.isLoading = true,
    this.language = 'cs',
    this.glucoseUnit = 'mmol/L',
    this.glucoseTargetLow = 3.8,
    this.glucoseTargetHigh = 7.8,
    this.cgmSmoothingEnabled = true,
    this.penType = 'none',
    this.sensorType = 'none',
    this.themeMode = 'system',
    this.biometricAuthEnabled = false,
    this.alarmHypoEnabled = true,
    this.alarmHypoThreshold = 3.9,
    this.alarmHyperEnabled = true,
    this.alarmHyperThreshold = 10.0,
    this.alarmRapidRiseEnabled = true,
    this.alarmRapidFallEnabled = true,

    this.alertRisingThreshold = 6.5,
    this.alertFallingThreshold = 4.5,
    this.defaultChartRangeHours = 3,
    this.notificationsEnabled = true,
    this.penConfigs = const [],
    this.connectionMode = 'auto',
    this.lluEmail = '',
    this.lluLoggedIn = false,
  })
```

Vytvoří výchozí nebo úplně předaný stav formuláře.

**Vstupy, výsledek, účinky a meze:** Default loading=true, cíle 3.8/7.8, theme system a notifications=true. LoadSettings je nahrazuje uloženými/defaultními hodnotami služby, např.3.9/10,dark,false. Seznam per ponechá předaný.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-14c0aa7a0d8989b9"></a>
### `SettingsState.isMmol`

**ID:** `SYMBOL-14c0aa7a0d8989b9` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_state.dart:65`

```dart
bool get isMmol
```

Rozpozná přesný text kanonické zobrazovací jednotky.

**Vstupy, výsledek, účinky a meze:** true jen při glucoseUnit==mmol/L; neověřuje jednotku jednotlivých čísel ve stavu.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-3cb936df9f78e1b8"></a>
### `SettingsState.copyWith`

**ID:** `SYMBOL-3cb936df9f78e1b8` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_state.dart:67`

```dart
SettingsState copyWith({
    bool? isLoading,
    String? language,
    String? glucoseUnit,
    double? glucoseTargetLow,
    double? glucoseTargetHigh,
    bool? cgmSmoothingEnabled,
    String? penType,
    String? sensorType,
    String? themeMode,
    bool? biometricAuthEnabled,
    bool? alarmHypoEnabled,
    double? alarmHypoThreshold,
    bool? alarmHyperEnabled,
    double? alarmHyperThreshold,
    bool? alarmRapidRiseEnabled,
    bool? alarmRapidFallEnabled,
    double? alertRisingThreshold,
    double? alertFallingThreshold,
    int? defaultChartRangeHours,
    bool? notificationsEnabled,
    List<PenConfig>? penConfigs,
    String? connectionMode,
    String? lluEmail,
    bool? lluLoggedIn,
  })
```

Vytvoří stav s vybranými změněnými poli.

**Vstupy, výsledek, účinky a meze:** Každé null znamená zachování; penConfigs sdílí stejný List, pokud není předán jiný. Bez převodů jednotek, validace nebo hluboké kopie.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-5162454005f54d8e"></a>
### `SettingsState.==`

**ID:** `SYMBOL-5162454005f54d8e` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_state.dart:126`

```dart
bool operator ==(Object other)
```

Porovná všechny stavové hodnoty včetně obsahu seznamu per.

**Vstupy, výsledek, účinky a meze:** Stejný runtimeType, skalární pole a Flutter listEquals(penConfigs). To je obsahové porovnání seznamu, odlišné od jeho hashování níže.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

<a id="symbol-2f5d29e2e2f97824"></a>
### `SettingsState.hashCode`

**ID:** `SYMBOL-2f5d29e2e2f97824` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_state.dart:156`

```dart
int get hashCode
```

Složí hash skalárů a objektu seznamu per.

**Vstupy, výsledek, účinky a meze:** Object.hashAll obsahuje penConfigs jako jediný objekt, nikoli jeho prvky. Dva různé seznamy se shodným obsahem mohou mít rovné stavy a různé hashCode; porušení kontraktu pro hashované kolekce je doloženo izolovaným scénářem.

**Souvislosti:** [Řídicí stav, ukládání a LLU](../../technika/nastaveni-stav.md), [místní úložiště](../../technika/mistni-nastaveni.md).

