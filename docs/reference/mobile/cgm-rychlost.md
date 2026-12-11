# Reference historické rychlosti glykémie

[Reference](../README.md) · [Technický kontext](../../technika/cgm-rychlost-trendu.md) · [Vzorce a příklady](../../medicina/cgm-rychlost.md)

Čtyři původní definice: společný sklon, dva lokální průměry a alarmový obal.43nových případů vykonalo přesná těla v samostatném Dart VM; úplná servisní třída, Flutter a skutečné doručení zde ověřené nejsou.

## Modul `mobile/lib/core/services/background_cgm_service.dart`

<a id="symbol-2d86eb50d4595340"></a>
### `trendRateMmolPerMin`

**ID:** `SYMBOL-2d86eb50d4595340` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:293`

```dart
double? trendRateMmolPerMin(List<DateTime> times, List<double> values)
```

Vypočítá historickou rychlost glykémie podle hustoty dodané série.

**Vstupy, výsledek, účinky a meze:** Vstupy times/values jsou stejně dlouhá pole od nejnovějšího měření, hodnoty mmol/l a časy DateTime. Z nejvýše pěti kladných rozdílů v celých sekundách vezme horní prostřední hodnotu. Pod 30s vrací null; při mediánu≤90s má skupinu 3, jinak 1. Ze skupinových průměrů hodnot a epochových milisekund zkouší starší neprolínající se okna po jednom bodu; první odstup těžišť≥5min použije, pokud≤15min. Výstup (průměrnový−průměrstarý)/minuty je mmol/l/min, bez zaokrouhlení. Nedostatek bodů/odstupu nebo nesouhlas délek vrací null; nula je platná stagnace. Neřadí vstup, neověřuje absolutní stáří, příslušnost senzoru, finiteness ani fyziologické pásmo. Nic neukládá a pole nemění. Volá predikční část _bgSyncCGM a trendRateForAlarm; časové/zdrojové brány vlastní volající. Při pravidelných 60s potřebuje kvůli 5min těžištím osm bodů, nikoli pouze šest.

**Souvislosti:** [Role a volající](../../technika/cgm-rychlost-trendu.md), [přesné výpočtové karty](../../medicina/cgm-rychlost.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-cgm-trend-rychlost-20261023).

<a id="symbol-c4d25f6eb61d41cf"></a>
### `trendRateMmolPerMin.groupTimeMs`

**ID:** `SYMBOL-c4d25f6eb61d41cf` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:328`

```dart
double groupTimeMs(int from)
```

Vrátí průměrný čas jedné skupiny pro porovnání těžišť.

**Vstupy, výsledek, účinky a meze:** Lokální helper uzavírá times a velikost n. Vstup from je počáteční index; sečte n hodnot millisecondsSinceEpoch jako double a vydělí n. Volající vnější smyčka zajišťuje platný rozsah a n=1nebo3. Výsledek je průměr epochových ms, nikoli zaokrouhlený čas měření. Těžiště počítá z milisekund, takže jemnější mikrosekundy se neuplatní. Helper se vykonal uvnitř původního výpočtu; nemá samostatné veřejné API nebo I/O.

**Souvislosti:** [Role a volající](../../technika/cgm-rychlost-trendu.md), [přesné výpočtové karty](../../medicina/cgm-rychlost.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-cgm-trend-rychlost-20261023).

<a id="symbol-035a1422d8de4bd7"></a>
### `trendRateMmolPerMin.groupValue`

**ID:** `SYMBOL-035a1422d8de4bd7` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:336`

```dart
double groupValue(int from)
```

Vrátí aritmetický průměr glykémií jedné skupiny.

**Vstupy, výsledek, účinky a meze:** Lokální helper uzavírá values a n. Z from sečte n hodnot mmol/l a vrátí s/n. Vnější funkce hlídá délky a rozsahy, žádné odfiltrování chybějících/NaN/Infinity či vážení podle času se zde nekoná. Volá se pro novou a vybranou starší skupinu. Výsledek není nově změřená glykémie nebo budoucí odhad; jen mezivýsledek rychlosti.

**Souvislosti:** [Role a volající](../../technika/cgm-rychlost-trendu.md), [přesné výpočtové karty](../../medicina/cgm-rychlost.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-cgm-trend-rychlost-20261023).

<a id="symbol-ea995ef2b0fe03d7"></a>
### `trendRateForAlarm`

**ID:** `SYMBOL-ea995ef2b0fe03d7` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:443`

```dart
double? trendRateForAlarm(List<DateTime> times, List<double> values)
```

Použije společnou rychlost a při neznámém výsledku zkusí starší dvoubodovou pojistku.

**Vstupy, výsledek, účinky a meze:** Vstupy mají stejný zamýšlený tvar jako společná funkce. Jakýkoli nenull společný výsledek včetně 0neboNaN vrátí beze změny. Při null vyžaduje alespoň dva časy a dvě hodnoty, ale ne rovnost celých délek; rozdíl prvních časů převede přes inMinutes na celé minuty. Pouze0<dt<30 vrátí (values[0]−values[1])/dt.90sekundový interval se tedy dělí1, ne1,5. Žádné zaokrouhlení výstupu, uložení nebo notifikace. Volají alarmové série pozadí, společná arbitráž popředí a korekční upozornění DashboardBloc. Samotná dostupnost rychlosti nezaručuje stejnou množinu průchodů alarmovým prahem; nahradí-li ji platné vyhlazení, nejde o starý dvoubodový výsledek.

**Souvislosti:** [Role a volající](../../technika/cgm-rychlost-trendu.md), [přesné výpočtové karty](../../medicina/cgm-rychlost.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-cgm-trend-rychlost-20261023).

