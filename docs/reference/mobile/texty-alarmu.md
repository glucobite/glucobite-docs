# Texty alarmů a názvy kanálů

[Reference](../README.md) · [Prahy a opakování](../../technika/alarmy-prah-a-opakovani.md) · [Upozornění pro uživatele](../../uzivatel/upozorneni.md)

Všech 17 inventarizovaných definic čistého texty_alarmu.dart. Texty nic neměří ani neplánují; převádějí dodané hodnoty na české popisky. Typ záznamu title/body má samostatnou logickou jednotku v evidenci.

## Modul `mobile/lib/core/services/texty_alarmu.dart`

<a id="symbol-849f94855735d71d"></a>
### `alarmMmol`

**ID:** `SYMBOL-849f94855735d71d` · **Umístění:** `mobile/lib/core/services/texty_alarmu.dart:15`

```dart
String alarmMmol(double v)
```

Připraví glykémii pro český text upozornění.

**Vstupy, výsledek, účinky a meze:** Vstup je double v mmol/l, výstup toStringAsFixed(1) s náhradou tečky čárkou. Nevaliduje rozsah, konečnost ani čerstvost a neprovádí převod mg/dl. Je čistý bez zápisu; volají jej sdílené sestavovače textů.

**Souvislosti:** [Průchod alarmem](../../technika/alarmy-prah-a-opakovani.md) vysvětluje, kdo rozhoduje o odeslání, stáří a opakování. Původní module byl vykonán na syntetických číslech, bez Androidu.

<a id="symbol-b00d5fab18bf67be"></a>
### `_rychlost`

**ID:** `SYMBOL-b00d5fab18bf67be` · **Umístění:** `mobile/lib/core/services/texty_alarmu.dart:18`

```dart
String _rychlost(double v)
```

Připraví podepsanou rychlost změny glykémie.

**Vstupy, výsledek, účinky a meze:** Double v mmol/l/min formátuje na dvě místa s čárkou; kladnému přidá+, ostatním nikoli. Záporný znak vytváří číselný formát. Neověřuje, že rychlost odpovídá názvu alarmu. Čistá soukromá funkce pro rychlý vzestup/pokles.

**Souvislosti:** [Průchod alarmem](../../technika/alarmy-prah-a-opakovani.md) vysvětluje, kdo rozhoduje o odeslání, stáří a opakování. Původní module byl vykonán na syntetických číslech, bez Androidu.

<a id="symbol-02105b5f49a43a66"></a>
### `TextyAlarmu`

**ID:** `SYMBOL-02105b5f49a43a66` · **Umístění:** `mobile/lib/core/services/texty_alarmu.dart:25`

```dart
class TextyAlarmu
```

Sdružuje české titulky a těla alarmů používané v popředí i pozadí.

**Vstupy, výsledek, účinky a meze:** Statická třída vrací record title/body nebo samotné tělo. Nemá časovač, stav předvoleb, práh spuštění ani oprávnění. Metody dostávají čísla od vyhodnocovací vrstvy; text nesmí být zaměněn za důkaz, že byla validována. České věty jsou nyní pevné, bez přepnutí l10n.

**Souvislosti:** [Průchod alarmem](../../technika/alarmy-prah-a-opakovani.md) vysvětluje, kdo rozhoduje o odeslání, stáří a opakování. Původní module byl vykonán na syntetických číslech, bez Androidu.

<a id="symbol-e4d3800d4b11eba6"></a>
### `TextyAlarmu._`

**ID:** `SYMBOL-e4d3800d4b11eba6` · **Umístění:** `mobile/lib/core/services/texty_alarmu.dart:26`

```dart
TextyAlarmu._()
```

Zamezí běžnému vytváření instance statického katalogu textů.

**Vstupy, výsledek, účinky a meze:** Soukromý pojmenovaný konstruktor bez vlastní práce. Tato deklarace je staticky převzatá; testy volají veřejné statické sestavovače a konstruktor neinstancují.

**Souvislosti:** [Průchod alarmem](../../technika/alarmy-prah-a-opakovani.md) vysvětluje, kdo rozhoduje o odeslání, stáří a opakování. Původní module byl vykonán na syntetických číslech, bez Androidu.

<a id="symbol-a9e4565d6a745a31"></a>
### `TextyAlarmu.prahovy`

**ID:** `SYMBOL-a9e4565d6a745a31` · **Umístění:** `mobile/lib/core/services/texty_alarmu.dart:28`

```dart
static TextAlarmu prahovy({
    required bool isLow,
    required double value,
    required double threshold,
  })
```

Vytvoří titulek nízkého nebo vysokého prahového alarmu a jeho aktuální číslo.

**Vstupy, výsledek, účinky a meze:** Required isLow volí šipku/titulek; value a threshold jsou mmol/l. Tělo uvádí Aktuální hodnota a závorku práh s desetinnou čárkou. Samo neporovnává hodnotu s prahem ani neurčuje kanál/ID. Volá jej původní _fireThresholdAlarm po rozhodnutí a deduplikaci.

**Souvislosti:** [Průchod alarmem](../../technika/alarmy-prah-a-opakovani.md) vysvětluje, kdo rozhoduje o odeslání, stáří a opakování. Původní module byl vykonán na syntetických číslech, bez Androidu.

<a id="symbol-15dd6b82c013f4c7"></a>
### `TextyAlarmu.stoupa`

**ID:** `SYMBOL-15dd6b82c013f4c7` · **Umístění:** `mobile/lib/core/services/texty_alarmu.dart:41`

```dart
static TextAlarmu stoupa({
    required double value,
    required double threshold,
  })
```

Oddělí práh mírného vzestupu do titulku a glykémii do těla.

**Vstupy, výsledek, účinky a meze:** Vrací titulek Glykémie nad [threshold] a stoupá a tělo value mmol/L, obě čísla na desetinu s čárkou. Neověřuje kladný trend; podmínky a30minutový odstup jsou v checkGlucoseAlarm. Čistý record.

**Souvislosti:** [Průchod alarmem](../../technika/alarmy-prah-a-opakovani.md) vysvětluje, kdo rozhoduje o odeslání, stáří a opakování. Původní module byl vykonán na syntetických číslech, bez Androidu.

<a id="symbol-87b3c13d112f338b"></a>
### `TextyAlarmu.klesa`

**ID:** `SYMBOL-87b3c13d112f338b` · **Umístění:** `mobile/lib/core/services/texty_alarmu.dart:52`

```dart
static TextAlarmu klesa({
    required double value,
    required double threshold,
  })
```

Vytvoří titulek mírného klesání se skutečným nastaveným prahem.

**Vstupy, výsledek, účinky a meze:** Titulek je Glykémie pod [threshold] a klesá, tělo value mmol/L. Parametry jsou required mmol/l; nepočítá rychlost a neřeší opakování. Běžná sestupná větev jej volá bez trendového cooldownu.

**Souvislosti:** [Průchod alarmem](../../technika/alarmy-prah-a-opakovani.md) vysvětluje, kdo rozhoduje o odeslání, stáří a opakování. Původní module byl vykonán na syntetických číslech, bez Androidu.

<a id="symbol-0c62a79d5a4159a5"></a>
### `TextyAlarmu.rychlyVzestup`

**ID:** `SYMBOL-0c62a79d5a4159a5` · **Umístění:** `mobile/lib/core/services/texty_alarmu.dart:63`

```dart
static TextAlarmu rychlyVzestup({
    required double value,
    required double trend,
  })
```

Složí text rychlého vzestupu s číselnou rychlostí.

**Vstupy, výsledek, účinky a meze:** Titulek je pevný rychlý vzestup, tělo glykémie na jedno místo a rychlost na dvě s jednotkou /min. Pro kladný trend se přidá+. Funkce hodnotu ani znaménko negarantuje; potřebné porovnání provádí volající. Bez stavových účinků.

**Souvislosti:** [Průchod alarmem](../../technika/alarmy-prah-a-opakovani.md) vysvětluje, kdo rozhoduje o odeslání, stáří a opakování. Původní module byl vykonán na syntetických číslech, bez Androidu.

<a id="symbol-cdc19e3a762adacf"></a>
### `TextyAlarmu.rychlyPokles`

**ID:** `SYMBOL-cdc19e3a762adacf` · **Umístění:** `mobile/lib/core/services/texty_alarmu.dart:73`

```dart
static TextAlarmu rychlyPokles({
    required double value,
    required double trend,
  })
```

Složí text rychlého poklesu s číselnou rychlostí.

**Vstupy, výsledek, účinky a meze:** Stejný číselný formát jako vzestup, ale vlastní pevný titulek. Vyžaduje value/trend, bez vlastní kontroly zápornosti nebo prahu. Podmínky rychlé větve a kanál určuje vyhodnocovací metoda, nikoli text.

**Souvislosti:** [Průchod alarmem](../../technika/alarmy-prah-a-opakovani.md) vysvětluje, kdo rozhoduje o odeslání, stáří a opakování. Původní module byl vykonán na syntetických číslech, bez Androidu.

<a id="symbol-fda9d0dc4be1ce7d"></a>
### `TextyAlarmu.zachrannaVyzva`

**ID:** `SYMBOL-fda9d0dc4be1ce7d` · **Umístění:** `mobile/lib/core/services/texty_alarmu.dart:83`

```dart
static TextAlarmu zachrannaVyzva({required double value})
```

Sjednotí výzvu k záznamu léčby mezi popředím a pozadím.

**Vstupy, výsledek, účinky a meze:** Value v mmol/l vloží s čárkou do titulku; tělo zní Léčíte hypoglykémii? Klikněte a zaznamenejte léčbu 🩹. Nevytváří léčebný záznam, dávku ani plán; sestaví jen text. Obě skutečně provedené vybrané cesty měly stejný text, své omezení opakování drží samostatně.

**Souvislosti:** [Průchod alarmem](../../technika/alarmy-prah-a-opakovani.md) vysvětluje, kdo rozhoduje o odeslání, stáří a opakování. Původní module byl vykonán na syntetických číslech, bez Androidu.

<a id="symbol-4c3e599216f5854a"></a>
### `TextyAlarmu.rizikoveOkno`

**ID:** `SYMBOL-4c3e599216f5854a` · **Umístění:** `mobile/lib/core/services/texty_alarmu.dart:89`

```dart
static TextAlarmu rizikoveOkno({required double value})
```

Připraví slovní kontext klesání v uložené rizikové hodině.

**Vstupy, výsledek, účinky a meze:** Do pevné české věty vloží value v mmol/l s čárkou a orientační dovětek. Nečte seznam hodin ani jejich pásmo, nevyhodnocuje CGM a neurčuje 30minutový odstup. To vše patří do volajícího checkGlucoseAlarm.

**Souvislosti:** [Průchod alarmem](../../technika/alarmy-prah-a-opakovani.md) vysvětluje, kdo rozhoduje o odeslání, stáří a opakování. Původní module byl vykonán na syntetických číslech, bez Androidu.

<a id="symbol-a84878c30f9e4890"></a>
### `TextyAlarmu.rizikoHypoTelo`

**ID:** `SYMBOL-a84878c30f9e4890` · **Umístění:** `mobile/lib/core/services/texty_alarmu.dart:98`

```dart
static String rizikoHypoTelo({required int score, double? cgmAgeMin})
```

Doplní tělo zprávy o skóre o známé stáří CGM.

**Vstupy, výsledek, účinky a meze:** Required int score vypíše beze změny, neomezuje jej na 0–100. Při cgmAgeMin>=5 doplní data N min stará, N je Dart round na celé minuty; proNone, záporné či menší stáří nic nepřidá. Chybějící dovětek proto neprokazuje čerstvost. Nevytváří bránu pro odeslání ani nový výpočet skóre. Předpokládá použitelná konečná čísla od volajícího.

**Souvislosti:** [Průchod alarmem](../../technika/alarmy-prah-a-opakovani.md) vysvětluje, kdo rozhoduje o odeslání, stáří a opakování. Původní module byl vykonán na syntetických číslech, bez Androidu.

<a id="symbol-36238bdcab87d20b"></a>
### `TextyAlarmu.poJidleTelo`

**ID:** `SYMBOL-36238bdcab87d20b` · **Umístění:** `mobile/lib/core/services/texty_alarmu.dart:109`

```dart
static String poJidleTelo({required String mealName, double? cgm})
```

Vytvoří tělo kontrolního oznámení po jídle.

**Vstupy, výsledek, účinky a meze:** Required mealName převezme doslova. Nenull cgm v mmol/l přidá jako CGM s čárkou, null vynechá celý doplněk. Neověřuje čas jídla, hodnotu ani hranici 10; nevydává klasifikaci high a nezapisuje událost.

**Souvislosti:** [Průchod alarmem](../../technika/alarmy-prah-a-opakovani.md) vysvětluje, kdo rozhoduje o odeslání, stáří a opakování. Původní module byl vykonán na syntetických číslech, bez Androidu.

<a id="symbol-107bbb07f12d9624"></a>
### `hodinyCarkou`

**ID:** `SYMBOL-107bbb07f12d9624` · **Umístění:** `mobile/lib/core/services/texty_alarmu.dart:116`

```dart
String hodinyCarkou(double minuty)
```

Převede známé stáří v minutách na český hodinový popisek.

**Vstupy, výsledek, účinky a meze:** Dělí 60, zaokrouhlí na jednu desetinu a nahradí tečku čárkou; přidá h. Je čistá, neodvozuje stáří z aktuálního času a sama neověřuje konečnost či nezápornost. Volá ji upozornění na neaktuální data zdrojů.

**Souvislosti:** [Průchod alarmem](../../technika/alarmy-prah-a-opakovani.md) vysvětluje, kdo rozhoduje o odeslání, stáří a opakování. Původní module byl vykonán na syntetických číslech, bez Androidu.

<a id="symbol-1ad6e016310fc2dd"></a>
### `NazvyKanalu`

**ID:** `SYMBOL-1ad6e016310fc2dd` · **Umístění:** `mobile/lib/core/services/texty_alarmu.dart:120`

```dart
class NazvyKanalu
```

Udržuje české názvy a popisy čtyř kanálů glykémie.

**Vstupy, výsledek, účinky a meze:** Pevné popisky pro cgm_foreground, cgm_alarm_high, cgm_alarm_low a cgm_signal_lost a mapu podleId. Neobsahuje oprávnění, zvuk ani změnu ID. Initialize je využije při registraci; _showNotification pro záložní založení jména. Pravidla Androidu pro změnu popisku a důležitosti jsou vysvětlena v kontextu.

**Souvislosti:** [Průchod alarmem](../../technika/alarmy-prah-a-opakovani.md) vysvětluje, kdo rozhoduje o odeslání, stáří a opakování. Původní module byl vykonán na syntetických číslech, bez Androidu.

<a id="symbol-f5714454f2a9ef50"></a>
### `NazvyKanalu._`

**ID:** `SYMBOL-f5714454f2a9ef50` · **Umístění:** `mobile/lib/core/services/texty_alarmu.dart:122`

```dart
NazvyKanalu._()
```

Zamezí běžné instanci statické mapy názvů kanálů.

**Vstupy, výsledek, účinky a meze:** Soukromý konstruktor bez účinků; třída se používá staticky. Konstruktor nebyl samostatně vykonán, veřejná mapa a fallback byly.

**Souvislosti:** [Průchod alarmem](../../technika/alarmy-prah-a-opakovani.md) vysvětluje, kdo rozhoduje o odeslání, stáří a opakování. Původní module byl vykonán na syntetických číslech, bez Androidu.

<a id="symbol-951b46f41ec04cb4"></a>
### `NazvyKanalu.nazev`

**ID:** `SYMBOL-951b46f41ec04cb4` · **Umístění:** `mobile/lib/core/services/texty_alarmu.dart:148`

```dart
static String nazev(String channelId)
```

Vybere český název pro známé ID, jinak vrátí samotné ID.

**Vstupy, výsledek, účinky a meze:** String channelId zkusí v konstantní mapě; nenalezený klíč beze změny vrátí jako textový popisek. Nevrací jiné ID a nemění existující kanál. Čistý synchronní fallback, ověřený pro všechny čtyři známé a jedno neznámé ID.

**Souvislosti:** [Průchod alarmem](../../technika/alarmy-prah-a-opakovani.md) vysvětluje, kdo rozhoduje o odeslání, stáří a opakování. Původní module byl vykonán na syntetických číslech, bez Androidu.

