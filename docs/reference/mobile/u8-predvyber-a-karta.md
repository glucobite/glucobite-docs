# U8: předvýběr jídla, cesty a označení karty

**F9 přezkum 25. října 2026:** aktuální rozsahy/aliasy a tematické změny jsou zdrojově aktualizované. Dřívější uvedené runtime výsledky zůstávají historické u svých původních snímků; nebyly zopakovány ani rozšířeny na současnou F9 větev. [Mobilní darování](../../technika/darovani-dat-mobil.md).

[Reference](../README.md) · [Technický výklad](../../technika/u8-predvyber-a-karta.md)

14 současných karet vybraných změn a dvou tras,25 izolovaných kontrol s RAM widgety a Cubity. Ostatní dříve zpracované uzly QuickAdd a karty zachovány po shodě předchozího SHA a runtime tokenů. Router U9 nebyl přepisován starými indexy.


**Platnost karty:** všech 157 identit současného MealInsightCard zachováno při přezkumu 23. října. Celý Dart AST se liší jen osmi změnami mezí zobrazení malých kroků a přidaným rámečkem2px. Nových 31 kontrol tvoří jedno porovnání a30 provedení původní rovnice/formatteru; úplný Flutter strom a kontrast nebyly nově vykresleny. [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-karta-male-kroky-20261023). Ostatní moduly na této stránce tím nejsou nově převzaté.

## Modul `mobile/lib/presentation/pages/quick_add/quick_add_page.dart`

<a id="symbol-ed0d51f282fab99b"></a>
### `QuickAddPage`

**ID:** `SYMBOL-ed0d51f282fab99b` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:107`

```dart
class QuickAddPage
```

Otevře běžné rychlé přidání, případně již s vybraným jídlem a časem.

**Vstupy, výsledek, účinky a meze:** StatelessWidget nově optional predvybraneJidlo/casJidla. Vytváří vlastní QuickAddCubit s aktivním userId a repository. Předvýběr je předání položky, nikoli zápis nebo opětovná serverová validace její aktuálnosti.

**Souvislosti:** [Předvýběr a karta](../../technika/u8-predvyber-a-karta.md), [Jídlo s AI](../../technika/jidlo-s-ai.md), [úplná karta návrhu](../../technika/karta-navrhu.md).

<a id="symbol-897decdecac21adc"></a>
### `QuickAddPage.new`

**ID:** `SYMBOL-897decdecac21adc` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:108`

```dart
const QuickAddPage({super.key, this.predvybraneJidlo, this.casJidla})
```

Převezme volitelný katalogový předvýběr a čas začátku jídla.

**Vstupy, výsledek, účinky a meze:** Const; oba defaultnull. CasJidla může být předán i bez jídla. Samotný konstruktor nevytvoří event ani nespustí návrh dávky.

**Souvislosti:** [Předvýběr a karta](../../technika/u8-predvyber-a-karta.md), [Jídlo s AI](../../technika/jidlo-s-ai.md), [úplná karta návrhu](../../technika/karta-navrhu.md).

<a id="symbol-54c67997948ecb09"></a>
### `QuickAddPage.build`

**ID:** `SYMBOL-54c67997948ecb09` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:118`

```dart
Widget build(BuildContext context)
```

Sestaví provider běžného formuláře s inicializací U8.

**Vstupy, výsledek, účinky a meze:** BlocProvider create sestaví Cubit, nejprve případně selectMeal, potom updateEventTime, child_QuickAddView. Vykonáno s RAM providerem a záznamovým Cubitem; reálné subscriptions řeší Cubit a skutečný Flutter render neproveden.

**Souvislosti:** [Předvýběr a karta](../../technika/u8-predvyber-a-karta.md), [Jídlo s AI](../../technika/jidlo-s-ai.md), [úplná karta návrhu](../../technika/karta-navrhu.md).

<a id="symbol-bee9cd25d1e7c826"></a>
### `QuickAddPage.build.@create:1`

**ID:** `SYMBOL-bee9cd25d1e7c826` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:121`

```dart
(_)
```

Vytvoří Cubit pro aktivní účet a nastaví předané jídlo i čas.

**Vstupy, výsledek, účinky a meze:** GetIt MealRepository/MealEventRepository/AccountScope.userId, pak selectMeal při nenull, updateEventTime při nenull. Přesné pořadí konstrukce→výběr→čas. Výběr sám nastavuje výchozí porci/jednotku v původním Cubitu; příslušná logika už má samostatný přezkum.

**Souvislosti:** [Předvýběr a karta](../../technika/u8-predvyber-a-karta.md), [Jídlo s AI](../../technika/jidlo-s-ai.md), [úplná karta návrhu](../../technika/karta-navrhu.md).

## Modul `mobile/lib/presentation/widgets/meal_insight_card.dart`

<a id="symbol-3b08bc24c1b63804"></a>

### Předání a ruční zápis

[Aktuální význam a návaznosti](rucni-zapis-davky.md#symbol-3b08bc24c1b63804).

<a id="symbol-a02f3bacc12257d1"></a>
### `MealInsightCard.new`

**ID:** `SYMBOL-a02f3bacc12257d1` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:146`

```dart
const MealInsightCard({
    super.key,
    required this.mealId,
    this.localMealId,
    required this.mealName,
    required this.portions,
    this.portionUnit = 'porce',
    required this.onConfirm,
    required this.onCancel,
    this.mealTime,
    this.mealEventLocalUuid,
    this.sacharidyVcetneVlakniny = false,
    this.sacharidyOdhadAi = false,
  })
```

Převezme prezentační identitu jídla a callbacky výsledku.

**Vstupy, výsledek, účinky a meze:** Const; requiredmealId/mealName/portions/onConfirm/onCancel, unitporce, localMealId/time/UUIDnull, vláknina/AIflagfalse. CarbsGrams se do widgetu neukládají, patří do vstupu Cubitu v show. Konstruktor nevaliduje data ani nezapisuje.

**Souvislosti:** [Předvýběr a karta](../../technika/u8-predvyber-a-karta.md), [Jídlo s AI](../../technika/jidlo-s-ai.md), [úplná karta návrhu](../../technika/karta-navrhu.md).

<a id="symbol-2592c51ef985ab98"></a>
### `MealInsightCard.show`

**ID:** `SYMBOL-2592c51ef985ab98` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:166`

```dart
static Future<void> show(
    BuildContext context, {
    required int mealId,
    int? localMealId, // U2-3: jen pro historii výskytů
    required String mealName,
    required double portions,
    String portionUnit = 'porce', // Sprint 8 P5
    double? carbsGrams, // M280: optional
    required void Function(double dose) onConfirm,
    required VoidCallback onCancel,
    DateTime? mealTime,
    String? mealEventLocalUuid,
    bool sacharidyVcetneVlakniny = false, // NUT01 / D005
    bool sacharidyOdhadAi = false, // U8-1 / R3
  })
```

Otevře list a vytvoří výpočetní Cubit s nezměněným požadavkem.

**Vstupy, výsledek, účinky a meze:** Předá mealId/portions/carbsGrams/UUID do loadSuggestion; ten se volá až po nejvýše 3 s čekání na `SyaiDoDb.predVstupemDavky` (ZK-6, může zapsat novější glykémii) a jen u nezavřeného Cubitu; localMealId,čas,jednotka a AIflag jdou do widgetu. Nový bool neputuje do loadSuggestion. Dependencylookupv create; původní modalhelper beztažení zůstává. Vykonán převod dat do RAMCubitu, ne skutečný výpočet.

**Souvislosti:** [Předvýběr a karta](../../technika/u8-predvyber-a-karta.md), [Jídlo s AI](../../technika/jidlo-s-ai.md), [úplná karta návrhu](../../technika/karta-navrhu.md).

<a id="symbol-efb24e7fbc9dc8cd"></a>
### `MealInsightCard.show.@otevritList:1`

**ID:** `SYMBOL-efb24e7fbc9dc8cd` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:184`

```dart
(_)
```

Sestaví provider výpočtu a widget s příznakem AI.

**Vstupy, výsledek, účinky a meze:** Create sestaví BolusCalculatorCubit s API/CGM/insulin DAO a loadSuggestion spustí až po `SyaiDoDb.predVstupemDavky` (ZK-6); childMealInsightCard dostane všechny prezentační parametry včetně sacharidyOdhadAi. Neodvozujeflag ze sourcekatalogu.

**Souvislosti:** [Předvýběr a karta](../../technika/u8-predvyber-a-karta.md), [Jídlo s AI](../../technika/jidlo-s-ai.md), [úplná karta návrhu](../../technika/karta-navrhu.md).

<a id="symbol-e3a56229006d73ad"></a>
### `MealInsightCard._header`

**ID:** `SYMBOL-e3a56229006d73ad` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3143`

```dart
Widget _header(BuildContext context)
```

Sestaví název, porci a případné dva nezávislé štítky.

**Vstupy, výsledek, účinky a meze:** ZákladRow s názvem a porcí `mmolUi(context, portions)`+jednotka: jedno místo, v současném kódu repozitáře ([v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026), viz [evidence vydání](../../zmeny/vydani.md)) mimo en s čárkou; kontext slouží jen lokalizaci. BezUSDA/AIvrátíRow, jinakColumn: základ, AIřádek kdyžtrue, USDAbox když_usdaVlaknina. Oba mohou být současně. Jde o zobrazení, čísla pro výpočet se zde nemění. RAMkonstrukce ano, skutečné vykreslení/kontrast ne.

**Souvislosti:** [Předvýběr a karta](../../technika/u8-predvyber-a-karta.md), [Jídlo s AI](../../technika/jidlo-s-ai.md), [úplná karta návrhu](../../technika/karta-navrhu.md).

<a id="symbol-cb8a4803c004819a"></a>
### `SacharidyOdhadAiRadek`

**ID:** `SYMBOL-cb8a4803c004819a` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3288`

```dart
class SacharidyOdhadAiRadek
```

Zobrazuje, že vstupní sacharidy pocházejí z člověkem potvrzeného AI odhadu.

**Vstupy, výsledek, účinky a meze:** StatelessWidget čistě pro lokalizovaný text v hlavičce. Sám neověřuje potvrzení, kvalitu odhadu ani nijak neupravuje výpočet. Příznak nastavuje přímý kontrolní tok.

**Souvislosti:** [Předvýběr a karta](../../technika/u8-predvyber-a-karta.md), [Jídlo s AI](../../technika/jidlo-s-ai.md), [úplná karta návrhu](../../technika/karta-navrhu.md).

<a id="symbol-52c352c10dcc751f"></a>
### `SacharidyOdhadAiRadek.new`

**ID:** `SYMBOL-52c352c10dcc751f` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3291`

```dart
const SacharidyOdhadAiRadek({super.key})
```

Převezme optional identifikační key štítku.

**Vstupy, výsledek, účinky a meze:** Const bez datových parametrů; text a barva se načítají v build.

**Souvislosti:** [Předvýběr a karta](../../technika/u8-predvyber-a-karta.md), [Jídlo s AI](../../technika/jidlo-s-ai.md), [úplná karta návrhu](../../technika/karta-navrhu.md).

<a id="symbol-0c87b2fe47c7e6a0"></a>
### `SacharidyOdhadAiRadek.build`

**ID:** `SYMBOL-0c87b2fe47c7e6a0` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3293`

```dart
Widget build(BuildContext context)
```

Sestaví lokalizovanou větu o potvrzeném AI původu sacharidů.

**Vstupy, výsledek, účinky a meze:** Text u8CarbsAiConfirmed, font 13/w600, barvaTheme.colorScheme.onPrimaryContainer. Tokenzáměrně pro pozadí karty, ale samotná volba neprokazuje konkrétní kontrast všech témat. Vykonána RAMkonstrukce a přesný českýARBtext.

**Souvislosti:** [Předvýběr a karta](../../technika/u8-predvyber-a-karta.md), [Jídlo s AI](../../technika/jidlo-s-ai.md), [úplná karta návrhu](../../technika/karta-navrhu.md).

## Modul `mobile/lib/core/router/app_router.dart`

<a id="symbol-2e87be4651db3d10"></a>
### `AppRouter.@builder:11`

**ID:** `SYMBOL-2e87be4651db3d10` · **Umístění:** `mobile/lib/core/router/app_router.dart:219–219`

```dart
(context, state)
```

Otevře vstupní stránku Jídlo s AI na trase /meal-ai.

**Vstupy, výsledek, účinky a meze:** GoRoute name meal-ai, první StatefulShellBranch u hlavního přehledu; constJidloSAiPage, bezextra/queryparametrů. Přístup podléhá společnému redirectu přihlášení/průvodce. Callback vykonán vRAM, celýGoRouterne.

**Souvislosti:** [Předvýběr a karta](../../technika/u8-predvyber-a-karta.md), [Jídlo s AI](../../technika/jidlo-s-ai.md), [úplná karta návrhu](../../technika/karta-navrhu.md).

<a id="symbol-0818b19538b325db"></a>
### `AppRouter.@builder:12`

**ID:** `SYMBOL-0818b19538b325db` · **Umístění:** `mobile/lib/core/router/app_router.dart:224–224`

```dart
(context, state)
```

Otevře ruční formulář na trase /meal-manual.

**Vstupy, výsledek, účinky a meze:** GoRoute name meal-manual, stejná první větev shellu; constJidloBezKataloguPage bezexplicitníhocasu, tedy časzachytíjejíinitState. Sdílenýredirectplatí, callbackneprovádízápis.

**Souvislosti:** [Předvýběr a karta](../../technika/u8-predvyber-a-karta.md), [Jídlo s AI](../../technika/jidlo-s-ai.md), [úplná karta návrhu](../../technika/karta-navrhu.md).
