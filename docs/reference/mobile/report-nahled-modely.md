# Reference datových modelů náhledu

[Reference](../README.md) · [Modulový výklad](../../technika/report-nahled-modely.md) · [Uživatelský postup](../../uzivatel/report-a-sdileni.md)

Úplný významový přezkum uvedených souborů proti snímku 20. října 2026. Nové společné dokumentační ověření návazností má 50 izolovaných kontrol vybraných původních těl; neprovádělo telefonní průchod, skutečné přihlášení ani práci s trezorem. Vysvětlení níže rozlišuje vykonané metody od staticky čtených widgetů.

## Modul `mobile/lib/data/models/report_data.dart`

<a id="symbol-b80a0f80a60c9397"></a>
### `ReportData`

**ID:** `SYMBOL-b80a0f80a60c9397` · **Umístění:** `mobile/lib/data/models/report_data.dart:4`

```dart
class ReportData
```

Představuje klientský model serverového náhledu reportu.

**Vstupy, výsledek, účinky a meze:** Nese období v dnech, řetězcové hranice a čas sestavení, jméno pacienta a vnořené CGM, inzulinové a kvalitativní souhrny. Model nevypočítává metriky a nedrží účetní identitu nebo verzi požadavku. ExportPage z něj čte vybrané hodnoty.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nahled-modely.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-21e2633bf53f5e0b"></a>
### `ReportData.new`

**ID:** `SYMBOL-21e2633bf53f5e0b` · **Umístění:** `mobile/lib/data/models/report_data.dart:14`

```dart
const ReportData({
    required this.periodDays, required this.periodFrom,
    required this.periodTo, required this.generatedAt,
    required this.cgm, required this.insulin, required this.quality,
    this.patientName = 'Pacient',
  })
```

Uloží připravený souhrn náhledu.

**Vstupy, výsledek, účinky a meze:** Required periodDays, periodFrom, periodTo, generatedAt, cgm, insulin, quality; patientName default Pacient. Const konstruktor nepřepočítává interval ani nekontroluje soulad podmodelů.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nahled-modely.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-16b5a19cabc5340b"></a>
### `ReportData.fromJson`

**ID:** `SYMBOL-16b5a19cabc5340b` · **Umístění:** `mobile/lib/data/models/report_data.dart:21`

```dart
factory ReportData.fromJson(Map<String, dynamic> j)
```

Převede typovanou mapu report-data na klientský souhrn.

**Vstupy, výsledek, účinky a meze:** PeriodDays vyžaduje int, časová pole String, patientName je nullable String s fallbackem Pacient. CGM/insulin/quality vyžadují Map<String,dynamic> a delegují na vlastní factory. Chybějící povinné pole, chybný typ nebo null metrika mohou vyhodit TypeError. Datum zůstává nevalidovaný text, neznámé další klíče se ignorují.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nahled-modely.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-55f854fb20d63c27"></a>
### `ReportCGMData`

**ID:** `SYMBOL-55f854fb20d63c27` · **Umístění:** `mobile/lib/data/models/report_data.dart:33`

```dart
class ReportCGMData
```

Nese již vypočtené CGM metriky a denní souhrny.

**Vstupy, výsledek, účinky a meze:** Průměr a SD v mmol/L; CV, GMI v procentech, TIR/TBR/TAR a aktivita senzoru v procentech; druhý GMI v mmol/mol; totalReadings je počet a dailyTir seznam map. Neodvozuje hranice pásem nebo statistiku ze surových hodnot. Jediná místní interpretace je getter CV.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nahled-modely.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-5f315ec613e57be1"></a>
### `ReportCGMData.new`

**ID:** `SYMBOL-5f315ec613e57be1` · **Umístění:** `mobile/lib/data/models/report_data.dart:40`

```dart
const ReportCGMData({
    required this.avgGlucose, required this.sdGlucose, required this.cvPercent,
    required this.gmiPercent, required this.gmiMmolmol, required this.tirPercent,
    required this.tbr1Percent, required this.tbr2Percent, required this.tar1Percent,
    required this.tar2Percent, required this.totalReadings,
    required this.sensorActivePercent, required this.dailyTir,
  })
```

Přijme kompletní CGM souhrn.

**Vstupy, výsledek, účinky a meze:** Všechny uvedené metriky, počty i dailyTir jsou required. Neomezuje procenta na 0–100, nekontroluje konečnost čísel, počet měření ani součet pásem. Uchová referenci na list.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nahled-modely.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-d90c6ead6de0d327"></a>
### `ReportCGMData.fromJson`

**ID:** `SYMBOL-d90c6ead6de0d327` · **Umístění:** `mobile/lib/data/models/report_data.dart:48`

```dart
factory ReportCGMData.fromJson(Map<String, dynamic> j)
```

Převede numerické CGM položky a denní list.

**Vstupy, výsledek, účinky a meze:** Avg/sd/cv/gmi/gmi_mmolmol/tir/tbr1/tbr2/tar1/tar2/sensor_active vyžadují num a převedou se toDouble. TotalReadings vyžaduje int. DailyTir je List.cast<Map<String,dynamic>>, tedy sdílený pohled s kontrolou prvků při použití, nikoli hluboká kopie nebo úplná validace v okamžiku factory. Null či řetězec v povinné metrice vyhodí chybu.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nahled-modely.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-9a326e0146293008"></a>
### `ReportCGMData.cvInterpretation`

**ID:** `SYMBOL-9a326e0146293008` · **Umístění:** `mobile/lib/data/models/report_data.dart:64`

```dart
String get cvInterpretation
```

Přiřadí CV jeden ze tří pevných popisků aplikace.

**Vstupy, výsledek, účinky a meze:** CV <= 36 → Stabilni, jinak <=45 → Mirna variabilita, ostatní → Vysoka variabilita. Hodnoty jsou procenta; 36 a 45 jsou v této implementaci zahrnuté do nižší kategorie. Text je česky bez diakritiky a nelokalizuje se. Getter nevaliduje číslo nebo kvalitu dat, není klinickým posouzením; v prohlédnuté ExportPage se tento getter nepoužívá.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nahled-modely.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-f2c52e9eb2792a0e"></a>
### `ReportInsulinData`

**ID:** `SYMBOL-f2c52e9eb2792a0e` · **Umístění:** `mobile/lib/data/models/report_data.dart:68`

```dart
class ReportInsulinData
```

Uchovává serverové souhrny inzulinu a vztahu k jídlům.

**Vstupy, výsledek, účinky a meze:** AvgTdd, avgRapidDaily a avgSlowDaily jsou průměrné denní dávky v U/den, totalRapid/SlowDoses jsou počty dávek. DailyTdd a isfEstimates zůstávají mapami bez místního schématu. AvgBolusTiming je nullable čas v minutách, mealsWith/Without počty jídel. Model nepočítá IOB ani nenavrhuje podání.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nahled-modely.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-1451f1d8ed6093a1"></a>
### `ReportInsulinData.new`

**ID:** `SYMBOL-1451f1d8ed6093a1` · **Umístění:** `mobile/lib/data/models/report_data.dart:76`

```dart
const ReportInsulinData({
    required this.avgTdd, required this.avgRapidDaily, required this.avgSlowDaily,
    required this.totalRapidDoses, required this.totalSlowDoses,
    required this.dailyTdd, this.avgBolusTiming,
    required this.mealsWith, required this.mealsWithout, required this.isfEstimates,
  })
```

Vytvoří inzulinový souhrn z dodaných hodnot.

**Vstupy, výsledek, účinky a meze:** Required průměry, počty, denní listy a odhady; avgBolusTiming je volitelný nullable. Neověřuje součet rapid+slow, nezáporné dávky, párování jídel ani jednotky uvnitř map.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nahled-modely.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-2a38cb615668f4be"></a>
### `ReportInsulinData.fromJson`

**ID:** `SYMBOL-2a38cb615668f4be` · **Umístění:** `mobile/lib/data/models/report_data.dart:83`

```dart
factory ReportInsulinData.fromJson(Map<String, dynamic> j)
```

Načte inzulinové hodnoty a nullable časování.

**Vstupy, výsledek, účinky a meze:** Tři průměry num→double, počty dávek a jídel as int. AvgBolusTimingMin null/chybějící zůstane null, jinak num→double. DailyTdd/isfEstimates List.cast<Map<String,dynamic>> vytváří sdílené pohledy; jednotlivé položky nejsou zde strukturovaně ověřeny. Chybné typy povinných hodnot propagují.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nahled-modely.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-907246a3b1495235"></a>
### `ReportDataQuality`

**ID:** `SYMBOL-907246a3b1495235` · **Umístění:** `mobile/lib/data/models/report_data.dart:98`

```dart
class ReportDataQuality
```

Uchovává serverové ukazatele kvality a dostupnosti vstupů.

**Vstupy, výsledek, účinky a meze:** PeriodDays/validDays jsou počty dnů, completeness/cgmCoverage procenta, pět bool označuje dostupnost inzulinu, pomalého inzulinu, jídel, IOB a Garminu. Warnings jsou texty, dataFrom/To řetězcové hranice. Kvalitu sama nepočítá a bool neprokazuje úplnost všech záznamů.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nahled-modely.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-dd0ea586b0a73278"></a>
### `ReportDataQuality.new`

**ID:** `SYMBOL-dd0ea586b0a73278` · **Umístění:** `mobile/lib/data/models/report_data.dart:105`

```dart
const ReportDataQuality({
    required this.periodDays, required this.validDays,
    required this.completenessPct, required this.cgmCoveragePct,
    required this.hasInsulinData, required this.hasSlowInsulin,
    required this.hasMealData, required this.hasIobData, required this.hasGarminData,
    required this.warnings, required this.dataFrom, required this.dataTo,
  })
```

Přijme úplnou sadu údajů o kvalitě náhledu.

**Vstupy, výsledek, účinky a meze:** Všechna pole jsou required. Nehlídá validDays<=periodDays, rozsah procent nebo soulad příznaků se seznamem varování. Dodaný warnings list nekopíruje.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nahled-modely.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

<a id="symbol-c5f49ab328e76ab2"></a>
### `ReportDataQuality.fromJson`

**ID:** `SYMBOL-c5f49ab328e76ab2` · **Umístění:** `mobile/lib/data/models/report_data.dart:113`

```dart
factory ReportDataQuality.fromJson(Map<String, dynamic> j)
```

Převede kvalitu z JSON podle požadovaných typů.

**Vstupy, výsledek, účinky a meze:** Dny as int, dvě procenta num→double, dostupnosti as bool, hranice as String. Warnings je List.cast\<String> se sdíleným úložištěm a pozdější kontrolou prvků. Neobsahuje fallback pro chybějící povinné flagy; chyba vstupu může způsobit chybu náhledu, i když se konkrétní flag přímo na ExportPage nevypisuje.

**Souvislosti:** [Podrobný tok a hranice ověření](../../technika/report-nahled-modely.md), [celá obrazovka exportu](../../technika/export-obrazovka.md), [postup pro uživatele](../../uzivatel/report-a-sdileni.md).

