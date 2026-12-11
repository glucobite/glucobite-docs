# Mobilní obnova souhlasu: rozhodnutí a četnost

[Reference](../README.md) · [Mobilní souhlasy a připomínky](../../technika/souhlasy-mobil.md) · [Uživatelský návod](../../uzivatel/souhlasy.md)

Úplná reference uvedených modulů; související dokumentační ověření dohromady obsahuje 78 symbolů pěti celých souborů a 101 izolovaných kontrol.

## Modul `mobile/lib/core/services/reconsent_service.dart`

<a id="symbol-6c7fb9a971981ac6"></a>
### `ReconsentItem`

**ID:** `SYMBOL-6c7fb9a971981ac6` · **Umístění:** `mobile/lib/core/services/reconsent_service.dart:34`

```dart
class ReconsentItem
```

Položka výzvy k rozhodnutí: účel, právě načtený text, předchozí verze a informace, zda byl souhlas aktuálně udělen.

**Vstupy, výsledek, účinky a meze:** currentlyGranted rozlišuje obnovu starého udělení od rozhodnutí u chybějícího či odvolaného souhlasu. Položka není samotné rozhodnutí a nemění backend; vytváří ji check, zobrazuje ReconsentPage.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-49533e4a77673353"></a>
### `ReconsentItem.new`

**ID:** `SYMBOL-49533e4a77673353` · **Umístění:** `mobile/lib/core/services/reconsent_service.dart:36`

```dart
const ReconsentItem({
    required this.purpose,
    required this.text,
    required this.grantedVersion,
    this.currentlyGranted = true,
  })
```

Uchová purpose, text a povinně předanou nullable grantedVersion; currentlyGranted je výchozí true pro kompatibilní volající.

**Vstupy, výsledek, účinky a meze:** Bez validace shody účelu s text.purpose a bez I/O. Aktuální check předává skutečné s.granted, takže neudělená integrace nemusí být chybně popsána jako dřívější souhlas.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-2d7c228d8f438800"></a>
### `ReconsentPrompt`

**ID:** `SYMBOL-2d7c228d8f438800` · **Umístění:** `mobile/lib/core/services/reconsent_service.dart:61`

```dart
class ReconsentPrompt
```

Souhrn jedné nabídky rozhodnutí: globální verze, skutečný jazyk textů, seznam položek a serverová lhůta.

**Vstupy, výsledek, účinky a meze:** Služba vrací prompt pouze s alespoň jednou položkou, ale samotná datová třída tento invariant nevynucuje. Globální verze není vždy verzí každého potvrzovaného účelu; přístup poskytuje verzePolozky.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-751fb75b979176bc"></a>
### `ReconsentPrompt.new`

**ID:** `SYMBOL-751fb75b979176bc` · **Umístění:** `mobile/lib/core/services/reconsent_service.dart:64`

```dart
const ReconsentPrompt({
    required this.version,
    required this.locale,
    required this.items,
    this.lhuta = const LhutaObnoveni(),
  })
```

Sestaví prompt z předané verze, jazyka a položek; lhůta má výchozí vypnutou hodnotu.

**Vstupy, výsledek, účinky a meze:** Předané kolekce pouze uchová. Bez validace, sítě, ukládání nebo plánování upozornění.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-7eb97abd5ca53ff7"></a>
### `ReconsentPrompt.verzePolozky`

**ID:** `SYMBOL-7eb97abd5ca53ff7` · **Umístění:** `mobile/lib/core/services/reconsent_service.dart:95`

```dart
int verzePolozky(ReconsentItem item)
```

Vrátí per-purpose verzi item.text, pokud existuje, jinak globální verzi promptu.

**Vstupy, výsledek, účinky a meze:** Používají markPromptShown a UI při grant/markDecided. Vrací int, protože prompt má nenulový globál; nevyhledává znovu text serveru.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-c048a21b6b582d0f"></a>
### `ReconsentService`

**ID:** `SYMBOL-c048a21b6b582d0f` · **Umístění:** `mobile/lib/core/services/reconsent_service.dart:105`

```dart
class ReconsentService
```

Rozhoduje, zda nabídnout obnovu souhlasů, a ukládá místní čítače zobrazení/rozhodnutí. Vlastní repository, loader preferencí a hodiny.

**Vstupy, výsledek, účinky a meze:** Automatický limit je tři výzvy pro účel a verzi s minimálním odstupem 20 hodin. Ruční check může limity obejít. Serverové rozhodnutí ukládá repository/UI, nikoli tato služba; lokální markDecided je jen evidence, že už se na danou dvojici automaticky neptat.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-67663e25f1278010"></a>
### `ReconsentService.new`

**ID:** `SYMBOL-67663e25f1278010` · **Umístění:** `mobile/lib/core/services/reconsent_service.dart:106`

```dart
ReconsentService({
    required ConsentsRepository repository,
    PrefsLoader? prefsLoader,
    DateTime Function()? now,
  })  : _repo = repository,
        _prefsLoader = prefsLoader ?? SharedPreferences.getInstance,
        _now = now ?? DateTime.now
```

Uchová repository; chybějící prefsLoader nahradí SharedPreferences.getInstance a chybějící now DateTime.now.

**Vstupy, výsledek, účinky a meze:** Hodiny a úložiště lze v testu výslovně nahradit. Konstrukce sama nečte stav ani neplánuje připomínku.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-d270a1fd9a769f07"></a>
### `ReconsentService.decidedKey`

**ID:** `SYMBOL-d270a1fd9a769f07` · **Umístění:** `mobile/lib/core/services/reconsent_service.dart:127`

```dart
static String decidedKey(int version)
```

Vytvoří klíč reconsent_decided_v\<version> pro seznam účelů, o kterých už bylo místně rozhodnuto.

**Vstupy, výsledek, účinky a meze:** Verze je verze daného účelu. Klíč sám neobsahuje identitu účtu; netvrdí shodu se serverovým souhlasem. Čte _uzNeptat, zapisuje markDecided.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-6c0d3ff105febeda"></a>
### `ReconsentService.shownCountKey`

**ID:** `SYMBOL-6c0d3ff105febeda` · **Umístění:** `mobile/lib/core/services/reconsent_service.dart:133`

```dart
static String shownCountKey(int version)
```

Vytvoří historický globální klíč reconsent_shown_count_v\<version>.

**Vstupy, výsledek, účinky a meze:** Nová kontrola ho čte pro kompatibilitu jen při shodě konkrétní a globální verze. Zapisovat jej stále umí markShown; aktuální UI používá markPromptShown.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-88c5e4741a8a4689"></a>
### `ReconsentService.lastShownKey`

**ID:** `SYMBOL-88c5e4741a8a4689` · **Umístění:** `mobile/lib/core/services/reconsent_service.dart:137`

```dart
static String lastShownKey(int version)
```

Vytvoří historický globální klíč reconsent_last_shown_v\<version>.

**Vstupy, výsledek, účinky a meze:** Obsah tvoří čas ISO8601. Při kompatibilním porovnání může být novější než per-purpose čas a má pak přednost; žádné I/O v tomto helperu.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-7335034f17b61ebc"></a>
### `ReconsentService.shownCountKeyUcelu`

**ID:** `SYMBOL-7335034f17b61ebc` · **Umístění:** `mobile/lib/core/services/reconsent_service.dart:139`

```dart
static String shownCountKeyUcelu(String purpose, int version)
```

Vytvoří klíč počtu automatických výzev reconsent_shown_count_\<purpose>_v\<version>.

**Vstupy, výsledek, účinky a meze:** Rozlišuje účel i jeho verzi, nikoli účet. Volají _uzNeptat a markPromptShown; purpose nijak neescapuje, běžně jde o kanonický serverový klíč.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-ba5e4dba477ed021"></a>
### `ReconsentService.lastShownKeyUcelu`

**ID:** `SYMBOL-ba5e4dba477ed021` · **Umístění:** `mobile/lib/core/services/reconsent_service.dart:144`

```dart
static String lastShownKeyUcelu(String purpose, int version)
```

Vytvoří klíč poslední výzvy reconsent_last_shown_\<purpose>_v\<version>.

**Vstupy, výsledek, účinky a meze:** Hodnota se ukládá jako UTC ISO8601, následně se porovnává absolutní rozdíl hodin. Helper sám čas nečte ani neukládá.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-1a91da96cefd4fa8"></a>
### `ReconsentService.check`

**ID:** `SYMBOL-1a91da96cefd4fa8` · **Umístění:** `mobile/lib/core/services/reconsent_service.dart:147`

```dart
Future<ReconsentPrompt?> check({
    String locale = 'cs',
    bool userInitiated = false,
  })
```

Načte snapshot, vybere needsReconsent, načte použitelné texty a spojí je po účelech. Při automatickém běhu odfiltruje místně rozhodnuté, příliš časté a vyčerpané položky; bez výsledku vrací null.

**Vstupy, výsledek, účinky a meze:** Chyby načtení snapshotu/textů zachytí a vrátí null. Chyba prefs dovolí nabídku bez limitu; userInitiated prefs vůbec nenačítá. Nevyžaduje granted a zachová currentlyGranted pro správný text UI. Neukládá čítače ani neplánuje oznámení, ale getSnapshot zrcadlí dva místní souhlasy. Nezaručuje dobu dokončení všech závislostí; síť/mirror mají vlastní pravidla. Lhůtu přebírá z původního snapshotu, texty z dalšího GET.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-0f70c9370d876ba7"></a>
### `ReconsentService.check.@where:1`

**ID:** `SYMBOL-0f70c9370d876ba7` · **Umístění:** `mobile/lib/core/services/reconsent_service.dart:172`

```dart
(s)
```

Vybere ze stavů pouze položky s needsReconsent=true.

**Vstupy, výsledek, účinky a meze:** Neomezuje na granted, což dovoluje nabídnout rozhodnutí i při chybějícím souhlasu a přesto aktivní integraci. Bez mutace.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-ed2e8910efe6c5da"></a>
### `ReconsentService._uzNeptat`

**ID:** `SYMBOL-ed2e8910efe6c5da` · **Umístění:** `mobile/lib/core/services/reconsent_service.dart:242`

```dart
bool _uzNeptat(
    SharedPreferences prefs,
    String purpose,
    int verze,
    int globalni,
  )
```

Vrátí true, pokud je účel ve rozhodnutém seznamu dané verze, dosáhl tří zobrazení nebo od posledního uplynulo méně než 20 hodin.

**Vstupy, výsledek, účinky a meze:** Při stejné konkrétní/globální verzi použije vyšší čítač z nového/starého klíče a novější čas. Při jiné verzi globální záznamy ignoruje. Budoucí čas také potlačuje výzvu, přesně 20h již dovolí. Chybu čtení/typů/hodin loguje a vrací false, tedy bez místního omezení; backendový souhlas tím neudělí.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-579f679538b21d5b"></a>
### `ReconsentService._parseTime`

**ID:** `SYMBOL-579f679538b21d5b` · **Umístění:** `mobile/lib/core/services/reconsent_service.dart:280`

```dart
static DateTime? _parseTime(String? raw)
```

Null ponechá null, jiný String předá DateTime.tryParse.

**Vstupy, výsledek, účinky a meze:** Neplatný formát vede na null, platný čas se neporovnává s aktuálními hodinami. UTC převod je až v _uzNeptat.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-c1a0f17d4f79b9dc"></a>
### `ReconsentService.markShown`

**ID:** `SYMBOL-c1a0f17d4f79b9dc` · **Umístění:** `mobile/lib/core/services/reconsent_service.dart:283`

```dart
Future<void> markShown(int version)
```

Legacy zápis zvýší globální čítač o jedna a uloží nynější UTC čas pod globálními klíči.

**Vstupy, výsledek, účinky a meze:** Oba zápisy jsou sekvenční, bez transakce; výjimku loguje a dokončí bez chyby. Nenutí horní hranici 3, tu vyhodnocuje check. Zachováno pro kompatibilní volající/testy.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-f2d1d76300d81abe"></a>
### `ReconsentService.markPromptShown`

**ID:** `SYMBOL-f2d1d76300d81abe` · **Umístění:** `mobile/lib/core/services/reconsent_service.dart:302`

```dart
Future<void> markPromptShown(ReconsentPrompt prompt)
```

Pro každou položku promptu odvodí její verzi, zvýší vlastní čítač a uloží stejný UTC okamžik pořízení výzvy.

**Vstupy, výsledek, účinky a meze:** Sekvenční zápisy mohou při chybě zanechat částečný výsledek; celý blok chybu pouze loguje. Skutečný maybeShowReconsent volá metodu ještě před kontrolou mounted a Navigator.push, proto čítač není důkazem, že člověk stránku opravdu uviděl. Bez sítě.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-60d59a925a49ab19"></a>
### `ReconsentService.markDecided`

**ID:** `SYMBOL-60d59a925a49ab19` · **Umístění:** `mobile/lib/core/services/reconsent_service.dart:320`

```dart
Future<void> markDecided(int version, String purpose)
```

Přidá účel do seznamu rozhodnutých pro verzi, potom nečekaně spustí zrušení souhlasových připomínek.

**Vstupy, výsledek, účinky a meze:** Pokud seznam už účel obsahuje, vrátí se před zrušením. Chybu prefs loguje, ale zrušení potom stejně spustí. Ruší celou trojici ID, nikoli jeden účel; na plugin nečeká. Nerozhoduje souhlas na serveru a nemá se volat místo úspěšného grant/revoke.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

