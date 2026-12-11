# Reference karty veřejné potraviny

[Reference](../README.md) · [Technika](../../technika/karta-potraviny.md) · [Návod](../../uzivatel/karta-potraviny.md)

Všech 37 symbolů celého souboru. 62 kontrol původních helperů a řídicích metod s explicitními RAM náhradami; úplný Flutter render pouze staticky.

**Vzhled podle stavu aplikace:** Ve vydaném APK 1.44.0+58 (nainstalováno 6. 11. 2026) už existuje volba Tmavý / Světlý / Podle systému, ale karta potraviny používá barvy zadané přímo v kódu, stejné v obou režimech. V repozitáři, v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 a v novějších, včetně APK 1.46.2+62 nainstalovaného 17. 11. 2026, bere karta barvy z tématu (commity `481c51fa1`). Štítek důvěry, makroživiny a tlačítko zápisu mají tokeny `SemanticColors` se stejnou hodnotou jako dřív. Šedé doplňkové texty (dřív `Colors.grey.shade500` / `shade600`) berou `gb.text3`, takže se jejich odstín mírně mění i v tmavém režimu. Výpočet dávky, vstupy, zaokrouhlení, jednotky, výchozí hodnoty ani texty hodnot se tím nemění; jde jen o vzhled. Repozitář hlídá test [`mobile/test/core/theme/p5c_nula_barev_natvrdo_2026_11_10_test.dart`](../testy/mobil-barvy-z-tematu-rucni-glykemie-metadata-darovani-skener-texty-a-id-aplikace.md#symbol-cea14343a4a14d47) (v `lib/` mimo téma žádné barvy natvrdo kromě zdůvodněných výjimek); tato dokumentace ho nespouštěla a vzhled na telefonu neověřovala.

## Modul `mobile/lib/presentation/widgets/nutrition_card.dart`

<a id="symbol-13fda66116539d7a"></a>
### `sacharidyVcetneVlakniny`

**ID:** `SYMBOL-13fda66116539d7a` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:21`

```dart
bool sacharidyVcetneVlakniny(PublicFood food)
```

Rozhodne o upozornění na sacharidy včetně vlákniny.

**Vstupy, výsledek, účinky a meze:** Výslovné bool má přednost; při null je záloha přesně source == usda. False u jiného zdroje znamená nezobrazit tuto výstrahu, nikoli prokázané nulové zahrnutí vlákniny. Hodnoty se neodečítají.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-7a783f8326b04702"></a>
### `vyzivaPotravinyNaPorci`

**ID:** `SYMBOL-7a783f8326b04702` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:32`

```dart
NutritionValues vyzivaPotravinyNaPorci(PublicFood food, double gramy)
```

Přepočte a očistí pět živin veřejné potraviny na zadané gramy.

**Vstupy, výsledek, účinky a meze:** Původní macrosForPortion a platneCislo pro každou živinu. Null zůstává neznámé, neplatné hodnoty se stanou null. Nezaokrouhluje na tři místa a neodečítá vlákninu od sacharidů.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-e91621ae938df4b0"></a>
### `zdrojPolozkyZDb`

**ID:** `SYMBOL-e91621ae938df4b0` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:50`

```dart
String zdrojPolozkyZDb(PublicFood food)
```

Určí původ nové vlastní katalogové položky.

**Vstupy, výsledek, účinky a meze:** Neprázdný barcode po trimu → barcode, jinak food_db. Neuchovává v tomto poli původní usda/bls/off; jde o způsob vložení, ne poskytovatele výživy.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-c5b5de20198b486c"></a>
### `jePrumernaHodnotaPotraviny`

**ID:** `SYMBOL-c5b5de20198b486c` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:55`

```dart
bool jePrumernaHodnotaPotraviny(PublicFood food)
```

Rozhodne o upozornění na tabulkový průměr.

**Vstupy, výsledek, účinky a meze:** True pouze pro přesný kód bls. Jde o zobrazení vysvětlení, ne změnu výživových hodnot.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-eea7de129cca8ad7"></a>
### `popisZdrojePotraviny`

**ID:** `SYMBOL-eea7de129cca8ad7` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:60`

```dart
String popisZdrojePotraviny(String source, AppLocalizations l10n)
```

Převede kód poskytovatele na čitelný název.

**Vstupy, výsledek, účinky a meze:** OFF a USDA mají pevné názvy, BLS a restaurant lokalizované, manual GlucoBite DB. Neznámý kód vrátí beze změny.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-1c21f619d75357df"></a>
### `ikonaZdrojePotraviny`

**ID:** `SYMBOL-1c21f619d75357df` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:72`

```dart
String ikonaZdrojePotraviny(String source)
```

Přiřadí zdroji textovou ikonu.

**Vstupy, výsledek, účinky a meze:** OFF balíček, USDA instituce, BLS zelená kniha, restaurant hamburger, manual česká vlajka; jinak graf. Nemění důvěru ani výběr dat.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-f8bb6cbb19b08693"></a>
### `popisDuveryPotraviny`

**ID:** `SYMBOL-f8bb6cbb19b08693` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:82`

```dart
String popisDuveryPotraviny(
  String source,
  String confidence,
  AppLocalizations l10n,
)
```

Vysvětlí kategorii důvěry s výjimkou BLS.

**Vstupy, výsledek, účinky a meze:** BLS A znamená Tabulkové, B Průměr (recept). Ostatní zdroje A Ověřeno, B Etiketové, C Komunitní, ostatní Odhad. Návrat jsou lokalizované popisky, nikoli nezávislé ověření pravdivosti potraviny.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-d2a181e60a6a1d0e"></a>
### `NutritionCardResult`

**ID:** `SYMBOL-d2a181e60a6a1d0e` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:105`

```dart
class NutritionCardResult
```

Předá volajícímu, zda vznikl záznam jídla nebo pouze předloha.

**Vstupy, výsledek, účinky a meze:** Recorded, jméno, gramy, přepočtené sacharidy, čas, volitelné místní UUID a příznak vlákniny. Neprovádí zápis ani nabídku dávky. U recorded=false čas neznamená skutečnou konzumaci.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-84192e393f3a7e17"></a>
### `NutritionCardResult.new`

**ID:** `SYMBOL-84192e393f3a7e17` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:114`

```dart
const NutritionCardResult({
    required this.recorded,
    required this.mealName,
    required this.portionG,
    required this.carbsGrams,
    required this.eventTime,
    this.mealEventLocalUuid,
    this.carbsIncludeFiber = false,
  })
```

Přijme výsledek karty bez další validace.

**Vstupy, výsledek, účinky a meze:** Povinný druh výsledku, jméno, porce, nullable sacharidy a čas; UUID volitelné, příznak vlákniny default false. Konstruktor nezajišťuje konzistenci hodnot.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-7e1e66218b738ebf"></a>
### `NutritionCard`

**ID:** `SYMBOL-7e1e66218b738ebf` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:149`

```dart
class NutritionCard
```

Zobrazí veřejnou potravinu, gramáž, původ a dvě možnosti uložení.

**Vstupy, výsledek, účinky a meze:** Povinné PublicFood, volitelné datum místní cache a serverNenasel. Karta sama nenabízí dávku; vrací strukturovaný výsledek do živého rodiče.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-b4bf3921c7f8c3ec"></a>
### `NutritionCard.new`

**ID:** `SYMBOL-b4bf3921c7f8c3ec` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:163`

```dart
const NutritionCard({
    super.key,
    required this.food,
    this.ulozenoDne,
    this.serverNenasel = false,
  })
```

Vytvoří vstup karty.

**Vstupy, výsledek, účinky a meze:** Food povinné, datum cache null a serverNenasel false jako default. Null datum skrývá oznámení cache i při serverNenasel=true.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-8b6dbb4dfb8364f7"></a>
### `NutritionCard.show`

**ID:** `SYMBOL-8b6dbb4dfb8364f7` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:170`

```dart
static Future<NutritionCardResult?> show(
    BuildContext context,
    PublicFood food, {
    DateTime? ulozenoDne,
    bool serverNenasel = false,
  })
```

Otevře posuvný spodní panel a vrátí jeho výsledek.

**Vstupy, výsledek, účinky a meze:** Scroll controlled, horní zaoblení 20, builder předá všechny vstupy. Neurčuje vlastní zámek zavření, drag ani isDismissible; místní Flutter má obojí default true. Skutečná navigace nebyla v nosiči vykonána.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="ui-b1ffea570c7811e5"></a>

**Místo otevření (spodní panel)** `UI-b1ffea570c7811e5` · `showModalBottomSheet` · `mobile/lib/presentation/widgets/nutrition_card.dart:178`: otevře posuvný spodní panel karty potraviny (z hledání potravin nebo skeneru čárového kódu). Panel vrátí výsledek s příznakem, zda se zapsalo jídlo, nebo jen řádek katalogu; zavření panelu vrátí `null` a volající nic nezapíše.

<a id="symbol-9f6ac4b95f4fb34d"></a>
### `NutritionCard.show.@builder:1`

**ID:** `SYMBOL-9f6ac4b95f4fb34d` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:184`

```dart
(_)
```

Předá argumenty modalního volání widgetu.

**Vstupy, výsledek, účinky a meze:** Zachytí food, ulozenoDne a serverNenasel beze změny. Kontext builderu jinak nepotřebuje.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-9a052e6db0387285"></a>
### `NutritionCard.datum`

**ID:** `SYMBOL-9a052e6db0387285` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:192`

```dart
static String datum(DateTime t)
```

Vytvoří datum záznamu cache v místním čase.

**Vstupy, výsledek, účinky a meze:** Nejprve toLocal, poté d. M. yyyy. Pevný formát nezávisí na jazyku lokalizací.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-826091a2592241d9"></a>
### `NutritionCard.textUlozeno`

**ID:** `SYMBOL-826091a2592241d9` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:198`

```dart
static String textUlozeno(
    DateTime ulozenoDne,
    AppLocalizations l10n, {
    bool serverNenasel = false,
  })
```

Rozliší neověřenou uloženou hodnotu od výrobku nyní nenalezeného serverem.

**Vstupy, výsledek, účinky a meze:** Použije datum a příslušnou lokalizovanou větu. Neprovádí žádné nové ověření na serveru.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-39d138889723eb64"></a>
### `NutritionCard.createState`

**ID:** `SYMBOL-39d138889723eb64` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:210`

```dart
State<NutritionCard> createState()
```

Vytvoří stavový řadič karty.

**Vstupy, výsledek, účinky a meze:** Nový _NutritionCardState má vlastní množství, textový kontrolér, chybu porce a příznak ukládání.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-34a08e2cb0e14ffd"></a>
### `_NutritionCardState`

**ID:** `SYMBOL-34a08e2cb0e14ffd` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:214`

```dart
class _NutritionCardState
```

Řídí gramáž a ukládání potravinové karty.

**Vstupy, výsledek, účinky a meze:** Drží živou _portion a _saving. Ukládací metody zachytí živiny před await, ale později znovu čtou množství a účet. Nemá generační ochranu účtu, nezávislý zámek souběhu ani přerušení po dispose. Sacharidy, bílkoviny, tuky a vlákninu zobrazuje přes `mmolUi` a sacharidy na 100 g přes `desetinnaCarkaVTextuUi` podle jazyka aplikace; stejně formátuje i počet gramů v textu tlačítka zápisu. Uložené hodnoty se tím nemění.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-a6f4bb41b4ccc531"></a>
### `_NutritionCardState.initState`

**ID:** `SYMBOL-a6f4bb41b4ccc531` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:224`

```dart
void initState()
```

Nastaví počáteční porci a text formuláře.

**Vstupy, výsledek, účinky a meze:** Použije servingSizeG nebo 100. Text zaokrouhlí na celé číslo, výpočet ponechá původní double. Validuje text. Např. 12,5 g se zobrazí jako 13, výpočet zůstane 12,5; 0,1 g zobrazí 0 a začne chybou.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-e72b1775e959ec83"></a>
### `_NutritionCardState.dispose`

**ID:** `SYMBOL-e72b1775e959ec83` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:232`

```dart
void dispose()
```

Uvolní textový kontrolér.

**Vstupy, výsledek, účinky a meze:** Volá dispose a rodičovské dispose. Nezruší již zahájené databázové ani synchronizační operace.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-da9c95ed7e489f3e"></a>
### `_NutritionCardState._macros`

**ID:** `SYMBOL-da9c95ed7e489f3e` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:238`

```dart
Map<String, double?> get _macros
```

Vrací živý přepočet maker podle aktuální gramáže.

**Vstupy, výsledek, účinky a meze:** Volá PublicFood.macrosForPortion(_portion). Bez vlastní sanitace či zaokrouhlení; validace snímku je samostatný krok.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-55260785341f9472"></a>
### `_NutritionCardState._confColor`

**ID:** `SYMBOL-55260785341f9472` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:240`

```dart
Color _confColor(String c)
```

Zvolí barvu štítku důvěry.

**Vstupy, výsledek, účinky a meze:** A zelená, B modrá, C šedá, ostatní oranžová; kód zdroje nezkoumá. BLS mění text štítku jiným helperem, ne tuto barvu.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-a7508ed5e6202434"></a>
### `_NutritionCardState._recordMeal`

**ID:** `SYMBOL-a7508ed5e6202434` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:247`

```dart
Future<void> _recordMeal(BuildContext context)
```

Vloží předlohu, zapíše konzumaci s frontou a vrátí recorded=true.

**Vstupy, výsledek, účinky a meze:** Nejprve mimo transakci insertMeal; pak transakce insertEvent a enqueue create stejného UUID. Zachytí sacharidy, výživu, čas a vlákninu před prvním await, ale porci a AccountScope čte později živě. Po úspěchu označí příznak vlákniny a spustí sync bez čekání. Chyby zobrazí jen v živém kontextu; finally odemkne živý State. Není to zápis injekce.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-c0cfb1dca9098466"></a>
### `_NutritionCardState._recordMeal.@setState:1`

**ID:** `SYMBOL-c0cfb1dca9098466` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:257`

```dart
()
```

Označí začátek záznamu jídla.

**Vstupy, výsledek, účinky a meze:** Nastaví _saving=true, což při dalším renderu zakáže obě tlačítka. Samotná metoda předtím _saving neověřuje.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-c37fe894258060e5"></a>
### `_NutritionCardState._recordMeal.@transaction:1`

**ID:** `SYMBOL-c37fe894258060e5` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:293`

```dart
()
```

Sdruží vytvoření události a její zařazení do fronty.

**Vstupy, výsledek, účinky a meze:** Čte aktuální účet, vytvoří událost s předchozím mealId a UUID, pak enqueue meal_event/create. Katalogový insert předcházel transakci. Skutečný Drift rollback byl posouzen ze struktury, nikoli vykonán v RAM nosiči.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-5e3dc376eaf539db"></a>
### `_NutritionCardState._recordMeal.@then:1`

**ID:** `SYMBOL-5e3dc376eaf539db` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:322`

```dart
(_)
```

Ignoruje úspěšný výsledek spuštěné synchronizace.

**Vstupy, výsledek, účinky a meze:** Prázdný callback nic neověřuje a nečeká se na něj před zavřením karty. Úspěšný místní záznam není potvrzení přenosu na server.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-bb97fd3fe24d825b"></a>
### `_NutritionCardState._recordMeal.@onError:1`

**ID:** `SYMBOL-bb97fd3fe24d825b` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:323`

```dart
(e)
```

Zapíše asynchronní chybu synchronizace do debug výstupu.

**Vstupy, výsledek, účinky a meze:** Nevrátí zápis, nezobrazí další toast a nezmění už vrácený výsledek. Chybějící registrace služby před vznikem Future naopak spadne do vnějšího catch.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-7f79e2f7b61c1d43"></a>
### `_NutritionCardState._recordMeal.@setState:2`

**ID:** `SYMBOL-7f79e2f7b61c1d43` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:348`

```dart
()
```

Ukončí indikaci záznamu, pokud State ještě žije.

**Vstupy, výsledek, účinky a meze:** Nastaví _saving=false. Při dvou přímých souběžných metodách může první dokončení odemknout UI ještě během druhé.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-8c38239d5cd030f0"></a>
### `_NutritionCardState._addToCatalog`

**ID:** `SYMBOL-8c38239d5cd030f0` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:352`

```dart
Future<void> _addToCatalog()
```

Vloží pouze vlastní předlohu bez konzumace.

**Vstupy, výsledek, účinky a meze:** Vloží přepočtené živiny do katalogu, v živém State ukáže potvrzení a vrátí recorded=false s nulovým UUID. Tato metoda nevytváří event, frontu ani okamžitý sync. Porce výsledku je živá, sacharidy byly zachyceny před await a čas výsledku vzniká až po zápisu.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-47817e8b0b67cfe4"></a>
### `_NutritionCardState._addToCatalog.@setState:1`

**ID:** `SYMBOL-47817e8b0b67cfe4` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:354`

```dart
()
```

Označí začátek ukládání předlohy.

**Vstupy, výsledek, účinky a meze:** _saving=true pro obě tlačítka. Není to samostatný zámek opakovaného vyvolání metody.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-a4bf1621ed2b9bae"></a>
### `_NutritionCardState._addToCatalog.@setState:2`

**ID:** `SYMBOL-a4bf1621ed2b9bae` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:399`

```dart
()
```

Ukončí indikaci ukládání předlohy.

**Vstupy, výsledek, účinky a meze:** Pouze pokud mounted. Nevymaže chybu porce a nevynutí synchronizaci.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-43c5f43866d1ef13"></a>
### `_NutritionCardState.build`

**ID:** `SYMBOL-43c5f43866d1ef13` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:403`

```dart
Widget build(BuildContext context)
```

Sestaví hlavičku, vysvětlení původu, gramáž, živiny a akce.

**Vstupy, výsledek, účinky a meze:** Zdroj a EAN, důvěra, datum cache, nezávislé výstrahy vlákniny a BLS; editovatelná gramáž g a chyby, čtyři makra plus známá vláknina, dvě tlačítka a upozornění na etiketu. Makra používají původní hodnoty, známá nula je viditelná, neznámé ?; vláknina s null se skryje. Tlačítka jsou zakázána při saving/chybě, pole porce zůstává editovatelné. SingleChildScrollView zohlední klávesnici. Celý render jen staticky.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-0eafa3528f6a7377"></a>
### `_NutritionCardState.build.@onChanged:1`

**ID:** `SYMBOL-0eafa3528f6a7377` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:536`

```dart
(v)
```

Přečte upravenou gramáž čárkou nebo tečkou.

**Vstupy, výsledek, účinky a meze:** Parser požaduje kladné konečné číslo. Chybu vždy aktualizuje; _portion změní pouze při platném výsledku. Text invalidního pole tedy nevymaže předchozí číselnou hodnotu.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-8b92114d00616d1d"></a>
### `_NutritionCardState.build.@onChanged:1.@setState:1`

**ID:** `SYMBOL-8b92114d00616d1d` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:540`

```dart
()
```

Uloží výsledek validace porce a případně číslo.

**Vstupy, výsledek, účinky a meze:** Při neplatném textu zůstává staré množství, ale nové UI zakáže obě akce. Žádná podmínka _saving v tomto callbacku nebrání změně během čekání na zápis.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-133c421287d5e8fd"></a>
### `_NutritionCardState.build.@callback:1`

**ID:** `SYMBOL-133c421287d5e8fd` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:610`

```dart
()
```

Spustí zaznamenání ze zpřístupněného hlavního tlačítka.

**Vstupy, výsledek, účinky a meze:** Předá kontext metody build do _recordMeal. Stav tlačítka kontroluje rodičovská podmínka; callback nevytváří vlastní snímek ani ochranu.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-fb58947fbbd6b39f"></a>
### `_MacroChip`

**ID:** `SYMBOL-fb58947fbbd6b39f` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:646`

```dart
class _MacroChip
```

Zobrazí jednu dvojici názvu a výživové hodnoty.

**Vstupy, výsledek, účinky a meze:** Ikona, label, hotový value, barva a volitelný subtitle. Sám nepočítá výživu a neposuzuje její úplnost.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-b2e0c9199b65963e"></a>
### `_MacroChip.new`

**ID:** `SYMBOL-b2e0c9199b65963e` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:653`

```dart
const _MacroChip(this.icon, this.label, this.value, this.color, this.subtitle)
```

Přijme hotové údaje výživové dlaždice.

**Vstupy, výsledek, účinky a meze:** Pět pozičních argumentů včetně nullable podtitulku; texty se nevalidují a nelokalizují uvnitř widgetu.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-01da6eb48bce62b9"></a>
### `_MacroChip.build`

**ID:** `SYMBOL-01da6eb48bce62b9` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_card.dart:655`

```dart
Widget build(BuildContext context)
```

Vykreslí roztaženou dlaždici makra.

**Vstupy, výsledek, účinky a meze:** Expanded kontejner s barevným průhledným pozadím a okrajem, názvem, zvýrazněnou hodnotou a podtitulkem pouze při nenull. Přetečení, kontrast a velké písmo nebyly vykonány ve Flutteru.

**Souvislosti:** [Průchod](../../technika/karta-potraviny.md) spojuje [veřejný model](potraviny-klient.md), [výživové jádro](vyziva-jadro.md) a [návrat do rychlého přidání](rychle-pridani.md). [Návod](../../uzivatel/karta-potraviny.md) a [vydání](../../zmeny/vydani.md).

