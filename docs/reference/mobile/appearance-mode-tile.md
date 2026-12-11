# Volba tmavého, světlého a systémového režimu: deset rolí

[Technický tok](../../technika/volba-rezimu-vzhledu.md) · [Reference](../README.md) · [Notifier](app-settings-notifier.md)

Soubor `mobile/lib/presentation/pages/settings/appearance_mode_tile.dart` má deset ručně vymezených rolí: dva pomocníky, třídu, konstruktor, build, modální funkci a čtyři callbacky. Tři enum hodnoty v datovém for nejsou nové funkce. Identita callbacku vychází z logické zdrojové vazby builder/onTap, nikoli z nového parseru. Přezkum k 5. 11. 2026 je pouze zdrojový.

<a id="symbol-3bb9578e42032b77"></a>
## `appearanceModeLabel`

**ID:** `SYMBOL-3bb9578e42032b77` · **Zdroj:** `mobile/lib/presentation/pages/settings/appearance_mode_tile.dart:19`

```dart
String appearanceModeLabel(AppLocalizations l10n, AppearanceMode mode)
```

Převede enum režimu na lokalizovaný název.

**Vstupy a výsledek:** `AppLocalizations` l10n a `AppearanceMode` mode; dva povinné nenulovatelné poziční vstupy. Výstup: `String`.

**Postup:** Exhaustivní switch mapuje dark na b9RezimTmavy, light na b9RezimSvetly a system na b9RezimSystem. Není zde default, normalizace ani přístup k úložišti.

**Účinky a chyby:** Pouze vrací text z předaného lokalizačního objektu. Vlastní catch nebo nullable fallback nemá; null není deklarovaný vstup.

**Čas, stav a souvislosti:** Synchronní čistá prezentace aktuálního enumu, ne klinický nebo barevný výpočet. Dlaždice i všechny položky panelu.

**Ruční příklad — NOT_EXECUTED:** Při české lokalizaci tmavý, světlý a systémový enum vrátí tři přesné české názvy; pomocník nepřijímá libovolný text.

<a id="symbol-0dc6b9c046470938"></a>
## `_ikona`

**ID:** `SYMBOL-0dc6b9c046470938` · **Zdroj:** `mobile/lib/presentation/pages/settings/appearance_mode_tile.dart:26`

```dart
IconData _ikona(AppearanceMode mode)
```

Přiřadí režimu prezentační ikonu.

**Vstupy a výsledek:** `AppearanceMode` mode; povinný nenulovatelný poziční vstup. Výstup: `IconData`.

**Postup:** Switch mapuje dark na Icons.dark_mode_outlined, light na Icons.light_mode_outlined a system na Icons.brightness_auto_outlined. Nezjišťuje skutečný jas telefonu.

**Účinky a chyby:** Pouze vrací `IconData`. Nemá vlastní catch; null není deklarovaný vstup.

**Čas, stav a souvislosti:** Synchronní mapování nezávislé na uložení a vzhledu systému. Dlaždice i všechny položky panelu.

**Ruční příklad — NOT_EXECUTED:** Systémový režim vrátí ikonu brightness_auto_outlined, nezjišťuje skutečný jas.

<a id="symbol-2a105eec1447bcbf"></a>
## `AppearanceModeTile`

**ID:** `SYMBOL-2a105eec1447bcbf` · **Zdroj:** `mobile/lib/presentation/pages/settings/appearance_mode_tile.dart:33`

```dart
class AppearanceModeTile extends StatelessWidget
```

Propojí dlaždici volby vzhledu s předaným notifierem.

**Vstupy a výsledek:** Třída má final `AppSettingsNotifier` notifier a statický software tileKey. Výstup: `AppearanceModeTile`.

**Postup:** StatelessWidget drží notifier, konstanta tileKey je `Key('b9-rezim-tile')`. Build a callbacky mají samostatné kontrakty; žádné pole nezastupuje načtenou preference.

**Účinky a chyby:** Nemá vlastní timer, controller, přímou preference nebo account operaci; životnost posluchače deleguje ListenableBuilder. Žádná vlastní obsluha globálního životního cyklu notifieru.

**Čas, stav a souvislosti:** Nevede vlastní kopii vybrané volby; čte ji přes notifier při sestavení. Dlaždici vkládá `SettingsPage` do části **Profil** za `AccentColorTile`. Doložené je toto místo volání, nikoli celá obrazovka nastavení.

| Pole | Typ | Význam |
|---|---|---|
| `notifier` | `final AppSettingsNotifier` | Závislost čtená při sestavení a předávaná setteru. |
| `tileKey` | `static const Key` | Software identifikátor b9-rezim-tile, nikoli uživatelská hodnota. |

**Ruční příklad — NOT_EXECUTED:** Třída deklaruje notifier a klíč, načítání ani zápis tím nezačne.

<a id="symbol-332f12c0a6cc3a4a"></a>
## `AppearanceModeTile.new`

**ID:** `SYMBOL-332f12c0a6cc3a4a` · **Zdroj:** `mobile/lib/presentation/pages/settings/appearance_mode_tile.dart:34`

```dart
const AppearanceModeTile({super.key, required this.notifier})
```

Umožní vytvořit dlaždici s notifierem a volitelným klíčem widgetu.

**Vstupy a výsledek:** Povinný pojmenovaný `AppSettingsNotifier` notifier a volitelný `Key?` key předaný přes `super.key`. Nullable key vyplývá z Widget/StatelessWidget SDK deklarací, nikoli z vymyšleného zdrojového anotování. Výstup: `AppearanceModeTile`.

**Postup:** Const konstruktor předá super.key a naváže this.notifier. Nevolá load, save ani registraci služby.

**Účinky a chyby:** Žádné preference, oznámení nebo async práce. Žádná vlastní chybová větev nebo validace závislosti.

**Čas, stav a souvislosti:** Synchronní vytvoření bez načtení volby. Tentýž caller SettingsPage102, který předá `getIt<AppSettingsNotifier>()`.

**Ruční příklad — NOT_EXECUTED:** Vytvoření s notifierem a volitelným klíčem nečte preference.

<a id="symbol-3a270ee582925da6"></a>
## `AppearanceModeTile.build`

**ID:** `SYMBOL-3a270ee582925da6` · **Zdroj:** `mobile/lib/presentation/pages/settings/appearance_mode_tile.dart:41`

```dart
Widget build(BuildContext context)
```

Zabalí sestavení dlaždice do sledování notifieru.

**Vstupy a výsledek:** `BuildContext` context; povinný nenulovatelný vstup a pole notifier. Výstup: `Widget`.

**Postup:** Vrátí ListenableBuilder s listenable:notifier a vlastním builderem. Samotné tělo nečte uloženou volbu ani neotevírá panel.

**Účinky a chyby:** Sestaví widgetový popis a předá listenable SDK. Bez vlastního catch pro požadavky frameworku.

**Čas, stav a souvislosti:** Oznámení notifieru spravuje SDK; nejde o potvrzení vykreslení nebo kompletního nastavení. Framework StatelessWidget, child builder má TransitionBuilder target.

**Ruční příklad — NOT_EXECUTED:** Oznámení notifieru umožní ListenableBuilder sestavit obsah znovu; není to test celé obrazovky.

<a id="symbol-c2ceb94d512463e6"></a>
## `AppearanceModeTile.build.builder`

**ID:** `SYMBOL-c2ceb94d512463e6` · **Zdroj:** `mobile/lib/presentation/pages/settings/appearance_mode_tile.dart:44`

```dart
builder: (context, _) {
```

Sestaví lokalizovaný řádek z aktuální volby v paměti.

**Vstupy a výsledek:** SDK TransitionBuilder target přijímá `BuildContext` context a `Widget?` child. Druhý parametr _ je ignorován; notifier je zachycené pole. Výstup: `Widget`.

**Postup:** Při vyvolání použije `AppLocalizations.of(context)!` a current = notifier.appearance. Vrátí ListTile s tileKey, ikonou current, titulkem b9RezimTitle, lokalizovaným podtitulkem a chevron_right. onTap je samostatná role.

**Účinky a chyby:** Sestavuje widgety; výběr a setter jsou oddělené obsluhy. Operátor ! nad lokalizacemi nemá vlastní fallback. Žádná vlastní catch větev.

**Čas, stav a souvislosti:** Podtitulek popisuje aktuální enum v paměti. Režim system může být zvolen i při právě světlém nebo tmavém výsledném zobrazení. `ListenableBuilder` z `AppearanceModeTile.build`.

**Typ cílového API; ne odvozený prototyp uzávěru:**

```dart
Widget Function(BuildContext context, Widget? child)
```

**Ruční příklad — NOT_EXECUTED:** Při české lokalizaci a enumu system je podtitulkem Podle systému telefonu, i když aktuální zobrazení může být světlé; žádný diskový stav se nečte.

<a id="symbol-21d567c103087c58"></a>
## `AppearanceModeTile.build.builder.onTap`

**ID:** `SYMBOL-21d567c103087c58` · **Zdroj:** `mobile/lib/presentation/pages/settings/appearance_mode_tile.dart:53`

```dart
onTap: () => unawaited(showAppearancePicker(context, notifier))
```

Zahájí modální výběr bez čekání v obsluze klepnutí.

**Vstupy a výsledek:** Bez parametrů; zachycuje context a notifier z nadřazené role. Výstup: `void` podle cílového `GestureTapCallback`; zdrojový výraz volá funkci `unawaited`, která také vrací `void`.

**Postup:** Zdrojový výraz je () => unawaited(showAppearancePicker(context, notifier)). unawaited je v SDK deklarováno void; nejde o odhad přesného typu neanotovaného uzávěru.

**Účinky a chyby:** Předá otevření route frameworku; vlastní obsluha nečeká na Future. Žádný catch nebo error handler. Výjimka při synchronním zahájení i případná chyba Future nemají v této roli vlastní obsluhu.

**Čas, stav a souvislosti:** Zápis ani route completion není čekán; cílový callback zůstává void, ne deklarace Future callback prototypu. ListTile.onTap v builderu dlaždice.

**Typ cílového API; ne odvozený prototyp uzávěru:**

```dart
void Function()
```

Cílový typ se jmenuje `GestureTapCallback`.

**Ruční příklad — NOT_EXECUTED:** Klepnutí předá modální volání do unawaited a nemá lokální čekání či error handler.

<a id="symbol-e21e7671cfb88784"></a>
## `showAppearancePicker`

**ID:** `SYMBOL-e21e7671cfb88784` · **Zdroj:** `mobile/lib/presentation/pages/settings/appearance_mode_tile.dart:61`

```dart
Future<void> showAppearancePicker(BuildContext context, AppSettingsNotifier notifier)
```

Předá frameworku otevření modálního výběru režimu.

**Vstupy a výsledek:** `BuildContext` context a `AppSettingsNotifier` notifier; povinné nenulovatelné poziční parametry. Výstup: `Future<void>`.

**Postup:** Neasync funkce přímo vrátí `showModalBottomSheet<void>(context:context,isScrollControlled:true,builder:...)`. Nečeká na zápis předvolby nebo na celé překreslení.

**Účinky a chyby:** Předá vytvoření modální route SDK; tento výklad ji nespouští. Žádný vlastní catch, timeout nebo ověření okolního Navigator. SDK defaulty nejsou doklad provedené interakce.

**Čas, stav a souvislosti:** Dokončení modální Future není storage ACK. Obsah má vlastní SafeArea, ostatní defaulty SDK jsou jen lokální typový kontext. Obsluha dlaždice předává modální Future do unawaited.

**Ruční příklad — NOT_EXECUTED:** Zavření bez volby dokončí modální životní cyklus, nevyvolává setter z této wrapper role.

<a id="symbol-67a71a95dd3708ab"></a>
## `showAppearancePicker.builder`

**ID:** `SYMBOL-67a71a95dd3708ab` · **Zdroj:** `mobile/lib/presentation/pages/settings/appearance_mode_tile.dart:68`

```dart
builder: (sheetContext) {
```

Sestaví tři řádky voleb a jejich označení podle aktuálního enumu.

**Vstupy a výsledek:** SDK WidgetBuilder target přijímá `BuildContext` sheetContext; zachycuje notifier z rodiče. Výstup: `Widget`.

**Postup:** Při vyvolání načte lokalizace!, current=notifier.appearance a gb=sheetContext.gb. Vrátí SafeArea/SingleChildScrollView/Column, titulek, poznámku s `DT.font(fontSize: 13, color: gb.text2)` a datový for přes `AppearanceMode.values`. ListTile má mode ikonu a label, selected:mode==current a zaškrtnutí jen při shodě. Vybrané položce handler neodebírá.

**Účinky a chyby:** Pouze při sestavení vytváří obsah; akce položek jsou samostatné callbacky. Lokalizace používají !; vlastní catch pro kontext, styly a obsluhu setteru zde chybí.

**Čas, stav a souvislosti:** Current se čte při konkrétním sestavení, není to trvalá vazba na disk. Sheet nemá vlastní ListenableBuilder notifieru; další sestavení přebírá framework. Není zde Radio widget, busy nebo disabled větev. `showModalBottomSheet<void>` přes WidgetBuilder target.

**Typ cílového API; ne odvozený prototyp uzávěru:**

```dart
Widget Function(BuildContext context)
```

**Ruční příklad — NOT_EXECUTED:** Při daném sestavení dostane shodná enum položka selected a zaškrtnutí; handler jí zůstává a není slíben refresh z notifieru přímo v panelu.

<a id="symbol-7389947e1d21b747"></a>
## `showAppearancePicker.builder.onTap`

**ID:** `SYMBOL-7389947e1d21b747` · **Zdroj:** `mobile/lib/presentation/pages/settings/appearance_mode_tile.dart:99`

```dart
onTap: () {
```

Zavře panel a potom požádá notifier o změnu režimu.

**Vstupy a výsledek:** Bez parametrů; zachycuje sheetContext, notifier a aktuální mode z datového for. Výstup: `void` podle cílového `GestureTapCallback`.

**Postup:** Synchronní blok zavolá Navigator.pop(sheetContext), až potom unawaited(notifier.setAppearance(mode)). Setter Future není návratovou hodnotou modálního výběru.

**Účinky a chyby:** Zavření route a zahájení změny přes notifier; zde se přímo nevolá SharedPreferences. Bez await, catch nebo potvrzení zápisu. Pokud selže samotné synchronní pop, další příkaz v tomto bloku se neprovede. Globální handler není tímto posouzen.

**Čas, stav a souvislosti:** Pořadí close-before-setter je zdrojové. Vybraná položka stále reaguje; případný stejnohodnotový no-op řeší samostatný setter. Zde není generation/locking nebo persistence receipt. Každá datová položka v jediném for používá stejnou lexikální roli callbacku; tři hodnoty nejsou tři nové funkce.

**Typ cílového API; ne odvozený prototyp uzávěru:**

```dart
void Function()
```

Cílový typ se jmenuje `GestureTapCallback`.

**Ruční příklad — NOT_EXECUTED:** Při výběru se nejdřív zavře panel a pak zahájí setter bez await; žádné potvrzení trvalého zápisu nebo screenshot nevzniká.

Aplikace ani její widgetové testy nebyly spuštěny; skutečné předvolby zařízení nebyly čteny. Navazující části a vybraná místa volání jsou uvedeny pro souvislost; jejich úplnou implementaci tato kapitola znovu neposuzuje.
