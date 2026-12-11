# Reference čísel a vykreslovacích helperů Přehledu

Vlastník oblasti: odpovědný modul mobilu nebo backendu. Stav: původní těla a individuální významy úplně přezkoumány a nezávisle zkontrolovány 24.10.2026;bez nového aplikačního,SQL nebo klinického důkazu.

[Veřejná pravidla Přehledu](../../medicina/zobrazeni-prehledu.md) · [Úplný řadič Přehledu](../../technika/dashboard-bloc.md)

Obsahuje vybrané čisté výpočty, renderery a jejich skutečné vnořené deklarace; nejde o plné pokrytí dashboard_page.dart, Garmin karty nebo celé Mock služby. Bodové statistiky, aktuální vybraný CGM, graf a providerové skóre mají rozdílné vstupy a časy.

**Rozsah:** 21 jednotlivých původních definic. **Ověření:** pouze úplné čtení uvedených těl a statických návazností,0 nových aplikačních/SQL/device/klinických případů. Staré kontroly se zde nepřehrály ani nezapočítaly.

<a id="symbol-0a3abc3cdac10b61"></a>
### `MockCgmService.calculateTir`

**ID:** `SYMBOL-0a3abc3cdac10b61` · **Druh:** method · **Zdroj:** `mobile/lib/core/services/mock_cgm_service.dart:187–220`

**Původní inventární signatura:**
```dart
/// Calculate Time In Range for a set of readings.
  /// Default target range: 3.9–10.0 mmol/L (configurable).
  /// 4.1: navíc počítá TITR ze stejných čtení (viz [titrLow]/[titrHigh]).
  static TirResult calculateTir(
    List<GlucoseReading> readings, {
    double low = 3.9,
    double high = 10.0,
  })
```

**Účel:** Počítá bodové podíly pásem a těsného pásma používané mobilním Přehledem.

**Vstupy:** List GlucoseReading s value mmol/l; low default 3,9/high default 10,0 mmol/l; TITR konstanty 3,9–7,8.

**Výstup:** TirResult inRange/belowRange/aboveRange/tightRange v%;prázdný vstup dává všechny 0.

**Postup:** Každý bod má stejnou váhu: value<low pod,value>high nad,jinak uvnitř. Tight je samostatné 3,9<=value<=7,8. Každý počet dělí readings.length a násobí 100; bez zaokrouhlení.

**Vedlejší účinky:** Pouze nový výsledkový objekt; neprovádí časové váhy ani DB.

**Chyby a meze:** Sama nefiltruje zdroj,čas,kalibraci aniNaN. NaN propadne oběma ostrými porovnáními do inRange,ale ne do tight. Pořadí low/high nekontroluje; interpretace vyžaduje platné uspořádané meze. Nuly při count0 nejsou nulovým rizikem.

**Volající:** DashboardBloc._onDbReadingsUpdated nad jeho windowReadings; jméno třídyMock samo neznamená,že tento čistý helper není používán v aktuálním UI.

**Čas a souběh:** Synchronní; čerstvost a klouzání okna závisí na calleru. SettingsUpdated a tick samy tento výpočet nezaručují.

**Výpočtové kontexty:** `CALC-DASH-TIR`. Jde o odkaz na existující identitu,ne nový klinický důkaz.

<a id="symbol-a78f07b8040c7e5a"></a>
### `MockCgmService.calculateStats`

**ID:** `SYMBOL-a78f07b8040c7e5a` · **Druh:** method · **Zdroj:** `mobile/lib/core/services/mock_cgm_service.dart:222–241`

**Původní inventární signatura:**
```dart
/// Calculate quick stats for a set of readings.
  static QuickStats calculateStats(List<GlucoseReading> readings)
```

**Účel:** Sestaví bodový průměr,minimum,maximum a počet pro mobilní souhrn.

**Vstupy:** List GlucoseReading,value vmmol/l.

**Výstup:** QuickStats:average zaokrouhlený na1desetinu,min/max beze změny,count;prázdný seznam0/0/0/0.

**Postup:** Projde každý bod,sum+=value,minimum/maximum přes ostré porovnání;average double.parse((sum/N).toStringAsFixed(1)).

**Vedlejší účinky:** Pouze nový výsledkový objekt, bez úprav měření.

**Chyby a meze:** Nemá finite filtr,časové váhy ani zdrojový výběr. Count je počet vstupních bodů,nikoli dní/minut nebo potvrzení kvality. Prázdné minimum 0 není naměřená hodnota.

**Volající:** DashboardBloc._onDbReadingsUpdated společně s bodovým TIR.

**Čas a souběh:** Synchronní; neomezuje časové okno uvnitř helperu a neodstraňuje časové duplicity.

**Výpočtové kontexty:** `CALC-DASH-TIR`. Jde o odkaz na existující identitu,ne nový klinický důkaz.

<a id="symbol-73187e23f6db05d5"></a>
### `MockCgmService.calculateTrend`

**ID:** `SYMBOL-73187e23f6db05d5` · **Druh:** method · **Zdroj:** `mobile/lib/core/services/mock_cgm_service.dart:123–138`

**Původní inventární signatura:**
```dart
/// Calculate trend from a list of readings.
  /// Uses last 3 readings and their rate of change (mmol/L/min).
  static GlucoseTrend calculateTrend(List<GlucoseReading> readings)
```

**Účel:** Klasifikuje šipku z posledních tří bodů v dodaném pořadí.

**Vstupy:** List GlucoseReading,value mmol/l a timestamp;poslední tři body.

**Výstup:** GlucoseTrend unknown/risingFast/rising/fallingFast/falling/stable.

**Postup:** Méně než 3→unknown. dt=(poslední−první čas z trojice).inSeconds;dt0→unknown. Rate=(G3−G1)/(dt/60). >0,17 risingFast;>0,06 rising;<−0,17 fallingFast;<−0,06 falling;jinak stable.

**Vedlejší účinky:** Pouze enum, žádná notifikace nebo změna dat.

**Chyby a meze:** Neřadí body,neověří stejný senzor,maxmezeru,kladný dt nebo konečnost. Přesná rovnost±0,17 patří běžnému směru a±0,06 stable;NaN porovnání může skončit stable. Není centroidní rychlost pro alarmy.

**Volající:** DashboardBloc hlavní řada i per-family větev;mock_cgm_driver,sensor_dexcom_page a currentTrend getter.

**Čas a souběh:** Rozdíl času v celých sekundách;subsekundová vzdálenost může dát 0. Čerstvost současné hodnoty je samostatná zobrazovací podmínka.

**Výpočtové kontexty:** `CALC-DASH-TREND`. Jde o odkaz na existující identitu,ne nový klinický důkaz.

<a id="symbol-2e7c5be65ef9a95c"></a>
### `_CgmZoneChart.build`

**ID:** `SYMBOL-2e7c5be65ef9a95c`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1861`.

Převede měření na pevné časové okno grafu.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-cgm-a-graf.md#symbol-2e7c5be65ef9a95c).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
<a id="symbol-4ec9211e8220a660"></a>
### `_CgmZoneChart._movingAverage3`

**ID:** `SYMBOL-4ec9211e8220a660`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2056`.

Vizuálně vyhladí sérii CGM bodů čtyřmi váženými průchody.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-cgm-a-graf.md#symbol-4ec9211e8220a660).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
<a id="symbol-0fb7dd205db6e9a8"></a>
### `_CgmZoneChart._smoothPass`

**ID:** `SYMBOL-0fb7dd205db6e9a8`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2070`.

Provede jeden vážený průchod vyhlazení.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-cgm-a-graf.md#symbol-0fb7dd205db6e9a8).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
<a id="symbol-8efcae072adfe5f6"></a>
### `_CgmZoneChart._buildColoredSegments`

**ID:** `SYMBOL-8efcae072adfe5f6`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2093`.

Rozdělí křivku na barevně stejné úseky.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-cgm-a-graf.md#symbol-8efcae072adfe5f6).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
<a id="symbol-6fafb35cfd4ec788"></a>
### `_OuraReadinessBadgeState.build`

**ID:** `SYMBOL-6fafb35cfd4ec788`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2282`.

Zobrazí readiness, teplotu a datum Oury.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-oura-a-iob.md#symbol-6fafb35cfd4ec788).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
<a id="symbol-0c45ae9b4eb700bd"></a>
### `GarminCiqDashboardCard._valueColor`

**ID:** `SYMBOL-0c45ae9b4eb700bd` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/dashboard/garmin_slots_card.dart:335–352`

**Signatura na HEAD:**
```dart
static Color _valueColor(BuildContext context, String key, num v)
```

**Účel:** Vybere prezentační barvu jedné metriky Garminu podle klíče.

**Vstupy:** BuildContext (výchozí barva z tématu), String key, num v;skóre Body Battery/stres nebo tep beze změny jednotek.

**Výstup:** Color; pro jiný klíč `context.gb.text` z tématu (vydané APK 1.44.0+58 `_cream`).

**Postup:** HeartRate vždy `SemanticColors.heartRate` (vydané APK 1.44.0+58 `_red`, táž hodnota `0xFFE24B4A`). BodyBattery >=75 `garminCalm` (zelená), >=50 `garminLow` (žlutá), >=25 `garminMedium` (oranžová), jinak `_red`. Stress <=25 zelená, <=50 žlutá, <=75 oranžová, jinak `_red`. Barvy `SemanticColors` mají stejné hodnoty jako dřívější konstanty.

**Vedlejší účinky:** Žádné IO;jen barevný token.

**Chyby a meze:** HeartRate červená sama neznamená tachykardii. Nemá finite/rozsah/čerstvost kontrolu;NaN projde číselné porovnání do_red u těchto skóre. Chybění a časové poznámky řeší caller.

**Volající:** Lokální slot v GarminCiqDashboardCard.build:missing/vnull šedá,jinak tento helper;samotná hodnota se nemění.

**Čas a souběh:** Synchronní a bez hodin;barva známé hodnoty sama není dokladem čerstvosti ani klinické bezpečnosti.

**Výpočtové kontexty:** `CALC-DASH-COLOR`. Jde o odkaz na existující identitu,ne nový klinický důkaz.

<a id="symbol-8a29a6a7aed69056"></a>
### `MorningStrainBadgeView.build`

**ID:** `SYMBOL-8a29a6a7aed69056`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2682`.

Vykreslí dostupné ranní skóre a jeho omezení.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-oura-a-iob.md#symbol-8a29a6a7aed69056).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
<a id="symbol-d8b84fd29c1b2baf"></a>
### `_CgmZoneChart.build.@sort:1`

**ID:** `SYMBOL-d8b84fd29c1b2baf`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1876`.

Seřadí CGM body od starších k novějším po ose X.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-cgm-a-graf.md#symbol-d8b84fd29c1b2baf).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
<a id="symbol-12590cab7a08e3dd"></a>
### `_CgmZoneChart.build.@map:1`

**ID:** `SYMBOL-12590cab7a08e3dd`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1900`.

Vybere hodnoty Y pro rozsah svislé osy.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-cgm-a-graf.md#symbol-12590cab7a08e3dd).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
<a id="symbol-f27b290be7484fea"></a>
### `_CgmZoneChart.build.@reduce:1`

**ID:** `SYMBOL-f27b290be7484fea`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1901`.

Najde minimum zobrazovaných hodnot.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-cgm-a-graf.md#symbol-f27b290be7484fea).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
<a id="symbol-99a0b75b8a9e9b17"></a>
### `_CgmZoneChart.build.@reduce:2`

**ID:** `SYMBOL-99a0b75b8a9e9b17`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1902`.

Najde maximum zobrazovaných hodnot.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-cgm-a-graf.md#symbol-99a0b75b8a9e9b17).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
<a id="symbol-d8524ed1eb609c47"></a>
### `_CgmZoneChart.build.@getDrawingVerticalLine:1`

**ID:** `SYMBOL-d8524ed1eb609c47`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1936`.

Vytvoří styl svislé pomocné mřížky.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-cgm-a-graf.md#symbol-d8524ed1eb609c47).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
<a id="symbol-92440f4fd3632a57"></a>
### `_CgmZoneChart.build.@getDrawingHorizontalLine:1`

**ID:** `SYMBOL-92440f4fd3632a57`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1943`.

Odliší vodorovný práh od běžné mřížky.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-cgm-a-graf.md#symbol-92440f4fd3632a57).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
<a id="symbol-0561763c07411714"></a>
### `_CgmZoneChart.build.@getTitlesWidget:1`

**ID:** `SYMBOL-0561763c07411714`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1971`.

Vykreslí jen celé vnitřní hodnoty svislé osy.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-cgm-a-graf.md#symbol-0561763c07411714).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
<a id="symbol-db356755347532d7"></a>
### `_CgmZoneChart.build.@getTitlesWidget:2`

**ID:** `SYMBOL-db356755347532d7`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1993`.

Popíše časové ticky grafu skutečnou hodinou a minutou.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-cgm-a-graf.md#symbol-db356755347532d7).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
<a id="symbol-7a265971fc92ff29"></a>
### `_CgmZoneChart._buildColoredSegments.zoneColor`

**ID:** `SYMBOL-7a265971fc92ff29`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2104`.

Přiřadí grafickému bodu zónovou barvu.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-cgm-a-graf.md#symbol-7a265971fc92ff29).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
<a id="symbol-508121ff8e67b4c3"></a>
### `_CgmZoneChart._buildColoredSegments.flushSegment`

**ID:** `SYMBOL-508121ff8e67b4c3`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2114`.

Uloží rozpracovaný barevný segment do dat grafu.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-cgm-a-graf.md#symbol-508121ff8e67b4c3).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
<a id="symbol-e74551500c8a3802"></a>
### `MorningStrainBadgeView.build.@map:1`

**ID:** `SYMBOL-e74551500c8a3802`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:2790`.

Přeloží každý chybějící klíč ranního skóre.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-oura-a-iob.md#symbol-e74551500c8a3802).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
