# Reference mobilního hledání potravin

[Reference](../README.md) · [Technický průchod](../../technika/hledani-potravin-mobil.md) · [Návod](../../uzivatel/hledani-potravin.md)

Všech 38 vlastních symbolů obrazovky. Vybrané původní metody a callbacky mají 75 izolovaných kontrol; sestavení widgetů je prověřeno čtením, bez vykreslení na telefonu. Vlastník: mobil / potraviny. Platnost: současný zdroj podle [matice vydání](../../zmeny/vydani.md), nikoli potvrzení instalace konkrétního APK.

## Modul `mobile/lib/presentation/pages/food/food_search_page.dart`

<a id="symbol-26ad080411023b11"></a>
### `textNedostupnostiHledani`

**ID:** `SYMBOL-26ad080411023b11` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:17`

```dart
/// ⭐ U14 / B3: text nedostupné databáze potravin podle `reason` ze serveru.
/// `off_rate_limited` (omezovač hledání) ⇒ „Příliš mnoho hledání najednou —
/// zkuste to za minutu."; cokoli jiného (i chybějící `reason`) ⇒ text U12.
String textNedostupnostiHledani(AppLocalizations l10n, String? duvod)
```

Vybere lokalizované vysvětlení nedostupné části hledání.

**Vstupy, výsledek, účinky a meze:** Přijme AppLocalizations a nullable důvod. Jen přesná hodnota off_rate_limited vrátí u14FoodSearchRateLimited; všechny ostatní včetně null, velkých písmen a okolních mezer vrací u12FoodSearchSourceUnavailable. Sama neověřuje příznak nedostupnosti, nečeká minutu ani neopakuje HTTP. Volající build ji používá až v podmíněných větvích nedostupného zdroje pro prázdný stav i varování nad výsledky.

**Souvislosti:** [Kontrakt a stav obrazovky](../../technika/hledani-potravin-mobil.md) · [Návod](../../uzivatel/hledani-potravin.md).

<a id="symbol-7e69ea47489b6b24"></a>
### `PolozkaHledani`

**ID:** `SYMBOL-7e69ea47489b6b24` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:25`

```dart
class PolozkaHledani
```

Přenáší potravinu společně s volitelným datem uložení v telefonu.

**Vstupy, výsledek, účinky a meze:** Neměnná pole food a ulozenoDne. Datum je původ místní kopie, nikoli datum výroby, měření či serverového ověření. Serverová položka obvykle nese null. Používá sloučení seznamů, nedávné položky a otevření karty; sama neprovádí I/O.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-4a7195a28acc611c"></a>
### `PolozkaHledani.new`

**ID:** `SYMBOL-4a7195a28acc611c` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:27`

```dart
const PolozkaHledani(this.food, {this.ulozenoDne})
```

Vytvoří položku seznamu s potravinou a případným místním datem.

**Vstupy, výsledek, účinky a meze:** Const konstruktor vyžaduje PublicFood, pojmenované ulozenoDne je nepovinné. Neprovádí kopii ani validaci potraviny, čas nepřepočítává. Null datum odlišuje aktuální serverovou odpověď od doložené místní kopie.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-02ca3a810f6b22ca"></a>
### `klicPotraviny`

**ID:** `SYMBOL-02ca3a810f6b22ca` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:35`

```dart
String klicPotraviny(PublicFood f)
```

Určí identitu pro sloučení místních a serverových výsledků.

**Vstupy, výsledek, účinky a meze:** Neprázdný barcode po trimu vrátí jako kod:hodnota. Jinak jmeno:source|name.trim().toLowerCase(). Zdroj je přesný, diakritika se neskládá. Dvě různá balení se stejným názvem a různým kódem zůstanou oddělená. Bez I/O.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-c156b848ee487487"></a>
### `slucVysledkyHledani`

**ID:** `SYMBOL-c156b848ee487487` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:48`

```dart
List<PolozkaHledani> slucVysledkyHledani(
  List<PolozkaHledani> zTelefonu,
  List<PublicFood> zeServeru,
)
```

Sloučí dva seznamy tak, aby serverový údaj nahradil stejnou místní potravinu.

**Vstupy, výsledek, účinky a meze:** Vstupy místní PolozkaHledani a serverové PublicFood, návrat nový List\<PolozkaHledani>. První serverový záznam daného klíče vyhrává. Projde nejdřív místní seznam, odstraní duplicity a na stejném místě nahradí shodu serverovým objektem bez místního data. Neshodný místní objekt zachová včetně data. Pak přidá nové serverové klíče v původním pořadí. Neřadí podle confidence a původní seznamy nemění.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-f4d3d33deacd7d8d"></a>
### `slucVysledkyHledani.@putIfAbsent:1`

**ID:** `SYMBOL-f4d3d33deacd7d8d` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:59`

```dart
()
```

Poskytne první serverovou potravinu pro dosud neobsazený klíč.

**Vstupy, výsledek, účinky a meze:** Uzávěr zachycuje aktuální f z cyklu. Map.putIfAbsent jej použije jen při chybějícím klíči; pozdější duplicita předchozí serverový údaj nepřepíše. Bez vedlejšího I/O.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-ceec40142687747c"></a>
### `smiDoCacheZHledani`

**ID:** `SYMBOL-ceec40142687747c` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:75`

```dart
bool smiDoCacheZHledani(PublicFood f)
```

Rozhodne, zda se výsledek textového hledání smí hned uložit do telefonu.

**Vstupy, výsledek, účinky a meze:** Vrací false při needsRefresh. Jinak true jen pro null nebo prázdný barcode po trimu. Výrobek s kódem čeká na samostatné ověření podle kódu, i když needsRefresh chybí či je false. Pravidlo chrání zápis cache; samo nezakazuje zobrazení v seznamu nebo otevření bezkódové karty.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-ceeb0e72cef5de0b"></a>
### `FoodSearchPage`

**ID:** `SYMBOL-ceeb0e72cef5de0b` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:92`

```dart
class FoodSearchPage
```

Představuje samostatnou obrazovku veřejného hledání potravin.

**Vstupy, výsledek, účinky a meze:** StatefulWidget otevřený z rychlého přidání a prázdného či odfiltrovaného osobního katalogu. Vlastní stav tvoří _FoodSearchPageState. Nevyhledává v osobních receptech. Vstupním widgetem nepřijímá účet, dotaz ani callback výsledku; návrat řeší Navigator. Samotný widget zde nebyl vykreslen.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-7958c83706833a82"></a>
### `FoodSearchPage.new`

**ID:** `SYMBOL-7958c83706833a82` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:94`

```dart
const FoodSearchPage({super.key})
```

Vytvoří widget hledání s volitelným klíčem.

**Vstupy, výsledek, účinky a meze:** Const konstruktor předá key nadřazenému widgetu, bez dat či I/O. Závislosti se vyhledají později přes GetIt ve stavu. Statická kontrola zdroje.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-b3528410e72df315"></a>
### `FoodSearchPage.createState`

**ID:** `SYMBOL-b3528410e72df315` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:96`

```dart
State<FoodSearchPage> createState()
```

Přidělí obrazovce nový stav hledání.

**Vstupy, výsledek, účinky a meze:** Vrací _FoodSearchPageState bez parametrů; Flutter následně spustí jeho životní cyklus. Neobnovuje předchozí dotaz ani seznam jiné instance. Statická kontrola propojení.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-d52f1f201f9df1c7"></a>
### `_FoodSearchPageState`

**ID:** `SYMBOL-d52f1f201f9df1c7` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:100`

```dart
class _FoodSearchPageState
```

Vlastní textové hledání, nedávné potraviny a stav dostupnosti výsledků.

**Vstupy, výsledek, účinky a meze:** Drží ovladač textu, půlsekundový debounce, výsledky a recent, loading, error, síťové vysvětlení, seznam zdrojů a nový bool _zdrojNedostupny=false. Ten se čte z úspěšně parsované odpovědi serveru, síťová chyba má odlišné _siteInfo. Závislosti DAO/API/connectivity získává přes GetIt. Disposal ruší čekající timer a controller, nikoli již spuštěné Future. Není čítač dotazu ani generace účtu; staré dokončení může přepsat novější seznam i nový příznak. Sacharidy na 100 g ve výsledcích zobrazuje přes `mmolUi` podle jazyka aplikace (jedno desetinné místo, v češtině s čárkou).

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-4be6b2a9340e4924"></a>
### `_FoodSearchPageState.initState`

**ID:** `SYMBOL-4be6b2a9340e4924` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:120`

```dart
void initState()
```

Při vzniku stavu zahájí načtení nedávno uložených potravin.

**Vstupy, výsledek, účinky a meze:** Po super.initState zavolá _loadRecent bez await. Inicializace widgetu nečeká na databázi; případné chyby zachytí načítací metoda. Paměťový nosič ověřil volání getRecent s limitem 10.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-7c51dd2882e5cc31"></a>
### `_FoodSearchPageState.dispose`

**ID:** `SYMBOL-7c51dd2882e5cc31` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:126`

```dart
void dispose()
```

Ukončí časovač čekajícího hledání a textový controller.

**Vstupy, výsledek, účinky a meze:** Zruší existující debounce, dispose controlleru a super.dispose. Nezruší síťové volání, čtení ani zápis cache, které již začaly. Pozdní dokončení musí kontrolovat mounted na příslušném místě.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-f6dd0dde0d349f73"></a>
### `_FoodSearchPageState._loadRecent`

**ID:** `SYMBOL-f6dd0dde0d349f73` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:133`

```dart
Future<void> _loadRecent()
```

Načte nejvýše deset nedávno uložených potravin do počátečního seznamu.

**Vstupy, výsledek, účinky a meze:** DAO.getRecent(limit:10), mapování potravinaZCache a cachedAt. Stav mění pouze při mounted. Libovolnou výjimku potichu pohltí, takže prázdný počátek nerozlišuje prázdnou cache od její chyby. Seznam znovu nenačítá po každém hledání.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-27e0d519e8b91db7"></a>
### `_FoodSearchPageState._loadRecent.@setState:1`

**ID:** `SYMBOL-27e0d519e8b91db7` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:138`

```dart
()
```

Převezme načtené nedávné položky do stavu obrazovky.

**Vstupy, výsledek, účinky a meze:** Běží pouze po kontrole mounted. Přiřadí nový seznam z mapování; nepřepisuje výsledky hledání, loading ani hlášení. Zachycuje seznam recent z dokončeného DAO čtení.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-574d2752075d02a4"></a>
### `_FoodSearchPageState._loadRecent.@setState:1.@map:1`

**ID:** `SYMBOL-574d2752075d02a4` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:141`

```dart
(r)
```

Připojí k místní potravině čas jejího uložení.

**Vstupy, výsledek, účinky a meze:** Každý PublicFoodCacheRow převede helperem potravinaZCache a předá r.cachedAt jako ulozenoDne. Nevymýšlí datum serverové aktualizace. Ztráty polí při mapování jsou popsány v referenci skeneru.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-9ac8008704941ca5"></a>
### `_FoodSearchPageState._onSearchChanged`

**ID:** `SYMBOL-9ac8008704941ca5` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:152`

```dart
void _onSearchChanged(String query)
```

Odloží hledání, aby se nespouštělo při každém znaku.

**Vstupy, výsledek, účinky a meze:** Zruší předchozí Timer. Délku query kontroluje před trimem: méně než dva znaky vymaže výsledky a zdroje a skončí. Jinak naplánuje _search(query) po 500 ms. Dvě mezery tedy mohou spustit požadavek. Nerozliší novější dotaz od již běžícího staršího hledání.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-969f002852bdb3ec"></a>
### `_FoodSearchPageState._onSearchChanged.@setState:1`

**ID:** `SYMBOL-969f002852bdb3ec` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:155`

```dart
()
```

Vyprázdní výsledky a seznam zdrojů pro krátký dotaz.

**Vstupy, výsledek, účinky a meze:** Nastaví pouze _results a _sourcesUsed na prázdné seznamy. _error, _siteInfo, _loading a _recent ponechá. Toto chování se liší od zrušení všech souvisejících operací.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-4b2215236331ef23"></a>
### `_FoodSearchPageState._onSearchChanged.@Timer:1`

**ID:** `SYMBOL-4b2215236331ef23` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:158`

```dart
()
```

Po vypršení odkladu zahájí hledání zachyceného textu.

**Vstupy, výsledek, účinky a meze:** Volá _search(query) s textem z okamžiku vytvoření časovače. Nečte aktuální controller a neporovnává jeho text. V kontrolách se použil explicitně spouštěný časovač se stejnou délkou; skutečné plánování Flutteru ověřeno nebylo.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-76f2ff3e806d8f0e"></a>
### `_FoodSearchPageState._search`

**ID:** `SYMBOL-76f2ff3e806d8f0e` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:161`

```dart
Future<void> _search(String query)
```

Vyhledá místně i na serveru a po uložení kopií zveřejní výsledek.

**Vstupy, výsledek, účinky a meze:** Na začátku zapne loading a smaže error, siteInfo, _zdrojNedostupny i _duvodNedostupnosti; staré výsledky a zdroje zatím ponechá. Nejdříve čeká na místní hledání s limitem 10, převádí datum cache, poté teprve čte konektivitu. Online volá searchFoods(limit 20), DioException převede na síťovou informaci, offline použije místní data. Sloučí seznamy přes slucVysledkyHledani. Způsobilé serverové položky uloží do cache sériově; teprve potom při mounted nastaví výsledky, siteInfo, apiResult.sourceUnavailable nebo false, nullable apiResult.sourceUnavailableReason a zdroje. Částečný výsledek s nedostupností se normálně sloučí a ukládá. Chyba lokálního čtení zabrání API, chyba zápisu cache zabrání zveřejnění seznamu i flagu a ponechá stará data s error. Finally při mounted vypne loading. Metoda nemá ochranu proti pozdní staré odpovědi; příznak patří poslednímu dokončení, ne nutně poslednímu dotazu. Původní tělo s RAM závislostmi vykonáno v 25 nových kontrolách U12.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-edb031cc28242735"></a>
### `_FoodSearchPageState._search.@setState:1`

**ID:** `SYMBOL-edb031cc28242735` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:163`

```dart
()
```

Zahájí nové hledání a vyčistí stav poruchy předchozího pokusu.

**Vstupy, výsledek, účinky a meze:** Nastaví loading=true, error=null, siteInfo=null a zdrojNedostupny=false. Výsledky a sourcesUsed zůstávají do nového úspěšného dokončení. Reset neznamená, že vnější zdroj už odpověděl.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-848adecc0188540d"></a>
### `_FoodSearchPageState._search.@map:1`

**ID:** `SYMBOL-848adecc0188540d` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:176`

```dart
(r)
```

Převede jeden místní nález na položku s datem uložení.

**Vstupy, výsledek, účinky a meze:** Předá potravinaZCache(r) a r.cachedAt do PolozkaHledani. Neoznačuje jej jako čerstvě ověřený serverem. Používá stejnou konverzi jako nedávné položky a skener.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-90a022d751b51373"></a>
### `_FoodSearchPageState._search.@setState:2`

**ID:** `SYMBOL-90a022d751b51373` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:205`

```dart
()
```

Zveřejní sloučené položky spolu se stavem zdrojů.

**Vstupy, výsledek, účinky a meze:** Nastaví results=merged, siteInfo=chybaSite, zdrojNedostupny=apiResult?.sourceUnavailable??false. Do sourcesUsed vloží cache při neprázdné místní sadě a všechny serverové sources bez deduplikace. Callback běží po všech cache zápisech a pod mounted, ale bez ověření, zda stále odpovídá nejnovějšímu dotazu.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-d77c796c3e11d774"></a>
### `_FoodSearchPageState._search.@setState:3`

**ID:** `SYMBOL-d77c796c3e11d774` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:217`

```dart
()
```

Uloží text chyby, která přerušila celý průchod hledáním.

**Vstupy, výsledek, účinky a meze:** Při mounted nastaví _error na interpolaci zachyceného e. Nepřepíše staré výsledky a nedoplní automaticky jen právě načtenou místní větev. UI následně obalí text lokalizovaným nutritionError.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-a4bb5bda1c47d96d"></a>
### `_FoodSearchPageState._search.@setState:4`

**ID:** `SYMBOL-a4bb5bda1c47d96d` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:219`

```dart
()
```

Po skončení konkrétního hledání vypne indikátor načítání.

**Vstupy, výsledek, účinky a meze:** Při mounted nastaví _loading=false bez počítání dalších rozběhnutých požadavků. Indikátor proto může zhasnout, i když jiný dotaz stále čeká. Běží i při zachycené výjimce.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-5fef49f01c412216"></a>
### `_FoodSearchPageState._onFoodTap`

**ID:** `SYMBOL-5fef49f01c412216` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:223`

```dart
Future<void> _onFoodTap(PolozkaHledani polozka)
```

Před otevřením karty podle potřeby ověří kód a předá výsledek volající stránce.

**Vstupy, výsledek, účinky a meze:** U neprázdného trimovaného kódu spustí najdiPotravinuPodleKodu s API, DAO a stavem připojení. Nalezená potravina nahradí původní a předá datum/serverNenasel. Online bez potraviny zobrazí odmítnutí; offline bez náhrady odmítne původní needsRefresh=true, jinak může použít původní výsledek. Bezkódová potravina tento blok včetně kontroly needsRefresh obchází. Catch obsluhuje pouze ověření, finally vypne loading. Poté při mounted otevře NutritionCard; nenulový výsledek vrátí Navigator.pop. Chyba samotné karty je mimo catch; opakované klepnutí není zablokované.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-9f36683eb57044a2"></a>
### `_FoodSearchPageState._onFoodTap.@setState:1`

**ID:** `SYMBOL-9f36683eb57044a2` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:236`

```dart
()
```

Rozsvítí načítání před ověřením výrobku podle kódu.

**Vstupy, výsledek, účinky a meze:** Nastaví loading=true. Nevymaže chybové texty ani výsledky a nepoužívá dosavadní loading jako zákaz dalšího klepnutí.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-e716c475a439896a"></a>
### `_FoodSearchPageState._onFoodTap.@ulozDoTelefonu:1`

**ID:** `SYMBOL-e716c475a439896a` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:245`

```dart
(f)
```

Předá úspěšně ověřenou potravinu k uložení do místní cache.

**Vstupy, výsledek, účinky a meze:** Převod potravinaDoCache(f), poté DAO.upsert. Výsledek Future předává helperu; ten vlastní zachycení chyby ukládání při čerstvém skenu. Na rozdíl od zápisu v textovém hledání nemusí chyba cache zrušit čerstvý údaj.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-fb6ec1b0be244bd3"></a>
### `_FoodSearchPageState._onFoodTap.@setState:2`

**ID:** `SYMBOL-fb6ec1b0be244bd3` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:286`

```dart
()
```

Po ověření kódu vypne indikátor před otevřením karty.

**Vstupy, výsledek, účinky a meze:** V bloku finally při mounted nastaví loading=false, také při odmítnutí či chybě. Nečeká až na uzavření NutritionCard.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-ff2f9ff55acb740f"></a>
### `_FoodSearchPageState._confColor`

**ID:** `SYMBOL-ff2f9ff55acb740f` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:301`

```dart
Color _confColor(String c)
```

Převede přesný kód důvěryhodnosti na barvu odznaku.

**Vstupy, výsledek, účinky a meze:** A zelená, B modrá, C šedá, všechny ostatní řetězce oranžová. Malé a se nebere jako A. Barva představuje štítek zdroje z datového modelu, není nezávislým klinickým schválením konkrétního čísla. Původní switch vykonán s nosičem barev.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-2cf6d29608f8d5b3"></a>
### `_FoodSearchPageState.build`

**ID:** `SYMBOL-2cf6d29608f8d5b3` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:308`

```dart
Widget build(BuildContext context)
```

Vykreslí hledání, seznam a odlišné chyby spojení a vnějšího zdroje.

**Vstupy, výsledek, účinky a meze:** Pole hledání a křížek řídí dotaz; loading zobrazí indikátor, error chybový text, siteInfo samostatnou informaci o telefonu/serveru. Při zdrojNedostupny, neprázdných výsledcích a ukončeném loading přidá oranžovou větu s klíčem food_search_zdroj_nedostupny_info. Prázdný dokončený dotaz délky alespoň 2 místo NoResults použije stejnou větu a klíč food_search_zdroj_nedostupny, pokud flag platí; jinak food_search_zadne_vysledky. Nedávné a úvodní nápověda mají vlastní předchozí větve. Nová věta je lokalizovaná, příčina reason se nezobrazuje. Construction staticky zkontrolována, nejde o Flutter render. Výsledek true nemaže seznam a uživatel může dále vybírat dostupné položky.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-d6f41b8071250264"></a>
### `_FoodSearchPageState.build.@onPressed:1`

**ID:** `SYMBOL-d6f41b8071250264` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:330`

```dart
()
```

Vymaže text pole a zobrazené výsledky stiskem křížku.

**Vstupy, výsledek, účinky a meze:** Volá controller.clear a setState pro prázdné výsledky/zdroje. Nevolá _onSearchChanged a neruší debounce. Čekající časovač proto může znovu spustit starý dotaz i po vyčištění pole. Původní callback byl samostatně vykonán.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-d1ebe00e73501a3a"></a>
### `_FoodSearchPageState.build.@onPressed:1.@setState:1`

**ID:** `SYMBOL-d1ebe00e73501a3a` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:332`

```dart
()
```

Vyprázdní seznam a zdroje při stisku křížku.

**Vstupy, výsledek, účinky a meze:** Mění jen results a sourcesUsed. Nedávné položky a hlášení zůstanou, stejně jako běžící operace. Je součástí původního vykonaného callbacku křížku.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-097dc78963a5fe8c"></a>
### `_FoodSearchPageState._buildRecentList`

**ID:** `SYMBOL-097dc78963a5fe8c` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:422`

```dart
Widget _buildRecentList(AppLocalizations l10n)
```

Vykreslí sekci Nedávné z jednorázově načtené místní cache.

**Vstupy, výsledek, účinky a meze:** Nadpis z lokalizace a ListView.builder s počtem _recent.length. Nejde o seznam naposledy snědených jídel. Odpovídající datum jednotlivých kopií se v řádku nezobrazuje; přenáší se až do karty. Statická kontrola.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-00b04625c3916416"></a>
### `_FoodSearchPageState._buildRecentList.@itemBuilder:1`

**ID:** `SYMBOL-00b04625c3916416` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:434`

```dart
(_, i)
```

Převede položku nedávného seznamu na společný řádek.

**Vstupy, výsledek, účinky a meze:** Pro index i předá _recent[i] a l10n do _buildFoodTile. Počet určuje builder. Bez samostatného čtení databáze; statická kontrola.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-c77fed9d824ba9e4"></a>
### `_FoodSearchPageState._buildResultsList`

**ID:** `SYMBOL-c77fed9d824ba9e4` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:441`

```dart
Widget _buildResultsList(AppLocalizations l10n)
```

Vykreslí sloučené výsledky hledání ve stejném pořadí, jak byly uloženy do stavu.

**Vstupy, výsledek, účinky a meze:** ListView.builder bere _results.length a společný řádek. Nepřidává stránkování, dodatečné řazení nebo omezení na server.total. Statická kontrola.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-79adb67a35d5ab5b"></a>
### `_FoodSearchPageState._buildResultsList.@itemBuilder:1`

**ID:** `SYMBOL-79adb67a35d5ab5b` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:444`

```dart
(_, i)
```

Předá vybraný výsledek společnému vykreslení řádku.

**Vstupy, výsledek, účinky a meze:** Vrací _buildFoodTile(_results[i],l10n). Neprovádí nové ověření ani zápis cache. Statická kontrola callbacku.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-7b9e7d95d3062e05"></a>
### `_FoodSearchPageState._buildFoodTile`

**ID:** `SYMBOL-7b9e7d95d3062e05` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:448`

```dart
Widget _buildFoodTile(PolozkaHledani polozka, AppLocalizations l10n)
```

Zobrazí název, zdroj, sacharidy a štítek potraviny.

**Vstupy, výsledek, účinky a meze:** Název food.displayName na jeden řádek; ikona zdroje přes společný helper. Nenulové carbsPer100g zobrazí přes `mmolUi` na jedno desetinné místo v g/100 g, mimo en s desetinnou čárkou (N10, je i ve vydaném APK 1.44.0+58). Confidence má barvu podle _confColor. Podtitul je brand, případně pro průměrnou tabulkovou potravinu lokalizovaný zdroj; prázdný brand se bere jako přítomný. Datum cache zde není. Klepnutí předá původní PolozkaHledani do _onFoodTap. Výživu nepočítá na porci a neprovádí validaci konečnosti čísla. Statická kontrola UI.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).

<a id="symbol-695d1e180e737772"></a>
### `_FoodSearchPageState._buildFoodTile.@onTap:1`

**ID:** `SYMBOL-695d1e180e737772` · **Umístění:** `mobile/lib/presentation/pages/food/food_search_page.dart:484`

```dart
()
```

Spustí ověření a kartu pro konkrétní položku seznamu.

**Vstupy, výsledek, účinky a meze:** Uzávěr zachycuje polozka a volá _onFoodTap. Neobsahuje další debounce, kontrolu loading ani zámek; souběžná volání metody byla doložena nosičem, reálné skládání dialogů nikoli.

**Souvislosti:** [Úloha obrazovky, data a souběh](../../technika/hledani-potravin-mobil.md), [výběr podle kódu](../../technika/skener-potravin.md), [datový klient](potraviny-klient.md) a [karta potraviny](../../technika/karta-potraviny.md).


**Platnost dotčených modulů:** kompletní změněné zdroje byly porovnány 22. října 2026. Starší nezměněné větve mají zachovaný rozsah a důkazy; [nové cílené výsledky](../../vyvoj/overeni-dokumentace.md#overeni-hledani-omezovac) se nepovažují za celý Flutter ani úplný projektový test.
