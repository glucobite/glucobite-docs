# Reference obrazovky katalogu jídel

[Reference](../README.md) · [Technika](../../technika/katalog-obrazovka.md) · [Návod](../../uzivatel/katalog-jidel.md)

Všech 91 symbolů celého souboru. 70 kontrol původních helperů/metod/callbacku s explicitními náhradami; celý render pouze staticky. Zachovaná dialogová editace je odlišena od současné veřejné cesty přes detail.

## Modul `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart`

<a id="symbol-9be7bd3baec25cbc"></a>
### `ulozitUpravuZKatalogu`

**ID:** `SYMBOL-9be7bd3baec25cbc` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:32`

```dart
Future<void> ulozitUpravuZKatalogu({
  required AppDatabase db,
  required int mealId,
  required MealsTableCompanion zmeny,
})
```

Předá změnu vlastní předlohy do společného ukládacího toku.

**Vstupy, výsledek, účinky a meze:** Deleguje db, místní mealId a companion do ulozitUpravuJidlaKatalogu. Ten řeší lokální zápis, frontu a případné odstranění značky AI po změně výživy. Tento obal sám není transakce.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-690ad0c06e82f271"></a>
### `hodnotyDialoguKatalogu`

**ID:** `SYMBOL-690ad0c06e82f271` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:48`

```dart
({double porce, double? sacharidy})? hodnotyDialoguKatalogu({
  required String porceText,
  required String sacharidyText,
})
```

Přečte porci a volitelné sacharidy dialogu.

**Vstupy, výsledek, účinky a meze:** Neplatná porce či sacharidy → null. Porce musí být kladná; sacharidy mohou být prázdné/null nebo známá 0. Podporuje čárku/tečku přes sdílený parser. V tomto helperu není horní strop sacharidů.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-b3b9fc151d9e4e21"></a>
### `chybaDialoguKatalogu`

**ID:** `SYMBOL-b3b9fc151d9e4e21` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:71`

```dart
String? chybaDialoguKatalogu({String? porceText, String? sacharidyText})
```

Vrátí validační chybu konkrétního textového pole.

**Vstupy, výsledek, účinky a meze:** Pokud je porceText nenull, má přednost i při současném předání sacharidů. Jinak validuje volitelné sacharidy s povolenou nulou; bez obou argumentů jde o platné prázdné sacharidy.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-f507550c174b7f78"></a>
### `uspesnostZeStatistik`

**ID:** `SYMBOL-f507550c174b7f78` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:82`

```dart
double? uspesnostZeStatistik(Map<String, dynamic> item)
```

Přečte serverový poměr úspěchu vyhodnocených výskytů.

**Vstupy, výsledek, účinky a meze:** Přijme číselný success_rate včetně0a1, odmítne NaN a hodnoty mimo rozsah. Neodvozuje poměr ze successful_count/occurrence_count; neznámé není 0%.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-45ae7e331a03fdd2"></a>
### `popisUspesnosti`

**ID:** `SYMBOL-45ae7e331a03fdd2` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:97`

```dart
String popisUspesnosti({
  required double? uspesnost,
  required int vyhodnoceno,
  required AppLocalizations l10n,
})
```

Převede poměr a počet vyhodnocení na popisek.

**Vstupy, výsledek, účinky a meze:** Null poměr nebo vyhodnoceno<=0 → Nevyhodnoceno. Jinak zaokrouhlí poměr*100 na celé procento a připojí počet. Samotný helper znovu nevaliduje rozsah poměru.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-ccc942f2d08fb6a3"></a>
### `textOdznakuStatistiky`

**ID:** `SYMBOL-ccc942f2d08fb6a3` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:109`

```dart
String textOdznakuStatistiky({
  required String stitek,
  required int vyskyty,
  required double? prumerPrvniDavky,
  required double? uspesnost,
  required int vyhodnoceno,
  required AppLocalizations l10n,
  bool pizza = false,
  String? pizzaZdroj,
})
```

Složí historii, průměr první dávky, úspěšnost a pozdní vzestup.

**Vstupy, výsledek, účinky a meze:** Začne štítkem a počtem výskytů, volitelný průměr na 1 desetinu (`mmolText` s jazykem z `l10n.localeName`: v en tečka, jinak čárka), při výskytech>0 úspěšnost. Pizza declared/both mají vlastní text; jiný zdroj spadne na obecný text naměřeného efektu. Neprovádí přepočet na současnou porci.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-0a9a38bf27313489"></a>
### `MealsCatalogPage`

**ID:** `SYMBOL-0a9a38bf27313489` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:158`

```dart
class MealsCatalogPage
```

Otevře seznam vlastních jídel a související nástroje.

**Vstupy, výsledek, účinky a meze:** Lokální stream předloh a kategorií, serverové odznaky, tvorba položky, přístup k detailu/asistentovi/importu a rozhodování konfliktů. Sama není deník konzumace.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-a9410ca6bb9d9ca7"></a>
### `MealsCatalogPage.new`

**ID:** `SYMBOL-a9410ca6bb9d9ca7` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:159`

```dart
const MealsCatalogPage({super.key})
```

Vytvoří stránku katalogu.

**Vstupy, výsledek, účinky a meze:** Přijímá pouze volitelný key; nevyžaduje konkrétní jídlo ani počáteční filtr.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-d8227940a3e7e4bf"></a>
### `MealsCatalogPage.createState`

**ID:** `SYMBOL-d8227940a3e7e4bf` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:161`

```dart
State<MealsCatalogPage> createState()
```

Vytvoří řadič katalogové obrazovky.

**Vstupy, výsledek, účinky a meze:** Vlastní hledání, kategorii, mapu statistik a předplatné obnovovacích událostí.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-3f382d9bb55a265a"></a>
### `_MealsCatalogPageState`

**ID:** `SYMBOL-3f382d9bb55a265a` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:165`

```dart
class _MealsCatalogPageState
```

Řídí seznam, odznaky a otázky katalogu.

**Vstupy, výsledek, účinky a meze:** Lokální seznam je stream, statistiky samostatná mapa. _askingRestore blokuje souběh jedné série otázek. Statistiky ani avatary nemají ochranu generací odpovědí; tento State nemá přímou generaci účtu.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-4e17ca258f70eade"></a>
### `_MealsCatalogPageState.initState`

**ID:** `SYMBOL-4e17ca258f70eade` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:181`

```dart
void initState()
```

Zapojí sledování životního cyklu a obnovovací otázky.

**Vstupy, výsledek, účinky a meze:** Přidá observer, spustí statistiky, podle registrace poslouchá změny čekárny a konec sync, po prvním snímku požádá o otázky. Nečekané volání může propagovat chybu řídicí metody; celý framework zde nevykonán.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-549c4e470dc1051c"></a>
### `_MealsCatalogPageState.initState.@listen:1`

**ID:** `SYMBOL-549c4e470dc1051c` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:189`

```dart
(_)
```

Reaguje na změnu čekajících obnovení.

**Vstupy, výsledek, účinky a meze:** Každá událost služby zkusí _askPendingRestores; lokální zámek zabraňuje stohování běžících sérií.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-19afec51520898c3"></a>
### `_MealsCatalogPageState.initState.@listen:2`

**ID:** `SYMBOL-19afec51520898c3` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:192`

```dart
(syncing)
```

Po ukončení synchronizace zkusí otázky.

**Vstupy, výsledek, účinky a meze:** Pouze syncing=false. Nevolá _loadStats, tedy sám neobnoví historii v odznacích.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-62b00b9bebd32612"></a>
### `_MealsCatalogPageState.initState.@addPostFrameCallback:1`

**ID:** `SYMBOL-62b00b9bebd32612` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:196`

```dart
(_)
```

Odloží první otázky až po prvním vykreslení.

**Vstupy, výsledek, účinky a meze:** Volá _askPendingRestores, která ověří mounted. Neověřuje, že katalog je nejvyšší aktuální route.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-88e9fed9c3b8da5b"></a>
### `_MealsCatalogPageState.didChangeAppLifecycleState`

**ID:** `SYMBOL-88e9fed9c3b8da5b` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:199`

```dart
void didChangeAppLifecycleState(AppLifecycleState state)
```

Po návratu aplikace do popředí zkusí čekající otázky.

**Vstupy, výsledek, účinky a meze:** Reaguje pouze na resumed. Ostatní přechody zde neukládají ani nezastavují data.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-43c3ba69e549277b"></a>
### `_MealsCatalogPageState._askPendingRestores`

**ID:** `SYMBOL-43c3ba69e549277b` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:204`

```dart
Future<void> _askPendingRestores()
```

Projde obnovení a poté konflikty katalogu.

**Vstupy, výsledek, účinky a meze:** Při mounted a volném zámku nastaví _askingRestore. Nejprve _askMealRestores, při zrušení skončí; jinak živý State s DB otevře rozdíly. Finally zámek uvolní i při výjimce; catch pro uživatelskou hlášku zde není.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-e59ee3e6c26de794"></a>
### `_MealsCatalogPageState._askMealRestores`

**ID:** `SYMBOL-e59ee3e6c26de794` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:226`

```dart
Future<bool> _askMealRestores()
```

Postupně vyžádá rozhodnutí o dříve smazaných položkách.

**Vstupy, výsledek, účinky a meze:** Bez služby vrátí true. Čte snapshot pending a u každé položky kontroluje mounted před i po dialogu. Restorefalse ukáže obecnou chybu a pokračuje dalším; keepDeleted se čeká. Null vrátí false a zbytek odloží. Neočekávané chyby služeb propaguje.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-60f8e10c445e23ce"></a>
### `_MealsCatalogPageState._showRestoreDialog`

**ID:** `SYMBOL-60f8e10c445e23ce` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:257`

```dart
Future<_RestoreDecision?> _showRestoreDialog(PendingMealRestore item)
```

Zobrazí dvě možnosti pro dříve smazané jídlo.

**Vstupy, výsledek, účinky a meze:** Dialog nese název položky, Nechat smazané a Obnovit. Běžné zavření vrací null; chybí volba, která by něco rozhodla automaticky.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="ui-4e34be9229999288"></a>

**Místo otevření (dialog)** `UI-4e34be9229999288` · `showDialog` · `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:259`: pro každé dříve smazané jídlo čekající na rozhodnutí otevře dialog „Obnovit smazané jídlo?“ s názvem a volbami „Nechat smazané“ a „Obnovit“. Obnovit požádá o obnovení (při neúspěchu obecná hláška a záznam čeká dál), „Nechat smazané“ smazání potvrdí; zavření dialogu zbytek nechá ležet a nic nesmaže.

<a id="symbol-e5f039598ed3df08"></a>
### `_MealsCatalogPageState._showRestoreDialog.@builder:1`

**ID:** `SYMBOL-e5f039598ed3df08` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:261`

```dart
(ctx)
```

Sestaví obsah otázky na obnovení.

**Vstupy, výsledek, účinky a meze:** Lokalizovaný nadpis/tělo s názvem a dvě akce vracející enum. Samotný dialog neprovádí síť ani mazání.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-5b2a890e6515030c"></a>
### `_MealsCatalogPageState._showRestoreDialog.@builder:1.@onPressed:1`

**ID:** `SYMBOL-5b2a890e6515030c` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:268`

```dart
()
```

Vrátí rozhodnutí ponechat položku smazanou.

**Vstupy, výsledek, účinky a meze:** Pop s keepDeleted; skutečnou operaci provede teprve čekající _askMealRestores.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-cf11533c6e237ab9"></a>
### `_MealsCatalogPageState._showRestoreDialog.@builder:1.@onPressed:2`

**ID:** `SYMBOL-cf11533c6e237ab9` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:273`

```dart
()
```

Vrátí žádost obnovit položku.

**Vstupy, výsledek, účinky a meze:** Pop s restore; nenahrazuje výsledek serverového obnovení.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-acfaf6201c137330"></a>
### `_MealsCatalogPageState._loadStats`

**ID:** `SYMBOL-acfaf6201c137330` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:281`

```dart
Future<void> _loadStats()
```

Načte mapu odznaků podle serverového ID jídla.

**Vstupy, výsledek, účinky a meze:** GET /api/v1/meals/stats. Přijme mapové položky s int ID, vyplní počty/poměr/důvěru/průměr/pozdní vzestup. Duplicitní ID přepíše poslední. Null tělo ponechá staré, prázdný seznam vymaže. Jedna typová chyba odmítne celou novou mapu; catch jen debug. Bez generace může starší odpověď přepsat novější.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-88168625180744f8"></a>
### `_MealsCatalogPageState._loadStats.@setState:1`

**ID:** `SYMBOL-88168625180744f8` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:304`

```dart
()
```

Nahradí dosavadní mapu statistik kompletním novým výsledkem.

**Vstupy, výsledek, účinky a meze:** Vykoná se po úspěšném parsování nenull těla v živém State. Není inkrementální merge a nemá porovnání stáří odpovědi.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-4c5b1a266232248f"></a>
### `_MealsCatalogPageState.dispose`

**ID:** `SYMBOL-4c5b1a266232248f` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:311`

```dart
void dispose()
```

Odpojí předplatná, observer a kontrolér hledání.

**Vstupy, výsledek, účinky a meze:** Ruší listenery bez čekání, dispose textu a rodiče. Nezruší již běžící HTTP nebo ukládací operace.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-9da968e3f10bcd83"></a>
### `_MealsCatalogPageState._openFoodSearch`

**ID:** `SYMBOL-9da968e3f10bcd83` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:320`

```dart
Future<void> _openFoodSearch()
```

Otevře veřejné hledání a zpracuje jeho výsledek.

**Vstupy, výsledek, účinky a meze:** Celá obrazovka nad spodní navigací. Pokud rodič stále žije a dostane NutritionCardResult s recorded=true, nabídne dávku. Samotná předloha, null či starý bool se nenabízí. Katalogový stream obnoví seznam; zde se neobnovují statistiky.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-26a6fbcc7b6c1eea"></a>
### `_MealsCatalogPageState._openFoodSearch.@otevritPresCelouObrazovku:1`

**ID:** `SYMBOL-26a6fbcc7b6c1eea` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:327`

```dart
(_)
```

Vytvoří stránku veřejného vyhledávání.

**Vstupy, výsledek, účinky a meze:** Konstantní FoodSearchPage, bez předaného předvyplněného dotazu nebo kategorie.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-f7cd133a922d690b"></a>
### `_MealsCatalogPageState.build`

**ID:** `SYMBOL-f7cd133a922d690b` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:338`

```dart
Widget build(BuildContext context)
```

Sestaví nástroje katalogu, filtry a seznam.

**Vstupy, výsledek, účinky a meze:** Plus pro nové jídlo, menu import/export, hledání, vždy dostupný vstup ChatGPT, kategorie a stream předloh. Hledání trim+lowercase, bez normalizace diakritiky. Stream bez dat i při chybě může působit jako prázdný seznam. Řádek otevírá detail, podržení maže; trailing tři tečky nejsou.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-359e41d2e20f3ca1"></a>
### `_MealsCatalogPageState.build.@onPressed:1`

**ID:** `SYMBOL-359e41d2e20f3ca1` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:350`

```dart
()
```

Otevře dialog nového jídla z horního plus.

**Vstupy, výsledek, účinky a meze:** Nepředává meal; je to tvorba předlohy, ne starší větev dialogové editace.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-748be57e5522b239"></a>
### `_MealsCatalogPageState.build.@onSelected:1`

**ID:** `SYMBOL-748be57e5522b239` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:355`

```dart
(akce)
```

Spustí nástroj z menu katalogu.

**Vstupy, výsledek, účinky a meze:** Import otevře MealCatalogImportPage přes celou obrazovku, export volá exportovatKatalog. Obě Future se nečekají; detaily těchto nástrojů jsou v navazující kapitole.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-02461b46c3f6909f"></a>
### `_MealsCatalogPageState.build.@onSelected:1.@otevritPresCelouObrazovku:1`

**ID:** `SYMBOL-02461b46c3f6909f` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:362`

```dart
(_)
```

Vytvoří stránku ručního importu katalogu.

**Vstupy, výsledek, účinky a meze:** Konstantní importní stránka, bez přímého vložení položek.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-976583f270854018"></a>
### `_MealsCatalogPageState.build.@itemBuilder:1`

**ID:** `SYMBOL-976583f270854018` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:369`

```dart
(_)
```

Sestaví dvě položky menu importu a exportu.

**Vstupy, výsledek, účinky a meze:** Lokalizované názvy s testovacími klíči; nejde o ověření, že export či import uspěje.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-9515cff7b838ca95"></a>
### `_MealsCatalogPageState.build.@onPressed:2`

**ID:** `SYMBOL-9515cff7b838ca95` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:400`

```dart
()
```

Vymaže hledání křížkem.

**Vstupy, výsledek, účinky a meze:** Vyčistí textový kontrolér a _searchQuery; filtr kategorie ponechá.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-f9905100c10467c4"></a>
### `_MealsCatalogPageState.build.@onPressed:2.@setState:1`

**ID:** `SYMBOL-f9905100c10467c4` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:402`

```dart
()
```

Zruší normalizovaný vyhledávací dotaz.

**Vstupy, výsledek, účinky a meze:** Nastaví prázdný řetězec a vyvolá nové sestavení seznamu.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-d75292db02dba72b"></a>
### `_MealsCatalogPageState.build.@onChanged:1`

**ID:** `SYMBOL-d75292db02dba72b` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:407`

```dart
(v)
```

Normalizuje hledaný text pro filtrování názvů.

**Vstupy, výsledek, účinky a meze:** Trim okrajů a lowercase; nedebouncuje, neodesílá síťový dotaz a nemění text v kontroléru.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-e507233edfb304d0"></a>
### `_MealsCatalogPageState.build.@onChanged:1.@setState:1`

**ID:** `SYMBOL-e507233edfb304d0` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:407`

```dart
()
```

Uloží normalizovanou hledanou frázi.

**Vstupy, výsledek, účinky a meze:** Každá změna textu překreslí místní filtr. Mezerový text se chová jako prázdný dotaz.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-ab3e0400623e4cf3"></a>
### `_MealsCatalogPageState.build.@onPressed:3`

**ID:** `SYMBOL-ab3e0400623e4cf3` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:421`

```dart
()
```

Otevře asistenta katalogu.

**Vstupy, výsledek, účinky a meze:** Vstup je viditelný i bez připojení ChatGPT; vysvětlení a přihlášení řeší AsistentPage. Nic se tím samo neimportuje.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-c88fcd290705db1c"></a>
### `_MealsCatalogPageState.build.@onPressed:3.@otevritPresCelouObrazovku:1`

**ID:** `SYMBOL-c88fcd290705db1c` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:423`

```dart
(_)
```

Vytvoří konverzační stránku asistenta.

**Vstupy, výsledek, účinky a meze:** Konstantní AsistentPage ve společné navigaci nad spodní lištou.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-aae3f72ffd4dd72d"></a>
### `_MealsCatalogPageState.build.@builder:1`

**ID:** `SYMBOL-aae3f72ffd4dd72d` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:435`

```dart
(context, snapshot)
```

Vykreslí horizontální filtr kategorií z místního streamu.

**Vstupy, výsledek, účinky a meze:** Snapshot bez dat dává prázdný seznam, ale Všechny kategorie zůstává. Chyba ani načítání nemají samostatnou větev.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-86c7976823acf25f"></a>
### `_MealsCatalogPageState.build.@builder:1.@onSelected:1`

**ID:** `SYMBOL-86c7976823acf25f` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:446`

```dart
(_)
```

Vybere všechny kategorie.

**Vstupy, výsledek, účinky a meze:** Bez ohledu na bool z FilterChip zruší selectedCategoryId.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-3490383abcb3591a"></a>
### `_MealsCatalogPageState.build.@builder:1.@onSelected:1.@setState:1`

**ID:** `SYMBOL-3490383abcb3591a` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:447`

```dart
()
```

Vymaže aktivní kategorii.

**Vstupy, výsledek, účinky a meze:** Nastaví null; textové hledání zůstává.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-965bee13f8ca4987"></a>
### `_MealsCatalogPageState.build.@builder:1.@map:1`

**ID:** `SYMBOL-965bee13f8ca4987` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:451`

```dart
(cat)
```

Vytvoří přepínač jedné kategorie.

**Vstupy, výsledek, účinky a meze:** Zobrazí název, porovná místní ID a předá obsluhu opětovného klepnutí.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-af0764be6834b222"></a>
### `_MealsCatalogPageState.build.@builder:1.@map:1.@onSelected:1`

**ID:** `SYMBOL-af0764be6834b222` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:456`

```dart
(_)
```

Přepne konkrétní kategorii.

**Vstupy, výsledek, účinky a meze:** Je-li již vybraná, zruší ji; jinak uloží její ID. Neřídí se parametrem sel, ale aktuálním ID.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-ec89142e79f1c493"></a>
### `_MealsCatalogPageState.build.@builder:1.@map:1.@onSelected:1.@setState:1`

**ID:** `SYMBOL-ec89142e79f1c493` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:457`

```dart
()
```

Uloží nové ID filtru nebo null.

**Vstupy, výsledek, účinky a meze:** Další build změní stream na watchByCategory nebo watchAll.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-9d92905829a9eb65"></a>
### `_MealsCatalogPageState.build.@builder:2`

**ID:** `SYMBOL-9d92905829a9eb65` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:478`

```dart
(context, snapshot)
```

Filtruje a vykreslí aktivní předlohy.

**Vstupy, výsledek, účinky a meze:** Snapshot bez dat prázdný; hledá lowercase substring názvu. Prázdný výsledek rozliší filtr od prázdného katalogu. Neprázdný kreslí líně a odznaky hledá podle serverId. Skutečné DAO nemá dřívější výchozí limit 100.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-f201b009000dfc63"></a>
### `_MealsCatalogPageState.build.@builder:2.@where:1`

**ID:** `SYMBOL-f201b009000dfc63` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:485`

```dart
(m)
```

Porovná jméno s normalizovaným dotazem.

**Vstupy, výsledek, účinky a meze:** Lowercase názvu contains(_searchQuery); diakritika se zachová, nehledá značku, kategorii ani živiny.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-714cd419edb8c863"></a>
### `_MealsCatalogPageState.build.@builder:2.@onPrimary:1`

**ID:** `SYMBOL-714cd419edb8c863` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:508`

```dart
()
```

Otevře nové jídlo z prázdného stavu.

**Vstupy, výsledek, účinky a meze:** Stejný dialog jako plus, bez meal. Sekundární akce používá veřejné hledání.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-9f429e4b370c9956"></a>
### `_MealsCatalogPageState.build.@builder:2.@reduce:1`

**ID:** `SYMBOL-9f429e4b370c9956` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:521`

```dart
(a, b)
```

Vybere největší spodní systémový odsazovací údaj.

**Vstupy, výsledek, účinky a meze:** Maximum viewInsets, viewPadding a systemGestureInsets; list přidá 16. Sám neřeší velikost nadřazeného plovoucího tlačítka.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-c25ad7f36be31b51"></a>
### `_MealsCatalogPageState.build.@builder:2.@itemBuilder:1`

**ID:** `SYMBOL-c25ad7f36be31b51` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:524`

```dart
(context, index)
```

Připraví jeden katalogový řádek.

**Vstupy, výsledek, účinky a meze:** Předá meal, statistiku podle serverId a callbacky detailu/smazání. Bez serverId není dohledání odznaku.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-5e2efb8363598637"></a>
### `_MealsCatalogPageState.build.@builder:2.@itemBuilder:1.@onTap:1`

**ID:** `SYMBOL-5e2efb8363598637` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:530`

```dart
()
```

Otevře detail a po návratu obnoví odznaky.

**Vstupy, výsledek, účinky a meze:** Počká na celostránkový FoodDetailPage; pokud katalog žije, znovu spustí _loadStats. Změny samotné předlohy a fotografie mají odlišné cesty aktualizace.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-2f5baf8da998f4f7"></a>
### `_MealsCatalogPageState.build.@builder:2.@itemBuilder:1.@onTap:1.@otevritPresCelouObrazovku:1`

**ID:** `SYMBOL-2f5baf8da998f4f7` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:535`

```dart
(_)
```

Vytvoří detail konkrétní místní předlohy.

**Vstupy, výsledek, účinky a meze:** FoodDetailPage dostane místní meal.id, nikoli serverové ID.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-f47809bbd2de750e"></a>
### `_MealsCatalogPageState.build.@builder:2.@itemBuilder:1.@onDelete:1`

**ID:** `SYMBOL-f47809bbd2de750e` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:543`

```dart
()
```

Předá podržené jídlo k potvrzení smazání.

**Vstupy, výsledek, účinky a meze:** Volá _confirmDelete s kontextem seznamu a zachyceným řádkem.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-209446773ce720a4"></a>
### `_MealsCatalogPageState._showMealDialog`

**ID:** `SYMBOL-209446773ce720a4` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:556`

```dart
void _showMealDialog(BuildContext context, {MealsTableData? meal})
```

Sestaví formulář nové nebo předané předlohy.

**Vstupy, výsledek, účinky a meze:** Kontroléry název/porce/jednotka/sacharidy a makra; nová porce 1 (v současném kódu repozitáře, úprava `0e3e13f3d`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md), předvyplněná přes `desetinnaCarkaVTextuUi` v cs/sk jako „1,0“ a v en jako „1.0“; uložení čte čárku i tečku přes `hodnotyDialoguKatalogu`), jednotkaks, sacharidy neznámé, oblíbenéfalse. Kategorie ze streamu. Veřejná místa stránky předávají pouze nové jídlo; existující se upravuje přes detail. Lokální kontroléry se při zavření výslovně nedisponují.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="ui-20a64134834be5ab"></a>

**Místo otevření (dialog)** `UI-20a64134834be5ab` · `showDialog` · `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:579`: tlačítko přidání jídla otevře dialog „Přidat jídlo“ (pro předané jídlo „Upravit“) s poli název, výchozí porce, jednotka, sacharidy, makra, výběrem kategorie a přepínačem oblíbených. Uložit je zašedlé při neplatné porci, sacharidech nebo makru; platné uložení zapíše nové jídlo do místního katalogu (úpravu do trvalé fronty) a dialog zavře. Zrušit nic neuloží.

<a id="symbol-5af271f40fde93b5"></a>
### `_MealsCatalogPageState._showMealDialog.@builder:1`

**ID:** `SYMBOL-5af271f40fde93b5` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:581`

```dart
(ctx)
```

Zapojí lokální stav dialogu.

**Vstupy, výsledek, účinky a meze:** StatefulBuilder používá sdílené kontroléry a zachycené proměnné kategorie/oblíbenosti, oddělené od filtru katalogu.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-4a994609868ff696"></a>
### `_MealsCatalogPageState._showMealDialog.@builder:1.@builder:1`

**ID:** `SYMBOL-4a994609868ff696` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:582`

```dart
(ctx, setDialogState)
```

Vykreslí vlastní formulář a akce.

**Vstupy, výsledek, účinky a meze:** Texty názvu, porce, jednotky a sacharidů, MakraFormular, volitelné kategorie a přepínač oblíbené. Uložit blokují čísla a makra, prázdný název až callback. Není indikace ukládání ani vlastní zámek opakování.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-dc807b8859146be1"></a>
### `_MealsCatalogPageState._showMealDialog.@builder:1.@builder:1.@onChanged:1`

**ID:** `SYMBOL-dc807b8859146be1` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:604`

```dart
(_)
```

Aktualizuje validaci porce v dialogu.

**Vstupy, výsledek, účinky a meze:** Vyvolá lokální rebuild; změněný text nebo makra již drží kontrolér. Znovu se vyhodnotí chybové zprávy a dostupnost Uložit.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-5e25473009c5661a"></a>
### `_MealsCatalogPageState._showMealDialog.@builder:1.@builder:1.@onChanged:1.@setDialogState:1`

**ID:** `SYMBOL-5e25473009c5661a` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:604`

```dart
()
```

Vyvolá překreslení formuláře po změně porce.

**Vstupy, výsledek, účinky a meze:** Prázdné tělo: samotná data už aktualizoval vstupní widget/kontrolér.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-b1c10914dd113f47"></a>
### `_MealsCatalogPageState._showMealDialog.@builder:1.@builder:1.@onChanged:2`

**ID:** `SYMBOL-b1c10914dd113f47` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:627`

```dart
(_)
```

Aktualizuje validaci sacharidů v dialogu.

**Vstupy, výsledek, účinky a meze:** Vyvolá lokální rebuild; změněný text nebo makra již drží kontrolér. Znovu se vyhodnotí chybové zprávy a dostupnost Uložit.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-73392e6322400f31"></a>
### `_MealsCatalogPageState._showMealDialog.@builder:1.@builder:1.@onChanged:2.@setDialogState:1`

**ID:** `SYMBOL-73392e6322400f31` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:627`

```dart
()
```

Vyvolá překreslení formuláře po změně sacharidů.

**Vstupy, výsledek, účinky a meze:** Prázdné tělo: samotná data už aktualizoval vstupní widget/kontrolér.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-d80cc1cebd7f071b"></a>
### `_MealsCatalogPageState._showMealDialog.@builder:1.@builder:1.@onChanged:3`

**ID:** `SYMBOL-d80cc1cebd7f071b` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:641`

```dart
()
```

Aktualizuje validaci volitelných maker v dialogu.

**Vstupy, výsledek, účinky a meze:** Vyvolá lokální rebuild; změněný text nebo makra již drží kontrolér. Znovu se vyhodnotí chybové zprávy a dostupnost Uložit.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-965f07b61a0e3bc0"></a>
### `_MealsCatalogPageState._showMealDialog.@builder:1.@builder:1.@onChanged:3.@setDialogState:1`

**ID:** `SYMBOL-965f07b61a0e3bc0` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:641`

```dart
()
```

Vyvolá překreslení formuláře po změně volitelných maker.

**Vstupy, výsledek, účinky a meze:** Prázdné tělo: samotná data už aktualizoval vstupní widget/kontrolér.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-091823e1347811e1"></a>
### `_MealsCatalogPageState._showMealDialog.@builder:1.@builder:1.@builder:1`

**ID:** `SYMBOL-091823e1347811e1` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:647`

```dart
(ctx, snap)
```

Zobrazí výběr kategorie nového jídla.

**Vstupy, výsledek, účinky a meze:** Bez kategorií vysvětlující text, jinak ChoiceChip podle ID. Není zde editor či automatické přiřazení chybějící kategorie.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-5473ae00dcb3a982"></a>
### `_MealsCatalogPageState._showMealDialog.@builder:1.@builder:1.@builder:1.@map:1`

**ID:** `SYMBOL-5473ae00dcb3a982` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:665`

```dart
(cat)
```

Vytvoří volbu jedné kategorie ve formuláři.

**Vstupy, výsledek, účinky a meze:** Text spojuje ikonu a název, selected porovnává zachycené selectedCategoryId.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-c1c70e234f379472"></a>
### `_MealsCatalogPageState._showMealDialog.@builder:1.@builder:1.@builder:1.@map:1.@onSelected:1`

**ID:** `SYMBOL-c1c70e234f379472` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:668`

```dart
(sel)
```

Vybere nebo zruší kategorii ukládané předlohy.

**Vstupy, výsledek, účinky a meze:** Podle bool sel nastaví ID nebo null. Neovlivní filtr kategorií v seznamu za dialogem.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-f62ebf69a042e1b9"></a>
### `_MealsCatalogPageState._showMealDialog.@builder:1.@builder:1.@builder:1.@map:1.@onSelected:1.@setDialogState:1`

**ID:** `SYMBOL-f62ebf69a042e1b9` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:669`

```dart
()
```

Uloží kategorii formuláře.

**Vstupy, výsledek, účinky a meze:** SelectedCategoryId je zachycená proměnná; bude součástí companionu při uložení.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-185c1f4c2ede3779"></a>
### `_MealsCatalogPageState._showMealDialog.@builder:1.@builder:1.@onChanged:4`

**ID:** `SYMBOL-185c1f4c2ede3779` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:678`

```dart
(v)
```

Změní označení oblíbené ve formuláři.

**Vstupy, výsledek, účinky a meze:** Uloží bool přes lokální setDialogState; dosud nemění databázi.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-9b91bad3c99e3159"></a>
### `_MealsCatalogPageState._showMealDialog.@builder:1.@builder:1.@onChanged:4.@setDialogState:1`

**ID:** `SYMBOL-9b91bad3c99e3159` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:678`

```dart
()
```

Zapamatuje přepínač oblíbené.

**Vstupy, výsledek, účinky a meze:** Nastaví isFavorite na předanou hodnotu pro příští uložení.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-76a0efbcb2096979"></a>
### `_MealsCatalogPageState._showMealDialog.@builder:1.@builder:1.@onPressed:1`

**ID:** `SYMBOL-76a0efbcb2096979` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:686`

```dart
()
```

Zavře formulář bez zahájení nového zápisu.

**Vstupy, výsledek, účinky a meze:** Pop kontextu dialogu. Pokud už jiný callback ukládá, tento pop jej nezruší.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-55bea5b76eeef2b0"></a>
### `_MealsCatalogPageState._showMealDialog.@builder:1.@builder:1.@callback:1`

**ID:** `SYMBOL-55bea5b76eeef2b0` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:698`

```dart
()
```

Ověří vstupy a uloží vlastní předlohu.

**Vstupy, výsledek, účinky a meze:** Trim název, opětovná validace porce/sacharidů a maker, prázdná jednotka→ks. Nové jídlo plain insert s source manual; předané existující přes sdílený queued edit a volitelný background sync. Nakonec živý dialog zavře. Není catch, reentrancy guard ani přímý sync nového vložení. Selhání propaguje.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-846d680849d80fcc"></a>
### `_MealsCatalogPageState._showMealDialog.@builder:1.@builder:1.@callback:1.@then:1`

**ID:** `SYMBOL-846d680849d80fcc` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:741`

```dart
(_)
```

Ignoruje úspěšný výsledek sync po dialogové editaci.

**Vstupy, výsledek, účinky a meze:** Na dokončení synchronizace se nečeká před zavřením. Nejde o potvrzení serverového přijetí.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-e7d0a931dfab8087"></a>
### `_MealsCatalogPageState._showMealDialog.@builder:1.@builder:1.@callback:1.@onError:1`

**ID:** `SYMBOL-e7d0a931dfab8087` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:742`

```dart
(Object e)
```

Zaloguje chybu spuštěné synchronizace dialogové editace.

**Vstupy, výsledek, účinky a meze:** Pouze debug, žádná uživatelská oprava/rollback. Netýká se nové předlohy, kde se sync přímo nespouští.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-2c23611495c3d60f"></a>
### `_MealsCatalogPageState._confirmDelete`

**ID:** `SYMBOL-2c23611495c3d60f` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:778`

```dart
Future<void> _confirmDelete(BuildContext context, MealsTableData meal)
```

Po potvrzení smaže serverovou předlohu, fotografii a místní řádek.

**Vstupy, výsledek, účinky a meze:** Nenull serverId→await DELETE, jeho chyby ignoruje. Poté await odstranění fotografie a lokální soft delete; tyto chyby už nezachytí. Po dialogu není mounted ani generační kontrola. Nejde o mazání minulých jídelních událostí touto metodou.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="ui-79260488798a459b"></a>

**Místo otevření (dialog)** `UI-79260488798a459b` · `showDialog` · `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:783`: podržení řádku katalogu otevře dialog „Smazat jídlo“ s názvem jídla a volbami Zrušit a Smazat. Smazat odstraní předlohu na serveru (chybu přejde), fotku a místní řádek; Zrušit nebo zavření nic nemaže.

<a id="symbol-e54d409e0c4ba462"></a>
### `_MealsCatalogPageState._confirmDelete.@builder:1`

**ID:** `SYMBOL-e54d409e0c4ba462` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:785`

```dart
(ctx)
```

Vytvoří potvrzovací dialog s názvem předlohy.

**Vstupy, výsledek, účinky a meze:** Zrušit vrátífalse, Smazattrue, běžné zavřenínull. Účinky vzniknou až po návratu true.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-64a7c5d176b355da"></a>
### `_MealsCatalogPageState._confirmDelete.@builder:1.@onPressed:1`

**ID:** `SYMBOL-64a7c5d176b355da` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:790`

```dart
()
```

Odmítne smazání.

**Vstupy, výsledek, účinky a meze:** Pop false; další kód nic neodstraňuje.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-f033f643b7ed4bd4"></a>
### `_MealsCatalogPageState._confirmDelete.@builder:1.@onPressed:2`

**ID:** `SYMBOL-f033f643b7ed4bd4` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:794`

```dart
()
```

Potvrdí smazání.

**Vstupy, výsledek, účinky a meze:** Pop true, nikoli samotné síťové smazání.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-997f66402ca2c951"></a>
### `_KatalogAkce`

**ID:** `SYMBOL-997f66402ca2c951` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:818`

```dart
enum _KatalogAkce
```

Rozlišuje dvě položky menu katalogu.

**Vstupy, výsledek, účinky a meze:** ImportAi a export. Přímý asistent má vlastní viditelné tlačítko.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-003688c9a787ca30"></a>
### `_RestoreDecision`

**ID:** `SYMBOL-003688c9a787ca30` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:821`

```dart
enum _RestoreDecision
```

Rozlišuje vědomé obnovení a ponechání smazání.

**Vstupy, výsledek, účinky a meze:** Restore/keepDeleted; odložení se vyjadřuje null výsledkem dialogu.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-27b9654105870dac"></a>
### `_MealTile`

**ID:** `SYMBOL-27b9654105870dac` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:825`

```dart
class _MealTile
```

Představuje jeden kontaktový řádek katalogu.

**Vstupy, výsledek, účinky a meze:** Předloha, volitelná statistika, callback detailu a smazání. Obsahuje avatar, název, porci, sacharidy/kcal a původ. Výchozí porci zobrazuje přes `desetinnaCarkaVTextuUi` podle jazyka aplikace (v češtině s desetinnou čárkou).

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-294a8983a284dfd9"></a>
### `_MealTile.new`

**ID:** `SYMBOL-294a8983a284dfd9` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:834`

```dart
const _MealTile({
    required this.meal,
    this.stat,
    required this.onTap,
    required this.onDelete,
  })
```

Přijme položku seznamu a její obsluhu.

**Vstupy, výsledek, účinky a meze:** Meal/onTap/onDelete povinné; stat může chybět. Sám nenačítá server ani fotografii.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-e57d8846f627153c"></a>
### `_MealTile.build`

**ID:** `SYMBOL-e57d8846f627153c` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:841`

```dart
Widget build(BuildContext context)
```

Vykreslí řádek a rozliší kliknutí od podržení.

**Vstupy, výsledek, účinky a meze:** Klepnutí detail, podržení potvrzení smazání. Sacharidy se zobrazují na celé gramy, kcal formátem výživy, neznámé pole se vynechá. Oblíbené má hvězdu, import a AI vlastní značky. Název i informační řádek po1řádku s výpustkou. Výchozí porci v informačním řádku zobrazí přes `desetinnaCarkaVTextuUi` (mimo en desetinná čárka), počet míst nezaokrouhluje.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-06f2000cd9b6adaf"></a>
### `_MealTile._buildStatBadge`

**ID:** `SYMBOL-06f2000cd9b6adaf` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:920`

```dart
Widget _buildStatBadge(_MealStat s, AppLocalizations l10n)
```

Zvolí text a barvu opory historických dat.

**Vstupy, výsledek, účinky a meze:** High zeleně spolehlivé, medium oranžově orientační, jinak při výskytech nové jídlo šedě, bez výskytů bez dat. Předá průměr/úspěch/pozdní vzestup textOdznakuStatistiky. Nejde o barvy živin či doporučené dávky.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-4bb9d9920d363b72"></a>
### `_MealStat`

**ID:** `SYMBOL-4bb9d9920d363b72` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:958`

```dart
class _MealStat
```

Uchová hodnoty jednoho odznaku podle serverové předlohy.

**Vstupy, výsledek, účinky a meze:** Occurrences, evaluated, nullable successRate/avgMidi, confidence a pizza se zdrojem. Nemá vazbu na aktuální porci, IOB nebo glykémii.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-7149992e44c38495"></a>
### `_MealStat.new`

**ID:** `SYMBOL-7149992e44c38495` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:975`

```dart
const _MealStat({
    required this.occurrences,
    required this.evaluated,
    this.successRate,
    required this.confidence,
    this.avgMidi,
    this.pizza = false,
    this.pizzaSource,
  })
```

Přijme statistická metadata bez další validace.

**Vstupy, výsledek, účinky a meze:** Povinné výskyty, vyhodnocení a důvěra; poměr/průměr/zdroj volitelné, pizza defaultfalse. Některá čísla mohou být nepřípustná, pokud je neposoudí parser.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-440005b9ed2b606f"></a>
### `_MealAvatar`

**ID:** `SYMBOL-440005b9ed2b606f` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:986`

```dart
class _MealAvatar
```

Drží identitu fotografie řádku katalogu.

**Vstupy, výsledek, účinky a meze:** Místní mealId a název. Současný placeholder je obecná ikona; předaný name se v build nepoužívá.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-4754838bf48f0c34"></a>
### `_MealAvatar.new`

**ID:** `SYMBOL-4754838bf48f0c34` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:989`

```dart
const _MealAvatar({required this.mealId, required this.name})
```

Přijme místní ID a název předlohy.

**Vstupy, výsledek, účinky a meze:** Obojí povinné, bez vyhledání fotografie v konstruktoru.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-b041ddd0b859caba"></a>
### `_MealAvatar.createState`

**ID:** `SYMBOL-b041ddd0b859caba` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:993`

```dart
State<_MealAvatar> createState()
```

Vytvoří stav načítající cestu obrázku.

**Vstupy, výsledek, účinky a meze:** Výchozí _path null dává placeholder.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-aaf1e2c9bc41bda8"></a>
### `_MealAvatarState`

**ID:** `SYMBOL-aaf1e2c9bc41bda8` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:997`

```dart
class _MealAvatarState
```

Drží cestu lokální fotografie a její načítání.

**Vstupy, výsledek, účinky a meze:** Nemá čítač generace, vlastní catch ani subscription na změny fotografie. Změna mealId vyvolá load, stejná identita nikoli.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-edffea09290f3fa5"></a>
### `_MealAvatarState.initState`

**ID:** `SYMBOL-edffea09290f3fa5` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:1000`

```dart
void initState()
```

Při prvním vložení řádku načte fotografii.

**Vstupy, výsledek, účinky a meze:** Spustí _load bez čekání; vlastní metoda nezachytí chybu preference/filesystem.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-bd03005f1462ec3d"></a>
### `_MealAvatarState.didUpdateWidget`

**ID:** `SYMBOL-bd03005f1462ec3d` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:1006`

```dart
void didUpdateWidget(covariant _MealAvatar oldWidget)
```

Načte fotografii pouze při jiném mealId.

**Vstupy, výsledek, účinky a meze:** Změna jména nebo fotky stejné identity sama nestačí. Před novým await nevymaže starou cestu.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-cb93a06fbab7d62b"></a>
### `_MealAvatarState._load`

**ID:** `SYMBOL-cb93a06fbab7d62b` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:1012`

```dart
Future<void> _load()
```

Vyhledá cestu fotografie a uloží ji, pokud State žije.

**Vstupy, výsledek, účinky a meze:** Předá aktuální místní ID do FoodPhotoService.getPhotoPath. Po await už ID ani pořadí neporovnává; starší odpověď může přepsat nový avatar. Null vede k placeholderu.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-25d27595e95cf2f5"></a>
### `_MealAvatarState._load.@setState:1`

**ID:** `SYMBOL-25d27595e95cf2f5` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:1014`

```dart
()
```

Nastaví právě dokončenou cestu fotografie.

**Vstupy, výsledek, účinky a meze:** Bez kontroly, zda výsledek ještě patří k aktuálnímu mealId. Soubor se zde neotevírá.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-c2e6f60d6929eab4"></a>
### `_MealAvatarState.build`

**ID:** `SYMBOL-c2e6f60d6929eab4` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meals_catalog_page.dart:1017`

```dart
Widget build(BuildContext context)
```

Vykreslí kruhovou fotografii nebo obecnou náhradu.

**Vstupy, výsledek, účinky a meze:** Průměr 46, FileImage a cover při nenull cestě; jinak barevný kruh s ikonou restaurace. Nemá image errorBuilder a nepoužívá name. Skutečné soubory/render nevykonány.

**Souvislosti:** [Katalogová obrazovka](../../technika/katalog-obrazovka.md), [návod](../../uzivatel/katalog-jidel.md), [detail](../../technika/detail-jidla.md), [statistika](../../medicina/statistiky-katalogu.md) a [vydání](../../zmeny/vydani.md).

