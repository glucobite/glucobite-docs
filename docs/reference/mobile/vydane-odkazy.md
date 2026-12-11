# Reference vydaných odkazů

[Reference](../README.md) · [Modulový výklad](../../technika/vydane-odkazy.md) · [Uživatelský postup](../../uzivatel/report-a-sdileni.md)

Úplný významový přezkum uvedených souborů proti snímku 20. října 2026. Nové společné dokumentační ověření návazností má 50 izolovaných kontrol vybraných původních těl; neprovádělo telefonní průchod, skutečné přihlášení ani práci s trezorem. Vysvětlení níže rozlišuje vykonané metody od staticky čtených widgetů.

## Modul `mobile/lib/data/repositories/vydane_odkazy_repository.dart`

<a id="symbol-7e7a85be2a00ece1"></a>
### `StavOdkazu`

**ID:** `SYMBOL-7e7a85be2a00ece1` · **Umístění:** `mobile/lib/data/repositories/vydane_odkazy_repository.dart:47`

```dart
enum StavOdkazu
```

Rozlišuje čtyři klientské stavy vydaného odkazu.

**Vstupy, výsledek, účinky a meze:** Enum aktivni, vyprsel, zneplatnen, neznamy. Pořadí není časová posloupnost a nevyjadřuje oprávnění samo o sobě; význam přichází ze serverového řetězce a getterů modelu.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-136f48ab040cfbe9"></a>
### `_stavZeServeru`

**ID:** `SYMBOL-136f48ab040cfbe9` · **Umístění:** `mobile/lib/data/repositories/vydane_odkazy_repository.dart:51`

```dart
StavOdkazu _stavZeServeru(String? raw)
```

Převede serverový stav na bezpečně rozlišitelnou klientskou hodnotu.

**Vstupy, výsledek, účinky a meze:** Přesně aktivni/vyprsel/zneplatnen mapuje na stejnojmenný enum. Null, prázdný či nový neznámý řetězec vrátí neznamy. Nezkoumá expiraci ani neprovádí normalizaci velikosti písmen. Volá nacti při konstrukci položky.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-671e9e461c1a61da"></a>
### `VydanyOdkaz`

**ID:** `SYMBOL-671e9e461c1a61da` · **Umístění:** `mobile/lib/data/repositories/vydane_odkazy_repository.dart:66`

```dart
class VydanyOdkaz
```

Spojuje metadata odkazu ze serveru se samotným URL uloženým v telefonu.

**Vstupy, výsledek, účinky a meze:** Neměnná pole nesou ID, období v dnech, časy, stav, počet přístupů, vyloučené zdroje a nullable URL. Poskytuje pravidla sdílení, zneplatnění a zbývající dobu. List excludedSources není hluboce zmrazen konstrukcí objektu. Neprovádí síťové nebo úložné operace. Počet přístupů není počet osob.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-15f90d88f366f13c"></a>
### `VydanyOdkaz.new`

**ID:** `SYMBOL-15f90d88f366f13c` · **Umístění:** `mobile/lib/data/repositories/vydane_odkazy_repository.dart:68`

```dart
const VydanyOdkaz({
    required this.id,
    required this.periodDays,
    required this.createdAt,
    required this.expiresAt,
    required this.stav,
    required this.accessCount,
    this.revokedAt,
    this.lastAccessedAt,
    this.excludedSources = const [],
    this.url,
  })
```

Vytvoří záznam odkazu z již připravených hodnot.

**Vstupy, výsledek, účinky a meze:** Povinné id, periodDays, createdAt, expiresAt, stav a accessCount; časy mohou být null. RevokedAt, lastAccessedAt a URL jsou volitelné, excludedSources má výchozí prázdný seznam. Nevaliduje kladnost ID, počtů, úplnost URL nebo soulad stavu s časem. Const konstrukce sama není hlubokou kopií dodaného seznamu.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-90a329e610ca7fe1"></a>
### `VydanyOdkaz.jdeSdilet`

**ID:** `SYMBOL-90a329e610ca7fe1` · **Umístění:** `mobile/lib/data/repositories/vydane_odkazy_repository.dart:99`

```dart
bool get jdeSdilet
```

Určí, zda má karta nabídnout sdílení.

**Vstupy, výsledek, účinky a meze:** True pouze při url != null a stav aktivni. Prázdný řetězec také splní podmínku, místní expiraci getter nezkoumá. Zaniklý odkaz může po starším načtení zůstat v UI označený aktivně, dokud se seznam neobnoví; server nové otevření ověřuje samostatně.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-df1f88900ddd9d1d"></a>
### `VydanyOdkaz.jdeZneplatnit`

**ID:** `SYMBOL-df1f88900ddd9d1d` · **Umístění:** `mobile/lib/data/repositories/vydane_odkazy_repository.dart:100`

```dart
bool get jdeZneplatnit
```

Povolí pokus o odvolání aktivního nebo neznámého odkazu.

**Vstupy, výsledek, účinky a meze:** True pro aktivni a neznamy, false pro vyprsel a zneplatnen. Dostupnost místního URL není podmínkou. Getter nekontroluje ID ani přihlášení; autorizaci zajišťuje server.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-f783a4eac9fd75c8"></a>
### `VydanyOdkaz.zbyva`

**ID:** `SYMBOL-f783a4eac9fd75c8` · **Umístění:** `mobile/lib/data/repositories/vydane_odkazy_repository.dart:103`

```dart
Duration? get zbyva
```

Spočítá zbývající dobu podle hodin telefonu.

**Vstupy, výsledek, účinky a meze:** Při expiresAt null vrátí null. Jinak odečte DateTime.now a záporný rozdíl omezí na Duration.zero. Nemění stav odkazu a nespouští časovač obnovy UI. V izolovaném běhu byl právě tento zdroj času nahrazen clockNow; jiné části těla zůstaly původní.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-46564b5d81b3adc7"></a>
### `VydaneOdkazyRepository`

**ID:** `SYMBOL-46564b5d81b3adc7` · **Umístění:** `mobile/lib/data/repositories/vydane_odkazy_repository.dart:112`

```dart
class VydaneOdkazyRepository
```

Získává serverový seznam tokenů a doplňuje lokálně zapamatovaná URL.

**Vstupy, výsledek, účinky a meze:** Vlastní reference na Dio a FlutterSecureStorage. Serverové operace jdou přes /api/v1/export/tokens; úložiště používá jediný klíč report_odkazy_v1 s JSON mapou ID→URL. API klient poskytuje autentizovaný Dio. Chyba místního čtení či zápisu je potlačená, chyby GET/revoke propagují. Úložný klíč sám neobsahuje účet; z toho bez přezkumu celého přepnutí účtu nelze odvodit přístup mezi účty.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-0fb7a4d671fb457d"></a>
### `VydaneOdkazyRepository.new`

**ID:** `SYMBOL-0fb7a4d671fb457d` · **Umístění:** `mobile/lib/data/repositories/vydane_odkazy_repository.dart:113`

```dart
VydaneOdkazyRepository({required this.dio, FlutterSecureStorage? uloziste})
      : _uloziste = uloziste ?? const FlutterSecureStorage()
```

Přijme síťového klienta a volitelný trezor.

**Vstupy, výsledek, účinky a meze:** Povinný Dio se uloží beze změny; chybějící uloziste nahradí const FlutterSecureStorage. Konstruktor nepřidává vlastní interceptor, nezískává token a nic nečte. V testu lze vložit RAM úložiště.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-237ce6d4db22141b"></a>
### `VydaneOdkazyRepository.zApiClienta`

**ID:** `SYMBOL-237ce6d4db22141b` · **Umístění:** `mobile/lib/data/repositories/vydane_odkazy_repository.dart:119`

```dart
factory VydaneOdkazyRepository.zApiClienta(ApiClient api)
```

Vytvoří repository se stejným Dio jako zadaný ApiClient.

**Vstupy, výsledek, účinky a meze:** Factory deleguje na hlavní konstruktor s api.dio a výchozím úložištěm. Nevytváří druhé přihlášení a nekopíruje přístupové údaje. Tato factory nebyla samostatně vykonána v nové sadě; testy vkládaly Dio přímo.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-bf433cb03b813d77"></a>
### `VydaneOdkazyRepository.zapamatujUrl`

**ID:** `SYMBOL-bf433cb03b813d77` · **Umístění:** `mobile/lib/data/repositories/vydane_odkazy_repository.dart:132`

```dart
Future<void> zapamatujUrl(int id, String url)
```

Uloží nové URL do místní mapy vydaných odkazů.

**Vstupy, výsledek, účinky a meze:** ID <= 0 nebo prázdné URL vrátí bez IO. Jinak načte mapu, přiřadí položku pod řetězcovým ID a přepíše JSON trezoru; catch jen debugPrint. URL netrimuje ani nevaliduje. _nactiUrl při chybě vrací prázdnou mapu, takže následný úspěšný zápis může odstranit dřívější položky. Operace read/modify/write nemá vlastní zámek a RAM závora doložila ztracenou souběžnou změnu. Volá se po generate; skutečný trezor nebyl při zkoušce otevřen.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-ff7a5fe8f6b0aab6"></a>
### `VydaneOdkazyRepository._nactiUrl`

**ID:** `SYMBOL-ff7a5fe8f6b0aab6` · **Umístění:** `mobile/lib/data/repositories/vydane_odkazy_repository.dart:153`

```dart
Future<Map<String, String>> _nactiUrl()
```

Přečte místní mapu URL s potlačením chyb úložiště.

**Vstupy, výsledek, účinky a meze:** Read klíče report_odkazy_v1; null/prázdný text, neobjektový JSON nebo výjimka znamenají novou prázdnou mapu. U mapy zachová jen řetězcové hodnoty, klíče převede na řetězec. Přijme i prázdné URL a libovolný klíč. Chybu zaloguje přes debugPrint, nemění úložiště. Ztráta čtení není předána volajícímu jako odlišný stav.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-955a20af2909cc36"></a>
### `VydaneOdkazyRepository.nacti`

**ID:** `SYMBOL-955a20af2909cc36` · **Umístění:** `mobile/lib/data/repositories/vydane_odkazy_repository.dart:171`

```dart
Future<List<VydanyOdkaz>> nacti()
```

Načte seznam serverových metadat a připojí URL známá telefonu.

**Vstupy, výsledek, účinky a meze:** GET typované mapy, potom lokální mapa. Není-li odkazy List, vrátí prázdný seznam. Nemapové položky a neint ID přeskočí, kladnost ID neověřuje. PeriodDays/accessCount při jiném typu nahradí 0; časy parsuje přes interpolaci a toLocal, nečitelné jsou null. ExcludedSources List převede po prvcích na string. Stav přetypuje na String? před mapováním: nesprávný typ shodí celý seznam. Připojí URL podle ID a vrátí List.unmodifiable. Síťové a parsovací chyby nepolyká.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-764ee27428d148fe"></a>
### `VydaneOdkazyRepository.zneplatni`

**ID:** `SYMBOL-764ee27428d148fe` · **Umístění:** `mobile/lib/data/repositories/vydane_odkazy_repository.dart:203`

```dart
Future<void> zneplatni(int id)
```

Požádá server o odvolání jednoho odkazu.

**Vstupy, výsledek, účinky a meze:** POST /api/v1/export/tokens/{id}/revoke; ID interpoluje bez místní validace. Odpověď neparsuje, nic nemaže z místního trezoru a výjimky propagují. Volající musí rozlišit výsledek a obnovit seznam. Ztráta odpovědi sama neprokazuje, že server změnu neprovedl.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

## Modul `mobile/lib/presentation/pages/export/vydane_odkazy_page.dart`

<a id="symbol-c5caf96f10964dfa"></a>
### `VydaneOdkazyPage`

**ID:** `SYMBOL-c5caf96f10964dfa` · **Umístění:** `mobile/lib/presentation/pages/export/vydane_odkazy_page.dart:19`

```dart
class VydaneOdkazyPage
```

Zobrazuje dostupné serverové záznamy vydaných reportových odkazů.

**Vstupy, výsledek, účinky a meze:** StatefulWidget bez vstupního seznamu nebo filtru. Vstup vede ze stránky exportu. Obsah může zahrnout aktivní, vypršelé i odvolané položky, které server ještě vrací; nejde o úplný archiv příjemců.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-d6214aeb9c049ec3"></a>
### `VydaneOdkazyPage.new`

**ID:** `SYMBOL-d6214aeb9c049ec3` · **Umístění:** `mobile/lib/presentation/pages/export/vydane_odkazy_page.dart:20`

```dart
const VydaneOdkazyPage({super.key})
```

Vytvoří stránku seznamu s volitelným klíčem.

**Vstupy, výsledek, účinky a meze:** Const konstruktor předá key předkovi. Sám nečte tokeny, metadata ani trezor.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-e31b62153d63e2cf"></a>
### `VydaneOdkazyPage.createState`

**ID:** `SYMBOL-e31b62153d63e2cf` · **Umístění:** `mobile/lib/presentation/pages/export/vydane_odkazy_page.dart:22`

```dart
State<VydaneOdkazyPage> createState()
```

Připojí nový lokální stav seznamu.

**Vstupy, výsledek, účinky a meze:** Vrátí _VydaneOdkazyPageState. Načtení spustí až jeho initState.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-9c7995ea5a771064"></a>
### `_VydaneOdkazyPageState`

**ID:** `SYMBOL-9c7995ea5a771064` · **Umístění:** `mobile/lib/presentation/pages/export/vydane_odkazy_page.dart:26`

```dart
class _VydaneOdkazyPageState
```

Řídí načtení, chyby, obnovu a odvolávání jednotlivých odkazů.

**Vstupy, výsledek, účinky a meze:** Lazy final repository získá z GetIt ApiClient při prvním použití. Výchozí nacitam true, chyba null, odkazy prázdné a pracuji prázdná množina ID. Nemá vlastní timer obnovy, identifikátor generace požadavku nebo přepnutí účtu. Množina pracuji blokuje tlačítka na konkrétní kartě po potvrzení, nikoli přímé volání metody.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-1d420c7c4c108438"></a>
### `_VydaneOdkazyPageState.initState`

**ID:** `SYMBOL-1d420c7c4c108438` · **Umístění:** `mobile/lib/presentation/pages/export/vydane_odkazy_page.dart:35`

```dart
void initState()
```

Automaticky načte seznam při otevření stránky.

**Vstupy, výsledek, účinky a meze:** Zavolá super.initState a _nacti bez await. Odlišuje se od ExportPage, která náhled při otevření nespouští.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-d1ca5bbab317e53b"></a>
### `_VydaneOdkazyPageState._nacti`

**ID:** `SYMBOL-d1ca5bbab317e53b` · **Umístění:** `mobile/lib/presentation/pages/export/vydane_odkazy_page.dart:41`

```dart
Future<void> _nacti()
```

Získá aktuální seznam a přepne příslušnou větev obrazovky.

**Vstupy, výsledek, účinky a meze:** Na začátku setState nacitam true/chyba null, potom await repository.nacti. Při mounted uloží data a nacitam false. Catch při mounted uloží describeApiError s fallbackem připojení a rovněž shodí nacitam. Staré odkazy při chybě nezmizí z pole, ale skryje je chybová větev. Chybu nevyhodí dál, takže volající _zneplatni nemůže z dokončeného Future dovodit úspěšné obnovení. Ochrana před starší odpovědí není implementována.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-4b9b2c194335e83f"></a>
### `_VydaneOdkazyPageState._nacti.@setState:1`

**ID:** `SYMBOL-4b9b2c194335e83f` · **Umístění:** `mobile/lib/presentation/pages/export/vydane_odkazy_page.dart:42`

```dart
()
```

Zapne indikaci načítání a odstraní předchozí chybu.

**Vstupy, výsledek, účinky a meze:** Nacitam=true a chyba=null. Pole odkazů ponechá. Vlastní kontrolu mounted nemá; je první akcí metody.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-f3cf5eb56cb4d142"></a>
### `_VydaneOdkazyPageState._nacti.@setState:2`

**ID:** `SYMBOL-f3cf5eb56cb4d142` · **Umístění:** `mobile/lib/presentation/pages/export/vydane_odkazy_page.dart:49`

```dart
()
```

Převezme úspěšně získaný seznam.

**Vstupy, výsledek, účinky a meze:** Přiřadí odkazy=data a nacitam=false. Vnější metoda tuto closure zavolá pouze při mounted. Kopii seznamu nevytváří.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-3e4236ea068fc1b9"></a>
### `_VydaneOdkazyPageState._nacti.@setState:3`

**ID:** `SYMBOL-3e4236ea068fc1b9` · **Umístění:** `mobile/lib/presentation/pages/export/vydane_odkazy_page.dart:55`

```dart
()
```

Připraví čitelnou chybu načtení.

**Vstupy, výsledek, účinky a meze:** Zavolá describeApiError s fallbackem Seznam se nepodařilo načíst. Zkontrolujte připojení. a nastaví nacitam=false. Volání je pod mounted kontrolou. Neúspěch se nepropaguje jako vyhozená výjimka.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-714dfdc20e8dd716"></a>
### `_VydaneOdkazyPageState._zneplatni`

**ID:** `SYMBOL-714dfdc20e8dd716` · **Umístění:** `mobile/lib/presentation/pages/export/vydane_odkazy_page.dart:66`

```dart
Future<void> _zneplatni(VydanyOdkaz o)
```

Po potvrzení požádá o nevratné odvolání odkazu a obnoví seznam.

**Vstupy, výsledek, účinky a meze:** Dialog vrací bool; pouze true a mounted pokračuje. Přidá ID do pracuji, await repository.zneplatni, při mounted await _nacti a potom úspěšný snackbar. _nacti svou chybu zachytí, takže po úspěšném POST může vedle chyby obnovy zaznít úspěšná zpráva. Catch POST používá describeApiError s fallbackem obsahujícím platí dál, což po ztracené odpovědi není jisté. Finally při mounted odstraní ID. Metoda sama nekontroluje jdeZneplatnit ani stávající členství v pracuji; to řeší pouze ovládání karty.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="ui-32552c5c7e0e7de2"></a>
**Otevření dialogu `UI-32552c5c7e0e7de2`** (`showDialog<bool>`, `vydane_odkazy_page.dart:68`, vlastník `_VydaneOdkazyPageState._zneplatni`): Potvrzení nevratného zneplatnění vydaného odkazu (`showDialog<bool>`): odkaz okamžitě přestane fungovat a vzít to zpět nejde. „Nechat platný“ nic nemění. „Zneplatnit“ zavolá `zneplatni`, seznam znovu načte ze serveru a ukáže hlášku.

<a id="symbol-00eb0230e0789243"></a>
### `_VydaneOdkazyPageState._zneplatni.@builder:1`

**ID:** `SYMBOL-00eb0230e0789243` · **Umístění:** `mobile/lib/presentation/pages/export/vydane_odkazy_page.dart:70`

```dart
(ctx)
```

Sestaví potvrzení dopadu odvolání odkazu.

**Vstupy, výsledek, účinky a meze:** AlertDialog s klíčem odkaz_zneplatnit_dialog vysvětluje nevratnost a možnost vytvoření nového odkazu. Akce Nechat platný a Zneplatnit vracejí false/true. Tvrzení okamžitě přestane fungovat je třeba číst s omezením již zobrazených kopií a požadavků popsaným v serverové příručce. Nový RAM showDialog builder nevykonal; jde o statický přezkum.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-e2e15398a432bee1"></a>
### `_VydaneOdkazyPageState._zneplatni.@builder:1.@onPressed:1`

**ID:** `SYMBOL-e2e15398a432bee1` · **Umístění:** `mobile/lib/presentation/pages/export/vydane_odkazy_page.dart:80`

```dart
()
```

Uzavře potvrzení bez odvolání.

**Vstupy, výsledek, účinky a meze:** Navigator.pop(ctx,false). Neodesílá POST ani nemění platnost starého odkazu.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-c066b6a75dcf3363"></a>
### `_VydaneOdkazyPageState._zneplatni.@builder:1.@onPressed:2`

**ID:** `SYMBOL-c066b6a75dcf3363` · **Umístění:** `mobile/lib/presentation/pages/export/vydane_odkazy_page.dart:85`

```dart
()
```

Vrátí souhlas s provedením konkrétního odvolání.

**Vstupy, výsledek, účinky a meze:** Navigator.pop(ctx,true); vlastní POST následuje až ve volající metodě po mounted kontrole. Nejde o změnu obecného nastavení souhlasů.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-65cae375f9b97189"></a>
### `_VydaneOdkazyPageState._zneplatni.@setState:1`

**ID:** `SYMBOL-65cae375f9b97189` · **Umístění:** `mobile/lib/presentation/pages/export/vydane_odkazy_page.dart:93`

```dart
()
```

Označí kartu jako právě zpracovávanou.

**Vstupy, výsledek, účinky a meze:** Přidá o.id do množiny pracuji po potvrzení dialogu. Set odstraní duplicitu ID, ale sám neposkytuje zámek ani počítadlo souběžných operací.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-10b2378a75711880"></a>
### `_VydaneOdkazyPageState._zneplatni.@setState:2`

**ID:** `SYMBOL-10b2378a75711880` · **Umístění:** `mobile/lib/presentation/pages/export/vydane_odkazy_page.dart:119`

```dart
()
```

Uvolní ovládání karty po dokončení pokusu.

**Vstupy, výsledek, účinky a meze:** Odstraní o.id z pracuji ve finally pouze při mounted. Nemění stav odkazu; ten se bere z následného načtení serveru.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-7d52d6c2fc57521b"></a>
### `_VydaneOdkazyPageState._datum`

**ID:** `SYMBOL-7d52d6c2fc57521b` · **Umístění:** `mobile/lib/presentation/pages/export/vydane_odkazy_page.dart:123`

```dart
static String _datum(DateTime? d)
```

Zobrazí lokálně připravené datum nebo pomlčku.

**Vstupy, výsledek, účinky a meze:** Null → dlouhá pomlčka. Jinak dd.mm.rok hh:mm s dvoumístnými částmi kromě roku. Funkce sama nepřevádí pásmo, sekundy vynechá. Repository už data převádí doLocal.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-1123366b498190bf"></a>
### `_VydaneOdkazyPageState._zbyva`

**ID:** `SYMBOL-1123366b498190bf` · **Umístění:** `mobile/lib/presentation/pages/export/vydane_odkazy_page.dart:132`

```dart
static String _zbyva(VydanyOdkaz o)
```

Vytvoří krátký text zbývající platnosti karty.

**Vstupy, výsledek, účinky a meze:** Používá o.zbyva; null → zbývá neznámo s otazníkem, od 48 celých hodin celé dny, od jedné hodiny celé hodiny, jinak celé minuty. Má vlastní pevný tvar dní, proto při 48 h vrátí zbývá 2 dní. Nevolá pocetDniCesky z ExportPage, není to živý odpočet.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-7692a0241a78aa07"></a>
### `_VydaneOdkazyPageState.build`

**ID:** `SYMBOL-7692a0241a78aa07` · **Umístění:** `mobile/lib/presentation/pages/export/vydane_odkazy_page.dart:142`

```dart
Widget build(BuildContext context)
```

Obalí tělo seznamu obnovením stažením dolů.

**Vstupy, výsledek, účinky a meze:** Scaffold s titulkem Vydané odkazy a RefreshIndicator(onRefresh:_nacti,child:_telo()). Samotný build nečte API. Dostupnost gesta u krátkého obsahu vyžaduje telefonní ověření; vlastní AlwaysScrollableScrollPhysics zde nastavené není.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-b034580d29d2d519"></a>
### `_VydaneOdkazyPageState._telo`

**ID:** `SYMBOL-b034580d29d2d519` · **Umístění:** `mobile/lib/presentation/pages/export/vydane_odkazy_page.dart:150`

```dart
Widget _telo()
```

Vybere načítání, chybu, prázdný stav nebo seznam karet.

**Vstupy, výsledek, účinky a meze:** Přednost má nacitam s kruhovým indikátorem, potom chyba a tlačítko Zkusit znovu. Prázdný serverový výsledek ukáže text Zatím jste nevydali žádný odkaz a odkazuje na úkon vytvoření. Jinak ListView.builder s počtem odkazů. Samotný prázdný výsledek neprokazuje, že v minulosti nikdy nic vydáno nebylo; server má omezený seznam a parser může vadnou kolekci převést na prázdnou.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-22f5aa421dc3ecef"></a>
### `_VydaneOdkazyPageState._telo.@itemBuilder:1`

**ID:** `SYMBOL-22f5aa421dc3ecef` · **Umístění:** `mobile/lib/presentation/pages/export/vydane_odkazy_page.dart:187`

```dart
(_, i)
```

Vytvoří kartu pro konkrétní pozici v načteném seznamu.

**Vstupy, výsledek, účinky a meze:** Ignoruje context parametru a volá _karta(theme,odkazy[i]). Pořadí nemění a položky nefiltruje; hranici indexu zajišťuje itemCount.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-085bf2ecf79e02e9"></a>
### `_VydaneOdkazyPageState._karta`

**ID:** `SYMBOL-085bf2ecf79e02e9` · **Umístění:** `mobile/lib/presentation/pages/export/vydane_odkazy_page.dart:191`

```dart
Widget _karta(ThemeData theme, VydanyOdkaz o)
```

Ukáže stav odkazu, metadata a dostupné akce.

**Vstupy, výsledek, účinky a meze:** Switch rozlišuje zelený aktivní stav se zbytkem, vypršel, zneplatněno s časem a oranžový neznámý stav. Vypíše období, vytvoření, expiraci, počet otevření a poslední přístup, případně raw názvy vynechaných zdrojů. Přesná nula přístupů vede k textu Zatím nikdo neotevřel, přestože parser na nulu převádí i chybějící údaj. Při aktivním stavu a null URL vysvětlí chybějící místní odkaz. JdeSdilet/JdeZneplatnit řídí přítomnost tlačítek, pracuji jejich zakázání. Neobnovuje stav podle času samo.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-fd8f47b18ab17d22"></a>
### `_VydaneOdkazyPageState._karta.@callback:1`

**ID:** `SYMBOL-fd8f47b18ab17d22` · **Umístění:** `mobile/lib/presentation/pages/export/vydane_odkazy_page.dart:258`

```dart
()
```

Předá uložené URL systémovému sdílení.

**Vstupy, výsledek, účinky a meze:** Share.share s textem GlucoBite Report a URL, subject CGM Report. Callback se nabídne jen podle jdeSdilet a není dostupný při pracuji. Neobsahuje vlastní catch, doručení příjemci neověřuje. Nová sada nevolala skutečný share plugin.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-39e07ddbcd59f9fc"></a>
### `_VydaneOdkazyPageState._karta.@callback:2`

**ID:** `SYMBOL-39e07ddbcd59f9fc` · **Umístění:** `mobile/lib/presentation/pages/export/vydane_odkazy_page.dart:266`

```dart
()
```

Otevře potvrzení odvolání zvoleného odkazu.

**Vstupy, výsledek, účinky a meze:** Deleguje na _zneplatni(o). Dostupnost určuje karta; callback sám nepřidává stavový guard ani vlastní ošetření výjimky.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/vydane-odkazy.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

[Souvislosti výstupu a rozhodovací karty](../../medicina/export-stavy-a-volby.md) propojují skutečné UI,přípravu a význam výsledku;nový telefonní průchod zde nebyl proveden.
