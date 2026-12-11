# Reference testů obrazovek jídla a nabídky plus

[Reference](../README.md) · [Vrstvy testů](../../vyvoj/testy-jidla-a-prihlaseni.md)

101 vlastních definic a callbacků:71 v testech jídla a30 v testech nabídky plus. Statický významový přezkum. Tato publikace nepřidává úspěšný widgetový běh, screenshot ani klinické ověření.


**Současná platnost dotčených částí:** MainScaffold, FabAkceSheet a oba U8/U10 testové zdroje porovnány podle celých AST23. října. Devět inline obsluh se přesunulo do společné factory a čtyř obsluh rámce; jejich historické odkazy níže vedou na současný význam. Starší širší sady se neopakovaly. [29 nových kontrol a přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fab-definice-20261023). Další moduly případně uvedené na této stránce tím nejsou nově převzaté.

## Modul `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart`

<a id="symbol-41bf25d2152f5e10"></a>
### `_FakeZapis`

**ID:** `SYMBOL-41bf25d2152f5e10` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:61`

```dart
class _FakeZapis
```

Zachytí požadavky obrazovek na uložení jídla.

**Vstupy, výsledek, účinky a meze:** Dva seznamy drží ruční a AI vstupy; přednastavený výsledek má uuid-1 a neukladano. Žádná DB, fronta nebo server se v této náhradě nemění.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-30199aee919bc634"></a>
### `_FakeZapis.zapsatRucne`

**ID:** `SYMBOL-30199aee919bc634` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:69`

```dart
Future<VysledekZapisuJidla> zapsatRucne(
    RychleJidlo jidlo, {
    required bool doKatalogu,
  })
```

Zaznamená ruční jídlo a volbu katalogu.

**Vstupy, výsledek, účinky a meze:** Přidá dvojici jidlo/doKatalogu a vrátí současný vysledek. Nevynucuje validaci a vždy dokončí bez chyby.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-6d3cdd8c7ac2af95"></a>
### `_FakeZapis.zapsatZAi`

**ID:** `SYMBOL-6d3cdd8c7ac2af95` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:78`

```dart
Future<VysledekZapisuJidla> zapsatZAi(
    RychleJidlo jidlo, {
    PolozkaKatalogu? polozkaKatalogu,
  })
```

Zaznamená AI jídlo a volitelnou předlohu.

**Vstupy, výsledek, účinky a meze:** Přidá dvojici jidlo/polozkaKatalogu a vrátí vysledek; neprovádí import ani transakci.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-365fbfdc2268ca90"></a>
### `_FakeZapis.noSuchMethod`

**ID:** `SYMBOL-365fbfdc2268ca90` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:87`

```dart
dynamic noSuchMethod(Invocation invocation)
```

Propustí nepodporované volání na výchozí Object obsluhu.

**Vstupy, výsledek, účinky a meze:** Invocation předá super.noSuchMethod. Neočekávaná metoda tak není tiše úspěšná; obvykle skončí NoSuchMethodError.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-89c7e108e0c9b73b"></a>
### `_FakeSiwc`

**ID:** `SYMBOL-89c7e108e0c9b73b` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:91`

```dart
class _FakeSiwc
```

Nahradí stav přihlášení ChatGPT a nastavení asistenta.

**Vstupy, výsledek, účinky a meze:** Drží jednu pevnou hodnotu stavu; uvítání předstírá již zobrazené, web search zapnutý. Neprovádí OAuth, secure storage ani síť.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-e93410feba844524"></a>
### `_FakeSiwc.new`

**ID:** `SYMBOL-e93410feba844524` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:92`

```dart
_FakeSiwc(this.stavHodnota)
```

Uloží stav dodaný scénářem.

**Vstupy, výsledek, účinky a meze:** Konstruktor přijme stavHodnota do final pole bez kopie nebo validace.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-fcacbe95d767d959"></a>
### `_FakeSiwc.stav`

**ID:** `SYMBOL-fcacbe95d767d959` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:96`

```dart
Future<SiwcStav> stav()
```

Vrátí pevný stav přihlášení.

**Vstupy, výsledek, účinky a meze:** Asynchronně vrací stavHodnota; změnu účtu během dotazu tato náhrada neřeší.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-c4ec001c9378c202"></a>
### `_FakeSiwc.nastaveniAsistenta`

**ID:** `SYMBOL-c4ec001c9378c202` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:99`

```dart
Future<SiwcNastaveniAsistenta?> nastaveniAsistenta()
```

Vrátí pevné nastavení pro testovou obrazovku.

**Vstupy, výsledek, účinky a meze:** WebSearch ano a uvitaniZobrazeno True; žádné načítání skutečných preferencí.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-4f20ce7cb3bd27cd"></a>
### `_FakeSiwc.ulozitNastaveniAsistenta`

**ID:** `SYMBOL-4f20ce7cb3bd27cd` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:103`

```dart
Future<void> ulozitNastaveniAsistenta({
    String? model,
    bool smazatModel = false,
    String? webSearch,
    bool? uvitaniZobrazeno,
  })
```

Pohltí změnu nastavení bez zápisu.

**Vstupy, výsledek, účinky a meze:** Volitelné model, smazatModel, webSearch a uvitaniZobrazeno ignoruje. Následné čtení tedy stále vrací původní pevnou konfiguraci.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-8ab3564c6e935446"></a>
### `_FakeSiwc.noSuchMethod`

**ID:** `SYMBOL-8ab3564c6e935446` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:111`

```dart
dynamic noSuchMethod(Invocation invocation)
```

Odmítne nepodporovanou část rozhraní obvyklou chybou.

**Vstupy, výsledek, účinky a meze:** Předá Invocation super.noSuchMethod; nedoplňuje další chování služby.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-22562d839064d55d"></a>
### `_FakeAsistent`

**ID:** `SYMBOL-22562d839064d55d` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:115`

```dart
class _FakeAsistent
```

Zastoupí asistenta jednou připravenou odpovědí.

**Vstupy, výsledek, účinky a meze:** Uchovává odpoved, texty dotazů, předané seznamy názvů a počet starých katalogových volání. Není to AI ani streamující transport.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-896e47deb4536b00"></a>
### `_FakeAsistent.new`

**ID:** `SYMBOL-896e47deb4536b00` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:116`

```dart
_FakeAsistent(this.odpoved)
```

Nastaví odpověď scénáře.

**Vstupy, výsledek, účinky a meze:** Přijme AsistentOdpoved; mutable pole lze později změnit, ale testy běžně vracejí stále tutéž hodnotu.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-e4b10609bdac2475"></a>
### `_FakeAsistent.zeptatSeSNazvyKatalogu`

**ID:** `SYMBOL-e4b10609bdac2475` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:123`

```dart
Future<AsistentOdpoved> zeptatSeSNazvyKatalogu(
    String text, {
    required List<String> nazvyKatalogu,
    AsistentFotka? fotka,
    List<AsistentTah> historie = const <AsistentTah>[],
    ZruseniDotazu? zruseni,
    void Function(String text)? priTextu,
  })
```

Zachytí text a názvy předané z toku jídla.

**Vstupy, výsledek, účinky a meze:** Uloží text a referenci seznamu nazvyKatalogu, vrátí odpoved. Fotku, historii, zrušení i priTextu ignoruje; fotografie a streaming tím nejsou otestované.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-8500749581f137d5"></a>
### `_FakeAsistent.zeptatSe`

**ID:** `SYMBOL-8500749581f137d5` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:137`

```dart
Future<AsistentOdpoved> zeptatSe(
    String text, {
    List<AsistentTah> historie = const <AsistentTah>[],
    ZruseniDotazu? zruseni,
    void Function(String text)? priTextu,
  })
```

Započte použití původní katalogové cesty.

**Vstupy, výsledek, účinky a meze:** Zvýší katalogovych a vrátí odpoved; text do dotazy zde nepřidává. Testy nového toku očekávají, že tato metoda nebude použita.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-c69b703279345ad1"></a>
### `_FakeAsistent.zbyvaDotazu`

**ID:** `SYMBOL-c69b703279345ad1` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:148`

```dart
Future<int> zbyvaDotazu()
```

Předstírá plný počet dostupných dotazů.

**Vstupy, výsledek, účinky a meze:** Vždy AsistentKonstanty.maxDotazu. Nečerpá limit a neověřuje časové okno.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-be2e0689d82e21bf"></a>
### `_FakeAsistent.casDoDalsihoDotazu`

**ID:** `SYMBOL-be2e0689d82e21bf` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:151`

```dart
Future<Duration?> casDoDalsihoDotazu()
```

Předstírá absenci čekací doby.

**Vstupy, výsledek, účinky a meze:** Vrací null. Vyčerpaný limit tyto scénáře nepokrývají.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-61d004af5afc9c32"></a>
### `_FakeAsistent.noSuchMethod`

**ID:** `SYMBOL-61d004af5afc9c32` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:154`

```dart
dynamic noSuchMethod(Invocation invocation)
```

Propustí nepodporované volání k výchozí chybě.

**Vstupy, výsledek, účinky a meze:** Super.noSuchMethod nad Invocation, bez další náhrady asistenta.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-f267c6edb346360e"></a>
### `_MockBolusApi`

**ID:** `SYMBOL-f267c6edb346360e` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:158`

```dart
class _MockBolusApi
```

Poskytne mocktail implementaci rozhraní kalkulačky.

**Vstupy, výsledek, účinky a meze:** Prázdný Mock. V testu značky AI nejsou nakonfigurované skutečné výpočtové odpovědi; nelze z něj odvodit provedení /suggest.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-61008e7bf4ff2530"></a>
### `_obalka`

**ID:** `SYMBOL-61008e7bf4ff2530` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:164`

```dart
Map<String, Object?> _obalka(List<Map<String, Object?>> items)
```

Vytvoří syntetický dokument katalogového formátu.

**Vstupy, výsledek, účinky a meze:** List items vloží pod současný format/version. Nevaliduje položky.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-a959c5500e4bdefe"></a>
### `_navrh`

**ID:** `SYMBOL-a959c5500e4bdefe` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:170`

```dart
AsistentNavrh _navrh(List<Map<String, Object?>> items)
```

Vytvoří návrh z předaných syntetických položek.

**Vstupy, výsledek, účinky a meze:** Použije _obalka a oba počty nastaví na items.length, i když některá položka může být neplatná. Následná kontrolní stránka validuje skutečné řádky sama.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-23250354850b7154"></a>
### `_jidlo`

**ID:** `SYMBOL-23250354850b7154` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:181`

```dart
MealEntity _jidlo(int id, String nazev)
```

Připraví katalogovou entitu pro hledání a předvýběr.

**Vstupy, výsledek, účinky a meze:** id/nazev, serverId=id+100, 1 porce, 60 g, bez oblíbenosti. Nevytváří skutečný katalogový záznam.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-8f2b00fd0bea7dbb"></a>
### `_wrap`

**ID:** `SYMBOL-8f2b00fd0bea7dbb` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:191`

```dart
Widget _wrap(Widget home)
```

Obalí zkoušený widget českou aplikací.

**Vstupy, výsledek, účinky a meze:** MaterialApp s lokalizačními delegáty a home. Neinstaluje produkční router, přihlášení ani celé dependency injection.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-4efccffcedb75924"></a>
### `_cs`

**ID:** `SYMBOL-4efccffcedb75924` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:198`

```dart
AppLocalizations _cs()
```

Získá české lokalizace pro očekávání.

**Vstupy, výsledek, účinky a meze:** lookupAppLocalizations Locale cs; test porovnává s aktuálními překlady, nikoli nezávislou referenční kopií.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-7e7004988b8b1625"></a>
### `_pumpPar`

**ID:** `SYMBOL-7e7004988b8b1625` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:200`

```dart
Future<void> _pumpPar(WidgetTester tester, [int n = 6])
```

Posune testový čas omezeným počtem snímků.

**Vstupy, výsledek, účinky a meze:** Výchozích šest pump po 60 ms; volitelné n. Nepoužívá pumpAndSettle kvůli spinnerům. Nezaručuje doběhnutí libovolně dlouhé asynchronní operace.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-44acd4abedcd7dc7"></a>
### `_klepnout`

**ID:** `SYMBOL-44acd4abedcd7dc7` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:207`

```dart
Future<void> _klepnout(WidgetTester tester, Key key)
```

Zviditelní prvek podle klíče a provede klepnutí.

**Vstupy, výsledek, účinky a meze:** EnsureVisible, pump, tap a _pumpPar. Chybějící či nejednoznačný finder může test ukončit; neprovádí obecný retry.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-5ff8568d2377f905"></a>
### `_Karty`

**ID:** `SYMBOL-5ff8568d2377f905` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:214`

```dart
class _Karty
```

Uchová vstupy požadovaných karet dávky.

**Vstupy, výsledek, účinky a meze:** List otevrene slouží kontrole předání. Skutečná karta se zde neotevírá a dávka se nepočítá.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-77a189357b8f0537"></a>
### `_Karty.otevrit`

**ID:** `SYMBOL-77a189357b8f0537` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:217`

```dart
Future<void> otevrit(BuildContext c, VstupKartyRychlehoJidla v)
```

Zachytí jeden požadavek na kartu.

**Vstupy, výsledek, účinky a meze:** BuildContext ignoruje, VstupKartyRychlehoJidla přidá do seznamu a dokončí Future.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-fdc5a4434cceb750"></a>
### `main`

**ID:** `SYMBOL-fdc5a4434cceb750` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:221`

```dart
void main()
```

Zaregistruje čtyři widgetové skupiny a dvě zdrojové kontroly.

**Vstupy, výsledek, účinky a meze:** Inicializuje test binding. Skupiny sdílejí syntetické helpery; nejsou telefonním průchodem celé aplikace.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-d6ecb0b3a7a4d5d0"></a>
### `main.@group:1`

**ID:** `SYMBOL-d6ecb0b3a7a4d5d0` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:225`

```dart
()
```

Seskupí devět kontrol potvrzení AI odhadu.

**Vstupy, výsledek, účinky a meze:** Testuje součet, porci, katalog, chyby, odhad fotografie a brány nabídky dávky. Writer a otevření karty jsou náhrady.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-256ad3a8dcb95af5"></a>
### `main.@group:1.pumpKontrola`

**ID:** `SYMBOL-256ad3a8dcb95af5` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:226`

```dart
Future<(_FakeZapis, _Karty)> pumpKontrola(
      WidgetTester tester, {
      List<Map<String, Object?>>? items,
      bool online = true,
      DateTime? ted,
      ZamerFotky? zamer,
    })
```

Postaví kontrolní stránku s řízenými závislostmi.

**Vstupy, výsledek, účinky a meze:** Tester, volitelné items/online/ted/zamer; vytvoří nový _FakeZapis a _Karty, čas jídla _start, aktuální čas výchozí +2 min. Po omezeném pump vrací obě náhrady pro asserty.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-cbdd23c54f21cb3e"></a>
### `main.@group:1.pumpKontrola.@jeOnline:1`

**ID:** `SYMBOL-cbdd23c54f21cb3e` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:242`

```dart
()
```

Vrátí dostupnost dodanou scénářem.

**Vstupy, výsledek, účinky a meze:** Uzavřený bool online; nejde o skutečnou kontrolu sítě.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-2eaf53f24f540a07"></a>
### `main.@group:1.pumpKontrola.@hodiny:1`

**ID:** `SYMBOL-2eaf53f24f540a07` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:243`

```dart
()
```

Dodá aktuální čas pro bránu stáří.

**Vstupy, výsledek, účinky a meze:** Vrací ted nebo _start+2 min. Čas jídla zůstává samostatně _start.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-c7f43eb915195161"></a>
### `main.@group:1.@testWidgets:1`

**ID:** `SYMBOL-c7f43eb915195161` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:252`

```dart
(tester)
```

Ověří, že bez potvrzení není zápis ani karta.

**Vstupy, výsledek, účinky a meze:** Po zobrazení očekává nadpis a 63 g, prázdné seznamy; po klepnutí Souhlasí po jednom zaznamenaném zápisu i kartě. Neověřuje fyzické uložení.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-65ab7a079d24ba34"></a>
### `main.@group:1.@testWidgets:2`

**ID:** `SYMBOL-65ab7a079d24ba34` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:267`

```dart
(tester)
```

Ověří přesné předání upravených 51 g.

**Vstupy, výsledek, účinky a meze:** Změní knedlíky ze 4 na 3, očekává 51 g. Karta i writer dostanou 51, čas začátku, UUID a složený název; AI příznak True a výchozí předloha pro katalog má také 51 g.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-962b70549e25cf92"></a>
### `main.@group:1.@testWidgets:3`

**ID:** `SYMBOL-962b70549e25cf92` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:292`

```dart
(tester)
```

Ověří možnost vypnout výchozí katalogovou předlohu.

**Vstupy, výsledek, účinky a meze:** Checkbox začíná True. Po vypnutí a potvrzení má zAi jediný záznam s null předlohou; katalogový import není volán, protože writer je náhrada.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-58340786197bf37f"></a>
### `main.@group:1.@testWidgets:4`

**ID:** `SYMBOL-58340786197bf37f` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:304`

```dart
(tester)
```

Ověří blokaci neznámých sacharidů a jejich vyřazení.

**Vstupy, výsledek, účinky a meze:** Zahrnuté pivo s null deaktivuje tlačítko a zobrazí důvod. Po vyřazení piva jde potvrdit 26 g rohlíku a právě jeden zápis/karta.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-d59029965272f033"></a>
### `main.@group:1.@testWidgets:5`

**ID:** `SYMBOL-d59029965272f033` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:326`

```dart
(tester)
```

Ověří blokaci nadlimitní porce.

**Vstupy, výsledek, účinky a meze:** Do druhé porce vloží 3000; tlačítko bez onPressed a oba seznamy prázdné. Neassertuje přesné chybové znění.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-1ba58124b169f798"></a>
### `main.@group:1.@testWidgets:6`

**ID:** `SYMBOL-1ba58124b169f798` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:341`

```dart
(tester)
```

Ověří vizuální značku odhadu pro talíř.

**Vstupy, výsledek, účinky a meze:** Předá pouze ZamerFotky.talir, očekává key a 63 g (odhad). Nepřipojuje fotografii ani neověřuje rozpoznání obrazu.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-83815ce25affe3a7"></a>
### `main.@group:1.@testWidgets:7`

**ID:** `SYMBOL-83815ce25affe3a7` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:348`

```dart
(tester)
```

Ověří uložení jídla bez nabídky karty při offline stavu.

**Vstupy, výsledek, účinky a meze:** OnlineFalse, potvrzení→jeden zápis, žádná karta a lokalizovaný důvod offline. Skutečná offline fronta se zde nepoužívá.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-872456cd0213d645"></a>
### `main.@group:1.@testWidgets:8`

**ID:** `SYMBOL-872456cd0213d645` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:357`

```dart
(tester)
```

Ověří potlačení karty pro 61 minut staré jídlo.

**Vstupy, výsledek, účinky a meze:** Hodiny _start+61 min, potvrzení; očekává žádnou kartu a text příliš starého jídla. Přesnou rovnost 60 min tento případ nezkouší.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-98aeab02cad3dca4"></a>
### `main.@group:1.@testWidgets:9`

**ID:** `SYMBOL-98aeab02cad3dca4` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:367`

```dart
(tester)
```

Ověří viditelný neplatný řádek vedle validního.

**Vstupy, výsledek, účinky a meze:** Název X a Banán 23g; očekává key chybného řádku, vysvětlení a součet 23g. Tento test neassertuje možnost potvrzení, takže samotný viditelný součet není důkaz jeho povolení.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-300e704431213fae"></a>
### `main.@group:2`

**ID:** `SYMBOL-300e704431213fae` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:382`

```dart
()
```

Seskupí čtyři případy ručního formuláře.

**Vstupy, výsledek, účinky a meze:** Validace sacharidů, výchozí jméno a katalog, mez porce a neplatné jméno.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-e7ad15cc30f8f013"></a>
### `main.@group:2.pumpRucne`

**ID:** `SYMBOL-e7ad15cc30f8f013` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:383`

```dart
Future<(_FakeZapis, _Karty)> pumpRucne(WidgetTester tester)
```

Postaví ruční stránku s pevným časem a náhradami.

**Vstupy, výsledek, účinky a meze:** Jídlo 12:30, nyní 12:31, online True; writer i karty se pouze zaznamenávají. Po pump vrací dvojici pro test.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-b49545c21a195f84"></a>
### `main.@group:2.pumpRucne.@jeOnline:1`

**ID:** `SYMBOL-b49545c21a195f84` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:391`

```dart
()
```

Předstírá dostupnost sítě ručního formuláře.

**Vstupy, výsledek, účinky a meze:** Vždy True; síťová brána se zde neověřuje.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-a703d2e0bd6dcfab"></a>
### `main.@group:2.pumpRucne.@hodiny:1`

**ID:** `SYMBOL-a703d2e0bd6dcfab` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:392`

```dart
()
```

Vrátí pevný čas minutu po jídle.

**Vstupy, výsledek, účinky a meze:** DateTime16.10.2026 12:31 bez explicitního UTC. Testy používají odpovídající lokální časové objekty.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-04643d4bdec8c027"></a>
### `main.@group:2.@testWidgets:1`

**ID:** `SYMBOL-04643d4bdec8c027` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:401`

```dart
(tester)
```

Ověří chybějící a příliš velké sacharidy.

**Vstupy, výsledek, účinky a meze:** Prázdné potvrzení musí ukázat chybu a žádný zápis/kartu; potom 600g chybu rozsahu a stále žádný zápis.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-f5c3424961413ba0"></a>
### `main.@group:2.@testWidgets:2`

**ID:** `SYMBOL-f5c3424961413ba0` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:415`

```dart
(tester)
```

Ověří českou čárku a výchozí ruční údaje.

**Vstupy, výsledek, účinky a meze:** 45,5→45.5 g, Jídlo 12:30, jedna porce, katalogFalse. Karta má stejný počet, AIFalse a původní čas; název testu 45 je zkrácený, skutečný vstup 45,5.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-4481791abddd022f"></a>
### `main.@group:2.@testWidgets:3`

**ID:** `SYMBOL-4481791abddd022f` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:435`

```dart
(tester)
```

Ověří odmítnutí porce 2500.

**Vstupy, výsledek, účinky a meze:** 30g sacharidů a porce 2500, po potvrzení writer prázdný. Neassertuje znění hlášky ani skutečnou serverovou 422.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-190d975b0de8e7fd"></a>
### `main.@group:2.@testWidgets:4`

**ID:** `SYMBOL-190d975b0de8e7fd` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:443`

```dart
(tester)
```

Ověří chybu názvu s ostrými závorkami.

**Vstupy, výsledek, účinky a meze:** Jméno a\<b> a30g; čeká u8ErrName a žádný zápis. Nejde o vyčerpávající bezpečnostní validaci názvů.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-330b5266e39fb1b4"></a>
### `main.@group:3`

**ID:** `SYMBOL-330b5266e39fb1b4` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:454`

```dart
()
```

Seskupí šest cest toku Jídlo s AI.

**Vstupy, výsledek, účinky a meze:** Náhrady přihlášení, katalogu, asistenta a otevření stránek. Po úvodním pump se hodiny posunou o3h, aby se ověřilo zachování startu.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-764c15fb3d20446a"></a>
### `main.@group:3.otevrit`

**ID:** `SYMBOL-764c15fb3d20446a` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:461`

```dart
Future<Object?> otevrit(BuildContext c, WidgetBuilder b)
```

Zachytí cílový widget místo navigace.

**Vstupy, výsledek, účinky a meze:** Zavolá WidgetBuilder s předaným kontextem, výsledek uloží do otevreno a vrátí připravené vratit. Cílový widget se nevloží do stromu ani nevykoná jeho lifecycle.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-37797e233ab96e3a"></a>
### `main.@group:3.@setUp:1`

**ID:** `SYMBOL-37797e233ab96e3a` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:466`

```dart
()
```

Resetuje záznam otevření a testové hodiny.

**Vstupy, výsledek, účinky a meze:** Prázdný seznam, vratit=null a ted=_start před každým případem skupiny.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-fb45232c08111fff"></a>
### `main.@group:3.pumpAi`

**ID:** `SYMBOL-fb45232c08111fff` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:472`

```dart
Future<_FakeAsistent> pumpAi(
      WidgetTester tester, {
      SiwcStav stav = const SiwcPrihlaseno(asistentPovolen: true),
      List<MealEntity> katalog = const <MealEntity>[],
      AsistentOdpoved? odpoved,
    })
```

Postaví vstup AI s výslovnými náhradami.

**Vstupy, výsledek, účinky a meze:** Volitelné stav/katalog/odpoved, výchozí přihlášený povolený asistent a návrh dvou položek. Dodá prázdné četnosti a zachytávač otevření. Po pump posune ted o3h a vrátí asistenta.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-95c4c3b8fadc9976"></a>
### `main.@group:3.pumpAi.@katalog:1`

**ID:** `SYMBOL-95c4c3b8fadc9976` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:487`

```dart
()
```

Vrátí katalog testu bez databáze.

**Vstupy, výsledek, účinky a meze:** Asynchronně vrátí zachycený list MealEntity. Neprovádí refresh ani kopii.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-c3b2450b491a7d26"></a>
### `main.@group:3.pumpAi.@poctyZaznamu:1`

**ID:** `SYMBOL-c3b2450b491a7d26` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:488`

```dart
()
```

Vrátí prázdné četnosti jídel.

**Vstupy, výsledek, účinky a meze:** Konstantní prázdná mapa; vliv historie na řazení tento widgetový nosič nepokrývá.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-e936e73fe0236f54"></a>
### `main.@group:3.pumpAi.@hodiny:1`

**ID:** `SYMBOL-e936e73fe0236f54` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:490`

```dart
()
```

Vrátí proměnný čas scénáře.

**Vstupy, výsledek, účinky a meze:** Uzavírá ted, který pumpAi později posune. Umožní odhalit pozdní zachycení času začátku.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-5cec666d7c4a4bf9"></a>
### `main.@group:3.napsatAOdeslat`

**ID:** `SYMBOL-5cec666d7c4a4bf9` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:499`

```dart
Future<void> napsatAOdeslat(WidgetTester tester, String text)
```

Vyplní text asistenta a stiskne odeslání.

**Vstupy, výsledek, účinky a meze:** Najde dvě pevné keys, enterText/tap a deset pump. Nepřidává fotografie nebo soubory.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-b2c1de26302ca21b"></a>
### `main.@group:3.@testWidgets:1`

**ID:** `SYMBOL-b2c1de26302ca21b` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:505`

```dart
(tester)
```

Ověří ruční cestu bez přihlášení ChatGPT.

**Vstupy, výsledek, účinky a meze:** SiwcNeprihlaseno, viditelný fallback; tap zachytí JidloBezKataloguPage s cas=_start. Její formulář v tomto testu neběží.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-6e9c1f3fe88c23aa"></a>
### `main.@group:3.@testWidgets:2`

**ID:** `SYMBOL-6e9c1f3fe88c23aa` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:517`

```dart
(tester)
```

Ověří odpověď AI, názvy katalogu a čas začátku.

**Vstupy, výsledek, účinky a meze:** KatalogGuláš a jiný dotaz; očekává nové dotazy, katalogovych0, seznam[Guláš] a KontrolaOdhaduAiPage s původním startem po posunu hodin. Neověřuje síťové tělo ani reálnou dobu odpovědi.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-2dbb5481e1256095"></a>
### `main.@group:3.@testWidgets:3`

**ID:** `SYMBOL-2dbb5481e1256095` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:533`

```dart
(tester)
```

Ověří přednost místní nabídky před AI.

**Vstupy, výsledek, účinky a meze:** Dotaz na svíčkovou v katalogu; použít položku 0 má otevřít QuickAddPage sID1 a startem, dotazyAI prázdné. QuickAdd není v tomto nosiči skutečně vykreslen.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-8e7ef6e693a4cc1b"></a>
### `main.@group:3.@testWidgets:4`

**ID:** `SYMBOL-8e7ef6e693a4cc1b` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:547`

```dart
(tester)
```

Ověří odmítnutí místní nabídky ve prospěch AI.

**Vstupy, výsledek, účinky a meze:** Po nabídce svíčkové klepne ZeptatAI; asistent dostane jeden původní dotaz a cílem je KontrolaOdhaduAiPage.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-00c7bbbfbe0d8a87"></a>
### `main.@group:3.@testWidgets:5`

**ID:** `SYMBOL-00c7bbbfbe0d8a87` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:557`

```dart
(tester)
```

Ověří použití platné shody vrácené AI.

**Vstupy, výsledek, účinky a meze:** RajskáID7 v katalogu i odpovědi, zobrazí shodový dialog; Použít zachytí QuickAddPage sID7. Validaci nutriční shody tím neprokazuje.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-c3e4e09ba0f6a065"></a>
### `main.@group:3.@testWidgets:6`

**ID:** `SYMBOL-c3e4e09ba0f6a065` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:574`

```dart
(tester)
```

Ověří ignorování vymyšlené shody.

**Vstupy, výsledek, účinky a meze:** Katalog obsahuje Rajskou, odpověď Svíčkovou. Žádný shodový dialog a zachytí se kontrolní stránka návrhu.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-386573da1a2e8f9f"></a>
### `main.@group:4`

**ID:** `SYMBOL-386573da1a2e8f9f` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:591`

```dart
()
```

Seskupí zobrazení značky AI na kartě dávky.

**Vstupy, výsledek, účinky a meze:** Dva případy liší jen bool ai. Nekontrolují vlastní výpočet nebo potvrzení dávky.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-53049edcbfde0e36"></a>
### `main.@group:4.pumpKarta`

**ID:** `SYMBOL-53049edcbfde0e36` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:592`

```dart
Future<void> pumpKarta(WidgetTester tester, {required bool ai})
```

Postaví kartu s původním Cubitem a paměťovou DB.

**Vstupy, výsledek, účinky a meze:** Vytvoří AppDatabase.forTesting NativeDatabase.memory a BolusCalculatorCubit s mock API, oba zavře přes tearDown. MealInsightCard má mealId0 a bool AI; onConfirm/onCancel jsou prázdné. Pump pouze vykreslí počáteční stav.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-b17eda3baa0a7116"></a>
### `main.@group:4.pumpKarta.@onConfirm:1`

**ID:** `SYMBOL-b17eda3baa0a7116` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:610`

```dart
(_)
```

Pohltí potvrzení bez účinku.

**Vstupy, výsledek, účinky a meze:** Vstupní hodnota se ignoruje. Testy nepotvrzují ani neukládají žádnou dávku.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-0d40d798dab6a897"></a>
### `main.@group:4.pumpKarta.@onCancel:1`

**ID:** `SYMBOL-0d40d798dab6a897` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:611`

```dart
()
```

Pohltí zrušení bez účinku.

**Vstupy, výsledek, účinky a meze:** Bez vstupů a změny stavu; žádná navigace.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-eac28cad29115d3a"></a>
### `main.@group:4.@testWidgets:1`

**ID:** `SYMBOL-eac28cad29115d3a` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:622`

```dart
(tester)
```

Ověří viditelnou značku uživatelem potvrzeného AI odhadu.

**Vstupy, výsledek, účinky a meze:** AiTrue vyžaduje key bolus_sacharidy_odhad_ai a současný český text. Nehodnotí správnost odhadu ani doporučené dávky.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-fe01d588db32732d"></a>
### `main.@group:4.@testWidgets:2`

**ID:** `SYMBOL-fe01d588db32732d` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:628`

```dart
(tester)
```

Ověří absenci značky při aiFalse.

**Vstupy, výsledek, účinky a meze:** Název testu mluví o katalogu, ale skutečný nosič pouze přepíná bool, stále mealId0. Nevykonává importované katalogové jídlo.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-c0d3b5fd9cfad358"></a>
### `main.@test:1`

**ID:** `SYMBOL-c0d3b5fd9cfad358` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:635`

```dart
()
```

Ověří zdrojové klíče dlaždic a cesty obou nových stránek.

**Vstupy, výsledek, účinky a meze:** Čte main_scaffold a app_router relativně k mobile cwd; hledá přesné keys, push konstanty a konstrukce stránek. Komentáře neodstraňuje, UI se neotevírá.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-636f86a578b898bf"></a>
### `main.@test:2`

**ID:** `SYMBOL-636f86a578b898bf` · **Umístění:** `mobile/test/presentation/u8_jidlo_jednim_tlacitkem_2026_10_16_test.dart:653`

```dart
()
```

Ověří zdrojový kontrakt předání sacharidů kartě.

**Vstupy, výsledek, účinky a meze:** V helperu hledá mealId0, carbsGrams:v.sacharidyG a AI příznak; v Cubitu požaduje absenci názvů AI příznaku. Nezkouší skutečný výpočet backendu ani všechny nepřímé závislosti.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

## Modul `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart`

<a id="symbol-290db58d121c6672"></a>
### `_definice`

**ID:** `SYMBOL-290db58d121c6672` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:40`

```dart
List<FabAkceDef> _definice(List<String> klepnuto)
```

Vytvoří syntetické dlaždice pro současné ID nabídky.

**Vstupy, výsledek, účinky a meze:** Pro každé výchozí ID stejné ikony/barvy, názvy T-id/S-id a callback zapisující do klepnuto. Produkční navigační akce jsou nahrazené.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-cb6d4784b3ee0e46"></a>
### `_definice.@onTap:1`

**ID:** `SYMBOL-cb6d4784b3ee0e46` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:49`

```dart
()
```

Zaznamená aktivovanou dlaždici.

**Vstupy, výsledek, účinky a meze:** Zachycené id přidá do sdíleného listu. Neotevře žádnou stránku nebo dialog.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-b07466fd5ad602bc"></a>
### `_pumpSheet`

**ID:** `SYMBOL-b07466fd5ad602bc` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:53`

```dart
Future<void> _pumpSheet(
  WidgetTester tester, {
  required FabAkceRozvrzeni rozvrzeni,
  List<FabAkceRozvrzeni>? zmeny,
  List<String>? klepnuto,
  bool ukazTip = false,
  bool bezAnimaci = false,
})
```

Postaví nabídku s řízeným rozvržením a animacemi.

**Vstupy, výsledek, účinky a meze:** Tester, rozvrzeni a volitelné zmeny/klepnuto/ukazTip/bezAnimaci. Nastaví testovací fyzické rozlišení 1200×3000 a pixelRatio3 s obnovou v tearDown. Obalí českým MaterialApp; režim bez animací vloží MediaQuery disableAnimations. PumpWidget a jedna pump nejsou úplný telefonní průchod.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-ab0e6eb3ede9b542"></a>
### `_pumpSheet.@onZmena:1`

**ID:** `SYMBOL-ab0e6eb3ede9b542` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:69`

```dart
(r)
```

Zachytí nové rozvržení běžné testové nabídky.

**Vstupy, výsledek, účinky a meze:** Pokud je list zmeny předaný, přidá r; jinak nic. Nezapisuje SharedPreferences ani nerebuildí rodiče.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-592c367fc38599f7"></a>
### `_pumpSheet.@builder:1`

**ID:** `SYMBOL-592c367fc38599f7` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:73`

```dart
(c)
```

Vloží režim omezených animací.

**Vstupy, výsledek, účinky a meze:** Ze současné MediaQuery zkopíruje hodnoty s disableAnimationsTrue a vytvoří novou FabAkceSheet se stejnými vstupy.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-f99e9a5e4079de11"></a>
### `_pumpSheet.@builder:1.@onZmena:1`

**ID:** `SYMBOL-f99e9a5e4079de11` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:79`

```dart
(r)
```

Zachytí změnu nabídky v režimu bez animací.

**Vstupy, výsledek, účinky a meze:** Stejný volitelný list jako běžná větev; žádná trvalá preference.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-a32a36a590142669"></a>
### `main`

**ID:** `SYMBOL-a32a36a590142669` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:95`

```dart
void main()
```

Zaregistruje logické, widgetové a zdrojové testy nabídky.

**Vstupy, výsledek, účinky a meze:** Tři skupiny s různou mírou důkazu. Nevolá výpočet inzulinu nebo systémové alarmy.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-f98e19dd0ce09bc2"></a>
### `main.@group:1`

**ID:** `SYMBOL-f98e19dd0ce09bc2` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:97`

```dart
()
```

Seskupí devět testů rozvržení a úložiště.

**Vstupy, výsledek, účinky a meze:** Výchozí pořadí/řádky, ochrana hypo, sanitizace, roundtrip, mock preferences, tip a seznam úklidu účtu.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-f1e9bc0073954280"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-f1e9bc0073954280` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:98`

```dart
()
```

Ověří výchozí pořadí a nové dvě položky na konci.

**Vstupy, výsledek, účinky a meze:** Prvních sedm ID musí odpovídat _predU8, potom jidloAi/jidloRucne. Výchozí rozvržení má celé pořadí a žádné skryté položky.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-f8e504c8b2b2fb15"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-f8e504c8b2b2fb15` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:108`

```dart
()
```

Ověří přesné výchozí rozložení do pěti řádků.

**Vstupy, výsledek, účinky a meze:** Dvojice hypo/tlak, glykemie/inzulin, samostatná korekce, pero/jidlo a AI/ruční. Neověřuje skutečnou šířku nebo responsivní vykreslení.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-ea74b15b106ec8c1"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-ea74b15b106ec8c1` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:121`

```dart
()
```

Ověří neodstranitelnost hypo z viditelné nabídky.

**Vstupy, výsledek, účinky a meze:** NastavSkryti i decode podvrženého hidden musí hypo zachovat; tlak smí zůstat skrytý. Neověřuje samotný hypo dialog.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-9cc339cc44c1bc96"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-9cc339cc44c1bc96` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:135`

```dart
()
```

Ověří odstranění neznámých a duplicitních ID.

**Vstupy, výsledek, účinky a meze:** Decode zachová jidlo/hypo, odstraní zrušenou dlaždici i duplicitu a doplní zbytek v přesném pořadí. Hidden pouze neznámého ID se vyprázdní.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-95a040757bf51fae"></a>
### `main.@group:1.@test:5`

**ID:** `SYMBOL-95a040757bf51fae` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:157`

```dart
()
```

Ověří fallback nečitelných dat.

**Vstupy, výsledek, účinky a meze:** Null, rozbitý JSON a list místo objektu dávají výchozí rozvržení. Další verze nebo vadné položky mají jiné testové důkazy.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-031258b3e32d058e"></a>
### `main.@group:1.@test:6`

**ID:** `SYMBOL-031258b3e32d058e` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:163`

```dart
()
```

Ověří přesun, skrytí a serializační roundtrip.

**Vstupy, výsledek, účinky a meze:** Přesune index 8 na 0, skryje tlak, očekává ruční jídlo první, tlak neviditelný a decode(encode)==r.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-70d4c3bdecfe4c71"></a>
### `main.@group:1.@test:7`

**ID:** `SYMBOL-70d4c3bdecfe4c71` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:172`

```dart
()
```

Ověří uložení a odstranění výchozí preference.

**Vstupy, výsledek, účinky a meze:** Mock preferences začínají prázdné. Přesunuté rozvržení se uloží a načte; uložení výchozího odstraní klíč. Nezkouší setStringFalse nebo souběžné zápisy.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-c38d0ceb4cd73944"></a>
### `main.@group:1.@test:8`

**ID:** `SYMBOL-c38d0ceb4cd73944` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:184`

```dart
()
```

Ověří jednorázový tip při sekvenčním čtení.

**Vstupy, výsledek, účinky a meze:** Tři tipPoprve nad jedněmi mock preferences vrátíTrue,False,False. Nezkouší současná volání ani selhání zápisu.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-e3ea3f94cc67b9b5"></a>
### `main.@group:1.@test:9`

**ID:** `SYMBOL-e3ea3f94cc67b9b5` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:192`

```dart
()
```

Ověří zařazení obou klíčů do osobního úklidu.

**Vstupy, výsledek, účinky a meze:** Contains nad AccountSwitchCleanup.prefsOsobni pro pořadí a tip. Neprovádí skutečné přepnutí účtu ani mazání.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-ed232679565e9550"></a>
### `main.@group:2`

**ID:** `SYMBOL-ed232679565e9550` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:202`

```dart
()
```

Seskupí devět interakcí widgetu nabídky.

**Vstupy, výsledek, účinky a meze:** Používá syntetické dlaždice, zachytávače akcí a omezené pump místo pumpAndSettle. Neověřuje navigaci do produkčních funkcí.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-dd868293c33af7b9"></a>
### `main.@group:2.@testWidgets:1`

**ID:** `SYMBOL-dd868293c33af7b9` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:204`

```dart
(tester)
```

Ověří vstup do úprav dlouhým stiskem.

**Vstupy, výsledek, účinky a meze:** LongPress glykemie zobrazí Hotovo/Výchozí, nic neaktivuje. Tap pera během úprav rovněž nesmí zavolat akci. Neprovádí gesto přetažení.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-aef66f1dad270a55"></a>
### `main.@group:2.@testWidgets:2`

**ID:** `SYMBOL-aef66f1dad270a55` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:228`

```dart
(tester)
```

Ověří běžné klepnutí mimo úpravy.

**Vstupy, výsledek, účinky a meze:** Tap hypo přidá právě jeho ID do listu klepnuto. Záchranný dialog je v tomto testu nahrazený callbackem.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-f25fd6079ffd8b3b"></a>
### `main.@group:2.@testWidgets:3`

**ID:** `SYMBOL-f25fd6079ffd8b3b` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:241`

```dart
(tester)
```

Ověří zámek hypo v režimu úprav.

**Vstupy, výsledek, účinky a meze:** Tap Upravit; žádný key skrýtHypo, jeden key zámekHypo a možnost skrýtTlak. Nevyhodnocuje čtečku obrazovky.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-580f3ab42fa836b7"></a>
### `main.@group:2.@testWidgets:4`

**ID:** `SYMBOL-580f3ab42fa836b7` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:251`

```dart
(tester)
```

Ověří skrytí a vysvětlující patičku.

**Vstupy, výsledek, účinky a meze:** Skryje tlak, v úpravách zůstane jeho text, po Hotovo zmizí; hypo zůstává a patička hlásí jeden skrytý. Preference persistuje jiná vrstva.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-ab4b749f652137a9"></a>
### `main.@group:2.@testWidgets:5`

**ID:** `SYMBOL-ab4b749f652137a9` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:274`

```dart
(tester)
```

Ověří přesun šipkami bez drag gesta.

**Vstupy, výsledek, účinky a meze:** Hypo dolů prohodí první dvojici, následné nahoru obnoví celé pořadí. Nezkouší ReorderableListView drag ani všechny hranice seznamu.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-7822e8879d1ffd68"></a>
### `main.@group:2.@testWidgets:6`

**ID:** `SYMBOL-7822e8879d1ffd68` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:295`

```dart
(tester)
```

Ověří obnovení výchozího z upraveného stavu.

**Vstupy, výsledek, účinky a meze:** Start s ručním jídlem první a skrytým perem; Upravit/Výchozí vyvolá změnu přesně na vychozi. Neověřuje zápis do preferences rodiče.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-be7bb2118e606582"></a>
### `main.@group:2.@testWidgets:7`

**ID:** `SYMBOL-be7bb2118e606582` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:311`

```dart
(tester)
```

Ověří zobrazení tipu podle vstupního booleana.

**Vstupy, výsledek, účinky a meze:** UkazTipTrue má key a text; další sestavení bez něj nic. Jednorázovost úložiště testuje jiný případ.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-691c4133ba928440"></a>
### `main.@group:2.@testWidgets:8`

**ID:** `SYMBOL-691c4133ba928440` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:323`

```dart
(tester)
```

Ověří klid animace při disableAnimations.

**Vstupy, výsledek, účinky a meze:** Po vstupu do úprav a dvousekundové pump nesmí být další scheduledFrame, Hotovo zůstává. Nezkouší skutečné systémové nastavení telefonu.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-4742a9f4c2e27afd"></a>
### `main.@group:2.@testWidgets:9`

**ID:** `SYMBOL-4742a9f4c2e27afd` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:337`

```dart
(tester)
```

Ověří opakovanou animaci a její zastavení.

**Vstupy, výsledek, účinky a meze:** S animacemi v úpravách po2s scheduledFrameTrue; po Hotovo a2s False. Nejde o měření plynulosti nebo výkonu.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-847370e3dece7af0"></a>
### `main.@group:3`

**ID:** `SYMBOL-847370e3dece7af0` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:352`

```dart
()
```

Načte zdroj main_scaffold pro dvě textové kontroly.

**Vstupy, výsledek, účinky a meze:** File read proběhne už při registraci skupiny, relativně k mobile cwd. Komentáře se neodstraňují a Dart se zde neparsuje.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-684effd70f95facc"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-684effd70f95facc` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:362`

```dart
()
```

Ověří textové zapojení sheetu, úložiště a devíti ID.

**Vstupy, výsledek, účinky a meze:** Hledá FabAkceSheet, nacti, tipPoprve a id: pro všech devět. Samotná přítomnost řetězců nezaručuje, že všechna ID jsou v dosažitelné větvi.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).

<a id="symbol-a1134dff0b54b69a"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-a1134dff0b54b69a` · **Umístění:** `mobile/test/presentation/u10_poradi_plus_2026_10_16_test.dart:382`

```dart
()
```

Ověří zachování řetězců cílových akcí.

**Vstupy, výsledek, účinky a meze:** Hledá RescueDialog, tlak, glykemii, inzulin, korekci, scan pera, quick-add a obě jídlo route konstanty. Tyto akce nespouští a neporovnává úplné předchozí tělo callbacků.

**Souvislosti:** [Co přesně testy prokazují](../../vyvoj/testy-jidla-a-prihlaseni.md), [obrazovky jídla](../../technika/rychle-jidlo-obrazovky.md), [nabídka plus](../../technika/nabidka-akci.md).
