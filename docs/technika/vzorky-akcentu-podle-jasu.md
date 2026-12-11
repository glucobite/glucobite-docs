# Odkud náhled akcentu bere jas

[Pět jednotlivých UI smluv](../reference/mobile/vzorky-akcentu-podle-jasu.md) · [Model světlých palet](palety-pro-svetly-vzhled.md)

Doplněk k 5. 11. 2026 popisuje změněné zdrojové výrazy, nikoli výsledek zobrazení na telefonu. Dlaždice i modální seznam volají `paletteFor`, ale jas získávají ze svých kontextů. Tento kód sám nerozhoduje o uloženém režimu, systémové volbě nebo časovém pravidle.

| Místo | Zdroj jasu | Použití |
|---|---|---|
| Builder dlaždice | `Theme.of(context).brightness` | Barva `.accent` pro pravý vzorek. |
| Builder modálního seznamu | `Theme.of(sheetContext).brightness`, místní `jas` | Barva všech vzorků a ikony vybrané předvolby. |

Obě čtení proběhnou při daném vyvolání builderu. Přístup ke kontextu není sám důkaz aktuálního nastavení telefonu nebo dokončeného překreslení celé aplikace.

## Typy builderů a předané údaje

Dlaždice vrací `ListenableBuilder` s předaným `AppSettingsNotifier`. Jeho `TransitionBuilder` přijímá `BuildContext` a `Widget? child`; druhý argument je ve zdroji označen `_` a nepoužívá se. Modální `WidgetBuilder` přijímá vlastní `BuildContext sheetContext`. Oba API kontrakty vracejí `Widget`; neanotovaným uzávěrům se nepřisuzuje uměle odvozený prototyp.

Dlaždice i seznam při sestavení čtou `notifier.accent`, tedy deklarovaný `AccentPreset`. Modal seznam nemá vlastní `ListenableBuilder` pro notifier: přítomnost lokálních `current` a `jas` není slib automatické aktualizace již otevřeného listu při libovolné změně. Další sestavení přebírá framework.

## Barva, rozměr a text jsou prezentační údaje

Vzorek má předanou `Color color` a `double size`; nezměněný konstruktor používá výchozí velikost 24. Tělo vytvoří kruhový `Container` se stejnou šířkou a výškou a s okrajem šířky 2 v barvě `context.gb.border2`. `ExcludeSemantics` má ve čtené místní deklaraci SDK výchozí `excluding: true`. Nejde o naměřenou geometrii, dotykový cíl nebo ověření asistivní technologie.

Poznámka modálního seznamu používá `DT.font(fontSize: 13, color: sheetContext.gb.text2)`. Z getteru `gb` a polí `border2`/`text2` se převzaly pouze typové deklarace; jejich fallbacky a celé téma se znovu neposuzují. Barvy se zde popisují jako software UI data bez nové klinické interpretace nebo měření kontrastu.

## Otevření listu není dokončení zápisu

`showAccentPicker` má explicitní návrat `Future<void>` a vrací přímo `showModalBottomSheet<void>`. Nastavuje `isScrollControlled: true`. Ostatní zde důležité SDK defaulty jsou `isDismissible: true`, `enableDrag: true` a `useSafeArea: false`; obsah má samostatný `SafeArea`. To jsou deklarace zdrojové konfigurace, nikoli test všech způsobů zavření nebo rozložení.

Zachovaný callback dlaždice předává toto modální volání do `GestureTapCallback`, jehož cílový kontrakt vrací `void`; UI jej nečeká. V seznamu zachovaná akce nejprve volá `Navigator.pop(sheetContext)` a potom `unawaited(notifier.setAccent(preset))`. Future zápisu se nestává výsledkem dialogu a v tomto UI není lokální catch jeho chyb. Globální obsluha chyb ani celé úložiště nebyly nově ověřeny.

Test `preset == current` řídí `selected` a ikonu; v daném zdroji neodebírá onTap již vybrané položce. Nejsou přidány větve busy/disabled, potvrzení zápisu nebo serverová odpověď. Co s opakovaným požadavkem udělá setter, určuje jeho samostatná smlouva.

## Konkrétní zdrojová očekávání — NOT_EXECUTED

- **`ACCENT-UI-NR-01`:** Zdrojové build dlaždice s předaným notifierem, bez spuštění widgetu. Vrací ListenableBuilder s listenable notifier a svým builderem. Tímto neprovedeným příkladem se nedokládá načtení uložených předvoleb ani vzhledu.
- **`ACCENT-UI-NR-02`:** Při hypotetickém vyvolání builderu jsou dostupné lokalizace, `notifier.accent` je blue a jeho kontext má Brightness.light. Trailing vzorek bere current.paletteFor(Theme.of(context).brightness).accent. Volba je z předaného Theme kontextu, ne výpočet systémového/uloženého režimu touto dlaždicí.
- **`ACCENT-UI-NR-03`:** Vzorek má předanou Color C a zdrojovou výchozí velikost 24 z nezměněného konstruktoru. Popisuje kruhový Container se šířkou i výškou 24, barvou C a border tokenem context.gb.border2 o šířce 2 uvnitř ExcludeSemantics. Jde o zdrojová nastavení, ne změřený rozměr či kontrast.
- **`ACCENT-UI-NR-04`:** Hypotetické volání showAccentPicker s BuildContext a AppSettingsNotifier; API ani route se nevyvolá. Zdroj vrací `showModalBottomSheet<void>` a nastavuje isScrollControlled true s vlastním builderem. Explicitní návratový typ je `Future<void>`; tím není čekáno na setAccent nebo potvrzeno uložení.
- **`ACCENT-UI-NR-05`:** Při hypotetickém vyvolání sheet builderu jsou lokalizace dostupné, current je blue a sheetContext má Brightness.dark. Čte jas ze sheetContext, vytvoří položky z AccentPreset.values a jen vybraná dostane kontrolní ikonu; vzorky i ikona používají `paletteFor(jas)`. Jde o jeden lexikální builder a datový for, ne nové callback identity pro každou variantu.

Tento doplněk vymezuje pět změněných rolí a jejich návaznosti. Zbytek starší dvanáctičlenné skupiny, celé úložiště a skutečné vykreslení tím nejsou znovu ověřeny.
