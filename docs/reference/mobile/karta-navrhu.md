# Reference celé karty návrhu dávky

[Reference](../README.md) · [Technický průchod](../../technika/karta-navrhu.md) · [Návod](../../uzivatel/karta-navrhu.md)

141 karet doplňuje osm v [referenci rozpisu](rozpis-davky.md): všech 149 symbolů aktuálního souboru. Původních 83kontrol bylo zopakováno po U6-F2,16nových ověřuje formát zaokrouhlené nuly. Nové obrysové tlačítko má jen statickou kontrolu, bez renderu či měření kontrastu. Dostupnost rozlišuje [matice vydání](../../zmeny/vydani.md).

**Vzhled podle stavu aplikace:** Ve vydaném APK 1.44.0+58 (nainstalováno 6. 11. 2026) už existuje volba Tmavý / Světlý / Podle systému, a karta návrhu dávky v něm už bere většinu barev z tématu (`gb.*`), některé i podle režimu. Významové rámečky a ikony a bílý text vybrané záložky Z historie / Z gramů v ní ale byly zadané přímo v kódu, stejné v obou režimech. V repozitáři, v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 a v novějších, včetně APK 1.46.2+62 nainstalovaného 17. 11. 2026, mají tyto barvy pojmenovaný token nebo barvu z tématu (commity `481c51fa1`, `d70363a66`). Významové rámečky a ikony (glukometr, léčba hypa, regenerace, nemoc, pizza, strop IOB, návrh, upozornění, chyba) mají pojmenovaný token `SemanticColors` se stejnou hodnotou jako dřív, v obou režimech. Jediná změna podle režimu: text vybrané záložky Z historie / Z gramů je ve světlém režimu tmavý (`gb.text`) místo bílého, v tmavém zůstává bílý. Výpočet dávky, vstupy, zaokrouhlení, jednotky, výchozí hodnoty ani texty hodnot se tím nemění; jde jen o vzhled. Repozitář hlídá test [`mobile/test/core/theme/p5c_nula_barev_natvrdo_2026_11_10_test.dart`](../testy/mobil-barvy-z-tematu-rucni-glykemie-metadata-darovani-skener-texty-a-id-aplikace.md#symbol-cea14343a4a14d47) (v `lib/` mimo téma žádné barvy natvrdo kromě zdůvodněných výjimek); tato dokumentace ho nespouštěla a vzhled na telefonu neověřovala.


**Platnost karty:** všech 157 identit současného MealInsightCard zachováno při přezkumu 23. října. Celý Dart AST se liší jen osmi změnami mezí zobrazení malých kroků a přidaným rámečkem2px. Nových 31 kontrol tvoří jedno porovnání a30 provedení původní rovnice/formatteru; úplný Flutter strom a kontrast nebyly nově vykresleny. [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-karta-male-kroky-20261023). Ostatní moduly na této stránce tím nejsou nově převzaté.

## Modul `mobile/lib/presentation/widgets/meal_insight_card.dart`

<a id="symbol-74893db0a51f968f"></a>
### `korekceRadekText`

**ID:** `SYMBOL-74893db0a51f968f` · **Zdroj:** `mobile/lib/presentation/widgets/meal_insight_card.dart:49–58`. Statické čtení 29. 10. 2026; současné tělo nebylo spuštěno.

Signatura: `String korekceRadekText(double currentCgm, double? korekcniCil, {String jazyk = 'en', AppLocalizations? l10n})`

**Účel:** Sestaví název korekčního řádku s aktuální glykémií a korekčním cílem.

**Vstupy a předpoklady:** currentCgm a nullable korekcniCil v mmol/L; named jazyk=en a nepovinné `l10n`.

**Výstup:** Věta Korekce (… → korekční cíl …) z ARB `mealKorekceRadek` v jazyce předaného `l10n`, bez něj česky; null cíl je otazník.

**Postup:** Obě známá čísla předá mmolText na jedno místo. Jazyk je přesný kód: en používá tečku, každý jiný kód čárku. Výchozí en platí pro přímé volání bez parametru. Slova věty bere od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z ARB podle předaného `l10n` (bez něj česky, česká podoba beze změny); APK 1.46.2+62 (nainstalované 17. 11. 2026) má slova pevně česky.

**Vedlejší účinky:** Vytváří řetězec bez I/O a bez výběru cíle.

**Chyby a meze:** Nemění předané číslo, jednotku ani dávku. Nemá vlastní kontrolu konečnosti, fyziologického rozsahu či čerstvosti a nepřevádí mg/dL na mmol/L.

**Souvislosti a skuteční volající:** MealInsightCard rozpis korekce předává _jazyk(context) a od `8f1f03814` i _l10n(context).

**Čas a souběh:** Synchronní návrat bez hodin, čekání nebo vlastního sdíleného stavu; žádná nová runtime zkouška.

[Číselné zobrazení a příklady](../../technika/zobrazeni-cisel.md) · [Evidence vydání](../../zmeny/vydani.md).

<a id="symbol-44eec7a447559b3f"></a>
### `UsdaVlakninaRegistr`

**ID:** `SYMBOL-44eec7a447559b3f` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:72`

```dart
class UsdaVlakninaRegistr
```

Drží krátkodobou paměť jídel s USDA sacharidy včetně vlákniny.

**Vstupy, výsledek, účinky a meze:** Statická množina nejvýše 50UUID v procesu. Označení vzniká při zápisu z NutritionCard a karta jej použije pro varování. Nejde o trvalou ani účtem oddělenou evidenci; restart ji ztratí.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-e0219fa26f5ab15f"></a>
### `UsdaVlakninaRegistr._`

**ID:** `SYMBOL-e0219fa26f5ab15f` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:80`

```dart
UsdaVlakninaRegistr._()
```

Zamezí běžnému vytváření instancí registru.

**Vstupy, výsledek, účinky a meze:** Soukromý konstruktor, žádné vstupy či účinky; všechny operace statické.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-385838f1d276c4cf"></a>
### `UsdaVlakninaRegistr.oznacit`

**ID:** `SYMBOL-385838f1d276c4cf` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:85`

```dart
static void oznacit(String mealEventLocalUuid)
```

Označí UUID a obnoví jeho pořadí v paměťovém registru.

**Vstupy, výsledek, účinky a meze:** Nejprve remove a add; při více než 50 položkách odstraňuje nejdříve vloženou. Neověřuje formát ani trim a neukládá na disk. Opakované označení posouvá položku na konec.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-4197fddd274cf47f"></a>
### `UsdaVlakninaRegistr.jeOznaceno`

**ID:** `SYMBOL-4197fddd274cf47f` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:94`

```dart
static bool jeOznaceno(String? mealEventLocalUuid)
```

Zjistí přítomnost označení pro konkrétní jídlo.

**Vstupy, výsledek, účinky a meze:** Null vždy false, jinak přesná shoda řetězce v množině. Čtení pořadí nezmění; samo neověřuje zdroj výživy.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-965230a9bcbcf761"></a>
### `UsdaVlakninaRegistr.vymazat`

**ID:** `SYMBOL-965230a9bcbcf761` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:98`

```dart
static void vymazat()
```

Vyprázdní paměťový registr pro testy.

**Vstupy, výsledek, účinky a meze:** Statická clear bez změny aplikovaných sacharidů či DB. Anotace visibleForTesting; v aktuálním aplikačním volání nebyl nalezen úklid tímto helperem.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-1a3b8107c878064c"></a>
### `_l10n`

**ID:** `SYMBOL-1a3b8107c878064c` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:102`

```dart
AppLocalizations _l10n(BuildContext context)
```

Získá lokalizaci historie i v kontextu bez delegátů.

**Vstupy, výsledek, účinky a meze:** AppLocalizations.of, jinak lookup češtiny. Neznamená lokalizaci všech pevných textů karty.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-3b08bc24c1b63804"></a>

### `MealInsightCard`

[Aktuální karta](u8-predvyber-a-karta.md#symbol-3b08bc24c1b63804) zahrnuje současné vstupy a příznak U8.

<a id="symbol-a02f3bacc12257d1"></a>

### `MealInsightCard.new`

[Aktuální karta](u8-predvyber-a-karta.md#symbol-a02f3bacc12257d1) zahrnuje současné vstupy a příznak U8.

<a id="symbol-777f0ac875d14812"></a>
### `MealInsightCard._usdaVlaknina`

**ID:** `SYMBOL-777f0ac875d14812` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:161`

```dart
bool get _usdaVlaknina
```

Určí, zda ukázat USDA upozornění.

**Vstupy, výsledek, účinky a meze:** true pokud explicitní vcetneVlakniny nebo označení UUID v registru. Neodečítá vlákninu a nepotvrzuje správnost sacharidů.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-2592c51ef985ab98"></a>

### `MealInsightCard.show`

[Aktuální karta](u8-predvyber-a-karta.md#symbol-2592c51ef985ab98) zahrnuje současné vstupy a příznak U8.

<a id="symbol-efb24e7fbc9dc8cd"></a>

### `MealInsightCard.show.@otevritList:1`

[Aktuální karta](u8-predvyber-a-karta.md#symbol-efb24e7fbc9dc8cd) zahrnuje současné vstupy a příznak U8.

<a id="symbol-9ed69864e508e5d8"></a>
### `MealInsightCard.show.@otevritList:1.@create:1`

**ID:** `SYMBOL-9ed69864e508e5d8` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:185`

```dart
(_)
```

Zapojí tři služby kalkulačky a jídelní návrh spustí až po převodu fronty Syai do DB.

**Vstupy, výsledek, účinky a meze:** GetIt poskytne API, GlucoseReadingDao a InsulinDoseDao. Před `loadSuggestion` (ID, porce, sacharidy a UUID) čeká nejvýše 3 s na `SyaiDoDb.predVstupemDavky` (ZK-6), který může zapsat novější glykémii; po limitu nebo chybě pokračuje s tím, co v DB je. Návrh se načte jen u nezavřeného Cubitu; vzorec se nemění. Chybějící registrace může selhat při vytvoření; UI render nebyl při tvorbě dokumentace vykonán.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-d0e79dcd31f88fd7"></a>
### `MealInsightCard.otevritList`

**ID:** `SYMBOL-d0e79dcd31f88fd7` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:226`

```dart
static Future<T?> otevritList<T>(
    BuildContext context,
    WidgetBuilder builder,
  )
```

Sdílí konfiguraci dolního modálního listu.

**Vstupy, výsledek, účinky a meze:** showModalBottomSheet s isScrollControlled=true, isDismissible=true a enableDrag=false; horní rohy20. Builder vytvoří volající. List otevírá v kořenovém navigátoru (`useRootNavigator: true`) a pod stavovým řádkem (`useSafeArea: true`, N8, jen vzhled); nepřidává vlastní potvrzovací logiku.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="ui-a2a0dead03475d3b"></a>

**Místo otevření (spodní panel)** `UI-a2a0dead03475d3b` · `showModalBottomSheet` · `mobile/lib/presentation/widgets/meal_insight_card.dart:235`: společné místo otevření karty návrhu: posuvný spodní list v kořenovém navigátoru, pod stavovým řádkem, bez zavření tažením. Obsah dodá volající přes builder; list zavře Zrušit, systémové zpět nebo klepnutí mimo a výsledek vrací volajícímu. Výpočet návrhu tento řádek nehodnotí.

<a id="symbol-8311e29085aeb496"></a>
### `MealInsightCard.build`

**ID:** `SYMBOL-8311e29085aeb496` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:258`

```dart
Widget build(BuildContext context)
```

Převede aktuální stav Cubitu na odpovídající tělo karty.

**Vstupy, výsledek, účinky a meze:** BlocBuilder obaluje obsah PopScope, SafeArea a scrollovatelným prostorem nejvýše 92%výšky. Přidá spodní inset klávesnice. Ready/EatCarbs používají hlídač rozporu ISF; ostatní stavy mají vlastní builder. Skutečný render a navigace pouze staticky zkontrolovány.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-b1e9fc7126677400"></a>
### `MealInsightCard.build.@builder:1`

**ID:** `SYMBOL-b1e9fc7126677400` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:261`

```dart
(context, state)
```

Sestaví obrazovku z konkrétního stavu kalkulačky.

**Vstupy, výsledek, účinky a meze:** canPop je false pouze při Ready.potvrzuji. Initial/Loading mají spinner; ostatní typy se přepnou na konkrétní variantu. Při potvrzení se do ISF hlídače neposílá rozpor, po jeho úpravě je callback Cubit.prepocitat.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-ebb4c29e8e9b711f"></a>
### `MealInsightCard.potvrditNavrh`

**ID:** `SYMBOL-ebb4c29e8e9b711f` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:320`

```dart
static Future<BolusSuggestionResponse?> potvrditNavrh(
    BolusCalculatorCubit cubit, {
    required bool Function() kartaPlati,
    Future<SharedPreferences> Function() nactiPrefs =
        SharedPreferences.getInstance,
  })
```

Připojí k serverovému přijetí lokální vazbu pro pozdější dávku.

**Vstupy, výsledek, účinky a meze:** Nejprve await confirmDose, potom kontroluje Cubit a platnost karty. Při ID načte prefs, znovu zkontroluje platnost a zapíše pending_bolus_suggestion_id a pending_bolus_suggestion_ts. Chybu prefs toleruje; bool výsledky ignoruje. Mezi dvěma zápisy není další kontrola, pár není atomický. Nakonec opět kontrola a přijatý původní model nebo null. 83 kontrol dokumentačního ověření pokrývá i částečný zápis.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-6c9b0f2336632ef3"></a>
### `MealInsightCard.aktivniZalozka`

**ID:** `SYMBOL-6c9b0f2336632ef3` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:361`

```dart
static String? aktivniZalozka({
    required bool maHistorii,
    required bool maGramy,
    required String? primarySource,
    required String? zvoleno,
    required double editedDose,
    required double? midiDose,
    required double? icrDose,
  })
```

Určí aktivní větev historie nebo gramů.

**Vstupy, výsledek, účinky a meze:** Priorita: žádná→null, jediná dostupná, platná uživatelská volba, platný primarySource, jinak nejbližší číslo k editedDose. Při shodné vzdálenosti vyhraje historie; bez midiDose a s icrDose gramy. Dostupnost znamená přítomnost mapy, nikoli validaci jejího čísla.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-7b623a6e111f60a2"></a>
### `MealInsightCard.radekNaPero`

**ID:** `SYMBOL-7b623a6e111f60a2` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:394`

```dart
static NaPero? radekNaPero(
    BolusSuggestionResponse s,
    String? zalozka,
    double zobrazenaDavka,
  )
```

Vybere odpovídající vysvětlení zaokrouhlení na pero.

**Vstupy, výsledek, účinky a meze:** Bez naPero nebo při iobStrop.naStrope vrátí null. Při obou mapách vybírá větev, při jedné preferuje hlavní navrh a až pak větev. Nakonec NaPero.patriK musí odpovídat zobrazené dávce; číslo pro potvrzení tím nemění.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-4239aa57f99a1dba"></a>
### `MealInsightCard._naPeroRadek`

**ID:** `SYMBOL-4239aa57f99a1dba` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:414`

```dart
Widget _naPeroRadek(BuildContext context, NaPero r)
```

Vykreslí text pera a případnou poznámku.

**Vstupy, výsledek, účinky a meze:** Text s ikonou a menší doplňkovou poznámkou, je-li nenull. Nepřepočítává krok ani dávku; podmínky výběru ověřuje radekNaPero.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-6f80949a105738fa"></a>
### `MealInsightCard._kartaPlati`

**ID:** `SYMBOL-6f80949a105738fa` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:440`

```dart
static bool _kartaPlati(BuildContext context)
```

Ověří mounted kontext a přítomnost route v navigátoru.

**Vstupy, výsledek, účinky a meze:** Nemounted=false, jinak ModalRoute.isActive, bez route true. isActive není isCurrent; překrytá route může zůstat aktivní. Tento token sám nepotvrzuje, že karta je právě horní stránka.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-b04090f232b4c9d5"></a>
### `MealInsightCard._hhmm`

**ID:** `SYMBOL-b04090f232b4c9d5` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:446`

```dart
static String _hhmm(DateTime t)
```

Formátuje lokální hodinu a minutu měření.

**Vstupy, výsledek, účinky a meze:** Vstup převede toLocal a vypíše HH:mm s nulami. Datum neuvádí; změnu časové zóny řeší prostředí.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-c983d0ecefa17606"></a>
### `MealInsightCard._glukometrBox`

**ID:** `SYMBOL-c983d0ecefa17606` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:453`

```dart
Widget _glukometrBox(BuildContext context, double hodnota, DateTime cas)
```

Zvýrazní ruční původ hodnoty a chybějící trend.

**Vstupy, výsledek, účinky a meze:** Glykémie na jedno místo (`mmolUi`, mimo en s desetinnou čárkou) a volitelný čas se ukáží v modrém vysvětlujícím boxu. Jde o vykreslení již vybraného vstupu, nikoli možnost přepnout zdroj. Text boxu bere od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z ARB (`mealGlucometerBox`) v jazyce aplikace, česky beze změny; APK 1.46.2+62 (nainstalované 17. 11. 2026) ho má pevně česky.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-7d3f392e4240b166"></a>
### `MealInsightCard._buildLoading`

**ID:** `SYMBOL-7d3f392e4240b166` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:481`

```dart
Widget _buildLoading(BuildContext context)
```

Ukáže hlavičku a čekání na návrh.

**Vstupy, výsledek, účinky a meze:** Název/porce, oddělovač, spinner a český text. Tento builder nemá vlastní dokončení ani časový limit.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-920a69b00bdecfae"></a>

### Předání a ruční zápis

[Aktuální význam a návaznosti](rucni-zapis-davky.md#symbol-920a69b00bdecfae).

<a id="symbol-a2fd2194f3027ccb"></a>
### `MealInsightCard._buildReady.@builder:1`

**ID:** `SYMBOL-a2fd2194f3027ccb` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:628`

```dart
(ctx, zvoleno, zvol)
```

Propojí zapamatovanou volbu záložky s aktuální odpovědí.

**Vstupy, výsledek, účinky a meze:** Vybere aktivní větev pomocí aktivniZalozka, připraví guardrails/IOB/NaPero a vloží lokální přepínač rozpisu. Dostupnost větví vychází z map odpovědi; nepočítá nový serverový návrh. Upravenou dávku zobrazuje přes `mmolUi`, důvod nuly ze stropu IOB přes `desetinnaCarkaVTextuUi` a text záporné potřeby historie podle jazyka aplikace; mění se jen zobrazený text.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-dc43d0fe27e08e3b"></a>
### `MealInsightCard._buildReady.@builder:1.@builder:1`

**ID:** `SYMBOL-dc43d0fe27e08e3b` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:660`

```dart
(_, rozbaleno, prepnout)
```

Vykreslí výsledek s místním stavem sbalení rozpisu.

**Vstupy, výsledek, účinky a meze:** Velké číslo, aktivní upozornění, dostupný ISF a pojistky zůstávají mimo schované detaily. Tlačítko rozpisu se ukazuje jen při nenull breakdown. Sbalení nemění editedDose.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-2aee83aaeb03435f"></a>
### `MealInsightCard._buildReady.@builder:1.@builder:1.@_sourceTab:1`

**ID:** `SYMBOL-2aee83aaeb03435f` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:682`

```dart
()
```

Přepne kartu na historickou větev.

**Vstupy, výsledek, účinky a meze:** Během potvrzování návrat bez akce. Jinak zapamatuje midi a předá mapové dose jako double do updateDose, při chybějícím číslu zachová editedDose. Síť znovu nevolá.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-4b2e3fa1833659c9"></a>
### `MealInsightCard._buildReady.@builder:1.@builder:1.@_sourceTab:2`

**ID:** `SYMBOL-4b2e3fa1833659c9` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:699`

```dart
()
```

Přepne kartu na větev gramů.

**Vstupy, výsledek, účinky a meze:** Během potvrzování nic. Jinak zapamatuje icr a předá číslo z icrSuggestion do updateDose, případně ponechá dosavadní hodnotu. Další serverový výpočet se tímto klepnutím neprovádí.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-11c3223d1dd70660"></a>
### `MealInsightCard._buildReady.@callback:1`

**ID:** `SYMBOL-11c3223d1dd70660` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1102`

```dart
()
```

Zruší otevřenou Ready kartu.

**Vstupy, výsledek, účinky a meze:** Callback existuje jen když se nepotvrzuje; nejprve Navigator.pop a potom onCancel. Sám nemaže jídlo ani návrh na serveru.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-7561d8f301fe54f4"></a>

### Předání a ruční zápis

[Aktuální význam a návaznosti](rucni-zapis-davky.md#symbol-7561d8f301fe54f4).

<a id="symbol-6b155a61a282fbca"></a>

### Předání a ruční zápis

[Aktuální význam a návaznosti](rucni-zapis-davky.md#symbol-f1a5061c58604c29).

<a id="symbol-6d7a0eab08cf2833"></a>
### `MealInsightCard._pizzaLine`

**ID:** `SYMBOL-6d7a0eab08cf2833` · **Zdroj:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1300–1329`. Statické čtení 29. 10. 2026; současné tělo nebylo spuštěno.

Signatura: `static String _pizzaLine(DelayedAbsorptionInfo d, {String jazyk = 'en'})`

**Účel:** Vysvětlí původ informace o pozdním vzestupu a připojí dostupné údaje.

**Vstupy a předpoklady:** DelayedAbsorptionInfo d; named jazyk=en pro případnou avgSecondDose.

**Výstup:** Text Pizza efekt s původem, případnou četností, časem, dávkou a poznámkou modelu.

**Postup:** declared přidá zadali jste vy, both vaše zadání i měření a známou frequency; ostatní jen známou frequency. Známé suggestedDelayMin připojí jako minuty. Nenull avgSecondDose formátuje mmolText a U. Nenull _doseNote(d) přidá na nový řádek. Jazyk je přesný kód: en používá tečku, každý jiný kód čárku. Výchozí en platí pro přímé volání bez parametru. Pevná česká slova se tím nepřekládají.

**Vedlejší účinky:** Jen StringBuffer/řetězec a volání jednotného vysvětlení modelu.

**Chyby a meze:** Nemění předané číslo, jednotku ani dávku. Nemá vlastní kontrolu konečnosti, fyziologického rozsahu či čerstvosti a nepřevádí mg/dL na mmol/L. Neověřuje detected, platnost časového údaje, basis ani to, zda jsou číselná pole navzájem konzistentní. Komentář zdroje o právním posouzení není ověření stavu produktu.

**Souvislosti a skuteční volající:** MealInsightCard při zobrazení pizza řádku předává _jazyk(context); _doseNote deleguje SecondDoseExplainer.note.

**Čas a souběh:** Synchronní návrat bez hodin, čekání nebo vlastního sdíleného stavu; žádná nová runtime zkouška.

[Číselné zobrazení a příklady](../../technika/zobrazeni-cisel.md) · [Evidence vydání](../../zmeny/vydani.md).

<a id="symbol-acfc2349538392ec"></a>
### `MealInsightCard._doseNote`

**ID:** `SYMBOL-acfc2349538392ec` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1331`

```dart
static String? _doseNote(DelayedAbsorptionInfo d)
```

Použije sdílené vysvětlení druhé dávky.

**Vstupy, výsledek, účinky a meze:** Čistá delegace SecondDoseExplainer.note včetně původu, osobního maxima a TDD. Null znamená žádné doplňkové vysvětlení; žádná změna dávky.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-e778612b3614e530"></a>
### `MealInsightCard._doseChangedBox`

**ID:** `SYMBOL-e778612b3614e530` · **Zdroj:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1353–1442`. Statické čtení 29. 10. 2026; současné tělo nebylo spuštěno.

Signatura: `Widget _doseChangedBox(BuildContext context, DoseLimitedInfo dl, {bool skrytPuvodni = false, String jazyk = 'en'})`

**Účel:** Vytvoří výrazný box se stropem, úpravou nebo varováním k dávce.

**Vstupy a předpoklady:** DoseLimitedInfo, skrytPuvodni=false a jazyk=en.

**Výstup:** Widget s klíčem bolus_dose_changed_box, titulkem, případnými čísly a původní zprávou.

**Postup:** Hodnota `critical` zvolí `context.gb.bad` a strop, `warning` zvolí `context.gb.warn` s varováním, ostatní hodnoty `context.gb.warn` s úpravou. Čísla from→to ukáže jen pokud !skrytPuvodni, oba konce jsou nenull a abs(from-to)>0.049; obě formátuje mmolText na jedno místo a doplní U. Nenull neprázdnou message přebírá beze změny. Jazyk je přesný kód: en používá tečku, každý jiný kód čárku. Výchozí en platí pro přímé volání bez parametru. Titulky boxu (strop, varování, úprava) bere od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z ARB `mealCapTitleCritical`, `mealCapTitleWarning` a `mealCapTitleAdjusted` v jazyce aplikace, česky beze změny; APK 1.46.2+62 (nainstalované 17. 11. 2026) je má pevně česky.

**Vedlejší účinky:** Vytváří widgety; neukládá, neposílá a neupravuje návrh.

**Chyby a meze:** Nemění předané číslo, jednotku ani dávku. Nemá vlastní kontrolu konečnosti, fyziologického rozsahu či čerstvosti a nepřevádí mg/dL na mmol/L. Samotný helper neověřuje changed ani oprávněnost zobrazení boxu. Lokalizace čísel nepřekládá ani nepřepisuje dl.message.

**Souvislosti a skuteční volající:** Hlavní návrh a EatCarbs předávají aktuální jazyk. Vedlejší TDD40 box vynechá jazyk, ale vytvoří DoseLimitedInfo jen s warned/severity/message bez originalDose/finalDose; tato cesta proto sama nedokládá viditelnou číselnou tečku.

**Čas a souběh:** Synchronní návrat bez hodin, čekání nebo vlastního sdíleného stavu; žádná nová runtime zkouška.

[Číselné zobrazení a příklady](../../technika/zobrazeni-cisel.md) · [Evidence vydání](../../zmeny/vydani.md).

<a id="symbol-e56aa3f3347a85d7"></a>
### `MealInsightCard._warningsSection`

**ID:** `SYMBOL-e56aa3f3347a85d7` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1444`

```dart
Widget _warningsSection(BuildContext context, BolusSuggestionResponse s)
```

Vykreslí doplňkový seznam serverových varování.

**Vstupy, výsledek, účinky a meze:** Přijaté řetězce s informační ikonou; další deduplikaci nedělá. Filtruje je předchozí varovaniKZobrazeni.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-28a60e3b924667b5"></a>
### `MealInsightCard.varovaniKZobrazeni`

**ID:** `SYMBOL-28a60e3b924667b5` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1480`

```dart
static List<String> varovaniKZobrazeni(BolusSuggestionResponse s)
```

Odstraní vybrané duplicity výrazných varování.

**Vstupy, výsledek, účinky a meze:** Vynechá prázdné po trimu a přesnou shodu s doseLimited.message i bez ověření viditelnosti boxu. Při iobStrop odstraní jeho text/varovani a známé prefixy kombinovaného IOB. Ostatní řetězce zachová s mezerami, pořadím a duplicitami.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-c9d785c28ccf044f"></a>
### `MealInsightCard.varovaniKZobrazeni.@where:1`

**ID:** `SYMBOL-c9d785c28ccf044f` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1490`

```dart
(w)
```

Rozhodne o jednom textu ve drobném seznamu.

**Vstupy, výsledek, účinky a meze:** Prázdný, shodný s hlavní zprávou nebo IOB duplicitou false, jinak true. Předané modely nemění.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-e6b52cf27134fb85"></a>
### `MealInsightCard._jeHlaskaKombIob`

**ID:** `SYMBOL-e6b52cf27134fb85` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1500`

```dart
static bool _jeHlaskaKombIob(String w)
```

Rozpozná starý i nový text kombinovaného IOB.

**Vstupy, výsledek, účinky a meze:** Po trimLeft testuje přesné prefixy český bez diakritiky, český s diakritikou a anglický. Nerozlišuje překlady obecně; malá písmena či jiný text nerozpozná.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-9297085a8a9a0300"></a>
### `MealInsightCard._patriKZalozce`

**ID:** `SYMBOL-9297085a8a9a0300` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1508`

```dart
static bool _patriKZalozce(BolusSuggestionResponse s, _DoseSource active)
```

Přiřadí serverový zásah hlavní větvi karty.

**Vstupy, výsledek, účinky a meze:** Známé primarySource=midi/icr musí odpovídat aktivnímu enumu. Neznámý zdroj se považuje za jednoznačný jen pokud alespoň jedna mapa chybí; platí to i když chybí obě. Nezkoumá aktuální editedDose.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-4ced0ffb758aa117"></a>
### `MealInsightCard._historieDuvodBox`

**ID:** `SYMBOL-4ced0ffb758aa117` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1519`

```dart
List<Widget> _historieDuvodBox(
    BuildContext context, {
    required int zapocteno,
    required bool poslano,
    HistorieNabidka? h,
    double nahore = 0,
  })
```

Vysvětlí, proč se historický návrh nenabízí.

**Vstupy, výsledek, účinky a meze:** Deleguje společnému helperu s ID, počtem použitých podání a rozlišením poslaného HistorieNabidka. Bez řádků vrátí prázdný seznam widgetů; jinak textové řádky s volitelným horním odsazením. Nic nedopočítává.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-cfc5369e17ceb84f"></a>
### `MealInsightCard.textHistorie`

**ID:** `SYMBOL-cfc5369e17ceb84f` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1576`

```dart
static String textHistorie(HistoryInfo h, {AppLocalizations? l10n})
```

Vypíše celkový počet a dostupnou úspěšnost.

**Vstupy, výsledek, účinky a meze:** HistoryInfo.nevyhodnoceno vede na nevyhodnoceno, jinak procento na celé. Počet nelzePosoudit přidá pouze>0. Text nezaměňuje neznámé procento za 0. Řádek skládá od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z ARB (`mealHistoryLine`, `mealHistoryNotEvaluated`, `mealHistorySuccess`, `mealHistoryCannotAssess`) podle předaného `l10n`, bez něj česky; česká podoba je beze změny. APK 1.46.2+62 (nainstalované 17. 11. 2026) má text pevně česky.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-86ee0a3aff3c2df4"></a>
### `MealInsightCard.textZaporneHistorie`

**ID:** `SYMBOL-86ee0a3aff3c2df4` · **Zdroj:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1598–1604`. Statické čtení 29. 10. 2026; současné tělo nebylo spuštěno.

Signatura: `static String textZaporneHistorie(double u, {String jazyk = 'en', AppLocalizations? l10n})`

**Účel:** Sestaví informativní řádek podepsané historické potřeby.

**Vstupy a předpoklady:** double u v U, jazyk=en a nepovinné `l10n`.

**Výstup:** Věta Z historie by vyšlo … U s vysvětlením malého počtu podání a výpočtu z gramů, z ARB `mealHistoryNegative` podle předaného `l10n`, bez něj česky.

**Postup:** Číslo předá mmolText(u,jazyk); zbytek věty je od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z ARB (česky beze změny), APK 1.46.2+62 (nainstalované 17. 11. 2026) ho má pevně česky. Jazyk je přesný kód: en používá tečku, každý jiný kód čárku. Výchozí en platí pro přímé volání bez parametru.

**Vedlejší účinky:** Jen řetězec.

**Chyby a meze:** Nemění předané číslo, jednotku ani dávku. Nemá vlastní kontrolu konečnosti, fyziologického rozsahu či čerstvosti a nepřevádí mg/dL na mmol/L. Sama neověřuje zápornost, počet podání ani výběr záložky; tyto podmínky patří volajícímu.

**Souvislosti a skuteční volající:** MealInsightCard informativní historie předává _jazyk(context) a od `8f1f03814` i _l10n(context).

**Čas a souběh:** Synchronní návrat bez hodin, čekání nebo vlastního sdíleného stavu; žádná nová runtime zkouška.

[Číselné zobrazení a příklady](../../technika/zobrazeni-cisel.md) · [Evidence vydání](../../zmeny/vydani.md).

<a id="symbol-29b03ddec3b7860e"></a>
### `MealInsightCard.textIsfNaKarte`

**ID:** `SYMBOL-29b03ddec3b7860e` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1606`

```dart
static String textIsfNaKarte(IsfEvidence e, {AppLocalizations? l10n})
```

Připojí ikonu a správný úvod k popisu ISF.

**Vstupy, výsledek, účinky a meze:** Bez hodnota jen ikona+popis; s hodnotou Počítáno s. Null popis nahradí prázdným textem. Rodič má předem ověřit, že popis existuje. Úvod Počítáno s bere od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z ARB `mealIsfUsed` podle předaného `l10n`, bez něj česky (česká podoba beze změny); APK 1.46.2+62 (nainstalované 17. 11. 2026) ho má pevně česky.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-1c7c4e91c8b6aadb"></a>
### `MealInsightCard._iobStropBox`

**ID:** `SYMBOL-1c7c4e91c8b6aadb` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1616`

```dart
Widget _iobStropBox(
    BuildContext context,
    IobStrop strop, {
    required bool patri,
    bool odkryto = false,
    VoidCallback? onPrepnout,
  })
```

Zobrazí výstrahu aktivního inzulinu a případné odkrytí.

**Vstupy, výsledek, účinky a meze:** Pro primární větev používá strop.varovani a její limit/text; pro jinou obecné upozornění na vysoký IOB. Odkrytí dostupné jen pro odpovídající větev a nenull textOdkryti, callback může být deaktivovaný během potvrzení. Číslo předvyplněné dávky nemění. V současném kódu repozitáře ([v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)) zobrazí strop.varovani i textOdkryti přes `desetinnaCarkaVTextuUi`; mění se jen oddělovač v zobrazeném textu. Obecné upozornění na vysoký IOB (s počtem jednotek, je-li IOB známý), větu o předvyplněném čísle se stropem (s limitem, je-li znám) a popisky tlačítka odkrytí bere od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z ARB (`mealIobCapWarning`, `mealIobCapWarningWithIob`, `mealIobCapPrefilled`, `mealIobCapPrefilledWithLimit`, `mealIobCapShow`, `mealIobCapHide`) v jazyce aplikace, česky beze změny; APK 1.46.2+62 (nainstalované 17. 11. 2026) je má pevně česky. Strop ani předvyplněné číslo se tím nemění.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-a0d7fae890844cfa"></a>
### `MealInsightCard._buildNoDataDisclaimer`

**ID:** `SYMBOL-a0d7fae890844cfa` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1721`

```dart
Widget _buildNoDataDisclaimer(
    BuildContext context,
    BolusCalcReady state,
    int midiCount,
  )
```

Zobrazí výjimečný Ready bez čísla a bez obou map.

**Vstupy, výsledek, účinky a meze:** Ukáže glykémii/IOB, varování per, důvod nedostatku historie, místní výskyty a jediné Zavřít. Používá starší pevnou formulaci o3úspěšných záznamech; úplný význam historie určuje aktuální server. Nevolá onConfirm(0). Glykémii a IOB zobrazuje přes `mmolUi` podle jazyka aplikace. Pod nimi ukazuje zdroj glykémie (`ZdrojGlykemieKartyDavky`), řádek posledního bolusu (`PosledniBolusRadek`) a upozornění na dávky v karanténě (`KarantenaDavkyIobVarovani`); jde jen o text, do výpočtu nic nevstupuje.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-87a1db8b83c39e97"></a>
### `MealInsightCard._buildNoDataDisclaimer.@onPressed:1`

**ID:** `SYMBOL-87a1db8b83c39e97` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1832`

```dart
()
```

Zavře neúplný Ready bez přijetí.

**Vstupy, výsledek, účinky a meze:** Navigator.pop a onCancel. Nemění záznam jídla ani nepředstírá nulu.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-fabe3a245606f425"></a>
### `MealInsightCard._bulletLine`

**ID:** `SYMBOL-fabe3a245606f425` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1845`

```dart
Widget _bulletLine(BuildContext context, String text)
```

Vykreslí jednu pomocnou odrážku vysvětlení.

**Vstupy, výsledek, účinky a meze:** Text s bodem a tematickým stylem. Čisté zobrazení, žádná validace či akce.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-ef61cc01acf583e6"></a>
### `MealInsightCard._iobClusterTag`

**ID:** `SYMBOL-ef61cc01acf583e6` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1920`

```dart
Widget _iobClusterTag(BuildContext context, BolusSuggestionResponse s)
```

Přidá informaci o srovnatelnosti historického IOB.

**Vstupy, výsledek, účinky a meze:** Přes String cast midi_cluster a prefix same_bucket zvolí shodu s current_iob_bucket, jinak různé situace. Chybějící bucket může skončit doslovným null. Nesprávný typ clusteru vyhodí cast chybu.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-080528223e2f42a6"></a>
### `MealInsightCard._sourceTab`

**ID:** `SYMBOL-080528223e2f42a6` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1939`

```dart
Widget _sourceTab(
    BuildContext context,
    String label,
    bool selected,
    MaterialColor color,
    VoidCallback onTap, {
    Key? key,
  })
```

Vytvoří jednu volitelnou záložku dávky.

**Vstupy, výsledek, účinky a meze:** Barvou označí selected a GestureDetector zavolá předaný callback. Zámek potvrzování není přímo zde, ale uvnitř callbacků rodiče. Text popisuje zdroj, nikoli nový výpočet.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-33e871cbace47e8f"></a>
### `MealInsightCard._buildBreakdownSections`

**ID:** `SYMBOL-33e871cbace47e8f` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1986`

```dart
Widget _buildBreakdownSections(
    BuildContext context,
    BolusCalcReady state,
    BolusSuggestionResponse s,
    BreakdownInfo b,
    _DoseSource active, {
    // 🧮 U6-7: `false` ⇒ jen bezpečnostní pojistky + „Aplikujte X min
    // před jídlem" (⛔ ty se nesbalují); Jídlo / Úpravy / rovnice skryté.
    bool rozbaleno = true,
  })
```

Rozloží hlavní číslo na složky a viditelné pojistky.

**Vstupy, výsledek, účinky a meze:** Pro icr s kladným poměrem používá carbs/icr jako zobrazovaný základ, jinak b.mealDose; pro historii b.mealDose. Chybějící korekce/trend/IOB nahrazuje 0 pro text. Podrobnosti a rovnici podmiňuje rozbalením, pojistky a prebolus>0 nechává viditelné. Guardrails přiřazuje jen primární větvi. Číselný postup a skrytí předG2 uvádí hlavní kapitola. Současná karta formátuje čtyři číselné typy řádku přes textHodnotyRadkuRozpisu, aby zaokrouhlená nula neměla znaménko. Rovnice zůstává samostatná. Nápovědu u pojistky (spočtenou dávku bez stropu ukáže tlačítko nahoře) a řádek korekce (přes `korekceRadekText`) bere od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z ARB (`mealGuardrailHintCapButton`, `mealKorekceRadek`) v jazyce aplikace, česky beze změny; APK 1.46.2+62 (nainstalované 17. 11. 2026) je má pevně česky.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-8accf8c060705ba6"></a>
### `MealInsightCard._breakdownRowLabel`

**ID:** `SYMBOL-8accf8c060705ba6` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2243`

```dart
Widget _breakdownRowLabel(
    BuildContext context,
    String label,
    String value, {
    bool bold = false,
    // INCIDENT-TICHA-UPRAVA: řádek zásahu pojistky se musí odlišit od běžné
    // úpravy (DT.bad = strop, DT.warn = klinická úprava). Bez `accent` je
    // vzhled BEZE ZMĚNY.
    Color? accent,
  })
```

Vykreslí hodnotu složky a její popisek.

**Vstupy, výsledek, účinky a meze:** Dodaná zvýraznění/tučnost/barva určují význam řádku. Neprovádí aritmetiku ani rozhodnutí o tom, zda se složka započítává.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-8010e11be6f8b37a"></a>
### `MealInsightCard._hint`

**ID:** `SYMBOL-8010e11be6f8b37a` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2284`

```dart
Widget _hint(BuildContext context, String text)
```

Vloží menší vysvětlení pod rozpis.

**Vstupy, výsledek, účinky a meze:** Informační ikona a tematický kurzivní text. V izolovaném nosiči rovnice byl tento helper výslovně nahrazen zachycením Text; skutečný Flutter builder má statickou revizi.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-85b0b3c95718be55"></a>
### `MealInsightCard._equationLine`

**ID:** `SYMBOL-85b0b3c95718be55` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2311`

```dart
Widget _equationLine(
    BuildContext context,
    double base,
    double correction,
    double trendAdj,
    double iobAdj,
    List<DoseLimitEvent> guardrailSteps,
    double finalDose,
  )
```

Sečte zobrazované zaokrouhlené složky a ohlásí nesoulad.

**Vstupy, výsledek, účinky a meze:** Zaokrouhluje základ i každý přidaný krok na 0,1U, korekci/trend/IOB přidá jen při abs>0,049, všechny předané guardrail delta vždy. Toleruje rozdíl proti finalDose<0,05U. Neshodu doplní vysvětlujícím textem; samotný finalDose nemění. Čísla rovnice formátuje `mmolText` s jazykem `_jazyk(context)` (v en tečka, jinak čárka); hodnoty ani zaokrouhlení se tím nemění. Původní builder byl vykonán v minimálním stromu Text, bez Flutter renderu.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-b1dc8e54f8e26492"></a>
### `MealInsightCard._equationLine.round1`

**ID:** `SYMBOL-b1dc8e54f8e26492` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2332`

```dart
double round1(double v)
```

Zaokrouhlí jednu zobrazovanou složku na desetinu.

**Vstupy, výsledek, účinky a meze:** (v*10).roundToDouble()/10. Při záporné půlce má pravidlo Dart round; není totožné se všemi ostatními serverovými round funkcemi.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-71c90d562b0fb182"></a>
### `MealInsightCard._equationLine.addStep`

**ID:** `SYMBOL-71c90d562b0fb182` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2337`

```dart
void addStep(double v)
```

Připojí formátovanou změnu a aktualizuje viditelný součet.

**Vstupy, výsledek, účinky a meze:** Přidá _formatDelta(v, jazyk) původního kroku, poté zaokrouhlený krok k zaokrouhlenému součtu a znovu round1. Mění jen místní parts/sum uvnitř rovnice.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-a65495a1feef5b26"></a>
### `MealInsightCard._guardrailStepsFor`

**ID:** `SYMBOL-a65495a1feef5b26` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2423`

```dart
List<DoseLimitEvent> _guardrailStepsFor(
    BolusSuggestionResponse s,
    _DoseSource active,
  )
```

Vybere číselně viditelné události pro správnou záložku.

**Vstupy, výsledek, účinky a meze:** Bez auditu/událostí nebo při jiné primární větvi prázdné. Zbytek vyžaduje from/to a abs rozdílu>0,049. Zachovává pořadí a nefiltruje kind; neznámé nenulové zásahy zůstanou.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-cfed15af5252a309"></a>
### `MealInsightCard._guardrailStepsFor.@where:1`

**ID:** `SYMBOL-cfed15af5252a309` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2446`

```dart
(e)
```

Vynechá neúplný nebo téměř nulový krok.

**Vstupy, výsledek, účinky a meze:** Oba konce nenull a abs delta>0,049. Neověřuje platný kód, pořadí nebo konečnost.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-4856dd49049a3006"></a>
### `MealInsightCard.predStropemAktivnihoInzulinu`

**ID:** `SYMBOL-4856dd49049a3006` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2453`

```dart
static bool predStropemAktivnihoInzulinu(
    List<DoseLimitEvent> kroky,
    int i,
  )
```

Zjistí, zda za daným krokem následuje G2.

**Vstupy, výsledek, účinky a meze:** Projde skip(i+1) a hledá guardrail G2_kombiob_limit; kind neověřuje. Index očekává platný z volající smyčky; záporné hodnoty mohou být chybné pro skip.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-04cff500c0a35a08"></a>
### `MealInsightCard.predStropemAktivnihoInzulinu.@any:1`

**ID:** `SYMBOL-04cff500c0a35a08` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2461`

```dart
(k)
```

Rozpozná název pozdějšího G2 kroku.

**Vstupy, výsledek, účinky a meze:** Přesná shoda guardrail, bez kontroly kind nebo numerického zásahu.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-a98ef55271081088"></a>
### `MealInsightCard.textPojistkyRadek`

**ID:** `SYMBOL-a98ef55271081088` · **Zdroj:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2467–2476`. Statické čtení 29. 10. 2026; současné tělo nebylo spuštěno.

Signatura: `static String textPojistkyRadek(DoseLimitEvent e, {bool skrytCisla = false, String jazyk = 'en'})`

**Účel:** Složí důvod bezpečnostního zásahu a volitelně jeho číselné konce.

**Vstupy a předpoklady:** DoseLimitEvent, skrytCisla=false, jazyk=en.

**Výstup:** Známá věta z _guardrailHints nebo Pojistka změnila dávku, případně doplněná (from → to U).

**Postup:** Při skrytCisla nebo kterémkoli null konci ihned vrací jen důvod. Jinak oba konce předá mmolText a připojí U. Jazyk je přesný kód: en používá tečku, každý jiný kód čárku. Výchozí en platí pro přímé volání bez parametru. Pevná česká slova se tím nepřekládají.

**Vedlejší účinky:** Jen řetězec; nemění událost, pořadí zásahů nebo dávku.

**Chyby a meze:** Nemění předané číslo, jednotku ani dávku. Nemá vlastní kontrolu konečnosti, fyziologického rozsahu či čerstvosti a nepřevádí mg/dL na mmol/L. Neprovádí klinický výpočet ani neaktivuje staré pravidlo G6 přítomností jeho historické vysvětlivky v mapě.

**Souvislosti a skuteční volající:** Rozpis pojistek předává aktuální jazyk a skrytí podle stropu aktivního inzulinu v řetězu.

**Čas a souběh:** Synchronní návrat bez hodin, čekání nebo vlastního sdíleného stavu; žádná nová runtime zkouška.

[Číselné zobrazení a příklady](../../technika/zobrazeni-cisel.md) · [Evidence vydání](../../zmeny/vydani.md).

<a id="symbol-213cf26863eab20a"></a>
### `MealInsightCard.upozorneniTdd40Zalozky`

**ID:** `SYMBOL-213cf26863eab20a` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2478`

```dart
static String? upozorneniTdd40Zalozky(
    BolusSuggestionResponse s,
    String aktivni,
  )
```

Vybere upozornění 40%TDD pro vedlejší záložku.

**Vstupy, výsledek, účinky a meze:** Pro primární větev null. Zvolená icr jinak midi mapa musí mít neprázdný String tdd40_warning; vrátí jej včetně původních okrajových mezer. Prah ani dávku zde nepočítá.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-d3de4535d1e20c3f"></a>
### `MealInsightCard._formatDelta`

**ID:** `SYMBOL-d3de4535d1e20c3f` · **Zdroj:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2499–2500`. Statické čtení 29. 10. 2026; současné tělo nebylo spuštěno.

Signatura: `String _formatDelta(double v, String jazyk)`

**Účel:** Vytvoří podepsaný číselný člen rovnice pod dávkou.

**Vstupy a předpoklady:** double v a povinný jazyk.

**Výstup:** Při v>=0 plus před mmolText(v,jazyk); jinak samotný číselný text, bez jednotky.

**Postup:** Znaménko rozhoduje podle původní hodnoty, zobrazení má jedno místo. Jazyk je přesný kód: en používá tečku, každý jiný kód čárku. Jazyk je povinný poziční parametr; tento helper nemá výchozí jazyk. Pevná česká slova se tím nepřekládají.

**Vedlejší účinky:** Jen řetězec.

**Chyby a meze:** Nemění předané číslo, jednotku ani dávku. Nemá vlastní kontrolu konečnosti, fyziologického rozsahu či čerstvosti a nepřevádí mg/dL na mmol/L. Sám nenormalizuje zaokrouhlenou nulu: přímé -0.0 či malé kladné/záporné číslo může zachovat znaménkovou nulu. Nelze zaměnit s textHodnotyRadkuRozpisu.

**Souvislosti a skuteční volající:** _equationLine/addStep předává _jazyk(context), filtrace některých složek je v rodiči abs>0.049; výpočet/součet zde nevzniká.

**Čas a souběh:** Synchronní návrat bez hodin, čekání nebo vlastního sdíleného stavu; žádná nová runtime zkouška.

[Číselné zobrazení a příklady](../../technika/zobrazeni-cisel.md) · [Evidence vydání](../../zmeny/vydani.md).

<a id="symbol-143f5912e0a0bbfe"></a>
### `MealInsightCard.textHodnotyRadkuRozpisu`

**ID:** `SYMBOL-143f5912e0a0bbfe` · **Zdroj:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2510–2515`. Statické čtení 29. 10. 2026; současné tělo nebylo spuštěno.

Signatura: `static String textHodnotyRadkuRozpisu(double v, {String jazyk = 'en'})`

**Účel:** Formátuje hodnotu řádku rozpisu bez znaménka u zaokrouhlené nuly.

**Vstupy a předpoklady:** double v v U a jazyk=en.

**Výstup:** Zaokrouhlená nula jako 0.0/en nebo 0,0/ostatní bez znaménka; jinak kladné číslo s+ nebo záporné bez přidaného+.

**Postup:** Nejprve t=v.toStringAsFixed(1), double.parse(t)==0 kontroluje strojový text s tečkou. Pro nulu vrátí mmolText(0,jazyk), jinak mmolText(v,jazyk) a podle v>0 přidá+. Lokalizovaný text se nikdy neposílá do double.parse. Jazyk je přesný kód: en používá tečku, každý jiný kód čárku. Výchozí en platí pro přímé volání bez parametru. Pevná česká slova se tím nepřekládají.

**Vedlejší účinky:** Jen řetězec, původní v nemění.

**Chyby a meze:** Nemění předané číslo, jednotku ani dávku. Nemá vlastní kontrolu konečnosti, fyziologického rozsahu či čerstvosti a nepřevádí mg/dL na mmol/L. Nemá vlastní catch případné chyby delegace nebo parse; není to parser vstupního formuláře.

**Souvislosti a skuteční volající:** Čtyři typy řádků: korekce, trend, IOB a rozdíl pojistky; všechny uvedené call sites předávají _jazyk(context). Rovnice používá samostatný _formatDelta.

**Čas a souběh:** Synchronní návrat bez hodin, čekání nebo vlastního sdíleného stavu; žádná nová runtime zkouška.

[Číselné zobrazení a příklady](../../technika/zobrazeni-cisel.md) · [Evidence vydání](../../zmeny/vydani.md).

<a id="symbol-15d7779bb6d43b65"></a>
### `MealInsightCard._buildEatCarbs`

**ID:** `SYMBOL-15d7779bb6d43b65` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2517`

```dart
Widget _buildEatCarbs(BuildContext context, BolusCalcEatCarbs state)
```

Zobrazí větev sacharidů místo dalšího inzulinu.

**Vstupy, výsledek, účinky a meze:** Hlavička, případná změna dávky, IOB/glykémie nebo glukometr, dostupný ISF, gramy a serverový důvod. Dvě akce: zrušit nebo zapsat bez inzulinu. Nevolá confirmDose; neukazuje všechny bannery a doplňky Ready. IOB a glykémii zobrazuje přes `mmolUi` podle jazyka aplikace (v češtině s desetinnou čárkou). Pod nimi ukazuje i upozornění `PenUnknownIobWarning` a `KarantenaDavkyIobVarovani`, že IOB může být vyšší kvůli dávce pera neznámé velikosti nebo dávce v karanténě. Jde jen o text; IOB ani výpočet se nemění. Řádek IOB a glukometru (s poznámkou, že trend chybí) a úvod ISF bere od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z ARB (`mealNoDataGlucometerLine`, `mealIsfUsed`) v jazyce aplikace, česky beze změny; řádek IOB a CGM zůstává pevný. APK 1.46.2+62 (nainstalované 17. 11. 2026) má oba řádky pevně česky.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-f96774de4576e7c1"></a>
### `MealInsightCard._buildEatCarbs.@onPressed:1`

**ID:** `SYMBOL-f96774de4576e7c1` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2642`

```dart
()
```

Zruší kartu: větev sacharidů.

**Vstupy, výsledek, účinky a meze:** Navigator.pop, potom onCancel. Callback sám nemaže záznam ani nepotvrzuje dávku.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-dfa4a161f1cb973e"></a>
### `MealInsightCard._buildEatCarbs.@onPressed:2`

**ID:** `SYMBOL-dfa4a161f1cb973e` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2653`

```dart
()
```

Předá záznam jídla bez inzulinového návrhu: větev sacharidů.

**Vstupy, výsledek, účinky a meze:** Navigator.pop, potom onConfirm(0). Nevolá potvrzovací API a neznamená serverový závěr, že potřeba inzulinu je přesně nula.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-43e8b4bcf52ed197"></a>
### `MealInsightCard._buildGlukometrKonflikt`

**ID:** `SYMBOL-43e8b4bcf52ed197` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2670`

```dart
Widget _buildGlukometrKonflikt(
    BuildContext context,
    BolusCalcGlukometrKonflikt state,
  )
```

Ukáže obě měření a čtyři rozhodovací akce.

**Vstupy, výsledek, účinky a meze:** Hodnoty/časy CGM a glukometru, IOB; volba jednoho zdroje přepočte návrh, zrušení zavře nebo lze pokračovat bez dávky. Žádné automatické průměrování měření. Titulek, hodnoty obou měření s časy, výzvu k výběru a popisky obou tlačítek bere od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z ARB (`mealConflictTitle`, `mealConflictValues`, `mealConflictChoose`, `mealConflictUseGlucometer`, `mealConflictUseCgm`) v jazyce aplikace, česky beze změny; APK 1.46.2+62 (nainstalované 17. 11. 2026) je má pevně česky.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-0692722b44031611"></a>
### `MealInsightCard._buildGlukometrKonflikt.@onPressed:1`

**ID:** `SYMBOL-0692722b44031611` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2743`

```dart
()
```

Zvolí glukometr pro nový návrh.

**Vstupy, výsledek, účinky a meze:** Volá cubit.vybratGlykemii(glukometr). Cubit znovu načte a odešle ruční vstup bez trendu.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-296630c7ccd2e21a"></a>
### `MealInsightCard._buildGlukometrKonflikt.@onPressed:2`

**ID:** `SYMBOL-296630c7ccd2e21a` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2752`

```dart
()
```

Zvolí CGM pro nový návrh.

**Vstupy, výsledek, účinky a meze:** Volá cubit.vybratGlykemii(cgm). Kartu nezavírá a dávku přímo neurčuje.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-ab1655a42b43ad26"></a>
### `MealInsightCard._buildGlukometrKonflikt.@onPressed:3`

**ID:** `SYMBOL-ab1655a42b43ad26` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2760`

```dart
()
```

Zruší kartu konfliktu.

**Vstupy, výsledek, účinky a meze:** Navigator.pop a onCancel, žádné přijetí návrhu.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-04941025e3c48a00"></a>
### `MealInsightCard._buildGlukometrKonflikt.@onPressed:4`

**ID:** `SYMBOL-04941025e3c48a00` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2771`

```dart
()
```

Pokračuje z konfliktu bez dávky.

**Vstupy, výsledek, účinky a meze:** Navigator.pop a onConfirm(0); neproběhne serverové confirm a nula zde znamená absenci zvoleného návrhu.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-8ce1564b5b6f0a6f"></a>
### `MealInsightCard._buildStaleCgm`

**ID:** `SYMBOL-8ce1564b5b6f0a6f` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2786`

```dart
Widget _buildStaleCgm(BuildContext context, BolusCalcStaleCgm state)
```

Vysvětlí nečerstvé měření a zachová přístup k historii.

**Vstupy, výsledek, účinky a meze:** Poslední hodnota a stáří pokud známé, IOB a pokyn k čerstvému ručnímu měření bez trendu. Inline historie, zrušení a záznam jídla bez dávky. Nevyplní náhradní glykémii. Poslední hodnotu a IOB zobrazuje přes `mmolUi` podle jazyka aplikace. Pod nimi ukazuje i upozornění `PenUnknownIobWarning` a `KarantenaDavkyIobVarovani` (dávka pera neznámé velikosti, dávka v karanténě); jde jen o text, IOB ani výpočet se nemění. Pokyn k čerstvému ručnímu měření bere od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z ARB (`mealNoGlucoseMeasure`) v jazyce aplikace, česky beze změny; APK 1.46.2+62 (nainstalované 17. 11. 2026) ho má pevně česky.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-19a4f8539be13a91"></a>
### `MealInsightCard._buildStaleCgm.@onPressed:1`

**ID:** `SYMBOL-19a4f8539be13a91` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2862`

```dart
()
```

Zruší kartu: staré měření.

**Vstupy, výsledek, účinky a meze:** Navigator.pop, potom onCancel. Callback sám nemaže záznam ani nepotvrzuje dávku.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-272edf1f1f39d11e"></a>
### `MealInsightCard._buildStaleCgm.@onPressed:2`

**ID:** `SYMBOL-272edf1f1f39d11e` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2873`

```dart
()
```

Předá záznam jídla bez inzulinového návrhu: staré měření.

**Vstupy, výsledek, účinky a meze:** Navigator.pop, potom onConfirm(0). Nevolá potvrzovací API a neznamená serverový závěr, že potřeba inzulinu je přesně nula.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-b7fb81c5db3b6acb"></a>
### `MealInsightCard._buildIobUnsynced`

**ID:** `SYMBOL-b7fb81c5db3b6acb` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2888`

```dart
Widget _buildIobUnsynced(BuildContext context, BolusCalcIobUnsynced state)
```

Vysvětlí nejisté dávkové podklady.

**Vstupy, výsledek, účinky a meze:** Serverový důvod nebo fallback, případně počet čekajících dávek a odhad jejichIOB, celkovýIOB a inline historie. Zrušení nebo záznam bez dávky. Samotné tlačítko zde nepředstavuje dokončenou synchronizaci. Odhad IOB čekajících dávek i celkový IOB zobrazuje přes `mmolUi` podle jazyka aplikace. Pod nimi ukazuje i upozornění `PenUnknownIobWarning` a `KarantenaDavkyIobVarovani`; jde jen o text, IOB ani výpočet se nemění.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-03c201f41f327026"></a>
### `MealInsightCard._buildIobUnsynced.@onPressed:1`

**ID:** `SYMBOL-03c201f41f327026` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2965`

```dart
()
```

Zruší kartu: nejistý IOB.

**Vstupy, výsledek, účinky a meze:** Navigator.pop, potom onCancel. Callback sám nemaže záznam ani nepotvrzuje dávku.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-045ef12801b5a084"></a>
### `MealInsightCard._buildIobUnsynced.@onPressed:2`

**ID:** `SYMBOL-045ef12801b5a084` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2976`

```dart
()
```

Předá záznam jídla bez inzulinového návrhu: nejistý IOB.

**Vstupy, výsledek, účinky a meze:** Navigator.pop, potom onConfirm(0). Nevolá potvrzovací API a neznamená serverový závěr, že potřeba inzulinu je přesně nula.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-7426c5e51fbfed8b"></a>
### `MealInsightCard._buildNoData`

**ID:** `SYMBOL-7426c5e51fbfed8b` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:2991`

```dart
Widget _buildNoData(BuildContext context, BolusCalcNoData state)
```

Ukáže serverový důvod a kroky doplnění podkladů.

**Vstupy, výsledek, účinky a meze:** NoData.message, důvody historie, MissingInputsBox, aktuální glykémie/IOB a místní výskyty. Dvě akce zrušení a záznam jídla bez dávky. Stav nemá příznak glukometru, obecný popisek jej zde nerozlišuje. Glykémii a IOB zobrazuje přes `mmolUi` podle jazyka aplikace. Pod nimi ukazuje i upozornění `PenUnknownIobWarning` a `KarantenaDavkyIobVarovani` (dávka pera neznámé velikosti, dávka v karanténě); jde jen o text, IOB ani výpočet se nemění.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-5b70eaee5027f35c"></a>
### `MealInsightCard._buildNoData.@onPressed:1`

**ID:** `SYMBOL-5b70eaee5027f35c` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3062`

```dart
()
```

Zruší kartu: nedostatek podkladů.

**Vstupy, výsledek, účinky a meze:** Navigator.pop, potom onCancel. Callback sám nemaže záznam ani nepotvrzuje dávku.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-a773feddba09d816"></a>
### `MealInsightCard._buildNoData.@onPressed:2`

**ID:** `SYMBOL-a773feddba09d816` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3073`

```dart
()
```

Předá záznam jídla bez inzulinového návrhu: nedostatek podkladů.

**Vstupy, výsledek, účinky a meze:** Navigator.pop, potom onConfirm(0). Nevolá potvrzovací API a neznamená serverový závěr, že potřeba inzulinu je přesně nula.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-e872c046acde5854"></a>
### `MealInsightCard._buildError`

**ID:** `SYMBOL-e872c046acde5854` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3090`

```dart
Widget _buildError(BuildContext context, BolusCalcError state)
```

Ukáže neúspěšné načtení a možnost zachovat záznam jídla.

**Vstupy, výsledek, účinky a meze:** Červená zpráva, zrušit nebo Uložit jídlo i tak. Tato větev nemá terapeutické číslo a volá rodiče s0; konkrétní uložení musí provést rodič.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-905a973684a187e8"></a>
### `MealInsightCard._buildError.@onPressed:1`

**ID:** `SYMBOL-905a973684a187e8` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3108`

```dart
()
```

Zruší kartu: chyba.

**Vstupy, výsledek, účinky a meze:** Navigator.pop, potom onCancel. Callback sám nemaže záznam ani nepotvrzuje dávku.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-1cc420f07fd000d2"></a>
### `MealInsightCard._buildError.@onPressed:2`

**ID:** `SYMBOL-1cc420f07fd000d2` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3119`

```dart
()
```

Předá uložení jídla i po chybě návrhu.

**Vstupy, výsledek, účinky a meze:** Zachytí ScaffoldMessenger, popne kartu, zavolá void onConfirm(0) a ukáže hlášku o uložení/synchronizaci. Na případnou asynchronní práci callbacku nečeká; toast není samostatné ověření persistence. Text hlášky si od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) přečte z ARB `mealSavedOffline` ještě před zavřením karty, česky beze změny; APK 1.46.2+62 (nainstalované 17. 11. 2026) ho má pevně česky.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-e3a56229006d73ad"></a>

### `MealInsightCard._header`

[Aktuální karta](u8-predvyber-a-karta.md#symbol-e3a56229006d73ad) zahrnuje současné vstupy a příznak U8.

<a id="symbol-9c77e75a37e68713"></a>
### `MealInsightCard._infoRow`

**ID:** `SYMBOL-9c77e75a37e68713` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3196`

```dart
Widget _infoRow(String emoji, String text)
```

Sestaví informační řádek s volitelným symbolem.

**Vstupy, výsledek, účinky a meze:** Neprázdná ikona/emoji a text v Expanded. Bez ukládání nebo samostatné logiky validity.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-d15dc38d9ff8def6"></a>
### `MealInsightCard._sectionHeader`

**ID:** `SYMBOL-d15dc38d9ff8def6` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3213`

```dart
Widget _sectionHeader(BuildContext context, String label)
```

Vytvoří titulek části rozpisu.

**Vstupy, výsledek, účinky a meze:** Tematický styl a odsazení. Neurčuje, které části mají být viditelné.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-a6fb6f83e177faa3"></a>
### `MealInsightCard._trendIcon`

**ID:** `SYMBOL-a6fb6f83e177faa3` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3229`

```dart
String _trendIcon(String trend)
```

Převede slovní trend na šipku.

**Vstupy, výsledek, účinky a meze:** rising→↗, falling→↘, vše ostatní včetně neznámých hodnot→→. Neověřuje skutečnou rychlost.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-c60525dad87e9260"></a>
### `MealInsightCard._historyButton`

**ID:** `SYMBOL-c60525dad87e9260` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3237`

```dart
Widget _historyButton(BuildContext context)
```

Nabídne samostatnou stránku místních historických výskytů.

**Vstupy, výsledek, účinky a meze:** Předá místní ID, pouze kladné serverové ID, jméno a UUID k vyloučení. Tlačítko nemá parametr potvrzuji a samo se během potvrzení nedeaktivuje.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-e194c8f29821488d"></a>
### `MealInsightCard._historyButton.@onPressed:1`

**ID:** `SYMBOL-e194c8f29821488d` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3241`

```dart
()
```

Otevře carousel historie přes aktuální Navigator.

**Vstupy, výsledek, účinky a meze:** Navigator.push s MaterialPageRoute; nečeká na návrat a neobnovuje návrh či souhrn.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-d60d20d1ec706d56"></a>
### `MealInsightCard._historyButton.@onPressed:1.@builder:1`

**ID:** `SYMBOL-d60d20d1ec706d56` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3245`

```dart
(_)
```

Sestaví stránku historie s identitou aktuálního jídla.

**Vstupy, výsledek, účinky a meze:** Bez explicitního maxOccurrences platí default 5. Aktuální UUID se vynechá; nejde o serverovou historii protokolů.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-0c633c30e76dd3ff"></a>
### `MealInsightCard._inlineHistorySection`

**ID:** `SYMBOL-0c633c30e76dd3ff` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3262`

```dart
Widget _inlineHistorySection()
```

Vloží kompaktní místní historii do stavů bez návrhu.

**Vstupy, výsledek, účinky a meze:** Oddělovač a _InlineMealHistory se stejnou identitou a vyloučením aktuálního UUID. Nevolá API ani nenahrazuje serverový důvod.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-10f2db8141939acc"></a>
### `_DoseSource`

**ID:** `SYMBOL-10f2db8141939acc` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3285`

```dart
enum _DoseSource
```

Rozlišuje aktivní zdroj zobrazeného čísla.

**Vstupy, výsledek, účinky a meze:** Enum midi/icr pro historii a gramy. Neobsahuje nulu či chybu, ty jsou stavy Cubitu.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-a61ecb3aa90980a3"></a>
### `UsdaVlakninaBox`

**ID:** `SYMBOL-a61ecb3aa90980a3` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3308`

```dart
class UsdaVlakninaBox
```

Výrazně upozorňuje na sacharidy USDA včetně vlákniny.

**Vstupy, výsledek, účinky a meze:** Sdílený žlutý widget používají potravina i dávková karta. Nic neodečítá, nepotvrzuje ani neukládá.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-17f2fc2461d7e111"></a>
### `UsdaVlakninaBox.new`

**ID:** `SYMBOL-17f2fc2461d7e111` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3312`

```dart
const UsdaVlakninaBox({super.key, this.text})
```

Přijme volitelný vlastní text USDA poznámky.

**Vstupy, výsledek, účinky a meze:** Nullable text a standardní key. Výběr náhradního textu až v build.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-ba9eca51ed633bbc"></a>
### `UsdaVlakninaBox.build`

**ID:** `SYMBOL-ba9eca51ed633bbc` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3318`

```dart
Widget build(BuildContext context)
```

Zobrazí vlastní neprázdný text nebo náhradní upozornění USDA.

**Vstupy, výsledek, účinky a meze:** Trimuje text; null/prázdný→náhradní text USDA, od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z ARB `mealUsdaFiberText` v jazyce aplikace (česky shodný s konstantou `kUsdaVlakninaText`, kterou APK 1.46.2+62 (nainstalované 17. 11. 2026) použije přímo). Žluté pozadí, lem a ikona; vlastní serverový text nenormalizuje obsahově.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-6e3e313eaf50a5a2"></a>
### `_VolbaZalozky`

**ID:** `SYMBOL-6e3e313eaf50a5a2` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3352`

```dart
class _VolbaZalozky
```

Udrží uživatelovu záložku nezávisle na shodných číslech dávek.

**Vstupy, výsledek, účinky a meze:** Lokální StatefulWidget přijme builder a zpřístupní nullable volbu i callback. Nepersistuje preference ani dávku.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-5f352aa4139026b1"></a>
### `_VolbaZalozky.new`

**ID:** `SYMBOL-5f352aa4139026b1` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3356`

```dart
const _VolbaZalozky({super.key, required this.builder})
```

Přijme builder pro lokálně zapamatovanou záložku.

**Vstupy, výsledek, účinky a meze:** Povinný callback(context,zvoleno,zvol), standardní key. Žádný počáteční vybraný zdroj se nepředává.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-353985687554ffd4"></a>
### `_VolbaZalozky.createState`

**ID:** `SYMBOL-353985687554ffd4` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3364`

```dart
State<_VolbaZalozky> createState()
```

Vytvoří nový stav volby.

**Vstupy, výsledek, účinky a meze:** Nová _VolbaZalozkyState začíná null; nové otevření tedy nepřebírá poslední volbu předchozí karty.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-58f05d0c82924025"></a>
### `_VolbaZalozkyState`

**ID:** `SYMBOL-58f05d0c82924025` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3368`

```dart
class _VolbaZalozkyState
```

Drží jednu nullable uživatelskou volbu zdroje dávky.

**Vstupy, výsledek, účinky a meze:** Přežije přestavby stejného State, nikoli jeho zánik. O platnosti vzhledem k dostupným mapám rozhodne aktivniZalozka.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-b606c5a8f519c964"></a>
### `_VolbaZalozkyState._zvol`

**ID:** `SYMBOL-b606c5a8f519c964` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3371`

```dart
void _zvol(_DoseSource zdroj)
```

Změní místní volbu, pokud stav ještě žije.

**Vstupy, výsledek, účinky a meze:** Guard mounted, potom setState. Nevolá updateDose samo; ten provede rodičovský callback záložky.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-ac9aca9593008562"></a>
### `_VolbaZalozkyState._zvol.@setState:1`

**ID:** `SYMBOL-ac9aca9593008562` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3373`

```dart
()
```

Uloží vybraný enum do stavu.

**Vstupy, výsledek, účinky a meze:** Pouze _zvoleno=zdroj; žádná síť nebo persistence.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-7439da7f5a89f66a"></a>
### `_VolbaZalozkyState.build`

**ID:** `SYMBOL-7439da7f5a89f66a` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3376`

```dart
Widget build(BuildContext context)
```

Předá builderu zapamatovanou volbu a její setter.

**Vstupy, výsledek, účinky a meze:** Vykoná widget.builder(context,_zvoleno,_zvol). Původní metoda ověřena s minimálním State nosičem.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-1585f0ca1ff9ee91"></a>
### `MealHistoryCarouselPage`

**ID:** `SYMBOL-1585f0ca1ff9ee91` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3413`

```dart
class MealHistoryCarouselPage
```

Samostatná stránka několika posledních výskytů s grafy.

**Vstupy, výsledek, účinky a meze:** Bere identitu jídla a vyloučené UUID. Výskyty jsou místní, seskupené nejprve podleID a pak jen názvu; default nejvýše 5. Graf deleguje MealOccurrenceView.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-1c415a8a5d3083f8"></a>
### `MealHistoryCarouselPage.new`

**ID:** `SYMBOL-1c415a8a5d3083f8` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3420`

```dart
const MealHistoryCarouselPage({
    super.key,
    required this.mealName,
    required this.localMealId,
    required this.serverMealId,
    this.maxOccurrences = 5,
    this.vynechatLocalUuid,
  })
```

Přijme parametry místní historie.

**Vstupy, výsledek, účinky a meze:** Povinný název a nullable lokální/serverové ID, maxOccurrences=5, UUID volitelné. Max sám nevaliduje; záporná hodnota může selhat v take.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-b71f086206308f55"></a>
### `MealHistoryCarouselPage.createState`

**ID:** `SYMBOL-b71f086206308f55` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3439`

```dart
State<MealHistoryCarouselPage> createState()
```

Vytvoří stav stránky historie.

**Vstupy, výsledek, účinky a meze:** Nový controller, future z načtení a stránka 0. Neprovádí načítání přímo v createState.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-763c5d757c1fcbf0"></a>
### `_MealHistoryCarouselPageState`

**ID:** `SYMBOL-763c5d757c1fcbf0` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3444`

```dart
class _MealHistoryCarouselPageState
```

Spravuje načtenou historii a posun mezi výskyty.

**Vstupy, výsledek, účinky a meze:** Future vytvoří jen v initState, žádná zdejší obnova po návratu nebo didUpdateWidget. Controller se uvolní v dispose.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-8cc4d329105335ed"></a>
### `_MealHistoryCarouselPageState._maLokalniJidlo`

**ID:** `SYMBOL-8cc4d329105335ed` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3449`

```dart
bool get _maLokalniJidlo
```

Určí, zda má karta kladné lokální ID katalogu.

**Vstupy, výsledek, účinky a meze:** Null nebo<=0 false; nekontroluje existenci položky v databázi. Používá se jen pro text prázdného výsledku.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-73c785a78cab6b41"></a>
### `_MealHistoryCarouselPageState.initState`

**ID:** `SYMBOL-73c785a78cab6b41` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3452`

```dart
void initState()
```

Spustí jednorázové načtení výskytů.

**Vstupy, výsledek, účinky a meze:** Po super uloží _load() do _future. Výjimku nepohltí; FutureBuilder musí rozhodnout o jejím zobrazení.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-070b1191169453c5"></a>
### `_MealHistoryCarouselPageState.dispose`

**ID:** `SYMBOL-070b1191169453c5` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3458`

```dart
void dispose()
```

Uvolní stránkovací controller.

**Vstupy, výsledek, účinky a meze:** controller.dispose a super.dispose. Neběží rušení původního databázového Future.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-b1fb664a29189067"></a>
### `_MealHistoryCarouselPageState._load`

**ID:** `SYMBOL-b1fb664a29189067` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3464`

```dart
Future<List<VyskytJidla>> _load()
```

Najde výskyty jídla v posledních 500 záznamech telefonu.

**Vstupy, výsledek, účinky a meze:** GetIt AppDatabase→mealEventDao.getRecent(limit:500), společný helper podle ID/jména s vyloučením UUID, poté take(maxOccurrences). Globální časové pořadí mezi oběma skupinami nevytváří. Chybu předá Future.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-47b7de6993a53675"></a>
### `_MealHistoryCarouselPageState.build`

**ID:** `SYMBOL-47b7de6993a53675` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3479`

```dart
Widget build(BuildContext context)
```

Vykreslí název, načítání, prázdný stav nebo stránkované výskyty.

**Vstupy, výsledek, účinky a meze:** FutureBuilder nad jednorázovým _future. Controller a _page určují aktuální pozici; údaje a graf deleguje původnímu výskytu. Render staticky zkontrolován.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-96d18ee07fdab4de"></a>
### `_MealHistoryCarouselPageState.build.@builder:1`

**ID:** `SYMBOL-96d18ee07fdab4de` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3488`

```dart
(context, snap)
```

Rozliší načítání a data carouselu.

**Vstupy, výsledek, účinky a meze:** Do dokončení spinner. Po dokončení snap.data??[] bez explicitního hasError; chyba tak může vypadat jako prázdná historie. Bez kladného lokálního ID ukáže lokalizovaný důvod nedostupnosti; jinak žádné výskyty (od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) text z ARB `mealNoHistoryOccurrences` v jazyce aplikace, česky beze změny; APK 1.46.2+62 (nainstalované 17. 11. 2026) ho má pevně česky). Data mají datum, příznak shody názvem, čítač, tečky a PageView.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-b17121be67d4dd42"></a>
### `_MealHistoryCarouselPageState.build.@builder:1.@generate:1`

**ID:** `SYMBOL-b17121be67d4dd42` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3555`

```dart
(i)
```

Vytvoří jednu tečku pozice carouselu.

**Vstupy, výsledek, účinky a meze:** Index==_page zvýrazněný, ostatní tlumené. Počet vychází ze skutečně načteného oříznutého seznamu.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-907e9ab6e2e401be"></a>
### `_MealHistoryCarouselPageState.build.@builder:1.@onPageChanged:1`

**ID:** `SYMBOL-907e9ab6e2e401be` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3574`

```dart
(i)
```

Převezme novou stránku při posunutí.

**Vstupy, výsledek, účinky a meze:** setState aktualizuje _page pro popisek a tečky. Vizuální callback nebyl vykonán skutečným PageView.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-c11f6e1a77854a1c"></a>
### `_MealHistoryCarouselPageState.build.@builder:1.@onPageChanged:1.@setState:1`

**ID:** `SYMBOL-c11f6e1a77854a1c` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3574`

```dart
()
```

Uloží index aktivní stránky.

**Vstupy, výsledek, účinky a meze:** Přímé přiřazení _page=i, bez dodatečného rozsahu; validní index zajišťuje PageView.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-31a5918997e953f5"></a>
### `_MealHistoryCarouselPageState.build.@builder:1.@itemBuilder:1`

**ID:** `SYMBOL-31a5918997e953f5` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3575`

```dart
(context, i)
```

Vytvoří detail jednoho výskytu v carouselu.

**Vstupy, výsledek, účinky a meze:** MealOccurrenceView s původním záznamem a ValueKey lokálníhoID. Žádné kopírování nebo změna události.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-79346d5c4b317585"></a>
### `_MealHistoryCarouselPageState._occurrenceLabel`

**ID:** `SYMBOL-79346d5c4b317585` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3590`

```dart
String _occurrenceLabel(MealEventRow e)
```

Formátuje datum a čas právě zobrazeného výskytu.

**Vstupy, výsledek, účinky a meze:** UTC převádí do místního času, lokální čas ponechá. Den.měsíc.rok bez nul a dvě mezery před HH:mm. Pevný formát bez ARB.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-5d08edeedf8d5a7c"></a>
### `_InlineMealHistory`

**ID:** `SYMBOL-5d08edeedf8d5a7c` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3599`

```dart
class _InlineMealHistory
```

Kompaktní místní historie pro stavy bez čísla dávky.

**Vstupy, výsledek, účinky a meze:** Přijímá ID, název a vyloučené UUID. Ukáže nejvýše 3 řádky, ale interně zná všechny nalezené shody z posledních 500 událostí.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-6faa26111eb2939f"></a>
### `_InlineMealHistory.new`

**ID:** `SYMBOL-6faa26111eb2939f` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3611`

```dart
const _InlineMealHistory({
    required this.localMealId,
    required this.serverMealId,
    required this.mealName,
    this.vynechatLocalUuid,
  })
```

Přijme identitu pro inline historii.

**Vstupy, výsledek, účinky a meze:** Povinné nullable lokální/serverové ID a název, UUID volitelné. maxRows je pevné 3, nikoli volitelný parametr volání.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-a8287aecc871f788"></a>
### `_InlineMealHistory.createState`

**ID:** `SYMBOL-a8287aecc871f788` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3634`

```dart
State<_InlineMealHistory> createState()
```

Vytvoří nový stav inline historie.

**Vstupy, výsledek, účinky a meze:** Neukládá data do sdílené cache; samostatný Future se spustí až v initState.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-30d903ffed450cfd"></a>
### `_InlineMealHistoryState`

**ID:** `SYMBOL-30d903ffed450cfd` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3638`

```dart
class _InlineMealHistoryState
```

Drží jednorázový výsledek místní historie.

**Vstupy, výsledek, účinky a meze:** Bez didUpdateWidget a obnovy po návratu z detailu. Přestavba widgetu sama neznamená nový dotaz.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-fcf6243e3a28465f"></a>
### `_InlineMealHistoryState.initState`

**ID:** `SYMBOL-fcf6243e3a28465f` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3641`

```dart
void initState()
```

Zahájí jediné automatické načtení inline historie.

**Vstupy, výsledek, účinky a meze:** super.initState a _future=_load(). Výsledek může zůstat starší než pozdější změny deníku.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-0b58aa0920c8a6c6"></a>
### `_InlineMealHistoryState._maLokalniJidlo`

**ID:** `SYMBOL-0b58aa0920c8a6c6` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3647`

```dart
bool get _maLokalniJidlo
```

Testuje kladné lokální ID pro vysvětlení dostupnosti.

**Vstupy, výsledek, účinky a meze:** Null nebo<=0 znamená bez lokální položky; možné shody názvem se přesto mohou zobrazit.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-731e1896ffef5ee2"></a>
### `_InlineMealHistoryState._load`

**ID:** `SYMBOL-731e1896ffef5ee2` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3650`

```dart
Future<List<VyskytJidla>> _load()
```

Vrátí všechny místní shody z posledních 500 událostí.

**Vstupy, výsledek, účinky a meze:** Stejný helper jako carousel, nejprve ID a pak jméno, vyloučí aktuálníUUID. Zde se neořezává na 3 ani 5, to provede zobrazení. Chyby DB přecházejí Future.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-9c13abaf8d1f4bfe"></a>
### `_InlineMealHistoryState._nadpis`

**ID:** `SYMBOL-9c13abaf8d1f4bfe` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3667`

```dart
Widget _nadpis(BuildContext context, ThemeData theme, {int? pocet})
```

Sestaví titulek historie a volitelný počet.

**Vstupy, výsledek, účinky a meze:** Počet v závorce pouze pokud nenull a>0. Jde o počet shod v omezeném místním vzorku, nikoli všechny serverové protokoly. Titulek Historie tohoto jídla bere od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z ARB `mealHistoryOfThisMeal` přes kontext (proto nový parametr `context`), česky beze změny; APK 1.46.2+62 (nainstalované 17. 11. 2026) ho má pevně česky.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-2528e4d3327c22a9"></a>
### `_InlineMealHistoryState.build`

**ID:** `SYMBOL-2528e4d3327c22a9` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3686`

```dart
Widget build(BuildContext context)
```

Vykreslí inline historii z uloženého Future.

**Vstupy, výsledek, účinky a meze:** Theme/lokalizace a FutureBuilder. UI nepolluje data; stavy jsou rozvedeny v builderu.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-0bcbb9bd80993a84"></a>
### `_InlineMealHistoryState.build.@builder:1`

**ID:** `SYMBOL-0bcbb9bd80993a84` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3692`

```dart
(context, snap)
```

Ukáže načítání, důvod nedostupnosti nebo tři řádky.

**Vstupy, výsledek, účinky a meze:** Po dokončení data??[] bez hasError. Bez dat a bez kladného lokálníhoID lokalizovaná nedostupnost; jinak prázdná hláška nebo první 3. Počet bere celý seznam, případně ukáže vysvětlení shody názvem a tlačítko grafu. Text Zobrazit vše(N) neodstraňuje default 5v následném carouselu. Prázdnou hlášku a popisek tlačítka grafu (se všemi N nebo bez počtu) bere od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z ARB (`mealNoOccurrencesYet`, `mealShowAllWithChart`, `mealShowWithChart`) v jazyce aplikace, česky beze změny; APK 1.46.2+62 (nainstalované 17. 11. 2026) je má pevně česky. Titulek předává `_nadpis(context, …)`.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-6b6a1413ee138029"></a>
### `_InlineMealHistoryState.build.@builder:1.@any:1`

**ID:** `SYMBOL-6b6a1413ee138029` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3744`

```dart
(v)
```

Zjistí, zda má seznam alespoň jednu shodu jen názvem.

**Vstupy, výsledek, účinky a meze:** Testuje jenPodleNazvu nad celým načteným seznamem, i když takový řádek není mezi prvními 3. Slouží k zobrazení společného vysvětlení.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-49758a1a17812228"></a>
### `_InlineMealHistoryState.build.@builder:1.@onPressed:1`

**ID:** `SYMBOL-49758a1a17812228` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3756`

```dart
()
```

Otevře grafickou historii z inline sekce.

**Vstupy, výsledek, účinky a meze:** Push MaterialPageRoute, bez čekání a následné obnovy dat. Nepředává zvýšený počet výskytů.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-5c884d452102f0d1"></a>
### `_InlineMealHistoryState.build.@builder:1.@onPressed:1.@builder:1`

**ID:** `SYMBOL-5c884d452102f0d1` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3760`

```dart
(_)
```

Vytvoří carousel z inline identity.

**Vstupy, výsledek, účinky a meze:** Předá ID, název a UUID, ale maxOccurrences nechá 5. Zobrazit vše s počtem větším než 5 proto neznamená všechny vyčíslené shody.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-ff1ca489b5be5e41"></a>
### `_InlineMealHistoryState._row`

**ID:** `SYMBOL-ff1ca489b5be5e41` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3787`

```dart
Widget _row(BuildContext context, VyskytJidla v)
```

Ukáže datum, čas, množství a případný štítek jednoho výskytu.

**Vstupy, výsledek, účinky a meze:** Datum převádí UTC→local, údaje o porci bere ze záznamu (množství přes `desetinnaCarkaVTextuUi`, mimo en s desetinnou čárkou). Klepnutí otevře jediný detail výskytu. Bez změny přiřazení historie.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-730a031db6ed0d0a"></a>
### `_InlineMealHistoryState._row.@onTap:1`

**ID:** `SYMBOL-730a031db6ed0d0a` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3795`

```dart
()
```

Otevře konkrétní výskyt jídla.

**Vstupy, výsledek, účinky a meze:** Navigator.push MaterialPageRoute s původním záznamem. Nepočítá dávku a neobnovuje _future po návratu.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-a4ba9ba9fa58adfa"></a>
### `_InlineMealHistoryState._row.@onTap:1.@builder:1`

**ID:** `SYMBOL-a4ba9ba9fa58adfa` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3799`

```dart
(_)
```

Předá záznam do stránky jednoho výskytu.

**Vstupy, výsledek, účinky a meze:** MealOccurrencePage(occurrence:e), bez nového dotazu této vrstvy.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-0813e50ba8a8ab10"></a>
### `_StitekPodleNazvu`

**ID:** `SYMBOL-0813e50ba8a8ab10` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3830`

```dart
class _StitekPodleNazvu
```

Odliší pomocnou shodu jména od shody identity.

**Vstupy, výsledek, účinky a meze:** Sdílený štítek pro inline i carousel; vysvětluje, že může jít o jiné jídlo stejného názvu.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-89890489c0d3d0fc"></a>
### `_StitekPodleNazvu.new`

**ID:** `SYMBOL-89890489c0d3d0fc` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3833`

```dart
const _StitekPodleNazvu({required this.text})
```

Přijme lokalizovaný text štítku.

**Vstupy, výsledek, účinky a meze:** Povinný text, žádné vlastní vyhodnocení shody.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-f0eed642cc9d2464"></a>
### `_StitekPodleNazvu.build`

**ID:** `SYMBOL-f0eed642cc9d2464` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3837`

```dart
Widget build(BuildContext context)
```

Vykreslí štítek v barvách aktuálního tématu.

**Vstupy, výsledek, účinky a meze:** Klíč stitek_podle_nazvu, zaoblený secondaryContainer a předaný text. Statická kontrola bez renderu.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-d8d047f0b528ee8e"></a>
### `_MissingInputsBox`

**ID:** `SYMBOL-d8d047f0b528ee8e` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3856`

```dart
class _MissingInputsBox
```

Převede serverové chybějící podklady na nápovědu.

**Vstupy, výsledek, účinky a meze:** Pouze informace a odkaz do profilu; nic nepočítá, neukládá a nevyplňuje za uživatele.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-a411caba8c2e01a1"></a>
### `_MissingInputsBox.new`

**ID:** `SYMBOL-a411caba8c2e01a1` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3867`

```dart
const _MissingInputsBox({required this.state})
```

Přijme stav NoData pro nápovědu.

**Vstupy, výsledek, účinky a meze:** Povinný BolusCalcNoData; jednotlivé potřeby čte build z jeho getterů/seznamu.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-9891cb25a3b7888a"></a>
### `_MissingInputsBox.build`

**ID:** `SYMBOL-9891cb25a3b7888a` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3871`

```dart
Widget build(BuildContext context)
```

Sestaví odrážky pro ICR, ISF, sacharidy a historii.

**Vstupy, výsledek, účinky a meze:** Pořadí pevné, neznámé kódy nemají text; bez známých položek SizedBox.shrink. Tlačítko profilu jen pokud canFixInProfile. Pevný text historie zmiňuje 3 úspěšné záznamy; přesný současný serverový výběr popisuje samostatná kapitola historie.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-01a8f235a0e52a11"></a>
### `_MissingInputsBox.build.@onPressed:1`

**ID:** `SYMBOL-01a8f235a0e52a11` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3942`

```dart
()
```

Zavře kartu a otevře pacientský profil.

**Vstupy, výsledek, účinky a meze:** GoRouter získá před Navigator.pop, potom push /profile. Sám nedoplňuje profil, nepotvrzuje ani automaticky znovu neotevře dávkovou kartu.

**Souvislosti:** [Karta návrhu](../../technika/karta-navrhu.md) propojuje [řídicí Cubit](kalkulacka-rizeni.md), [API model](kalkulacka-mobilni-kontrakt.md), [rozpis](rozpis-davky.md) a [historii](historie-jidla.md). Čtenářský [návod](../../uzivatel/karta-navrhu.md) odlišuje přijetí od skutečné dávky. Verze určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-c95766266beebee6"></a>
### `_jazyk`

**ID:** `SYMBOL-c95766266beebee6` · **Zdroj:** `mobile/lib/presentation/widgets/meal_insight_card.dart:62–63`. Statické čtení 29. 10. 2026; současné tělo nebylo spuštěno.

Signatura: `String _jazyk(BuildContext context)`

**Účel:** Získá jazyk obrazovky pro číselné popisky dávkové karty.

**Vstupy a předpoklady:** Platný Flutter BuildContext.

**Výstup:** Locale.languageCode nebo en, když lokalizace chybí.

**Postup:** Localizations.maybeLocaleOf(context)?.languageCode ?? en; kód dále neupravuje ani nepřekládá.

**Vedlejší účinky:** Čte závislost lokalizace v kontextu; žádný zápis.

**Chyby a meze:** Nezachytává chyby neplatného kontextu. Volba jazyka nepřevádí jednotku a nepřekládá celé věty.

**Souvislosti a skuteční volající:** Číselné řádky korekce/historie/pizza/pojistek, hlavní a EatCarbs box i rovnice MealInsightCard.

**Čas a souběh:** Synchronní návrat bez hodin, čekání nebo vlastního sdíleného stavu; žádná nová runtime zkouška.

[Číselné zobrazení a příklady](../../technika/zobrazeni-cisel.md) · [Evidence vydání](../../zmeny/vydani.md).

