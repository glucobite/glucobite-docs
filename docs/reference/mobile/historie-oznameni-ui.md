# Reference uživatelského rozhraní historie oznámení

Vlastník oblasti: mobilní historie upozornění. Přezkoumáno proti celým dvěma zdrojům a všem 29 individuálním významům 24.10.2026; source-only, bez nového aplikačního vykonání.

[Načítání, mazání a navigace](../../technika/historie-oznameni-ui.md) · [Ukládání a živé klepnutí](historie-a-klepnuti.md)

Obě aktuální implementace jsou přečteny celé: stránka 242 řádků a detail 219 řádků. Tato reference doplňuje všech 29 chybějících definic: 3 třídy, 2 konstruktory, 10 metod, 4 funkce včetně vnořené funkce a 10 callbacků se stálými rolemi. V tomto scope nejsou vlastní gettery ani enumy. Původní ID zůstávají přesně zachovaná; starých vlastních významových karet a shodných aliasů je 0.

Ke 24. říjnu 2026 jde o source-only čtení. Nově se neprovedl Flutter widget, aplikace, prefs, DB, nativní notifikace, účet ani síť. Existující důkazy ukládání a tap zůstávají u svých původních karet.

## Zachované autority

| Závislost | Původní karta |
|---|---|
| `NotificationCenter.tapTargetFor` | [Původní význam](prihlaseni-navaznosti.md#symbol-cd64037dd2b3b21c) |
| `NotificationCenter.record` | [Původní význam](historie-a-klepnuti.md#symbol-46fdd28872f11bc3) |
| `NotificationCenter.load` | [Původní význam](historie-a-klepnuti.md#symbol-438fe9f1c85c614c) |
| `NotificationCenter.clear` | [Původní význam](historie-a-klepnuti.md#symbol-91115021dd94bc8e) |
| `NotificationCenter.consumePendingTap` | [Původní význam](historie-a-klepnuti.md#symbol-0de668cfd1d56981) |
| `NotificationCenter.labelForType` | [Původní význam](historie-a-klepnuti.md#symbol-90253a72eb6b83b2) |
| `NotifHistoryEntry.fromJson` | [Původní význam](historie-a-klepnuti.md#symbol-5a2f358221ddc3e8) |

<a id="symbol-1ae28f741c071ccf"></a>
### `NotificationHistoryPage`

**ID:** `SYMBOL-1ae28f741c071ccf` · **Druh:** class · **Deklarace:** `mobile/lib/presentation/pages/notifications/notification_history_page.dart:21`

```dart
class NotificationHistoryPage extends StatefulWidget
```

Představuje samostatnou stránku místní historie oznámení s otevřením uloženého textu a potvrzeným vymazáním archivu.

**Vstupy:** Widget key; obsah načítá až soukromý State přes NotificationCenter.load, bez parametru uživatele nebo serverového filtru.

**Výstup:** StatefulWidget pro routu /notification-history.

**Postup:** createState předá práci _NotificationHistoryPageState; stránka sama nepřijímá živé streamy ani seznam z routeru.

**Vedlejší účinky:** Při připojení její State zahájí čtení místních SharedPreferences; obrazovka může přes potvrzení požádat o clear.

**Chyby a meze:** Existence stránky není doklad doručení oznámení. Nenabízí explicitní chybový stav nebo výběr účtu.

**Volající a návaznosti:** AppRouter vytváří const NotificationHistoryPage pro pojmenovanou routu notification-history; detailní dialog na ni umí pushnout.

**Čas a souběh:** Nový State začíná s null; bez vlastní lifecycle reakce, periodického obnovování či odběru změn.

<a id="symbol-862d8f45696dbaf2"></a>
### `NotificationHistoryPage.new`

**ID:** `SYMBOL-862d8f45696dbaf2` · **Druh:** constructor · **Deklarace:** `mobile/lib/presentation/pages/notifications/notification_history_page.dart:22`

```dart
const NotificationHistoryPage({super.key})
```

Vytvoří konfiguračně prázdnou stránku historie.

**Vstupy:** Volitelný super.key; žádný archiv, ID oznámení ani identita účtu.

**Výstup:** const NotificationHistoryPage.

**Postup:** Pouze předá key StatefulWidget; načtení není součástí konstruktoru.

**Vedlejší účinky:** Vytvoření widgetu bez I/O.

**Chyby a meze:** Neověřuje dostupnost prefs, routeru nebo lokalizací; ty se uplatní později.

**Volající a návaznosti:** AppRouter.builder u /notification-history.

**Čas a souběh:** Více vytvořených instancí není sdílená cache historie; data náleží jejich State.

<a id="symbol-83b28391bc1870c4"></a>
### `NotificationHistoryPage.createState`

**ID:** `SYMBOL-83b28391bc1870c4` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notification_history_page.dart:24`

```dart
State<NotificationHistoryPage> createState()
```

Přidělí stránce soukromý stav načítání a seznamu.

**Vstupy:** Framework volá nad instancí stránky bez dalších argumentů.

**Výstup:** Nový _NotificationHistoryPageState jako State\<NotificationHistoryPage>.

**Postup:** Výraz vytvoří State; field _entries zůstane null až do dokončení _load.

**Vedlejší účinky:** Alokace stavu, nikoli okamžité čtení úložiště.

**Chyby a meze:** Neobnovuje dřívější scroll, seznam ani pending tap.

**Volající a návaznosti:** Flutter při připojení NotificationHistoryPage.

**Čas a souběh:** Každý State má vlastní nullable seznam; inicializaci spustí initState.

<a id="symbol-8399d513f2ae4af2"></a>
### `_NotificationHistoryPageState`

**ID:** `SYMBOL-8399d513f2ae4af2` · **Druh:** class · **Deklarace:** `mobile/lib/presentation/pages/notifications/notification_history_page.dart:29`

```dart
class _NotificationHistoryPageState extends State<NotificationHistoryPage>
```

Řídí tři vizuální stavy místního archivu a interakce načíst, vymazat, otevřít detail.

**Vstupy:** Nullable _entries; kontext lokalizací; NotificationCenter jako zdroj dat.

**Výstup:** Scaffold, spinner, prázdná zpráva nebo seznam s hlavičkou.

**Postup:** initState spustí _load; _load uloží výsledek po mounted guardu; clear po true potvrzení znovu načte; řádek otevírá pouze textový detail.

**Vedlejší účinky:** Čte místní archiv a umožňuje jeho clear; žádná změna alarmových nastavení nebo systémových dlaždic v tomto těle.

**Chyby a meze:** Není error/busy flag, stream, dispose ani vlastní ochrana pořadí souběžných čtení. [] z load může znamenat i zachycenou chybu.

**Volající a návaznosti:** NotificationHistoryPage.createState; detail používá sdílené mapování ikon, barev a času.

**Čas a souběh:** Seznam se mění při prvním load, pull refresh neprázdného seznamu a po clear. Nový záznam sám State neaktualizuje.

<a id="symbol-22a4713564217ece"></a>
### `_NotificationHistoryPageState.initState`

**ID:** `SYMBOL-22a4713564217ece` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notification_history_page.dart:32`

```dart
void initState()
```

Zahájí první načtení archivu při připojení stránky.

**Vstupy:** Počáteční State s _entries == null.

**Výstup:** void; po návratu může běžet Future _load.

**Postup:** Nejdřív super.initState(), potom _load() bez await.

**Vedlejší účinky:** Spustí asynchronní čtení přes NotificationCenter.load; první build může kreslit spinner.

**Chyby a meze:** Není vlastní catch; load má svoji catch-all cestu do prázdného seznamu, jiná neočekávaná chyba _load se zde nezpracuje.

**Volající a návaznosti:** Flutter lifecycle; volá _load.

**Čas a souběh:** Nečeká na Future a nezajišťuje pozdější obnovu při návratu aplikace do popředí.

<a id="symbol-cf1a2e6739ee83e6"></a>
### `_NotificationHistoryPageState._load`

**ID:** `SYMBOL-cf1a2e6739ee83e6` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notification_history_page.dart:38`

```dart
Future<void> _load()
```

Nahradí lokální snapshot seznamu výsledkem NotificationCenter.load.

**Vstupy:** Bez parametrů; čte procesně sdílený archiv prostřednictvím služby.

**Výstup:** Future\<void>; při mounted State nastaví _entries, po odpojení nic nepřekreslí.

**Postup:** Await load, test mounted, pak synchronní setState s novým listem; žádné vlastní třídění nebo omezení počtu.

**Vedlejší účinky:** I/O v load a případné překreslení stránky. Aktuální služba reloaduje prefs a zachovává uložené pořadí.

**Chyby a meze:** Load zachytává chyby a vrací []; stránka je nerozliší od prázdného archivu. Metoda nevytváří vlastní error stav ani catch.

**Volající a návaznosti:** initState, RefreshIndicator.onRefresh a _confirmClear po clear.

**Čas a souběh:** Mounted se ověřuje až po await. Více volání může doběhnout mimo pořadí; není request ID, zámek ani odhlášení/uživatelský filtr.

<a id="symbol-1aa0529aaa086c6d"></a>
### `_NotificationHistoryPageState._load.@setState:1`

**ID:** `SYMBOL-1aa0529aaa086c6d` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notification_history_page.dart:41`

```dart
()
```

Při úspěšném návratu load přiřadí přečtený seznam do zobrazovaného stavu.

**Stálá role callbacku:** `notification-history.load.commit-snapshot`

**Vstupy:** Zachycená proměnná list a State; parametr nemá.

**Výstup:** Výsledek přiřazení se pro setState nepoužije.

**Postup:** Provede pouze _entries = list; žádná kopie, deduplikace ani sort.

**Vedlejší účinky:** Mění field a umožní Flutter naplánovat build.

**Chyby a meze:** Vnější _load před voláním kontroluje mounted; callback už nemá vlastní guard.

**Volající a návaznosti:** _NotificationHistoryPageState._load přes setState.

**Čas a souběh:** Synchronní callback po asynchronním čtení; nemá ochranu proti staršímu, později dokončenému čtení.

<a id="symbol-4a552717231f0a43"></a>
### `_NotificationHistoryPageState._confirmClear`

**ID:** `SYMBOL-4a552717231f0a43` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notification_history_page.dart:44`

```dart
Future<void> _confirmClear()
```

Vyžádá potvrzení vymazání místní historie a po kladné odpovědi znovu načte její stav.

**Vstupy:** State.context s AppLocalizations a navigátorem; bool? výsledek dialogu.

**Výstup:** Future\<void>; false/null skončí bez clear, true vyčká clear a _load.

**Postup:** Získá l10n!, await showDialog\<bool>; jen ok == true pokračuje await NotificationCenter.clear() a await _load().

**Vedlejší účinky:** Otevře modal; po potvrzení může odstranit jen klíč archivu, následně čte prefs. Nevolá zrušení systémových notifikací ani změnu alarmů.

**Chyby a meze:** Chybějící lokalizace/navigátor nebo výjimka UI se zde nechytá. Clear interně chyby potlačuje a nevrací potvrzení trvalého odstranění.

**Volající a návaznosti:** Delete IconButton v build; callbacky dialogu vracejí false nebo true.

**Čas a souběh:** Bez busy flagu a bez mounted kontroly po odpovědi před clear. _load vlastní mounted guard má. Souběžný writer může archiv znovu naplnit.

<a id="ui-42341c078f9bb0f7"></a>
**Otevření dialogu `UI-42341c078f9bb0f7`** (`showDialog<bool>`, `notification_history_page.dart:46`, vlastník `_NotificationHistoryPageState._confirmClear`): Potvrzení smazání historie oznámení (`showDialog<bool>`). „Zrušit“ vrátí `false`, potvrzení `true`; jen `true` zavolá `NotificationCenter.clear()` a seznam znovu načte.

<a id="symbol-907b76c7a333d510"></a>
### `_NotificationHistoryPageState._confirmClear.@builder:1`

**ID:** `SYMBOL-907b76c7a333d510` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notification_history_page.dart:48`

```dart
(ctx)
```

Sestaví potvrzovací AlertDialog pro vymazání archivu.

**Stálá role callbacku:** `notification-history.clear.confirmation-dialog`

**Vstupy:** Dialogový ctx; zachycené l10n z okolního State.

**Výstup:** AlertDialog se dvěma tlačítky a vysvětlením rozsahu mazání.

**Postup:** Použije notifHistoryClearTitle/Body, cancel a notifHistoryClearConfirm; destruktivní text má barvu tématu `context.gb.bad`.

**Vedlejší účinky:** Pouze vytvoření stromu; mazání spouští až vnější metoda po bool výsledku.

**Chyby a meze:** Builder neověřuje trvalé smazání. Lokalizace je získána před showDialog a není načtena samostatně z ctx.

**Volající a návaznosti:** _confirmClear předává showDialog\<bool>.

**Čas a souběh:** Může být přestavěn frameworkem; nemá svůj asynchronní proces nebo účetní identitu.

<a id="symbol-0697482419cac538"></a>
### `_NotificationHistoryPageState._confirmClear.@builder:1.@onPressed:1`

**ID:** `SYMBOL-0697482419cac538` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notification_history_page.dart:60`

```dart
()
```

Zavře potvrzení tlačítkem Zrušit s negativním výsledkem.

**Stálá role callbacku:** `notification-history.clear.cancel`

**Vstupy:** Zachycený ctx dialogu.

**Výstup:** void; showDialog Future dostane false.

**Postup:** Navigator.pop(ctx, false).

**Vedlejší účinky:** Odstraní horní dialogovou routu.

**Chyby a meze:** Není vlastní catch; očekává stále platný navigátor dialogu. Nevolá clear.

**Volající a návaznosti:** První TextButton v potvrzovacím AlertDialog.

**Čas a souběh:** Synchronní obsluha stisku; vnější _confirmClear po false končí.

<a id="symbol-48832737686e3c90"></a>
### `_NotificationHistoryPageState._confirmClear.@builder:1.@onPressed:2`

**ID:** `SYMBOL-48832737686e3c90` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notification_history_page.dart:64`

```dart
()
```

Potvrdí žádost o vymazání vrácením true do čekajícího calleru.

**Stálá role callbacku:** `notification-history.clear.confirm`

**Vstupy:** Zachycený ctx dialogu.

**Výstup:** void; showDialog Future dostane true.

**Postup:** Navigator.pop(ctx, true); samotné clear je až ve vnější metodě.

**Vedlejší účinky:** Zavře modal a umožní pokračování _confirmClear.

**Chyby a meze:** Vrácené true není potvrzení úspěchu prefs.remove. Bez vlastního catch navigační chyby.

**Volající a návaznosti:** Druhý TextButton s notifHistoryClearConfirm.

**Čas a souběh:** Synchronní stisk, poté vnější await pokračuje clear a reloadem.

<a id="symbol-353f383be4743028"></a>
### `_NotificationHistoryPageState.build`

**ID:** `SYMBOL-353f383be4743028` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notification_history_page.dart:78`

```dart
Widget build(BuildContext context)
```

Vykreslí načítání, prázdnou historii nebo obnovitelný seznam podle snapshotu _entries.

**Vstupy:** BuildContext, lokalizace l10n!, nullable _entries.

**Výstup:** Scaffold s AppBar a podmíněným tělem.

**Postup:** Null vykreslí spinner; [] _empty; jinak RefreshIndicator s ListView.separated, itemCount délka+1. Delete ikona existuje jen pro neprázdný načtený seznam.

**Vedlejší účinky:** Vytváří UI a připojuje _load/_confirmClear jako tear-off callbacky; čtení ani mazání v buildu nespouští.

**Chyby a meze:** Prázdný stav nemá RefreshIndicator, takže zde není pull refresh. Error/empty nejsou oddělené. Dostupnost gesta u krátkého seznamu se nativně neověřovala.

**Volající a návaznosti:** Flutter build; používá _header, _row, _empty a anonymní item/separator builder.

**Čas a souběh:** Entries je lokální snapshot konkrétního buildu. Nesleduje hodiny, změny prefs ani záznamy přibývající v pozadí.

<a id="symbol-d70ce3a1376094a1"></a>
### `_NotificationHistoryPageState.build.@separatorBuilder:1`

**ID:** `SYMBOL-d70ce3a1376094a1` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notification_history_page.dart:111`

```dart
(_, i)
```

Vynechá čáru mezi hlavičkou a prvním záznamem a oddělí ostatní záznamy.

**Stálá role callbacku:** `notification-history.list.separator`

**Vstupy:** Nepoužitý BuildContext a index mezery i z ListView.separated.

**Výstup:** Pro i == 0 SizedBox.shrink, jinak `Divider(height: 1, color: context.gb.border)`.

**Postup:** Jediné větvení podle nulového indexu; nejde o filtrování položek.

**Vedlejší účinky:** Pouze sestavení oddělovače.

**Chyby a meze:** Sám nehlídá index, protože ho dodává ListView; nemění počet záznamů.

**Volající a návaznosti:** ListView.separated v build.

**Čas a souběh:** Synchronní render callback; nemá vztah k času oznámení ani k řazení dat.

<a id="symbol-2ca37d5fe3916822"></a>
### `_NotificationHistoryPageState.build.@itemBuilder:1`

**ID:** `SYMBOL-2ca37d5fe3916822` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notification_history_page.dart:114`

```dart
(context, i)
```

Rozliší přidanou hlavičku od řádků uložené historie.

**Stálá role callbacku:** `notification-history.list.item-or-header`

**Vstupy:** BuildContext a i; zachycené l10n a neprázdný entries snapshot.

**Výstup:** Widget hlavičky pro i == 0, jinak widget _row(entries[i-1]).

**Postup:** Index 0 je navíc nad daty; ostatní indexy posune o jedna. Hlavička dostane skutečný počet entries.

**Vedlejší účinky:** Vytváří row, nepřerovnává archiv ani nenačítá další stránku.

**Chyby a meze:** Správný rozsah závisí na itemCount entries.length+1 v témže buildu; vlastní kontrola rozsahu není.

**Volající a návaznosti:** ListView.separated v build.

**Čas a souběh:** Synchronně pracuje se zachyceným seznamem; žádné další časové/uživatelské filtrování.

<a id="symbol-ef56e7d5278a77da"></a>
### `_NotificationHistoryPageState._header`

**ID:** `SYMBOL-ef56e7d5278a77da` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notification_history_page.dart:123`

```dart
Widget _header(AppLocalizations l10n, int count)
```

Zobrazí lokalizovaný počet právě načtených záznamů nad seznamem.

**Vstupy:** AppLocalizations a int count předané item builderem.

**Výstup:** Padding s Text(l10n.notifHistoryHeader(count)).

**Postup:** Použije spodní odsazení 10 a menší text `gb.text3`; český text zve ke klepnutí pro celý text.

**Vedlejší účinky:** Pouze sestavení textového widgetu.

**Chyby a meze:** Počet neověřuje; nejde o počet skutečně doručených nebo nepřečtených oznámení.

**Volající a návaznosti:** build.@itemBuilder pro i == 0.

**Čas a souběh:** Počet je snapshot délky listu; žádné živé sčítání nebo serverový total.

<a id="symbol-78d584391637e04c"></a>
### `_NotificationHistoryPageState._row`

**ID:** `SYMBOL-78d584391637e04c` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notification_history_page.dart:133`

```dart
Widget _row(NotifHistoryEntry e)
```

Vytvoří náhled jednoho archivního oznámení s otevřením jeho textového detailu.

**Vstupy:** NotifHistoryEntry e se stored type/title/body/firedAt.

**Výstup:** InkWell s ikonou, typovým štítkem, časem, titulkem a případným náhledem těla.

**Postup:** Barva a ikona podle type; labelForType dodá pevný štítek. Titulek nejvýše 2 řádky, neprázdné body po náhradě newline mezerou 1 řádek, obojí ellipsis.

**Vedlejší účinky:** Zachytí e pro onTap, které otevře NotificationDetailDialog se showHistoryLink:false. Nečte payload pro cílení a neoznačí záznam jako přečtený.

**Chyby a meze:** Náhled může být kratší než uložený text. Neznámý type použije fallback pomocných funkcí; nejsou zde klinické prahy ani dekódování HTML/Markdown.

**Volající a návaznosti:** build.@itemBuilder; sdílí helpery s NotificationDetailDialog.build.

**Čas a souběh:** Čas je komponentový formát firedAt bez roku a převodu zóny; řádek neobnovuje data při otevřeném detailu.

<a id="symbol-a859cd33f6abd874"></a>
### `_NotificationHistoryPageState._row.@onTap:1`

**ID:** `SYMBOL-a859cd33f6abd874` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notification_history_page.dart:136`

```dart
()
```

Otevře text konkrétního archivního řádku bez opakovaného odkazu na stejnou historii.

**Stálá role callbacku:** `notification-history.row.open-text-detail`

**Vstupy:** Zachycené State.context a e.

**Výstup:** Future\<void> vrácená NotificationDetailDialog.show; gesture infrastruktura na ni nečeká jako na dokončení akce.

**Postup:** Volá show(context, e, showHistoryLink:false).

**Vedlejší účinky:** Může přidat dialog na root navigator.

**Chyby a meze:** Nevolá NotificationCenter.tapTargetFor ani consumePendingTap; ani pizza/dose payload v tomto řádku nevede na zápis dávky. Bez vlastního catch nebo busy guardu.

**Volající a návaznosti:** InkWell.onTap v _row.

**Čas a souběh:** Použije e z existujícího snapshotu; show před otevřením ověří context.mounted. Více rychlých stisků není zde blokováno.

<a id="symbol-961ce2a998a1d3e2"></a>
### `_NotificationHistoryPageState._empty`

**ID:** `SYMBOL-961ce2a998a1d3e2` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notification_history_page.dart:214`

```dart
Widget _empty(AppLocalizations l10n)
```

Vykreslí informační prázdný stav archivu.

**Vstupy:** Lokalizace l10n.

**Výstup:** Vycentrovaná ikona notifications_none a texty notifHistoryEmptyTitle/Body.

**Postup:** Column mainAxisSize.min uvnitř Center a horizontálního Padding 40; texty zarovnané na střed.

**Vedlejší účinky:** Pouze vykreslení; neplánuje notifikace a neotevírá nastavení.

**Chyby a meze:** Stejný stav se ukáže pro skutečně prázdná data i pro load, který zachytil chybu a vrátil []. Text o budoucím upozornění není záruka doručení nebo archivace.

**Volající a návaznosti:** build pro entries.isEmpty.

**Čas a souběh:** Nemá refresh gesto, timer ani automatický odběr; bez nového load zde může zůstat i po pozdějším zápisu do prefs.

<a id="symbol-00cad392639b5789"></a>
### `notificationIconForType`

**ID:** `SYMBOL-00cad392639b5789` · **Druh:** function · **Deklarace:** `mobile/lib/presentation/widgets/notification_detail_dialog.dart:17`

```dart
IconData notificationIconForType(String type)
```

Přiřadí známému řetězci typu symbol pro archiv a detail.

**Vstupy:** String type, bez hodnot glykémie a bez payloadu.

**Výstup:** IconData; neznámý typ dostane Icons.notifications_outlined.

**Postup:** Switch obsahuje 19 explicitních typů: čtyři low/rescue trending_down, dva high trending_up, signal_lost sensors_off; další větve rozlišují noční vzorec, tip, jídlo, nemoc, inzulin, jehlu, tlak, termín, zásobu a pizzu.

**Vedlejší účinky:** Čistá výběrová funkce; nic nezapisuje ani neposílá.

**Chyby a meze:** Shoda je přesná a case-sensitive. Ikona není klinické vyhodnocení; sensor_expiry nebo rescue_sync nemají vlastní větev.

**Volající a návaznosti:** _NotificationHistoryPageState._row a NotificationDetailDialog.build.

**Čas a souběh:** Deterministický výsledek jen z type, nezávislý na stáří záznamu nebo aktuálním pacientovi.

<a id="symbol-01ecc12106b2ad57"></a>
### `notificationColorForType`

**ID:** `SYMBOL-01ecc12106b2ad57` · **Druh:** function · **Deklarace:** `mobile/lib/presentation/widgets/notification_detail_dialog.dart:57`

```dart
Color notificationColorForType(String type, {GbColors barvy = GbColors.dark})
```

Přiřadí vizuální token konkrétním typům oznámení.

**Vstupy:** String type a paleta `barvy` (`GbColors`, výchozí `GbColors.dark`; archiv i detail předávají `context.gb`); funkce nemá vstup glykémie ani závažnostní číslo.

**Výstup:** Color z palety `barvy`: `gluLow`, `warn`, `text2` nebo `copper.accent`.

**Postup:** Čtyři low/rescue typy mají gluLow; high dva plus proactive_hypo_window a sick_day_alerts warn; cgm_signal_lost text2; vše ostatní accent.

**Vedlejší účinky:** Čistý výběr barvy.

**Chyby a meze:** Devět explicitních řetězců. post_meal_low i night_hypo_pattern_alert padají do accent; nesmí se z barvy odvozovat aktuální zdravotní stav nebo mez glykémie.

**Volající a návaznosti:** _row i NotificationDetailDialog.build pro ikonu a štítek.

**Čas a souběh:** Nesleduje čas, CGM, nastavení ani změny archivu; výsledek určí pouze typ.

<a id="symbol-f3a107b35090944b"></a>
### `formatNotificationTime`

**ID:** `SYMBOL-f3a107b35090944b` · **Druh:** function · **Deklarace:** `mobile/lib/presentation/widgets/notification_detail_dialog.dart:77`

```dart
String formatNotificationTime(DateTime dt)
```

Převede předaný DateTime na krátký časový údaj archivu.

**Vstupy:** DateTime dt tak, jak ho předal caller.

**Výstup:** String ve tvaru DD.MM. HH:mm, například 01.08. 14:35.

**Postup:** Lokální funkce two doplní den, měsíc, hodinu a minutu nulou na šířku nejméně 2; spojí je tečkami, mezerou a dvojtečkou.

**Vedlejší účinky:** Žádné I/O a žádná inicializace intl.

**Chyby a meze:** Nevypisuje rok, sekundy ani zónu; nevolá toLocal/toUtc a nezohlední locale. UTC vstup ukáže UTC komponenty, nikoli automaticky místní čas.

**Volající a návaznosti:** _row a NotificationDetailDialog.build; běžné načtení NotifHistoryEntry.fromJson vytváří DateTime bez isUtc, tedy místní komponenty.

**Čas a souběh:** Nedopočítává relativní stáří, dnes/včera ani změnu zóny po načtení objektu.

<a id="symbol-71c20ad8fe525239"></a>
### `formatNotificationTime.two`

**ID:** `SYMBOL-71c20ad8fe525239` · **Druh:** function · **Deklarace:** `mobile/lib/presentation/widgets/notification_detail_dialog.dart:78`

```dart
String two(int v)
```

Doplní desetinné číslo nulou zleva na minimální šířku 2.

**Vstupy:** int v z day/month/hour/minute.

**Výstup:** v.toString().padLeft(2, string nula).

**Postup:** Nejdřív převod na řetězec, potom padLeft; delší řetězce nezkracuje.

**Vedlejší účinky:** Čistá lokální řetězcová operace.

**Chyby a meze:** Není obecný validátor kalendáře nebo rozsahu; záporná nebo víceciferná čísla sama neopravuje.

**Volající a návaznosti:** Pouze formatNotificationTime pro jeho čtyři DateTime komponenty.

**Čas a souběh:** Synchronní vnořená funkce bez hodin, locale a zóny.

<a id="symbol-4d235ddea13eebc3"></a>
### `NotificationDetailDialog`

**ID:** `SYMBOL-4d235ddea13eebc3` · **Druh:** class · **Deklarace:** `mobile/lib/presentation/widgets/notification_detail_dialog.dart:82`

```dart
class NotificationDetailDialog extends StatelessWidget
```

Zobrazuje uložený titulek a posuvný vybíratelný text oznámení.

**Vstupy:** Povinný NotifHistoryEntry a showHistoryLink default true.

**Výstup:** StatelessWidget dialogu; statická show je obálka pro root modal.

**Postup:** Sdílí typový štítek, ikonu, barvu a čas s archivem; body vloží do SelectableText/SingleChildScrollView a nabídne zavření i volitelný přechod do historie.

**Vedlejší účinky:** Klikací akce mění navigaci; widget sám nečte prefs, neparsuje payload a neprovádí klinickou akci.

**Chyby a meze:** Zobrazuje celý dodaný stored text bez vlastního maxLines, ale record mohl už dříve oříznout title/body na 1000 UTF-16 jednotek plus ellipsis.

**Volající a návaznosti:** Statická show z historie a z MainScaffold fallbacku neadresovaného pending tap.

**Čas a souběh:** Entry je snapshot; otevřený dialog se neaktualizuje změnou archivu ani neoznačuje read/delivery ACK.

<a id="symbol-bff130b824a17b27"></a>
### `NotificationDetailDialog.new`

**ID:** `SYMBOL-bff130b824a17b27` · **Druh:** constructor · **Deklarace:** `mobile/lib/presentation/widgets/notification_detail_dialog.dart:83`

```dart
const NotificationDetailDialog({
    super.key,
    required this.entry,
    this.showHistoryLink = true,
  })
```

Vytvoří detail pro zadaný záznam a určí viditelnost odkazu do historie.

**Vstupy:** Required entry, optional super.key a showHistoryLink=true.

**Výstup:** const NotificationDetailDialog s final poli.

**Postup:** Pouze přiřadí parametry; žádný lookup ani sanitace body.

**Vedlejší účinky:** Alokace widgetu bez navigace.

**Chyby a meze:** Nepřijímá nullable entry. Příznak neslibuje existenci routy nebo routeru; jejich dostupnost řeší prostředí.

**Volající a návaznosti:** Builder ve statické show; history caller předává false, MainScaffold nechává true.

**Čas a souběh:** Žádné automatické přenačtení entry; final neznamená kontrolu aktuálnosti oznámení.

<a id="symbol-469a8ec1a397d5be"></a>
### `NotificationDetailDialog.show`

**ID:** `SYMBOL-469a8ec1a397d5be` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/widgets/notification_detail_dialog.dart:95`

```dart
static Future<void> show(
    BuildContext context,
    NotifHistoryEntry entry, {
    bool showHistoryLink = true,
  })
```

Bezpečně přeskočí odpojený kontext nebo vyčká uzavření root dialogu s uloženým textem.

**Vstupy:** BuildContext context, NotifHistoryEntry entry, showHistoryLink=true.

**Výstup:** Future\<void>; není návratová hodnota akce nebo potvrzení přečtení.

**Postup:** Před showDialog ověří context.mounted; použije useRootNavigator:true, černou bariéru alpha 0.62 a builder s předaným entry/flag.

**Vedlejší účinky:** Přidá modal na root navigator a čeká na jeho zavření.

**Chyby a meze:** Bez catch; chybějící navigátor či UI chyba propaguje calleru. BarrierDismissible není přepsáno, lokální Flutter deklarace má default true.

**Volající a návaznosti:** History _row.onTap s false; MainScaffold._showPendingNotification jen když tap.target je null a entry existuje.

**Čas a souběh:** Mounted guard je před navigačním voláním; při více souběžných voláních zde není lock. MainScaffold má vlastní _notifBusy, historie nikoli.

<a id="ui-72177f04cf58fed6"></a>
**Otevření dialogu `UI-72177f04cf58fed6`** (`showDialog<void>`, `notification_detail_dialog.dart:101`, vlastník `NotificationDetailDialog.show`): Detail záznamu oznámení (`showDialog<void>`, kořenový navigátor, ztmavené pozadí). Statické `show` nejdřív ověří, že je kontext živý. Obsah tvoří `NotificationDetailDialog`; odkaz na historii zavře dialog a otevře `/notification-history`, na obrazovce historie se odkaz neukazuje (`showHistoryLink: false`).

<a id="symbol-51e39270f12af784"></a>
### `NotificationDetailDialog.show.@builder:1`

**ID:** `SYMBOL-51e39270f12af784` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/widgets/notification_detail_dialog.dart:105`

```dart
(_)
```

Vytvoří obsah právě otevíraného detailového modalu.

**Stálá role callbacku:** `notification-detail.show.content`

**Vstupy:** Nepoužitý dialogový kontext; zachycené entry a showHistoryLink.

**Výstup:** NotificationDetailDialog(entry: entry, showHistoryLink: showHistoryLink).

**Postup:** Předá snapshot a příznak bez úprav nebo dalšího čtení.

**Vedlejší účinky:** Pouze konstrukce widgetu pro showDialog.

**Chyby a meze:** Nevaliduje payload, úložiště ani stáří entry.

**Volající a návaznosti:** NotificationDetailDialog.show přes showDialog\<void>.

**Čas a souběh:** Synchronní builder může Flutter volat znovu; není to druhé doručení nebo archivní zápis.

<a id="symbol-1f062021b44fe016"></a>
### `NotificationDetailDialog.build`

**ID:** `SYMBOL-1f062021b44fe016` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/widgets/notification_detail_dialog.dart:113`

```dart
Widget build(BuildContext context)
```

Vykreslí typ, čas, titulek a čitelný uložený text s navigačními tlačítky.

**Vstupy:** Kontext s AppLocalizations a případným GoRouter; final entry a showHistoryLink.

**Výstup:** Dialog s tematickým povrchem, zaoblením a posuvným SelectableText.

**Postup:** Hlavička používá sdílené helpery/labelForType; titulek Text bez maxLines; body Flexible→SingleChildScrollView→SelectableText. Odkaz Historie podmíněn flagem, Zavřít vždy.

**Vedlejší účinky:** Připojí callbacky pop a případného push /notification-history; samotný build nic nepersistuje.

**Chyby a meze:** L10n! vyžaduje dostupný delegate; žádný HTML/Markdown renderer ani dodatečné ořezání stored body. Původní text před archivním clipem neobnoví.

**Volající a návaznosti:** Flutter po showDialog builderu; barva/ikona/čas jsou stejné funkce jako v archivním řádku.

**Čas a souběh:** Žádné timer/lifecycle odběry; tlačítka pracují s aktuálním dialogovým context, data zůstávají snapshot.

<a id="symbol-f67a9accaf44ae2f"></a>
### `NotificationDetailDialog.build.@onPressed:1`

**ID:** `SYMBOL-f67a9accaf44ae2f` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/widgets/notification_detail_dialog.dart:190`

```dart
()
```

Zavře detail a otevře samostatnou stránku historie.

**Stálá role callbacku:** `notification-detail.action.open-history`

**Vstupy:** Dialogový context s GoRouter a root navigátorem.

**Výstup:** void; Future vrácená router.push není awaitována.

**Postup:** Nejprve získá GoRouter.of(context), potom rootNavigator.pop(), nakonec router.push přesné cesty /notification-history.

**Vedlejší účinky:** Odstraní modal a přidá routu historie. Router se zachytí před popem, aby se potom nehledal přes odpojený element.

**Chyby a meze:** Bez catch, guardu opakování a kontroly routy; jde o navigaci, nikoli potvrzení archivace. Není přímý callback na klinickou akci.

**Volající a návaznosti:** TextButton notifDetailHistory pouze když showHistoryLink == true; archivní řádek ho výslovně skrývá.

**Čas a souběh:** Pořadí router→pop→push je synchronní. Nečeká na návrat z nové stránky a neobnovuje původní entry.

<a id="symbol-b9a5cdf81751896a"></a>
### `NotificationDetailDialog.build.@onPressed:2`

**ID:** `SYMBOL-b9a5cdf81751896a` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/widgets/notification_detail_dialog.dart:203`

```dart
()
```

Zavře detail tlačítkem Zavřít přes root navigator.

**Stálá role callbacku:** `notification-detail.action.close`

**Vstupy:** Dialogový BuildContext.

**Výstup:** void; čekající showDialog dokončí svou Future.

**Postup:** Navigator.of(context, rootNavigator:true).pop() bez výsledku.

**Vedlejší účinky:** Odebere horní root routu dialogu; nečistí archiv ani pending tap.

**Chyby a meze:** Bez vlastního catch nebo mounted guardu callbacku; dostupnost root navigátoru předpokládá otevřený dialog.

**Volající a návaznosti:** Vždy přítomný TextButton s notifDetailClose.

**Čas a souběh:** Synchronní stisk; neznamená serverový read ACK a neukládá čas přečtení.
