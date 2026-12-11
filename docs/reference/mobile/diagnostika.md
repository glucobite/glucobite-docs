# Ruční diagnostika: služba a obrazovka

[Reference](../README.md) · [Diagnostické cesty](../../technika/diagnostika-mobil.md) · [Hlášení pádu](../../technika/hlaseni-padu.md)

Úplné karty uvedených modulů. Celé dokumentační ověření:95symbolů,104mobilních kontrol a20kontrol původního serverového handleru. Vybrané UI metody běžely s paměťovými nosiči; widgetový strom je statický. Žádná skutečná síť,e-mail,účet ani sdílení. Moduly obrazovky **Nahlásit problém** na konci stránky doplnil balík B5 (12. 11. 2026) jen statickým čtením HEAD `c23642ff8`; nic z nich nebylo spuštěno ani vykresleno.

## Modul `mobile/lib/core/services/diagnostics_service.dart`

<a id="symbol-33121734387af789"></a>
### `DiagnosticsService`

**ID:** `SYMBOL-33121734387af789` · **Umístění:** `mobile/lib/core/services/diagnostics_service.dart:16`

```dart
class DiagnosticsService
```

Sestavuje ruční diagnostický souhrn a drží paměťový buffer debug výstupu.

**Vstupy, výsledek, účinky a meze:** Není serverový přenos. Buffer max 2000 řádků, vstupní text na řádek max 2000 znaků před prefixem. Místní záznam je původní; maskování nastává při zobrazení/exportu.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-e30e752d57cf96ae"></a>
### `DiagnosticsService.new`

**ID:** `SYMBOL-e30e752d57cf96ae` · **Umístění:** `mobile/lib/core/services/diagnostics_service.dart:36`

```dart
DiagnosticsService({UserSettingsService? settings})
      : _settings = settings ?? UserSettingsService()
```

Přijme službu nastavení nebo vytvoří běžnou instanci.

**Vstupy, výsledek, účinky a meze:** Nenačítá staré logy z disku. Nový buffer začíná prázdný; hlavní běh používá statický singleton.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-aea51c8fe710a5f9"></a>
### `DiagnosticsService.bufferedLineCount`

**ID:** `SYMBOL-aea51c8fe710a5f9` · **Umístění:** `mobile/lib/core/services/diagnostics_service.dart:57`

```dart
int get bufferedLineCount
```

Vrátí počet současných řádků bufferu.

**Vstupy, výsledek, účinky a meze:** Bez redakce nebo změny obsahu. Nejde o počet všech historických chyb či událostí serveru.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-d06d75a228d5f8e3"></a>
### `DiagnosticsService.add`

**ID:** `SYMBOL-d06d75a228d5f8e3` · **Umístění:** `mobile/lib/core/services/diagnostics_service.dart:60`

```dart
void add(String message)
```

Rozdělí zprávu po nových řádcích, přidá místní čas prvnímu řádku a odsadí pokračování.

**Vstupy, výsledek, účinky a meze:** Dlouhý vstup ořízne a doplní značku; při překročení kapacity odstraní nejstarší. Chyby ignoruje a sám nevolá debugPrint, aby nevznikla rekurze. Neprovádí počáteční redakci.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-7bd706d1eb44031d"></a>
### `DiagnosticsService.recentRedactedLines`

**ID:** `SYMBOL-7bd706d1eb44031d` · **Umístění:** `mobile/lib/core/services/diagnostics_service.dart:83`

```dart
List<String> recentRedactedLines({int limit = 500})
```

Vrátí redigovaný konec bufferu, výchozích 500 řádků.

**Vstupy, výsledek, účinky a meze:** Vytvoří snapshot a aplikuje společný filtr na každý řádek. Limit 0 vrací prázdno; záporný vede přes zachycenou chybu také na prázdno. Výpis se neaktualizuje automaticky bez dalšího volání.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-2ed44a715bce778d"></a>
### `DiagnosticsService.gatherReport`

**ID:** `SYMBOL-2ed44a715bce778d` · **Umístění:** `mobile/lib/core/services/diagnostics_service.dart:96`

```dart
Future<String> gatherReport()
```

Sestaví text s časem,sestavením,synchronizací,background health,telemetrií,NFC a celým dostupným bufferem.

**Vstupy, výsledek, účinky a meze:** Jednotlivé oddíly mají vlastní catch a zprávu o nedostupnosti. Sync chybu,NFC a logy rediguje; vybrané background hodnoty vypisuje přímo jako technické údaje, nepoužívá závěrečný filtr na celý report. Čtení jednotlivých služeb nejsou jeden atomický snímek. Nic samo nesdílí ani neodesílá.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-65c4ae907300183b"></a>
### `DiagnosticsService.gatherReport.g`

**ID:** `SYMBOL-65c4ae907300183b` · **Umístění:** `mobile/lib/core/services/diagnostics_service.dart:136`

```dart
String g(String key)
```

Přečte pojmenovanou technickou String preferenci nebo znak nedostupnosti.

**Vstupy, výsledek, účinky a meze:** Bez redakce a reloadu v tomto helperu. Volající musí používat očekávané provozní hodnoty; souhrn nevaliduje libovolný vložený text.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-92779594756b2772"></a>
### `DiagnosticsService._redact`

**ID:** `SYMBOL-92779594756b2772` · **Umístění:** `mobile/lib/core/services/diagnostics_service.dart:215`

```dart
static String _redact(String input)
```

Deleguje maskování na společný redactTechnical.

**Vstupy, výsledek, účinky a meze:** Vzorová ochrana, nikoli záruka odstranění všech tajných či zdravotních textů. Slouží výpisu a vybraným oddílům souhrnu.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-0f4c0bbfe079d5a9"></a>
### `DiagnosticsService.maskSerial`

**ID:** `SYMBOL-0f4c0bbfe079d5a9` · **Umístění:** `mobile/lib/core/services/diagnostics_service.dart:229`

```dart
static String maskSerial(String? serial)
```

Deleguje převod sériového čísla na krátký stabilní otisk.

**Vstupy, výsledek, účinky a meze:** Otisk umožní korelaci a má meze malého prostoru vstupů; není důkaz anonymity. Není novým hash algoritmem.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-13e7260222694606"></a>
### `DiagnosticsService._appVersion`

**ID:** `SYMBOL-13e7260222694606` · **Umístění:** `mobile/lib/core/services/diagnostics_service.dart:236`

```dart
static String get _appVersion
```

Vrátí synchronní AppBuildInfo.display.

**Vstupy, výsledek, účinky a meze:** Používá hlavička exportu; neověřuje instalovanou serverovou verzi.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-58091159afcdffa0"></a>
### `DiagnosticsService._platform`

**ID:** `SYMBOL-58091159afcdffa0` · **Umístění:** `mobile/lib/core/services/diagnostics_service.dart:241`

```dart
static String get _platform
```

Vrátí operační systém, při výjimce unknown.

**Vstupy, výsledek, účinky a meze:** Technický údaj hlavičky bez I/O.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-4a1eb79ef077c61d"></a>
### `DiagnosticsService._osVersion`

**ID:** `SYMBOL-4a1eb79ef077c61d` · **Umístění:** `mobile/lib/core/services/diagnostics_service.dart:249`

```dart
static String get _osVersion
```

Vrátí text verze OS, při výjimce unknown.

**Vstupy, výsledek, účinky a meze:** Hlavička jej nepovažuje za identifikátor modelu nebo důkaz funkčnosti telefonu.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-cc96f8ab3882b48a"></a>
### `DiagnosticsService._iso`

**ID:** `SYMBOL-cc96f8ab3882b48a` · **Umístění:** `mobile/lib/core/services/diagnostics_service.dart:257`

```dart
static String _iso(DateTime? t)
```

Převede dostupný DateTime na ISO String, null na em dash.

**Vstupy, výsledek, účinky a meze:** Zachovává časovou povahu předaného objektu; nepřevádí automaticky každý čas na UTC. Slouží oddílu synchronizace.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-149f3e87d2120c51"></a>
### `DiagnosticsService._hms`

**ID:** `SYMBOL-149f3e87d2120c51` · **Umístění:** `mobile/lib/core/services/diagnostics_service.dart:259`

```dart
static String _hms(DateTime t)
```

Vytvoří časový prefix HH:mm:ss.SSS z předaného DateTime.

**Vstupy, výsledek, účinky a meze:** Čisté formátování bez data a pásma. Add předává místní now, export má navíc plný místní a UTC čas v hlavičce.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-f5863c37f5b538e0"></a>
### `DiagnosticsService._hms.two`

**ID:** `SYMBOL-f5863c37f5b538e0` · **Umístění:** `mobile/lib/core/services/diagnostics_service.dart:261`

```dart
String two(int n)
```

Doplní číselnou složku času zleva nulou na nejméně dvě místa.

**Vstupy, výsledek, účinky a meze:** Pomocník hodin,minut a sekund; větší hodnotu neomezuje.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-b23aa646f0bd4eb0"></a>
### `DiagnosticsService._hms.three`

**ID:** `SYMBOL-b23aa646f0bd4eb0` · **Umístění:** `mobile/lib/core/services/diagnostics_service.dart:262`

```dart
String three(int n)
```

Doplní milisekundovou složku na nejméně tři místa.

**Vstupy, výsledek, účinky a meze:** Bez zaokrouhlování nebo převodu časové jednotky.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

## Modul `mobile/lib/presentation/pages/diagnostics/diagnostics_page.dart`

<a id="symbol-c77da637e31e93bd"></a>
### `DiagnosticsPage`

**ID:** `SYMBOL-c77da637e31e93bd` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/diagnostics_page.dart:10`

```dart
class DiagnosticsPage
```

Obrazovka ručního výpisu,kopírování a exportu diagnostiky.

**Vstupy, výsledek, účinky a meze:** Dosažitelná z podpory v nastavení. Samotné otevření nespouští e-mail ani dávku chyb; stav vlastní _DiagnosticsPageState.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-1426088be6f86a5c"></a>
### `DiagnosticsPage.new`

**ID:** `SYMBOL-1426088be6f86a5c` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/diagnostics_page.dart:19`

```dart
const DiagnosticsPage({super.key})
```

Vytvoří stránku s volitelným key.

**Vstupy, výsledek, účinky a meze:** Žádné okamžité načtení reportu nebo systémové sdílení.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-b9a99aac48782949"></a>
### `DiagnosticsPage.createState`

**ID:** `SYMBOL-b9a99aac48782949` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/diagnostics_page.dart:21`

```dart
State<DiagnosticsPage> createState()
```

Vytvoří nový stav obrazovky diagnostiky.

**Vstupy, výsledek, účinky a meze:** UI snapshot patří instanci, paměťový log sdílí DiagnosticsService.instance.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-e2b845668321caf1"></a>
### `_DiagnosticsPageState`

**ID:** `SYMBOL-e2b845668321caf1` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/diagnostics_page.dart:25`

```dart
class _DiagnosticsPageState
```

Drží zobrazené řádky,celkový počet a společný busy příznak.

**Vstupy, výsledek, účinky a meze:** Limit zobrazení 500. Nemá vlastní trvalé úložiště logů; vykreslení a skutečné platformní pluginy byly posouzeny staticky.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-34c893884e7c9b2d"></a>
### `_DiagnosticsPageState.initState`

**ID:** `SYMBOL-34c893884e7c9b2d` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/diagnostics_page.dart:33`

```dart
void initState()
```

Po základním initState načte první místní výpis přes _refresh.

**Vstupy, výsledek, účinky a meze:** Bez síťového požadavku. Neregistruje živý stream změn logu.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-e0177dad9cffbcad"></a>
### `_DiagnosticsPageState._refresh`

**ID:** `SYMBOL-e0177dad9cffbcad` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/diagnostics_page.dart:39`

```dart
void _refresh()
```

Načte posledních 500redigovaných řádků a počet celého bufferu do UI.

**Vstupy, výsledek, účinky a meze:** Samotná metoda nemá busy guard; v buildu je tlačítko během operace zakázané. Neobnovuje CGM ani synchronizaci.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-c0814dc488dfa996"></a>
### `_DiagnosticsPageState._refresh.@setState:1`

**ID:** `SYMBOL-c0814dc488dfa996` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/diagnostics_page.dart:41`

```dart
()
```

Nahradí UI řádky a celkový počet současným stavem služby.

**Vstupy, výsledek, účinky a meze:** Dvě hodnoty se čtou při jednom callbacku; neprovádí export ani opravu chyby.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-c2597c5cdd6e3c34"></a>
### `_DiagnosticsPageState._export`

**ID:** `SYMBOL-c2597c5cdd6e3c34` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/diagnostics_page.dart:47`

```dart
Future<void> _export()
```

Při volném busy sestaví celý report,zapíše dočasný textový soubor a požádá o systémové sdílení.

**Vstupy, výsledek, účinky a meze:** Název používá UTC čas oříznutý po sekundách; souběh téže instance blokuje busy. Catch ukáže chybu jen při mounted. Vytvořený soubor po sdílení či chybě neodstraňuje. Před zápisem/sdílením po awaitu mounted nekontroluje, takže akce může doběhnout po odchodu ze stránky.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-9cbb67d70d92a245"></a>
### `_DiagnosticsPageState._export.@setState:1`

**ID:** `SYMBOL-9cbb67d70d92a245` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/diagnostics_page.dart:49`

```dart
()
```

Na začátku exportu zapne společný busy stav.

**Vstupy, výsledek, účinky a meze:** Tlačítka se mají zakázat; sám neotevírá sdílení.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-8e354dbfb27ed5b8"></a>
### `_DiagnosticsPageState._export.@setState:2`

**ID:** `SYMBOL-8e354dbfb27ed5b8` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/diagnostics_page.dart:72`

```dart
()
```

Po exportu uvolní busy, pokud je stránka stále mounted.

**Vstupy, výsledek, účinky a meze:** Po zániku stránky se pole v této větvi nepřepíše, ale stav se už nevykresluje. Není zaručeno doručení vybranému příjemci.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-2784c299e22873db"></a>
### `_DiagnosticsPageState._copy`

**ID:** `SYMBOL-2784c299e22873db` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/diagnostics_page.dart:76`

```dart
Future<void> _copy()
```

Při volném busy sestaví celý report a předá jej systémové schránce.

**Vstupy, výsledek, účinky a meze:** Po úspěchu zobrazí zprávu při mounted; chybu obdobně oznámí. Schránka není pouhých500viditelných řádků. Po awaitu před Clipboard mounted nekontroluje.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-ef678344c3236727"></a>
### `_DiagnosticsPageState._copy.@setState:1`

**ID:** `SYMBOL-ef678344c3236727` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/diagnostics_page.dart:78`

```dart
()
```

Zapne společný busy před přípravou textu schránky.

**Vstupy, výsledek, účinky a meze:** Brání dalšímu vstupu _copy/_export stejné instance.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-9ba05ddd52f6c3ce"></a>
### `_DiagnosticsPageState._copy.@setState:2`

**ID:** `SYMBOL-9ba05ddd52f6c3ce` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/diagnostics_page.dart:94`

```dart
()
```

Po kopírování vrátí busy=false v připojené stránce.

**Vstupy, výsledek, účinky a meze:** Finally se vykoná i po chybě, ale změnu UI podmiňuje mounted.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-cd71928554d1476b"></a>
### `_DiagnosticsPageState.build`

**ID:** `SYMBOL-cd71928554d1476b` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/diagnostics_page.dart:98`

```dart
Widget build(BuildContext context)
```

Sestaví obnovu,vývoz,kopírování,počty a prázdný nebo vybíratelný textový seznam.

**Vstupy, výsledek, účinky a meze:** Busy zakáže obě akce a obnovu. Text o skrytí citlivých údajů je obecný popisek, ne záruka všech vzorů. Výpis používá malé monospace písmo; skutečná čitelnost,zvětšení a platformní sdílení nebyly vykresleny.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-569a409b0c26de99"></a>
### `_DiagnosticsPageState.build.@itemBuilder:1`

**ID:** `SYMBOL-569a409b0c26de99` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/diagnostics_page.dart:163`

```dart
(context, i)
```

Vykreslí jeden již připravený redigovaný řádek logu.

**Vstupy, výsledek, účinky a meze:** Nevyhodnocuje původní chybu ani znovu nečte buffer; pracuje s místním snapshotem _lines.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="nahlasit-problem"></a>
## Modul `mobile/lib/core/services/hlaseni_problemu.dart`

Nový soubor RUN9b (pin HEAD `d29d326a20521d666932a78d169f5f5767a281134ba8d3ac95b6a6b59c25fa94`). Karty vznikly úplným ručním čtením zdroje; rozsahy určil lexikální lokátor bez analyzéru.

<a id="symbol-45a5749e50a9d8f9"></a>
### `HlaseniProblemuVstup`

**ID:** `SYMBOL-45a5749e50a9d8f9` · **Umístění:** `mobile/lib/core/services/hlaseni_problemu.dart:35`

```dart
class HlaseniProblemuVstup
```

Nese jediná pole, ze kterých smí vzniknout balíček Nahlásit problém.

**Vstupy, výsledek, účinky a meze:** Vstupy: verzeAplikace (povinná), sestaveni, vyrobce, model, android, logRadky (výchozí prázdný seznam) a adresaServeru. Výsledek: Neměnný datový objekt bez metod. Postup: Pouze uchovává hodnoty. adresaServeru slouží jen k přesné náhradě značkou `<server>`; do textu balíčku se sama nezapisuje. Účinky: Žádné. Chyby a meze: Nekontroluje obsah polí; redakci dělá až sestavHlaseniProblemu a anonymizujRadekHlaseni. Volající: sestavHlaseniZAplikace a testy P6. Životnost: Vzniká při každém otevření obrazovky Nahlásit problém; nikam se neukládá.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

<a id="symbol-e52221b611995165"></a>
### `HlaseniProblemuVstup.new`

**ID:** `SYMBOL-e52221b611995165` · **Umístění:** `mobile/lib/core/services/hlaseni_problemu.dart:37`

```dart
const HlaseniProblemuVstup({required this.verzeAplikace, this.sestaveni, this.vyrobce, this.model, this.android, this.logRadky = const <String>[], this.adresaServeru})
```

Vytvoří vstup balíčku s pojmenovanými parametry.

**Vstupy, výsledek, účinky a meze:** Vstupy: Povinné verzeAplikace; ostatní volitelné, logRadky výchozí const prázdný seznam. Výsledek: Instance HlaseniProblemuVstup. Postup: Const konstruktor jen přiřadí pole. Účinky: Žádné. Chyby a meze: Žádné vlastní kontroly. Volající: sestavHlaseniZAplikace. Životnost: Const instance bez stavu.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

<a id="symbol-a65cd6209fd69eea"></a>
### `anonymizujRadekHlaseni`

**ID:** `SYMBOL-a65cd6209fd69eea` · **Umístění:** `mobile/lib/core/services/hlaseni_problemu.dart:80`

```dart
String? anonymizujRadekHlaseni(String radek, {String? adresaServeru})
```

Anonymizuje jeden řádek pro balíček, nebo ho celý zahodí.

**Vstupy, výsledek, účinky a meze:** Vstupy: Text řádku a volitelná adresa serveru. Výsledek: Upravený řádek, nebo null, když se má řádek vynechat. Postup: 1) společná redactTechnical (stejná jako export diagnostiky); výsledek `<redaction-failed>` => null. 2) Je-li adresa serveru, nahradí ji i její host značkou `<server>`. 3) Nahradí URL značkou `<odkaz>`, IPv4 a IPv6 značkou `<ip>`, jména hostitelů s vyjmenovanými koncovkami (cz, sk, com, net, org, app, dev, io, eu, de, at, info, local, lan, home, internal, ts.net) značkou `<host>` a řetězce 32+ znaků `[A-Za-z0-9_-]` značkou `<redacted>`. 4) Obsahuje-li výsledek `<phi>`, vrátí null. Prázdný řádek => null; delší než 300 znaků se zkrátí a doplní … Účinky: Žádné; čistá funkce. Chyby a meze: Redakce není zaručená: jméno hostitele s jinou koncovkou se značkou `<host>` nenahradí (adresa nastaveného serveru ano), volný text bez rozpoznaného vzoru zůstane. Proto obrazovka vyžaduje náhled. Volající: chybyProHlaseni a _hodnota. Životnost: Čistá funkce bez stavu.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

<a id="symbol-a5b707e38049e917"></a>
### `chybyProHlaseni`

**ID:** `SYMBOL-a5b707e38049e917` · **Umístění:** `mobile/lib/core/services/hlaseni_problemu.dart:104`

```dart
List<String> chybyProHlaseni(List<String> logRadky, {String? adresaServeru})
```

Vybere z logu chybové řádky a anonymizuje je.

**Vstupy, výsledek, účinky a meze:** Vstupy: Seznam řádků logu a volitelná adresa serveru. Výsledek: Nejvýše 40 posledních anonymizovaných chybových řádků. Postup: Ponechá řádky, které obsahují error, exception, failed, failure, fatal, crash, chyba, selhal, selhání, nepodařilo, ⛔, ❌, [E] nebo E/ (bez ohledu na velikost písmen); každý pošle přes anonymizujRadekHlaseni a vynechá null. Při více než 40 výsledcích vrátí posledních 40. Účinky: Žádné. Chyby a meze: Ostatní řádky logu (informační) se do balíčku nedostanou. Výběr podle slov není úplný seznam všech chyb. Volající: sestavHlaseniProblemu. Životnost: Čistá funkce.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

<a id="symbol-ad14ccf26379c6ed"></a>
### `_hodnota`

**ID:** `SYMBOL-ad14ccf26379c6ed` · **Umístění:** `mobile/lib/core/services/hlaseni_problemu.dart:117`

```dart
String _hodnota(String? v)
```

Připraví jednu hodnotu hlavičky balíčku.

**Vstupy, výsledek, účinky a meze:** Vstupy: Volitelný text. Výsledek: Anonymizovaný text, nebo nezjištěno / unknown. Postup: Prázdná nebo chybějící hodnota => nezjištěno / unknown. Jinak anonymizujRadekHlaseni bez adresy serveru; null => nezjištěno / unknown. Účinky: Žádné. Chyby a meze: Hodnota se zdravotní značkou `<phi>` se nahradí textem nezjištěno / unknown. Volající: sestavHlaseniProblemu pro verzi, sestavení, telefon a Android. Životnost: Čistá funkce.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

<a id="symbol-9371105fb2f1d641"></a>
### `sestavHlaseniProblemu`

**ID:** `SYMBOL-9371105fb2f1d641` · **Umístění:** `mobile/lib/core/services/hlaseni_problemu.dart:123`

```dart
String sestavHlaseniProblemu(HlaseniProblemuVstup v, {DateTime? ted})
```

Sestaví celý text balíčku Nahlásit problém z povolených polí.

**Vstupy, výsledek, účinky a meze:** Vstupy: HlaseniProblemuVstup a volitelný čas ted (pro testy). Výsledek: Víceřádkový text balíčku. Postup: Hlavička: created_utc (ISO UTC), app_version, app_build, server_version s pevnou větou, že ji aplikace nezná (správce ji najde v dohledu › Systém), phone (výrobce a model), android. Pak oddíl errors s počtem a řádky z chybyProHlaseni, nebo (žádné / none), a závěrečná věta, že balíček nemá zdravotní hodnoty, jména, e-maily, adresu serveru ani tokeny. Účinky: Žádné; nic neodesílá. Chyby a meze: Obsah je jen z pojmenovaných polí (allowlist). Věta o obsahu popisuje záměr; skutečný text ověří uživatel v náhledu. Volající: sestavHlaseniZAplikace a testy P6. Životnost: Čistá funkce; výsledek drží jen stav obrazovky.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

## Modul `mobile/lib/presentation/pages/diagnostics/nahlasit_problem_page.dart`

Nový soubor RUN9b (pin HEAD `ba26bfa482f44931238237fc114b7261fa872e1918c5699736b30af58f01333b`). Karty vznikly úplným ručním čtením zdroje; rozsahy určil lexikální lokátor bez analyzéru.

<a id="symbol-fab70d81b56246d9"></a>
### `NahlasitProblemPage`

**ID:** `SYMBOL-fab70d81b56246d9` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/nahlasit_problem_page.dart:13`

```dart
class NahlasitProblemPage
```

Obrazovka Nahlásit problém (Nastavení › Podpora).

**Vstupy, výsledek, účinky a meze:** Vstupy: Volitelné testovací náhrady sestav, otevritEmail a sdilet. Výsledek: StatefulWidget se stavem _NahlasitProblemPageState. Postup: Aplikace sestaví technický balíček, uživatel ho celý vidí, potvrdí náhled a odešle ho sám e-mailem nebo systémovým sdílením. Účinky: Sama nic neodesílá a nenavazuje spojení na servery projektu. Chyby a meze: Náhrady slouží jen testům; v aplikaci se používají skutečné zdroje. Volající: Route /nahlasit-problem (AppRouter), položka Nahlásit problém v Nastavení › Podpora. Životnost: Stav žije jen po dobu otevřené obrazovky.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

<a id="symbol-795c0aaf47eb4478"></a>
### `NahlasitProblemPage.new`

**ID:** `SYMBOL-795c0aaf47eb4478` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/nahlasit_problem_page.dart:23`

```dart
const NahlasitProblemPage({super.key, this.sestav, this.otevritEmail, this.sdilet})
```

Vytvoří obrazovku s volitelnými náhradami.

**Vstupy, výsledek, účinky a meze:** Vstupy: key, sestav, otevritEmail, sdilet. Výsledek: Instance NahlasitProblemPage. Postup: Const konstruktor jen přiřadí pole. Účinky: Žádné. Chyby a meze: Žádné vlastní kontroly. Volající: AppRouter (bez náhrad) a testy. Životnost: Const instance.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

<a id="symbol-3cefbba7083e5ed8"></a>
### `NahlasitProblemPage.createState`

**ID:** `SYMBOL-3cefbba7083e5ed8` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/nahlasit_problem_page.dart:39`

```dart
@override
  State<NahlasitProblemPage> createState()
```

Vytvoří stav obrazovky.

**Vstupy, výsledek, účinky a meze:** Vstupy: Žádné. Výsledek: Nový _NahlasitProblemPageState. Postup: Vrátí _NahlasitProblemPageState(). Účinky: Žádné. Chyby a meze: Žádné. Volající: Flutter při vložení widgetu. Životnost: Jednou na instanci prvku.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

<a id="symbol-a2798d7564135813"></a>
### `sestavHlaseniZAplikace`

**ID:** `SYMBOL-a2798d7564135813` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/nahlasit_problem_page.dart:43`

```dart
Future<String> sestavHlaseniZAplikace() async
```

Naplní vstup balíčku ze skutečných zdrojů aplikace.

**Vstupy, výsledek, účinky a meze:** Vstupy: AppBuildInfo.display, AppConfig.isDebugMode, DeviceContext.resolve (výrobce, model, verze OS), DiagnosticsService.recentRedactedLines(limit: 2000) a ServerConfig.origin. Výsledek: Future s textem balíčku ze sestavHlaseniProblemu. Postup: Zkusí načíst údaje zařízení (chyba => bez nich), vezme jen textové hodnoty klíčů device_manufacturer, device_model a os_version, sestavení release/debug podle AppConfig a až 2000 posledních už redigovaných řádků logu. Adresu serveru předá jen k náhradě. Účinky: Čte paměťový log a údaje zařízení; nic neukládá ani neodesílá. Chyby a meze: Chyba DeviceContext se pohltí a pole budou nezjištěná. Adresa serveru do textu nejde, slouží jen k přesné náhradě. Volající: _NahlasitProblemPageState._nacti, když test nepředal vlastní sestav. Životnost: Volá se jednou při otevření obrazovky.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

<a id="symbol-58498fa9cbf05894"></a>
### `sestavHlaseniZAplikace.s`

**ID:** `SYMBOL-58498fa9cbf05894` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/nahlasit_problem_page.dart:51`

```dart
String? s(String k)
```

Vrátí textovou hodnotu údaje zařízení podle klíče.

**Vstupy, výsledek, účinky a meze:** Vstupy: Klíč mapy zarizeni. Výsledek: String, nebo null pro chybějící či netextovou hodnotu. Postup: zarizeni?[k]; jen typ String projde. Účinky: Žádné. Chyby a meze: Při chybě načtení je zarizeni null a funkce vrací null. Volající: sestavHlaseniZAplikace. Životnost: Lokální funkce jednoho volání.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

<a id="symbol-1b499c831d27e36e"></a>
### `_NahlasitProblemPageState`

**ID:** `SYMBOL-1b499c831d27e36e` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/nahlasit_problem_page.dart:69`

```dart
class _NahlasitProblemPageState
```

Drží obsah balíčku, potvrzení náhledu a probíhající odeslání.

**Vstupy, výsledek, účinky a meze:** Vstupy: Widget s náhradami. Výsledek: Stav s poli _obsah, _prohlednuto a _busy. Postup: Po startu načte balíček. Odeslání povolí jen při načteném obsahu, zaškrtnutém potvrzení a bez probíhající akce. Účinky: Otevírá poštovní aplikaci nebo systémové sdílení až na pokyn uživatele. Chyby a meze: Bez načteného obsahu zůstanou tlačítka i zaškrtávátko vypnutá. Volající: Flutter přes createState. Životnost: Zanikne se zavřením obrazovky; potvrzení náhledu se neukládá.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

<a id="symbol-a6e2cdd3d76b8353"></a>
### `_NahlasitProblemPageState.initState`

**ID:** `SYMBOL-a6e2cdd3d76b8353` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/nahlasit_problem_page.dart:74`

```dart
@override
  void initState()
```

Spustí načtení balíčku při otevření.

**Vstupy, výsledek, účinky a meze:** Vstupy: Žádné. Výsledek: Žádný návratový údaj. Postup: super.initState() a _nacti() bez čekání. Účinky: Spustí asynchronní sestavení. Chyby a meze: Chyby řeší _nacti. Volající: Flutter. Životnost: Jednou za život stavu.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

<a id="symbol-65118ae36496b99f"></a>
### `_NahlasitProblemPageState._nacti`

**ID:** `SYMBOL-65118ae36496b99f` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/nahlasit_problem_page.dart:80`

```dart
Future<void> _nacti() async
```

Sestaví text balíčku a uloží ho do stavu.

**Vstupy, výsledek, účinky a meze:** Vstupy: widget.sestav nebo sestavHlaseniZAplikace. Výsledek: `Future<void>`; nastaví _obsah. Postup: Zavolá sestavení; při výjimce použije text (nepodařilo se sestavit / could not be built). Je-li widget připojen, nastaví _obsah. Účinky: setState. Chyby a meze: Chyba se nezobrazí jako hláška; uživatel uvidí náhradní text v náhledu. Volající: initState. Životnost: Jednou za otevření; nový pokus znamená obrazovku zavřít a otevřít.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

<a id="symbol-33539a5757bf6f86"></a>
### `_NahlasitProblemPageState._nacti.@setState:1`

**ID:** `SYMBOL-33539a5757bf6f86` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/nahlasit_problem_page.dart:87`

```dart
()
```

Zapíše hotový text balíčku do stavu.

**Vstupy, výsledek, účinky a meze:** Vstupy: Lokální text. Výsledek: Žádný. Postup: _obsah = text. Účinky: Překreslení obrazovky. Chyby a meze: Volá se jen při mounted. Volající: _nacti. Životnost: Jednorázové.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

<a id="symbol-866b737374112e42"></a>
### `_NahlasitProblemPageState._telo`

**ID:** `SYMBOL-866b737374112e42` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/nahlasit_problem_page.dart:90`

```dart
String _telo(AppLocalizations l10n)
```

Složí tělo zprávy: úvodní výzvu a balíček.

**Vstupy, výsledek, účinky a meze:** Vstupy: AppLocalizations (p6EmailUvod) a _obsah. Výsledek: Text: výzva k popisu, tři prázdné řádky a celý balíček. Postup: `'${p6EmailUvod}\n\n\n\n${_obsah}'`; chybějící obsah => prázdný text. Účinky: Žádné. Chyby a meze: Výzva žádá popis bez glykémií, dávek a jmen; co uživatel dopíše, aplikace nekontroluje. Volající: _sdilet a _email. Životnost: Čistá metoda nad aktuálním stavem.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

<a id="symbol-11215e480ee25279"></a>
### `_NahlasitProblemPageState._sdilet`

**ID:** `SYMBOL-11215e480ee25279` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/nahlasit_problem_page.dart:93`

```dart
Future<void> _sdilet(AppLocalizations l10n) async
```

Předá tělo zprávy systémovému sdílení.

**Vstupy, výsledek, účinky a meze:** Vstupy: AppLocalizations; widget.sdilet nebo Share.share. Výsledek: `Future<void>`. Postup: Vezme náhradu z testu, jinak Share.share(text, subject: p6Predmet). Účinky: Otevře systémový výběr aplikace; příjemce volí uživatel. Chyby a meze: Návrat ze sdílení nepotvrzuje doručení. Výjimka sdílení se zde nechytá. Volající: Tlačítko Sdílet jinou aplikací a záložní cesta z _email. Životnost: Na každé klepnutí.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

<a id="symbol-18f4f9ea1c97262c"></a>
### `_NahlasitProblemPageState._sdilet.@callback:1`

**ID:** `SYMBOL-18f4f9ea1c97262c` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/nahlasit_problem_page.dart:95`

```dart
(String t, String p)
```

Výchozí sdílení přes balíček share_plus.

**Vstupy, výsledek, účinky a meze:** Vstupy: Text a předmět. Výsledek: `Future<void>`. Postup: await Share.share(t, subject: p). Účinky: Systémové sdílení. Chyby a meze: Bez vlastního ošetření chyb. Volající: _sdilet, když test nepředal náhradu. Životnost: Na každé použití.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

<a id="symbol-a6fe7987d22cd730"></a>
### `_NahlasitProblemPageState._email`

**ID:** `SYMBOL-a6fe7987d22cd730` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/nahlasit_problem_page.dart:101`

```dart
Future<void> _email() async
```

Otevře poštovní aplikaci s předvyplněnou zprávou na kontakt projektu.

**Vstupy, výsledek, účinky a meze:** Vstupy: Stav (_busy, _obsah), AppLocalizations a konstanta kKontaktProjektu; widget.otevritEmail nebo launchUrl. Výsledek: `Future<void>`. Postup: Při probíhající akci nebo bez obsahu skončí. Nastaví _busy, složí mailto URI s předmětem p6Predmet a tělem _telo (kódování %20 podle RFC 6068) a zkusí ho otevřít. Když se pošta neotevře nebo vyhodí výjimku, ukáže hlášku p6EmailNejde s adresou a otevře systémové sdílení. Nakonec vrátí _busy. Účinky: Otevře poštovní aplikaci, případně sdílení. Balíček je v těle mailto odkazu, který uživatel vidí v poště před odesláním. Chyby a meze: Výjimka otevření se bere jako neúspěch. Odeslání e-mailu aplikace nepotvrzuje; zprávu odesílá uživatel v poště. Volající: Tlačítko Odeslat e-mailem. Životnost: Jedno klepnutí = jeden pokus; _busy brání souběhu.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

<a id="symbol-90c2845cc2f15d8d"></a>
### `_NahlasitProblemPageState._email.@setState:1`

**ID:** `SYMBOL-90c2845cc2f15d8d` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/nahlasit_problem_page.dart:104`

```dart
()
```

Označí probíhající akci.

**Vstupy, výsledek, účinky a meze:** Vstupy: Žádné. Výsledek: Žádný. Postup: _busy = true. Účinky: Překreslení; tlačítka se vypnou. Chyby a meze: Žádné. Volající: _email. Životnost: Jednou na pokus.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

<a id="symbol-89a35372beb7430d"></a>
### `_NahlasitProblemPageState._email.@callback:1`

**ID:** `SYMBOL-89a35372beb7430d` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/nahlasit_problem_page.dart:114`

```dart
(Uri u)
```

Výchozí otevření odkazu přes url_launcher.

**Vstupy, výsledek, účinky a meze:** Vstupy: Uri. Výsledek: `Future<bool>` z launchUrl. Postup: launchUrl(u). Účinky: Otevře poštovní aplikaci. Chyby a meze: False nebo výjimka vede na sdílení. Volající: _email, když test nepředal náhradu. Životnost: Na každý pokus.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

<a id="symbol-1e498f10d716cbef"></a>
### `_NahlasitProblemPageState._email.@setState:2`

**ID:** `SYMBOL-1e498f10d716cbef` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/nahlasit_problem_page.dart:129`

```dart
()
```

Ukončí probíhající akci.

**Vstupy, výsledek, účinky a meze:** Vstupy: Žádné. Výsledek: Žádný. Postup: _busy = false (jen při mounted). Účinky: Překreslení. Chyby a meze: Žádné. Volající: finally v _email. Životnost: Jednou na pokus.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

<a id="symbol-1e17886a75b996ca"></a>
### `_NahlasitProblemPageState._zakodujDotaz`

**ID:** `SYMBOL-1e17886a75b996ca` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/nahlasit_problem_page.dart:135`

```dart
static String _zakodujDotaz(Map<String, String> p)
```

Zakóduje parametry mailto ručně.

**Vstupy, výsledek, účinky a meze:** Vstupy: Mapa parametrů (subject, body). Výsledek: Text dotazu klíč=hodnota spojený znakem &. Postup: Hodnoty přes Uri.encodeComponent (mezera jako %20), protože Uri(queryParameters:) kóduje mezeru jako + a pošta to v mailto nečte. Účinky: Žádné. Chyby a meze: Klíče se nekódují; používají se jen pevné klíče subject a body. Volající: _email. Životnost: Statická čistá metoda.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

<a id="symbol-4c86714055414095"></a>
### `_NahlasitProblemPageState._zakodujDotaz.@map:1`

**ID:** `SYMBOL-4c86714055414095` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/nahlasit_problem_page.dart:136`

```dart
(e)
```

Převede jednu dvojici na klíč=hodnota.

**Vstupy, výsledek, účinky a meze:** Vstupy: MapEntry. Výsledek: Text. Postup: `'${e.key}=${Uri.encodeComponent(e.value)}'`. Účinky: Žádné. Chyby a meze: Žádné. Volající: _zakodujDotaz. Životnost: Čistá.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

<a id="symbol-f119651d7b8dba68"></a>
### `_NahlasitProblemPageState.build`

**ID:** `SYMBOL-f119651d7b8dba68` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/nahlasit_problem_page.dart:139`

```dart
@override
  Widget build(BuildContext context)
```

Vykreslí obrazovku Nahlásit problém.

**Vstupy, výsledek, účinky a meze:** Vstupy: Kontext, AppLocalizations a stav. Výsledek: Scaffold s titulkem p6Titulek. Postup: Úvod p6Uvod a věta p6CoNeobsahuje, nadpis Náhled celého obsahu, karta s náhledem (do načtení kruhový indikátor, pak posuvný výběrový text ve strojovém písmu, nejvýš 360 bodů na výšku), zaškrtávátko p6Prohlednuto, tlačítko Odeslat e-mailem na kontakt projektu a tlačítko Sdílet jinou aplikací. Obě tlačítka povolí jen načtený obsah, zaškrtnuté potvrzení a žádná probíhající akce. Účinky: Žádné mimo vykreslení. Chyby a meze: Vykreslení na telefonu nebylo ověřeno. Volající: Flutter. Životnost: Při každém setState.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

<a id="symbol-daefaa464e70d026"></a>
### `_NahlasitProblemPageState.build.@onChanged:1`

**ID:** `SYMBOL-daefaa464e70d026` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/nahlasit_problem_page.dart:193`

```dart
(v)
```

Přepne potvrzení náhledu.

**Vstupy, výsledek, účinky a meze:** Vstupy: Nová hodnota zaškrtávátka. Výsledek: Žádný. Postup: setState(_prohlednuto = v ?? false). Bez načteného obsahu je onChanged null (vypnuto). Účinky: Překreslení. Chyby a meze: Žádné. Volající: CheckboxListTile p6_prohlednuto. Životnost: Na každé klepnutí.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

<a id="symbol-bae05127525c1e15"></a>
### `_NahlasitProblemPageState.build.@onChanged:1.@setState:1`

**ID:** `SYMBOL-bae05127525c1e15` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/nahlasit_problem_page.dart:193`

```dart
()
```

Zapíše potvrzení náhledu.

**Vstupy, výsledek, účinky a meze:** Vstupy: v. Výsledek: Žádný. Postup: _prohlednuto = v ?? false. Účinky: Překreslení. Chyby a meze: Žádné. Volající: build.@onChanged:1. Životnost: Na každé klepnutí.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

<a id="symbol-a819c3f82fe7104b"></a>
### `_NahlasitProblemPageState.build.@onPressed:1`

**ID:** `SYMBOL-a819c3f82fe7104b` · **Umístění:** `mobile/lib/presentation/pages/diagnostics/nahlasit_problem_page.dart:208`

```dart
()
```

Spustí sdílení jinou aplikací.

**Vstupy, výsledek, účinky a meze:** Vstupy: l10n z build. Výsledek: Žádný. Postup: _sdilet(l10n). Účinky: Systémové sdílení. Chyby a meze: Povoleno jen za stejných podmínek jako e-mail. Volající: OutlinedButton p6_sdilet. Životnost: Na každé klepnutí.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech třech stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup Nahlásit problém](../../uzivatel/diagnostika.md#nahlasit-problem), [ruční diagnostika](../../technika/diagnostika-mobil.md) a [společné maskování](../../uzivatel/diagnostika.md#co-automatické-maskování-dělá).

