# Volba barvy pera: úplná reference

[Reference](../README.md) · [Technické souvislosti](../../technika/pera-zaloha-a-barvy.md) · [Návod per](../../uzivatel/inzulin-a-pera.md)

Všech 15 symbolů. Dva původní parsery vykonány s explicitním integer Color nosičem; skutečný Flutter picker, dialog a render pouze staticky.

## Modul `mobile/lib/presentation/pages/insulin/pen_color_selector.dart`

<a id="symbol-50ad78201de490ba"></a>
### `PenColorSelector`

**ID:** `SYMBOL-50ad78201de490ba` · **Umístění:** `mobile/lib/presentation/pages/insulin/pen_color_selector.dart:7`

```dart
class PenColorSelector
```

Sdílený ovladač vybírá vizuální barvu pera v seznamu a průvodci.

**Vstupy, výsledek, účinky a meze:** Barvu reprezentuje jako blue, grey nebo custom:#RRGGBB. Nemá vlastní trvalý stav; onChanged ohlásí rodiči návrh. Výběr neznamená typ inzulinu ani fyzické ověření pera.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-a07e4b991bf578f7"></a>
### `PenColorSelector.new`

**ID:** `SYMBOL-a07e4b991bf578f7` · **Umístění:** `mobile/lib/presentation/pages/insulin/pen_color_selector.dart:10`

```dart
const PenColorSelector({
    super.key,
    required this.selected,
    required this.onChanged,
  })
```

Převezme uložený/návrhový řetězec barvy a callback.

**Vstupy, výsledek, účinky a meze:** selected a onChanged povinné; key volitelný. Řetězec při konstrukci nevaliduje.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-aa4ce8c1a5c844f2"></a>
### `PenColorSelector.parseColor`

**ID:** `SYMBOL-aa4ce8c1a5c844f2` · **Umístění:** `mobile/lib/presentation/pages/insulin/pen_color_selector.dart:19`

```dart
static Color parseColor(String colorStr, ThemeData theme)
```

Převede řetězec barvy na barvu značky pera s náhradou podle tématu.

**Vstupy, výsledek, účinky a meze:** Blue a grey mají pevné neprůhledné hodnoty. U custom odstraní všechna #, předřadí FF a parsuje hex; neověřuje přesnou délku 6. Chyba nebo neznámý řetězec vrátí theme.colorScheme.primary. Nejde o validační vstupní pole.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-f54fca8b64fccfba"></a>
### `PenColorSelector.build`

**ID:** `SYMBOL-f54fca8b64fccfba` · **Umístění:** `mobile/lib/presentation/pages/insulin/pen_color_selector.dart:32`

```dart
Widget build(BuildContext context)
```

Sestaví modrou, šedou a vlastní barevnou volbu s označením výběru.

**Vstupy, výsledek, účinky a meze:** Vlastní stav se určí podle prefixu custom:, jeho obsah parsuje nullable helper. Vadný custom může mít stále označení vybráno, ale výplň náhradní surfaceContainerHighest. Vyžaduje l10n a Theme; nic trvale nezapisuje.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-552f8d5245ce5208"></a>
### `PenColorSelector.build.@onTap:1`

**ID:** `SYMBOL-552f8d5245ce5208` · **Umístění:** `mobile/lib/presentation/pages/insulin/pen_color_selector.dart:58`

```dart
()
```

Otevře editor vlastní barvy.

**Vstupy, výsledek, účinky a meze:** Předá parsovanou předchozí custom barvu, případně null. Základní modrá/šedá nepředává svoji barvu jako počáteční; null začíná teal.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-8b7107d21271eca9"></a>
### `PenColorSelector._showCustomColorPicker`

**ID:** `SYMBOL-8b7107d21271eca9` · **Umístění:** `mobile/lib/presentation/pages/insulin/pen_color_selector.dart:87`

```dart
void _showCustomColorPicker(BuildContext context, Color? initial)
```

Založí dialog s dočasnou barvou a explicitním potvrzením.

**Vstupy, výsledek, účinky a meze:** Počáteční hodnota initial nebo teal. ColorPicker má vypnutou alfu a povolený hex vstup. Změny zůstávají v dialogu; onChanged rodiče se volá až potvrzením. Future showDialog se nečeká.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="ui-ffeaa6b6899298e7"></a>
**Otevření dialogu `UI-ffeaa6b6899298e7`** (`showDialog<void>`, `pen_color_selector.dart:91`, vlastník `PenColorSelector._showCustomColorPicker`): Vlastní barva pera (`showDialog<void>` se `StatefulBuilder`): `ColorPicker` bez průhlednosti a s polem pro hex. „Zrušit“ nic nemění. Potvrzení zavolá `onChanged('custom:#RRGGBB')` a dialog zavře.

<a id="symbol-408e48071efa96e1"></a>
### `PenColorSelector._showCustomColorPicker.@builder:1`

**ID:** `SYMBOL-408e48071efa96e1` · **Umístění:** `mobile/lib/presentation/pages/insulin/pen_color_selector.dart:93`

```dart
(ctx)
```

Vytvoří stavový obal editoru vlastní barvy.

**Vstupy, výsledek, účinky a meze:** Dostává kontext dialogu, vrací StatefulBuilder pro lokální překreslení pickedColor. Nesahá na nadřazené nastavení pera.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-aeb325b1a11ae891"></a>
### `PenColorSelector._showCustomColorPicker.@builder:1.@builder:1`

**ID:** `SYMBOL-aeb325b1a11ae891` · **Umístění:** `mobile/lib/presentation/pages/insulin/pen_color_selector.dart:94`

```dart
(ctx, setDialogState)
```

Sestaví editor, Zrušit a potvrzení výběru.

**Vstupy, výsledek, účinky a meze:** Vstupem je setDialogState a kontext; zobrazuje právě dočasnou pickedColor. Skutečné vykreslení knihovny flutter_colorpicker nebylo izolovaným parserem ověřeno.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-482bb1bae2141b35"></a>
### `PenColorSelector._showCustomColorPicker.@builder:1.@builder:1.@onColorChanged:1`

**ID:** `SYMBOL-482bb1bae2141b35` · **Umístění:** `mobile/lib/presentation/pages/insulin/pen_color_selector.dart:99`

```dart
(c)
```

Převezme změnu barvy uvnitř dialogu.

**Vstupy, výsledek, účinky a meze:** Předá nový Color lokálnímu setDialogState. Rodičovský onChanged zatím nevolá, takže samotný pohyb v pickeru nic nepotvrdí.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-7a54a8410b5e745d"></a>
### `PenColorSelector._showCustomColorPicker.@builder:1.@builder:1.@onColorChanged:1.@setDialogState:1`

**ID:** `SYMBOL-7a54a8410b5e745d` · **Umístění:** `mobile/lib/presentation/pages/insulin/pen_color_selector.dart:99`

```dart
()
```

Přepíše pouze dočasnou pickedColor dialogu.

**Vstupy, výsledek, účinky a meze:** Vrací přiřazenou barvu v closure; bez síťové operace, úložiště nebo změny typu inzulinu.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-05f7e39c0bd23dee"></a>
### `PenColorSelector._showCustomColorPicker.@builder:1.@builder:1.@onPressed:1`

**ID:** `SYMBOL-05f7e39c0bd23dee` · **Umístění:** `mobile/lib/presentation/pages/insulin/pen_color_selector.dart:108`

```dart
()
```

Zavře vlastní editor bez potvrzení nové barvy.

**Vstupy, výsledek, účinky a meze:** Navigator.pop(ctx) bez vyvolání rodičovského onChanged; předchozí hodnota zůstává odpovědností rodiče.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-ee9be890a200d1da"></a>
### `PenColorSelector._showCustomColorPicker.@builder:1.@builder:1.@onPressed:2`

**ID:** `SYMBOL-ee9be890a200d1da` · **Umístění:** `mobile/lib/presentation/pages/insulin/pen_color_selector.dart:112`

```dart
()
```

Potvrdí neprůhlednou RGB reprezentaci vybrané barvy.

**Vstupy, výsledek, účinky a meze:** Převede toARGB32 na 8 hex znaků, odřízne alfu, RGB zapíše velkými písmeny s # a prefixem custom:. Ohlásí onChanged, pak zavře dialog. Chyba callbacku zde není zachycena a může zabránit následnému pop.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-4e425ff6017280dc"></a>
### `PenColorSelector._colorChip`

**ID:** `SYMBOL-4e425ff6017280dc` · **Umístění:** `mobile/lib/presentation/pages/insulin/pen_color_selector.dart:126`

```dart
Widget _colorChip(BuildContext context, String value, Color color, String label)
```

Vytvoří jeden barevný terč pro pevnou předvolbu.

**Vstupy, výsledek, účinky a meze:** Dostává hodnotu, barvu a popisek; porovná selected doslovně, vybraný má obrys a fajfku. Klepnutí pouze vrací řetězec rodiči.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-faa31fc8f13a7bd7"></a>
### `PenColorSelector._colorChip.@onTap:1`

**ID:** `SYMBOL-faa31fc8f13a7bd7` · **Umístění:** `mobile/lib/presentation/pages/insulin/pen_color_selector.dart:129`

```dart
()
```

Zvolí pevnou barvu blue nebo grey podle vykresleného terče.

**Vstupy, výsledek, účinky a meze:** Předává value do onChanged bez potvrzovacího dialogu. Trvalé uložení stále provádí rodič.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-bf431ab16facfda4"></a>
### `PenColorSelector._parseHexColor`

**ID:** `SYMBOL-bf431ab16facfda4` · **Umístění:** `mobile/lib/presentation/pages/insulin/pen_color_selector.dart:152`

```dart
static Color? _parseHexColor(String hex)
```

Zkusí převést vlastní hex text na Color pro obsah ovladače.

**Vstupy, výsledek, účinky a meze:** Odstraní všechny # a předřadí FF; chybu vrátí jako null. Délku ani kanonický formát nekontroluje. Liší se od veřejného parseColor náhradou: null místo barvy tématu.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

