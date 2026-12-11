# Asistent: katalogové názvy a shoda jídla

[Reference](../README.md) · [Technický výklad](../../technika/asistent-shoda-jidla.md)

Aktuální změny U8 ve třech původních modulech. Deset nových či aktualizovaných karet; ostatní dříve zpracované karty byly přeneseny až po shodě předchozího SHA a runtime tokenů.47 izolovaných kontrol skutečného Dartu; RAM prostředí bez sítě/modelu.

## Modul `mobile/lib/core/ai/asistent/asistent_pozadavek.dart`

<a id="symbol-d4043df3954d3345"></a>
### `doplnekInstrukciKatalogu`

**ID:** `SYMBOL-d4043df3954d3345` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_pozadavek.dart:86`

```dart
String doplnekInstrukciKatalogu(List<String> nazvy)
```

Připraví doplněk instrukcí s názvy jídel pro nabídku již existující položky.

**Vstupy, výsledek, účinky a meze:** List\<String> →String s jsonEncode(nazvy) a požadavkem na přesný název nebo null v shoda_s_katalogem. JSON escapuje uvozovky a lomítka, nikoli význam názvů; věta o tom, že názvy nejsou pokyny, není technickou zárukou chování modelu. Samotná funkce neomezuje počet ani délky a neposílá HTTP. Výběr nejvýše 200 názvů po 80 znacích zajišťuje běžný caller nazvyProAi.

**Souvislosti:** [Názvy a shoda](../../technika/asistent-shoda-jidla.md), [řízení služby](../../technika/asistent-sluzba.md), [hledání a výživa](../../technika/rychle-jidlo.md).

<a id="symbol-dd799a7ceb80e6f2"></a>
### `schemaNavrhniPolozky`

**ID:** `SYMBOL-dd799a7ceb80e6f2` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_pozadavek.dart:97`

```dart
Map<String, Object?> schemaNavrhniPolozky({bool sKatalogem = false})
```

Sestaví schéma strukturovaného návrhu s volitelným rozšířením o shodu katalogového názvu.

**Vstupy, výsledek, účinky a meze:** sKatalogem defaultfalse: required polozky/poznamka. True přidá required shoda_s_katalogem typu string|null. AdditionalProperties=false na obálce a položce. Položka má všech 9 povinných klíčů, jednotku z výčtu, nullable makra; schéma samo neomezuje délky, počet a číselné meze. Shoda nemá enum odeslaných jmen, její členství následně ověřuje mobil.

**Souvislosti:** [Názvy a shoda](../../technika/asistent-shoda-jidla.md), [řízení služby](../../technika/asistent-sluzba.md), [hledání a výživa](../../technika/rychle-jidlo.md).

<a id="symbol-8452ae5e7c386ede"></a>
### `sestavitTeloPozadavku`

**ID:** `SYMBOL-8452ae5e7c386ede` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_pozadavek.dart:161`

```dart
Map<String, Object?> sestavitTeloPozadavku({
  required String model,
  required String textUzivatele,
  List<AsistentTah> historie = const <AsistentTah>[],
  required bool webSearch,
  AsistentFotka? fotka,
  List<String> nazvyKatalogu = const <String>[],
})
```

Vytvoří JSON jednoho dotazu a při neprázdném seznamu připojí názvy katalogu do instrukcí.

**Vstupy, výsledek, účinky a meze:** Required model/textUzivatele/webSearch, optional historie/fotka/nazvyKatalogu. Prázdný seznam zachová původní instrukce i schéma. Neprázdný přidá doplněk a sKatalogem=true; názvy se nevkládají jako zprávy historie. Posledních maxTahuHistorie tahů (default 6), pak uživatelův text nebo text+image dataURL. Store=false, stream=true, volitelný web_search, namespace glucobite/navrhni_polozky strict. Nepřidává glykémie/IOB/události, ale texty/fotku automaticky neanonymizuje. Nevaliduje počet názvů:201přímo předaných projde.

**Souvislosti:** [Názvy a shoda](../../technika/asistent-shoda-jidla.md), [řízení služby](../../technika/asistent-sluzba.md), [hledání a výživa](../../technika/rychle-jidlo.md).

## Modul `mobile/lib/core/ai/asistent/asistent_vystup.dart`

<a id="symbol-c4bd5f1243de9210"></a>
### `AsistentOdpoved`

**ID:** `SYMBOL-c4bd5f1243de9210` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_vystup.dart:52`

```dart
class AsistentOdpoved
```

Přenáší odpověď asistenta, případný návrh a neověřený název katalogové shody.

**Vstupy, výsledek, účinky a meze:** Model, nullable navrh/requestId/shodaKatalogu, text a dva příznaky webu. Shoda je jen string z odpovědi, nikoli ID, potvrzení stejné výživy nebo provedený zápis. Může přijít samostatně bez textu a návrhu. ToString nevypisuje text ani shodu.

**Souvislosti:** [Názvy a shoda](../../technika/asistent-shoda-jidla.md), [řízení služby](../../technika/asistent-sluzba.md), [hledání a výživa](../../technika/rychle-jidlo.md).

<a id="symbol-3193e94ecb908355"></a>
### `AsistentOdpoved.new`

**ID:** `SYMBOL-3193e94ecb908355` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_vystup.dart:55`

```dart
const AsistentOdpoved({
    required this.model,
    this.navrh,
    this.text = '',
    this.webSearchPouzit = false,
    this.webSearchNedostupny = false,
    this.requestId,
    this.shodaKatalogu,
  })
```

Sestaví datový výsledek jednoho dotazu.

**Vstupy, výsledek, účinky a meze:** Const required model; text defaultprázdný, webové příznaky false, navrh/requestId/shodaKatalogu null. Hodnoty nepřezkoumává; neměnné pole samo nevytváří hlubokou kopii návrhu. Bez I/O.

**Souvislosti:** [Názvy a shoda](../../technika/asistent-shoda-jidla.md), [řízení služby](../../technika/asistent-sluzba.md), [hledání a výživa](../../technika/rychle-jidlo.md).

<a id="symbol-a5469e9f7d754695"></a>
### `zpracovatVystup`

**ID:** `SYMBOL-a5469e9f7d754695` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_vystup.dart:278`

```dart
({AsistentNavrh? navrh, String text, String? shoda}) zpracovatVystup(
  StavOdpovedi stav,
)
```

Přeloží dokončenou odpověď na návrh, prostý text a případný název shody.

**Vstupy, výsledek, účinky a meze:** Argumenty rozpoznaných navrhni_polozky volání parsuje postupně; neplatný JSON/tvar bez List polozky →AsistentChyba. Položky sloučí, poznámky spojí, pro shodu vezme první neprázdný string po trim; jiné typy ignoruje. Prázdné položky s textem nebo shodou vracejí navrh:null, bez obou chybu prazdnyVysledek. Neprázdné položky jdou původnímu _navrhZPolozek (max 50, validace). Členství shody v katalogu se zde nekontroluje. Záložní JSON z prostého textu vrací shoda:null i při stejně pojmenovaném poli. Terminální úspěch streamu hlídá služba před voláním.

**Souvislosti:** [Názvy a shoda](../../technika/asistent-shoda-jidla.md), [řízení služby](../../technika/asistent-sluzba.md), [hledání a výživa](../../technika/rychle-jidlo.md).

## Modul `mobile/lib/core/ai/asistent/asistent_katalogu.dart`

**Textová záloha:** Volá nacistJsonText s povolitViceBloku=true. Proto se i z více uzavřených bloků použije první; chybný první kandidát se nenahradí druhým. Nenalezený nebo nedekódovatelný návrh může zůstat obyčejnou odpovědí textem, ale rozpoznaný neplatný katalog má svou chybu. Ruční vložení do importu má přísnější výchozí pravidlo.

<a id="symbol-b56513bb68cbf9f4"></a>
### `AsistentKatalogu`

**ID:** `SYMBOL-b56513bb68cbf9f4` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:63`

```dart
class AsistentKatalogu
```

Koordinuje uživatelský AI dotaz, model, kvótu, přihlášení a zpracování streamu.

**Vstupy, výsledek, účinky a meze:** Samostatný http klient a SIWC, nikoli GlucoBite ApiClient. Běžný katalogový dotaz jde bez jmen, režim jídla může přidat názvy a fotografii. Jeden běh na instanci, paměťová cache modelů podle účtu, místní limit a pauza po 429, rušení/časové limity/opakování. Vrací AsistentOdpoved; sám nezapisuje jídlo, katalog ani dávku. Přenos názvů není automatická hluboká anonymizace jejich obsahu.

**Souvislosti:** [Názvy a shoda](../../technika/asistent-shoda-jidla.md), [řízení služby](../../technika/asistent-sluzba.md), [hledání a výživa](../../technika/rychle-jidlo.md).

<a id="symbol-7e1fdae2a249863b"></a>
### `AsistentKatalogu.zeptatSeSNazvyKatalogu`

**ID:** `SYMBOL-7e1fdae2a249863b` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:226`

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

Spustí dotaz režimu Jídlo s AI s explicitním seznamem názvů katalogu.

**Vstupy, výsledek, účinky a meze:** Text, required List\<String> nazvyKatalogu, optional fotka/historie/zruseni/priTextu. Přepošle původní hodnoty do _spustit; nekopíruje/nevaliduje seznam. Prázdné názvy jsou povolené, ale samy nenahrazují povinný neprázdný text nebo fotku. Starší metody zeptatSe/zeptatSeSFotkou dál používají prázdný default.

**Souvislosti:** [Názvy a shoda](../../technika/asistent-shoda-jidla.md), [řízení služby](../../technika/asistent-sluzba.md), [hledání a výživa](../../technika/rychle-jidlo.md).

<a id="symbol-6751f07c64c9b04f"></a>
### `AsistentKatalogu._spustit`

**ID:** `SYMBOL-6751f07c64c9b04f` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:267`

```dart
Future<AsistentOdpoved> _spustit(
    String text, {
    AsistentFotka? fotka,
    required List<AsistentTah> historie,
    ZruseniDotazu? zruseni,
    void Function(String text)? priTextu,
    List<String> nazvyKatalogu = const <String>[],
  })
```

Zajistí jediný aktivní dotaz na instanci a společné zpracování chyb.

**Vstupy, výsledek, účinky a meze:** Pokud _bezi →jinyDotazBezi; jinak true a await _zeptatSe se všemi daty včetně názvů. Dodá nový cancel token, když chybí. AsistentChyba limitPlanu nastaví pauzu; bezpečně zaloguje kód/status/requestId a rethrow. Finally vždy _bezi=false. Seznam názvů nezůstává v poli služby pro další běžný dotaz.

**Souvislosti:** [Názvy a shoda](../../technika/asistent-shoda-jidla.md), [řízení služby](../../technika/asistent-sluzba.md), [hledání a výživa](../../technika/rychle-jidlo.md).

<a id="symbol-4ff09ffb818add69"></a>
### `AsistentKatalogu._zeptatSe`

**ID:** `SYMBOL-4ff09ffb818add69` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:300`

```dart
Future<AsistentOdpoved> _zeptatSe(
    String text, {
    AsistentFotka? fotka,
    required List<AsistentTah> historie,
    required ZruseniDotazu zruseni,
    void Function(String text)? priTextu,
    List<String> nazvyKatalogu = const <String>[],
  })
```

Vede jeden logický dotaz včetně katalogových názvů přes případná síťová opakování.

**Vstupy, výsledek, účinky a meze:** Trim/mez délky, validace fotografie nebo neprázdného textu, pauza po limitu, kontrola kvóty, token/model/nastavení, rušení a jedno započtení kvóty před smyčkou. Každý pokus sestaví tělo se stejnými názvy/historií/fotkou. Po úspěšném streamu parser, zápis podpory webu a AsistentOdpoved včetně shodaKatalogu. HTTP 401 jednou obnoví token, nepodporovaný web jednou odstraní web nástroj,503 použije omezená čekání; nová jména se při těchto opakováních nenačítají. Chyby fotky/modelu mají vlastní větve, jinak mapování chyby. Neověřuje pravdivost názvové shody ani výživových hodnot.

**Souvislosti:** [Názvy a shoda](../../technika/asistent-shoda-jidla.md), [řízení služby](../../technika/asistent-sluzba.md), [hledání a výživa](../../technika/rychle-jidlo.md).



**Platnost dotčených zdrojů:** celé změněné moduly byly porovnány 22. října 2026. Starší identity a důkazy nezměněných větví zůstávají zachované. [Přesný rozsah nové kontroly](../../vyvoj/overeni-dokumentace.md#overeni-import-vice-bloku).
