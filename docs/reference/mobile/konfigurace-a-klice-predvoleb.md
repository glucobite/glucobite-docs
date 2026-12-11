# Konfigurace aplikace a názvy místních předvoleb

[Reference implementace](../README.md) · [Rozdíl mezi flagem, názvem a uloženou hodnotou](../../technika/konfigurace-a-klice-predvoleb.md) · [Místní nastavení](../../technika/mistni-nastaveni.md)

`AppConfig` sdružuje statické hodnoty z konfigurace překladu. `PrefKeys` poskytuje názvy místních klíčů a několik číselných defaultů. Ani jedna třída sama neotevírá úložiště, nevyhodnocuje alarm, nepřepíná účet nebo nepotvrzuje skutečnou konfiguraci instalované aplikace.

Následují všechny tři vlastní deklarace dvou souborů, sedm bool polí a 67 konstant předvoleb. Pole nejsou další nové funkce. Aktuální celé zdroje byly přečteny 5. listopadu 2026: `app_config.dart` má 26 řádků, `pref_keys.dart` 413; starší inventární konec na řádku 393 není aktuální rozsah. Příklady, aplikace ani SDK nebyly spuštěny.

## Sedm bool konstant AppConfig

Typ všech sedmi konstant je `bool`. Šest používá `const bool.fromEnvironment`, sedmá je alias `kDebugMode`. Jde o konfiguraci programu při překladu, ne o čtení `.env`, OS proměnné nebo uživatelskou předvolbu za běhu. Primární lokální SDK dokumentace uvádí přesné texty `"true"`/`"false"`, jinak příslušný default. Je to čtení API, nikoli ověření reálného sestavení.

| Pole | Konfigurační jméno | Default či odkaz | Omezeně doložená vazba |
|---|---|---|---|
| `mockApi` | `MOCK_API` | `false` | Cílené hledání přímých odkazů nalezlo diagnostické zobrazení; samo nedokládá výměnu API klienta. |
| `mockCgm` | `MOCK_CGM` | `false` | SensorRegistry.getDriver má skutečnou větev pro mock driver; neprokazuje skutečný senzor. |
| `mockNfc` | `MOCK_NFC_PEN` | `false` | Přímý odkaz byl nalezen v diagnostickém zobrazení; samo neaktivuje doloženou NFC implementaci. |
| `seedDatabase` | `SEED_LOCAL_DATABASE` | `false` | Startup volání seedIfEmpty je v přečtené injection části zakomentované. |
| `enableRegistration` | `ENABLE_REGISTRATION` | `true` | Login kombinuje flag s moduly serveru, nejde o samotné povolení serverové registrace. |
| `wizardV2Enabled` | `WIZARD_V2` | `true` | Router volí V2 či alternativní V1; neprokazuje hodnotu konkrétního APK. |
| `isDebugMode` | Bez vlastního klíče | `kDebugMode` | Alias kDebugMode; false nerozlišuje release a profile. Není novým dokladem instalovaného buildu. |

`isDebugMode=false` není jednoznačná zpráva „release“: lokální primární Flutter zdroj jej definuje jako `!kReleaseMode && !kProfileMode`. Reálný režim nebo hodnoty build flagů konkrétního APK tímto čtením zjištěny nebyly.

## 67 konstant PrefKeys

**Typ v tabulce je typ konstanty.** Šedesát názvů má typ `String`; tím se netvrdí, že hodnota uložená pod daným klíčem je také String. Sedm ostatních konstant jsou pouze deklarovaná čísla. Sloupec role vysvětluje jméno, nikoli nový úplný přezkum jeho spotřebitele.

| Konstanta a typ | Doslovná hodnota názvu či čísla | Deklarovaná role |
|---|---|---|
| `String notifLowEnabled` | `'notif_low_enabled'` | Zapnutí alarmu nízké glykémie |
| `String notifHighEnabled` | `'notif_high_enabled'` | Zapnutí alarmu vysoké glykémie |
| `String notifRisingEnabled` | `'notif_rising_enabled'` | Zapnutí upozornění na stoupání |
| `String notifFallingEnabled` | `'notif_falling_enabled'` | Zapnutí upozornění na klesání |
| `String notifRapidRiseEnabled` | `'notif_rapid_rise_enabled'` | Zapnutí rychlého vzestupu |
| `String notifRapidFallEnabled` | `'notif_rapid_fall_enabled'` | Zapnutí rychlého poklesu |
| `String notifSlowFallEnabled` | `'notif_slow_fall_enabled'` | Deprecated název; jiný řetězec než rapid fall |
| `String notifSignalLossEnabled` | `'notif_signal_loss_enabled'` | Zapnutí upozornění na ztrátu signálu |
| `String notifLowThreshold` | `'notif_low_threshold'` | Název klíče dolního alarmového prahu |
| `String notifHighThreshold` | `'notif_high_threshold'` | Název klíče horního alarmového prahu |
| `String notifRisingThreshold` | `'notif_rising_threshold'` | Název absolutního prahu stoupání |
| `String notifFallingThreshold` | `'notif_falling_threshold'` | Název absolutního prahu klesání |
| `String notifRapidRiseThreshold` | `'notif_rapid_rise_threshold'` | Název prahu rychlosti vzestupu |
| `String notifRapidFallThreshold` | `'notif_rapid_fall_threshold'` | Název prahu rychlosti poklesu |
| `String notifSlowFallThreshold` | `'notif_slow_fall_threshold'` | Deprecated název prahu; ne automatický alias |
| `String notifSignalLossMinutes` | `'notif_signal_loss_minutes'` | Název nastavení prodlevy signálu |
| `String notificationsEnabled` | `'notifications_enabled'` | Název globální volby oznámení |
| `String backgroundMonitoring` | `'background_monitoring_enabled'` | Název volby sledování na pozadí |
| `String legacyBgcgmHighThreshold` | `'bgcgm_high_threshold'` | Starší jméno pro čtení či migraci mimo tuto třídu |
| `String legacyBgcgmLowThreshold` | `'bgcgm_low_threshold'` | Starší dolní práh, bez vlastní migrace |
| `String legacyBgcgmSignalLossEnabled` | `'bgcgm_signal_loss_enabled'` | Starší volba ztráty signálu |
| `String thresholdsMigratedV1` | `'notif_thresholds_migrated_v1'` | Jméno značky migrace |
| `double defaultLowThreshold` | `3.9` | Deklarovaný číselný počátek dolního prahu, mmol/L |
| `double defaultHighThreshold` | `10.0` | Deklarovaný číselný počátek horního prahu, mmol/L |
| `double defaultRisingThreshold` | `6.5` | Deklarovaný absolutní práh stoupání, mmol/L |
| `double defaultFallingThreshold` | `4.5` | Deklarovaný absolutní práh klesání, mmol/L |
| `double defaultRapidRiseThreshold` | `0.2` | Deklarovaný práh rychlosti vzestupu, mmol/L/min |
| `double defaultRapidFallThreshold` | `0.2` | Deklarovaný práh rychlosti poklesu, mmol/L/min |
| `int defaultSignalLossMinutes` | `15` | Deklarovaná prodleva signálu, minuty |
| `String secureStorageResetAt` | `'secure_storage_reset_at'` | Značka resetu trezoru |
| `String dexcomLoginFailedAt` | `'dexcom_login_failed_at'` | Značka neúspěšného přihlášení Dexcom |
| `String dexcomOdmitnutoAt` | `'dexcom_odmitnuto_at'` | Značka posledního odmítnutí přihlášení |
| `String dexcomOdmitnutoPocet` | `'dexcom_odmitnuto_pocet'` | Jméno počítadla odmítnutí |
| `String vynuceneOdhlaseniAt` | `'vynucene_odhlaseni_at'` | Značka vynuceného odhlášení |
| `String dbKeyCreatedAt` | `'db_key_created_at'` | Značka prvního vytvoření DB klíče; ne klíč samotný |
| `String dbKeyLostAt` | `'db_key_lost_at'` | Značka zjištěné ztráty DB klíče |
| `String dbQuarantinePath` | `'db_quarantine_path'` | Název pole cesty odložené DB, nikoli konkrétní cesta |
| `String dbQuarantineAt` | `'db_quarantine_at'` | Značka odložení DB |
| `String dbKeyActiveSlot` | `'db_key_active_slot'` | Jméno aktivního slotu trezoru |
| `String accountSwitchedAt` | `'account_switched_at'` | Značka přepnutí účtu |
| `String cgmSourceDisconnectedNotifiedAt` | `'cgm_source_disconnected_notified_at'` | Značka oznámení odpojeného zdroje |
| `String cgmId41ZiveOd` | `'cgm_id41_zive_od'` | Značka živosti pro signalizační logiku |
| `String cgmNoLiveSourceAt` | `'cgm_no_live_source_at'` | Jméno zrcátka nepřítomnosti živého zdroje |
| `String cgmDexcomLiveMirror` | `'cgm_dexcom_live_mirror'` | Jméno zrcátka připojení Dexcom |
| `String bgBackendTokenUnavailableAt` | `'bg_backend_token_unavailable_at'` | Značka nepoužitelného backend přihlášení; ne token |
| `String bgBackendTokenFaultCode` | `'bg_backend_token_fault_code'` | Název pole důvodu chyby přihlášení |
| `String cgmLibreTimezone` | `'cgm_libre_tz'` | Jméno nastavení časové zóny Libre |
| `String cgmPriorityMode` | `'cgm_priority_mode'` | Název režimu priority CGM |
| `String cgmPreferredSource` | `'cgm_preferred_source'` | Jméno preferovaného zdroje, nikoli jeho skutečné ID |
| `String cgmAlarmGateTsPrefix` | `'cgm_last_alarm_ts_'` | Prefix časového klíče alarmu podle zdroje |
| `String hcForegroundLastSyncAt` | `'hc_fg_last_sync_at'` | Značka foreground synchronizace HC |
| `String hcBackfilledThroughDay` | `'hc_backfilled_through_day'` | Jméno značky doplněného dne HC |
| `String hcEmptyDayAttempts` | `'hc_backfill_empty_day_attempts'` | Jméno evidence prázdných pokusů HC |
| `String hcLastBackfillAt` | `'hc_last_backfill_at'` | Značka posledního pokusu o doplnění HC |
| `String cgmAlarmPrevValuePrefix` | `'bgcgm_prev_alarm_value_'` | Prefix předchozí alarmové hodnoty podle zdroje |
| `String dataSourceIntentsCache` | `'data_source_intents_cache'` | Jméno cache záměrů uživatele ke zdrojům |
| `String dataSourceContradictionState` | `'data_source_contradiction_state'` | Jméno stavu rozporů u zdrojů |
| `String dataSourceContradictionLastCheck` | `'data_source_contradiction_last_check'` | Jméno značky kontroly rozporů |
| `String appAccentColor` | `'app_accent_color'` | Název uložené volby akcentu |
| `String showPenPrime` | `'show_pen_prime'` | Název volby viditelnosti prostřiků |
| `String showBolusBreakdown` | `'show_bolus_breakdown'` | Název volby rozbalení výpočtu |
| `String serverPrihlaseniVyprsiAt` | `'server_prihlaseni_vyprsi_at'` | Jméno data platnosti přihlášení, nikoli přihlašovací secret |
| `String bgObnovaOdmitnutaPocet` | `'bg_obnova_odmitnuta_pocet'` | Název počítadla odmítnuté obnovy |
| `String vynuceneOdhlaseniNaPozadiAt` | `'vynucene_odhlaseni_na_pozadi_at'` | Značka oznámení odhlášení na pozadí |
| `String fabAkcePoradi` | `'fab_akce_poradi_v1'` | Název pořadí a skrytí nabízených akcí |
| `String fabAkceTipZobrazen` | `'fab_akce_tip_zobrazen'` | Název značky zobrazeného tipu |
| `String odmitnuteGlykemiePotvrzeno` | `'odmitnute_glykemie_potvrzeno_v1'` | Jméno potvrzení odmítnutých záznamů |

Deprecated `notifSlowFallEnabled` a `notifSlowFallThreshold` mají jiné řetězcové hodnoty než jejich rapid-fall protějšky. Atribut sám neposkytuje alias, fallback, migraci ani přepis dat. Prefixy alarmových klíčů zůstávají řetězci; skládání se zdrojovým ID provádí jiná vrstva.

Číselné defaulty a jednotky jsou deklarace vlastníka programu. Nejsou novým klinickým schválením ani čtením uživatelových aktuálních hodnot. Z existence `dbKeyCreatedAt` nebo `serverPrihlaseniVyprsiAt` není odvozena skutečná hodnota klíče, tokenu či data; tato práce je nečte.

<a id="symbol-05d44c4037402313"></a>

## 1. AppConfig

ID: `SYMBOL-05d44c4037402313`. Zdroj `mobile/lib/core/config/app_config.dart:3`, konec na řádku 26.

```dart
class AppConfig
```

**Účel.** Sdružuje sedm statických compile-time bool hodnot pro volby kódu.

**Vstupy.** Žádná vlastní metoda nebo explicitní konstruktor. Sedm polí je popsáno samostatně v tabulce, nejde o sedm dalších funkcí.

**Výstup.** Namespace statických bool hodnot; případné vytvoření instance hodnoty nenačítá znovu.

**Postup.** Šest hodnot používá const bool.fromEnvironment, sedmá je kDebugMode. Čtyři mock/seed hodnoty mají výchozí false, registrace a V2 explicitně true. Přesné "true"/"false" přepíší default; jiné nebo chybějící texty použijí default podle přečteného primárního SDK kontraktu.

**Vedlejší účinky.** Žádné vlastní čtení souboru .env, OS prostředí, SharedPreferences, sítě nebo DB. Neexistuje runtime setter těchto konstant.

**Chyby a omezení.** Existence flagu neprokazuje aktivní caller ani hodnotu ve skutečně instalovaném APK. Server může registraci dále omezit. Komentáře o dřívějším testování nejsou novým výsledkem tohoto běhu.

**Životnost a souběh.** Konstanty programu, nikoli živé uživatelské nastavení, přepnutí účtu nebo asynchronní zámek. Lokální SDK byl jen přečten, ne spuštěn jako compiler.

**Volající a vazby.** Přímé odkazy byly hledány pod mobile/lib; bounded factory/mockCgm, router/V2, login/servermoduly, zakomentovaný seed a diagnostické popisky. Celé tyto služby se znovu nepřejímají.

**Ruční příklad `CFGKEY3-01` — neprovedený.** Chybějící MOCK_CGM použije výchozí false; neznámý text pro ENABLE_REGISTRATION použije jeho explicitní true. Jde o ruční výklad primárního API, nikoli běh nebo zjištění skutečného buildu.

<a id="symbol-35c1fe9f547b2e14"></a>

## 2. PrefKeys

ID: `SYMBOL-35c1fe9f547b2e14`. Zdroj `mobile/lib/core/constants/pref_keys.dart:5`, konec na řádku 422.

```dart
class PrefKeys
```

**Účel.** Centralizuje názvy místních klíčů a několik deklarovaných číselných počátků.

**Vstupy.** 68 statických konstant: 61 názvů/prefixů typu String (nově `appVzhledRezim`) a sedm číselných defaultů. Neobsahuje instanční data ani actual uložené hodnoty.

**Výstup.** Neměnná jména a čísla dostupná přes PrefKeys.pole. String je typ konstanty, ne důkaz typu hodnoty uložené pod klíčem.

**Postup.** Pouze deklarace. Dvě stará slow-fall jména mají @Deprecated, ale jejich řetězce se od rapid-fall liší. Prefixy zůstávají prefixy: tato třída k nim sama nepřipojuje ID zdroje ani nevytváří JSON.

**Vedlejší účinky.** Nic se nečte, nezapisuje, nemaže, nemigruje ani nevyhodnocuje. Deklarace defaultu sama nenastaví hodnotu chybějícího klíče.

**Chyby a omezení.** Komentář o cache, uloženém typu, účtu, fallbacku nebo alarmu není v této třídě vykonaný algoritmus. Nelze z něj obnovit starý přezkum ukládání, alarmového doručení, souběhu či klinické platnosti čísel.

**Životnost a souběh.** Žádný odběr, cache instance, časovač, transakce, lock, account epoch nebo dispose. Souběh actual úložiště patří spotřebitelům, nikoli těmto jménům.

**Volající a vazby.** Názvy propojují existující služby oznámení, trezoru/DB, účtu, CGM, HC a vzhledu. Tabulka uvádí deklarovanou roli jmen; konkrétní už dříve přijatá politika spotřebitele se tím nepřejímá znovu.

**Ruční příklad `CFGKEY3-02` — neprovedený.** PrefKeys.notifLowThreshold je text názvu, kdežto PrefKeys.defaultLowThreshold je samostatná číselná konstanta 3.9. Pouhé použití prvního nic z druhého neuloží a neprokazuje aktuální práh uživatele.

<a id="symbol-713b3a575348dfbc"></a>

## 3. PrefKeys._

ID: `SYMBOL-713b3a575348dfbc`. Zdroj `mobile/lib/core/constants/pref_keys.dart:6`, konec na řádku 6.

```dart
PrefKeys._();
```

**Účel.** Zpřístupní pouze vlastní knihovně prázdný soukromý generativní konstruktor namespace.

**Vstupy.** Bez parametrů a bez výchozích hodnot. Není const ani factory.

**Výstup.** Při volání uvnitř knihovny instance PrefKeys bez vlastních instančních dat; mimo knihovnu soukromé jméno není veřejné API.

**Postup.** Prázdný konstruktor se středníkem. Neprobíhá inicializace úložiště nebo statických klíčů běhovými zápisy.

**Vedlejší účinky.** Žádné vlastní účinky, I/O či registrace.

**Chyby a omezení.** Soukromí názvu je jazyková hranice knihovny, nikoli autorizace účtu, ochrana obsahu prefs nebo šifrování. Statické konstanty jsou veřejně čitelné nezávisle na vytvoření instance.

**Životnost a souběh.** Žádný singleton factory, vlastník zdrojů ani dispose.

**Volající a vazby.** V tomto malém zdroji se konstruktor nevolá. Spotřebitelé používají přímo PrefKeys.statickáKonstanta; není doložen běhový startup inicializátor přes tento konstruktor.

**Ruční příklad `CFGKEY3-03` — neprovedený.** Externí importer používá PrefKeys.showPenPrime bez instance. Soukromý konstruktor mu není veřejnou cestou k otevření nebo změně skutečného úložiště.

## Co deklarace nedokazuje

Nevykonává se zde ukládání, migrace, cache, account cleanup, zdrojový výběr ani alarm. Historické komentáře mohou uvádět jejich záměr nebo místo spotřeby, ale nejsou novým potvrzením algoritmu služby. Zejména tvrzení o mapě SharedPreferences není důkazem konkrétního závodu zápisů; tento namespace žádný append neprovádí. Žádné staré CALC, klinické, serverové nebo ukládací `checked_at` se tím nezvyšuje.
