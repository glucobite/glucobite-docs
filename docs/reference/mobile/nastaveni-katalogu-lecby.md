# Reference nastavení katalogu léčby

[Technický tok](../../technika/nastaveni-katalogu-lecby.md) · [Původ gramáže](../../medicina/zachranne-sacharidy.md)

Celý vlastní modul má 524 řádků a 53 původních deklarací: 4 třídy, 2 konstruktory, 19 metod, 1 getter, 1 funkci a 26 callbacků. Úpravy `0e3e13f3d` a `5ce11cc20` z 31. října 2026 (současný kód repozitáře, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)) přidaly metodu [`_RescueItemEditorState.didChangeDependencies`](#symbol-c0446608c703085a) a změnily čtení gramáže v editoru; popisují je karty `_RescueItemEditorState`. Ostatní karty vycházejí z dřívějšího přezkumu. Každá má individuální osmipolový význam. Katalogová služba, doménová entita a serverové vstupy jsou návaznosti, nikoli nové vlastní definice tohoto modulu. Původní inventární signatura zůstává v JSON; čitelný prototyp vynechává pouze komentáře a anotace. Statické čtení a kontroly dokumentačních metadat nejsou aplikační nebo klinické případy.

<a id="symbol-a86371f6f62097a1"></a>

## `RescueItemsPage`

**ID:** `SYMBOL-a86371f6f62097a1` · **Druh:** `class` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:31–36` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
class RescueItemsPage
```

**Účel:** Zpřístupňuje vlastní katalog léčby, návrhy a editor položky.

**Vstupy:** Key widgetu; katalogová služba přes DI, l10n a vlastní State.

**Výstup:** StatefulWidget stránky /rescue-items.

**Postup:** State načte cache a vynutí refresh; stránka vykreslí vlastní položky a dosud nepřijaté návrhy, přidání, editaci a delete.

**Vedlejší účinky:** UI a delegované cache/HTTP operace.

**Chyby a meze:** Není záznamem podané léčby ani klinickým ověřením gramáže. Stav UI sám neprokazuje durable nebo serverový zápis.

**Návaznosti:** GoRoute /rescue-items; menu a legacy výzva dialogu léčby.

**Čas a souběh:** Asynchronní načtení/uložení má konkrétní mounted kontroly, nikoli univerzální lifecycle bariéru.

<a id="symbol-66b93bb22955fe6d"></a>

## `RescueItemsPage.new`

**ID:** `SYMBOL-66b93bb22955fe6d` · **Druh:** `constructor` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:32–32` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
const RescueItemsPage({super.key})
```

**Účel:** Vytvoří prázdnou katalogovou stránku.

**Vstupy:** Optional super.key.

**Výstup:** Const RescueItemsPage.

**Postup:** Přímý konstruktor bez dalších polí.

**Vedlejší účinky:** Pouze konstrukce.

**Chyby a meze:** Nenačítá ani neukládá katalog.

**Návaznosti:** Router builder.

**Čas a souběh:** Stav vznikne až createState.

<a id="symbol-d5ecf92b42d9fa79"></a>

## `RescueItemsPage.createState`

**ID:** `SYMBOL-d5ecf92b42d9fa79` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:34–35` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
State<RescueItemsPage> createState()
```

**Účel:** Vytvoří stav katalogové stránky.

**Vstupy:** Instance widgetu.

**Výstup:** Nový _RescueItemsPageState.

**Postup:** Přímá konstrukce.

**Vedlejší účinky:** Vznik polí items/suggestions/loading.

**Chyby a meze:** Samo nespouští HTTP.

**Návaznosti:** Flutter lifecycle.

**Čas a souběh:** Životnost určuje framework; vlastní dispose zde není.

<a id="symbol-323932f022d096ad"></a>

## `_RescueItemsPageState`

**ID:** `SYMBOL-323932f022d096ad` · **Druh:** `class` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:38–345` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
class _RescueItemsPageState
```

**Účel:** Drží zobrazený katalog a provádí optimistické UI změny.

**Vstupy:** Items/suggestions defaultprázdné; loading=true; optional služba z DI.

**Výstup:** Widgety a volání save/delete služby.

**Postup:** Po cache odblokuje UI a čeká na force refresh. Edit vrací položku, nahrazuje první stejný klíč nebo přidá; delete vyžaduje potvrzení.

**Vedlejší účinky:** State a delegované persistence.

**Chyby a meze:** Nemá vlastní save busy flag, transakci nebo catch všech akcí. Chybějící služba může ponechat jen UI změnu. Editor nevyžaduje známé gramy.

**Návaznosti:** RescueItemsPage.createState a vlastní callbacky.

**Čas a souběh:** Page guardy nenahrazují generační/revizní ochrany služby; postawait edit/delete nemají nový mounted guard před prvním setState.

<a id="symbol-a5b74ac5ac7c0219"></a>

## `_RescueItemsPageState._catalog`

**ID:** `SYMBOL-a5b74ac5ac7c0219` · **Druh:** `getter` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:43–46` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
RescueCatalogService? get _catalog
```

**Účel:** Získá optional registrovanou katalogovou službu.

**Vstupy:** GetIt registrace RescueCatalogService.

**Výstup:** Služba nebo null.

**Postup:** isRegistered rozhodne, zda volat getIt nebo vrátit null.

**Vedlejší účinky:** DI lookup.

**Chyby a meze:** Nevytvoří náhradní službu a neprokazuje dostupnost serveru.

**Návaznosti:** _load, _persist a _delete.

**Čas a souběh:** Synchronní getter; opakovaná volání mohou proběhnout v jiném stavu DI.

<a id="symbol-d0be8f60b9d4c74d"></a>

## `_RescueItemsPageState.initState`

**ID:** `SYMBOL-d0be8f60b9d4c74d` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:48–52` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
void initState()
```

**Účel:** Zahájí načtení stránky.

**Vstupy:** Bez argumentů.

**Výstup:** void.

**Postup:** super.initState a _load bez await.

**Vedlejší účinky:** Spuštění asynchronní práce.

**Chyby a meze:** Toto tělo nemá catch a není čekatelný inicializační Future.

**Návaznosti:** Flutter lifecycle.

**Čas a souběh:** UI zatím zobrazuje loading.

<a id="symbol-7efb7bd6a876dc4a"></a>

## `_RescueItemsPageState._load`

**ID:** `SYMBOL-7efb7bd6a876dc4a` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:54–67` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
Future<void> _load()
```

**Účel:** Načte cache a následně vynutí serverový refresh.

**Vstupy:** Optional catalog a mounted State.

**Výstup:** Future\<void>.

**Postup:** Bez služby nastaví loading=false jen při mounted. Jinak await _readCache, mounted loading=false, await refresh(force:true), mounted guard, znovu _readCache a případný noop setState.

**Vedlejší účinky:** Cache/HTTP přes službu, State změny.

**Chyby a meze:** Nemá vlastní catch. Bool refresh ignoruje; dokončení nemusí znamenat změnu dat ani serverový úspěch.

**Návaznosti:** initState.

**Čas a souběh:** UI se odblokuje po prvním cache čtení ještě před dokončením refresh.

<a id="symbol-20c9b9e449eb7d10"></a>

## `_RescueItemsPageState._load.@setState:1`

**ID:** `SYMBOL-20c9b9e449eb7d10` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:57–57` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
()
```

**Stálá role callbacku:** `rescue.settings.load.noService`.

**Účel:** Ukončí loading při chybějící službě.

**Vstupy:** Vlastní loading.

**Výstup:** loading=false; návrat přiřazení se ignoruje.

**Postup:** Přímé přiřazení.

**Vedlejší účinky:** State změna.

**Chyby a meze:** Mounted kontroluje rodič; nenahrazuje službu ani data.

**Návaznosti:** _load null catalog větev.

**Čas a souběh:** Synchronní.

<a id="symbol-7e4b3adf78ac208d"></a>

## `_RescueItemsPageState._load.@setState:2`

**ID:** `SYMBOL-7e4b3adf78ac208d` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:62–62` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
()
```

**Stálá role callbacku:** `rescue.settings.load.cacheReady`.

**Účel:** Odblokuje stránku po prvním čtení cache.

**Vstupy:** Vlastní loading.

**Výstup:** loading=false.

**Postup:** Přímé přiřazení.

**Vedlejší účinky:** State změna.

**Chyby a meze:** Není potvrzení serverového refresh.

**Návaznosti:** _load po _readCache a mounted testu.

**Čas a souběh:** Proběhne před await force refresh.

<a id="symbol-21f7620c33204ed9"></a>

## `_RescueItemsPageState._load.@setState:3`

**ID:** `SYMBOL-21f7620c33204ed9` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:66–66` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
()
```

**Stálá role callbacku:** `rescue.settings.load.rebuild`.

**Účel:** Vyvolá render po druhém cache čtení.

**Vstupy:** Žádné hodnoty callbacku.

**Výstup:** void.

**Postup:** Prázdné tělo; setState samo požádá o rebuild.

**Vedlejší účinky:** Překreslení.

**Chyby a meze:** Samo nemění items; přiřadil je _readCache.

**Návaznosti:** _load po refresh/čtení a mounted testu.

**Čas a souběh:** Synchronní.

<a id="symbol-7bf5d8c79fc2e1cf"></a>

## `_RescueItemsPageState._readCache`

**ID:** `SYMBOL-7bf5d8c79fc2e1cf` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:69–78` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
Future<void> _readCache(RescueCatalogService catalog)
```

**Účel:** Převezme uživatelské položky a odfiltruje již přijaté návrhy.

**Vstupy:** Předaný RescueCatalogService.

**Výstup:** Future\<void>; při mounted přepíše obě pole.

**Postup:** Await items a suggestions; ownKeys=itemKey set. Po mounted testu přiřadí items a suggestions s klíčem mimo ownKeys.

**Vedlejší účinky:** Pouze místní State pole; callee může číst prefs.

**Chyby a meze:** Samo nevolá setState a nededuplikuje vlastní položky. Filtr je přesná shoda klíče, nikoli názvu nebo gramáže.

**Návaznosti:** _load a _persist.

**Čas a souběh:** Dvě cache čtení nejsou jeden atomický snímek; mounted test je až po nich.

<a id="symbol-3f080fdda2b2c919"></a>

## `_RescueItemsPageState._readCache.@map:1`

**ID:** `SYMBOL-3f080fdda2b2c919` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:72–72` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
(i)
```

**Stálá role callbacku:** `rescue.settings.cache.collectKey`.

**Účel:** Vybere identitu uživatelské položky pro filtr návrhů.

**Vstupy:** RescueItem i.

**Výstup:** String itemKey.

**Postup:** Vrátí i.itemKey.

**Vedlejší účinky:** Bez IO.

**Chyby a meze:** Nevaliduje klíč ani nevytváří novou identitu.

**Návaznosti:** items.map před toSet.

**Čas a souběh:** Synchronní průchod cache.

<a id="symbol-de2c59e9ef9868f6"></a>

## `_RescueItemsPageState._readCache.@where:1`

**ID:** `SYMBOL-de2c59e9ef9868f6` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:77–77` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
(s)
```

**Stálá role callbacku:** `rescue.settings.cache.filterSuggestion`.

**Účel:** Ponechá pouze návrh s dosud nevlastněným klíčem.

**Vstupy:** RescueItem s a ownKeys set.

**Výstup:** bool !ownKeys.contains(s.itemKey).

**Postup:** Přesný set lookup.

**Vedlejší účinky:** Bez IO.

**Chyby a meze:** Neshoduje podle názvu nebo gramáže a nededuplikuje návrhy mezi sebou.

**Návaznosti:** suggestions.where.

**Čas a souběh:** Synchronní filtr aktuálního snímku.

<a id="symbol-3552363d79f310e7"></a>

## `_RescueItemsPageState._persist`

**ID:** `SYMBOL-3552363d79f310e7` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:80–88` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
Future<void> _persist(List<RescueItem> items)
```

**Účel:** Optimisticky zobrazí sadu a požádá službu o uložení.

**Vstupy:** List\<RescueItem> items.

**Výstup:** Future\<void>.

**Postup:** Nejprve setState(items), potom await _catalog?.save. Získá službu znovu; při nenull přečte cache a mounted noop setState.

**Vedlejší účinky:** UI a delegovaný save/push.

**Chyby a meze:** První setState nemá vlastní mounted guard. Null služba znamená žádné uložení; úspěšný Future služby není serverový ACK. Bez vlastní rollback UI.

**Návaznosti:** _edit.

**Čas a souběh:** Čeká i na službou zahájený push; souběžné akce nemají page-level busy zámek.

<a id="symbol-fd8aff975b26753b"></a>

## `_RescueItemsPageState._persist.@setState:1`

**ID:** `SYMBOL-fd8aff975b26753b` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:81–81` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
()
```

**Stálá role callbacku:** `rescue.settings.persist.optimistic`.

**Účel:** Před uložením zobrazí přijatou sadu.

**Vstupy:** List items.

**Výstup:** _items=items; návrat se ignoruje.

**Postup:** Přímé přiřazení reference.

**Vedlejší účinky:** State změna.

**Chyby a meze:** Bez mounted guardu tohoto prvního setState; není durable potvrzení.

**Návaznosti:** Začátek _persist.

**Čas a souběh:** Před await služby.

<a id="symbol-5cc1abdad88e7269"></a>

## `_RescueItemsPageState._persist.@setState:2`

**ID:** `SYMBOL-5cc1abdad88e7269` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:86–86` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
()
```

**Stálá role callbacku:** `rescue.settings.persist.rebuild`.

**Účel:** Překreslí znovu načtený katalog.

**Vstupy:** Bez parametrů.

**Výstup:** void.

**Postup:** Prázdné tělo setState.

**Vedlejší účinky:** Rebuild.

**Chyby a meze:** Data už přiřadil _readCache; callback neověřuje serverový ACK.

**Návaznosti:** _persist po cache čtení a mounted testu.

**Čas a souběh:** Po await.

<a id="symbol-43f328a0a08b5345"></a>

## `_RescueItemsPageState._edit`

**ID:** `SYMBOL-43f328a0a08b5345` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:91–115` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
Future<void> _edit(RescueItem item)
```

**Účel:** Otevře editor a převezme jeho nenull návrat.

**Vstupy:** RescueItem item a současné items.

**Výstup:** Future\<void>; cancel bez změny.

**Postup:** Await sheet; nenull result nahrazuje první stejný itemKey nebo se přidá. Je-li výchozí, ostatní odlišné klíče odznačí. Await _persist(next).

**Vedlejší účinky:** UI sheet a delegované uložení.

**Chyby a meze:** Po await nemá mounted guard před _persist. Zachování klíče je smlouva editoru; metoda se neopírá o název. Sama nepotvrdí server.

**Návaznosti:** Item card, přidání vlastní položky a suggestion card.

**Čas a souběh:** Sadu next sestaví až po zavření editoru z tehdejšího _items.

<a id="ui-1edf784549200337"></a>

**Místo otevření (spodní panel)** `UI-1edf784549200337` · `showModalBottomSheet` · `mobile/lib/presentation/pages/settings/rescue_items_page.dart:92`: úprava nebo přidání položky katalogu léčby otevře posuvný spodní panel editoru položky. Vrácená položka nahradí původní se stejným klíčem nebo se přidá, výchozí může být jen jedna a seznam se uloží; zavření editoru bez výsledku nic nezmění.

<a id="symbol-a67349c52bb1a23d"></a>

## `_RescueItemsPageState._edit.@builder:1`

**ID:** `SYMBOL-a67349c52bb1a23d` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:96–96` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
(_)
```

**Stálá role callbacku:** `rescue.settings.editor.render`.

**Účel:** Vytvoří editor předané položky.

**Vstupy:** Builder context je ignorovaný; uzavřený item.

**Výstup:** _RescueItemEditor.

**Postup:** Konstrukce s item.

**Vedlejší účinky:** Widget.

**Chyby a meze:** Samo neukládá ani nevytváří nový klíč.

**Návaznosti:** showModalBottomSheet v _edit.

**Čas a souběh:** Synchronní builder.

<a id="symbol-ab6ba8ccca655e35"></a>

## `_RescueItemsPageState._edit.@indexWhere:1`

**ID:** `SYMBOL-ab6ba8ccca655e35` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:100–100` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
(i)
```

**Stálá role callbacku:** `rescue.settings.editor.matchKey`.

**Účel:** Najde první stejný klíč vrácené položky.

**Vstupy:** RescueItem i a result.itemKey.

**Výstup:** bool přesné rovnosti.

**Postup:** i.itemKey==result.itemKey.

**Vedlejší účinky:** Bez IO.

**Chyby a meze:** Nevynucuje jedinečnost více výskytů klíče; rodič nahradí první.

**Návaznosti:** next.indexWhere.

**Čas a souběh:** Synchronní po návratu sheetu.

<a id="symbol-feb002685aa23f68"></a>

## `_RescueItemsPageState._delete`

**ID:** `SYMBOL-feb002685aa23f68` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:117–138` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
Future<void> _delete(RescueItem item)
```

**Účel:** Po potvrzení odstraní položku z UI a požádá o explicitní delete.

**Vstupy:** RescueItem item a l10n.

**Výstup:** Future\<void>; bez confirmed=true no-op.

**Postup:** Await confirm dialog; pak setState vyfiltruje všechny stejné klíče a await _catalog?.delete(key).

**Vedlejší účinky:** UI a katalogový tombstone/HTTP v callee.

**Chyby a meze:** Postawait setState nemá mounted guard; null služba provede pouze UI změnu. Není vlastní catch/rollback ani mazání historické léčby.

**Návaznosti:** Delete ikona vlastní položky.

**Čas a souběh:** Místní UI odstranění předchází dokončení vzdáleného delete.

<a id="ui-3537b59aac7513ed"></a>

**Místo otevření (dialog)** `UI-3537b59aac7513ed` · `showDialog` · `mobile/lib/presentation/pages/settings/rescue_items_page.dart:119`: ikona smazání vlastní položky otevře dialog „Smazat „…“? Dřívější záznamy léčby zůstanou beze změny.“ s volbami Zrušit a „Smazat položku“. Jen potvrzení položku odebere ze seznamu a požádá službu o smazání; Zrušit nebo zavření nic nemaže.

<a id="symbol-be572bf2522d1dfd"></a>

## `_RescueItemsPageState._delete.@builder:1`

**ID:** `SYMBOL-be572bf2522d1dfd` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:121–133` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
(ctx)
```

**Stálá role callbacku:** `rescue.settings.delete.confirmDialog`.

**Účel:** Vykreslí potvrzení smazání katalogové položky.

**Vstupy:** Dialog ctx, item.name a l10n.

**Výstup:** AlertDialog s Cancel/Delete.

**Postup:** Lokalizovaný confirm text; tlačítka popfalse/poptrue.

**Vedlejší účinky:** Widgety.

**Chyby a meze:** Samo nemaže DB, server nebo historii léčby.

**Návaznosti:** showDialog\<bool> v _delete.

**Čas a souběh:** Čekání výsledku řídí rodič.

<a id="symbol-5558dbd96c0c4c1c"></a>

## `_RescueItemsPageState._delete.@builder:1.@onPressed:1`

**ID:** `SYMBOL-5558dbd96c0c4c1c` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:125–125` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
()
```

**Stálá role callbacku:** `rescue.settings.delete.decline`.

**Účel:** Odmítne smazání.

**Vstupy:** Dialog ctx.

**Výstup:** Void popfalse.

**Postup:** Navigator.of(ctx).pop(false).

**Vedlejší účinky:** Zavření route.

**Chyby a meze:** Rodič při false nic nemaže.

**Návaznosti:** Cancel v confirm dialogu.

**Čas a souběh:** Synchronní.

<a id="symbol-40ab64cd341b322f"></a>

## `_RescueItemsPageState._delete.@builder:1.@onPressed:2`

**ID:** `SYMBOL-40ab64cd341b322f` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:129–129` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
()
```

**Stálá role callbacku:** `rescue.settings.delete.accept`.

**Účel:** Potvrdí záměr smazat položku.

**Vstupy:** Dialog ctx.

**Výstup:** Void poptrue.

**Postup:** Navigator.of(ctx).pop(true).

**Vedlejší účinky:** Zavření route.

**Chyby a meze:** Není potvrzení provedeného serverového delete.

**Návaznosti:** Delete v confirm dialogu.

**Čas a souběh:** Synchronní; vlastní práce až po výsledku rodiče.

<a id="symbol-e484811b28b058fc"></a>

## `_RescueItemsPageState._delete.@setState:1`

**ID:** `SYMBOL-e484811b28b058fc` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:136–136` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
()
```

**Stálá role callbacku:** `rescue.settings.delete.optimistic`.

**Účel:** Odstraní klíč ze zobrazeného seznamu.

**Vstupy:** Aktuální _items a item.itemKey.

**Výstup:** Nový _items list; návrat se ignoruje.

**Postup:** Where na jiný klíč a toList.

**Vedlejší účinky:** State změna.

**Chyby a meze:** Proběhne před službou; rodič po await dialogu znovu mounted netestuje.

**Návaznosti:** _delete při confirmedtrue.

**Čas a souběh:** Synchronní filtr před await delete.

<a id="symbol-fac7f25c99258fe8"></a>

## `_RescueItemsPageState._delete.@setState:1.@where:1`

**ID:** `SYMBOL-fac7f25c99258fe8` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:136–136` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
(i)
```

**Stálá role callbacku:** `rescue.settings.delete.filterKey`.

**Účel:** Ponechá položky s jiným klíčem.

**Vstupy:** RescueItem i a mazaný item.

**Výstup:** bool i.itemKey!=item.itemKey.

**Postup:** Přímé porovnání.

**Vedlejší účinky:** Bez IO.

**Chyby a meze:** Odstraní všechny stejné klíče, ne jen jednu pozici.

**Návaznosti:** Where v optimistickém delete setState.

**Čas a souběh:** Synchronní.

<a id="symbol-03e8bab8c2bce3b4"></a>

## `_RescueItemsPageState._blankItem`

**ID:** `SYMBOL-03e8bab8c2bce3b4` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:140–146` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
RescueItem _blankItem()
```

**Účel:** Vytvoří návrh vlastní položky se stabilním časovým klíčem.

**Vstupy:** DateTime.now.microsecondsSinceEpoch; prázdnost items.

**Výstup:** RescueItem s custom_<čas>, nameprázdné a default při prázdném katalogu.

**Postup:** Přímý konstruktor; ostatní pole mají doménové defaulty.

**Vedlejší účinky:** Pouze paměť.

**Chyby a meze:** Časová konkatenace není důkaz globální UUID jedinečnosti. Gramy zůstávají neznámé.

**Návaznosti:** Add custom button před _edit.

**Čas a souběh:** Klíč vzniká při otevření návrhu; editor jej pak nemění.

<a id="symbol-7beb9fa9259ea5b3"></a>

## `_RescueItemsPageState.build`

**ID:** `SYMBOL-7beb9fa9259ea5b3` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:148–192` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí přehled katalogu a návrhů.

**Vstupy:** l10n!, loading, items a suggestions.

**Výstup:** Scaffold s titulkem a spinnerem nebo ListView.

**Postup:** Po loading zobrazí edukaci, vlastní položky/prázdný text, přidání a nenulový seznam návrhů.

**Vedlejší účinky:** Tvorba widgetů.

**Chyby a meze:** Nemá indicator serverového ACK/dirty stavu ani blokaci souběžných editací. Edukační text je produktový obsah, nikoli nové klinické posouzení.

**Návaznosti:** Flutter build.

**Čas a souběh:** Renderuje lokální pole, ne přímou průběžnou serverovou query.

<a id="symbol-16f32249f4273fa3"></a>

## `_RescueItemsPageState.build.@onPressed:1`

**ID:** `SYMBOL-16f32249f4273fa3` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:181–181` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
()
```

**Stálá role callbacku:** `rescue.settings.addCustom`.

**Účel:** Otevře editor nového vlastního návrhu.

**Vstupy:** Bez argumentů; _blankItem používá aktuální seznam a čas.

**Výstup:** Future\<void> z _edit.

**Postup:** _edit(_blankItem()).

**Vedlejší účinky:** Sheet, pozdější uložení v callee.

**Chyby a meze:** Návrh se bez potvrzení neuloží.

**Návaznosti:** Add custom button.

**Čas a souběh:** Klíč vznikne před otevřením sheetu.

<a id="symbol-a087c0158f4130d8"></a>

## `_RescueItemsPageState._eduCard`

**ID:** `SYMBOL-a087c0158f4130d8` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:194–213` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
Widget _eduCard(AppLocalizations l10n)
```

**Účel:** Vykreslí titul a tělo existující edukační lokalizace.

**Vstupy:** l10n.rescueEduTitle a rescueEduBody.

**Výstup:** AppCard s texty.

**Postup:** Přímé vložení dvou l10n hodnot se styly.

**Vedlejší účinky:** Pouze widgety.

**Chyby a meze:** Neověřuje vědeckou platnost textu ani gramáž produktu; toto statické čtení není klinické schválení.

**Návaznosti:** Page build.

**Čas a souběh:** Text je dán dodaným locale objektem.

<a id="symbol-814533358d737e72"></a>

## `_RescueItemsPageState._itemCard`

**ID:** `SYMBOL-814533358d737e72` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:215–278` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
Widget _itemCard(AppLocalizations l10n, RescueItem item)
```

**Účel:** Zobrazí uloženou položku, její stav gramáže a edit/delete akce.

**Vstupy:** l10n a RescueItem.

**Výstup:** AppCard.

**Postup:** Name nebo unitLabel, default badge, známé g/jednotku přes _fmtGrams nebo unknown, CarbType label. Chybějící gramy mají přednost před upozorněním neověřeno.

**Vedlejší účinky:** Widgety a callbackové edit/delete.

**Chyby a meze:** hasGrams je jen doménová kladnost; warning není validační blok. Note položky se zde nezobrazuje.

**Návaznosti:** Page build pro každý items prvek.

**Čas a souběh:** Aktuální lokální hodnota, bez vlastního časového nebo klinického ověření.

<a id="symbol-2facbd62815f0d01"></a>

## `_RescueItemsPageState._itemCard.@onTap:1`

**ID:** `SYMBOL-2facbd62815f0d01` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:219–219` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
()
```

**Stálá role callbacku:** `rescue.settings.item.edit`.

**Účel:** Otevře editor existující položky.

**Vstupy:** Uzavřený item.

**Výstup:** Future\<void> z _edit.

**Postup:** Deleguje _edit(item).

**Vedlejší účinky:** Sheet.

**Chyby a meze:** Samo nemění katalog.

**Návaznosti:** Tap vlastní karty.

**Čas a souběh:** Asynchronní tok řídí rodič.

<a id="symbol-490a5042c5ff4953"></a>

## `_RescueItemsPageState._itemCard.@onPressed:1`

**ID:** `SYMBOL-490a5042c5ff4953` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:271–271` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
()
```

**Stálá role callbacku:** `rescue.settings.item.delete`.

**Účel:** Otevře potvrzení smazání položky.

**Vstupy:** Uzavřený item.

**Výstup:** Future\<void> z _delete.

**Postup:** Deleguje _delete(item).

**Vedlejší účinky:** Confirm route a případné smazání v callee.

**Chyby a meze:** Ikona není přímý nevratný delete bez potvrzení.

**Návaznosti:** Delete ikona karty.

**Čas a souběh:** Asynchronní tok řídí rodič.

<a id="symbol-0d51a477a76e222d"></a>

## `_RescueItemsPageState._suggestionCard`

**ID:** `SYMBOL-0d51a477a76e222d` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:280–319` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
Widget _suggestionCard(AppLocalizations l10n, RescueItem suggestion)
```

**Účel:** Zobrazí dosud nepřijatý katalogový návrh a otevře jeho editor.

**Vstupy:** l10n a suggestion RescueItem.

**Výstup:** AppCard s name, gramáží nebo unknown, případně note a ikonou přidání.

**Postup:** Při tap zkopíruje isDefault podle prázdnosti vlastních items a volá _edit. Note zobrazí při nenull/isNotEmpty bez trimu.

**Vedlejší účinky:** UI; skutečný save až přes editor a _persist.

**Chyby a meze:** Návrh není automaticky uložený ani ověřený. Kopie zachovává původní itemKey/note.

**Návaznosti:** Page build pro odfiltrované suggestions.

**Čas a souběh:** Default se vybere v okamžiku tapu.

<a id="symbol-6c35cee791591188"></a>

## `_RescueItemsPageState._suggestionCard.@onTap:1`

**ID:** `SYMBOL-6c35cee791591188` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:284–284` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
()
```

**Stálá role callbacku:** `rescue.settings.suggestion.edit`.

**Účel:** Otevře kopii návrhu s default příznakem podle prázdného katalogu.

**Vstupy:** Suggestion a _items.isEmpty.

**Výstup:** Future\<void> z _edit.

**Postup:** suggestion.copyWith(isDefault:_items.isEmpty), potom _edit.

**Vedlejší účinky:** Sheet a pozdější save.

**Chyby a meze:** Původní návrh nemění; zachová itemKey a note. Není automatické ověření gramáže.

**Návaznosti:** Tap suggestion card.

**Čas a souběh:** Prázdnost posuzuje při klepnutí.

<a id="symbol-4693f1c6e1489804"></a>

## `_RescueItemsPageState._warn`

**ID:** `SYMBOL-4693f1c6e1489804` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:321–335` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
Widget _warn(String text)
```

**Účel:** Vykreslí informativní upozornění pod položkou.

**Vstupy:** String text.

**Výstup:** Padding/Row s info ikonou a textem v `gb.warn`.

**Postup:** Pouze stylový obal.

**Vedlejší účinky:** Widgety.

**Chyby a meze:** Není notifikace, validátor ani zákaz uložení.

**Návaznosti:** _itemCard.

**Čas a souběh:** Synchronní render.

<a id="symbol-7609eda061e0bfed"></a>

## `_RescueItemsPageState._badge`

**ID:** `SYMBOL-7609eda061e0bfed` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:337–344` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
Widget _badge(String text, Color color)
```

**Účel:** Vykreslí malý štítek s předanou barvou textu.

**Vstupy:** String text a Color color.

**Výstup:** Container s Text.

**Postup:** Pozadí je vždy `gb.copper.accentTint` z tématu; parametr color barví pouze text.

**Vedlejší účinky:** Widgety.

**Chyby a meze:** Neprokazuje výchozí invariant; pouze vykreslí příznak.

**Návaznosti:** _itemCard pro isDefault.

**Čas a souběh:** Synchronní render.

<a id="symbol-2ed96a6dbaa92f19"></a>

## `_fmtGrams`

**ID:** `SYMBOL-2ed96a6dbaa92f19` · **Druh:** `function` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:347–349` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
String _fmtGrams(double grams)
```

**Účel:** Formátuje gramáž pro zobrazení bez nadbytečné desetinné nuly.

**Vstupy:** double grams v g/jednotku.

**Výstup:** String bez desetinné části při rovnosti roundToDouble, jinak jedno místo.

**Postup:** Porovnání s roundToDouble a toStringAsFixed(0/1).

**Vedlejší účinky:** Pouze text.

**Chyby a meze:** Bez finite/rozsahové kontroly a bez locale parametru; běžný desetinný oddělovač nenahrazuje čárkou. Nezmění uloženou hodnotu.

**Návaznosti:** Item/suggestion card a init editoru.

**Čas a souběh:** Synchronní; jde o vlastní definici tohoto souboru, ne alias stejnojmenné wizard funkce.

<a id="symbol-43db7ff67700e22c"></a>

## `_RescueItemEditor`

**ID:** `SYMBOL-43db7ff67700e22c` · **Druh:** `class` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:351–359` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
class _RescueItemEditor
```

**Účel:** Poskytuje spodní editor jedné katalogové hodnoty.

**Vstupy:** Required RescueItem item.

**Výstup:** StatefulWidget vracející položku přes Navigator.pop.

**Postup:** State předvyplní pole, typ, verified a default. Save vrátí novou hodnotu; samotný editor nevolá službu.

**Vedlejší účinky:** UI sheet.

**Chyby a meze:** Známá gramáž není povinnou podmínkou Save. Nejde o záznam léčby.

**Návaznosti:** _edit builder.

**Čas a souběh:** Perzistence začne až v calleru po návratu sheetu.

<a id="symbol-17bfc24e5e30273b"></a>

## `_RescueItemEditor.new`

**ID:** `SYMBOL-17bfc24e5e30273b` · **Druh:** `constructor` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:353–353` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
const _RescueItemEditor({required this.item})
```

**Účel:** Připojí editovanou hodnotu k widgetu.

**Vstupy:** Required this.item.

**Výstup:** Const _RescueItemEditor.

**Postup:** Přímé přiřazení final item.

**Vedlejší účinky:** Pouze konstrukce.

**Chyby a meze:** Nevaliduje obsah.

**Návaznosti:** _edit builder.

**Čas a souběh:** Snapshot předaný callerem.

<a id="symbol-5d4fea1180862285"></a>

## `_RescueItemEditor.createState`

**ID:** `SYMBOL-5d4fea1180862285` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:357–358` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
State<_RescueItemEditor> createState()
```

**Účel:** Vytvoří stav položkového editoru.

**Vstupy:** Instance widgetu.

**Výstup:** Nový _RescueItemEditorState.

**Postup:** Přímá konstrukce.

**Vedlejší účinky:** Vznik State, controllery se nastaví v initState.

**Chyby a meze:** Samo neukládá.

**Návaznosti:** Flutter lifecycle.

**Čas a souběh:** Životnost určuje sheet.

<a id="symbol-3ff9e2eb15e5d861"></a>

## `_RescueItemEditorState`

**ID:** `SYMBOL-3ff9e2eb15e5d861` · **Druh:** `class` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:361–552` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
class _RescueItemEditorState
```

**Účel:** Drží název, jednotku, gramy, typ a dva metadata přepínače editoru.

**Vstupy:** Tři controllery; CarbType, verified, isDefault; nameError.

**Výstup:** Editor UI a při Save nová RescueItem.

**Postup:** Init přenese původní hodnoty; [`didChangeDependencies`](#symbol-c0446608c703085a) je jednou převede na desetinnou čárku podle jazyka. Save vyžaduje neprázdný trimmed název a v současném kódu repozitáře (úprava `5ce11cc20`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)) také čitelnou gramáž: prázdné pole znamená neuvedenou gramáž, nečitelné, nulové nebo záporné číslo zobrazí chybu u pole a Uložit vypne. Ve vydaném APK 1.41.0+55 se neplatné/nekladné gramy bez hlášky ukládaly jako neznámé.

**Vedlejší účinky:** UI State.

**Chyby a meze:** Není dirty/busy/HTTP controller. Verified je uživatelské metadata, ne výsledek ověřovací služby. Note se zde needituje.

**Návaznosti:** _RescueItemEditor.createState.

**Čas a souběh:** Návrat editoru není potvrzení persistence ani synchronizace.

<a id="symbol-8503506b6d7b18d7"></a>

## `_RescueItemEditorState.initState`

**ID:** `SYMBOL-8503506b6d7b18d7` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:370–386` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
void initState()
```

**Účel:** Předvyplní editor z původní položky.

**Vstupy:** widget.item.

**Výstup:** void; controllery a výběrová pole.

**Postup:** Name/unit přenese přímo; gramové pole jen při hasGrams přes _fmtGrams, jinak prázdné. Typ/verified/default přenese.

**Vedlejší účinky:** Vytvoření controllerů.

**Chyby a meze:** Prázdné gramy nejsou následně povinné; komentář v současném kódu repozitáře to už výslovně uvádí („prázdné = gramáž neuvedena“), ale stále říká, že uživatel gramáž musí opsat. hasGrams sám není finite validace. Předvyplněný text je zaokrouhlený pro zobrazení; následné Save může uložit tuto kratší hodnotu.

**Návaznosti:** Flutter lifecycle.

**Čas a souběh:** Jednorázový snapshot při otevření sheetu.

<a id="symbol-c0446608c703085a"></a>

## `_RescueItemEditorState.didChangeDependencies`

**ID:** `SYMBOL-c0446608c703085a` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:390–399` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
void didChangeDependencies()
```

**Účel:** Jednou převede předvyplněnou gramáž editoru katalogu léčby na desetinnou čárku podle jazyka aplikace.

**Vstupy:** Příznak `_lokalizovano`, text `_gramsCtrl` z initState a jazyk z kontextu.

**Výstup:** void; v cs/sk například „12,5“ místo „12.5“, v en a bez lokalizace beze změny.

**Postup:** super; při nastaveném příznaku konec; jinak příznak nastaví a text projde `desetinnaCarkaVTextuUi`.

**Vedlejší účinky:** Přepíše text controlleru; nic neukládá.

**Chyby a meze:** Mění jen oddělovač, ne počet míst; zaokrouhlení `_fmtGrams` zůstává. Pozdější změna jazyka text nepřevede. Čtení gramáže přijímá čárku i tečku ([`chybaGramuLecbyHypo`](cisla-vyzivovy-formular.md#symbol-daf18444558fa4fe), [`gramyLecbyHypoZTextu`](cisla-vyzivovy-formular.md#symbol-8cfe972899937216)).

**Návaznosti:** Flutter lifecycle po initState; platí v současném kódu repozitáře (úprava `0e3e13f3d`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)).

**Čas a souběh:** Jednorázově při prvním sestavení editoru.

<a id="symbol-e19002de0a4456ea"></a>

## `_RescueItemEditorState.dispose`

**ID:** `SYMBOL-e19002de0a4456ea` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:401–407` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
void dispose()
```

**Účel:** Uvolní všechny editorové controllery.

**Vstupy:** Name/unit/grams controllery.

**Výstup:** void.

**Postup:** Dispose tří controllerů a super.dispose.

**Vedlejší účinky:** Uvolnění UI prostředků.

**Chyby a meze:** Neruší persistenci, kterou může po popu spustit rodič.

**Návaznosti:** Flutter lifecycle.

**Čas a souběh:** Vrácená immutable položka na controlleru nezávisí.

<a id="symbol-eec25e85f4607ded"></a>

## `_RescueItemEditorState._save`

**ID:** `SYMBOL-eec25e85f4607ded` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:409–436` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
void _save()
```

**Účel:** Vrátí upravenou položku po minimální místní validaci.

**Vstupy:** Texty controllerů, typ/verified/default a původní itemKey/sortOrder/note.

**Výstup:** Void; prázdný název ponechá sheet s chybou, jinak pop nové RescueItem.

**Postup:** Trim name a nonempty guard. V současném kódu repozitáře (úprava `5ce11cc20`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)) vrátí bez uložení, když [`chybaGramuLecbyHypo`](cisla-vyzivovy-formular.md#symbol-daf18444558fa4fe) hlásí chybu; gramy převede [`gramyLecbyHypoZTextu`](cisla-vyzivovy-formular.md#symbol-8cfe972899937216) (čárka i tečka, prázdné → null). Jen nenull>0 zachová, jinak null. Ve vydaném APK 1.41.0+55: double.tryParse(trim.replace comma) a nečitelný text bez hlášky jako null. Unit trim defaultks. Verified jen při známé kladné gramáži a přepínači; klíč, sortOrder a note zachová.

**Vedlejší účinky:** State chyba nebo navrácení hodnoty route calleru.

**Chyby a meze:** Serverový gramový strop 500 neopakuje (FIND-D3-755); konečnost hlídá parser. Prázdný text je neuvedená gramáž; nečitelný, nulový nebo záporný text v současném kódu repozitáře uložení zastaví (ve vydaném APK byl neznámou hodnotou). Není HTTP/DAO zápis.

**Návaznosti:** Save button editoru.

**Čas a souběh:** Synchronní vytvoření hodnoty; následné save služby má oddělené chyby/dirty meze.

<a id="symbol-366095358dd99f6c"></a>

## `_RescueItemEditorState._save.@setState:1`

**ID:** `SYMBOL-366095358dd99f6c` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:413–413` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
()
```

**Stálá role callbacku:** `rescue.settings.name.showError`.

**Účel:** Zobrazí chybu prázdného názvu.

**Vstupy:** l10n.rescueItemNameRequired.

**Výstup:** nameError nastavená; návrat se ignoruje.

**Postup:** Přímé přiřazení.

**Vedlejší účinky:** State změna.

**Chyby a meze:** Nevaliduje gramy a při běžném typing se tato chyba sama nemaže.

**Návaznosti:** _save při trimmed name.isEmpty.

**Čas a souběh:** Synchronní; sheet zůstává otevřený.

<a id="symbol-7baf67ff5e51f397"></a>

## `_RescueItemEditorState.build`

**ID:** `SYMBOL-7baf67ff5e51f397` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:438–551` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí pole a přepínače editoru.

**Vstupy:** l10n!, controllery, nameError, typ a bool volby.

**Výstup:** Padding se scroll Column.

**Postup:** Name maxLength80, unit 20; gramové pole (klíč `lecba_hypo_polozka_gramy`) má v současném kódu repozitáře (úprava `5ce11cc20`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)) `errorText` z [`chybaGramuLecbyHypo`](cisla-vyzivovy-formular.md#symbol-daf18444558fa4fe) a při každé změně překreslí editor; text ověřte na obalu; typové chipy, verified/default switche a Cancel/Save. Save (klíč `lecba_hypo_polozka_ulozit`) je vypnuté, dokud gramové pole hlásí chybu. Ve vydaném APK 1.41.0+55 gramové pole errorText nemá.

**Vedlejší účinky:** Widgety a State/navigační callbacky.

**Chyby a meze:** UI délky nejsou vlastní programová validace _save. Chyba jména není při psaní automaticky mazaná; chyba gramáže se s textem průběžně mění. Hláška gramáže je pevně česká. Text o ověření je stále vykreslený.

**Návaznosti:** Flutter build.

**Čas a souběh:** Bez busy flagu nebo vlastního async serverového stavu.

<a id="symbol-7abf946b119846c8"></a>

## `_RescueItemEditorState.build.@onSelected:1`

**ID:** `SYMBOL-7abf946b119846c8` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:508–508` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
(_)
```

**Stálá role callbacku:** `rescue.settings.type.select`.

**Účel:** Vybere klepnutý typ sacharidu.

**Vstupy:** Boolean onSelected je ignorovaný; uzavřený enum type.

**Výstup:** Void setState.

**Postup:** Spustí přiřazení _carbType=type.

**Vedlejší účinky:** State změna.

**Chyby a meze:** Ignorování bool nedovolí tímto tapem nulový typ; neověřuje chemické složení.

**Návaznosti:** ChoiceChip každého CarbType.

**Čas a souběh:** Synchronní.

<a id="symbol-c358342833965c57"></a>

## `_RescueItemEditorState.build.@onSelected:1.@setState:1`

**ID:** `SYMBOL-c358342833965c57` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:508–508` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
()
```

**Stálá role callbacku:** `rescue.settings.type.assign`.

**Účel:** Přiřadí vybraný CarbType.

**Vstupy:** Enum type.

**Výstup:** _carbType=type; návrat se ignoruje.

**Postup:** Přímé přiřazení.

**Vedlejší účinky:** State změna.

**Chyby a meze:** Nemění gramy nebo původ verifikace.

**Návaznosti:** SetState type chipu.

**Čas a souběh:** Synchronní.

<a id="symbol-2f80dbd805190cc9"></a>

## `_RescueItemEditorState.build.@onChanged:1`

**ID:** `SYMBOL-2f80dbd805190cc9` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:516–516` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
(v)
```

**Stálá role callbacku:** `rescue.settings.verified.select`.

**Účel:** Převezme uživatelův přepínač ověření na obalu.

**Vstupy:** bool v.

**Výstup:** Void setState.

**Postup:** Spustí _verified=v.

**Vedlejší účinky:** State změna.

**Chyby a meze:** Není automatický důkaz kontroly obalu. Save příznak zruší při neznámé/nekladné gramáži.

**Návaznosti:** Verified SwitchListTile.

**Čas a souběh:** Synchronní, bez serveru.

<a id="symbol-6018dc8f48c31338"></a>

## `_RescueItemEditorState.build.@onChanged:1.@setState:1`

**ID:** `SYMBOL-6018dc8f48c31338` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:516–516` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
()
```

**Stálá role callbacku:** `rescue.settings.verified.assign`.

**Účel:** Uloží boolean volbu ověření.

**Vstupy:** bool v.

**Výstup:** _verified=v; návrat se ignoruje.

**Postup:** Přímé přiřazení.

**Vedlejší účinky:** State změna.

**Chyby a meze:** Nevyvolá validační službu.

**Návaznosti:** SetState verified přepínače.

**Čas a souběh:** Synchronní.

<a id="symbol-d85cd06a7dcee951"></a>

## `_RescueItemEditorState.build.@onChanged:2`

**ID:** `SYMBOL-d85cd06a7dcee951` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:525–525` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
(v)
```

**Stálá role callbacku:** `rescue.settings.default.select`.

**Účel:** Převezme volbu výchozí položky.

**Vstupy:** bool v.

**Výstup:** Void setState.

**Postup:** Spustí _isDefault=v.

**Vedlejší účinky:** State změna.

**Chyby a meze:** Jiné položky zde nemění; ty řeší _edit a katalogová služba.

**Návaznosti:** Default SwitchListTile.

**Čas a souběh:** Synchronní, ještě bez persistence.

<a id="symbol-bd5055aad38f6262"></a>

## `_RescueItemEditorState.build.@onChanged:2.@setState:1`

**ID:** `SYMBOL-bd5055aad38f6262` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:525–525` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
()
```

**Stálá role callbacku:** `rescue.settings.default.assign`.

**Účel:** Uloží boolean volbu výchozí položky.

**Vstupy:** bool v.

**Výstup:** _isDefault=v; návrat se ignoruje.

**Postup:** Přímé přiřazení.

**Vedlejší účinky:** State změna.

**Chyby a meze:** Není globální default invariant více položek.

**Návaznosti:** SetState default přepínače.

**Čas a souběh:** Synchronní.

<a id="symbol-439c7b68ec8ce861"></a>

## `_RescueItemEditorState.build.@onPressed:1`

**ID:** `SYMBOL-439c7b68ec8ce861` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/settings/rescue_items_page.dart:535–535` · **SHA256:** `e8a8517345f8619e22d57e0fcc5383aee7434ba40a094c7b1a1394fa92499889`.

```dart
()
```

**Stálá role callbacku:** `rescue.settings.editor.cancel`.

**Účel:** Zavře editor bez nové hodnoty.

**Vstupy:** Context sheetu.

**Výstup:** Void pop bez výsledku.

**Postup:** Navigator.of(context).pop().

**Vedlejší účinky:** Zavření route.

**Chyby a meze:** _edit při null výsledku nic neukládá.

**Návaznosti:** Cancel button editoru.

**Čas a souběh:** Synchronní navigace.
