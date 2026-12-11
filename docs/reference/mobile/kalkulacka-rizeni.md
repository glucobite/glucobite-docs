# Reference řízení mobilní kalkulačky

[Reference](../README.md) · [Celý průchod](../../technika/kalkulacka-rizeni.md) · [Datový kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md)

55 karet celého modulu.118 izolovaných kontrol s pevnými hodinami a výslovnými RAM náhradami okolí. IOB/volba priority jsou v tomto běhu náhrady, jejich algoritmy mají jiné ověření; žádný skutečný účet, dávka ani telefon.

## Modul `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart`

<a id="symbol-88a22ec35a3516ff"></a>
### `BolusCalcState`

**ID:** `SYMBOL-88a22ec35a3516ff` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:26`

```dart
class BolusCalcState
```

Společný uzavřený typ stavů mobilní kalkulačky.

**Vstupy, výsledek, účinky a meze:** Rozlišuje počátek, načítání, výsledek, konflikt, nedostatek podkladů, staré měření, nesladěné dávky, sacharidy a chybu. Stav sám nevykonává HTTP nebo zápis.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-ed4e0ede7842bf63"></a>
### `BolusCalcState.new`

**ID:** `SYMBOL-ed4e0ede7842bf63` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:28`

```dart
const BolusCalcState()
```

Základ konstantních stavů.

**Vstupy, výsledek, účinky a meze:** Bez parametrů a vedlejších účinků; přímé použití omezuje sealed hierarchie.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-30e0ad577bd7cff4"></a>
### `BolusCalcInitial`

**ID:** `SYMBOL-30e0ad577bd7cff4` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:31`

```dart
class BolusCalcInitial
```

Označuje kalkulačku před prvním načtením.

**Vstupy, výsledek, účinky a meze:** Nenese vstupy ani terapeutické číslo. Karta jej vykresluje stejně jako načítání.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-a3a641eabbf45a51"></a>
### `BolusCalcInitial.new`

**ID:** `SYMBOL-a3a641eabbf45a51` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:32`

```dart
const BolusCalcInitial()
```

Vytvoří počáteční stav bez dat.

**Vstupy, výsledek, účinky a meze:** Konstantní konstruktor bez akce; Cubit jej nastaví při vytvoření.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-4964583c662da596"></a>
### `BolusCalcLoading`

**ID:** `SYMBOL-4964583c662da596` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:35`

```dart
class BolusCalcLoading
```

Označuje probíhající získávání podkladů a návrhu.

**Vstupy, výsledek, účinky a meze:** Stav bez čísla; zahrnuje také čekání na pomocné informativní služby. Samotný stav nezabraňuje druhému volání load.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-6399faaaed73bf1e"></a>
### `BolusCalcLoading.new`

**ID:** `SYMBOL-6399faaaed73bf1e` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:36`

```dart
const BolusCalcLoading()
```

Vytvoří stav čekání.

**Vstupy, výsledek, účinky a meze:** Bez vstupů, návrhu či rušícího tokenu. Řízení souběhu tím nevzniká.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-b07f27014e55b396"></a>
### `BolusCalcReady`

**ID:** `SYMBOL-b07f27014e55b396` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:39`

```dart
class BolusCalcReady
```

Nese zobrazený návrh a snímek vstupů pro pozdější potvrzení.

**Vstupy, výsledek, účinky a meze:** Povinné suggestion, glykémie mmol/l, IOB U, trend, čas měření, otisk dávek a editedDose U. Doplňuje nemoc/recovery/léčbu hypo, původ glukometru, probíhající potvrzení, odkrytí stropu a případnou korekční odpověď. Přesné defaulty a revalidaci uvádí průchod.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-cc41f6aac33f85ac"></a>
### `BolusCalcReady.new`

**ID:** `SYMBOL-cc41f6aac33f85ac` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:99`

```dart
const BolusCalcReady({
    required this.suggestion,
    required this.currentCgm,
    required this.currentIob,
    required this.currentTrend,
    required this.cgmTimestamp,
    required this.doseFingerprint,
    required this.editedDose,
    this.sickDayDetected = false,
    this.sickDayNadpis,
    this.sickDayText,
    this.recoveryLow = false,
    this.recoveryBannerDismissed = false,
    this.recentRescueMinutesAgo,
    this.zGlukometru = false,
    this.potvrzuji = false,
    this.stropOdkryt = false,
    this.stropOdkrytZapsan = false,
    this.korekce,
  })
```

Sestaví připravený výsledek včetně kontrolního snímku.

**Vstupy, výsledek, účinky a meze:** Všechny flagy default false; informativní texty, minuty a korekce nullable. Neukládá do DB ani neověřuje platnost dodaného návrhu; řídicí metoda musí zvolit odpovídající větev.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-2ed153f31db149b0"></a>
### `BolusCalcReady.copyWith`

**ID:** `SYMBOL-2ed153f31db149b0` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:120`

```dart
BolusCalcReady copyWith({
    double? editedDose,
    bool? recoveryBannerDismissed,
    bool? potvrzuji,
    bool? stropOdkryt,
    bool? stropOdkrytZapsan,
  })
```

Změní omezený výsek zobrazení bez změny podkladů.

**Vstupy, výsledek, účinky a meze:** Přijímá nullable editedDose, recoveryBannerDismissed, potvrzuji, stropOdkryt a stropOdkrytZapsan; null vždy zachovává původní hodnotu. Ostatní data včetně suggestion a otisku kopíruje stejnými odkazy. Neumožňuje aktualizovat glykémii nebo návrh.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-d7e3249a2cb6a3ca"></a>
### `BolusCalcGlukometrKonflikt`

**ID:** `SYMBOL-d7e3249a2cb6a3ca` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:150`

```dart
class BolusCalcGlukometrKonflikt
```

Požaduje volbu mezi čerstvým senzorem a ručním měřením.

**Vstupy, výsledek, účinky a meze:** Nese obě glykémie mmol/l, oba časy a IOB U. Bez volby se návrh nevyžádá; seznam dávek či navržené číslo tento stav nemá.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-eda65fd825539b3b"></a>
### `BolusCalcGlukometrKonflikt.new`

**ID:** `SYMBOL-eda65fd825539b3b` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:161`

```dart
const BolusCalcGlukometrKonflikt({
    required this.cgmHodnota,
    required this.cgmCas,
    required this.glukometrHodnota,
    required this.glukometrCas,
    required this.currentIob,
  })
```

Uloží obě konfliktní měření pro obrazovku.

**Vstupy, výsledek, účinky a meze:** Všech pět argumentů povinných. Konstruktor sám netestuje čerstvost nebo rozdíl.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-436510aad979258e"></a>
### `BolusGlykemieZdroj`

**ID:** `SYMBOL-436510aad979258e` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:185`

```dart
enum BolusGlykemieZdroj
```

Pojmenuje dvě možné uživatelské volby při konfliktu.

**Vstupy, výsledek, účinky a meze:** cgm a glukometr; při volbě se návrh znovu načítá. Enum sám nic nepřepíná.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-e04e35c053a5ae4f"></a>
### `BolusGlykemieVerdikt`

**ID:** `SYMBOL-e04e35c053a5ae4f` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:188`

```dart
enum BolusGlykemieVerdikt
```

Výstup čistého výběru glykemického vstupu.

**Vstupy, výsledek, účinky a meze:** cgm/glukometr/konflikt/zadna rozlišuje použitelné měření, nutnost volby a nepřítomnost čerstvého údaje.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-b76705c6e9163aa3"></a>
### `BolusGlykemieRozhodnuti`

**ID:** `SYMBOL-b76705c6e9163aa3` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:203`

```dart
class BolusGlykemieRozhodnuti
```

Oddělí pravidlo výběru glykémie od databáze.

**Vstupy, výsledek, účinky a meze:** Čisté metody přijímají hodnoty, čas měření a explicitní nynější čas. Nevolají server ani nepočítají inzulin.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-3aa213e8554b68ff"></a>
### `BolusGlykemieRozhodnuti.jeCerstva`

**ID:** `SYMBOL-3aa213e8554b68ff` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:211`

```dart
static bool jeCerstva(DateTime? cas, DateTime ted)
```

Posoudí čas měření v celých minutách.

**Vstupy, výsledek, účinky a meze:** Null čas=false. Rozdíl ted-cas převede inMinutes a přijme 0..15 včetně. Proto projde 15min59s staré měření i měření necelou minutu v budoucnosti; přesných 16min a budoucí 1min ne. Hodnotu glykémie neověřuje.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-51b255320293a840"></a>
### `BolusGlykemieRozhodnuti.rozhodni`

**ID:** `SYMBOL-51b255320293a840` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:218`

```dart
static BolusGlykemieVerdikt rozhodni({
    required double? cgmHodnota,
    required DateTime? cgmCas,
    required double? rucniHodnota,
    required DateTime? rucniCas,
    required DateTime ted,
  })
```

Zvolí dostupný vstup nebo požaduje řešení rozdílu.

**Vstupy, výsledek, účinky a meze:** Jsou-li obě hodnoty nenull a čerstvé, konflikt nastane při abs rozdílu>=2−1e−9 mmol/l nebo ruční hodnotě<3,9. Jinak přednost CGM. Jen jedna čerstvá známá hodnota vyhraje, žádná vede zadna. Nevaliduje konečnost či fyziologické rozmezí; tolerance řeší binární reprezentaci rozdílu 2.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-ddcae33b643ce93c"></a>
### `BolusCalcNoData`

**ID:** `SYMBOL-ddcae33b643ce93c` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:245`

```dart
class BolusCalcNoData
```

Nese vysvětlení nenabídnutého čísla.

**Vstupy, výsledek, účinky a meze:** Zpráva, použitá glykémie, IOB, počet historických podání a volitelné missingInputs/HistorieNabidka. Na rozdíl od Ready nenese kontrolní snímek ani možnost confirmDose.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-a7e350975c06336f"></a>
### `BolusCalcNoData.new`

**ID:** `SYMBOL-a7e350975c06336f` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:267`

```dart
const BolusCalcNoData({
    required this.message,
    required this.currentCgm,
    required this.currentIob,
    required this.midiCount,
    this.missingInputs = const [],
    this.historieNabidka,
    this.historieNabidkaPoslana = false,
  })
```

Sestaví stav pro doplnění podkladů.

**Vstupy, výsledek, účinky a meze:** Povinná zpráva a tři čísla; missingInputs default prázdné, historie nullable a historieNabidkaPoslana=false. Nese aktuální hodnotu i z glukometru, ale nemá samostatný příznak jejího původu.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-dd1d2d5dd66666c3"></a>
### `BolusCalcNoData.needsIcr`

**ID:** `SYMBOL-dd1d2d5dd66666c3` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:277`

```dart
bool get needsIcr
```

Zjistí, zda server označil chybějící poměr inzulinu k sacharidům.

**Vstupy, výsledek, účinky a meze:** Pouze contains přesného řetězce icr v missingInputs. Nekontroluje profil či jídlo a nic nedoplňuje; používá jej nápověda karty.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-d5289e573376e00b"></a>
### `BolusCalcNoData.needsIsf`

**ID:** `SYMBOL-d5289e573376e00b` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:280`

```dart
bool get needsIsf
```

Zjistí, zda server označil chybějící citlivost na inzulin.

**Vstupy, výsledek, účinky a meze:** Pouze contains přesného řetězce isf v missingInputs. Nekontroluje profil či jídlo a nic nedoplňuje; používá jej nápověda karty.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-5fbb098fcc1988ce"></a>
### `BolusCalcNoData.needsCarbs`

**ID:** `SYMBOL-5fbb098fcc1988ce` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:283`

```dart
bool get needsCarbs
```

Zjistí, zda server označil chybějící sacharidy jídla.

**Vstupy, výsledek, účinky a meze:** Pouze contains přesného řetězce carbs v missingInputs. Nekontroluje profil či jídlo a nic nedoplňuje; používá jej nápověda karty.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-e442149247bc5077"></a>
### `BolusCalcNoData.canFixInProfile`

**ID:** `SYMBOL-e442149247bc5077` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:286`

```dart
bool get canFixInProfile
```

Určí dostupnost odkazu do profilu.

**Vstupy, výsledek, účinky a meze:** true při needsIcr nebo needsIsf. Samotné sacharidy nebo meal_history odkaz do profilu neaktivují.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-53f4bd9c0096e640"></a>
### `BolusCalcStaleCgm`

**ID:** `SYMBOL-53f4bd9c0096e640` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:290`

```dart
class BolusCalcStaleCgm
```

Označuje nedostupné nebo nečerstvé měření pro návrh.

**Vstupy, výsledek, účinky a meze:** Povinný IOB; nullable poslední glykémie a stáří v minutách slouží k vysvětlení. Stát může vzniknout místně nebo podle serverového stale flagu.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-08a052b175e4f471"></a>
### `BolusCalcStaleCgm.new`

**ID:** `SYMBOL-08a052b175e4f471` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:299`

```dart
const BolusCalcStaleCgm({
    required this.currentIob,
    this.lastCgmValue,
    this.lastReadingAgeMinutes,
  })
```

Uloží diagnostické údaje starého měření.

**Vstupy, výsledek, účinky a meze:** Žádná náhradní glykémie 6 se nekonstruuje. U serverového odmítnutí může hodnota patřit vybranému glukometru, zatímco stáří je odvozené z původního CGM kandidáta.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-ead281b35f6dc916"></a>
### `BolusCalcIobUnsynced`

**ID:** `SYMBOL-ead281b35f6dc916` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:306`

```dart
class BolusCalcIobUnsynced
```

Označuje nejistou úplnost dávkových podkladů na serveru.

**Vstupy, výsledek, účinky a meze:** Nese celkový IOB, nesynchronizovaný IOB, počet čekajících dávek a nullable serverový důvod. Nevytváří dávku ani gramy sacharidů.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-17ab4c96f0997978"></a>
### `BolusCalcIobUnsynced.new`

**ID:** `SYMBOL-17ab4c96f0997978` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:317`

```dart
const BolusCalcIobUnsynced({
    required this.currentIob,
    required this.unsyncedIob,
    required this.unsyncedDoseCount,
    this.reason,
  })
```

Sestaví stav potřeby sladění dávek.

**Vstupy, výsledek, účinky a meze:** Tři číselné argumenty povinné, reason nullable. Konstruktor nezahajuje synchronizaci; ta se zkouší před načtením podkladů.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-e468341eea6ccac7"></a>
### `BolusCalcEatCarbs`

**ID:** `SYMBOL-e468341eea6ccac7` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:325`

```dart
class BolusCalcEatCarbs
```

Nese serverovou větev sacharidů místo další dávky.

**Vstupy, výsledek, účinky a meze:** Povinný návrh, aktuální glykémie/IOB, gramy a důvod; zGlukometru upozorňuje na chybějící trend. Tento stav nelze potvrdit přes confirmDose.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-58d5492216b0b63c"></a>
### `BolusCalcEatCarbs.new`

**ID:** `SYMBOL-58d5492216b0b63c` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:336`

```dart
const BolusCalcEatCarbs({
    required this.suggestion,
    required this.currentCgm,
    required this.currentIob,
    required this.recommendedCarbsG,
    required this.reason,
    this.zGlukometru = false,
  })
```

Sestaví podklad informační karty sacharidů.

**Vstupy, výsledek, účinky a meze:** Všechny hlavní údaje povinné, původ glukometru default false. Hodnotu sacharidů sám neodvozuje; fallback 15g používají načítací metody.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-0f92491109a784e1"></a>
### `BolusCalcError`

**ID:** `SYMBOL-0f92491109a784e1` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:346`

```dart
class BolusCalcError
```

Nese lidskou zprávu při neúspěšném výpočtu nebo potvrzení.

**Vstupy, výsledek, účinky a meze:** Pouze message; nezachovává předchozí Ready pro další pokus confirmDose. Nový návrh vyžaduje nové načtení.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-96e4255a6932a349"></a>
### `BolusCalcError.new`

**ID:** `SYMBOL-96e4255a6932a349` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:348`

```dart
const BolusCalcError(this.message)
```

Uloží předanou chybovou zprávu.

**Vstupy, výsledek, účinky a meze:** Povinný String bez trimu nebo lokalizace; žádné logování samotným konstruktorem.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-653b581fc5cdf72b"></a>
### `BolusCalculatorCubit`

**ID:** `SYMBOL-653b581fc5cdf72b` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:351`

```dart
class BolusCalculatorCubit
```

Řídí načtení, volbu glykémie, zobrazení a revalidované přijetí návrhu.

**Vstupy, výsledek, účinky a meze:** Předané API a dva DAO doplňuje globální GetIt pro volitelné služby. Paměťově drží poslední jídelní požadavek, režim korekce, volbu glukometru a zdroj trendu. Nemá vlastní generační čítač načítání, rušení požadavků ani kontrolu změny účtu. Výpočet dávky deleguje serveru, IOB samostatnému kalkulátoru.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-60e4a69a24ec50a5"></a>
### `BolusCalculatorCubit.new`

**ID:** `SYMBOL-60e4a69a24ec50a5` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:357`

```dart
BolusCalculatorCubit({
    required BolusCalculatorApiClient api,
    required GlucoseReadingDao glucoseDao,
    required InsulinDoseDao insulinDao,
  })  : _api = api,
        _glucoseDao = glucoseDao,
        _insulinDao = insulinDao,
        super(const BolusCalcInitial())
```

Zapojí kalkulačku k lokálním datům a API.

**Vstupy, výsledek, účinky a meze:** Vyžaduje BolusCalculatorApiClient, GlucoseReadingDao a InsulinDoseDao a začíná Initial. Nic nenačítá, neověřuje registrace dalších služeb.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-b684d6b3071099e9"></a>
### `BolusCalculatorCubit.emit`

**ID:** `SYMBOL-b684d6b3071099e9` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:366`

```dart
void emit(BolusCalcState state)
```

Potlačí opožděné zveřejnění stavu po uzavření Cubitu.

**Vstupy, výsledek, účinky a meze:** Pokud isClosed, vrátí se bez super.emit. Nezruší běžící Future ani síť či logování po await; pouze zabrání zápisu stavu do zavřeného Cubitu.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-4423c16741834b79"></a>
### `BolusCalculatorCubit._klicKonfliktu`

**ID:** `SYMBOL-4423c16741834b79` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:401`

```dart
static String _klicKonfliktu(DateTime glukometrCas)
```

Vytvoří identitu ručního měření pro zapamatovanou volbu.

**Vstupy, výsledek, účinky a meze:** DateTime glukometru převede na text mikrosekund od epochy. Neobsahuje CGM čas, hodnotu ručního měření ani účet; novější bod CGM tedy sám volbu neruší.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-fefdc583063d54fa"></a>
### `BolusCalculatorCubit.vybratGlykemii`

**ID:** `SYMBOL-fefdc583063d54fa` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:404`

```dart
Future<void> vybratGlykemii(BolusGlykemieZdroj zdroj)
```

Použije volbu uživatele a znovu vyžádá příslušný návrh.

**Vstupy, výsledek, účinky a meze:** Funguje jen ve stavu konfliktu. V korekčním režimu nastaví volbu/klíč a zavolá loadKorekce. Pro jídlo navíc vyžaduje poslední požadavek, zapíše událost bolus_glukometr_volba a zavolá loadSuggestion se stejnou porcí/sacharidy/UUID. V jiném stavu nic.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-46a94ff6d7630c29"></a>
### `BolusCalculatorCubit._krokVychozihoPera`

**ID:** `SYMBOL-46a94ff6d7630c29` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:432`

```dart
Future<double?> _krokVychozihoPera()
```

Získá zobrazovací krok výchozího rychlého pera.

**Vstupy, výsledek, účinky a meze:** Pokud není registrovaný UserSettingsService, null. Jinak načte konfigurace a poslední rychlé sériové číslo a deleguje krokVychozihoPera. Jakákoli chyba vrátí null. Nejde o změnu samotné navržené dávky.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-c70174b47f4465e5"></a>
### `BolusCalculatorCubit.loadSuggestion`

**ID:** `SYMBOL-c70174b47f4465e5` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:446`

```dart
Future<void> loadSuggestion({
    required int mealId,
    required double portions,
    double? carbsGrams,
    String? mealEventLocalUuid,
  })
```

Provede celý jídelní průchod od lokálních podkladů po stav karty.

**Vstupy, výsledek, účinky a meze:** Uloží požadavek, vypne korekční režim a emituje Loading. Zkusí sync čekajících dávek s10s timeoutem, chyby toleruje; pak čte kandidáty, IOB/otisk/čekající dávky. Vyřeší čerstvost a případný konflikt, trend a krok pera, zavolá suggest. Serverové stale a nejistý IOB mají přednost. Následně sekvenčně čeká na nemoc, recovery a nedávnou léčbu; jejich chyby toleruje. Volí EatCarbs, Ready nebo NoData a případně loguje nabídku. Celé pořadí, fallbacky, typy chyb a souběh detailně popisuje technický průchod.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-95be5204a080d24d"></a>
### `BolusCalculatorCubit.loadKorekce`

**ID:** `SYMBOL-95be5204a080d24d` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:799`

```dart
Future<void> loadKorekce()
```

Provede obdobný průchod pro korekci bez jídla.

**Vstupy, výsledek, účinky a meze:** Nastaví korekční režim a zruší poslední jídelní požadavek. Stejné čtení/sync/volba/trend pošle na korekce. Stavy nevimCgm/stale, nevimIob/nejistota a hypo/EatCarbs mají toto pořadí. Ready vyžaduje maCislo a oba časy, doplní jen nedávnou léčbu; Oura/recovery nečte. Jinak NoData se zprávou. Dio chybu převede z těla nebo obecného korekčního textu; ostatní na Error. Současné dva load se mohou předběhnout. Náhradní texty NoData (server neposlal výsledek) a chyby Dio (výpočet selhal, s typem chyby) bere od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z ARB `korekceNoServerResult` a `korekceCalcFailed` přes `l10nBezKontextu()` (jazyk aplikace, jinak čeština), česky beze změny; APK 1.46.2+62 (nainstalované 17. 11. 2026) je má pevně česky. Výpočet korekce se tím nemění.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-7e59f30ee502fa23"></a>
### `BolusCalculatorCubit.updateDose`

**ID:** `SYMBOL-7e59f30ee502fa23` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:1005`

```dart
void updateDose(double dose)
```

Změní upravené číslo v otevřeném Ready.

**Vstupy, výsledek, účinky a meze:** Jiný stav ignoruje. Přímé volání neověřuje rozsah, konečnost ani potvrzuji; omezení ovládacího prvku není obecnou ochranou této metody. Nemění serverový suggestion ani jeho vysvětlení.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-c8047fbd92243579"></a>
### `BolusCalculatorCubit.prepnoutStropOdkryt`

**ID:** `SYMBOL-c8047fbd92243579` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:1013`

```dart
Future<void> prepnoutStropOdkryt()
```

Přepne viditelnost čísla před stropem a zkusí oznámit první odkrytí.

**Vstupy, výsledek, účinky a meze:** Jen Ready; editedDose se nezmění. Při prvním zapnutí s ID nastaví stropOdkrytZapsan=true ještě před POST. Chybu jen loguje a příznak nevrací, další odkrytí proto v témže stavu neopakuje zápis. Přímá metoda neblokuje potvrzuji, karta má vlastní disable.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-dfa52e36602f1a47"></a>
### `BolusCalculatorCubit.dismissRecoveryBanner`

**ID:** `SYMBOL-dfa52e36602f1a47` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:1039`

```dart
void dismissRecoveryBanner()
```

Skryje recovery banner pro tento Ready.

**Vstupy, výsledek, účinky a meze:** Nastaví pouze recoveryBannerDismissed=true; návrh a dávku zachová. Jiné stavy ignoruje, nic trvale neukládá.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-0947fff6b5d97d62"></a>
### `BolusCalculatorCubit.confirmDose`

**ID:** `SYMBOL-0947fff6b5d97d62` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:1048`

```dart
Future<BolusSuggestionResponse?> confirmDose()
```

Ověří stále platné vstupy a přijme zvolené číslo návrhu na serveru.

**Vstupy, výsledek, účinky a meze:** Jen Ready s ID a bez probíhajícího potvrzení. Nejprve nastaví potvrzuji=true a zkontroluje expiraci. Znovu načte kandidáty a dávky/IOB; odmítne chybějící či časově jinou hodnotu, rozdíl>0,001mmol/l, jiný otisk nebo IOB rozdíl>0,3U. Poté POST actualDose=editační snímek a aktuální podklady. Po úspěchu a stále otevřeném Cubitu zaloguje přijetí a vrátí původní suggestion; busy ponechá true pro zavření karty. Dio i jiné chyby přepnou na Error a vrátí null. Skutečnou injekci nevytváří; detail pořadí a meze uvedeny v průchodu.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-52bb4d1695c72fe6"></a>
### `BolusCalculatorCubit._serverMessage`

**ID:** `SYMBOL-52bb4d1695c72fe6` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:1137`

```dart
static String? _serverMessage(dynamic data)
```

Bezpečně vybere lidský text chyby z různých serverových těl.

**Vstupy, výsledek, účinky a meze:** Pouze Map. Priorita neprázdný trimovaný message, pak detail jako text, pak detail.message a detail.reason. String/List/null celé tělo i seznam FastAPI validačních položek vrací null. Nic neloguje.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-d5e5eb9ed230d5b0"></a>
### `BolusCalculatorCubit._serverMessage.pick`

**ID:** `SYMBOL-d5e5eb9ed230d5b0` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:1148`

```dart
String? pick(dynamic value)
```

Přijme jeden neprázdný text chyby.

**Vstupy, výsledek, účinky a meze:** String trimuje, jiný typ nebo prázdná hodnota dává null. Lokální helper pro uvedené pořadí priorit.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-fbab1ca84ae5c3e8"></a>
### `BolusCalculatorCubit._recentRescueMinutesAgo`

**ID:** `SYMBOL-fbab1ca84ae5c3e8` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:1166`

```dart
Future<int?> _recentRescueMinutesAgo()
```

Přidá informativní stáří poslední léčby hypoglykémie.

**Vstupy, výsledek, účinky a meze:** Bez registrovaného DAO nebo při chybě vrátí null. Dotazuje getLatestSince(now−2h), pak rozdíl v celých minutách; záporné minuty odmítne. Budoucí záznam do necelé minuty projde jako 0; DAO samo nemá horní časovou hranici. Výsledek nemění dávku ani COB.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-9f76c4c462c385e5"></a>
### `BolusCalculatorCubit._doseFingerprint`

**ID:** `SYMBOL-9f76c4c462c385e5` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:1195`

```dart
static String _doseFingerprint(List<InsulinDoseRow> doses)
```

Sestaví stabilně seřazený textový otisk záznamů dávek.

**Vstupy, výsledek, účinky a meze:** Každý řádek serializuje UUID, amount, typ/název/podtyp, timestamp v mikrosekundách a isPrime; seřadí řetězce a spojí středníkem. Změna pořadí ani syncStatus otisk nezmění. Není to kryptografický hash; oddělovače v textových hodnotách neescapuje.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-dc38dd4b58e97030"></a>
### `BolusCalculatorCubit._doseFingerprint.@map:1`

**ID:** `SYMBOL-dc38dd4b58e97030` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:1197`

```dart
(dose)
```

Převede jednu dávku na položku kontrolního otisku.

**Vstupy, výsledek, účinky a meze:** Sedm logických údajů odděluje svislítkem, null podtyp jako prázdný text. Timestamp používá mikrosekundy, číselnou dávku běžnou interpolací. Bez vedlejšího účinku.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-447d739e5fef6120"></a>
### `BolusCalculatorCubit._logEvent`

**ID:** `SYMBOL-447d739e5fef6120` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:1206`

```dart
void _logEvent(String type, Map<String, dynamic> payload)
```

Spustí místní logování události bez čekání na dokončení.

**Vstupy, výsledek, účinky a meze:** Jen při registrovaném AppEventLogger; synchronní chybu registrace/volání zachytí. Future předá unawaited. Skutečný logger obsahuje vlastní async try/catch; samotný tento wrapper není zachytávač pozdější chyby libovolné náhrady loggeru.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-eb63f4d029b92329"></a>
### `BolusCalculatorCubit._resolveCurrentReading`

**ID:** `SYMBOL-eb63f4d029b92329` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:1218`

```dart
Future<GlucoseReadingRow?> _resolveCurrentReading(
    List<GlucoseReadingRow> rows,
  )
```

Vybere původní databázový řádek senzoru přes společnou prioritu.

**Vstupy, výsledek, účinky a meze:** Nejprve maže minulý sourceId. Prázdný seznam=null. Jinak načte preferenci a volá selector. Zvolený model dohledá podle timestamp a rawSource a uloží sourceId. Bez volby projde vstupní řádky od nejnovějšího a bere první nemanuální nekalibrační; případně zkusí getLastReading se stejným filtrem. Chyby nezachytává zde, ale load/confirm.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-728c67340b9247b9"></a>
### `BolusCalculatorCubit._resolveCurrentReading.@map:1`

**ID:** `SYMBOL-728c67340b9247b9` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:1241`

```dart
(r)
```

Předá selektoru data řádku potřebná pro prioritu CGM.

**Vstupy, výsledek, účinky a meze:** Vytváří CgmRowLike ze source, value, timestamp a isCalibration. Zachovává kalibrační flag pro filtr společného selektoru.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-71026a3db22458e9"></a>
### `BolusCalculatorCubit._nactiKandidaty`

**ID:** `SYMBOL-71026a3db22458e9` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:1274`

```dart
Future<({GlucoseReadingRow? cgm, GlucoseReadingRow? glukometr})>
      _nactiKandidaty()
```

Načte jedním dotazem ručního a senzorového kandidáta.

**Vstupy, výsledek, účinky a meze:** Z getRecentForArbitration vybere nejnovější source=manual bez kalibrace; senzor deleguje _resolveCurrentReading nad stejnými řádky. Vrátí record dvou nullable původních řádků. Při fallbacku resolveru může následovat druhý dotaz getLastReading; čerstvost ověří volající.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-43ee89e497a2da40"></a>
### `BolusCalculatorCubit.jeRadekCgmProTrend`

**ID:** `SYMBOL-43ee89e497a2da40` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:1294`

```dart
static bool jeRadekCgmProTrend(GlucoseReadingRow r)
```

Vyřadí ruční měření a kalibraci z obecného senzorového fallbacku.

**Vstupy, výsledek, účinky a meze:** true jen source!=manual a !isCalibration. Neověřuje registrovaný zdroj, čas, kvalitu nebo konečnost hodnoty.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-68f4a93a95d35f17"></a>
### `BolusCalculatorCubit.prepocitat`

**ID:** `SYMBOL-68f4a93a95d35f17` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:1301`

```dart
Future<void> prepocitat()
```

Znovu vyžádá poslední jídelní návrh po změně profilu.

**Vstupy, výsledek, účinky a meze:** Bez uloženého požadavku, po close nebo při Ready.potvrzuji nic. Jinak loadSuggestion se stejným ID/porcí/sacharidy/UUID. Pro korekci tato metoda není obnovou: loadKorekce předchozí požadavek vymaže.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-6ec7c114a5087235"></a>
### `BolusCalculatorCubit._computeTrend`

**ID:** `SYMBOL-6ec7c114a5087235` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:1318`

```dart
Future<(String, double)> _computeTrend()
```

Přepočte slovní trend a rychlost ze získané senzorové řady.

**Vstupy, výsledek, účinky a meze:** Dotaz posledních 25min, nikoli jen 4bodů zmíněných starým komentářem. Se známým sourceId filtruje podle registry ID; bez něj nemanuální nekalibrační řádky i z různých neznámých zdrojů. Méně než 2body, nekladný celočíselný rozdíl minut či chyba→stable/0. Jinak (poslední−první)/celé minuty, rising nad 0,03, falling pod−0,03. Známá větev nemá další filtr kalibrací. Tato mobilní rychlost vstupuje do serverového výpočtu; přesné meze nejsou klinicky validované touto dokumentací.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-cd3989c37708a610"></a>
### `BolusCalculatorCubit._computeTrend.@where:1`

**ID:** `SYMBOL-cd3989c37708a610` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart:1339`

```dart
(r)
```

Omezí trend na ID dříve zvoleného známého zdroje.

**Vstupy, výsledek, účinky a meze:** Porovná CgmSourceRegistry.forSourceValue(source)?.id se _lastResolvedSourceId. Alias stejného zdroje přijme. V této větvi neověřuje isCalibration; odlišnost od obecného fallbacku je zaznamenána.

**Souvislosti:** [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) propojuje vstup, stav a revalidaci. [API model](kalkulacka-mobilni-kontrakt.md), [server](../../api/kalkulacka.md), [IOB](../../medicina/iob.md) a [priority](../../technika/priority-zdroju.md) rozdělují odpovědnost. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

**Platnost dotčeného zdroje:** `mobile/lib/presentation/pages/quick_add/bolus_calculator_cubit.dart` — celý rozdíl ověřen 22. října 2026. Mění se pouze vymezené texty vykání, pravidla zůstávají shodná. Předchozí rozsah ověření se zachovává. [Nové cílené kontroly](../../vyvoj/overeni-dokumentace.md#overeni-mobilni-texty-20261022).
