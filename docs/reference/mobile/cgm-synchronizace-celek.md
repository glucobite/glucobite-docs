# Reference mobilu: celá synchronizace CGM

[Celkový tok](../../technika/cgm-synchronizace-celek.md) · [Navazující upozornění](../../technika/cgm-navazujici-upozorneni.md) · [Index](../README.md) · [Platnost](../../zmeny/vydani.md)

Pět zbývajících definic tohoto souboru. Původní celé řídicí tělo a jeho vnořené části mají vykonání s výslovnými RAM hranicemi. Není to spuštění celé aplikace nebo nové převzetí interních algoritmů dodaných poskytovatelů. Vykonání se týká revize souboru z 19. října (`acea272d`). Řídicí tělo se do vydaného APK 1.41.0+55 změnilo a jeho karta popisuje tento vydaný stav; od vydaného APK 1.43.0+57 (změna R1-C `488b56866`; tedy i ve vydaných APK 1.44.0+58 a 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 a v současném kódu repozitáře) tělo navíc čte přímo Dexcom Share, což karta uvádí v odstavci Současný kód; ten popisuje podobu od vydaného APK 1.44.0+58, která navíc rozlišuje Dexcom jako druhý senzor (`druhySenzor`). Čtyři vnořené definice níže jsou beze změny, jen posunuté. Tři pomocné definice přidané do vydaného APK 1.41.0+55 (`smiVzitLease`, `_bgSyncCGMZPodnetuSyai` a vnořená `ucetSeZmenil`) mají vlastní karty na konci stránky; jsou přečtené ze zdroje, ne vykonané.

<a id="symbol-d3eb2f59a2579cf3"></a>

**Omezené doplnění z 5. 11. 2026:** [Níže uvedené karty](#cgm-bg-dexcom-delta-20261105) popisují vnořený přímý Dexcom helper, jeho nový příznak druhého senzoru a čistý plánovací helper. Původní úplný průchod má svůj starší datovaný posudek; tato revize obnovuje jen uvedené části, nikoli celou funkci. 
## `BackgroundCgmService._bgSyncCGM`

**ID:** `SYMBOL-d3eb2f59a2579cf3` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:3352`

```dart
static Future<void> _bgSyncCGM()
```

Provede jeden složený pokus o CGM synchronizaci a navazující mobilní úlohy.

**Vstupy, výsledek, účinky a meze:** Popis vznikl nad vydaným APK 1.41.0+55; od vydaného APK 1.43.0+57 (R1-C; i ve vydaných APK 1.44.0+58 a 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 a na HEAD) tělo navíc čte přímo Dexcom Share (viz omezené doplnění a odstavec Současný kód). Bez parametrů nejprve převezme a vynuluje podnět Syai, získá a obnoví předvolby, zkusí 120sekundovou lease a zpětně ověří vlastníka. Platnou cizí lease smí převzít jen podnět Syai, a to jen od běhu, který si zapsal značku doběhnutí; tu po získání lease zapisuje vnitřní finally, pokud lease stále patří tomuto běhu. Tato rezervace není atomický zámek ani lhůta pro dokončení operace. Po jejím získání nastaví čas pokusu a nezávisle zkusí denní dávku, zásoby a frontu. Adresu serveru čte ze zrcadla pro izolát; neznámá adresa znamená průchod bez tokenu se záznamem no_server_configured. Načte či jednou obnoví backendový token s typem výsledku a při jeho absenci eviduje stav. Potom proběhne krok Syai, příznak živého zdroje a kontrola odpojeného zdroje. Bez tokenu se vrátí, pokud [brána bez tokenu](../../technika/cgm-synchronizace-celek.md#bez-tokenu) čtení nepovolí nebo chybí lokální zdroj (přímé LLU nebo Syai; od vydaného APK 1.43.0+57, tedy i v APK 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, také přímý Dexcom s uloženými údaji); jinak čte jen lokální zdroj a serverové kroky vynechá. Podle nenull LLU zrcadel zvolí přímé LLU nebo server. LLU chybu převádí guard na kód a serverová záloha, dostupná jen s tokenem, vyčistí částečné readings. Bez dat z Libre i serveru pokračuje jen s měřeními Syai. Změna účtu či serveru během průchodu vede k návratu bez vyhodnocení alarmu, bez zápisu stavu Syai, bez odsunutí pojistky mrtvého muže a bez pushe, protože načtená data mohou patřit předchozímu účtu; alarm vyhodnotí až další průchod pod novým účtem. AlarmExtra doplňuje pouze výběr alarmu; měření Syai vstupují do téhož výběru. U vybraných cílů vezme nejvýše 40 bodů pro trend a zavolá prahový evaluátor; potom řeší informaci o prioritě a watchdog nad původními readings a čerstvými měřeními Syai. Následují chráněné větve chytrých upozornění, kontrol po jídle, nočního vzorce a wearable/proactive informací, jejichž přesné brány popisuje kontext. Push i push měření Syai proběhnou jen s tokenem, známou adresou a nezměněným účtem. Serverová cesta body neposílá zpět a zaznamená aktivitu, pokud nějaké body dodala. Přímá LLU cesta vybere high-water okno, při 401/403 může jednou obnovit přístup a zopakovat POST; pouze 200/201 označí úspěch podle odeslaných řádků. Vnější catch se pokusí evidovat exception. Flush je až za ním, nikoli ve vnitřním finally, takže dřívější return jej přeskočí. Metoda sama nepřidává kontrolu zapnutí monitorování. Časové markery ani HTTP status nejsou potvrzením měření, alarmu nebo přečtení. Celé tělo revize z 19. října (`acea272d`) se vykonalo s dvanácti původními podpůrnými helpery a výslovnými RAM hranicemi algoritmů a účinků; nejde o celý produkční runtime nebo klinickou záruku. Části přidané do vydaného APK 1.41.0+55 jsou přečtené ze zdroje, nikoli vykonané. [Co se od té revize změnilo](../../technika/cgm-synchronizace-celek.md#zmeny-tela).

**Současný kód** (HEAD `c11ab06b7`; je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026; tělo `_bgSyncCGM` je v 1.46.0+60, v 1.46.2+62 i na HEAD `c11ab06b7` shodné): Údaje Dexcomu načte nejvýš jednou za průchod (`DexcomPozadiKlient.nactiUdaje`). Bez LLU zrcadel nejdřív zkusí přímé čtení (`nactiDexcomPrimo`). Při úspěchu zaznamená úspěch CGM a s tokenem podle `dotahnoutServerPoDexcomuPrimo` doplní serverová data jen do alarmExtra. Při neúspěchu vyprázdní readings a pokračuje serverem (jen s tokenem). Bez tokenu průchod nekončí, je-li jediným lokálním zdrojem přímý Dexcom. Když po selhání LLU nedodá data ani serverová záloha (ta jen s tokenem), zkusí přímý Dexcom; teprve bez něj a bez dat Syai pro alarm průchod skončí. Druhý senzor pro alarm se v LLU větvi posuzuje i bez tokenu: nejdřív přímý Dexcom (`druhySenzor: true`), server jen s tokenem. Data z přímého Dexcomu se na server nepushují. Neúspěch přímého Dexcomu brání vymazání chybového stavu po pushi. Prahy ani výběr alarmu se tím nemění.

**Souvislosti:** [Fáze, přístup, lease, LLU a push](../../technika/cgm-synchronizace-celek.md), [všechny navazující notifikační bloky](../../technika/cgm-navazujici-upozorneni.md).

<a id="symbol-fe6a04d9453cd8c9"></a>
## `BackgroundCgmService._bgSyncCGM.fetchFromLlu`

**ID:** `SYMBOL-fe6a04d9453cd8c9` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:3874`

```dart
Future<String?> fetchFromLlu()
```

Získá a zpracuje přímý LLU graf do sdíleného readings,nebo vrátí strojový kód pro zálohu.

**Vstupy, výsledek, účinky a meze:** Uzavírá prefs, počáteční lluToken/patientId a seznam readings. Null identita vrací no_llu_creds. Chybějící či prázdné accountId zkusí získat přes relogin; při neúspěchu může přesto pokračovat původním tokenem. Login-id čte ze secure storage s potlačením chyby. FetchGraph čte region při každém volání. HTTP 401 znamená relogin a jedno opakování; pouze 200 se parsuje. Potřebuje neprázdné graphData a číselnou jednotku z connection.glucoseMeasurement. Každá mapová položka se String Timestamp projde parserem hodnoty s jednotkou položky nebo grafu a společným parserem času s jednou načteným pásmem profilu. Nepoužitelná hodnota, neplatný nebo budoucí čas se přeskočí. Přidává pouze value, UTC timestamp, source=libre_api a idempotency_key z epochových sekund. Prázdný výsledek vrací no_readings. Úspěch označuje nejnovější čas měření, nikoli čas stažení. Celý parse nemá vlastní catch; vnější guard převede výjimku a fallback vyčistí i již přidané řádky. Formát Abbottu, jednotkový a pásmový algoritmus měly v tomto testu náhradní poskytovatele; umělý ISO vstup není jejich úplné ověření.

**Souvislosti:** [Fáze, přístup, lease, LLU a push](../../technika/cgm-synchronizace-celek.md), [všechny navazující notifikační bloky](../../technika/cgm-navazujici-upozorneni.md).

<a id="symbol-a4f63d023bc60280"></a>
## `BackgroundCgmService._bgSyncCGM.fetchFromLlu.fetchGraph`

**ID:** `SYMBOL-a4f63d023bc60280` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:3913`

```dart
Future<http.Response> fetchGraph(String token)
```

Sestaví jeden aktuální LLU GET a jeho 15sekundové HTTP čekání.

**Vstupy, výsledek, účinky a meze:** Přebírá token jako String a uzavírá prefs, patientId a nullable loginId. Při každém volání přečte region, jinak použije api-eu.libreview.io. Sestaví GET na /llu/connections/patientId/graph a původní lluGraphHeaders s právě načteným accountId. Vrací Future\<Response> s 15sekundovým timeoutem HTTP čekání. Nemá vlastní relogin, parsování, kontrolu statusu nebo catch; ty jsou ve volajícím. Změna regionu při obnově se může projevit v druhém GET, ale patientId zůstává zachycený z počátku průchodu. Těchto 15 sekund není timeout celého CGM cyklu ani garance zrušení skutečného vzdáleného požadavku.

**Souvislosti:** [Fáze, přístup, lease, LLU a push](../../technika/cgm-synchronizace-celek.md), [všechny navazující notifikační bloky](../../technika/cgm-navazujici-upozorneni.md).

<a id="symbol-38eeff95d843e7fb"></a>
## `BackgroundCgmService._bgSyncCGM.@onException:1`

**ID:** `SYMBOL-38eeff95d843e7fb` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:4025`

**Pojmenovaná událost:** `lluFetch.exceptionClassified`.

```dart
(code)
```

Předá klasifikovanou LLU výjimku provozní evidenci před přepnutím na zálohu.

**Vstupy, výsledek, účinky a meze:** Pojmenovaná událost lluFetch.exceptionClassified přebírá String code z guardLluFetch a přímo vrací _bgRecordFailure(prefs, code). Sama chybu neklasifikuje, nečistí readings a nestahuje server. Guard na callback čeká, ale jeho vlastní chybu potlačí, aby mohl vrátit původní LLU kód. Původní callback byl dosažen při neplatné či částečně zpracované odpovědi i původním 15sekundovém timeoutu. RAM poskytovatel evidence není skutečné odeslání telemetrie.

**Souvislosti:** [Fáze, přístup, lease, LLU a push](../../technika/cgm-synchronizace-celek.md), [všechny navazující notifikační bloky](../../technika/cgm-navazujici-upozorneni.md).

<a id="symbol-ac6514875d72e0a1"></a>
## `BackgroundCgmService._bgSyncCGM.@map:1`

**ID:** `SYMBOL-ac6514875d72e0a1` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:4770`

**Pojmenovaná událost:** `proactiveRiskHours.toInteger`.

```dart
(e)
```

Převede každé serverem dodané rizikové číslo hodiny na int před uloženímCSV.

**Vstupy, výsledek, účinky a meze:** Pojmenovaná událost proactiveRiskHours.toInteger přebírá prvek seznamu, přetypuje jej na num a vrátí toInt. Desetinnou část odřízne. Neověřuje rozsah 0–23, neodstraňuje duplicity a neprovádí časový převod. Nečíselný prvek vyhodí chybu, kterou zachytí až celý proactive blok; poll marker již byl zapsaný a další alerty i pokrytí se v tomto bloku přeskočí. Chybějící seznam caller nahradí prázdným. Callback je vykonaný původní kód, nikoli potvrzení klinické vhodnosti serverem vybraných hodin.

**Souvislosti:** [Fáze, přístup, lease, LLU a push](../../technika/cgm-synchronizace-celek.md), [všechny navazující notifikační bloky](../../technika/cgm-navazujici-upozorneni.md).

<a id="symbol-263811d119463d23"></a>
## `BackgroundCgmService.smiVzitLease`

**ID:** `SYMBOL-263811d119463d23` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:3321`

```dart
/// ZK-2: smí tenhle běh vzít lease? Čistá funkce (testy s falešnými
  /// hodinami). Lease vypršel ⇒ ano (jako dřív). Platný lease ⇒ jen podnět
  /// Syai a jen když držitel prokazatelně DOBĚHL ([hotovo] == [vlastnik]).
  /// V nejistotě (chybí vlastník) ⇒ ne — jako dřív, fail-open zajistí TTL.
  @visibleForTesting
  static bool smiVzitLease({
    required int nowMs,
    required int leaseUntilMs,
    required String? vlastnik,
    required String? hotovo,
    required bool podnetSyai,
  })
```

Čistě rozhodne, zda tento průchod smí vzít rezervaci běhu.

**Vstupy, výsledek, účinky a meze:** Vypršená lease (teď ≥ expirace, chybějící klíč = 0) dovolí vždy. Platnou lease smí převzít jen podnět Syai, a to jen když je uložený vlastník neprázdný a shoduje se se značkou doběhnutí. Bez I/O; zápis lease a zpětné ověření vlastníka dělá synchronizace sama. Při `false` se průchod vrátí před připomínkami i alarmy; vyhodnotí je běh, který lease drží, nebo další průchod. Lease vyprší nejpozději po 120 sekundách, takže nezablokuje trvale. [Rezervace běhu](../../technika/cgm-synchronizace-celek.md#lease). Popis platí pro vydané APK 1.41.0+55, APK 1.46.0+60, APK 1.46.2+62 nainstalované 17. 11. 2026 i pro současný kód repozitáře (přidáno v `c58c7884d`, tělo shodné); je přečtený ze zdroje, nikoli vykonaný.

**Souvislosti:** [Fáze, přístup, lease, LLU a push](../../technika/cgm-synchronizace-celek.md), [Syai v telefonu](../../technika/syai-prijem-a-fronta.md).

<a id="symbol-d1c0907507befccc"></a>
## `BackgroundCgmService._bgSyncCGMZPodnetuSyai`

**ID:** `SYMBOL-d1c0907507befccc` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:3338`

```dart
/// ZK-2: 60s tik s novým měřením Syai ⇒ cyklus; `true` = cyklus opravdu
  /// proběhl (vzal lease a doběhl). Přeskočený běh ⇒ `false` ⇒ hlídač změnu
  /// nepotvrdí a zkusí to příští tik.
  static Future<bool> _bgSyncCGMZPodnetuSyai()
```

Spustí jeden průchod synchronizace jako podnět Syai a ohlásí, zda doběhl.

**Vstupy, výsledek, účinky a meze:** Nastaví statický příznak podnětu, zavolá `_bgSyncCGM` (ta jej přečte a vynuluje před prvním čekáním) a ve finally příznak vynuluje. Vrátí `true`, když se zvýšilo počitadlo doběhnutých průchodů z podnětu Syai; to zvyšuje vnitřní finally synchronizace po získání lease. `true` proto platí i po předčasném návratu (bez tokenu, změna účtu, žádná data) nebo výjimce uvnitř a nepotvrzuje vyhodnocený alarm. `false` znamená odmítnutou lease nebo ústup před vnitřním blokem. Volá ji 60sekundová kontrola alarmů přes hlídač fronty Syai, který při `false` změnu nepotvrdí a zkusí příští tik. Alarm z nového měření Syai tak může přijít do minuty místo pěti; prahy se nemění. Popis platí pro vydané APK 1.41.0+55, APK 1.46.0+60, APK 1.46.2+62 nainstalované 17. 11. 2026 i pro současný kód repozitáře (přidáno v `c58c7884d`, tělo shodné); je přečtený ze zdroje, nikoli vykonaný.

**Souvislosti:** [Fáze, přístup, lease, LLU a push](../../technika/cgm-synchronizace-celek.md), [Syai v telefonu](../../technika/syai-prijem-a-fronta.md).

<a id="symbol-495827d2ce5100cb"></a>
## `BackgroundCgmService._bgSyncCGM.ucetSeZmenil`

**ID:** `SYMBOL-495827d2ce5100cb` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:3547`

```dart
Future<bool> ucetSeZmenil()
```

Zjistí, zda se během průchodu změnil účet nebo server.

**Vstupy, výsledek, účinky a meze:** Vnořená funkce uzavírá předvolby a klíč účtu zachycený na začátku průchodu. Při každém volání zkusí znovu načíst předvolby (chyba se potlačí) a porovná klíč; změna nastane jen tehdy, když klíč na začátku existoval a teď je jiný. Chyběl-li klíč na začátku (stav před migrací 1.36), vrací vždy `false`. Volá se pětkrát: u příznaku živého zdroje, v bráně bez tokenu, před alarmy, před Libre pushem a před pushem Syai. Změna před alarmy vede k návratu bez vyhodnocení alarmů, bez zápisu stavu Syai, bez odsunutí pojistky a bez pushe; důvod je jen v ladicím výpisu (FIND-D3-932). Pozdější změna před pushem už provedené vyhodnocení nevrací. [Kontrola změny účtu v průchodu](../../technika/cgm-synchronizace-celek.md#bez-tokenu). Popis platí pro vydané APK 1.41.0+55, APK 1.46.0+60, APK 1.46.2+62 nainstalované 17. 11. 2026 i pro současný kód repozitáře (přidáno v `e3a717d7d`, tělo shodné); je přečtený ze zdroje, nikoli vykonaný.

**Souvislosti:** [Fáze, přístup, lease, LLU a push](../../technika/cgm-synchronizace-celek.md), [Syai v telefonu](../../technika/syai-prijem-a-fronta.md).


<a id="cgm-bg-dexcom-delta-20261105"></a>

# Doplněk: plánovací helper a diagnostika doplňkového Dexcomu



Čtyři následující role jsou samostatně přečtené malé jednotky. Vnořený `nactiDexcomPrimo` existoval už před touto změnou; nová individuální karta není novou produktovou funkcí. [Technický výklad a tabulka všech osmi vstupů](../../technika/cgm-synchronizace-celek.md#cgm-plan-cesty-20261105) odlišují deklarovaný seznam od skutečně provedené synchronizace. Žádné skutečné účty, předvolby, logy, síť nebo senzory nebyly při této revizi otevřeny.



<a id="symbol-56d4cc0d0e5ee4ba"></a>

## `BackgroundCgmService.planCestyCgm`

**Identita:** `SYMBOL-56d4cc0d0e5ee4ba` · **Zdrojový rozsah:** 2783–2797 · 5. 11. 2026, **NOT_EXECUTED**.

Úplný podpis ze zdroje (tělo popisují následující odstavce):

```dart
  static List<KrokCestyCgm> planCestyCgm({
    required bool maLlu,
    required bool maDexcomPrimo,
    required bool maServer,
  }) =>
```

**Výstupní typ:** `List<KrokCestyCgm>`.

**Vstupy:**

- `maLlu: bool`; povinný pojmenovaný. Vstupní příznak LLU, nikoli ověřený stav připojení.
- `maDexcomPrimo: bool`; povinný pojmenovaný. Příznak přímého Dexcom kandidáta, ne doklad úspěšného čtení.
- `maServer: bool`; povinný pojmenovaný. Vstupní příznak serverové cesty, ne platný token nebo dosažitelnost serveru.

**Účel:** Čisté vytvoření seznamu kroků z tří bool vstupů.

**Postup a větve:** Při maLlu=true začne llu, připojí server jen při maServer a dexcomPrimo jen při maDexcomPrimo. Jinak připojí případný dexcomPrimo a potom případný server. Při všech false vrátí prázdný seznam.

**Výsledek:** `List<KrokCestyCgm>` v tomto přesném pořadí; zdrojové list literály nejsou const a helper nevrací procesovou cache.

**Účinky:** Žádné vlastní I/O, preference, účty, síť, alarmy nebo čtení senzoru. Pouze sestavení návratového seznamu.

**Chyby a meze:** Povinné parametry typu `bool` nepřijímají `null`. Není zde vlastní zachytávání výjimek ani běhové ověřování dostupnosti zdrojů; výsledek nepotvrzuje úspěch každého kroku.

**Návaznosti:** V cíleném literálním hledání planCestyCgm( v mobile/lib nalezena jen deklarace; další match je jméno testového souboru bez otevření jeho těla. Není to důkaz globální absence volání.

**Čas a dostupnost:** DECLARED_NO_RUNTIME_CALLER_FOUND_IN_SCOPED_LIB_SEARCH. Výstup není doložené skutečně prováděné pořadí síťových požadavků.

**Příklady / kontroly — NOT_EXECUTED:**

- `D77-BG-PLAN-NR-01`: maLlu=false, maDexcomPrimo=false, maServer=false → `[]`.
- `D77-BG-PLAN-NR-02`: maLlu=false, maDexcomPrimo=false, maServer=true → `[server]`.
- `D77-BG-PLAN-NR-03`: maLlu=false, maDexcomPrimo=true, maServer=false → `[dexcomPrimo]`.
- `D77-BG-PLAN-NR-04`: maLlu=false, maDexcomPrimo=true, maServer=true → `[dexcomPrimo, server]`.
- `D77-BG-PLAN-NR-05`: maLlu=true, maDexcomPrimo=false, maServer=false → `[llu]`.
- `D77-BG-PLAN-NR-06`: maLlu=true, maDexcomPrimo=false, maServer=true → `[llu, server]`.
- `D77-BG-PLAN-NR-07`: maLlu=true, maDexcomPrimo=true, maServer=false → `[llu, dexcomPrimo]`.
- `D77-BG-PLAN-NR-08`: maLlu=true, maDexcomPrimo=true, maServer=true → `[llu, server, dexcomPrimo]`.

<a id="symbol-d4a7193e6cdc4b6a"></a>

## `BackgroundCgmService.zapsatSelhaniDexcomuDoDiagnostiky`

**Identita:** `SYMBOL-d4a7193e6cdc4b6a` · **Zdrojový rozsah:** 2807–2808 · 5. 11. 2026, **NOT_EXECUTED**.

Úplný podpis ze zdroje (tělo popisují následující odstavce):

```dart
  static bool zapsatSelhaniDexcomuDoDiagnostiky({required bool druhySenzor}) =>
```

**Výstupní typ:** `bool`.

**Vstupy:**

- `druhySenzor: bool`; povinný pojmenovaný. Zda jde o doplňkové čtení druhého senzoru.

**Účel:** Rozhodnout, zda vlastní neúspěch směrovat do hlavní diagnostické větve.

**Postup a větve:** Vrátí !druhySenzor: false vstup dává true, true vstup dává false.

**Výsledek:** bool. Samotná funkce nic nezapisuje.

**Účinky:** Žádné; jde o čistou negaci.

**Chyby a meze:** Bez vlastního zachycení výjimek nebo dalšího ověřování vstupů; výsledek není garance žádného zápisu či zvýšení čítače.

**Návaznosti:** nactiDexcomPrimo v neúspěšné větvi podmiňuje lokální dexcomPrimoKod a await _bgRecordFailure. Dřívější zapisStavDexcomuPrimo ani debugPrint nejsou tímto guardem chráněné.

**Čas a dostupnost:** Použije se až po výsledku klienta a předání do stavového helperu. Nejde o blokování celého zařízení, alarmu nebo pozadí.

**Příklady / kontroly — NOT_EXECUTED:**

- `D77-BG-CONTEXT-NR-01`: druhySenzor=false → true; druhySenzor=true → false. Helper sám nic nezapisuje.

<a id="symbol-46ddca4a838bdb49"></a>

## `BackgroundCgmService._bgSyncCGM.nactiDexcomPrimo`

**Identita:** `SYMBOL-46ddca4a838bdb49` · **Zdrojový rozsah:** 3798–3835 · 5. 11. 2026, **NOT_EXECUTED**.

Úplný podpis ze zdroje (tělo popisují následující odstavce):

```dart
      Future<bool> nactiDexcomPrimo(
        List<Map<String, dynamic>> out, {
        bool druhySenzor = false,
      }) async {
```

**Výstupní typ:** `Future<bool>`.

**Vstupy:**

- `out: List<Map<String, dynamic>>`; povinný poziční. Volající předá měnitelný seznam. Úspěch do něj připojí v.cteni přes addAll.
- `druhySenzor: bool`; výchozí `false`, pojmenovaný. Nový příznak pro doplňkové čtení; výchozí chování hlavní cesty.

**Účel:** Malý vnořený adaptér přímého Dexcom klienta s cílovým seznamem a diagnostickým kontextem.

**Postup a větve:** Await udajeDexcomu; null vrátí false. Try/catch kolem await DexcomPozadiKlient.nacti převádí chybu na DexcomPozadiVysledek.chyba(kodVyjimka). Předává údaje, prefs, _bgClient a smiPrihlasit:() async => !await ucetSeZmenil(). Samostatný try pak vždy zkusí zapisStavDexcomuPrimo a jeho výjimku potlačí. Při neúspěchu vybere v.kod nebo kodVyjimka, provede diagnostický debug a jen při kladném bool helperu nastaví dexcomPrimoKod a await _bgRecordFailure(countAsFailure:v.pocitatJakoChybu); potom false. Úspěch připojí v.cteni do out a vrátí true.

**Výsledek:** `Future<bool>`; false pro chybějící údaje nebo vrácený neúspěch, true po úspěšném addAll. Neznamená samo čerstvé nebo klinicky ověřené měření.

**Účinky:** Delegované síťové čtení a stavový zápis, diagnostický debug, podmíněná hlavní chybová větev a mutace dodaného seznamu. Příznak druhySenzor=true nebrání předchozímu volání stavového helperu.

**Chyby a meze:** Získání údajů je před lokálním klientským try; _bgRecordFailure a addAll nemají tento catch. False není univerzální odpověď na každou výjimku. Není zde vlastní retry/timeout; klientský algoritmus má oddělený posudek.

**Návaznosti:** Tři doložená místa volání v _bgSyncCGM: 3791 a 3988 používají výchozí false; 4012–4013 předává alarmExtra a true. Neměněný smiPrihlasit callback je kontext, ne nově přidaná ordinalová identita.

**Čas a dostupnost:** Funkce už existovala ve f237 (3709–3740), teprve nyní dostává individuální význam v registru. Nejde o novou produktovou funkci ani obnovu celého _bgSyncCGM.

**Příklady / kontroly — NOT_EXECUTED:**

- `D77-BG-CONTEXT-NR-03`: Chybějící udaje vede na false před klientem i zápisovým helperem; výjimka při získání údajů nemá tento lokální catch.
- `D77-BG-CONTEXT-NR-04`: Primární neúspěch (výchozí druhySenzor=false) nastaví lokální dexcomPrimoKod a await _bgRecordFailure s předaným countAsFailure; nezaručuje přírůstek čítače.
- `D77-BG-CONTEXT-NR-05`: Sekundární neúspěch (true) tyto dva kroky přeskočí, ale předchozí zápisStav helper už byl zavolán a diagnostické debug volání zůstává.
- `D77-BG-CONTEXT-NR-06`: Úspěšný výsledek se připojí přes out.addAll a vrátí true. Tento helper sám nededuplikuje, netřídí ani neověřuje čerstvost obsahu.

<a id="symbol-e19d79fb3ad034af"></a>

## `KrokCestyCgm`

**Identita:** `SYMBOL-e19d79fb3ad034af` · **Zdrojový rozsah:** 6678–6687 · 5. 11. 2026, **NOT_EXECUTED**.

Přehled deklarace s vynechanými komentáři:

```dart
enum KrokCestyCgm {
  llu,
  server,
  dexcomPrimo,
}
```

**Druh deklarace:** Výčtový typ `KrokCestyCgm`; nejde o volatelnou funkci.

**Členy:** `llu`, `server`, `dexcomPrimo`, společně pod vlastníkem enum. Žádné parametry volání.

**Účel:** Typ hodnot návratového seznamu planCestyCgm.

**Postup a větve:** Deklaruje llu, server a dexcomPrimo v tomto pořadí; členy jsou seskupeny pod vlastníkem enum, nikoli jako umělé funkce.

**Výsledek:** Typ KrokCestyCgm se třemi hodnotami.

**Účinky:** Žádné vlastní čtení/push/alarm nebo síťový krok.

**Chyby a meze:** Samotné enum hodnoty nepotvrzují dostupnost/platnost zdroje. Jejich pořadí deklarace neurčuje pořadí návratového seznamu helperu.

**Návaznosti:** Typový kontext planCestyCgm. Žádná instance této enum hodnoty sama neprovádí synchronizaci.

**Čas a dostupnost:** Zdrojová deklarace; žádný klinický nebo běhový časový stav.

**Příklady / kontroly — NOT_EXECUTED:**

- `D77-BG-CONTEXT-NR-02`: Enum deklaruje llu, server a dexcomPrimo. Jeho pořadí deklarace neurčuje pořadí seznamu vráceného plánovací funkcí.

