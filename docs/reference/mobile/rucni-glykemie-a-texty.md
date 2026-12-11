# Ruční glykémie v Deníku a lokalizované pomocníky

[Reference](../README.md) · [Návod](../../uzivatel/rucni-glykemie-v-deniku.md) · [Platnost a vydání](../../zmeny/vydani.md)

Vybrané nově přidané symboly U3 v APK 1.26.0+36 s doloženým sestavením a hlášením instalace. Výpis není referencí celých uvedených stránek ani celého DAO. Výběr měření a vykreslení byly ověřeny čtením kódu; čisté textové pomocníky byly vykonány se skutečnými těly překladů CS/EN/SK v rámci 53 kontrol. Volání Flutter, Drift a fyzická interakce nebyly vykonány.

## Ruční glykémie — úplná reference DAO

Tři dosavadní symboly nyní patří do úplné reference všech 55 definic místního úložiště. Původní záložky zůstávají funkční.

<a id="symbol-be3a5df8cddde828"></a>

[GlucoseReadingDao.getManualByTimeRange](glykemie-dao.md#symbol-be3a5df8cddde828)

<a id="symbol-fc9f735501d39f62"></a>

[GlucoseReadingDao.getManualByTimeRange.@where:1](glykemie-dao.md#symbol-fc9f735501d39f62)

<a id="symbol-2551705e7b53d871"></a>

[GlucoseReadingDao.getManualByTimeRange.@callback:1](glykemie-dao.md#symbol-2551705e7b53d871)

## Deník — úplná současná reference

[Tematický rozcestník všech 208 definic](denik.md). Zachované vstupy starších odkazů:

<a id="symbol-bde2fb9fb9eb9f7a"></a>

- [`textCasovaniDavkyUJidla`](denik-helpery.md#symbol-bde2fb9fb9eb9f7a).

<a id="symbol-37a83c732d07a552"></a>

- [`textTypuDavkyUJidla`](denik-helpery.md#symbol-37a83c732d07a552).

<a id="symbol-6c1b070414d865d6"></a>

- [`textRucniGlykemieInfo`](denik-rescue-a-glykemie.md#symbol-6c1b070414d865d6).

<a id="symbol-ad841c64d35d765f"></a>

- [`RucniGlykemieDlazdice`](denik-rescue-a-glykemie.md#symbol-ad841c64d35d765f).

<a id="symbol-338ac1a371220b81"></a>

- [`RucniGlykemieDlazdice.new`](denik-rescue-a-glykemie.md#symbol-338ac1a371220b81).

<a id="symbol-f4f498267cd71cd0"></a>

- [`RucniGlykemieDlazdice._info`](denik-rescue-a-glykemie.md#symbol-f4f498267cd71cd0).

<a id="symbol-579fd24e8b8f6372"></a>

- [`RucniGlykemieDlazdice.build`](denik-rescue-a-glykemie.md#symbol-579fd24e8b8f6372).

<a id="symbol-a9ed988a062c507b"></a>

- [`RucniGlykemieDlazdice.build.@onTap:1`](denik-rescue-a-glykemie.md#symbol-a9ed988a062c507b).

<a id="symbol-a6324b6637ee257c"></a>

- [`RucniGlykemieDlazdice.build.@onLongPress:1`](denik-rescue-a-glykemie.md#symbol-a6324b6637ee257c).


## `mobile/lib/presentation/pages/insulin/add_pen_wizard_page.dart` — vybrané symboly

<a id="symbol-532863f7315aa95f"></a>

### `AddPenThresholdHint`

Identita `SYMBOL-532863f7315aa95f`.

```dart
enum AddPenThresholdHint
```

Výčet dvou důvodů nápovědy u doporučení nízkého stavu náplně pera: lowData a error. null v okolním stavu znamená bez nápovědy.

**Účinky, chyby a čas:** Uchovává důvod, nikoli již přeloženou větu. Změna jazyka tak může při dalším build přeložit současný stav znovu.

**Návaznosti a ověření:** _recommendThreshold nastaví důvod po úspěchu bez použitelné hodnoty či po chybě. Nejde o novou dávkovou matematiku.

<a id="symbol-d4f01be815c0714a"></a>

### `addPenThresholdHintText`

Identita `SYMBOL-d4f01be815c0714a`.

```dart
String? addPenThresholdHintText(
  AppLocalizations l10n,
  AddPenThresholdHint? hint,
)
```

Pro předané AppLocalizations a nullable důvod vrátí odpovídající String nebo null.

**Účinky, chyby a čas:** Čistá delegace do aktuálního jazyka; neprovádí doporučení hodnoty, síť ani změnu pole.

**Návaznosti a ověření:** Volá helperText vstupního pole v průvodci perem při build. Ověřeny všechny tři větve pro CS/EN/SK.

## `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart` — vybrané symboly

<a id="symbol-d773f5fc72428bdc"></a>
### `textDneNasazeniSenzoru`

**ID:** `SYMBOL-d773f5fc72428bdc`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/sensor_status_card.dart:58`.

Lokalizuje den nasazení senzoru.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-zivotnost-senzoru.md#symbol-d773f5fc72428bdc).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
## `mobile/lib/presentation/pages/insulin/insulin_statistics_page.dart` — vybrané symboly

<a id="symbol-52bae3ecea6265a9"></a>

### `tirBarStatistik`

Identita `SYMBOL-52bae3ecea6265a9`.

```dart
TirBar tirBarStatistik(
  CGMStats stats,
  double? titrPercent,
  AppLocalizations l10n,
)
```

Sestaví TirBar z existujících procent: inPct=tirPercent, lowPct=belowTargetForBar, highPct=tar1Percent a nullable titrPct. Předá lokalizované slovní popisky bez čísel.

**Účinky, chyby a čas:** Nemění vstupní metriky ani jejich klinické hranice; procenta do legendy doplňuje TirBar sám. Prázdné TITR zůstává null.

**Návaznosti a ověření:** Volá _TIRBarWidget.build. Karta je ověřena čtením obou stran; zdejší izolované kontroly neobsahují vykreslení TirBar.



**Aktualizace U4, 11. října 2026:** změny zdroje jsou srovnané s předchozím snímkem. Nové izolované kontroly pokrývají vybrané textové a datumové funkce; starší běhy zůstávají důkazem původní revize. Nejde o nové vykonání celých obrazovek. [Souvislosti U4](../../technika/zmeny-u4.md).
