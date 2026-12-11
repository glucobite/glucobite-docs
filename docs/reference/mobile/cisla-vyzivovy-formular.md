# Reference čísel a výživových polí

[Reference](../README.md) · [Technický kontext](../../technika/cisla-a-vyzivovy-formular.md) · [Návod](../../uzivatel/vyzivova-pole.md)

25 karet dvou celých modulů; 31. října 2026 doplněny dvě funkce gramáže léčby hypo z úpravy `5ce11cc20` (současný kód repozitáře, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)). 69 kontrol původního parseru a vybraných metod formuláře s explicitními paměťovými náhradami. Vizuální metody ověřeny čtením; skutečný Flutter render neproveden.

## Modul `mobile/lib/core/utils/localized_number.dart`

<a id="symbol-1e92dd77b7fb0804"></a>
### `parseLocalizedPositive`

**ID:** `SYMBOL-1e92dd77b7fb0804` · **Umístění:** `mobile/lib/core/utils/localized_number.dart:20`

```dart
double? parseLocalizedPositive(String? input)
```

Převede text porce či jiného povinného kladného čísla stejnými pravidly jako ostatní mobilní formuláře.

**Vstupy, výsledek, účinky a meze:** Volá parseLocalizedNumber s výchozím zákazem nuly. String? přijímá čárku i tečku a okolní mezery; vrací konečné double > 0, jinak null. Jednotku určuje volající, funkce ji nepřevádí. Bez zápisu; používají ji mimo jiné detail katalogu a formuláře porcí.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. [Návod](../../uzivatel/vyzivova-pole.md) rozlišuje nulový a neznámý údaj; [výživa a záznamy](../../technika/vyziva-a-zaznamy.md) propojují katalog se snímkem události.

<a id="symbol-baf5bfa38d3a7fb2"></a>
### `parseLocalizedNumber`

**ID:** `SYMBOL-baf5bfa38d3a7fb2` · **Umístění:** `mobile/lib/core/utils/localized_number.dart:27`

```dart
double? parseLocalizedNumber(String? input, {bool nulaPovolena = false})
```

Rozpozná jedno nezáporné desetinné číslo bez tichého opravování nejednoznačného zápisu.

**Vstupy, výsledek, účinky a meze:** Po trim ověří regulární výraz, čárku nahradí tečkou a zkusí double.tryParse. Prázdné, znaménka, exponent, skupiny číslic, více oddělovačů, nekonečno i záporné hodnoty vrací null; nula projde jen při nulaPovolena=true. .5 a ,5 jsou platné. Nekontroluje horní oborovou mez, ani počet desetinných míst. Extrémně malá desetinná hodnota může podtéct na nulu podle double a potom podléhá přepínači. Bez vedlejších účinků; volají validátory formulářů.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. [Návod](../../uzivatel/vyzivova-pole.md) rozlišuje nulový a neznámý údaj; [výživa a záznamy](../../technika/vyziva-a-zaznamy.md) propojují katalog se snímkem události.

<a id="symbol-cdedd9aea6bdc50c"></a>
### `chybaLokalizovanehoCisla`

**ID:** `SYMBOL-cdedd9aea6bdc50c` · **Umístění:** `mobile/lib/core/utils/localized_number.dart:49`

```dart
String? chybaLokalizovanehoCisla(
  String? input, {
  bool prazdnePovoleno = false,
  bool nulaPovolena = false,
})
```

Překládá platnost vstupu na text chyby pod editačním polem.

**Vstupy, výsledek, účinky a meze:** String? se trimuje; prázdný vstup vrací null pouze s prazdnePovoleno. Neprázdný vstup deleguje parseru včetně nulaPovolena. Chyba vrací `neplatneCisloHlaska`, tedy hlášku `invalidPositiveNumber` v jazyce aplikace přes `l10nBezKontextu` (česky beze změny „Zadejte kladné číslo, např. 0,5“). Tak je to v APK 1.47.0+63 (sestavené 17. 11. 2026, nainstalované, instalace nahlášena 19. 11. 2026); v APK 1.46.2+62 nainstalovaném 17. 11. 2026 vrací pevnou českou `kNeplatneCisloHlaska` i při jiné lokalizaci. Null znamená bez chyby, nikoli nutně vyplněnou hodnotu. Bez uložení a bez oborového stropu.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. [Návod](../../uzivatel/vyzivova-pole.md) rozlišuje nulový a neznámý údaj; [výživa a záznamy](../../technika/vyziva-a-zaznamy.md) propojují katalog se snímkem události.

<a id="symbol-daf18444558fa4fe"></a>
### `chybaGramuLecbyHypo`

**ID:** `SYMBOL-daf18444558fa4fe` · **Umístění:** `mobile/lib/core/utils/localized_number.dart:66`

```dart
String? chybaGramuLecbyHypo(String? text)
```

Vrátí chybu pole gramáže sacharidů na kus léčby hypo, nebo null.

**Vstupy, výsledek, účinky a meze:** Ve vydaném APK 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře (úprava `5ce11cc20`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md); starší APK 1.41.0+55 ji nemá) volá `chybaLokalizovanehoCisla(text, prazdnePovoleno: true)`. Null, prázdný text a text jen z mezer jsou v pořádku (gramáž neuvedena). Kladné číslo s čárkou i tečkou projde. Nula, záporné číslo, „abc“, „NaN“, „1,2.3“ i „12,“ vrátí hlášku z `chybaLokalizovanehoCisla`: v APK 1.46.2+62 nainstalovaném 17. 11. 2026 pevně českou `Zadejte kladné číslo, např. 0,5`, v APK 1.47.0+63 (sestavené 17. 11. 2026, nainstalované, instalace nahlášena 19. 11. 2026) v jazyce aplikace (česky beze změny). Nula je zde chybou, na rozdíl od množství léčby hypo v Deníku. Horní mez nemá; server gramáž omezuje sám (FIND-D3-755). Bez vedlejších účinků.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. Použití v [editoru katalogu léčby](nastaveni-katalogu-lecby.md#symbol-eec25e85f4607ded) a v [rychlém editoru průvodce](pruvodce-katalogem-lecby.md#symbol-ae1ad2ac6b4cbf7d).

<a id="symbol-8cfe972899937216"></a>
### `gramyLecbyHypoZTextu`

**ID:** `SYMBOL-8cfe972899937216` · **Umístění:** `mobile/lib/core/utils/localized_number.dart:74`

```dart
double? gramyLecbyHypoZTextu(String? text)
```

Převede text pole gramáže léčby hypo na hodnotu k uložení.

**Vstupy, výsledek, účinky a meze:** V současném kódu repozitáře (úprava `5ce11cc20`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)): null nebo prázdný text dají null (gramáž neuvedena), jinak `parseLocalizedPositive(text)`, takže „12,5“ i „12.5“ dají 12.5. Pro nečitelný text a nulu by vrátila také null; oba editory ji proto volají až po [`chybaGramuLecbyHypo`](#symbol-daf18444558fa4fe) bez chyby. Nezaokrouhluje a nemá horní mez. Bez vedlejších účinků.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. Použití v [editoru katalogu léčby](nastaveni-katalogu-lecby.md#symbol-eec25e85f4607ded) a v [rychlém editoru průvodce](pruvodce-katalogem-lecby.md#symbol-ae1ad2ac6b4cbf7d).

## Modul `mobile/lib/presentation/widgets/nutrition_fields.dart`

<a id="symbol-595db0fa85976c4a"></a>
### `kodChybyMakra`

**ID:** `SYMBOL-595db0fa85976c4a` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_fields.dart:31`

```dart
String? kodChybyMakra(String text, {required double max, bool nula = true})
```

Rozlišuje chybný zápis a překročení horní meze jednoho nepovinného výživového pole.

**Vstupy, výsledek, účinky a meze:** Prázdné po trim je přípustné. Parser s nula (default true) vrací při neplatnosti kód cislo; hodnota > max vrací max, rovnost je platná. Jinak null. Max a pravidlo nuly zadává volající, funkce je sama nevaliduje. Bez zápisu; používá sestavení hodnot i chybový text MakraFormular.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. [Návod](../../uzivatel/vyzivova-pole.md) rozlišuje nulový a neznámý údaj; [výživa a záznamy](../../technika/vyziva-a-zaznamy.md) propojují katalog se snímkem události.

<a id="symbol-78d60bea7389fa69"></a>
### `hodnotyMakerZTextu`

**ID:** `SYMBOL-78d60bea7389fa69` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_fields.dart:42`

```dart
HodnotyMaker? hodnotyMakerZTextu({
  required String kcal,
  required String bilkoviny,
  required String tuky,
  required String vlaknina,
  required String gramyPorce,
})
```

Převede pět textů výživy na jeden záznam použitelný pro uložení, pouze když jsou platné všechny položky.

**Vstupy, výsledek, účinky a meze:** Povinné textové argumenty mohou být prázdné: výsledkem je nullable hodnota, nikoli nula. kcal má strop 5000, bílkoviny/tuky/vláknina v gramech 2000, hmotnost porce v gramech 5000 a navíc musí být >0. Neplatnost jediného pole vrací null místo celého záznamu. Neověřuje energetickou bilanci, součet hmotností ani vztah k sacharidům. Volá kodChybyMakra a místní p; žádný přepočet porce ani zápis.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. [Návod](../../uzivatel/vyzivova-pole.md) rozlišuje nulový a neznámý údaj; [výživa a záznamy](../../technika/vyziva-a-zaznamy.md) propojují katalog se snímkem události.

<a id="symbol-1650c29a4f47c377"></a>
### `hodnotyMakerZTextu.p`

**ID:** `SYMBOL-1650c29a4f47c377` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_fields.dart:58`

```dart
double? p(String t, {bool nula = true})
```

Provádí závěrečný převod jednotlivého již zkontrolovaného textu výživy.

**Vstupy, výsledek, účinky a meze:** Soukromá místní funkce volá parseLocalizedNumber; prázdné zůstává null, známá nula je platná kromě hmotnosti. Volá ji pouze hodnotyMakerZTextu při sestavení pětice po úspěchu všech validačních větví. Bez dalšího zaokrouhlení.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. [Návod](../../uzivatel/vyzivova-pole.md) rozlišuje nulový a neznámý údaj; [výživa a záznamy](../../technika/vyziva-a-zaznamy.md) propojují katalog se snímkem události.

<a id="symbol-f754a34451b652a3"></a>
### `textMakra`

**ID:** `SYMBOL-f754a34451b652a3` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_fields.dart:69`

```dart
String textMakra(double? v)
```

Připraví uloženou výživovou hodnotu pro editovatelné textové pole.

**Vstupy, výsledek, účinky a meze:** Nullable double vrací jako prázdný řetězec nebo toString bez koncového .0. Nepoužívá lokalizovanou čárku ani výstupní zaokrouhlení. Velmi malé číslo může vypsat exponent (např. 1e-7), který vstupní parser odmítá; viz nález v kontextové kapitole. Volají konstruktor a naplnit kontrolérů, bez změny uložených dat.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. [Návod](../../uzivatel/vyzivova-pole.md) rozlišuje nulový a neznámý údaj; [výživa a záznamy](../../technika/vyziva-a-zaznamy.md) propojují katalog se snímkem události.

<a id="symbol-9f81f2aad1a939d9"></a>
### `MakraKontrolery`

**ID:** `SYMBOL-9f81f2aad1a939d9` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_fields.dart:76`

```dart
class MakraKontrolery
```

Vlastní pět textových kontrolérů sdíleného výživového formuláře.

**Vstupy, výsledek, účinky a meze:** Uchovává text kcal, bílkovin, tuků, vlákniny a hmotnosti porce. Volitelně se naplní z MealsTableData; hodnoty validuje až getter, ne každá změna textu. Vlastník v katalogu/detailu musí zavolat dispose. Tato třída nic neukládá do databáze.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. [Návod](../../uzivatel/vyzivova-pole.md) rozlišuje nulový a neznámý údaj; [výživa a záznamy](../../technika/vyziva-a-zaznamy.md) propojují katalog se snímkem události.

<a id="symbol-4717fe932ac541ba"></a>
### `MakraKontrolery.new`

**ID:** `SYMBOL-4717fe932ac541ba` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_fields.dart:78`

```dart
MakraKontrolery([MealsTableData? m])
      : kcal = TextEditingController(text: textMakra(m?.kcal)),
        bilkoviny = TextEditingController(text: textMakra(m?.proteinG)),
        tuky = TextEditingController(text: textMakra(m?.fatG)),
        vlaknina = TextEditingController(text: textMakra(m?.fiberG)),
        gramyPorce = TextEditingController(text: textMakra(m?.portionGrams))
```

Založí pět kontrolérů z existující položky katalogu nebo jako prázdná pole.

**Vstupy, výsledek, účinky a meze:** Volitelný MealsTableData se mapuje kcal/proteinG/fatG/fiberG/portionGrams přes textMakra. Hodnoty se jen zobrazí, bez validace nebo zaokrouhlení pro souhrn. Vznikají TextEditingController, které později uvolní dispose.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. [Návod](../../uzivatel/vyzivova-pole.md) rozlišuje nulový a neznámý údaj; [výživa a záznamy](../../technika/vyziva-a-zaznamy.md) propojují katalog se snímkem události.

<a id="symbol-c1ce3923cacd2694"></a>
### `MakraKontrolery.naplnit`

**ID:** `SYMBOL-c1ce3923cacd2694` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_fields.dart:91`

```dart
void naplnit(MealsTableData m)
```

Nahradí všech pět aktuálních textů hodnotami znovu načteného jídla.

**Vstupy, výsledek, účinky a meze:** MealsTableData se mapuje stejně jako v konstruktoru přes textMakra; null vyprázdní pole. Přepisuje i rozepsaný text. Používá detail po načtení/uložení; souběh a vhodný okamžik přepsání hlídá jeho vlastník, nikoli tento helper.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. [Návod](../../uzivatel/vyzivova-pole.md) rozlišuje nulový a neznámý údaj; [výživa a záznamy](../../technika/vyziva-a-zaznamy.md) propojují katalog se snímkem události.

<a id="symbol-d007ef59e7b3e0db"></a>
### `MakraKontrolery.hodnoty`

**ID:** `SYMBOL-d007ef59e7b3e0db` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_fields.dart:100`

```dart
HodnotyMaker? get hodnoty
```

Vrátí validovanou pětici aktuálně rozepsaných výživových údajů.

**Vstupy, výsledek, účinky a meze:** Předává text každého kontroléru do hodnotyMakerZTextu. Celé null značí chybu nejméně jednoho pole; záznam s pěti null je platný prázdný formulář. Čtení neukládá a nezmění text. Používají podmínky uložení a sestavení změny katalogu.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. [Návod](../../uzivatel/vyzivova-pole.md) rozlišuje nulový a neznámý údaj; [výživa a záznamy](../../technika/vyziva-a-zaznamy.md) propojují katalog se snímkem události.

<a id="symbol-142ea4ca0cb8d680"></a>
### `MakraKontrolery.dispose`

**ID:** `SYMBOL-142ea4ca0cb8d680` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_fields.dart:108`

```dart
void dispose()
```

Uvolní všech pět textových kontrolérů po zániku formuláře.

**Vstupy, výsledek, účinky a meze:** Volá dispose na každém kontroléru; vlastník má zajistit správný životní cyklus. Neukládá rozepsaná data ani je nepřenáší jiné stránce.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. [Návod](../../uzivatel/vyzivova-pole.md) rozlišuje nulový a neznámý údaj; [výživa a záznamy](../../technika/vyziva-a-zaznamy.md) propojují katalog se snímkem události.

<a id="symbol-fb4627781b2fcf6f"></a>
### `MakraFormular`

**ID:** `SYMBOL-fb4627781b2fcf6f` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_fields.dart:117`

```dart
class MakraFormular
```

Vykresluje společnou nepovinnou sekci výživy v dialogu katalogu a detailu jídla.

**Vstupy, výsledek, účinky a meze:** StatelessWidget nevlastní hodnoty: přebírá MakraKontrolery a callback rodiče. Zobrazuje chyby pro aktuální text při build; ukládání a obnovení obrazovky jsou odpovědnost volajícího. Obsahuje energii, bílkoviny, tuky, vlákninu a hmotnost; sacharidy má rodič v samostatném poli.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. [Návod](../../uzivatel/vyzivova-pole.md) rozlišuje nulový a neznámý údaj; [výživa a záznamy](../../technika/vyziva-a-zaznamy.md) propojují katalog se snímkem události.

<a id="symbol-4a427ac290386412"></a>
### `MakraFormular.new`

**ID:** `SYMBOL-4a427ac290386412` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_fields.dart:119`

```dart
const MakraFormular({
    super.key,
    required this.kontrolery,
    required this.onChanged,
  })
```

Připojí sdílený formulář k pěti kontrolérům a reakci rodiče na změnu.

**Vstupy, výsledek, účinky a meze:** Povinné kontrolery a onChanged, volitelný widget key. Konstruktor sám nic nevaliduje, neukládá a kontroléry neuvolňuje.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. [Návod](../../uzivatel/vyzivova-pole.md) rozlišuje nulový a neznámý údaj; [výživa a záznamy](../../technika/vyziva-a-zaznamy.md) propojují katalog se snímkem události.

<a id="symbol-6767c7eb4bec6338"></a>
### `MakraFormular._chyba`

**ID:** `SYMBOL-6767c7eb4bec6338` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_fields.dart:128`

```dart
String? _chyba(
    AppLocalizations l10n,
    String text, {
    required double max,
    bool nula = true,
  })
```

Vytvoří text chyby jednoho výživového pole.

**Vstupy, výsledek, účinky a meze:** Volá kodChybyMakra s textem, max a nula. cislo se mění na hlášku neplatného čísla, max na lokalizovaný t2cNutritionMaxError s formátovaným stropem cisloVyzivy; jiný/null kód vrací null. Pořadí dává neplatnému zápisu přednost před stropem. Volá build; izolovaně provedeno s původními českými texty. Hlášku neplatného čísla bere od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z getteru `neplatneCisloHlaska`, tedy z ARB `invalidPositiveNumber` v jazyce aplikace (česky beze změny „Zadejte kladné číslo, např. 0,5“); APK 1.46.2+62 (nainstalované 17. 11. 2026) vrací pevnou českou konstantu `kNeplatneCisloHlaska`.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. [Návod](../../uzivatel/vyzivova-pole.md) rozlišuje nulový a neznámý údaj; [výživa a záznamy](../../technika/vyziva-a-zaznamy.md) propojují katalog se snímkem události.

<a id="symbol-4daae9fb6e3b5129"></a>
### `MakraFormular._pole`

**ID:** `SYMBOL-4daae9fb6e3b5129` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_fields.dart:144`

```dart
Widget _pole(
    TextEditingController c,
    String label,
    String? chyba,
    Key key,
  )
```

Sestaví jedno číselné pole s popiskem a již odvozenou chybou.

**Vstupy, výsledek, účinky a meze:** Přijímá kontrolér, lokalizovaný label, nullable text chyby a Key. TextField používá desetinnou klávesnici, obrys a hustší rozložení. Klávesnice neomezuje samotný parser; změna volá rodičovský onChanged. Pole samo neukládá ani nevypočítává chybu. Vizuální sestavení kontrolováno čtením zdroje, bez renderu.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. [Návod](../../uzivatel/vyzivova-pole.md) rozlišuje nulový a neznámý údaj; [výživa a záznamy](../../technika/vyziva-a-zaznamy.md) propojují katalog se snímkem události.

<a id="symbol-cc81473a17fdfff0"></a>
### `MakraFormular._pole.@onChanged:1`

**ID:** `SYMBOL-cc81473a17fdfff0` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_fields.dart:154`

```dart
(_)
```

Oznámí rodiči, že uživatel upravil některý výživový text.

**Vstupy, výsledek, účinky a meze:** Argument nového textu ignoruje, protože aktuální hodnota je v kontroléru; volá onChanged bez argumentů. Rodič zajistí dirty flag a nové vykreslení chyb. Callback nezapisuje databázi.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. [Návod](../../uzivatel/vyzivova-pole.md) rozlišuje nulový a neznámý údaj; [výživa a záznamy](../../technika/vyziva-a-zaznamy.md) propojují katalog se snímkem události.

<a id="symbol-83187f5f918a35e5"></a>
### `MakraFormular.build`

**ID:** `SYMBOL-83187f5f918a35e5` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_fields.dart:164`

```dart
Widget build(BuildContext context)
```

Sestaví popisek sekce, vysvětlení prázdných údajů a všech pět polí se správnými mezemi.

**Vstupy, výsledek, účinky a meze:** Čte lokalizaci a sdílené kontroléry. Dva řádky po dvou stejně širokých polích obsahují kcal/bílkoviny a tuky/vlákninu, hmotnost je přes celou šířku. Předá stropy 5000/2000/5000 a pouze u hmotnosti zakáže nulu. Pevné klíče t2c usnadňují identifikaci UI. Neprovádí přepočet na 100 g, uložení ani klinické hodnocení. Bez skutečného Flutter renderu.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. [Návod](../../uzivatel/vyzivova-pole.md) rozlišuje nulový a neznámý údaj; [výživa a záznamy](../../technika/vyziva-a-zaznamy.md) propojují katalog se snímkem události.

<a id="symbol-7cbf3214fd04ab6a"></a>
### `kratkyTextVyzivy`

**ID:** `SYMBOL-7cbf3214fd04ab6a` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_fields.dart:239`

```dart
String? kratkyTextVyzivy(
  AppLocalizations l10n,
  NutritionValues v, {
  bool sacharidy = false,
})
```

Sestaví stručný řádek pouze ze známých výživových hodnot.

**Vstupy, výsledek, účinky a meze:** AppLocalizations a NutritionValues poskytují texty a čísla. Pořadí je energie, volitelně sacharidy při sacharidy=true, bílkoviny, tuky, vláknina; každé nenull číslo formátuje cisloVyzivy a spojí znakem ·. Známá nula se vypíše; při žádné vybrané hodnotě vrátí null. Hmotnost porce nevypisuje. Používá zobrazení snímku události; nevytváří snímek a znovu nevaliduje přímo zkonstruovaný model.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. [Návod](../../uzivatel/vyzivova-pole.md) rozlišuje nulový a neznámý údaj; [výživa a záznamy](../../technika/vyziva-a-zaznamy.md) propojují katalog se snímkem události.

<a id="symbol-ddb2a1a4fb62d14d"></a>
### `ZImportuZnacka`

**ID:** `SYMBOL-ddb2a1a4fb62d14d` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_fields.dart:258`

```dart
class ZImportuZnacka
```

Označuje původ katalogové položky krátkou značkou z importu.

**Vstupy, výsledek, účinky a meze:** Samotný widget zdroj jídla nekontroluje; podmínku source == import hlídají katalog a detail. Odpovídá původu, ne výživové úplnosti či ověření. Nevytváří import a nemění záznam.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. [Návod](../../uzivatel/vyzivova-pole.md) rozlišuje nulový a neznámý údaj; [výživa a záznamy](../../technika/vyziva-a-zaznamy.md) propojují katalog se snímkem události.

<a id="symbol-4a698c760cb087a5"></a>
### `ZImportuZnacka.new`

**ID:** `SYMBOL-4a698c760cb087a5` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_fields.dart:260`

```dart
const ZImportuZnacka({super.key})
```

Vytvoří bezstavovou značku původu s volitelným klíčem.

**Vstupy, výsledek, účinky a meze:** Nemá datové argumenty ani účinky; o zařazení rozhoduje rodič.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. [Návod](../../uzivatel/vyzivova-pole.md) rozlišuje nulový a neznámý údaj; [výživa a záznamy](../../technika/vyziva-a-zaznamy.md) propojují katalog se snímkem události.

<a id="symbol-b6858c99d90c34b8"></a>
### `ZImportuZnacka.build`

**ID:** `SYMBOL-b6858c99d90c34b8` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_fields.dart:262`

```dart
Widget build(BuildContext context)
```

Vykreslí lokalizovaný text značky importu v zaobleném obrysu.

**Vstupy, výsledek, účinky a meze:** Čte AppLocalizations.t2cFromImportBadge a designové tokeny border2/text2, padding 6/1 a klíč t2c_znacka_z_importu. Bez interaktivní akce; vzhled posouzen ze zdroje.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. [Návod](../../uzivatel/vyzivova-pole.md) rozlišuje nulový a neznámý údaj; [výživa a záznamy](../../technika/vyziva-a-zaznamy.md) propojují katalog se snímkem události.

<a id="symbol-2847b5d9ea35a976"></a>
### `ZAiZnacka`

**ID:** `SYMBOL-2847b5d9ea35a976` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_fields.dart:280`

```dart
class ZAiZnacka
```

Označuje dosud nepotvrzený původ výživových hodnot z asistenta.

**Vstupy, výsledek, účinky a meze:** Katalog a detail ji podmíněně vkládají podle jeZdrojAi(source). Třída podmínku ani potvrzení neprovádí; není dokladem správnosti návrhu. V těchto dvou dohledaných volajících se nevkládá do výběru jídla kalkulačky.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. [Návod](../../uzivatel/vyzivova-pole.md) rozlišuje nulový a neznámý údaj; [výživa a záznamy](../../technika/vyziva-a-zaznamy.md) propojují katalog se snímkem události.

<a id="symbol-2a75b6df170df558"></a>
### `ZAiZnacka.new`

**ID:** `SYMBOL-2a75b6df170df558` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_fields.dart:286`

```dart
const ZAiZnacka({super.key})
```

Vytvoří bezstavovou značku AI původu s volitelným klíčem.

**Vstupy, výsledek, účinky a meze:** Žádný přístup ke službě asistenta ani změna source; rodič rozhoduje o zobrazení.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. [Návod](../../uzivatel/vyzivova-pole.md) rozlišuje nulový a neznámý údaj; [výživa a záznamy](../../technika/vyziva-a-zaznamy.md) propojují katalog se snímkem události.

<a id="symbol-c2fcec84dc3ce823"></a>
### `ZAiZnacka.build`

**ID:** `SYMBOL-c2fcec84dc3ce823` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_fields.dart:288`

```dart
Widget build(BuildContext context)
```

Zobrazí krátký lokalizovaný AI popisek a delší vysvětlení v nápovědě.

**Vstupy, výsledek, účinky a meze:** Tooltip používá u5AiBadgeLong, text u5AiBadge; obrys a písmo barvu `gb.warn`, obrys s alpha 0.7, klíč u5_znacka_ai. Kliknutí nepotvrzuje hodnoty. Render, přístupnost nápovědy a jiné jazyky čekají na UI průchod.

**Souvislosti:** [Čísla a výživový formulář](../../technika/cisla-a-vyzivovy-formular.md) vysvětlují cestu text → validace → předání rodiči. [Návod](../../uzivatel/vyzivova-pole.md) rozlišuje nulový a neznámý údaj; [výživa a záznamy](../../technika/vyziva-a-zaznamy.md) propojují katalog se snímkem události.

