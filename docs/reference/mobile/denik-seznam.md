# Reference seznamu, období a filtrů Deníku

[Celá reference Deníku](denik.md) · [Technická příručka](../../technika/denik-zaznamy.md) · [Návod](../../uzivatel/denik.md)

Vlastník: mobil / Deník. Tato část obsahuje 55 z celkových 208 definic stránky. Přezkum k 22. říjnu 2026: původní kód se od sady 69 kontrol z 20. října nezměnil. Vymezení vykonaných helperů a callbacků je v technickém průchodu; zbytek je ověřen čtením. Žádný skutečný Flutter/SQL průchod se tím neprohlašuje. Přezkum k 12. listopadu 2026 (HEAD `069fd592f`): polohy karet s platnou deklarací odpovídají současnému kódu. Od přezkumu z 22. října přibyly v tomto souboru desetinná čárka podle jazyka (`1d4fc0e26`, `87bf6015d`, `0e3e13f3d`), úprava a smazání ruční glykémie (`85720ba58`) a barvy z tématu (`a570ad11f`, `30330677f`, `e4b3ed315`). Všechny kromě `e4b3ed315` jsou i ve vydaném APK 1.44.0+58; `e4b3ed315` mění jen barvy a je v sestaveních od 1.45.0+59 včetně 1.46.0+60; u majitele bylo podle evidence 17. 11. 2026 nainstalované 1.46.2+62, které ji také obsahuje ([evidence vydání](../../zmeny/vydani.md)).

## Modul `mobile/lib/presentation/pages/record_history/record_history_page.dart`

<a id="symbol-1b0a6da6252d46bf"></a>
### `RecordHistoryPage`

**ID:** `SYMBOL-1b0a6da6252d46bf` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:478`

```dart
class RecordHistoryPage
```

Založí datový Cubit pro společnou historii a připojí pohled.

**Vstupy, výsledek, účinky a meze:** Stateless obal žádá šest povinných DAO, ApiClient a SyncService z GetIt; MealDao a GlucoseReadingDao mají registrační guard. Vlastní průběžný stav a odběry dat patří Cubitu a vnořenému stateful pohledu.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-b1746a9ee62366bd"></a>
### `RecordHistoryPage.new`

**ID:** `SYMBOL-b1746a9ee62366bd` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:480`

```dart
const RecordHistoryPage({super.key})
```

Vytvoří neměnný obal stránky s volitelným klíčem.

**Vstupy, výsledek, účinky a meze:** Const konstruktor předá key rodiči; nenačítá záznamy ani nesestavuje závislosti.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-8b581c641f1b5f2c"></a>
### `RecordHistoryPage.build`

**ID:** `SYMBOL-8b581c641f1b5f2c` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:482`

```dart
Widget build(BuildContext context)
```

Vloží RecordHistoryCubit do stromu pro podřízený pohled.

**Vstupy, výsledek, účinky a meze:** Vrací BlocProvider s create a const _RecordHistoryView. Životní cyklus poskytovatele spravuje Cubit; samotné build nezobrazuje jednotlivé záznamy.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-959c8f165329288b"></a>
### `RecordHistoryPage.build.@create:1`

**ID:** `SYMBOL-959c8f165329288b` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:485`

```dart
(_)
```

Sestaví Cubit ze skutečně registrovaných datových zdrojů.

**Vstupy, výsledek, účinky a meze:** Insulin,mealEvent,rescue,BP,HbA1c,weight,SyncService,ApiClient jsou vyžadované. Volitelné MealDao překládá katalogovéID a GlucoseReadingDao přidá ruční glykémii. Při chybě registrace povinné závislosti není v callbacku fallback.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-5b6c4fc75aa8d1e9"></a>
### `_RecordHistoryView`

**ID:** `SYMBOL-5b6c4fc75aa8d1e9` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:509`

```dart
class _RecordHistoryView
```

Vlastní stateful obal hledání a lokálních voleb seznamu.

**Vstupy, výsledek, účinky a meze:** Neobsahuje vstupní data konstruktoru; přijímá je z BlocProvider. Stav uchová controller, lokální filtry zobrazení a pomocné značky.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-d50da537479c1a6e"></a>
### `_RecordHistoryView.new`

**ID:** `SYMBOL-d50da537479c1a6e` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:510`

```dart
const _RecordHistoryView()
```

Vytvoří prázdný neměnný obal pohledu Deníku.

**Vstupy, výsledek, účinky a meze:** Const konstruktor bez parametrů a vedlejších účinků.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-5407d0c9eaf9a7ed"></a>
### `_RecordHistoryView.createState`

**ID:** `SYMBOL-5407d0c9eaf9a7ed` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:511`

```dart
State<_RecordHistoryView> createState()
```

Vytvoří samostatný _RecordHistoryViewState.

**Vstupy, výsledek, účinky a meze:** Nový stav vlastní controller a pomocné odběry; nesdílí instanci stavu mezi widgety.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-5b1fa3aa195b8d52"></a>
### `_RecordHistoryViewState`

**ID:** `SYMBOL-5b1fa3aa195b8d52` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:515`

```dart
class _RecordHistoryViewState
```

Spravuje hledání, pomocné značky a viditelnost řádků Deníku.

**Vstupy, výsledek, účinky a meze:** Vlastní TextEditingController a raw query, stream záměrů vazeb, mapu automatických prostřiků, množinu odpovědí dvě dávky a dočasnou volbu zobrazení prostřiků. Sdílený ValueNotifier není vlastněným controllerem k dispose. Životnost záložky může trvat i při přepnutí jinam.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-1d050580afda12ad"></a>
### `_RecordHistoryViewState.initState`

**ID:** `SYMBOL-1d050580afda12ad` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:538`

```dart
void initState()
```

Načte pomocné značky a přihlásí posluchač změn záložky.

**Vstupy, výsledek, účinky a meze:** Po super spustí nečekané načtení prostřiků a odpovědí dvě dávky, potom připojí _poOdchodu. Nečeká na obě Future před prvním vykreslením.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-f341ea1f76ef6abc"></a>
### `_RecordHistoryViewState._poOdchodu`

**ID:** `SYMBOL-f341ea1f76ef6abc` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:548`

```dart
void _poOdchodu()
```

Při změně záložky obnoví odpovědi a zruší dočasné zobrazení prostřiků.

**Vstupy, výsledek, účinky a meze:** Vždy unawaited _nactiDveDavky. Jen když _prostrikyDocasne a mounted, nastaví false. Nemění trvalou předvolbu ani nevymaže hledání.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-e909772100a50245"></a>
### `_RecordHistoryViewState._poOdchodu.@setState:1`

**ID:** `SYMBOL-e909772100a50245` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:552`

```dart
()
```

Vypne pouze dočasné odkrytí prostřiků.

**Vstupy, výsledek, účinky a meze:** Přiřadí false do _prostrikyDocasne. Žádný zápis preferencí nebo změna isPrime.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-e5a171471d3ccd3b"></a>
### `_RecordHistoryViewState._nactiDveDavky`

**ID:** `SYMBOL-e5a171471d3ccd3b` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:556`

```dart
Future<void> _nactiDveDavky()
```

Převezme odpovědi dvě dávky z místních preferencí.

**Vstupy, výsledek, účinky a meze:** Získá instanci prefs a helperovou množinu, při mounted nastaví stav. Výjimku instance loguje a dosavadní stav zachová; chyba čtení uvnitř helperu naopak vrátí prázdnou množinu. Není průběžný listener disku ani kontrola generace účtu.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-60c6d5b0827680a9"></a>
### `_RecordHistoryViewState._nactiDveDavky.@setState:1`

**ID:** `SYMBOL-60c6d5b0827680a9` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:560`

```dart
()
```

Nahradí množinu odpovědí čerstvě načtenou hodnotou.

**Vstupy, výsledek, účinky a meze:** Přiřadí dve do _dveDavky po mounted guardu. Následné vykreslení znovu vypočítá zvýraznění; DB zůstává beze změny.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-424299cf8751ccd1"></a>
### `_RecordHistoryViewState._nactiZnackyProstriku`

**ID:** `SYMBOL-424299cf8751ccd1` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:567`

```dart
Future<void> _nactiZnackyProstriku()
```

Načte místní značky automatického prostřiku pro popisky.

**Vstupy, výsledek, účinky a meze:** GetIt UserSettingsService.getPenAutoPrimeMarks, mounted guard a setState. Chybu pouze loguje, zachová starou mapu. Samotný isPrime je z dávkového řádku, nikoli z této mapy.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-66b9a2ac5217a6d0"></a>
### `_RecordHistoryViewState._nactiZnackyProstriku.@setState:1`

**ID:** `SYMBOL-66b9a2ac5217a6d0` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:571`

```dart
()
```

Převezme mapu automatických a vrácených označení.

**Vstupy, výsledek, účinky a meze:** Přiřadí znacky do _znackyProstriku. Neoznačuje dávku jako prostřik a nenahrazuje DAO.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-443b5aea75c27fc7"></a>
### `_RecordHistoryViewState.dispose`

**ID:** `SYMBOL-443b5aea75c27fc7` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:578`

```dart
void dispose()
```

Odpojí posluchač záložek a uvolní textový controller.

**Vstupy, výsledek, účinky a meze:** RemoveListener, _searchCtrl.dispose, super.dispose. Sdílený ValueNotifier neukončuje; již spuštěné Future neruší, jejich UI zápis chrání mounted.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-0df995395d9cdba1"></a>
### `_RecordHistoryViewState.build`

**ID:** `SYMBOL-0df995395d9cdba1` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:585`

```dart
Widget build(BuildContext context)
```

Sestaví obrazovku historie s hledáním a stavem dat.

**Vstupy, výsledek, účinky a meze:** Scaffold a český nadpis, BlocBuilder, hledání, filtry, předvolby a loading/prázdný/seznam. Nezobrazuje samostatně state.error. Zdravotní data ani markery tímto nevytváří.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-172c324783af3d27"></a>
### `_RecordHistoryViewState.build.@builder:1`

**ID:** `SYMBOL-172c324783af3d27` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:596`

```dart
(context, state)
```

Připraví textově filtrované položky a zvolí stav obrazovky.

**Vstupy, výsledek, účinky a meze:** Prázdná raw query nechá všechny state.items, jinak lokální where. Počet Nalezeno je před skrytím prostřiků a přesunem dávek pod jídla. Loading má přednost; prázdný výsledek ukáže Day1EmptyState. Jinak ValueListenableBuilder pro prostřiky.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-5659293df5bb9358"></a>
### `_RecordHistoryViewState.build.@builder:1.@where:1`

**ID:** `SYMBOL-5659293df5bb9358` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:601`

```dart
(item)
```

Vyhodnotí místní textový dotaz proti podporovaným polím.

**Vstupy, výsledek, účinky a meze:** Lowercase bez odstranění diakritiky a bez trim dotazu: jídlo název, inzulin podtyp nebo typ; rescue proti doslovným rescue/lecba. Ostatní typy při hledání vypadnou. Raw mezery se mohou lišit od trimované brány setSearching.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-search-clear"></a>
<a id="symbol-f712110d2569132f"></a>
### `_RecordHistoryViewState.build.@builder:1.@onPressed:1`

**ID:** `SYMBOL-f712110d2569132f` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:634`

```dart
()
```

Vymaže hledání a požádá Cubit o návrat k běžnému rozsahu.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-SEARCH-CLEAR: clear controller, setState query prázdná, setSearching(false). Nevolá searchServerDebounced přímo a nepřepisuje typové filtry.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-8fa9d03c60ae00dd"></a>
### `_RecordHistoryViewState.build.@builder:1.@onPressed:1.@setState:1`

**ID:** `SYMBOL-8fa9d03c60ae00dd` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:636`

```dart
()
```

Vynuluje lokální hledaný řetězec.

**Vstupy, výsledek, účinky a meze:** Nastaví _searchQuery na prázdný text; tím odpadá lokální textový filtr.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-search-type"></a>
<a id="symbol-67ed683f272fca20"></a>
### `_RecordHistoryViewState.build.@builder:1.@onChanged:1`

**ID:** `SYMBOL-67ed683f272fca20` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:644`

```dart
(v)
```

Předá psaní do místního filtru i odděleného serverového dohledání.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-SEARCH-TYPE: Uloží raw v, zavolá setSearching(v.trim().isNotEmpty) a searchServerDebounced(v). Změny rozsahu a debounce vlastní Cubit; zde žádné přímé HTTP.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-ef17d9bb126f584f"></a>
### `_RecordHistoryViewState.build.@builder:1.@onChanged:1.@setState:1`

**ID:** `SYMBOL-ef17d9bb126f584f` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:645`

```dart
()
```

Uloží doslovný text hledání pro okamžitý filtr.

**Vstupy, výsledek, účinky a meze:** Přiřadí v do _searchQuery bez normalizace či trim. Počet a vzhled reagují při rebuild.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-c5343f1937eaa70e"></a>
### `_RecordHistoryViewState.build.@builder:1.@builder:1`

**ID:** `SYMBOL-c5343f1937eaa70e` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:688`

```dart
(vCtx, zobrazitProstrik, _)
```

Spojí trvalou a dočasnou volbu zobrazení prostřiků.

**Vstupy, výsledek, účinky a meze:** Zavolá vyrezDeniku(filtered,zobrazitProstriky: notifier||docasne), předá výřez a počet skrytých do _seznam. Nemění trvalé nastavení ani fyzická data.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-b3032ceb9b127942"></a>
### `_RecordHistoryViewState._seznam`

**ID:** `SYMBOL-b3032ceb9b127942` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:716`

```dart
Widget _seznam({
    required RecordHistoryState state,
    required RecordHistoryCubit cubit,
    required List<RecordItem> radky,
    required int skrytychProstriku,
  })
```

Připojí stav vazeb a vykreslí výsledný seznam s obnovou.

**Vstupy, výsledek, účinky a meze:** StreamBuilder nad _zameryVazby obalí RefreshIndicator(cubit.loadData) a oddělené řádky. Dostává již textově a zobrazovacím pravidlem vyřezané radky, ale páry se počítají ze state.items.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-86e6970c59d50000"></a>
### `_RecordHistoryViewState._seznam.@builder:1`

**ID:** `SYMBOL-86e6970c59d50000` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:726`

```dart
(zCtx, zamerySnap)
```

Vypočte oba druhy zvýraznění a sestaví řádky.

**Vstupy, výsledek, účinky a meze:** Null streamdata nahrazuje prázdnou mapou bez samostatného error stavu. Dávky z celého state.items před textovým filtrem použije pro 90s dvojice per i30min ruční/pero. Počet položek zvýší o šedý řádek, jsou-li skryté prostřiky.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-bb4fd3716705fd90"></a>
### `_RecordHistoryViewState._seznam.@builder:1.@where:1`

**ID:** `SYMBOL-bb4fd3716705fd90` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:734`

```dart
(it)
```

Vybere dávkové položky s neprázdným řádkem pro zvýraznění.

**Vstupy, výsledek, účinky a meze:** Kontroluje RecordType.insulin a insulinDose!=null ze state.items. Předává skupinám podobných záznamů téhož pera.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-ff9712bad17a81ca"></a>
### `_RecordHistoryViewState._seznam.@builder:1.@map:1`

**ID:** `SYMBOL-ff9712bad17a81ca` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:736`

```dart
(it)
```

Vybalí dávkový řádek po ověřeném filtru.

**Vstupy, výsledek, účinky a meze:** Vrací it.insulinDose!; nečte další data. Vstup 90s klasifikace pera.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-188bf238d4339d6a"></a>
### `_RecordHistoryViewState._seznam.@builder:1.@where:2`

**ID:** `SYMBOL-188bf238d4339d6a` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:742`

```dart
(it)
```

Vybere dávkové položky s neprázdným řádkem pro zvýraznění.

**Vstupy, výsledek, účinky a meze:** Kontroluje RecordType.insulin a insulinDose!=null ze state.items. Předává kontrole ručního/perového dvojího zápisu.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-1414b4ae57cb6daa"></a>
### `_RecordHistoryViewState._seznam.@builder:1.@map:2`

**ID:** `SYMBOL-1414b4ae57cb6daa` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:744`

```dart
(it)
```

Vybalí dávkový řádek po ověřeném filtru.

**Vstupy, výsledek, účinky a meze:** Vrací it.insulinDose!; nečte další data. Vstup 30min porovnání ruční/pero.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-87c94148bb69366d"></a>
### `_RecordHistoryViewState._seznam.@builder:1.@separatorBuilder:1`

**ID:** `SYMBOL-87c94148bb69366d` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:752`

```dart
(_, __)
```

Vloží vizuální oddělovač řádků seznamu.

**Vstupy, výsledek, účinky a meze:** Const Divider výšky 1 a levého odsazení 56; bez přístupu k údajům, indexy ignoruje.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-8fd014d6eb747d10"></a>
### `_RecordHistoryViewState._seznam.@builder:1.@itemBuilder:1`

**ID:** `SYMBOL-8fd014d6eb747d10` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:753`

```dart
(ctx, i)
```

Vybere šedý souhrn prostřiků nebo konkrétní záznam.

**Vstupy, výsledek, účinky a meze:** Při přidaném souhrnu je index 0 SkryteProstrikyRadek, ostatní index odečte 1. RecordTile dostává záměry, obě mapy dvojic, značky a callback jejich obnovy. Samotné posunutí indexu nemění pořadí zdravotních záznamů.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-primes-show-temporary"></a>
<a id="symbol-d18bc8176032c1cc"></a>
### `_RecordHistoryViewState._seznam.@builder:1.@itemBuilder:1.@onZobrazit:1`

**ID:** `SYMBOL-d18bc8176032c1cc` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:757`

```dart
()
```

Dočasně odkryje prostřiky v Deníku.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-PRIMES-SHOW-TEMPORARY: setState true. Platí jen do následné změny záložky, neukládá preferenci.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-2e58ae2a335cd2ff"></a>
### `_RecordHistoryViewState._seznam.@builder:1.@itemBuilder:1.@onZobrazit:1.@setState:1`

**ID:** `SYMBOL-2e58ae2a335cd2ff` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:757`

```dart
()
```

Zapne stav dočasného odkrytí prostřiků.

**Vstupy, výsledek, účinky a meze:** Přiřadí true do _prostrikyDocasne; trvalý notifier i isPrime řádků zůstanou beze změny.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-ef67607d614692b4"></a>
### `_FiltersBar`

**ID:** `SYMBOL-ef67607d614692b4` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:802`

```dart
class _FiltersBar
```

Drží aktuální stav a Cubit pro přepínání typů a poznámky.

**Vstupy, výsledek, účinky a meze:** Stateless widget bez vlastní kopie filtrů; každé klepnutí deleguje do Cubitu.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-1171e431beadf0d0"></a>
### `_FiltersBar.new`

**ID:** `SYMBOL-1171e431beadf0d0` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:805`

```dart
const _FiltersBar({required this.state, required this.cubit})
```

Převezme povinný state a cubit pro lištu filtrů.

**Vstupy, výsledek, účinky a meze:** Const konstruktor, bez načtení a zápisu. Aktuální zvýraznění je odvozené ze state.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-efc42a730a5bbd8c"></a>
### `_FiltersBar.build`

**ID:** `SYMBOL-efc42a730a5bbd8c` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:807`

```dart
Widget build(BuildContext context)
```

Sestaví vodorovně posuvnou nabídku sedmi typů a poznámky.

**Vstupy, výsledek, účinky a meze:** Inzulin,jídla,rescue,tlak,HbA1c,váha,ruční glykémie mají vlastní aktivní příznaky. Poznámka přímo volá toggleNoteOnly. Filtry neovlivňují skutečné uložení či odstranění záznamu.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-filter-insulin"></a>
<a id="symbol-5fc9859af797a711"></a>
### `_FiltersBar.build.@onTap:1`

**ID:** `SYMBOL-5fc9859af797a711` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:819`

```dart
()
```

Přepne zahrnutí typu insulin do načtení Deníku.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-FILTER-INSULIN: cubit.toggleFilter(RecordType.insulin). Nezasahuje přímo do jednotlivého řádku ani nemění jeho druh.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-filter-meal"></a>
<a id="symbol-9019f37a6bf648be"></a>
### `_FiltersBar.build.@onTap:2`

**ID:** `SYMBOL-9019f37a6bf648be` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:825`

```dart
()
```

Přepne zahrnutí typu meal do načtení Deníku.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-FILTER-MEAL: cubit.toggleFilter(RecordType.meal). Nezasahuje přímo do jednotlivého řádku ani nemění jeho druh.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-filter-rescue"></a>
<a id="symbol-c2a2f8b134fce1ba"></a>
### `_FiltersBar.build.@onTap:3`

**ID:** `SYMBOL-c2a2f8b134fce1ba` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:831`

```dart
()
```

Přepne zahrnutí typu rescue do načtení Deníku.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-FILTER-RESCUE: cubit.toggleFilter(RecordType.rescue). Nezasahuje přímo do jednotlivého řádku ani nemění jeho druh.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-filter-bloodpressure"></a>
<a id="symbol-ea9b966f1f9d469f"></a>
### `_FiltersBar.build.@onTap:4`

**ID:** `SYMBOL-ea9b966f1f9d469f` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:837`

```dart
()
```

Přepne zahrnutí typu bloodPressure do načtení Deníku.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-FILTER-BLOODPRESSURE: cubit.toggleFilter(RecordType.bloodPressure). Nezasahuje přímo do jednotlivého řádku ani nemění jeho druh.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-filter-hba1c"></a>
<a id="symbol-92e5770a264d1a4c"></a>
### `_FiltersBar.build.@onTap:5`

**ID:** `SYMBOL-92e5770a264d1a4c` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:843`

```dart
()
```

Přepne zahrnutí typu hba1c do načtení Deníku.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-FILTER-HBA1C: cubit.toggleFilter(RecordType.hba1c). Nezasahuje přímo do jednotlivého řádku ani nemění jeho druh.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-filter-weight"></a>
<a id="symbol-14824a07c00ed53a"></a>
### `_FiltersBar.build.@onTap:6`

**ID:** `SYMBOL-14824a07c00ed53a` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:849`

```dart
()
```

Přepne zahrnutí typu weight do načtení Deníku.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-FILTER-WEIGHT: cubit.toggleFilter(RecordType.weight). Nezasahuje přímo do jednotlivého řádku ani nemění jeho druh.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-filter-manualglucose"></a>
<a id="symbol-fe18fb2ce6bdca7b"></a>
### `_FiltersBar.build.@onTap:7`

**ID:** `SYMBOL-fe18fb2ce6bdca7b` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:856`

```dart
()
```

Přepne zahrnutí typu manualGlucose do načtení Deníku.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-FILTER-MANUALGLUCOSE: cubit.toggleFilter(RecordType.manualGlucose). Nezasahuje přímo do jednotlivého řádku ani nemění jeho druh.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-c8eccd22b274ef5f"></a>
### `_DatePresets`

**ID:** `SYMBOL-c8eccd22b274ef5f` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:872`

```dart
class _DatePresets
```

Zprostředkuje časové předvolby a vlastní rozsah seznamu.

**Vstupy, výsledek, účinky a meze:** Stateless widget nese state/cubit; význam načítacího období vlastní Cubit. Zde vybírá hodnoty 1,3,7,14,30 nebo kalendář.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-aa86ca3e574d0b40"></a>
### `_DatePresets.new`

**ID:** `SYMBOL-aa86ca3e574d0b40` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:875`

```dart
const _DatePresets({required this.state, required this.cubit})
```

Převezme stav období a ovladač Deníku.

**Vstupy, výsledek, účinky a meze:** Const konstruktor bez změny vybraného rozsahu.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-e7051415649ea953"></a>
### `_DatePresets.build`

**ID:** `SYMBOL-e7051415649ea953` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:877`

```dart
Widget build(BuildContext context)
```

Vykreslí pět předvoleb a akci vlastního rozsahu.

**Vstupy, výsledek, účinky a meze:** Při presetDays0 ukazuje vlastní od–do bez roku, jinak text Vlastní. Akce otevírá kalendář; sama nepočítá hranice databázového dotazu.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-range-open"></a>
<a id="symbol-6342d71314092013"></a>
### `_DatePresets.build.@onPressed:1`

**ID:** `SYMBOL-6342d71314092013` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:897`

```dart
()
```

Otevře kalendář vlastního období.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-RANGE-OPEN: deleguje _pickRange(context); výběr probíhá asynchronně.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-b398994c56f972e7"></a>
### `_DatePresets._presetChip`

**ID:** `SYMBOL-b398994c56f972e7` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:904`

```dart
Widget _presetChip(BuildContext context, String label, int days)
```

Vytvoří jeden čip období se správným aktivním stavem.

**Vstupy, výsledek, účinky a meze:** selected je state.presetDays==days, label dodá volající. Přes setPreset vyvolá změnu až po klepnutí.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-range-preset"></a>
<a id="symbol-f3e9aa999f1102a3"></a>
### `_DatePresets._presetChip.@onTap:1`

**ID:** `SYMBOL-f3e9aa999f1102a3` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:911`

```dart
()
```

Předá zvolený počet dní do Cubitu.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-RANGE-PRESET: cubit.setPreset(days). Nepočítá lokální půlnoc v callbacku.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-8ddf09dd00937127"></a>
### `_DatePresets._pickRange`

**ID:** `SYMBOL-8ddf09dd00937127` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:916`

```dart
Future<void> _pickRange(BuildContext context)
```

Vyžádá vlastní období v posledních 365 dnech a předá výsledek.

**Vstupy, výsledek, účinky a meze:** firstDate=nyní−365dnů,lastDate=nyní, počáteční výběr přes ořezávací helper. Null nic nemění, nenull setCustomRange(start,end). Po await nemá mounted guard; nepřidává zde konec dne ani nevyhodnocuje síť.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-1d0fd39dc114fc3f"></a>
### `_DatePresets._fmtDate`

**ID:** `SYMBOL-1d0fd39dc114fc3f` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:938`

```dart
static String _fmtDate(DateTime d)
```

Vytiskne datum vlastní předvolby jako den.měsíc.

**Vstupy, výsledek, účinky a meze:** Bez roku a bez časového převodu; používá přímo komponenty d.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-970f5cefabe28965"></a>
### `_RecordTile`

**ID:** `SYMBOL-970f5cefabe28965` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:943`

```dart
class _RecordTile
```

Vykresluje jeden typ záznamu a otevírá jeho opravy a návaznosti.

**Vstupy, výsledek, účinky a meze:** Stateless třída nese item, mapy záměrů a obou druhů dvojic, značky prostřiků a callback obnovy. Zdravotní změny deleguje DAO/Cubitu. Jednotlivé editory mají rozdílné validace, časová okna i následný sync; nelze je popsat jako jednotný formulář.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-e74dbc3cffd94532"></a>
### `_RecordTile.new`

**ID:** `SYMBOL-e74dbc3cffd94532` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:961`

```dart
const _RecordTile({
    required this.item,
    required this.zameryVazby,
    required this.dvojicePera,
    required this.znackyProstriku,
    required this.onZmenaProstriku,
    this.dvojiZapis = const <int, int>{},
  })
```

Uloží záznam a pomocné mapy pro jeho zobrazení.

**Vstupy, výsledek, účinky a meze:** Povinné item,zameryVazby,dvojicePera,znackyProstriku,onZmenaProstriku; dvojiZapis má prázdný výchozí map. Nevaliduje, zda položka opravdu obsahuje správný nenull payload pro svůj type.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-0f1e02e9c3195d3b"></a>
### `_RecordTile.build`

**ID:** `SYMBOL-0f1e02e9c3195d3b` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:970`

```dart
Widget build(BuildContext context)
```

Vybere dlaždici podle sedmi variant RecordType.

**Vstupy, výsledek, účinky a meze:** Pro jednotlivé typy používá nenull payload přes !; ruční glykémii deleguje widgetu `RucniGlykemieDlazdice` a předá mu callback [`onZmeneno`](rucni-glykemie-historie-editor.md#symbol-d8e5f6a9a7bf91f5): po úpravě nebo smazání měření znovu načte Deník (`loadData` Cubitu) a spustí synchronizaci na pozadí (`_spustitSyncNaPozadi`). Vrací dlaždici přímo, bez gesto-mazání Dismissible. Záporný či neúplný stav payloadu zde nemá fallback.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).
