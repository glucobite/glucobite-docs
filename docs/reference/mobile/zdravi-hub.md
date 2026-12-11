# Zdraví a nositelnosti — úplná reference rozcestníku

[Reference](../README.md) · [Uživatelský návod](../../uzivatel/zdravi-a-zdroje.md) · [Technické souvislosti](../../technika/wearable-zdroje.md)

Celý současný rozcestník má 66 významově popsaných symbolů. Základní karty jsou zde, časový helper a [nový výběr nepřipojeného stavu](stavove-texty-a-pruvodce.md) mají připojené reference. U12 změny jsou sladěné s aktuálním zdrojem; skutečný render zůstává neprovedený. [Pravidla zdrojů](../../technika/wearable-zdroje.md) · [Model a klient](zdroje-klient.md).

## `mobile/lib/presentation/pages/health/health_hub_page.dart` — celý modul

<a id="symbol-7bff325416e5fad5"></a>

### `HealthHubPage`

Identita `SYMBOL-7bff325416e5fad5`.

```dart
class HealthHubPage
```

Skládá centrální rozcestník zdraví a nositelností: Moje zdroje dat, přehled, priority, připojení a neaktivní budoucí zařízení.

**Účinky, chyby a čas:** Chyba samostatné sekce zdrojů neblokuje ostatní navigaci. Dexcom zde není; patří do senzoru.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-0679542eed3c3531"></a>

### `HealthHubPage.new`

Identita `SYMBOL-0679542eed3c3531`.

```dart
const HealthHubPage({super.key})
```

Vytvoří bezstavový rozcestník s volitelným klíčem widgetu.

**Účinky, chyby a čas:** Nepřipojuje zařízení a neodesílá požadavky.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-cad41e0557c235c3"></a>

### `HealthHubPage.build`

Identita `SYMBOL-cad41e0557c235c3`.

```dart
Widget build(BuildContext context)
```

Vykreslí lokálně přeložené menu, samostatnou sekci zdrojů a sbalitelnou OuraConnectionTile.

**Účinky, chyby a čas:** Přehled vede na garmin-dashboard, priority na wearable-source-priority, párování na garmin-pair a Health Connect na garmin-setup. Další zařízení nemá onTap. Starý tokenový Garmin řádek se zde nenabízí.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-6e9328161d284891"></a>

### `HealthHubPage.build.@onTap:1`

Identita `SYMBOL-6e9328161d284891`.

```dart
()
```

Otevře /garmin-dashboard přes context.push.

**Účinky, chyby a čas:** Navigace k dennímu přehledu sama ještě nepotvrzuje čerstvost jeho dat.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-7ec61d282ab9a833"></a>

### `HealthHubPage.build.@onTap:2`

Identita `SYMBOL-7ec61d282ab9a833`.

```dart
()
```

Otevře /wearable-source-priority.

**Účinky, chyby a čas:** Jde o prioritu denních metrik, ne připojení nebo CGM alarmy.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-28c7c991948cc245"></a>

### `HealthHubPage.build.@onTap:3`

Identita `SYMBOL-28c7c991948cc245`.

```dart
()
```

Otevře /garmin-pair.

**Účinky, chyby a čas:** Uživatel navazuje párování kódem z hodinek; callback sám žádný kód negeneruje.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-5e1a6ff11965ccd1"></a>

### `HealthHubPage.build.@onTap:4`

Identita `SYMBOL-5e1a6ff11965ccd1`.

```dart
()
```

Otevře /garmin-setup pro Health Connect.

**Účinky, chyby a čas:** Samotný přechod neuděluje systémová oprávnění.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-ef55fffea869d04c"></a>

### `HealthHubPage._menuCard`

Identita `SYMBOL-ef55fffea869d04c`.

```dart
static Widget _menuCard(BuildContext context, List<Widget> rows)
```

Obalí předané řádky do AppCard a mezi sousední přidá oddělovač.

**Účinky, chyby a čas:** První řádek nemá horní oddělovač. Nemění navigaci ani data řádků.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-fb4b3aaf745231f0"></a>

### `_ExpandableMenuTile`

Identita `SYMBOL-fb4b3aaf745231f0`.

```dart
class _ExpandableMenuTile
```

Nese ikonu, název, volitelný podtitulek a vložený widget rozbalovací karty.

**Účinky, chyby a čas:** V tomto rozcestníku se používá pro Oura; komentář o inline prioritě je historický, aktuální priorita má vlastní menu route.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-b5cdbea6d0c84c84"></a>

### `_ExpandableMenuTile.new`

Identita `SYMBOL-b5cdbea6d0c84c84`.

```dart
const _ExpandableMenuTile({
    required this.icon,
    required this.title,
    required this.child,
    this.sub,
  })
```

Převezme povinnou ikonu, název a child, volitelný podtitulek.

**Účinky, chyby a čas:** Konstruktor nespouští připojení ani ukládání.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-b48b78c919b8b6bd"></a>

### `_ExpandableMenuTile.createState`

Identita `SYMBOL-b48b78c919b8b6bd`.

```dart
State<_ExpandableMenuTile> createState()
```

Vytvoří _ExpandableMenuTileState.

**Účinky, chyby a čas:** Nový stav začíná sbalený; rozbalení se zde neperzistuje.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-4f8cdbc1cad03f03"></a>

### `_ExpandableMenuTileState`

Identita `SYMBOL-4f8cdbc1cad03f03`.

```dart
class _ExpandableMenuTileState
```

Drží příznak _expanded rozbalení konkrétní dlaždice.

**Účinky, chyby a čas:** Nemá vlastní síť nebo účet. Stav zaniká s touto instancí.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-81cde28f03ef6e8b"></a>

### `_ExpandableMenuTileState.build`

Identita `SYMBOL-81cde28f03ef6e8b`.

```dart
Widget build(BuildContext context)
```

Vykreslí klikací hlavičku, případný podtitulek a šipku otočenou o čtvrt otáčky při rozbalení.

**Účinky, chyby a čas:** Animace trvá 180 ms. Child je ve stromu pouze při rozbalení; po sbalení přestane být touto větví vykreslen.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-bb03d08b4b64d44e"></a>

### `_ExpandableMenuTileState.build.@onTap:1`

Identita `SYMBOL-bb03d08b4b64d44e`.

```dart
()
```

Po klepnutí vyvolá setState pro přepnutí _expanded.

**Účinky, chyby a čas:** Neodesílá žádnou změnu záměru zdroje.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-d16308498bd9d2e2"></a>

### `_ExpandableMenuTileState.build.@onTap:1.@setState:1`

Identita `SYMBOL-d16308498bd9d2e2`.

```dart
()
```

Neguje _expanded.

**Účinky, chyby a čas:** Mění pouze viditelnost vložené karty.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-0629f31e3083a6f1"></a>

### `_DataSourcesSection`

Identita `SYMBOL-0629f31e3083a6f1`.

```dart
class _DataSourcesSection
```

Samostatný stavový widget přehledu záměrů a serverových stavů zdrojů.

**Účinky, chyby a čas:** Odděluje načtení/chybu od ostatních položek hubu.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-07e1d97234c216ea"></a>

### `_DataSourcesSection.new`

Identita `SYMBOL-07e1d97234c216ea`.

```dart
const _DataSourcesSection()
```

Vytvoří sekci bez vstupního pevného seznamu zdrojů.

**Účinky, chyby a čas:** Seznam bude pocházet z API, nikoli z constructoru.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-cc37785437d337d6"></a>

### `_DataSourcesSection.createState`

Identita `SYMBOL-cc37785437d337d6`.

```dart
State<_DataSourcesSection> createState()
```

Vytvoří stav sekce s loading=true, sources=null a prázdnou sadou ukládaných klíčů.

**Účinky, chyby a čas:** Null seznam odlišuje dosud nenačtený stav od platně načteného prázdna.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-cb26dd149c21f2b6"></a>

### `_DataSourcesSectionState`

**ID:** `SYMBOL-cb26dd149c21f2b6` · **Umístění:** `mobile/lib/presentation/pages/health/health_hub_page.dart:294`

```dart
class _DataSourcesSectionState
```

Spravuje seznam zdrojů, načítání a optimistické změny záměru.

**Vstupy, výsledek, účinky a meze:** Drží chybu, rozbalení nápovědy a samostatné blokování ukládání podle klíče. Různé klíče lze měnit souběžně. _statusFor nově odlišuje explicitní use od nevybraného či jiného záměru ve stavu notConnected. Nemění tím skutečné připojení, CGM ani alarmy. Celý stav byl staticky přečten, nový výběr textu vykonán s původním datovým modelem a náhradou lokalizace.

**Souvislosti:** [Volba textu, průvodce a velikost písma](../../technika/pruvodce-a-stavove-texty.md).

<a id="symbol-8ed2ab8a281f2480"></a>

### `_DataSourcesSectionState._api`

Identita `SYMBOL-8ed2ab8a281f2480`.

```dart
DataSourcesApiClient? get _api
```

Vrátí registrovaný DataSourcesApiClient z GetIt, jinak null.

**Účinky, chyby a čas:** Chybějící registrace nevyvolává volání neexistující závislosti; _load z ní udělá chybu sekce.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-46b8b611e91f8798"></a>

### `_DataSourcesSectionState.initState`

Identita `SYMBOL-46b8b611e91f8798`.

```dart
void initState()
```

Po základní inicializaci spustí _load.

**Účinky, chyby a čas:** Načítání je asynchronní; zbytek rozcestníku se vykresluje samostatně.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-d5257cb08381127a"></a>

### `_DataSourcesSectionState._load`

Identita `SYMBOL-d5257cb08381127a`.

```dart
Future<void> _load()
```

Načte seznam přes klienta a při mounted uloží data a vypne loading. Poté bez čekání oznámí notifieru, že uživatel seznam viděl.

**Účinky, chyby a čas:** Chybějící klient nebo výjimka přejde do loadFailed; opakování nastaví loading a smaže chybu. Metoda sama nemá generaci účtu/pořadové odmítnutí odpovědi; ochrana cache klienta není totéž jako ochrana tohoto seznamu.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-aa857db3b7e111df"></a>

### `_DataSourcesSectionState._load.@setState:1`

Identita `SYMBOL-aa857db3b7e111df`.

```dart
()
```

Při chybějící DI závislosti nastaví loading=false a loadFailed=true.

**Účinky, chyby a čas:** Uživatel dostane chybu s možností opakování místo nekonečného prvního čekání.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-cfdd9dadfee3fda6"></a>

### `_DataSourcesSectionState._load.@setState:2`

Identita `SYMBOL-cfdd9dadfee3fda6`.

```dart
()
```

Při opakovaném pokusu nastaví loading=true a loadFailed=false.

**Účinky, chyby a čas:** Dřívější seznam se nemaže, ale _buildBody dá přednost ukazateli načítání.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-d78b8db345d0c544"></a>

### `_DataSourcesSectionState._load.@setState:3`

Identita `SYMBOL-d78b8db345d0c544`.

```dart
()
```

Převezme celý získaný seznam a vypne loading.

**Účinky, chyby a čas:** Převzetí je po mounted kontrole; seznam může být legitimně prázdný.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-fa0f8113a80cd9e1"></a>

### `_DataSourcesSectionState._load.@setState:4`

Identita `SYMBOL-fa0f8113a80cd9e1`.

```dart
()
```

Po zachycené chybě vypne loading a zapne loadFailed.

**Účinky, chyby a čas:** Dřívější _sources zachová, ale větev chyby je před zobrazením řádků.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-6efd00696e2cf828"></a>

### `_DataSourcesSectionState._replaceIntent`

Identita `SYMBOL-6efd00696e2cf828`.

```dart
void _replaceIntent(String key, DataSourceIntent? intent)
```

Vytvoří nový seznam; všem řádkům s daným klíčem nastaví kopii s novým záměrem.

**Účinky, chyby a čas:** Při sources=null nic nedělá. Sama nevolá setState ani síť, serverové receivingAnyway ponechá v kopii.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-fb4e0b9701f2a6b2"></a>

### `_DataSourcesSectionState._changeIntent`

Identita `SYMBOL-fb4e0b9701f2a6b2`.

```dart
Future<void> _changeIntent(DataSource src, DataSourceIntent next)
```

Přeskočí stejný záměr, už ukládaný klíč nebo chybějící klient. Nepoužívám u connected true/null nejprve žádá potvrzení. Potom optimisticky změní řádek a odešle jen jeho klíč.

**Účinky, chyby a čas:** Neprázdnou odpověď sloučí pouze pro dotčený klíč; prázdnou ponechá optimisticky. Při chybě vrátí předchozí záměr a ukáže snackbar. Finally při mounted odblokuje klíč. Sada saving se doplní až po případném dialogu; úplné telefonní souběhy zde nebyly zkoušeny.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-7bfe8f93e961f0e0"></a>

### `_DataSourcesSectionState._changeIntent.@setState:1`

Identita `SYMBOL-7bfe8f93e961f0e0`.

```dart
()
```

Přidá klíč do saving a okamžitě přepíše viditelný záměr.

**Účinky, chyby a čas:** Ovladače daného řádku se zablokují, jiný klíč zůstává nezávislý.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-5ef6f605acceeae1"></a>

### `_DataSourcesSectionState._changeIntent.@setState:2`

Identita `SYMBOL-5ef6f605acceeae1`.

```dart
()
```

Při neprázdné odpovědi použije mergeResponseForKeys pro právě ukládaný klíč.

**Účinky, chyby a čas:** Zachová současné jiné řádky; při prázdné odpovědi žádnou náhradu neprovede. Ochrana před starší odpovědí jiného klíče je doložena samostatným testem helperu.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-32211d34a53e80af"></a>

### `_DataSourcesSectionState._changeIntent.@setState:3`

Identita `SYMBOL-32211d34a53e80af`.

```dart
()
```

Po chybě obnoví předchozí záměr dotčeného klíče.

**Účinky, chyby a čas:** Další serverová metadata kopie zůstávají; zachování receivingAnyway umožní opět zobrazit informaci o příjmu během vypnutí.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-00c9091c9967f905"></a>

### `_DataSourcesSectionState._changeIntent.@setState:4`

Identita `SYMBOL-00c9091c9967f905`.

```dart
()
```

Ve finally odstraní klíč ze saving.

**Účinky, chyby a čas:** Probíhá pouze při mounted; aktivní obrazovka tím znovu zpřístupní ovladače řádku.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-b940ac3c53cc994c"></a>

### `_DataSourcesSectionState._confirmDontUse`

Identita `SYMBOL-b940ac3c53cc994c`.

```dart
Future<bool?> _confirmDontUse(DataSource src)
```

Vrátí Future<bool?> z dialogu pro změnu na Nepoužívám.

**Účinky, chyby a čas:** Zrušení či zavření není true a _changeIntent nepokračuje. Dialog je vyžádán i při neznámém připojení.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="ui-5ed48e6b04b5b96c"></a>

**Místo otevření (dialog)** `UI-5ed48e6b04b5b96c` · `showDialog` · `mobile/lib/presentation/pages/health/health_hub_page.dart:437`: volba „Nepoužívám“ u zdroje, který není prokazatelně nepřipojený, otevře dialog „Přestat hlídat …?“ se jménem zdroje a volbami Zrušit a „Přestat hlídat“. Jen „Přestat hlídat“ vrátí souhlas a sekce pak uloží nový záměr zdroje; Zrušit nebo zavření záměr nezmění.

<a id="symbol-51268baec7cfdf41"></a>

### `_DataSourcesSectionState._confirmDontUse.@builder:1`

Identita `SYMBOL-51268baec7cfdf41`.

```dart
(ctx)
```

Vytvoří dialog s názvem konkrétního zdroje, vysvětlením a dvěma tlačítky.

**Účinky, chyby a čas:** Text upozorňuje na odlišnost záměru a odpojení; samotné vykreslení nic neukládá.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-b0baa250012d5a10"></a>

### `_DataSourcesSectionState._confirmDontUse.@builder:1.@onPressed:1`

Identita `SYMBOL-b0baa250012d5a10`.

```dart
()
```

Zavře potvrzovací dialog výsledkem false.

**Účinky, chyby a čas:** Změna záměru se neodešle.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-102f4786d757c657"></a>

### `_DataSourcesSectionState._confirmDontUse.@builder:1.@onPressed:2`

Identita `SYMBOL-102f4786d757c657`.

```dart
()
```

Zavře potvrzovací dialog výsledkem true.

**Účinky, chyby a čas:** Teprve pokračující _changeIntent ověří mounted a zahájí změnu.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-8e6c4844a5144853"></a>

### `_DataSourcesSectionState._showHint`

Identita `SYMBOL-8e6c4844a5144853`.

```dart
void _showHint(DataSource src)
```

Vybere effectiveDataSourceHint a otevře dialog pouze pokud výsledek není null.

**Účinky, chyby a čas:** Známá lokalizace má přednost, fallback pochází ze serveru; chybějící rada nepovede na prázdný dialog.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="ui-93901944234b9430"></a>

**Místo otevření (dialog)** `UI-93901944234b9430` · `showDialog` · `mobile/lib/presentation/pages/health/health_hub_page.dart:465`: u zdroje s radou ze serveru otevře informační dialog s názvem zdroje, textem rady (přednostně přeložené podle klíče) a jediným tlačítkem Zavřít. Nic neukládá; bez rady se dialog vůbec neotevře.

<a id="symbol-1f0f3e31ab8aa60a"></a>

### `_DataSourcesSectionState._showHint.@builder:1`

Identita `SYMBOL-1f0f3e31ab8aa60a`.

```dart
(ctx)
```

Vykreslí název zdroje, vybranou radu a standardní lokalizované Zavřít.

**Účinky, chyby a čas:** Nemění připojení ani záměr a nepřekládá serverový label.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-3d6774d3d39f8ada"></a>

### `_DataSourcesSectionState._showHint.@builder:1.@onPressed:1`

Identita `SYMBOL-3d6774d3d39f8ada`.

```dart
()
```

Zavře dialog nápovědy přes Navigator.pop.

**Účinky, chyby a čas:** Bez datové změny.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-0ecaa099803b728f"></a>

### `_DataSourcesSectionState._connectRoute`

Identita `SYMBOL-0ecaa099803b728f`.

```dart
static String? _connectRoute(String key)
```

Vrátí /garmin-pair pro garmin a /garmin-setup pro health_connect.

**Účinky, chyby a čas:** Pro Oura a neznámý klíč vrací null: Oura připojení je rozbalovací karta níže.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-63ff392f3a937293"></a>

### `_DataSourcesSectionState._iconFor`

Identita `SYMBOL-63ff392f3a937293`.

```dart
static IconData _iconFor(String key)
```

Zvolí ikonu hodinek Garmin, kroužku Oura nebo Health Connect; neznámému klíči obecnou ikonu zařízení.

**Účinky, chyby a čas:** Pevná mapa ikon neomezuje serverový seznam podporovaných řádků.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-47e9805f993feb18"></a>

### `_DataSourcesSectionState._intentLabel`

Identita `SYMBOL-47e9805f993feb18`.

```dart
static String _intentLabel(AppLocalizations l10n, DataSourceIntent i)
```

Převede tři známé záměry na lokalizované popisky použít, pauza a nepoužívat.

**Účinky, chyby a čas:** Neřeší null: ten dropdown ukáže jako pomlčku.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-2aee798f5f731d0e"></a>

### `_DataSourcesSectionState._agoText`

Identita `SYMBOL-2aee798f5f731d0e`.

```dart
static String _agoText(DateTime? t)
```

Formátuje stáří do <1 min, celých minut do 59, celých hodin do 23 a poté celých dnů.

**Účinky, chyby a čas:** Null vrací pomlčku a budoucí čas <1 min. Používá aktuální DateTime.now bez časovače obnovy v této metodě; nepřevádí sám serverový stav ok/stale.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-bd378b0a2681d249"></a>

### `_DataSourcesSectionState._dateText`

Identita `SYMBOL-bd378b0a2681d249`.

```dart
static String _dateText(AppLocalizations l10n, DateTime? t)
```

Předá lokalizaci a datum helperu textDneZdrojeDat. CS/SK „6. 9.“, EN „6/9“; null je pomlčka. Sám nepřevádí časové pásmo.

**Účinky, chyby a čas:** Neuvádí rok ani čas a nepřidává náhradní kotvu since.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-f709098948e94358"></a>

### `_DataSourcesSectionState._daysSince`

Identita `SYMBOL-f709098948e94358`.

```dart
static int _daysSince(DateTime? t)
```

Vrátí celé uplynulé dny od kotvy, při null nebo budoucím datu 0.

**Účinky, chyby a čas:** Je to rozdíl Duration, nikoli počet překročených místních půlnocí.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-f2c4734e8703f5b4"></a>

### `_DataSourcesSectionState._statusFor`

**ID:** `SYMBOL-f2c4734e8703f5b4` · **Umístění:** `mobile/lib/presentation/pages/health/health_hub_page.dart:547`

```dart
static (String, Color, IconData) _statusFor(
    BuildContext context, AppLocalizations l10n,
    DataSource s,
  )
```

Přiřadí serverovému stavu text, barvu a ikonu.

**Vstupy, výsledek, účinky a meze:** Ok bere lastDataAt a zelenou, stale lastDataAt a červenou; chybějící měření nenahrazuje since. NeverArrived počítá celé dny od since a používá varovnou barvu. Pending má informační barvu. NotConnected má při intent=use text Používáte, ale není připojeno a `gb.warn`; při null, dontUse či pause neutrální Nepřipojeno a `gb.text3`. Obě větve mají ikonu link_off. NotUsed, paused a unknown zůstávají neutrální. Helper neověřuje konektivitu, pouze přijatý model. Původní větev notConnected byla vykonána v cs/en/sk včetně neznámého vstupu parseru; ostatní větve zde nové runtime ověření nemají.

**Souvislosti:** [Volba textu, průvodce a velikost písma](../../technika/pruvodce-a-stavove-texty.md).

<a id="symbol-9b50a71decf306a2"></a>

### `_DataSourcesSectionState.build`

Identita `SYMBOL-9b50a71decf306a2`.

```dart
Widget build(BuildContext context)
```

Vykreslí hlavičku, přepínač obecné nápovědy a kartu _buildBody.

**Účinky, chyby a čas:** Text nápovědy se rozbalí pod kartou; nesouvisí s připojením ani API.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-cdb6ba4aad433ba8"></a>

### `_DataSourcesSectionState.build.@onPressed:1`

Identita `SYMBOL-cdb6ba4aad433ba8`.

```dart
()
```

Vyvolá setState přepínače nápovědy sekce.

**Účinky, chyby a čas:** Síť ani záměr se nemění.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-446e50244856d414"></a>

### `_DataSourcesSectionState.build.@onPressed:1.@setState:1`

Identita `SYMBOL-446e50244856d414`.

```dart
()
```

Neguje _helpOpen.

**Účinky, chyby a čas:** Příznak je pouze v paměti aktuálního widgetu.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-f1aeb3dfe0244b51"></a>

### `_DataSourcesSectionState._buildBody`

Identita `SYMBOL-f1aeb3dfe0244b51`.

```dart
Widget _buildBody(AppLocalizations l10n)
```

Volí v pořadí načítání, chybu s opakováním, nápovědu pro prázdný seznam nebo řádky zdrojů.

**Účinky, chyby a čas:** Nenačteno a prázdný úspěšný seznam mají odlišné větve. Překreslení prázdna neznamená prokázané odpojení všech přístrojů.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-6601ab1c4e10f54f"></a>

### `_DataSourcesSectionState._buildRow`

Identita `SYMBOL-6601ab1c4e10f54f`.

```dart
Widget _buildRow(AppLocalizations l10n, DataSource src)
```

Sestaví serverový název, stav, případné informativní sdělení, dropdown a akční tlačítka.

**Účinky, chyby a čas:** Připojit nabídne jen při connected přesně false a známé route; null se nepovažuje za odpojení. Co s tím jen při účinné radě. Saving blokuje záměr i Zapnout a zobrazí malý spinner.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-5d3ec25c0a9a0dd0"></a>

### `_DataSourcesSectionState._buildRow.@onTurnOn:1`

Identita `SYMBOL-5d3ec25c0a9a0dd0`.

```dart
()
```

Předá změnu záměru na use stejnému _changeIntent jako dropdown.

**Účinky, chyby a čas:** Změna na use nevyžaduje potvrzovací dialog o nepoužívání.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-db289b7dd890dd0d"></a>

### `_DataSourcesSectionState._buildRow.@labelOf:1`

Identita `SYMBOL-db289b7dd890dd0d`.

```dart
(i)
```

Předá položku záměru do lokalizovaného _intentLabel.

**Účinky, chyby a čas:** Nepřebírá serverový label jako název volby.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-923ae8c4ff8082a1"></a>

### `_DataSourcesSectionState._buildRow.@onChanged:1`

Identita `SYMBOL-923ae8c4ff8082a1`.

```dart
(i)
```

Vyvolá _changeIntent pro tento zdroj a zvolený známý záměr.

**Účinky, chyby a čas:** Blokování a případný dialog řeší tato společná metoda.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-e8fd91796dd5b0e0"></a>

### `_DataSourcesSectionState._buildRow.@onPressed:1`

Identita `SYMBOL-e8fd91796dd5b0e0`.

```dart
()
```

Otevře předem vybranou connectRoute.

**Účinky, chyby a čas:** Callback existuje jen pro prokazatelně odpojený zdroj s rozpoznanou cílovou stránkou.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-9f13d8cd4c1ce4f1"></a>

### `_DataSourcesSectionState._buildRow.@onPressed:2`

Identita `SYMBOL-9f13d8cd4c1ce4f1`.

```dart
()
```

Vyvolá nápovědu _showHint pro tento zdroj.

**Účinky, chyby a čas:** Tlačítko se vykreslí pouze při dostupné radě.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-e28595d61f4d643a"></a>

### `_ReceivingAnywayNotice`

Identita `SYMBOL-e28595d61f4d643a`.

```dart
class _ReceivingAnywayNotice
```

Informativně zobrazuje příjem dat při záměru Nepoužívám nebo pauze a nabízí Zapnout.

**Účinky, chyby a čas:** Nepoužívá barvu alarmu a sama neodpojuje ani znovu nepřipojuje integraci.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-05cea709fec8cecf"></a>

### `_ReceivingAnywayNotice.new`

Identita `SYMBOL-05cea709fec8cecf`.

```dart
const _ReceivingAnywayNotice({
    required this.source,
    required this.enabled,
    required this.onTurnOn,
    required this.agoText,
  })
```

Převezme zdroj, povolení akce, callback Zapnout a formatter stáří.

**Účinky, chyby a čas:** Nespravuje vlastní ukládání; závisí na rodičovském saving.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-ec485e0d03c0b1e8"></a>

### `_ReceivingAnywayNotice._textFor`

Identita `SYMBOL-ec485e0d03c0b1e8`.

```dart
static String? _textFor(AppLocalizations l10n, DataSource s)
```

Podle receivingNotice vrátí lokalizovanou větu pro nepoužívání nebo pauzu; jinak null.

**Účinky, chyby a čas:** Větev pauzy zahrne serverový label; null znamená nic nevykreslit.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-cdc1ed7c8396bbc5"></a>

### `_ReceivingAnywayNotice.build`

Identita `SYMBOL-cdc1ed7c8396bbc5`.

```dart
Widget build(BuildContext context)
```

Pro nenulový text vykreslí informativní panel, případně stáří posledních dat a tlačítko Zapnout.

**Účinky, chyby a čas:** Při chybějícím lastDataAt časový řádek nepřidá. Enabled=false odpojí onPressed; nevymýšlí datum podle since.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-11453984dbd4432e"></a>

### `_IntentDropdown`

Identita `SYMBOL-11453984dbd4432e`.

```dart
class _IntentDropdown
```

Nabízí tři volby záměru; neznámý/nevybraný záměr zobrazuje pomlčkou.

**Účinky, chyby a čas:** Ukládání předává rodiči, sám nezapisuje preferences.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-ba2bee742abdf066"></a>

### `_IntentDropdown.new`

Identita `SYMBOL-ba2bee742abdf066`.

```dart
const _IntentDropdown({
    required this.value,
    required this.enabled,
    required this.labelOf,
    required this.onChanged,
  })
```

Převezme nullable hodnotu, enabled, funkci popisku a callback změny.

**Účinky, chyby a čas:** Nevybírá výchozí use při null.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-11bda4a723f954b0"></a>

### `_IntentDropdown.build`

Identita `SYMBOL-11bda4a723f954b0`.

```dart
Widget build(BuildContext context)
```

Vytvoří dropdown v pořadí use, pause, dontUse a s pomlčkou pro null.

**Účinky, chyby a čas:** Při enabled=false nastaví onChanged=null. Vykreslení položek nepřepojuje zařízení.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.

<a id="symbol-c471ac3e22a8015d"></a>

### `_IntentDropdown.build.@callback:1`

Identita `SYMBOL-c471ac3e22a8015d`.

```dart
(i)
```

Předá rodiči pouze nenulovou vybranou položku.

**Účinky, chyby a čas:** Null z ovladače nepředstavuje změnu a nevyvolá žádné ukládání.

**Návaznosti a ověření:** Úplné statické čtení modulu k 9. říjnu 2026. Model, klient a překladové helpery mají samostatných 71 izolovaných kontrol; tato karta neprohlašuje vykonání Flutter widgetu, dialogu, navigace ani telefonu.


**Aktualizace U4, 11. října 2026:** změny zdroje jsou srovnané s předchozím snímkem. Nové izolované kontroly pokrývají vybrané textové a datumové funkce; starší běhy zůstávají důkazem původní revize. Nejde o nové vykonání celých obrazovek. [Souvislosti U4](../../technika/zmeny-u4.md).
