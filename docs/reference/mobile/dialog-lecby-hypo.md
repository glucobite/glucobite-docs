# Reference dialogu záznamu léčby hypoglykémie

[Celý technický tok](../../technika/dialog-lecby-hypo.md) · [Místní evidence](../../medicina/lecba-hypo-ukladani.md) · [Gramáž a její původ](../../medicina/zachranne-sacharidy.md)

Celý vlastní 843řádkový modul má 63 původních deklarací:6 funkcí,4 třídy,2 konstruktory,22 metod a29 callbacků. Každá má vlastní osmipolový význam. Dříve přijaté DAO, Sync, číselný parser a katalog/entita zůstávají kontexty. Prototyp pro čtenáře vynechává pouze komentáře/anotace; původní inventární signature je zachovaná v JSON. Žádný nový parser nebo runtime neběžel; metadata QA není appcase. Počty a popis platí pro vydané APK 1.41.0+55 (revize `e79978bc`, soubor SHA256 `bb96ecc09157d92550c8a06e3318ccb264b1247a1bde43562883e69fc3816ff3`). Změny N5 (`1d4fc0e2`), N10 (`87bf6015d`) a N-3 (`5b19dbe70`) jsou předky revize vydaného APK 1.44.0+58, takže jsou i v aplikaci nainstalované 6. 11. 2026 ([evidence vydání](../../zmeny/vydani.md#nasazeni-run8-20261106)) a ve vydaném APK 1.46.0+60 i v APK 1.46.2+62 nainstalovaném 17. 11. 2026. N5 přidala metodu [`_obnovZeServeru`](#symbol-9859f7e4fe6ff815), její setState callback, lokální funkci `otisk` a callback `orElse`. Hlavičky karet uvádějí polohu v současném kódu repozitáře (`828e9871a`, 929 řádků, SHA256 `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`). U karet bez doplňku se tělo deklarace od 1.41.0+55 liší nejvýš barvami z tématu (viz níže) a u funkcí `chybaPoctuKusuLecby` a `chybaGramuLecby` od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) také hláškou neplatného čísla z lokalizace; čtyři karty N5 popisují deklarace, které 1.41.0+55 nemá. Třináct karet, jejichž tělo se od 1.41.0+55 věcně změnilo, má v hlavičce dál revizi 1.41.0+55 a změnu popisuje doplněk **Současný kód repozitáře**, platný i pro APK 1.46.0+60 a APK 1.46.2+62 nainstalované 17. 11. 2026 (těla těchto deklarací shodná; soubor se liší jen ve dvou výše uvedených funkcích) a vydané APK 1.44.0+58 (liší se jen barvami z tématu). Metoda `_dialog` a callback `onPointerDown`, které přidala N-3, zatím nemají v inventáři vlastní identitu ani kartu; popisuje je doplněk karty [`_RescueDialogState.build`](#symbol-f56aff189766baac).

**Vzhled podle stavu aplikace:** Ve vydaném APK 1.44.0+58 (nainstalováno 6. 11. 2026) už existuje volba Tmavý / Světlý / Podle systému, ale dialog léčby hypa používá barvy zadané přímo v kódu, stejné v obou režimech. V repozitáři, v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 a v novějších, včetně APK 1.46.2+62 nainstalovaného 17. 11. 2026, bere dialog barvy z tématu (commity `481c51fa1`). Červená tlačítka kusů, vybraný čip a lišty SnackBar mají tokeny `SemanticColors` se stejnou hodnotou jako dřív. Nevybraný čip se mění v obou režimech: v 1.44.0+58 byl světle šedý (`Colors.grey.shade100`, rámeček `grey.shade300`, text `black87`) i v tmavém režimu; v repozitáři má plochu `gb.surface2`, rámeček `gb.border2` a text `gb.text` podle režimu, v tmavém tedy tmavou plochu se světlým textem. Výpočet dávky, vstupy, zaokrouhlení, jednotky, výchozí hodnoty ani texty hodnot se tím nemění; jde jen o vzhled. Repozitář hlídá test [`mobile/test/core/theme/p5c_nula_barev_natvrdo_2026_11_10_test.dart`](../testy/mobil-barvy-z-tematu-rucni-glykemie-metadata-darovani-skener-texty-a-id-aplikace.md#symbol-cea14343a4a14d47) (v `lib/` mimo téma žádné barvy natvrdo kromě zdůvodněných výjimek); tato dokumentace ho nespouštěla a vzhled na telefonu neověřovala.

<a id="symbol-bfdcbd5e67762fa7"></a>

## `casLecbyZVolby`

**ID:** `SYMBOL-bfdcbd5e67762fa7` · **Druh:** `function` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:54–70` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
DateTime casLecbyZVolby(DateTime ted, TimeOfDay zvoleno)
```

**Účel:** Přiřadí volbě hodiny dnešní nebo předchozí kalendářní datum.

**Vstupy:** DateTime ted a TimeOfDay zvoleno; tolerance 2min.

**Výstup:** Lokální DateTime.

**Postup:** Ze složek ted a volby vytvoří lokální dnešek. Hodnota<=ted+2min zůstane; striktně pozdější volba použije DateTime(day−1).

**Vedlejší účinky:** Pouze nový čas.

**Chyby a meze:** Nepřebírá isUtc vstupu; nejde o klinickou mez ani volný výběr data. Včera je kalendářní konstrukce, nikoli subtract24h.

**Návaznosti:** _buildTimestamp a _jeVcera.

**Čas a souběh:** Rovnost tolerance zůstává dnes; měsíc a rok normalizuje DateTime konstruktor.

<a id="symbol-0d0616d5493df726"></a>

## `chybaPoctuKusuLecby`

**ID:** `SYMBOL-0d0616d5493df726` · **Druh:** `function` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:78–87` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
String? chybaPoctuKusuLecby(AppLocalizations l10n, String? input)
```

**Účel:** Ověří ručně psaný počet kusů.

**Vstupy:** l10n a nullable text počtu.

**Výstup:** Null pro kladné konečné číslo<=100; jinak chybová věta.

**Postup:** parseLocalizedPositive odmítne nejednoznačný/nefinite/nekladný vstup; count>100 vybere lokalizovanou max chybu.

**Vedlejší účinky:** Pouze String/null.

**Chyby a meze:** Hlášku neplatného čísla bere od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z getteru `neplatneCisloHlaska`, tedy z ARB `invalidPositiveNumber` v jazyce aplikace (česky beze změny „Zadejte kladné číslo, např. 0,5“); APK 1.46.2+62 (nainstalované 17. 11. 2026) vrací pevnou českou konstantu `kNeplatneCisloHlaska`. Server amount povoluje také 0, UI počet je přísnější. Nekontroluje gramáž položky.

**Návaznosti:** Ruční count Save; _saveCount při překročení počtu.

**Čas a souběh:** Synchronní;100 kusů je technický vstupní limit, nikoli léčebné doporučení.

<a id="symbol-ecb1153473484087"></a>

## `chybaGramuLecby`

**ID:** `SYMBOL-ecb1153473484087` · **Druh:** `function` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:89–101` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
String? chybaGramuLecby(AppLocalizations l10n, String? input)
```

**Účel:** Ověří nepovinné přímé gramy.

**Vstupy:** l10n a String? input.

**Výstup:** Null pro prázdné pole nebo konečné 0..999g; jinak chyba.

**Postup:** Trim; prázdno vrátí null. parseLocalizedNumber(nulaPovolena:true); nevalidní text vrátí hlášku neplatného čísla, hodnota>999 max chybu.

**Vedlejší účinky:** Bez zápisu.

**Chyby a meze:** Hlášku neplatného čísla bere od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z getteru `neplatneCisloHlaska`, tedy z ARB `invalidPositiveNumber` v jazyce aplikace (česky beze změny „Zadejte kladné číslo, např. 0,5“); APK 1.46.2+62 (nainstalované 17. 11. 2026) vrací pevnou českou konstantu `kNeplatneCisloHlaska`. Null výsledek nerozlišuje neznámé a platné gramy; caller parsuje pole znovu. Záporné, exponent nebo neúplný oddělovač parser nepřijímá.

**Návaznosti:** _saveOther.

**Čas a souběh:** Synchronní;0 i999 jsou zahrnuté technické hranice.

<a id="symbol-495437e5eb690140"></a>

## `RescueDialog`

**ID:** `SYMBOL-495437e5eb690140` · **Druh:** `class` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:103–128` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
class RescueDialog
```

**Účel:** Nabízí modální UI pro místní záznam léčby s kusy, gramy, časem a poznámkou.

**Vstupy:** Optional cgmValue pro titulek; katalog, DAO, Connectivity a Sync z DI.

**Výstup:** StatefulWidget a bool výsledek show.

**Postup:** Route vytvoří State; načtená cache nebo legacy určí položku. Save vloží lokální pending řádek; volitelně spustí sync.

**Vedlejší účinky:** UI, místní DB a delegované cache/síťové operace.

**Chyby a meze:** CGM nemá vlastní čerstvost/finite kontrolu. Bool není HTTP doručenka. Nalezené skutečné callery jsou dashboard tap a FAB; komentář o notifikačním triggeru není sám důkaz.

**Návaznosti:** Dashboard3469 a MainScaffold291.

**Čas a souběh:** Čas léčby se rozhoduje při save; dispose samo nezruší již zahájený zápis.

<a id="symbol-dde71ad64394bbc0"></a>

## `RescueDialog.new`

**ID:** `SYMBOL-dde71ad64394bbc0` · **Druh:** `constructor` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:114–114` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
const RescueDialog({super.key, this.cgmValue})
```

**Účel:** Uloží nullable CGM pro titulek.

**Vstupy:** super.key; cgmValue defaultnull.

**Výstup:** Const RescueDialog.

**Postup:** Přímé přiřazení bez validačního těla.

**Vedlejší účinky:** Pouze konstrukce.

**Chyby a meze:** Neověřuje senzor ani klinickou vhodnost.

**Návaznosti:** Builder RescueDialog.show.

**Čas a souběh:** Snapshot calleru, nikoli živý stream.

<a id="symbol-2ccbf3cdfb7c7864"></a>

## `RescueDialog.show`

**ID:** `SYMBOL-2ccbf3cdfb7c7864` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:116–124` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
static Future<bool> show(BuildContext context, {double? cgmValue})
```

**Účel:** Otevře dialog a nullable route výsledek převede na bool.

**Vstupy:** BuildContext a optional cgmValue.

**Výstup:** Future\<bool>, result??false.

**Postup:** await showDialog\<bool> s barrierDismissible:false a builderem dialogu; vrátí výsledek.

**Vedlejší účinky:** Otevření route.

**Chyby a meze:** Bez catch a vlastní mounted kontroly. Barrier flag nedokládá zákaz všech navigačních cest. False/null samo nevylučuje doběhnutí již zahájeného zápisu.

**Návaznosti:** Dashboard tap a FAB.

**Čas a souběh:** Čeká na route, nikoli na potvrzení celého Sync.

<a id="ui-41afd964dcfbd186"></a>

**Místo otevření (dialog)** `UI-41afd964dcfbd186` · `showDialog` · `mobile/lib/presentation/widgets/rescue_dialog.dart:118`: otevře dialog léčby hypo (z karty na dashboardu nebo z nabídky plovoucího tlačítka), který nejde zavřít klepnutím mimo. Výsledek `true` znamená uložený záznam, cokoli jiného `false`. Výběr položek a výpočty dialogu tento řádek nehodnotí.

<a id="symbol-3822060f1f2742f2"></a>

## `RescueDialog.show.@builder:1`

**ID:** `SYMBOL-3822060f1f2742f2` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:121–121` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
(_)
```

**Role callbacku:** `rescue.dialog.render`.

**Účel:** Vytvoří hlavní dialog pro novou route.

**Vstupy:** BuildContext builderu je ignorován; uzavřené cgmValue.

**Výstup:** RescueDialog widget.

**Postup:** Vrátí RescueDialog(cgmValue: cgmValue).

**Vedlejší účinky:** Konstrukce widgetu.

**Chyby a meze:** Samo nenačítá katalog ani neukládá léčbu.

**Návaznosti:** showDialog\<bool> v RescueDialog.show.

**Čas a souběh:** Synchronní builder; životnost řídí route.

<a id="symbol-c44089e70ec89de9"></a>

## `RescueDialog.createState`

**ID:** `SYMBOL-c44089e70ec89de9` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:126–127` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
State<RescueDialog> createState()
```

**Účel:** Vytvoří stav hlavního dialogu.

**Vstupy:** Instance widgetu.

**Výstup:** Nový _RescueDialogState.

**Postup:** Přímá konstrukce.

**Vedlejší účinky:** Vznik State a jeho controllerů.

**Chyby a meze:** Samo neukládá ani nenačítá katalog.

**Návaznosti:** Flutter StatefulWidget lifecycle.

**Čas a souběh:** Životnost ukončí dispose; není to účetní scope.

<a id="symbol-bf271ce45caf1d0d"></a>

## `_RescueDialogState`

**ID:** `SYMBOL-bf271ce45caf1d0d` · **Druh:** `class` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:148–718` · **SHA256:** `bb96ecc09157d92550c8a06e3318ccb264b1247a1bde43562883e69fc3816ff3` (vydané APK 1.41.0+55; současný kód viz doplněk níže).

```dart
class _RescueDialogState
```

**Účel:** Drží jednu rozpracovanou volbu a provádí lokální zápis.

**Vstupy:** TimeOfDay.now; katalog/výběr; legacy/loading/saving; tři controllery; chyby; CarbType.other; quickCounts1,2,3,4.

**Výstup:** Widgety a při save nový pending řádek.

**Postup:** Načte cache; pevný nebo ruční počet může ihned uložit. Další cesty jsou přímé gramy či prázdný záznam. Obě sekce sdílejí jeden note controller.

**Vedlejší účinky:** UI State, DAO a podle connectivity neawaitovaný Sync.

**Chyby a meze:** Počty jsou UI zkratky, nikoli klinická rada. Busy guard není u všech chip/time akcí. Neznámá gramáž katalogu kusový zápis neblokuje.

**Návaznosti:** RescueDialog.createState a vlastní callbacky.

**Čas a souběh:** Čas léčby a čas vytvoření jsou oddělené; není obecná generační/dispose bariéra všech awaitů.

**Současný kód repozitáře** (`828e9871a`; tělo je kromě barev z tématu stejné jako ve vydaném APK 1.44.0+58, [evidence vydání](../../zmeny/vydani.md#nasazeni-run8-20261106)): zdroj `mobile/lib/presentation/widgets/rescue_dialog.dart:151–804`, SHA256 `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`. Přibyly příznaky `_katalogNeznamy` (vlastní položky zatím neznámé) a `_uzivatelZasahl` a metoda `_obnovZeServeru`. `_uzivatelZasahl` nastaví výběr položky, otevření Jiného počtu nebo Mimořádně jiné léčby a také každý dotyk prstu na dialogu: `build` obalí celý dialog do `Listener` s `onPointerDown`, bez `setState`. Po obnově katalogu se seznam a výběr mohou jednou vyměnit, dokud uživatel nezasáhl a neukládá. Glykémii v titulku zobrazuje přes `mmolUi` podle jazyka aplikace.

<a id="symbol-588039edc429be53"></a>

## `_RescueDialogState.initState`

**ID:** `SYMBOL-588039edc429be53` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:190–194` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
void initState()
```

**Účel:** Zahájí místní načtení katalogu.

**Vstupy:** Bez argumentů.

**Výstup:** void.

**Postup:** super.initState a _loadCatalog bez await.

**Vedlejší účinky:** Spuštění asynchronního načtení.

**Chyby a meze:** Není blokující inicializační Future; callee má vlastní catch a mounted guard.

**Návaznosti:** Flutter lifecycle.

**Čas a souběh:** Do dokončení UI zobrazuje loading; Future se v dispose neruší.

<a id="symbol-e92dc63b75362af6"></a>

## `_RescueDialogState.dispose`

**ID:** `SYMBOL-e92dc63b75362af6` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:196–202` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
void dispose()
```

**Účel:** Uvolní gramový, poznámkový a početní controller.

**Vstupy:** Tři vlastní controllery.

**Výstup:** void.

**Postup:** Dispose všech tří a super.dispose.

**Vedlejší účinky:** Uvolnění UI prostředků.

**Chyby a meze:** Neruší načtení, save, picker nebo Sync.

**Návaznosti:** Flutter lifecycle.

**Čas a souběh:** Pozdější callback musí sám ověřit životnost State.

<a id="symbol-c429c6a3062a75de"></a>

## `_RescueDialogState._loadCatalog`

**ID:** `SYMBOL-c429c6a3062a75de` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:194–217` · **SHA256:** `bb96ecc09157d92550c8a06e3318ccb264b1247a1bde43562883e69fc3816ff3` (vydané APK 1.41.0+55; současný kód viz doplněk níže).

```dart
Future<void> _loadCatalog()
```

**Účel:** Předvybere místní položku a nezávazně obnoví katalog.

**Vstupy:** Optional DI RescueCatalogService; mounted stav.

**Výstup:** Future\<void>; nastavené items/selected/legacy/loading.

**Postup:** V try await items/defaultItem, potom unawaited refresh. Catch loguje. Po mounted guardu použije loaded nebo legacy dvě položky a vybere preselected??first.

**Vedlejší účinky:** Cache čtení, delegovaný refresh a setState.

**Chyby a meze:** Prázdná či chybová cache aktivuje legacy. Pozdější refresh sám do otevřeného dialogu nic nepřepíše. Items a default jsou dvě oddělená čtení.

**Návaznosti:** initState.

**Čas a souběh:** Postawait mounted guard před setState; vlastní generační guard zde není.

**Současný kód repozitáře** (`828e9871a`; tělo beze změny od N5 `1d4fc0e2`, poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, [evidence vydání](../../zmeny/vydani.md#nasazeni-run8-20261106)): zdroj `mobile/lib/presentation/widgets/rescue_dialog.dart:204–237`, SHA256 `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`. Refresh se už nespouští uvnitř try. Po prvním setState se volá `_obnovZeServeru(catalog, loaded.isEmpty)` bez await, takže prázdná cache vynutí obnovu (`force`). Při zaniklém State se obnova nezahájí.

<a id="symbol-fc75a8587265cba6"></a>

## `_RescueDialogState._loadCatalog.@setState:1`

**ID:** `SYMBOL-fc75a8587265cba6` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:211–216` · **SHA256:** `bb96ecc09157d92550c8a06e3318ccb264b1247a1bde43562883e69fc3816ff3` (vydané APK 1.41.0+55; současný kód viz doplněk níže).

```dart
()
```

**Role callbacku:** `rescue.dialog.catalog.apply`.

**Účel:** Uplatní načtený místní katalog nebo legacy nabídku ve stavu.

**Vstupy:** Uzavřené loaded a preselected.

**Výstup:** Změněná pole State; návrat se nepoužívá.

**Postup:** Legacy podle loaded.isEmpty; items načtené nebo legacy; selected předvolba nebo první; loading=false.

**Vedlejší účinky:** Čtyři přiřazení uvnitř setState.

**Chyby a meze:** Předchozí mounted kontrolu dělá rodič; callback sám nevaliduje gramáž ani čerstvost.

**Návaznosti:** _loadCatalog po await a mounted guardu.

**Čas a souběh:** Synchronní aplikace výsledku, ne nový síťový refresh.

**Současný kód repozitáře** (`828e9871a`; tělo beze změny od N5 `1d4fc0e2`, poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, [evidence vydání](../../zmeny/vydani.md#nasazeni-run8-20261106)): zdroj `mobile/lib/presentation/widgets/rescue_dialog.dart:228–235`, SHA256 `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`. Navíc nastaví `_katalogNeznamy = loaded.isEmpty && catalog != null`.

<a id="symbol-9859f7e4fe6ff815"></a>

## `_RescueDialogState._obnovZeServeru`

**ID:** `SYMBOL-9859f7e4fe6ff815` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:239–271` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274` (od N5, je i ve vydaném APK 1.44.0+58, [evidence vydání](../../zmeny/vydani.md#nasazeni-run8-20261106); APK 1.41.0+55 tuto deklaraci nemá).

```dart
Future<void> _obnovZeServeru(RescueCatalogService catalog, bool prazdnaCache)
```

**Účel:** Obnoví katalog ze serveru a podle výsledku skryje větu o nenačtených položkách nebo jednou vymění zobrazený seznam.

**Vstupy:** RescueCatalogService catalog; bool prazdnaCache, předaný jako force; stav mounted, _isSaving a pole čtená v setState callbacku.

**Výstup:** Future\<void>; výjimky nepropouští.

**Postup:** V try awaituje catalog.refresh(force: prazdnaCache) jako odpovedel, potom items() a defaultItem(). Catch jen loguje; dosud nezískané hodnoty zůstanou výchozí (odpovedel false, nove prázdné, vychozi null). Při zaniklém State nebo běžícím ukládání skončí bez změny, jinak volá setState callback.

**Vedlejší účinky:** HTTP a zápisy cache uvnitř RescueCatalogService.refresh; log; setState.

**Chyby a meze:** Bool z refresh není přesné porovnání změny: true také při zachovaném dirty katalogu, false při šestihodinové brzdě (jen bez force), už běžící jiné obnově, chybě nebo změně účtu. Výsledek, který dorazí během ukládání, se zahodí a obnova se v tomto dialogu neopakuje.

**Návaznosti:** _loadCatalog bez await.

**Čas a souběh:** Běží souběžně s akcemi uživatele, jednou na otevření dialogu. Odpověď patřící jinému účtu nezapisuje guard služby; dialog vlastní generační guard nemá.

<a id="symbol-1746be716b9a35f4"></a>

## `_RescueDialogState._obnovZeServeru.@setState:1`

**ID:** `SYMBOL-1746be716b9a35f4` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:255–270` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274` (od N5, je i ve vydaném APK 1.44.0+58, [evidence vydání](../../zmeny/vydani.md#nasazeni-run8-20261106); APK 1.41.0+55 tuto deklaraci nemá).

```dart
()
```

**Role callbacku:** `rescue.dialog.catalog.refreshApply`.

**Účel:** Rozhodne o skrytí věty o nenačtených položkách a o jednorázové výměně seznamu po obnově.

**Vstupy:** Uzavřené nove, odpovedel a vychozi; State _uzivatelZasahl, _usingLegacy, _items a _selected.

**Výstup:** Změněná pole State, nebo beze změny; návrat se nepoužívá.

**Postup:** Neprázdné nove, nebo prázdné nove s odpovedel=true, nastaví katalogNeznamy=false. Potom skončí, pokud uživatel zasáhl nebo je nove prázdné. Skončí také, když dialog neukazuje legacy a otisk nového i stávajícího seznamu je shodný. Jinak usingLegacy=false, items=nove a selected je položka se stejným itemKey jako dosavadní výběr, jinak vychozi, jinak první.

**Vedlejší účinky:** Nejvýše čtyři přiřazení uvnitř setState (katalogNeznamy, usingLegacy, items, selected) a překreslení.

**Chyby a meze:** Otisk sleduje jen itemKey, name a gramsPerUnit; změna jen typu cukru, jednotky, ověření nebo výchozí položky seznam nevymění. Po zásahu uživatele se věta skryje, ale legacy seznam zůstane. Legacy klíče kostky a lzicky v katalogu obvykle nejsou, výběr pak přejde na výchozí položku.

**Návaznosti:** _obnovZeServeru po mounted a saving guardu.

**Čas a souběh:** Synchronní; mezi prvním vykreslením a touto výměnou mohl uživatel vidět obecnou nabídku.

<a id="symbol-a49635270f9919fb"></a>

## `_RescueDialogState._obnovZeServeru.@setState:1.otisk`

**ID:** `SYMBOL-a49635270f9919fb` · **Druh:** `local_function` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:259–261` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274` (od N5, je i ve vydaném APK 1.44.0+58, [evidence vydání](../../zmeny/vydani.md#nasazeni-run8-20261106); APK 1.41.0+55 tuto deklaraci nemá).

```dart
String otisk(List<RescueItem> l)
```

**Účel:** Sestaví textový otisk seznamu pro porovnání starého a nového katalogu.

**Vstupy:** List\<RescueItem> l.

**Výstup:** String: pro každou položku itemKey|name|gramsPerUnit, spojené středníkem.

**Postup:** Collection-for nad položkami a join(';').

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Není úplná ani kanonická serializace položky; ostatní pole nezahrnuje a null gramáž zapíše jako text null.

**Návaznosti:** SetState callback obnovy, dvakrát v jedné podmínce.

**Čas a souběh:** Synchronní čistá funkce.

<a id="symbol-69afde5b1f2ea4eb"></a>

## `_RescueDialogState._obnovZeServeru.@setState:1.@orElse:1`

**ID:** `SYMBOL-69afde5b1f2ea4eb` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:268–268` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274` (od N5, je i ve vydaném APK 1.44.0+58, [evidence vydání](../../zmeny/vydani.md#nasazeni-run8-20261106); APK 1.41.0+55 tuto deklaraci nemá).

```dart
()
```

**Role callbacku:** `rescue.dialog.catalog.refreshFallbackItem`.

**Účel:** Náhradní výběr, když dosavadní itemKey v novém seznamu chybí.

**Vstupy:** Uzavřené vychozi a nove.

**Výstup:** RescueItem: vychozi ?? nove.first.

**Postup:** Vrátí výchozí položku služby, jinak první položku nového seznamu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Volá se jen pro neprázdné nove, first tedy nehází. Vychozi pochází z defaultItem: první označená výchozí, jinak první položka cache.

**Návaznosti:** nove.firstWhere v setState callbacku obnovy.

**Čas a souběh:** Synchronní.

<a id="symbol-06af73c187526d85"></a>

## `_RescueDialogState._buildTimestamp`

**ID:** `SYMBOL-06af73c187526d85` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:273–277` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
DateTime _buildTimestamp()
```

**Účel:** Vytvoří UTC čas léčby ze současné volby.

**Vstupy:** _selectedTime a čerstvé DateTime.now.

**Výstup:** DateTime UTC.

**Postup:** casLecbyZVolby(now,selected).toUtc().

**Vedlejší účinky:** Pouze časová konstrukce.

**Chyby a meze:** Nemění createdAtLocal; toleruje budoucnost do 2min podle helperu.

**Návaznosti:** _save při sestavení companion.

**Čas a souběh:** Datum se vyhodnotí až při ukládání, nikoli při otevření dialogu.

<a id="symbol-2052b6147b03033b"></a>

## `_RescueDialogState._saveCount`

**ID:** `SYMBOL-2052b6147b03033b` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:280–307` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
Future<void> _saveCount(double count)
```

**Účel:** Připraví snapshot vybrané položky pro počet.

**Vstupy:** double count; selected a usingLegacy.

**Výstup:** Future\<void> ze _save, nebo hotový Future při max chybě.

**Postup:** Bez položky volá prázdné _save. Legacy gramy=null, jinak gramsFor. Count>100 nebo známé gramy>999 nastaví chybu. Jinak předá unit/amount; nelegacy také grams/source/type/itemKey.

**Vedlejší účinky:** Případné setState a místní zápis v callee.

**Chyby a meze:** Samo nemá positive/finite guard počtu; UI dodává pevné kladné nebo validovaný text. Položka bez gramáže přesto může uložit amount/itemKey s grams/source=null.

**Návaznosti:** Rychlá count tlačítka a ruční Save.

**Čas a souběh:** Payload připraví synchronně; vlastní busy guard zápisu je až v _save.

<a id="symbol-7d3018205c443d0c"></a>

## `_RescueDialogState._saveCount.@setState:1`

**ID:** `SYMBOL-7d3018205c443d0c` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:289–294` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
()
```

**Role callbacku:** `rescue.dialog.count.showLimit`.

**Účel:** Zobrazí překročený počet nebo odvozenou gramáž u ručního počtu.

**Vstupy:** Uzavřený count a l10n.

**Výstup:** Custom count otevřený, countError nastavená.

**Postup:** Při count>100 použije count validator; jinak zprávu o maximální celkové gramáži 999.

**Vedlejší účinky:** State změna a překreslení.

**Chyby a meze:** Žádný záznam se v této větvi neuloží; samotný callback nepočítá gramy znovu.

**Návaznosti:** _saveCount po max guardu.

**Čas a souběh:** Synchronní reakce na neplatný vstup.

<a id="symbol-dd46de8f69c91f1d"></a>

## `_RescueDialogState._saveOther`

**ID:** `SYMBOL-dd46de8f69c91f1d` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:309–328` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
Future<void> _saveOther()
```

**Účel:** Připraví přímé gramy mimo katalog.

**Vstupy:** Text gramů a vybraný CarbType.

**Výstup:** Future\<void>; při chybě bez uložení.

**Postup:** Validator chyba=>setState a hotový Future. Jinak znovu parse se zero povoleným a _save(grams, declared jen pro nenull, type.wire).

**Vedlejší účinky:** UI chyba nebo místní zápis v callee.

**Chyby a meze:** Prázdno znamená neznámé gramy;0g je platné declared. Unit/amount/itemKey se neposílají. Source token není nezávislé ověření.

**Návaznosti:** Save otevřené jiné léčby.

**Čas a souběh:** Synchronní validace před asynchronním zápisem; žádný serverový ACK.

<a id="symbol-230a71215b21a4b0"></a>

## `_RescueDialogState._saveOther.@setState:1`

**ID:** `SYMBOL-230a71215b21a4b0` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:318–318` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
()
```

**Role callbacku:** `rescue.dialog.grams.showError`.

**Účel:** Přiřadí chybu přímých gramů.

**Vstupy:** Nenull error z validatoru.

**Výstup:** gramsError=error; hodnota přiřazení je ignorovaná.

**Postup:** Přímé přiřazení.

**Vedlejší účinky:** State změna.

**Chyby a meze:** Neukládá, neparsuje znovu a nečistí jiné chyby.

**Návaznosti:** _saveOther po neúspěšné validaci.

**Čas a souběh:** Synchronní setState callback.

<a id="symbol-820990575a3c7dfa"></a>

## `_RescueDialogState._save`

**ID:** `SYMBOL-820990575a3c7dfa` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:334–407` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
Future<void> _save({
    String? unitType,
    double? amount,
    double? carbsGrams,
    String? carbsSource,
    String? carbType,
    String? itemKey,
  })
```

**Účel:** Vloží lokální pending řádek a případně postrčí synchronizaci.

**Vstupy:** Nullable unit/amount/grams/source/type/itemKey; trimmed note; čas, userId, DAO a connectivity z DI.

**Výstup:** Future\<void>; mounted úspěch zobrazí snackbar a poptrue, zachycená chyba red snackbar.

**Postup:** Busy guard/settrue; l10n! a note trim PŘED try. V try insert companion s userId, UTC léčbou, nullable Value poli, note=null při prázdnu, pending a created/updated=now. Potom online=>unawaited Sync.sync; mounted feedback podle flagu a poptrue. Catch loguje; finally reset jen mounted.

**Vedlejší účinky:** DB insert, UI a neawaitovaný Sync Future.

**Chyby a meze:** L10n chyba před try unikne bez zdejšího finally. Chyba po úspěšném insertu jej nevrátí; retry může vytvořit další řádek. Online flag není serverový ACK a výsledek neawaitovaného Future zde není odchycen.

**Návaznosti:** _saveCount, _saveOther a JustRecord.

**Čas a souběh:** Hodnoty vznikají před DAO await. Dispose zápis nezruší; vlastní account-generation guard chybí.

<a id="symbol-f8ec8b0980906d3b"></a>

## `_RescueDialogState._save.@setState:1`

**ID:** `SYMBOL-f8ec8b0980906d3b` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:343–343` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
()
```

**Role callbacku:** `rescue.dialog.save.begin`.

**Účel:** Zapne příznak probíhajícího uložení.

**Vstupy:** Vlastní _isSaving.

**Výstup:** _isSaving=true; návrat přiřazení je ignorovaný.

**Postup:** Přímé přiřazení.

**Vedlejší účinky:** State změna.

**Chyby a meze:** Neznamená úspěšný insert; proběhne před l10n lookupem mimo try.

**Návaznosti:** _save po busy guardu.

**Čas a souběh:** Synchronní před prvním await zápisu.

<a id="symbol-7252f3b0d85b6041"></a>

## `_RescueDialogState._save.@setState:2`

**ID:** `SYMBOL-7252f3b0d85b6041` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:405–405` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
()
```

**Role callbacku:** `rescue.dialog.save.end`.

**Účel:** Uvolní příznak uložení, pokud stav ještě žije.

**Vstupy:** Vlastní _isSaving.

**Výstup:** _isSaving=false; návrat přiřazení je ignorovaný.

**Postup:** Přímé přiřazení.

**Vedlejší účinky:** State změna.

**Chyby a meze:** Mounted test je v rodiči finally; callback nevrací již provedený insert.

**Návaznosti:** _save finally.

**Čas a souběh:** Po dokončení try/catch; neprovede se po chybě před vstupem do try.

<a id="symbol-f56aff189766baac"></a>

## `_RescueDialogState.build`

**ID:** `SYMBOL-f56aff189766baac` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:356–437` · **SHA256:** `bb96ecc09157d92550c8a06e3318ccb264b1247a1bde43562883e69fc3816ff3` (vydané APK 1.41.0+55; současný kód viz doplněk níže).

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí hlavní dialog podle současného stavu.

**Vstupy:** l10n!, cgmValue a State.

**Výstup:** AlertDialog.

**Postup:** Nenull CGM formátuje na 1 desetinné místo. Loading=>spinner; jinak scroll s položkou, počtem, časem a sekcemi. Note běžně jen při !otherOpen; JustRecord/Cancel při saving vypne.

**Vedlejší účinky:** Tvorba widgetů.

**Chyby a meze:** CGM se zde nevaliduje ani neobnovuje. JustRecord nečte chybová pole jiných cest. UI neprokazuje klinickou způsobilost.

**Návaznosti:** Flutter build.

**Čas a souběh:** Rebuild čte State; není HTTP potvrzením.

**Současný kód repozitáře** (`828e9871a`; je i ve vydaném APK 1.44.0+58, [evidence vydání](../../zmeny/vydani.md#nasazeni-run8-20261106)): zdroj `mobile/lib/presentation/widgets/rescue_dialog.dart:410–428`, SHA256 `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`. Titulek s CGM formátuje `mmolUi(context, cgm)` (N10): jedno desetinné místo, mimo en s desetinnou čárkou; hodnota se nemění. Od N-3 (`5b19dbe70`) vrací `build` widget `Listener`, jehož `onPointerDown` při každém dotyku dialogu nastaví `_uzivatelZasahl = true` (bez setState), takže pozdější obnova katalogu ze serveru už seznam nevymění. Vlastní `AlertDialog` se stejným obsahem jako dřív sestaví nová metoda `_dialog(context, l10n, title)` na řádcích 430–504. Callbacky tlačítek Jen zaznamenat a Zrušit (dvě karty níže) proto v současném kódu leží v `_dialog`; v inventáři si ponechávají dosavadní jména.

<a id="symbol-8c8602f7aa7e0eeb"></a>

## `_RescueDialogState.build.@callback:1`

**ID:** `SYMBOL-8c8602f7aa7e0eeb` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:485–485` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
()
```

**Role callbacku:** `rescue.dialog.recordUnknown`.

**Účel:** Zaznamená léčbu bez jednotky a množství touto cestou.

**Vstupy:** Bez parametrů; společná poznámka a vybraný čas ve State.

**Výstup:** Future\<void> z _save.

**Postup:** Volá _save() bez gramových a katalogových argumentů.

**Vedlejší účinky:** Místní insert a případný sync v callee.

**Chyby a meze:** Aktivní jen mimo saving. Nečte obsah ani chyby ostatních vstupních polí.

**Návaznosti:** Tlačítko rescueJustRecord.

**Čas a souběh:** Callback nečeká na serverový ACK.

<a id="symbol-f7b279708002a41c"></a>

## `_RescueDialogState.build.@callback:2`

**ID:** `SYMBOL-f7b279708002a41c` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:499–499` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
()
```

**Role callbacku:** `rescue.dialog.cancel`.

**Účel:** Uzavře hlavní dialog výsledkem false.

**Vstupy:** Uzavřený context.

**Výstup:** Void navigační akce.

**Postup:** Navigator.of(context).pop(false).

**Vedlejší účinky:** Zavření route.

**Chyby a meze:** UI tlačítko je při saving disabled; tento callback sám nezruší již běžící práci.

**Návaznosti:** Cancel tlačítko.

**Čas a souběh:** Synchronní navigace.

<a id="symbol-181b46691c20cbe5"></a>

## `_RescueDialogState._itemPicker`

**ID:** `SYMBOL-181b46691c20cbe5` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:439–476` · **SHA256:** `bb96ecc09157d92550c8a06e3318ccb264b1247a1bde43562883e69fc3816ff3` (vydané APK 1.41.0+55; současný kód viz doplněk níže).

```dart
Widget _itemPicker(AppLocalizations l10n)
```

**Účel:** Vykreslí položkové chipy a případné nastavení legacy katalogu.

**Vstupy:** l10n; items, selected, usingLegacy, saving.

**Výstup:** Column s Wrap a případným buttonem.

**Postup:** Label je name nebo unitLabel; selected podle itemKey. Tap mění selected. Legacy nastavení popfalse a push/rescue-items; button při saving vypne.

**Vedlejší účinky:** Widgety; výběr a navigace v callbackách.

**Chyby a meze:** Chipy nemají busy disable a neověřují gramáž. Duplicitní klíče mohou mít stejný vybraný vzhled.

**Návaznosti:** Hlavní build.

**Čas a souběh:** Výběr je místní State, nikoli uložení nebo refresh.

**Současný kód repozitáře** (`828e9871a`; tělo beze změny od N5 `1d4fc0e2`, poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, [evidence vydání](../../zmeny/vydani.md#nasazeni-run8-20261106)): zdroj `mobile/lib/presentation/widgets/rescue_dialog.dart:506–556`, SHA256 `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`. Tap chipu navíc nastaví příznak zásahu. U obecné nabídky s `_katalogNeznamy` se pod chipy ukáže věta „Vaše položky se zatím nenačetly — nabízím obecné. Záznam funguje i tak.“ (klíč `run5RescueKatalogNenacten`, widget `rescue_katalog_nenacten`).

<a id="symbol-f8558c2e6c41afa3"></a>

## `_RescueDialogState._itemPicker.@onTap:1`

**ID:** `SYMBOL-f8558c2e6c41afa3` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:452–452` · **SHA256:** `bb96ecc09157d92550c8a06e3318ccb264b1247a1bde43562883e69fc3816ff3` (vydané APK 1.41.0+55; současný kód viz doplněk níže).

```dart
()
```

**Role callbacku:** `rescue.dialog.item.select`.

**Účel:** Požádá o výběr klepnuté katalogové položky.

**Vstupy:** Uzavřený item.

**Výstup:** Void z setState.

**Postup:** Spustí vnořený callback, který přiřadí selected.

**Vedlejší účinky:** State překreslení.

**Chyby a meze:** Není chráněný _isSaving a neukládá položku ani léčbu.

**Návaznosti:** Každý item chip.

**Čas a souběh:** Synchronní UI akce.

**Současný kód repozitáře** (`828e9871a`; tělo beze změny od N5 `1d4fc0e2`, poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, [evidence vydání](../../zmeny/vydani.md#nasazeni-run8-20261106)): zdroj `mobile/lib/presentation/widgets/rescue_dialog.dart:519–522`, SHA256 `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`. Blokové tělo setState navíc nastaví `_uzivatelZasahl = true`.

<a id="symbol-fbdffe569168d838"></a>

## `_RescueDialogState._itemPicker.@onTap:1.@setState:1`

**ID:** `SYMBOL-fbdffe569168d838` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:452–452` · **SHA256:** `bb96ecc09157d92550c8a06e3318ccb264b1247a1bde43562883e69fc3816ff3` (vydané APK 1.41.0+55; současný kód viz doplněk níže).

```dart
()
```

**Role callbacku:** `rescue.dialog.item.assign`.

**Účel:** Uloží klepnutou položku jako aktuální výběr.

**Vstupy:** RescueItem item.

**Výstup:** selected=item; návrat přiřazení se ignoruje.

**Postup:** Přímé přiřazení reference.

**Vedlejší účinky:** State změna.

**Chyby a meze:** Neověřuje hasGrams ani stabilní jedinečnost itemKey.

**Návaznosti:** Vnořený setState item tapu.

**Čas a souběh:** Synchronní; již připravený companion jiného save tím nemění.

**Současný kód repozitáře** (`828e9871a`; tělo beze změny od N5 `1d4fc0e2`, poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, [evidence vydání](../../zmeny/vydani.md#nasazeni-run8-20261106)): zdroj `mobile/lib/presentation/widgets/rescue_dialog.dart:519–522`, SHA256 `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`. Kromě `selected = item` nastaví `_uzivatelZasahl = true`; tělo už není výraz s návratem přiřazení.

<a id="symbol-343e55c59cf3e9f8"></a>

## `_RescueDialogState._itemPicker.@callback:1`

**ID:** `SYMBOL-343e55c59cf3e9f8` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:541–544` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
()
```

**Role callbacku:** `rescue.dialog.catalog.openSettings`.

**Účel:** Zavře legacy dialog a otevře nastavení katalogu.

**Vstupy:** Uzavřený context.

**Výstup:** Výsledek push se zde neawaituje ani nevrací.

**Postup:** Nejprve pop(false), potom context.push(/rescue-items).

**Vedlejší účinky:** Dvě navigační operace.

**Chyby a meze:** Aktivní jen v legacy větvi mimo saving; po pop nemá další mounted kontrolu.

**Návaznosti:** Legacy nastavení button.

**Čas a souběh:** Synchronní zahájení navigace bez automatického návratu výběru do dialogu.

<a id="symbol-ff2905153e503641"></a>

## `_RescueDialogState._countButtons`

**ID:** `SYMBOL-ff2905153e503641` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:478–515` · **SHA256:** `bb96ecc09157d92550c8a06e3318ccb264b1247a1bde43562883e69fc3816ff3` (vydané APK 1.41.0+55; současný kód viz doplněk níže).

```dart
Widget _countButtons(AppLocalizations l10n)
```

**Účel:** Vykreslí rychlé počty a přepínač ručního počtu.

**Vstupy:** QuickCounts1,2,3,4; l10n a saving/customOpen.

**Výstup:** Wrap tlačítek.

**Postup:** Count tap ihned volá _saveCount; OtherAmount přepne pole. Při saving jsou obě akce vypnuté.

**Vedlejší účinky:** Widgety; případné uložení v callee.

**Chyby a meze:** Pevné počty nejsou doporučené léčebné dávky. Tap není jen předvolba.

**Návaznosti:** Hlavní build.

**Čas a souběh:** Skutečný zápis nadále chrání _save guard.

**Současný kód repozitáře** (`828e9871a`; tělo je kromě barvy z tématu stejné jako od N5 `1d4fc0e2`, poprvé ve vydaném APK 1.42.0+56, je i ve vydaném APK 1.44.0+58; s barvou z tématu (`SemanticColors.hypoLecbaCervena` místo `Colors.red`) je shodné v APK 1.46.0+60 i v APK 1.46.2+62 nainstalovaném 17. 11. 2026, [evidence vydání](../../zmeny/vydani.md#nasazeni-run8-20261106)): zdroj `mobile/lib/presentation/widgets/rescue_dialog.dart:558–598`, SHA256 `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`. Tlačítko Jiný počet navíc označí zásah; rychlé počty 1–4 zůstávají beze změny a ukládají ihned.

<a id="symbol-03e8a166dc0430de"></a>

## `_RescueDialogState._countButtons.@callback:1`

**ID:** `SYMBOL-03e8a166dc0430de` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:569–569` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
()
```

**Role callbacku:** `rescue.dialog.count.saveQuick`.

**Účel:** Spustí okamžitý zápis pevného rychlého počtu.

**Vstupy:** Uzavřený count z1,2,3,4.

**Výstup:** Future\<void> z _saveCount.

**Postup:** Deleguje _saveCount(count).

**Vedlejší účinky:** Uložení v callee.

**Chyby a meze:** Button je při saving disabled; počet není klinické doporučení.

**Návaznosti:** Rychlá count tlačítka.

**Čas a souběh:** Nejde o pouhou změnu předvolby; tap zahájí save.

<a id="symbol-87a58c0d95f66791"></a>

## `_RescueDialogState._countButtons.@callback:2`

**ID:** `SYMBOL-87a58c0d95f66791` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:509–509` · **SHA256:** `bb96ecc09157d92550c8a06e3318ccb264b1247a1bde43562883e69fc3816ff3` (vydané APK 1.41.0+55; současný kód viz doplněk níže).

```dart
()
```

**Role callbacku:** `rescue.dialog.count.toggleCustom`.

**Účel:** Přepne viditelnost ručního počtu.

**Vstupy:** Vlastní customCountOpen.

**Výstup:** Void z setState.

**Postup:** Spustí vnořenou inverzi bool.

**Vedlejší účinky:** Překreslení UI.

**Chyby a meze:** Neparsuje ani neukládá; button je při saving disabled.

**Návaznosti:** OtherAmount tlačítko.

**Čas a souběh:** Synchronní UI akce.

**Současný kód repozitáře** (`828e9871a`; tělo beze změny od N5 `1d4fc0e2`, poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, [evidence vydání](../../zmeny/vydani.md#nasazeni-run8-20261106)): zdroj `mobile/lib/presentation/widgets/rescue_dialog.dart:589–592`, SHA256 `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`. Vnořený setState navíc nastaví `_uzivatelZasahl = true`.

<a id="symbol-ceafdb8c7013fcb8"></a>

## `_RescueDialogState._countButtons.@callback:2.@setState:1`

**ID:** `SYMBOL-ceafdb8c7013fcb8` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:509–509` · **SHA256:** `bb96ecc09157d92550c8a06e3318ccb264b1247a1bde43562883e69fc3816ff3` (vydané APK 1.41.0+55; současný kód viz doplněk níže).

```dart
()
```

**Role callbacku:** `rescue.dialog.count.assignCustomVisibility`.

**Účel:** Invertuje příznak ručního count pole.

**Vstupy:** Dosavadní _customCountOpen.

**Výstup:** Příznak se obrátí; návrat se ignoruje.

**Postup:** customCountOpen=!customCountOpen.

**Vedlejší účinky:** State změna.

**Chyby a meze:** Nemění text ani chybu pole.

**Návaznosti:** SetState přepnutí ručního počtu.

**Čas a souběh:** Synchronní.

**Současný kód repozitáře** (`828e9871a`; tělo beze změny od N5 `1d4fc0e2`, poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, [evidence vydání](../../zmeny/vydani.md#nasazeni-run8-20261106)): zdroj `mobile/lib/presentation/widgets/rescue_dialog.dart:589–592`, SHA256 `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`. Kromě inverze `_customCountOpen` nastaví `_uzivatelZasahl = true`.

<a id="symbol-866ea7ae08f552f9"></a>

## `_RescueDialogState._customCountRow`

**ID:** `SYMBOL-866ea7ae08f552f9` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:600–639` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
Widget _customCountRow(AppLocalizations l10n)
```

**Účel:** Vykreslí početní vstup a jeho validační Save.

**Vstupy:** Count controller, countError, l10n a saving.

**Výstup:** Row s TextField a buttonem.

**Postup:** Textchange vymaže chybu. Save při chybě validatoru nastaví error a skončí; jinak parsePositive a nenull _saveCount.

**Vedlejší účinky:** UI a zápis přes callee.

**Chyby a meze:** TextField není busy-disabled; validace probíhá až na Save. Gramový limit přidává _saveCount.

**Návaznosti:** Build při customCountOpen.

**Čas a souběh:** Synchronní parse před asynchronním uložením.

<a id="symbol-95e554e241cf1958"></a>

## `_RescueDialogState._customCountRow.@onChanged:1`

**ID:** `SYMBOL-95e554e241cf1958` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:607–609` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
(_)
```

**Role callbacku:** `rescue.dialog.count.clearErrorOnEdit`.

**Účel:** Při editaci počtu odstraní předchozí chybu.

**Vstupy:** Nový textový argument je ignorován; countError.

**Výstup:** Void.

**Postup:** Jen při nenull countError zavolá setState s vymazáním.

**Vedlejší účinky:** Případná State změna.

**Chyby a meze:** Neprovádí průběžnou validaci; neplatný nový text tím může být do save bez chyby.

**Návaznosti:** Count TextField.onChanged.

**Čas a souběh:** Synchronní při změně textu.

<a id="symbol-38e34b67d82c269b"></a>

## `_RescueDialogState._customCountRow.@onChanged:1.@setState:1`

**ID:** `SYMBOL-38e34b67d82c269b` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:608–608` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
()
```

**Role callbacku:** `rescue.dialog.count.resetError`.

**Účel:** Vymaže zobrazenou count chybu.

**Vstupy:** Vlastní countError.

**Výstup:** countError=null; návrat se ignoruje.

**Postup:** Přímé přiřazení.

**Vedlejší účinky:** State změna.

**Chyby a meze:** Nesvědčí o platnosti aktuálního textu.

**Návaznosti:** Vnořený count onChanged setState.

**Čas a souběh:** Synchronní.

<a id="symbol-ab075c7782c71588"></a>

## `_RescueDialogState._customCountRow.@callback:1`

**ID:** `SYMBOL-ab075c7782c71588` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:623–634` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
()
```

**Role callbacku:** `rescue.dialog.count.validateAndSave`.

**Účel:** Ověří textový počet a spustí jeho uložení.

**Vstupy:** l10n a countController.text.

**Výstup:** Void; Future _saveCount se zde neawaituje.

**Postup:** Validator chyba=>setState a return; jinak parseLocalizedPositive, null return, pak _saveCount(count).

**Vedlejší účinky:** Chyba UI nebo místní write v callee.

**Chyby a meze:** Button je při saving disabled. Dvojí parse není nová klinická kontrola; odvozený gram limit řeší _saveCount.

**Návaznosti:** Ruční count Save tlačítko.

**Čas a souběh:** Synchronní rozhodnutí před zahájením asynchronního save.

<a id="symbol-e6bebd77c6949fd6"></a>

## `_RescueDialogState._customCountRow.@callback:1.@setState:1`

**ID:** `SYMBOL-e6bebd77c6949fd6` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:628–628` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
()
```

**Role callbacku:** `rescue.dialog.count.assignValidationError`.

**Účel:** Uloží výsledek neúspěšné validace ručního počtu.

**Vstupy:** Nenull error.

**Výstup:** countError=error; návrat se ignoruje.

**Postup:** Přímé přiřazení.

**Vedlejší účinky:** State změna.

**Chyby a meze:** Nevkládá DB řádek.

**Návaznosti:** Ruční count Save při chybě.

**Čas a souběh:** Synchronní.

<a id="symbol-1cc71b56c7a1b797"></a>

## `_RescueDialogState._timeRow`

**ID:** `SYMBOL-1cc71b56c7a1b797` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:641–664` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
Widget _timeRow(AppLocalizations l10n)
```

**Účel:** Zobrazí hodinu a otevře časový picker.

**Vstupy:** l10n a selectedTime; _jeVcera.

**Výstup:** InkWell s časem a případným včera.

**Postup:** Await showTimePicker(initialTime); nenull picked=>setState. Label formátuje čas a příznak data.

**Vedlejší účinky:** Picker a změna State.

**Chyby a meze:** Akce není busy-disabled a po await nemá mounted guard. Nemění čas již uloženého řádku.

**Návaznosti:** Hlavní build.

**Čas a souběh:** Picker určí jen hodinu; datum až _buildTimestamp při save.

<a id="symbol-dd27e03e0d850df0"></a>

## `_RescueDialogState._timeRow.@onTap:1`

**ID:** `SYMBOL-dd27e03e0d850df0` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:643–649` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
()
```

**Role callbacku:** `rescue.dialog.time.pick`.

**Účel:** Otevře výběr hodiny a přijme nenull výsledek.

**Vstupy:** Context a selectedTime.

**Výstup:** Future\<void>.

**Postup:** Await showTimePicker s initialTime; picked!=null=>setState.

**Vedlejší účinky:** UI picker a případná změna času.

**Chyby a meze:** Nemá postawait mounted guard ani busy disable. Cancel nemění volbu.

**Návaznosti:** TimeRow InkWell.

**Čas a souběh:** Asynchronní čekání může přežít State; datum se zde ještě nepersistuje.

<a id="ui-158af3c9d9ca60fb"></a>

**Místo otevření (výběr času)** `UI-158af3c9d9ca60fb` · `showTimePicker` · `mobile/lib/presentation/widgets/rescue_dialog.dart:644`: řádek času v dialogu léčby hypo otevře výběr hodiny a minuty předvyplněný zvoleným časem. Potvrzení čas v dialogu přepíše, zrušení ponechá původní; ukládá až dialog.

<a id="symbol-3a7c139ae40e3907"></a>

## `_RescueDialogState._timeRow.@onTap:1.@setState:1`

**ID:** `SYMBOL-3a7c139ae40e3907` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:648–648` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
()
```

**Role callbacku:** `rescue.dialog.time.assign`.

**Účel:** Přiřadí hodinu z pickeru.

**Vstupy:** Nenull TimeOfDay picked.

**Výstup:** selectedTime=picked; návrat se ignoruje.

**Postup:** Přímé přiřazení.

**Vedlejší účinky:** State změna.

**Chyby a meze:** Nekontroluje mounted, datum nebo časový odstup; rodič kontroluje pouze nenull výsledek.

**Návaznosti:** SetState po pickeru.

**Čas a souběh:** Volba ovlivní příští výpočet timestamp při save.

<a id="symbol-a85f60565f4de20b"></a>

## `_RescueDialogState._jeVcera`

**ID:** `SYMBOL-a85f60565f4de20b` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:666–670` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
bool _jeVcera()
```

**Účel:** Určí náhled předchozího dne pro vybranou hodinu.

**Vstupy:** DateTime.now a selectedTime.

**Výstup:** bool.

**Postup:** Porovná day výsledku casLecbyZVolby s day teď.

**Vedlejší účinky:** Bez zápisu.

**Chyby a meze:** Je určeno helperu dnes/včera, nikoli obecnému porovnávání libovolných dat.

**Návaznosti:** Label _timeRow.

**Čas a souběh:** Používá čerstvé now; náhled nemusí být pozdější skutečný okamžik uložení.

<a id="symbol-0d16ef17bba9cb1b"></a>

## `_RescueDialogState._otherTreatment`

**ID:** `SYMBOL-0d16ef17bba9cb1b` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:589–657` · **SHA256:** `bb96ecc09157d92550c8a06e3318ccb264b1247a1bde43562883e69fc3816ff3` (vydané APK 1.41.0+55; současný kód viz doplněk níže).

```dart
Widget _otherTreatment(AppLocalizations l10n)
```

**Účel:** Vykreslí rozbalitelnou přímou gramovou cestu.

**Vstupy:** l10n; otherOpen, grams/type/note a saving.

**Výstup:** Column s hlavičkou a případným formulářem.

**Postup:** Hlavička přepne sekci; otevřená část má gramy/error, čtyři CarbType chipy, sdílenou note a _saveOther button vypnutý při saving.

**Vedlejší účinky:** Widgety a callbackové akce.

**Chyby a meze:** Hlavička/type chipy nemají stejný busy disable. Otevření samo nic neukládá a nečiní gramy povinnými.

**Návaznosti:** Hlavní build.

**Čas a souběh:** Sdílí jeden note controller; nejde o druhý záznam.

**Současný kód repozitáře** (`828e9871a`; tělo beze změny od N5 `1d4fc0e2`, poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, [evidence vydání](../../zmeny/vydani.md#nasazeni-run8-20261106)): zdroj `mobile/lib/presentation/widgets/rescue_dialog.dart:672–743`, SHA256 `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`. Hlavička Mimořádně jiná léčba navíc označí zásah; gramy, typy cukru a uložení beze změny.

<a id="symbol-cf7b5d0dbc8b160e"></a>

## `_RescueDialogState._otherTreatment.@onTap:1`

**ID:** `SYMBOL-cf7b5d0dbc8b160e` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:596–596` · **SHA256:** `bb96ecc09157d92550c8a06e3318ccb264b1247a1bde43562883e69fc3816ff3` (vydané APK 1.41.0+55; současný kód viz doplněk níže).

```dart
()
```

**Role callbacku:** `rescue.dialog.other.toggle`.

**Účel:** Přepne přímou gramovou sekci.

**Vstupy:** Dosavadní otherOpen.

**Výstup:** Void z setState.

**Postup:** Spustí vnořenou bool inverzi.

**Vedlejší účinky:** Překreslení UI.

**Chyby a meze:** Není busy disabled a nemaže sdílenou poznámku ani gramový text.

**Návaznosti:** Hlavička OtherTreatment.

**Čas a souběh:** Synchronní změna viditelnosti.

**Současný kód repozitáře** (`828e9871a`; tělo beze změny od N5 `1d4fc0e2`, poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, [evidence vydání](../../zmeny/vydani.md#nasazeni-run8-20261106)): zdroj `mobile/lib/presentation/widgets/rescue_dialog.dart:679–682`, SHA256 `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`. Vnořený setState navíc nastaví `_uzivatelZasahl = true`.

<a id="symbol-fea70e6e9a5a3c16"></a>

## `_RescueDialogState._otherTreatment.@onTap:1.@setState:1`

**ID:** `SYMBOL-fea70e6e9a5a3c16` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:596–596` · **SHA256:** `bb96ecc09157d92550c8a06e3318ccb264b1247a1bde43562883e69fc3816ff3` (vydané APK 1.41.0+55; současný kód viz doplněk níže).

```dart
()
```

**Role callbacku:** `rescue.dialog.other.assignVisibility`.

**Účel:** Invertuje otherOpen.

**Vstupy:** Vlastní otherOpen.

**Výstup:** Příznak se obrátí; návrat se ignoruje.

**Postup:** Přímá inverze.

**Vedlejší účinky:** State změna.

**Chyby a meze:** Neukládá léčbu.

**Návaznosti:** SetState rozbalení jiné léčby.

**Čas a souběh:** Synchronní.

**Současný kód repozitáře** (`828e9871a`; tělo beze změny od N5 `1d4fc0e2`, poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, [evidence vydání](../../zmeny/vydani.md#nasazeni-run8-20261106)): zdroj `mobile/lib/presentation/widgets/rescue_dialog.dart:679–682`, SHA256 `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`. Kromě inverze `_otherOpen` nastaví `_uzivatelZasahl = true`.

<a id="symbol-863e46ace25be7c3"></a>

## `_RescueDialogState._otherTreatment.@onChanged:1`

**ID:** `SYMBOL-863e46ace25be7c3` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:707–709` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
(_)
```

**Role callbacku:** `rescue.dialog.grams.clearErrorOnEdit`.

**Účel:** Při editaci gramů odstraní předchozí chybu.

**Vstupy:** Nový text je ignorovaný; gramsError.

**Výstup:** Void.

**Postup:** Při nenull gramsError zavolá setState s resetem.

**Vedlejší účinky:** Případná State změna.

**Chyby a meze:** Nevaliduje nový text; potvrzení proběhne v _saveOther.

**Návaznosti:** Grams TextField.onChanged.

**Čas a souběh:** Synchronní při změně textu.

<a id="symbol-bfefdc936f4724dc"></a>

## `_RescueDialogState._otherTreatment.@onChanged:1.@setState:1`

**ID:** `SYMBOL-bfefdc936f4724dc` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:708–708` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
()
```

**Role callbacku:** `rescue.dialog.grams.resetError`.

**Účel:** Vymaže gramovou chybu.

**Vstupy:** Vlastní gramsError.

**Výstup:** gramsError=null; návrat se ignoruje.

**Postup:** Přímé přiřazení.

**Vedlejší účinky:** State změna.

**Chyby a meze:** Null chyba sama není platná číselná hodnota.

**Návaznosti:** Vnořený gramový onChanged setState.

**Čas a souběh:** Synchronní.

<a id="symbol-39561902a0f04489"></a>

## `_RescueDialogState._otherTreatment.@onTap:2`

**ID:** `SYMBOL-39561902a0f04489` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:726–726` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
()
```

**Role callbacku:** `rescue.dialog.type.select`.

**Účel:** Požádá o výběr typu sacharidu mimo katalog.

**Vstupy:** Uzavřená CarbType type.

**Výstup:** Void z setState.

**Postup:** Spustí vnořené přiřazení otherCarbType.

**Vedlejší účinky:** Překreslení UI.

**Chyby a meze:** Není busy disabled a nemění gramy nebo rychlost absorpce výpočtem.

**Návaznosti:** Každý CarbType chip.

**Čas a souběh:** Synchronní UI akce.

<a id="symbol-f49fc456c40c03ac"></a>

## `_RescueDialogState._otherTreatment.@onTap:2.@setState:1`

**ID:** `SYMBOL-f49fc456c40c03ac` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:726–726` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
()
```

**Role callbacku:** `rescue.dialog.type.assign`.

**Účel:** Přiřadí vybraný enum typu sacharidu.

**Vstupy:** CarbType type.

**Výstup:** otherCarbType=type; návrat se ignoruje.

**Postup:** Přímé přiřazení.

**Vedlejší účinky:** State změna.

**Chyby a meze:** Token je evidence volby, nikoli laboratorní nebo klinické potvrzení složení.

**Návaznosti:** Vnořený type chip setState.

**Čas a souběh:** Ovlivní příští saveOther payload.

<a id="symbol-73cf8eafcde410cb"></a>

## `_RescueDialogState._noteSection`

**ID:** `SYMBOL-73cf8eafcde410cb` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:745–758` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
Widget _noteSection(AppLocalizations l10n)
```

**Účel:** Umístí běžné pole poznámky.

**Vstupy:** l10n; _noteField.

**Výstup:** Padding widget.

**Postup:** Pouze obal s top 4 a _noteField.

**Vedlejší účinky:** Widgetová kompozice.

**Chyby a meze:** O viditelnosti rozhoduje rodič; není to sbalovací akce nebo post-save nabídka.

**Návaznosti:** Build při !otherOpen.

**Čas a souběh:** Bez vlastního controlleru nebo času.

<a id="symbol-f2caf37783fbd7fd"></a>

## `_RescueDialogState._noteField`

**ID:** `SYMBOL-f2caf37783fbd7fd` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:760–775` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
Widget _noteField(AppLocalizations l10n)
```

**Účel:** Vykreslí sdílené poznámkové pole.

**Vstupy:** l10n a noteController.

**Výstup:** TextField maxLength 200, done a skrytý counterText.

**Postup:** Připojí controller, label/hint a outline; bez autosave.

**Vedlejší účinky:** UI vstup.

**Chyby a meze:** UI délka není obecná validace attach parametru. Save text trimuje a prázdno ukládá jako null.

**Návaznosti:** _noteSection nebo otevřená _otherTreatment.

**Čas a souběh:** Controller vlastní a disposeuje hlavní State.

<a id="symbol-3c168965c1e61602"></a>

## `_RescueDialogState._chip`

**ID:** `SYMBOL-3c168965c1e61602` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:777–803` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
Widget _chip({
    required String label,
    required bool selected,
    required VoidCallback onTap,
  })
```

**Účel:** Vykreslí vybraný či nevybraný chip s přijatou akcí.

**Vstupy:** Required label, selected a VoidCallback onTap.

**Výstup:** GestureDetector s Container/Text.

**Postup:** Předá onTap; selected vybírá barvy, border a font weight.

**Vedlejší účinky:** Pouze UI kompozice.

**Chyby a meze:** Samo neukládá, nevaliduje a nečte saving. Vybraná barva není klinický verdikt.

**Návaznosti:** Výběr položky a typu sacharidu.

**Čas a souběh:** Synchronní render; životnost akce řeší caller.

<a id="symbol-88e8bbd03734681b"></a>

## `promptRescueNote`

**ID:** `SYMBOL-88e8bbd03734681b` · **Druh:** `function` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:806–843` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
Future<void> promptRescueNote(
  NavigatorState navigator,
  ScaffoldMessengerState messenger,
  int localId,
)
```

**Účel:** Nabídne kompatibilní doplnění poznámky k již uloženému localId.

**Vstupy:** NavigatorState, ScaffoldMessengerState a localId.

**Výstup:** Future\<void>.

**Postup:** Overlay context/mounted/l10n kontroluje před try. Await dialog String; trim prázdno=>return; await attach a success snackbar. Catch loguje a zobrazuje chybu.

**Vedlejší účinky:** Route, DAO update v callee a feedback.

**Chyby a meze:** Hlavní save prompt nevolá; cílené mobile/lib hledání další caller nenašlo. Po await není kontrola životnosti messengeru; i catch feedback může selhat.

**Návaznosti:** Veřejný helper s vlastním note dialogem a attach callee.

**Čas a souběh:** Používá overlay mimo State původního dialogu; není automatický krok aktuálního hlavního toku.

<a id="ui-fcf6056e39cb2441"></a>

**Místo otevření (dialog)** `UI-fcf6056e39cb2441` · `showDialog` · `mobile/lib/presentation/widgets/rescue_dialog.dart:821`: otevře dialog „Poznámka k léčbě“ s polem nejvýš 200 znaků a volbami Zrušit a Uložit. Neprázdná poznámka se dopíše k už uloženému záznamu a ukáže potvrzení, chyba ukáže hlášku; prázdný text nebo Zrušit nic nemění. V `mobile/lib` na HEAD funkci nikdo nevolá.

<a id="symbol-26c5dddc1eb872b8"></a>

## `promptRescueNote.@builder:1`

**ID:** `SYMBOL-26c5dddc1eb872b8` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:823–823` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
(_)
```

**Role callbacku:** `rescue.note.render`.

**Účel:** Vytvoří kompatibilní dialog dodatečné poznámky.

**Vstupy:** BuildContext builderu je ignorovaný.

**Výstup:** Const _RescueNoteDialog.

**Postup:** Přímá konstrukce widgetu.

**Vedlejší účinky:** UI konstrukce.

**Chyby a meze:** Samo nepřipojí poznámku k localId.

**Návaznosti:** showDialog\<String> v promptRescueNote.

**Čas a souběh:** Synchronní builder mimo State hlavního dialogu.

<a id="symbol-777950756b5ed7fb"></a>

## `attachRescueNote`

**ID:** `SYMBOL-777950756b5ed7fb` · **Druh:** `function` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:845–868` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
Future<void> attachRescueNote(int localId, String note)
```

**Účel:** Doplní poznámku místního řádku a případně spustí sync.

**Vstupy:** localId a String note; DAO/Connectivity/Sync z DI.

**Výstup:** Future\<void>; no-op pro null řádek nebo statusdeleted.

**Postup:** FindByLocalId; pak update note, updatednow a status=pending_update při serverId!=null, jinak PŮVODNÍ status. Online=>unawaited Sync.sync.

**Vedlejší účinky:** DB update a sync trigger.

**Chyby a meze:** Bez trim/length/catch/generačního guardu. Read/write jen podle localId nejsou CAS. Nenull včetně 0 určí update. Komentář o navždy uvízlém null pending_update je zastaralý: současný Sync tuto větev POSTuje.

**Návaznosti:** promptRescueNote; další přímý caller nebyl cíleně nalezen.

**Čas a souběh:** Sync má oddělený podmíněný ACK, který tento helper nenahrazuje.

<a id="symbol-f4a3ee94fa3096a5"></a>

## `_RescueNoteDialog`

**ID:** `SYMBOL-f4a3ee94fa3096a5` · **Druh:** `class` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:870–876` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
class _RescueNoteDialog
```

**Účel:** Poskytuje kompatibilní malé okno vracející text poznámky.

**Vstupy:** Bez dalších widgetových polí.

**Výstup:** StatefulWidget s route výsledkem String/null.

**Postup:** Vytvoří controllerový State a dvě tlačítka.

**Vedlejší účinky:** UI route.

**Chyby a meze:** Samo nepřipojí poznámku; trim/attach řídí prompt. Není hlavní poznámkový workflow.

**Návaznosti:** Builder promptRescueNote.

**Čas a souběh:** Controller má životnost vlastního State.

<a id="symbol-5b72125e6dadb553"></a>

## `_RescueNoteDialog.new`

**ID:** `SYMBOL-5b72125e6dadb553` · **Druh:** `constructor` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:872–872` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
const _RescueNoteDialog()
```

**Účel:** Vytvoří bezparametrový poznámkový widget.

**Vstupy:** Bez parametrů.

**Výstup:** Const _RescueNoteDialog.

**Postup:** Prázdný const konstruktor.

**Vedlejší účinky:** Pouze konstrukce.

**Chyby a meze:** Neobsahuje localId ani předchozí text.

**Návaznosti:** Builder promptRescueNote.

**Čas a souběh:** Bez času nebo IO.

<a id="symbol-b01fe9bd24b2d14b"></a>

## `_RescueNoteDialog.createState`

**ID:** `SYMBOL-b01fe9bd24b2d14b` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:874–875` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
State<_RescueNoteDialog> createState()
```

**Účel:** Vytvoří stav poznámkového okna.

**Vstupy:** Bez argumentů.

**Výstup:** Nový _RescueNoteDialogState.

**Postup:** Přímá konstrukce.

**Vedlejší účinky:** Vznik State a controlleru.

**Chyby a meze:** Samo nedělá attach/HTTP.

**Návaznosti:** Flutter lifecycle.

**Čas a souběh:** Dispose controlleru není zrušení navazující persistence.

<a id="symbol-cb3019aab5d50e7e"></a>

## `_RescueNoteDialogState`

**ID:** `SYMBOL-cb3019aab5d50e7e` · **Druh:** `class` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:878–919` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
class _RescueNoteDialogState
```

**Účel:** Drží text poznámkového okna a vrací jej calleru.

**Vstupy:** Jeden TextEditingController; l10n z context.

**Výstup:** AlertDialog s raw String výsledkem nebo null.

**Postup:** TextField má maxLength 200, maxLines3 a autofocus; cancel vrací null, save raw text.

**Vedlejší účinky:** UI vstup.

**Chyby a meze:** Bez vlastního DAO, trimu nebo saving flagu; prázdný výsledek vyřadí prompt.

**Návaznosti:** _RescueNoteDialog.createState.

**Čas a souběh:** Controller vlastní tato instance a uvolní jej v dispose.

<a id="symbol-c4cf11822b92d32a"></a>

## `_RescueNoteDialogState.dispose`

**ID:** `SYMBOL-c4cf11822b92d32a` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:881–885` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
void dispose()
```

**Účel:** Uvolní poznámkový controller.

**Vstupy:** _controller.

**Výstup:** void.

**Postup:** controller.dispose a super.dispose.

**Vedlejší účinky:** Uvolnění UI zdroje.

**Chyby a meze:** Neruší již navázaný attach helper.

**Návaznosti:** Flutter lifecycle.

**Čas a souběh:** Vrácený String žije nezávisle na controlleru.

<a id="symbol-471a79181ae66cf6"></a>

## `_RescueNoteDialogState.build`

**ID:** `SYMBOL-471a79181ae66cf6` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:887–918` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí poznámkové okno a dvě návratové akce.

**Vstupy:** l10n! a controller.

**Výstup:** AlertDialog.

**Postup:** TextField maxLength 200/maxLines3/autofocus; buttony popnull nebo raw controller.text.

**Vedlejší účinky:** Widgety a navigace v callbackách.

**Chyby a meze:** Není persistence/ACK; l10n nullassert nemá catch.

**Návaznosti:** Flutter build.

**Čas a souběh:** Synchronní render; route výsledek teprve zpracuje prompt.

<a id="symbol-541bed586c822527"></a>

## `_RescueNoteDialogState.build.@onPressed:1`

**ID:** `SYMBOL-541bed586c822527` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:909–909` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
()
```

**Role callbacku:** `rescue.note.cancel`.

**Účel:** Uzavře poznámkové okno bez textu.

**Vstupy:** Context poznámkového dialogu.

**Výstup:** Void pop bez výsledku.

**Postup:** Navigator.of(context).pop().

**Vedlejší účinky:** Zavření route.

**Chyby a meze:** Prompt prázdný/null výsledek nepřipojí.

**Návaznosti:** Cancel button poznámky.

**Čas a souběh:** Synchronní navigace.

<a id="symbol-f6a4a4041cf3c7bb"></a>

## `_RescueNoteDialogState.build.@onPressed:2`

**ID:** `SYMBOL-f6a4a4041cf3c7bb` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:913–913` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
()
```

**Role callbacku:** `rescue.note.returnText`.

**Účel:** Vrátí raw text poznámky route calleru.

**Vstupy:** Context a controller.text.

**Výstup:** Void navigace s textovým výsledkem.

**Postup:** Navigator.of(context).pop(_controller.text).

**Vedlejší účinky:** Zavření route.

**Chyby a meze:** Neprovádí vlastní trim/DAO write; o tom rozhodne prompt.

**Návaznosti:** Save button poznámky.

**Čas a souběh:** Synchronní navrácení textu, nikoli důkaz uložení.

<a id="symbol-beb5ea3cf9c5e6de"></a>

## `carbTypeLabel`

**ID:** `SYMBOL-beb5ea3cf9c5e6de` · **Druh:** `function` · **Zdroj:** `mobile/lib/presentation/widgets/rescue_dialog.dart:921–929` · **SHA256:** `5484980ef03d7b75ce64cd08845f6f14f6749524c8e250af8d77338b329ef274`.

```dart
String carbTypeLabel(AppLocalizations l10n, CarbType type)
```

**Účel:** Vybere lokalizovaný popisek typu sacharidu.

**Vstupy:** l10n a CarbType enum.

**Výstup:** String pro glucose/sucrose/mixed/other.

**Postup:** Exhaustive switch čtyř hodnot na příslušné l10n klíče.

**Vedlejší účinky:** Pouze text.

**Chyby a meze:** Nemění wire token, gramy nebo rychlost absorpce; není klinická klasifikace.

**Návaznosti:** Dialogové chipy a nastavení katalogu 256/480.

**Čas a souběh:** Překlad podle předaného l10n, nikoli samostatný reaktivní listener.
