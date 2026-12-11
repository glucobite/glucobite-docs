# Reference celého detailu katalogového jídla

[Reference](../README.md) · [Technický průchod](../../technika/detail-jidla.md) · [Návod](../../uzivatel/detail-jidla.md)

100 karet celého FoodDetailPage. 74 kontrol vybraných původních řídicích metod s explicitními RAM náhradami; dalších 19 kontrol původních serverových validačních tříd. Vizuální metody staticky, bez telefonu, sítě, skutečných dat či klinického ověření.

## Modul `mobile/lib/presentation/pages/food_detail/food_detail_page.dart`

<a id="symbol-64c197570bc6edf6"></a>
### `ulozitJidloKatalogu`

**ID:** `SYMBOL-64c197570bc6edf6` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:28`

```dart
Future<void> ulozitJidloKatalogu({
  required AppDatabase db,
  required int mealId,
  required MealsTableCompanion zmeny,
})
```

Předává úpravu katalogového jídla společnému ukládacímu helperu s podporou AI původu.

**Vstupy, výsledek, účinky a meze:** AppDatabase, lokální mealId a MealsTableCompanion se beze změny předají ulozitUpravuJidlaKatalogu. Vrací jeho Future\<void>, takže chyby propaguje. Místní zápis/frontu a přechod ai→manual při změně výživy řeší navazující helper popsaný samostatně; tento obal nepřidává transakci ani síť.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-37b7071485d0f3fb"></a>
### `FoodDetailPage`

**ID:** `SYMBOL-37b7071485d0f3fb` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:42`

```dart
class FoodDetailPage
```

Otevírá editaci jedné místní katalogové položky s fotografií a historií.

**Vstupy, výsledek, účinky a meze:** StatefulWidget se vstupním lokálním mealId používá katalog při otevření řádku. Obsahuje kartu vlastností, serverovou kartu pozdního vzestupu při nenull serverId a lokální historii. Nejde o editor konkrétního snědení; ten se otevře až z řádku historie.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-e58281123f3e7552"></a>
### `FoodDetailPage.new`

**ID:** `SYMBOL-e58281123f3e7552` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:52`

```dart
const FoodDetailPage({super.key, required this.mealId})
```

Naváže detail na lokální identitu katalogového jídla.

**Vstupy, výsledek, účinky a meze:** Povinný int mealId je klíč Drift katalogu, volitelný key identita widgetu. Konstruktor neověřuje existenci ani kladnost a nic nečte; načítání začne ve State.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-9ff4d62cb0e478ba"></a>
### `FoodDetailPage.createState`

**ID:** `SYMBOL-9ff4d62cb0e478ba` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:57`

```dart
State<FoodDetailPage> createState()
```

Založí samostatný editační stav při otevření detailu.

**Vstupy, výsledek, účinky a meze:** Vrací nový _FoodDetailPageState s vlastními kontroléry, příznaky a pozdějším načtením. Sám neprovádí databázový dotaz.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-f1bb3bba0c324273"></a>
### `_FoodDetailPageState`

**ID:** `SYMBOL-f1bb3bba0c324273` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:61`

```dart
class _FoodDetailPageState
```

Řídí načtení, editaci a uložení místního jídla, fotografie a potvrzení AI původu.

**Vstupy, výsledek, účinky a meze:** Vlastní čtyři hlavní textové kontroléry, pět výživových kontrolérů, kopii jídla, cestu fotografie, kategorii, oblíbenost, dirty/loading a jednorázový příznak kontroly rozdílu. Služby získává přes getIt. Nemá vlastní serializaci save ani ochranu změny účtu; child karta pozdního vzestupu a historie mají vlastní stavy.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-2c67cfede98ea343"></a>
### `_FoodDetailPageState.initState`

**ID:** `SYMBOL-2c67cfede98ea343` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:77`

```dart
void initState()
```

Zahájí načtení jídla při vytvoření detailu.

**Vstupy, výsledek, účinky a meze:** Po super.initState zavolá _load bez await nebo lokálního catch. Chyba databáze či fotografie proto nemá zde převedení na chybovou stránku; samostatné testy _load dokládají ponechané načítání.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-d4668db778a35b40"></a>
### `_FoodDetailPageState.dispose`

**ID:** `SYMBOL-d4668db778a35b40` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:83`

```dart
void dispose()
```

Uvolní všechny vlastněné textové kontroléry.

**Vstupy, výsledek, účinky a meze:** Uvolní name, portion, unit, carbs a pět kontrolérů MakraKontrolery, pak super.dispose. Probíhající síťové/fotografické nebo databázové operace tím neruší; následné metody hlídají mounted jen na svých místech.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-7ef13646137cad00"></a>
### `_FoodDetailPageState._load`

**ID:** `SYMBOL-7ef13646137cad00` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:93`

```dart
Future<void> _load()
```

Načte místní položku a fotografii, naplní editor a jednou nabídne vyřešení rozdílu proti serveru.

**Vstupy, výsledek, účinky a meze:** Nejprve await mealDao.getById(widget.mealId), potom FoodPhotoService.getPhotoPath i při nenalezeném jídle. Po mounted nastaví _meal/_photoPath; existující položkou přepíše všechna pole a příznaky oblíbenosti/kategorie, ukončí loading a await _zeptatNaRozdilSeServerem. Nemá catch; chyba čtení ponechá předchozí stav. Samo nemaže dirty. Opětovné načtení může přepsat rozepsaný text.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-112d810a0cf63725"></a>
### `_FoodDetailPageState._load.@setState:1`

**ID:** `SYMBOL-112d810a0cf63725` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:98`

```dart
()
```

Přenese načtené jídlo a fotografii do editačního stavu.

**Vstupy, výsledek, účinky a meze:** Zapíše _meal a _photoPath; při nenull jídle naplní čtyři hlavní texty, makra, oblíbenost a kategorii. Porci a sacharidy formátuje toString, nullable sacharidy na prázdné. Loading nastaví false i při nenalezeném jídle; dirty nemění.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-316140aa2f3fb962"></a>
### `_FoodDetailPageState._zeptatNaRozdilSeServerem`

**ID:** `SYMBOL-316140aa2f3fb962` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:117`

```dart
Future<void> _zeptatNaRozdilSeServerem()
```

Nabídne katalogový konflikt nejvýše jednou během života tohoto detailu.

**Vstupy, výsledek, účinky a meze:** Při již zkontrolováno, null jídle nebo unmounted nic nedělá. Příznak nastaví před await zeptatSeNaRozdilyKatalogu(jenJidlo:lokálníID). Při rozhodnuto=true a mounted znovu načte detail; příznak zabrání opakovanému dialogu. Zůstane nastavený i při zrušení nebo výjimce dialogu.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-be554f882b9c930b"></a>
### `_FoodDetailPageState._markDirty`

**ID:** `SYMBOL-be554f882b9c930b` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:129`

```dart
void _markDirty()
```

Označí editor jako změněný a vždy přepočte zobrazení validace.

**Vstupy, výsledek, účinky a meze:** Každé volání setState nastaví dirty=true, i pokud už byl true. Volají textová pole, výživový formulář, kategorie a oblíbenost; fotografie používá samostatnou cestu.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-c36856f7866fa168"></a>
### `_FoodDetailPageState._markDirty.@setState:1`

**ID:** `SYMBOL-c36856f7866fa168` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:132`

```dart
()
```

Zapne příznak neuložených změn při editační události.

**Vstupy, výsledek, účinky a meze:** Bez porovnání s původní hodnotou nastaví _dirty=true. Vrácení textu na původní hodnotu tedy samo nezruší nabídku uložení.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-6d27b16a6222e359"></a>
### `_FoodDetailPageState._porceChyba`

**ID:** `SYMBOL-6d27b16a6222e359` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:135`

```dart
String? get _porceChyba
```

Vrátí chybu zápisu výchozí porce.

**Vstupy, výsledek, účinky a meze:** Deleguje chybaLokalizovanehoCisla pro aktuální text, bez povolení prázdné/nuly. Ověří kladné konečné číslo, ale nikoli serverové meze 0.01–2000. Čte se při kreslení i podmínce uložení.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-b00e0a4882d5cd0b"></a>
### `_FoodDetailPageState._sacharidyChyba`

**ID:** `SYMBOL-b00e0a4882d5cd0b` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:138`

```dart
String? get _sacharidyChyba
```

Vrátí chybu nepovinných gramů sacharidů.

**Vstupy, výsledek, účinky a meze:** Používá stejný parser s prazdnePovoleno=true a nulaPovolena=true. Neznámé i známá 0 jsou platné; nesmyslný neprázdný text ne. Nekontroluje serverové maximum ani osobní profilový strop.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-838cf21b03cfa055"></a>
### `_FoodDetailPageState._vstupyPlatne`

**ID:** `SYMBOL-838cf21b03cfa055` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:146`

```dart
bool get _vstupyPlatne
```

Určí numerickou podmínku dostupnosti tlačítek uložení.

**Vstupy, výsledek, účinky a meze:** True právě bez chyby porce/sacharidů a při nenull validované pětici maker. Jméno, délku jednotky a serverové oborové rozsahy hlavních polí nekontroluje. _save má zvlášť tichou kontrolu prázdného jména.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-df40404ac6770fcd"></a>
### `_FoodDetailPageState._save`

**ID:** `SYMBOL-df40404ac6770fcd` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:151`

```dart
Future<void> _save()
```

Předá úplnou úpravu místní položky do fronty a po úspěchu obnoví editor.

**Vstupy, výsledek, účinky a meze:** Bez jídla, s prázdným trim názvem nebo neplatnými čísly se tiše vrátí. Trimuje jednotku, prázdnou nahradí ks; zachová nullable sacharidy/makra, kategorii, oblíbenost a přidá DateTime.now. Await ulozitJidloKatalogu, případně spustí registrovaný SyncService bez čekání; poté mounted→dirtyfalse, hláška Uloženo na 2s, await_load. Bez busy guardu a lokálního catch. Zápis může uspět před chybou reload, novější editace za letu může být přepsána.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-f69ca88adae00d21"></a>
### `_FoodDetailPageState._save.@then:1`

**ID:** `SYMBOL-f69ca88adae00d21` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:190`

```dart
(_)
```

Neprovádí další akci po úspěchu asynchronně spuštěné synchronizace.

**Vstupy, výsledek, účinky a meze:** Ignoruje výsledek SyncService.sync a vrací void; úspěch synchronizace není podmínkou místní hlášky Uloženo.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-0368b23e1522d147"></a>
### `_FoodDetailPageState._save.@onError:1`

**ID:** `SYMBOL-0368b23e1522d147` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:191`

```dart
(Object e)
```

Zaznamená chybu synchronizace spuštěné po uložení.

**Vstupy, výsledek, účinky a meze:** Object e vypíše debugPrint s prefixem FoodDetail. Nepřepisuje formulář, nezobrazuje vlastní chybu a neruší dřívější místní uložení/frontu.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-2f57c27836e9a645"></a>
### `_FoodDetailPageState._save.@setState:1`

**ID:** `SYMBOL-2f57c27836e9a645` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:196`

```dart
()
```

Skryje nabídku uložení po dokončení ukládacího helperu.

**Vstupy, výsledek, účinky a meze:** Nastaví dirty=false bez kontroly, zda uživatel během await mezitím něco dalšího změnil. Následný _load přepíše editor uloženými hodnotami.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-208a673fa1759f2e"></a>
### `_FoodDetailPageState._changePhoto`

**ID:** `SYMBOL-208a673fa1759f2e` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:209`

```dart
Future<void> _changePhoto()
```

Nabídne fotoaparát, galerii nebo odstranění a uloží vybranou fotografii katalogu.

**Vstupy, výsledek, účinky a meze:** Spodní panel vrací _PhotoAction; null/unmounted končí. Remove volá _removePhoto mimo try fotografie. Camera/gallery volají FoodPhotoService.pickAndSave s lokálním ID; nenull cestu await zařadí do fotografické fronty a po mounted zobrazí. Chyba výběru/uložení zobrazí foodDetailPhotoError s textem výjimky. Zrušení pickeru zachová starou cestu. Neoznačuje dirty hlavního formuláře ani hned nespouští sync.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="ui-25d38d538c5004eb"></a>

**Místo otevření (spodní panel)** `UI-25d38d538c5004eb` · `showModalBottomSheet` · `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:211`: změna fotografie v detailu jídla otevře spodní panel s volbami „Vyfotit“, „Z galerie“ a, pokud jídlo fotku má, „Odebrat foto“. Odebrání fotku smaže; fotoaparát nebo galerie novou fotku uloží, zařadí ji do fronty nahrání a zobrazí. Zavření panelu nic nezmění.

<a id="symbol-b272269ea0c4417e"></a>
### `_FoodDetailPageState._changePhoto.@builder:1`

**ID:** `SYMBOL-b272269ea0c4417e` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:217`

```dart
(ctx)
```

Sestaví nabídku zdrojů fotografie v bezpečné ploše spodního panelu.

**Vstupy, výsledek, účinky a meze:** Vždy nabízí Vyfotit a Z galerie; Odebrat foto pouze při nenull _photoPath. Volba zavírá panel s enumem, vlastní picker se spustí až v rodičovské metodě. Ze zdroje ověřeno, bez nativního renderu.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-1b2311d9e88ef3cb"></a>
### `_FoodDetailPageState._changePhoto.@builder:1.@onTap:1`

**ID:** `SYMBOL-1b2311d9e88ef3cb` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:227`

```dart
()
```

Vrátí volbu fotoaparátu z panelu fotografie.

**Vstupy, výsledek, účinky a meze:** Navigator.pop nad kontextem panelu s _PhotoAction.camera. Samotné klepnutí ještě neukládá soubor.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-c0c22d9441dface0"></a>
### `_FoodDetailPageState._changePhoto.@builder:1.@onTap:2`

**ID:** `SYMBOL-c0c22d9441dface0` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:235`

```dart
()
```

Vrátí volbu galerie z panelu fotografie.

**Vstupy, výsledek, účinky a meze:** Navigator.pop nad kontextem panelu s _PhotoAction.gallery; následný výběr může být zrušen.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-4ece93da2cbf1f39"></a>
### `_FoodDetailPageState._changePhoto.@builder:1.@onTap:3`

**ID:** `SYMBOL-4ece93da2cbf1f39` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:244`

```dart
()
```

Vrátí požadavek odebrání aktuální fotografie.

**Vstupy, výsledek, účinky a meze:** Navigator.pop s _PhotoAction.remove. Tato volba nemá další potvrzovací dialog a vede na stejnou metodu jako dlouhé podržení fotografie.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-576f0464f750acc4"></a>
### `_FoodDetailPageState._changePhoto.@setState:1`

**ID:** `SYMBOL-576f0464f750acc4` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:274`

```dart
()
```

Zobrazí nově uloženou místní cestu fotografie.

**Vstupy, výsledek, účinky a meze:** Nastaví _photoPath po nenull výsledku pickeru, pokusu o zápis fronty a mounted kontrole. Nedokládá nahrání fotografie na server.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-49d682859c0d4ccf"></a>
### `_FoodDetailPageState._removePhoto`

**ID:** `SYMBOL-49d682859c0d4ccf` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:287`

```dart
Future<void> _removePhoto()
```

Odstraní místní fotografii a pokusí se zařadit její odstranění na serveru.

**Vstupy, výsledek, účinky a meze:** Await FoodPhotoService.removePhoto s lokálnímID proběhne mimo catch. Potom, pokud je služba registrovaná, await registerPendingDelete; její chyby jsou potlačené. Po mounted vyprázdní _photoPath. Místní chyba uniká, chyba fronty se uživateli nehlásí. Žádné okamžité spuštění synchronizace.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-40a690afbc6afddf"></a>
### `_FoodDetailPageState._removePhoto.@setState:1`

**ID:** `SYMBOL-40a690afbc6afddf` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:299`

```dart
()
```

Vrátí avatar k zástupné ikoně po místním odstranění.

**Vstupy, výsledek, účinky a meze:** Nastaví _photoPath=null po pokusu o frontu, i když tento pokus selhal. Nezaručuje smazání serverové fotografie.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-fcb1e90672345fb1"></a>
### `_FoodDetailPageState._enqueueCatalogPhotoUpload`

**ID:** `SYMBOL-fcb1e90672345fb1` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:302`

```dart
Future<void> _enqueueCatalogPhotoUpload(String path)
```

Pokusí se připravit místní fotografii k pozdějšímu uploadu.

**Vstupy, výsledek, účinky a meze:** String path předá registrované MealCatalogPhotoSyncService.registerPendingUpload s lokálním mealId. Chybějící registrace i výjimka znamenají tichý návrat. Await této metody čeká na pokus o frontu, ne na síťový upload; případný pozdější backfill není touto metodou zaručen.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-1c19c0e237a22fad"></a>
### `_FoodDetailPageState.build`

**ID:** `SYMBOL-1c19c0e237a22fad` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:317`

```dart
Widget build(BuildContext context)
```

Sestaví stránku podle načítání, existence jídla a neuložených změn.

**Vstupy, výsledek, účinky a meze:** AppBar ukazuje uložený název nebo výchozí titulek a při dirty tlačítko Uložit, povolené jen numerickou podmínkou. Body: spinner / Jídlo nenalezeno / karty jídla, pozdního vzestupu při serverId!=null a historie. Nekontroluje serverId>0. Nemá vlastní potvrzení odchodu s neuloženými změnami, chybu načítání ani tlačítko retry.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-498e4659510e00e5"></a>
### `_FoodDetailPageState._buildFoodCard`

**ID:** `SYMBOL-498e4659510e00e5` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:370`

```dart
Widget _buildFoodCard(AppLocalizations l10n)
```

Sestaví všechna editovatelná katalogová pole a související akce jídla.

**Vstupy, výsledek, účinky a meze:** Zdrojové štítky import/AI podmíněně podle uloženého source; AIpruh; kruhová fotografie 104 s tap a longpress; jméno, porce, jednotka, sacharidy, sdílená makra, kategorie, oblíbené. Dirty přidá dolní Uložit se stejnou podmínkou jako horní. Pole porce/sacharidů zobrazují parserové chyby. Kategorie a oblíbenost se projeví až hlavním uložením, fotografie samostatně.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-404e564f5ce03dfa"></a>
### `_FoodDetailPageState._buildFoodCard.@onChanged:1`

**ID:** `SYMBOL-404e564f5ce03dfa` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:462`

```dart
(id)
```

Změní vybranou kategorii a označí hlavní editor jako neuložený.

**Vstupy, výsledek, účinky a meze:** Nullable ID z _CategorySelector zapíše v setState a pak zavolá _markDirty. Ani výběr ani zrušení kategorie zde neukládá databázi.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-47b72c990148a1d5"></a>
### `_FoodDetailPageState._buildFoodCard.@onChanged:1.@setState:1`

**ID:** `SYMBOL-47b72c990148a1d5` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:463`

```dart
()
```

Převezme volbu nebo zrušení kategorie do stavu formuláře.

**Vstupy, výsledek, účinky a meze:** Nastaví _categoryId na předané nullable id; další dirty a uložení řeší okolní callback.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-4814749576058261"></a>
### `_FoodDetailPageState._buildFoodCard.@onChanged:2`

**ID:** `SYMBOL-4814749576058261` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:481`

```dart
(v)
```

Změní oblíbenost a nabídne její uložení.

**Vstupy, výsledek, účinky a meze:** Bool přepínače zapíše přes setState, poté _markDirty. Neprovádí okamžitou serverovou změnu.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-b5779ae79897eec6"></a>
### `_FoodDetailPageState._buildFoodCard.@onChanged:2.@setState:1`

**ID:** `SYMBOL-b5779ae79897eec6` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:482`

```dart
()
```

Převezme hodnotu přepínače oblíbenosti.

**Vstupy, výsledek, účinky a meze:** Zapíše _isFavorite=v; vlastní persistence nastane až v _save.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-1f45aeed4d51ff40"></a>
### `_FoodDetailPageState._aiPotvrzeni`

**ID:** `SYMBOL-1f45aeed4d51ff40` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:506`

```dart
Widget _aiPotvrzeni(AppLocalizations l10n)
```

Vykreslí původ AI hodnot a výslovné potvrzení uložených čísel člověkem.

**Vstupy, výsledek, účinky a meze:** Varovně zbarvený pruh s dlouhým popisem, nápovědou a Potvrdit hodnoty. Při dirty je onPressed=null a zobrazuje vysvětlení nejprve uložit. Pruh sám nic nepotvrzuje; volá se jen pro AIzdroj. Ze zdroje ověřeno, další helper byl dříve samostatně vykonán.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-ce644a5d20bbac47"></a>
### `_FoodDetailPageState._potvrditHodnotyAi`

**ID:** `SYMBOL-ce644a5d20bbac47` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:550`

```dart
Future<void> _potvrditHodnotyAi()
```

Vyžádá potvrzení člověkem a zavolá helper změny původu uložených hodnot.

**Vstupy, výsledek, účinky a meze:** Dialog ano/ne; jen true a mounted pokračuje na potvrditHodnotyAi(db,lokálníID). Při false výsledku helperu tiše končí. Po úspěchu spustí registrovaný sync bez čekání, mounted→toast a _load. Nemá vlastní dirty/busy guard ani catch; dirty omezuje pouze tlačítko. Čísla nemění tato metoda; transakční meze helperu jsou v potvrzeni-ai-hodnot.md.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="ui-b5e953970e6ff680"></a>

**Místo otevření (dialog)** `UI-b5e953970e6ff680` · `showDialog` · `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:552`: tlačítko „Potvrdit hodnoty“ (dostupné jen bez neuložených změn) otevře dialog „Potvrdit hodnoty?“ s volbami Zrušit a „Ano, zkontrolováno“. Jen „Ano“ zapíše potvrzení původu hodnot, spustí synchronizaci, ukáže „Hodnoty potvrzeny“ a detail znovu načte; Zrušit nebo zavření nic nemění.

<a id="symbol-7a53679ddb66ac59"></a>
### `_FoodDetailPageState._potvrditHodnotyAi.@builder:1`

**ID:** `SYMBOL-7a53679ddb66ac59` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:554`

```dart
(ctx)
```

Sestaví potvrzovací dialog kontroly AI hodnot.

**Vstupy, výsledek, účinky a meze:** Titulek, vysvětlení, systémově lokalizované Zrušit a potvrzení Ano, zkontrolováno s identifikačními klíči. Dialog sám nepřistupuje k databázi.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-46f7ac0df11c7864"></a>
### `_FoodDetailPageState._potvrditHodnotyAi.@builder:1.@onPressed:1`

**ID:** `SYMBOL-46f7ac0df11c7864` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:560`

```dart
()
```

Zruší potvrzování AI hodnot.

**Vstupy, výsledek, účinky a meze:** Zavře dialog s false; okolní metoda nepřejde k ukládacímu helperu.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-daef19303f6fd9c3"></a>
### `_FoodDetailPageState._potvrditHodnotyAi.@builder:1.@onPressed:2`

**ID:** `SYMBOL-daef19303f6fd9c3` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:565`

```dart
()
```

Vrátí výslovné přijetí kontroly AI hodnot.

**Vstupy, výsledek, účinky a meze:** Zavře dialog s true; až následná metoda provede místní změnu původu a frontu.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-80d7c1d70e5c97f1"></a>
### `_FoodDetailPageState._potvrditHodnotyAi.@then:1`

**ID:** `SYMBOL-80d7c1d70e5c97f1` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:581`

```dart
(_)
```

Ignoruje návratovou hodnotu úspěšné následné synchronizace.

**Vstupy, výsledek, účinky a meze:** Callback bez účinku na lokální potvrzení nebo UI; potvrzovací hláška nečeká na úspěch sítě.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-5f8a25fcbfd3dcd1"></a>
### `_FoodDetailPageState._potvrditHodnotyAi.@onError:1`

**ID:** `SYMBOL-5f8a25fcbfd3dcd1` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:582`

```dart
(Object e)
```

Zapíše diagnostiku selhané synchronizace potvrzení.

**Vstupy, výsledek, účinky a meze:** DebugPrint s výjimkou a prefixem FoodDetail; uživatelský výsledek místního helperu tím nemění.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-856372b449257312"></a>
### `_FoodDetailPageState._field`

**ID:** `SYMBOL-856372b449257312` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:598`

```dart
Widget _field({
    required TextEditingController controller,
    required String label,
    TextInputType? keyboardType,
    String? errorText,
  })
```

Sestaví jedno hlavní editační pole s jednotným vzhledem a označením změny.

**Vstupy, výsledek, účinky a meze:** Povinný kontrolér a label, volitelné keyboardType/errorText. Používá styl a obrys podle tématu; numerickou validaci samo nevykonává. Každá změna vyvolá _markDirty; jméno a jednotka zde nemají oborový validátor.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-6c6836da04951628"></a>
### `_FoodDetailPageState._field.@onChanged:1`

**ID:** `SYMBOL-6c6836da04951628` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:608`

```dart
(_)
```

Oznámí změnu hlavního textového pole.

**Vstupy, výsledek, účinky a meze:** Nový text čte rodič z kontroléru, callback argument ignoruje a volá _markDirty; žádný zápis sám.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-56b8d693d1f8f025"></a>
### `_DelayedAbsorptionCard`

**ID:** `SYMBOL-56b8d693d1f8f025` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:626`

```dart
class _DelayedAbsorptionCard
```

Vkládá serverovou deklaraci pozdního vzestupu do detailu katalogu.

**Vstupy, výsledek, účinky a meze:** StatefulWidget se serverovým mealServerId má samostatné načítání a ukládání; data této karty nepatří mezi místní pole hlavního tlačítka Uložit.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-9a6ffa859f567066"></a>
### `_DelayedAbsorptionCard.new`

**ID:** `SYMBOL-9a6ffa859f567066` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:645`

```dart
const _DelayedAbsorptionCard({required this.mealServerId})
```

Naváže kartu na serverové ID položky.

**Vstupy, výsledek, účinky a meze:** Povinné int mealServerId není místní Drift ID. Konstruktor číslo nevaliduje a nic neodesílá.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-44c66b0ab15ccc18"></a>
### `_DelayedAbsorptionCard.createState`

**ID:** `SYMBOL-44c66b0ab15ccc18` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:650`

```dart
State<_DelayedAbsorptionCard> createState()
```

Vytvoří nezávislý stav serverové karty.

**Vstupy, výsledek, účinky a meze:** Vrací nový _DelayedAbsorptionCardState; API se načte při jeho životním cyklu.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-74c3390ffdc81b7a"></a>
### `_DelayedAbsorptionCardState`

**ID:** `SYMBOL-74c3390ffdc81b7a` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:654`

```dart
class _DelayedAbsorptionCardState
```

Řídí načtení a úpravu deklarace a vysvětlení vztahu vůči měření.

**Vstupy, výsledek, účinky a meze:** Vlastní APIklienta z getIt\<ApiClient>().dio, view/loading/saving/failed, text minut, přepínač a editing. Nemá místní frontu, automatické retry ani account-generation guard. Neprovádí detekci nebo výpočet počtu jednotek.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-54ba0a30f0359dd8"></a>
### `_DelayedAbsorptionCardState.initState`

**ID:** `SYMBOL-54ba0a30f0359dd8` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:668`

```dart
void initState()
```

Zahájí čtení serverové karty při jejím vytvoření.

**Vstupy, výsledek, účinky a meze:** Po super spustí _load bez await; vnitřní _load vlastní chyby zachytává.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-ef30b1be4e83aa55"></a>
### `_DelayedAbsorptionCardState.dispose`

**ID:** `SYMBOL-ef30b1be4e83aa55` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:674`

```dart
void dispose()
```

Uvolní kontrolér minut po zániku karty.

**Vstupy, výsledek, účinky a meze:** Volá _delayCtrl.dispose a super; síťový požadavek aktivně neruší.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-f80dafcaa0ca2e54"></a>
### `_DelayedAbsorptionCardState._load`

**ID:** `SYMBOL-f80dafcaa0ca2e54` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:680`

```dart
Future<void> _load()
```

Načte sladěný pohled a při chybě kartu skryje.

**Vstupy, výsledek, účinky a meze:** GET používá widget.mealServerId bez portions a bez vlastního timeoutu. Po mounted zapíše view, vypne failed/loading a synchronizuje editor. Jakoukoli výjimku v try převádí na failed=true/loading=false; nezobrazuje text ani retry. Karta při failed vrací prázdný widget.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-ae9600f7d44aea7a"></a>
### `_DelayedAbsorptionCardState._load.@setState:1`

**ID:** `SYMBOL-ae9600f7d44aea7a` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:684`

```dart
()
```

Zapíše úspěšnou serverovou odpověď do karty a editoru.

**Vstupy, výsledek, účinky a meze:** Nastaví _view=v, _failed=false, _loading=false a _syncControllers(v); nezjišťuje, zda se během požadavku změnila identita účtu.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-20c2b4684b5d132d"></a>
### `_DelayedAbsorptionCardState._load.@setState:2`

**ID:** `SYMBOL-20c2b4684b5d132d` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:694`

```dart
()
```

Označí počáteční načtení jako neúspěšné.

**Vstupy, výsledek, účinky a meze:** Nastaví failed=true a loading=false; výsledný build skryje kartu. Nevyjadřuje tím nepřítomnost pozdního vzestupu.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-f77dc7df55cbf71e"></a>
### `_DelayedAbsorptionCardState._syncControllers`

**ID:** `SYMBOL-f77dc7df55cbf71e` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:701`

```dart
void _syncControllers(DelayedAbsorptionInfo v)
```

Připraví přepínač a text minut z deklarace nebo výsledného serverového pohledu.

**Vstupy, výsledek, účinky a meze:** Přepínač: declared.hasSecondRise??detected. Čas nezávisle: declared.delayMin??suggestedDelayMin, null→prázdné. Ruční false zůstáváfalse, ale čas může stále doplnit výsledný fallback. Přepisuje rozepsaný text, editing nemění.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-c984e04c1da71b50"></a>
### `_DelayedAbsorptionCardState._save`

**ID:** `SYMBOL-c984e04c1da71b50` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:707`

```dart
Future<void> _save({
    required bool? hasSecondRise,
    int? delayMin,
    bool acknowledge = false,
  })
```

Odešle deklaraci přímo na server a převezme nový sladěný pohled.

**Vstupy, výsledek, účinky a meze:** Nastaví saving=true; await set(serverID,hasSecondRise,delayMin,acknowledge). Po mounted aktualizuje view, saving=false, editing=false, kontroléry a hlášku 2s. Výjimka ponechá starý view/editor, zruší saving a zobrazí obecnou chybu. Nemá interní guard již probíhajícího ukládání; nesleduje novější editace ani identitu účtu.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-23c6c370dfbd18c7"></a>
### `_DelayedAbsorptionCardState._save.@setState:1`

**ID:** `SYMBOL-23c6c370dfbd18c7` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:713`

```dart
()
```

Vypne příslušná akční tlačítka během serverového požadavku.

**Vstupy, výsledek, účinky a meze:** saving=true mění build přepínače a akcí, ale samotné textové pole minut nemá enabled podle saving a může se dál měnit.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-5be63c8ba54381ee"></a>
### `_DelayedAbsorptionCardState._save.@setState:2`

**ID:** `SYMBOL-5be63c8ba54381ee` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:722`

```dart
()
```

Nahradí zobrazený serverový pohled a editor po úspěšném PUT.

**Vstupy, výsledek, účinky a meze:** Nastaví nový view, saving=false, editing=false a přepíše čas/přepínač. Novější rozepsaná změna během čekání není zachována.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-e16da03127c04126"></a>
### `_DelayedAbsorptionCardState._save.@setState:3`

**ID:** `SYMBOL-e16da03127c04126` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:736`

```dart
()
```

Obnoví akce po výjimce serverového ukládání.

**Vstupy, výsledek, účinky a meze:** Pouze saving=false; původní view a rozepsaná pole zůstanou pro opravu/opakování. Chyba odpovědi sama neprokazuje, že server neprovedl commit.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-9032999107f5a5b7"></a>
### `_DelayedAbsorptionCardState.build`

**ID:** `SYMBOL-9032999107f5a5b7` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:746`

```dart
Widget build(BuildContext context)
```

Vykreslí stav pozdního vzestupu, podpůrná data a samostatné ovládání deklarace.

**Vstupy, výsledek, účinky a meze:** Failed→SizedBox.shrink; jinak nadpis, štítek zdroje jen při view.detected, spinner nebo obsah. Obsah zahrnuje _conversation, _transparencyText, přepínač a podmíněné minuty. Bez deklarace a editace ukazuje Nezadáno. Clear jen při hasDeclaration, Uložit jen při editing; akce vypnuté při saving. Číselné pole samo neukazuje validační chybu a za saving zůstává editovatelné.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-99bc8e2c55c52433"></a>
### `_DelayedAbsorptionCardState.build.@callback:1`

**ID:** `SYMBOL-99bc8e2c55c52433` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:811`

```dart
(val)
```

Převezme ruční zapnutí nebo vypnutí pozdního vzestupu.

**Vstupy, výsledek, účinky a meze:** Pokud není saving, setState nastaví _hasSecondRise a _editing=true. I návrat k původní hodnotě ponechá editaci. Server se zatím nemění.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-58ad8f52ef3cc74b"></a>
### `_DelayedAbsorptionCardState.build.@callback:1.@setState:1`

**ID:** `SYMBOL-58ad8f52ef3cc74b` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:811`

```dart
()
```

Aktualizuje přepínač a stav rozepsané deklarace.

**Vstupy, výsledek, účinky a meze:** Zapíše val do _hasSecondRise a editing=true. Načasování a persistence zůstává v _saveEdit/_save.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-af344d5570ce8398"></a>
### `_DelayedAbsorptionCardState.build.@onChanged:1`

**ID:** `SYMBOL-af344d5570ce8398` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:823`

```dart
(_)
```

Označí změnu textu minut jako rozepsanou deklaraci.

**Vstupy, výsledek, účinky a meze:** Argument ignoruje, text je v kontroléru. Callback není během saving vypnutý; zavolá setState s editing=true.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-ec916ef0051498b9"></a>
### `_DelayedAbsorptionCardState.build.@onChanged:1.@setState:1`

**ID:** `SYMBOL-ec916ef0051498b9` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:823`

```dart
()
```

Zapne editaci po změně minut.

**Vstupy, výsledek, účinky a meze:** Nastaví pouze _editing=true. Nevaliduje vstup ani nechrání před pozdější odpovědí probíhajícího PUT.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-21b9c28ccf69802b"></a>
### `_DelayedAbsorptionCardState.build.@callback:2`

**ID:** `SYMBOL-21b9c28ccf69802b` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:852`

```dart
()
```

Odvolá ruční vyjádření k pozdnímu vzestupu.

**Vstupy, výsledek, účinky a meze:** Volá _save(hasSecondRise:null); defaultnull čas a acknowledgefalse. Je to vlastní serverová akce, nikoli jen vypnutí přepínače.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-266b817aa8597564"></a>
### `_DelayedAbsorptionCardState._saveEdit`

**ID:** `SYMBOL-266b817aa8597564` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:877`

```dart
void _saveEdit()
```

Převede text minut a spustí uložení ruční deklarace.

**Vstupy, výsledek, účinky a meze:** Trim + int.tryParse; neplatný/prázdný/desetinný text→null bez chybové zprávy. Při vypnutém přepínači pošle časnull bez ohledu na text. Záporné a mimo 20–300min předá serveru, který je odmítá. _save Future volá bez await; uvnitř je vlastní catch.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-544aae6bdb27bf7b"></a>
### `_DelayedAbsorptionCardState._sourceChip`

**ID:** `SYMBOL-544aae6bdb27bf7b` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:885`

```dart
Widget _sourceChip(AppLocalizations l10n, DelayedAbsorptionInfo v)
```

Nakreslí zdrojovou značku deklarace nebo měření.

**Vstupy, výsledek, účinky a meze:** Z _sourceLabel získá text; neznámý/null zdroj→prázdný widget. Jinak používá zaoblený obrys a accent barvy. Nadřazený build ho navíc volá jen při výsledném detected=true.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-a9bac1836a23d4cd"></a>
### `_DelayedAbsorptionCardState._sourceLabel`

**ID:** `SYMBOL-a9bac1836a23d4cd` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:907`

```dart
static String? _sourceLabel(AppLocalizations l10n, String? source)
```

Převede tři známé kódy původu na lokalizovaný text.

**Vstupy, výsledek, účinky a meze:** declared→zadali jste vy, detected→naměřila aplikace, both→vaše zadání i měření. Jiný kód/null→null. Neurčuje zdroj výpočtem.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-b9f6667490cfd614"></a>
### `_DelayedAbsorptionCardState._conversation`

**ID:** `SYMBOL-b9f6667490cfd614` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:920`

```dart
Widget? _conversation(AppLocalizations l10n, DelayedAbsorptionInfo v)
```

Vybere vysvětlující box shody či rozporu a případné akce.

**Vstupy, výsledek, účinky a meze:** agreement zobrazí zelené potvrzení jen při nenull měřeném čase; declaredOnly informační větu. conflictTiming použije oba časy, pokud existují, jinak obecné měření jev nevidí. conflictPresence text volí podle measured.detected??false. Ostatní status→null. Konfliktní akce vzniknou pouze podle needsUserDecision; serverový stav se tím nepřepočítává.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-9f50f1a10f4c67c5"></a>
### `_DelayedAbsorptionCardState._conflictActions`

**ID:** `SYMBOL-9f50f1a10f4c67c5` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:969`

```dart
List<Widget>? _conflictActions(
    AppLocalizations l10n,
    DelayedAbsorptionInfo v,
    int? measuredDelay,
  )
```

Nabídne ponechání ruční hodnoty nebo přijetí měření při nevyřešeném rozporu.

**Vstupy, výsledek, účinky a meze:** needsUserDecision=false→null, nikoli prázdná aktivní tlačítka. Jinak dvě akce vypnuté během saving. Obě posílají acknowledge=true; neprovádějí automatický přepis bez volby.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-e57a2f849109c195"></a>
### `_DelayedAbsorptionCardState._conflictActions.@callback:1`

**ID:** `SYMBOL-e57a2f849109c195` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:984`

```dart
()
```

Potvrdí, že uživatel po přečtení měření ponechává své zadání.

**Vstupy, výsledek, účinky a meze:** Volá _save s declared.hasSecondRise a declared.delayMin, acknowledge=true. Nullable větev může při nekonzistentním modelu znamenat odvolání deklarace; normální kontrakt dodává původní deklaraci.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-bf5236836f8eadda"></a>
### `_DelayedAbsorptionCardState._conflictActions.@callback:2`

**ID:** `SYMBOL-bf5236836f8eadda` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:998`

```dart
()
```

Převezme naměřenou přítomnost a čas jako nové zadání.

**Vstupy, výsledek, účinky a meze:** Volá _save s measured.detected??false a předaným measuredDelay, acknowledge=true. Nenahrazuje počet jednotek ručním číslem.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-5bd18f0ca600d916"></a>
### `_DelayedAbsorptionCardState._transparencyText`

**ID:** `SYMBOL-5bd18f0ca600d916` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1013`

```dart
String _transparencyText(AppLocalizations l10n, DelayedAbsorptionInfo v)
```

Vybere větu vysvětlující oporu v datech.

**Vstupy, výsledek, účinky a meze:** Nejvyšší prioritu má measured.detected a nenull frequency (i prázdný text). Jinak protocolsNeeded>0→počet/minimum; jinak počet protokolů, počet s druhou dávkou a occurrencesNeeded. Pole reason ani výsledné detected zde nerozhodují. Počty se nepřepočítávají.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-b0a919777ae89556"></a>
### `_DelayedAbsorptionCardState._noteBox`

**ID:** `SYMBOL-b0a919777ae89556` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1032`

```dart
Widget _noteBox({
    required Color color,
    required IconData icon,
    required String text,
    List<Widget>? actions,
  })
```

Sestaví společný vzhled vysvětlení s ikonou, textem a volitelnými tlačítky.

**Vstupy, výsledek, účinky a meze:** Povinné color/icon/text a nullable seznam akcí. Barva pozadíalpha0.14, obrys 0.55; plná šířka a text s akcemi pod ním. Bez datových nebo síťových účinků; vizuálně ověřeno jen čtením.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-8b3d48cfaf97db58"></a>
### `_PhotoCircle`

**ID:** `SYMBOL-8b3d48cfaf97db58` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1077`

```dart
class _PhotoCircle
```

Zobrazuje kruhový avatar katalogového jídla s fotografií nebo ikonou.

**Vstupy, výsledek, účinky a meze:** Nullable cesta a průměr; žádné vybírání, stahování či mazání souboru. V detailu průměr 104, konstruktor default 48.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-38a75a13f6227fad"></a>
### `_PhotoCircle.new`

**ID:** `SYMBOL-38a75a13f6227fad` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1080`

```dart
const _PhotoCircle({required this.path, this.diameter = 48})
```

Nastaví zdroj obrázku a velikost avatara.

**Vstupy, výsledek, účinky a meze:** Povinný nullable path, volitelný diameter=48. Neověřuje existenci souboru ani kladnost rozměru.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-f8d5eaacd6ca7f90"></a>
### `_PhotoCircle.build`

**ID:** `SYMBOL-f8d5eaacd6ca7f90` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1084`

```dart
Widget build(BuildContext context)
```

Vykreslí místní fotografii v kruhu nebo barevnou zástupnou ikonu.

**Vstupy, výsledek, účinky a meze:** Nenull path→FileImage a BoxFit.cover; null→gradient a ikona jídla velikosti 42%průměru, vždy obrys. Chybu dekódování/existence nenull souboru zde nezachytává error handler; null fallback není totéž co ošetření poškozené fotografie.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-f65186cafd14edf9"></a>
### `_CategorySelector`

**ID:** `SYMBOL-f65186cafd14edf9` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1121`

```dart
class _CategorySelector
```

Nabízí kategorie z místní databáze pro hlavní editor jídla.

**Vstupy, výsledek, účinky a meze:** StatelessWidget nese nullable selectedId a callback. Kategorie sleduje streamem, sám žádnou nevytváří ani nepřiděluje na serveru.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-6da4d335f24f5a52"></a>
### `_CategorySelector.new`

**ID:** `SYMBOL-6da4d335f24f5a52` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1123`

```dart
const _CategorySelector({required this.selectedId, required this.onChanged})
```

Předá aktuální kategorii a obsluhu její změny.

**Vstupy, výsledek, účinky a meze:** Povinné selectedId a onChanged; nullable ID znamená bez výběru. Volající vlastní stav a následné uložení.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-53e520078b0ca51a"></a>
### `_CategorySelector.build`

**ID:** `SYMBOL-53e520078b0ca51a` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1127`

```dart
Widget build(BuildContext context)
```

Připojí výběr k průběžnému seznamu místních kategorií.

**Vstupy, výsledek, účinky a meze:** Čte getIt\<AppDatabase>().mealCategoryDao.watchAll a lokalizaci; pod nadpisem Typ skládá StreamBuilder s kategoriemi. Nezavádí vlastní indikaci chyb streamu.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-cc2ee6826f72c095"></a>
### `_CategorySelector.build.@builder:1`

**ID:** `SYMBOL-cc2ee6826f72c095` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1141`

```dart
(ctx, snap)
```

Převede aktuální seznam kategorií na nabídku nebo vysvětlení prázdného začátku.

**Vstupy, výsledek, účinky a meze:** snap.data??[]; prázdno včetně chybového stavu bez dat→day1 nápověda. Neprázdné→Wrap kategorií; streamová chyba není odlišena od chybějících kategorií.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-945b04882a03d01f"></a>
### `_CategorySelector.build.@builder:1.@map:1`

**ID:** `SYMBOL-945b04882a03d01f` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1156`

```dart
(cat)
```

Vytvoří volitelný štítek jedné kategorie.

**Vstupy, výsledek, účinky a meze:** Text kombinuje category.icon a name, vybráno při shoděselectedId==id. Volba předává místní ID, nepřejmenovává kategorii.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-6a67467d0ea2d7c6"></a>
### `_CategorySelector.build.@builder:1.@map:1.@onSelected:1`

**ID:** `SYMBOL-6a67467d0ea2d7c6` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1162`

```dart
(sel)
```

Předá zapnutí nebo zrušení kategorie rodiči.

**Vstupy, výsledek, účinky a meze:** Při true volá onChanged(c.id), při false onChanged(null). Persistence je až v hlavním _save.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-3e1d4cceb1402ee6"></a>
### `_HistoryCard`

**ID:** `SYMBOL-3e1d4cceb1402ee6` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1174`

```dart
class _HistoryCard
```

Zobrazuje dohledané místní výskyty katalogového jídla.

**Vstupy, výsledek, účinky a meze:** StatefulWidget přijímá MealsTableData jako podklad ID a názvu. Historie je čtení lokálních událostí, nikoli serverový seznam všech protokolů nebo záznamů.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-777adcd5e269502a"></a>
### `_HistoryCard.new`

**ID:** `SYMBOL-777adcd5e269502a` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1176`

```dart
const _HistoryCard({required this.meal})
```

Předá aktuální katalogový řádek historii.

**Vstupy, výsledek, účinky a meze:** Povinný meal používá lokálníID, serverovéID a jméno. Sám nezahajuje dotaz; State ho spustí při initState.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-7019341291113719"></a>
### `_HistoryCard.createState`

**ID:** `SYMBOL-7019341291113719` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1179`

```dart
State<_HistoryCard> createState()
```

Založí stav s jedním načítacím Future historie.

**Vstupy, výsledek, účinky a meze:** Vrací nový _HistoryCardState. Změna vlastnosti meal na zachovaném State sama tento konstruktor znovu nevolá.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-e69be0b136f9230f"></a>
### `_HistoryCardState`

**ID:** `SYMBOL-e69be0b136f9230f` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1183`

```dart
class _HistoryCardState
```

Uchovává jednorázově spuštěný dotaz pro kartu historie.

**Vstupy, výsledek, účinky a meze:** Vlastní late Future<List\<VyskytJidla>>. Nemá didUpdateWidget, automatický refresh po přejmenování ani opětovný dotaz při návratu z události; nové otevření celého detailu založí nový stav.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-19367aa35259352f"></a>
### `_HistoryCardState.initState`

**ID:** `SYMBOL-19367aa35259352f` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1186`

```dart
void initState()
```

Spustí načtení historie právě při založení stavu.

**Vstupy, výsledek, účinky a meze:** Po super přiřadí _future=_loadOccurrences. Budoucí změny meal ani rodičovské _load tuto uloženou Future samy nezmění.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-0500dd0ee1dcc434"></a>
### `_HistoryCardState._loadOccurrences`

**ID:** `SYMBOL-0500dd0ee1dcc434` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1192`

```dart
Future<List<VyskytJidla>> _loadOccurrences()
```

Vybere výskyty jídla z nejvýše 500 nejnovějších místních událostí.

**Vstupy, výsledek, účinky a meze:** Await mealEventDao.getRecent(limit:500), teprve potom vyskytyJidlaVcetneNazvu s aktuálním widget.meal.id/serverId/name. Původní helper nejprve řadí shody identity, pak označené shody názvu. Starší výskyty za globálním limitem se nedohledávají. DAO chyba propaguje; UI ji neodlišuje od prázdného výsledku.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-7ec2f564971143d9"></a>
### `_HistoryCardState.build`

**ID:** `SYMBOL-7ec2f564971143d9` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1211`

```dart
Widget build(BuildContext context)
```

Vykreslí nadpis Historie, popis a výsledek uloženého Future.

**Vstupy, výsledek, účinky a meze:** FutureBuilder používá _future založené při init; renderer sám znovu nespouští dotaz. Výklad prázdna, řádků a označení zajišťuje builder.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-b8483a5085434a98"></a>
### `_HistoryCardState.build.@builder:1`

**ID:** `SYMBOL-b8483a5085434a98` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1240`

```dart
(context, snap)
```

Zobrazí čekání, prázdnou historii nebo všechny vrácené výskyty.

**Vstupy, výsledek, účinky a meze:** Do ConnectionState.done ukazuje spinner. Potom snap.data??[]; explicitní hasError větev chybí, takže neúspěšné načtení bez dat ukáže Zatím žádné výskyty. Jinak řádky s oddělovači a společným vysvětlením, pokud je některý jen podle názvu.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-664a4f8d6bb13bda"></a>
### `_HistoryCardState.build.@builder:1.@any:1`

**ID:** `SYMBOL-664a4f8d6bb13bda` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1268`

```dart
(v)
```

Zjistí, zda seznam potřebuje vysvětlení shody pouze názvem.

**Vstupy, výsledek, účinky a meze:** Vrací v.jenPodleNazvu pro any; prvnítrue stačí. Nemění zařazení řádků ani algoritmus dávky.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-aae0e2356db5c782"></a>
### `_OccurrenceRow`

**ID:** `SYMBOL-aae0e2356db5c782` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1287`

```dart
class _OccurrenceRow
```

Představuje jeden historický výskyt jídla s možností otevřít jeho událost.

**Vstupy, výsledek, účinky a meze:** Nese MealEventRow a bool jenPodleNazvu. Zobrazí čas, množství, poznámku, miniaturu a případný štítek; neumožňuje přímo měnit záznam.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-17cc4cdc74422de0"></a>
### `_OccurrenceRow.new`

**ID:** `SYMBOL-17cc4cdc74422de0` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1288`

```dart
const _OccurrenceRow({
    required this.occurrence,
    this.jenPodleNazvu = false,
  })
```

Připojí řádek ke konkrétní události a původu přiřazení.

**Vstupy, výsledek, účinky a meze:** Povinná occurrence, jenPodleNazvu defaultfalse. Výchozífalse samo nedokládá správnost přiřazení; tu určuje helper historie.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-df74974b32e8ad96"></a>
### `_OccurrenceRow.build`

**ID:** `SYMBOL-df74974b32e8ad96` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1297`

```dart
Widget build(BuildContext context)
```

Vykreslí místní čas výskytu, množství a indikaci názvové shody.

**Vstupy, výsledek, účinky a meze:** UTC eventTime převede toLocal, jiný DateTime ponechá; datum skládá pevněden.měsíc.rok a časHH:mm. Porci vypíše surovým toString, v současném kódu repozitáře ([v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)) mimo en s desetinnou čárkou přes `desetinnaCarkaVTextuUi`; poznámku připojí při nenull/neprázdné bez trim, omezí na 1 řádek s ellipsis. Štítek podle názvu podlebool a šipka vedou k detailu události. Není to změna časového pásma uložených dat.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-288ec0883415822d"></a>
### `_OccurrenceRow.build.@onTap:1`

**ID:** `SYMBOL-288ec0883415822d` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1306`

```dart
()
```

Otevře historickou jídelní událost z řádku.

**Vstupy, výsledek, účinky a meze:** Navigator.push nad místním kontextem s MaterialPageRoute\<void>. Nevolá helper root navigace a neobnovuje Future historie po návratu.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-4fed917c7267b7a7"></a>
### `_OccurrenceRow.build.@onTap:1.@builder:1`

**ID:** `SYMBOL-4fed917c7267b7a7` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1310`

```dart
(_)
```

Vytvoří detail vybrané jídelní události pro navigaci.

**Vstupy, výsledek, účinky a meze:** MealOccurrencePage dostane occurrence beze změny; aktuální katalog se tím neukládá.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-5b2bb59e01e94cc5"></a>
### `_OccurrenceLeading`

**ID:** `SYMBOL-5b2bb59e01e94cc5` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1369`

```dart
class _OccurrenceLeading
```

Zobrazuje miniaturu fotografie konkrétního výskytu, odlišnou od fotografie katalogu.

**Vstupy, výsledek, účinky a meze:** Vstupní MealEventRow se serverovýmID se používá k dotazu na cache MealEventPhotoService. Nemá vliv na identifikaci jídla nebo dávky.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-6542f558842d25fb"></a>
### `_OccurrenceLeading.new`

**ID:** `SYMBOL-6542f558842d25fb` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1373`

```dart
const _OccurrenceLeading({required this.occurrence})
```

Předá událost komponentě miniatury.

**Vstupy, výsledek, účinky a meze:** Povinná occurrence; konstruktor sám nečte soubor ani síť.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-8acdc6fdc1c0e207"></a>
### `_OccurrenceLeading.build`

**ID:** `SYMBOL-8acdc6fdc1c0e207` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1376`

```dart
Widget build(BuildContext context)
```

Zvolí okamžitou ikonu nebo asynchronní čtení fotografie události.

**Vstupy, výsledek, účinky a meze:** NullserverId→ikona hodin. Jinak vytvoří při build Future getPhotoPath(serverID); opětovný build může čtení zopakovat. FutureBuilder řeší cestu, nikoli síťovou synchronizaci.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-f08c0be55e146ab0"></a>
### `_OccurrenceLeading.build.@builder:1`

**ID:** `SYMBOL-f08c0be55e146ab0` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1384`

```dart
(ctx, snap)
```

Zobrazí fotografii při známé cestě nebo ponechá ikonu hodin.

**Vstupy, výsledek, účinky a meze:** snap.data==null vrací ikonu i při čekání/chybě; jinak Image.file40×40, BoxFit.cover a rohy8. Pro chybu dekódování existující cesty nemá errorBuilder. Nezaměňovat s katalogovým avatarem.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

<a id="symbol-965dfefd0a2cc7f6"></a>
### `_PhotoAction`

**ID:** `SYMBOL-965dfefd0a2cc7f6` · **Umístění:** `mobile/lib/presentation/pages/food_detail/food_detail_page.dart:1403`

```dart
enum _PhotoAction
```

Rozlišuje tři výsledky nabídky fotografie.

**Vstupy, výsledek, účinky a meze:** Enumcamera/gallery/remove slouží předání ze spodního panelu do _changePhoto. Zrušení panelu se přenáší samostatně jako null, není dalším členem.

**Souvislosti:** [Celý detail jídla](../../technika/detail-jidla.md) propojuje místní editor a frontu, samostatnou fotografii, [serverový kontrakt pozdního vzestupu](../../technika/pozdni-vzestup-mobilni-kontrakt.md) a [historii](historie-jidla.md). Nového čtenáře vede [uživatelský postup](../../uzivatel/detail-jidla.md); [evidence vydání](../../zmeny/vydani.md) vymezuje verze.

