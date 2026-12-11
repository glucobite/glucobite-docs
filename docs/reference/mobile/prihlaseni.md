# Přihlášení v telefonu: úplná reference

[Reference](../README.md) · [Technický průchod](../../technika/prihlaseni-mobilu.md) · [Návod](../../uzivatel/prvni-spusteni.md) · [Serverové API](../../api/autentizace.md)

Reference propojuje sedm autentizačních modulů. Současné Q3 a informační ZK-4 jednotky repository mají samostatné statické čtení z 29. 10. 2026. Původní izolované nosiče neověřily novou předuložovací pojistku ani převod Syai. Ostatní stále použitelné jednotlivé karty a jejich původní důkazy zůstávají vymezené svým rozsahem; tento přezkum netvrdí nový společný průchod sedmi modulů.

## Modul `mobile/lib/data/remote/auth_secure_keys.dart`

<a id="symbol-7c0c03ab2cdb5c1a"></a>
### `AuthSecureKeys`

**ID:** `SYMBOL-7c0c03ab2cdb5c1a` · **Umístění:** `mobile/lib/data/remote/auth_secure_keys.dart:1`

```dart
class AuthSecureKeys
```

Jmenuje tři klíče přihlášení v zabezpečeném úložišti a dvě starší plaintext zrcadla pro migraci.

**Vstupy, výsledek, účinky a meze:** vsechnyAuthKlice obsahuje access_token, last_login_timestamp a background_refresh_token. Klíče CGM, databáze a osobních prahů do této skupiny nepatří; žádné skutečné hodnoty soubor neobsahuje.

**Souvislosti:** [Životní cyklus přihlášení](../../technika/prihlaseni-mobilu.md); API → úložiště → reconciliace účtu → notifier routeru nebo úklid. Konkrétní výjimky a rozdíly mezi operacemi jsou vyloženy v tabulkách průchodu.

## Modul `mobile/lib/data/remote/auth_api.dart`

<a id="symbol-0b3ac7e143c1d853"></a>

### `AuthApi`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-0b3ac7e143c1d853) zahrnuje datum relace a příslušné chybové větve.

<a id="symbol-83aa0de51da6df38"></a>

### `AuthApi.new`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-83aa0de51da6df38) zahrnuje datum relace a příslušné chybové větve.

<a id="symbol-a660af5e19c8e722"></a>

### `AuthApi.login`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-a660af5e19c8e722) zahrnuje datum relace a příslušné chybové větve.

<a id="symbol-c2a730309c49afc9"></a>

### `AuthApi.register`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-c2a730309c49afc9) zahrnuje datum relace a příslušné chybové větve.

<a id="symbol-8693422a65754b5a"></a>

### `AuthApi.refresh`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-8693422a65754b5a) zahrnuje datum relace a příslušné chybové větve.

<a id="symbol-3e12ea3540e9033f"></a>

### `AuthApi.logout`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-3e12ea3540e9033f) zahrnuje datum relace a příslušné chybové větve.


## Modul `mobile/lib/data/remote/auth_storage.dart`

<a id="symbol-00cb9db0325115b7"></a>

### `AuthStorage`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-00cb9db0325115b7) zahrnuje datum relace a příslušné chybové větve.

<a id="symbol-ec980ec569727049"></a>

### `AuthStorage.new`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-ec980ec569727049) zahrnuje datum relace a příslušné chybové větve.

<a id="symbol-77a488bd9421a0cb"></a>

### `AuthStorage.saveAccessToken`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-77a488bd9421a0cb) zahrnuje datum relace a příslušné chybové větve.

<a id="symbol-84a1cd03820587bb"></a>

### `AuthStorage.saveBackgroundRefreshToken`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-84a1cd03820587bb) zahrnuje datum relace a příslušné chybové větve.

<a id="symbol-ce99c690b108a888"></a>

### `AuthStorage.getAccessToken`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-ce99c690b108a888) zahrnuje datum relace a příslušné chybové větve.

<a id="symbol-03d763c48c724c12"></a>

### `AuthStorage.getLastLoginTime`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-03d763c48c724c12) zahrnuje datum relace a příslušné chybové větve.

<a id="symbol-8495f9530dbc6a99"></a>

### `AuthStorage.isLoggedInWithin`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-8495f9530dbc6a99) zahrnuje datum relace a příslušné chybové větve.

<a id="symbol-78d983893550af19"></a>

### `AuthStorage.clearAll`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-78d983893550af19) zahrnuje datum relace a příslušné chybové větve.

<a id="symbol-8a727df2c8643a62"></a>

### `AuthStorage._migrateLegacyPlaintextMirrors`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-8a727df2c8643a62) zahrnuje datum relace a příslušné chybové větve.

<a id="symbol-3ec04ba9c394c69a"></a>

### `AuthStorage._deleteLegacyPlaintextMirrors`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-3ec04ba9c394c69a) zahrnuje datum relace a příslušné chybové větve.

<a id="symbol-39306d3d451bf40a"></a>

### `AuthStorage._uklidPoChybeCteni`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-39306d3d451bf40a) zahrnuje datum relace a příslušné chybové větve.

<a id="symbol-d980fc95273c32d6"></a>

### `AuthStorage._smazJenAuthKlice`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-d980fc95273c32d6) zahrnuje datum relace a příslušné chybové větve.


## Modul `mobile/lib/core/services/auth_state_notifier.dart`

<a id="symbol-881b9cf7e3ef3eb2"></a>
### `AuthStateNotifier`

**ID:** `SYMBOL-881b9cf7e3ef3eb2` · **Umístění:** `mobile/lib/core/services/auth_state_notifier.dart:3`

```dart
class AuthStateNotifier
```

Udržuje synchronní notifikační zrcadlo přihlášení pro přehodnocení routeru.

**Vstupy, výsledek, účinky a meze:** Začíná false, zdroj tokenu zůstává AuthStorage. Nemá síťovou validaci ani vlastní načítání při konstrukci.

**Souvislosti:** [Životní cyklus přihlášení](../../technika/prihlaseni-mobilu.md); API → úložiště → reconciliace účtu → notifier routeru nebo úklid. Konkrétní výjimky a rozdíly mezi operacemi jsou vyloženy v tabulkách průchodu.

<a id="symbol-456435e89365366b"></a>
### `AuthStateNotifier.isAuthenticated`

**ID:** `SYMBOL-456435e89365366b` · **Umístění:** `mobile/lib/core/services/auth_state_notifier.dart:17`

```dart
bool get isAuthenticated
```

Vrátí aktuální boolean z paměti notifieru.

**Vstupy, výsledek, účinky a meze:** Je odlišný od asynchronního getteru repository, který čte token. Může být dočasně neaktualizovaný při dílčí chybě přihlášení/úklidu.

**Souvislosti:** [Životní cyklus přihlášení](../../technika/prihlaseni-mobilu.md); API → úložiště → reconciliace účtu → notifier routeru nebo úklid. Konkrétní výjimky a rozdíly mezi operacemi jsou vyloženy v tabulkách průchodu.

<a id="symbol-daa5b697e88ead0e"></a>
### `AuthStateNotifier.setAuthenticated`

**ID:** `SYMBOL-daa5b697e88ead0e` · **Umístění:** `mobile/lib/core/services/auth_state_notifier.dart:21`

```dart
void setAuthenticated(bool value)
```

Změní uložený boolean a oznámí posluchačům jen skutečnou změnu.

**Vstupy, výsledek, účinky a meze:** Stejná hodnota je no-op; samotné notifyListeners neprovede logout ani nemění tokeny. Používá login, auto-login a úklid repository.

**Souvislosti:** [Životní cyklus přihlášení](../../technika/prihlaseni-mobilu.md); API → úložiště → reconciliace účtu → notifier routeru nebo úklid. Konkrétní výjimky a rozdíly mezi operacemi jsou vyloženy v tabulkách průchodu.

## Modul `mobile/lib/core/services/account_session.dart`

<a id="symbol-8927c13e1f2fc8e6"></a>
### `AccountSession`

**ID:** `SYMBOL-8927c13e1f2fc8e6` · **Umístění:** `mobile/lib/core/services/account_session.dart:5`

```dart
class AccountSession
```

Poskytuje bránu přítomnosti přihlášení pro místní zápis sběračů CGM.

**Vstupy, výsledek, účinky a meze:** Zjišťuje přítomnost tokenu z AuthStorage přes GetIt. Nenahrazuje zastavení sběračů při změně účtu, autentizaci serverem ani kontrolu patřičnosti konkrétního asynchronního výsledku.

**Souvislosti:** [Životní cyklus přihlášení](../../technika/prihlaseni-mobilu.md); API → úložiště → reconciliace účtu → notifier routeru nebo úklid. Konkrétní výjimky a rozdíly mezi operacemi jsou vyloženy v tabulkách průchodu.

<a id="symbol-d8126851c708cea4"></a>
### `AccountSession._`

**ID:** `SYMBOL-d8126851c708cea4` · **Umístění:** `mobile/lib/core/services/account_session.dart:23`

```dart
AccountSession._()
```

Brání běžnému vytváření instance helperu.

**Vstupy, výsledek, účinky a meze:** Stav relace neukládá; volá se statická metoda.

**Souvislosti:** [Životní cyklus přihlášení](../../technika/prihlaseni-mobilu.md); API → úložiště → reconciliace účtu → notifier routeru nebo úklid. Konkrétní výjimky a rozdíly mezi operacemi jsou vyloženy v tabulkách průchodu.

<a id="symbol-75ec4da4429a6af7"></a>
### `AccountSession.hasActiveSession`

**ID:** `SYMBOL-75ec4da4429a6af7` · **Umístění:** `mobile/lib/core/services/account_session.dart:25`

```dart
static Future<bool> hasActiveSession()
```

Vrátí token!=null, pokud je dostupná registrovaná služba AuthStorage.

**Vstupy, výsledek, účinky a meze:** Bez DI nebo při vyhozené neočekávané výjimce vrací true; když AuthStorage samo chytí chybu a vrátí null, výsledek je false. Prázdný nenulový token projde. Nečte jeho expiraci ani podpis.

**Souvislosti:** [Životní cyklus přihlášení](../../technika/prihlaseni-mobilu.md); API → úložiště → reconciliace účtu → notifier routeru nebo úklid. Konkrétní výjimky a rozdíly mezi operacemi jsou vyloženy v tabulkách průchodu.

## Modul `mobile/lib/data/repositories/auth_repository_impl.dart`

<a id="symbol-6769b1a4f21d2443"></a>
### `NeodeslaneZaznamyException`

**ID:** `SYMBOL-6769b1a4f21d2443` · **Umístění:** `mobile/lib/data/repositories/auth_repository_impl.dart`, řádky 40–59. Statické čtení 29. 10. 2026; tato současná jednotka nebyla spuštěna.

Signatura: `class NeodeslaneZaznamyException implements Exception`

**Účel:** Odliší odmítnuté přepnutí kvůli neodeslaným datům od běžné chyby hesla nebo připojení.

**Vstupy a předpoklady:** PocetNeodeslanych pocet, nullable String puvodniServer a bool jinyServer. Konkrétní guard předává původní server, nebo při jeho neznalosti cílový fallback.

**Výstup:** Objekt Exception se třemi final referencemi/hodnotami a vlastním stručným toString. Nevynucuje sám odmítnutí ani navigaci.

**Postup a pravidla:** Uchová data pro caller. jinyServer je true pouze při dvou známých různých serverových řetězcích; samo jiné user ID tento bool nezapíná. Typ a text výjimky nejsou nezávislou validací původu všech řádků.

**Vedlejší účinky:** Konstrukce a čtení polí nemá IO. Mazání cookie jar či volby exportu/karantény patří callerům, nikoli této třídě.

**Chyby a meze:** Povinná pole jsou typová smlouva, ne kontrola nezápornosti počtu nebo platnosti adresy. Nullable původní server může být neznámý a fallback není důkaz skutečného původního hosta.

**Skuteční volající:** Vytváří _odmitnoutKvuliNeodeslanym, ruční login vyhazuje a oba ruční formulářové průchody zachytávají. Auto-login při nenull výsledku vrátí false bez vyhození této instance.

**Čas a souběh:** Nese snímek počtu z okamžiku kontroly, nikoli stream fronty nebo zámek účtu. Final pole neprovádějí hlubokou kopii map uvnitř počtu.

<a id="symbol-6c738214f26cd09a"></a>
### `NeodeslaneZaznamyException.new`

**ID:** `SYMBOL-6c738214f26cd09a` · **Umístění:** `mobile/lib/data/repositories/auth_repository_impl.dart`, řádky 41–45. Statické čtení 29. 10. 2026; tato současná jednotka nebyla spuštěna.

Signatura: `const NeodeslaneZaznamyException({required this.pocet, required this.puvodniServer, required this.jinyServer});`

**Účel:** Vytvoří strukturovaný důvod odmítnutí pro uživatelský tok.

**Vstupy a předpoklady:** Tři povinné pojmenované argumenty; puvodniServer může být null. Parametr pocet je nenull typem, ale jeho vnitřní čísla zde nejsou validovaná.

**Výstup:** Nová instance NeodeslaneZaznamyException. Konstruktor umožňuje const použití s konstantními argumenty; běžný guard předává počet získaný za běhu.

**Postup a pravidla:** Přiřadí argumenty do final polí. Nic nepřepočítává ani nezjišťuje sám, zda jde o jiný server.

**Vedlejší účinky:** Bez IO a bez vyvolání výjimky: vytvoření objektu samo není throw.

**Chyby a meze:** Nemá vlastní catch ani hodnotové validátory. Přímý caller může vytvořit i objekt s neblokujícím počtem; skutečný guard takový objekt standardně nevrací.

**Skuteční volající:** _odmitnoutKvuliNeodeslanym vytváří po kladném blokujícím součtu. Typ slouží catch v LoginPage.

**Čas a souběh:** Okamžitá konstrukce. Předaný počet se hluboce nekopíruje a instance nepotvrzuje aktuálnost všech pozdějších UI kroků.

<a id="symbol-fcf4d8068e579ee7"></a>
### `NeodeslaneZaznamyException.toString`

**ID:** `SYMBOL-fcf4d8068e579ee7` · **Umístění:** `mobile/lib/data/repositories/auth_repository_impl.dart`, řádky 56–58. Statické čtení 29. 10. 2026; tato současná jednotka nebyla spuštěna.

Signatura: `String toString()`

**Účel:** Vrátí stručný diagnostický popis odmítnutí.

**Vstupy a předpoklady:** Pole pocet.blokujici a jinyServer vlastní instance.

**Výstup:** String NeodeslaneZaznamyException s blokujícím součtem a bool jiného serveru. Neobsahuje samotnou adresu serveru ani soupis všech kategorií.

**Postup a pravidla:** Interpoluje blokující součet a jinyServer do pevného formátu. Součet získává getterem počtu, nikoli novým DB dotazem.

**Vedlejší účinky:** Vytvoření řetězce v paměti, bez logování nebo přenosu tímto tělem.

**Chyby a meze:** Žádný vlastní catch. Text není lokalizovaná věta DK11 ani důkaz, že uživatel dostal konkrétní návod.

**Skuteční volající:** Běžná textová reprezentace výjimky; specializovaný UI catch používá její pole a formatter. Není zde prokázané samostatné produkční explicitní volání této metody.

**Čas a souběh:** Používá data instance v okamžiku čtení; neobnovuje počet a nečeká na synchronizaci.

<a id="symbol-18b12ba15d96785c"></a>
### `jePrepnutiUctu`

**ID:** `SYMBOL-18b12ba15d96785c` · **Umístění:** `mobile/lib/data/repositories/auth_repository_impl.dart`, řádky 67–77. Statické čtení 29. 10. 2026; tato současná jednotka nebyla spuštěna.

Signatura: `bool jePrepnutiUctu({required int? ulozeneId, required String? ulozenyServer, required int noveId, required String? cilovyServer})`

**Účel:** Jednotně rozhodne, zda dvojice identit znamená změnu místního vlastníka dat.

**Vstupy a předpoklady:** Nullable uložené int ID a serverový String; nové int ID a nullable cílový server. Helper sám URL nenormalizuje, netrimuje ani neověřuje účet.

**Výstup:** Bool přepnutí podle přesných pravidel; true není úspěch loginu, přenosu nebo smazání.

**Postup a pravidla:** Uložené ID null dává false. Jiná známá ID dávají true bez ohledu na servery. Pro shodná ID některý null server znamená false jako kompatibilita před migrací. Jinak vrátí přesnou nerovnost obou String.

**Vedlejší účinky:** Čisté rozhodnutí bez IO, DI, změny generace nebo úklidu.

**Chyby a meze:** Typy samy neověřují pozitivnost ID či platnost origin. Prázdný nenull řetězec je řetězec; přímé různé varianty zápisu URL se mohou lišit. Běžný caller používá ServerConfig origin a normalizované uložené hodnoty.

**Skuteční volající:** _reconcileAccount a _odmitnoutKvuliNeodeslanym sdílejí stejnou funkci; testové odkazy byly pouze vyhledány, nikoli spuštěny.

**Čas a souběh:** Žádný časový stav nebo zámek. Neznámá stará identita se zde nepromění v důkaz stejného člověka; false je jen pravidlo kompatibilitního rozhodnutí.

<a id="symbol-e958246328582ee2"></a>
### `AuthRepositoryImpl._odmitnoutKvuliNeodeslanym`

**ID:** `SYMBOL-e958246328582ee2` · **Umístění:** `mobile/lib/data/repositories/auth_repository_impl.dart`, řádky 442–510. Statické čtení 29. 10. 2026; tato současná jednotka nebyla spuštěna.

Signatura: `Future<NeodeslaneZaznamyException?> _odmitnoutKvuliNeodeslanym(String accessToken) async`

**Účel:** Před uložením nového access tokenu zjistí, zda známé přepnutí blokují neodeslaná data předchozího vlastníka.

**Vstupy a předpoklady:** String token v paměti; decoded sub, scope a DB z injekce/GetIt, stored ID, optional prefs/uložený server a aktuální ServerConfig.origin. Kontrolu count provádí až pro rozpoznané přepnutí.

**Výstup:** Nullable Exception k vyhození callerem. Null znamená povolení pokračovat nebo přeskočení pro nečitelný sub, chybějící scope/DB či nerozpoznané přepnutí; není univerzální potvrzení nuly.

**Postup a pravidla:** Získá ID/scope/DB, čte stored ID a s catch uložený server. Není-li přepnutí, končí null. Pak await převede Syai frontu do DB. Count čte v try; pokud převod false a syaiFronta==0, nahradí ji zástupnou 1 a ostatní části včetně `senzory` (N-4) zachová. Count chyba vytvoří fronta {? : 1} a nulové ostatní části. Neblokující výsledek vrací null; jinak vytvoří typed exception s původním serverem nebo cílovým fallbackem a bool dvou známých různých serverů.

**Vedlejší účinky:** Přes komentář o čisté kontrole může Syai dependency číst frontu, zapisovat měření do DB a měnit kurzor v prefs. Samotná tato metoda neuloží nový access token, nespouští sync ani nemaže starou zdravotní DB.

**Chyby a meze:** DI gettery nejsou v lokálním count catch a mohou se šířit. Běžný AccountScope.getStoredAccountUserId své chyby preferencí zachytí a vrátí _cached, případně null; to může ovlivnit kompatibilitní rozhodnutí o přepnutí. Čtení uloženého serveru má vlastní catch s null výsledkem. Syai helper má vlastní catch false a platformní no-folder true větve. Neznámý count blokuje zástupnou operací, jejíž 1 není přesný soupis skutečných záznamů.

**Skuteční volající:** Ruční login při nenull výsledku zkusí vymazat jar a vyhodí ji. Auto-login při nenull vrátí false. Export, karanténa a vědomé zahození jsou samostatné přijaté UI cesty, nikoli operace této kontroly.

**Čas a souběh:** Migrace, počet, uložení tokenu a pozdější wipe nejsou jedna transakce. Zde není vlastní mutex/generační kontrola; caller auto-login hlídá generaci před tímto await, nikoli po něm. Snímek počtu nemůže zaručit, že do fronty mezitím nic nepřibylo.

<a id="symbol-22b5639da8544af2"></a>
### `AuthRepositoryImpl.posledniObnovaDocasneSelhala`

**ID:** `SYMBOL-22b5639da8544af2` · **Umístění:** `mobile/lib/data/repositories/auth_repository_impl.dart`, řádky 118–118. Statické čtení 29. 10. 2026; tato současná jednotka nebyla spuštěna.

Signatura: `static bool get posledniObnovaDocasneSelhala => _obnovaDocasneSelhala;`

**Účel:** Zpřístupní UI informaci o dočasném selhání automatické obnovy.

**Vstupy a předpoklady:** Bez parametrů, pouze statické bool pole repository.

**Výstup:** Současná hodnota bool. Není to potvrzení platnosti tokenu, příčina libovolného false návratu nebo stav monitoringu.

**Postup a pravidla:** Přímo vrátí _obnovaDocasneSelhala. TryAutoLogin jej čistí na začátku a nastavuje při vyčerpaných dočasných Dio výsledcích se stále vlastní generací.

**Vedlejší účinky:** Pouhé čtení v paměti, bez DI, HTTP nebo zápisu.

**Chyby a meze:** Nemá vlastní chybovou klasifikaci a zpětně neobnovuje ztracené údaje. False může znamenat i jinou důvodovou větev nebo nový pokus, který příznak právě smazal.

**Skuteční volající:** LoginPage._obnovaDocasne jej kombinuje s vlastním příznakem desetisekundového timeoutu; nalezeny také zdrojové testové odkazy bez spuštění.

**Čas a souběh:** Statické pole je společné instancím i překrývajícím se pokusům. Není per-account nebo per-attempt datový objekt a nemá datum čerstvosti.

<a id="symbol-c387f090993e1083"></a>
### `AuthRepositoryImpl.resetObnovaDocasneSelhalaProTest`

**ID:** `SYMBOL-c387f090993e1083` · **Umístění:** `mobile/lib/data/repositories/auth_repository_impl.dart`, řádky 120–122. Statické čtení 29. 10. 2026; tato současná jednotka nebyla spuštěna.

Signatura: `static void resetObnovaDocasneSelhalaProTest() => _obnovaDocasneSelhala = false;`

**Účel:** Vrátí společný informační příznak do false pro oddělení testových scénářů.

**Vstupy a předpoklady:** Bez parametrů. Anotace visibleForTesting vyjadřuje zamýšlené použití, není zde runtime kontrola testovacího režimu.

**Výstup:** Void; po přiřazení je statický příznak false.

**Postup a pravidla:** Přiřadí _obnovaDocasneSelhala=false. Nevolá tryAutoLogin ani jeho sedmidenní či síťové větve.

**Vedlejší účinky:** Jeden zápis do paměti; nemaže token, cookie, data, serverové nastavení ani monitoring.

**Chyby a meze:** Nemá vlastní catch. Neopravuje příčinu dočasné obnovy a nelze jej zaměnit za úspěšné přihlášení.

**Skuteční volající:** Ve staticky vyhledaných odkazech test ZK3/ZK4. V mobile/lib nebylo nalezeno další explicitní vyvolání; jde o ohraničený lookup, ne runtime trace.

**Čas a souběh:** Může ovlivnit hodnotu čtenou souběžným pokusem nebo UI, protože pole je společné. Testy ani helper nebyly při dokumentování spuštěny.

<a id="symbol-ad546b398f68c51d"></a>

### `AuthRepositoryImpl`

[Aktuální karta](prihlaseni-navaznosti.md#symbol-ad546b398f68c51d) popisuje návaznosti přihlášení a úklidu.

<a id="symbol-f4a3aee6f955bae5"></a>
### `AuthRepositoryImpl.new`

**ID:** `SYMBOL-f4a3aee6f955bae5` · **Umístění:** `mobile/lib/data/repositories/auth_repository_impl.dart:80`

```dart
AuthRepositoryImpl({
    required AuthApi authApi,
    required AuthStorage authStorage,
    required PersistCookieJar cookieJar,
    // AUDIT-FIX 2026-06 #5: volitelný, aby existující testy nepadaly.
    AuthStateNotifier? authStateNotifier,
    // P-01 (Codex audit 2026-07): izolace účtů (wipe-on-switch). Volitelné, ať
    // existující unit testy AuthRepositoryImpl nemusí registrovat DI — když
    // chybí, reconcile se tiše přeskočí (produkce je injektuje z injection.dart).
    AccountScope? accountScope,
    AppDatabase? database,
    UserSettingsService? userSettings,
  })  : _authApi = authApi,
        _authStorage = authStorage,
        _cookieJar = cookieJar,
        _authStateNotifier = authStateNotifier,
        _accountScope = accountScope,
        _database = database,
        _userSettings = userSettings
```

Uloží povinné AuthApi, AuthStorage a PersistCookieJar; ostatní závislosti přijme volitelně.

**Vstupy, výsledek, účinky a meze:** Scope, DB a userSettings může později dohledat v GetIt. Chybějící scope dovoluje tiché přeskočení reconciliace; konstruktor sám nic nepřihlašuje.

**Souvislosti:** [Životní cyklus přihlášení](../../technika/prihlaseni-mobilu.md); API → úložiště → reconciliace účtu → notifier routeru nebo úklid. Konkrétní výjimky a rozdíly mezi operacemi jsou vyloženy v tabulkách průchodu.

<a id="symbol-51f634c1fd00d548"></a>
### `AuthRepositoryImpl._jeOdmitnutiPrihlaseni`

**ID:** `SYMBOL-51f634c1fd00d548` · **Umístění:** `mobile/lib/data/repositories/auth_repository_impl.dart:124`

```dart
static bool _jeOdmitnutiPrihlaseni(DioException e)
```

Považuje HTTP 401 nebo 403 v DioException za odmítnutí přihlášení.

**Vstupy, výsledek, účinky a meze:** Ostatní statusy a chybějící response jsou false; konkrétní Dio type nemění prioritu těchto dvou kódů. Tato klasifikace se používá na pokusy refresh v auto-loginu.

**Souvislosti:** [Životní cyklus přihlášení](../../technika/prihlaseni-mobilu.md); API → úložiště → reconciliace účtu → notifier routeru nebo úklid. Konkrétní výjimky a rozdíly mezi operacemi jsou vyloženy v tabulkách průchodu.

<a id="symbol-0a9afeb982ce68e3"></a>
### `AuthRepositoryImpl.tryAutoLogin`

**ID:** `SYMBOL-0a9afeb982ce68e3` · **Umístění:** `mobile/lib/data/repositories/auth_repository_impl.dart`, řádky 136–216. Statické čtení 29. 10. 2026; tato současná jednotka nebyla spuštěna.

Signatura: `Future<bool> tryAutoLogin() async`

**Účel:** Zkusí obnovit nedávno uložené přihlášení a chrání známý přechod na jiný účet/server před převzetím neodeslaných dat.

**Vstupy a předpoklady:** Bez parametrů. Zachytí AccountScope.currentGeneration, vynuluje společný příznak dočasné obnovy a čte AuthStorage.isLoggedInWithin se sedmi dny. Jde o čas posledního místního zápisu tokenu, nikoli ověřenou serverovou platnost.

**Výstup:** Future\<bool>: true po uloženém toku access→reconcile→mirror→notifier. False pro časovou bránu, starou generaci, blokující guard nebo vyčerpané Dio pokusy. Ne-Dio výjimka může Future ukončit chybou.

**Postup a pravidla:** Dva pokusy, před druhým dvousekundové delayed. Po refresh zkontroluje generaci, pak awaituje guard; při exception výsledku pouze vrátí false. Jinak uloží token, smíří účet, zrcadlí refresh a nastaví notifier true. DioException v celém tomto try klasifikuje podle statusu 401/403. Alespoň jedna jiná Dio chyba potlačí finální cleanup; při stále vlastní generaci nastaví dočasný příznak. Jen dva odmítnuté pokusy při vlastní generaci vedou k _forceCleanup.

**Vedlejší účinky:** API může před návratem zapsat datum a cookie stav. Guard může převést Syai do DB, úspěšná větev ukládá token/identitu a případně uklízí starý účet. Blokující guard nevolá saveAccessToken, mirror, notifier ani finální cleanup. Ruční obnovovací akce monitoringu tato metoda nevolá.

**Chyby a meze:** Dio catch není omezen jen na HTTP řádek: pokrývá i následné await kroky uvnitř try. Non-Dio se šíří, stejně tak chyba sedmidenní brány před try. False neříká jedinou příčinu a není obecný příslib nezměněného úložiště. Chybějící DI/JWT může guard povolit přeskočením.

**Skuteční volající:** LoginPage automatický pokus/opakování; formulář čeká s vlastním limitem, který nezruší původní Future. Sdílí helper s ručním loginem. Getter dočasného příznaku doplňuje vysvětlení UI, nepotvrzuje provoz CGM.

**Čas a souběh:** Kontrola generace je po refresh a před finálním destruktivním cleanup, nikoli po await guardu, zápisu či reconcile. Změna během těchto kroků nemusí pozdější zápis zastavit. Příznak je statický a paralelní pokusy jej mohou čistit/přepisovat. Dvě sekundy jsou požadovaná prodleva, nikoli zde měřený čas.

<a id="symbol-6f20adf4559e0e04"></a>

### `AuthRepositoryImpl.login`

[Aktuální karta](prihlaseni-navaznosti.md#symbol-6f20adf4559e0e04) popisuje návaznosti přihlášení a úklidu.

<a id="symbol-457c1b8209d98f02"></a>
### `AuthRepositoryImpl._mirrorRefreshTokenForBackground`

**ID:** `SYMBOL-457c1b8209d98f02` · **Umístění:** `mobile/lib/data/repositories/auth_repository_impl.dart`, řádky 296–311. Statické čtení 29. 10. 2026; tato současná jednotka nebyla spuštěna.

Signatura: `Future<void> _mirrorRefreshTokenForBackground() async`

**Účel:** Zkusí uložit refresh cookie z aktuálního serveru do bezpečného zrcadla pro izolát na pozadí.

**Vstupy a předpoklady:** Bez parametrů. Čte nynější ServerConfig.origin a _cookieJar; AuthStorage přijímá nalezenou hodnotu.

**Výstup:** Future\<void> bez informace, zda zrcadlo skutečně vzniklo. Null origin, žádná vhodná cookie i zachycená chyba mají tichý návrat.

**Postup a pravidla:** V try získá origin, při null končí. LoadForRequest(Uri.parse(origin)), v pořadí cookie seznamu hledá name refresh_token a neprázdnou value. První shodu await uloží a končí.

**Vedlejší účinky:** Čte jar a pokusí se o zápis secure refresh mirror. Neodesílá refresh HTTP ani sám neprovádí logout. Nenalezená cookie staré zrcadlo nemaže.

**Chyby a meze:** Chytá výjimku parsování URI, jar i setteru. Samotný AuthStorage.saveBackgroundRefreshToken navíc své chyby zachytí, takže normální návrat neověřuje úspěšný zápis. Neověřuje nezávisle expiraci, revokaci nebo totožnost cookie vůči sub.

**Skuteční volající:** Ruční login a úspěšná větev tryAutoLogin po reconcile a před notifierem. Izolát a AuthApi fallback používají zrcadlo vlastními cestami a s vlastními mezemi.

**Čas a souběh:** Origin zachytí jednou před await jar. Není zde kontrola generace nebo účtu po dokončení čtení. Jde o best-effort kopii pro tento origin, ne společný atomický snapshot všech klientů.

<a id="symbol-3c1e924a45972526"></a>
### `AuthRepositoryImpl._reconcileAccount`

**ID:** `SYMBOL-3c1e924a45972526` · **Umístění:** `mobile/lib/data/repositories/auth_repository_impl.dart`, řádky 328–436. Statické čtení 29. 10. 2026; tato současná jednotka nebyla spuštěna.

Signatura: `Future<void> _reconcileAccount(String accessToken) async`

**Účel:** Smíří místní vlastnictví dat s novým tokenem podle kombinace serveru a serverového ID.

**Vstupy a předpoklady:** String accessToken; lokálně dekódovaný sub, AccountScope z konstruktoru nebo GetIt, aktuální ServerConfig.origin a uložený normalizovaný server v prefs. DB/settings se dohledávají až ve větvi změny.

**Výstup:** Future\<void>. Nečitelný sub nebo chybějící scope vrací bez reconciliace. Při dosažení konce AccountScope nastaví aktivní ID v paměti a pokusí se je uložit do preferencí; při známém cíli následuje pokus o server a klíč izolátu. Normální návrat nepotvrzuje úspěšnou perzistenci ID ani kompletní vyčištění telefonu.

**Postup a pravidla:** Čte uložené ID a cílový origin, chybu čtení uloženého serveru skryje na null. jePrepnutiUctu určí změnu. Při ní postupně stop pollerů s true, lokální CGM creds, dostupná DB wipe, dostupné kurzory, fotografie, tolerantní wearable cache a osobní cleanup. Potom uloží active ID. Zápis ServerConfig.zapisUcet(origin,userId) má vlastní catch.

**Vedlejší účinky:** Může odstranit zdravotní DB, kurzory, fotografie a osobní nastavení starého účtu, zastavit místní sběrače a přepsat identitu. Serverové Dexcom napojení starého účtu touto cestou neruší. Guard neodeslaných už měl proběhnout před uložením access tokenu; zde se neopakuje.

**Chyby a meze:** Tvrzení komentáře best-effort není catch kolem celého těla: například DI, wipe DB nebo vyčištění kurzorů mohou propagovat po dílčím úklidu. Běžný AccountScope.getStoredAccountUserId při chybě preferencí vrací dosavadní paměťovou hodnotu _cached, která může být null. setActiveAccountUserId mění paměťovou hodnotu před pokusem o zápis a chyby preferencí pouze loguje; návrat tedy nepotvrzuje uložené ID. Chyba čtení serveru ovlivní kompatibilitní rozhodnutí. Zápis origin/klíče má vlastní catch a může selhat po změně ID v paměti.

**Skuteční volající:** login i povolená větev tryAutoLogin po saveAccessToken. Sdílený pure helper jePrepnutiUctu rozhoduje shodně s předuložovacím guardem. AccountSwitchCleanup má samostatnou kartu; tato reference jeho seznamy a QA nepřebírá.

**Čas a souběh:** Není transakce přes DB, prefs, trezor, soubory a síť. Count guard a následný wipe jsou oddělené await kroky. Během této metody se neprovádí další generační kontrola nebo druhý count; čistý výsledek guardu není záruka zámku celé změny.

<a id="symbol-571b1b5ee0f6a64b"></a>
### `AuthRepositoryImpl._userIdFromJwt`

**ID:** `SYMBOL-571b1b5ee0f6a64b` · **Umístění:** `mobile/lib/data/repositories/auth_repository_impl.dart:317`

```dart
int? _userIdFromJwt(String token)
```

Vyjme z přesně třídílného tokenu JSON payload a vrátí sub jako int nebo parsovatelný číselný string.

**Vstupy, výsledek, účinky a meze:** Doplní base64 padding, dekóduje UTF8 a mapu; chyby vrací null. Nepotvrzuje podpis ani expiraci, neodmítá záporné ID. Slouží místní reconciliaci již získaného tokenu, nikoli autentizačnímu rozhodnutí serveru.

**Souvislosti:** [Životní cyklus přihlášení](../../technika/prihlaseni-mobilu.md); API → úložiště → reconciliace účtu → notifier routeru nebo úklid. Konkrétní výjimky a rozdíly mezi operacemi jsou vyloženy v tabulkách průchodu.

<a id="symbol-9ed4fb3f173aa78b"></a>
### `AuthRepositoryImpl.logout`

**ID:** `SYMBOL-9ed4fb3f173aa78b` · **Umístění:** `mobile/lib/data/repositories/auth_repository_impl.dart:345`

```dart
Future<void> logout()
```

Pokud existuje token, požádá server o odhlášení a poté provede místní _forceCleanup s vědomým úmyslem uživatele.

**Vstupy, výsledek, účinky a meze:** DioException ze serverového kroku zachytí a pokračuje; jiná výjimka před cleanup se šíří a může místní úklid přeskočit. Smazání zdravotní DB ani místních CGM přihlašovacích údajů do běžného logoutu nepatří.

**Souvislosti:** [Životní cyklus přihlášení](../../technika/prihlaseni-mobilu.md); API → úložiště → reconciliace účtu → notifier routeru nebo úklid. Konkrétní výjimky a rozdíly mezi operacemi jsou vyloženy v tabulkách průchodu.

<a id="symbol-2382fcfbe41a16cb"></a>
### `AuthRepositoryImpl.forceLogout`

**ID:** `SYMBOL-2382fcfbe41a16cb` · **Umístění:** `mobile/lib/data/repositories/auth_repository_impl.dart:360`

```dart
Future<void> forceLogout()
```

Provede místní cleanup bez serverového logout požadavku a následně se pokusí oznámit vynucené odhlášení.

**Vstupy, výsledek, účinky a meze:** Použije vypnulUzivatel=false. Nevyvolá další síť uvnitř interceptoru; chyba samotného _forceCleanup může zabránit i oznámení nastalo. Není totéž co přímé _forceCleanup z auto-loginu.

**Souvislosti:** [Životní cyklus přihlášení](../../technika/prihlaseni-mobilu.md); API → úložiště → reconciliace účtu → notifier routeru nebo úklid. Konkrétní výjimky a rozdíly mezi operacemi jsou vyloženy v tabulkách průchodu.

<a id="symbol-6a08d9ce9e1c147c"></a>
### `AuthRepositoryImpl.purgeLocalAccountData`

**ID:** `SYMBOL-6a08d9ce9e1c147c` · **Umístění:** `mobile/lib/data/repositories/auth_repository_impl.dart:382`

```dart
Future<void> purgeLocalAccountData()
```

Po potvrzeném serverovém výmazu zkusí zastavit sběrače, odstranit CGM přístupy, DB, kurzory, karanténu a exporty, pak lokálně odhlásit.

**Vstupy, výsledek, účinky a meze:** První fáze mají oddělené catch, finální _forceCleanup může stále vyhodit. Celý smazOsobniNastaveni přímo nevolá. Stop proběhne nejprve s true a uvnitř posledního cleanup znovu s výchozím false; skutečné chování pojistky řídí navazující služba.

**Souvislosti:** [Životní cyklus přihlášení](../../technika/prihlaseni-mobilu.md); API → úložiště → reconciliace účtu → notifier routeru nebo úklid. Konkrétní výjimky a rozdíly mezi operacemi jsou vyloženy v tabulkách průchodu.

<a id="symbol-f1045612fa78b540"></a>
### `AuthRepositoryImpl.isAuthenticated`

**ID:** `SYMBOL-f1045612fa78b540` · **Umístění:** `mobile/lib/data/repositories/auth_repository_impl.dart:436`

```dart
Future<bool> get isAuthenticated
```

Přečte AuthStorage a vrátí token!=null.

**Vstupy, výsledek, účinky a meze:** Nepotvrzuje aktuální platnost na serveru, podpis, expiraci ani neprázdnost. Čtení může spustit migraci nebo úklid chyby trezoru.

**Souvislosti:** [Životní cyklus přihlášení](../../technika/prihlaseni-mobilu.md); API → úložiště → reconciliace účtu → notifier routeru nebo úklid. Konkrétní výjimky a rozdíly mezi operacemi jsou vyloženy v tabulkách průchodu.

<a id="symbol-4f33f81adfa2a68d"></a>
### `AuthRepositoryImpl._forceCleanup`

**ID:** `SYMBOL-4f33f81adfa2a68d` · **Umístění:** `mobile/lib/data/repositories/auth_repository_impl.dart:442`

```dart
Future<void> _forceCleanup({bool vypnulUzivatel = false})
```

Zvýší generaci, požádá o stop sběračů, smaže auth klíče/cookies, místní fotografie, Garmin token a cache záměrů, pak notifier nastaví false.

**Vstupy, výsledek, účinky a meze:** DB a CGM creds zachovává pro návrat stejného účtu. clearAll a jar.deleteAll jsou bez vlastního catch, takže jejich výjimka přeskočí zbývající fáze včetně notifieru. Fotografie, Garmin a záměry mají dílčí toleranci; všechny operace nejsou atomické.

**Souvislosti:** [Životní cyklus přihlášení](../../technika/prihlaseni-mobilu.md); API → úložiště → reconciliace účtu → notifier routeru nebo úklid. Konkrétní výjimky a rozdíly mezi operacemi jsou vyloženy v tabulkách průchodu.

<a id="symbol-8cdbeb66f51a4093"></a>
### `AuthRepositoryImpl._stopAllAccountPollers`

**ID:** `SYMBOL-8cdbeb66f51a4093` · **Umístění:** `mobile/lib/data/repositories/auth_repository_impl.dart:497`

```dart
Future<void> _stopAllAccountPollers({bool vypnulUzivatel = false})
```

Postupně požádá background CGM o zapamatování stavu a stop a zastaví registrované Libre/Dexcom pollery.

**Vstupy, výsledek, účinky a meze:** Každá část má catch. vypnulUzivatel předává pouze rozhodnutí navazující background službě o vědomém vypnutí; tato metoda sama neověřuje, že všechny systémové procesy opravdu skončily. Označení atomicky v komentáři nelze chápat jako transakci.

**Souvislosti:** [Životní cyklus přihlášení](../../technika/prihlaseni-mobilu.md); API → úložiště → reconciliace účtu → notifier routeru nebo úklid. Konkrétní výjimky a rozdíly mezi operacemi jsou vyloženy v tabulkách průchodu.

<a id="symbol-4ebde9a7fa95960e"></a>
### `AuthRepositoryImpl._clearCgmCredentials`

**ID:** `SYMBOL-4ebde9a7fa95960e` · **Umístění:** `mobile/lib/data/repositories/auth_repository_impl.dart:730`

```dart
Future<void> _clearCgmCredentials()
```

Odděleně požádá registrované Libre a Dexcom služby o místní odstranění přístupových údajů.

**Vstupy, výsledek, účinky a meze:** Každou chybu zachytí. Nevolá serverové DELETE spojení a bez registrované služby danou část přeskočí; používá přepnutí a purge, nikoli běžné odhlášení.

**Souvislosti:** [Životní cyklus přihlášení](../../technika/prihlaseni-mobilu.md); API → úložiště → reconciliace účtu → notifier routeru nebo úklid. Konkrétní výjimky a rozdíly mezi operacemi jsou vyloženy v tabulkách průchodu.

<a id="symbol-36f86a6e1cc48a6c"></a>
### `AuthRepositoryImpl._clearLocalPhotos`

**ID:** `SYMBOL-36f86a6e1cc48a6c` · **Umístění:** `mobile/lib/data/repositories/auth_repository_impl.dart:581`

```dart
Future<void> _clearLocalPhotos()
```

Vyvolá tři samostatné úklidy fotografií: konkrétní jídla, potraviny a registrovanou synchronizační frontu katalogu.

**Vstupy, výsledek, účinky a meze:** Každá chyba je zachycena zvlášť, další úložiště se zkusí. Samotná tato metoda nevyhodnocuje fyzický výsledek; nosič ověřuje pouze delegování.

**Souvislosti:** [Životní cyklus přihlášení](../../technika/prihlaseni-mobilu.md); API → úložiště → reconciliace účtu → notifier routeru nebo úklid. Konkrétní výjimky a rozdíly mezi operacemi jsou vyloženy v tabulkách průchodu.

## Modul `mobile/lib/domain/repositories/auth_repository.dart`

<a id="symbol-5aec147b4b7bd10a"></a>
### `AuthRepository`

**ID:** `SYMBOL-5aec147b4b7bd10a` · **Umístění:** `mobile/lib/domain/repositories/auth_repository.dart:1`

```dart
class AuthRepository
```

Definuje aplikační smlouvu pro přihlášení, obnovu, odhlášení a místní úklid.

**Vstupy, výsledek, účinky a meze:** Abstraktní rozhraní samo nic nevykonává. Konkrétní chování a omezení poskytuje AuthRepositoryImpl; obecné komentáře rozhraní nezaručují atomický úspěch.

**Souvislosti:** [Životní cyklus přihlášení](../../technika/prihlaseni-mobilu.md); API → úložiště → reconciliace účtu → notifier routeru nebo úklid. Konkrétní výjimky a rozdíly mezi operacemi jsou vyloženy v tabulkách průchodu.

<a id="symbol-76ea422f0a693b30"></a>
### `AuthRepository.tryAutoLogin`

**ID:** `SYMBOL-76ea422f0a693b30` · **Umístění:** `mobile/lib/domain/repositories/auth_repository.dart:2`

```dart
Future<bool> tryAutoLogin()
```

Deklaruje operaci tryAutoLogin pro volající UI a služby.

**Vstupy, výsledek, účinky a meze:** Vrátí true po přijaté obnově, false při neprovedené či neúspěšné obnově; výjimky konkrétní implementace mají vlastní hranice.

**Souvislosti:** [Životní cyklus přihlášení](../../technika/prihlaseni-mobilu.md); API → úložiště → reconciliace účtu → notifier routeru nebo úklid. Konkrétní výjimky a rozdíly mezi operacemi jsou vyloženy v tabulkách průchodu.

<a id="symbol-ec86eb20253c9da8"></a>
### `AuthRepository.login`

**ID:** `SYMBOL-ec86eb20253c9da8` · **Umístění:** `mobile/lib/domain/repositories/auth_repository.dart:5`

```dart
Future<void> login({required String email, required String password})
```

Deklaruje operaci login pro volající UI a služby.

**Vstupy, výsledek, účinky a meze:** Přijímá povinný email/password a vrací Future\<void>; nevrací strukturovaný průběh dílčích zápisů.

**Souvislosti:** [Životní cyklus přihlášení](../../technika/prihlaseni-mobilu.md); API → úložiště → reconciliace účtu → notifier routeru nebo úklid. Konkrétní výjimky a rozdíly mezi operacemi jsou vyloženy v tabulkách průchodu.

<a id="symbol-099e5b26a96b4ebe"></a>
### `AuthRepository.logout`

**ID:** `SYMBOL-099e5b26a96b4ebe` · **Umístění:** `mobile/lib/domain/repositories/auth_repository.dart:8`

```dart
Future<void> logout()
```

Deklaruje operaci logout pro volající UI a služby.

**Vstupy, výsledek, účinky a meze:** Požaduje serverové odhlášení a místní úklid; dopad na DB a CGM určuje implementace.

**Souvislosti:** [Životní cyklus přihlášení](../../technika/prihlaseni-mobilu.md); API → úložiště → reconciliace účtu → notifier routeru nebo úklid. Konkrétní výjimky a rozdíly mezi operacemi jsou vyloženy v tabulkách průchodu.

<a id="symbol-5bb4f15faba6862f"></a>
### `AuthRepository.forceLogout`

**ID:** `SYMBOL-5bb4f15faba6862f` · **Umístění:** `mobile/lib/domain/repositories/auth_repository.dart:11`

```dart
Future<void> forceLogout()
```

Deklaruje operaci forceLogout pro volající UI a služby.

**Vstupy, výsledek, účinky a meze:** Požaduje místní odhlášení bez nového HTTP logout uvnitř interceptoru.

**Souvislosti:** [Životní cyklus přihlášení](../../technika/prihlaseni-mobilu.md); API → úložiště → reconciliace účtu → notifier routeru nebo úklid. Konkrétní výjimky a rozdíly mezi operacemi jsou vyloženy v tabulkách průchodu.

<a id="symbol-91ed6ca4d8f6c75c"></a>
### `AuthRepository.purgeLocalAccountData`

**ID:** `SYMBOL-91ed6ca4d8f6c75c` · **Umístění:** `mobile/lib/domain/repositories/auth_repository.dart:16`

```dart
Future<void> purgeLocalAccountData()
```

Deklaruje operaci purgeLocalAccountData pro volající UI a služby.

**Vstupy, výsledek, účinky a meze:** Smlouva úklidu po potvrzeném serverovém odstranění účtu; samotné volání nenahrazuje serverový DELETE.

**Souvislosti:** [Životní cyklus přihlášení](../../technika/prihlaseni-mobilu.md); API → úložiště → reconciliace účtu → notifier routeru nebo úklid. Konkrétní výjimky a rozdíly mezi operacemi jsou vyloženy v tabulkách průchodu.

<a id="symbol-53d8291996e8205f"></a>
### `AuthRepository.isAuthenticated`

**ID:** `SYMBOL-53d8291996e8205f` · **Umístění:** `mobile/lib/domain/repositories/auth_repository.dart:28`

```dart
Future<bool> get isAuthenticated
```

Deklaruje operaci isAuthenticated pro volající UI a služby.

**Vstupy, výsledek, účinky a meze:** Asynchronní boolean dostupnosti uloženého přístupu; konkrétní implementace kontroluje nenulový token.

**Souvislosti:** [Životní cyklus přihlášení](../../technika/prihlaseni-mobilu.md); API → úložiště → reconciliace účtu → notifier routeru nebo úklid. Konkrétní výjimky a rozdíly mezi operacemi jsou vyloženy v tabulkách průchodu.
