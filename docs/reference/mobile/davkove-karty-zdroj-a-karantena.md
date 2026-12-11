# Dávkové karty: zdroj glykémie a karanténní upozornění

[Rozcestník](../README.md) · [Technické souvislosti](../../technika/davkove-karty-zdroj-a-karantena.md) · [Návrh k jídlu](../../uzivatel/jidlo-a-navrh.md#zdroj-glykemie-a-davky-v-karantene) · [Korekce](../../uzivatel/korekce.md#zdroj-glykemie-a-davky-v-karantene)

Tato reference individuálně vysvětluje 37 pojmenovaných deklarací a 8 anonymních rolí uvnitř dvou widgetových souborů. Anonymní role mají stabilní evidenční identitu podle místa volání; nejde o nové pojmenované funkce zdrojového kódu. Celé oba soubory byly přečteny staticky; aplikace, widgety, DB ani zařízení se nespouštěly. Stav konkrétního vydání popisuje [evidence vydání](../../zmeny/vydani.md).

**Vzhled podle stavu aplikace:** Ve vydaném APK 1.44.0+58 (nainstalováno 6. 11. 2026) už existuje volba Tmavý / Světlý / Podle systému, a varování karantény dávek v něm už mění barvu textu podle režimu: v tmavém jantarová #FBBF24 zadaná v kódu, ve světlém tmavá jantarová `gb.warn` z tématu. Podklad #33FBBF24 je zadaný v kódu, stejný v obou režimech. V repozitáři, v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 a v novějších, včetně APK 1.46.2+62 nainstalovaného 17. 11. 2026, dostaly tytéž hodnoty jen pojmenované tokeny (commit `481c51fa1`), takže se vzhled nemění v žádném režimu. Jantarový text v tmavém režimu (#FBBF24) a světlejší podklad mají tokeny `SemanticColors.iobVarovaniJantar` a `iobVarovaniJantarPodklad` se stejnou hodnotou; ve světlém režimu bere text tmavou jantarovou `gb.warn` jako už v 1.44.0+58. Výpočet dávky, vstupy, zaokrouhlení, jednotky, výchozí hodnoty ani texty hodnot se tím nemění; jde jen o vzhled. Repozitář hlídá test [`mobile/test/core/theme/p5c_nula_barev_natvrdo_2026_11_10_test.dart`](../testy/mobil-barvy-z-tematu-rucni-glykemie-metadata-darovani-skener-texty-a-id-aplikace.md#symbol-cea14343a4a14d47) (v `lib/` mimo téma žádné barvy natvrdo kromě zdůvodněných výjimek); tato dokumentace ho nespouštěla a vzhled na telefonu neověřovala.

- [`KarantenaDavkyStav`](#symbol-482f3e112e1f97cd)
- [`kLimitNacitaniKaranteny`](#symbol-24b3856769f2047e)
- [`stavKaranteneDavek`](#symbol-d728117c5d324f1e)
- [`KarantenaDavkyIobVarovani`](#symbol-8d403167849426ce)
- [`KarantenaDavkyIobVarovani.new`](#symbol-77b0e3030eb44862)
- [`KarantenaDavkyIobVarovani.createState`](#symbol-c7ec13f7d8fb32b0)
- [`_KarantenaDavkyIobVarovaniState`](#symbol-24972e6a665d815c)
- [`_KarantenaDavkyIobVarovaniState.initState`](#symbol-d3350bcf436bca7d)
- [`_KarantenaDavkyIobVarovaniState.initState.@Timer:1`](#symbol-d992d152bbca65d3)
- [`_KarantenaDavkyIobVarovaniState.initState.@Timer:1.@setState:1`](#symbol-b84c8fda2709429b)
- [`_KarantenaDavkyIobVarovaniState.dispose`](#symbol-57fd78158887c622)
- [`_KarantenaDavkyIobVarovaniState._zDb`](#symbol-6c50ea12faeae1e7)
- [`_KarantenaDavkyIobVarovaniState._nacti`](#symbol-cb037dcf8c094437)
- [`_KarantenaDavkyIobVarovaniState._nacti.@setState:1`](#symbol-f2ff1944b1953124)
- [`_KarantenaDavkyIobVarovaniState.build`](#symbol-08df1026aa624c3b)
- [`kZdrojGlykemieGlukometr`](#symbol-61d855b7296a78c9)
- [`kLimitNacitaniZdroje`](#symbol-bfb3d4047e8a0f58)
- [`DruhZdrojeGlykemie`](#symbol-abcba5f2ead2f9ce)
- [`druhZdrojeGlykemie`](#symbol-0fdbb2c9886f00bb)
- [`vyberZdrojGlykemieKarty`](#symbol-ccd419a9b94fd154)
- [`ruzneZdrojeGlykemieKarty`](#symbol-d632fee939b1c8f8)
- [`_zdrojePodleZarizeni`](#symbol-7584037a486aca07)
- [`_zdrojePodleZarizeni.@putIfAbsent:1`](#symbol-27c5fbc38ae5bd05)
- [`ZdrojGlykemieDavkyRadek`](#symbol-c831b353a4f0e52e)
- [`ZdrojGlykemieDavkyRadek.new`](#symbol-ff726599f8147b7f)
- [`ZdrojGlykemieDavkyRadek.createState`](#symbol-5c3abf38a27e2eb2)
- [`_ZdrojGlykemieDavkyRadekState`](#symbol-4689b15be1dcc053)
- [`_ZdrojGlykemieDavkyRadekState.initState`](#symbol-9b3f84a19b2dbc9c)
- [`_ZdrojGlykemieDavkyRadekState.didUpdateWidget`](#symbol-f2d704a26f7e7e84)
- [`_ZdrojGlykemieDavkyRadekState._nacti`](#symbol-d9dab7ac5ea06f45)
- [`_ZdrojGlykemieDavkyRadekState._nacti.@setState:1`](#symbol-80abc336a555518a)
- [`_ZdrojGlykemieDavkyRadekState.build`](#symbol-0de447f77e0b10a4)
- [`ZdrojGlykemieKartyDavky`](#symbol-218f0a1554c520a2)
- [`ZdrojGlykemieKartyDavky.new`](#symbol-d977353c890a838e)
- [`ZdrojGlykemieKartyDavky.createState`](#symbol-09e43bc81a297e4c)
- [`_ZdrojGlykemieKartyDavkyState`](#symbol-af0daf5c780b3818)
- [`_ZdrojGlykemieKartyDavkyState.initState`](#symbol-0b0a10664309410a)
- [`_ZdrojGlykemieKartyDavkyState.didUpdateWidget`](#symbol-b9238d1adceba404)
- [`_ZdrojGlykemieKartyDavkyState.dispose`](#symbol-b19c9966fe338457)
- [`_ZdrojGlykemieKartyDavkyState._zDb`](#symbol-bd7bae26624c5710)
- [`_ZdrojGlykemieKartyDavkyState._zjisti`](#symbol-af79f6915e61ab9f)
- [`_ZdrojGlykemieKartyDavkyState._zjisti.@Timer:1`](#symbol-2926d0cb43602523)
- [`_ZdrojGlykemieKartyDavkyState._zjisti.@Timer:1.@setState:1`](#symbol-743c04eafd5d6f55)
- [`_ZdrojGlykemieKartyDavkyState._zjisti.@setState:1`](#symbol-7fbb534af2318398)
- [`_ZdrojGlykemieKartyDavkyState.build`](#symbol-a48f7bea822c55d6)

<a id="symbol-482f3e112e1f97cd"></a>
## `KarantenaDavkyStav`

`SYMBOL-482f3e112e1f97cd` · `enum` · `mobile/lib/presentation/widgets/karantena_davky_iob_varovani.dart:27` · rozsah 27–36

```dart
enum KarantenaDavkyStav
```

**Účel:** Rozliší tři prezentační stavy karanténního řádku.

**Vstupy a defaulty:** Hodnoty nic, davky a nevime; žádný číselný výpočet.

**Výsledek:** Hodnota enum, kterou čte build.

**Postup a větve:** nic je načítání nebo nula; davky je kladný počet; nevime je záporný výsledek.

**Možné účinky při volání:** Pouze zobrazení; nepřepočítává dávku, nemění IOB, záznamy ani vstupy kalkulačky.

**Chyby a meze:** Samotný enum nerozlišuje načítání od doložené nuly a nic nedokládá o úplnosti DB.

**Volající a souvislosti:** stavKaranteneDavek → _KarantenaDavkyIobVarovaniState.build.

**Čas a souběh:** Synchronní typ bez vlastních hodin.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-24b3856769f2047e"></a>
## `kLimitNacitaniKaranteny`

`SYMBOL-24b3856769f2047e` · `constant` · `mobile/lib/presentation/widgets/karantena_davky_iob_varovani.dart:39` · rozsah 39–39

```dart
const Duration kLimitNacitaniKaranteny = Duration(seconds: 3)
```

**Účel:** Omezí dobu skrytého čekání na počet.

**Vstupy a defaulty:** Konstanta Duration 3 sekundy.

**Výsledek:** Doba jednorázového Timeru initState.

**Postup a větve:** Po uplynutí se nehotový stav přepne na nevíme.

**Možné účinky při volání:** Pouze zobrazení; nepřepočítává dávku, nemění IOB, záznamy ani vstupy kalkulačky.

**Chyby a meze:** Nejde o timeout zrušující databázový Future ani o šestihodinové stáří dávky.

**Volající a souvislosti:** initState a jeho Timer.

**Čas a souběh:** Čas se měří od vytvoření stavu widgetu.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-d728117c5d324f1e"></a>
## `stavKaranteneDavek`

`SYMBOL-d728117c5d324f1e` · `function` · `mobile/lib/presentation/widgets/karantena_davky_iob_varovani.dart:42` · rozsah 42–46

```dart
KarantenaDavkyStav stavKaranteneDavek(int? pocet)
```

**Účel:** Převede počet na stav řádku.

**Vstupy a defaulty:** pocet: int?, povinný poziční; null je načítání, 0 prázdno, libovolné záporné číslo neznámý stav.

**Výsledek:** KarantenaDavkyStav.nic / nevime / davky.

**Postup a větve:** Nejprve null nebo 0 → nic; poté pocet < 0 → nevime; zbytek → davky.

**Možné účinky při volání:** Čistá synchronní funkce bez IO.

**Chyby a meze:** Záporné číslo není záporný počet dávek; výsledek null není potvrzená nula.

**Volající a souvislosti:** build karanténního widgetu.

**Čas a souběh:** Nemá vlastní čas ani vedlejší stav.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-8d403167849426ce"></a>
## `KarantenaDavkyIobVarovani`

`SYMBOL-8d403167849426ce` · `class` · `mobile/lib/presentation/widgets/karantena_davky_iob_varovani.dart:50` · rozsah 50–59

```dart
class KarantenaDavkyIobVarovani extends StatefulWidget
```

**Účel:** Umístí samostatné informativní varování k IOB.

**Vstupy a defaulty:** nactiPocet: Future\<int> Function()?, default null; null použije DB. key je volitelný zděděný klíč.

**Výsledek:** StatefulWidget a jeho vlastní stav.

**Postup a větve:** Uchovává pouze loader a vytvoří stav; samotný widget nic nenačítá.

**Možné účinky při volání:** Pouze zobrazení; nepřepočítává dávku, nemění IOB, záznamy ani vstupy kalkulačky.

**Chyby a meze:** Loader může vrátit záporné číslo nebo vyhodit chybu; zpracuje je stav, nikoli konstruktor.

**Volající a souvislosti:** MealInsightCard v doložených větvích a běžný návrh _Navrh na stránce Korekce; úplná místa vložení shrnuje technická kapitola.

**Čas a souběh:** Načtení jednou při initState; soubor nemá DB stream, periodickou obnovu ani didUpdateWidget.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-77b0e3030eb44862"></a>
## `KarantenaDavkyIobVarovani.new`

`SYMBOL-77b0e3030eb44862` · `constructor` · `mobile/lib/presentation/widgets/karantena_davky_iob_varovani.dart:51` · rozsah 51–51

```dart
const KarantenaDavkyIobVarovani({super.key, this.nactiPocet})
```

**Účel:** Vytvoří konfiguraci karanténního řádku.

**Vstupy a defaulty:** key: Key?, nepovinný bez explicitního defaultu (null); nactiPocet: Future\<int> Function()?, nepovinný default null.

**Výsledek:** Nová konstanta nebo instance widgetu s předanými hodnotami.

**Postup a větve:** Předá key rodiči a uloží nactiPocet.

**Možné účinky při volání:** Bez IO a bez spuštění loaderu.

**Chyby a meze:** Nevyhodnocuje správnost počtu ani nezaručuje DB dostupnost.

**Volající a souvislosti:** MealInsightCard v doložených větvích a běžný návrh _Navrh na stránce Korekce; úplná místa vložení shrnuje technická kapitola.

**Čas a souběh:** Loader je později zvolen až v _nacti.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-c7ec13f7d8fb32b0"></a>
## `KarantenaDavkyIobVarovani.createState`

`SYMBOL-c7ec13f7d8fb32b0` · `method` · `mobile/lib/presentation/widgets/karantena_davky_iob_varovani.dart:57` · rozsah 57–58

```dart
State<KarantenaDavkyIobVarovani> createState()
```

**Účel:** Vytvoří stav jednoho vykresleného widgetu.

**Vstupy a defaulty:** Bez vstupních parametrů; používá aktuální instanci a její pole.

**Výsledek:** Nový _KarantenaDavkyIobVarovaniState.

**Postup a větve:** Přímá konstrukce stavu.

**Možné účinky při volání:** Bez vlastního DB čtení.

**Chyby a meze:** Načítání zahájí až životní cyklus initState.

**Volající a souvislosti:** Flutter StatefulWidget lifecycle.

**Čas a souběh:** Pro konkrétní připojený widget.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-24972e6a665d815c"></a>
## `_KarantenaDavkyIobVarovaniState`

`SYMBOL-24972e6a665d815c` · `class` · `mobile/lib/presentation/widgets/karantena_davky_iob_varovani.dart:61` · rozsah 59–135

```dart
class _KarantenaDavkyIobVarovaniState extends State<KarantenaDavkyIobVarovani>
```

**Účel:** Drží výsledek jednorázového čtení a hlídá dlouhé čekání.

**Vstupy a defaulty:** _pocet: int?, zprvu null; _limit: Timer?, zprvu null; widget poskytuje nepovinný loader.

**Výsledek:** Skrytý řádek nebo žluté varování s počtem či neznámým stavem.

**Postup a větve:** initState spustí timer i loader; _nacti výsledek uloží; build převede stav a použije lokalizaci.

**Možné účinky při volání:** Pouze zobrazení; nepřepočítává dávku, nemění IOB, záznamy ani vstupy kalkulačky. Čte lokální DB a píše pouze svůj stav UI.

**Chyby a meze:** Neregistrovaná DB vrací 0; skutečná chyba čtení -1. Po dispose se setState nevolá.

**Volající a souvislosti:** Vlastní widget, AppDatabase.pocetDavekVKaranteneMladsich, kIobWarningWindow.

**Čas a souběh:** Timer 3 s; databázový Future není rušen; pozdní odpověď může nahradit nevíme.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-d3350bcf436bca7d"></a>
## `_KarantenaDavkyIobVarovaniState.initState`

`SYMBOL-d3350bcf436bca7d` · `method` · `mobile/lib/presentation/widgets/karantena_davky_iob_varovani.dart:70` · rozsah 70–78

```dart
void initState()
```

**Účel:** Spustí jednorázové načtení a čekací pojistku.

**Vstupy a defaulty:** Bez vstupních parametrů; používá aktuální instanci a její pole.

**Výsledek:** void; běží Timer a neawaitované _nacti.

**Postup a větve:** super.initState; Timer(3 s); unawaited(_nacti()).

**Možné účinky při volání:** Vytvoří timer a asynchronní čtení.

**Chyby a meze:** Timer jen přepne stav, nezruší Future. Tato metoda sama nedělá opakované čtení.

**Volající a souvislosti:** Flutter lifecycle; _nacti; vlastní Timer role.

**Čas a souběh:** Jednou pro životnost připojeného stavu.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-d992d152bbca65d3"></a>
## `_KarantenaDavkyIobVarovaniState.initState.@Timer:1`

`SYMBOL-d992d152bbca65d3` · `callback` · `mobile/lib/presentation/widgets/karantena_davky_iob_varovani.dart:72` · rozsah 72–76

Jde o anonymní roli v uvedeném místě volání. Zobrazený prototyp popisuje callback, nikoli pojmenovanou deklaraci.

```dart
() { /* Timer callback, ř. 70–74 */ }
```

**Účel:** Po dlouhém čekání ukáže neznámý počet.

**Vstupy a defaulty:** Uzavírá mounted a _pocet konkrétního stavu.

**Výsledek:** void; případně _pocet = -1 přes setState.

**Postup a větve:** Při !mounted nebo již nenull _pocet skončí; jinak vypíše diagnostiku a nastaví -1.

**Možné účinky při volání:** Pouze debugPrint a UI stav.

**Chyby a meze:** Nezjišťuje příčinu zpoždění a nezastaví loader.

**Volající a souvislosti:** Timer vytvořený v initState.

**Čas a souběh:** Po 3 s, pouze pokud se dosud nevrátil počet.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-b84c8fda2709429b"></a>
## `_KarantenaDavkyIobVarovaniState.initState.@Timer:1.@setState:1`

`SYMBOL-b84c8fda2709429b` · `callback` · `mobile/lib/presentation/widgets/karantena_davky_iob_varovani.dart:75` · rozsah 75–75

Jde o anonymní roli v uvedeném místě volání. Zobrazený prototyp popisuje callback, nikoli pojmenovanou deklaraci.

```dart
() => _pocet = -1
```

**Účel:** Provede synchronní změnu stavu při timeoutu.

**Vstupy a defaulty:** Uzavřené pole _pocet.

**Výsledek:** Přiřadí -1; Flutter používá callback jako void.

**Postup a větve:** Jedno přiřazení.

**Možné účinky při volání:** Pouze stav UI.

**Chyby a meze:** Nemění databázi ani hodnotu IOB.

**Volající a souvislosti:** setState z Timer role.

**Čas a souběh:** Uvnitř již hlídané mounted větve.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-57fd78158887c622"></a>
## `_KarantenaDavkyIobVarovaniState.dispose`

`SYMBOL-57fd78158887c622` · `method` · `mobile/lib/presentation/widgets/karantena_davky_iob_varovani.dart:81` · rozsah 81–84

```dart
void dispose()
```

**Účel:** Uklidí timer při odpojení.

**Vstupy a defaulty:** Bez vstupních parametrů; používá aktuální instanci a její pole.

**Výsledek:** void.

**Postup a větve:** _limit?.cancel(), potom super.dispose().

**Možné účinky při volání:** Zruší čekací timer.

**Chyby a meze:** Neruší již spuštěný loader/Future.

**Volající a souvislosti:** Flutter lifecycle.

**Čas a souběh:** Při ukončení životnosti stavu.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-6c50ea12faeae1e7"></a>
## `_KarantenaDavkyIobVarovaniState._zDb`

`SYMBOL-6c50ea12faeae1e7` · `method` · `mobile/lib/presentation/widgets/karantena_davky_iob_varovani.dart:86` · rozsah 86–91

```dart
static Future<int> _zDb()
```

**Účel:** Načte počet přes registrovanou místní DB.

**Vstupy a defaulty:** Bez explicitních parametrů. Statická metoda čte GetIt.instance a registrovanou AppDatabase; nepoužívá widget ani instanční pole stavu.

**Výsledek:** Future\<int>: počet, -1 od DB nebo 0 při chybějící registraci.

**Postup a větve:** GetIt.instance; bez AppDatabase registrace return 0; jinak pocetDavekVKaranteneMladsich(kIobWarningWindow).

**Možné účinky při volání:** Pouze DB čtení.

**Chyby a meze:** Větev bez DB je explicitní 0, nikoli -1. Případné další výjimky zpracuje _nacti. Přesný SQL filtr má vlastní AppDb kartu.

**Volající a souvislosti:** _nacti jako výchozí loader; sdílená konstanta 6 h v pen_unknown_dose_store.dart:32.

**Čas a souběh:** Počet podle okamžiku DB dotazu; soubor neodebírá změny.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-cb037dcf8c094437"></a>
## `_KarantenaDavkyIobVarovaniState._nacti`

`SYMBOL-cb037dcf8c094437` · `method` · `mobile/lib/presentation/widgets/karantena_davky_iob_varovani.dart:93` · rozsah 93–103

```dart
Future<void> _nacti()
```

**Účel:** Získá počet a zveřejní jej v UI.

**Vstupy a defaulty:** Bez vstupních parametrů; používá aktuální instanci a její pole.

**Výsledek:** Future\<void>; uložené _pocet.

**Postup a větve:** await zvolený nactiPocet nebo _zDb; catch → -1; zruší timer; pokud mounted setState.

**Možné účinky při volání:** Lokální čtení, debugPrint při výjimce, změna UI.

**Chyby a meze:** Neexistuje periodický retry ani generation guard; initState jej spouští jednou. Pozdní úspěch může nahradit timeout.

**Volající a souvislosti:** initState; injektovaný loader nebo _zDb.

**Čas a souběh:** Po await zkontroluje mounted; Future po dispose stále může doběhnout.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-f2ff1944b1953124"></a>
## `_KarantenaDavkyIobVarovaniState._nacti.@setState:1`

`SYMBOL-f2ff1944b1953124` · `callback` · `mobile/lib/presentation/widgets/karantena_davky_iob_varovani.dart:102` · rozsah 102–102

Jde o anonymní roli v uvedeném místě volání. Zobrazený prototyp popisuje callback, nikoli pojmenovanou deklaraci.

```dart
() => _pocet = pocet
```

**Účel:** Zveřejní dokončené čtení.

**Vstupy a defaulty:** Uzavírá lokální pocet: int a pole _pocet.

**Výsledek:** Přiřazené číslo, použito v UI callbacku jako void.

**Postup a větve:** Jedno přiřazení po mounted podmínce.

**Možné účinky při volání:** Pouze stav UI.

**Chyby a meze:** Neprovádí novou validaci; záporné číslo vyloží později stavKaranteneDavek.

**Volající a souvislosti:** setState z _nacti.

**Čas a souběh:** Také po dřívějším timeoutu.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-08df1026aa624c3b"></a>
## `_KarantenaDavkyIobVarovaniState.build`

`SYMBOL-08df1026aa624c3b` · `method` · `mobile/lib/presentation/widgets/karantena_davky_iob_varovani.dart:106` · rozsah 104–134

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí srozumitelné varování nebo nic.

**Vstupy a defaulty:** context: BuildContext, povinný poziční; _pocet a AppLocalizations v tomto kontextu.

**Výsledek:** SizedBox.shrink při nic nebo bez l10n; jinak žlutý Container s klíčem karantena-davky-iob.

**Postup a větve:** Převede počet; kladný stav použije vzkKarantenaDavkyKarta(pocet,6), neznámý vzkKarantenaDavkyNevime(6).

**Možné účinky při volání:** Pouze sestaví widgety.

**Chyby a meze:** Bez lokalizace se řádek nezobrazí ani při chybě; není to potvrzení nulové karantény.

**Volající a souvislosti:** MealInsightCard v doložených větvích a běžný návrh _Navrh na stránce Korekce; úplná místa vložení shrnuje technická kapitola.

**Čas a souběh:** Build používá aktuální lokální snapshot; sám DB znovu nečte.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-61d855b7296a78c9"></a>
## `kZdrojGlykemieGlukometr`

`SYMBOL-61d855b7296a78c9` · `constant` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:36` · rozsah 36–36

```dart
const String kZdrojGlykemieGlukometr = 'manual'
```

**Účel:** Pojmenuje kód místního ručního měření.

**Vstupy a defaulty:** String manual, bez parametrů.

**Výsledek:** Řetězec pro porovnání source.

**Postup a větve:** Pouze konstanta.

**Možné účinky při volání:** Žádné.

**Chyby a meze:** Nejde o čtečku glukometru ani o nový zdroj CGM.

**Volající a souvislosti:** druhZdrojeGlykemie, _zdrojePodleZarizeni.

**Čas a souběh:** Synchronní hodnota.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-bfb3d4047e8a0f58"></a>
## `kLimitNacitaniZdroje`

`SYMBOL-bfb3d4047e8a0f58` · `constant` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:40` · rozsah 40–40

```dart
const Duration kLimitNacitaniZdroje = Duration(seconds: 3)
```

**Účel:** Omezí dobu prázdného řádku při dohledávání.

**Vstupy a defaulty:** Duration 3 sekundy.

**Výsledek:** Doba Timeru _zjisti.

**Postup a větve:** Pouze konstanta.

**Možné účinky při volání:** Žádné.

**Chyby a meze:** Nejde o hranici čerstvosti měření ani timeout rušící DB čtení.

**Volající a souvislosti:** _zjisti.

**Čas a souběh:** Od spuštění každého nového dotazu.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-abcba5f2ead2f9ce"></a>
## `DruhZdrojeGlykemie`

`SYMBOL-abcba5f2ead2f9ce` · `enum` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:43` · rozsah 43–58

```dart
enum DruhZdrojeGlykemie
```

**Účel:** Rozliší známý senzor, neověřený Syai, glukometr, neznámý kód a nedohledaný údaj.

**Vstupy a defaulty:** senzor, syaiNeovereny, glukometr, neznamy, nevime.

**Výsledek:** Enum pro výběr textu.

**Postup a větve:** Pouze typová sada stavů.

**Možné účinky při volání:** Pouze zobrazení; nepřepočítává dávku, nemění IOB, záznamy ani vstupy kalkulačky.

**Chyby a meze:** neznamy znamená známý neprázdný kód mimo registr; nevime znamená chybějící zdroj.

**Volající a souvislosti:** druhZdrojeGlykemie → build textového řádku.

**Čas a souběh:** Bez vlastního čtení nebo času.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-0fdbb2c9886f00bb"></a>
## `druhZdrojeGlykemie`

`SYMBOL-0fdbb2c9886f00bb` · `function` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:61` · rozsah 61–73

```dart
DruhZdrojeGlykemie druhZdrojeGlykemie({required String? zdroj, required bool svitiVarovaniSyai})
```

**Účel:** Vybere typ textu pro jeden dohledaný kód.

**Vstupy a defaulty:** zdroj: String?, povinný pojmenovaný; svitiVarovaniSyai: bool, povinný pojmenovaný; bez defaultů.

**Výsledek:** Jedna z pěti hodnot enum.

**Postup a větve:** null/empty → nevime; přesné manual → glukometr; chybějící descriptor → neznamy; id syai a aktivní flag → syaiNeovereny; jinak senzor.

**Možné účinky při volání:** Čistá funkce s lokálním čtením statického registru.

**Chyby a meze:** Neprovádí trim, normalizaci case, síťové ověření odesílatele ani kontrolu stáří.

**Volající a souvislosti:** ZdrojGlykemieDavkyRadek.build.

**Čas a souběh:** Synchronní rozhodnutí.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-ccd419a9b94fd154"></a>
## `vyberZdrojGlykemieKarty`

`SYMBOL-ccd419a9b94fd154` · `function` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:83` · rozsah 83–89

```dart
String? vyberZdrojGlykemieKarty(Iterable<({String source, bool isCalibration})> radky, {required bool zGlukometru})
```

**Účel:** Vybere jeden jednoznačný logický zdroj.

**Vstupy a defaulty:** radky: povinný poziční iterable dvojic source/isCalibration; zGlukometru: povinný bool.

**Výsledek:** Jeden reprezentativní raw kód při právě jedné skupině, jinak null.

**Postup a větve:** Deleguje filtrování a seskupení; vrátí z.values.first pouze při length == 1.

**Možné účinky při volání:** Čisté sestavení nové mapy.

**Chyby a meze:** Sama čas ani hodnotu glykémie nesrovnává; správný čas omezuje caller. Seskupení neidentifikuje fyzický kus senzoru.

**Volající a souvislosti:** _zjisti; společný helper _zdrojePodleZarizeni.

**Čas a souběh:** Deterministický výběr podle abecedně prvního raw kódu v logické skupině.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-d632fee939b1c8f8"></a>
## `ruzneZdrojeGlykemieKarty`

`SYMBOL-d632fee939b1c8f8` · `function` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:93` · rozsah 93–103

```dart
List<String> ruzneZdrojeGlykemieKarty(Iterable<({String source, bool isCalibration})> radky, {required bool zGlukometru})
```

**Účel:** Připraví názvy, když čas odpovídá více logickým zdrojům.

**Vstupy a defaulty:** Stejné radky a povinný zGlukometru jako výběr jednoho zdroje.

**Výsledek:** Const prázdný seznam při méně než dvou skupinách; jinak nový abecedně seřazený seznam labelů nebo raw kódů.

**Postup a větve:** Seskupí; každé hodnotě dá registrový label, jinak původní kód; výsledek sort().

**Možné účinky při volání:** Pouze nové kolekce.

**Chyby a meze:** Shodné labely se dále nededuplikují. Neznámý raw kód se použije jako text jen tehdy, pokud zůstane reprezentantem skupiny; prázdný kód by vytvořil prázdnou textovou položku. Seskupení může neznámý kód sloučit při kolizi s registrovým id.

**Volající a souvislosti:** _zjisti a textový řádek viceZdroju.

**Čas a souběh:** Synchronní, bez dotazu do DB.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-7584037a486aca07"></a>
## `_zdrojePodleZarizeni`

`SYMBOL-7584037a486aca07` · `function` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:107` · rozsah 107–126

```dart
Map<String, String> _zdrojePodleZarizeni(Iterable<({String source, bool isCalibration})> radky, {required bool zGlukometru})
```

**Účel:** Sjednotí alternativní kódy registrovaného zdroje.

**Vstupy a defaulty:** radky a povinný režim zGlukometru; typy jako u obou veřejných helperů.

**Výsledek:** Nová mapa logické id → první raw kód.

**Postup a větve:** Pro glukometr ponechá pouze manual (i kdyby isCalibration true). Pro CGM vynechá manual a kalibrace. Kódy seřadí, klíčem je registrové id nebo raw kód; putIfAbsent ponechá první.

**Možné účinky při volání:** Čistá transformace, vstupní iterable neupravuje.

**Chyby a meze:** Názvem zařízení se zde myslí položka registru; nelze z něj zaručit jediný fyzický senzor. Neznámý raw kód se použije jako vlastní klíč, ale může se střetnout s id registrované skupiny; nejde o oddělený prostor klíčů.

**Volající a souvislosti:** vyberZdrojGlykemieKarty a ruzneZdrojeGlykemieKarty.

**Čas a souběh:** Bez času a IO; caller dodává časově vybrané řádky.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-27c5fbc38ae5bd05"></a>
## `_zdrojePodleZarizeni.@putIfAbsent:1`

`SYMBOL-27c5fbc38ae5bd05` · `callback` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:123` · rozsah 123–123

Jde o anonymní roli v uvedeném místě volání. Zobrazený prototyp popisuje callback, nikoli pojmenovanou deklaraci.

```dart
() => k
```

**Účel:** Dodá reprezentativní raw kód pro novou skupinu.

**Vstupy a defaulty:** Uzavírá aktuální k: String.

**Výsledek:** Stejný řetězec k.

**Postup a větve:** Vyhodnotí se jen při dosud neobsazeném klíči.

**Možné účinky při volání:** Pouze vložení do lokální mapy provede putIfAbsent.

**Chyby a meze:** Neověřuje identitu fyzického senzoru.

**Volající a souvislosti:** _zdrojePodleZarizeni.

**Čas a souběh:** V abecedním průchodu kódů.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-c831b353a4f0e52e"></a>
## `ZdrojGlykemieDavkyRadek`

`SYMBOL-c831b353a4f0e52e` · `class` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:133` · rozsah 133–152

```dart
class ZdrojGlykemieDavkyRadek extends StatefulWidget
```

**Účel:** Zobrazí zdroj již dohledaný rodičem.

**Vstupy a defaulty:** zdrojGlykemie: String?, povinný; svitiVarovani: bool?, default null; viceZdroju: List\<String>, default const []; key: Key? default null.

**Výsledek:** Textový StatefulWidget.

**Postup a větve:** Předá konfiguraci vlastnímu stavu; null flag dovolí čtení prefs.

**Možné účinky při volání:** Pouze zobrazení; nepřepočítává dávku, nemění IOB, záznamy ani vstupy kalkulačky.

**Chyby a meze:** Nedohledává samotný čas/DB; předané kolekce konstruktor nekopíruje.

**Volající a souvislosti:** ZdrojGlykemieKartyDavky.build.

**Čas a souběh:** Stav si jednorázově načte flag; bez vlastního prefs streamu.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-ff726599f8147b7f"></a>
## `ZdrojGlykemieDavkyRadek.new`

`SYMBOL-ff726599f8147b7f` · `constructor` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:134` · rozsah 134–139

```dart
const ZdrojGlykemieDavkyRadek({super.key, required this.zdrojGlykemie, this.svitiVarovani, this.viceZdroju = const <String>[]})
```

**Účel:** Uloží konfiguraci textového řádku.

**Vstupy a defaulty:** key: Key? default null; zdrojGlykemie: povinný String?; svitiVarovani: bool? default null; viceZdroju: List\<String> default const empty.

**Výsledek:** Nová konfigurace bez čtení prefs.

**Postup a větve:** Předá key a uloží pole.

**Možné účinky při volání:** Bez IO, bez kopie viceZdroju.

**Chyby a meze:** Null zdroj není automaticky více zdrojů; k tomu jsou třeba aspoň dva názvy.

**Volající a souvislosti:** Rodičovský resolver nebo přímý volající.

**Čas a souběh:** Vyhodnocení textu až ve stavu.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-5c3abf38a27e2eb2"></a>
## `ZdrojGlykemieDavkyRadek.createState`

`SYMBOL-5c3abf38a27e2eb2` · `method` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:150` · rozsah 150–151

```dart
State<ZdrojGlykemieDavkyRadek> createState()
```

**Účel:** Vytvoří stav pro flag Syai.

**Vstupy a defaulty:** Bez vstupních parametrů; používá aktuální instanci a její pole.

**Výsledek:** Nový _ZdrojGlykemieDavkyRadekState.

**Postup a větve:** Přímá konstrukce.

**Možné účinky při volání:** Bez prefs čtení.

**Chyby a meze:** Čtení začíná až initState.

**Volající a souvislosti:** Flutter lifecycle.

**Čas a souběh:** Pro jeden připojený widget.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-4689b15be1dcc053"></a>
## `_ZdrojGlykemieDavkyRadekState`

`SYMBOL-4689b15be1dcc053` · `class` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:154` · rozsah 154–237

```dart
class _ZdrojGlykemieDavkyRadekState extends State<ZdrojGlykemieDavkyRadek>
```

**Účel:** Drží flag výstražného textu a staví výsledný řádek.

**Vstupy a defaulty:** _sviti: bool = false; konfigurace zdroje, seznamu a nepovinného flagu.

**Výsledek:** Běžný text, výstražný Syai text, nebo bez l10n prázdný widget.

**Postup a větve:** Init/aktualizace převezmou explicitní flag nebo načtou prefs; build vybírá lokalizaci a ikonu.

**Možné účinky při volání:** Pouze prefs read/reload a UI stav.

**Chyby a meze:** Nemá polling ani generaci pro souběžná prefs čtení; při chybě čtení ponechá dosavadní _sviti.

**Volající a souvislosti:** ZdrojGlykemieDavkyRadek, SyaiVarovaniStav.svitiVarovani.

**Čas a souběh:** Explicitní flag se přebírá při update; null → null samo nové čtení nezahajuje.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-9b3f84a19b2dbc9c"></a>
## `_ZdrojGlykemieDavkyRadekState.initState`

`SYMBOL-9b3f84a19b2dbc9c` · `method` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:158` · rozsah 158–166

```dart
void initState()
```

**Účel:** Určí počáteční flag varování.

**Vstupy a defaulty:** Bez vstupních parametrů; používá aktuální instanci a její pole.

**Výsledek:** void.

**Postup a větve:** super; nenull widget.svitiVarovani přímo uloží, jinak unawaited(_nacti()).

**Možné účinky při volání:** Případně zahájí prefs read.

**Chyby a meze:** Nečeká na něj před prvním build; do načtení je výchozí false.

**Volající a souvislosti:** Flutter lifecycle; _nacti.

**Čas a souběh:** Jednou při vytvoření stavu.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-f2d704a26f7e7e84"></a>
## `_ZdrojGlykemieDavkyRadekState.didUpdateWidget`

`SYMBOL-f2d704a26f7e7e84` · `method` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:169` · rozsah 169–178

```dart
void didUpdateWidget(covariant ZdrojGlykemieDavkyRadek oldWidget)
```

**Účel:** Sladí stav po změně konfigurace rodičem.

**Vstupy a defaulty:** oldWidget: povinný předchozí widget; nové hodnoty jsou v widget.

**Výsledek:** void, případně nové _sviti nebo prefs read.

**Postup a větve:** Nenull nový flag odlišný od _sviti převezme; jinak přechod nenull→null vyvolá _nacti.

**Možné účinky při volání:** Pouze vlastní stav nebo načtení prefs.

**Chyby a meze:** Sama změna zdroje ani setrvání null→null nové prefs čtení nespouští. Běžící staré čtení nemá generation guard.

**Volající a souvislosti:** Flutter update lifecycle.

**Čas a souběh:** Změna _sviti přímo v lifecycle; další build zajišťuje framework.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-d9dab7ac5ea06f45"></a>
## `_ZdrojGlykemieDavkyRadekState._nacti`

`SYMBOL-d9dab7ac5ea06f45` · `method` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:180` · rozsah 180–189

```dart
Future<void> _nacti()
```

**Účel:** Načte uložený stav Syai varování.

**Vstupy a defaulty:** Bez parametrů; SharedPreferences instance.

**Výsledek:** Future\<void>; případně aktualizovaný _sviti.

**Postup a větve:** getInstance → reload → SyaiVarovaniStav.svitiVarovani; pokud mounted a změna, setState. Catch vše ignoruje.

**Možné účinky při volání:** Čte/reloaduje prefs a mění UI.

**Chyby a meze:** Při chybě zachová dosavadní flag, na první cestě false. Neprovádí nové ověření odesílatele a nemá generation guard.

**Volající a souvislosti:** initState a update nenull→null.

**Čas a souběh:** Po await hlídá mounted, nikoli aktuální platnost explicitního flagu.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-80abc336a555518a"></a>
## `_ZdrojGlykemieDavkyRadekState._nacti.@setState:1`

`SYMBOL-80abc336a555518a` · `callback` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:185` · rozsah 185–185

Jde o anonymní roli v uvedeném místě volání. Zobrazený prototyp popisuje callback, nikoli pojmenovanou deklaraci.

```dart
() => _sviti = sviti
```

**Účel:** Zveřejní přečtený flag.

**Vstupy a defaulty:** Uzavřený lokální bool sviti.

**Výsledek:** Přiřadí _sviti.

**Postup a větve:** Jedno přiřazení.

**Možné účinky při volání:** Pouze UI stav.

**Chyby a meze:** Volání už hlídá mounted a rozdíl hodnot; samo nemá další guard.

**Volající a souvislosti:** setState z prefs loaderu.

**Čas a souběh:** Synchronní callback po dokončeném čtení.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-0de447f77e0b10a4"></a>
## `_ZdrojGlykemieDavkyRadekState.build`

`SYMBOL-0de447f77e0b10a4` · `method` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:192` · rozsah 192–236

```dart
Widget build(BuildContext context)
```

**Účel:** Sestaví přesný zdrojový řádek a jeho barvu.

**Vstupy a defaulty:** context: povinný BuildContext; zdrojGlykemie, viceZdroju, _sviti.

**Výsledek:** Prázdno bez l10n; jinak Row s ikonou a lokalizovaným Text.

**Postup a větve:** Při nevime a seznamu délky >1 použije víc zdrojů; jinak switch všech pěti druhů. Žlutá a warning ikona jen pro syaiNeovereny; ostatní sensors a `gb.text2`.

**Možné účinky při volání:** Pouze vykreslení.

**Chyby a meze:** Neznámý kód je uveden doslova. Více zdrojů není dostupné, pokud druh není nevime. Známý registrový název neznamená čerstvost ani důvěryhodnost hodnoty.

**Volající a souvislosti:** druhZdrojeGlykemie a lokalizační klíče; hodnota key syai-zdroj-davky nebo zdroj-glykemie-davky.

**Čas a souběh:** Build nečte DB ani prefs.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-218f0a1554c520a2"></a>
## `ZdrojGlykemieKartyDavky`

`SYMBOL-218f0a1554c520a2` · `class` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:244` · rozsah 244–263

```dart
class ZdrojGlykemieKartyDavky extends StatefulWidget
```

**Účel:** Dohledá source právě zobrazeného měření a vloží textový řádek.

**Vstupy a defaulty:** casMereni: DateTime a zGlukometru: bool povinné; nactiRadky: Future<List<({String source, bool isCalibration})>> Function(DateTime)?, default null; svitiVarovani: bool?, default null; key: Key? default null.

**Výsledek:** StatefulWidget resolveru.

**Postup a větve:** Předá konfiguraci vlastnímu stavu; null loader použije DAO.

**Možné účinky při volání:** Pouze zobrazení; nepřepočítává dávku, nemění IOB, záznamy ani vstupy kalkulačky. Výchozí cesta čte pouze lokální DB.

**Chyby a meze:** Neurčuje, která glykémie má být použita pro dávku; tu již vybral rodič.

**Volající a souvislosti:** MealInsightCard v doložených větvích a běžný návrh _Navrh na stránce Korekce; úplná místa vložení shrnuje technická kapitola.

**Čas a souběh:** Při změně času nebo režimu nový dotaz; DB aktualizace sama není odbíraná streamem.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-d977353c890a838e"></a>
## `ZdrojGlykemieKartyDavky.new`

`SYMBOL-d977353c890a838e` · `constructor` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:245` · rozsah 245–251

```dart
const ZdrojGlykemieKartyDavky({super.key, required this.casMereni, required this.zGlukometru, this.nactiRadky, this.svitiVarovani})
```

**Účel:** Uloží vstupní čas a režim pro resolver.

**Vstupy a defaulty:** key: Key? default null; povinné casMereni DateTime, zGlukometru bool; nactiRadky nepovinný loader default null; svitiVarovani bool? default null.

**Výsledek:** Konfigurace resolveru.

**Postup a větve:** Pouhé přiřazení polí.

**Možné účinky při volání:** Bez IO a bez spouštění Future.

**Chyby a meze:** Neověřuje čerstvost času ani shodu s číselnou glykémií.

**Volající a souvislosti:** MealInsightCard v doložených větvích a běžný návrh _Navrh na stránce Korekce; úplná místa vložení shrnuje technická kapitola.

**Čas a souběh:** Čtení zahájí až initState.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-09e43bc81a297e4c"></a>
## `ZdrojGlykemieKartyDavky.createState`

`SYMBOL-09e43bc81a297e4c` · `method` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:261` · rozsah 261–262

```dart
State<ZdrojGlykemieKartyDavky> createState()
```

**Účel:** Vytvoří samostatný stav dohledávání.

**Vstupy a defaulty:** Bez vstupních parametrů; používá aktuální instanci a její pole.

**Výsledek:** Nový _ZdrojGlykemieKartyDavkyState.

**Postup a větve:** Přímá konstrukce.

**Možné účinky při volání:** Bez IO.

**Chyby a meze:** Neprovádí výběr měření.

**Volající a souvislosti:** Flutter lifecycle.

**Čas a souběh:** Pro jednu instanci ve stromu.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-af0daf5c780b3818"></a>
## `_ZdrojGlykemieKartyDavkyState`

`SYMBOL-af0daf5c780b3818` · `class` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:265` · rozsah 265–355

```dart
class _ZdrojGlykemieKartyDavkyState extends State<ZdrojGlykemieKartyDavky>
```

**Účel:** Řídí asynchronní dohledání a odmítne starší odpovědi.

**Vstupy a defaulty:** _zdroj nullable; _vice const empty; _hotovo false; _limit nullable Timer; _dotaz = 0.

**Výsledek:** Skryto během čekání, potom ZdrojGlykemieDavkyRadek.

**Postup a větve:** Každý dotaz zvýší generaci; Timer a výsledek kontrolují stejnou generaci; jen aktuální výsledek zveřejní source a seznam.

**Možné účinky při volání:** Pouze DB read a vlastní stav.

**Chyby a meze:** Generation guard neukončuje starý Future a není účetní epochou. Změna loaderu samotného nespustí nový dotaz.

**Volající a souvislosti:** Resolver widget a jeho lifecycle metody.

**Čas a souběh:** Timer 3 s na každý dotaz; pozdní aktuální odpověď nahrazuje nevíme.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-0b0a10664309410a"></a>
## `_ZdrojGlykemieKartyDavkyState.initState`

`SYMBOL-0b0a10664309410a` · `method` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:278` · rozsah 278–281

```dart
void initState()
```

**Účel:** Zahájí první dotaz.

**Vstupy a defaulty:** Bez vstupních parametrů; používá aktuální instanci a její pole.

**Výsledek:** void; běžící _zjisti.

**Postup a větve:** super; unawaited(_zjisti()).

**Možné účinky při volání:** Asynchronní lokální čtení.

**Chyby a meze:** Bez synchronního čekání na výsledek.

**Volající a souvislosti:** Flutter lifecycle.

**Čas a souběh:** Jednou při vytvoření stavu.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-b9238d1adceba404"></a>
## `_ZdrojGlykemieKartyDavkyState.didUpdateWidget`

`SYMBOL-b9238d1adceba404` · `method` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:284` · rozsah 284–291

```dart
void didUpdateWidget(covariant ZdrojGlykemieKartyDavky oldWidget)
```

**Účel:** Obnoví lookup při změně použitého měření.

**Vstupy a defaulty:** oldWidget: předchozí konfigurace; nové hodnoty v widget.

**Výsledek:** void, při změně nový dotaz.

**Postup a větve:** Porovná casMereni nebo zGlukometru; při změně _hotovo=false a unawaited(_zjisti()).

**Možné účinky při volání:** Zahájí nové čtení a skryje starý řádek.

**Chyby a meze:** Samotná změna nactiRadky nebo svitiVarovani nový lookup nespustí. Flag se ale předává textovému potomkovi při build.

**Volající a souvislosti:** Flutter lifecycle.

**Čas a souběh:** Nová generace až uvnitř _zjisti; staré odpovědi jsou odmítnuty.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-b19c9966fe338457"></a>
## `_ZdrojGlykemieKartyDavkyState.dispose`

`SYMBOL-b19c9966fe338457` · `method` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:294` · rozsah 294–297

```dart
void dispose()
```

**Účel:** Uklidí timer resolveru.

**Vstupy a defaulty:** Bez vstupních parametrů; používá aktuální instanci a její pole.

**Výsledek:** void.

**Postup a větve:** _limit?.cancel(); super.dispose().

**Možné účinky při volání:** Zruší Timer.

**Chyby a meze:** Neruší Future. Pozdější dokončení se odmítne přes mounted.

**Volající a souvislosti:** Flutter lifecycle.

**Čas a souběh:** Při odpojení.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-bd7bae26624c5710"></a>
## `_ZdrojGlykemieKartyDavkyState._zDb`

`SYMBOL-bd7bae26624c5710` · `method` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:299` · rozsah 299–311

```dart
static Future<List<({String source, bool isCalibration})>> _zDb(DateTime cas)
```

**Účel:** Vyhledá místní řádky přesně ve stejném čase.

**Vstupy a defaulty:** cas: DateTime, povinný poziční.

**Výsledek:** Future seznamu dvojic source a isCalibration; bez DAO const empty.

**Postup a větve:** GetIt; chybějící DAO → []; jinak getByTimeRange(from:cas,to:cas) a mapování polí. DAO vylučuje isDeleted a má obě časové meze včetně.

**Možné účinky při volání:** Pouze čtení DB, nové dvojice.

**Chyby a meze:** Nevybírá podle shodné hodnoty mmol/l ani nejbližšího času. Přesnost závisí na uloženém timestampu/DAO; tvrzení o sekundové toleranci není v tomto widgetu.

**Volající a souvislosti:** _zjisti jako výchozí loader, GlucoseReadingDao.getByTimeRange:22–35.

**Čas a souběh:** Jednorázový dotaz; bez streamu.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-af79f6915e61ab9f"></a>
## `_ZdrojGlykemieKartyDavkyState._zjisti`

`SYMBOL-af79f6915e61ab9f` · `method` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:313` · rozsah 313–342

```dart
Future<void> _zjisti()
```

**Účel:** Načte a bezpečně zveřejní zdroj pro aktuální dotaz.

**Vstupy a defaulty:** Bez vstupních parametrů; používá aktuální instanci a její pole.

**Výsledek:** Future\<void>; _zdroj, _vice a _hotovo.

**Postup a větve:** ++_dotaz, cancel starý timer, nový Timer; await loader pro widget.casMereni; dva výběrové helpery v aktuálním režimu; catch diagnostika a null; po await mounted a generation guard; cancel timer; uloží stav.

**Možné účinky při volání:** Pouze čtení a UI stav.

**Chyby a meze:** Timer nezruší Future. Starší výsledek nesmí přepsat nový; není to účetní ochrana ani výběr glykémie pro dávku.

**Volající a souvislosti:** initState a didUpdateWidget.

**Čas a souběh:** Po timeoutu může stejná aktuální odpověď nevíme nahradit; _hotovo v post-await guardu není blokátorem.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-2926d0cb43602523"></a>
## `_ZdrojGlykemieKartyDavkyState._zjisti.@Timer:1`

`SYMBOL-2926d0cb43602523` · `callback` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:316` · rozsah 316–324

Jde o anonymní roli v uvedeném místě volání. Zobrazený prototyp popisuje callback, nikoli pojmenovanou deklaraci.

```dart
() { /* Timer callback, ř. 316–324 */ }
```

**Účel:** Po 3 sekundách přestane skrývat chybějící informaci.

**Vstupy a defaulty:** Uzavřená lokální generace dotaz a stav mounted/_dotaz/_hotovo.

**Výsledek:** void; případně null zdroj, empty seznam a hotovo=true.

**Postup a větve:** Při odpojení, staré generaci nebo hotovo skončí; jinak debugPrint a setState.

**Možné účinky při volání:** Pouze UI.

**Chyby a meze:** Nezruší DB dotaz a nerozhodne důvod neúspěchu.

**Volající a souvislosti:** Timer v _zjisti.

**Čas a souběh:** Po 3 s od zahájení tohoto dotazu.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-743c04eafd5d6f55"></a>
## `_ZdrojGlykemieKartyDavkyState._zjisti.@Timer:1.@setState:1`

`SYMBOL-743c04eafd5d6f55` · `callback` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:319` · rozsah 319–323

Jde o anonymní roli v uvedeném místě volání. Zobrazený prototyp popisuje callback, nikoli pojmenovanou deklaraci.

```dart
() { _zdroj = null; _vice = const <String>[]; _hotovo = true; }
```

**Účel:** Zveřejní časově omezený neznámý stav.

**Vstupy a defaulty:** Uzavřená pole stavu.

**Výsledek:** void.

**Postup a větve:** Tři přiřazení.

**Možné účinky při volání:** Pouze UI.

**Chyby a meze:** Není to trvalá cache ani odmítnutí pozdější odpovědi.

**Volající a souvislosti:** setState z Timer role.

**Čas a souběh:** Synchronní uvnitř guardované větve.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-7fbb534af2318398"></a>
## `_ZdrojGlykemieKartyDavkyState._zjisti.@setState:1`

`SYMBOL-7fbb534af2318398` · `callback` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:337` · rozsah 337–341

Jde o anonymní roli v uvedeném místě volání. Zobrazený prototyp popisuje callback, nikoli pojmenovanou deklaraci.

```dart
() { _zdroj = zdroj; _vice = vice; _hotovo = true; }
```

**Účel:** Zveřejní výsledek aktuálního čtení.

**Vstupy a defaulty:** Lokální zdroj String? a vice List\<String>.

**Výsledek:** void.

**Postup a větve:** Uloží obě hodnoty a nastaví hotovo.

**Možné účinky při volání:** Pouze UI.

**Chyby a meze:** Neprovádí další kopii seznamu nebo ověření; guard je před callbackem.

**Volající a souvislosti:** setState z _zjisti.

**Čas a souběh:** Také při pozdní odpovědi po timeoutu.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.

<a id="symbol-a48f7bea822c55d6"></a>
## `_ZdrojGlykemieKartyDavkyState.build`

`SYMBOL-a48f7bea822c55d6` · `method` · `mobile/lib/presentation/widgets/zdroj_glykemie_davky_radek.dart:345` · rozsah 345–354

```dart
Widget build(BuildContext context)
```

**Účel:** Po dokončení předá zdroj textovému řádku.

**Vstupy a defaulty:** context: povinný BuildContext; lokální _hotovo/_zdroj/_vice a widget.svitiVarovani.

**Výsledek:** SizedBox.shrink před dokončením, jinak ZdrojGlykemieDavkyRadek.

**Postup a větve:** Při !hotovo nic; jinak předá tři hodnoty potomkovi.

**Možné účinky při volání:** Pouze vykreslení.

**Chyby a meze:** Dokončení zahrnuje timeout a chybu: hotovo neznamená nalezený zdroj. Bez l10n potomkový řádek zůstane prázdný.

**Volající a souvislosti:** Flutter build; ZdrojGlykemieDavkyRadek.

**Čas a souběh:** Sám nezačne další lookup.

**Doklad:** aktuální byte pin a přesný rozsah jsou vedeny v interní evidenci dokumentace; metoda nebyla nově vykonána.
