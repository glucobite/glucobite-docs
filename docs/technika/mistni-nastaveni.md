# Místní nastavení, úložiště a pomocný stav

**Výpočtové identity:** `CALC-LOCAL-GLUCOSE-CONVERSION` — Číslo zobrazené po převodu mg/dL ↔ mmol/L; `CALC-LOCAL-TARGET-HEURISTIC` — Cíl vrácený místním getterem; `CALC-LOCAL-PRIME-NORMALIZATION` — Normalizovaná konfigurace automatického prostřiku; `CALC-POSTMEAL-PENDING-RESOLUTION` — Práh kontroly po jídle vybraný pro zobrazení.

[Technická příručka](README.md) · [Uživatelský návod](../uzivatel/nastaveni.md) · [Úplná reference](../reference/mobile/mistni-nastaveni.md) · [Záloha a obnova](obnova-nastaveni.md)

`UserSettingsService` spravuje místní volby, přihlášení integrací, synchronizační značky a stav per. Sama nevytváří síťové požadavky. Profil, priorita zdrojů, Android oprávnění, databáze a jiné služby mají samostatné odpovědnosti.

## Cesta změny ke spotřebiteli

```mermaid
flowchart TD
  UI[Průvodce nebo nastavení] --> US[UserSettingsService]
  US --> SS[Zabezpečené úložiště]
  US -->|vybrané alarmové settery| PF[SharedPreferences notif_*]
  PF --> BG[Vyhodnocení alarmů]
  SS --> SY[AppSettingsSyncService]
  SY --> API[Záloha vybraných polí na serveru]
  UI --> AN[AppSettingsNotifier]
  AN --> VIEW[Živý jazyk a vzhled]
```

Jde o postupné zápisy a signály, nikoli společnou transakci. Dokončený setter nepotvrzuje serverovou zálohu, doručený alarm ani funkční senzor. [Obnova](obnova-nastaveni.md) uvádí přesně 45 odesílaných a 17 obnovovaných kořenových polí; nelze je rozšířit na všechny klíče této služby.

`_safeRead` zachytí libovolnou výjimku trezoru, zaznamená klíč a text výjimky a vrátí null. Neodliší chybějící hodnotu od nečitelného úložiště. Obyčejné zápisy a mazání chyby zpravidla propouštějí.

## Volby a defaulty implementace

Čísla níže jsou výchozí hodnoty programu, nikoli osobní léčebná doporučení. Settery služby většinou neověřují povolené hodnoty UI, konečnost čísel ani rozsahy.

| Klíč v trezoru | Absence nebo neparsovatelná hodnota | Význam a meze |
|---|---|---|
| `wizard_completed` | false | Pouze přesné true potvrzuje dokončení průvodce. |
| `wizard_progress_step` | null | ID kroku; prázdný text také null. Staré číselné indexy řeší WizardController. |
| `user_language` | cs | Jazyk UI. Služba přijme i neznámý text. |
| `glucose_unit` | mmol/L | Jednotka zobrazení, nikoli změna kanonické jednotky dat. |
| `glucose_target_low/high` | 3,9 / 10 mmol/L | Double a kompatibilní oprava hodnot >20 popsaná níže. |
| `pen_type / sensor_type` | none / none | Obecné volby průvodce, ne seznam konkrétních per a připojení. |
| `theme_mode` | dark | Raw text; současný účinný vzhled je vždy tmavý. |
| `crash_reporting_enabled` | false | Zapíná pouze přesná značka souhlas_crash_reports_v1; staré true nestačí. |
| `biometric_auth_enabled` | false | Pouze přesné true; další podmínky řeší LoginPage. |
| `post_meal_check_enabled` | true | Vypíná pouze přesné false. |
| `upozorneni_korekce_enabled` | true | Čtení i zápis zároveň nastavují společný notifier. |
| `alarm_hypo_enabled / alarm_hyper_enabled` | true / true | Vypíná jen přesné false; settery vytvářejí prefs zrcadla. |
| `alarm_rapid_rise_enabled / alarm_rapid_fall_enabled` | true / true | Stejné pravidlo, samostatné alarmové větve. |
| `alarm_hypo_threshold / alarm_hyper_threshold` | 3,9 / 10 mmol/L | Místní kopie prahů, alarmy čtou kanonické prefs. |
| `alert_rising_threshold / alert_falling_threshold` | 6,5 / 4,5 mmol/L | Absolutní glykémie při stoupání/klesání, nikoli rychlost v mmol/L/min. |
| `alarm_snooze_minutes` | — | V telefonu už není: getter i setter jsou smazané. Do zálohy na server jde pevná hodnota 15 (`kAlarmSnoozeMinutesServer`) kvůli kompatibilitě; žádná alarmová cesta ji nečte. |
| `default_chart_range_hours` | 3 h | UI nabízí 3/12/24 h, úložiště rozsah neomezuje. |
| `was_logged_in` | false | Paměť přihlášení, nikoli platnost tokenu. |
| `notifications_enabled` | false | Trezorový klíč; stejnojmenné prefs jsou jiné úložiště a tento setter je nezrcadlí. |
| `cgm_smoothing_enabled` | true | Jen kreslení CGM grafu. |
| `next_appointment_at_ms` | null | Epochové ms jako text; lokální DateTime. Extrémní int může vyhodit. |
| `last_sync_error` | prázdný text | Bez expirace; clearSyncCursors zprávu nemaže. |
| `connection_mode` | auto | Konvence auto/ble/libreApi, bez zdejšího whitelistu. |
| `dexcom_region` | ous | Konvence ous/us/jp, bez zdejší validace. |
| `dexcom_connected` | false | Přesné true umožňuje navazující polling; neprokazuje čerstvá data. |
| `dashboard_layout_v1 / dashboard_garmin_slots_v1` | null | Syrové JSON texty; interpretuje DashboardLayoutStore. |

U textových getterů uvedený fallback nahrazuje null, nikoli libovolný vadný nebo prázdný text. Například uložený prázdný jazyk se vrátí prázdný. Raw gettery jednotky/typu pera/senzoru nedosazují vůbec nic, aby obnovovací služba rozpoznala chybějící místní volbu.

## Jednotky a kompatibilní čtení cíle

`mgdlPerMmol` je alias sdíleného `kMgdlNaMmol = 18.0`, nikoli další samostatný parametr. `mgdlToMmol(x)` dělí 18 a pomocí Dart `toStringAsFixed(1)` a parsování zaokrouhlí na jedno desetinné místo. `mmolToMgdl(x)` používá `(x * 18).roundToDouble()`. Syntetický příklad: 70 mg/dL → 3,9 mmol/L → 70 mg/dL. Služba neověřuje klinickou přípustnost, znaménko nebo konečnost čísla.

Getter cíle používá `stored > 20 ? mgdlToMmol(stored) : stored` bez přepsání úložiště. Hodnota 20 zůstane 20, ale 20,1 se vrátí jako 1,1 mmol/L. Tato heuristika nedokáže určit jednotku z původu záznamu; není validátorem cíle. NaN a záporné hodnoty neodmítá. Setter očekává už kanonické mmol/L a nezrcadlí změnu cíle do alarmového prahu.

## Alarmová zrcadla a migrace

Osm setterů zapisuje nejprve trezor, potom prefs: hypo/hyper/rapid rise/rapid fall enabled a čtyři absolutní prahy low/high/rising/falling. Cílem jsou odpovídající `PrefKeys.notif*`. Rychlostní prahy se s absolutními nezaměňují.

Chyba trezoru zabrání zrcadlení. Výjimka prefs nastane až po změně trezoru. Návrat false z prefs je ignorován; setter tedy může dokončit bez výjimky a obě úložiště přesto zůstanou rozdílná. Getter této služby čte trezor, BackgroundCgmService kanonické prefs.

`migrateLegacyThresholdKeys` volá startovní `configureDependencies`:

1. Je-li `notif_thresholds_migrated_v1` true, nic neprovede.
2. LOW bere secure alarmový práh, jinak starý prefs `bgcgm_low_threshold`.
3. HIGH bere secure alarmový práh, potom secure horní cíl, nakonec prefs `bgcgm_high_threshold`.
4. RISING/FALLING bere příslušné secure absolutní prahy.
5. Nenulové výsledky zapíše do kanonických prefs, i když tam už hodnota byla, a pak nastaví hotový příznak.

Secure text filtruje na 2–30 mmol/L včetně, ale srovnání propustí NaN. Legacy prefs stejný filtr nemají. Secure 140 se odmítne, nepřepočítá z mg/dL. Migrace nepřenáší přepínače, signal loss ani rychlostní prahy. Výjimku zachytí, false zápisy neověří. Nečitelné secure hodnoty mohou vypadat jako nepřítomné a migrace se označí za hotovou; příští start ji neopakuje.

Odstraněné `rapid_rise_rate` a `slow_rise_rate` nejsou dnešními ovladači alarmu. Případné zbytky v úložišti řeší [úklid účtu](uklid-uctu.md).

## Čekající práh kontroly po jídle

Prefs `post_meal_threshold` obsahuje mmol/L a `post_meal_threshold_pending` čekání. Callback put dodává UI notifikací, AppSettingsSyncService nebo PostMealCheckService.

`pushPostMealThreshold` nejprve uloží local a pending, potom odešle mapu s jedním polem. `flushPendingPostMealThreshold` odešle jen čekající hodnotu; pending bez čísla smaže. False může znamenat „nic k odeslání“ i chybu put.

Po úspěšném put smaže čekání jen při rozdílu nynější místní hodnoty od odeslané menším než `1e-9`. Chrání tak mezitím zadané jiné číslo, ale nejde o revizní nebo účtový zámek. Zobrazení vybírá pending local, jinak server, jinak local, nakonec 10 mmol/L.

Chyby put zachytí, chyby prefs před ním nebo po něm mohou vyjít ven. True potvrzuje callback, ne trvalý místní zápis. False návraty prefs se ignorují; číslo se zde nevaliduje.

## Synchronizační časové značky

| Klíč | Význam |
|---|---|
| `last_sync_timestamp` | Dokončený cyklus, včetně částečného. |
| `last_full_sync_timestamp` | Všechny domény úspěšné; neodvozuje se z dokončení. |
| `last_sync_attempt / last_partial_sync` | Poslední pokus / dokončený částečně neúspěšný cyklus. |
| `last_insulin_pull_timestamp / last_glucose_pull_timestamp` | Značky stahování inzulínu/glykémie. |
| `last_meal_event_backfill_timestamp` | Hlubší doplnění jídel. |
| `last_bp_pull_timestamp / last_hba1c_pull_timestamp / last_weight_pull_timestamp / last_rescue_pull_timestamp` | Značky čtyř zdravotních domén. |
| `sync_pull_v2_cursor` | Neprůhledný text change-feedu, nikoli čas. |

Časové settery zapisují UTC ISO8601, čtení používá DateTime.tryParse. Chybí kontrola monotónnosti i budoucnosti. V2 kurzor zachovává přesný text, null/prázdný znamená žádný kurzor. [Synchronizace](synchronizace.md) určuje jeho posun po uložení dat.

`clearSyncCursors` sekvenčně smaže uvedených dvanáct značek včetně v2 kurzoru a navíc pen_dose_watermarks, celkem 13 klíčů. První chyba přeruší zbytek. Zachová chybovou zprávu, dluh náplně i zdravotní data.

## Přihlášení integrací a senzorové vazby

Biometric email/password jsou dva samostatné zápisy. Selhání druhého může ponechat nový email se starým heslem. Getter vrací dvojici při obou nenulových hodnotách, přijme i prázdné texty. [Přihlášení](prihlaseni-mobilu.md) určuje jejich použití.

LLU email/heslo a Dexcom username/heslo se ukládají jako text, bez síťového ověření. LLU úklid smaže jen dvojici; Dexcom username/password/region a potom connected=false. Chyba může operaci přerušit uprostřed. Služba sama nezastavuje požadavky.

Libre 3 má oddělené UID, patch info, account ID, BLE PIN a adresu. Libre 2 Plus má vlastní UID, patch info a adresu. Formát textů není validován. Account ID Libre 3 se čte int.parse; vadný text vyhodí. Chybějící vytvoří z dolních 32 bitů aktuálních mikrosekund. Není kryptografický ani backendový identifikátor, generování nemá souběžný zámek.

## Pera, prostřik a souběh

`pen_configs` nese místní PenConfig. Jediný vadný prvek parseru může vrátit celý seznam prázdný. Přidání/nahrazení čte celý seznam, odstraní stejné ID a přidá novou hodnotu na konec.

Po zápisu se volá `onPenConfigsChanged`, v DI propojený s `PenConfigSyncService.onLocalChange`. Odebrání pak zkusí odstranit nastavení prostřiku a zavolat `onPenConfigRemoved` napojený na onLocalRemove. Void hook nepotvrzuje serverový zápis. Selhání úklidu pravidla se zachytí, takže pravidlo může zůstat po odebrání pera.

| Klíč | Obsah a meze |
|---|---|
| `pen_dose_watermarks` | serial→epoch ms importované dávky pro zkrácení NFC čtení. Posouvat až po uložení dávek. Sekvenčně monotónní, souběžně bez zámku. |
| `pen_pending_deduct` | serial→kladné U čekajícího skladového odečtu. Není další podaná dávka. Přičtení není atomické. |
| `pen_auto_prime` | serial→enabled/maxPrimeU/windowMinutes. Výchozí vypnuto/2 U/5 min. Ukládání normalizuje po 0,5 U do 0,5–4 U a čas do 1–10 min. |
| `pen_auto_prime_marks` | UUID→stav obvykle auto/reverted; setter přijme i jiné texty. Maximum 500 podle pořadí posledních zápisů. |

Staré reverted se mohou vytlačit, takže toto úložiště neposkytuje neomezenou paměť ručního vrácení. Celkovou klasifikaci posuzuje [NFC cesta](nfc-pera.md).

Zápisy celých JSON map nemají zámek. Synteticky řízený souběh watermarku ukázal opožděný zápis 50, který přepsal již uložených 100. Nejde o provedený sken skutečného pera.

[Konfigurace prostřiku](../reference/mobile/nastaveni-prostriku.md) má samostatnou referenci. Konstruktor/copyWith/toJson nenormalizují, fromJson a úložný setter ano. Pravidlo a značky zůstávají místní, nejsou automatickou součástí pevného serverového kontraktu zálohy per.

## Ověření a limity

Původní Dart této služby a souvisejících modulů byl vykonán v 56 izolovaných scénářích s výslovnými náhradami trezoru, prefs a Flutter prostředí. Prověřeny defaulty, jednotky, migrace, pořadí zápisů, chyby, pending práh, JSON a řízený souběh. Nebyly čteny skutečné preference, nebylo spuštěno NFC, HTTP, serverové ukládání, oznámení nebo telefonní průchod.

Výchozí meze prostřiku a kompatibilní heuristika nejsou potvrzením klinické vhodnosti. [Evidence vydání](../zmeny/vydani.md) odděluje aktuální zdroj, sestavení a instalaci.
