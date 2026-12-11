# Vzhled, oznamování změn a ovladače: úplná reference

[Reference](../README.md) · [Modulový výklad](../../technika/vzhled-aplikace.md) · [Návod](../../uzivatel/nastaveni.md)

47 symbolů notifieru, dvou úložišť, palety a dvou UI ovladačů. Stavové metody a úložiště byly prověřeny v nosiči; skutečný Flutter build, render a interpolace Color.lerp nebyly provedeny.

## Modul `mobile/lib/core/services/app_settings_notifier.dart`

Aktuální celý modul je v [samostatné referenci notifieru](app-settings-notifier.md).

<a id="symbol-80d4ccac95a14137"></a>
- [AppSettingsNotifier](app-settings-notifier.md#symbol-80d4ccac95a14137)
<a id="symbol-948d916d082a68dd"></a>
- [AppSettingsNotifier.new](app-settings-notifier.md#symbol-948d916d082a68dd)
<a id="symbol-fc98b6ebf6c18d2d"></a>
- [AppSettingsNotifier.setZobrazitProstrikPera](app-settings-notifier.md#symbol-fc98b6ebf6c18d2d)
<a id="symbol-7f95a133ed021b58"></a>
- [AppSettingsNotifier.locale](app-settings-notifier.md#symbol-7f95a133ed021b58)
<a id="symbol-651aa7a438e33a9c"></a>
- [AppSettingsNotifier.themeMode](app-settings-notifier.md#symbol-651aa7a438e33a9c)
<a id="symbol-0775ac8e254095f3"></a>
- [AppSettingsNotifier.accent](app-settings-notifier.md#symbol-0775ac8e254095f3)
<a id="symbol-ae4893c7e3c4f72c"></a>
- [AppSettingsNotifier.load](app-settings-notifier.md#symbol-ae4893c7e3c4f72c)
<a id="symbol-326f62d9f36ba81f"></a>
- [AppSettingsNotifier.setAccent](app-settings-notifier.md#symbol-326f62d9f36ba81f)
<a id="symbol-089c64c816cba5be"></a>
- [AppSettingsNotifier.setLocale](app-settings-notifier.md#symbol-089c64c816cba5be)
<a id="symbol-a5f689a148b38b10"></a>
- [AppSettingsNotifier.setThemeMode](app-settings-notifier.md#symbol-a5f689a148b38b10)
<a id="symbol-0b388ad6961cb6b5"></a>
- [AppSettingsNotifier.pingListeners](app-settings-notifier.md#symbol-0b388ad6961cb6b5)
<a id="symbol-c33555623c8d0b54"></a>
- [AppSettingsNotifier._parseThemeMode](app-settings-notifier.md#symbol-c33555623c8d0b54)
<a id="symbol-c9cd42760fc47c78"></a>
- [AppSettingsNotifier.effectiveThemeMode](app-settings-notifier.md#symbol-c9cd42760fc47c78)

## Modul `mobile/lib/core/services/pen_prime_display_store.dart`

<a id="symbol-1142d00235902b97"></a>
### `PenPrimeDisplayStore`

**ID:** `SYMBOL-1142d00235902b97` · **Umístění:** `mobile/lib/core/services/pen_prime_display_store.dart:17`

```dart
class PenPrimeDisplayStore
```

Uchovává volbu zobrazení prostřiků v předvolbách zařízení.

**Vstupy, výsledek, účinky a meze:** Klíč show_pen_prime, default false. Používá AppSettingsNotifier; bez serverové zálohy, úklid při změně účtu volbu zachová. Neřídí klinické výpočty.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-a11c2c71da38ec8a"></a>
### `PenPrimeDisplayStore.new`

**ID:** `SYMBOL-a11c2c71da38ec8a` · **Umístění:** `mobile/lib/core/services/pen_prime_display_store.dart:18`

```dart
const PenPrimeDisplayStore()
```

Připraví bezstavový přístup k volbě zobrazení prostřiků.

**Vstupy, výsledek, účinky a meze:** Const konstruktor bez čtení; prefs získá load/save.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-d96eb9f83f9c1d4a"></a>
### `PenPrimeDisplayStore.load`

**ID:** `SYMBOL-d96eb9f83f9c1d4a` · **Umístění:** `mobile/lib/core/services/pen_prime_display_store.dart:23`

```dart
Future<bool> load()
```

Načte volbu zobrazení prostřiků s návratem k defaultu při chybě.

**Vstupy, výsledek, účinky a meze:** Klíč show_pen_prime, getBool. Výjimky včetně chybného typu →diagnostika a false. Default neprokazuje čerstvou instalaci.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-68ded60350889d96"></a>
### `PenPrimeDisplayStore.save`

**ID:** `SYMBOL-68ded60350889d96` · **Umístění:** `mobile/lib/core/services/pen_prime_display_store.dart:34`

```dart
Future<void> save(bool zobrazit)
```

Pokusí se uložit volbu zobrazení prostřiků.

**Vstupy, výsledek, účinky a meze:** Zapíše bool pod show_pen_prime. Výjimku zaloguje, bool false ignoruje; Future\<void> nepotvrzuje persistence. Notifier mění paměť před uložením.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

## Modul `mobile/lib/core/theme/accent_store.dart`

<a id="symbol-787ff9ebbc885960"></a>
### `AccentStore`

**ID:** `SYMBOL-787ff9ebbc885960` · **Umístění:** `mobile/lib/core/theme/accent_store.dart:13`

```dart
class AccentStore
```

Uchovává volbu akcentní barvy v předvolbách zařízení.

**Vstupy, výsledek, účinky a meze:** Klíč app_accent_color, default copper. Používá AppSettingsNotifier; bez serverové zálohy, úklid při změně účtu volbu zachová. Neřídí klinické výpočty.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-25d80b2382624f81"></a>
### `AccentStore.new`

**ID:** `SYMBOL-25d80b2382624f81` · **Umístění:** `mobile/lib/core/theme/accent_store.dart:14`

```dart
const AccentStore()
```

Připraví bezstavový přístup k volbě akcentní barvy.

**Vstupy, výsledek, účinky a meze:** Const konstruktor bez čtení; prefs získá load/save.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-00dbb07b5a0f387e"></a>
### `AccentStore.load`

**ID:** `SYMBOL-00dbb07b5a0f387e` · **Umístění:** `mobile/lib/core/theme/accent_store.dart:20`

```dart
Future<AccentPreset> load()
```

Načte volbu akcentní barvy s návratem k defaultu při chybě.

**Vstupy, výsledek, účinky a meze:** Klíč app_accent_color, getString a AccentPreset.fromId. Výjimky včetně chybného typu →diagnostika a copper. Default neprokazuje čerstvou instalaci.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-db871401fa9cfe68"></a>
### `AccentStore.save`

**ID:** `SYMBOL-db871401fa9cfe68` · **Umístění:** `mobile/lib/core/theme/accent_store.dart:31`

```dart
Future<void> save(AccentPreset preset)
```

Pokusí se uložit volbu akcentní barvy.

**Vstupy, výsledek, účinky a meze:** Zapíše preset.id pod app_accent_color. Výjimku zaloguje, bool false ignoruje; Future\<void> nepotvrzuje persistence. Notifier mění paměť před uložením.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

## Modul `mobile/lib/core/theme/accent_palette.dart`

<a id="symbol-889a42d623e62d32"></a>
### `AccentPalette`

**Datovaný doplněk 5. 11. 2026:** Níže zůstává dřívější karta zdrojové epochy `e397100…`. Současný ostrov světlých konstant popisuje [nová vymezená smlouva](palety-pro-svetly-vzhled.md#symbol-889a42d623e62d32); nejde o nový přezkum ostatních metod ani o důkaz nasazeného vzhledu.

**ID:** `SYMBOL-889a42d623e62d32` · **Umístění:** `mobile/lib/core/theme/accent_palette.dart:25`

```dart
class AccentPalette
```

Sestavuje šest barevných rolí akcentu jako ThemeExtension.

**Vstupy, výsledek, účinky a meze:** accent/strong/press/tint/tint2/onAccent; palety copper/lavender/blue/teal/rose. Měděná přebírá DT. Medicínské barvy nejsou těmito poli; render a kontrast se zde neověřovaly.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-4daebf64a6e74a0c"></a>
### `AccentPalette.new`

**ID:** `SYMBOL-4daebf64a6e74a0c` · **Umístění:** `mobile/lib/core/theme/accent_palette.dart:29`

```dart
const AccentPalette({
    required this.accent,
    required this.accentStrong,
    required this.accentPress,
    required this.accentTint,
    required this.accentTint2,
    required this.onAccent,
  })
```

Vytvoří neměnnou šestici barev akcentu.

**Vstupy, výsledek, účinky a meze:** Všechny Color povinné, bez kontroly přístupnosti a kontrastu. AppTheme paletu předává do ThemeData.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-358c09c66c77b733"></a>
### `AccentPalette.of`

**ID:** `SYMBOL-358c09c66c77b733` · **Umístění:** `mobile/lib/core/theme/accent_palette.dart:165`

```dart
static AccentPalette of(BuildContext context)
```

Vrátí akcent aktuálního tématu widgetu.

**Vstupy, výsledek, účinky a meze:** Theme.of(context).extension\<AccentPalette>(), absence→copper. Nečte uložené nastavení; používá Flutter kontext.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-b92e59d1e133adbd"></a>
### `AccentPalette.copyWith`

**ID:** `SYMBOL-b92e59d1e133adbd` · **Umístění:** `mobile/lib/core/theme/accent_palette.dart:170`

```dart
AccentPalette copyWith({
    Color? accent,
    Color? accentStrong,
    Color? accentPress,
    Color? accentTint,
    Color? accentTint2,
    Color? onAccent,
  })
```

Zkopíruje paletu s vybranými novými barvami.

**Vstupy, výsledek, účinky a meze:** null pole zachová původní Color. Nemění statické palety ani zdravotní barvy DT.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-248580e3313d344e"></a>
### `AccentPalette.lerp`

**ID:** `SYMBOL-248580e3313d344e` · **Umístění:** `mobile/lib/core/theme/accent_palette.dart:189`

```dart
AccentPalette lerp(covariant AccentPalette? other, double t)
```

Interpoluje barevné role při animaci přechodu tématu.

**Vstupy, výsledek, účinky a meze:** other null→this, jinak pro každou roli Flutter Color.lerp(a,b,t) s fallbackem other. Skutečná interpolace a vykreslení nebyly dokumentačním nosičem provedeny.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-c2c9c1cec239d56b"></a>
### `AccentPalette.==`

**ID:** `SYMBOL-c2c9c1cec239d56b` · **Umístění:** `mobile/lib/core/theme/accent_palette.dart:206`

```dart
bool operator ==(Object other)
```

Porovná všech šest Color rolí palety.

**Vstupy, výsledek, účinky a meze:** Identita nebo shodný typ a všechny barvy; nehodnotí vizuální podobnost nebo čitelnost.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-c09ca3e5fb151305"></a>
### `AccentPalette.hashCode`

**ID:** `SYMBOL-c09ca3e5fb151305` · **Umístění:** `mobile/lib/core/theme/accent_palette.dart:217`

```dart
int get hashCode
```

Vytvoří hash šesti barev pro kolekce.

**Vstupy, výsledek, účinky a meze:** Object.hash rolí, není trvalé uložené ID akcentu.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-8811a56b9a432bc0"></a>
### `AccentPreset`

**Datovaný doplněk 5. 11. 2026:** Níže zůstává dřívější karta zdrojové epochy `e397100…`. Současný enum se dvěma paletami popisuje [nová vymezená smlouva](palety-pro-svetly-vzhled.md#symbol-8811a56b9a432bc0); nejde o nový přezkum ostatních metod ani o důkaz nasazeného vzhledu.

**ID:** `SYMBOL-8811a56b9a432bc0` · **Umístění:** `mobile/lib/core/theme/accent_palette.dart:170`

```dart
enum AccentPreset
```

Pojmenovává pět nabízených akcentů.

**Vstupy, výsledek, účinky a meze:** Enum copper/lavender/blue/teal/rose, každá id a paleta; výchozí copper. UI lokalizuje název, ukládá se id.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-6cde069b5f3852e3"></a>
### `AccentPreset.new`

**Datovaný doplněk 5. 11. 2026:** Níže zůstává dřívější karta zdrojové epochy `e397100…`. Současný tříargumentový konstruktor popisuje [nová vymezená smlouva](palety-pro-svetly-vzhled.md#symbol-6cde069b5f3852e3); nejde o nový přezkum ostatních metod ani o důkaz nasazeného vzhledu.

**ID:** `SYMBOL-6cde069b5f3852e3` · **Umístění:** `mobile/lib/core/theme/accent_palette.dart:181`

```dart
const AccentPreset(this.id, this.palette)
```

Spojí stabilní ID předvolby s paletou.

**Vstupy, výsledek, účinky a meze:** Const enum konstruktor bez úložiště nebo aktuálního tématu.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-bfb368ff10bced26"></a>
### `AccentPreset.fromId`

**ID:** `SYMBOL-bfb368ff10bced26` · **Umístění:** `mobile/lib/core/theme/accent_palette.dart:257`

```dart
static AccentPreset fromId(String? id)
```

Rozpozná přesné ID nebo vrátí měděný default.

**Vstupy, výsledek, účinky a meze:** Porovnává pět id, null/neznámé/jiná velikost písmen→copper. Bez trimování a bez přepsání uložené hodnoty.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

## Modul `mobile/lib/presentation/pages/settings/accent_color_tile.dart`

<a id="symbol-4b471c02d96f2f27"></a>
### `accentPresetLabel`

**ID:** `SYMBOL-4b471c02d96f2f27` · **Umístění:** `mobile/lib/presentation/pages/settings/accent_color_tile.dart:21`

```dart
String accentPresetLabel(AppLocalizations l10n, AccentPreset preset)
```

Vrátí přeložený název zvolené akcentní předvolby.

**Vstupy, výsledek, účinky a meze:** Úplný switch pěti enum hodnot na l10n.t1fAccent*, bez ukládání. Lokalizace obsahuje měděnou, levandulovou, modrou, tyrkysovou a růžovou.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-188eacb2a291e74e"></a>
### `AccentColorTile`

**ID:** `SYMBOL-188eacb2a291e74e` · **Umístění:** `mobile/lib/presentation/pages/settings/accent_color_tile.dart:31`

```dart
class AccentColorTile
```

Nabízí v Nastavení aktuální akcent a vstup do jeho výběru.

**Vstupy, výsledek, účinky a meze:** StatelessWidget s AppSettingsNotifier; pozoruje jeho obecné změny přes ListenableBuilder. Titulek Vzhled, podtitulek Barva zvýraznění, dekorativní vzorek.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-78fb6bf57b36c499"></a>
### `AccentColorTile.new`

**ID:** `SYMBOL-78fb6bf57b36c499` · **Umístění:** `mobile/lib/presentation/pages/settings/accent_color_tile.dart:33`

```dart
const AccentColorTile({super.key, required this.notifier})
```

Připojí dlaždici vzhledu k notifieru.

**Vstupy, výsledek, účinky a meze:** Povinný notifier, volitelný widget key; nečte prefs a není vlastníkem notifieru.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-d66321ec312cbe06"></a>
### `AccentColorTile.build`

**Datovaný UI doplněk 5. 11. 2026:** Níže zůstává dřívější karta epochy `cf67db…`. Současné změněné tělo a jeho typový kontrakt popisuje [vymezená UI smlouva](vzorky-akcentu-podle-jasu.md#symbol-d66321ec312cbe06); jiné metody a skutečné vykreslení se tím znovu neověřují.

**ID:** `SYMBOL-d66321ec312cbe06` · **Umístění:** `mobile/lib/presentation/pages/settings/accent_color_tile.dart:38`

```dart
Widget build(BuildContext context)
```

Sestaví živě obnovovanou dlaždici vzhledu.

**Vstupy, výsledek, účinky a meze:** ListenableBuilder navázaný na notifier; při oznámení znovu přečte akcent. Tento Flutter build nebyl izolovaným nosičem vykreslen.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-db600b367769f73f"></a>
### `AccentColorTile.build.@builder:1`

**Datovaný UI doplněk 5. 11. 2026:** Níže zůstává dřívější karta epochy `cf67db…`. Současné změněné tělo a jeho typový kontrakt popisuje [vymezená UI smlouva](vzorky-akcentu-podle-jasu.md#symbol-db600b367769f73f); jiné metody a skutečné vykreslení se tím znovu neověřují.

**ID:** `SYMBOL-db600b367769f73f` · **Umístění:** `mobile/lib/presentation/pages/settings/accent_color_tile.dart:42`

```dart
(context, _)
```

Vykreslí aktuální název a vzorek akcentu.

**Vstupy, výsledek, účinky a meze:** Z kontextu l10n, z notifieru current; ListTile se stabilním testovacím key a onTap pro panel. Vzorek sám nenese význam bez textu.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-698cd3c529d51e6f"></a>
### `AccentColorTile.build.@builder:1.@onTap:1`

**ID:** `SYMBOL-698cd3c529d51e6f` · **Umístění:** `mobile/lib/presentation/pages/settings/accent_color_tile.dart:57`

```dart
()
```

Otevře nabídku akcentů z dlaždice.

**Vstupy, výsledek, účinky a meze:** Předá kontext a stejný notifier showAccentPicker; samotné klepnutí barvu nemění.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-372a0768268881fc"></a>
### `AccentSwatch`

**ID:** `SYMBOL-372a0768268881fc` · **Umístění:** `mobile/lib/presentation/pages/settings/accent_color_tile.dart:64`

```dart
class AccentSwatch
```

Zobrazuje dekorativní kruhový vzorek akcentu.

**Vstupy, výsledek, účinky a meze:** Color a size, obal ExcludeSemantics; přístupný význam nese okolní popisek. Nezobrazuje stav glykémie.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-ce7e9560ba4ccb0f"></a>
### `AccentSwatch.new`

**ID:** `SYMBOL-ce7e9560ba4ccb0f` · **Umístění:** `mobile/lib/presentation/pages/settings/accent_color_tile.dart:66`

```dart
const AccentSwatch({super.key, required this.color, this.size = 24})
```

Nastaví barvu a velikost vzorku.

**Vstupy, výsledek, účinky a meze:** Povinný color, size výchozí 24 logických pixelů, bez validace rozsahu.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-91c7b195ee36720e"></a>
### `AccentSwatch.build`

**Datovaný UI doplněk 5. 11. 2026:** Níže zůstává dřívější karta epochy `cf67db…`. Současné změněné tělo a jeho typový kontrakt popisuje [vymezená UI smlouva](vzorky-akcentu-podle-jasu.md#symbol-91c7b195ee36720e); jiné metody a skutečné vykreslení se tím znovu neověřují.

**ID:** `SYMBOL-91c7b195ee36720e` · **Umístění:** `mobile/lib/presentation/pages/settings/accent_color_tile.dart:67`

```dart
Widget build(BuildContext context)
```

Nakreslí barevný kruh s okrajem.

**Vstupy, výsledek, účinky a meze:** Container width/height=size, circle, DT.border2 a tloušťka 2; ExcludeSemantics. Bez interakce nebo persistence; render neproveden.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-980735a383e1fe89"></a>
### `showAccentPicker`

**Datovaný UI doplněk 5. 11. 2026:** Níže zůstává dřívější karta epochy `cf67db…`. Současné změněné tělo a jeho typový kontrakt popisuje [vymezená UI smlouva](vzorky-akcentu-podle-jasu.md#symbol-980735a383e1fe89); jiné metody a skutečné vykreslení se tím znovu neověřují.

**ID:** `SYMBOL-980735a383e1fe89` · **Umístění:** `mobile/lib/presentation/pages/settings/accent_color_tile.dart:83`

```dart
Future<void> showAccentPicker(
  BuildContext context,
  AppSettingsNotifier notifier,
)
```

Otevře spodní panel pěti akcentních předvoleb.

**Vstupy, výsledek, účinky a meze:** showModalBottomSheet\<void>, isScrollControlled=true, předaný context/notifier. Future se dokončí zavřením panelu; není potvrzením uložení volby.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

Místo otevření dialogu `UI-e0534e2531042c50` (`showModalBottomSheet<void>`, `accent_color_tile.dart:92`, vlastník `showAccentPicker`) je výběr akcentu ve spodním listu. Současné tělo vlastníka a vlastní kotvu tohoto místa nese [vymezená UI smlouva](vzorky-akcentu-podle-jasu.md#ui-e0534e2531042c50); karta výše je historická.

<a id="symbol-fa33ead0fe4eb03d"></a>
### `showAccentPicker.@builder:1`

**Datovaný UI doplněk 5. 11. 2026:** Níže zůstává dřívější karta epochy `cf67db…`. Současné změněné tělo a jeho typový kontrakt popisuje [vymezená UI smlouva](vzorky-akcentu-podle-jasu.md#symbol-fa33ead0fe4eb03d); jiné metody a skutečné vykreslení se tím znovu neověřují.

**ID:** `SYMBOL-fa33ead0fe4eb03d` · **Umístění:** `mobile/lib/presentation/pages/settings/accent_color_tile.dart:91`

```dart
(sheetContext)
```

Sestaví nadpis, vysvětlení a seznam akcentů.

**Vstupy, výsledek, účinky a meze:** SafeArea a SingleChildScrollView, aktuální volbu zachytí při build; každá položka má text, vzorek a zaškrtnutí. Barvy glykémie/varování tato volba nepřepisuje.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-b15c16da71ca0d15"></a>
### `showAccentPicker.@builder:1.@onTap:1`

**ID:** `SYMBOL-b15c16da71ca0d15` · **Umístění:** `mobile/lib/presentation/pages/settings/accent_color_tile.dart:131`

```dart
()
```

Zavře panel a spustí okamžitou změnu akcentu.

**Vstupy, výsledek, účinky a meze:** Navigator.pop(sheetContext), potom unawaited(notifier.setAccent(preset)). Čekání na panel není čekání na zápis; neúspěch persistence nemá potvrzovací dialog.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

## Modul `mobile/lib/presentation/pages/settings/prostrik_pera_tile.dart`

<a id="symbol-50d9c2e3b2bd3762"></a>
### `ZobrazitProstrikPeraTile`

**ID:** `SYMBOL-50d9c2e3b2bd3762` · **Umístění:** `mobile/lib/presentation/pages/settings/prostrik_pera_tile.dart:13`

```dart
class ZobrazitProstrikPeraTile
```

Nabízí přepínač viditelnosti prostřiků v Deníku a posledních záznamech.

**Vstupy, výsledek, účinky a meze:** StatelessWidget napojený na samostatný ValueNotifier; neklasifikuje dávku a nemění IOB nebo zásoby.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-7146213c78aa22b7"></a>
### `ZobrazitProstrikPeraTile.new`

**ID:** `SYMBOL-7146213c78aa22b7` · **Umístění:** `mobile/lib/presentation/pages/settings/prostrik_pera_tile.dart:14`

```dart
const ZobrazitProstrikPeraTile({super.key, required this.notifier})
```

Připojí přepínač k živému nastavení zobrazení.

**Vstupy, výsledek, účinky a meze:** Povinný AppSettingsNotifier; není jeho vlastníkem, nečte disk.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-bd80c86c0a12e351"></a>
### `ZobrazitProstrikPeraTile.build`

**ID:** `SYMBOL-bd80c86c0a12e351` · **Umístění:** `mobile/lib/presentation/pages/settings/prostrik_pera_tile.dart:20`

```dart
Widget build(BuildContext context)
```

Připraví lokálně obnovovaný přepínač zobrazení.

**Vstupy, výsledek, účinky a meze:** ValueListenableBuilder\<bool> poslouchá zobrazitProstrikPera; nepoužívá obecné oznámení celé aplikace. Flutter render neproveden.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).

<a id="symbol-c4edcb10f3817204"></a>
### `ZobrazitProstrikPeraTile.build.@builder:1`

**ID:** `SYMBOL-c4edcb10f3817204` · **Umístění:** `mobile/lib/presentation/pages/settings/prostrik_pera_tile.dart:25`

```dart
(context, zobrazit, _)
```

Vykreslí současnou volbu a naváže změnu.

**Vstupy, výsledek, účinky a meze:** SwitchListTile s b7ShowPrimeTitle/subtitle, hodnotou bool a přímým notifier.setZobrazitProstrikPera. UI se změní před uložením; nezaručuje persistence.

**Souvislosti:** [Živý vzhled a pořadí ukládání](../../technika/vzhled-aplikace.md), [místní volby a obnova](../../technika/mistni-nastaveni.md).
