# Reference mobilu: provozní stav CGM a záměry zdrojů

[Výklad datového toku](../../technika/cgm-provozni-stav.md) · [Reference](../README.md) · [Platnost](../../zmeny/vydani.md)

Osmnáct vybraných definic BackgroundCgmService a BgMonitorHealth. Významy vycházejí z těl zdrojů, ne pouze komentářů. Původní parser cache a enum jsou závislosti izolované zkoušky; nezvyšují počet zde přebíraných karet. Dvě další karty (rozpoznání jiného zdroje než Libre a zápis stavu Syai) popisují definice přidané do vydaného APK 1.41.0+55, shodné v APK 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře; jsou přečtené ze zdroje, ne vykonané.

<a id="symbol-e5b454bbc709281f"></a>
## `BackgroundCgmService.isDexcomSource`

**ID:** `SYMBOL-e5b454bbc709281f` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1636`

```dart
/// Je [source] doložitelně Dexcom? ⛔ `null`/neznámý ⇒ **`false`** — tohle
  /// se používá k tomu, aby se něco zahodilo, takže musí jít o POZITIVNÍ
  /// důkaz, ne o „nevypadá to na Libre".
  @visibleForTesting
  static bool isDexcomSource(String? source)
```

Rozpozná textový příznak Dexcom pro navazující úklid přihlašovacího zrcadla.

**Vstupy, výsledek, účinky a meze:** Null vrací false; jinak převede String na malá písmena a hledá podřetězec dexcom. Nerozlišuje katalogová ID od libovolného řetězce, takže i not_dexcom_label vrací true. Sám nic nemaže a nevolí prioritní senzor pro alarm. Používá větev synchronizace před případným _bgClearStaleLluMirror; jde o pozitivní textovou shodu, nikoli autentizaci původu.

**Souvislosti:** [Vlastnictví, časy, čtenáři a větve chyb](../../technika/cgm-provozni-stav.md). [Spuštění služby](../../technika/cgm-monitoring-rizeni.md) a [přenos](../../technika/cgm-prenos-a-okna.md) mají samostatné brány.

<a id="symbol-1eb99c337c3ab118"></a>
## `BackgroundCgmService.isDolozenyJinyZdrojNezLibre`

**ID:** `SYMBOL-1eb99c337c3ab118` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1643`

```dart
/// 🔌 SYAI (vlna Syai, fáze 2): je [source] doložitelně JINÝ CGM zdroj než
  /// Libre? Dexcom (i historické hodnoty s `dexcom`) nebo zdroj z registru,
  /// který není Libre (Syai, další). ⛔ `null` / neznámý / Libre ⇒ `false`
  /// (pozitivní důkaz — používá se k tomu, aby se něco zahodilo).
  @visibleForTesting
  static bool isDolozenyJinyZdrojNezLibre(String? source)
```

Kladně rozpozná doručené měření, které prokazatelně nepochází z Libre.

**Vstupy, výsledek, účinky a meze:** Přebírá `source` prvního doručeného měření. Vrátí `true` pro Dexcom (stejný podřetězec jako `isDexcomSource`) nebo pro zdroj, který registr CGM zdrojů rozpozná a jehož id není `libre_linkup`, například Syai. `null`, neznámý zdroj a Libre dávají `false`. Bez I/O. Volá ji jen serverová větev pushe po záchranné síti: při `true` se zkusí smazat staré LLU zrcadlo a smí se vymazat chyba přímé cesty. Běží až po vyhodnocení alarmů a alarmy neovlivní. Popis platí pro vydané APK 1.41.0+55, APK 1.46.0+60, APK 1.46.2+62 nainstalované 17. 11. 2026 i pro současný kód repozitáře (přidáno v `5240b2ef4`, tělo shodné); je přečtený ze zdroje, nikoli vykonaný.

**Souvislosti:** [Vlastnictví, časy, čtenáři a větve chyb](../../technika/cgm-provozni-stav.md), [celý průchod synchronizace](../../technika/cgm-synchronizace-celek.md).

<a id="symbol-fd795919e67164fb"></a>
## `BackgroundCgmService.readWearableIntentsFailOpen`

**ID:** `SYMBOL-fd795919e67164fb` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1820`

```dart
/// Přečte cache záměrů `{key: intent}` z prefs — ⭐ FAIL-OPEN.
  ///
  /// Deleguje na [DataSourcesApiClient.readCachedIntents] (jediná parsovací
  /// logika, ⛔ žádná „skoro stejná" kopie). Ta sama vrací prázdnou mapu při
  /// chybějícím/poškozeném JSONu; tenhle obal navíc chytá i výjimku z prefs
  /// samotných, protože 🪤 v tomhle projektu už jednou spadl celý sběr dat
  /// kvůli výjimce v jedné pomocné cestě — z cyklu služby NESMÍ nic uniknout.
  ///
  /// Prázdná mapa = „nevíme" ⇒ volající nic neumlčí (chová se jako dosud).
  /// ⛔ Jen čtení — do prefs se tu nikdy nezapisuje.
  @visibleForTesting
  static Map<String, String> readWearableIntentsFailOpen(
    SharedPreferences prefs,
  )
```

Přečte uživatelovy záměry k nositelným zdrojům, aniž chyba pomocné cache zastaví cyklus.

**Vstupy, výsledek, účinky a meze:** Předává SharedPreferences původnímu DataSourcesApiClient.readCachedIntents. Zachytí i výjimku při samotném čtení preference, která je mimo vnitřní parserový catch; vrátí prázdnou mapu a diagnostický výpis. Nic nezapisuje ani nereloaduje. Prázdno znamená neznámo a při filtraci neumlčí zdroj. Volají dvě informativní větve wearable výpadku/kontinuity, nikoli prahový alarm, signal-loss, watchdog nebo CGM výběr.

**Souvislosti:** [Vlastnictví, časy, čtenáři a větve chyb](../../technika/cgm-provozni-stav.md). [Spuštění služby](../../technika/cgm-monitoring-rizeni.md) a [přenos](../../technika/cgm-prenos-a-okna.md) mají samostatné brány.

<a id="symbol-5dbe200433ab4175"></a>
## `BackgroundCgmService.isWearableSourceMuted`

**ID:** `SYMBOL-5dbe200433ab4175` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1842`

```dart
/// Má se zdroj [key] (`oura` / `garmin` / `health_connect` …) UMLČET?
  ///
  /// `true` JEN při výslovném `dont_use` nebo `pause` v [intents]. Chybějící
  /// klíč, `use` i jakákoli neznámá hodnota ⇒ `false` = upozornit jako dosud
  /// (pozitivní detekce: mlčíme jen na doložený záměr, ne na nevědomost).
  /// Čistá funkce (žádné I/O) → jde otestovat.
  @visibleForTesting
  static bool isWearableSourceMuted(Map<String, String> intents, String key)
```

Rozhodne o potlačení informativního oznámení konkrétního nositelného zdroje.

**Vstupy, výsledek, účinky a meze:** Vstupy mapa key→intent a přesný key. True jen pro řetězce dont_use nebo pause u tohoto klíče. Chybějící hodnota, use, jiná velikost písmen či novější neznámý záměr vrací false. Bez I/O nebo změny nastavení. Používá se před dvěma informativními oznámeními s vlastními cooldowny 6 h a 24 h; neblokuje související CGM alarmy a výpočet.

**Souvislosti:** [Vlastnictví, časy, čtenáři a větve chyb](../../technika/cgm-provozni-stav.md). [Spuštění služby](../../technika/cgm-monitoring-rizeni.md) a [přenos](../../technika/cgm-prenos-a-okna.md) mají samostatné brány.

<a id="symbol-87725f3bb4817542"></a>
## `BackgroundCgmService._bgClearStaleLluMirror`

**ID:** `SYMBOL-87725f3bb4817542` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1854`

```dart
/// Zahoď ZRCADLO přihlášení k LibreLinkUp v SharedPreferences.
  ///
  /// ⛔ Maže se JEN zrcadlo pro background isolát. E-mail a heslo v secure
  /// storage zůstávají netknuté — kdyby se uživatel k Libre vrátil, zrcadlo
  /// si `LibreLinkUpService.login()` obnoví samo. Nejhorší možný následek
  /// omylu je tedy „background cyklus jede přes server-pull", což je cesta,
  /// která pro Libre stejně funguje (serverový poller). Nikdy nehází.
  static Future<void> _bgClearStaleLluMirror(SharedPreferences prefs)
```

Zkusí odstranit zbytkové přihlášení LLU používané background isolatem.

**Vstupy, výsledek, účinky a meze:** Pokud token i patientId v prefs jsou null, skončí bez mazání; osiřelý region/accountId mohou zůstat. Jinak postupně odstraní token, patientId, region a accountId. Prázdný řetězec není null a také vede k úklidu. Jediný catch pohltí čtecí/mazací chybu; pozdější odstranění se po chybě přeskočí a dřívější se nevrací. Nečte ani nemaže zabezpečené e-mail/heslo a neodvolává účet u Abbottu. Volá přechod na serverovou cestu při prokázané textové identitě Dexcom; sama neověřuje původ serverové odpovědi.

**Souvislosti:** [Vlastnictví, časy, čtenáři a větve chyb](../../technika/cgm-provozni-stav.md). [Spuštění služby](../../technika/cgm-monitoring-rizeni.md) a [přenos](../../technika/cgm-prenos-a-okna.md) mají samostatné brány.

<a id="symbol-65e494ea55944c58"></a>
## `BackgroundCgmService._cycleKeyForPath`

**ID:** `SYMBOL-65e494ea55944c58` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1892`

```dart
/// AUD8-005: klíč „poslední cyklus" pro aktuální cestu.
  static String _cycleKeyForPath()
```

Vybere diagnostický klíč posledního dokončeného cyklu podle aktuální cesty.

**Vstupy, výsledek, účinky a meze:** Bez parametrů čte statické _cyclePath. fgs vrací bg_last_cycle_fgs_at, wm bg_last_cycle_wm_at a vše ostatní včetně fg vrací bg_last_cycle_fg_at. Tato statika je vlastní jednomu isolatu; není sdíleným zámkem. Klíč používají _bgRecordCgmSuccess a checkGlucoseAlarm pro oddělení otevřené aplikace od skutečného pozadí. Samotný getter nic neukládá.

**Souvislosti:** [Vlastnictví, časy, čtenáři a větve chyb](../../technika/cgm-provozni-stav.md). [Spuštění služby](../../technika/cgm-monitoring-rizeni.md) a [přenos](../../technika/cgm-prenos-a-okna.md) mají samostatné brány.

<a id="symbol-b16a19c7a292c127"></a>
## `BackgroundCgmService._recordMeasurementHeartbeat`

**ID:** `SYMBOL-b16a19c7a292c127` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1904`

```dart
/// AUD8-005: heartbeat „poslední CGM" odvozený z ČASU MĚŘENÍ.
  ///
  /// Pravidla:
  ///  * `null` (nemáme čas měření) ⇒ nezapisuj NIC — raději „—" než lež,
  ///  * budoucí čas ⇒ zahoď (vadný vstup: špatná zóna / zamrzlý senzor),
  ///  * **monotónní** ⇒ opožděný nebo opakovaný STARŠÍ bod (druhý CGM zdroj,
  ///    /graph vrací ~12 h zpět) nesmí heartbeat „omladit".
  /// Best-effort — nikdy nehází (nesmí shodit smyčku, a tím alarmy).
  static Future<void> _recordMeasurementHeartbeat(
    SharedPreferences prefs,
    DateTime? measuredAt,
  )
```

Posune čas posledního měření jen dopředu podle známého času CGM bodu.

**Vstupy, výsledek, účinky a meze:** Null nedělá nic. Datum převede na UTC; nad now+2 min jej odmítne, rovnost zdrojová podmínka připouští. Pokud předchozí ISO jde přečíst, nová hodnota musí být přísně pozdější; při nečitelném starém textu může zapsat. Uloží přímo čas měření, nikoli čas vykonání. Nemá dolní mez stáří, vlastní filtr zdroje, preference nebo kalibrace a neznamená čerstvé měření či vyhodnocený alarm. Celý best-effort blok chyby polyká. Srovnání a zápis nejsou transakcí napříč isolaty. Volají záznam úspěchu a checkGlucoseAlarm před dalšími alarmovými branami.

**Souvislosti:** [Vlastnictví, časy, čtenáři a větve chyb](../../technika/cgm-provozni-stav.md). [Spuštění služby](../../technika/cgm-monitoring-rizeni.md) a [přenos](../../technika/cgm-prenos-a-okna.md) mají samostatné brány.

<a id="symbol-d811cb40c8a12c81"></a>
## `BackgroundCgmService._bgRecordFailure`

**ID:** `SYMBOL-d811cb40c8a12c81` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2066`

```dart
/// Zaznamenej NEÚSPĚCH cyklu: kód chyby + čas. [countAsFailure] rozliší
  /// přechodnou chybu (síť/HTTP/expirace) od pouhého „nenakonfigurováno"
  /// (chybí přihlášení) — druhé nezvyšuje počítadlo `bg_consecutive_failures`.
  static Future<void> _bgRecordFailure(
    SharedPreferences prefs,
    String code, {
    bool countAsFailure = true,
  })
```

Zapíše poslední chybu cyklu a samostatně ji předá diagnostické telemetrii.

**Vstupy, výsledek, účinky a meze:** V prvním try ukládá kód, aktuální UTC čas a při countAsFailure=true zvýší čítač z nuly nebo předchozího int. Při false čítač nemění, ale chybu a čas uloží. Druhý nezávislý try volá ErrorTelemetry.recordBackgroundFailure s context path a závažností error/warning. Chyba prvního bloku nezabrání pokusu o telemetrii; chyba druhého nezruší dřívější zápisy. Metoda sama nevolá síť a nedokládá odeslání či souhlas s telemetrií; to vlastní ErrorTelemetry. Používají neúspěšné větve synchronizace.

**Souvislosti:** [Vlastnictví, časy, čtenáři a větve chyb](../../technika/cgm-provozni-stav.md). [Spuštění služby](../../technika/cgm-monitoring-rizeni.md) a [přenos](../../technika/cgm-prenos-a-okna.md) mají samostatné brány.

<a id="symbol-c1643401d6fbe2ef"></a>
## `BackgroundCgmService._markBackendTokenUnavailable`

**ID:** `SYMBOL-c1643401d6fbe2ef` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2153`

```dart
/// AUTH-NIGHT (2026-08-30): zvedni TRVALÝ příznak „background smyčka nemá
  /// použitelný backend token" (= alarmy se nevyhodnocují).
  ///
  /// Časové razítko se zapisuje jen POPRVÉ, aby šlo poznat, JAK DLOUHO stav
  /// trvá; kód chyby se přepisuje vždy (poslední pravda). Best-effort.
  static Future<void> _markBackendTokenUnavailable(
    SharedPreferences prefs,
    String code,
  )
```

Zaznamená začátek trvající nepoužitelnosti backendového přístupu.

**Vstupy, výsledek, účinky a meze:** Čas v epochových milisekundách uloží pouze tehdy, když dosavadní int značka chybí. Existující 0 je také existující značka a nepřepisuje se. Kód příčiny pak ukládá vždy. Jediný catch může při selhání první operace přeskočit zápis kódu; žádný rollback či atomická ochrana souběhu. Nesmaže token, nezačne nové přihlášení a neodešle upozornění. Stav později odstraňuje samostatná úspěšná autentizační cesta; samotné stáří markeru není čas posledního CGM bodu.

**Souvislosti:** [Vlastnictví, časy, čtenáři a větve chyb](../../technika/cgm-provozni-stav.md). [Spuštění služby](../../technika/cgm-monitoring-rizeni.md) a [přenos](../../technika/cgm-prenos-a-okna.md) mají samostatné brány.

<a id="symbol-b529ba7fd38a740e"></a>
## `BackgroundCgmService._bgIsServiceRunning`

**ID:** `SYMBOL-b529ba7fd38a740e` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2422`

```dart
/// „Běží foreground služba?" — `null`, když se to nedá zjistit.
  static Future<bool?> _bgIsServiceRunning()
```

Vrátí zjištěný nativní stav služby nebo neznámo při selhání dotazu.

**Vstupy, výsledek, účinky a meze:** Volá FlutterBackgroundService.isRunning a vrací jeho bool; při výjimce null. Nespouští službu a nečte uložené přání, čas měření nebo stav alarmu. Používá provozní tep. Rozlišuje nedostupný údaj od známého false; RAM test ověřuje tuto adaptaci, nikoli skutečný Android proces.

**Souvislosti:** [Vlastnictví, časy, čtenáři a větve chyb](../../technika/cgm-provozni-stav.md). [Spuštění služby](../../technika/cgm-monitoring-rizeni.md) a [přenos](../../technika/cgm-prenos-a-okna.md) mají samostatné brány.

<a id="symbol-f1de25c51f2b2b75"></a>
## `BackgroundCgmService._bgRecordCgmSuccess`

**ID:** `SYMBOL-f1de25c51f2b2b75` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2431`

```dart
/// Zaznamenej ÚSPĚŠNÝ fetch CGM (data máme) — zdroj čtení + značka cyklu.
  ///
  /// AUD8-005: [measuredAt] = čas MĚŘENÍ nejnovějšího staženého bodu. Jen ten
  /// posouvá heartbeat „Poslední CGM"; úspěšná HTTP odpověď sama o sobě NE
  /// (server ochotně vrátí 200 i na hodiny stará data).
  static Future<void> _bgRecordCgmSuccess(
    SharedPreferences prefs,
    String source, {
    DateTime? measuredAt,
  })
```

Oddělí dokončený cyklus, zdroj a čas měření v provozní evidenci.

**Vstupy, výsledek, účinky a meze:** Zapíše jeden nowIso do legacy bg_last_success_at a do klíče z _cycleKeyForPath, potom text zdroje. Tyto tři operace mají společný catch. Následně vždy zkusí _recordMeasurementHeartbeat s measuredAt, i když první zápis selhal. Null měření tedy dovolí nové razítko cyklu, ale neomladí čas CGM. Nemění počítadlo selhání ani chybu. Volají přímá LLU a serverová stahovací větev; předání source String není vlastní ověření katalogového ID.

**Souvislosti:** [Vlastnictví, časy, čtenáři a větve chyb](../../technika/cgm-provozni-stav.md). [Spuštění služby](../../technika/cgm-monitoring-rizeni.md) a [přenos](../../technika/cgm-prenos-a-okna.md) mají samostatné brány.

<a id="symbol-ce074565e03b31e8"></a>
## `BackgroundCgmService._bgZapisStavSyai`

**ID:** `SYMBOL-ce074565e03b31e8` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1654`

```dart
/// 🔌 SYAI (fáze 2): zápis stavu Syai po kontrole účtu — čas posledního
  /// měření (živost, hlídač stáří), heartbeat „Poslední CGM" (jen když
  /// jiné čtení není) a ověření odesílatele = JEN VAROVÁNÍ (rozhodnutí
  /// majitele 25. 10. 2026: hodnota se BERE VŽDY; nesoulad ⇒ jedna hláška
  /// při změně stavu, nejvýš 1× / 24 h). ⛔ Nikdy nehází.
  static Future<void> _bgZapisStavSyai(
    SharedPreferences prefs,
    SyaiKrokPozadi syai, {
    required bool jineCteni,
  })
```

Po kontrole změny účtu zapíše, co krok fronty Syai zjistil.

**Vstupy, výsledek, účinky a meze:** Přebírá krok fronty Syai a příznak `jineCteni` (jsou data z Libre nebo serveru). Nejnovější čas měření Syai zapíše jen tehdy, když je novější než uložený; bez jiného čtení navíc zaznamená provozní úspěch CGM s tímto časem měření. Při nových položkách spustí ověření odesílatele s časy alarmových měření a podle uloženého stavu varování nejvýš požádá o jednu informativní notifikaci. Hodnotu nezahazuje. Celé tělo je v jednom catch, chyba jde jen do ladicího výpisu a dřívější zápisy zůstanou. Volá se až po kontrole změny účtu a před výběrem alarmových řad; glukózový alarm sám nevyhodnocuje a jeho chyba alarmy nezastaví. Pravidla varování popisuje [Syai: varování](../../technika/syai-varovani.md). Popis platí pro vydané APK 1.41.0+55, APK 1.46.0+60, APK 1.46.2+62 nainstalované 17. 11. 2026 i pro současný kód repozitáře (přidáno v `5240b2ef4`, tělo shodné); je přečtený ze zdroje, nikoli vykonaný.

**Souvislosti:** [Vlastnictví, časy, čtenáři a větve chyb](../../technika/cgm-provozni-stav.md), [celý průchod synchronizace](../../technika/cgm-synchronizace-celek.md).

<a id="symbol-04fd10541e979e5c"></a>
## `BackgroundCgmService._bgRecordPushSuccess`

**ID:** `SYMBOL-04fd10541e979e5c` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2453`

```dart
/// Zaznamenej ÚSPĚŠNÝ push na server → vyčisti chybu a vynuluj počítadlo.
  /// [clearError] = smaž navěšenou chybu. `false` použij, když cyklus sice
  /// dopadl dobře, ale JEN díky záchranné síti (viz fallback na server-pull
  /// v `_bgSyncCGM`): data teču, takže počítadlo selhání se nuluje, ale kód
  /// `llu_http_400` musí zůstat vidět — jinak by se ztišením zakryla informace,
  /// že přímá LLU cesta je rozbitá, a nikdo by ji neopravil.
  static Future<void> _bgRecordPushSuccess(
    SharedPreferences prefs, {
    bool clearError = true,
  })
```

Zapíše čas úspěchu odesílací větve a obnoví počet po sobě jdoucích chyb.

**Vstupy, výsledek, účinky a meze:** V jednom try zapíše aktuální UTC čas do sdíleného push klíče a nulu do čítače. Při clearError=true zkusí postupně odstranit kód a čas chyby; výchozí je true. Při false zachová oba, aby úspěch záložního serverového čtení nezakryl chybu přímé LLU cesty. Selhání prvního mazání přeskočí druhé; dřívější timestamp/nula mohou zůstat. Samotný helper neověřuje HTTP, přijetí jednotlivých položek ani zdroj měření. Volající jej používají i po serverovém fallbacku nebo bez nového POST, proto není samostatnou serverovou potvrzenkou.

**Souvislosti:** [Vlastnictví, časy, čtenáři a větve chyb](../../technika/cgm-provozni-stav.md). [Spuštění služby](../../technika/cgm-monitoring-rizeni.md) a [přenos](../../technika/cgm-prenos-a-okna.md) mají samostatné brány.

<a id="symbol-c74dca4a2d5b920c"></a>
## `BackgroundCgmService.recordForegroundPushSuccess`

**ID:** `SYMBOL-c74dca4a2d5b920c` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2476`

```dart
/// BUG1 (2026-07): foreground push heartbeat. Hlavní isolate (SyncService)
  /// úspěšně odeslal glukózu na server → posuň sdílený „poslední odeslání"
  /// heartbeat (`bg_last_push_success_at`, TENTÝŽ klíč jako background isolate),
  /// aby stav v Nastavení/dashboardu neukazoval „--", když se pushuje čistě
  /// z foregroundu. Píše ZÁMĚRNĚ jen timestamp — NEresetuje
  /// `bg_consecutive_failures` ani `bg_last_error_*` (to je health BACKGROUND
  /// monitoringu; úspěšný foreground push o jeho zdraví nevypovídá).
  /// SharedPreferences přežívá napříč isolaty; best-effort — nikdy neshodí sync.
  static Future<void> recordForegroundPushSuccess()
```

Po odeslání z otevřené aplikace doplní sdílený čas posledního push.

**Vstupy, výsledek, účinky a meze:** Sama získá SharedPreferences a uloží pouze UTC timestamp do téhož klíče jako pozadí. Celý pokus má catch. Nemění kód chyby, čas chyby nebo čítač background selhání; úspěch otevřené aplikace neprokazuje zdraví služby. Volá SyncService po úspěšné odesílací větvi. Neprovádí vlastní síť, kontrolu přijetí položek nebo reload cache.

**Souvislosti:** [Vlastnictví, časy, čtenáři a větve chyb](../../technika/cgm-provozni-stav.md). [Spuštění služby](../../technika/cgm-monitoring-rizeni.md) a [přenos](../../technika/cgm-prenos-a-okna.md) mají samostatné brány.

<a id="symbol-3d0924de3cb385f8"></a>
## `BackgroundCgmService.getHealthSnapshot`

**ID:** `SYMBOL-3d0924de3cb385f8` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2494`

```dart
/// O-04: read-only snímek health stavu background monitoringu pro UI
  /// (settings_page). Klíče píše jiný isolate → `reload()` vynutí čerstvá data.
  static Future<BgMonitorHealth> getHealthSnapshot()
```

Načte neměnný snímek provozní evidence pro Nastavení a Přehled.

**Vstupy, výsledek, účinky a meze:** Získá prefs mimo catch, pak zkusí reload s vlastním catch. I při selhání reload pokračuje se stávající cache. Vnitřní parse převede známé ISO časy na místní; nečitelný text je null. Načte osm časů, kód chyby, zdroj a čítač s default 0; neomezuje záporné čítače ani nekontroluje čerstvost všech polí. Selhání získání prefs či typového getteru mimo reload může propagovat. Funkce je pouze čtení a neurčuje jedno společné zdravý/nezdravý. Konkrétní barvy a prahy vlastní Settings/Dashboard.

**Souvislosti:** [Vlastnictví, časy, čtenáři a větve chyb](../../technika/cgm-provozni-stav.md). [Spuštění služby](../../technika/cgm-monitoring-rizeni.md) a [přenos](../../technika/cgm-prenos-a-okna.md) mají samostatné brány.

<a id="symbol-c32d31cee8191c3a"></a>
## `BackgroundCgmService.getHealthSnapshot.parse`

**ID:** `SYMBOL-c32d31cee8191c3a` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2501`

```dart
DateTime? parse(String key)
```

Převede jednu uloženou časovou položku na místní DateTime.

**Vstupy, výsledek, účinky a meze:** Lokální helper přebírá klíč a uzavírá konkrétní prefs. Chybějící String je null, jinak DateTime.tryParse a toLocal; chybný text je null. GetString při typové chybě může vyhodit výjimku, kterou helper sám nechytá. Výsledek zachovává časový okamžik, neměří stáří ani neověřuje časové pásmo původního senzoru. Volá getHealthSnapshot pro osm samostatných diagnostických časů.

**Souvislosti:** [Vlastnictví, časy, čtenáři a větve chyb](../../technika/cgm-provozni-stav.md). [Spuštění služby](../../technika/cgm-monitoring-rizeni.md) a [přenos](../../technika/cgm-prenos-a-okna.md) mají samostatné brány.

<a id="symbol-d20ec760c654af97"></a>
## `BgMonitorHealth`

**ID:** `SYMBOL-d20ec760c654af97` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:6591`

```dart
class BgMonitorHealth
```

Předává čtenářům neměnné časové a chybové údaje služby.

**Vstupy, výsledek, účinky a meze:** Třída obsahuje osm nullable DateTime, nullable kód chyby a zdroj a int čítač. Je to DTO bez I/O, plánování a automatické klasifikace čerstvosti. Časy dodané getHealthSnapshot jsou místní, konstruktor ale přijme libovolné DateTime bez normalizace. hasActivity a hasError mají nezávislé jednoduché predikáty; ani jeden neprokazuje alarmové doručení, nový CGM bod nebo běh nativní služby. Používají Nastavení i Dashboard s vlastními podmínkami.

**Souvislosti:** [Vlastnictví, časy, čtenáři a větve chyb](../../technika/cgm-provozni-stav.md). [Spuštění služby](../../technika/cgm-monitoring-rizeni.md) a [přenos](../../technika/cgm-prenos-a-okna.md) mají samostatné brány.

<a id="symbol-e2b3ccf8ea90e6be"></a>
## `BgMonitorHealth.new`

**ID:** `SYMBOL-e2b3ccf8ea90e6be` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:6597`

```dart
const BgMonitorHealth({
    this.lastAttemptAt,
    this.lastCgmSuccessAt,
    this.lastReadingAt,
    this.lastCycleFgsAt,
    this.lastCycleWmAt,
    this.lastCycleFgAt,
    this.lastPushSuccessAt,
    this.lastErrorAt,
    this.lastErrorCode,
    this.lastReadingSource,
    this.consecutiveFailures = 0,
  })
```

Sestaví snímek z již získaných údajů bez dalšího čtení.

**Vstupy, výsledek, účinky a meze:** Const pojmenovaný konstruktor přiřadí všechny předané nullable časy/řetězce; čítač má default 0. Nemá validaci kladnosti čítače, časových vztahů nebo stáří a neodvozuje chybějící čas z jiného. Vytváří jej getHealthSnapshot; testové a jiné volání mohou předat také UTC a neobvyklé hodnoty.

**Souvislosti:** [Vlastnictví, časy, čtenáři a větve chyb](../../technika/cgm-provozni-stav.md). [Spuštění služby](../../technika/cgm-monitoring-rizeni.md) a [přenos](../../technika/cgm-prenos-a-okna.md) mají samostatné brány.

<a id="symbol-32d30c0080da0157"></a>
## `BgMonitorHealth.hasActivity`

**ID:** `SYMBOL-32d30c0080da0157` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:6648`

```dart
/// Byla vůbec kdy zaznamenána nějaká aktivita (poznáme „ještě neběželo").
  bool get hasActivity
```

Rozpozná, zda je vyplněn aspoň jeden z osmi evidovaných časů.

**Vstupy, výsledek, účinky a meze:** OR zahrnuje pokus, legacy úspěch CGM, čas měření, tři cesty cyklu, čas push a čas chyby. Samotný zdroj, kód chyby nebo nenulový čítač aktivitou podle getteru nejsou. Vyplněný čas chyby naopak stačí i bez úspěchu. Neprovádí porovnání s now, takže velmi stará aktivita je stále aktivita.

**Souvislosti:** [Vlastnictví, časy, čtenáři a větve chyb](../../technika/cgm-provozni-stav.md). [Spuštění služby](../../technika/cgm-monitoring-rizeni.md) a [přenos](../../technika/cgm-prenos-a-okna.md) mají samostatné brány.

<a id="symbol-9f2f528d6b6aae48"></a>
## `BgMonitorHealth.hasError`

**ID:** `SYMBOL-9f2f528d6b6aae48` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:6659`

```dart
/// True, když je aktuálně navěšená chyba (od posledního úspěšného pushe).
  bool get hasError
```

Rozpozná přítomný kód chyby nezávisle na čase a čítači.

**Vstupy, výsledek, účinky a meze:** True právě když lastErrorCode není null. I prázdný String je true; samotný čas chyby nebo kladný počet selhání bez kódu true nevytvoří. Nezjišťuje, zda novější úspěch chybu věcně překonal, ani zda existuje dost dat pro alarm. Stav čtenář interpretuje spolu s konkrétními časy.

**Souvislosti:** [Vlastnictví, časy, čtenáři a větve chyb](../../technika/cgm-provozni-stav.md). [Spuštění služby](../../technika/cgm-monitoring-rizeni.md) a [přenos](../../technika/cgm-prenos-a-okna.md) mají samostatné brány.
