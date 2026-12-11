# Automatické prostřiky: služba a nastavení

[Reference](../README.md) · [Technické souvislosti](../../technika/prostriky-pera.md) · [Návod per](../../uzivatel/inzulin-a-pera.md)

Všech 21 symbolů služby a ovladače. Služba vykonána s paměťovým DAO a nastavením, UI celý staticky a číselný formatter původní.

## Modul `mobile/lib/core/services/pen_auto_prime_service.dart`

<a id="symbol-7830944027d14a71"></a>
### `PenPrimeCandidate`

**ID:** `SYMBOL-7830944027d14a71` · **Umístění:** `mobile/lib/core/services/pen_auto_prime_service.dart:46`

```dart
class PenPrimeCandidate
```

Nese jeden záznam pro čisté rozpoznání prostřiku podle posloupnosti téhož pera.

**Vstupy, výsledek, účinky a meze:** Identita řádku/UUID, čas, množství U, dosavadní označení a příznak nového skenu. Neobsahuje zdroj, sériové číslo ani smazání; jejich filtr musí provést volající.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/prostriky-pera.md), [IOB](../../medicina/iob.md).

<a id="symbol-6860d8dfd59f0bc7"></a>
### `PenPrimeCandidate.new`

**ID:** `SYMBOL-6860d8dfd59f0bc7` · **Umístění:** `mobile/lib/core/services/pen_auto_prime_service.dart:49`

```dart
const PenPrimeCandidate({
    required this.localId,
    required this.localUuid,
    required this.timestamp,
    required this.amount,
    required this.isPrime,
    required this.isNew,
  })
```

Vytvoří neměnný vstup pravidla prostřiku.

**Vstupy, výsledek, účinky a meze:** Všech šest polí povinných. Nevaliduje konečnost množství, vzájemnou jedinečnost ID ani příslušnost ke stejnému peru. Konstrukce není zápis dávky.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/prostriky-pera.md), [IOB](../../medicina/iob.md).

<a id="symbol-0ed75b3b4412fdf8"></a>
### `AutoPrimeMarked`

**ID:** `SYMBOL-0ed75b3b4412fdf8` · **Umístění:** `mobile/lib/core/services/pen_auto_prime_service.dart:71`

```dart
class AutoPrimeMarked
```

Popisuje úspěšně označený místní řádek pro hlášku a možnost Vrátit.

**Vstupy, výsledek, účinky a meze:** Obsahuje lokální ID/UUID, idempotencyKey, U, čas, pero a zda záznam pocházel ze staršího skenu. Nemá vlastní operaci změny ani automatický rollback.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/prostriky-pera.md), [IOB](../../medicina/iob.md).

<a id="symbol-4f03e3dad9472c56"></a>
### `AutoPrimeMarked.new`

**ID:** `SYMBOL-4f03e3dad9472c56` · **Umístění:** `mobile/lib/core/services/pen_auto_prime_service.dart:75`

```dart
const AutoPrimeMarked({
    required this.localId,
    required this.localUuid,
    required this.idempotencyKey,
    required this.amount,
    required this.timestamp,
    required this.penSerial,
    required this.fromEarlierScan,
  })
```

Zachytí údaje označení po úspěchu DAO.

**Vstupy, výsledek, účinky a meze:** Povinné hodnoty přebírá z nalezeného řádku. fromEarlierScan rozlišuje dodatečně posouzený poslední záznam předchozího skenu, ne stáří vzhledem k hodinám.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/prostriky-pera.md), [IOB](../../medicina/iob.md).

<a id="symbol-8a5701bafe990840"></a>
### `findAutoPrimeIds`

**ID:** `SYMBOL-8a5701bafe990840` · **Umístění:** `mobile/lib/core/services/pen_auto_prime_service.dart:101`

```dart
Set<int> findAutoPrimeIds({
  required List<PenPrimeCandidate> doses,
  required PenAutoPrimeSettings settings,
  Set<String> revertedUuids = const <String>{},
})
```

Najde malé záznamy následované nejbližším přísně pozdějším záznamem téhož pera v časovém okně.

**Vstupy, výsledek, účinky a meze:** Při vypnutém pravidle prázdná množina. Normalizuje nastavení, seřadí kopii, odmítne již označené, nekladné/nadlimitní a ručně vrácené kandidáty. Připouští toleranci 1e−6U. Aspoň jeden z dvojice musí být nový; rovný čas není následník, přesná hranice okna je povolena. Následník nemusí mít větší nebo kladné množství. Vrací localId, nic nezapisuje.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/prostriky-pera.md), [IOB](../../medicina/iob.md).

<a id="symbol-34ba8b3be3094553"></a>
### `findAutoPrimeIds.@sort:1`

**ID:** `SYMBOL-34ba8b3be3094553` · **Umístění:** `mobile/lib/core/services/pen_auto_prime_service.dart:111`

```dart
(a, b)
```

Seřadí pracovní kopii kandidátů od nejstaršího času.

**Vstupy, výsledek, účinky a meze:** Porovnává pouze timestamp; shodné časy nemají sekundární rozhodnutí podle novosti nebo ID. Původní seznam se nemění.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/prostriky-pera.md), [IOB](../../medicina/iob.md).

<a id="symbol-8c278852ad43f1f9"></a>
### `applyPenAutoPrime`

**ID:** `SYMBOL-8c278852ad43f1f9` · **Umístění:** `mobile/lib/core/services/pen_auto_prime_service.dart:138`

```dart
Future<List<AutoPrimeMarked>> applyPenAutoPrime({
  required InsulinDoseDao dao,
  required String penSerial,
  required PenAutoPrimeSettings settings,
  required Set<String> newIdempotencyKeys,
  Set<String> revertedUuids = const <String>{},
})
```

Načte okolí nových dávek jednoho pera a postupně označí nalezené prostřiky v DAO.

**Vstupy, výsledek, účinky a meze:** Vyžaduje zapnuté pravidlo, neprázdné pero a klíče skutečně vložených záznamů. Časový rozsah rozšíří o okno oběma směry; vyřadí smazané, jiné pero a zdroj jiný než novopen6. Výsledek obsahuje jen DAO změny s počtem>0. Výjimky propouští a celá série nemá společnou transakci: dřívější zápisy mohou zůstat i při pozdějším selhání.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/prostriky-pera.md), [IOB](../../medicina/iob.md).

<a id="symbol-ae57e687f210bec6"></a>
### `applyPenAutoPrime.@sort:1`

**ID:** `SYMBOL-ae57e687f210bec6` · **Umístění:** `mobile/lib/core/services/pen_auto_prime_service.dart:211`

```dart
(a, b)
```

Uspořádá úspěšná označení pro zobrazení od nejstaršího.

**Vstupy, výsledek, účinky a meze:** Porovnává timestamp výsledků, nikoli jejich lokální ID. Řazení probíhá až po dokončení všech jednotlivých DAO zápisů.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/prostriky-pera.md), [IOB](../../medicina/iob.md).

<a id="symbol-933c14cd65a8c4d9"></a>
### `applyAutoPrimeAfterScan`

**ID:** `SYMBOL-933c14cd65a8c4d9` · **Umístění:** `mobile/lib/core/services/pen_auto_prime_service.dart:215`

```dart
Future<List<AutoPrimeMarked>> applyAutoPrimeAfterScan({
  required InsulinDoseDao dao,
  required UserSettingsService settings,
  required List<InsulinDose> inserted,
})
```

Rozdělí nově vložené záznamy podle pera a použije nastavení i ochranu ručně vrácených značek.

**Vstupy, výsledek, účinky a meze:** Vstup je seznam InsulinDose skutečně vložených importem. Pro každý nenulový serial se zdrojem novopen6 získá nastavení a značky reverted, aplikuje pravidlo a uloží značky auto. Chybu označení zachytí po jednotlivých perech, chybu značky po řádku. Selhání nevrací rollback předchozích DAO změn; celkový seznam tak nemusí zahrnout dřívější změny neúspěšného pera.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/prostriky-pera.md), [IOB](../../medicina/iob.md).

<a id="symbol-463052e4424f1078"></a>
### `applyAutoPrimeAfterScan.@sort:1`

**ID:** `SYMBOL-463052e4424f1078` · **Umístění:** `mobile/lib/core/services/pen_auto_prime_service.dart:262`

```dart
(a, b)
```

Seřadí společný seznam úspěchů všech per časově.

**Vstupy, výsledek, účinky a meze:** Čas je jediný klíč; záznamy různých per se mohou promíchat pro následnou hlášku. Nemění uložené dávky.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/prostriky-pera.md), [IOB](../../medicina/iob.md).

<a id="symbol-3132d8daf780697a"></a>
### `undoAutoPrime`

**ID:** `SYMBOL-3132d8daf780697a` · **Umístění:** `mobile/lib/core/services/pen_auto_prime_service.dart:266`

```dart
Future<bool> undoAutoPrime({
  required InsulinDoseDao dao,
  required UserSettingsService settings,
  required AutoPrimeMarked mark,
})
```

Vrátí označený řádek do běžných dávek a zkusí uložit ochrannou značku proti opakování.

**Vstupy, výsledek, účinky a meze:** Nejprve DAO isPrime=false; jeho výjimka se propouští. Poté značka reverted podle UUID, i když DAO vrátilo 0; chyba značky se zachytí. True znamená počet změněných řádků>0, nikoli potvrzenou trvalou ochranu před dalším automatickým označením.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/prostriky-pera.md), [IOB](../../medicina/iob.md).

<a id="symbol-7b252f177ffa8b86"></a>
### `recordManualPrimeChange`

**ID:** `SYMBOL-7b252f177ffa8b86` · **Umístění:** `mobile/lib/core/services/pen_auto_prime_service.dart:282`

```dart
Future<void> recordManualPrimeChange({
  required UserSettingsService settings,
  required String localUuid,
  required bool wasPrime,
  required bool isPrime,
})
```

Sjednotí doprovodnou značku po ruční změně v historii.

**Vstupy, výsledek, účinky a meze:** Při shodném starém/novém isPrime nic. Ruční označení smaže značku auto/reverted, odznačení nastaví reverted. Chyby úložiště zachytí; samotný DAO příznak tato funkce nemění.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/prostriky-pera.md), [IOB](../../medicina/iob.md).

## Modul `mobile/lib/presentation/pages/insulin/pen_auto_prime_section.dart`

<a id="symbol-9e6c74465f432588"></a>
### `PenAutoPrimeSection`

**ID:** `SYMBOL-9e6c74465f432588` · **Umístění:** `mobile/lib/presentation/pages/insulin/pen_auto_prime_section.dart:6`

```dart
class PenAutoPrimeSection
```

Bezstavový ovladač upravuje návrh automatického rozpoznání prostřiku v dialogu pera.

**Vstupy, výsledek, účinky a meze:** Přijímá hodnotu a callback. Neprovádí DAO zápis ani persistenci; nadřazený dialog ukládá až po potvrzení. Zobrazení používá normalizovanou kopii nastavení.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/prostriky-pera.md), [IOB](../../medicina/iob.md).

<a id="symbol-ee6585d474736d55"></a>
### `PenAutoPrimeSection.new`

**ID:** `SYMBOL-ee6585d474736d55` · **Umístění:** `mobile/lib/presentation/pages/insulin/pen_auto_prime_section.dart:14`

```dart
const PenAutoPrimeSection({
    super.key,
    required this.value,
    required this.onChanged,
  })
```

Převezme návrh pravidla prostřiku a způsob hlášení změny.

**Vstupy, výsledek, účinky a meze:** Povinné PenAutoPrimeSettings a onChanged, volitelný key. Hodnotu v konstrukci neopravuje ani neukládá.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/prostriky-pera.md), [IOB](../../medicina/iob.md).

<a id="symbol-3ae253a5ea180565"></a>
### `PenAutoPrimeSection._units`

**ID:** `SYMBOL-3ae253a5ea180565` · **Umístění:** `mobile/lib/presentation/pages/insulin/pen_auto_prime_section.dart:23`

```dart
static String _units(double u, String languageCode)
```

Formátuje limit prostřiku v U pro text ovladače.

**Vstupy, výsledek, účinky a meze:** Celé číslo bez desetinné části, jinak jedno místo. Přesné en ponechá tečku, ostatní jazyky ji nahradí čárkou. Vstup před použitím ve widgetu normalizuje datový typ.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/prostriky-pera.md), [IOB](../../medicina/iob.md).

<a id="symbol-74f862470503475b"></a>
### `PenAutoPrimeSection.build`

**ID:** `SYMBOL-74f862470503475b` · **Umístění:** `mobile/lib/presentation/pages/insulin/pen_auto_prime_section.dart:28`

```dart
Widget build(BuildContext context)
```

Zobrazí přepínač, vysvětlení a při zapnutí čtyři ovladače mezí.

**Vstupy, výsledek, účinky a meze:** Hodnota se normalizuje, limit je 0,5–4U po 0,5 a okno1–10min. Tlačítka na mezích jsou vypnutá; hláška vysvětluje vrácení. Potřebuje l10n a Theme; žádná skutečná klasifikace dávky zde neběží.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/prostriky-pera.md), [IOB](../../medicina/iob.md).

<a id="symbol-e650f2dadfb264df"></a>
### `PenAutoPrimeSection.build.@onChanged:1`

**ID:** `SYMBOL-e650f2dadfb264df` · **Umístění:** `mobile/lib/presentation/pages/insulin/pen_auto_prime_section.dart:47`

```dart
(on)
```

Ohlásí změnu zapnutí rozpoznávání prostřiku.

**Vstupy, výsledek, účinky a meze:** Pošle rodiči normalizovanou kopii s enabled=on. Limit a okno zachová; neoznačuje zpětně žádnou dávku.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/prostriky-pera.md), [IOB](../../medicina/iob.md).

<a id="symbol-12a4d8243976b2ff"></a>
### `PenAutoPrimeSection.build.@callback:1`

**ID:** `SYMBOL-12a4d8243976b2ff` · **Umístění:** `mobile/lib/presentation/pages/insulin/pen_auto_prime_section.dart:68`

```dart
()
```

Sníží maximální množství prostřiku o0,5U.

**Vstupy, výsledek, účinky a meze:** Z normalizované hodnoty odečte krok, použije clampMaxPrimeU a předá copyWith rodiči. Běžné UI callback zpřístupní pouze nad spodní mezí.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/prostriky-pera.md), [IOB](../../medicina/iob.md).

<a id="symbol-251c05b0a24c29a2"></a>
### `PenAutoPrimeSection.build.@callback:2`

**ID:** `SYMBOL-251c05b0a24c29a2` · **Umístění:** `mobile/lib/presentation/pages/insulin/pen_auto_prime_section.dart:87`

```dart
()
```

Zvýší maximální množství prostřiku o0,5U.

**Vstupy, výsledek, účinky a meze:** Přičte krok s oříznutím do povoleného rozsahu. Běžný ovladač není aktivní na 4U; přijatý návrh ještě není trvale uložené nastavení.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/prostriky-pera.md), [IOB](../../medicina/iob.md).

<a id="symbol-d7087608173448e8"></a>
### `PenAutoPrimeSection.build.@callback:3`

**ID:** `SYMBOL-d7087608173448e8` · **Umístění:** `mobile/lib/presentation/pages/insulin/pen_auto_prime_section.dart:107`

```dart
()
```

Zkrátí okno následného záznamu o jednu minutu.

**Vstupy, výsledek, účinky a meze:** CopyWith přebírá windowMinutes−1 z normalizované hodnoty. Ovladač dostupný pouze nad 1min; normalizace datového typu jistí návratový rozsah.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/prostriky-pera.md), [IOB](../../medicina/iob.md).

<a id="symbol-c883308f9ef2466e"></a>
### `PenAutoPrimeSection.build.@callback:4`

**ID:** `SYMBOL-c883308f9ef2466e` · **Umístění:** `mobile/lib/presentation/pages/insulin/pen_auto_prime_section.dart:123`

```dart
()
```

Prodlouží okno následného záznamu o jednu minutu.

**Vstupy, výsledek, účinky a meze:** CopyWith předá windowMinutes+1 rodiči. Ovladač dostupný pouze pod 10min; ostatní parametry se nemění.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/prostriky-pera.md), [IOB](../../medicina/iob.md).

