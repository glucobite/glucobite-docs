# Reference mobilního formátu katalogu

[Reference](../README.md) · [Průchod formátem](../../technika/mobilni-katalog-format.md) · [Import](../../uzivatel/import-katalogu.md)

Celý modul má 53 současných významových karet. Původních 98 širších kontrol zůstává vymezeným starším dokladem; současné pravidlo více bloků má samostatné nové kontroly. Pouze Flutter import/anotace byly odstraněny. Bez skutečného souborového dialogu, schránky, HTTP nebo UI renderu. [Platnost](../../zmeny/vydani.md).

## Modul `mobile/lib/core/nutrition/meal_catalog_format.dart`

<a id="symbol-a763a8ca25407b88"></a>
### `ChybaSouboruKatalogu`

**ID:** `SYMBOL-a763a8ca25407b88` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:69`

```dart
class ChybaSouboruKatalogu
```

Výjimka odmítnutí celého katalogového vstupu před posuzováním řádků.

**Vstupy, výsledek, účinky a meze:** Nese kód a volitelný technický detail, nikoli celý obsah. Volající importní UI ji překládá; sama nezapisuje ani nic neposílá.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-ad81227d46ef56d9"></a>
### `ChybaSouboruKatalogu.new`

**ID:** `SYMBOL-ad81227d46ef56d9` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:73`

```dart
const ChybaSouboruKatalogu(this.kod, {this.detail})
```

Uloží kód a volitelný detail chyby souboru.

**Vstupy, výsledek, účinky a meze:** Konstantní konstruktor nevaliduje obsah řetězců; konkrétní kódy určují parsery.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-41a73a0d325e904e"></a>
### `ChybaSouboruKatalogu.toString`

**ID:** `SYMBOL-41a73a0d325e904e` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:80`

```dart
String toString()
```

Vytvoří technický text výjimky.

**Vstupy, výsledek, účinky a meze:** Bez detailu vypíše jen kód, jinak přidá dvojtečku a detail. Nejde o lokalizovanou uživatelskou hlášku.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-988d2f3b3e44a521"></a>
### `ChybaPolozky`

**ID:** `SYMBOL-988d2f3b3e44a521` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:84`

```dart
class ChybaPolozky
```

Hodnotový popis odmítnutí jedné položky.

**Vstupy, výsledek, účinky a meze:** Obsahuje kod a volitelné pole; ostatní položky může náhled dál zpracovat. Rovnost i hash závisí na obou hodnotách.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-cad01d841cc1556c"></a>
### `ChybaPolozky.new`

**ID:** `SYMBOL-cad01d841cc1556c` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:87`

```dart
const ChybaPolozky(this.kod, {this.pole})
```

Vytvoří důvod odmítnutí řádku a případně jméno pole.

**Vstupy, výsledek, účinky a meze:** Konstruktor hodnoty jen uloží; pole může u duplicity nést číslo prvního řádku místo JSON klíče.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-6089640fba0acd7f"></a>
### `ChybaPolozky.==`

**ID:** `SYMBOL-6089640fba0acd7f` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:96`

```dart
bool operator ==(Object other)
```

Porovná druh a pole chyby se stejným typem objektu.

**Vstupy, výsledek, účinky a meze:** Stejný kód s jiným polem se liší; porovnání nic nemění.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-073e0c3e76c756c1"></a>
### `ChybaPolozky.hashCode`

**ID:** `SYMBOL-073e0c3e76c756c1` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:100`

```dart
int get hashCode
```

Složí hash z kódu a pole pro hodnotovou rovnost.

**Vstupy, výsledek, účinky a meze:** Používá Object.hash; číselná hodnota není trvalým ID chyby.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-99bee7cd8e823897"></a>
### `ChybaPolozky.toString`

**ID:** `SYMBOL-99bee7cd8e823897` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:103`

```dart
String toString()
```

Převede chybu položky na technický řetězec.

**Vstupy, výsledek, účinky a meze:** Vypíše kód i pole včetně null; UI používá vlastní lokalizaci.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-5f0d1afd64efb10d"></a>
### `PolozkaKatalogu`

**ID:** `SYMBOL-5f0d1afd64efb10d` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:107`

```dart
class PolozkaKatalogu
```

Uchovává validovanou referenční porci a její živiny.

**Vstupy, výsledek, účinky a meze:** Porce je v jednotce g/ml/ks/porce, živiny v gramech a energie v kcal na celou tuto porci. Null znamená neznámou hodnotu. Přímý konstruktor validaci neprovádí.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-874d4e3318f0591b"></a>
### `PolozkaKatalogu.new`

**ID:** `SYMBOL-874d4e3318f0591b` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:110`

```dart
const PolozkaKatalogu({
    required this.nazev,
    required this.porce,
    required this.jednotka,
    this.gramyPorce,
    this.sacharidy,
    this.kcal,
    this.bilkoviny,
    this.tuky,
    this.vlaknina,
  })
```

Uloží název, porci, jednotku a volitelné nutriční údaje.

**Vstupy, výsledek, účinky a meze:** Volající zodpovídá za validaci; objekt nemá ID serveru, původ AI ani fotografii.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-76f89cc091c10403"></a>
### `PolozkaKatalogu.doJson`

**ID:** `SYMBOL-76f89cc091c10403` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:132`

```dart
Map<String, Object?> doJson()
```

Převede porci na položku formátu katalogu v1.

**Vstupy, výsledek, účinky a meze:** Vrátí všech devět klíčů včetně explicitních null; zdroj AI se do položky nepřidává a předává se zvlášť importnímu API.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-dcbc79304d12adfe"></a>
### `PolozkaKatalogu.gramyProKontrolu`

**ID:** `SYMBOL-dcbc79304d12adfe` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:145`

```dart
double? get gramyProKontrolu
```

Určí kontrolní hmotnost G pro porovnání živin.

**Vstupy, výsledek, účinky a meze:** Přednost mají gramyPorce, pak porce u g, pak porce × 1,5 u ml. U ks/porce bez hmotnosti vrací null. Jde o kontrolní odhad, ne měření hustoty jídla.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-ba8083abe8fffe79"></a>
### `jeZakazanyZnak`

**ID:** `SYMBOL-ba8083abe8fffe79` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:157`

```dart
bool jeZakazanyZnak(int cp)
```

Rozpozná nepovolené kódové body názvu podle pevných rozsahů.

**Vstupy, výsledek, účinky a meze:** Zahrnuje řídicí, osamělé náhradní, soukromé a explicitně vyjmenované formátovací znaky. Neurčuje Unicode kategorii dynamicky; nepřiřazené Cn ani všechny budoucí nové znaky nepozná. Emoji obecně nezakazuje.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-62c911121c4bf9b3"></a>
### `vycistitNazev`

**ID:** `SYMBOL-62c911121c4bf9b3` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:197`

```dart
({String? nazev, ChybaPolozky? chyba}) vycistitNazev(Object? raw)
```

Odmítne [varovné slovo] či neplatný název a vrátí normalizované mezery.

**Vstupy, výsledek, účinky a meze:** Nejprve vyžaduje String a kontroluje původní kódové body; i nový řádek je odmítnut před sloučením mezer. Potom trim/sloučení, délka 2–120 runes, zákaz úhlových závorek, entit a vzoru URL. Vrací record nazev/chyba bez výjimky pro běžné odmítnutí. NFC normalizaci nedělá.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-1f27200c777497e9"></a>
### `_kodoveBody`

**ID:** `SYMBOL-1f27200c777497e9` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:232`

```dart
Iterable<int> _kodoveBody(String s)
```

Projde UTF-16 se zachováním osamělých náhradních znaků pro validaci.

**Vstupy, výsledek, účinky a meze:** Platný vysoký+nízký surrogate sloučí na jeden kódový bod; nepárový vrátí beze změny, aby nebyl skryt převodem na náhradní znak. Líný sync* iterátor nic nezapisuje.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-6915cac0ab36f4e5"></a>
### `klicNazvu`

**ID:** `SYMBOL-6915cac0ab36f4e5` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:250`

```dart
String klicNazvu(String nazev)
```

Vytvoří místní klíč pro porovnávání názvů.

**Vstupy, výsledek, účinky a meze:** Sloučí mezery, ořízne a převede na malá písmena. Diakritika a Unicode složení se zachovávají; není to serverová NFC normalizace.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-4a8919c0d87ecb12"></a>
### `_cislo`

**ID:** `SYMBOL-4a8919c0d87ecb12` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:257`

```dart
({double? hodnota, ChybaPolozky? chyba}) _cislo(Object? raw, String pole)
```

Převede nepovinné JSON číslo na konečný double.

**Vstupy, výsledek, účinky a meze:** Null vrátí jako neznámé bez chyby; String, bool, NaN a nekonečno odmítne s number_invalid a jménem pole. Rozsahy řeší další helper.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-274268ba92bddb98"></a>
### `zkontrolovatHodnoty`

**ID:** `SYMBOL-274268ba92bddb98` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:270`

```dart
ChybaPolozky? zkontrolovatHodnoty({
  required double porce,
  required String jednotka,
  double? gramyPorce,
  double? sacharidy,
  double? kcal,
  double? bilkoviny,
  double? tuky,
  double? vlaknina,
})
```

Ověří jednotku, rozsahy a vztahy velikosti porce a živin.

**Vstupy, výsledek, účinky a meze:** Vrací první ChybaPolozky v pevném pořadí nebo null. Porce 0,01–2000, gramy (0,5000], makra [0,2000], kcal [0,5000]; u g shoda gramů s tolerancí max(5 %,0,01 g); každé makro ≤ G, sacharidy+bílkoviny+tuky ≤ 1,05 G. Vláknina není v tvrdém součtu. Předpokládá předchozí konečnost z _cislo; přímá porce NaN tímto pomocníkem může projít.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-97c1ec0ba6ac30c2"></a>
### `overitPolozku`

**ID:** `SYMBOL-97c1ec0ba6ac30c2` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:336`

```dart
({PolozkaKatalogu? polozka, ChybaPolozky? chyba}) overitPolozku(Object? raw)
```

Převede syrovou mapu na jednu validovanou položku nebo první důvod odmítnutí.

**Vstupy, výsledek, účinky a meze:** Pořadí: mapa → neznámé seřazené klíče → povinná name/portion/unit včetně zákazu null → název → textová jednotka → všechna čísla → vzájemné kontroly. Neznámý klíč v chybě zkracuje na 40 UTF-16 jednotek. Volitelné chybějící číslo je null; běžná chyba vrací record, ne výjimku.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-d2c525dc6ca48931"></a>
### `overitPolozku.@map:1`

**ID:** `SYMBOL-d2c525dc6ca48931` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:342`

```dart
(k)
```

Převede názvy syrových klíčů na text pro seznam neznámých polí.

**Vstupy, výsledek, účinky a meze:** JSON mapy mají textové klíče; přímé volání s jinou mapou používá interpolaci hodnoty klíče.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-8773b040646dfd33"></a>
### `overitPolozku.@where:1`

**ID:** `SYMBOL-8773b040646dfd33` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:343`

```dart
(k)
```

Vybere klíče mimo povinný a volitelný seznam položky.

**Vstupy, výsledek, účinky a meze:** Výsledek se řadí, první klíč se použije v chybě; source sem nepatří.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-5231fa1751b09ecf"></a>
### `overitObalku`

**ID:** `SYMBOL-5231fa1751b09ecf` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:404`

```dart
List<Object?> overitObalku(Object? doc)
```

Ověří formát/verzi a vrátí syrový seznam položek katalogu.

**Vstupy, výsledek, účinky a meze:** Vyžaduje mapu bez neznámých klíčů, přesné jméno formátu, číselnou verzi 1 a items jako List nejvýše 500. 1.0 přijme, true/text 1 ne. Exported_at může být null nebo řetězec nejvýše 40 UTF-16 jednotek, platné datum neověřuje. Obsah řádků ani velikost bajtů zde nevaliduje.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-f17693ad4efc2439"></a>
### `overitObalku.@map:1`

**ID:** `SYMBOL-f17693ad4efc2439` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:409`

```dart
(k)
```

Převede názvy klíčů obálky na řetězce pro kontrolu.

**Vstupy, výsledek, účinky a meze:** Následný filtr a řazení určují první neznámé pole; nemění mapu.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-cad36b825045faa2"></a>
### `overitObalku.@where:1`

**ID:** `SYMBOL-cad36b825045faa2` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:410`

```dart
(k)
```

Vybere klíče mimo format/version/exported_at/items.

**Vstupy, výsledek, účinky a meze:** Například source uvnitř obálky je odmítnuté pole, i když ho API dovoluje jako query.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-ef0a40756ef34345"></a>
### `nacistJson`

**ID:** `SYMBOL-ef0a40756ef34345` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:439`

```dart
Object? nacistJson(List<int> bajty)
```

Přečte nejvýše 1 MiB bajtů jako UTF-8 a následně JSON text.

**Vstupy, výsledek, účinky a meze:** Velikost kontroluje před dekódováním; poškozené UTF-8 mění na json_invalid s detailem utf8. Ostatní parsování deleguje nacistJsonText; žádný soubor samo neotevírá.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-957a7d2214177769"></a>
### `nacistJsonText`

**ID:** `SYMBOL-957a7d2214177769` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:454`

```dart
Object? nacistJsonText(String text, {bool povolitViceBloku = false})
```

Načte text katalogu včetně podporovaného obalu odpovědi chatu.

**Vstupy, výsledek, účinky a meze:** Před výběrem JSONu omezuje celý text na 1 MiB v UTF-8, včetně vysvětlení a značek. Použije jsonDecode(vytahnoutJsonZTextu(text)); FormatException převádí na ChybaSouboruKatalogu(json_invalid). Vrací libovolný JSON, nikoli již platný katalog. Následují overitObalku a validace položek; bez zápisu, sítě nebo volání AI.

**Počet bloků:** Po velikostní kontrole odmítne více než jeden uzavřený blok kódu chybou multiple_code_blocks. Volitelný pojmenovaný parametr povolitViceBloku má výchozí false; true ponechá výběr prvního bloku. Používá jej parser vlastního výstupu asistenta, nikoli ruční import. Tato výjimka nemění JSON ani katalogovou validaci.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-a9de730078d81d20"></a>
### `pocetBlokuKodu`

**ID:** `SYMBOL-a9de730078d81d20` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:482`

```dart
/// Počet uzavřených bloků kódu ``` … ``` v textu (U15 / B9 B).
int pocetBlokuKodu(String text)
```

Spočítá uzavřené bloky podle společného regulárního vzoru _blokKodu.

**Vstupy, výsledek, účinky a meze:** Přijme text, ořízne jeho okraje a vrátí počet allMatches. Vzor hledá trojité zpětné apostrofy, volitelný jazykový štítek a uzavření nejbližší další trojicí. Počítá i jiné jazyky než JSON; neověřuje obsah bloků. Neuzavřený konec ani bloky s vlnovkami se nepočítají. Jde o omezenou heuristiku, ne úplný parser Markdownu a ne důkaz vložené konverzace. Žádný limit velikosti, dekódování ani zápis sám neprovádí.

**Souvislosti:** nacistJsonText jej používá po kontrole UTF-8 velikosti pro výchozí odmítnutí více bloků. [Ruční cesta a výjimka asistenta](../../technika/mobilni-katalog-format.md#vice-bloku-kodu).

<a id="symbol-05ca752f9b73fb7b"></a>
### `vytahnoutJsonZTextu`

**ID:** `SYMBOL-05ca752f9b73fb7b` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:485`

```dart
String vytahnoutJsonZTextu(String text)
```

Vybere z odpovědi chatu kandidáta na JSON, aniž opravuje obsah.

**Vstupy, výsledek, účinky a meze:** Ořízne mezery a počáteční BOM. Tento samotný helper vybere první nalezený trojitý blok bez ohledu na jazyk a nezkouší jiný. Počet bloků nehlídá; ruční vstup nacistJsonText před ním výchozím nastavením odmítá více bloků. Bez bloku text začínající {/[ vrátí celý, včetně případné koncové věty. Jinak vezme od první {/[ po poslední odpovídající }/]. Nesleduje zanoření ani řetězce, konečné rozhodnutí má jsonDecode a následní validátoři. Přímý helper nemá limit velikosti.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-354cac35ac5fc037"></a>
### `varovaniPolozky`

**ID:** `SYMBOL-354cac35ac5fc037` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:502`

```dart
List<String> varovaniPolozky(PolozkaKatalogu p)
```

Sestaví seřazená nezablokující upozornění k validované položce náhledu.

**Vstupy, výsledek, účinky a meze:** Nejprve odhad_ai. Při známé hmotnosti (nebo porci g/ml) přidá makra_nad_gramy při součtu maker nad hmotností, jinak sacharidy_skoro_cela_porce při sacharidech nad 90 %. Energii porovná s 4*C+4*P+9*F+2*vláknina; chybějící vláknina zde 0, tolerance max(25 % očekávané energie, 20 kcal), upozornění při ostrém překročení. Potom ks_bez_gramu pro ks/porce bez hmotnosti a chybi_sacharidy při null. Kódy překládá importní UI. Varování samo nemění výběr nové položky; jde o projektové kontroly konzistence, nikoli ověření skutečné výživové hodnoty. U ml je měkká kontrolní hmotnost samotná porce × 1,0, kdežto tvrdá validace bez gramů používá × 1,5. Zdrojové zdroj_ai přidává až sestavitNahled.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-427d3df52450576a"></a>
### `jeOdhadAi`

**ID:** `SYMBOL-427d3df52450576a` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:545`

```dart
bool jeOdhadAi(String nazev)
```

Rozpozná výslovnou značku odhadu AI v názvu položky pro žluté upozornění.

**Vstupy, výsledek, účinky a meze:** Po trim hledá závěrečné „(odhad)“, bez ohledu na velikost písmen a s povolenými mezerami uvnitř závorky. „(estimate)“, slovo bez závorky ani značka uprostřed nestačí. Původ a správnost živin neověřuje. Neoznačená položka není tímto ověřená a značka zůstává obyčejnou součástí názvu.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-798e74730a55b19a"></a>
### `StavRadku`

**ID:** `SYMBOL-798e74730a55b19a` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:550`

```dart
enum StavRadku
```

Rozlišuje novou, existující duplicitní a odmítnutou položku náhledu.

**Vstupy, výsledek, účinky a meze:** Nová je výchozí vybraná; duplicita může být vybraná pro fill_empty; odmítnutou vybrat nelze. Zdroj AI mění existující duplicitu na odmítnutou.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-d449c16b2e4e4bb6"></a>
### `RadekNahledu`

**ID:** `SYMBOL-d449c16b2e4e4bb6` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:563`

```dart
class RadekNahledu
```

Spojuje původní index, lokální validaci, položku a varování pro jeden řádek.

**Vstupy, výsledek, účinky a meze:** Index je od nuly v původním souboru. U neplatného vstupu může zůstat jen bezpečně zkrácený název/chyba; existujiciNazev slouží vysvětlení duplicity.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-804c82345c930721"></a>
### `RadekNahledu.new`

**ID:** `SYMBOL-804c82345c930721` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:566`

```dart
const RadekNahledu({
    required this.index,
    required this.stav,
    this.nazevZeSouboru,
    this.polozka,
    this.chyba,
    this.varovani = const [],
    this.existujiciNazev,
  })
```

Uloží výsledek místního náhledu řádku.

**Vstupy, výsledek, účinky a meze:** Konstruktor nevaliduje vzájemnou konzistenci stav/polozka/chyba; volitelné hodnoty jsou null a varování prázdná.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-fbee1c8cfe2653a4"></a>
### `RadekNahledu.vychoziVybrano`

**ID:** `SYMBOL-fbee1c8cfe2653a4` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:588`

```dart
bool get vychoziVybrano
```

Určí výchozí zaškrtnutí řádku.

**Vstupy, výsledek, účinky a meze:** True právě pro stav nova, i když má žluté varování; varování tedy import samo neblokuje.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-752de194a7a6bc4d"></a>
### `RadekNahledu.lzeVybrat`

**ID:** `SYMBOL-752de194a7a6bc4d` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:589`

```dart
bool get lzeVybrat
```

Určí, zda lze řádek vůbec poslat přes výběr.

**Vstupy, výsledek, účinky a meze:** False pouze pro odmitnuta; prázdnou polozka ještě samostatně chrání pozadavekImportu.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-de59ee9d8d9e6b14"></a>
### `sestavitNahled`

**ID:** `SYMBOL-de59ee9d8d9e6b14` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:592`

```dart
List<RadekNahledu> sestavitNahled(
  Object? doc, {
  required Iterable<String> existujiciNazvy,
  Iterable<String> nesynchronizovaneNazvy = const [],
  bool zdrojAi = false,
})
```

Sestaví všechny řádky s validací, duplicitami a upozorněními.

**Vstupy, výsledek, účinky a meze:** Nejprve ověří obálku, mapuje první existující název a nesynchronizované klíče. Neplatný řádek nerezervuje název. U platných rozhoduje v pořadí duplicita dřívějšího platného řádku, nesynchronizovaný název, při zdrojAi existující název. Poslední dvě větve odmítnou; běžný import existující název ponechá jako vybíratelnou duplicitu. Nový AI řádek dostane zdroj_ai před ostatními varováními. Bez sítě nebo zápisu.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-780398d62ec2f515"></a>
### `sestavitNahled.@putIfAbsent:1`

**ID:** `SYMBOL-780398d62ec2f515` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:613`

```dart
()
```

Uchová první existující zápis názvu pro daný porovnávací klíč.

**Vstupy, výsledek, účinky a meze:** Pozdější stejně normalizované názvy jej nenahradí; text se použije v detailu duplicity.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-a6f9eefe551fbcbd"></a>
### `_zkratit`

**ID:** `SYMBOL-a6f9eefe551fbcbd` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:694`

```dart
String _zkratit(String s)
```

Připraví krátký bezpečnější text i pro odmítnutý název.

**Vstupy, výsledek, účinky a meze:** Vezme nejvýše 120 runes, zakázané kódové body nahradí mezerou a ořízne okraje. Neprovádí úplnou validaci názvu; HTML a URL může ponechat jako prostý text UI.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-ade531103a84297b"></a>
### `_zkratit.@map:1`

**ID:** `SYMBOL-ade531103a84297b` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:699`

```dart
(c)
```

Nahradí zakázaný kódový bod mezerou.

**Vstupy, výsledek, účinky a meze:** Ostatní kódové body zachová; řetězec sestavuje nadřazený helper.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-3ff8fb1768500b64"></a>
### `pozadavekImportu`

**ID:** `SYMBOL-3ff8fb1768500b64` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:703`

```dart
({Map<String, Object?> soubor, List<int> doplnit, List<int> puvodniIndexy})
    pozadavekImportu(List<RadekNahledu> radky, Set<int> vybrane)
```

Z vybraných přípustných řádků připraví nový JSON a mapu indexů.

**Vstupy, výsledek, účinky a meze:** Prochází pořadí náhledu, ne pořadí Setu; nevybrané/odmítnuté/null položky přeskočí. Duplicity zapisuje do doplnit v nových indexech, puvodniIndexy mapuje nový index na původní. Source ani exported_at do obálky nevkládá. Samo neposílá request.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-b1c11113d19fb018"></a>

### `VysledekPolozky`

[Aktuální karta](rychle-jidlo-jadro.md#symbol-b1c11113d19fb018) zahrnuje současný význam a návaznosti U8.

<a id="symbol-d56e6ec885a22391"></a>

### `VysledekPolozky.new`

[Aktuální karta](rychle-jidlo-jadro.md#symbol-d56e6ec885a22391) zahrnuje současný význam a návaznosti U8.

<a id="symbol-3ab38fd869c76582"></a>

### `VysledekPolozky.zeServeru`

[Aktuální karta](rychle-jidlo-jadro.md#symbol-3ab38fd869c76582) zahrnuje současný význam a návaznosti U8.

<a id="symbol-198388d7b275dcce"></a>
### `souhrnImportu`

**ID:** `SYMBOL-198388d7b275dcce` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:776`

```dart
List<VysledekPolozky> souhrnImportu({
  required List<RadekNahledu> radky,
  required List<int> puvodniIndexy,
  required List<VysledekPolozky> zeServeru,
})
```

Zrekonstruuje výsledek pro každý původní řádek včetně neodeslaných.

**Vstupy, výsledek, účinky a meze:** Neplatné serverové indexy přeskočí, platné přemapuje, při opakovaném indexu vyhrává poslední. Serverový řádek má přednost; jinak lokální odmítnutí, odeslané bez odpovědi unknown, nevybraná duplicita skipped_duplicate, ostatní not_selected. Nedoplňuje chybějící odpověď jako úspěch.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-22cfaf961f4d70bf"></a>
### `poctySouhrnu`

**ID:** `SYMBOL-22cfaf961f4d70bf` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:839`

```dart
({int vytvoreno, int doplneno, int preskoceno, int odmitnuto, int nevime})
    poctySouhrnu(List<VysledekPolozky> v)
```

Spočítá pět známých skupin výsledků.

**Vstupy, výsledek, účinky a meze:** Created/filled jednotlivě; skipped_duplicate+not_selected přeskočeno, rejected+rejected_local odmítnuto, unknown nevíme. Neznámý jiný textový status nezapočte do žádné skupiny, takže součet nemusí pokrýt všechny řádky.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-7d7e6b8d316724e9"></a>
### `poctySouhrnu.@where:1`

**ID:** `SYMBOL-7d7e6b8d316724e9` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:842`

```dart
(x)
```

Vybere stav created jako vytvořené.

**Vstupy, výsledek, účinky a meze:** Callback pouze porovná přesný text stavu; počet určí length výsledného filtru.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-7db3fcf1eae4800e"></a>
### `poctySouhrnu.@where:2`

**ID:** `SYMBOL-7db3fcf1eae4800e` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:843`

```dart
(x)
```

Vybere stav filled jako doplněné.

**Vstupy, výsledek, účinky a meze:** Callback pouze porovná přesný text stavu; počet určí length výsledného filtru.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-81560da55e386070"></a>
### `poctySouhrnu.@where:3`

**ID:** `SYMBOL-81560da55e386070` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:846`

```dart
(x)
```

Vybere stav skipped_duplicate nebo not_selected jako přeskočené.

**Vstupy, výsledek, účinky a meze:** Callback pouze porovná přesný text stavu; počet určí length výsledného filtru.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-d5f62841c249ab9e"></a>
### `poctySouhrnu.@where:4`

**ID:** `SYMBOL-d5f62841c249ab9e` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:851`

```dart
(x)
```

Vybere stav rejected nebo rejected_local jako odmítnuté.

**Vstupy, výsledek, účinky a meze:** Callback pouze porovná přesný text stavu; počet určí length výsledného filtru.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-66076e0f7b7bb70d"></a>
### `poctySouhrnu.@where:5`

**ID:** `SYMBOL-66076e0f7b7bb70d` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:853`

```dart
(x)
```

Vybere stav unknown jako neznámý výsledek.

**Vstupy, výsledek, účinky a meze:** Callback pouze porovná přesný text stavu; počet určí length výsledného filtru.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-324fafdb73c261d0"></a>
### `nazevSouboruExportu`

**ID:** `SYMBOL-324fafdb73c261d0` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:856`

```dart
String nazevSouboruExportu(DateTime ted)
```

Vytvoří jméno JSON exportu z předaného data.

**Vstupy, výsledek, účinky a meze:** Použije year/month/day vstupu bez převodu zóny a bez vlastních hodin; tvar glucobite-katalog-YYYY-MM-DD.json. Soubor samo nevytváří.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-60bc6e180a17c364"></a>
### `nazevSouboruExportu.dva`

**ID:** `SYMBOL-60bc6e180a17c364` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:858`

```dart
String dva(int v)
```

Doplní měsíc nebo den nulou nejméně na dvě místa.

**Vstupy, výsledek, účinky a meze:** Používá toString a padLeft; nevaliduje kalendář ani zónu.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.

<a id="symbol-6bef42e99c39ffba"></a>
### `jeJsonSoubor`

**ID:** `SYMBOL-6bef42e99c39ffba` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:862`

```dart
bool jeJsonSoubor(String? nazev)
```

Ověří pouze příponu názvu souboru.

**Vstupy, výsledek, účinky a meze:** Nenulový název po trim a lowercase musí končit .json. Přijme i samotné .json; neověřuje MIME ani obsah, který teprve načítají parsery.

**Souvislosti:** [Průchod modulem](../../technika/mobilni-katalog-format.md) propojuje text/bajty → JSON → validaci → náhled → vybraný request → souhrn. MealCatalogImportPage volá tuto čistou vrstvu; síť a skutečné uložení vlastní [API a importní služba](../../technika/katalog-a-kategorie.md). [Původ AI](../../technika/zmeny-u5-katalog.md) se předává samostatně.


**Platnost dotčených zdrojů:** celé změněné moduly byly porovnány 22. října 2026. Starší identity a důkazy nezměněných větví zůstávají zachované. [Přesný rozsah nové kontroly](../../vyvoj/overeni-dokumentace.md#overeni-import-vice-bloku).
