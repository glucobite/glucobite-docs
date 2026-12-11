# Reference obrazovky reportu a sdílení

[Reference](../README.md) · [Úplný technický výklad](../../technika/export-obrazovka.md) · [Uživatelský postup](../../uzivatel/report-a-sdileni.md)

62 definic celého ExportPage ze snímku 18. října 2026. Dvě dřívější karty helperů rad a plurálu jsou začleněny se stejnými ID a zachovanou evidencí; jde o 60 nově popsaných symbolů. Vybrané původní funkce ověřilo 39 nových RAM kontrol, ostatní widgety a callbacky mají statický přezkum. Zdrojová verze není důkaz nové instalace. Moduly upozornění na dosah odkazu (RUN9b N, na konci stránky) doplnil balík B5 (12. 11. 2026) statickým čtením HEAD `c23642ff8`. List **Report vygenerován** (`_ExportPageState._showReportOptions.@builder:1`) v tomto zdroji vkládá pod popis platnosti widget `UpozorneniDosahuReportu`; karty `export_page.dart` výše dál popisují svůj starší připnutý snímek (viz `ZBYTEK.json` balíku B5).

## Modul `mobile/lib/presentation/pages/export/export_page.dart`

<a id="symbol-f701b8608a73ab0e"></a>
### `fetchReportPeriodFailOpen`

**ID:** `SYMBOL-f701b8608a73ab0e` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:27`

```dart
Future<Map<String, dynamic>?> fetchReportPeriodFailOpen(Dio dio,
    {required int days,})
```

Získá období reportu ze serveru, aniž by jeho nedostupnost zablokovala přípravný dialog.

**Vstupy, výsledek, účinky a meze:** Předá days jako query GET /api/v1/export/period a čekání obalí timeoutem 4 s. Vrací nullable Map<String,dynamic> z response.data. Síťovou chybu, timeout i chybný typ zachytí a vrátí null. Neověřuje jednotlivá pole a výslovně neruší podkladový požadavek. RAM kontroly vykonaly úspěch, null, chybu a nesprávný typ; skutečné čtyřsekundové čekání nebylo měřeno.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-0ee32fd871a5671b"></a>
### `reportPeriodText`

**ID:** `SYMBOL-0ee32fd871a5671b` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:44`

```dart
String reportPeriodText({
  required Map<String, dynamic>? server,
  required DateTime now,
  required int days,
})
```

Vysvětlí uživateli období, které má report pokrýt.

**Vstupy, výsledek, účinky a meze:** Zkusí obě serverová pole date_from/date_to převést přes toString a DateTime.tryParse. Jsou-li obě čitelná, vypíše je bez kontroly pořadí či souladu s days. Parser umí normalizovat přetečený den: nejde o přísnou validaci kalendářního data. Při jediné nečitelné hranici nahradí celý interval kalendářními dny now.day-days až now.day-1 a připojí poznámku o orientačním datu telefonu. Neodečítá pevné násobky 24 hodin, neprovádí síťové volání.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-acc24a653e7f5466"></a>
### `reportPeriodText.fmt`

**ID:** `SYMBOL-acc24a653e7f5466` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:55`

```dart
String fmt(DateTime d)
```

Převede jednu časovou hodnotu na český zápis data.

**Vstupy, výsledek, účinky a meze:** Vrací den a měsíc doplněné nulou na dvě místa, tečky a rok; hodiny i zónu vynechá. Nemění časovou zónu vstupu. Je lokálním helperem obou větví reportPeriodText a byl vykonán spolu s původním tělem této funkce.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-8811051224e22d39"></a>
### `radyPredReportem`

**ID:** `SYMBOL-8811051224e22d39` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:69`

```dart
({bool pero, bool garmin}) radyPredReportem({
  required String? penType,
  required int pocetPer,
  required Map<String, String> zamery,
})
```

Vybere připomínku pera a Garminu podle uložených voleb.

**Vstupy, výsledek, účinky a meze:** Vrací pojmenovaný record pero/garmin. Pero je true pro null nebo jiný penType než none, případně kladný počet evidovaných per. Garmin je true jen pro zamery[garmin] == use. Neověřuje skutečnou synchronizaci a nic nezapisuje. Konkrétní volající převádí null vrácené getPenTypeRaw na none; null větev čistého helperu tedy nelze bez dalšího ztotožnit s tímto úspěšným čtením nastavení. Při výjimce ve čtení volající ponechá obě rady true. Původní kontroly U12 zůstávají platnou evidencí.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-93cfe02d21cb2118"></a>
### `pocetDniCesky`

**ID:** `SYMBOL-93cfe02d21cb2118` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:87`

```dart
String pocetDniCesky(int n)
```

Skloňuje české slovo den pro zobrazení platnosti odkazu.

**Vstupy, výsledek, účinky a meze:** Podle absolutní hodnoty n vybere 1 → den, 2 až 4 → dny, ostatní → dní; ve vráceném textu zachová původní znaménko čísla. Nezaokrouhluje ani nepočítá dobu. Existující kontroly U12 doplňují nové případy expirace; počet již evidovaných symbolů se nezvyšuje podruhé.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-3e904cb2cbb70286"></a>
### `ExportPage`

**ID:** `SYMBOL-3e904cb2cbb70286` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:96`

```dart
class ExportPage
```

Představuje stavovou obrazovku Export pro lékaře.

**Vstupy, výsledek, účinky a meze:** StatefulWidget bez vstupního období nebo účtu; konstruktor přijímá pouze key. Stav drží _ExportPageState, síťové a úložné závislosti vyhledává až tento stav. Samotná konstrukce nevytváří report. Stránka je dostupná cestou /export.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-c1808b0106bba633"></a>
### `ExportPage.new`

**ID:** `SYMBOL-c1808b0106bba633` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:98`

```dart
const ExportPage({super.key})
```

Vytvoří widget exportu s volitelným identifikačním klíčem.

**Vstupy, výsledek, účinky a meze:** Const konstruktor předává key předkovi. Nemá inicializační síťový požadavek, validaci účtu ani další parametry.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-4dd3a8e463fd10c6"></a>
### `ExportPage.createState`

**ID:** `SYMBOL-4dd3a8e463fd10c6` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:100`

```dart
State<ExportPage> createState()
```

Připojí nový lokální stav obrazovky.

**Vstupy, výsledek, účinky a meze:** Vrátí novou _ExportPageState. Neobnovuje předchozí rozsah ani rozepsaný náhled ze storage; výchozí hodnoty určuje stavová třída.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-9a69eda98c3717d9"></a>
### `_ExportPageState`

**ID:** `SYMBOL-9a69eda98c3717d9` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:104`

```dart
class _ExportPageState
```

Řídí náhled, potvrzení vydání odkazu, nabídku sdílení a CSV.

**Vstupy, výsledek, účinky a meze:** Výchozí days=14; loading, generating, preparingExport a previewRequested jsou false, preview a error null. ProgressKey patří animaci generování. Používá ApiClient/GetIt, nastavení a preference, DeviceContext, repository URL, systém sdílení a dočasné soubory. Stav neobsahuje vlastní identifikátor generace požadavku nebo účtu, zámek metody ani cancel token. Jednotlivé mounted kontroly chrání jen konkrétní následné kroky.

**Současný kód** (HEAD `472c9978d`): Náhled odděluje „Kompletnost“ jako podíl druhů dat (`run5ExportKompletnostDruhu`) od počtu dnů s daty (`run5ExportDnySDaty`); čísla jsou stejná, je to poprvé ve vydaném APK 1.42.0+56 a i ve vydaném APK 1.44.0+58. Upozornění `UpozorneniDosahuReportu` u nabídky odkazu je v repozitáři, v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 a v novějších, včetně APK 1.46.2+62 nainstalovaného 17. 11. 2026 (ne v předchozím 1.44.0+58): soukromá adresa (Tailscale, domácí síť) znamená, že lékař mimo síť odkaz neotevře. Tam jsou také šedé texty a okraje z tématu.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-cfccbc16643c8242"></a>
### `_ExportPageState.initState`

**ID:** `SYMBOL-cfccbc16643c8242` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:120`

```dart
void initState()
```

Otevře stránku bez automatického výpočtu.

**Vstupy, výsledek, účinky a meze:** Zavolá pouze super.initState. Načtení náhledu vyžaduje explicitní stisk tlačítka; ani report, ani CSV se zde nespouští.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-2a9c94a9e99d2171"></a>
### `_ExportPageState._loadPreview`

**ID:** `SYMBOL-2a9c94a9e99d2171` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:127`

```dart
Future<void> _loadPreview()
```

Na výslovnou akci načte souhrn dat pro zvolený počet dnů.

**Vstupy, výsledek, účinky a meze:** Nastaví loading/requested a smaže error. GET /api/v1/export/report-data má query days a receiveTimeout 300 s. Při mounted zpracuje response.data! přes ReportData.fromJson uvnitř setState; chyba včetně parseru nastaví text error. Finally při mounted shodí loading. Předchozí objekt preview se při opakování výslovně nemaže, ale loading/error větve ho skryjí. Neexistuje ochrana proti starší odpovědi při dvou přímých souběžných voláních. RAM test parser nahrazuje a neověřuje výpočet metrik.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-9dffdae709457c5c"></a>
### `_ExportPageState._loadPreview.@setState:1`

**ID:** `SYMBOL-9dffdae709457c5c` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:128`

```dart
()
```

Zahájí stav načítání náhledu.

**Vstupy, výsledek, účinky a meze:** Nastaví loading=true, error=null a previewRequested=true. Starý preview ponechá; neprovádí vlastní kontrolu mounted nebo zámek.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-6c7b5f7989fc2203"></a>
### `_ExportPageState._loadPreview.@setState:2`

**ID:** `SYMBOL-6c7b5f7989fc2203` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:134`

```dart
()
```

Uloží úspěšně načtený model náhledu.

**Vstupy, výsledek, účinky a meze:** Předá response.data! do ReportData.fromJson a výsledek uloží do preview. Vnější metoda tuto closure volá jen při mounted. Parser může vyhodit výjimku; zpracuje ji okolní catch.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-2159ddb244ef3e43"></a>
### `_ExportPageState._loadPreview.@setState:3`

**ID:** `SYMBOL-2159ddb244ef3e43` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:136`

```dart
()
```

Zpřístupní chybu náhledu pro chybovou větev obrazovky.

**Vstupy, výsledek, účinky a meze:** Přiřadí error řetězcovou interpolaci zachycené výjimky. Volající ověřuje mounted. Text není zde převáděn přes describeApiError; preview se nemaže.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-5a1288150a5f5f78"></a>
### `_ExportPageState._loadPreview.@setState:4`

**ID:** `SYMBOL-5a1288150a5f5f78` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:138`

```dart
()
```

Ukončí indikaci načítání náhledu.

**Vstupy, výsledek, účinky a meze:** Nastaví loading=false ve finally, pokud je stránka stále mounted. Po zániku widgetu se tato změna neprovede; neznamená to pokračující viditelný indikátor.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-a2c6db027e6b6b87"></a>
### `_ExportPageState._showPreExportDialog`

**ID:** `SYMBOL-a2c6db027e6b6b87` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:143`

```dart
Future<void> _showPreExportDialog()
```

Před vytvořením veřejného odkazu vysvětlí období, přípravu dat a důsledek sdílení.

**Vstupy, výsledek, účinky a meze:** PreparingExport obalí pouze dotaz na období; shodí se již před asynchronním čtením nastavení. Text období dostane DateTime.now a aktuální days. Úspěšné čtení SharedPreferences/UserSettings/cache intentů vybere rady; při výjimce se zaloguje debug text a zůstanou obě true. Po mounted kontrolách zobrazí dismissible dialog. Jen confirmed==true a mounted vede k await _generateReport(acknowledged:true). False nebo zavření nic nevytváří. Celý Flutter dialog byl přezkoumán staticky, nebyl vykonán novým RAM nosičem.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="ui-1312edd5f5465332"></a>
**Otevření dialogu `UI-1312edd5f5465332`** (`showDialog<bool>`, `export_page.dart:175`, vlastník `_ExportPageState._showPreExportDialog`): Dialog „Před generováním reportu“ (`showDialog<bool>`, zavřít lze i klepnutím mimo). Podle `radyPredReportem` ukáže radu naskenovat pero, nebo zkontrolovat ručně zapsané dávky, dále případnou synchronizaci hodinek, kontrolu jídel a pokryté období. Jen „Rozumím, vytvořit odkaz“ (`true`) spustí `_generateReport(acknowledged: true)`; „Zrušit“ nebo zavření nic nevytvoří.

<a id="symbol-81f64c34744a04c3"></a>
### `_ExportPageState._showPreExportDialog.@setState:1`

**ID:** `SYMBOL-81f64c34744a04c3` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:148`

```dart
()
```

Zablokuje ovládání po dobu dotazu na období.

**Vstupy, výsledek, účinky a meze:** Nastaví preparingExport=true před fetchReportPeriodFailOpen. Nespouští procentní animaci a nezachytává chybu GetIt nebo setState.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-4c4efb963846fc64"></a>
### `_ExportPageState._showPreExportDialog.@setState:2`

**ID:** `SYMBOL-4c4efb963846fc64` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:154`

```dart
()
```

Uvolní přípravný příznak po dotazu na období.

**Vstupy, výsledek, účinky a meze:** Nastaví preparingExport=false ve finally, pouze pokud je stav mounted. Následné čtení nastavení a čekání na dialog tímto příznakem pokryté není.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-ed322bd25be9358e"></a>
### `_ExportPageState._showPreExportDialog.@builder:1`

**ID:** `SYMBOL-ed322bd25be9358e` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:178`

```dart
(ctx)
```

Sestaví obsah a dvě akce potvrzovacího dialogu.

**Vstupy, výsledek, účinky a meze:** AlertDialog obsahuje posouvatelný sloupec. Podle rad ukáže načtení NFC pera nebo kontrolu ručních dávek, případně Garmin; vždy připomene jídla, období a veřejný odkaz s omezenou serverem určenou platností a zneplatněním ve Vydaných odkazech. Historický komentář o pevné platnosti 48 h není dnešním viditelným textem. Tlačítko potvrzení má klíč export_pre_dialog_confirm. Builder sám nevolá API.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-9b3e096700949be0"></a>
### `_ExportPageState._showPreExportDialog.@builder:1.@onPressed:1`

**ID:** `SYMBOL-9b3e096700949be0` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:240`

```dart
()
```

Zruší potvrzení vytvoření odkazu.

**Vstupy, výsledek, účinky a meze:** Navigator.pop(ctx,false) uzavře dialog s výslovným záporným výsledkem. Samotný callback nemaže data ani neodvolává dříve vydané odkazy.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-860424ca22c74d76"></a>
### `_ExportPageState._showPreExportDialog.@builder:1.@onPressed:2`

**ID:** `SYMBOL-860424ca22c74d76` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:245`

```dart
()
```

Vrátí potvrzení úkonu z tlačítka Rozumím, vytvořit odkaz.

**Vstupy, výsledek, účinky a meze:** Navigator.pop(ctx,true) uzavře dialog. Síťový požadavek následuje až ve volající metodě po vyhodnocení true a mounted; nejde o trvalé nastavení souhlasu.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-f5935e95b4809990"></a>
### `_ExportPageState._dialogSection`

**ID:** `SYMBOL-f5935e95b4809990` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:260`

```dart
Widget _dialogSection(String title, String body)
```

Vykreslí nadpis a vysvětlení jedné přípravné informace.

**Vstupy, výsledek, účinky a meze:** Column zarovná obsah vlevo; nadpis má velikost 13 a váhu 600, tělo velikost 12 a onSurfaceVariant z tématu. Obsah je dodaný text, nikoli parser či kontrola pravdivosti synchronizace. Bez callbacku a vedlejších účinků.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-64e466ff31005118"></a>
### `_ExportPageState._generateReport`

**ID:** `SYMBOL-64e466ff31005118` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:275`

```dart
Future<void> _generateReport({required bool acknowledged})
```

Vyžádá vydání veřejného reportového odkazu po potvrzení úkonu.

**Vstupy, výsledek, účinky a meze:** Nejprve získá Dio mimo hlavní catch. PreparingExport kryje pomocný dotaz na nepoužívané zdroje; výchozí rozhodnutí include, nabídka může vrátit cancelled a skončit bez POST. Poté čeká na DeviceContext, předá pouze řetězcovou app_version a acknowledged do builderu těla a zapne generating. POST /api/v1/export/generate čte aktuální days a má receiveTimeout 300 s. report_url, pdf_url a expires_at přetypuje na String?; id typu int a neprázdné URL předá zapamatujUrl ještě před kontrolou mounted. Nabídku ukáže jen mounted s neprázdným URL. Prázdné URL samo chybu nevytvoří; neplatný typ i nepoužívaného pdf_url ano. Catch zobrazí describeApiError s fallbackem, finally při mounted shodí generating. Nemá vlastní zámek ani neměnný snímek days pro všechny await kroky. RAM závislosti nenahrazují ověření skutečného serveru, úložiště či přepnutí účtu.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-171b87f02cebb580"></a>
### `_ExportPageState._generateReport.@setState:1`

**ID:** `SYMBOL-171b87f02cebb580` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:288`

```dart
()
```

Označí pomocný dotaz na nepoužívané zdroje jako přípravu.

**Vstupy, výsledek, účinky a meze:** Nastaví preparingExport=true, před zahájením fetch helperu. Generating zatím nemění; nejde o zámek bránící dalšímu přímému zavolání metody.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-3a3cf0b508abc19a"></a>
### `_ExportPageState._generateReport.@setState:2`

**ID:** `SYMBOL-3a3cf0b508abc19a` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:293`

```dart
()
```

Ukončí přípravu po pomocném dotazu.

**Vstupy, výsledek, účinky a meze:** Nastaví preparingExport=false ve finally při mounted. Případný následný dialog a await DeviceContext probíhají bez tohoto příznaku.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-7d56dd539b05bdf9"></a>
### `_ExportPageState._generateReport.@setState:3`

**ID:** `SYMBOL-7d56dd539b05bdf9` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:330`

```dart
()
```

Zapne animaci vytváření odkazu před POST.

**Vstupy, výsledek, účinky a meze:** Nastaví generating=true až po přípravě těla a kontrole mounted. Volba období je v build při tomto stavu zakázaná; dřívější asynchronní mezera tím není zpětně pokrytá.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-cfac50e1e932ad05"></a>
### `_ExportPageState._generateReport.@setState:4`

**ID:** `SYMBOL-cfac50e1e932ad05` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:380`

```dart
()
```

Ukončí animaci po zpracování POST.

**Vstupy, výsledek, účinky a meze:** Při mounted nastaví generating=false ve finally hlavního pokusu. Po dispose se setState nevolá; operace už předtím mohla zapsat URL do repository.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-94ef262282d40058"></a>
### `_ExportPageState._downloadCsv`

**ID:** `SYMBOL-94ef262282d40058` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:384`

```dart
Future<void> _downloadCsv(String path, String label)
```

Stáhne přihlášený textový CSV export a nabídne sdílení souboru.

**Vstupy, výsledek, účinky a meze:** Dostane hotovou cestu s query a label. GET\<String> → dočasný adresář → File GlucoBite_label_days d.csv → writeAsString(response.data??prázdný text) → Share.shareXFiles se subject GlucoBite label CSV. Days v názvu čte až po await; může se lišit od dnů v předané cestě. Úspěšné kroky nemají mounted guard, vlastní zámek, unikátní název ani úklid. Chybu zachytí a při mounted zobrazí Chyba: e. RAM nosič doložil pořadí a volání po dispose, nevytvářel skutečné CSV ani systémovou nabídku.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-7b8406ebabdc0d5a"></a>
### `_ExportPageState._popisPlatnosti`

**ID:** `SYMBOL-7b8406ebabdc0d5a` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:398`

```dart
static String _popisPlatnosti(String? expiresAtIso)
```

Převede serverové expires_at na jednorázové vysvětlení zbývající platnosti.

**Vstupy, výsledek, účinky a meze:** Null/prázdný text hlásí, že server platnost neposlal; nečitelné datum rozlišuje samostatně. Parse převede do místního času a odečte DateTime.now. Záporný rozdíl znamená vypršel, přesná nula ještě 0 min. Při alespoň 48 celých hodinách použije celé dny s pocetDniCesky, od jedné hodiny celé hodiny, jinak celé minuty. Datum vypíše dd.mm. hh:mm bez roku. Není to běžící odpočet ani ověření serverové platnosti. V izolované zkoušce byl jediný DateTime.now nahrazen řízenými hodinami; ostatní tělo zachováno.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-eeada270132c9045"></a>
### `_ExportPageState._showReportOptions`

**ID:** `SYMBOL-eeada270132c9045` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:428`

```dart
void _showReportOptions(String reportUrl, String pdfUrl, String? expiresAt)
```

Otevře dolní nabídku práce s novým odkazem.

**Vstupy, výsledek, účinky a meze:** Předá reportUrl, pdfUrl a expiresAt do closure; pdfUrl se v obsahu nepoužívá. showModalBottomSheet má isScrollControlled true a návratový Future se nečeká. Tato void metoda neobaluje pozdější chyby jednotlivých asynchronních akcí. Rozvržení SafeArea, viewInsets a scroll řeší dostupnost delší nabídky ve zdroji; skutečná geometrie telefonu vyžaduje samostatné ověření.

**Současný kód** (HEAD `472c9978d`; v repozitáři, v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 a v novějších, včetně APK 1.46.2+62 nainstalovaného 17. 11. 2026; předchozí APK 1.44.0+58 ji nemá): Pod odkaz vloží `UpozorneniDosahuReportu(reportUrl: reportUrl)`: u soukromé adresy upozorní, že lékař mimo síť odkaz neotevře, a doporučí PDF přes tisk prohlížeče.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="ui-ffe2e551f237482d"></a>
**Otevření dialogu `UI-ffe2e551f237482d`** (`showModalBottomSheet`, `export_page.dart:429`, vlastník `_ExportPageState._showReportOptions`): Spodní list „Report vygenerován“ (`showModalBottomSheet`, `isScrollControlled: true`, posuvný obsah). Ukazuje platnost odkazu a upozornění na dosah adresy. Nabízí otevření v prohlížeči, sdílení odkazu a CSV export glykémie a dávek za zvolené dny; každá volba list nejprve zavře.

<a id="symbol-9c188a744446ef6c"></a>
### `_ExportPageState._showReportOptions.@builder:1`

**ID:** `SYMBOL-9c188a744446ef6c` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:436`

```dart
(ctx)
```

Sestaví posouvatelnou nabídku odkazu a dvou surových exportů.

**Vstupy, výsledek, účinky a meze:** SafeArea obalí padding 24 plus spodní viewInsets a SingleChildScrollView. Ukáže Report vygenerován, _popisPlatnosti a akce HTML, sdílení URL, CSV CGM a CSV inzulinu. PDF volba ve widgetech není. Podtitul Sdílet odkaz říká Zkopírovat URL, ale callback používá systémové sdílení. Popisy CSV čtou days při sestavení nabídky.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-ff576f80dfe0f106"></a>
### `_ExportPageState._showReportOptions.@builder:1.@_optionTile:1`

**ID:** `SYMBOL-ff576f80dfe0f106` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:456`

```dart
()
```

Předá veřejné URL externímu prohlížeči.

**Vstupy, výsledek, účinky a meze:** Nejprve Navigator.pop(ctx), potom Uri.parse(reportUrl) a await launchUrl s externalApplication. Bool návrat launchUrl se ignoruje; callback nemá vlastní catch ani kontrolu mounted. Zde nebyl spuštěn skutečný prohlížeč.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-ef6a119e2a356a82"></a>
### `_ExportPageState._showReportOptions.@builder:1.@_optionTile:2`

**ID:** `SYMBOL-ef6a119e2a356a82` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:462`

```dart
()
```

Nabídne systémové sdílení textu s veřejným odkazem.

**Vstupy, výsledek, účinky a meze:** Uzavře sheet a zavolá Share.share s textem GlucoBite Report, novým řádkem a URL; subject CGM Report. Nevolá Clipboard a neověřuje příjemce nebo doručení. Chyby tohoto callbacku nejsou zachyceny v _generateReport, který na sheet nečeká.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-19f69682b64ee795"></a>
### `_ExportPageState._showReportOptions.@builder:1.@_optionTile:3`

**ID:** `SYMBOL-19f69682b64ee795` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:471`

```dart
()
```

Zahájí stažení CGM CSV pro aktuálně vybraný počet dnů.

**Vstupy, výsledek, účinky a meze:** Uzavře sheet, sestaví /api/v1/export/csv/cgm?days=aktuální_days a předá label CGM do _downloadCsv. Počet dnů se pro URL vyhodnotí při callbacku; následný název souboru se vyhodnotí později. Výpočet rozsahu dat provádí server.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-1e4e7d0eacec07dd"></a>
### `_ExportPageState._showReportOptions.@builder:1.@_optionTile:4`

**ID:** `SYMBOL-1e4e7d0eacec07dd` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:476`

```dart
()
```

Zahájí stažení inzulinového CSV.

**Vstupy, výsledek, účinky a meze:** Uzavře sheet a await _downloadCsv s /api/v1/export/csv/insulin?days=aktuální_days a label Insulin. Nemění dávky, výběr zdrojů ani data reportového tokenu; jde o samostatný přihlášený export.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-bfa38a0bd314e018"></a>
### `_ExportPageState._optionTile`

**ID:** `SYMBOL-bfa38a0bd314e018` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:487`

```dart
Widget _optionTile(IconData icon, String title, String sub, VoidCallback onTap)
```

Vytvoří jeden ovladatelný řádek nabídky exportu.

**Vstupy, výsledek, účinky a meze:** Dostane icon, title, sub a VoidCallback onTap. ListTile předá callback beze změny; podtitul má velikost 11, okraj `gb.border` z tématu (vydané APK 1.44.0+58 pevný `Colors.grey.shade300`) s poloměrem 12. Nespravuje čekání nebo zachycení chyb asynchronní closure předané přes VoidCallback.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-ba155dc05c70bae2"></a>
### `_ExportPageState.build`

**ID:** `SYMBOL-ba155dc05c70bae2` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:497`

```dart
Widget build(BuildContext context)
```

Sestaví všechny viditelné stavy obrazovky a vstup do Vydaných odkazů.

**Vstupy, výsledek, účinky a meze:** Scaffold se svislým posouváním nabízí 14/30/90 dní; výběr se blokuje při loading/generating/preparing. Počáteční tlačítko předchází větvi načítání, chyby s opakováním a náhledu. ValidDays==0 přidá upozornění, ale generování nezakáže. Úplnost od 70 % má zelenou ikonu, jinak oranžovou; zaokrouhlený text nemění práh. V současném kódu repozitáře (N18, `1d4fc0e26`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)) je titulek lokalizovaný `run5ExportKompletnostDruhu` („Kompletnost druhů dat: N %“, klíč `export_kompletnost_druhu`) a podtitulek `run5ExportDnySDaty` („Dny s daty: X z Y“ s vysvětlením). Čísla i práh jsou stejné jako ve vydaném APK 1.41.0+55, které píše „Kompletnost: N%“ a „X/Y dní s daty“. Vysvětlení v podtitulku zjednodušuje [čtyři nebo pět podmínek serveru](../../technika/report-souhrnne-ukazatele.md) (FIND-D3-890). Zobrazuje valid/period days, TIR a CV s jednou desetinnou číslicí, GMI interpolací a průměr s jednou desetinnou číslicí bez jednotky přímo v buňce. Statistiky převezme z modelu; warnings vypíše. Při generating ukáže animaci, jinak tlačítko zakázané jen preparing. Vydané odkazy jsou mimo všechny větve náhledu. Většina textů je pevně česká, výstraha bez dat používá lokalizaci.

**Současný kód** (HEAD `472c9978d`): Řádek kvality píše „Kompletnost“ jako podíl druhů dat v reportu (`run5ExportKompletnostDruhu`, klíč `export_kompletnost_druhu`). Dny s daty jsou zvlášť (`run5ExportDnySDaty`). Hodnoty jsou beze změny a je to poprvé ve vydaném APK 1.42.0+56 a i ve vydaném APK 1.44.0+58. Barvy `SemanticColors.exportKompletniOk` a `exportKompletniMalo` jsou v repozitáři, v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 a v novějších, včetně APK 1.46.2+62 nainstalovaného 17. 11. 2026 (ne v předchozím 1.44.0+58).

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-5be29cef5f81e40b"></a>
### `_ExportPageState.build.@callback:1`

**ID:** `SYMBOL-5be29cef5f81e40b` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:522`

```dart
(_)
```

Předá změnu výběru období do lokálního stavu.

**Vstupy, výsledek, účinky a meze:** Ignoruje bool onSelected a vždy zavolá setState s hodnotou d uzavřenou iterací 14/30/90. Build jej dodá jen při vypnutých třech busy příznacích. Sám nespouští síťový požadavek.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-d9cf2df2f81cbdad"></a>
### `_ExportPageState.build.@callback:1.@setState:1`

**ID:** `SYMBOL-d9cf2df2f81cbdad` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:522`

```dart
()
```

Zahodí náhled při volbě rozsahu.

**Vstupy, výsledek, účinky a meze:** Nastaví days=d, preview=null, previewRequested=false a error=null. Loading/generating/preparing nemění. I opětovná volba stejného čipu může tímto callbackem vymazat náhled; nové načtení je explicitní.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-caed7a39fa228d93"></a>
### `_ExportPageState.build.@onTap:1`

**ID:** `SYMBOL-caed7a39fa228d93` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:667`

```dart
()
```

Otevře seznam vydaných odkazů bez podmínky úspěšného náhledu.

**Vstupy, výsledek, účinky a meze:** Navigator.of(context).push\<void> vloží MaterialPageRoute s VydaneOdkazyPage. Nečeká na výsledek kvůli obnovení ExportPage a sám tokeny nenačítá ani nezneplatňuje. Vstup zůstává viditelný i při chybě náhledu.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-176c520a0720a78f"></a>
### `_ExportPageState.build.@onTap:1.@builder:1`

**ID:** `SYMBOL-176c520a0720a78f` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:668`

```dart
(_)
```

Dodá navigaci widget seznamu vydaných odkazů.

**Vstupy, výsledek, účinky a meze:** Ignoruje BuildContext parametru a vrátí const VydaneOdkazyPage bez dalších argumentů. Správu seznamu přebírá samostatná stránka a repository.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-4b53b1ad532d24aa"></a>
### `_ExportPageState._stat`

**ID:** `SYMBOL-4b53b1ad532d24aa` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:677`

```dart
Widget _stat(String l, String v)
```

Vykreslí jednu již připravenou metriku náhledu.

**Vstupy, výsledek, účinky a meze:** Expanded obsahuje Column s popiskem l velikosti 10 a tučnou hodnotou v velikosti 15. Hodnoty neparsuje, nepřepočítává ani nedoplňuje jednotku nebo význam pomlčky; to musí určit volající/model.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-551ebbf63e57e27e"></a>
### `_PreviewLoadingWidget`

**ID:** `SYMBOL-551ebbf63e57e27e` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:691`

```dart
class _PreviewLoadingWidget
```

Připojí časovou animaci pro načítání náhledu.

**Vstupy, výsledek, účinky a meze:** StatefulWidget bez vstupního procenta ze serveru. Jeho životní cyklus určuje stavová větev rodiče; nevykonává reportový požadavek. Konstruktor nemá parametry.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-76a11a232cb4b5c3"></a>
### `_PreviewLoadingWidget.new`

**ID:** `SYMBOL-76a11a232cb4b5c3` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:692`

```dart
const _PreviewLoadingWidget()
```

Vytvoří widget časového ukazatele.

**Vstupy, výsledek, účinky a meze:** Const konstruktor nemá vlastní argumenty ani účinky. Časovač začne až v initState jeho stavu.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-59e0e537ca9cbb52"></a>
### `_PreviewLoadingWidget.createState`

**ID:** `SYMBOL-59e0e537ca9cbb52` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:694`

```dart
State<_PreviewLoadingWidget> createState()
```

Vytvoří stav animace začínající od nuly.

**Vstupy, výsledek, účinky a meze:** Vrací novou _PreviewLoadingWidgetState; nepředává výsledek serveru, předchozí procento ani odhad skutečné délky výpočtu.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-7393139b61f00496"></a>
### `_PreviewLoadingWidgetState`

**ID:** `SYMBOL-7393139b61f00496` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:698`

```dart
class _PreviewLoadingWidgetState
```

Udržuje lokální časový ukazatel pro načítání náhledu.

**Vstupy, výsledek, účinky a meze:** Progress začíná 0, timer null a pole má 6 pevných názvů fází. Po každém tiku přičítá 0.02 a omezuje na 0,95. Názvy fází nejsou zprávy ze serveru; pokrok neurčuje úspěch ani fázi skutečného výpočtu. Po dosažení stropu časovač běží dál až do dispose.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-390466f0d8cbb2f2"></a>
### `_PreviewLoadingWidgetState.initState`

**ID:** `SYMBOL-390466f0d8cbb2f2` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:711`

```dart
void initState()
```

Spustí pravidelné tiky animace.

**Vstupy, výsledek, účinky a meze:** Po super.initState přiřadí Timer.periodic s intervalem 400 ms. Nevolá API a neváže timer na konkrétní serverovou událost. Přesnost skutečných tiků závisí na běhu aplikace, není garantovaným časem dokončení.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-2eedbf91a8feed62"></a>
### `_PreviewLoadingWidgetState.initState.@periodic:1`

**ID:** `SYMBOL-2eedbf91a8feed62` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:714`

```dart
(_)
```

Při tiku požádá o změnu viditelného procenta.

**Vstupy, výsledek, účinky a meze:** Ignoruje parametr timeru; jen při mounted zavolá setState. Neověřuje odpověď serveru a timer se po dosažení 95 % sám nezruší.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-b010f9e3e0d922e4"></a>
### `_PreviewLoadingWidgetState.initState.@periodic:1.@setState:1`

**ID:** `SYMBOL-b010f9e3e0d922e4` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:716`

```dart
()
```

Posune syntetický pokrok o pevný přírůstek.

**Vstupy, výsledek, účinky a meze:** Přiřadí progress=(progress+0.02).clamp(0,0.95). Stropu dosáhne přibližně po 48 ticích, tedy 19,2 s při ideálním pravidelném časování. Nejde o naměřenou dobu na telefonu ani o úspěšně zpracované procento dat.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-bcea62563a438fce"></a>
### `_PreviewLoadingWidgetState.dispose`

**ID:** `SYMBOL-bcea62563a438fce` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:723`

```dart
void dispose()
```

Zastaví časovač při zániku animace.

**Vstupy, výsledek, účinky a meze:** Zavolá timer?.cancel a potom super.dispose. Neruší síťový požadavek rodičovské stránky, protože zde není uložen jeho cancel token.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-af8ac0a62f823e10"></a>
### `_PreviewLoadingWidgetState._currentPhase`

**ID:** `SYMBOL-af8ac0a62f823e10` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:729`

```dart
String get _currentPhase
```

Vybere název fáze podle syntetického procenta.

**Vstupy, výsledek, účinky a meze:** Spočítá floor(progress*počet_fází), omezí index na 0 až poslední položku a vrátí příslušný text. Žádná komunikace se serverem; poslední fáze může být zobrazena ještě před skutečnou přípravou HTML.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-2fc1529078594485"></a>
### `_PreviewLoadingWidgetState.build`

**ID:** `SYMBOL-2fc1529078594485` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:734`

```dart
Widget build(BuildContext context)
```

Vykreslí procenta a název časové fáze.

**Vstupy, výsledek, účinky a meze:** Procento získá (progress*100).toInt, tedy zkrácením. Center/Padding 32 obsahuje kruh 72×72 a text fáze. Šedé prvky berou barvu z tématu (`gb.surface3`, `gb.text3`); předchozí APK 1.44.0+58 má pevné odstíny šedé. Neobsahuje ovládání pro zrušení, ukazatel 100 % ani vlastní vyhodnocení chyby. Flutter render a změny velikosti písma nebyly při tvorbě dokumentace vykonány.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-e4c8099dfd5d310d"></a>
### `_ReportProgressWidget`

**ID:** `SYMBOL-e4c8099dfd5d310d` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:780`

```dart
class _ReportProgressWidget
```

Připojí časovou animaci pro vydávání odkazu.

**Vstupy, výsledek, účinky a meze:** StatefulWidget bez vstupního procenta ze serveru. Jeho životní cyklus určuje stavová větev rodiče; nevykonává reportový požadavek. Konstruktor přijímá key pro rodičovský GlobalKey.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-49849b38e11dac6e"></a>
### `_ReportProgressWidget.new`

**ID:** `SYMBOL-49849b38e11dac6e` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:781`

```dart
const _ReportProgressWidget({super.key})
```

Vytvoří widget časového ukazatele.

**Vstupy, výsledek, účinky a meze:** Const konstruktor předá volitelný key předkovi. Časovač začne až v initState jeho stavu.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-afc533630ef3be6c"></a>
### `_ReportProgressWidget.createState`

**ID:** `SYMBOL-afc533630ef3be6c` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:783`

```dart
State<_ReportProgressWidget> createState()
```

Vytvoří stav animace začínající od nuly.

**Vstupy, výsledek, účinky a meze:** Vrací novou _ReportProgressWidgetState; nepředává výsledek serveru, předchozí procento ani odhad skutečné délky výpočtu.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-c64501ed704ab5c4"></a>
### `_ReportProgressWidgetState`

**ID:** `SYMBOL-c64501ed704ab5c4` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:787`

```dart
class _ReportProgressWidgetState
```

Udržuje lokální časový ukazatel pro vydávání odkazu.

**Vstupy, výsledek, účinky a meze:** Progress začíná 0, timer null a pole má 7 pevných názvů fází. Po každém tiku přičítá 0.015 a omezuje na 0,95. Názvy fází nejsou zprávy ze serveru; pokrok neurčuje úspěch ani fázi skutečného výpočtu. Po dosažení stropu časovač běží dál až do dispose.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-1df12ad056e2e300"></a>
### `_ReportProgressWidgetState.initState`

**ID:** `SYMBOL-1df12ad056e2e300` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:801`

```dart
void initState()
```

Spustí pravidelné tiky animace.

**Vstupy, výsledek, účinky a meze:** Po super.initState přiřadí Timer.periodic s intervalem 500 ms. Nevolá API a neváže timer na konkrétní serverovou událost. Přesnost skutečných tiků závisí na běhu aplikace, není garantovaným časem dokončení.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-3468116099c556d6"></a>
### `_ReportProgressWidgetState.initState.@periodic:1`

**ID:** `SYMBOL-3468116099c556d6` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:804`

```dart
(_)
```

Při tiku požádá o změnu viditelného procenta.

**Vstupy, výsledek, účinky a meze:** Ignoruje parametr timeru; jen při mounted zavolá setState. Neověřuje odpověď serveru a timer se po dosažení 95 % sám nezruší.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-0108cc477eae57d2"></a>
### `_ReportProgressWidgetState.initState.@periodic:1.@setState:1`

**ID:** `SYMBOL-0108cc477eae57d2` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:806`

```dart
()
```

Posune syntetický pokrok o pevný přírůstek.

**Vstupy, výsledek, účinky a meze:** Přiřadí progress=(progress+0.015).clamp(0,0.95). Stropu dosáhne přibližně po 64 ticích, tedy 32 s při ideálním pravidelném časování. Nejde o naměřenou dobu na telefonu ani o úspěšně zpracované procento dat.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-54a071abf8e4ab29"></a>
### `_ReportProgressWidgetState.dispose`

**ID:** `SYMBOL-54a071abf8e4ab29` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:813`

```dart
void dispose()
```

Zastaví časovač při zániku animace.

**Vstupy, výsledek, účinky a meze:** Zavolá timer?.cancel a potom super.dispose. Neruší síťový požadavek rodičovské stránky, protože zde není uložen jeho cancel token.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-4c98d723624313ee"></a>
### `_ReportProgressWidgetState._currentPhase`

**ID:** `SYMBOL-4c98d723624313ee` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:819`

```dart
String get _currentPhase
```

Vybere název fáze podle syntetického procenta.

**Vstupy, výsledek, účinky a meze:** Spočítá floor(progress*počet_fází), omezí index na 0 až poslední položku a vrátí příslušný text. Žádná komunikace se serverem; poslední fáze může být zobrazena ještě před skutečnou přípravou HTML.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="symbol-672e75dc59b59941"></a>
### `_ReportProgressWidgetState.build`

**ID:** `SYMBOL-672e75dc59b59941` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:824`

```dart
Widget build(BuildContext context)
```

Vykreslí procenta a název časové fáze.

**Vstupy, výsledek, účinky a meze:** Procento získá (progress*100).toInt, tedy zkrácením. Card/Padding 20 obsahuje kruh 64×64, text fáze a druhý lineární ukazatel se stejnou hodnotou. Šedé prvky berou barvu z tématu (`gb.surface3`, `gb.text3`); předchozí APK 1.44.0+58 má pevné odstíny šedé. Neobsahuje ovládání pro zrušení, ukazatel 100 % ani vlastní vyhodnocení chyby. Flutter render a změny velikosti písma nebyly při tvorbě dokumentace vykonány.

**Souvislosti:** [Stavy, požadavky, chyby a meze ověření](../../technika/export-obrazovka.md), [uživatelský postup](../../uzivatel/report-a-sdileni.md), [server reportů](../../technika/reporty.md).

<a id="dosah-odkazu"></a>
## Modul `mobile/lib/core/utils/dosah_odkazu_reportu.dart`

Nový soubor RUN9b (pin HEAD `45b85053b081ca2a6b21e521faacca1c0ec65b13e8e4d9f3a4e7cb3d56505d99`). Karty vznikly úplným ručním čtením zdroje; rozsahy určil lexikální lokátor bez analyzéru.

<a id="symbol-3ebea51d6795d2c3"></a>
### `DosahOdkazuReportu`

**ID:** `SYMBOL-3ebea51d6795d2c3` · **Umístění:** `mobile/lib/core/utils/dosah_odkazu_reportu.dart:13`

```dart
enum DosahOdkazuReportu
```

Odhad, odkud je odkaz na report pro lékaře dosažitelný.

**Vstupy, výsledek, účinky a meze:** Vstupy: Žádné. Výsledek: Hodnoty verejny, tailnetIp, tsNet, domaciSit, bezAdresy. Postup: verejny = veřejná adresa; tailnetIp = 100.64.0.0/10 nebo fd7a:115c:a1e0::/48; tsNet = jméno *.ts.net; domaciSit = soukromé a místní adresy a jména; bezAdresy = odkaz bez adresy serveru. Účinky: Žádné. Chyby a meze: Je to odhad podle tvaru adresy, ne zkouška spojení. Volající: odhadDosahuOdkazuReportu a UpozorneniDosahuReportu. Životnost: Výčet bez stavu.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026, v novějších APK včetně 1.46.2+62 nainstalovaného 17. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech těchto stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup](../../uzivatel/report-a-sdileni.md#dosah-odkazu), [stavy obrazovky](../../technika/export-obrazovka.md), [server reportů](../../technika/reporty.md).

<a id="symbol-03c88639815657a6"></a>
### `odhadDosahuOdkazuReportu`

**ID:** `SYMBOL-03c88639815657a6` · **Umístění:** `mobile/lib/core/utils/dosah_odkazu_reportu.dart:43`

```dart
DosahOdkazuReportu odhadDosahuOdkazuReportu(String? reportUrl)
```

Odhadne dosah odkazu na report jen podle adresy v něm.

**Vstupy, výsledek, účinky a meze:** Vstupy: reportUrl tak, jak ho vrátil server (může být null). Výsledek: DosahOdkazuReportu. Postup: Prázdný nebo nečitelný odkaz, odkaz bez schématu či hostitele => bezAdresy. Hostitel se převede na malá písmena, odstraní se koncová tečka a hranaté závorky. Dvojtečka => IPv6 (_dosahIpv6); čtyři čísla => IPv4 (_dosahIpv4); localhost => domaciSit; *.ts.net => tsNet; koncovky .local, .localhost, .lan, .home, .home.arpa, .internal, .localdomain => domaciSit; jméno bez tečky => domaciSit; jinak verejny. Účinky: Žádné; nevolá síť. Chyby a meze: Nic neověřuje proti internetu, proto texty říkají „nejspíš“. Veřejné jméno, které vede do domácí sítě (např. bez přesměrování portu), vyjde jako verejny. Volající: UpozorneniDosahuReportu.build. Životnost: Čistá funkce.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026, v novějších APK včetně 1.46.2+62 nainstalovaného 17. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech těchto stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup](../../uzivatel/report-a-sdileni.md#dosah-odkazu), [stavy obrazovky](../../technika/export-obrazovka.md), [server reportů](../../technika/reporty.md).

<a id="symbol-a414b15ba42b61f4"></a>
### `_ipv4`

**ID:** `SYMBOL-a414b15ba42b61f4` · **Umístění:** `mobile/lib/core/utils/dosah_odkazu_reportu.dart:73`

```dart
List<int>? _ipv4(String host)
```

Rozpozná textovou IPv4 adresu.

**Vstupy, výsledek, účinky a meze:** Vstupy: Hostitel. Výsledek: Čtyři čísla 0–255, nebo null. Postup: Rozdělí podle teček; jen přesně 4 části s celým číslem 0–255. Účinky: Žádné. Chyby a meze: Nečíselná nebo prázdná část => null. Volající: odhadDosahuOdkazuReportu. Životnost: Čistá funkce.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026, v novějších APK včetně 1.46.2+62 nainstalovaného 17. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech těchto stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup](../../uzivatel/report-a-sdileni.md#dosah-odkazu), [stavy obrazovky](../../technika/export-obrazovka.md), [server reportů](../../technika/reporty.md).

<a id="symbol-4244dfbbcd46b44f"></a>
### `_dosahIpv4`

**ID:** `SYMBOL-4244dfbbcd46b44f` · **Umístění:** `mobile/lib/core/utils/dosah_odkazu_reportu.dart:85`

```dart
DosahOdkazuReportu _dosahIpv4(List<int> ip)
```

Zařadí IPv4 adresu.

**Vstupy, výsledek, účinky a meze:** Vstupy: Čtyři čísla. Výsledek: DosahOdkazuReportu. Postup: 100.64–127.x => tailnetIp; 10.x, 127.x, 0.x, 172.16–31.x, 192.168.x, 169.254.x => domaciSit; jinak verejny. Účinky: Žádné. Chyby a meze: Rozsah 100.64.0.0/10 používají i jiné sítě (CGNAT); text pak mluví o Tailscale. Volající: odhadDosahuOdkazuReportu. Životnost: Čistá funkce.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026, v novějších APK včetně 1.46.2+62 nainstalovaného 17. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech těchto stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup](../../uzivatel/report-a-sdileni.md#dosah-odkazu), [stavy obrazovky](../../technika/export-obrazovka.md), [server reportů](../../technika/reporty.md).

<a id="symbol-5a1c09d3e68afcb5"></a>
### `_dosahIpv6`

**ID:** `SYMBOL-5a1c09d3e68afcb5` · **Umístění:** `mobile/lib/core/utils/dosah_odkazu_reportu.dart:96`

```dart
DosahOdkazuReportu _dosahIpv6(String host)
```

Zařadí IPv6 adresu.

**Vstupy, výsledek, účinky a meze:** Vstupy: Hostitel s dvojtečkou (může mít zónu %…). Výsledek: DosahOdkazuReportu. Postup: Odstraní zónu; ::1 a :: => domaciSit; prefix fd7a:115c:a1e0: => tailnetIp; první skupina nečitelná => bezAdresy; fc00::/7 a fe80::/10 => domaciSit; jinak verejny. Účinky: Žádné. Chyby a meze: Jen podle první skupiny; nevyhodnocuje další speciální rozsahy. Volající: odhadDosahuOdkazuReportu. Životnost: Čistá funkce.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026, v novějších APK včetně 1.46.2+62 nainstalovaného 17. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech těchto stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup](../../uzivatel/report-a-sdileni.md#dosah-odkazu), [stavy obrazovky](../../technika/export-obrazovka.md), [server reportů](../../technika/reporty.md).

## Modul `mobile/lib/presentation/pages/export/upozorneni_dosahu_reportu.dart`

Nový soubor RUN9b (pin HEAD `aab311b8bae20816ca4e60b1c10ea2dcaac0fa788af5c9f998bd821efda5d167`). Karty vznikly úplným ručním čtením zdroje; rozsahy určil lexikální lokátor bez analyzéru.

<a id="symbol-bf5e74846f1f9d0e"></a>
### `UpozorneniDosahuReportu`

**ID:** `SYMBOL-bf5e74846f1f9d0e` · **Umístění:** `mobile/lib/presentation/pages/export/upozorneni_dosahu_reportu.dart:6`

```dart
class UpozorneniDosahuReportu
```

Upozornění v listu Report vygenerován, že se lékař k odkazu nejspíš nedostane.

**Vstupy, výsledek, účinky a meze:** Vstupy: reportUrl. Výsledek: StatelessWidget. Postup: U veřejné adresy nic nezobrazí. Jinak ukáže nadpis, důvod podle dosahu a kroky, jak lékaři poslat PDF přes tisk prohlížeče. Účinky: Žádné; nic neblokuje, odkaz jde dál otevřít i sdílet. Chyby a meze: Vlastní PDF aplikace ani server nevyrábí; `/report/<token>/pdf` je jen návod na tisk. Volající: _ExportPageState._showReportOptions (list po vytvoření odkazu). Životnost: Bez stavu.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026, v novějších APK včetně 1.46.2+62 nainstalovaného 17. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech těchto stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup](../../uzivatel/report-a-sdileni.md#dosah-odkazu), [stavy obrazovky](../../technika/export-obrazovka.md), [server reportů](../../technika/reporty.md).

<a id="symbol-c4567ddcc20a92fa"></a>
### `UpozorneniDosahuReportu.new`

**ID:** `SYMBOL-c4567ddcc20a92fa` · **Umístění:** `mobile/lib/presentation/pages/export/upozorneni_dosahu_reportu.dart:16`

```dart
const UpozorneniDosahuReportu({super.key, required this.reportUrl})
```

Vytvoří upozornění pro daný odkaz.

**Vstupy, výsledek, účinky a meze:** Vstupy: key a povinný reportUrl. Výsledek: Instance. Postup: Const konstruktor. Účinky: Žádné. Chyby a meze: Žádné. Volající: _ExportPageState._showReportOptions. Životnost: Const instance.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026, v novějších APK včetně 1.46.2+62 nainstalovaného 17. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech těchto stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup](../../uzivatel/report-a-sdileni.md#dosah-odkazu), [stavy obrazovky](../../technika/export-obrazovka.md), [server reportů](../../technika/reporty.md).

<a id="symbol-e7315707f05b5320"></a>
### `UpozorneniDosahuReportu.build`

**ID:** `SYMBOL-e7315707f05b5320` · **Umístění:** `mobile/lib/presentation/pages/export/upozorneni_dosahu_reportu.dart:20`

```dart
@override
  Widget build(BuildContext context)
```

Vykreslí upozornění podle odhadu dosahu.

**Vstupy, výsledek, účinky a meze:** Vstupy: Kontext a reportUrl. Výsledek: SizedBox.shrink u veřejné adresy, jinak rámeček s textem. Postup: odhadDosahuOdkazuReportu; verejny => prázdné místo. Jinak vybere text reportDosahDuvodTailnet / TsNet / DomaciSit / BezAdresy a vykreslí kontejner (barvy secondaryContainer z tématu) s ikonou, nadpisem reportDosahNadpis, důvodem a kroky reportDosahPdfKroky. Účinky: Žádné. Chyby a meze: Jen odhad podle adresy; vykreslení na telefonu nebylo ověřeno. Volající: Flutter. Životnost: Při každém sestavení listu.

**Dostupnost:** V předchozím APK 1.44.0+58 tato jednotka není. Je v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 nainstalovaném u majitele 12. 11. 2026, v novějších APK včetně 1.46.2+62 nainstalovaného 17. 11. 2026 a v repozitáři (HEAD `c23642ff8`); soubor je ve všech těchto stavech shodný. Nic nebylo spuštěno ani vykresleno.

**Souvislosti:** [uživatelský postup](../../uzivatel/report-a-sdileni.md#dosah-odkazu), [stavy obrazovky](../../technika/export-obrazovka.md), [server reportů](../../technika/reporty.md).

[Souvislosti výstupu a rozhodovací karty](../../medicina/export-stavy-a-volby.md) propojují skutečné UI,přípravu a význam výsledku;nový telefonní průchod zde nebyl proveden.
