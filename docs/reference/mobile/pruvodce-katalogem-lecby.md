# Reference katalogového kroku léčby v průvodci

[Technický tok](../../technika/pruvodce-katalogem-lecby.md) · [Původ gramáže](../../medicina/zachranne-sacharidy.md)

Celý vlastní modul má 390 řádků a 43 původních deklarací: 5 tříd, 3 konstruktory, 3 gettery, 17 metod, 1 funkci a 14 callbacků. Úpravy `0e3e13f3d` a `5ce11cc20` z 31. října 2026 (současný kód repozitáře, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026), viz [evidence vydání](../../zmeny/vydani.md)) přidaly metodu [`_RescueQuickEditorState.didChangeDependencies`](#symbol-8b2a390f1cd938de) a změnily čtení gramáže v rychlém editoru; popisují je karty `_RescueQuickEditorState`. Ostatní karty vycházejí z dřívějšího přezkumu. Každá má vlastní osmipolový význam. Navigační framework, edukační obaly, katalog a entita zůstávají doloženými kontexty. Původní inventární signatury jsou zachované v JSON; čitelné prototypy pouze vynechávají komentáře a anotace. Metadata QA není appcase.

<a id="symbol-9f0c25bdedf9a233"></a>

## `RescueStep`

**ID:** `SYMBOL-9f0c25bdedf9a233` · **Druh:** `class` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:14–51` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
class RescueStep
```

**Účel:** Nabízí nepovinnou konfiguraci katalogu léčby v průvodci v2.

**Vstupy:** WizardStepContext a vlastní UI; katalogová služba přes DI.

**Výstup:** WizardStep s ID rescue.

**Postup:** Vrací optional=true, zobrazení podle hasRescueCatalog, lokalizovaný titulek a vlastní Stateful tělo.

**Vedlejší účinky:** UI a přes tělo delegované katalogové operace.

**Chyby a meze:** Tento modul nevypočítává dávku/COB ani nevkládá záznam léčby. Samotný komentář nebo varovný text neprokazuje chování všech ostatních výpočtů.

**Návaznosti:** buildWizardV2Steps uvnitř skutečného registry.

**Čas a souběh:** Kontext viditelnosti sestavuje shell při init; není průběžnou kontrolou serveru.

<a id="symbol-c0ae8d57abc67a54"></a>

## `RescueStep.new`

**ID:** `SYMBOL-c0ae8d57abc67a54` · **Druh:** `constructor` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:34–34` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
const RescueStep()
```

**Účel:** Vytvoří deklaraci rescue kroku.

**Vstupy:** Žádné argumenty.

**Výstup:** Const RescueStep.

**Postup:** Přímý konstruktor WizardStep.

**Vedlejší účinky:** Pouze konstrukce.

**Chyby a meze:** Samo nečte katalog ani neprovádí síť.

**Návaznosti:** Registry buildWizardV2Steps.

**Čas a souběh:** Bez vlastního proměnného stavu.

<a id="symbol-987fa3edd98ab108"></a>

## `RescueStep.id`

**ID:** `SYMBOL-987fa3edd98ab108` · **Druh:** `getter` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:36–37` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
String get id
```

**Účel:** Vrací stabilní navigační identitu kroku.

**Vstupy:** Bez argumentů.

**Výstup:** String rescue.

**Postup:** Konstantní getter.

**Vedlejší účinky:** Bez zápisu.

**Chyby a meze:** Není identitou katalogové položky ani klinickým potvrzením.

**Návaznosti:** WizardController restore/persist a vyhledání kroku.

**Čas a souběh:** Progres shellu ukládá ID; neměnit význam na pořadový index.

<a id="symbol-83870fcc335a1d41"></a>

## `RescueStep.optional`

**ID:** `SYMBOL-83870fcc335a1d41` · **Druh:** `getter` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:39–40` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
bool get optional
```

**Účel:** Označuje krok jako nepovinný.

**Vstupy:** Bez argumentů.

**Výstup:** Bool true.

**Postup:** Konstantní getter.

**Vedlejší účinky:** Vlastní tělo bez vedlejších účinků.

**Chyby a meze:** Samo nevynucuje UI navigaci; skutečný shell používá canFinishHere a společnou bránu. Tento krok vlastní bránu neregistruje.

**Návaznosti:** WizardController.firstOptionalIndex a canFinishHere.

**Čas a souběh:** Viditelný registry je již filtrovaný podle showFor.

<a id="symbol-85e5f725b924f1a1"></a>

## `RescueStep.showFor`

**ID:** `SYMBOL-85e5f725b924f1a1` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:42–43` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
bool showFor(WizardStepContext ctx)
```

**Účel:** Podmíní zařazení dostupností katalogové služby ve snapshotu.

**Vstupy:** WizardStepContext ctx; hasRescueCatalog default false.

**Výstup:** ctx.hasRescueCatalog.

**Postup:** Přímé přečtení bool.

**Vedlejší účinky:** Bez dalších DI nebo HTTP volání.

**Chyby a meze:** True znamená zjištěnou registraci, nikoli serverové spojení nebo obsah katalogu.

**Návaznosti:** buildWizardV2Steps.where.

**Čas a souběh:** Shell sestaví ctx při init; tato metoda nereaguje na pozdější změnu DI.

<a id="symbol-6e5180b2cb73b30c"></a>

## `RescueStep.title`

**ID:** `SYMBOL-6e5180b2cb73b30c` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:45–47` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
String title(BuildContext context)
```

**Účel:** Vrátí lokalizovaný titulek rescue kroku.

**Vstupy:** BuildContext s AppLocalizations.

**Výstup:** wizardV2RescueTitle String.

**Postup:** AppLocalizations.of(context)! a getter textu.

**Vedlejší účinky:** Pouze lookup.

**Chyby a meze:** Nenull assert není vlastní fallback. Titulek není validační stav.

**Návaznosti:** WizardStep rozhraní; vlastní tělo stejný klíč renderuje samo.

**Čas a souběh:** Synchronní podle aktuálního locale contextu.

<a id="symbol-6d152ff2830e8809"></a>

## `RescueStep.build`

**ID:** `SYMBOL-6d152ff2830e8809` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:49–50` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vytvoří tělo rescue kroku.

**Vstupy:** BuildContext, který tělo přímo nepoužije.

**Výstup:** Const _RescueStepBody.

**Postup:** Přímá konstrukce StatefulWidget.

**Vedlejší účinky:** Vytvoření UI subtree.

**Chyby a meze:** Neukládá a neověřuje obsah.

**Návaznosti:** PageView shell volá step.build pro viditelné kroky.

**Čas a souběh:** Asynchronní načtení začíná až State.initState.

<a id="symbol-864afb62eb864d19"></a>

## `_RescueStepBody`

**ID:** `SYMBOL-864afb62eb864d19` · **Druh:** `class` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:53–58` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
class _RescueStepBody
```

**Účel:** Drží widgetový obal katalogového kroku.

**Vstupy:** Bez vlastních datových argumentů.

**Výstup:** StatefulWidget.

**Postup:** createState vytvoří vlastní State.

**Vedlejší účinky:** UI životní cyklus.

**Chyby a meze:** Nemá vlastní léčebný záznam nebo výpočet dávky.

**Návaznosti:** RescueStep.build.

**Čas a souběh:** Životnost určuje shell PageView.

<a id="symbol-05ba805677c8e43e"></a>

## `_RescueStepBody.new`

**ID:** `SYMBOL-05ba805677c8e43e` · **Druh:** `constructor` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:54–54` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
const _RescueStepBody()
```

**Účel:** Vytvoří obal těla.

**Vstupy:** Žádné argumenty.

**Výstup:** Const _RescueStepBody.

**Postup:** Přímý konstruktor.

**Vedlejší účinky:** Pouze konstrukce.

**Chyby a meze:** Samo nečte DI.

**Návaznosti:** RescueStep.build.

**Čas a souběh:** Bez vlastního stavu před createState.

<a id="symbol-0912b817b9b32cbd"></a>

## `_RescueStepBody.createState`

**ID:** `SYMBOL-0912b817b9b32cbd` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:56–57` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
State<_RescueStepBody> createState()
```

**Účel:** Vytvoří stav katalogového kroku.

**Vstupy:** Widget instance.

**Výstup:** Nový _RescueStepBodyState.

**Postup:** Přímá konstrukce.

**Vedlejší účinky:** Vznik polí items/suggestions/loading.

**Chyby a meze:** Není serverové načtení.

**Návaznosti:** Flutter lifecycle.

**Čas a souběh:** Načtení zahájí následné initState.

<a id="symbol-abc53ac053153f4f"></a>

## `_RescueStepBodyState`

**ID:** `SYMBOL-abc53ac053153f4f` · **Druh:** `class` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:60–254` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
class _RescueStepBodyState
```

**Účel:** Zobrazuje katalog a umožní rychlou editaci/přidání.

**Vstupy:** Items/suggestions prázdné, loading=true; optional katalogová služba.

**Výstup:** UI a delegované save/refresh.

**Postup:** Cache odblokuje UI, pak force refresh. Sheet vrátí hodnotu; první shodný klíč nahradí nebo přidá a optimisticky uloží přes službu.

**Vedlejší účinky:** State a callee cache/HTTP.

**Chyby a meze:** Neregistruje navigační bránu, nemá delete, type/default/verified přepínače ani vlastní busy/rollback/ACK indikátor.

**Návaznosti:** _RescueStepBody.createState a vlastní callbacky.

**Čas a souběh:** Vybrané mounted guardy nechrání první postawait setState v _addOrEdit; generační/revizní ochrana je v callee.

<a id="symbol-aa2713a42261a158"></a>

## `_RescueStepBodyState._catalog`

**ID:** `SYMBOL-aa2713a42261a158` · **Druh:** `getter` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:65–68` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
RescueCatalogService? get _catalog
```

**Účel:** Vrátí optional registrovanou katalogovou službu.

**Vstupy:** GetIt registrace RescueCatalogService.

**Výstup:** Instance služby nebo null.

**Postup:** isRegistered podmíní getIt lookup.

**Vedlejší účinky:** DI lookup.

**Chyby a meze:** Nejde o kontrolu konektivity; null nevyvolá konstrukci náhradní služby.

**Návaznosti:** _load a _addOrEdit.

**Čas a souběh:** Synchronní, opakovaný lookup po await není atomický snapshot.

<a id="symbol-1e64d6c03675060f"></a>

## `_RescueStepBodyState.initState`

**ID:** `SYMBOL-1e64d6c03675060f` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:70–74` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
void initState()
```

**Účel:** Zahájí asynchronní načtení kroku.

**Vstupy:** Bez argumentů.

**Výstup:** void.

**Postup:** super.initState; unawaited(_load()).

**Vedlejší účinky:** Rozběhne práci služby a State.

**Chyby a meze:** unawaited není catch a tělo nemá vlastní ošetření chyb _load.

**Návaznosti:** Flutter lifecycle.

**Čas a souběh:** Načtení může běžet souběžně s navigací nebo zánikem těla.

<a id="symbol-9d86375e1e2ca873"></a>

## `_RescueStepBodyState._load`

**ID:** `SYMBOL-9d86375e1e2ca873` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:76–90` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
Future<void> _load()
```

**Účel:** Načte nejprve cache a poté vynutí refresh.

**Vstupy:** Optional katalog a mounted State.

**Výstup:** Future\<void>.

**Postup:** Bez služby mounted loading=false a return. Jinak await _readCache, mounted loading=false, await refresh(force:true), mounted guard, znovu cache a mounted noop rebuild.

**Vedlejší účinky:** Delegované cache/HTTP a State.

**Chyby a meze:** Bool refresh ignoruje, vlastní catch chybí. Komentář o všem fail-open není obecnou zárukou všech UI chyb.

**Návaznosti:** initState.

**Čas a souběh:** UI se odblokuje po první cache, před dokončením refresh.

<a id="symbol-61deda2aecbf6665"></a>

## `_RescueStepBodyState._load.@setState:1`

**ID:** `SYMBOL-61deda2aecbf6665` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:81–81` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
()
```

**Stálá role callbacku:** `rescue.wizard.load.noService`.

**Účel:** Ukončí loading bez dostupné služby.

**Vstupy:** Vlastní loading.

**Výstup:** false; návrat přiřazení se ignoruje.

**Postup:** Přímé _loading=false.

**Vedlejší účinky:** State změna.

**Chyby a meze:** Mounted guard poskytuje rodič; nevrací data.

**Návaznosti:** _load null catalog větev.

**Čas a souběh:** Synchronní.

<a id="symbol-c30569f5f3aeaa8a"></a>

## `_RescueStepBodyState._load.@setState:2`

**ID:** `SYMBOL-c30569f5f3aeaa8a` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:85–85` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
()
```

**Stálá role callbacku:** `rescue.wizard.load.cacheReady`.

**Účel:** Odblokuje UI po první cache.

**Vstupy:** Vlastní loading.

**Výstup:** false.

**Postup:** Přímé přiřazení.

**Vedlejší účinky:** State změna.

**Chyby a meze:** Neprokazuje dokončení refresh.

**Návaznosti:** _load po _readCache.

**Čas a souběh:** Před await refresh; rodič testuje mounted.

<a id="symbol-d13d30cc6f028fc1"></a>

## `_RescueStepBodyState._load.@setState:3`

**ID:** `SYMBOL-d13d30cc6f028fc1` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:89–89` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
()
```

**Stálá role callbacku:** `rescue.wizard.load.rebuild`.

**Účel:** Vyžádá rebuild po druhém čtení cache.

**Vstupy:** Bez argumentů.

**Výstup:** void.

**Postup:** Prázdné tělo uvnitř setState.

**Vedlejší účinky:** Framework rebuild.

**Chyby a meze:** Sám nemění hodnoty a není ACK.

**Návaznosti:** _load po druhém _readCache.

**Čas a souběh:** Rodič testuje mounted.

<a id="symbol-88e984d8ba40335b"></a>

## `_RescueStepBodyState._readCache`

**ID:** `SYMBOL-88e984d8ba40335b` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:92–101` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
Future<void> _readCache(RescueCatalogService catalog)
```

**Účel:** Převezme vlastní položky a návrhy s dosud neznámými klíči.

**Vstupy:** RescueCatalogService catalog.

**Výstup:** Future\<void>; při mounted přepíše pole.

**Postup:** Await items a suggestions; vytvoří set itemKey; mounted guard; přiřadí items a suggestions mimo ownKeys.

**Vedlejší účinky:** Pole State; callee může číst prefs.

**Chyby a meze:** Samo nevolá setState ani nededuplikuje vlastní seznam. Filtr není přes název, gramáž nebo podobnost.

**Návaznosti:** _load a _addOrEdit.

**Čas a souběh:** Dvě čtení nejsou atomický snímek; guard až po await obou.

<a id="symbol-eab0a2ba2f5b8dd1"></a>

## `_RescueStepBodyState._readCache.@map:1`

**ID:** `SYMBOL-eab0a2ba2f5b8dd1` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:95–95` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
(i)
```

**Stálá role callbacku:** `rescue.wizard.cache.collectKey`.

**Účel:** Vybere klíč vlastní položky pro set.

**Vstupy:** RescueItem i.

**Výstup:** i.itemKey.

**Postup:** Přímý getter.

**Vedlejší účinky:** Bez změn.

**Chyby a meze:** Nevytváří ani nevaliduje identitu.

**Návaznosti:** items.map v _readCache.

**Čas a souběh:** Synchronní část po await cache.

<a id="symbol-ddd0677df13259cd"></a>

## `_RescueStepBodyState._readCache.@where:1`

**ID:** `SYMBOL-ddd0677df13259cd` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:100–100` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
(s)
```

**Stálá role callbacku:** `rescue.wizard.cache.filterSuggestion`.

**Účel:** Ponechá návrhy bez vlastního stejného klíče.

**Vstupy:** Suggestion s a ownKeys set.

**Výstup:** Bool negace contains.

**Postup:** !ownKeys.contains(s.itemKey).

**Vedlejší účinky:** Filtr seznamu.

**Chyby a meze:** Nesrovnává název nebo gramy.

**Návaznosti:** suggestions.where v _readCache.

**Čas a souběh:** Synchronní nad dříve načtenými hodnotami.

<a id="symbol-45221a1dd404b976"></a>

## `_RescueStepBodyState._addOrEdit`

**ID:** `SYMBOL-45221a1dd404b976` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:103–126` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
Future<void> _addOrEdit(RescueItem draft)
```

**Účel:** Otevře rychlý editor a převezme nenull hodnotu.

**Vstupy:** RescueItem draft a tehdejší _items.

**Výstup:** Future\<void>; cancel bez změny.

**Postup:** Await sheet, next z aktuálních items, replace první shodný key nebo append, setState, await optional save, nový lookup, cache a mounted rebuild.

**Vedlejší účinky:** UI a delegovaný katalogový zápis/push.

**Chyby a meze:** Postawait první setState nemá mounted guard. Null služba ponechá UI změnu. Bez catch/rollback/ACK. Sám nedemotuje ostatní default položky; normalizaci deleguje.

**Návaznosti:** Add custom, vlastní karta a návrh.

**Čas a souběh:** Sadu next sestavuje až po návratu sheetu; stránka nemá busy serializaci akcí.

<a id="ui-8ae8850ecb451ad0"></a>

**Místo otevření (spodní panel)** `UI-8ae8850ecb451ad0` · `showModalBottomSheet` · `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:106`: v kroku průvodce otevře přidání nebo úprava položky posuvný spodní panel rychlého editoru. Vrácená položka nahradí původní se stejným klíčem nebo se přidá a seznam se uloží; zavření editoru bez výsledku nic nezmění.

<a id="symbol-4908816111fbb090"></a>

## `_RescueStepBodyState._addOrEdit.@builder:1`

**ID:** `SYMBOL-4908816111fbb090` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:109–109` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
(_)
```

**Stálá role callbacku:** `rescue.wizard.editor.render`.

**Účel:** Vytvoří rychlý editor draftu.

**Vstupy:** Sheet context se ignoruje; zachycený draft.

**Výstup:** _RescueQuickEditor(item:draft).

**Postup:** Přímá konstrukce.

**Vedlejší účinky:** UI subtree.

**Chyby a meze:** Není save.

**Návaznosti:** showModalBottomSheet builder.

**Čas a souběh:** Návrat route rodič awaituje.

<a id="symbol-bcd82a77df6e30c5"></a>

## `_RescueStepBodyState._addOrEdit.@indexWhere:1`

**ID:** `SYMBOL-bcd82a77df6e30c5` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:113–113` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
(i)
```

**Stálá role callbacku:** `rescue.wizard.editor.matchKey`.

**Účel:** Najde první položku shodného klíče.

**Vstupy:** RescueItem i a result.

**Výstup:** Bool i.itemKey==result.itemKey.

**Postup:** Přesná rovnost klíče.

**Vedlejší účinky:** Bez změny.

**Chyby a meze:** Nesrovnává ostatní obsah; indexWhere vezme první duplicitu.

**Návaznosti:** _addOrEdit po nenull result.

**Čas a souběh:** next vzniklo z aktuálních items po await.

<a id="symbol-fc135ddf3e04f141"></a>

## `_RescueStepBodyState._addOrEdit.@setState:1`

**ID:** `SYMBOL-fc135ddf3e04f141` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:119–119` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
()
```

**Stálá role callbacku:** `rescue.wizard.editor.optimistic`.

**Účel:** Zobrazí sestavenou sadu před persistence.

**Vstupy:** List next.

**Výstup:** Přiřadí items; návrat se ignoruje.

**Postup:** _items=next.

**Vedlejší účinky:** State a rebuild.

**Chyby a meze:** Rodič nemá postawait mounted guard před tímto voláním; nejde o serverový ACK.

**Návaznosti:** _addOrEdit po replace/append.

**Čas a souběh:** Před await optional save.

<a id="symbol-7f063cbe17dea430"></a>

## `_RescueStepBodyState._addOrEdit.@setState:2`

**ID:** `SYMBOL-7f063cbe17dea430` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:124–124` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
()
```

**Stálá role callbacku:** `rescue.wizard.editor.rebuild`.

**Účel:** Vyžádá rebuild po zpětném čtení služby.

**Vstupy:** Bez argumentů.

**Výstup:** void.

**Postup:** Prázdné tělo.

**Vedlejší účinky:** Framework rebuild.

**Chyby a meze:** Samo nic nepotvrzuje a nemění.

**Návaznosti:** _addOrEdit po _readCache.

**Čas a souběh:** Rodič má mounted guard.

<a id="symbol-e2e41af6681cda75"></a>

## `_RescueStepBodyState._blankItem`

**ID:** `SYMBOL-e2e41af6681cda75` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:128–134` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
RescueItem _blankItem()
```

**Účel:** Připraví návrh vlastní katalogové položky.

**Vstupy:** DateTime.now.microsecondsSinceEpoch a prázdnost _items.

**Výstup:** RescueItem custom_<čas>, name prázdné, default při prázdném seznamu.

**Postup:** Přímý konstruktor s ostatními doménovými defaulty.

**Vedlejší účinky:** Pouze paměť.

**Chyby a meze:** Časový klíč není prokázaná globální UUID jedinečnost; gramáž zůstane null a typ other.

**Návaznosti:** Add custom callback.

**Čas a souběh:** Klíč vzniká při otevření; změna jména jej nemění.

<a id="symbol-031acc6e186eb533"></a>

## `_RescueStepBodyState.build`

**ID:** `SYMBOL-031acc6e186eb533` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:136–188` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí nepovinný katalogový krok s edukací a akcemi.

**Vstupy:** l10n!, Theme, loading a oba seznamy.

**Výstup:** Column s titulkem, kartami, progress nebo seznamy a optional patičkou.

**Postup:** Render how/warn textů; při loaded vlastní položky/add a návrhy, nebo unavailable jen pokud obě sady prázdné.

**Vedlejší účinky:** Widgety a připojené callbacky.

**Chyby a meze:** Unavailable nerozlišuje skutečný HTTP výpadek od legitimně prázdného katalogu. Varování o doporučené dávce je produktový text, ne nové ověření celého bolus modelu.

**Návaznosti:** Flutter build skrz shell.

**Čas a souběh:** Render lokálního snapshotu; UI není serverový ACK.

<a id="symbol-dff084698fd92d29"></a>

## `_RescueStepBodyState.build.@onPressed:1`

**ID:** `SYMBOL-dff084698fd92d29` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:170–170` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
()
```

**Stálá role callbacku:** `rescue.wizard.addCustom`.

**Účel:** Otevře nový vlastní návrh.

**Vstupy:** Klik; aktuální _items a now.

**Výstup:** void přes unawaited.

**Postup:** _blankItem a _addOrEdit.

**Vedlejší účinky:** Modal editor a případné pozdější save.

**Chyby a meze:** Nečeká na výsledek a nepřidává catch.

**Návaznosti:** OutlinedButton přidání.

**Čas a souběh:** Klíč/prvnídefault vzniknou při kliknutí.

<a id="symbol-4a39bf2463780ec7"></a>

## `_RescueStepBodyState._itemTile`

**ID:** `SYMBOL-4a39bf2463780ec7` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:190–219` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
Widget _itemTile(
    BuildContext context,
    AppLocalizations l10n,
    RescueItem item,
  )
```

**Účel:** Zobrazí vlastní položku a rychlou editaci.

**Vstupy:** Context, l10n a RescueItem.

**Výstup:** Card/ListTile s ikonou, názvem a gramovou informací.

**Postup:** Prázdný název nahradí jednotkou. hasGrams zobrazí g/jednotku a při false verified připojí varování; jinak unknown v error barvě. Tap edituje.

**Vedlejší účinky:** UI.

**Chyby a meze:** Check ikona není důkaz gramové verifikace. Typ, note a default se zde nevykreslují; hasGrams není finite validátor.

**Návaznosti:** Body build pro vlastní položky.

**Čas a souběh:** Bez měření času nebo změny dat při renderu.

<a id="symbol-6ca7552e81a350c4"></a>

## `_RescueStepBodyState._itemTile.@onTap:1`

**ID:** `SYMBOL-6ca7552e81a350c4` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:216–216` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
()
```

**Stálá role callbacku:** `rescue.wizard.item.edit`.

**Účel:** Otevře rychlou editaci vlastní položky.

**Vstupy:** Zachycený item.

**Výstup:** void přes unawaited.

**Postup:** _addOrEdit(item).

**Vedlejší účinky:** Sheet/případný save.

**Chyby a meze:** Není serverové potvrzení ani busy guard.

**Návaznosti:** ListTile onTap.

**Čas a souběh:** Asynchronní práce běží mimo callback čekání.

<a id="symbol-6a56f6b3b5e8ff9c"></a>

## `_RescueStepBodyState._suggestionTile`

**ID:** `SYMBOL-6a56f6b3b5e8ff9c` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:221–253` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
Widget _suggestionTile(
    BuildContext context,
    AppLocalizations l10n,
    RescueItem suggestion,
  )
```

**Účel:** Zobrazí návrh a otevře jeho rychlý editor.

**Vstupy:** Context, l10n a suggestion.

**Výstup:** Card/ListTile s name, známými g nebo unknown a add ikonou.

**Postup:** Tap copyWith isDefault podle prázdnosti items a _addOrEdit; key/type/note a ostatní metadata se zachovají.

**Vedlejší účinky:** UI; skutečný save až po editoru.

**Chyby a meze:** Návrh není automaticky přijatý nebo nezávisle ověřený. Jeho note, typ a verified upozornění tile neukazuje.

**Návaznosti:** Body build pro filtrované suggestions.

**Čas a souběh:** Default rozhodnutí v okamžiku tapu; callback neawaituje celý save.

<a id="symbol-0d5fe107433ae456"></a>

## `_RescueStepBodyState._suggestionTile.@onTap:1`

**ID:** `SYMBOL-0d5fe107433ae456` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:246–250` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
()
```

**Stálá role callbacku:** `rescue.wizard.suggestion.edit`.

**Účel:** Připraví návrh k přijetí v editoru.

**Vstupy:** Suggestion a prázdnost items.

**Výstup:** void přes unawaited.

**Postup:** copyWith isDefault=_items.isEmpty; _addOrEdit.

**Vedlejší účinky:** Sheet, nikoli automatický save.

**Chyby a meze:** Zachová key/type/note. Samotný tap neověřuje gramáž.

**Návaznosti:** Suggestion ListTile onTap.

**Čas a souběh:** Prázdnost se čte při tapu.

<a id="symbol-c6ab14d80eefdade"></a>

## `_fmtGrams`

**ID:** `SYMBOL-c6ab14d80eefdade` · **Druh:** `function` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:256–258` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
String _fmtGrams(double grams)
```

**Účel:** Formátuje gramáž k zobrazení a předvyplnění.

**Vstupy:** double grams v g/jednotku.

**Výstup:** String s 0 místy při rovnosti roundToDouble, jinak 1 místem.

**Postup:** Porovnání a toStringAsFixed.

**Vedlejší účinky:** Pouze String.

**Chyby a meze:** Bez finite/rozsahové kontroly nebo locale. Je to samostatná původní definice wizardu, ne alias stejně pojmenované Settings funkce.

**Návaznosti:** Oba tile a init rychlého editoru.

**Čas a souběh:** Samotný render hodnotu nezapisuje; předvyplněný zkrácený text může následné Save uložit.

<a id="symbol-783f571443750921"></a>

## `_RescueQuickEditor`

**ID:** `SYMBOL-783f571443750921` · **Druh:** `class` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:260–271` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
class _RescueQuickEditor
```

**Účel:** Nabídne zkrácený editor jména, jednotky a gramáže.

**Vstupy:** Required RescueItem item.

**Výstup:** StatefulWidget vracející RescueItem přes Navigator.pop.

**Postup:** Předvyplní tři texty; Save jen lokálně navrátí copyWith.

**Vedlejší účinky:** UI sheet.

**Chyby a meze:** Nemá typový/default/verified ovladač, delete nebo vlastní síť. Typ a ostatní nepsaná metadata dědí.

**Návaznosti:** _addOrEdit builder.

**Čas a souběh:** Persistence začíná až v rodiči po návratu.

<a id="symbol-cd4632bcb938a5c2"></a>

## `_RescueQuickEditor.new`

**ID:** `SYMBOL-cd4632bcb938a5c2` · **Druh:** `constructor` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:265–265` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
const _RescueQuickEditor({required this.item})
```

**Účel:** Připojí původní položku k editoru.

**Vstupy:** Required this.item.

**Výstup:** Const _RescueQuickEditor.

**Postup:** Přímé přiřazení final pole.

**Vedlejší účinky:** Pouze konstrukce.

**Chyby a meze:** Nevaliduje hodnoty nebo původ gramáže.

**Návaznosti:** _addOrEdit builder.

**Čas a souběh:** Snapshot draftu v okamžiku vytvoření.

<a id="symbol-e0863b658ede6571"></a>

## `_RescueQuickEditor.createState`

**ID:** `SYMBOL-e0863b658ede6571` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:269–270` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
State<_RescueQuickEditor> createState()
```

**Účel:** Vytvoří stav rychlého editoru.

**Vstupy:** Widget instance.

**Výstup:** Nový _RescueQuickEditorState.

**Postup:** Přímá konstrukce.

**Vedlejší účinky:** Vznik UI State.

**Chyby a meze:** Controllery vzniknou až initState.

**Návaznosti:** Flutter lifecycle.

**Čas a souběh:** Životnost určuje modal sheet.

<a id="symbol-7bda9b673af29bb5"></a>

## `_RescueQuickEditorState`

**ID:** `SYMBOL-7bda9b673af29bb5` · **Druh:** `class` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:273–416` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
class _RescueQuickEditorState
```

**Účel:** Drží tři texty a chybu jména pro rychlý editor.

**Vstupy:** Name/unit/grams controllery a nullable nameError.

**Výstup:** Formulář a lokální návrat položky.

**Postup:** Předvyplnění z item; [`didChangeDependencies`](#symbol-8b2a390f1cd938de) gramáž jednou převede na desetinnou čárku podle jazyka. Save blokuje prázdné jméno a v současném kódu repozitáře (úprava `5ce11cc20`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026), viz [evidence vydání](../../zmeny/vydani.md)) také nečitelnou, nulovou nebo zápornou gramáž (chyba u pole, vypnuté Uložit); verified odvozuje z kladné gramáže. Ve vydaném APK 1.41.0+55 blokovalo jen prázdné jméno.

**Vedlejší účinky:** State a navigace.

**Chyby a meze:** Nemá explicitní potvrzovací switch gramáže; kladný Save nastaví true i u nezměněného návrhu. Není měření nebo klinické ověření.

**Návaznosti:** _RescueQuickEditor.createState.

**Čas a souběh:** Bez busy stavu; samotný návrat není persistentní zápis.

<a id="symbol-6100a3b42e24139a"></a>

## `_RescueQuickEditorState.initState`

**ID:** `SYMBOL-6100a3b42e24139a` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:279–292` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
void initState()
```

**Účel:** Předvyplní tři controllery.

**Vstupy:** widget.item.

**Výstup:** void; texty name/unit a gramáž nebo prázdno.

**Postup:** super, dva přímé texty, hasGrams ? _fmtGrams : prázdné.

**Vedlejší účinky:** Vytvoření controllerů.

**Chyby a meze:** Neznámou gramáž neodhaduje. Formát 0/1 míst může zkrátit přesnost před dalším Save; hasGrams není finite validace.

**Návaznosti:** Flutter lifecycle.

**Čas a souběh:** Jednorázové předvyplnění; neaktualizuje se živě při pozdějším refresh katalogu.

<a id="symbol-8b2a390f1cd938de"></a>

## `_RescueQuickEditorState.didChangeDependencies`

**ID:** `SYMBOL-8b2a390f1cd938de` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:296–305` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
void didChangeDependencies()
```

**Účel:** Jednou převede předvyplněnou gramáž rychlého editoru na desetinnou čárku podle jazyka aplikace.

**Vstupy:** Příznak `_lokalizovano`, text `_grams` z initState a jazyk z kontextu.

**Výstup:** void; v cs/sk například „12,5“ místo „12.5“, v en a bez lokalizace beze změny.

**Postup:** super; při nastaveném příznaku konec; jinak příznak nastaví a text projde `desetinnaCarkaVTextuUi`.

**Vedlejší účinky:** Přepíše text controlleru; nic neukládá.

**Chyby a meze:** Mění jen oddělovač, ne počet míst; zaokrouhlení `_fmtGrams` zůstává. Pozdější změna jazyka text nepřevede. Čtení gramáže přijímá čárku i tečku ([`chybaGramuLecbyHypo`](cisla-vyzivovy-formular.md#symbol-daf18444558fa4fe), [`gramyLecbyHypoZTextu`](cisla-vyzivovy-formular.md#symbol-8cfe972899937216)).

**Návaznosti:** Flutter lifecycle po initState; platí v současném kódu repozitáře (úprava `0e3e13f3d`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026), viz [evidence vydání](../../zmeny/vydani.md)).

**Čas a souběh:** Jednorázově při prvním sestavení editoru.

<a id="symbol-592a1ba12cfbe501"></a>

## `_RescueQuickEditorState.dispose`

**ID:** `SYMBOL-592a1ba12cfbe501` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:307–313` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
void dispose()
```

**Účel:** Uvolní tři textové controllery.

**Vstupy:** _name, _unit a _grams.

**Výstup:** void.

**Postup:** Dispose všech tří a super.dispose.

**Vedlejší účinky:** Uvolnění UI prostředků.

**Chyby a meze:** Neruší pozdější práci rodičovského save.

**Návaznosti:** Flutter lifecycle.

**Čas a souběh:** Navrácená immutable hodnota není navázaná na controllery.

<a id="symbol-ae1ad2ac6b4cbf7d"></a>

## `_RescueQuickEditorState._save`

**ID:** `SYMBOL-ae1ad2ac6b4cbf7d` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:315–337` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
void _save()
```

**Účel:** Vrátí lokálně upravenou položku po minimální validaci.

**Vstupy:** Texty a původní widget.item.

**Výstup:** Void; prázdné jméno zůstane s chybou, jinak pop copyWith.

**Postup:** Trim name a nonempty guard. V současném kódu repozitáře (úprava `5ce11cc20`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026), viz [evidence vydání](../../zmeny/vydani.md)) vrátí bez uložení, když [`chybaGramuLecbyHypo`](cisla-vyzivovy-formular.md#symbol-daf18444558fa4fe) hlásí chybu; gramy převede [`gramyLecbyHypoZTextu`](cisla-vyzivovy-formular.md#symbol-8cfe972899937216). Jen >0 zachová, prázdné pole dá clearGrams=true. Ve vydaném APK 1.41.0+55: parse po trim/comma a nečitelné, nulové i záporné gramy vymazaly gramáž (clearGrams=true). Jednotka default ks. gramsVerified je právě parsované nenull>0.

**Vedlejší účinky:** State chyba nebo Navigator.pop.

**Chyby a meze:** Strop 500 neopakuje (FIND-D3-755); konečnost hlídá parser. Prázdný text gramáž vymaže; nečitelný, nulový nebo záporný text v současném kódu repozitáře uložení zastaví a dosavadní gramáž zůstane. Save kladné předvyplněné hodnoty automaticky nastaví verified=true, i bez změny textu. Není HTTP ACK ani nezávislé ověření.

**Návaznosti:** Save tlačítko sheetu.

**Čas a souběh:** Synchronní; key/type/default/sortOrder/note dědí copyWith. Null gramy skutečně vymaže explicitní clearGrams.

<a id="symbol-eeb1f20ab44ed5d5"></a>

## `_RescueQuickEditorState._save.@setState:1`

**ID:** `SYMBOL-eeb1f20ab44ed5d5` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:319–319` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
()
```

**Stálá role callbacku:** `rescue.wizard.name.showError`.

**Účel:** Zobrazí chybějící název.

**Vstupy:** L10n rescueItemNameRequired.

**Výstup:** Přiřazený String; návrat se ignoruje.

**Postup:** _nameError=... .

**Vedlejší účinky:** State a rebuild.

**Chyby a meze:** Pouze name guard; nevaliduje gramy.

**Návaznosti:** _save prázdný trimmed name.

**Čas a souběh:** Synchronní; po setState rodič return.

<a id="symbol-2fdc6d0bac8efbf6"></a>

## `_RescueQuickEditorState.build`

**ID:** `SYMBOL-2fdc6d0bac8efbf6` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:339–415` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí zkrácený editor a dvě akce.

**Vstupy:** l10n!, controllery, nameError a viewInsets.

**Výstup:** Scroll Column v Padding.

**Postup:** Name TextField max 80 s errorText; unit max 20; gramy number decimal, v současném kódu repozitáře (úprava `5ce11cc20`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026), viz [evidence vydání](../../zmeny/vydani.md)) s klíčem `pruvodce_lecba_hypo_gramy`, `errorText` z [`chybaGramuLecbyHypo`](cisla-vyzivovy-formular.md#symbol-daf18444558fa4fe) a překreslením při změně; stále text ověřte na obalu; Cancel a Save (klíč `pruvodce_lecba_hypo_ulozit`), vypnuté při chybě gramáže. Ve vydaném APK 1.41.0+55 gramy errorText nemají.

**Vedlejší účinky:** Widgety a navigace.

**Chyby a meze:** UI délky nejsou programové délkové guardy _save. Chyba jména se při psaní sama nemaže. Není checkbox potvrzení ani stav serveru.

**Návaznosti:** Flutter build.

**Čas a souběh:** Bez async busy flagu; odsazení reaguje na klávesnici.

<a id="symbol-1edae724e62dea2d"></a>

## `_RescueQuickEditorState.build.@onPressed:1`

**ID:** `SYMBOL-1edae724e62dea2d` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/rescue_step.dart:399–399` · **SHA256:** `59be447d2208a13ee52c4792feb20e7f652bb47ccf352bfd68f55444bbc04450`.

```dart
()
```

**Stálá role callbacku:** `rescue.wizard.editor.cancel`.

**Účel:** Zavře editor bez hodnoty.

**Vstupy:** BuildContext.

**Výstup:** void.

**Postup:** Navigator.of(context).pop().

**Vedlejší účinky:** Uzavření route.

**Chyby a meze:** Rodič null result neukládá; žádný rollback serveru zde není potřeba.

**Návaznosti:** Cancel TextButton.

**Čas a souběh:** Synchronní navigace.
