# Reference modelu a klienta pozdního vzestupu

[Reference](../README.md) · [Technický kontext](../../technika/pozdni-vzestup-mobilni-kontrakt.md) · [Výpočet](../../medicina/druha-davka.md)

39 karet dvou celých modulů; 84 kontrol původního kódu s paměťovou náhradou síťového transportu. Skutečný server, oznámení a klinické použití nebyly při tvorbě dokumentace ověřeny.

## Modul `mobile/lib/data/models/delayed_absorption.dart`

<a id="symbol-dc2065c763cb32f3"></a>
### `DelayedAbsorptionSource`

**ID:** `SYMBOL-dc2065c763cb32f3` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:14`

```dart
class DelayedAbsorptionSource
```

Sdružuje tři identifikátory původu výsledného jevu pro stejné pojmenování v klientovi.

**Vstupy, výsledek, účinky a meze:** declared znamená ruční údaj, detected měření, both sladěný výsledek obou. Třída neprovádí detekci ani srovnání; řetězce interpretuje mimo jiné zdrojový štítek detailu.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-1672ae1ee300ce72"></a>
### `DelayedAbsorptionSource._`

**ID:** `SYMBOL-1672ae1ee300ce72` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:17`

```dart
DelayedAbsorptionSource._()
```

Zabraňuje běžnému vytvoření instance třídy se statickými pravidly.

**Vstupy, výsledek, účinky a meze:** Soukromý prázdný konstruktor; nemá vstupy, výsledek ani běhové vedlejší účinky. Ostatní kód používá statické konstanty nebo metody.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-ccf00ef36d54683b"></a>
### `SecondDoseBasis`

**ID:** `SYMBOL-ccf00ef36d54683b` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:29`

```dart
class SecondDoseBasis
```

Definuje důvod přepočtu, ponechání průměru nebo skrytí čísla druhé dávky.

**Vstupy, výsledek, účinky a meze:** Obsahuje devět identifikátorů: dva scaled, čtyři unscaled a tři hidden. Neobsahuje matematiku dávky; ta běží na serveru. Helpery klasifikují odpověď pro kartu, dialog a připomínku. Podrobnosti hodnot uvádí kontextová tabulka.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-e2cd3a78c3eb6fbc"></a>
### `SecondDoseBasis._`

**ID:** `SYMBOL-e2cd3a78c3eb6fbc` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:39`

```dart
SecondDoseBasis._()
```

Zabraňuje běžnému vytvoření instance třídy se statickými pravidly.

**Vstupy, výsledek, účinky a meze:** Soukromý prázdný konstruktor; nemá vstupy, výsledek ani běhové vedlejší účinky. Ostatní kód používá statické konstanty nebo metody.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-1a90d7f9e91bc8aa"></a>
### `SecondDoseBasis.isHidden`

**ID:** `SYMBOL-1a90d7f9e91bc8aa` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:70`

```dart
static bool isHidden(String? basis)
```

Pozná odpověď označenou jako vědomé skrytí čísla.

**Vstupy, výsledek, účinky a meze:** String? vrací true pro libovolný nenull prefix hidden_, včetně zatím neznámého důvodu. Null a jiné prefixy false. Neověřuje, že avgSecondDose skutečně chybí, ani nezajišťuje dostupnost vysvětlující věty.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-e13175fff6dcc9c2"></a>
### `SecondDoseBasis.isScaled`

**ID:** `SYMBOL-e13175fff6dcc9c2` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:74`

```dart
static bool isScaled(String? basis)
```

Pozná dvě podporované varianty čísla přepočteného na porci.

**Vstupy, výsledek, účinky a meze:** True jen pro přesné scaled_to_portion nebo scaled_above_usual_max. Neznámé budoucí scaled_ není automaticky povoleno. Používá mj. připomínka při ověřování výsledku pro aktuální porci.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-6a3880d3cfb94eb0"></a>
### `SecondDoseBasis.isUnscaled`

**ID:** `SYMBOL-6a3880d3cfb94eb0` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:78`

```dart
static bool isUnscaled(String? basis)
```

Pozná výsledek označený jako průměr bez přepočtu na aktuální porci.

**Vstupy, výsledek, účinky a meze:** True pro libovolný nenull prefix unscaled_; jinak false. Neukládá ani nepřepočítává hodnotu.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-9115752914b69bc5"></a>
### `SecondDoseExplainer`

**ID:** `SYMBOL-9115752914b69bc5` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:83`

```dart
class SecondDoseExplainer
```

Převádí serverem dodaný důvod a příznaky na společné vysvětlení druhé dávky.

**Vstupy, výsledek, účinky a meze:** Statické textové funkce používají pevnou češtinu a zobrazovací zaokrouhlení. Nesrovnávají dávku s prahy, neurčují její platnost a nepřepočítávají množství; note skládá věty podle dodaných polí. Používají MealInsightCard a připomínka, přičemž připomínka má vlastní podmínky přijetí výsledku.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-b115df7e193dc964"></a>
### `SecondDoseExplainer._`

**ID:** `SYMBOL-b115df7e193dc964` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:88`

```dart
SecondDoseExplainer._()
```

Zabraňuje běžnému vytvoření instance třídy se statickými pravidly.

**Vstupy, výsledek, účinky a meze:** Soukromý prázdný konstruktor; nemá vstupy, výsledek ani běhové vedlejší účinky. Ostatní kód používá statické konstanty nebo metody.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-071eba6ca91f2557"></a>
### `SecondDoseExplainer.multiple`

**ID:** `SYMBOL-071eba6ca91f2557` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:90`

```dart
static String multiple(double value)
```

Formátuje násobek referenční porce pro vysvětlující větu.

**Vstupy, výsledek, účinky a meze:** Double celočíselný podle roundToDouble zobrazí bez desetinného místa, ostatní na jedno místo; tečku změní na čárku a přidá ×. Např.1.04→1,0×, protože volbu počtu míst dělá před zaokrouhlením. Neověřuje kladnost/konečnost ani nemění vstup.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-e019d01294b8a2d2"></a>
### `SecondDoseExplainer.sentence`

**ID:** `SYMBOL-e019d01294b8a2d2` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:96`

```dart
static String? sentence({
    required String? basis,
    int sampleCount = 0,
    double? portionMultiplier,
    List<double>? measuredRange,
  })
```

Vybere hlavní vysvětlení podle druhého dávkového basis a kontextu porce.

**Vstupy, výsledek, účinky a meze:** Povinný nullable basis; počet vzorků default 0, nullable násobitel a seznam mezí. Pro scaled větev je null či vzdálenost od 1 menší než 0.005 textem podle měření, jinak přepočet s násobkem; pozitivní sampleCount doplní počet. Hidden větve zdůvodní skrytí, unscaled průměr. Unknown/null vrátí null. OutOfMeasuredRange čte first/last libovolného nenull seznamu, prázdný přímý vstup tedy vyhodí StateError. Neověřuje validitu dávky ani směr překročení rozsahu. Přesná tabulka a limity v kontextu.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-1ae53bd7c0244858"></a>
### `SecondDoseExplainer._records`

**ID:** `SYMBOL-1ae53bd7c0244858` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:160`

```dart
static String _records(int n)
```

Volí český tvar slova záznam po předložce z.

**Vstupy, výsledek, účinky a meze:** Int1→záznamu, každý jiný počet→záznamů. sentence počty≤0 předem vynechá. Bez účinků.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-19c0fa7ea63c49c2"></a>
### `SecondDoseExplainer.units`

**ID:** `SYMBOL-19c0fa7ea63c49c2` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:163`

```dart
static String units(double v)
```

Vypíše jednotky inzulinu s jedním desetinným místem.

**Vstupy, výsledek, účinky a meze:** Double→toStringAsFixed(1), tečka na čárku; 10→10,0. Nepřidává U ani nekontroluje rozmezí. Používají dvě upozorňovací věty.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-b53d52b6a62251a0"></a>
### `SecondDoseExplainer.aboveUsualMaxSentence`

**ID:** `SYMBOL-b53d52b6a62251a0` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:166`

```dart
static String aboveUsualMaxSentence(double usualMax)
```

Vytvoří větu o překročení historické nejvyšší druhé dávky.

**Vstupy, výsledek, účinky a meze:** Přijímá usualMax v U a pouze jej vypíše přes units. Sama dávku s maximem neporovnává. Současný pevný český text vyká; hodnota serverového maxima má význam doložený serverovou kartou, nikoli odlišným komentářem mobilního pole.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-b2e95dc278c51f77"></a>
### `SecondDoseExplainer.aboveTdd40Sentence`

**ID:** `SYMBOL-b2e95dc278c51f77` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:172`

```dart
static String aboveTdd40Sentence({
    required double dose,
    required double tddAvg,
  })
```

Vytvoří text informačního upozornění vztahujícího druhou dávku k průměrné denní dávce.

**Vstupy, výsledek, účinky a meze:** Povinné dose a tddAvg v U vypíše na jedno desetinné místo; věta uvádí 40%, ale funkce podmínku vůbec nepočítá. Volající musí dodat již ověřený příznak. Text je pevně český a vyká.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-68fd6de7f6338bcf"></a>
### `SecondDoseExplainer.note`

**ID:** `SYMBOL-68fd6de7f6338bcf` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:181`

```dart
static String? note(DelayedAbsorptionInfo d)
```

Spojí hlavní vysvětlení a dvě dodatečná upozornění ve stabilním pořadí.

**Vstupy, výsledek, účinky a meze:** DelayedAbsorptionInfo→sentence, potom osobní maximum, potom 40%TDD, oddělené novými řádky. Varování přidá jen při nenull dávce, příslušném true příznaku a nenull referenční hodnotě. Neodvozuje příznaky z čísel, nekontroluje detected, kladnost ani soulad basis. Žádné věty→null. Původní odpovědnost za zobrazení čísla zůstává volajícímu.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-b31e24649f1d8009"></a>
### `DelayedAbsorptionStatus`

**ID:** `SYMBOL-b31e24649f1d8009` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:205`

```dart
class DelayedAbsorptionStatus
```

Pojmenovává stav vztahu ručního zadání a měření.

**Vstupy, výsledek, účinky a meze:** Šest konstant: unknown, declared_only, detected_only, agreement, conflict_timing, conflict_presence. Model přijímá i neznámý řetězec; tyto konstanty nejsou uzavřený enum a samy nekontrolují časovou shodu.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-a36c077672880d68"></a>
### `DelayedAbsorptionStatus._`

**ID:** `SYMBOL-a36c077672880d68` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:207`

```dart
DelayedAbsorptionStatus._()
```

Zabraňuje běžnému vytvoření instance třídy se statickými pravidly.

**Vstupy, výsledek, účinky a meze:** Soukromý prázdný konstruktor; nemá vstupy, výsledek ani běhové vedlejší účinky. Ostatní kód používá statické konstanty nebo metody.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-bcad5ee76c962581"></a>
### `DeclaredSecondRise`

**ID:** `SYMBOL-bcad5ee76c962581` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:227`

```dart
class DeclaredSecondRise
```

Uchovává ruční vyjádření k přítomnosti a času pozdního vzestupu.

**Vstupy, výsledek, účinky a meze:** Nullable hasSecondRise rozlišuje true/false od nevyjádření, delayMin je v minutách a source určuje původ uložené deklarace. Datový nosič bez sítě a bez určování počtu jednotek.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-02b25275f1b31847"></a>
### `DeclaredSecondRise.new`

**ID:** `SYMBOL-02b25275f1b31847` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:233`

```dart
const DeclaredSecondRise({this.hasSecondRise, this.delayMin, this.source})
```

Vytvoří ruční vyjádření s libovolnou kombinací tří volitelných polí.

**Vstupy, výsledek, účinky a meze:** Výchozí všechna null. Konstruktor neověřuje rozsah minut ani logickou konzistenci kombinace ne/čas; tu řeší server a volající.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-69a4f02153df9369"></a>
### `DeclaredSecondRise.fromJson`

**ID:** `SYMBOL-69a4f02153df9369` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:235`

```dart
factory DeclaredSecondRise.fromJson(Map<String, dynamic> json)
```

Načte ruční vyjádření z vnořeného objektu odpovědi.

**Vstupy, výsledek, účinky a meze:** Čte has_second_rise jako bool?, delay_min jako int? a source jako String?. Chybějící/null jsou zachovány, chybný typ vyhodí TypeError. Číselné řetězce nepřevádí, minuty neořezává.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-8b90c593a87f3c7e"></a>
### `MeasuredSecondRise`

**ID:** `SYMBOL-8b90c593a87f3c7e` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:244`

```dart
class MeasuredSecondRise
```

Uchovává naměřenou větev odděleně od výsledku upraveného deklarací.

**Vstupy, výsledek, účinky a meze:** detected defaultfalse, nullable delayMin v min, avgSecondDose v U a frequency jako serverový text. Umožňuje ukázat rozdíl proti uživateli bez přepsání jeho deklarace.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-a97c13501f02c5cc"></a>
### `MeasuredSecondRise.new`

**ID:** `SYMBOL-a97c13501f02c5cc` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:251`

```dart
const MeasuredSecondRise({
    this.detected = false,
    this.delayMin,
    this.avgSecondDose,
    this.frequency,
  })
```

Vytvoří nosič naměřeného stavu s neutrálními výchozími hodnotami.

**Vstupy, výsledek, účinky a meze:** Žádné měření ani detekci neprovádí; všechny kombinace hodnot přijímá bez validačních mezí.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-5a3dd703ca61d144"></a>
### `MeasuredSecondRise.fromJson`

**ID:** `SYMBOL-5a3dd703ca61d144` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:258`

```dart
factory MeasuredSecondRise.fromJson(Map<String, dynamic> json)
```

Převede vnořený naměřený objekt na typovaný model.

**Vstupy, výsledek, účinky a meze:** detected bool? defaultfalse, delay_min int?, avg_second_dose num?→double?, frequency String?. Neznámé klíče ignoruje, špatné typy vyhazují chybu; nehlídá záporné hodnoty ani konzistenci příznaků.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-bb265b683e8ea63a"></a>
### `SecondRiseTransparency`

**ID:** `SYMBOL-bb265b683e8ea63a` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:268`

```dart
class SecondRiseTransparency
```

Nese počty a důvod, podle kterých obrazovka vysvětluje dostatek dat.

**Vstupy, výsledek, účinky a meze:** protocolCount, protocolsWithSecondDose, protocolsNeeded, occurrencesNeeded jsou počty; minProtocols je prahový počet, reason serverový řetězec. Data pouze přebírá, sama počet protokolů nezjišťuje.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-5e848e54529e0a6c"></a>
### `SecondRiseTransparency.new`

**ID:** `SYMBOL-5e848e54529e0a6c` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:291`

```dart
const SecondRiseTransparency({
    this.protocolCount = 0,
    this.protocolsWithSecondDose = 0,
    this.protocolsNeeded = 0,
    this.occurrencesNeeded = 0,
    this.minProtocols = 3,
    this.reason,
  })
```

Vytvoří transparentnost s kompatibilními výchozími počty.

**Vstupy, výsledek, účinky a meze:** Všechny počty default 0 kromě minProtocols=3; reason defaultnull. Nevaliduje záporné nebo rozporné počty; default neprokazuje skutečnou serverovou konfiguraci.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-33323805ae427456"></a>
### `SecondRiseTransparency.fromJson`

**ID:** `SYMBOL-33323805ae427456` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:300`

```dart
factory SecondRiseTransparency.fromJson(Map<String, dynamic> json)
```

Načte počty podpůrných protokolů a důvod stavu.

**Vstupy, výsledek, účinky a meze:** Šest odpovídajících klíčů; počty musí být int nebo null/chybějící, důvod String?. Defaults jako konstruktor. Hodnota3 při chybějícím min_protocols je klientský fallback, ne nové měření.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-235e7539ddea31ab"></a>
### `DelayedAbsorptionInfo`

**ID:** `SYMBOL-235e7539ddea31ab` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:312`

```dart
class DelayedAbsorptionInfo
```

Spojuje výsledný stav, měření, ruční deklaraci a kontext čísla druhé dávky.

**Vstupy, výsledek, účinky a meze:** Neměnný nosič všech polí odpovědi. Výsledné detected/suggestedDelayMin mohou odrážet ruční údaj, measured zachovává měření. Počet jednotek, basis, násobek porce, počet vzorků a varování dodává server. Model neurčuje klinickou vhodnost a sám nezapisuje žádnou událost.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-48029f94de0d0b9b"></a>
### `DelayedAbsorptionInfo.new`

**ID:** `SYMBOL-48029f94de0d0b9b` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:371`

```dart
const DelayedAbsorptionInfo({
    this.detected = false,
    this.frequency,
    this.avgSecondDose,
    this.suggestedDelayMin,
    this.source,
    this.status = DelayedAbsorptionStatus.unknown,
    this.needsUserDecision = false,
    this.declared,
    this.measured,
    this.transparency = const SecondRiseTransparency(),
    this.secondDoseBasis,
    this.avgSecondDosePerPortion,
    this.secondDosePortionMultiplier,
    this.secondDoseMeasuredPortionRange,
    this.secondDoseSampleCount = 0,
    this.secondDoseUsualMax,
    this.secondDoseAboveUsualMax = false,
    this.secondDoseTddAvg,
    this.secondDoseAboveTdd40 = false,
  })
```

Vytvoří výsledný pohled s kompatibilními defaults pro chybějící data.

**Vstupy, výsledek, účinky a meze:** detected/needsUserDecision/varování=false, status=unknown, sampleCount0, transparency prázdný výchozí objekt; ostatní volitelná pole null. Přímý konstruktor nekontroluje soulad polí, rozsah čísel ani délku measuredRange.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-d1d184d1dddb8d27"></a>
### `DelayedAbsorptionInfo.isConflict`

**ID:** `SYMBOL-d1d184d1dddb8d27` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:393`

```dart
bool get isConflict
```

Rozpozná dva známé stavy rozporu ručního zadání a měření.

**Vstupy, výsledek, účinky a meze:** True pouze pro conflict_timing nebo conflict_presence. Nezávisí na needsUserDecision, takže již potvrzený rozpor může stále být konfliktem. Žádný nový časový výpočet.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-f3c610688d69060e"></a>
### `DelayedAbsorptionInfo.hasDeclaration`

**ID:** `SYMBOL-f3c610688d69060e` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:397`

```dart
bool get hasDeclaration
```

Rozliší skutečné vyjádření uživatele od nepřítomnosti deklarace.

**Vstupy, výsledek, účinky a meze:** True právě když declared?.hasSecondRise není null; vědomé false se tedy počítá. Samotný čas v objektu bez hasSecondRise nestačí. Používá detail pro nabídku Zrušit moje zadání.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-5c249a131a9cd3be"></a>
### `DelayedAbsorptionInfo.fromJson`

**ID:** `SYMBOL-5c249a131a9cd3be` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:400`

```dart
factory DelayedAbsorptionInfo.fromJson(Map<String, dynamic> json)
```

Převede kompletní serverový slovník na výsledný model s podporou chybějících novějších polí.

**Vstupy, výsledek, účinky a meze:** Top-level booleany a integer pole se přímo přetypují, num se mění na double. Vnořené declared/measured/transparency se čtou pouze při Map<String,dynamic>, jiné kontejnery se považují za nepřítomné. Chybějící/null hodnoty používají defaults, neznámé klíče se ignorují. Typová chyba uvnitř platného objektu propaguje TypeError. suggestedDelayMin čte suggested_notification_delay_min. Neověřuje věcnou konzistenci odpovědi ani finite čísel.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-0989ac05c53e3466"></a>
### `DelayedAbsorptionInfo._range`

**ID:** `SYMBOL-0989ac05c53e3466` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:440`

```dart
static List<double>? _range(Object? raw)
```

Odmítne neúplný tvar dvojice naměřených poměrů porce.

**Vstupy, výsledek, účinky a meze:** Object? musí být List délky 2, obě položky num; pak jsou převedeny na double. Jiný tvar/null/řetězce vrací null. Pořadí, kladnost a konečnost se nevalidují; [2,1] i záporná dvojice projdou. Volá fromJson; jeho kontrola tvaru se nevztahuje na přímý konstruktor.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-a51135bbaec59d32"></a>
### `DelayedAbsorptionInfo._range.@map:1`

**ID:** `SYMBOL-a51135bbaec59d32` · **Umístění:** `mobile/lib/data/models/delayed_absorption.dart:443`

```dart
(e)
```

Normalizuje jednu číselnou položku dvojice rozsahu na double.

**Vstupy, výsledek, účinky a meze:** Spouští se po whereType\<num>, takže řetězec se nepřevádí. Num.toDouble zachová i neplatné oborové hodnoty; úplnost dvojice rozhoduje okolní _range.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

## Modul `mobile/lib/data/remote/delayed_absorption_api_client.dart`

<a id="symbol-f84d8662aad67a94"></a>
### `DelayedAbsorptionApiClient`

**ID:** `SYMBOL-f84d8662aad67a94` · **Umístění:** `mobile/lib/data/remote/delayed_absorption_api_client.dart:5`

```dart
class DelayedAbsorptionApiClient
```

Zajišťuje čtení výsledného pozdního vzestupu a zápis ruční deklarace pro jednu serverovou položku katalogu.

**Vstupy, výsledek, účinky a meze:** Drží injektovaný Dio, který vlastní síťovou konfiguraci a autorizaci. Tento wrapper nepíše do Driftu, netvoří offline frontu ani vlastní retry. Čtení používají detail a připomínka, zápis karta detailu. Každou odpověď převádí přes DelayedAbsorptionInfo.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-75e33882840bd08e"></a>
### `DelayedAbsorptionApiClient.new`

**ID:** `SYMBOL-75e33882840bd08e` · **Umístění:** `mobile/lib/data/remote/delayed_absorption_api_client.dart:16`

```dart
DelayedAbsorptionApiClient({required this.dio})
```

Připojí klienta k existujícímu síťovému transportu.

**Vstupy, výsledek, účinky a meze:** Povinný Dio se uloží jako reference. Žádná nová síťová relace, přihlášení, timeout ani požadavek při konstrukci.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-03867973eed37797"></a>
### `DelayedAbsorptionApiClient._path`

**ID:** `SYMBOL-03867973eed37797` · **Umístění:** `mobile/lib/data/remote/delayed_absorption_api_client.dart:20`

```dart
static String _path(int mealId)
```

Sestaví úplnou aplikační cestu pro pozdní vzestup katalogového jídla.

**Vstupy, výsledek, účinky a meze:** Int mealId je serverové meals.id, vloží se do /api/v1/meals/{id}/delayed-absorption. Helper neověřuje kladnost ani vlastnictví; musí je zajistit server. Volají get a set.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-93c3c12cb61b780d"></a>
### `DelayedAbsorptionApiClient.get`

**ID:** `SYMBOL-93c3c12cb61b780d` · **Umístění:** `mobile/lib/data/remote/delayed_absorption_api_client.dart:22`

```dart
Future<DelayedAbsorptionInfo> get(
    int mealId, {
    double? portions,
    Duration? timeout,
  })
```

Načte sladěný stav a volitelně předá kontext množství porce.

**Vstupy, výsledek, účinky a meze:** Povinný serverový ID; portions double? vloží jako query pouze při nenull. Nullable Duration timeout nastaví pouze receiveTimeout a sendTimeout, nikoli connectTimeout ani celkový deadline. Bez místní validace porce/ID. await Dio.get; data null→prázdný model, jinak fromJson. Síťové i typové chyby propaguje bez vlastního opakování. Detail volá bez porce, připomínka s aktuální porcí a vlastní další časovou pojistkou.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-25dd355e486bc1ad"></a>
### `DelayedAbsorptionApiClient.set`

**ID:** `SYMBOL-25dd355e486bc1ad` · **Umístění:** `mobile/lib/data/remote/delayed_absorption_api_client.dart:50`

```dart
Future<DelayedAbsorptionInfo> set(
    int mealId, {
    required bool? hasSecondRise,
    int? delayMin,
    bool acknowledgeMeasurement = false,
  })
```

Odešle ruční ano/ne, zrušení vyjádření nebo potvrzení přečteného měření.

**Vstupy, výsledek, účinky a meze:** PUT na stejnou cestu obsahuje vždy has_second_rise (bool? povinný argument), delay_min (int?, defaultnull) a acknowledge_measurement (defaultfalse). Explicitní null se nevynechává. Klient sám neodstraní delay při false ani nevaliduje 20–300min; server má vlastní pravidla. Vrací nově načtený model, nulové tělo→prázdný model. Nemá frontu ani vlastní retry, timeout či zámek souběhu; chyby propaguje.

**Souvislosti:** [Mobilní kontrakt](../../technika/pozdni-vzestup-mobilni-kontrakt.md) vysvětluje původ polí, textové větve a validaci. [Serverová karta](../../medicina/druha-davka.md) popisuje výpočet, [API katalogu](../../api/katalog-a-kategorie.md) vlastnictví a transakční hranice. Typy používají detail, karta návrhu a připomínka; dostupnost verzí uvádí [evidence vydání](../../zmeny/vydani.md).

**Přezkum 22. října 2026:** celý příslušný změněný zdroj porovnán s přesnou starší revizí. Předchozí identity a doklady zachovány; nové cílené kontroly textů a identity oddělené od původních algoritmických kontrol. [Rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-kratke-zmeny-20261022).
