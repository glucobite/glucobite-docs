# CGM karta, priorita a graf Přehledu

[Jak číst Přehled](../../uzivatel/prehled-obnova-a-karty.md) · [Technické souvislosti](../../technika/prehled-karty-a-obnova.md) · [Úplná mapa oblasti](prehled-reference.md)

Tato stránka vysvětluje vlastní jednotky současného zdroje včetně pomocných funkcí a callbacků. Prototypy zachovávají deklarované typy; neodvozené typy anonymních parametrů se nedoplňují odhadem. Čtení zdroje a analytické příklady nejsou novým spuštěním aplikace.

## Odpovědnost modulu

Jedno místo zobrazuje hodnoty, jejich stáří a graf. Výběr zdroje pro alarmy ani raw měření se renderováním nemění.

## Jednotky

<a id="symbol-aa8fdef5f2e04858"></a>
### `upozorneniKorekceProDashboard`

**ID:** `SYMBOL-aa8fdef5f2e04858`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:926`.

```dart
List<UpozorneniKorekce> upozorneniKorekceProDashboard(
  DashboardState state,
  DateTime now,
)
```

**Účel:** Připraví datové vstupy sdíleného upozornění při korekci.

**Vstupy:** DashboardState a now; mmol/L, U, časy jídel a rychlost trendu.

**Výstup:** List\<UpozorneniKorekce> z existující sdílené funkce.

**Postup:** CGM předá jen při !isDataStale a stáří<=900 s, cíl přes helper, jídlo z nesmazaných eventTime do now, IOB a rychlost ze stavu.

**Účinky:** Čistá delegace, bez dávky, notifikace a zápisu.

**Chyby a meze:** Samotný sekundový guard nevyřazuje budoucí timestamp; další pravidla jsou ve sdílených helperech.

**Volající a návaznosti:** Pevný blok při skrytém IOB a normální IOB větev movableCard.

**Životní cyklus a souběh:** Vyhodnocuje se při buildu; nepočítá vlastní periodický klinický monitoring.

<a id="symbol-227185b0fded7d32"></a>
### `CgmCombinedCard`

**ID:** `SYMBOL-227185b0fded7d32`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:967`.

```dart
class CgmCombinedCard extends StatelessWidget
```

**Účel:** Sjednocuje číselný readout, graf a upozornění CGM.

**Vstupy:** DashboardState s reading, zdroji, cíli, grafem a varováními.

**Výstup:** StatelessWidget CgmCombinedCard.

**Postup:** build zvolí žádná data, dual, příliš stará data nebo jednu hodnotu a přidá graf/legendu/bannery.

**Účinky:** Vlastní jen zobrazení a podřízené interakce.

**Chyby a meze:** Nevybírá zdroj pro alarmy a neopravuje kvalitu vstupních dat.

**Volající a návaznosti:** Pevný horní blok _DashboardContent a prezentační testy.

**Životní cyklus a souběh:** Každý build pracuje s dodaným snapshotem bloc a aktuálním časem.

<a id="symbol-7ddaf22ae53e0050"></a>
### `CgmCombinedCard.new`

**ID:** `SYMBOL-7ddaf22ae53e0050`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:969`.

```dart
const CgmCombinedCard({super.key, required this.state})
```

**Účel:** Přijme neměnný datový snímek pro CGM kartu.

**Vstupy:** Povinný DashboardState a volitelný key.

**Výstup:** Konstantní CgmCombinedCard.

**Postup:** Uloží state a předá key widgetu.

**Účinky:** Bez čtení DB nebo sítě.

**Chyby a meze:** Neověří dostupnost reading; to řeší build.

**Volající a návaznosti:** _DashboardContent a samostatné prezentační testy.

**Životní cyklus a souběh:** Nové hodnoty se předají novým widgetem, ne mutací tohoto pole.

<a id="symbol-fa80875f3956993d"></a>
### `CgmCombinedCard.build`

**ID:** `SYMBOL-fa80875f3956993d`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:972`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí CGM kartu podle dat, čerstvosti a souběhu zdrojů.

**Vstupy:** state, l10n, nynější čas; hodnoty mmol/L a vybrané hodiny.

**Výstup:** noCgmData karta nebo výška 312 s readoutem, bannery, grafem a legendou.

**Postup:** Bez reading skončí; filtruje dual zdroje display gate; dual má přednost, jinak tooOld panel nebo velké číslo; přidá stale/source/login/discrepancy/fallback bloky a graf. Barvu hodnoty určí context.gb.forGlucose (prahy jako dosavadní glucoseColor, odstín podle světlého nebo tmavého motivu) a popisek cíle grafu formátuje mmolUi (desetinná čárka podle jazyka aplikace, en tečka). V APK 1.46.1+61 (zdroj e0aa438f1, soubor shodný s commitem f08e31bac z 13. 11. 2026) vloží hned za VyprseniPrihlaseniPruh potomka const DarovaniKarta() s jednorázovou nabídkou darování dat; zda se nabídka ukáže, rozhoduje sama DarovaniKarta. Od commitu 6e7f910f1 (16. 11. 2026; v APK 1.46.2+62, nainstalované u majitele 17. 11. 2026) build tohoto potomka nemá; nabídku vkládá _DashboardContent.build samostatně pod kartu. APK 1.46.0+60 potomka nemá.

**Účinky:** Vytvoří interaktivní podřízené widgety, sám nic neukládá. V APK 1.46.1+61 je mezi nimi DarovaniKarta, která si sama čte a zapisuje vlastní klíče SharedPreferences a ptá se serveru na stav darování; od commitu 6e7f910f1 (APK 1.46.2+62) v kartě není.

**Chyby a meze:** Stale banner se neskryje jen kvůli dual; rozměr je pevný a extrémní obsah zde nemá vlastní scroll. V APK 1.46.1+61 platí pevný rozměr (výška 312) i tehdy, když se ukáže DarovaniKarta: podle zprávy commitu 6e7f910f1 a komentáře jeho testu karta pak ve Zkušebně (ladicí sestavení) přetekla o 27 pixelů a podle changelogu APK v release sestavení uřízne tlačítka nabídky i graf. Od 6e7f910f1 (APK 1.46.2+62) je nabídka mimo kartu.

**Volající a návaznosti:** Flutter build CgmCombinedCard.

**Životní cyklus a souběh:** Čas se počítá při přestavbě; display gate neřídí jiné alarmové cesty.

<a id="symbol-6cd19235a33d7441"></a>
### `CgmCombinedCard.build.@where:1`

**ID:** `SYMBOL-6cd19235a33d7441`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1027`.

```dart
(s)
```

**Účel:** Nepustí příliš staré vedlejší CGM číslo do dual readoutu.

**Vstupy:** CgmSourceReading s timestamp.

**Výstup:** bool od GlucoseDisplayGate.isDisplayable.

**Postup:** Předá čas společné zobrazovací bráně.

**Účinky:** Bez zápisu.

**Chyby a meze:** Nepřidává vlastní podmínku důvěry, rodiny nebo pořadí; ty zajišťuje upstream a brána.

**Volající a návaznosti:** where nad state.freshSourceReadings.

**Životní cyklus a souběh:** Stejná gate jako pro hlavní číselnou hodnotu, nikoli nový CALC.

<a id="symbol-a397fb9f34cd9b4a"></a>
### `CgmCombinedCard._trendText`

**ID:** `SYMBOL-a397fb9f34cd9b4a`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1190`.

```dart
String _trendText(GlucoseTrend trend)
```

**Účel:** Přeloží směr trendu na znak šipky.

**Vstupy:** GlucoseTrend trend.

**Výstup:** String z MockCgmService.trendArrow.

**Postup:** Deleguje existujícímu mapování enumu.

**Účinky:** Bez stavových změn.

**Chyby a meze:** Sám nepočítá rychlost trendu ani neověřuje čerstvost.

**Volající a návaznosti:** Velký readout, pouze pokud rodič nepotlačí trend pro stale.

**Životní cyklus a souběh:** Historický název služby není důkaz simulovaných CGM hodnot v kartě.

<a id="symbol-27446cc2ecd7b48c"></a>
### `CgmCombinedCard._legendDash`

**ID:** `SYMBOL-27446cc2ecd7b48c`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1195`.

```dart
Widget _legendDash(BuildContext context, Color color, String label)
```

**Účel:** Vytvoří jeden barevný prvek legendy událostí.

**Vstupy:** BuildContext context (barva textu z motivu context.gb.text3), Color a lokalizovaný label String.

**Výstup:** Row se dvěma krátkými čárkami a textem.

**Postup:** Sestaví pevné rozměry a předanou barvu/text.

**Účinky:** Jen vykreslení.

**Chyby a meze:** Nemá vlastní tap ani skrytou změnu filtru grafu.

**Volající a návaznosti:** Legenda inzulínu a jídla v CgmCombinedCard.build.

**Životní cyklus a souběh:** Legendy jsou obalené IgnorePointer v rodiči.

<a id="symbol-49b26862e596d579"></a>
### `CgmCombinedCard._sourceAndTime`

**ID:** `SYMBOL-49b26862e596d579`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1214`.

```dart
String _sourceAndTime(
    BuildContext context,
    GlucoseReading reading,
    String source,
  )
```

**Účel:** Spojí zdroj hlavní hodnoty a relativní stáří.

**Vstupy:** context, GlucoseReading reading a source String.

**Výstup:** Lokalizované stáří, případně se zdrojem a oddělovačem.

**Postup:** Vypočte celé minuty od DateTime.now, získá _sourceLabel a cgmAgo.

**Účinky:** Bez zápisu.

**Chyby a meze:** Neclampuje záporné minuty ani zde nepoužívá pravidla freshness.

**Volající a návaznosti:** Jednočíselný BigGlucoseReadout v CGM kartě.

**Životní cyklus a souběh:** Text se mění až při přestavbě; historický reading může mít prázdný zdrojový štítek.

<a id="symbol-b1f5c64c03f97be5"></a>
### `CgmCombinedCard._sourceLabel`

**ID:** `SYMBOL-b1f5c64c03f97be5`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1229`.

```dart
String _sourceLabel(BuildContext context, String source)
```

**Účel:** Vrátí čitelný název známého zdroje hlavního readoutu.

**Vstupy:** context a source id.

**Výstup:** Libre/BLE/NFC dle l10n, Juggluco/Dexcom vlastní jméno, jinak label z CgmSourceRegistry.forSourceValue (například Syai); zdroj, který registr nezná, dá prázdný String.

**Postup:** Porovná přesně libre_api, ble, nfc, juggluco_bridge a dexcom_share; ostatní hodnoty hledá v CgmSourceRegistry (vlna Syai S1, 27. 10. 2026).

**Účinky:** Bez vedlejších účinků.

**Chyby a meze:** Fallback na label registru má od vlny Syai (S1); raw id nevrací, takže zdroj, který registr nezná, zůstane bez názvu.

**Volající a návaznosti:** _sourceAndTime a tooOld panel CGM karty.

**Životní cyklus a souběh:** Historický Juggluco štítek nepovoluje odstraněnou přenosovou integraci.

<a id="symbol-3ace3acab57f25d8"></a>
### `_DualCgmReadout`

**ID:** `SYMBOL-3ace3acab57f25d8`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1263`.

```dart
class _DualCgmReadout extends StatelessWidget
```

**Účel:** Zobrazuje současně více dodaných čerstvých CGM zdrojů.

**Vstupy:** List\<CgmSourceReading> a cíle mmol/L.

**Výstup:** StatelessWidget dual readoutu.

**Postup:** build přidá vysvětlení a řádek každého zdroje v dodaném pořadí.

**Účinky:** Jen prezentační složení.

**Chyby a meze:** Sám nekontroluje počet rodin ani timestamp; parent připraví filtrovaný seznam.

**Volající a návaznosti:** CgmCombinedCard.build při dualSources.length>=2.

**Životní cyklus a souběh:** Výběr pro IOB/alarmy nadále patří resolveru a bloc.

<a id="symbol-9d31ba7d34c39c16"></a>
### `_DualCgmReadout.new`

**ID:** `SYMBOL-9d31ba7d34c39c16`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1264`.

```dart
const _DualCgmReadout({
    required this.sources,
    required this.targetLow,
    required this.targetHigh,
  })
```

**Účel:** Přijme zdroje pro společný dual blok.

**Vstupy:** Povinné sources, targetLow, targetHigh.

**Výstup:** Konstantní _DualCgmReadout.

**Postup:** Uloží tři final parametry.

**Účinky:** Bez I/O a kopií úložiště.

**Chyby a meze:** Konstruktor nevaliduje pořadí cílů nebo seznamu.

**Volající a návaznosti:** CGM karta po filtraci display gate.

**Životní cyklus a souběh:** Platí pro jednu konfiguraci widgetu.

<a id="symbol-415fe54d383b8010"></a>
### `_DualCgmReadout.build`

**ID:** `SYMBOL-415fe54d383b8010`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1275`.

```dart
Widget build(BuildContext context)
```

**Účel:** Sestaví hlavičku o dvou senzorech a jejich jednotlivé řádky.

**Vstupy:** context/l10n a uložené sources/cíle.

**Výstup:** Column s vysvětlením a _DualCgmRow pro všechny položky.

**Postup:** Projde seznam indexovaně, mezi řádky vloží 6px mezeru.

**Účinky:** Jen vytvoření widgetů.

**Chyby a meze:** Nadpis neomezuje počet řádků na dva; parent připouští obecně>=2.

**Volající a návaznosti:** Flutter build _DualCgmReadout.

**Životní cyklus a souběh:** Žádné slučování či průměrování glykémií.

<a id="symbol-b085fd214ac8f3b1"></a>
### `_DualCgmRow`

**ID:** `SYMBOL-b085fd214ac8f3b1`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1309`.

```dart
class _DualCgmRow extends StatelessWidget
```

**Účel:** Zobrazuje hodnotu, trend a stáří jediného dual zdroje.

**Vstupy:** CgmSourceReading a cíle mmol/L.

**Výstup:** StatelessWidget řádku senzoru.

**Postup:** build určí barvu, jméno, minuty a hodnotu na jednu desetinu (mmolUi: desetinná čárka podle jazyka aplikace).

**Účinky:** Bez změny dat a nastavení.

**Chyby a meze:** Trend unknown se nezobrazuje; ostatní přebírá beze změny.

**Volající a návaznosti:** _DualCgmReadout.build.

**Životní cyklus a souběh:** Freshness filtrace je v parentu, vlastní řádek nemá polling.

<a id="symbol-210941d33585320f"></a>
### `_DualCgmRow.new`

**ID:** `SYMBOL-210941d33585320f`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1310`.

```dart
const _DualCgmRow({
    required this.reading,
    required this.targetLow,
    required this.targetHigh,
  })
```

**Účel:** Přijme reading a cíle pro dual řádek.

**Vstupy:** reading, targetLow a targetHigh jsou povinné.

**Výstup:** Konstantní _DualCgmRow.

**Postup:** Uloží final pole.

**Účinky:** Bez síťových či databázových účinků.

**Chyby a meze:** Nevaliduje medicínskou vhodnost cílů.

**Volající a návaznosti:** Loop _DualCgmReadout.

**Životní cyklus a souběh:** Konfigurace se mění přestavbou parentu.

<a id="symbol-d5cb4f4ab6454c84"></a>
### `_DualCgmRow.build`

**ID:** `SYMBOL-d5cb4f4ab6454c84`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1321`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí jeden dual údaj bez změny resolveru.

**Vstupy:** context, reading, cíle, DateTime.now.

**Výstup:** Row se zdrojem/stářím, barevným bodem, hodnotou na 1 desetinu (mmolUi: desetinná čárka podle jazyka aplikace, en tečka), volitelnou šipkou a mmol/L.

**Postup:** context.gb.forGlucose určí semafor (prahy jako glucoseColor, odstín podle motivu); registry label pojmenuje zdroj; cgmAgo dostane celé minuty.

**Účinky:** Jen zobrazení.

**Chyby a meze:** Neclampuje budoucí čas; nepřepočítává uložený GlucoseTrend.

**Volající a návaznosti:** Flutter build _DualCgmRow.

**Životní cyklus a souběh:** Barvy mají stejné osobní cíle jako hlavní CGM, ne hodnoty TIR Min/Max.

<a id="symbol-be1605d06011ec9a"></a>
### `_DualCgmRow._dualSourceLabel`

**ID:** `SYMBOL-be1605d06011ec9a`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1392`.

```dart
static String _dualSourceLabel(String sourceId)
```

**Účel:** Pojmenuje dual zdroj podle registru.

**Vstupy:** sourceId String.

**Výstup:** registry.label nebo původní sourceId při nenalezení.

**Postup:** CgmSourceRegistry.byId a null fallback.

**Účinky:** Bez zápisu.

**Chyby a meze:** Neověřuje skutečné spojení senzoru ani jeho podporu ovladačem.

**Volající a návaznosti:** _DualCgmRow.build.

**Životní cyklus a souběh:** Neznámý zdroj zůstane identifikovatelný raw názvem.

<a id="symbol-186ad18edafacc22"></a>
### `_StaleCgmBanner`

**ID:** `SYMBOL-186ad18edafacc22`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1404`.

```dart
class _StaleCgmBanner extends StatelessWidget
```

**Účel:** Zvýrazňuje stáří CGM hodnoty odděleně od syncu.

**Vstupy:** int minutes.

**Výstup:** StatelessWidget výstražného banneru.

**Postup:** build formátuje minuty/hodiny/dny.

**Účinky:** Jen prezentační stav.

**Chyby a meze:** Podmínku zobrazení určuje parent stale&&!tooOld, nikoli sama třída.

**Volající a návaznosti:** CgmCombinedCard.build.

**Životní cyklus a souběh:** Nemá časovač ani vazbu na poslední sync.

<a id="symbol-b342d9b2114a4822"></a>
### `_StaleCgmBanner.new`

**ID:** `SYMBOL-b342d9b2114a4822`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1406`.

```dart
const _StaleCgmBanner({required this.minutes})
```

**Účel:** Přijme počet minut do stale banneru.

**Vstupy:** Povinný int minutes.

**Výstup:** Konstantní _StaleCgmBanner.

**Postup:** Uloží final hodnotu.

**Účinky:** Bez I/O.

**Chyby a meze:** Nevaliduje zápornou hodnotu.

**Volající a návaznosti:** CGM karta při stale displayable reading.

**Životní cyklus a souběh:** Parent ručí za smysl daného stavu.

<a id="symbol-73402322a4b38b6c"></a>
### `_StaleCgmBanner.build`

**ID:** `SYMBOL-73402322a4b38b6c`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1409`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí text stáří CGM v žlutém varovném pruhu.

**Vstupy:** minutes a AppLocalizations.

**Výstup:** Container s warning ikonou a lokalizovaným textem.

**Postup:** <60 použije minuty, <1440 celočíselné hodiny, jinak celé dny.

**Účinky:** Žádný zápis ani navigace.

**Chyby a meze:** Nevrací aktuální CGM číslo a nevyhodnocuje alarm.

**Volající a návaznosti:** Flutter build _StaleCgmBanner.

**Životní cyklus a souběh:** Zaokrouhlení je dolů přes ~/; staří se přebírá z parentu.

<a id="symbol-a2f9cd4103ec74e3"></a>
### `cgmPriorityPromptQuestion`

**ID:** `SYMBOL-a2f9cd4103ec74e3`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1472`.

```dart
String cgmPriorityPromptQuestion(AppLocalizations l10n, List<String> labels)
```

**Účel:** Sestaví otázku pro volbu hlavního senzoru.

**Vstupy:** l10n a List\<String> labels.

**Výstup:** Lokalizovaná otázka s labels.join(', ').

**Postup:** Přesně dvě položky volí QuestionTwo, jiný počet QuestionMany.

**Účinky:** Čisté formátování bez persistování volby.

**Chyby a meze:** Filtr známých zdrojů a počet má určit volající; funkce to sama nevynucuje.

**Volající a návaznosti:** Prioritní karta v ask větvi.

**Životní cyklus a souběh:** Výběr jazykového tvaru se řídí počtem labels při buildu.

<a id="symbol-a9f653cc0d3c3806"></a>
### `CgmPriorityPromptCard`

**ID:** `SYMBOL-a9f653cc0d3c3806`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1479`.

```dart
class CgmPriorityPromptCard extends StatefulWidget
```

**Účel:** Nabízí nastavení prioritního senzoru a odložení otázky.

**Vstupy:** Čerstvá source id, volitelné onChosen, clock a mirrorToServer.

**Výstup:** StatefulWidget se soukromým stavem preference/snooze/busy.

**Postup:** Stav načte uloženou volbu a podle sdíleného decide zvolí hidden/reminder/ask.

**Účinky:** Uživatel může uložit preferenci a serverové pending zrcadlení.

**Chyby a meze:** Samotná nepřítomnost karty neprokazuje, které alarmy právě běží.

**Volající a návaznosti:** Pevný horní blok Dashboardu.

**Životní cyklus a souběh:** Local preference a server mirror mají oddělené dokončení.

<a id="symbol-1e261c01dbde763b"></a>
### `CgmPriorityPromptCard.new`

**ID:** `SYMBOL-1e261c01dbde763b`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1480`.

```dart
const CgmPriorityPromptCard({
    super.key,
    required this.freshSourceIds,
    this.onChosen,
    this.clock,
    this.mirrorToServer,
  })
```

**Účel:** Nastaví vstupní kontrakt prioritní výzvy.

**Vstupy:** Povinné freshSourceIds; nullable VoidCallback, DateTime factory a Future\<void> mirror funkce.

**Výstup:** CgmPriorityPromptCard immutable konfigurace.

**Postup:** Předá key a uloží dodané parametry.

**Účinky:** Sám nic nenačítá ani neodesílá.

**Chyby a meze:** Neověří validitu id; známé zdroje filtruje později helper.

**Volající a návaznosti:** _DashboardContent a prezentační testy priority.

**Životní cyklus a souběh:** Testové závislosti nahrazují čas/mirror jen této instance.

<a id="symbol-910842c5558041a7"></a>
### `CgmPriorityPromptCard.createState`

**ID:** `SYMBOL-910842c5558041a7`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1504`.

```dart
State<CgmPriorityPromptCard> createState()
```

**Účel:** Vytvoří stav otázky priority.

**Vstupy:** Implicitní CgmPriorityPromptCard.

**Výstup:** _CgmPriorityPromptCardState.

**Postup:** Vrátí nový State.

**Účinky:** Konstrukce stavového objektu.

**Chyby a meze:** Nevytváří ihned síťové zrcadlení.

**Volající a návaznosti:** Flutter lifecycle prioritní karty.

**Životní cyklus a souběh:** Až initState odstartuje načtení lokální preference.

<a id="symbol-12abe8fb64996c53"></a>
### `_CgmPriorityPromptCardState`

**ID:** `SYMBOL-12abe8fb64996c53`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1507`.

```dart
class _CgmPriorityPromptCardState extends State<CgmPriorityPromptCard>
```

**Účel:** Vlastní načtenou prioritu, čas odložení a ochranu odesílání.

**Vstupy:** Widget parametry a SharedPreferences.

**Výstup:** State s _pref, _snoozedUntil a _busy.

**Postup:** Odděluje load, choose, later a build režimů.

**Účinky:** Lokální setState a perzistentní volby přes helpery.

**Chyby a meze:** Nemá globální listener změn preference; didUpdate reaguje na změnu source seznamu.

**Volající a návaznosti:** CgmPriorityPromptCard.createState.

**Životní cyklus a souběh:** Stav může zmizet během uložení, proto se mirror zachytí před await.

<a id="symbol-a9b009ee2c7e41ad"></a>
### `_CgmPriorityPromptCardState._now`

**ID:** `SYMBOL-a9b009ee2c7e41ad`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1513`.

```dart
DateTime _now()
```

**Účel:** Poskytne čas pro odložení prioritní otázky.

**Vstupy:** widget.clock nebo DateTime.now.

**Výstup:** DateTime.

**Postup:** Zavolá zvolenou factory.

**Účinky:** Bez vlastního zápisu.

**Chyby a meze:** Vyhazující vložené hodiny zde nejsou zachyceny.

**Volající a návaznosti:** _later a build rozhodování.

**Životní cyklus a souběh:** Vložené hodiny umožňují statické testové scénáře 24 h odkladu.

<a id="symbol-f194dc8caf499340"></a>
### `_CgmPriorityPromptCardState.initState`

**ID:** `SYMBOL-f194dc8caf499340`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1516`.

```dart
void initState()
```

**Účel:** Při vzniku otázky načte uloženou prioritu.

**Vstupy:** Základní lifecycle stavu.

**Výstup:** void s odstartovaným _load.

**Postup:** super.initState a unawaited(_load()).

**Účinky:** Asynchronní čtení SharedPreferences přes loader.

**Chyby a meze:** Do dokončení _pref=null a karta se nevykreslí.

**Volající a návaznosti:** Framework při připojení prioritní karty.

**Životní cyklus a souběh:** Fetch není synchronní podmínkou návratu initState.

<a id="symbol-2ca8475e7adc366f"></a>
### `_CgmPriorityPromptCardState.didUpdateWidget`

**ID:** `SYMBOL-2ca8475e7adc366f`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1522`.

```dart
void didUpdateWidget(covariant CgmPriorityPromptCard oldWidget)
```

**Účel:** Obnoví preference při změně dodaného seznamu zdrojů.

**Vstupy:** oldWidget a nové widget.freshSourceIds.

**Výstup:** void; případně další _load.

**Postup:** Porovná old/new join(',') a při rozdílu odstartuje load.

**Účinky:** Asynchronní lokální načítání.

**Chyby a meze:** Změna pořadí také spustí load; sama změna preference jinde bez této změny jej nespustí.

**Volající a návaznosti:** Flutter didUpdateWidget prioritní karty.

**Životní cyklus a souběh:** Souběžné load nemají generation guard.

<a id="symbol-01426b34064a57e1"></a>
### `_CgmPriorityPromptCardState._load`

**ID:** `SYMBOL-01426b34064a57e1`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1531`.

```dart
Future<void> _load()
```

**Účel:** Načte lokální preferenci a uložené odložení otázky.

**Vstupy:** SharedPreferences, CgmSourcePreference.load a CgmPriorityPrompt.loadSnoozedUntil.

**Výstup:** Future\<void>; při úspěchu nastaví obě hodnoty.

**Postup:** Await prefs a preference, načte until, hlídá mounted, pak setState.

**Účinky:** Čtení úložiště a UI cache.

**Chyby a meze:** Chybu polkne; počáteční null karta zůstane skrytá, dřívější stav se zachová.

**Volající a návaznosti:** initState a didUpdateWidget.

**Životní cyklus a souběh:** Dokončení mimo pořadí není blokované; nejde o fetch serverové priority.

<a id="symbol-6acb34718fcf8d90"></a>
### `_CgmPriorityPromptCardState._load.@setState:1`

**ID:** `SYMBOL-6acb34718fcf8d90`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1537`.

```dart
()
```

**Účel:** Zapíše společně načtenou prioritu a odklad.

**Vstupy:** Lokální pref a until z dokončeného loaderu.

**Výstup:** void po dvou přiřazeních.

**Postup:** _pref=pref a _snoozedUntil=until.

**Účinky:** Naplánuje přestavbu v setState.

**Chyby a meze:** Nevyvolá onChosen ani serverový PUT.

**Volající a návaznosti:** _load po mounted kontrole.

**Životní cyklus a souběh:** Obě hodnoty pocházejí ze stejné lokální čtecí sekvence.

<a id="symbol-6f7f78dd4f66f561"></a>
### `_CgmPriorityPromptCardState._mirrorDefault`

**ID:** `SYMBOL-6f7f78dd4f66f561`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1546`.

```dart
static Future<void> _mirrorDefault(CgmSourcePreference next)
```

**Účel:** Nabídne výchozí serverové zrcadlení volby senzoru.

**Vstupy:** CgmSourcePreference next a nepovinná DI ProfileRepository.

**Výstup:** Future\<void>, bez registrace okamžitě úspěšně skončí.

**Postup:** Je-li repository, updateProfile s data_source_preferences.cgm=next.toJson().

**Účinky:** Delegovaný síťový PUT profilu.

**Chyby a meze:** Chybějící registrace není výjimka; network chybu zachytí volající sync helper.

**Volající a návaznosti:** _choose jako výchozí mirror, pokud widget nedodal jiný.

**Životní cyklus a souběh:** Serverové zrcadlo má vlastní pending protokol mimo tuto funkci.

<a id="symbol-5cf3311db2d6583f"></a>
### `_CgmPriorityPromptCardState._choose`

**ID:** `SYMBOL-5cf3311db2d6583f`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1555`.

```dart
Future<void> _choose(String sourceId)
```

**Účel:** Uloží uživatelovu volbu hlavního senzoru.

**Vstupy:** sourceId a widget mirror/onChosen.

**Výstup:** Future\<void>; lokální preference může platit před dokončením serveru.

**Postup:** busy guard, nastaví busy, zachytí mirror; await prefs/choose; ihned saveAndPush; pokud mounted aktualizuje pref/snooze a callback; await odeslání; finally uvolní busy.

**Účinky:** SharedPreferences, pending serverové zrcadlo a UI.

**Chyby a meze:** Lokální chybu polkne; network retry/pending vlastní CgmPriorityServerSync.

**Volající a návaznosti:** Tlačítko konkrétního senzoru v ask větvi.

**Životní cyklus a souběh:** SaveAndPush se odstartuje před mounted guardem, takže odchod stránky nezruší uložení.

<a id="symbol-ed4de5124f27116d"></a>
### `_CgmPriorityPromptCardState._choose.@setState:1`

**ID:** `SYMBOL-ed4de5124f27116d`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1557`.

```dart
()
```

**Účel:** Zamkne tlačítka po zahájení volby priority.

**Vstupy:** Předchozí _busy=false.

**Výstup:** void; _busy=true.

**Postup:** Jediné přiřazení uvnitř setState.

**Účinky:** Přestavba vypne tlačítka.

**Chyby a meze:** Nenahrazuje síťový zámek ani transakci úložiště.

**Volající a návaznosti:** První setState _choose po busy guardu.

**Životní cyklus a souběh:** Uvolnění je až ve finally na stále mounted stavu.

<a id="symbol-8c100e26b72714ff"></a>
### `_CgmPriorityPromptCardState._choose.@put:1`

**ID:** `SYMBOL-8c100e26b72714ff`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1575`.

```dart
(_)
```

**Účel:** Přizpůsobí zvolený mirror callback rozhraní serverového syncu.

**Vstupy:** Ignorovaný argument put a zachycené next/mirror.

**Výstup:** Future\<void> z mirror(next).

**Postup:** Vrátí volání zachyceného callbacku s konkrétní preferencí.

**Účinky:** Může odeslat profil přes mirror.

**Chyby a meze:** Neodvozuje next z ignorovaného argumentu.

**Volající a návaznosti:** CgmPriorityServerSync.saveAndPush.put v _choose.

**Životní cyklus a souběh:** Mirror byl zachycen před prvním await pro případ zániku widgetu.

<a id="symbol-94c879e48a73e493"></a>
### `_CgmPriorityPromptCardState._choose.@setState:2`

**ID:** `SYMBOL-94c879e48a73e493`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1578`.

```dart
()
```

**Účel:** Promítne úspěšnou lokální volbu do karty.

**Vstupy:** next preference a mounted rodičovského stavu.

**Výstup:** void; nová _pref a nulové _snoozedUntil.

**Postup:** Uloží next a odstraní paměťový odklad.

**Účinky:** UI cache v setState.

**Chyby a meze:** Neoznačuje tím úspěšné serverové odeslání.

**Volající a návaznosti:** _choose po spuštění saveAndPush.

**Životní cyklus a souběh:** Nastane před await odeslani a před navazujícím onChosen.

<a id="symbol-960587da0cbca7d6"></a>
### `_CgmPriorityPromptCardState._choose.@setState:3`

**ID:** `SYMBOL-960587da0cbca7d6`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1589`.

```dart
()
```

**Účel:** Znovu povolí tlačítka po dokončení nebo chybě volby.

**Vstupy:** mounted a proběhlá _choose sekvence.

**Výstup:** void; _busy=false.

**Postup:** Jediné přiřazení ve finally setState.

**Účinky:** Přestavba interaktivních prvků.

**Chyby a meze:** Neprovádí rollback již uložené lokální preference.

**Volající a návaznosti:** Finally _choose.

**Životní cyklus a souběh:** Při zániku widgetu se setState přes mounted guard nevolá.

<a id="symbol-ae79e5fe3ff4c3d6"></a>
### `_CgmPriorityPromptCardState._later`

**ID:** `SYMBOL-ae79e5fe3ff4c3d6`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1593`.

```dart
Future<void> _later()
```

**Účel:** Odloží otázku priority na sdílenou dobu.

**Vstupy:** _now, prefs a CgmPriorityPrompt.snoozeFor.

**Výstup:** Future\<void>; nastavený paměťový čas odložení při mounted.

**Postup:** Zkusí perzistentní snooze, chybu polkne a i tak nastaví lokální now+snoozeFor.

**Účinky:** Možný zápis prefs a změna UI.

**Chyby a meze:** Při selhání ukládání platí odklad jen do zániku tohoto stavu; sama nenastavuje busy.

**Volající a návaznosti:** Tlačítko Později v prioritní výzvě.

**Životní cyklus a souběh:** Odklad nemění preferovaný zdroj ani alarmový výběr.

<a id="symbol-c6d8459c7e104c0d"></a>
### `_CgmPriorityPromptCardState._later.@setState:1`

**ID:** `SYMBOL-c6d8459c7e104c0d`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1602`.

```dart
()
```

**Účel:** Nastaví paměťový konec odložení otázky.

**Vstupy:** now a konstanta CgmPriorityPrompt.snoozeFor.

**Výstup:** void; _snoozedUntil se změní.

**Postup:** Přiřadí now.add(snoozeFor).

**Účinky:** Přestavba do reminder režimu.

**Chyby a meze:** Nevynucuje, že předchozí zápis prefs uspěl.

**Volající a návaznosti:** _later po mounted guardu.

**Životní cyklus a souběh:** Hodnota žije v State do odmontování nebo dalšího load.

<a id="symbol-1b2c5feef460005f"></a>
### `_CgmPriorityPromptCardState.build`

**ID:** `SYMBOL-1b2c5feef460005f`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1606`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí skrytou, připomínací nebo plnou prioritní výzvu.

**Vstupy:** _pref, freshSourceIds, snooze, _now a l10n.

**Výstup:** Shrink, nenápadný řádek nebo ask karta s tlačítky.

**Postup:** Null pref skončí; známé zdroje a decide určují režim; labels z registru; busy zakáže výběr i Později.

**Účinky:** Připraví callbacky choice/snooze/reminder.

**Chyby a meze:** Logiku času/počtu zdrojů deleguje helperům, nepočítá znovu alarmy.

**Volající a návaznosti:** Flutter build prioritního stavu.

**Životní cyklus a souběh:** Tap reminder mění pouze paměťový odklad, nikoli uložené prefs.

<a id="symbol-80aa53e0bde952ed"></a>
### `_CgmPriorityPromptCardState.build.@onTap:1`

**ID:** `SYMBOL-80aa53e0bde952ed`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1623`.

```dart
()
```

**Účel:** Znovu otevře prioritní otázku z připomínacího řádku.

**Vstupy:** Aktuální State v reminder režimu.

**Výstup:** void po setState.

**Postup:** Vyvolá setState s nulováním _snoozedUntil.

**Účinky:** Pouze UI změna.

**Chyby a meze:** Nesmaže perzistentně uložený snooze; nové načtení jej může vrátit.

**Volající a návaznosti:** InkWell.onTap reminder větve.

**Životní cyklus a souběh:** Po buildu decide znovu vyhodnotí ostatní podmínky.

<a id="symbol-c4c98c1a2b71d682"></a>
### `_CgmPriorityPromptCardState.build.@onTap:1.@setState:1`

**ID:** `SYMBOL-c4c98c1a2b71d682`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1623`.

```dart
()
```

**Účel:** Vynuluje lokální odklad otázky.

**Vstupy:** Stávající _snoozedUntil.

**Výstup:** void; hodnota null.

**Postup:** Jediné přiřazení uvnitř reminder setState.

**Účinky:** UI cache bez prefs zápisu.

**Chyby a meze:** Není to trvalá preference nebo změna alarmů.

**Volající a návaznosti:** Vnořené tělo onTap reminder řádku.

**Životní cyklus a souběh:** Účinek končí dalším načtením uloženého snooze nebo zánikem State.

<a id="symbol-2fc720ca7f390e97"></a>
### `_CgmPriorityPromptCardState.build.@callback:1`

**ID:** `SYMBOL-2fc720ca7f390e97`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1697`.

```dart
()
```

**Účel:** Předá zvolený senzor do uložení priority.

**Vstupy:** Zachycené sources[i].

**Výstup:** void; unawaited _choose.

**Postup:** Zavolá _choose pro tlačítko konkrétního zdroje.

**Účinky:** Odstartuje lokální zápis a serverové zrcadlení.

**Chyby a meze:** Callback je nepřítomný při busy; další ochranu má _choose.

**Volající a návaznosti:** FilledButton.onPressed ask větve, syntakticky callback:1.

**Životní cyklus a souběh:** Stabilní událost je volba zdroje, nikoli pořadové číslo callbacku.

<a id="symbol-afa9c7a102798600"></a>
### `_CgmPriorityPromptCardState.build.@callback:2`

**ID:** `SYMBOL-afa9c7a102798600`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1702`.

```dart
()
```

**Účel:** Předá Později do odložení prioritní otázky.

**Vstupy:** Žádné explicitní parametry.

**Výstup:** void; unawaited _later.

**Postup:** Zavolá metodu odložení.

**Účinky:** Odstartuje prefs snooze a změnu UI.

**Chyby a meze:** Tlačítko je při busy vypnuté.

**Volající a návaznosti:** TextButton Později v ask větvi, syntakticky callback:2.

**Životní cyklus a souběh:** Nečeká na Future v události tlačítka.

<a id="symbol-6a95c4abe2743079"></a>
### `_CgmSourceWarningBanner`

**ID:** `SYMBOL-6a95c4abe2743079`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1714`.

```dart
class _CgmSourceWarningBanner extends StatelessWidget
```

**Účel:** Nabízí řešení problému živého CGM zdroje nebo přihlášení.

**Vstupy:** Varovný message String.

**Výstup:** StatelessWidget kliknutelného pruhu.

**Postup:** build vybere žlutou/červenou a _otevrit cílovou route podle helperů.

**Účinky:** Navigace a následná žádost o kontrolu bloc až při klepnutí.

**Chyby a meze:** Čerstvá serverová data nevylučují problém telefonní cesty.

**Volající a návaznosti:** CGM karta při state.cgmSourceWarning!=null.

**Životní cyklus a souběh:** Obsah zprávy tvoří bloc; tento widget jej nepřekládá.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-2553a575c7fdab79"></a>
### `_CgmSourceWarningBanner.new`

**ID:** `SYMBOL-2553a575c7fdab79`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1716`.

```dart
const _CgmSourceWarningBanner({required this.message})
```

**Účel:** Přijme hotový text varování zdroje.

**Vstupy:** Povinný message String.

**Výstup:** Konstantní _CgmSourceWarningBanner.

**Postup:** Uloží final pole bez parsování.

**Účinky:** Bez síťového požadavku.

**Chyby a meze:** Samotný konstruktor neověří kategorii zprávy.

**Volající a návaznosti:** CgmCombinedCard.build.

**Životní cyklus a souběh:** Cíl a barva se vyhodnotí později ze stejného message.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-9653a37a43fcafce"></a>
### `_CgmSourceWarningBanner._otevrit`

**ID:** `SYMBOL-9653a37a43fcafce`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1718`.

```dart
Future<void> _otevrit(BuildContext context)
```

**Účel:** Otevře příslušnou opravu připojení a po návratu ověří stav.

**Vstupy:** BuildContext a message uložený ve widgetu.

**Výstup:** Future\<void>.

**Postup:** Zachytí bloc, await push(cgmVarovaniCil(message)), pak pokud !isClosed přidá DashboardCgmSourceCheckRequested.

**Účinky:** Navigace a nový check v bloc.

**Chyby a meze:** Neřeší výjimku navigace místním catch; guard je na bloc, nikoli mounted context po await.

**Volající a návaznosti:** onTap varovného pruhu.

**Životní cyklus a souběh:** Bloc je zachycen před navigací, po await už se context pro lookup nepoužije.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-5d747af3d3ae761c"></a>
### `_CgmSourceWarningBanner.build`

**ID:** `SYMBOL-5d747af3d3ae761c`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1725`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí barvu a text problémové CGM cesty.

**Vstupy:** message a klasifikace jePruhBezSenzoruInformativni a jeSyaiPruhInformativni.

**Výstup:** GestureDetector s link_off a šipkou.

**Postup:** Informativní zpráva má context.gb.warn, ostatní context.gb.bad. Informativní je pruh bez senzoru a od D-6 (27. 10. 2026) i pruh Syai s varováním „odesílatel“ nebo o mlčícím Syai, když ostatní hodnoty chodí; vykreslí text beze změny.

**Účinky:** Vytvoří navigační onTap.

**Chyby a meze:** Barva je informační klasifikace softwarového stavu, nikoli naměřená glykémie.

**Volající a návaznosti:** Flutter build _CgmSourceWarningBanner.

**Životní cyklus a souběh:** Klíč cgm_source_warning_banner umožňuje testové dohledání prvku.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-e2253ccd4b7282ca"></a>
### `_CgmSourceWarningBanner.build.@onTap:1`

**ID:** `SYMBOL-e2253ccd4b7282ca`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1740`.

```dart
()
```

**Účel:** Spustí cílené otevření opravy CGM po klepnutí.

**Vstupy:** Zachycený context.

**Výstup:** void; _otevrit spuštěno unawaited.

**Postup:** Deleguje navigační sekvenci.

**Účinky:** Navigace a pozdější bloc check.

**Chyby a meze:** Callback nevrací potvrzení úspěšného přihlášení.

**Volající a návaznosti:** GestureDetector.onTap varovného pruhu.

**Životní cyklus a souběh:** Návrat a ověření se zpracují uvnitř _otevrit.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-1bbb5a6c88b7fbac"></a>
### `_CgmDiscrepancyBanner`

**ID:** `SYMBOL-1bbb5a6c88b7fbac`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1785`.

```dart
class _CgmDiscrepancyBanner extends StatelessWidget
```

**Účel:** Zobrazuje neshodu dvou CGM zdrojů.

**Vstupy:** CgmDiscrepancy s lower/higher zdroji a hodnotami.

**Výstup:** StatelessWidget žlutého vysvětlení.

**Postup:** build přidá obě jména/hodnoty a lokalizovanou radu.

**Účinky:** Jen zobrazení.

**Chyby a meze:** Sám nevypočítává práh neshody ani nevybírá správnější senzor.

**Volající a návaznosti:** CGM karta při state.cgmDiscrepancy!=null.

**Životní cyklus a souběh:** Výpočet neshody a čerstvost jsou upstream, nikoli v tomto widgetu.

<a id="symbol-4356b00267738960"></a>
### `_CgmDiscrepancyBanner.new`

**ID:** `SYMBOL-4356b00267738960`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1786`.

```dart
const _CgmDiscrepancyBanner({required this.discrepancy})
```

**Účel:** Přijme již vyhodnocenou neshodu senzorů.

**Vstupy:** Povinný CgmDiscrepancy.

**Výstup:** Konstantní _CgmDiscrepancyBanner.

**Postup:** Uloží final discrepancy.

**Účinky:** Bez zápisu.

**Chyby a meze:** Nevaliduje, že obě měření jsou současná.

**Volající a návaznosti:** CgmCombinedCard.build.

**Životní cyklus a souběh:** Kontrakt data objektu přebírá z existujícího resolveru.

<a id="symbol-457d82e2bdd2e836"></a>
### `_CgmDiscrepancyBanner.build`

**ID:** `SYMBOL-457d82e2bdd2e836`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1791`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí konkrétní hodnoty a vysvětlení neshody.

**Vstupy:** discrepancy a l10n.

**Výstup:** Container s compare ikonou, žlutými texty.

**Postup:** Formátuje lower/higher value na jednu desetinu přes mmolUi (desetinná čárka podle jazyka aplikace) a předá jejich label do l10n.

**Účinky:** Žádné čtení sítě, změna priority ani alarm.

**Chyby a meze:** Zaokrouhlené zobrazení není znovuvyhodnocení numerického prahu.

**Volající a návaznosti:** Flutter build discrepancy banneru.

**Životní cyklus a souběh:** Text odpovídá snapshotu discrepancy, ne samostatně načítaným měřením.

<a id="symbol-3f41bc5dc7d0fa19"></a>
### `_CgmZoneChart`

**ID:** `SYMBOL-3f41bc5dc7d0fa19`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1839`.

```dart
class _CgmZoneChart extends StatelessWidget
```

**Účel:** Vykresluje časový CGM graf s pásmy a značkami událostí.

**Vstupy:** Readings, displayHours, osobní cíle, smoothing a dávky/jídla.

**Výstup:** StatelessWidget grafu.

**Postup:** build připraví body, vyhlazení, redukci, osy, zóny, značky a barevné segmenty.

**Účinky:** Čistá vizualizace nad dodanými daty.

**Chyby a meze:** Barva color je uložený parametr, ale vlastní segmenty používají zónové barvy motivu (context.gb).

**Volající a návaznosti:** CgmCombinedCard.build.

**Životní cyklus a souběh:** Nezapisuje vyhlazené hodnoty do DB ani je nevrací do metrik.

<a id="symbol-68901f7c19a85da8"></a>
### `_CgmZoneChart.new`

**ID:** `SYMBOL-68901f7c19a85da8`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1840`.

```dart
const _CgmZoneChart({
    required this.readings,
    required this.color,
    this.displayHours = 3,
    this.targetLow = 3.9,
    this.targetHigh = 10.0,
    this.smoothingEnabled = true,
    this.insulinDoses = const [],
    this.mealEvents = const [],
  })
```

**Účel:** Nastaví konfiguraci CGM grafu a jeho výchozí volby.

**Vstupy:** Povinné readings/color; defaults 3h,3.9/10.0 mmol/L, smoothingtrue a prázdné dávky/jídla.

**Výstup:** Konstantní _CgmZoneChart.

**Postup:** Uloží parametry do final polí.

**Účinky:** Bez I/O.

**Chyby a meze:** Nevaliduje rozsah ani vzájemné pořadí cílů.

**Volající a návaznosti:** CGM karta předává aktuální state hodnoty.

**Životní cyklus a souběh:** Výchozí parametry nepřebíjejí explicitní osobní cíle parentu.

<a id="symbol-2e7c5be65ef9a95c"></a>
### `_CgmZoneChart.build`

**ID:** `SYMBOL-2e7c5be65ef9a95c`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1861`.

```dart
Widget build(BuildContext context)
```

**Účel:** Převede měření na pevné časové okno grafu.

**Vstupy:** readings, DateTime.now, displayHours, cíle a smoothing.

**Výstup:** Shrink bez bodů, jinak LineChart.

**Postup:** Filtruje timestamp>cutoff, x=-celé minuty; sort,4 smoothing průchody, při 24h a>150 sudé+poslední; dynamická Y s cíli/clampy/minrozpětím; osy, zóny a události.

**Účinky:** Výhradně vytváří grafické datové objekty.

**Chyby a meze:** Budoucí body nefiltruje horní mezí; decimace není pevný strop 144; minrozpětí se uplatní po Y clamp.

**Volající a návaznosti:** Flutter build _CgmZoneChart.

**Životní cyklus a souběh:** Vše počítá z aktuálního buildu; dotykové odečítání hodnot je vypnuté.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-d8b84fd29c1b2baf"></a>
### `_CgmZoneChart.build.@sort:1`

**ID:** `SYMBOL-d8b84fd29c1b2baf`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1876`.

```dart
(a, b)
```

**Účel:** Seřadí CGM body od starších k novějším po ose X.

**Vstupy:** FlSpot a, b s x v záporných minutách.

**Výstup:** int comparator a.x.compareTo(b.x).

**Postup:** Porovná souřadnice x vzestupně.

**Účinky:** Sort mění lokální seznam spots, ne původní readings.

**Chyby a meze:** Souběžné timestampy mohou mít stejné x; nededuplikuje je.

**Volající a návaznosti:** spots.sort v grafu.

**Životní cyklus a souběh:** Zaokrouhlení času na celé minuty už proběhlo před sort.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-12590cab7a08e3dd"></a>
### `_CgmZoneChart.build.@map:1`

**ID:** `SYMBOL-12590cab7a08e3dd`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1900`.

```dart
(s)
```

**Účel:** Vybere hodnoty Y pro rozsah svislé osy.

**Vstupy:** Jeden FlSpot s.

**Výstup:** double s.y.

**Postup:** Přímý getter pole.

**Účinky:** Bez zápisu.

**Chyby a meze:** Nevrací raw původní měření, pokud už proběhlo smoothing.

**Volající a návaznosti:** displaySpots.map v grafu.

**Životní cyklus a souběh:** Líné iterable použijí následné redukce min/max.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-f27b290be7484fea"></a>
### `_CgmZoneChart.build.@reduce:1`

**ID:** `SYMBOL-f27b290be7484fea`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1901`.

```dart
(a, b)
```

**Účel:** Najde minimum zobrazovaných hodnot.

**Vstupy:** Dvojice double a, b.

**Výstup:** Menší hodnota.

**Postup:** Porovná a<b, jinak b.

**Účinky:** Čistá redukce.

**Chyby a meze:** Volající předtím vyloučil prázdný displaySpots.

**Volající a návaznosti:** dataValues.reduce pro dataMin.

**Životní cyklus a souběh:** Minimum ovlivňuje jen rozsah osy, nikoli glykémické statistiky.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-99a0b75b8a9e9b17"></a>
### `_CgmZoneChart.build.@reduce:2`

**ID:** `SYMBOL-99a0b75b8a9e9b17`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1902`.

```dart
(a, b)
```

**Účel:** Najde maximum zobrazovaných hodnot.

**Vstupy:** Dvojice double a, b.

**Výstup:** Větší hodnota.

**Postup:** Porovná a>b, jinak b.

**Účinky:** Bez vedlejších účinků.

**Chyby a meze:** Neclampuje glykémii a neopravuje odlehlá data.

**Volající a návaznosti:** dataValues.reduce pro dataMax.

**Životní cyklus a souběh:** Maximum je z decimovaných a případně vyhlazených bodů.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-d8524ed1eb609c47"></a>
### `_CgmZoneChart.build.@getDrawingVerticalLine:1`

**ID:** `SYMBOL-d8524ed1eb609c47`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1936`.

```dart
(value)
```

**Účel:** Vytvoří styl svislé pomocné mřížky.

**Vstupy:** value poskytnuté fl_chart, zde nepoužité.

**Výstup:** FlLine s border barvou,0.8 šířkou a dash 3/5.

**Postup:** Vrátí jednotný styl pro každou svislou čáru.

**Účinky:** Jen vizualizace.

**Chyby a meze:** Není to značka dávky ani časový filtr.

**Volající a návaznosti:** FlGridData.getDrawingVerticalLine.

**Životní cyklus a souběh:** Framework volá podle timeInterval grafu.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-92440f4fd3632a57"></a>
### `_CgmZoneChart.build.@getDrawingHorizontalLine:1`

**ID:** `SYMBOL-92440f4fd3632a57`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1943`.

```dart
(value)
```

**Účel:** Odliší vodorovný práh od běžné mřížky.

**Vstupy:** value Y a cíle targetLow/targetHigh.

**Výstup:** FlLine se zónovou nebo běžnou barvou.

**Postup:** Do 0.01 od cíle silnější dash 5/3 s low/high barvou podle středu, jinak border dash 3/5.

**Účinky:** Pouze styl grafu.

**Chyby a meze:** Cílová čára se nabídne jen pro hodnoty mřížky, které framework skutečně vyžádá.

**Volající a návaznosti:** FlGridData.getDrawingHorizontalLine.

**Životní cyklus a souběh:** Nevyhodnocuje stav pacienta; vizuální epsilon není klinická tolerance.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-0561763c07411714"></a>
### `_CgmZoneChart.build.@getTitlesWidget:1`

**ID:** `SYMBOL-0561763c07411714`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1971`.

```dart
(value, _)
```

**Účel:** Vykreslí jen celé vnitřní hodnoty svislé osy.

**Vstupy:** value a ignorované metadata fl_chart.

**Výstup:** Text celého čísla nebo shrink.

**Postup:** Vyloučí <=chartMinY a >=chartMaxY; propustí jen roundToDouble rovnost.

**Účinky:** Jen osový popisek.

**Chyby a meze:** Nezobrazuje půlkové hranice i když osa takové hranice má.

**Volající a návaznosti:** Left SideTitles.getTitlesWidget.

**Životní cyklus a souběh:** Rozsah chartMinY/chartMaxY je zachycen z aktuálního buildu.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-db356755347532d7"></a>
### `_CgmZoneChart.build.@getTitlesWidget:2`

**ID:** `SYMBOL-db356755347532d7`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1993`.

```dart
(value, _)
```

**Účel:** Popíše časové ticky grafu skutečnou hodinou a minutou.

**Vstupy:** value X a zachycené now/timeInterval.

**Výstup:** Padding s dashboardChartTimeLabel nebo shrink.

**Postup:** minutesAgo=-value.round(); vypíše pouze kladné násobky intervalu.

**Účinky:** Jen popisek osy.

**Chyby a meze:** Tick0 se netiskne; nejde o zaokrouhlení hodin na HH:00.

**Volající a návaznosti:** Bottom SideTitles.getTitlesWidget.

**Životní cyklus a souběh:** Now je stejné jako při přípravě bodů v daném buildu.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-4ec9211e8220a660"></a>
### `_CgmZoneChart._movingAverage3`

**ID:** `SYMBOL-4ec9211e8220a660`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2056`.

```dart
static List<FlSpot> _movingAverage3(List<FlSpot> input)
```

**Účel:** Vizuálně vyhladí sérii CGM bodů čtyřmi váženými průchody.

**Vstupy:** List\<FlSpot> input.

**Výstup:** Při<3 stejný seznam, jinak výsledek čtyř _smoothPass.

**Postup:** Smyčka pass 0..3 postupně předává výsledek dalšího průchodu.

**Účinky:** Nemutuje uložená CGM měření; vytváří grafické seznamy.

**Chyby a meze:** Historický název movingAverage3 není dnešní 3 bodový rovnoměrný průměr.

**Volající a návaznosti:** Graf build při smoothingEnabled.

**Životní cyklus a souběh:** Každý průchod ponechává první a poslední bod, mění jen Y vnitřních.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-0fb7dd205db6e9a8"></a>
### `_CgmZoneChart._smoothPass`

**ID:** `SYMBOL-0fb7dd205db6e9a8`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2070`.

```dart
static List<FlSpot> _smoothPass(List<FlSpot> input)
```

**Účel:** Provede jeden vážený průchod vyhlazení.

**Vstupy:** List\<FlSpot> input s pevnými x.

**Výstup:** Kopie seznamu se změněným vnitřním y; při<3 původní input.

**Postup:** Uprostřed [1,2,3,2,1]/9, vedle krajů [1,2,1]/4; čte jen původní input průchodu.

**Účinky:** Lokální alokace seznamu a nových FlSpot.

**Chyby a meze:** Nedoplňuje mezery ani nezohledňuje nepravidelný časový odstup bodů.

**Volající a návaznosti:** _movingAverage3 čtyřikrát.

**Životní cyklus a souběh:** Kraje zůstávají raw a x se nemění; metriky z těchto bodů nevznikají.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-8efcae072adfe5f6"></a>
### `_CgmZoneChart._buildColoredSegments`

**ID:** `SYMBOL-8efcae072adfe5f6`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2093`.

```dart
List<LineChartBarData> _buildColoredSegments(
    BuildContext context, List<FlSpot> allSpots,
    bool smoothed,
  )
```

**Účel:** Rozdělí křivku na barevně stejné úseky.

**Vstupy:** BuildContext context (zónové barvy motivu context.gb), allSpots a bool smoothed, cíle z instance.

**Výstup:** List\<LineChartBarData>, prázdný pro prázdné body.

**Postup:** Určí zónu prvního bodu; při změně barvy flushne segment a začne aktuálním bodem; nakonec flush.

**Účinky:** Vytvoří grafické segmenty.

**Chyby a meze:** Nepřidá společný hraniční bod ani přesný průsečík prahu; změna zóny nemá interpolované spojení.

**Volající a návaznosti:** lineBarsData v grafu.

**Životní cyklus a souběh:** IsCurved jen pro smoothed a délku>2, singleton je tečka.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-7a265971fc92ff29"></a>
### `_CgmZoneChart._buildColoredSegments.zoneColor`

**ID:** `SYMBOL-7a265971fc92ff29`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2104`.

```dart
Color zoneColor(double v)
```

**Účel:** Přiřadí grafickému bodu zónovou barvu.

**Vstupy:** v mmol/L a cíle targetLow/targetHigh.

**Výstup:** DT.gluLow, DT.gluHigh nebo DT.gluIn.

**Postup:** <low je low, >high je high, obě rovnosti in.

**Účinky:** Čistá klasifikace.

**Chyby a meze:** Neslouží jako rozhodování alarmu nebo léčby.

**Volající a návaznosti:** _buildColoredSegments pro první i další body.

**Životní cyklus a souběh:** Pracuje s grafickým Y po případném vyhlazení.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-508121ff8e67b4c3"></a>
### `_CgmZoneChart._buildColoredSegments.flushSegment`

**ID:** `SYMBOL-508121ff8e67b4c3`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2114`.

```dart
void flushSegment()
```

**Účel:** Uloží rozpracovaný barevný segment do dat grafu.

**Vstupy:** Zachycené segment, segColor, smoothed a bars.

**Výstup:** void; může přidat jeden LineChartBarData.

**Postup:** Prázdný segment přeskočí; nastaví curved, overshootingguard, barWidth, dot a poloprůhlednou výplň.

**Účinky:** Přidá do lokálního seznamu bars.

**Chyby a meze:** Nevytváří návazný bod jiné zóny a segment sám nenuluje.

**Volající a návaznosti:** _buildColoredSegments při změně barvy a po smyčce.

**Životní cyklus a souběh:** Lokální closure sdílí aktuální segment; neběží asynchronně.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-c8d2d5d653f2b34c"></a>
### `_CgmZoneChart._buildEventMarkers`

**ID:** `SYMBOL-c8d2d5d653f2b34c`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2157`.

```dart
List<VerticalLine> _buildEventMarkers(
    BuildContext context, List<FlSpot> spots,
    AppLocalizations l10n,
  )
```

**Účel:** Přidá časové značky skutečných dávek a jídel.

**Vstupy:** context (barvy motivu; dashboardDoseMarkerColor(dose, context.gb)), spots pro empty guard, insulinDoses, mealEvents, displayHours a l10n.

**Výstup:** List\<VerticalLine>.

**Postup:** Odstraní prime přes dashboardChartDoses; dávky/jídla ponechá inclusive cutoff..now, vypočte záporné minuty a dávkám label.

**Účinky:** Jen grafické značky.

**Chyby a meze:** Jídla zde nemají vlastní isDeleted guard; pole spots jinak neslouží k filtrovaní událostí podle mezery dat.

**Volající a návaznosti:** ExtraLinesData v _CgmZoneChart.build.

**Životní cyklus a souběh:** Používá vlastní DateTime.now, který se může nepatrně lišit od now bodů.

<a id="symbol-bc80912e41a724ae"></a>
### `_CgmZoneChart._buildEventMarkers.@labelResolver:1`

**ID:** `SYMBOL-bc80912e41a724ae`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2192`.

```dart
(_)
```

**Účel:** Sestaví popisek jedné inzulínové značky grafu.

**Vstupy:** Ignorovaná VerticalLine a zachycené dose/l10n.

**Výstup:** String dashboardDoseMarkerLabel.

**Postup:** Deleguje formátování skutečné přesnosti dávky.

**Účinky:** Bez zápisu.

**Chyby a meze:** V produkční grafové smyčce už prime dávky nejsou, i když helper podporuje jejich label.

**Volající a návaznosti:** VerticalLineLabel.labelResolver dávky.

**Životní cyklus a souběh:** Callback drží konkrétní dose z dané iterace.

## Datová pole a konstanty

Pole nejsou nové spustitelné symboly. Typy, nullability a deklarované inicializátory pocházejí z jediného uloženého syntaktického inventáře. Konstruktorové defaulty a praktický význam doplňují jednotlivé kontrakty.

### `CgmCombinedCard.state`

**Typ:** `DashboardState`. Inicializace je popsána v kontraktu.

Stav CGM, grafu a bannerů dodaný z DashboardBloc.

Povinný final; build jej jen čte, nemusí obsahovat currentGlucose.

### `_DualCgmReadout.sources`

**Typ:** `List<CgmSourceReading>`. Inicializace je popsána v kontraktu.

Seznam CGM zdrojových readingů pro vícenásobný readout.

Povinný final, parent předem aplikuje display gate; třída sama nefiltruje ani neslučuje.

### `_DualCgmReadout.targetLow`

**Typ:** `double`. Inicializace je popsána v kontraktu.

Dolní osobní cíl pro barvení dual readoutu v mmol/L.

Povinný final double, bez vlastní validace rozsahu nebo pořadí.

### `_DualCgmReadout.targetHigh`

**Typ:** `double`. Inicializace je popsána v kontraktu.

Horní osobní cíl dual readoutu v mmol/L.

Povinný final double, sdílený se všemi řádky této konfigurace.

### `_DualCgmRow.reading`

**Typ:** `CgmSourceReading`. Inicializace je popsána v kontraktu.

Jeden CGM údaj včetně source, timestamp, value mmol/L a trend enumu.

Povinný final CgmSourceReading; řádek nezískává nový trend ani neověřuje skutečnou komunikaci senzoru.

### `_DualCgmRow.targetLow`

**Typ:** `double`. Inicializace je popsána v kontraktu.

Dolní cíl jednoho dual řádku v mmol/L.

Povinný final, použije glucoseColor; rovnice barvení je společná.

### `_DualCgmRow.targetHigh`

**Typ:** `double`. Inicializace je popsána v kontraktu.

Horní cíl jednoho dual řádku v mmol/L.

Povinný final, předaný z dual bloku.

### `_StaleCgmBanner.minutes`

**Typ:** `int`. Inicializace je popsána v kontraktu.

Celé minuty stáří hlavní CGM hodnoty.

Povinný final int; banner formátuje minuty/hodiny/dny, sám nenabízí časovač ani fresh gate.

### `CgmPriorityPromptCard.freshSourceIds`

**Typ:** `List<String>`. Inicializace je popsána v kontraktu.

Source id známých či neznámých vstupních zdrojů se čerstvými daty.

Povinný final List\<String>; knownSources filtruje později, didUpdateWidget porovnává join včetně pořadí.

### `CgmPriorityPromptCard.onChosen`

**Typ:** `VoidCallback?`. Inicializace je popsána v kontraktu.

Oznámení úspěšně uložené lokální priority rodiči.

Nullable VoidCallback, volá _choose pouze při mounted; výsledek serverového PUT se nemusí ještě dokončit.

### `CgmPriorityPromptCard.clock`

**Typ:** `DateTime Function()?`. Inicializace je popsána v kontraktu.

Volitelné hodiny pro výzvu a odklad.

Nullable DateTime Function(); _now dosadí DateTime.now, callback může být testový.

### `CgmPriorityPromptCard.mirrorToServer`

**Typ:** `Future<void> Function(CgmSourcePreference next)?`. Inicializace je popsána v kontraktu.

Volitelné asynchronní zrcadlení preference na server.

Nullable Future\<void> Function(CgmSourcePreference); zachytí se před await, default aktualizuje profil a pending řeší externí helper.

### `_CgmPriorityPromptCardState._pref`

**Typ:** `CgmSourcePreference?`. Inicializace je popsána v kontraktu.

Poslední načtená nebo lokálně zvolená CGM preference.

Nullable; null při startu skryje výzvu, _load a _choose mění UI cache.

### `_CgmPriorityPromptCardState._snoozedUntil`

**Typ:** `DateTime?`. Inicializace je popsána v kontraktu.

Konec lokálního odložení otázky priority.

Nullable DateTime; load z prefs, later nastaví now+snoozeFor, reminder tap smaže jen tuto paměťovou hodnotu.

### `_CgmPriorityPromptCardState._busy`

**Typ:** `bool`. **Deklarovaný inicializátor:** `false`.

Ochrana rozpracované volby priority a vypnutí tlačítek.

Defaultfalse; _choose nastaví true a mounted finally vrátífalse; _later vlastní busy nezavádí.

### `_CgmSourceWarningBanner.message`

**Typ:** `String`. Inicializace je popsána v kontraktu.

Hotová zpráva o telefonní CGM cestě nebo přihlášení.

Povinný final String z bloc; pomocníci z textu určují barvu a navigační cíl.

### `_CgmDiscrepancyBanner.discrepancy`

**Typ:** `CgmDiscrepancy`. Inicializace je popsána v kontraktu.

Již vypočtená neshoda CGM zdrojů.

Povinný final CgmDiscrepancy; UI formátuje obě hodnoty na 1 desetinu, práh neshody znovu nepočítá.

### `_CgmZoneChart.readings`

**Typ:** `List<GlucoseReading>`. Inicializace je popsána v kontraktu.

Vstupní CGM měření pro graf.

Povinný final List\<GlucoseReading>; build vytváří lokální spots a nemutuje DB.

### `_CgmZoneChart.color`

**Typ:** `Color`. Inicializace je popsána v kontraktu.

Historicky předaný barevný parametr grafu.

Povinný final Color; aktuální barevné segmenty jej nečtou, používají DT.gluLow/gluIn/gluHigh.

### `_CgmZoneChart.displayHours`

**Typ:** `int`. Inicializace je popsána v kontraktu.

Délka pevného vodorovného okna grafu v hodinách.

Final int, default 3; parent běžně předává 3/12/24; konstruktor sám hodnoty neomezuje.

### `_CgmZoneChart.targetLow`

**Typ:** `double`. Inicializace je popsána v kontraktu.

Dolní práh grafu v mmol/L.

Final double default 3.9; ovlivňuje zóny i rozšíření Y rozsahu a styl cílové mřížky.

### `_CgmZoneChart.targetHigh`

**Typ:** `double`. Inicializace je popsána v kontraktu.

Horní práh grafu v mmol/L.

Final double default 10.0; osobní explicitní vstup parentu má přednost.

### `_CgmZoneChart.smoothingEnabled`

**Typ:** `bool`. Inicializace je popsána v kontraktu.

Zapnutí vizuálního smoothing.

Final bool defaulttrue; čtyři vážené průchody a zaoblení vhodných segmentů, bez vlivu na raw/metriky.

### `_CgmZoneChart.insulinDoses`

**Typ:** `List<InsulinDoseRow>`. Inicializace je popsána v kontraktu.

Dávky použitelné pro značky CGM grafu.

Final seznam defaultprázdný; _buildEventMarkers ještě odstraní prime a čas mimo okno.

### `_CgmZoneChart.mealEvents`

**Typ:** `List<MealEventEntity>`. Inicializace je popsána v kontraktu.

Jídelní události pro zelené značky grafu.

Final seznam defaultprázdný; lokální marker smyčka neověřuje isDeleted.
