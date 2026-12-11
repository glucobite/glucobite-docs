# Importní stránka a Dart výběr JSON: úplná reference

[Reference](../README.md) · [Technický průchod](../../technika/import-katalogu-obrazovka.md) · [Návod](../../uzivatel/import-katalogu.md)

Všech 66 symbolů obrazovky a 10 symbolů Dart obalu výběru. Vybraná původní logika doložena 95 izolovanými kontrolami; úplný render a nativní Android nebyly vykonány.

## Modul `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart`

<a id="symbol-7c709dc3d6640e75"></a>
### `_jidlaZDb`

**ID:** `SYMBOL-7c709dc3d6640e75` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:46`

```dart
Future<JidlaVTelefonu> _jidlaZDb()
```

Připraví názvy místních předloh pro kontrolu duplicit.

**Vstupy, výsledek, účinky a meze:** Čte mealDao.getAll bez limitu: skutečné DAO vybírá aktivní jídla. Vrátí všechny názvy a samostatně názvy se serverId==null. Nula nebo záporné ID se tu nepovažují za nesynchronizované. Chybu DAO nezachytí; nepřidává filtr účtu, izolaci zajišťuje okolní správa místní DB.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-9c755392233e7a64"></a>
### `_jeOnlineVychozi`

**ID:** `SYMBOL-9c755392233e7a64` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:57`

```dart
bool _jeOnlineVychozi()
```

Získá předběžnou informaci o připojení.

**Vstupy, výsledek, účinky a meze:** Registrovaná ConnectivityService dodá isOnline. Bez registrace vrátí true, což dovolí pokus; nejde o ověření dosažitelnosti backendu.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-92300a86fc66a4a2"></a>
### `_apiVychozi`

**ID:** `SYMBOL-92300a86fc66a4a2` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:61`

```dart
MealCatalogApiClient _apiVychozi()
```

Vytvoří katalogového HTTP klienta se sdíleným připojením aplikace.

**Vstupy, výsledek, účinky a meze:** Přebírá Dio z registrovaného ApiClient. Chybějící registrace může vyhodit; samotné vytvoření ještě nic neposílá.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-21d6139c536cfecd"></a>
### `textDuvodu`

**ID:** `SYMBOL-21d6139c536cfecd` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:66`

```dart
String textDuvodu(
  AppLocalizations l10n,
  String? kod, {
  String? pole,
  String? zeServeru,
})
```

Přeloží důvod odmítnutí nebo přeskočení jedné položky.

**Vstupy, výsledek, účinky a meze:** Známé kódy validace, duplicit, prázdného doplnění, neshody porce a osobního limitu mají lokalizovaný text. Pole null se zobrazí jako ?. Neznámý kód použije zeServeru, i prázdný text, nebo obecný důvod; známý kód serverovou formulaci nepřebírá.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-2a2b7d2100153e14"></a>
### `textChybySouboru`

**ID:** `SYMBOL-2a2b7d2100153e14` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:116`

```dart
String textChybySouboru(AppLocalizations l10n, ChybaSouboruKatalogu e)
```

Přeloží chybu celého souboru nebo přenosu.

**Vstupy, výsledek, účinky a meze:** Rozlišuje JSON, neznámý klíč, verzi, počet, velikost, četnost, starý server, offline, příponu a více uzavřených bloků kódu. Kód multiple_code_blocks vrací „Vložte jen odpověď AI (bez celé konverzace).“ Server_error/server_invalid sdílejí serverovou chybu; ostatní kódy obecný formát. Detail se použije jen u neznámého klíče a počtu.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-ea0bc5a38d49c4c7"></a>
### `_textVarovani`

**ID:** `SYMBOL-ea0bc5a38d49c4c7` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:147`

```dart
String _textVarovani(AppLocalizations l10n, String kod)
```

Přeloží nezávazné upozornění u položky náhledu.

**Vstupy, výsledek, účinky a meze:** Sedm známých kódů pokrývá součet maker, vysoké sacharidy, energii, kus bez hmotnosti, chybějící sacharidy, koncovou značku odhadu a evidovaný původ AI. Nový neznámý kód se ukáže doslova. Varování samo neurčuje možnost zaškrtnutí.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-e0f00b203e3ad699"></a>
### `_popisPolozky`

**ID:** `SYMBOL-e0f00b203e3ad699` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:158`

```dart
String _popisPolozky(AppLocalizations l10n, PolozkaKatalogu p)
```

Složí čitelný přehled porce a známých živin.

**Vstupy, výsledek, účinky a meze:** Porce a jednotka jsou vždy, hmotnost v závorce pouze známá. Sacharidy neznámé mají ?, energie a ostatní makra se při null vynechají. Známá nula se vypíše. Používá cisloVyzivy a oddělení tečkami; nepřepočítává na 100 g.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-b52b8c9ff9750933"></a>
### `exportovatKatalog`

**ID:** `SYMBOL-b52b8c9ff9750933` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:176`

```dart
Future<void> exportovatKatalog(
  BuildContext context, {
  MealCatalogApiClient? api,
  bool? online,
})
```

Vyžádá serverový katalog a otevře sdílení JSON souboru.

**Vstupy, výsledek, účinky a meze:** Offline skončí hláškou. Po úvodní dvousekundové zprávě čeká na export, dočasný adresář, zápis souboru podle místního dne a Share.shareXFiles s application/json. Typované chyby lokalizuje, ostatní vloží do textu. Nečeká na předchozí sync, nehlídá souběh ani mounted a nemaže dočasný soubor; stejný den znamená stejnou cestu.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-1e2d24fe9308731f"></a>
### `_Faze`

**ID:** `SYMBOL-1e2d24fe9308731f` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:217`

```dart
enum _Faze
```

Vyjmenuje čtyři stavy importní obrazovky.

**Vstupy, výsledek, účinky a meze:** Uvod nabízí zdroje, nahled výběr, prace čekání na server a souhrn výsledek. PopScope zakazuje běžný návrat pouze v prace. Lokální načítání ani čekání na potvrzení nemají samostatnou pracovní fázi.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-a27e17269caa1258"></a>
### `ZdrojImportu`

**ID:** `SYMBOL-a27e17269caa1258` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:219`

```dart
enum ZdrojImportu
```

Odliší ruční dokument od návrhu asistenta v aplikaci.

**Vstupy, výsledek, účinky a meze:** Soubor zahrnuje i ruční vložení textu ChatGPT a posílá source import. Ai posílá source ai, zakazuje doplnění existujících položek a mění náhled/tlačítka. Název s (odhad) není náhradou tohoto enumu.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-63a7de8ff7103959"></a>
### `MealCatalogImportPage`

**ID:** `SYMBOL-63a7de8ff7103959` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:230`

```dart
class MealCatalogImportPage
```

Zprostředkuje načtení, náhled, kontrolu a import katalogu.

**Vstupy, výsledek, účinky a meze:** Přijímá volitelný počáteční dokument a zdroj i náhrady API, výběru, seznamu jídel, online stavu a následného sync. Nevytváří události snědení. Uložení předloh provádí backend po druhém požadavku.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-560582ffe37a9e79"></a>
### `MealCatalogImportPage.new`

**ID:** `SYMBOL-560582ffe37a9e79` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:231`

```dart
const MealCatalogImportPage({
    super.key,
    this.api,
    this.vyberSouboru,
    this.jidlaVTelefonu,
    this.jeOnline,
    this.poImportu,
    this.pocatecniDokument,
    this.zdroj = ZdrojImportu.soubor,
  })
```

Nastaví vstupní dokument, původ a služby importní stránky.

**Vstupy, výsledek, účinky a meze:** Všechny náhrady jsou volitelné, zdroj výchozí soubor a počáteční dokument null. Ai bez počátečního dokumentu není v konstruktoru zakázáno; taková stránka zůstane na úvodu s čekáním. Skutečný volající asistent dokument předává.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-c8dec568728a6d11"></a>
### `MealCatalogImportPage.createState`

**ID:** `SYMBOL-c8dec568728a6d11` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:258`

```dart
State<MealCatalogImportPage> createState()
```

Vytvoří vlastní stav importní stránky.

**Vstupy, výsledek, účinky a meze:** Nový State začíná úvodem, prázdnými řádky, výběrem i souhrnem a bez chyby. Uchování během změny parametrů neprovází vlastní didUpdateWidget.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-e85d047e149b5780"></a>
### `_MealCatalogImportPageState`

**ID:** `SYMBOL-e85d047e149b5780` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:262`

```dart
class _MealCatalogImportPageState
```

Drží přechodný náhled, výběr a výsledek importu.

**Vstupy, výsledek, účinky a meze:** Obsah je pouze v paměti stránky. Není čítač generace načtení, účetní generace ani zámek opakovaných importních volání. Po zániku se běžící síť neruší; řada pokračování pouze ověří mounted.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-980c98661e96e67b"></a>
### `_MealCatalogImportPageState._api`

**ID:** `SYMBOL-980c98661e96e67b` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:271`

```dart
MealCatalogApiClient get _api
```

Zvolí injektovaného nebo výchozího klienta.

**Vstupy, výsledek, účinky a meze:** Getter se vyhodnocuje u každého použití; bez náhrady vytvoří klienta nad aktuálně registrovaným Dio. Nejde o zachycení identity účtu pro obě fáze.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-365c15ec94f8d73a"></a>
### `_MealCatalogImportPageState._online`

**ID:** `SYMBOL-365c15ec94f8d73a` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:272`

```dart
bool get _online
```

Přečte online stav v okamžiku spuštění importu.

**Vstupy, výsledek, účinky a meze:** Použije volitelnou funkci nebo registraci ConnectivityService. Kontrola proběhne jednou před vytvořením požadavku, nikoli znovu mezi dry_run a zápisem.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-2b150c8b5193b1a6"></a>
### `_MealCatalogImportPageState._zAi`

**ID:** `SYMBOL-2b150c8b5193b1a6` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:273`

```dart
bool get _zAi
```

Rozhodne o variantě náhledu podle zdroje.

**Vstupy, výsledek, účinky a meze:** True pouze pro ZdrojImportu.ai. Nerozhoduje podle názvů položek nebo obsahu schránky.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-e63b58f8b25278d9"></a>
### `_MealCatalogImportPageState._zdrojProServer`

**ID:** `SYMBOL-e63b58f8b25278d9` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:274`

```dart
String get _zdrojProServer
```

Převede variantu na serverový původ.

**Vstupy, výsledek, účinky a meze:** Ai vrací ai, ruční soubor či schránka import. Původ je argumentem klienta/query, ne povoleným polem katalogové JSON obálky.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-f9ee286f375573b3"></a>
### `_MealCatalogImportPageState.initState`

**ID:** `SYMBOL-f9ee286f375573b3` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:276`

```dart
void initState()
```

Odloží zpracování počátečního dokumentu po prvním snímku.

**Vstupy, výsledek, účinky a meze:** Pokud je dokument nenull, zaregistruje callback kvůli dostupnosti lokalizací. Nečeká na jeho Future; bez dokumentu neplánuje žádné načítání.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-c997ac7d40fef254"></a>
### `_MealCatalogImportPageState.initState.@addPostFrameCallback:1`

**ID:** `SYMBOL-c997ac7d40fef254` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:282`

```dart
(_)
```

Po prvním snímku spustí automatický náhled.

**Vstupy, výsledek, účinky a meze:** Mounted chrání zaniklou stránku. Zpracování je unawaited; jeho obecné nezachycené chyby se tím nemění na vysvětlení v UI.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-18c1b14c784dd8e9"></a>
### `_MealCatalogImportPageState.initState.@addPostFrameCallback:1.@_zpracovat:1`

**ID:** `SYMBOL-18c1b14c784dd8e9` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:283`

```dart
()
```

Vrátí původně zachycený dokument automatickému zpracování.

**Vstupy, výsledek, účinky a meze:** Nečte soubor ani schránku a nic neodesílá. Zachycená hodnota pochází z initState.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-d78a4e2eb5427ea0"></a>
### `_MealCatalogImportPageState._snack`

**ID:** `SYMBOL-d78a4e2eb5427ea0` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:288`

```dart
void _snack(String text)
```

Nahradí aktuální krátkou zprávu importu.

**Vstupy, výsledek, účinky a meze:** Pouze při mounted; skryje aktuální snackbar a ukáže nový text. Nemění fázi ani trvalou chybu pod vstupy.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-2584c34f13eb3852"></a>
### `_MealCatalogImportPageState._kopirovatPrompt`

**ID:** `SYMBOL-2584c34f13eb3852` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:295`

```dart
Future<void> _kopirovatPrompt()
```

Zkopíruje předpřipravené zadání pro externí AI.

**Vstupy, výsledek, účinky a meze:** Čeká na Clipboard.setData s původním českým kPromptProAi a potom potvrdí přes _snack. Chybu schránky nezachytí. Tímto úkonem se nic neposílá službě AI.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-913f10ce531f5e19"></a>
### `_MealCatalogImportPageState._sdiletVzor`

**ID:** `SYMBOL-913f10ce531f5e19` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:301`

```dart
Future<void> _sdiletVzor()
```

Načte ukázkový asset a nabídne jeho JSON soubor ke sdílení.

**Vstupy, výsledek, účinky a meze:** Asset uloží pod pevným glucobite-katalog-vzor.json v dočasném adresáři a předá systémovému Share. Catch převádí každou chybu na exportní hlášku; _snack ji po zániku stránky neukáže. Operace nemá zámek ani rušení po zániku.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-cbd0a43b1170e697"></a>
### `_MealCatalogImportPageState._vybratSoubor`

**ID:** `SYMBOL-cbd0a43b1170e697` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:317`

```dart
Future<void> _vybratSoubor()
```

Získá obsah souboru a předá platnou příponu lokální validaci.

**Vstupy, výsledek, účinky a meze:** Typované chyby výběru přeloží na nedostupnost, velikost nebo čtení. Null je tiché zrušení. Po návratu ověří mounted, příponu .json bez rozlišení velikosti a potom parsuje bajty. Jiné výjimky propagují.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-f4dc2976ca58d2a5"></a>
### `_MealCatalogImportPageState._vybratSoubor.@setState:1`

**ID:** `SYMBOL-f4dc2976ca58d2a5` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:335`

```dart
()
```

Označí nepodporovanou příponu souboru.

**Vstupy, výsledek, účinky a meze:** Nastaví _chyba na lokalizovanou zprávu. Neparsuje obsah, nemaže předchozí řádky a nemění fázi.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-b04e6d7f2b8ae3ef"></a>
### `_MealCatalogImportPageState._vybratSoubor.@_zpracovat:1`

**ID:** `SYMBOL-b04e6d7f2b8ae3ef` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:339`

```dart
()
```

Dekóduje vybrané bajty jako omezený JSON.

**Vstupy, výsledek, účinky a meze:** Volá původní nacistJson. UTF-8, velikost a JSON chyby se zde mění na ChybaSouboruKatalogu zachycenou _zpracovat.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-5a515323b615da34"></a>
### `_MealCatalogImportPageState._vlozitZeSchranky`

**ID:** `SYMBOL-5a515323b615da34` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:342`

```dart
Future<void> _vlozitZeSchranky()
```

Načte prostý text schránky pro katalogový náhled.

**Vstupy, výsledek, účinky a meze:** Po await ověří mounted. Null nebo pouze mezery ukáže jako prázdnou schránku, jinak použije nacistJsonText včetně podporovaného bloku kódu. Chyba systémového čtení nemá vlastní catch.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-fd4dd55fb302d9d4"></a>
### `_MealCatalogImportPageState._vlozitZeSchranky.@_zpracovat:1`

**ID:** `SYMBOL-fd4dd55fb302d9d4` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:351`

```dart
()
```

Předá text schránky parseru katalogu.

**Vstupy, výsledek, účinky a meze:** Parser hlídá limit celého textu a vybírá podporovaný JSON obsah. Samotná obsluha nepřepisuje text a nevykonává jeho kód.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-8cbedabcf460eb6d"></a>
### `_MealCatalogImportPageState._zpracovat`

**ID:** `SYMBOL-8cbedabcf460eb6d` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:354`

```dart
Future<void> _zpracovat(Object? Function() nacist)
```

Spojí dokument s místními názvy a vytvoří výběrový náhled.

**Vstupy, výsledek, účinky a meze:** Nejprve synchronně zavolá nacist, pak čeká na místní jídla a sestaví původní sestavitNahled se zdrojAi. Při úspěchu nastaví nové řádky a výchozí výběr; chytá jen ChybaSouboruKatalogu. Starší pomalé načtení může přepsat novější, protože nemá generaci.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-42b86ea5d0eca19f"></a>
### `_MealCatalogImportPageState._zpracovat.@setState:1`

**ID:** `SYMBOL-42b86ea5d0eca19f` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:367`

```dart
()
```

Nahradí kompletní obsah náhledu po úspěšné validaci.

**Vstupy, výsledek, účinky a meze:** Přepíše _radky, vymaže výběr a vybere jen vychoziVybrano, vymaže chybu a přepne na nahled. Existující duplicity se tedy ručně znovu vybírají.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-fd1d8d04d92b837e"></a>
### `_MealCatalogImportPageState._zpracovat.@setState:2`

**ID:** `SYMBOL-fd1d8d04d92b837e` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:380`

```dart
()
```

Zapíše lokalizovanou chybu celého dokumentu.

**Vstupy, výsledek, účinky a meze:** Po kontrole mounted nastaví jen _chyba. Nevyčistí starší náhled ani nezmění fázi; obvyklá cesta z úvodu chybu ukáže pod tlačítky.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-5b35ff8deb06f4af"></a>
### `_MealCatalogImportPageState._importovat`

**ID:** `SYMBOL-5b35ff8deb06f4af` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:384`

```dart
Future<void> _importovat()
```

Provede dvoufázové uložení vybraných předloh.

**Vstupy, výsledek, účinky a meze:** Online a neprázdný validní výběr → dry_run. Nula created/filled vede přímo do souhrnu bez zápisu; částečné odmítnutí vyžádá potvrzení. Druhá fáze znovu odešle stejný vybraný dokument, i odmítnuté řádky. Úspěch nastaví souhrn a spustí sync bez čekání na dokončení. Offline/server_error při zápisu označí nejistotu, ostatní typované chyby vrátí náhled. Obecné chyby mohou nechat prace.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-a4e48380d5211e73"></a>
### `_MealCatalogImportPageState._importovat.@setState:1`

**ID:** `SYMBOL-a4e48380d5211e73` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:394`

```dart
()
```

Zahájí pracovní fázi kontroly serverem.

**Vstupy, výsledek, účinky a meze:** Nastaví prace a text Kontroluji; běžný návrat je ve widgetu zablokován. Samotná metoda nevytváří zámek pro další přímé vyvolání.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-dabbef7f2033b204"></a>
### `_MealCatalogImportPageState._importovat.@setState:2`

**ID:** `SYMBOL-dabbef7f2033b204` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:410`

```dart
()
```

Po typované chybě kontroly vrátí náhled.

**Vstupy, výsledek, účinky a meze:** Následuje krátká lokalizovaná zpráva a return. K zápisovému požadavku nedojde, výběr zůstává.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-5d0868c37ffce4b3"></a>
### `_MealCatalogImportPageState._importovat.@where:1`

**ID:** `SYMBOL-5d0868c37ffce4b3` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:417`

```dart
(v)
```

Vybere řádky, které kontrola označila jako nezapisovatelné.

**Vstupy, výsledek, účinky a meze:** Pouze created a filled jsou úspěšné stavy. Jiný status včetně budoucího neznámého spadne mezi nepujde; flag kontrola.dryRun se nekontroluje.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-464f3a6ebb1fc1da"></a>
### `_MealCatalogImportPageState._importovat.@setState:3`

**ID:** `SYMBOL-464f3a6ebb1fc1da` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:422`

```dart
()
```

Vytvoří souhrn, když kontrola nepřipustila žádný zápis.

**Vstupy, výsledek, účinky a meze:** Mapuje výsledky na celý původní soubor, nastaví nejistotu false a fázi souhrn. Chybějící serverové řádky mohou být unknown i současně s hláškou, že server nic nepřidá. Sync se v této větvi nespouští.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-2ef7c5207953bfc4"></a>
### `_MealCatalogImportPageState._importovat.@setState:4`

**ID:** `SYMBOL-2ef7c5207953bfc4` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:438`

```dart
()
```

Zastaví pracovní indikaci před otázkou na částečný import.

**Vstupy, výsledek, účinky a meze:** Nastaví nahled před otevřením dialogu; zrušení ponechá náhled a výběr. Opravuje historické nekonečné čekání indikátoru při otevřeném dialogu.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-d428866d60135473"></a>
### `_MealCatalogImportPageState._importovat.@setState:5`

**ID:** `SYMBOL-d428866d60135473` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:445`

```dart
()
```

Zahájí vlastní serverový zápis.

**Vstupy, výsledek, účinky a meze:** Prace a text Importuji. Původní požadavek poz už byl sestaven před kontrolou a odesílá se znovu s dryRun false.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-f986ac4a8f697d95"></a>
### `_MealCatalogImportPageState._importovat.@setState:6`

**ID:** `SYMBOL-f986ac4a8f697d95` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:457`

```dart
()
```

Zobrazí úspěšně přijatou odpověď zápisu.

**Vstupy, výsledek, účinky a meze:** Vytvoří úplný souhrn, nejistotu false a fázi souhrn. Stav ještě neznamená stažení nových položek do telefonu; sync se teprve zahájí po tomto bloku.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-658f93a164f54c72"></a>
### `_MealCatalogImportPageState._importovat.@catchError:1`

**ID:** `SYMBOL-658f93a164f54c72` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:469`

```dart
(Object e)
```

Zachytí asynchronní chybu následné synchronizace.

**Vstupy, výsledek, účinky a meze:** Zapíše jen debug text, souhrn nepřepne na chybu a nenabídne vlastní opakování. Skutečná DB ani server se v ověřovacím nosiči nepoužily.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-4da82066c4b759f4"></a>
### `_MealCatalogImportPageState._importovat.@setState:7`

**ID:** `SYMBOL-4da82066c4b759f4` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:476`

```dart
()
```

Označí nejistý výsledek zápisového požadavku.

**Vstupy, výsledek, účinky a meze:** Pro offline nebo server_error vymaže podrobný souhrn, nastaví nejistotu true a souhrn fázi. Neprovádí rollback ani automatické opakování importu; následuje pokus o sync.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-88cfb37ea2f15c7b"></a>
### `_MealCatalogImportPageState._importovat.@catchError:2`

**ID:** `SYMBOL-88cfb37ea2f15c7b` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:483`

```dart
(Object e)
```

Zapíše chybu synchronizace po nejistém importu.

**Vstupy, výsledek, účinky a meze:** Catch nevyjasní stav serverového zápisu. Zpráva zůstává pouze v debug výstupu a stránka ukazuje obecnou nejistotu.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-caae02986035c0a2"></a>
### `_MealCatalogImportPageState._importovat.@setState:8`

**ID:** `SYMBOL-caae02986035c0a2` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:487`

```dart
()
```

Vrátí náhled po jiné typované chybě samotného importu.

**Vstupy, výsledek, účinky a meze:** Platí například pro server_invalid, rate_limited a server_old. Následuje snackbar; tato větev nevytvoří nejistý souhrn ani nespustí sync. Neplatná odpověď ale sama nedokazuje nulový serverový účinek.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-0d958b64a66c4a7d"></a>
### `_MealCatalogImportPageState._syncPoImportu`

**ID:** `SYMBOL-0d958b64a66c4a7d` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:493`

```dart
static Future<void> _syncPoImportu()
```

Spustí běžnou synchronizaci, pokud je služba registrována.

**Vstupy, výsledek, účinky a meze:** Bez registrace tiše skončí. Jinak čeká na SyncService.sync a nechá chybu volajícímu catchError. Metoda nevynucuje samostatný dokončený pull katalogu ani úspěšné stažení konkrétní položky.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-41d847fe9f4a4b33"></a>
### `_MealCatalogImportPageState._potvrditPoKontrole`

**ID:** `SYMBOL-41d847fe9f4a4b33` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:498`

```dart
Future<bool?> _potvrditPoKontrole(List<VysledekPolozky> nepujde)
```

Vyžádá souhlas s pokračováním po částečném odmítnutí.

**Vstupy, výsledek, účinky a meze:** Dialog vypíše počet a důvod pro každý neúspěšný serverový řádek. True znamená pokračovat, false nebo null zrušit; dokument se tím nepřefiltruje. Render a fyzické volby byly pouze staticky přečtené.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="ui-449f7a6c40e7fa4e"></a>

**Místo otevření (dialog)** `UI-449f7a6c40e7fa4e` · `showDialog` · `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:500`: když serverová kontrola část položek odmítne, otevře dialog „Kontrola serverem“ s počtem a důvodem u každé odmítnuté položky a volbami „Zpět“ a „Importovat ostatní“. Jen „Importovat ostatní“ spustí import zbylých položek; Zpět nebo zavření import nezahájí.

<a id="symbol-7f66b4eef876358c"></a>
### `_MealCatalogImportPageState._potvrditPoKontrole.@builder:1`

**ID:** `SYMBOL-7f66b4eef876358c` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:502`

```dart
(ctx)
```

Sestaví posuvný seznam odmítnutí kontroly.

**Vstupy, výsledek, účinky a meze:** Název má fallback #index+1, důvod přes textDuvodu; dvě akce zavírají dialog s bool. Samotný obsah nic nezapisuje.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-51782247c730fb17"></a>
### `_MealCatalogImportPageState._potvrditPoKontrole.@builder:1.@onPressed:1`

**ID:** `SYMBOL-51782247c730fb17` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:526`

```dart
()
```

Zruší pokračování částečného importu.

**Vstupy, výsledek, účinky a meze:** Navigator.pop false; čekající metoda ponechá náhled a dosavadní výběr.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-d41e26457476b9e1"></a>
### `_MealCatalogImportPageState._potvrditPoKontrole.@builder:1.@onPressed:2`

**ID:** `SYMBOL-d41e26457476b9e1` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:531`

```dart
()
```

Potvrdí import původně vybraných položek.

**Vstupy, výsledek, účinky a meze:** Navigator.pop true. Teprve pokračování _importovat odešle druhý požadavek a server znovu vyhodnotí všechny vybrané položky.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-b6beaa7b0d390359"></a>
### `_MealCatalogImportPageState.build`

**ID:** `SYMBOL-b6beaa7b0d390359` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:539`

```dart
Widget build(BuildContext context)
```

Zvolí nadpis a obsah podle fáze a ochrání běžný návrat při serverové práci.

**Vstupy, výsledek, účinky a meze:** PopScope.canPop je false právě v prace. SafeArea obsahuje úvod, náhled, pracovní indikátor nebo souhrn. Chyba mimo typovaný catch může ponechat prace s nepřístupným běžným návratem. Bez skutečného Flutter vykreslení.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-b8e5959840c5ed3f"></a>
### `_MealCatalogImportPageState._uvod`

**ID:** `SYMBOL-b8e5959840c5ed3f` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:567`

```dart
Widget _uvod(AppLocalizations l10n)
```

Nabídne zdroje ručního importu nebo stav převzetí AI návrhu.

**Vstupy, výsledek, účinky a meze:** Ruční úvod obsahuje vysvětlení, varování, kopírování promptu, sdílení vzoru, výběr a schránku i chybu. Ai úvod nemá tyto nástroje: čeká na dokument, nebo ukáže chybu a návrat.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-25793c50010041bd"></a>
### `_MealCatalogImportPageState._uvod.@onPressed:1`

**ID:** `SYMBOL-25793c50010041bd` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:585`

```dart
()
```

Vrátí se z neplatného AI návrhu k předchozí stránce.

**Vstupy, výsledek, účinky a meze:** Navigator.pop bez výsledku. Není náhradním vstupem pro nový soubor a nezapisuje předlohy.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-a2621cf6fc0a3f9a"></a>
### `_MealCatalogImportPageState._nahled`

**ID:** `SYMBOL-a2621cf6fc0a3f9a` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:647`

```dart
Widget _nahled(AppLocalizations l10n)
```

Ukáže všechny řádky, počet výběru a akce importu.

**Vstupy, výsledek, účinky a meze:** Počítá pouze lzeVybrat a členství ve výběru; výstraha je společná, AI přidává výrazný pruh. Nula vybraných zakáže import. AI používá Uložit do katalogu a ruční cesta Importovat vybrané.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-bb55f49a29c96736"></a>
### `_MealCatalogImportPageState._nahled.@where:1`

**ID:** `SYMBOL-bb55f49a29c96736` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:649`

```dart
(r)
```

Spočítá platně vybrané řádky pro tlačítko.

**Vstupy, výsledek, účinky a meze:** Odmítnutá položka se nepočítá ani při uměle vloženém indexu v množině. Samotný count nevytváří požadavek.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-ce98fa8baaeb44d5"></a>
### `_MealCatalogImportPageState._nahled.@itemBuilder:1`

**ID:** `SYMBOL-ce98fa8baaeb44d5` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:693`

```dart
(_, i)
```

Sestaví řádek náhledu podle původního pořadí.

**Vstupy, výsledek, účinky a meze:** Předá lokalizace a _radky[i] do _radekNahledu; nevytváří samostatný síťový dotaz.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-406f1a8f9305168d"></a>
### `_MealCatalogImportPageState._nahled.@onPressed:1`

**ID:** `SYMBOL-406f1a8f9305168d` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:704`

```dart
()
```

Zruší náhled podle jeho původu.

**Vstupy, výsledek, účinky a meze:** Ai vrací navigaci k asistentovi; ruční import přepne na úvod stejné stránky. Samotné zrušení před zápisem nic neimportuje.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-48c95b766e90c1f8"></a>
### `_MealCatalogImportPageState._nahled.@onPressed:1.@setState:1`

**ID:** `SYMBOL-48c95b766e90c1f8` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:706`

```dart
()
```

Vrátí ruční import na úvod bez resetu všech polí.

**Vstupy, výsledek, účinky a meze:** Mění jen fázi uvod. Řádky i výběr zůstávají v paměti, následující úspěšné zpracování je nahradí.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-8f0e9bace149d1be"></a>
### `_MealCatalogImportPageState._radekNahledu`

**ID:** `SYMBOL-8f0e9bace149d1be` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:727`

```dart
Widget _radekNahledu(AppLocalizations l10n, RadekNahledu r)
```

Zobrazí položku, kontrolní texty a možnost výběru.

**Vstupy, výsledek, účinky a meze:** Název pouze Text s nejvýše dvěma řádky, porce/živiny, duplicita nebo odmítnutí a všechna varování. Checkbox je dostupný podle lzeVybrat; neprobíhá interpretace HTML ani úprava hodnot přímo v náhledu.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-a9d8fa4d592c2ad2"></a>
### `_MealCatalogImportPageState._radekNahledu.@callback:1`

**ID:** `SYMBOL-a9d8fa4d592c2ad2` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:774`

```dart
(v)
```

Promítne změnu zaškrtnutí do množiny indexů.

**Vstupy, výsledek, účinky a meze:** True přidá index, false nebo null jej odebere v setState. Callback existuje pouze pro lzeVybrat řádky.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-61768d6746f746a5"></a>
### `_MealCatalogImportPageState._radekNahledu.@callback:1.@setState:1`

**ID:** `SYMBOL-61768d6746f746a5` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:774`

```dart
()
```

Aktualizuje výběr jedné položky a počet na tlačítku.

**Vstupy, výsledek, účinky a meze:** Nemění položku, její porci, důvody ani server. Výběr duplicity v ručním režimu později vytvoří index fill_empty.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-8863057b0dd52bf6"></a>
### `_MealCatalogImportPageState._prace`

**ID:** `SYMBOL-8863057b0dd52bf6` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:796`

```dart
Widget _prace()
```

Zobrazí pracovní indikátor a aktuální text.

**Vstupy, výsledek, účinky a meze:** Používá _textPrace nebo prázdný text. Nemá časový limit, zrušení ani vlastní vyhodnocení chyby; postup řídí _importovat.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-5e865efe51bf3b3c"></a>
### `_MealCatalogImportPageState._souhrnView`

**ID:** `SYMBOL-5e865efe51bf3b3c` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:810`

```dart
Widget _souhrnView(AppLocalizations l10n)
```

Zobrazí známý souhrn nebo obecnou nejistotu přenosu.

**Vstupy, výsledek, účinky a meze:** Nejistá větev má vysvětlení a Hotovo. Běžná hlavička ukáže čtyři počty bez nevime, jednotlivé unknown řádky zůstávají viditelné. Poznámka o sync při created+filled>0 je společná i pro AI a tvrdí z importu; skutečný AI původ se tím nemění.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-8aa895aec15c75f8"></a>
### `_MealCatalogImportPageState._souhrnView.@onPressed:1`

**ID:** `SYMBOL-8aa895aec15c75f8` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:819`

```dart
()
```

Zavře nejistý souhrn.

**Vstupy, výsledek, účinky a meze:** Pop neprovádí nový sync ani opakování zápisu; již zahájený sync může pokračovat.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-7d1d806c3e744a07"></a>
### `_MealCatalogImportPageState._souhrnView.@itemBuilder:1`

**ID:** `SYMBOL-7d1d806c3e744a07` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:857`

```dart
(_, i)
```

Zobrazí každý výsledek celého původního souboru.

**Vstupy, výsledek, účinky a meze:** Předává VysledekPolozky do _radekSouhrnu, včetně nevybraných a lokálně odmítnutých řádků.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-f8f2c5b2fa5ad812"></a>
### `_MealCatalogImportPageState._souhrnView.@onPressed:2`

**ID:** `SYMBOL-f8f2c5b2fa5ad812` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:866`

```dart
()
```

Zavře běžný souhrn importu.

**Vstupy, výsledek, účinky a meze:** Navigator.pop bez vracení počtů. Tlačítko Hotovo nečeká na dokončení synchronizace a není potvrzením místního zobrazení všech položek.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-9248e07f0af87fd6"></a>
### `_MealCatalogImportPageState._radekSouhrnu`

**ID:** `SYMBOL-9248e07f0af87fd6` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/meal_catalog_import_page.dart:875`

```dart
Widget _radekSouhrnu(AppLocalizations l10n, VysledekPolozky v)
```

Složí ikonu, název, stav a případný důvod výsledku.

**Vstupy, výsledek, účinky a meze:** Created/filled zelené, přeskočeno a nevybráno neutrální, unknown výstražné, jiné statusy odmítnuté. Filled vypisuje surové názvy doplněných polí oddělené čárkou. Důvod se nevypisuje u created/filled/not_selected/unknown; null název nahrazuje pořadové číslo.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

## Modul `mobile/lib/presentation/pages/meals_catalog/json_file_picker.dart`

<a id="symbol-c5b020b4a2f1678c"></a>
### `VybranySoubor`

**ID:** `SYMBOL-c5b020b4a2f1678c` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/json_file_picker.dart:4`

```dart
class VybranySoubor
```

Přenese zobrazovaný název a obsah vybraného dokumentu.

**Vstupy, výsledek, účinky a meze:** Neobsahuje cestu ani URI. Bajty jsou Uint8List, uložené referencí bez obranné kopie; final brání změně reference, nikoli obsahu seznamu.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-bd87765aaa7b4689"></a>
### `VybranySoubor.new`

**ID:** `SYMBOL-bd87765aaa7b4689` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/json_file_picker.dart:7`

```dart
const VybranySoubor({required this.nazev, required this.bajty})
```

Vytvoří výsledek systémového výběru.

**Vstupy, výsledek, účinky a meze:** Vyžaduje nazev a bajty, sama neověřuje příponu, velikost, UTF-8 nebo JSON. Následný import provede své vlastní kontroly.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-4f75817eecd3ef41"></a>
### `ChybaVyberuSouboru`

**ID:** `SYMBOL-4f75817eecd3ef41` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/json_file_picker.dart:13`

```dart
class ChybaVyberuSouboru
```

Rozliší nedostupnost, překročení velikosti a obecnou chybu výběru.

**Vstupy, výsledek, účinky a meze:** Jednoduchá typovaná výjimka s kódem; neukládá URI, obsah ani nativní podrobnou zprávu.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-8bb41eda05ec2c15"></a>
### `ChybaVyberuSouboru.new`

**ID:** `SYMBOL-8bb41eda05ec2c15` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/json_file_picker.dart:16`

```dart
const ChybaVyberuSouboru(this.kod)
```

Vytvoří chybový kód výběru.

**Vstupy, výsledek, účinky a meze:** Přijímá String bez omezení enumem. Obrazovka neznámé kódy zobrazuje jako chybu čtení.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-aedc33ed7476d8c7"></a>
### `ChybaVyberuSouboru.toString`

**ID:** `SYMBOL-aedc33ed7476d8c7` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/json_file_picker.dart:20`

```dart
String toString()
```

Vrátí technickou podobu chyby pro diagnostiku.

**Vstupy, výsledek, účinky a meze:** Tvar ChybaVyberuSouboru(kod). Nejde o uživatelský překlad; ten řeší obrazovka.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-a378eb784e1080f1"></a>
### `VyberSouboruJson`

**ID:** `SYMBOL-a378eb784e1080f1` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/json_file_picker.dart:24`

```dart
class VyberSouboruJson
```

Definuje vyměnitelnou službu výběru dokumentu.

**Vstupy, výsledek, účinky a meze:** Rozhraní odděluje obsluhu importu od nativního kanálu a umožňuje náhradu pro ověření.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-2be87947bd739271"></a>
### `VyberSouboruJson.vybrat`

**ID:** `SYMBOL-2be87947bd739271` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/json_file_picker.dart:33`

```dart
Future<VybranySoubor?> vybrat()
```

Vyžádá volbu dokumentu s volitelným výsledkem.

**Vstupy, výsledek, účinky a meze:** Future<VybranySoubor?>; null znamená zrušení. Výjimka znamená selhání, nikoli prázdný soubor.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-75759b8ec793950b"></a>
### `KanalVyberSouboruJson`

**ID:** `SYMBOL-75759b8ec793950b` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/json_file_picker.dart:37`

```dart
class KanalVyberSouboruJson
```

Implementuje výběr přes vlastní Flutter kanál Androidu.

**Vstupy, výsledek, účinky a meze:** Kanál com.glucobite/json_file, metoda pickJson. Dart ověřuje typ odpovědi; nativní obsah a platforma nejsou součástí této izolované runtime kontroly. Nativní implementace byla samostatně staticky přečtena.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-c0c840c6d02e0721"></a>
### `KanalVyberSouboruJson.new`

**ID:** `SYMBOL-c0c840c6d02e0721` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/json_file_picker.dart:38`

```dart
const KanalVyberSouboruJson()
```

Vytvoří bezstavový obal sdíleného kanálu.

**Vstupy, výsledek, účinky a meze:** Const konstruktor, žádný vlastní request lock; souběh odmítá nativní pending/BUSY. Samotné vytvoření výběr neotevře.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-685f72d7b0e209e4"></a>
### `KanalVyberSouboruJson.vybrat`

**ID:** `SYMBOL-685f72d7b0e209e4` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/json_file_picker.dart:42`

```dart
Future<VybranySoubor?> vybrat()
```

Otevře pickJson a přeloží odpověď nebo platformní chybu.

**Vstupy, výsledek, účinky a meze:** Null vrací zrušení; vyžaduje Map a Uint8List v bytes. Neřetězcový name nahradí prázdným textem. MissingPlugin a NO_PICKER → unavailable, TOO_LARGE → too_large, jiné PlatformException → error. Jiný typ výjimky se propaguje; příponu a velikost Dart obal sám nehlídá.

**Souvislosti:** [Importní tok](../../technika/import-katalogu-obrazovka.md), [pravidla formátu](../../technika/mobilni-katalog-format.md), [návod](../../uzivatel/import-katalogu.md) a [vydání](../../zmeny/vydani.md).


**Platnost dotčených zdrojů:** celé změněné moduly byly porovnány 22. října 2026. Starší identity a důkazy nezměněných větví zůstávají zachované. [Přesný rozsah nové kontroly](../../vyvoj/overeni-dokumentace.md#overeni-import-vice-bloku).
