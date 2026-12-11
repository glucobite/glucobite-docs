# Oura, ranní výsledek a IOB na Přehledu

[Jak číst Přehled](../../uzivatel/prehled-obnova-a-karty.md) · [Technické souvislosti](../../technika/prehled-karty-a-obnova.md) · [Úplná mapa oblasti](prehled-reference.md)

Tato stránka vysvětluje vlastní jednotky současného zdroje včetně pomocných funkcí a callbacků. Prototypy zachovávají deklarované typy; neodvozené typy anonymních parametrů se nedoplňují odhadem. Čtení zdroje a analytické příklady nejsou novým spuštěním aplikace.

## Odpovědnost modulu

Oura výsledky a aktivní inzulin mají odlišný původ, jednotky a zobrazovací brány. Lokální barva nebo skrytí karty nejsou klinickým potvrzením výsledku.

## Jednotky

<a id="symbol-96ed3cb77444e6e7"></a>
### `_OuraReadinessBadge`

**ID:** `SYMBOL-96ed3cb77444e6e7`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2237`.

```dart
class _OuraReadinessBadge extends StatefulWidget
```

**Účel:** Zobrazuje poslední dostupný Oura readiness a teplotní odchylku.

**Vstupy:** Data načítá vlastní State přes OuraApiClient.

**Výstup:** StatefulWidget odznaku.

**Postup:** Vytvoří stav s obnovou po návratu a listenerem Oura foreground syncu.

**Účinky:** Samotná deklarace neprovádí síť.

**Chyby a meze:** DontUse brána je až v rodičovském movableCard.

**Volající a návaznosti:** Oura větev _DashboardContent.

**Životní cyklus a souběh:** Widget existuje jen při povoleném zobrazení této integrace.

<a id="symbol-8d44b9db20566ce7"></a>
### `_OuraReadinessBadge.new`

**ID:** `SYMBOL-8d44b9db20566ce7`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2238`.

```dart
const _OuraReadinessBadge()
```

**Účel:** Vytvoří konfiguraci odznaku Oury bez parametrů.

**Vstupy:** Žádné explicitní argumenty.

**Výstup:** Konstantní _OuraReadinessBadge.

**Postup:** Výchozí konstrukce widgetu.

**Účinky:** Bez datového zápisu.

**Chyby a meze:** Nevytváří ani neověřuje účet Oury.

**Volající a návaznosti:** WearableIntentGate Oura builder.

**Životní cyklus a souběh:** Stav načte data až v initState.

<a id="symbol-02a40b91a08b4677"></a>
### `_OuraReadinessBadge.createState`

**ID:** `SYMBOL-02a40b91a08b4677`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2241`.

```dart
State<_OuraReadinessBadge> createState()
```

**Účel:** Přidělí Oura odznaku jeho cache a posluchače.

**Vstupy:** Implicitní widget.

**Výstup:** _OuraReadinessBadgeState.

**Postup:** Nový State.

**Účinky:** Pouze konstrukce.

**Chyby a meze:** Nevrací dostupná data synchronně.

**Volající a návaznosti:** Flutter createState.

**Životní cyklus a souběh:** Framework naváže mixin a initState.

<a id="symbol-3076bd048738f537"></a>
### `_OuraReadinessBadgeState`

**ID:** `SYMBOL-3076bd048738f537`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2244`.

```dart
class _OuraReadinessBadgeState extends State<_OuraReadinessBadge>
    with ObnovaPrehleduMixin<_OuraReadinessBadge>
```

**Účel:** Vlastní cache posledního Oura přehledu.

**Vstupy:** OuraApiClient a OuraForegroundSync.obnovaOdznaku.

**Výstup:** State s nullable OuraLatest _data.

**Postup:** Načítá při vzniku, společném návratu a Oura sync signálu.

**Účinky:** Síťové načítání a UI cache.

**Chyby a meze:** Available=false ani chyba starou cache nemaže; souběh nemá generaci.

**Volající a návaznosti:** _OuraReadinessBadge.createState.

**Životní cyklus a souběh:** Dispose odhlásí Oura listener a přes super také společný mixin.

<a id="symbol-53d9d9526c0eb8f2"></a>
### `_OuraReadinessBadgeState.naObnovuPrehledu`

**ID:** `SYMBOL-53d9d9526c0eb8f2`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2251`.

```dart
void naObnovuPrehledu()
```

**Účel:** Po společném návratovém signálu znovu načte Oura odznak.

**Vstupy:** Implicitní stav a API klient.

**Výstup:** void; _load spuštěno unawaited.

**Postup:** Deleguje loaderu.

**Účinky:** Odstartuje klientský loader. OuraApiClient může použít 90sekundovou AsyncTtlCache nebo již probíhající Future, takže nemusí vzniknout nový HTTP GET.

**Chyby a meze:** Nečeká na jeho dokončení ani neslibuje nové údaje.

**Volající a návaznosti:** ObnovaPrehleduMixin hook.

**Životní cyklus a souběh:** Sdílená 60s brzda předchází hooku, loader nemá další vlastní guard.

<a id="symbol-11023fb06aafc4ce"></a>
### `_OuraReadinessBadgeState.initState`

**ID:** `SYMBOL-11023fb06aafc4ce`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2254`.

```dart
void initState()
```

**Účel:** Připojí počáteční Oura fetch a následný sync listener.

**Vstupy:** OuraForegroundSync singleton a vlastní _load.

**Výstup:** void.

**Postup:** super init s mixinem, _load(), addListener(_load).

**Účinky:** Síť a registrace listeneru.

**Chyby a meze:** Fetch a event sync se mohou překrýt; bez busy ochrany.

**Volající a návaznosti:** Framework při připojení odznaku.

**Životní cyklus a souběh:** Životnost listeneru odpovídá tomuto State.

<a id="symbol-4f52ef1f23679bb8"></a>
### `_OuraReadinessBadgeState.dispose`

**ID:** `SYMBOL-4f52ef1f23679bb8`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2264`.

```dart
void dispose()
```

**Účel:** Odebere posluchač synchronizace Oury.

**Vstupy:** OuraForegroundSync.obnovaOdznaku a callback _load.

**Výstup:** void.

**Postup:** removeListener a super.dispose.

**Účinky:** Úklid Oura listeneru a navazujícího mixinu.

**Chyby a meze:** Už rozběhnutý request neruší.

**Volající a návaznosti:** Framework při odstranění odznaku.

**Životní cyklus a souběh:** Loader hlídá mounted před setState.

<a id="symbol-c3c260d8e14c15ef"></a>
### `_OuraReadinessBadgeState._load`

**ID:** `SYMBOL-c3c260d8e14c15ef`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2269`.

```dart
Future<void> _load()
```

**Účel:** Načte poslední dostupné Oura hodnoty do odznaku.

**Vstupy:** DI OuraApiClient.getLatest.

**Výstup:** Future\<void>; cache se změní pouze při mounted&&available.

**Postup:** Await API a při splnění podmínky setState(_data=data).

**Účinky:** Volání OuraApiClient a podmíněná změna UI cache. Skutečný HTTP GET může nahradit 90sekundová klientská cache nebo sdílení probíhající Future.

**Chyby a meze:** Všechny chyby polkne; unavailable nezruší dříve zobrazená data.

**Volající a návaznosti:** initState, Oura listener a návratový hook.

**Životní cyklus a souběh:** Souběžné odpovědi se mohou uložit mimo pořadí.

<a id="symbol-e6610aa873cdfda9"></a>
### `_OuraReadinessBadgeState._load.@setState:1`

**ID:** `SYMBOL-e6610aa873cdfda9`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2274`.

```dart
()
```

**Účel:** Zapíše přijatý dostupný Oura přehled.

**Vstupy:** OuraLatest data z _load.

**Výstup:** void; _data=data.

**Postup:** Jedno přiřazení v setState.

**Účinky:** Přestavba odznaku.

**Chyby a meze:** Neprovádí kontrolu data noci ani validaci textového lastDate.

**Volající a návaznosti:** _load po mounted&&available.

**Životní cyklus a souběh:** Platí do dalšího úspěšného available fetch nebo zániku State.

<a id="symbol-6fafb35cfd4ec788"></a>
### `_OuraReadinessBadgeState.build`

**ID:** `SYMBOL-6fafb35cfd4ec788`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2282`.

```dart
Widget build(BuildContext context)
```

**Účel:** Zobrazí readiness, teplotu a datum Oury.

**Vstupy:** _data; readinessScore, temperatureDeviation, lastDate.

**Výstup:** Shrink bez cache, jinak odznak.

**Postup:** Readiness>=70 zelená,>=50 oranžová, jinak červená; teplota>0.5 varuje; teplotu formátuje na 1 desetinu přes `mmolUi`: desetinná čárka podle jazyka aplikace (en tečka), hodnota ani zaokrouhlení se nemění; datum substring(5).

**Účinky:** Jen vykreslení.

**Chyby a meze:** Zkrácení lastDate předpokládá vhodný řetězec; skóre se zde nepočítá a cache nemá vlastní stáří gate.

**Volající a návaznosti:** Flutter build Oura stavu.

**Životní cyklus a souběh:** Datum je převzatý lastDate; nejde o živé měření tělesné teploty.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-1028ee524c18c888"></a>
### `_SickDayBanner`

**ID:** `SYMBOL-1028ee524c18c888`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2349`.

```dart
class _SickDayBanner extends StatefulWidget
```

**Účel:** Nabízí informační banner zjištěné nemoci nebo zátěže.

**Vstupy:** Oura SickDayResult načtený stavem.

**Výstup:** StatefulWidget nemocového banneru.

**Postup:** Vytvoří stav a obnovovací listenery.

**Účinky:** Samotná deklarace nemá I/O.

**Chyby a meze:** Kód UI nedokládá klinickou diagnózu.

**Volající a návaznosti:** Pevný horní blok Přehledu.

**Životní cyklus a souběh:** Současný text přebírá serverový kontrakt a jeho zálohu.

<a id="symbol-a79b41f0aa08a644"></a>
### `_SickDayBanner.new`

**ID:** `SYMBOL-a79b41f0aa08a644`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2350`.

```dart
const _SickDayBanner()
```

**Účel:** Vytvoří konfiguraci nemocového banneru.

**Vstupy:** Bez vlastních argumentů.

**Výstup:** Konstantní _SickDayBanner.

**Postup:** Výchozí widget konstrukce.

**Účinky:** Bez sítě.

**Chyby a meze:** Nezajišťuje dostupnost Oury.

**Volající a návaznosti:** _DashboardContent.build.

**Životní cyklus a souběh:** Data vzniknou až při připojení State.

<a id="symbol-b50f7f61c641d319"></a>
### `_SickDayBanner.createState`

**ID:** `SYMBOL-b50f7f61c641d319`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2353`.

```dart
State<_SickDayBanner> createState()
```

**Účel:** Založí stav nemoci a jeho lokální zavření.

**Vstupy:** Implicitní widget.

**Výstup:** _SickDayBannerState.

**Postup:** Vrátí nový State.

**Účinky:** Konstrukce nullable cache a dismissed příznaku.

**Chyby a meze:** Stav se nesdílí s kalkulačkou.

**Volající a návaznosti:** Flutter createState.

**Životní cyklus a souběh:** Nová instance resetuje dismissed=false.

<a id="symbol-fda6348ddfc3bf57"></a>
### `_SickDayBannerState`

**ID:** `SYMBOL-fda6348ddfc3bf57`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2356`.

```dart
class _SickDayBannerState extends State<_SickDayBanner>
    with ObnovaPrehleduMixin<_SickDayBanner>
```

**Účel:** Drží nemocový výsledek a rozhodnutí skrýt banner.

**Vstupy:** Oura API, Oura sync notifier a společný resume signál.

**Výstup:** State s _data a _dismissed.

**Postup:** Načítá výsledek, při detected=false jej smaže a vykresluje serverový text dle severity.

**Účinky:** Síť, UI cache a paměťové zavření.

**Chyby a meze:** Zavření trvá do zániku stavu a nový detected jej neruší.

**Volající a návaznosti:** _SickDayBanner.createState.

**Životní cyklus a souběh:** Offline zachovává poslední cache; to se liší od úspěšné negativní odpovědi.

<a id="symbol-24e07a178f6bc23e"></a>
### `_SickDayBannerState.naObnovuPrehledu`

**ID:** `SYMBOL-24e07a178f6bc23e`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2363`.

```dart
void naObnovuPrehledu()
```

**Účel:** Obnoví nemocový výsledek po skutečném návratu.

**Vstupy:** Implicitní State a API.

**Výstup:** void; unawaited _load.

**Postup:** Deleguje načtení.

**Účinky:** Odstartuje klientský loader; 90sekundová AsyncTtlCache nebo sdílení probíhající Future mohou zabránit novému HTTP GET.

**Chyby a meze:** Nepřepočítává klinické pravidlo lokálně.

**Volající a návaznosti:** ObnovaPrehleduMixin hook.

**Životní cyklus a souběh:** Dokončení se nečeká společným notifierem.

<a id="symbol-b60273315a53b2ac"></a>
### `_SickDayBannerState.initState`

**ID:** `SYMBOL-b60273315a53b2ac`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2366`.

```dart
void initState()
```

**Účel:** Spustí počáteční kontrolu nemoci a připojí Oura listener.

**Vstupy:** _load a OuraForegroundSync.obnovaOdznaku.

**Výstup:** void.

**Postup:** Super init, _load a addListener(_load).

**Účinky:** Fetch a registrace callbacku.

**Chyby a meze:** Dva zdroje obnovy mohou způsobit překryv requestů.

**Volající a návaznosti:** Framework initState.

**Životní cyklus a souběh:** Super zároveň registruje společnou obnovu Přehledu.

<a id="symbol-9b3f1c2bd85f3d30"></a>
### `_SickDayBannerState.dispose`

**ID:** `SYMBOL-9b3f1c2bd85f3d30`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2374`.

```dart
void dispose()
```

**Účel:** Uklidí nemocový listener při zániku karty.

**Vstupy:** Oura notifier a _load callback.

**Výstup:** void.

**Postup:** Odebere listener a zavolá super.dispose.

**Účinky:** Úklid Oura a mixin odběru.

**Chyby a meze:** Nerozhoduje o serverových údajích ani jejich uchování.

**Volající a návaznosti:** Framework dispose.

**Životní cyklus a souběh:** Rozběhnutý loader po await zkontroluje mounted.

<a id="symbol-9e9a512077ad76aa"></a>
### `_SickDayBannerState._load`

**ID:** `SYMBOL-9e9a512077ad76aa`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2379`.

```dart
Future<void> _load()
```

**Účel:** Aktualizuje nebo odstraní aktuální nemocový výsledek.

**Vstupy:** OuraApiClient.getSickDayCheck.

**Výstup:** Future\<void>.

**Postup:** Await data; při !mounted skončí; detected uloží, při !detected a existující cache ji vynuluje.

**Účinky:** Volání klienta a změna UI cache; nový HTTP GET závisí také na klientské 90sekundové cache a sdílení probíhající Future.

**Chyby a meze:** Propagovanou chybu polkne a zachová stará data; dismissed se nemění. SickDayResult.fromJson však chybějící nebo null detected převádí na false, takže úspěšně parsovaný model může cache vymazat i bez výslovného záporného pole v odpovědi.

**Volající a návaznosti:** Init, Oura sync listener a resume hook.

**Životní cyklus a souběh:** Nemá generaci requestu; pozdější dokončení může přepsat novější požadavek.

<a id="symbol-a69738b90ee921fa"></a>
### `_SickDayBannerState._load.@setState:1`

**ID:** `SYMBOL-a69738b90ee921fa`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2388`.

```dart
()
```

**Účel:** Uloží právě zjištěný nemocový výsledek.

**Vstupy:** SickDayResult data s detected=true.

**Výstup:** void; _data=data.

**Postup:** Jedno přiřazení v setState.

**Účinky:** Přestavba banneru.

**Chyby a meze:** Nevrací již zavřený banner do viditelného stavu.

**Volající a návaznosti:** Kladná větev _load.

**Životní cyklus a souběh:** Cache zůstává, dokud ji další úspěšná negativní odpověď nesmaže.

<a id="symbol-08a267beeddf01a0"></a>
### `_SickDayBannerState._load.@setState:2`

**ID:** `SYMBOL-08a267beeddf01a0`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2390`.

```dart
()
```

**Účel:** Odstraní nemocový výsledek, když klient úspěšně vrátí model s detected=false.

**Vstupy:** Dříve neprázdná _data a data.detected=false.

**Výstup:** void; _data=null.

**Postup:** Vynuluje cache v setState.

**Účinky:** Banner se přestane vykreslovat.

**Chyby a meze:** Propagovaná výjimka sem nevede. Chybějící nebo null detected však parser modelu dosadí jako false, a tím může větev spustit i neúplná mapa odpovědi.

**Volající a návaznosti:** Záporná větev _load.

**Životní cyklus a souběh:** Jde o novou návratovou aktualizaci, ne prosté skrytí chyby.

<a id="symbol-ee804c2a3766b732"></a>
### `_SickDayBannerState.build`

**ID:** `SYMBOL-ee804c2a3766b732`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2398`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí nemocový banner a text odpovědi.

**Vstupy:** _data, _dismissed, severity a serverový text/fallback.

**Výstup:** Shrink nebo barevný informační blok s křížkem.

**Postup:** urgent červená, alert oranžová, ostatní žlutá; nadpis/text z modelu; při chybějícím textServer přidá teplotu (přes `mmolUi`: desetinná čárka podle jazyka aplikace (en tečka), hodnota ani zaokrouhlení se nemění) a HRV pokles>5. Barvy stupňů jsou pojmenované konstanty `SemanticColors.ouraHigh`, `ouraElevated`, `ouraMild` a podklady `sickDay*Bg` se stejnými hodnotami jako dřív.

**Účinky:** Vytvoří možnost paměťového zavření.

**Chyby a meze:** Severity je převzatá klasifikace, ne zde vypočtená diagnóza ani pokyn změnit dávku.

**Volající a návaznosti:** Flutter build nemocového stavu.

**Životní cyklus a souběh:** Dismissed má přednost i před novým kladným výsledkem loaderu.

<a id="symbol-c927441ca7cd33a2"></a>
### `_SickDayBannerState.build.@onTap:1`

**ID:** `SYMBOL-c927441ca7cd33a2`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2483`.

```dart
()
```

**Účel:** Zavře nemocový banner křížkem.

**Vstupy:** Aktuální připojený State.

**Výstup:** void po setState.

**Postup:** Nastaví _dismissed=true.

**Účinky:** Pouze lokální UI změna.

**Chyby a meze:** Neodvolává serverový výsledek ani nemaže zdravotní záznam.

**Volající a návaznosti:** GestureDetector.onTap křížku.

**Životní cyklus a souběh:** Zůstává zavřeno do vytvoření nového stavu widgetu.

<a id="symbol-90c7bf3ff6a53c40"></a>
### `_SickDayBannerState.build.@onTap:1.@setState:1`

**ID:** `SYMBOL-90c7bf3ff6a53c40`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2483`.

```dart
()
```

**Účel:** Uloží paměťové rozhodnutí skrýt nemocový banner.

**Vstupy:** _dismissed.

**Výstup:** void; true.

**Postup:** Jediné přiřazení v setState callbacku.

**Účinky:** Přestavba odstraní banner.

**Chyby a meze:** Neprovádí prefs zápis.

**Volající a návaznosti:** Vnořené tělo křížku nemocového banneru.

**Životní cyklus a souběh:** Další _load tento příznak neresetuje.

<a id="symbol-87b4173a45c92005"></a>
### `dashboardChartTimeLabel`

**ID:** `SYMBOL-87b4173a45c92005`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2501`.

```dart
String dashboardChartTimeLabel(DateTime now, int minutesAgo)
```

**Účel:** Formátuje čas osového ticku bez ztráty minut.

**Vstupy:** DateTime now a int minutesAgo.

**Výstup:** HH:MM po odečtení minut.

**Postup:** now.subtract(Duration(minutes:minutesAgo)), hour/minute padLeft2.

**Účinky:** Čisté formátování.

**Chyby a meze:** Nepřevádí UTC na local; používá časovou reprezentaci předaného now.

**Volající a návaznosti:** Spodní osa CGM grafu a původní helper testy.

**Životní cyklus a souběh:** Nezaokrouhluje na celé hodiny; přechod dne řeší DateTime.

<a id="symbol-0c5f62db3d3dba9e"></a>
### `dashboardDoseMarkerColor`

**ID:** `SYMBOL-0c5f62db3d3dba9e`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2520`.

```dart
Color dashboardDoseMarkerColor(
  InsulinDoseRow dose, [
  GbColors barvy = GbColors.dark,
])
```

**Účel:** Zvolí vizuální barvu inzulinové značky.

**Vstupy:** InsulinDoseRow.isPrime a nepovinná sada barev `barvy` (výchozí `GbColors.dark`); graf předává `context.gb`.

**Výstup:** `barvy.text3` pro prime, `barvy.copper.accent` pro skutečnou dávku. Podle komentáře zdroje dává výchozí tmavá sada dřívější hodnoty `DT.text3` a `DT.accent`.

**Postup:** Ternární volba podle isPrime.

**Účinky:** Bez zápisu.

**Chyby a meze:** Současná grafová smyčka prime předem filtruje, helper však kompatibilní větev zachovává.

**Volající a návaznosti:** _buildEventMarkers a samostatné helperové kontroly.

**Životní cyklus a souběh:** Jen zobrazení, ne výběr dávky pro IOB.

<a id="symbol-1c4a8b68281f9ca2"></a>
### `dashboardChartDoses`

**ID:** `SYMBOL-1c4a8b68281f9ca2`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2529`.

```dart
Iterable<InsulinDoseRow> dashboardChartDoses(Iterable<InsulinDoseRow> doses)
```

**Účel:** Vyřadí prostřiky z grafu glykémie.

**Vstupy:** Iterable\<InsulinDoseRow> doses.

**Výstup:** Líný Iterable jen !isPrime.

**Postup:** Vrátí doses.where predikát.

**Účinky:** Nemutuje zdrojový seznam ani dávky.

**Chyby a meze:** Nefiltruje další stavy dávky, které má řešit upstream DAO.

**Volající a návaznosti:** _buildEventMarkers.

**Životní cyklus a souběh:** Skutečné filtrování proběhne při iteraci výsledku.

<a id="symbol-864717ad18e4b2e1"></a>
### `dashboardChartDoses.@where:1`

**ID:** `SYMBOL-864717ad18e4b2e1`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2530`.

```dart
(d)
```

**Účel:** Rozliší skutečnou dávku od prostřiku pro graf.

**Vstupy:** InsulinDoseRow d.

**Výstup:** bool !d.isPrime.

**Postup:** Neguje isPrime.

**Účinky:** Bez zápisu.

**Chyby a meze:** Neznámou velikost, smazání a čas neřeší.

**Volající a návaznosti:** where v dashboardChartDoses.

**Životní cyklus a souběh:** Jediný účel je prezentační prime filtrace.

<a id="symbol-c61183966742e89b"></a>
### `dashboardDoseMarkerLabel`

**ID:** `SYMBOL-c61183966742e89b`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2534`.

```dart
String dashboardDoseMarkerLabel(AppLocalizations l10n, InsulinDoseRow dose)
```

**Účel:** Vytvoří text značky dávky v grafu.

**Vstupy:** l10n a InsulinDoseRow.amount U, isPrime.

**Výstup:** Přesně formátované jednotky s U a případným textem testu průtoku.

**Postup:** formatUnits zachová přesnost, prime připojí l10n.dashboardPrimeDoseLabel.

**Účinky:** Čisté formátování.

**Chyby a meze:** Nezaokrouhluje sám dávku na celé U.

**Volající a návaznosti:** LabelResolver grafu a helperové testy.

**Životní cyklus a souběh:** Prime větev může být volána samostatně, i když graf dnes prime nezobrazuje.

<a id="symbol-7790e8b3d86f8062"></a>
### `dashboardDoseRowTitle`

**ID:** `SYMBOL-7790e8b3d86f8062`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2542`.

```dart
String dashboardDoseRowTitle(AppLocalizations l10n, InsulinDoseRow dose)
```

**Účel:** Vytvoří titulek dávky v posledních záznamech.

**Vstupy:** l10n a dose.amount U, isPrime.

**Výstup:** Text N U, u prime navíc oddělený popis testu průtoku.

**Postup:** formatUnits a podmíněné připojení labelu.

**Účinky:** Bez datových účinků.

**Chyby a meze:** Titulek neznamená nově potvrzené podání dávky.

**Volající a návaznosti:** DashboardInsulinDoseRow.build.

**Životní cyklus a souběh:** Podporuje stejné jednotky jako ostatní řádky, nikoli vlastní výpočet IOB.

<a id="symbol-d6350f13147bca29"></a>
### `dashboardMealRowMeta`

**ID:** `SYMBOL-d6350f13147bca29`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2555`.

```dart
String dashboardMealRowMeta(
  MealEventEntity event,
  double? soucetDavekU, {
  String jazyk = 'en',
})
```

**Účel:** Spojí porci jídla a známý součet přiřazených dávek.

**Vstupy:** MealEventEntity.portionValue/portionUnit, nullable double soucetDavekU a pojmenovaný `jazyk` s výchozí hodnotou `en` (současný kód repozitáře, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaném APK 1.44.0+58 a v APK 1.46.0+60 (nainstalováno 12. 11. 2026), viz [evidence vydání](../../zmeny/vydani.md)).

**Výstup:** Text porce, při známém součtu navíc formátované U.

**Postup:** Porci vytvoří vždy z `toString` hodnoty; v současném kódu repozitáře přes `desetinnaCarkaVTextu(…, jazyk)` (mimo en čárka, `150,0 g`); null vrátí samotnou porci, jinak připojí součet z `formatUnits`, jehož formát se nemění.

**Účinky:** Čistý textový helper.

**Chyby a meze:** Null nezaměňuje za 0 U; nijak nepřepočítává porci na sacharidy.

**Volající a návaznosti:** _CombinedRecentFeedState._buildMealRow.

**Životní cyklus a souběh:** Součet dodává existující soucetDavekJidla helper a stream DAO.

<a id="symbol-9968e8f03679ae99"></a>
### `DashboardInsulinDoseRow`

**ID:** `SYMBOL-9968e8f03679ae99`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2570`.

```dart
class DashboardInsulinDoseRow extends StatelessWidget
```

**Účel:** Zobrazuje jednu inzulinovou dávku včetně rozlišení prostřiku.

**Vstupy:** InsulinDoseRow a nullable texty time, time2.

**Výstup:** StatelessWidget dávkového řádku.

**Postup:** Formátuje typ, dávku a pero; prime ztlumí opacity a šedou.

**Účinky:** Jen zobrazení.

**Chyby a meze:** Řádek zde není editační ani potvrzovací ovladač.

**Volající a návaznosti:** CombinedRecentFeed a samostatné prezentační testy.

**Životní cyklus a souběh:** Samotné časy přebírá již předformátované od volajícího.

<a id="symbol-b82ba34778d4e514"></a>
### `DashboardInsulinDoseRow.new`

**ID:** `SYMBOL-b82ba34778d4e514`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2571`.

```dart
const DashboardInsulinDoseRow({
    super.key,
    required this.dose,
    this.time,
    this.time2,
  })
```

**Účel:** Přijme data jedné dávky pro řádek.

**Vstupy:** Povinné dose, volitelné key/time/time2.

**Výstup:** DashboardInsulinDoseRow.

**Postup:** Uloží final parametry.

**Účinky:** Bez I/O.

**Chyby a meze:** Nepočítá relativní čas; dělá to caller.

**Volající a návaznosti:** _buildInsulinRow v recent feed.

**Životní cyklus a souběh:** Immutable snapshot dávky.

<a id="symbol-217d6eafdd6a099c"></a>
### `DashboardInsulinDoseRow._typeLabel`

**ID:** `SYMBOL-217d6eafdd6a099c`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2582`.

```dart
String _typeLabel(AppLocalizations l10n)
```

**Účel:** Pojmenuje typ nebo podtyp inzulinu.

**Vstupy:** dose.insulinType, insulinSubtype a l10n.

**Výstup:** String typového štítku.

**Postup:** Rapid s podtypem: novorapid→NovoRapid, other→lokalizovaný rapid, jiný první znak velký; bez něj rapid/long podle typu.

**Účinky:** Bez zápisu.

**Chyby a meze:** Každý typ jiný než rapid padá do long větve; vlastní validace enumu chybí.

**Volající a návaznosti:** DashboardInsulinDoseRow.build.

**Životní cyklus a souběh:** Štítek se odvozuje z uložené dávky, nikoli současné konfigurace pera.

<a id="symbol-77b84f7cddbc5460"></a>
### `DashboardInsulinDoseRow.build`

**ID:** `SYMBOL-77b84f7cddbc5460`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2596`.

```dart
Widget build(BuildContext context)
```

**Účel:** Sestaví čitelný řádek dávky.

**Vstupy:** dose, l10n a předané časové texty.

**Výstup:** DsListRow, pro prime zabalený Opacity0.6.

**Postup:** Meta spojí typ a případné NovoPen·serial; title helper; barva ikony prime `context.gb.text3` (šedá), jinak `context.gb.copper.accent`.

**Účinky:** Jen prezentační složení.

**Chyby a meze:** Serial může být osobní údaj; nevkládat reálné hodnoty do dokumentačních médií.

**Volající a návaznosti:** Flutter build DashboardInsulinDoseRow.

**Životní cyklus a souběh:** Ztlumení prime nemění uloženou dávku ani její účast v jiných výpočtech.

<a id="symbol-949586df1765e1bc"></a>
### `morningStrainComponentLabel`

**ID:** `SYMBOL-949586df1765e1bc`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2635`.

```dart
String morningStrainComponentLabel(AppLocalizations l10n, String component)
```

**Účel:** Pojmenuje složku ranního skóre.

**Vstupy:** l10n a component String.

**Výstup:** Lokalizovaný temperature/sleep/rhr/readiness, HRV nebo původní klíč.

**Postup:** Switch na pět známých komponent.

**Účinky:** Bez vedlejších účinků.

**Chyby a meze:** Neznámý klíč zachovává, nepovažuje jej za nulu.

**Volající a návaznosti:** Chybějící komponenty MorningStrainBadgeView.

**Životní cyklus a souběh:** Jde o vysvětlení dat, ne výpočet skóre.

<a id="symbol-b8dc16449fdfde3c"></a>
### `morningStrainAgeNote`

**ID:** `SYMBOL-b8dc16449fdfde3c`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2653`.

```dart
String? morningStrainAgeNote(
  AppLocalizations l10n,
  MorningStrainResult data,
  DateTime now,
)
```

**Účel:** Vysvětlí noc, ze které pochází ranní skóre.

**Vstupy:** l10n, MorningStrainResult a DateTime now.

**Výstup:** null pro dnes, datum pro včera/starou, text neznámé noci.

**Postup:** Rozhodne podle data.freshnessAt(now); dated větve používají nightDate!.

**Účinky:** Čisté formátování.

**Chyby a meze:** Nenulový night předpokládá kontrakt freshnessAt pro dated větve.

**Volající a návaznosti:** MorningStrainBadgeView.build.

**Životní cyklus a souběh:** Samotný view starou noc předem skrývá, helper ji přesto umí popsat.

<a id="symbol-d91205b125455899"></a>
### `MorningStrainBadgeView`

**ID:** `SYMBOL-d91205b125455899`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2671`.

```dart
class MorningStrainBadgeView extends StatelessWidget
```

**Účel:** Zobrazuje ranní skóre bez sítě a DI.

**Vstupy:** MorningStrainResult data a explicitní now.

**Výstup:** StatelessWidget MorningStrainBadgeView.

**Postup:** build aplikuje dostupnost, počet chybějících složek a stáří noci.

**Účinky:** Jen zobrazení a tooltip.

**Chyby a meze:** Není to místo výpočtu skóre nebo klinické validace.

**Volající a návaznosti:** _MorningStrainBadgeState.build a prezentační testy.

**Životní cyklus a souběh:** Explicitní čas usnadňuje izolovanou kontrolu čerstvosti.

<a id="symbol-9c0f1f0b2cb12c67"></a>
### `MorningStrainBadgeView.new`

**ID:** `SYMBOL-9c0f1f0b2cb12c67`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2672`.

```dart
const MorningStrainBadgeView({
    super.key,
    required this.data,
    required this.now,
  })
```

**Účel:** Přijme výsledek a čas pro ranní odznak.

**Vstupy:** Povinné data, now a volitelný key.

**Výstup:** Konstantní MorningStrainBadgeView.

**Postup:** Uloží final pole.

**Účinky:** Bez I/O.

**Chyby a meze:** Nevaliduje hodnotu score ani datum noci.

**Volající a návaznosti:** Loaderový wrapper a testová sestavení.

**Životní cyklus a souběh:** Změna dne vyžaduje nový build s novým now.

<a id="symbol-8a29a6a7aed69056"></a>
### `MorningStrainBadgeView.build`

**ID:** `SYMBOL-8a29a6a7aed69056`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2682`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí dostupné ranní skóre a jeho omezení.

**Vstupy:** data, now, l10n.

**Výstup:** Shrink nebo odznak se skóre/riskem/tooltipem/chybějícími složkami.

**Postup:** Skryje !available, nullscore,>1 unknown a stara; riziko high/elevated/mild/ostatní barví; ne-dnes šedě, přidá ageNote a missing názvy.

**Účinky:** Jen UI.

**Chyby a meze:** Neznámý risk padá do low textu; skóre nepřepočítává a chybějící složky nenahrazuje.

**Volající a návaznosti:** Flutter build MorningStrainBadgeView.

**Životní cyklus a souběh:** Včerejší/neznámá noc může být viditelná šedě, starší ne.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-e74551500c8a3802"></a>
### `MorningStrainBadgeView.build.@map:1`

**ID:** `SYMBOL-e74551500c8a3802`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2790`.

```dart
(c)
```

**Účel:** Přeloží každý chybějící klíč ranního skóre.

**Vstupy:** Component String c a l10n.

**Výstup:** String z morningStrainComponentLabel.

**Postup:** Deleguje pojmenování jednotlivé složky.

**Účinky:** Bez zápisu.

**Chyby a meze:** Neznámé klíče se dál zobrazí raw.

**Volající a návaznosti:** missing.map před join(', ') v ranním odznaku.

**Životní cyklus a souběh:** Zachovává pořadí dodané serverem.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-e5c906fd83b12588"></a>
### `_MorningStrainBadge`

**ID:** `SYMBOL-e5c906fd83b12588`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2804`.

```dart
class _MorningStrainBadge extends StatefulWidget
```

**Účel:** Načítá ranní zatížení pro prezentační view.

**Vstupy:** Vlastní State přes OuraApiClient.

**Výstup:** StatefulWidget wrapperu.

**Postup:** createState vrátí loaderový stav s obnovou.

**Účinky:** Deklarace nemá síťové účinky.

**Chyby a meze:** Podmínky view nejsou důkaz klinického predikčního výkonu.

**Volající a návaznosti:** MorningStrain položka movableCard.

**Životní cyklus a souběh:** Wrapper má samostatnou cache od readiness a nemocového výsledku.

<a id="symbol-0688a86f013a6720"></a>
### `_MorningStrainBadge.new`

**ID:** `SYMBOL-0688a86f013a6720`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2805`.

```dart
const _MorningStrainBadge()
```

**Účel:** Vytvoří ranní wrapper bez dalších parametrů.

**Vstupy:** Žádné argumenty.

**Výstup:** Konstantní _MorningStrainBadge.

**Postup:** Výchozí konstrukce.

**Účinky:** Bez I/O.

**Chyby a meze:** Nezajišťuje připojení Oury.

**Volající a návaznosti:** _movableCard morningStrain větev.

**Životní cyklus a souběh:** Síť začne až v initState stavu.

<a id="symbol-9e4e4f31fd559fb7"></a>
### `_MorningStrainBadge.createState`

**ID:** `SYMBOL-9e4e4f31fd559fb7`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2808`.

```dart
State<_MorningStrainBadge> createState()
```

**Účel:** Vytvoří stav pro načítání ranního výsledku.

**Vstupy:** Implicitní widget.

**Výstup:** _MorningStrainBadgeState.

**Postup:** Nový State.

**Účinky:** Alokace lokální cache.

**Chyby a meze:** Neprovádí výpočet ani fetch synchronně.

**Volající a návaznosti:** Flutter createState.

**Životní cyklus a souběh:** Framework připojí mixin a Oura listener.

<a id="symbol-23ca36fb1552f7a5"></a>
### `_MorningStrainBadgeState`

**ID:** `SYMBOL-23ca36fb1552f7a5`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2811`.

```dart
class _MorningStrainBadgeState extends State<_MorningStrainBadge>
    with ObnovaPrehleduMixin<_MorningStrainBadge>
```

**Účel:** Drží poslední dostupný ranní výsledek.

**Vstupy:** Oura API, Oura sync notifier a ObnovaPrehledu.

**Výstup:** State s nullable MorningStrainResult.

**Postup:** Tři vstupy obnovy vedou na _load, build předá view aktuální čas.

**Účinky:** Síť a cache.

**Chyby a meze:** Nové available=false starou _data nemaže; view má vlastní gate.

**Volající a návaznosti:** _MorningStrainBadge.createState.

**Životní cyklus a souběh:** Souběžná načítání nejsou serializovaná.

<a id="symbol-14daecce8cae35da"></a>
### `_MorningStrainBadgeState.naObnovuPrehledu`

**ID:** `SYMBOL-14daecce8cae35da`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2817`.

```dart
void naObnovuPrehledu()
```

**Účel:** Obnoví ranní skóre při návratovém signálu.

**Vstupy:** Aktuální State a API.

**Výstup:** void; unawaited _load.

**Postup:** Deleguje loaderu.

**Účinky:** Spustí klientský loader; 90sekundová AsyncTtlCache nebo sdílení probíhající Future mohou vrátit výsledek bez nového HTTP GET.

**Chyby a meze:** Signál nečeká na výsledek a nevymaže předem starý odznak.

**Volající a návaznosti:** Mixin.naObnovuPrehledu.

**Životní cyklus a souběh:** Časová brzda je společná, ne vlastní této kartě.

<a id="symbol-a17662b192d82d68"></a>
### `_MorningStrainBadgeState.initState`

**ID:** `SYMBOL-a17662b192d82d68`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2820`.

```dart
void initState()
```

**Účel:** Připraví počáteční fetch a Oura sync listener ranního odznaku.

**Vstupy:** _load a OuraForegroundSync.obnovaOdznaku.

**Výstup:** void.

**Postup:** Super init, _load a addListener.

**Účinky:** Fetch a listener.

**Chyby a meze:** Neřeší přetížení více souběžnými signály.

**Volající a návaznosti:** Framework initState.

**Životní cyklus a souběh:** Super registruje i návratovou obnovu.

<a id="symbol-3f40d72ba37a47dc"></a>
### `_MorningStrainBadgeState.dispose`

**ID:** `SYMBOL-3f40d72ba37a47dc`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2828`.

```dart
void dispose()
```

**Účel:** Odhlásí Oura sync callback ranního odznaku.

**Vstupy:** _load a Oura notifier.

**Výstup:** void.

**Postup:** RemoveListener a super.dispose.

**Účinky:** Úklid obou obnovovacích vazeb.

**Chyby a meze:** Nerozpracované requesty explicitně neruší.

**Volající a návaznosti:** Framework dispose.

**Životní cyklus a souběh:** Loader před setState kontroluje mounted.

<a id="symbol-8c8bbd0d17c40d06"></a>
### `_MorningStrainBadgeState._load`

**ID:** `SYMBOL-8c8bbd0d17c40d06`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2833`.

```dart
Future<void> _load()
```

**Účel:** Stáhne dostupný ranní výsledek.

**Vstupy:** OuraApiClient.getMorningStrain.

**Výstup:** Future\<void>; updated cache pouze při mounted&&available.

**Postup:** Await API a podmíněně setState(_data=data).

**Účinky:** Volání klienta a podmíněná změna UI cache; nový HTTP GET závisí také na klientské 90sekundové cache a sdílení probíhající Future.

**Chyby a meze:** Catch zachová starý výsledek; unavailable se také neukládá.

**Volající a návaznosti:** Init, Oura listener a návratový hook.

**Životní cyklus a souběh:** Pozdější dokončení staršího requestu může přepsat cache.

<a id="symbol-56350cc8d2fbd58b"></a>
### `_MorningStrainBadgeState._load.@setState:1`

**ID:** `SYMBOL-56350cc8d2fbd58b`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2838`.

```dart
()
```

**Účel:** Uloží dostupný ranní výsledek pro zobrazení.

**Vstupy:** MorningStrainResult data.

**Výstup:** void; nová _data.

**Postup:** Jediné přiřazení v setState.

**Účinky:** Přestavba wrapperu.

**Chyby a meze:** Vlastní display gate aplikuje až view.

**Volající a návaznosti:** _load po mounted&&available.

**Životní cyklus a souběh:** Nejde o přepočet výsledku ze vstupních biometrických dat.

<a id="symbol-534b69bb8b0d4f32"></a>
### `_MorningStrainBadgeState.build`

**ID:** `SYMBOL-534b69bb8b0d4f32`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2846`.

```dart
Widget build(BuildContext context)
```

**Účel:** Předá cache ranního výsledku do čistého view.

**Vstupy:** _data a DateTime.now.

**Výstup:** Shrink pro null, jinak MorningStrainBadgeView.

**Postup:** Zkopíruje lokální referenci a předá data/now.

**Účinky:** Jen tvorba widgetu.

**Chyby a meze:** Samotný wrapper nedetekuje starou noc; dělá to view.

**Volající a návaznosti:** Flutter build ranního stavu.

**Životní cyklus a souběh:** Nové now vzniká při buildu, nikoli pravidelným timerem zde.

<a id="symbol-e819c6fe652a61fb"></a>
### `_TirCard`

**ID:** `SYMBOL-e819c6fe652a61fb`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2862`.

```dart
class _TirCard extends StatelessWidget
```

**Účel:** Seskupuje TIR/TITR a základní statistiky glykémie.

**Vstupy:** TirResult tir a QuickStats stats.

**Výstup:** StatelessWidget statistické karty.

**Postup:** build zobrazí TirBar nebo noData a podmíněné dlaždice.

**Účinky:** Bez výpočtu klinických metrik v této třídě.

**Chyby a meze:** Hodnoty přebírá z bloc pro vybrané období.

**Volající a návaznosti:** TIR větev movableCard.

**Životní cyklus a souběh:** Nejde o odstraněnou starou kartu Quick stats s predikcí.

<a id="symbol-e54bc9a598098556"></a>
### `_TirCard.new`

**ID:** `SYMBOL-e54bc9a598098556`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2865`.

```dart
const _TirCard({required this.tir, required this.stats})
```

**Účel:** Přijme hotový výsledek TIR a statistik.

**Vstupy:** Povinné tir a stats.

**Výstup:** Konstantní _TirCard.

**Postup:** Uloží final parametry.

**Účinky:** Bez sítě a DB.

**Chyby a meze:** Nekontroluje součet procent ani počet měření.

**Volající a návaznosti:** _DashboardContent._movableCard.

**Životní cyklus a souběh:** Odpovědnost za kvalitu výsledku má výpočetní vrstva.

<a id="symbol-de19c8dcb308682a"></a>
### `_TirCard.build`

**ID:** `SYMBOL-de19c8dcb308682a`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2868`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí TIR pásma a průměr/min/max.

**Vstupy:** tir, stats, l10n.

**Výstup:** AppCard s TirBar a při stats.count>0 StatTilesRow.

**Postup:** MáData pokud některé TIR pásmo>0; jinak noData; TITR přebere tightRange; čísla na 1 desetinu přes `mmolUi`: desetinná čárka podle jazyka aplikace (en tečka), hodnota ani zaokrouhlení se nemění; min<3.9 a max>10.0 barevně (`context.gb.gluLow` a `gluHigh`).

**Účinky:** Jen zobrazení.

**Chyby a meze:** Barvy Min/Max mají pevné hranice 3.9/10.0, nikoli osobní cíle grafu; dvě části mají oddělené podmínky dat.

**Volající a návaznosti:** Flutter build _TirCard.

**Životní cyklus a souběh:** Výpočet procent, jmenovatel a pokrytí se dokumentují u existujícího CALC.

<a id="symbol-7d69c3f1837e2cfe"></a>
### `_IobCard`

**ID:** `SYMBOL-7d69c3f1837e2cfe`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2972`.

```dart
class _IobCard extends StatelessWidget
```

**Účel:** Zobrazuje aktivní inzulin a vstup do korekce.

**Vstupy:** double iob U a parametryNenactene flag.

**Výstup:** StatelessWidget _IobCard.

**Postup:** build vybere barvu hodnoty, rozložení podle šířky a vysvětlení parametrů. Řádek karty skládá pomocná metoda `_iobRadek` a pod ním vpravo stojí `PosledniBolusRadek` s časem posledního bolusu (jen zobrazení).

**Účinky:** Pouze prezentace a vložené KorekceTlacitko.

**Chyby a meze:** IOB barva není doporučení velikosti další dávky.

**Volající a návaznosti:** Normální IOB větev a hidden warning slot.

**Životní cyklus a souběh:** Výpočet IOB přichází ze stavu, nikoli z této karty.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-c5f517e4197ab79f"></a>
### `_IobCard.new`

**ID:** `SYMBOL-c5f517e4197ab79f`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2978`.

```dart
const _IobCard({required this.iob, this.parametryNenactene = false})
```

**Účel:** Přijme aktivní inzulin a informaci o nenačtených parametrech.

**Vstupy:** Povinné iob U; default parametryNenactene=false.

**Výstup:** Konstantní _IobCard.

**Postup:** Uloží final pole.

**Účinky:** Bez I/O.

**Chyby a meze:** Nevaliduje nezápornost nebo konečnost iob.

**Volající a návaznosti:** _movableCard a _IobHiddenWarningSlotState.build.

**Životní cyklus a souběh:** Hidden slot explicitně nepředává parametryNenactene, proto platí false.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-a3d34690af861460"></a>
### `_IobCard._valueColor`

**ID:** `SYMBOL-a3d34690af861460`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2983`.

```dart
Color _valueColor(BuildContext context)
```

**Účel:** Určí zvýraznění hodnoty aktivního inzulinu.

**Vstupy:** iob v U.

**Výstup:** `context.gb.bad` při > 5, `context.gb.warn` při > 2, jinak `context.gb.text` (barvy tématu).

**Postup:** Seřazené dvě ostré hranice.

**Účinky:** Metoda bez vedlejších účinků; `context` slouží jen k výběru barev tématu.

**Chyby a meze:** Rovnost 2 je neutrální a rovnost 5 varovná; klinická vhodnost těchto UX prahů není tímto kódem prokázána.

**Volající a návaznosti:** _IobCard.build hodnota.

**Životní cyklus a souběh:** Vlastní prezentační heuristika, ne algoritmus IOB.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-d819702542231f26"></a>
### `_IobCard.build`

**ID:** `SYMBOL-d819702542231f26`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2990`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí IOB vysvětlení, hodnotu a tlačítko Korekce.

**Vstupy:** iob, parametryNenactene, context/l10n.

**Výstup:** AppCard s LayoutBuilder.

**Postup:** Formátuje iob na 1 desetinu U přes `mmolUi`: desetinná čárka podle jazyka aplikace (en tečka), hodnota ani zaokrouhlení se nemění; barvu vezme z `_valueColor(context)`. Vnitřní builder rozhodne geometrii; disclaimer a při nenačtených parametrech warning vykreslí `_iobRadek`.

**Účinky:** Vytvoří navigační KorekceTlacitko.

**Chyby a meze:** Karta neověřuje čerstvost CGM pro skutečný výpočet korekce.

**Volající a návaznosti:** Flutter build _IobCard.

**Životní cyklus a souběh:** Tlačítko zůstává ve viditelné kartě; při skrytí IOB je i pod + v hlavní navigaci.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-94fefc17e8aec7a3"></a>
### `_IobCard.build.@builder:1`

**ID:** `SYMBOL-94fefc17e8aec7a3`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3009`.

```dart
(context, constraints)
```

**Účel:** Přizpůsobí rozložení IOB karty dostupné šířce.

**Vstupy:** constraints.maxWidth logicalpx a zachycené texty/hodnota/tlačítko.

**Výstup:** Column: nahoře řádek z `_iobRadek` (s ikonou nebo bez ní, v nouzi tlačítko pod hodnotou), pod ním vpravo `PosledniBolusRadek(zarovnani: TextAlign.end)`.

**Postup:** Zavolá iobKartaRozlozeni a výsledek předá `_iobRadek`; tam je ikona jen při sIkonou a tlacitkoPod skládá pravý sloupec.

**Účinky:** Pouze layout.

**Chyby a meze:** Pravidlo nepoužívá vlastní měření textu ani dynamickou hranici podle font scale.

**Volající a návaznosti:** LayoutBuilder uvnitř _IobCard.

**Životní cyklus a souběh:** Rozhoduje podle vnitřní šířky po odsazení karty.

**Návaznost důkazů:** Starší dokumentační a případné výpočetní doklady zůstávají v interní evidenci s původními otisky. Současná karta má vlastní statickou kontrolu; starší výsledek se nevydává za nový běh.

<a id="symbol-6c0ee6d133e4a47e"></a>
### `_IobCard._iobRadek`

**ID:** `SYMBOL-6c0ee6d133e4a47e`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3030`.

```dart
Widget _iobRadek(BuildContext context, AppLocalizations l10n, IobKartaRozlozeni rozlozeni, Widget hodnota, Widget tlacitko)
```

**Účel:** Složí horní řádek karty aktivního inzulinu: volitelnou ikonu kapky, titulek s upozorněním, hodnotu a tlačítko Korekce.

**Vstupy:** context (barvy tématu context.gb), l10n (iobTitle, iobDisclaimer, iobParametryNenactene), rozlozeni z iobKartaRozlozeni podle šířky, hotové widgety hodnota a tlacitko; čte pole parametryNenactene.

**Výstup:** Row. Při sIkonou začíná dlaždicí 38×38 s ikonou water_drop_outlined. Následuje rozšířený sloupec s titulkem a upozorněním; při parametryNenactene ještě řádek s ikonou cloud_off a textem iobParametryNenactene (klíč `b7_iob_parametry_nenactene`). Vpravo je při tlacitkoPod sloupec hodnota nad tlačítkem, jinak hodnota a tlačítko vedle sebe.

**Postup:** Dvě větve podle rozlozeni: sIkonou přidá ikonu, tlacitkoPod přesune tlačítko pod hodnotu, bezIkony nechá řádek bez ikony. Třetí větev přidá varovný řádek, když parametryNenactene je true.

**Účinky:** Žádné; jen sestaví widgety. Hodnotu IOB, její formát ani barvu nepočítá, dostává je hotové z build.

**Chyby a meze:** Varování o nenačtených parametrech má barvu warn a není alarm. Metoda neověřuje čerstvost dat a výpočet IOB nemění.

**Volající a návaznosti:** [`_IobCard.build.@builder:1`](#symbol-94fefc17e8aec7a3) (LayoutBuilder v `_IobCard.build`).

**Životní cyklus a souběh:** Volá se synchronně při každém přestavění LayoutBuilderu; nemá vlastní stav.

**Návaznost důkazů:** Tělo 3030–3107 přečteno celé ve zdroji se SHA-256 `6093f7c69008942b324ecdce9bc322895622c7126471368a635a622ce243300a`. Současná karta má vlastní statickou kontrolu; nejde o nový běh.

<a id="symbol-0052405e9baf6eb7"></a>
### `IobKartaRozlozeni`

**ID:** `SYMBOL-0052405e9baf6eb7`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3111`.

```dart
enum IobKartaRozlozeni
```

**Účel:** Pojmenovává tři podporovaná rozložení IOB karty.

**Vstupy:** Bez runtime vstupů.

**Výstup:** Enum sIkonou, bezIkony, tlacitkoPod.

**Postup:** Definuje možné prezentační varianty.

**Účinky:** Žádné vedlejší účinky.

**Chyby a meze:** Není to uložené uživatelské nastavení.

**Volající a návaznosti:** iobKartaRozlozeni a LayoutBuilder IOB.

**Životní cyklus a souběh:** Hodnota se znovu odvodí z šířky při buildu.

<a id="symbol-66c671afd02416f3"></a>
### `iobKartaRozlozeni`

**ID:** `SYMBOL-66c671afd02416f3`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3124`.

```dart
IobKartaRozlozeni iobKartaRozlozeni(double sirka)
```

**Účel:** Vybere rozložení IOB podle vnitřní šířky.

**Vstupy:** double sirka logicalpx.

**Výstup:** IobKartaRozlozeni.

**Postup:** >=370 sIkonou,>=290 bezIkony, jinak tlacitkoPod.

**Účinky:** Čistá deterministická volba.

**Chyby a meze:** Záporná či NaN šířka nemá explicitní validaci a spadne do poslední větve.

**Volající a návaznosti:** IOB LayoutBuilder.

**Životní cyklus a souběh:** Hranice platí v aktuálním zdroji, nejde o nastavitelný klinický parametr.

<a id="symbol-0dc49bd4977e38a9"></a>
### `_IobHiddenWarningSlot`

**ID:** `SYMBOL-0dc49bd4977e38a9`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3134`.

```dart
class _IobHiddenWarningSlot extends StatefulWidget
```

**Účel:** Vrací skrytou IOB kartu při nedávné dávce pera bez velikosti.

**Vstupy:** iob U a lokální unknown-dose úložiště ve stavu.

**Výstup:** StatefulWidget varovného slotu.

**Postup:** State zjišťuje otevřené unknown dávky v kIobWarningWindow.

**Účinky:** Samotná třída nic neukládá.

**Chyby a meze:** Nezvětšuje IOB o odhadovanou dávku.

**Volající a návaznosti:** IOB větev movableCard v onlyWhenWarning režimu.

**Životní cyklus a souběh:** Zobrazení skryté karty je podmíněné dostupným upozorněním.

<a id="symbol-63fed2d39cd9b0e1"></a>
### `_IobHiddenWarningSlot.new`

**ID:** `SYMBOL-63fed2d39cd9b0e1`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3135`.

```dart
const _IobHiddenWarningSlot({required this.iob})
```

**Účel:** Přijme známý IOB pro případnou varovnou kartu.

**Vstupy:** Povinné double iob U.

**Výstup:** Konstantní _IobHiddenWarningSlot.

**Postup:** Uloží iob.

**Účinky:** Bez I/O.

**Chyby a meze:** Nevyhodnocuje warning v konstruktoru.

**Volající a návaznosti:** _movableCard.

**Životní cyklus a souběh:** Iob hodnotu může parent průběžně aktualizovat novou konfigurací.

<a id="symbol-3bf538d7f354c708"></a>
### `_IobHiddenWarningSlot.createState`

**ID:** `SYMBOL-3bf538d7f354c708`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3140`.

```dart
State<_IobHiddenWarningSlot> createState()
```

**Účel:** Vytvoří stav hledání unknown-dose varování.

**Vstupy:** Implicitní widget.

**Výstup:** _IobHiddenWarningSlotState.

**Postup:** Nový State s _warn=false.

**Účinky:** Konstrukce cache.

**Chyby a meze:** Nedokládá, že unknown dávka neexistuje před dokončením load.

**Volající a návaznosti:** Flutter createState.

**Životní cyklus a souběh:** Framework naváže společnou obnovu přes mixin.

<a id="symbol-83fff8334bfbf196"></a>
### `_IobHiddenWarningSlotState`

**ID:** `SYMBOL-83fff8334bfbf196`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3143`.

```dart
class _IobHiddenWarningSlotState extends State<_IobHiddenWarningSlot>
    with ObnovaPrehleduMixin<_IobHiddenWarningSlot>
```

**Účel:** Drží zjištění, zda skryté IOB potřebuje varovnou výjimku.

**Vstupy:** PenUnknownDoseStore a společný návratový signál.

**Výstup:** State s bool _warn.

**Postup:** Načte při vzniku/návratu, pak buď shrink nebo hiddennote+IOB+unknownwarning.

**Účinky:** Lokální čtení úložiště a UI cache.

**Chyby a meze:** Zachycená výjimka ponechá flag, ale výchozí PenUnknownDoseStore.all při storage/JSON chybě vrátí []; openWithin pak úspěšně vrátí prázdno a _warn se nastaví na false.

**Volající a návaznosti:** _IobHiddenWarningSlot.createState.

**Životní cyklus a souběh:** Žádný vlastní timer ani generation guard loaderu.

## Datová pole a konstanty

Pole nejsou nové spustitelné symboly. Typy, nullability a deklarované inicializátory pocházejí z jediného uloženého syntaktického inventáře. Konstruktorové defaulty a praktický význam doplňují jednotlivé kontrakty.

### `_OuraReadinessBadgeState._data`

**Typ:** `OuraLatest?`. Inicializace je popsána v kontraktu.

Poslední available=true odpověď OuraLatest.

Nullable cache; nové unavailable a chyby ji nemažou, dispose ukončí listenery.

### `_SickDayBannerState._data`

**Typ:** `SickDayResult?`. Inicializace je popsána v kontraktu.

Poslední detected=true nemocový výsledek.

Nullable cache; model s detected=false ji smaže, propagovaná chyba zachová, _dismissed je nezávislé. Chybějící/null detected se v SickDayResult.fromJson dosadí jako false, takže zmizení není důkaz výslovné negativní detekce serverem.

### `_SickDayBannerState._dismissed`

**Typ:** `bool`. **Deklarovaný inicializátor:** `false`.

Paměťové zavření nemocového banneru.

Defaultfalse; křížek nastavítrue a loader jej neresetuje, zaniká s State.

### `kPrimeDoseColor`

**Typ:** `Color`. **Deklarovaný inicializátor:** `DT.text3`.

Šedá prezentační barva prostřiku pera.

Const DT.text3; neznamená účast nebo vyloučení z IOB samo o sobě. Značka grafu ani řádek dávky ji od RUN8 B9 nepoužívají, berou `text3` z tématu.

### `kPrimeDoseRowOpacity`

**Typ:** `double`. **Deklarovaný inicializátor:** `0.6`.

Průhlednost řádku prostřiku.

Const double 0.6, bez jednotky, jen widget Opacity.

### `DashboardInsulinDoseRow.dose`

**Typ:** `InsulinDoseRow`. Inicializace je popsána v kontraktu.

Snapshot dávky vykreslený v jednom řádku.

Povinný final InsulinDoseRow; amount v U, prime rozlišuje text/barvu/opacity.

### `DashboardInsulinDoseRow.time`

**Typ:** `String?`. Inicializace je popsána v kontraktu.

Předformátovaný hlavní čas dávky.

Nullable final String, bez časových výpočtů v tomto widgetu.

### `DashboardInsulinDoseRow.time2`

**Typ:** `String?`. Inicializace je popsána v kontraktu.

Druhý časový text dávky, typicky relativní stáří.

Nullable final String; volající používá _relativeTime.

### `kMorningStrainMaxUnknown`

**Typ:** `int`. **Deklarovaný inicializátor:** `1`.

Nejvyšší povolený počet neznámých složek ranního skóre ve view.

Const int1; >1 skryje výsledek, vlastní heuristická brána a ne klinická validace.

### `MorningStrainBadgeView.data`

**Typ:** `MorningStrainResult`. Inicializace je popsána v kontraktu.

Již sestavený výsledek ranní zátěže.

Povinný final MorningStrainResult; obsahuje nullable score a seznam unknownComponents.

### `MorningStrainBadgeView.now`

**Typ:** `DateTime`. Inicializace je popsána v kontraktu.

Explicitní čas pro posouzení noci ranního výsledku.

Povinný final DateTime; wrapper dává DateTime.now, test může dodat syntetický čas.

### `_MorningStrainBadgeState._data`

**Typ:** `MorningStrainResult?`. Inicializace je popsána v kontraktu.

Poslední available=true ranní výsledek.

Nullable State cache; unavailable/chyba ji nezmění, display view samostatně vyhodnotí stáří.

### `_TirCard.tir`

**Typ:** `TirResult`. Inicializace je popsána v kontraktu.

Procenta TIR/TITR z výpočetní vrstvy.

Povinný final TirResult; UI nepočítá jmenovatel ani coverage, prázdno odvozuje z tří základních procent.

### `_TirCard.stats`

**Typ:** `QuickStats`. Inicializace je popsána v kontraktu.

Hotový průměr, min, max a počet CGM bodů.

Povinný final QuickStats; count>0 podmiňuje dlaždice, hodnoty v mmol/L.

### `_IobCard.iob`

**Typ:** `double`. Inicializace je popsána v kontraktu.

Aktivní inzulin již vypočtený v bloc, v U.

Povinný final double; formát 1 desetina a vlastní UX barevné prahy 2/5 U.

### `_IobCard.parametryNenactene`

**Typ:** `bool`. Inicializace je popsána v kontraktu.

Parametry IOB ještě nikdy načtené ze serveru.

Final bool defaultfalse; varovný text doprovodí výpočet náhradními parametry, nemění číslo v kartě.

### `_IobHiddenWarningSlot.iob`

**Typ:** `double`. Inicializace je popsána v kontraktu.

IOB v U pro případně odhalenou skrytou kartu.

Povinný final double; warning slot jej sám nepočítá.

### `_IobHiddenWarningSlotState._warn`

**Typ:** `bool`. **Deklarovaný inicializátor:** `false`.

Přítomnost nevyřešených dávek bez velikosti v IOB okně.

Default false. Mění jej každý úspěšný openWithin výsledek. Propagovaná výjimka flag zachová, ale default storage/JSON chyba ve store vrací [], a proto může flag vymazat.
