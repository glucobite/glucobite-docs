# Reference volby nepoužívaných zdrojů

[Reference](../README.md) · [Modulový výklad](../../technika/report-nepouzivane-zdroje.md) · [Uživatelský postup](../../uzivatel/report-a-sdileni.md)

Úplný významový přezkum uvedených souborů proti snímku 20. října 2026. Nové společné dokumentační ověření návazností má 50 izolovaných kontrol vybraných původních těl; neprovádělo telefonní průchod, skutečné přihlášení ani práci s trezorem. Vysvětlení níže rozlišuje vykonané metody od staticky čtených widgetů.

## Modul `mobile/lib/presentation/widgets/export_unused_sources_dialog.dart`

<a id="symbol-7ed9395b324b2d22"></a>
### `UnusedSourceWithData`

**ID:** `SYMBOL-7ed9395b324b2d22` · **Umístění:** `mobile/lib/presentation/widgets/export_unused_sources_dialog.dart:40`

```dart
class UnusedSourceWithData
```

Nese informaci o nepoužívaném zařízení s daty v období reportu.

**Vstupy, výsledek, účinky a meze:** Final key je identita zdroje posílaná zpět serveru, label popisek pro člověka, intent diagnostická volba a daysWithData počet dnů. Objekt obsahuje parser, hodnotovou rovnost a popis. Neověřuje skutečná data, záměr nepoužívání ani serverovou dostupnost zdroje.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nepouzivane-zdroje.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-7ebabddd06c0c5e1"></a>
### `UnusedSourceWithData.new`

**ID:** `SYMBOL-7ebabddd06c0c5e1` · **Umístění:** `mobile/lib/presentation/widgets/export_unused_sources_dialog.dart:44`

```dart
const UnusedSourceWithData({
    required this.key,
    required this.label,
    required this.intent,
    required this.daysWithData,
  })
```

Vytvoří položku pomocného dialogu.

**Vstupy, výsledek, účinky a meze:** Povinné key,label,intent a daysWithData uloží beze změny. Const konstruktor nekontroluje neprázdný klíč ani nezáporné dny; omezení při parsování nejsou invariantu všech konstrukcí.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nepouzivane-zdroje.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-cf8ff6ce4642fe08"></a>
### `UnusedSourceWithData.tryFromJson`

**ID:** `SYMBOL-cf8ff6ce4642fe08` · **Umístění:** `mobile/lib/presentation/widgets/export_unused_sources_dialog.dart:64`

```dart
static UnusedSourceWithData? tryFromJson(Object? raw)
```

Převede jednu serverovou položku na popis zdroje.

**Vstupy, výsledek, účinky a meze:** Nemapový raw nebo chybějící/prázdný trimovaný key → null. Label trimuje, chybějící/prázdný nahradí key; intent default prázdný string. DaysWithData přijímá num, převádí toInt a při null použije 0. Chybné typy v as String?/num? házejí TypeError, metoda nemá catch. Neověřuje intent, záporné počty, duplicitní nebo neznámé zdroje.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nepouzivane-zdroje.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-8783aea9fe5a3ffa"></a>
### `UnusedSourceWithData.==`

**ID:** `SYMBOL-8783aea9fe5a3ffa` · **Umístění:** `mobile/lib/presentation/widgets/export_unused_sources_dialog.dart:81`

```dart
bool operator ==(Object other)
```

Porovná všechny čtyři hodnoty dvou zdrojových položek.

**Vstupy, výsledek, účinky a meze:** True jen pro stejný typ a shodný key,label,intent,daysWithData. Nevnímá pouze identitu zdroje: jiný popisek nebo počet dnů znamená jiný objekt. Bez účinků.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nepouzivane-zdroje.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-621c95ad7dd935f4"></a>
### `UnusedSourceWithData.hashCode`

**ID:** `SYMBOL-621c95ad7dd935f4` · **Umístění:** `mobile/lib/presentation/widgets/export_unused_sources_dialog.dart:89`

```dart
int get hashCode
```

Vytvoří hash odpovídající hodnotové rovnosti.

**Vstupy, výsledek, účinky a meze:** Object.hash nad key,label,intent,daysWithData. Nejde o stabilní datový identifikátor nebo bezpečnostní otisk; používá se pro kolekce v jednom běhu.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nepouzivane-zdroje.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-710c24e93fef052a"></a>
### `UnusedSourceWithData.toString`

**ID:** `SYMBOL-710c24e93fef052a` · **Umístění:** `mobile/lib/presentation/widgets/export_unused_sources_dialog.dart:92`

```dart
String toString()
```

Připraví diagnostický popis položky.

**Vstupy, výsledek, účinky a meze:** Vrací UnusedSourceWithData(key, label, intent, počet d). Nic nelokalizuje a nezapisuje; případné zalogování je na volajícím. Nové kontroly tuto metodu samostatně nevyvolaly.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nepouzivane-zdroje.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-9a94b25d2a9d6f28"></a>
### `ExportUnusedSourcesDecision`

**ID:** `SYMBOL-9a94b25d2a9d6f28` · **Umístění:** `mobile/lib/presentation/widgets/export_unused_sources_dialog.dart:97`

```dart
enum ExportUnusedSourcesDecision
```

Rozlišuje zahrnutí, vynechání a zavření bez rozhodnutí.

**Vstupy, výsledek, účinky a meze:** Include ponechá data zahrnutá, exclude posílá všechny nabídnuté klíče, cancelled má zastavit hlavní požadavek u volajícího. Enum neprovádí blokaci síťové operace sám.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nepouzivane-zdroje.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-25d76e97daa4f62b"></a>
### `parseUnusedSourcesResponse`

**ID:** `SYMBOL-25d76e97daa4f62b` · **Umístění:** `mobile/lib/presentation/widgets/export_unused_sources_dialog.dart:110`

```dart
List<UnusedSourceWithData> parseUnusedSourcesResponse(Object? body)
```

Sestaví seznam dotčených zařízení z pomocné odpovědi.

**Vstupy, výsledek, účinky a meze:** Není-li body Map nebo sources List, vrátí const prázdný seznam. Pro každou položku volá tryFromJson, null vynechá, výsledky obalí List.unmodifiable. Pořadí i duplicity zachová. Chybné typy uvnitř položek mohou vyhodit výjimku; navzdory obecnému komentáři funkce sama nezaručuje bezvýjimečnost. Zachycení provádí až fetch wrapper.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nepouzivane-zdroje.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-0f4986268cab8f0c"></a>
### `shouldAskAboutUnusedSources`

**ID:** `SYMBOL-0f4986268cab8f0c` · **Umístění:** `mobile/lib/presentation/widgets/export_unused_sources_dialog.dart:126`

```dart
bool shouldAskAboutUnusedSources(List<UnusedSourceWithData> sources)
```

Rozhodne, zda nabídnout výběr zahrnutí.

**Vstupy, výsledek, účinky a meze:** Vrací pouze sources.isNotEmpty. Nekontroluje klíče, intent ani daysWithData, takže položka s nulovým nebo záporným počtem rovněž způsobí otázku. Získaný seznam je předpokládaně výsledkem serverového pomocného dotazu.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nepouzivane-zdroje.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-7e13de4d161d7af0"></a>
### `buildGenerateBodyForDecision`

**ID:** `SYMBOL-7e13de4d161d7af0` · **Umístění:** `mobile/lib/presentation/widgets/export_unused_sources_dialog.dart:131`

```dart
Map<String, dynamic> buildGenerateBodyForDecision(
  ExportUnusedSourcesDecision decision,
  List<UnusedSourceWithData> sources, {
  required bool acknowledged,
  String? clientVersion,
})
```

Složí tělo žádosti o veřejný reportový odkaz.

**Vstupy, výsledek, účinky a meze:** Vždy vloží bool sharing_acknowledged z povinného parametru, včetně false. Trimovanou neprázdnou clientVersion přidá jako sharing_ack_client. Pouze exclude s neprázdným seznamem přidá exclude_sources se všemi key v původním pořadí; nededuplikuje. Include, cancelled a exclude nad prázdným seznamem vracejí jen základní tělo. Helper neověřuje, zda člověk viděl dialog, ani sám neblokuje cancelled; odpovídá za to ExportPage.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nepouzivane-zdroje.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-1cb0c8f5e6e10451"></a>
### `fetchUnusedSourcesWithDataFailOpen`

**ID:** `SYMBOL-1cb0c8f5e6e10451` · **Umístění:** `mobile/lib/presentation/widgets/export_unused_sources_dialog.dart:184`

```dart
Future<List<UnusedSourceWithData>> fetchUnusedSourcesWithDataFailOpen(
  Dio dio, {
  required int days,
  Duration timeout = kExportUnusedSourcesTimeout,
})
```

Načte doplňkovou nabídku zdrojů bez blokování reportu při chybě.

**Vstupy, výsledek, účinky a meze:** GET /api/v1/export/unused-sources-with-data s days, Options.receiveTimeout a Future.timeout; oba limity jsou defaultně 6 s a lze je vložit. Parse odpovědi proběhne uvnitř try. Jakákoli zachycená chyba včetně jediné špatně typované položky vrátí celý prázdný seznam a debug stopu; platné položky před chybou se nevracejí. Podkladový požadavek nemá explicitní cancel. Zkouška vykonala skutečný zkrácený 1ms timeout nad RAM Future, nikoli šestisekundové síťové čekání.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nepouzivane-zdroje.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-03b3ebbff99a4885"></a>
### `showExportUnusedSourcesDialog`

**ID:** `SYMBOL-03b3ebbff99a4885` · **Umístění:** `mobile/lib/presentation/widgets/export_unused_sources_dialog.dart:216`

```dart
Future<ExportUnusedSourcesDecision> showExportUnusedSourcesDialog(
  BuildContext context,
  List<UnusedSourceWithData> sources,
)
```

Otevře nepřeskočitelnou otázku s výslovným výsledkem zrušení.

**Vstupy, výsledek, účinky a meze:** ShowDialog s barrierDismissible false zamezí zavření klepnutím mimo; návrat null mapuje na cancelled. Nevyžaduje neprázdný seznam samo. Builder vytváří ExportUnusedSourcesDialog. V RAM testu se ověřil převod návratové hodnoty, ne render, tlačítko Zpět nebo systémové gesto.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nepouzivane-zdroje.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="ui-2b981d19a9b4986d"></a>
**Otevření dialogu `UI-2b981d19a9b4986d`** (`showDialog<ExportUnusedSourcesDecision>`, `export_unused_sources_dialog.dart:225`, vlastník `showExportUnusedSourcesDialog`): Dialog nepoužívaných zdrojů s daty před exportem (`showDialog<ExportUnusedSourcesDecision>`, `barrierDismissible: false`). Volby zahrnout (`include`) nebo vynechat (`exclude`). Tlačítko Zpět dialog zavře bez volby; helper pak vrátí `cancelled` a volající export nespustí, `null` nikdy nevrací.

<a id="symbol-a4bbf24b8ff05896"></a>
### `showExportUnusedSourcesDialog.@builder:1`

**ID:** `SYMBOL-a4bbf24b8ff05896` · **Umístění:** `mobile/lib/presentation/widgets/export_unused_sources_dialog.dart:228`

```dart
(_)
```

Dodá obsah dialogu pro předaný seznam.

**Vstupy, výsledek, účinky a meze:** Ignoruje context a vrátí ExportUnusedSourcesDialog(sources:sources). Seznam nekopíruje ani nefiltruje. Builder nebyl vyvolán testovou náhradou showDialog.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nepouzivane-zdroje.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-6b3112ef8ad1fecc"></a>
### `ExportUnusedSourcesDialog`

**ID:** `SYMBOL-6b3112ef8ad1fecc` · **Umístění:** `mobile/lib/presentation/widgets/export_unused_sources_dialog.dart:233`

```dart
class ExportUnusedSourcesDialog
```

Zobrazuje společnou volbu pro všechna dotčená zařízení.

**Vstupy, výsledek, účinky a meze:** StatelessWidget vlastní referenci na sources a tři stabilní Key pro dialog/include/exclude. Nemá zaškrtávání jednotlivých zdrojů ani úpravu trvalého nastavení. Veškeré uživatelské texty získává z lokalizace, server dodává popisky zdrojů.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nepouzivane-zdroje.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-1482bb8ff7b5e18d"></a>
### `ExportUnusedSourcesDialog.new`

**ID:** `SYMBOL-1482bb8ff7b5e18d` · **Umístění:** `mobile/lib/presentation/widgets/export_unused_sources_dialog.dart:235`

```dart
const ExportUnusedSourcesDialog({super.key, required this.sources})
```

Přijme seznam zdrojů a volitelný klíč widgetu.

**Vstupy, výsledek, účinky a meze:** Const konstruktor uloží required sources beze změny. Prázdný seznam nebo opakované zdroje neodmítá; rozhodnutí dialog vůbec otevřít patří volajícímu.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nepouzivane-zdroje.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-55574877419ffdf3"></a>
### `ExportUnusedSourcesDialog.build`

**ID:** `SYMBOL-55574877419ffdf3` · **Umístění:** `mobile/lib/presentation/widgets/export_unused_sources_dialog.dart:243`

```dart
Widget build(BuildContext context)
```

Sestaví seznam zařízení, vysvětlení a dvě volby.

**Vstupy, výsledek, účinky a meze:** AlertDialog má lokalizovaný nadpis, body, položky label/daysWithData, upozornění na viditelnost vynechání a nápovědu k trvalému nastavení. Obsah se posouvá, každá položka má ikonu a Expanded text. Tlumené texty používají onSurfaceVariant tématu. TextButton vynechá všechny zdroje, FilledButton je zahrne. Build nic neukládá a nevolá API; render a zvětšené písmo čekají na samostatný průchod.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nepouzivane-zdroje.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-7959a64fb7c94fd9"></a>
### `ExportUnusedSourcesDialog.build.@onPressed:1`

**ID:** `SYMBOL-7959a64fb7c94fd9` · **Umístění:** `mobile/lib/presentation/widgets/export_unused_sources_dialog.dart:297`

```dart
()
```

Vrátí volbu vynechání všech nabídnutých zdrojů.

**Vstupy, výsledek, účinky a meze:** Navigator.pop(context,exclude) uzavře dialog. Vlastní seznam exclude_sources skládá až builder požadavku; nejde o odpojení integrace.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nepouzivane-zdroje.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-185652117b32b40e"></a>
### `ExportUnusedSourcesDialog.build.@onPressed:2`

**ID:** `SYMBOL-185652117b32b40e` · **Umístění:** `mobile/lib/presentation/widgets/export_unused_sources_dialog.dart:303`

```dart
()
```

Vrátí volbu zahrnutí dat.

**Vstupy, výsledek, účinky a meze:** Navigator.pop(context,include) uzavře dialog. Nemění trvalý intent dont_use/pause ani historii; nový report se může ptát znovu.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nepouzivane-zdroje.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

[Souvislosti výstupu a rozhodovací karty](../../medicina/export-stavy-a-volby.md) propojují skutečné UI,přípravu a význam výsledku;nový telefonní průchod zde nebyl proveden.
