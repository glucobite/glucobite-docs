# Reference mobilu: backendový přístup a LLU

[Kontext](../../technika/cgm-pristup-a-llu.md) · [Reference](../README.md) · [Platnost](../../zmeny/vydani.md)

Pět vybraných definic. Čtyři mají izolované vykonání s RAM účinky; tenký obal Abbott času má zdrojový přezkum a není tím nově převzatý celý časový parser. Čtyři karty na konci stránky (typ obnovy, obnova s typem, klasifikace a brána bez tokenu) popisují definice přidané do vydaného APK 1.41.0+55, shodné v APK 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře; jsou přečtené ze zdroje, ne vykonané. Umístění všech karet odpovídá APK 1.46.0+60, APK 1.46.2+62 nainstalovanému 17. 11. 2026 a současnému kódu repozitáře; ve vydaném APK 1.41.0+55 jsou tytéž definice o 1 až 140 řádků výš; starší karty s nezměněným tělem mají jen novou pozici.

<a id="symbol-b306abc87c5c7cd8"></a>
## `BackgroundCgmService.lluGraphHeaders`

**ID:** `SYMBOL-b306abc87c5c7cd8` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1598`

```dart
/// Hlavičky pro autentizované LLU GETy z background isolátu.
  ///
  /// ⚠️ `account-id` (SHA-256 z `user.id`) je od Abbottovy verze 4.7 POVINNÁ
  /// hlavička; bez ní vrací API **HTTP 400** (viz [_prefLluAccountId]).
  /// `login-id` posílá i foreground cesta a serverový poller — držíme paritu.
  /// Čistá funkce (žádné I/O) → jde otestovat, viz
  /// `test/core/services/background_llu_headers_test.dart`.
  @visibleForTesting
  static Map<String, String> lluGraphHeaders({
    required String token,
    String? accountId,
    String? loginId,
  })
```

Sestaví současné autentizované hlavičky přímého LLU čtení.

**Vstupy, výsledek, účinky a meze:** Přebírá token a nepovinné accountId/loginId. Vrací nový String→String objekt s Bearer, product llu.ios, version 4.16.0, příslušným iPhone User-Agent a Accept JSON. Identity přidá jen při nenull/neprázdném řetězci; netrimuje a neověřuje token. Bez I/O a zápisu cache. Volají autentizované LLU GET cesty; hlavička není sama potvrzení funkčního externího API nebo aktuálního účtu. Současný foreground i serverový poller mají shodnou verzi ve zdroji, nikoli zde ověřený živý server Abbott.

**Souvislosti:** [Dvě identity, migrace, stav částečného zápisu a volající](../../technika/cgm-pristup-a-llu.md). [Úklid účtu](../../technika/uklid-uctu.md) a [běžné přihlášení](../../technika/prihlaseni-mobilu.md) mají samostatné odpovědnosti.

<a id="symbol-bc51247055466d7b"></a>
## `BackgroundCgmService._parseAbbottTimestampBg`

**ID:** `SYMBOL-bc51247055466d7b` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2523`

```dart
/// AUDIT-FIX 2026-06 v2: parser Abbott formátu "M/d/yyyy h:mm:ss a".
  ///
  /// AUD8-006 (2026-07-31): logika se sjednotila se popředím i se SERVEREM —
  /// deleguje na sdílený [LibreAbbottTimestamp] (isolate-safe, žádné
  /// main-isolate závislosti, takže vzor M154 platí dál). [zoneName] je
  /// kanonická zóna z profilu (`PrefKeys.cgmLibreTimezone`); `null` ⇒ zóna
  /// zařízení = původní chování, tedy i beze změny `idempotency_key`.
  static DateTime? _parseAbbottTimestampBg(String ts, {String? zoneName})
```

Předá text času Abbottu společnému parseru bez druhé kopie pravidel.

**Vstupy, výsledek, účinky a meze:** Přebírá String ts a nullable zoneName, beze změny je předá LibreAbbottTimestamp.parse a vrátí DateTime?. Nemá vlastní volbu pásma, cache, I/O nebo další validaci. Je to zdrojově posouzený tenký delegát; dokumentační ověření neprovedlo nový runtime test sdíleného časového algoritmu, časových přechodů ani senzoru. Používá background LLU parsing; význam času měření zůstává odlišný od času stažení.

**Souvislosti:** [Dvě identity, migrace, stav částečného zápisu a volající](../../technika/cgm-pristup-a-llu.md). [Úklid účtu](../../technika/uklid-uctu.md) a [běžné přihlášení](../../technika/prihlaseni-mobilu.md) mají samostatné odpovědnosti.

<a id="symbol-904316abe8ec2e28"></a>
## `BackgroundCgmService._bgLluRelogin`

**ID:** `SYMBOL-904316abe8ec2e28` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2533`

```dart
/// AUDIT-FIX 2026-06 v2: auto re-login LLU při 401 v background smyčce
  /// (audit §4.4 — „token expirace se nezotaví automaticky"). Credentials se
  /// čtou přímo z flutter_secure_storage (stejné klíče jako
  /// UserSettingsService: llu_email/llu_password) — best-effort; pokud
  /// secure storage v background isolate selže, chování zůstává jako dřív.
  /// Vrací nový token, nebo null.
  static Future<String?> _bgLluRelogin(SharedPreferences prefs)
```

Zkusí obnovit LLU token z uložených přihlašovacích údajů background cestou.

**Vstupy, výsledek, účinky a meze:** Čte llu_email/password ze secure storage; chybějící/prázdné znamenají null. Bere uložený region nebo api-eu.libreview.io a zkusí nejvýše 2POST login, každý s timeout 15s. Pouze konečný HTTP 200 zpracuje jako JSON. Redirect true a známý region uloží do hostu api-region.libreview.io a pokračuje dalším pokusem. Nonnull String token včetně prázdného uloží; pokud odpověď má neprázdné user.id.toString, vypočte skutečné SHA256 UTF8 do account-id. Chybějící ID starý account mirror nemaže. Jediný catch vrací null i při pozdní chybě po již zapsaném novém tokenu; zápisy nejsou transakce. Neobnovuje patientId/loginId ani samostatně neověřuje expiraci. Žádný skutečný účet, klíč či síť se v testu nepoužil.

**Souvislosti:** [Dvě identity, migrace, stav částečného zápisu a volající](../../technika/cgm-pristup-a-llu.md). [Úklid účtu](../../technika/uklid-uctu.md) a [běžné přihlášení](../../technika/prihlaseni-mobilu.md) mají samostatné odpovědnosti.

<a id="symbol-e4cd40dc516f91d3"></a>
## `BackgroundCgmService.classifyMissingBackendToken`

**ID:** `SYMBOL-e4cd40dc516f91d3` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2923`

```dart
/// Jak se má zachovat cyklus, který NEMÁ použitelný backend token.
  ///
  /// Čistá funkce (žádné I/O) → testovatelná. Obě větve zvedají [authFault]:
  /// odhlášený uživatel i nečitelné úložiště znamenají TOTÉŽ — background
  /// alarmy (pro Dexcom-only jediné noční) se NEVYHODNOCUJÍ. Liší se jen kód
  /// a to, jestli jde o poruchu (počítá se do `bg_consecutive_failures`).
  @visibleForTesting
  static ({String code, bool countAsFailure}) classifyMissingBackendToken({
    required bool secureReadFailed,
  })
```

Rozliší diagnostiku chybějícího přihlášení od nečitelného úložiště.

**Vstupy, výsledek, účinky a meze:** Čistý bool secureReadFailed převede na record code/countAsFailure: true→secure_storage_unreadable/true, false→no_backend_token/false. Nečte trezor, nemaže token, nevyvolává přihlášení ani síť. Caller po nezdařené obnově zapíše provozní chybu a marker, pak cyklus opustí. Rozlišení je diagnostické; výsledek neprokazuje aktuální čerstvost CGM nebo doručení.

**Souvislosti:** [Dvě identity, migrace, stav částečného zápisu a volající](../../technika/cgm-pristup-a-llu.md). [Úklid účtu](../../technika/uklid-uctu.md) a [běžné přihlášení](../../technika/prihlaseni-mobilu.md) mají samostatné odpovědnosti.

<a id="symbol-460216e833bd1057"></a>
## `BackgroundCgmService._loadBackendAccessToken`

**ID:** `SYMBOL-460216e833bd1057` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2940`

```dart
static Future<String?> _loadBackendAccessToken(
    SharedPreferences prefs,
  )
```

Přečte backendový access token a zkusí jednorázově převést stará zrcadla do trezoru.

**Vstupy, výsledek, účinky a meze:** Nejprve _readSecure(accessToken), pak dva legacy prefs. Nonnull secure access má přednost i jako prázdný String; jinak může přepsat z legacy. Legacy refresh migruje jen když nové backgroundRefreshToken chybí. Chybu v try označí _secureReadFault a vrátí null. Finally ale čeká na odstranění obou legacy klíčů i při neúspěšné migraci: první výjimka přepíše návrat a přeskočí druhé odstranění, není zachycená v předchozím catch. Bool výsledky remove se neověřují; nelze tvrdit potvrzený perzistentní výmaz. Příznak chyby metoda sama nenuluje, to dělá caller před čtením. Některé dřívější secure zápisy mohou přetrvat po pozdější chybě a vrácený nenull text není ověření platné session.

**Souvislosti:** [Dvě identity, migrace, stav částečného zápisu a volající](../../technika/cgm-pristup-a-llu.md). [Úklid účtu](../../technika/uklid-uctu.md) a [běžné přihlášení](../../technika/prihlaseni-mobilu.md) mají samostatné odpovědnosti.

<a id="symbol-fd32e4f233b1e05c"></a>
## `VysledekObnovyNaPozadi`

**ID:** `SYMBOL-fd32e4f233b1e05c` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:504`

```dart
/// 🔴 R1 / A2 (vlna 27. 10. 2026): výsledek obnovy backend tokenu na pozadí.
enum VysledekObnovyNaPozadi
```

Pojmenuje, jak dopadl jeden pokus o obnovu backendového přístupu na pozadí.

**Vstupy, výsledek, účinky a meze:** Šest hodnot: `ok` (nový token uložen), `bezRefreshTokenu` (zrcadlo refresh tokenu chybí, úložiště čitelné = odhlášení), `odmitnuto` (server obnovu odmítl 401/403), `sit` (síť, timeout, 5xx, 429, 408 a také jiná výjimka během obnovy), `uloziste` (refresh token nešel přečíst) a `jinaChyba` (jiný kód, nečitelná odpověď, chybějící access token). Hodnotu vytváří obnova a čistá klasifikace, čte ji brána bez tokenu. Proměnná výsledku v synchronizaci má výchozí `ok` i tehdy, když se obnova nezkoušela, takže `ok` samo provedenou obnovu nepotvrzuje. Typ sám alarm nevyhodnocuje; rozhoduje jen o tom, zda průchod bez tokenu smí číst lokální zdroj. Popis platí pro vydané APK 1.41.0+55, APK 1.46.0+60, APK 1.46.2+62 nainstalované 17. 11. 2026 i pro současný kód repozitáře (přidáno v `e3a717d7d`, tělo shodné); je přečtený ze zdroje, nikoli vykonaný.

**Souvislosti:** [Typ obnovy a brána bez tokenu](../../technika/cgm-pristup-a-llu.md#typ-obnovy), [průchod bez tokenu](../../technika/cgm-synchronizace-celek.md#bez-tokenu).

<a id="symbol-7fb37331afbeaa01"></a>
## `BackgroundCgmService._bgObnovBackendToken`

**ID:** `SYMBOL-7fb37331afbeaa01` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2625`

```dart
/// 🔴 R1 / A2 (vlna 27. 10. 2026): výsledek obnovy jako TYP místo `null`.
  ///
  /// Dřív `null` znamenalo „odhlášen" i „síť spadla" — a obojí končilo
  /// stejně (smyčka bez CGM). Brána R1 ([smiCistCgmBezTokenu]) potřebuje
  /// rozlišit, jestli smí číst CGM dál bez našeho serveru.
  /// ⛔ Nic se tu nemaže, U9 hlášení 401/403 beze změny.
  static Future<({String? token, VysledekObnovyNaPozadi stav})>
      _bgObnovBackendToken(String backendUrl)
```

Jednou zkusí obnovit backendový access token a vrátí i typ výsledku.

**Vstupy, výsledek, účinky a meze:** Přečte zrcadlo refresh tokenu přes `_readSecure` a souhrnný příznak poruchy úložiště doplní o výsledek tohoto čtení. Bez refresh tokenu vrátí bez sítě `uloziste` (čtení selhalo) nebo `bezRefreshTokenu`. Jinak pošle `POST /api/v1/auth/refresh` s limitem 15 sekund. Jiný status než 200 klasifikuje; u 401/403 předtím spustí hlášení odmítnuté obnovy (U9). Nečitelná odpověď nebo chybějící access token dávají `jinaChyba`. Úspěch zapíše nový token, dokončí navazující krok po obnově a vrátí `ok` s tokenem. Každá výjimka v těle, i chyba zápisu po odpovědi 200, vrací `sit`, takže typ `sit` neprokazuje výpadek sítě. Nehází a nic nemaže. Sama alarm nevyhodnocuje; typ výsledku je vstupem brány bez tokenu. Starší obal `_bgRefreshBackendToken` z ní vrací jen token. Popis platí pro vydané APK 1.41.0+55, APK 1.46.0+60, APK 1.46.2+62 nainstalované 17. 11. 2026 i pro současný kód repozitáře (přidáno v `e3a717d7d`, tělo shodné); je přečtený ze zdroje, nikoli vykonaný.

**Souvislosti:** [Typ obnovy a brána bez tokenu](../../technika/cgm-pristup-a-llu.md#typ-obnovy), [průchod bez tokenu](../../technika/cgm-synchronizace-celek.md#bez-tokenu).

<a id="symbol-eaadeb3d37064a71"></a>
## `BackgroundCgmService.klasifikujObnovu`

**ID:** `SYMBOL-eaadeb3d37064a71` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2704`

```dart
/// 🔴 R1 / A2: čistá klasifikace výsledku obnovy na pozadí (testovatelná).
  ///
  /// * chybí refresh token: porucha úložiště ⇒ [VysledekObnovyNaPozadi.uloziste],
  ///   jinak [VysledekObnovyNaPozadi.bezRefreshTokenu] (= odhlášen);
  /// * HTTP 401 / 403 ⇒ [VysledekObnovyNaPozadi.odmitnuto] (server odhlásil);
  /// * HTTP 5xx / 429 / 408 ⇒ [VysledekObnovyNaPozadi.sit] (dočasné);
  /// * jiný kód ⇒ [VysledekObnovyNaPozadi.jinaChyba] (⛔ hádat „síť").
  @visibleForTesting
  static VysledekObnovyNaPozadi klasifikujObnovu({
    int? httpStatus,
    bool chybiRefreshToken = false,
    bool poruchaUloziste = false,
  })
```

Čistě převede okolnosti obnovy na typ výsledku.

**Vstupy, výsledek, účinky a meze:** Chybějící refresh token dá `uloziste` při poruše úložiště, jinak `bezRefreshTokenu`. Jinak rozhoduje HTTP kód: `null` → `sit`, 200 → `ok`, 401/403 → `odmitnuto`, ≥ 500, 429 a 408 → `sit`, všechno ostatní (například 400 nebo 404) → `jinaChyba`, tedy bez hádání „síť“. Bez I/O. Produkční obnova ji volá jen bez refresh tokenu nebo se statusem různým od 200, takže větve `null` a 200 slouží testům. Výsledek je vstupem brány bez tokenu. Popis platí pro vydané APK 1.41.0+55, APK 1.46.0+60, APK 1.46.2+62 nainstalované 17. 11. 2026 i pro současný kód repozitáře (přidáno v `e3a717d7d`, tělo shodné); je přečtený ze zdroje, nikoli vykonaný.

**Souvislosti:** [Typ obnovy a brána bez tokenu](../../technika/cgm-pristup-a-llu.md#typ-obnovy), [průchod bez tokenu](../../technika/cgm-synchronizace-celek.md#bez-tokenu).

<a id="symbol-2e3305a286b164cc"></a>
## `BackgroundCgmService.smiCistCgmBezTokenu`

**ID:** `SYMBOL-2e3305a286b164cc` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2732`

```dart
/// ╔══════════════════════════════════════════════════════════════════════╗
  /// ║  🔴 R1 — BRÁNA TOKENU (vlna 27. 10. 2026, Q4, podmínky auditora      ║
  /// ║  KONTROLA-R1-NAVRH §1). Smí smyčka bez tokenu NAŠEHO serveru číst   ║
  /// ║  CGM přímo (Libre) a ALARMOVAT? Push na server se vždy přeskočí.    ║
  /// ╚══════════════════════════════════════════════════════════════════════╝
  ///
  /// ✅ ANO jen když:
  ///   (a) zabezpečené úložiště nejde přečíst (`secure_storage_unreadable`),
  ///   (b) obnova selhala na síti / timeoutu / 5xx / 429 a zrcadlo refresh
  ///       tokenu EXISTUJE (= uživatel je přihlášený, jen server nejde).
  /// ⛔ NE: chybí refresh token (= odhlášen), obnova odmítnuta 401/403
  ///   (= server odhlásil — U9 jako dnes), jiná chyba, změna účtu nebo
  ///   serveru během cyklu, appka neví, kam patří, ale je bez lokálního
  ///   zdroje (od run6 / R1-C je lokálním zdrojem i Dexcom Share čtený
  ///   přímo z telefonu — [maLokalniZdrojCgm]).
  /// Prahy, kanály ani texty alarmů se tím ⛔ NEMĚNÍ.
  @visibleForTesting
  static bool smiCistCgmBezTokenu({
    required VysledekObnovyNaPozadi obnova,
    required bool poruchaUloziste,
    required bool maZrcadloRefreshTokenu,
    required bool ucetSeZmenil,
  })
```

Rozhodne, zda průchod bez backendového tokenu smí číst lokální CGM zdroj a alarmovat.

**Vstupy, výsledek, účinky a meze:** Změna účtu vrací vždy `false`. Porucha úložiště nebo typ `uloziste` vrací `true`. Jinak `true` jen při typu `sit` se zrcadlem refresh tokenu; `bezRefreshTokenu` (odhlášení), `odmitnuto` a `jinaChyba` dávají `false`. Bez I/O. Synchronizace předává souhrnný příznak poruchy úložiště celého průchodu a zrcadlo odvozuje z typu, takže porucha čtení access tokenu povolí lokální čtení i po odmítnuté obnově. Při `true` a lokálním zdroji (LLU, zapnuté Syai nebo přímé čtení Dexcom Share s údaji v trezoru) průchod čte zdroj a vyhodnotí alarmy bez serverových kroků; při `false` končí bez vyhodnocení alarmů. Tento návrat není tichý: chyba a trvalý marker nedostupného přístupu jsou zapsané předem a vychází z nich oznámení 41 i pruh. Přímý Dexcom se jako lokální zdroj počítá od R1-C, jen když jsou v trezoru údaje Dexcomu a nestačí LLU ani Syai (`maLokalniZdrojCgm`); uživatel jen s Dexcomem bez těchto údajů bez serveru alarm z pozadí nedostane. [Brána v celku průchodu](../../technika/cgm-synchronizace-celek.md#bez-tokenu). Výkonné tělo je ve vydaných APK 1.41.0+55, 1.44.0+58 a 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře shodné (přidáno v `e3a717d7d`); R1-C (`488b56866`, poprvé ve vydaném APK 1.43.0+57, je i ve vydaném APK 1.44.0+58) přepsal jeden řádek dokumentačního komentáře. Popis je přečtený ze zdroje, nikoli vykonaný.

**Souvislosti:** [Typ obnovy a brána bez tokenu](../../technika/cgm-pristup-a-llu.md#typ-obnovy), [průchod bez tokenu](../../technika/cgm-synchronizace-celek.md#bez-tokenu).
