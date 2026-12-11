# Změny U4: texty, datum a import katalogu

[Reference](../README.md) · [Technický výklad](../../technika/zmeny-u4.md) · [Import](../../uzivatel/import-katalogu.md)

Šest samostatných helperů a čtyři stabilní odkazy do úplné reference katalogu. Okolní celé obrazovky tím nejsou významově pokryté. Platnost: současný kód, [doložené vydání](../../zmeny/vydani.md). [58 izolovaných kontrol](../../vyvoj/overeni-dokumentace.md#overeni-zmeny-u4) používá původní kód a výslovné náhrady; bez Flutter renderu a telefonu.

<a id="symbol-bbee05a3665402e2"></a>
### `textDneZdrojeDat`

**ID:** `SYMBOL-bbee05a3665402e2` · **Zdroj:** `mobile/lib/presentation/pages/health/health_hub_page.dart:23`

```dart
String textDneZdrojeDat(AppLocalizations l10n, DateTime? t)
```

Formátuje den posledních dat zdroje pro vysvětlení stavu stale ve Zdraví & wearables.

**Vstupy, výsledek, účinky a meze:** Vstupem je AppLocalizations a nullable DateTime. Null vrátí pomlčku, jinak předá day/month do sensorStatusDayMonth: CS/SK „6. 9.“, EN „6/9“. Neprovádí toLocal, neuvádí rok ani čas. Čistý helper volaný _dateText a následně stavovou větví zdroje.

**Souvislosti a kontrola:** [U4](../../technika/zmeny-u4.md), [statistiky](../../medicina/statistiky.md) nebo [katalog](../../technika/katalog-a-kategorie.md) podle uvedeného účelu. Doklad pro tyto konkrétní větve je společný výše odkazovaný běh.

<a id="symbol-19c686ee26f535c9"></a>
### `textDatumCasuSenzoru`

**ID:** `SYMBOL-19c686ee26f535c9` · **Zdroj:** `mobile/lib/presentation/pages/cgm/sensor_session_card.dart:567`

```dart
String textDatumCasuSenzoru(AppLocalizations l10n, DateTime d)
```

Sjednocuje jazykový formát nasazení a konce senzoru v kartě a detailu Dexcomu.

**Vstupy, výsledek, účinky a meze:** Přijímá neprázdný DateTime a lokalizaci. Předá den, měsíc, rok a hodinu/minutu na dvě číslice do sensorDateTime. CS/SK „6. 9. 2026 08:05“, EN „6/9/2026 08:05“ (den před měsícem). Sám nemění časové pásmo; Dexcom wrapper výslovně volá toLocal, karta používá předaný čas. Žádný zápis ani výpočet životnosti.

**Souvislosti a kontrola:** [U4](../../technika/zmeny-u4.md), [statistiky](../../medicina/statistiky.md) nebo [katalog](../../technika/katalog-a-kategorie.md) podle uvedeného účelu. Doklad pro tyto konkrétní větve je společný výše odkazovaný běh.

<a id="symbol-db39aa747f104e9b"></a>
### `textDatumCasuSenzoru.two`

**ID:** `SYMBOL-db39aa747f104e9b` · **Zdroj:** `mobile/lib/presentation/pages/cgm/sensor_session_card.dart:572`

```dart
String two(int n)
```

Doplní vedoucí nulu před jednocifernou hodinou nebo minutou.

**Vstupy, výsledek, účinky a meze:** Lokální helper int → toString → padLeft(2, „0“). V běžném volání zpracovává hour/minute z DateTime. Delší číslo nezkracuje, libovolné jiné vstupy nevaliduje; bez vedlejšího účinku.

**Souvislosti a kontrola:** [U4](../../technika/zmeny-u4.md), [statistiky](../../medicina/statistiky.md) nebo [katalog](../../technika/katalog-a-kategorie.md) podle uvedeného účelu. Doklad pro tyto konkrétní větve je společný výše odkazovaný běh.

<a id="symbol-b61133985c8074c1"></a>
### `textZTohoPod39`

**ID:** `SYMBOL-b61133985c8074c1` · **Zdroj:** `mobile/lib/presentation/pages/insulin/insulin_statistics_page.dart:872`

```dart
String textZTohoPod39(CGMStats stats, [AppLocalizations? l10n])
```

Pojmenuje podíl pod 3,9 mmol/l, který se zobrazuje zvlášť pod pruhem osobního rozmezí.

**Vstupy, výsledek, účinky a meze:** Použije tbr1Percent na jednu desetinu a statsTirBelow39. Nepředaná lokalizace znamená češtinu. Podíl ani klinický práh nepřepočítává a tento údaj nesčítá se segmenty osobního cíle. V současném kódu repozitáře ([v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026), viz [evidence vydání](../../zmeny/vydani.md)) číslo tvoří `mmolText` s jazykem z lokalizace: v cs a sk čárka (`4,0 %`), v en tečka; bez předané lokalizace čeština, tedy čárka. Vydané APK 1.41.0+55 používá tečku.

**Souvislosti a kontrola:** [U4](../../technika/zmeny-u4.md), [statistiky](../../medicina/statistiky.md) nebo [katalog](../../technika/katalog-a-kategorie.md) podle uvedeného účelu. Doklad pro tyto konkrétní větve je společný výše odkazovaný běh.

<a id="symbol-142444f669f0a46c"></a>
### `isfBlokPopisek`

**ID:** `SYMBOL-142444f669f0a46c` · **Zdroj:** `mobile/lib/presentation/pages/insulin/insulin_statistics_page.dart:1455`

```dart
String isfBlokPopisek(AppLocalizations l10n, String blok)
```

Přeloží serverový klíč denního bloku odhadu ISF do popisku karty.

**Vstupy, výsledek, účinky a meze:** rano/odpoledne/vecer/noc mapuje na čtyři ARB řetězce. Neznámý klíč vrátí beze změny. Karta používá pevné pořadí 6–12, 12–18, 18–24 a 0–6 hodin; helper nevypočítává ISF ani neurčuje blok jednotlivé dávky.

**Souvislosti a kontrola:** [U4](../../technika/zmeny-u4.md), [statistiky](../../medicina/statistiky.md) nebo [katalog](../../technika/katalog-a-kategorie.md) podle uvedeného účelu. Doklad pro tyto konkrétní větve je společný výše odkazovaný běh.

<a id="symbol-7620f319f6514062"></a>
### `isfSpolehlivostPopisek`

**ID:** `SYMBOL-7620f319f6514062` · **Zdroj:** `mobile/lib/presentation/pages/insulin/insulin_statistics_page.dart:1468`

```dart
String isfSpolehlivostPopisek(AppLocalizations l10n, String? conf)
```

Přeloží již obdrženou slovní spolehlivost odhadu ISF.

**Vstupy, výsledek, účinky a meze:** high/medium/low převede do ARB; null a neznámá hodnota dávají prázdný text. Neodhaduje spolehlivost z dat. Barvu odděleně volí ISFCard._row; prázdný text se nesmí považovat za potvrzenou nízkou spolehlivost.

**Souvislosti a kontrola:** [U4](../../technika/zmeny-u4.md), [statistiky](../../medicina/statistiky.md) nebo [katalog](../../technika/katalog-a-kategorie.md) podle uvedeného účelu. Doklad pro tyto konkrétní větve je společný výše odkazovaný běh.

<a id="symbol-957a7d2214177769"></a>

### nacistJsonText

Aktuální úplná karta je v [referenci formátu katalogu](katalog-format.md#symbol-957a7d2214177769).

<a id="symbol-05ca752f9b73fb7b"></a>

### vytahnoutJsonZTextu

Aktuální úplná karta je v [referenci formátu katalogu](katalog-format.md#symbol-05ca752f9b73fb7b).

<a id="symbol-427d3df52450576a"></a>

### jeOdhadAi

Aktuální úplná karta je v [referenci formátu katalogu](katalog-format.md#symbol-427d3df52450576a).

<a id="symbol-354cac35ac5fc037"></a>

### varovaniPolozky

Aktuální úplná karta je v [referenci formátu katalogu](katalog-format.md#symbol-354cac35ac5fc037).
