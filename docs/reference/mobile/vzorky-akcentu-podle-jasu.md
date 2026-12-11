# Náhledy akcentu podle jasu: pět změněných UI rolí

[Technický tok](../../technika/vzorky-akcentu-podle-jasu.md) · [Paletový model](palety-pro-svetly-vzhled.md) · [Historické karty vzhledu](vzhled-a-notifier.md)

Zdrojový doplněk k 5. 11. 2026 vymezuje pouze pět změněných funkcí a callbacků v `mobile/lib/presentation/pages/settings/accent_color_tile.dart`. Neobnovuje všech dvanáct starých rolí, třídy a konstruktory ani celý notifikátor. Všech pět ID již existovalo; datový `for` přes předvolby nevytváří další lexikální funkce. Příklady jsou **NOT_EXECUTED**.

Typy callbackových cílů byly čteny v místním zdroji Flutter SDK. Nejsou prohlášením o SDK zabaleném v APK, výsledku analýzy aplikace nebo skutečně vykreslené obrazovce. Dvě nezměněné řetězcové hodnoty UI klíčů se nově neposuzují.

<a id="symbol-d66321ec312cbe06"></a>
## `AccentColorTile.build`

**ID:** `SYMBOL-d66321ec312cbe06` · **Rozsah současného těla:** `40–61`

Doslovná deklarace nebo registrace callbacku; nejde o odvozený prototyp neanotované funkce.

```dart
  Widget build(BuildContext context) {
```

**Návratový kontrakt:** `Widget` podle explicitní deklarace.

| Parametr | Typ | Povinnost / výchozí hodnota |
|---|---|---|
| `context` | `BuildContext` | Povinný poziční; nenulovatelný, bez vlastní výchozí hodnoty callbacku či funkce. |

| Zachycený vstup | Typ |
|---|---|
| `notifier` | `AppSettingsNotifier` |

**Účel:** Vytvoří obal dlaždice výběru akcentu navázaný na předaný notifier.

**Vstupy:** Povinný BuildContext context a zachycené final pole notifier: AppSettingsNotifier. Zdroj nepřidává parametr jasu, busy stav ani vlastní hodnotu předvolby.

**Výstup:** Widget ListenableBuilder s listenable notifier a jedním builder callbackem. Dlaždici ListTile vytváří až tento callback.

**Postup a větve:** Vrací ListenableBuilder(listenable: notifier, builder: ...). Vlastní nový výběr barvy je uvnitř vymezeného callbacku; zde se preference nečte z úložiště.

**Vedlejší účinky:** Tělo sestavuje widgetový popis a předává Listenable knihovnímu obalu. Nemá vlastní síť, timer, controller, zápis nebo async volání.

**Chyby a meze:** Není zde catch ani fallback pro nevhodný okolní kontext. Požadavky frameworku a skutečná oznámení notifieru nebyly ověřeny widget testem.

**Volající a návaznosti:** AccentColorTile jako StatelessWidget; callback má lokálně ověřený target TransitionBuilder. Nejde o nové posouzení celého nastavení nebo notifieru.

**Čas a životní cyklus:** Registraci a plánování sestavení přebírá ListenableBuilder. Metoda sama neměří jas ani nedokládá načtení, uložení nebo vykreslení vybrané předvolby.

**Příklad / kontrola — `ACCENT-UI-NR-01`, NOT_EXECUTED:** Zdrojové build dlaždice s předaným notifierem, bez spuštění widgetu. Vrací ListenableBuilder s listenable notifier a svým builderem. Tímto neprovedeným příkladem se nedokládá načtení uložených předvoleb ani vzhledu.

<a id="symbol-db600b367769f73f"></a>
## `AccentColorTile.build.@builder:1`

**ID:** `SYMBOL-db600b367769f73f` · **Rozsah současného těla:** `43–59`

Doslovná deklarace nebo registrace callbacku; nejde o odvozený prototyp neanotované funkce.

```dart
      builder: (context, _) {
```

**Návratový kontrakt:** `Widget` z cílového API builderu.

**Typ cílového API:**

```dart
Widget Function(BuildContext context, Widget? child)
```

Zdrojové parametry callbacku nejsou anotované. Uvedené typy jsou kontrakt `TransitionBuilder` nebo `WidgetBuilder`, nikoli výsledek analyzéru odvozujícího přesný typ uzávěru.

| Parametr | Typ | Povinnost / výchozí hodnota |
|---|---|---|
| `context` | `BuildContext` | Povinný poziční; nenulovatelný, bez vlastní výchozí hodnoty callbacku či funkce. |
| `_` | `Widget?` | Povinný poziční; může být null, dodává SDK, bez vlastní výchozí hodnoty callbacku či funkce. |

| Zachycený vstup | Typ |
|---|---|
| `notifier` | `AppSettingsNotifier` |

**Účel:** Sestaví lokalizovanou dlaždici s náhledem akcentu podle jasu tohoto builder kontextu.

**Vstupy:** Callback target TransitionBuilder očekává BuildContext context a Widget? child; druhý zdrojový parametr _ se nepoužívá. Zachycený notifier poskytuje AccentPreset přes getter accent.

**Výstup:** Widget ListTile s klíčem tileKey, ikonou palety, lokalizovaným titulkem/podtitulkem a trailing AccentSwatch.

**Postup a větve:** AppLocalizations.of(context)! a `notifier.accent` načte při vyvolání callbacku. Pro vzorek používá current.paletteFor(Theme.of(context).brightness).accent. Nečte přímo uložený režim nebo časovou podmínku.

**Vedlejší účinky:** Vytváří widgety. Zachovaný onTap předá showAccentPicker(context, notifier) do GestureTapCallback void targetu; UI tento Future nečeká. Tato stará jednotlivá akce je převzatý kontext, nikoli další obnovená role.

**Chyby a meze:** Lokalizace používají operátor ! bez vlastního fallbacku; vlastní catch zde není. Typový kontrakt Palette metody vyžaduje Brightness. Chování chybějících okolních providerů a globálních handlerů není nově schváleno.

**Volající a návaznosti:** Callback volá `ListenableBuilder` z `AccentColorTile.build`; výběr barvy předává samostatné smlouvě `paletteFor`.

**Čas a životní cyklus:** Barva se vypočítá při tomto sestavení z aktuálně předaného Theme kontextu. Není zde vlastní busy/disabled větev ani příslib úspěšného otevření, refresh nebo zápisu předvolby.

**Příklad / kontrola — `ACCENT-UI-NR-02`, NOT_EXECUTED:** Při hypotetickém vyvolání builderu jsou dostupné lokalizace, `notifier.accent` je blue a jeho kontext má Brightness.light. Trailing vzorek bere current.paletteFor(Theme.of(context).brightness).accent. Volba je z předaného Theme kontextu, ne výpočet systémového/uloženého režimu touto dlaždicí.

<a id="symbol-91c7b195ee36720e"></a>
## `AccentSwatch.build`

**ID:** `SYMBOL-91c7b195ee36720e` · **Rozsah současného těla:** `72–84`

Doslovná deklarace nebo registrace callbacku; nejde o odvozený prototyp neanotované funkce.

```dart
  Widget build(BuildContext context) {
```

**Návratový kontrakt:** `Widget` podle explicitní deklarace.

| Parametr | Typ | Povinnost / výchozí hodnota |
|---|---|---|
| `context` | `BuildContext` | Povinný poziční; nenulovatelný, bez vlastní výchozí hodnoty callbacku či funkce. |

| Zachycený vstup | Typ |
|---|---|
| `color` | `Color` |
| `size` | `double` |

**Účel:** Vytvoří kruhový barevný vzorek s okrajem ze sémantického tokenu okolního tématu.

**Vstupy:** Povinný BuildContext context; zachycená final pole Color color a double size. Nezměněný konstruktor má source default size = 24; jeho celý význam se tím neobnovuje.

**Výstup:** Widget ExcludeSemantics s Container; width i height jsou size, výplň color, tvar BoxShape.circle a okraj Border.all(color: context.gb.border2, width: 2).

**Postup a větve:** Přímé složení ExcludeSemantics/Container/BoxDecoration. Nová barevná reference okraje je context.gb.border2. Bez vlastního výběru palety nebo kontroly rozměru.

**Vedlejší účinky:** Sestavuje pouze widgetový popis. Frameworkový ExcludeSemantics má v přečtené deklaraci výchozí excluding true; skutečný výstup asistivní technologie nebyl testován.

**Chyby a meze:** Není zde clamp, validace size, kontrola kontrastu nebo catch. Podmínky frameworkových konstruktorů a fallback GbColors.of nejsou nově posouzené.

**Volající a návaznosti:** Dlaždice a položky výběru akcentu předávají barvu .accent. GbColors getter a jeho Color pole jsou jen omezený typový interface.

**Čas a životní cyklus:** Stateless build neudržuje timer ani řadič. width/height 24 či okraj o šířce 2 jsou zdrojové údaje, nikoli změřená geometrie, dotykový cíl nebo kontrast.

**Příklad / kontrola — `ACCENT-UI-NR-03`, NOT_EXECUTED:** Vzorek má předanou Color C a zdrojovou výchozí velikost 24 z nezměněného konstruktoru. Popisuje kruhový Container se šířkou i výškou 24, barvou C a border tokenem context.gb.border2 o šířce 2 uvnitř ExcludeSemantics. Jde o zdrojová nastavení, ne změřený rozměr či kontrast.

<a id="symbol-980735a383e1fe89"></a>
## `showAccentPicker`

**ID:** `SYMBOL-980735a383e1fe89` · **Rozsah současného těla:** `88–143`

Doslovná deklarace nebo registrace callbacku; nejde o odvozený prototyp neanotované funkce.

```dart
Future<void> showAccentPicker(
  BuildContext context,
  AppSettingsNotifier notifier,
) {
```

**Návratový kontrakt:** `Future<void>` podle explicitní deklarace.

| Parametr | Typ | Povinnost / výchozí hodnota |
|---|---|---|
| `context` | `BuildContext` | Povinný poziční; nenulovatelný, bez vlastní výchozí hodnoty callbacku či funkce. |
| `notifier` | `AppSettingsNotifier` | Povinný poziční; nenulovatelný, bez vlastní výchozí hodnoty callbacku či funkce. |

**Účel:** Předá frameworku požadavek na otevření modálního výběru akcentu a vrátí jeho Future.

**Vstupy:** Dva povinné poziční parametry BuildContext context a AppSettingsNotifier notifier; oba nenulovatelné, bez výchozí hodnoty.

**Výstup:** Explicitně deklarované `Future<void>`. Funkce není async a vrací přímo `showModalBottomSheet<void>`(...), nikoli Future zápisu setAccent.

**Postup a větve:** Nastaví context, isScrollControlled true a vlastní builder. Dismissible/drag ani ostatní modal parametry sama nepřepisuje; jejich místně přečtené SDK defaulty jsou kontext API, ne ověření interakce.

**Vedlejší účinky:** Volání předává otevření route frameworku. Tato dokumentace route nespouští a nedokládá, že se list skutečně zobrazil.

**Chyby a meze:** Žádný vlastní try/catch, timeout nebo kontrola dostupnosti okolního Navigator/Theme/MediaQuery. Synchronní chyby vyvolání i chyby vrácené budoucnosti nejsou lokálně zpracovány.

**Volající a návaznosti:** Zachovaný onTap z dlaždice ji deleguje do void targetu bez await. Builder a stará pop/setAccent akce zůstávají oddělené funkční role.

**Čas a životní cyklus:** Dokončení modálního volání není potvrzením uložení předvolby. Funkce nečeká na setAccent ani na celé překreslení aplikace.

**Příklad / kontrola — `ACCENT-UI-NR-04`, NOT_EXECUTED:** Hypotetické volání showAccentPicker s BuildContext a AppSettingsNotifier; API ani route se nevyvolá. Zdroj vrací `showModalBottomSheet<void>` a nastavuje isScrollControlled true s vlastním builderem. Explicitní návratový typ je `Future<void>`; tím není čekáno na setAccent nebo potvrzeno uložení.

<a id="ui-e0534e2531042c50"></a>
**Otevření dialogu `UI-e0534e2531042c50`** (`showModalBottomSheet<void>`, `accent_color_tile.dart:92`, vlastník `showAccentPicker`): Výběr akcentu ve spodním listu (`showModalBottomSheet<void>`, `isScrollControlled: true`). Obsahuje titulek, poznámku a všechny `AccentPreset.values` se vzorkem barvy pro aktuální jas; vybraný akcent má zatržítko. Klepnutí list zavře a bez čekání zavolá `notifier.setAccent(preset)`, takže se změna projeví hned v celé aplikaci; zavření listu nic nemění.

<a id="symbol-fa33ead0fe4eb03d"></a>
## `showAccentPicker.@builder:1`

**ID:** `SYMBOL-fa33ead0fe4eb03d` · **Rozsah současného těla:** `95–141`

Doslovná deklarace nebo registrace callbacku; nejde o odvozený prototyp neanotované funkce.

```dart
    builder: (sheetContext) {
```

**Návratový kontrakt:** `Widget` z cílového API builderu.

**Typ cílového API:**

```dart
Widget Function(BuildContext context)
```

Zdrojové parametry callbacku nejsou anotované. Uvedené typy jsou kontrakt `TransitionBuilder` nebo `WidgetBuilder`, nikoli výsledek analyzéru odvozujícího přesný typ uzávěru.

| Parametr | Typ | Povinnost / výchozí hodnota |
|---|---|---|
| `sheetContext` | `BuildContext` | Povinný poziční; nenulovatelný, bez vlastní výchozí hodnoty callbacku či funkce. |

| Zachycený vstup | Typ |
|---|---|
| `notifier` | `AppSettingsNotifier` |

**Účel:** Vytvoří obsah modálního listu s náhledy a označením vybrané předvolby podle jasu sheet kontextu.

**Vstupy:** Callback target WidgetBuilder vyžaduje jeden BuildContext sheetContext. Zachycený notifier je parametr rodiče. Při vyvolání čte current = `notifier.accent` a jas = Theme.of(sheetContext).brightness.

**Výstup:** Widget SafeArea → SingleChildScrollView → Column s titulkem, poznámkou a datovým for přes AccentPreset.values. Každá položka je ListTile; jen vybraná má kontrolní ikonu.

**Postup a větve:** Text poznámky používá DT.font(fontSize: 13, color: sheetContext.gb.text2). Vzorky i vybraná ikona používají `preset.paletteFor(jas).accent`. selected/trailing testuje preset == current; neodstraňuje onTap vybrané položky.

**Vedlejší účinky:** Zachovaná jednotlivá onTap akce nejprve Navigator.pop(sheetContext), pak unawaited(notifier.setAccent(preset)). Setter Future se zde nečeká a není vrácen jako výsledek výběru; jeho storage body se nově nečte.

**Chyby a meze:** AppLocalizations.of(sheetContext)! nemá vlastní fallback ani catch. Chyby theme/font helperů či setter Future zde nemají vlastní lokální zpracování; globální handler se tím neposuzuje.

**Volající a návaznosti:** `showModalBottomSheet<void>` přes WidgetBuilder. Jeden datový for nevytváří nové lexikální callback identity pro každou z pěti variant.

**Čas a životní cyklus:** current a jas jsou čtení při daném vyvolání builderu, nikoli trvalá vazba na uloženou předvolbu. Sheet nemá vlastní ListenableBuilder pro notifier; další sestavení závisí na frameworku, nelze slíbit automatický refresh nebo dokončený zápis.

**Příklad / kontrola — `ACCENT-UI-NR-05`, NOT_EXECUTED:** Při hypotetickém vyvolání sheet builderu jsou lokalizace dostupné, current je blue a sheetContext má Brightness.dark. Čte jas ze sheetContext, vytvoří položky z AccentPreset.values a jen vybraná dostane kontrolní ikonu; vzorky i ikona používají `paletteFor(jas)`. Jde o jeden lexikální builder a datový for, ne nové callback identity pro každou variantu.

## Převzaté akce a hranice

Samostatné starší akce onTap a textový helper zůstávají na [historických kartách](vzhled-a-notifier.md). Jejich přesné současné úseky byly svázány s přijatou epochou pomocí kořenové číselné mapy; nedostávají nový individuální posudek. Pět zde aktualizovaných rodičovských rolí je popisuje jako návaznost.

Výběr světlé nebo tmavé palety vysvětluje [smlouva `paletteFor`](palety-pro-svetly-vzhled.md#symbol-c6a54d7c753cedc3). UI jí předává jas daného kontextu; nevytváří vlastní barevný algoritmus.

Aplikace ani její widgetové testy nebyly spuštěny; skutečné předvolby zařízení nebyly čteny. Neproběhl běh na zařízení ani přístup k síti nebo databázi. Tato kapitola nedokládá instalovaný vzhled, kontrast nebo klinický význam barev.
