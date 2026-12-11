# Porovnání verzí a aktualizační brána: úplná reference

[Reference](../README.md) · [Modulový kontext](../../technika/verze-mobilu.md)

Každý symbol uvedených celých modulů má vlastní významovou kartu. Původní Dart byl vykonán s výslovnými paměťovými náhradami prostředí; to nenahrazuje skutečný Dio transport, platformní kanály ani zkoušku na telefonu.

## Modul `mobile/lib/core/services/app_version_gate.dart`

<a id="symbol-5bb863bdb2e8f669"></a>
### `AppUpdateInfo`

**ID:** `SYMBOL-5bb863bdb2e8f669` · **Umístění:** `mobile/lib/core/services/app_version_gate.dart:9`

```dart
class AppUpdateInfo
```

Nese odkaz a text blokující výzvy k aktualizaci.

**Vstupy, výsledek, účinky a meze:** Dvě final String pole čte ForceUpdatePage; nenulový objekt v updateRequired přepne kořen aplikace z routeru na tuto obrazovku. Třída obsah nevaliduje, nesahá na síť a sama žádnou instalaci neprovádí.

**Souvislosti:** [Postup, stav a omezení](../../technika/verze-mobilu.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-748f1dc4a095746c"></a>
### `AppUpdateInfo.new`

**ID:** `SYMBOL-748f1dc4a095746c` · **Umístění:** `mobile/lib/core/services/app_version_gate.dart:11`

```dart
const AppUpdateInfo({required this.updateUrl, required this.message})
```

Vytvoří neměnný popis povinné aktualizace.

**Vstupy, výsledek, účinky a meze:** Vyžaduje updateUrl a message, ale dovolí i prázdné řetězce. Zástupný text a možnost tlačítka vybírá až ForceUpdatePage. Nemá vlastní rovnost podle hodnot.

**Souvislosti:** [Postup, stav a omezení](../../technika/verze-mobilu.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-c7042657239e37b7"></a>
### `AppUpdateOffer`

**ID:** `SYMBOL-c7042657239e37b7` · **Umístění:** `mobile/lib/core/services/app_version_gate.dart:16`

```dart
class AppUpdateOffer
```

Nese neblokující nabídku novější verze pro proužek a řádek Nastavení.

**Vstupy, výsledek, účinky a meze:** latestVersion je řetězec ze serveru, updateUrl je nullable odkaz z filtrování AppVersionGate. Hodnotová rovnost pomáhá rozlišit změnu nabídky během asynchronního čtení stavu UI. Objekt nic neinstaluje; není ekvivalentem AppUpdateInfo.

**Souvislosti:** [Postup, stav a omezení](../../technika/verze-mobilu.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-dfabc7f78621b395"></a>
### `AppUpdateOffer.new`

**ID:** `SYMBOL-dfabc7f78621b395` · **Umístění:** `mobile/lib/core/services/app_version_gate.dart:31`

```dart
const AppUpdateOffer({required this.latestVersion, required this.updateUrl})
```

Sestaví neblokující nabídku z čísla verze a případného odkazu.

**Vstupy, výsledek, účinky a meze:** Oba pojmenované parametry jsou required, updateUrl však smí být null. Konstruktor sám odkaz ani verzi nekontroluje; filtr URL používá běžná výrobní cesta applyVersionInfo.

**Souvislosti:** [Postup, stav a omezení](../../technika/verze-mobilu.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-add13e7aaebaf9cc"></a>
### `AppUpdateOffer.hasDownloadUrl`

**ID:** `SYMBOL-add13e7aaebaf9cc` · **Umístění:** `mobile/lib/core/services/app_version_gate.dart:41`

```dart
bool get hasDownloadUrl
```

Oznámí přítomnost nenulového odkazu v nabídce.

**Vstupy, výsledek, účinky a meze:** Vrací updateUrl != null; přímo vytvořená nabídka s prázdným řetězcem proto vrátí true. Běžná cesta takový řetězec převede na null přes downloadUrlOrNull.

**Souvislosti:** [Postup, stav a omezení](../../technika/verze-mobilu.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-36605dbcb74ef52e"></a>
### `AppUpdateOffer.==`

**ID:** `SYMBOL-36605dbcb74ef52e` · **Umístění:** `mobile/lib/core/services/app_version_gate.dart:44`

```dart
bool operator ==(Object other)
```

Porovná dvě nabídky podle verze a odkazu.

**Vstupy, výsledek, účinky a meze:** Object musí být AppUpdateOffer a obě pole shodná. Nemění žádný stav; využívají ji ValueNotifier a kontrola aktuální nabídky v UI.

**Souvislosti:** [Postup, stav a omezení](../../technika/verze-mobilu.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-c18221809cde298e"></a>
### `AppUpdateOffer.hashCode`

**ID:** `SYMBOL-c18221809cde298e` · **Umístění:** `mobile/lib/core/services/app_version_gate.dart:50`

```dart
int get hashCode
```

Vytvoří hash z týchž polí, která určují rovnost nabídky.

**Vstupy, výsledek, účinky a meze:** Object.hash(latestVersion, updateUrl) vrací int pro kolekce. Není trvalým identifikátorem vydání a nemá se ukládat jako otisk APK.

**Souvislosti:** [Postup, stav a omezení](../../technika/verze-mobilu.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-2738085fe6c9a0e9"></a>
### `ServerReleaseOffer`

**ID:** `SYMBOL-2738085fe6c9a0e9` · **Umístění:** `mobile/lib/core/services/app_version_gate.dart:54`

```dart
class ServerReleaseOffer
```

Nese zprávu, že vyšla nová verze serveru.

**Vstupy, výsledek, účinky a meze:** Vstupy: release (tag) a nullable notesUrl. Výsledek: Neměnný objekt s hodnotovou rovností. Postup: Konstruktor a ==/hashCode přes obě pole. Účinky: Žádné. Chyby a meze: Sám obsah nevaliduje; filtr dělá applyServerUpdate. Volající: AppVersionGate.serverRelease, NewerVersionNotice. Životnost: V paměti procesu.

**Dostupnost:** V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026.

**Souvislosti:** [Postup, stav a omezení](../../technika/verze-mobilu.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-2136ae0a69ecf776"></a>
### `ServerReleaseOffer.new`

**ID:** `SYMBOL-2136ae0a69ecf776` · **Umístění:** `mobile/lib/core/services/app_version_gate.dart:64`

```dart
const ServerReleaseOffer({required this.release, required this.notesUrl});
```

Vytvoří nabídku z tagu a odkazu na poznámky.

**Vstupy, výsledek, účinky a meze:** Vstupy: required release, required nullable notesUrl. Výsledek: Instance. Postup: const konstruktor. Účinky: Žádné. Chyby a meze: Bez kontroly. Volající: applyServerUpdate. Životnost: Bez I/O.

**Dostupnost:** V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026.

**Souvislosti:** [Postup, stav a omezení](../../technika/verze-mobilu.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-4f7e4ed3a20d53f2"></a>
### `ServerReleaseOffer.==`

**ID:** `SYMBOL-4f7e4ed3a20d53f2` · **Umístění:** `mobile/lib/core/services/app_version_gate.dart:72`

```dart
bool operator ==(Object other) =>
```

Porovná dvě nabídky podle tagu a odkazu.

**Vstupy, výsledek, účinky a meze:** Vstupy: other. Výsledek: bool. Postup: other is ServerReleaseOffer a shoda release i notesUrl. Účinky: Žádné. Chyby a meze: Žádné. Volající: _decideServer (kontrola aktuálnosti), ValueNotifier. Životnost: Čistá.

**Dostupnost:** V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026.

**Souvislosti:** [Postup, stav a omezení](../../technika/verze-mobilu.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-67bb9ddc02547e90"></a>
### `ServerReleaseOffer.hashCode`

**ID:** `SYMBOL-67bb9ddc02547e90` · **Umístění:** `mobile/lib/core/services/app_version_gate.dart:78`

```dart
int get hashCode => Object.hash(release, notesUrl);
```

Hash ze stejných polí jako rovnost.

**Vstupy, výsledek, účinky a meze:** Vstupy: Žádné. Výsledek: int. Postup: Object.hash(release, notesUrl). Účinky: Žádné. Chyby a meze: Žádné. Volající: Kolekce a notifier. Životnost: Čistá.

**Dostupnost:** V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026.

**Souvislosti:** [Postup, stav a omezení](../../technika/verze-mobilu.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-0deeba0e40267ab4"></a>
### `AppVersionGate`

**ID:** `SYMBOL-0deeba0e40267ab4` · **Umístění:** `mobile/lib/core/services/app_version_gate.dart:82`

```dart
class AppVersionGate
```

Drží načtenou verzi telefonu a tři oddělené výstupy kontroly dostupných verzí.

**Vstupy, výsledek, účinky a meze:** Singleton vlastní updateRequired, newerAvailable a updateOffer. main.dart načte PackageInfo a spouští dotaz při startu; AuthInterceptor může doplnit povinnou výzvu z 426. Stav žije v paměti procesu. Běžná chyba dotazu nevytváří novou blokaci, ale také nevyčistí dříve nastavený stav.

**Repozitář a postavená APK (B4, 11. 11. 2026):** Navíc ValueNotifier serverRelease a metody checkServerRelease a applyServerUpdate (P3). Neblokuje, notifikaci nevytváří. V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026. Text výše popisuje předchozí APK 1.44.0+58.

**Souvislosti:** [Postup, stav a omezení](../../technika/verze-mobilu.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-ea592de412398300"></a>
### `AppVersionGate._`

**ID:** `SYMBOL-ea592de412398300` · **Umístění:** `mobile/lib/core/services/app_version_gate.dart:90`

```dart
AppVersionGate._()
```

Vytvoří jedinou sdílenou instanci brány.

**Vstupy, výsledek, účinky a meze:** Soukromý bezparametrový konstruktor spoléhá na inicializaci tří notifierů na null. Neprovádí síťové nebo platformní volání.

**Souvislosti:** [Postup, stav a omezení](../../technika/verze-mobilu.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-b125bf2896dbe77e"></a>
### `AppVersionGate.checkServerRelease`

**ID:** `SYMBOL-b125bf2896dbe77e` · **Umístění:** `mobile/lib/core/services/app_version_gate.dart:140`

```dart
Future<void> checkServerRelease(Dio dio) async
```

Zeptá se vlastního serveru, zda vyšla nová verze serveru.

**Vstupy, výsledek, účinky a meze:** Vstupy: Přihlášený Dio (getIt\<ApiClient>().dio). Výsledek: Future\<void>. Postup: GET /api/v1/app/server-update; nenulová mapa jde do applyServerUpdate. Účinky: Síťový požadavek jen na vlastní server; na GitHub mobil nechodí. Chyby a meze: Každou chybu (offline, 401, 404 staršího serveru) zachytí a jen vypíše diagnostiku; stav nemění. Volající: main.dart ve smyčce, která po startu čeká nejvýš 15 × 1 s na přihlášení; jinde se nevolá. Životnost: Jednou za start aplikace, je-li přihlášení hotové do 15 s.

**Dostupnost:** V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026.

**Souvislosti:** [Postup, stav a omezení](../../technika/verze-mobilu.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-a38def7399d18eae"></a>
### `AppVersionGate.applyServerUpdate`

**ID:** `SYMBOL-a38def7399d18eae` · **Umístění:** `mobile/lib/core/services/app_version_gate.dart:154`

```dart
void applyServerUpdate(Map<String, dynamic> data)
```

Vyhodnotí odpověď server-update a nastaví serverRelease.

**Vstupy, výsledek, účinky a meze:** Vstupy: Mapa odpovědi. Výsledek: void. Postup: Jen newer_available == true a neprázdný latest_release do 40 znaků vytvoří ServerReleaseOffer (trim); release_url projde downloadUrlOrNull a přijme se jen s předponou https://github.com/. Jinak serverRelease = null. Účinky: Mění ValueNotifier serverRelease. Chyby a meze: Výjimku zachytí a nastaví null. Volající: checkServerRelease; testy. Životnost: Stav v paměti procesu.

**Dostupnost:** V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026.

**Souvislosti:** [Postup, stav a omezení](../../technika/verze-mobilu.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-3685c6909c7f319d"></a>
### `AppVersionGate.loadCurrentVersion`

**ID:** `SYMBOL-3685c6909c7f319d` · **Umístění:** `mobile/lib/core/services/app_version_gate.dart:178`

```dart
Future<void> loadCurrentVersion()
```

Přečte číslo verze a sestavení nainstalovaného balíčku.

**Vstupy, výsledek, účinky a meze:** Await PackageInfo.fromPlatform uloží version do currentVersion a buildNumber do currentBuild. Chybu zachytí a diagnosticky vypíše; staré hodnoty ponechá. Volá ji main a případně checkAtStartup při neznámé verzi.

**Souvislosti:** [Postup, stav a omezení](../../technika/verze-mobilu.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-f93004dded4e113b"></a>
### `AppVersionGate.checkAtStartup`

**ID:** `SYMBOL-f93004dded4e113b` · **Umístění:** `mobile/lib/core/services/app_version_gate.dart:189`

```dart
Future<void> checkAtStartup()
```

Získá veřejnou informaci o verzích a předá ji místnímu vyhodnocení.

**Vstupy, výsledek, účinky a meze:** Pokud currentVersion chybí, zkusí načtení; zůstane-li prázdná, vrátí se. Vlastní Dio bez auth/cookie interceptorů má 6s connect i receive timeout a GET /api/v1/version-info. Null tělo ignoruje, mapu předá applyVersionInfo. Všechny výjimky této cesty zachytí a ponechá dosavadní stav; metoda sama neplánuje periodické opakování.

**Repozitář a postavená APK (B4, 11. 11. 2026):** Jen přeformátování řádku s dio.get; chování beze změny. V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026. Text výše popisuje předchozí APK 1.44.0+58.

**Souvislosti:** [Postup, stav a omezení](../../technika/verze-mobilu.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-4ad491a456512065"></a>
### `AppVersionGate.applyVersionInfo`

**ID:** `SYMBOL-4ad491a456512065` · **Umístění:** `mobile/lib/core/services/app_version_gate.dart:214`

```dart
void applyVersionInfo(Map<String, dynamic> data)
```

Odděleně vyhodnotí neblokující nejnovější verzi a minimální požadovanou verzi.

**Vstupy, výsledek, účinky a meze:** Nejprve latest_version porovná se známou neprázdnou místní verzí a nastaví oba neblokující výstupy; URL filtruje. Při chybě této části vyčistí jen updateOffer, nikoli staré newerAvailable. Potom min_supported_version s nenulovým neprázdným textem může nastavit updateRequired. Při nově nižším/prázdném minimu starý updateRequired nevyčistí. Přetypování minimálních polí může při přímém volání vyhodit chybu; checkAtStartup ji zachytí. Parser verzí je tolerantní, nikoli striktní SemVer validátor.

**Repozitář a postavená APK (B4, 11. 11. 2026):** Jen přeformátování přiřazení updateOffer; chování beze změny. V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026. Text výše popisuje předchozí APK 1.44.0+58.

**Souvislosti:** [Postup, stav a omezení](../../technika/verze-mobilu.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-b52ee80c409b6230"></a>
### `AppVersionGate.markRequiredFrom426`

**ID:** `SYMBOL-b52ee80c409b6230` · **Umístění:** `mobile/lib/core/services/app_version_gate.dart:266`

```dart
void markRequiredFrom426(Map<String, dynamic>? body)
```

Zapíše povinnou výzvu po odpovědi HTTP 426.

**Vstupy, výsledek, účinky a meze:** Nullable mapa poskytne textové update_url a message, chybějící/null nahradí prázdným řetězcem. Kontrola minimální verze ani validace URL zde není. Nesprávný nenulový typ pole vyvolá chybu přetypování. Volá AuthInterceptor před ostatními větvemi včetně kontroly generace účtu.

**Souvislosti:** [Postup, stav a omezení](../../technika/verze-mobilu.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-4f7fad0e7941a25f"></a>
### `AppVersionGate.downloadUrlOrNull`

**ID:** `SYMBOL-4f7fad0e7941a25f` · **Umístění:** `mobile/lib/core/services/app_version_gate.dart:274`

```dart
static String? downloadUrlOrNull(Object? raw)
```

Přijme pouze neprázdný text odkazu s HTTP nebo HTTPS a hostitelem.

**Vstupy, výsledek, účinky a meze:** Ostatní typy, prázdno, neparsovatelná URI a jiné scheme vrátí null. Vstup ořízne a vrací jeho text, nekanonizuje adresu; nemá seznam důvěryhodných hostitelů ani důkaz dostupnosti či integrity APK. Filtr se používá u neblokující nabídky, ne při vytvoření AppUpdateInfo.

**Souvislosti:** [Postup, stav a omezení](../../technika/verze-mobilu.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-1d3ef4d24c92a893"></a>
### `AppVersionGate.isBelow`

**ID:** `SYMBOL-1d3ef4d24c92a893` · **Umístění:** `mobile/lib/core/services/app_version_gate.dart:291`

```dart
static bool isBelow(String current, String min)
```

Porovná první tři číselné složky dvou tolerantně parsovaných verzí.

**Vstupy, výsledek, účinky a meze:** String current/min převede přes _parse a lexikograficky porovná major/minor/patch. Build a prerelease ignoruje. Zachycená výjimka vrací false, běžný nečíselný text však parser změní na nuly, takže například nonsense < 1.0.0 vyjde true. Nejde o úplnou specifikaci SemVer ani striktní validaci.

**Souvislosti:** [Postup, stav a omezení](../../technika/verze-mobilu.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-50dd9a7a0d491cc1"></a>
### `AppVersionGate._parse`

**ID:** `SYMBOL-50dd9a7a0d491cc1` · **Umístění:** `mobile/lib/core/services/app_version_gate.dart:307`

```dart
static List<int> _parse(String v)
```

Převede volný text verze na tři celá nezáporná čísla.

**Vstupy, výsledek, účinky a meze:** Odřízne část za + a -, ořízne mezery, rozdělí tečkami, z prvních tří částí odstraní vše kromě číslic a neparsovatelnou/prázdnou část nahradí nulou. Další části ignoruje. Vrací List\<int> délky tři a nemá vedlejší účinky.

**Souvislosti:** [Postup, stav a omezení](../../technika/verze-mobilu.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

