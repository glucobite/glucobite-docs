# Moje data: celá současná obrazovka

[Postup pro uživatele](../../uzivatel/smazani-uctu-a-darovani.md) · [Technický tok](../../technika/odvolani-pred-vymazem.md) · [Moje data](../../uzivatel/ucet-a-data.md)

Každá současná definice má vlastní osmipolový výklad a úplný prototyp. Pole se počítají zvlášť; anonymní role jsou již zahrnuté mezi funkcemi. Současný zdroj byl čten staticky, bez skutečného účtu, exportu, sdílení nebo mazání. Starší izolované důkazy jiného SHA zůstávají v pracovní historii.

## SYMBOL-6b627483c0c3c556

`MyDataPage`

```dart
class MyDataPage extends StatefulWidget
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 82–87; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Účtová obrazovka pro stažení osobní kopie dat, deaktivaci a výmaz.

**Vstupy:** Volitelný key, přihlášené služby z DI a lokalizovaný kontext.

**Výstup:** StatefulWidget MyDataPage.

**Postup:** Dostupná z Nastavení na /my-data. Nevyžaduje ID účtu jako argument; používá přihlášené služby. Zobrazí také pasivní údaj o nečitelné databázové karanténě, je-li nenulový.

**Vedlejší účinky:** Konstrukce sama nic nečte ani nemaže.

**Chyby a meze:** Dostupnost klientů a chyby řeší až konkrétní metody State.

**Volající a návaznosti:** Nastavení přes /my-data a router my-data.

**Čas a souběh:** Každá instance má vlastní State; žádná společná transakce více účtových akcí.

## SYMBOL-d0c5f8590bb8edf2

`MyDataPage.new`

```dart
const MyDataPage({super.key})
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 83–83; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Vytvoří konfigurační widget stránky.

**Vstupy:** super.key, bez vlastních datových parametrů.

**Výstup:** Konstantně konstruovatelný widget.

**Postup:** Volitelný key, žádná síťová nebo úložná akce v konstruktoru. Datové operace spouští až stavové metody po uživatelské akci.

**Vedlejší účinky:** Jen přiřazení key nadřazené třídě.

**Chyby a meze:** Neověřuje registraci účtového klienta v konstruktoru.

**Volající a návaznosti:** Router a statické widgetové scénáře.

**Čas a souběh:** Žádný HTTP požadavek nezačíná samotnou konstrukcí.

## SYMBOL-531aa4655571eff6

`MyDataPage.createState`

```dart
State<MyDataPage> createState()
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 86–86; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Přidělí stav jedné instance účtové stránky.

**Vstupy:** Životní cyklus konkrétního StatefulWidget.

**Výstup:** `State<MyDataPage>` jako nový _MyDataPageState.

**Postup:** Vrací nový _MyDataPageState s neaktivním exportem. Stav není globální zámek a jeho zánik automaticky neruší již zahájený HTTP požadavek.

**Vedlejší účinky:** Samotné tělo nevykonává export ani výmaz.

**Chyby a meze:** Nemá vlastní převod výjimek.

**Volající a návaznosti:** Flutter při vytvoření State.

**Čas a souběh:** Nový State začíná s _exporting=false; zaniknutí neruší předchozí Future.

## SYMBOL-021a0cb180599007

`_MyDataPageState`

```dart
class _MyDataPageState extends State<MyDataPage>
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 89–458; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Řídí tři uživatelské operace, hlášky a exportní dialog.

**Vstupy:** DI klienti, context a události exportu, deaktivace a mazání.

**Výstup:** Stavová účtová obrazovka.

**Postup:** Jediný příznak _exporting chrání export. Deaktivace a výmaz nemají vlastní busy guard; potvrzovací dialogy omezují běžné UI, ale metoda sama souběh nevylučuje. Používá mounted k ochraně vybraných UI kroků, nikoli transakci s účtem.

**Vedlejší účinky:** Konkrétní metody provádějí HTTP, dočasné soubory, sdílení a odhlášení.

**Chyby a meze:** Jediný busy je pro export; nesmí být vykládán jako zákaz všech souběžných operací.

**Současný kód** (HEAD `472c9978d`; je i ve vydaném APK 1.44.0+58): Nový `initState` bez čekání zavolá `_predpripravSlozkuSyai` (`SyaiNastaveni.slozka()`, chyba se potlačí).

**Volající a návaznosti:** MyDataPage.createState a callbacky seznamu/dialogů.

**Čas a souběh:** mounted chrání vybrané UI kroky, nikoli společnou původní generaci účtu.

## SYMBOL-8f2f9bc2b395b291

`_MyDataPageState._predpripravSlozkuSyai`

```dart
static Future<void> _predpripravSlozkuSyai()
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 102–106; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Předem zjistí složku Syai, aby varování před smazáním účtu mohlo počet ve frontě Syai přečíst synchronně bez čekání na platformu.

**Vstupy:** Bez argumentů; statická metoda.

**Výstup:** `Future<void>`; složku nevrací.

**Postup:** Zavolá `await SyaiNastaveni.slozka()` (cesta z `getApplicationSupportDirectory` a podsložka Syai, zapamatovaná v `SyaiNastaveni.slozkaZnama`); jakoukoli výjimku zahodí.

**Vedlejší účinky:** Jen zapamatování cesty v paměti procesu; složku nevytváří a nic neposílá na server.

**Chyby a meze:** Chyba se nehlásí; bez platformy (například v testech) se nestane nic. Nezaručí, že cesta bude známá dřív, než ji varování potřebuje; pak dialog ukáže „nevíme“.

**Volající a návaznosti:** `_MyDataPageState.initState` přes `unawaited`.

**Čas a souběh:** Běží na pozadí při otevření obrazovky Moje data; obrazovku neblokuje.

## SYMBOL-e4480a609be042de

`_MyDataPageState._api`

```dart
DataSubjectApiClient get _api
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 92–92; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Dohledá aktuálně registrovaného účtového klienta.

**Vstupy:** Aktuální registrace `getIt<DataSubjectApiClient>`().

**Výstup:** DataSubjectApiClient podle právě dostupné DI registrace.

**Postup:** Getter `getIt<DataSubjectApiClient>`(); nic necachuje. Chybějící registrace může vyhodit výjimku. HTTP účet vybírá autentizační vrstva, nikoli tento getter.

**Vedlejší účinky:** Getter pouze hledá službu; síť volají až její metody.

**Chyby a meze:** Chybějící registrace může vyhodit výjimku.

**Volající a návaznosti:** _export, _deactivate a _deleteAccount.

**Čas a souběh:** Nic necachuje a nezachycuje identitu účtu pro celý víceawait tok.

## SYMBOL-1d9968359233d0fc

`_MyDataPageState._export`

```dart
Future<void> _export(String format)
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 110–176; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Stáhne export, vytvoří dočasnou místní kopii a otevře systémové sdílení.

**Vstupy:** String format, _api, místní filesystem, notifier a sdílení.

**Výstup:** `Future<void>`; zpráva o výsledku exportu.

**Postup:** Při _exporting ihned skončí, jinak ho nastaví před await a zobrazí nezavřitelný progress. Stáhne všechny bajty, uklidí exporty starší hodiny, získá/vytvoří složku exports a zapíše soubor s flush. Teprve potom kontroluje mounted, zavře progress a spustí Share. Po návratu hlásí hotovo bez vyhodnocení výsledku sdílení. Catch provede další pop a chybu; po chybě Share jde o druhý pop. Finally resetuje busy jen při mounted. Žádné rušení přenosu či AccountScope guard.

**Vedlejší účinky:** GET export, úklid starých místních exportů, vytvoření adresáře a zápis s flush, systémové sdílení.

**Chyby a meze:** Catch může po již zavřeném progress zkusit další pop při chybě share; úspěch zprávy nepotvrzuje příjemce.

**Současný kód** (HEAD `472c9978d`; je i ve vydaném APK 1.44.0+58): Výsledek `Share.shareXFiles` se kontroluje: hlášku vybere `hlaskaPoSdileniExportu` podle stavu sdílení. Zavřené sdílení tedy není „Export hotový“, neznámý výsledek je „nevíme“. Velikost v MB píše `mmolText` s čárkou podle jazyka.

**Volající a návaznosti:** ZIP/JSON dlaždice v build.

**Čas a souběh:** Guard _exporting se nastaví před await. Zápis souboru předchází mounted; zánik State I/O neanuluje.

<a id="ui-3e24f5996f3a27f0"></a>
**Otevření dialogu `UI-3e24f5996f3a27f0`** (`showDialog<void>`, `my_data_page.dart:117`, vlastník `_MyDataPageState._export`): **Spouštěč:** `_export(format)` z dlaždic exportu ZIP a JSON a z varovného kroku před smazáním účtu. **Druh a obsah:** průběhový `showDialog<void>` s `barrierDismissible: false` a bez čekání (`unawaited`). Widget `_ExportProgressDialog` sleduje `ValueNotifier`: nejdřív sestavování, pak stažené MB, případně z celku, s desetinnou čárkou podle jazyka. **Zavření:** po zápisu souboru do adresáře exportů se dialog zavře kořenovým navigátorem před sdílením; při chybě se také zavře a ukáže hlášku `myDataExportFailed`. Volby ani zrušení nemá.

## SYMBOL-f83dc05a3f5d0633

`_MyDataPageState._export.@setState:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 113–113; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Zablokuje další export před prvním čekáním.

**Vstupy:** Aktuální _exporting v rodiči.

**Výstup:** void; busy=true.

**Postup:** Synchronně nastaví _exporting=true a vyvolá překreslení. Tím znepřístupní oba exportní řádky; serverový úspěch ještě neexistuje.

**Vedlejší účinky:** Synchronní setState vyvolá rebuild exportových dlaždic.

**Chyby a meze:** Není serverovým zámkem a neblokuje samostatně deaktivaci či výmaz.

**Volající a návaznosti:** První setState v _export.

**Čas a souběh:** Proběhne před vytvořením progress a prvním await.

## SYMBOL-38be2b6a2b39cd59

`_MyDataPageState._export.@builder:1`

```dart
(_)
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 120–120; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Sestaví průběhový dialog s přenášeným textem.

**Vstupy:** Nepoužitý BuildContext a zachycený `ValueNotifier<String>` progress.

**Výstup:** _ExportProgressDialog s živým textem.

**Postup:** Předá ValueNotifier do _ExportProgressDialog. Hlavní operace na uzavření showDialog nečeká.

**Vedlejší účinky:** Jen vytvoření widgetu, bez souborů a HTTP.

**Chyby a meze:** Nezajišťuje samo dokončení nebo zrušení přenosu.

**Volající a návaznosti:** showDialog v _export.

**Čas a souběh:** Hlavní metoda na Future dialogu nečeká; jeho lifecycle není lifecycle HTTP.

## SYMBOL-5dcf22c5ace0ac9e

`_MyDataPageState._export.@onProgress:1`

```dart
(received, total)
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 125–135; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Přepočte přijaté bajty do čitelného průběhu.

**Vstupy:** received a total z přenosového callbacku.

**Výstup:** void; změní progress.value na formátovaný text.

**Postup:** Dělí 1024² a formátuje na jednu desetinu, v textu označuje MB. Total>0 ukazuje přijato z celku, jinak jen přijato. Neomezuje procenta ani záporné vstupy; mění pouze notifier, nikoli celý State.

**Vedlejší účinky:** Změna notifieru, nikoli setState celé stránky.

**Chyby a meze:** Total<=0 neukazuje celek; vstupy nejsou omezeny na kladné nebo monotónní.

**Volající a návaznosti:** DataSubjectApiClient.exportAll přes Dio onReceiveProgress.

**Čas a souběh:** Počty přicházejí až při přenosu bajtů; čekání na sestavení exportu má neurčitý text.

## SYMBOL-152835714448160f

`_MyDataPageState._export.@setState:2`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 174–174; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Po dokončení nebo zachycené chybě znovu povolí export.

**Vstupy:** Živý rodičovský State po finally.

**Výstup:** void; _exporting=false.

**Postup:** Ve finally, jen při mounted, nastaví false. Nezaručuje uložení souboru mimo dočasnou složku, neruší již otevřenou systémovou nabídku.

**Vedlejší účinky:** Rebuild znovu povolí exportní položky.

**Chyby a meze:** Nedokládá úspěch serveru, zápisu ani sdílení.

**Volající a návaznosti:** Finally _export, jen při mounted.

**Čas a souběh:** Proběhne i po zachycené chybě; notifier se zde záměrně nedisposuje.

## SYMBOL-f1326ff51e691914

`_MyDataPageState._deactivate`

```dart
Future<void> _deactivate()
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 180–217; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Vyžádá souhlas s deaktivací a po serverové odpovědi odhlásí telefon.

**Vstupy:** Kontext, lokalizace a výsledek potvrzovacího dialogu.

**Výstup:** `Future<void>`; po úspěchu přechod na login.

**Postup:** Pokračuje pouze pro dialog true. POST, mounted, forceLogout, mounted, přesměrování /login. Výjimky z POST i z následného odhlášení používají stejnou zprávu Deaktivace se nepodařila; selhání místní části nevrací již potvrzený serverový stav. Při zániku widgetu po POST místní odhlášení přeskočí.

**Vedlejší účinky:** Serverový POST a následné místní forceLogout, pak navigace.

**Chyby a meze:** Stejná chybová věta pokrývá i pozdější lokální selhání; serverová deaktivace se automaticky nevrací.

**Volající a návaznosti:** Účtová dlaždice deaktivace.

**Čas a souběh:** Bez samostatného busy; po POST a po logout jsou mounted kontroly, nikoli zámek účtu.

<a id="ui-a5100ef96136fcf5"></a>
**Otevření dialogu `UI-a5100ef96136fcf5`** (`showDialog<bool>`, `my_data_page.dart:182`, vlastník `_MyDataPageState._deactivate`): **Spouštěč:** dlaždice deaktivace účtu (`_deactivate`). **Druh a obsah:** `showDialog<bool>` s titulkem a textem deaktivace. Potvrzovací tlačítko má barvu chyby, zrušení je zvýrazněné a má `autofocus`. **Potvrzení:** `deactivateAccount()`, odhlášení (`forceLogout`) a přechod na `/login`; chyba ukáže hlášku `myDataDeactivateFailed`. **Zrušení:** zrušení nebo zavření nic nedělá. Rozsah deklarace v kartě výše je posunutý; platí HEAD ř. 180–217 (FIND-D3-2221).

## SYMBOL-0ce0d3c2a7e59541

`_MyDataPageState._deactivate.@builder:1`

```dart
(ctx)
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 184–201; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Vysvětlí dopad deaktivace a nabídne dvě rozhodnutí.

**Vstupy:** Dialogový ctx a l10n.

**Výstup:** AlertDialog s potvrzením a zrušením.

**Postup:** AlertDialog používá ARB text o zachování dat, zastavení přihlášení/synchronizace a serverových alarmů. Deaktivovat je chybová barva, Zrušit má autofocus. Samotné sestavení nevykoná POST.

**Vedlejší účinky:** Render textů a dvou navigačních akcí.

**Chyby a meze:** Zobrazení samo nevolá POST; null návrat není potvrzení.

**Volající a návaznosti:** `showDialog<bool>` v _deactivate.

**Čas a souběh:** Čekající rodič pokračuje jen po true.

## SYMBOL-1021026233bc93bc

`_MyDataPageState._deactivate.@builder:1.@onPressed:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 189–189; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Potvrdí úmysl deaktivovat účet.

**Vstupy:** Dialogový BuildContext ctx.

**Výstup:** void; z dialogu vrátí true.

**Postup:** Navigator.pop(ctx,true) vrátí rozhodnutí čekající metodě. API volá teprve rodič po návratu dialogu; callback nemá vlastní síťový účinek.

**Vedlejší účinky:** Navigator.pop uzavře potvrzení.

**Chyby a meze:** Samotná akce ještě nic nedeaktivuje na serveru.

**Volající a návaznosti:** Červené tlačítko Deaktivovat.

**Čas a souběh:** Rodič zahájí POST teprve po návratu Future.

## SYMBOL-ffd006aef2002fd0

`_MyDataPageState._deactivate.@builder:1.@onPressed:2`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 197–197; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Zruší deaktivaci.

**Vstupy:** Dialogový ctx.

**Výstup:** void; z dialogu vrátí false.

**Postup:** Vrátí false z dialogu, takže rodič skončí bez POST. Zavření bez hodnoty rovněž nesplní podmínku true.

**Vedlejší účinky:** Uzavření potvrzení bez serverové operace.

**Chyby a meze:** Zavření s null má pro rodiče stejný odmítavý význam.

**Volající a návaznosti:** Tlačítko Zrušit s autofocus.

**Čas a souběh:** Bez čekání či persistence.

## SYMBOL-27f3c0f3a0e1db26

`_MyDataPageState._deleteAccount`

```dart
Future<void> _deleteAccount()
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 221–346; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Provede současný výmaz s dobrovolným předkrokem odvolání darování a následnými potvrzeními.

**Vstupy:** DI darovací a účtový klient, výsledky předkroku, potvrzení a heslo.

**Výstup:** `Future<void>`; zpráva počtů nebo důvod chyby.

**Postup:** Je-li DonationApiClient v DI, zavolá nabídku odvolání; false nebo !mounted skončí, výjimka dovolí pokračovat. Pak vyžaduje true z varování a neprázdné heslo. Otevře progress, await DELETE, odděleně potlačí chybu purgeLocalAccountData a bez čekání spustí smazExporty. Při mounted zavře progress, přejde /login a ukáže totalRows/filesDeleted na 8 sekund. Catch pokrývá i pozdější parse/navigaci a sám nezjišťuje serverový stav.

**Vedlejší účinky:** Případné revoke/send/share, potom nezávislý DELETE; lokální purge a další úklid exportů.

**Chyby a meze:** Výjimka předkroku neblokuje další potvrzení. Chyba po serverovém commitu neprokazuje nesmazaný účet; samostatné donation indikátory klient nečte.

**Současný kód** (HEAD `472c9978d`; je i ve vydaném APK 1.44.0+58): Po darovacím předkroku nabídne `nabidnoutExportKarantenyPredSmazanim` uložení neodeslaných záznamů z karantény a odložené fronty Syai. „Zpět“ smazání zastaví, chyba se bere jako pokračovat. Pak načte `nactiSouhrnPredSmazanimUctu` (chyba → vše „nevíme“) a v cyklu otevírá `_DeleteWarningDialog`. Volba `exportZip` spustí `_export('zip')`, `exportNeodeslane` spustí `ulozitNeodeslanePredSmazanimUctu`; obě se pak vrátí do dialogu. Pokračuje jen při `pokracovat`. Po úspěšném DELETE nabídne `nabidnoutUklidPoSmazaniUctu`: kopii karantény a fronty Syai smaže jen po potvrzení, jinak je nechá. Chyba úklidu už nehlásí nesmazaný účet.

**Volající a návaznosti:** Dlaždice Nevratně smazat účet.

**Čas a souběh:** Bez vlastního busy/generačního guardu; po předkroku a dialozích kontroluje mounted, cleanup po DELETE se snaží provést i před posledním mounted.

<a id="ui-7348810cb1dc6501"></a>
**Otevření dialogu `UI-7348810cb1dc6501`** (`showDialog<_VolbaVarovani>`, `my_data_page.dart:267`, vlastník `_MyDataPageState._deleteAccount`): **Spouštěč:** krok 1 smazání účtu v `_deleteAccount`, po nabídce odvolání darovaných dat a uložení karantény. **Druh a obsah:** `showDialog<_VolbaVarovani>` v cyklu s `_DeleteWarningDialog(souhrn: …)`. Dialog vyjmenuje, co se ztratí, včetně toho, co je jen v telefonu: neodeslané záznamy, karanténa a fronta Syai, s počtem, nebo „nevíme“. **Volby:** `exportZip` spustí `_export('zip')` a `exportNeodeslane` uloží neodeslané záznamy; po obou se varování ukáže znovu. `pokracovat` vede ke kroku 2. **Zrušení:** zavření nebo zpět smazání ukončí. Na HEAD je toto místo doložené ručním čtením zdroje, protože se řádek volání od zmrazení inventáře změnil.

<a id="ui-781ea717b8fc92da"></a>
**Otevření dialogu `UI-781ea717b8fc92da`** (`showDialog<String>`, `my_data_page.dart:287`, vlastník `_MyDataPageState._deleteAccount`): **Druh a obsah:** krok 2, `showDialog<String>` s `barrierDismissible: false` a `_DeleteConfirmDialog`. Uživatel opíše potvrzovací slovo (`kDeleteConfirmWord`, bez ohledu na velikost písmen) a zadá heslo; potvrzení je aktivní, jen když obojí sedí. **Účinek:** vrátí heslo pro serverový výmaz (step-up vyžaduje i server). **Zrušení:** „Zrušit“ vrátí `null` a smazání skončí.

<a id="ui-af2955393bc5d8f9"></a>
**Otevření dialogu `UI-af2955393bc5d8f9`** (`showDialog<void>`, `my_data_page.dart:295`, vlastník `_MyDataPageState._deleteAccount`): **Druh a obsah:** krok 3, průběhový `showDialog<void>` s `barrierDismissible: false` a bez čekání, `_ExportProgressDialog.plain` s textem `myDataDeleteProgress`. **Zavření:** po úspěšném `deleteAccount` a místním úklidu se zavře kořenovým navigátorem. Pak následuje nabídka úklidu po smazání účtu, přechod na `/login` a hláška s počty smazaných řádků a souborů; při chybě se také zavře a ukáže hlášku z `_deleteError`. Volby ani zrušení nemá.

## SYMBOL-ee7dccc3e9f83020

`_MyDataPageState._deleteAccount.@builder:1`

```dart
(_)
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 269–269; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Zobrazí první popis ztracených funkcí a dat.

**Vstupy:** Nepoužitý kontext builderu.

**Výstup:** `_DeleteWarningDialog(souhrn: souhrn)` se souhrnem toho, co je jen v telefonu.

**Postup:** Vytvoří `_DeleteWarningDialog` se souhrnem z `nactiSouhrnPredSmazanimUctu`; heslový krok se otevře jen po volbě `_VolbaVarovani.pokracovat`.

**Vedlejší účinky:** Jen sestavení varování.

**Chyby a meze:** Bez volby pokračovat se následující potvrzení neotevře; volby exportu dialog zavřou a po exportu se otevře znovu.

**Volající a návaznosti:** První vlastní delete showDialog po darovacím předkroku.

**Čas a souběh:** Předchozí revoke mohlo již uspět, i když člověk toto varování zruší.

## SYMBOL-8d882282565bd0a6

`_MyDataPageState._deleteAccount.@builder:2`

```dart
(_)
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 290–290; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Zobrazí závěrečné potvrzení výmazu.

**Vstupy:** Nepoužitý kontext builderu.

**Výstup:** Konstantní _DeleteConfirmDialog.

**Postup:** Vytvoří _DeleteConfirmDialog, jehož výsledek je heslo nebo null. Vnější dialog nejde zavřít klepnutím mimo; explicitní Zrušit je dostupné.

**Vedlejší účinky:** Vytvoří UI zadání slova a hesla.

**Chyby a meze:** Null nebo prázdný návrat nepovolí DELETE; bariéru mimo dialog blokuje volající.

**Volající a návaznosti:** Druhý vlastní potvrzovací showDialog.

**Čas a souběh:** Serverová správnost hesla se ověřuje až po uzavření dialogu.

## SYMBOL-d7caff5c3ee0b764

`_MyDataPageState._deleteAccount.@builder:3`

```dart
(_)
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 298–300; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Zobrazí neurčitý průběh již odesílaného výmazu.

**Vstupy:** Zachycený lokalizovaný text průběhu.

**Výstup:** _ExportProgressDialog.plain.

**Postup:** Použije plain variantu progress s přeloženým textem. Nezobrazuje skutečný počet zpracovaných řádků ani procento; showDialog není čekáno.

**Vedlejší účinky:** Jen sestavení neurčitého progress.

**Chyby a meze:** Nezobrazuje procento serverového výmazu.

**Volající a návaznosti:** `showDialog<void>` v _deleteAccount bez await.

**Čas a souběh:** Blokace dialogu neanuluje ani nesynchronizuje HTTP požadavek.

## SYMBOL-e27ee7c96f125f34

`_MyDataPageState._deleteError`

```dart
static String _deleteError(AppLocalizations l10n, Object e)
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 351–359; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Přeloží vybrané HTTP chyby výmazu do účtové hlášky.

**Vstupy:** AppLocalizations l10n a Object e.

**Výstup:** String místního chybového textu.

**Postup:** 401 vždy označí jako špatné heslo, 429 jako příliš mnoho pokusů, 400 jako chybějící potvrzení. Nerozlišuje 401 za neplatnou relaci. Ostatní chyby přes _friendlyError vloží do textu tvrdícího beze změny, což u ztracené odpovědi nebo pozdější chyby není důkaz.

**Vedlejší účinky:** Čisté čtení statusu a formátování textu.

**Chyby a meze:** 401 nemusí vždy znamenat chybné heslo; obecná věta beze změny není důkaz po ztracené odpovědi.

**Volající a návaznosti:** Catch _deleteAccount.

**Čas a souběh:** Neověřuje fázi commitu ani aktuální stav účtu.

## SYMBOL-d12e267580147981

`_MyDataPageState._friendlyError`

```dart
static String _friendlyError(AppLocalizations l10n, Object e)
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 361–368; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Získá detail chyby pro lidský text.

**Vstupy:** l10n a Object e, případně Dio response.data/detail.

**Výstup:** String detailu nebo obecné chyby.

**Postup:** U Dio preferuje nenull data[detail].toString(), jinak message a fallback chyba připojení. Ostatní Object.toString. Nevytváří klasifikaci fáze operace, neověřuje serverový stav a nezaručuje lokalizaci obsahu detail.

**Vedlejší účinky:** Pouze převody hodnot na text.

**Chyby a meze:** Map.detail může být nelokalizovaný nebo strukturovaný; nezajišťuje validaci stavu operace.

**Volající a návaznosti:** _deleteError, _export catch a _deactivate catch.

**Čas a souběh:** Čte zachycenou výjimku bez dalšího dotazu na server.

## SYMBOL-2150ea4cbcafa9a7

`_MyDataPageState._bezpecneJmeno`

```dart
static String _bezpecneJmeno(String jmeno)
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 372–378; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Omezí název místního exportu na poslední cestový segment.

**Vstupy:** String jmeno z exportního klienta.

**Výstup:** String posledního segmentu nebo glucobite-export.

**Postup:** Rozdělí podle obou lomítek, vezme poslední a trimuje. Prázdný, tečka a dvě tečky dávají glucobite-export; ostatní segment vrátí beze změny. Chrání nadřazenou cestu nad předchozí sanitací klienta, ale není plná validace všech názvů systému.

**Vedlejší účinky:** Místní textová transformace.

**Chyby a meze:** Není úplná platformní validace jmen; sama nemění obsah ani příponu exportu.

**Volající a návaznosti:** _export před zápisem souboru.

**Čas a souběh:** Synchronní helper; žádné skutečné soubory se při výpočtu neotevírají.

## SYMBOL-a29085b2d2a90d72

`_MyDataPageState._humanSize`

```dart
static String _humanSize(int bytes)
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 380–384; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Formátuje bajty pro zprávu exportu a karantény.

**Vstupy:** int bytes.

**Výstup:** Text velikosti B, kB nebo MB.

**Postup:** Pod 1024 vrátí celé B, pod 1024² zaokrouhlené kB bez desetiny, jinak MB na jednu desetinu. Používá binární dělitele s těmito textovými jednotkami. Záporný vstup neodmítá, 1048575 dává 1024 kB.

**Vedlejší účinky:** Bez I/O, jen dělení a zaokrouhlení.

**Chyby a meze:** Neodmítá záporné číslo a používá binární dělitele s těmito popisky.

**Volající a návaznosti:** Exportní úspěch a _KarantenaRadek.

**Čas a souběh:** Neprovádí vlastní měření souboru ani časovou retenci.

## SYMBOL-72dc675c185d2ca8

`_MyDataPageState._snack`

```dart
void _snack(String text, {bool error = false})
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 386–394; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Zobrazí stručný výsledek operace.

**Vstupy:** String text a bool error s výchozí false.

**Výstup:** void; požádá messenger o zobrazení SnackBar.

**Postup:** Předaný text dá do SnackBar, chyba červená shade700 na 6 s, ostatní na 5 s. Neprovádí opravu ani retry.

**Vedlejší účinky:** Zpráva na 5 nebo 6 sekund podle error, při chybě červená.

**Chyby a meze:** Nevytváří retry, odvolání ani ověření výsledku na serveru.

**Volající a návaznosti:** Export, deaktivace a chybová větev výmazu.

**Čas a souběh:** Používá právě dostupný context; volající typicky kontrolují mounted.

## SYMBOL-2c6bf3500a0409d0

`_MyDataPageState.build`

```dart
Widget build(BuildContext context)
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 399–457; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Sestaví exportní a účtovou sekci v posuvném seznamu.

**Vstupy:** BuildContext, theme, lokalizace a _exporting.

**Výstup:** Scaffold s posuvným seznamem účtových operací.

**Postup:** Dva formáty exportu sdílejí _exporting a při něm jsou disabled. Přidá pokyn nechat aplikaci otevřenou, podmíněnou karanténu, deaktivaci a červený výmaz. Účtové řádky nemají navázaný vlastní busy příznak; běžnou interakci překrývá dialog. Názvy jsou z ARB, ne z technických komentářů.

**Vedlejší účinky:** Render a připojení callbacků.

**Chyby a meze:** Pouze exportní dlaždice mají busy podmínku; serverové schopnosti zde neověřuje.

**Volající a návaznosti:** Flutter při rebuild MyData State.

**Čas a souběh:** Karanténní child může založit nový Future při přestavbě; render není souhlas k výmazu.

## SYMBOL-02e495e77c8490b7

`_MyDataPageState.build.@callback:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 414–414; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Spustí export ZIP z prvního řádku.

**Vstupy:** Aktuální povolení exportu v sestavené dlaždici.

**Výstup:** `Future<void>` z _export se zip.

**Postup:** Volá _export(zip), pokud je callback v build povolen. Výsledek sdílí přes společnou cestu a busy guard; nevyžaduje heslo ani předchozí výmaz.

**Vedlejší účinky:** Nepřímo exportní HTTP, soubor a share.

**Chyby a meze:** Při _exporting je callback null; formát sám nezaručuje úspěšné sestavení.

**Volající a návaznosti:** ZIP dlaždice MyDataPage.

**Čas a souběh:** Interní guard _export znovu kontroluje busy před await.

## SYMBOL-f1de93c8dc523c58

`_MyDataPageState.build.@callback:2`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 422–422; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Spustí textový export JSON.

**Vstupy:** Aktuální povolení exportu v sestavené dlaždici.

**Výstup:** `Future<void>` z _export s json.

**Postup:** Volá _export(json) s týmž omezením souběhu. Rozdíl obsahu určuje server; widget sám žádný archiv nepřevádí.

**Vedlejší účinky:** Nepřímo GET, místní soubor a share.

**Chyby a meze:** JSON bez binárek definuje server; widget jej sám z ZIP nepřevádí.

**Volající a návaznosti:** JSON dlaždice MyDataPage.

**Čas a souběh:** Sdílí stejný exportový guard, nikoli souběhový zámek výmazu.

## SYMBOL-b3aace2352022984

`_KarantenaRadek`

```dart
class _KarantenaRadek extends StatelessWidget
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 470–497; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Pasivní informace o velikosti odložené nečitelné místní databáze.

**Vstupy:** Kontext a služba KarantenaDb.

**Výstup:** Pasivní StatelessWidget případného údaje velikosti.

**Postup:** Umožňuje zobrazit pouze text při kladném součtu karanténních bajtů. Nemá tlačítko ani onTap; skutečné měření deleguje službě v build.

**Vedlejší účinky:** Samotná konstrukce neměří ani nemaže soubory.

**Chyby a meze:** Není výběr obnovy nebo rozhodování o výmazu.

**Volající a návaznosti:** MyDataPage.build.

**Čas a souběh:** Retenční podmínky vlastní služba; samotná věta o 30 dnech nesplňuje jejich ověření.

## SYMBOL-bc06d91cc7f41659

`_KarantenaRadek.new`

```dart
const _KarantenaRadek()
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 471–471; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Vytvoří pasivní konfigurační widget.

**Vstupy:** Bez vlastních datových argumentů.

**Výstup:** Konstantně konstruovatelný _KarantenaRadek.

**Postup:** Bez parametrů a účinků; měření velikosti začne až build voláním služby.

**Vedlejší účinky:** Žádné I/O v konstruktoru.

**Chyby a meze:** Měření teprve v build.

**Volající a návaznosti:** Konstantní child seznamu MyDataPage.

**Čas a souběh:** Životnost Future se řídí pozdějším build, nikoli konstruktorem.

## SYMBOL-b6ce492d80c5878f

`_KarantenaRadek.build`

```dart
Widget build(BuildContext context)
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 474–496; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Načte velikost karantény pro textovou poznámku.

**Vstupy:** BuildContext a `Future<int>` z velikostBajtu.

**Výstup:** `FutureBuilder<int>` s initialData=0.

**Postup:** `FutureBuilder<int>` s initialData=0 a KarantenaDb.velikostBajtu. Každé nové build vytváří nový Future. Nemá odlišnou viditelnou chybu; null data v callbacku jsou nula.

**Vedlejší účinky:** Nepřímo místní čtení velikosti, nikoli výmaz.

**Chyby a meze:** Chyba čtení adresáře ve službě může vést k prázdnému seznamu a skrytí údaje.

**Volající a návaznosti:** Flutter pro _KarantenaRadek.

**Čas a souběh:** Každé build vytváří nový Future; nevede historii měření.

## SYMBOL-f56a59749d600074

`_KarantenaRadek.build.@builder:1`

```dart
(context, snapshot)
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 480–494; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Rozhodne, zda zobrazit informaci o starých neotevřených datech.

**Vstupy:** context a `AsyncSnapshot<int>`.

**Výstup:** SizedBox.shrink při <=0, jinak Padding s poznámkou.

**Postup:** Bajty<=0 vrátí SizedBox.shrink; kladné hodnoty formátuje _humanSize a dosadí do myDataQuarantineNote. Text uvádí automatické smazání po 30 dnech od odložení. Nezobrazuje soubory ani jejich obsah a není klikací.

**Vedlejší účinky:** Jen render přijatého součtu.

**Chyby a meze:** Null i chyba bez dat jsou vyloženy jako 0; skrytí neprokazuje prázdný disk.

**Volající a návaznosti:** FutureBuilder.builder v _KarantenaRadek.build.

**Čas a souběh:** Není hlídačem vypršení lhůty; nepouští žádné mazání.

## SYMBOL-824afe5fbdfa4800

`_ExportProgressDialog`

```dart
class _ExportProgressDialog extends StatelessWidget
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 500–535; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Dialog neurčitého průběhu pro export nebo výmaz.

**Vstupy:** Buď `ValueNotifier<String>`? progress, nebo String? text.

**Výstup:** StatelessWidget průběhového dialogu.

**Postup:** Volí mezi ValueNotifier a pevným textem; nemá počitadlo operací ani rušení požadavku. Widget drží reference, ale nedisponuje notifier.

**Vedlejší účinky:** Konstrukce a render; samotný dialog nedisponuje notifier.

**Chyby a meze:** Není mechanismem pro zrušení serverové akce.

**Volající a návaznosti:** _export a _deleteAccount.

**Čas a souběh:** Životnost UI dialogu a čekajícího požadavku je oddělená.

## SYMBOL-6e6b08966717bef5

`_ExportProgressDialog.new`

```dart
const _ExportProgressDialog({required this.progress}) : text = null
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 501–501; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Zapojí živý text exportního průběhu.

**Vstupy:** required nullable `ValueNotifier<String>`? progress.

**Výstup:** Instance s progress a text=null.

**Postup:** Povinný progress uloží a text nastaví null. Vedlejší účinky nemá; změnu textu vykresluje builder naslouchající notifieru.

**Vedlejší účinky:** Pouze přiřazení finálních referencí.

**Chyby a meze:** Required neodmítá null daného nullable typu; build má náhradní větev.

**Volající a návaznosti:** Builder exportního progress dialogu.

**Čas a souběh:** Notifier vlastní volající, dialog jej neuvolňuje.

## SYMBOL-c4439721c82e8ce4

`_ExportProgressDialog.plain`

```dart
const _ExportProgressDialog.plain({required this.text}) : progress = null
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 502–502; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Zapojí pevný text výmazu.

**Vstupy:** required String? text.

**Výstup:** Instance s text a progress=null.

**Postup:** Povinný nullable text, progress=null; chybějící text v build skončí výpustkou. Sám nezačne žádnou operaci.

**Vedlejší účinky:** Pouze konstrukce bez síťového účinku.

**Chyby a meze:** Null text se při renderu nahradí výpustkou.

**Volající a návaznosti:** Builder progress při výmazu.

**Čas a souběh:** Pevný text se s počty smazaných řádků průběžně neaktualizuje.

## SYMBOL-2bd0656263e51c76

`_ExportProgressDialog.build`

```dart
Widget build(BuildContext context)
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 508–534; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Zobrazí spinner a průběhový text a blokuje Zpět.

**Vstupy:** BuildContext a progress/text konfigurace.

**Výstup:** PopScope s canPop=false a AlertDialog.

**Postup:** PopScope(canPop:false) obaluje AlertDialog, spinner 22×22 se stroke2. Podle progress používá listener nebo pevný text. Klepnutí mimo blokuje volající showDialog.

**Vedlejší účinky:** Render spinneru a příslušného textového widgetu.

**Chyby a meze:** Bariéru mimo dialog zakazuje showDialog volajícího, nikoli tento widget.

**Volající a návaznosti:** Flutter pro _ExportProgressDialog.

**Čas a souběh:** ValueListenableBuilder sleduje notifier; žádný časovač nebo HTTP rušení.

## SYMBOL-4551d1c788a42c9f

`_ExportProgressDialog.build.@builder:1`

```dart
(_, value, __)
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 526–526; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Překreslí jediný text při změně průběhu.

**Vstupy:** Nepoužité kontextové parametry a aktuální String value.

**Výstup:** Text(value).

**Postup:** Z aktuální String value vytvoří Text; žádná změna State rodičovské stránky, sítě nebo souborů.

**Vedlejší účinky:** Přestavba jediného textu.

**Chyby a meze:** Neověřuje, zda se přenos dokončil nebo soubor je správný.

**Volající a návaznosti:** `ValueListenableBuilder<String>` v průběhovém dialogu.

**Čas a souběh:** Notifier může oznamovat nové texty po krocích; rodičovský State se tím nemění.

## SYMBOL-6dded8a4e14a57e5

`_VolbaVarovani`

```dart
enum _VolbaVarovani { pokracovat, exportZip, exportNeodeslane }
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 538–538; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Výsledek prvního kroku smazání účtu (varovného dialogu `_DeleteWarningDialog`).

**Vstupy:** Tři hodnoty: `pokracovat`, `exportZip`, `exportNeodeslane`.

**Výstup:** Hodnota z `Navigator.pop` varovného dialogu; `null` (Zrušit nebo zavření mimo dialog) znamená zpět.

**Postup:** `_deleteAccount` opakuje dialog v cyklu: `exportZip` spustí `_export('zip')` a dialog ukáže znovu; `exportNeodeslane` spustí `ulozitNeodeslanePredSmazanimUctu` a dialog ukáže znovu; `pokracovat` pustí krok 2 (opsání slova a heslo); `null` skončí bez mazání.

**Vedlejší účinky:** Žádné; výčet sám nic nespouští.

**Chyby a meze:** Volba exportu nezaručí úspěšný export; po návratu se varování zobrazí znovu a mazání ještě neproběhlo.

**Volající a návaznosti:** Tlačítka v `_DeleteWarningDialog.build`; vyhodnocení v `_MyDataPageState._deleteAccount`.

**Čas a souběh:** Platí jen pro jedno zobrazení varování; nic se neukládá.

## SYMBOL-63526e806c048d0c

`_DeleteWarningDialog`

```dart
class _DeleteWarningDialog extends StatelessWidget
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 544–693; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** První brána výmazu vysvětlující nevratné následky.

**Vstupy:** `SouhrnPredSmazanimUctu souhrn` (počty neodeslaných, karantény a fronty Syai, nebo „nevíme“), kontext a l10n.

**Výstup:** StatelessWidget varování před výmazem.

**Postup:** Sděluje dopad na alarmy, historii, reporty a naučené dávkování. Doporučuje předchozí export a připomíná deaktivaci. Samotné uvedení slibů v textu není důkaz fyzického výmazu všech kopií.

**Vedlejší účinky:** Konstrukce nic nemaže ani neodvolává.

**Chyby a meze:** UI slib o všech kopiích není sám důkaz fyzického výmazu nebo výzkumné revokace.

**Současný kód** (HEAD `472c9978d`; je i ve vydaném APK 1.44.0+58): Dialog vždy vyjmenuje, co je jen v telefonu (`_vTelefonu`: počet, nebo „nevíme“). Nabídne export ZIP a při `souhrn.maCoUlozit` i uložení neodeslaných. Vrací `_VolbaVarovani` (`pokracovat`, `exportZip`, `exportNeodeslane`) nebo `null`.

**Volající a návaznosti:** Builder prvního vlastního výmazového dialogu.

**Čas a souběh:** Může následovat až po již provedeném darovacím revoke; zrušení varování jej nevrátí.

## SYMBOL-631215a68b65a9c5

`_DeleteWarningDialog.new`

```dart
const _DeleteWarningDialog({required this.souhrn})
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 545–545; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Vytvoří první potvrzovací dialog.

**Vstupy:** Povinný `souhrn` (`SouhrnPredSmazanimUctu`).

**Výstup:** Konstantně konstruovatelný _DeleteWarningDialog.

**Postup:** Jen uloží souhrn, bez účinků; konkrétní lokalizaci a téma načítá až build.

**Vedlejší účinky:** Jen vznik konfigurační instance.

**Chyby a meze:** Neověřuje heslo ani serverovou dostupnost.

**Volající a návaznosti:** _deleteAccount builder prvního varování.

**Čas a souběh:** Zobrazovací context a jazyk získá až při build.

## SYMBOL-bd1b6d370fe8f841

`_DeleteWarningDialog._vTelefonu`

```dart
List<Widget> _vTelefonu(AppLocalizations l10n, TextStyle? styl)
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 549–580; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Sestaví řádky varování o datech, která jsou jen v telefonu.

**Vstupy:** `l10n` a styl textu; ze `souhrn`: `neodeslane`, `karantena` a `zachranaSyai` (`null` = nevíme).

**Výstup:** `List<Widget>`: odsazené texty s klíči `delete_warning_local_neodeslane`, `delete_warning_local_karantena` a `delete_warning_local_syai`.

**Postup:** Neodeslané mají vždy jeden řádek: `null` → `myDataDeleteWarningUnsentUnknown`, `blokujici > 0` → `myDataDeleteWarningUnsent(n.popisCs())`, jinak `myDataDeleteWarningUnsentNone`. Karanténa: `null` → `myDataDeleteWarningQuarantineUnknown`, kladný počet → `myDataDeleteWarningQuarantine(k)`, nula → bez řádku. Syai stejně: `null` → `myDataDeleteWarningSyaiUnknown`, kladný počet → `myDataDeleteWarningSyai(z)`, nula → bez řádku.

**Vedlejší účinky:** Žádné; jen sestaví widgety.

**Chyby a meze:** Počty sám nezjišťuje ani neověřuje, přebírá je ze souhrnu. Popis neodeslaných skládá `n.popisCs()`.

**Volající a návaznosti:** `_DeleteWarningDialog.build` za odrážkou `myDataDeleteWarningLocalTitle`.

**Čas a souběh:** Při každém build stejného souhrnu dává stejný výsledek.

## SYMBOL-8233b7976716344d

`_DeleteWarningDialog.build`

```dart
Widget build(BuildContext context)
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 583–692; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Sestaví posuvné varování se čtyřmi odrážkami a dvěma akcemi.

**Vstupy:** BuildContext, theme a l10n.

**Výstup:** AlertDialog s varováním, odrážkami a dvěma akcemi.

**Postup:** Používá aktuální ARB, _Bullet a zvýrazněné doporučení. Rozumím, pokračovat vrací `_VolbaVarovani.pokracovat`, Zrušit (autofocus) zavře bez hodnoty. Dialog sám neověřuje heslo a nemaže data.

**Vedlejší účinky:** Render, bez síťové operace.

**Chyby a meze:** Zobrazení nepředstavuje DELETE ani ověření jeho budoucího výsledku.

**Současný kód** (HEAD `472c9978d`; je i ve vydaném APK 1.44.0+58): Za odrážky přidá odrážku telefonu, seznam `_vTelefonu`, tučnou větu o nevratnosti (`delete_warning_irreversible`), nápovědu exportu a tlačítka `delete_warning_export_zip` a (jen při `souhrn.maCoUlozit`) `delete_warning_export_unsent`.

**Volající a návaznosti:** Flutter pro _DeleteWarningDialog.

**Čas a souběh:** Rodič čeká na rozhodnutí, ale předchozí darovací účinky již mohly nastat.

## SYMBOL-6bb8666cfb269ab6

`_DeleteWarningDialog.build.@onPressed:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 681–681; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Předá souhlas s pokračováním k heslu.

**Vstupy:** Context varovného dialogu.

**Výstup:** void; pop s `_VolbaVarovani.pokracovat`.

**Postup:** `Navigator.pop(context, _VolbaVarovani.pokracovat)`; výmaz ještě není odeslán. Rodič navíc kontroluje mounted.

**Vedlejší účinky:** Zavře varování a vrátí rozhodnutí.

**Chyby a meze:** Stále nejde o odeslaný DELETE ani ověřené heslo.

**Volající a návaznosti:** Rozumím, pokračovat v _DeleteWarningDialog.

**Čas a souběh:** Před následujícím krokem rodič ověří mounted.

## SYMBOL-85ce400a6bfbb0b3

`_DeleteWarningDialog.build.@onPressed:2`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 687–687; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Zastaví postup už v prvním varování.

**Vstupy:** Context varovného dialogu.

**Výstup:** void; pop bez hodnoty (`null`).

**Postup:** `Navigator.pop(context)`; další dialog ani síťová operace nevznikne. Zavření bez hodnoty má stejný účinek pro rodiče.

**Vedlejší účinky:** Zavře varování bez zahájení DELETE.

**Chyby a meze:** Případné dřívější odvolání darování tím není zrušeno.

**Volající a návaznosti:** Tlačítko Zrušit s autofocus.

**Čas a souběh:** Rodič při jiné volbě než `pokracovat` (tedy i `null`) skončí.

## SYMBOL-9aee582a6f9731ee

`_Bullet`

```dart
class _Bullet extends StatelessWidget
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 695–719; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Prezentační dvojice nadpisu a vysvětlení následku.

**Vstupy:** String title a String body.

**Výstup:** StatelessWidget jedné následkové odrážky.

**Postup:** Uchovává dva řetězce, neprovádí výpočty ani potvrzení. Použita čtyřikrát v prvním varování.

**Vedlejší účinky:** Jen uchování a render textů.

**Chyby a meze:** Není samostatným potvrzením jednotlivé ztráty.

**Volající a návaznosti:** Čtyři výskyty v _DeleteWarningDialog.build.

**Čas a souběh:** Bez asynchronního stavu a persistence.

## SYMBOL-a9d91347ba0f819e

`_Bullet.new`

```dart
const _Bullet(this.title, this.body)
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 696–696; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Převezme titul a tělo jedné odrážky.

**Vstupy:** Dva povinné poziční řetězce.

**Výstup:** Konstantně konstruovatelný _Bullet.

**Postup:** Dva povinné poziční texty bez úprav, žádné IO nebo stav. Texty mohou být víceřádkové podle lokalizace.

**Vedlejší účinky:** Přiřazení title/body bez úprav.

**Chyby a meze:** Obsah není validován ani jazykově překládán konstruktorem.

**Volající a návaznosti:** Odrážky prvního varování.

**Čas a souběh:** Víceřádkové znění řeší pozdější layout.

## SYMBOL-09ef2dc50572d138

`_Bullet.build`

```dart
Widget build(BuildContext context)
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 701–718; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Vykreslí zvýrazněný nadpis s odrážkou a odsazené tělo.

**Vstupy:** BuildContext, theme, title a body.

**Výstup:** Padding s Column dvou textů.

**Postup:** Používá téma, fontWeight.w600, spodní odstup 8 a odsazení 12. Obsah nemění, nevkládá ovládací prvek.

**Vedlejší účinky:** Jen prezentace předaných hodnot.

**Chyby a meze:** Nedokládá vyhodnocení serverové schopnosti data odstranit.

**Volající a návaznosti:** Flutter pro _Bullet.

**Čas a souběh:** Synchronní render při změně konfigurace.

## SYMBOL-74973c4a657989a1

`_DeleteConfirmDialog`

```dart
class _DeleteConfirmDialog extends StatefulWidget
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 725–730; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Poslední uživatelská brána: opis kontrolního slova a heslo.

**Vstupy:** Bez vlastních konstruktorových parametrů; formulářová data spravuje _DeleteConfirmDialogState.

**Výstup:** StatefulWidget posledního potvrzení.

**Postup:** Konstantní slovo SMAZAT se nepřekládá; v ARB je placeholder. Úspěch vrací heslo rodiči, nikoli výsledek serverového mazání.

**Vedlejší účinky:** Konstrukce neprovádí autorizaci.

**Chyby a meze:** Slovo a heslo tvoří místní bránu, server má vlastní step-up.

**Volající a návaznosti:** Druhý výmazový builder _deleteAccount.

**Čas a souběh:** Vrácené heslo je jednorázový vstup dalšího požadavku.

## SYMBOL-6b2609c13d6a68bc

`_DeleteConfirmDialog.new`

```dart
const _DeleteConfirmDialog()
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 726–726; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Vytvoří konfiguraci závěrečného dialogu.

**Vstupy:** Bez parametrů; konstruktor nepřijímá key a controllery vytváří až jeho State.

**Výstup:** Konstantně konstruovatelný dialog.

**Postup:** Bez parametrů a účinků. Kontrolery existují pouze v jeho State.

**Vedlejší účinky:** Kontrolery nevytváří tělo konstruktoru.

**Chyby a meze:** Žádné čtení uloženého přihlašovacího hesla.

**Volající a návaznosti:** Builder _DeleteConfirmDialog.

**Čas a souběh:** State a jeho controllery mají vlastní životnost.

## SYMBOL-12a90189a6f81691

`_DeleteConfirmDialog.createState`

```dart
State<_DeleteConfirmDialog> createState()
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 729–729; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Vytvoří dva textové kontrolery pro jednu instanci dialogu.

**Vstupy:** Konkrétní instance StatefulWidget.

**Výstup:** `State<_DeleteConfirmDialog>` jako nový _DeleteConfirmDialogState.

**Postup:** Vrací _DeleteConfirmDialogState, počáteční heslo je skryté. Nepřebírá uložené přihlašovací heslo.

**Vedlejší účinky:** Vytvoření State s jeho field inicializací.

**Chyby a meze:** Nezískává žádné heslo z trezoru.

**Volající a návaznosti:** Flutter při připojení dialogu.

**Čas a souběh:** Nové controllery začínají prázdné a _obscure=true.

## SYMBOL-d6c16aad42917b40

`_DeleteConfirmDialogState`

```dart
class _DeleteConfirmDialogState extends State<_DeleteConfirmDialog>
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 732–821; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Udržuje rozepsané potvrzení a viditelnost hesla.

**Vstupy:** Dva místní TextEditingController a bool viditelnosti.

**Výstup:** State formulářového potvrzení.

**Postup:** Dva TextEditingController a _obscure=true. Hodnoty nesdílí s úložištěm; jejich změny přepočítají možnost odeslání. Dispose uvolní kontrolery.

**Vedlejší účinky:** Místní listenery, změny viditelnosti a navigační vrácení textu.

**Chyby a meze:** Neukládá heslo do persistentního úložiště; dispose není fyzická zeroizace všech kopií.

**Volající a návaznosti:** _DeleteConfirmDialog.createState a Flutter.

**Čas a souběh:** Heslo může po pop existovat jako vrácený String i po dispose controlleru.

## SYMBOL-f0169905cf5a3849

`_DeleteConfirmDialogState.initState`

```dart
void initState()
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 738–742; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Zapojí překreslení po každé změně slova nebo hesla.

**Vstupy:** Oba inicializované controllery.

**Výstup:** void; oba listenery jsou zapojené.

**Postup:** Po super.initState přidá _refresh jako listener oběma kontrolerům. Neprovádí ověření hesla na síti.

**Vedlejší účinky:** Registrace _refresh na změny textu.

**Chyby a meze:** Žádný síťový password check.

**Volající a návaznosti:** Flutter initState dialogu.

**Čas a souběh:** Navazuje na super.initState, jednou pro State.

## SYMBOL-fb24ed93ef24fd82

`_DeleteConfirmDialogState._refresh`

```dart
void _refresh()
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 744–744; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Vyžádá nové posouzení aktivního tlačítka.

**Vstupy:** Aktuální texty už uložené v controllerech.

**Výstup:** void; požádá o rebuild.

**Postup:** Prázdná setState closure pouze spustí build; hodnoty již drží kontroler. Nemá vlastní mounted podmínku, životní cyklus listeneru končí dispose.

**Vedlejší účinky:** setState s prázdnou closure.

**Chyby a meze:** Nemá zvláštní mounted test; lifecycle listenerů končí dispose.

**Volající a návaznosti:** Listenery _wordCtrl a _passwordCtrl.

**Čas a souběh:** Synchronní callback po editaci textu.

## SYMBOL-52cf4b40e35b2c12

`_DeleteConfirmDialogState._refresh.@setState:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 744–744; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Signalizuje změnu zadaného textu bez další mutace.

**Vstupy:** Žádné argumenty ani mutované hodnoty.

**Výstup:** void; prázdné tělo.

**Postup:** Callback má prázdné tělo; účinkem je invalidace UI. Neodesílá nic a neupravuje kontrolní slovo.

**Vedlejší účinky:** Samotný setState obal vyžádá přestavbu.

**Chyby a meze:** Nedoplňovat neexistující zápis do controllerů nebo serveru.

**Volající a návaznosti:** _refresh prostřednictvím setState.

**Čas a souběh:** Tělo nečeká a je skutečně prázdné.

## SYMBOL-8d401cea01b94a58

`_DeleteConfirmDialogState.dispose`

```dart
void dispose()
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 747–751; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Uvolní oba textové kontrolery při zániku dialogu.

**Vstupy:** Dva controllery vlastněné State.

**Výstup:** void po uvolnění objektů a super.dispose.

**Postup:** Zavolá jejich dispose a poté super.dispose. Netvrdí fyzické přepsání všech paměťových kopií hesla; pouze ukončení objektů UI.

**Vedlejší účinky:** Dispose obou controllerů ukončí jejich běžné použití.

**Chyby a meze:** Nejde o potvrzení bezpečného přepsání String hesla v paměti.

**Volající a návaznosti:** Flutter při odstranění dialogu.

**Čas a souběh:** Po vrácení hesla může rodič dál provádět HTTP.

## SYMBOL-72317c8087dabcc2

`_DeleteConfirmDialogState._canSubmit`

```dart
bool get _canSubmit
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 753–755; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Vyhodnotí lokální podmínku aktivace destruktivního tlačítka.

**Vstupy:** Trimovaný upper-case text slova a nezměněný text hesla.

**Výstup:** bool místní dostupnosti submit.

**Postup:** Slovo trimuje a převádí na velká písmena, porovná s SMAZAT; heslo stačí neprázdné bez trimu. Přijme malé písmo s okolními mezerami a také heslo tvořené mezerou; skutečnou správnost hesla ověřuje server. Čistý bool getter.

**Vedlejší účinky:** Čisté čtení a porovnání hodnot.

**Chyby a meze:** Samotné mezery v hesle jsou neprázdné a touto branou projdou; skutečnou správnost řeší server.

**Volající a návaznosti:** build dialogu a podmínka jeho callbacku.

**Čas a souběh:** Po změně controlleru se přepočte rebuildem přes _refresh.

## SYMBOL-9a5efb1fe08e8c6c

`_DeleteConfirmDialogState.build`

```dart
Widget build(BuildContext context)
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 758–820; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Sestaví pole kontrolního slova, skryté heslo a závěrečné akce.

**Vstupy:** BuildContext, controllery, _obscure a _canSubmit.

**Výstup:** AlertDialog dvou polí a dvou akcí.

**Postup:** Slovo má limit 20 znaků, vypnuté návrhy/autocorrect a klávesnici s velkými písmeny. Heslo lze odkrýt; jeho pole zde nevynucuje sílu. Submit callback existuje jen při _canSubmit, Zrušit má autofocus. Dialog neleží na serverové autorizační hranici.

**Vedlejší účinky:** Render, listenery a navigace až při callbacku.

**Chyby a meze:** Sílu ani správnost hesla lokálně neověřuje.

**Volající a návaznosti:** Flutter pro _DeleteConfirmDialogState.

**Čas a souběh:** Vnější showDialog zakazuje klik mimo, explicitní zrušení a systémová navigace mají vlastní chování.

## SYMBOL-21ebb6853d72baac

`_DeleteConfirmDialogState.build.@onPressed:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 798–798; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Přepne viditelnost zadaného hesla.

**Vstupy:** Aktuální _obscure.

**Výstup:** void; deleguje negaci ve vnořeném setState.

**Postup:** setState neguje _obscure, bez změny samotného hesla nebo stavu potvrzení. Netýká se přihlašovacího formuláře.

**Vedlejší účinky:** Změní zobrazení hesla a ikony.

**Chyby a meze:** Nemění samotné heslo ani kontrolní slovo.

**Volající a návaznosti:** Suffix IconButton heslového pole.

**Čas a souběh:** Synchronní událost bez síťového účinku.

## SYMBOL-9ca2d8c2d17c880a

`_DeleteConfirmDialogState.build.@onPressed:1.@setState:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 798–798; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Uloží opačný příznak obscure.

**Vstupy:** Dosavadní bool _obscure.

**Výstup:** void; _obscure=!_obscure.

**Postup:** Jediná synchronní negace bool ovlivní obscureText a ikonu. Bez IO, autentizace či persistence.

**Vedlejší účinky:** Jediná synchronní změna State.

**Chyby a meze:** Neukládá heslo a nepovoluje automaticky submit.

**Volající a návaznosti:** Vnořený setState viditelnostního callbacku.

**Čas a souběh:** Projeví se následujícím rebuildem.

## SYMBOL-9ed111e295a83f21

`_DeleteConfirmDialogState.build.@callback:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 809–809; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Předá zadané heslo rodiči po povoleném potvrzení.

**Vstupy:** Context a přesný _passwordCtrl.text při aktivním submit.

**Výstup:** void; pop s nezměněným heslovým String.

**Postup:** Navigator.pop(context,_passwordCtrl.text). Vrací přesný text, bez trimu; původní dialog se uzavře před serverovým znovuověřením.

**Vedlejší účinky:** Vrátí text rodiči a zavře dialog.

**Chyby a meze:** Bez trim a bez ověření na serveru; null callback při nesplněné místní bráně.

**Volající a návaznosti:** Destruktivní submit _DeleteConfirmDialog.

**Čas a souběh:** HTTP DELETE začne až v rodiči po návratu a mounted kontrole.

## SYMBOL-53f59704360bbc5b

`_DeleteConfirmDialogState.build.@onPressed:2`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 815–815; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Zruší poslední potvrzení výmazu.

**Vstupy:** Context závěrečného dialogu.

**Výstup:** void; pop bez výsledku, tedy null.

**Postup:** Navigator.pop bez výsledku znamená null a rodič žádný DELETE neodešle. Rozepsané údaje se neukládají.

**Vedlejší účinky:** Zruší dialog.

**Chyby a meze:** Rodič nepošle DELETE, dřívější darovací revoke se tím nevrací.

**Volající a návaznosti:** Zrušit s autofocus v posledním potvrzení.

**Čas a souběh:** Rozepsané texty nejsou persistované, controllery se odstraní s dialogem.

## SYMBOL-7722cbc992702e9d

`_SectionHeader`

```dart
class _SectionHeader extends StatelessWidget
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 823–841; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Prezentační nadpis sekce Export dat nebo Účet.

**Vstupy:** String title.

**Výstup:** StatelessWidget hlavičky sekce.

**Postup:** Uchovává title a nemá vlastní stav. Použit pouze v seznamu MyDataPage.

**Vedlejší účinky:** Pouze místní textové zobrazení.

**Chyby a meze:** Nemá navigační ani účetní oprávnění.

**Volající a návaznosti:** Dvě sekce seznamu MyDataPage.

**Čas a souběh:** Bez vlastního asynchronního lifecycle.

## SYMBOL-fb8e1630289f41f7

`_SectionHeader.new`

```dart
const _SectionHeader(this.title)
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 824–824; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Převezme text sekce.

**Vstupy:** Povinný poziční String title.

**Výstup:** Konstantně konstruovatelná _SectionHeader.

**Postup:** Povinný poziční String; žádná validace či vedlejší účinky. Velká písmena se tvoří až v build.

**Vedlejší účinky:** Přiřadí title beze změny.

**Chyby a meze:** Uppercase nevytváří konstruktor.

**Volající a návaznosti:** Exportní a účtová sekce.

**Čas a souběh:** Převod se provede teprve při build.

## SYMBOL-7f53863e235fc553

`_SectionHeader.build`

```dart
Widget build(BuildContext context)
```

Zdroj `mobile/lib/presentation/pages/settings/my_data_page.dart`, deklarace 828–840; SHA-256 `4916e1c3f415de62ceda2e4ae8cd8b522504b1c512cb1ecb0636e3cf1bdcf0aa`.

**Účel:** Zobrazí oddělený nadpis sekce ve stylu tématu.

**Vstupy:** BuildContext, title a theme.

**Výstup:** Padding s formátovaným Text.

**Postup:** Převede title na uppercase; padding 16/16/16/4, labelMedium w700, letterSpacing1.1 a primární barva. Bez navigace a datových účinků.

**Vedlejší účinky:** Pouze uppercase a layout textu.

**Chyby a meze:** Není akční dlaždice ani potvrzení operace.

**Volající a návaznosti:** Flutter pro _SectionHeader.

**Čas a souběh:** Synchronní render bez HTTP, ukládání či časovače.

## Pole a konstanty

### FIELD-4b92451d2c91ebdc

```dart
/// Slovo, které musí uživatel OPSAT, aby šlo smazání odeslat.
/// Opisování je jediná lidsky spolehlivá pojistka proti „proklikl jsem to".
///
/// ⛔ ZÁMĚRNĚ **NENÍ** v `l10n` (23. 9. 2026, při převodu obrazovky na
/// `AppLocalizations`): je to KONTROLNÍ ŘETĚZEC, ne text. Porovnává se s ním
/// vstup uživatele (`_canSubmit`) a testy ho používají jako konstantu.
/// Přeložit ho by znamenalo, že se pojistka chová jinak podle jazyka
/// telefonu — ⛔ u nevratné operace nepřijatelné. Do textů se dosazuje jako
/// placeholder, takže je pořád vidět, co se má opsat.
const kDeleteConfirmWord = 'SMAZAT';
```

**Účel:** Kontrolní slovo brány výmazu.

**Vstupy:** Top-level const String odvozený z literálu SMAZAT; nejde o vstup konstruktoru.

**Výstup:** Hodnota pole kDeleteConfirmWord typu String.

**Postup:** Zůstává SMAZAT ve všech jazycích, porovnání trim+uppercase má vlastní getter.

**Vedlejší účinky:** Inicializace nebo změna: Top-level const initializer.

**Chyby a meze:** Není heslo ani překládaný text.

**Volající a návaznosti:** Čtení: _canSubmit a lokalizované popisky.

**Čas a souběh:** Neměnná konstanta, samotná nezakládá serverový step-up.

### FIELD-bb2d43d7740de87b

```dart
bool _exporting = false;
```

**Účel:** Místní busy pouze exportu.

**Vstupy:** Explicitní bool s initializerem false; zapisuje exportní State.

**Výstup:** Hodnota pole _MyDataPageState._exporting typu bool.

**Postup:** Před exportem true, finally při mounted false.

**Vedlejší účinky:** Inicializace nebo změna: _export setState callbacky.

**Chyby a meze:** Nezamyká _deleteAccount ani _deactivate.

**Volající a návaznosti:** Čtení: _export guard a obě exportní dlaždice.

**Čas a souběh:** Příznak State, ne generační účetní lock.

### FIELD-e5d94473442a04ab

```dart
final ValueNotifier<String>? progress;
```

**Účel:** Volitelný notifier exportního textu.

**Vstupy:** Nullable `ValueNotifier<String>` předaný required parametrem progress nebo null nastavený plain konstruktorem; required připouští null.

**Výstup:** Hodnota pole _ExportProgressDialog.progress typu `ValueNotifier<String>`?.

**Postup:** Živý text má přednost před textovým fallbackem.

**Vedlejší účinky:** Inicializace nebo změna: Konstruktor progress varianty; plain dává null.

**Chyby a meze:** Dialog notifier sám nedisposuje.

**Volající a návaznosti:** Čtení: ValueListenableBuilder v dialogu.

**Čas a souběh:** Vlastnictví má volající _export; UI a přenos mají odlišný lifecycle.

### FIELD-e3d72fad4da4cf1e

```dart
final String? text;
```

**Účel:** Volitelný pevný text průběhu.

**Vstupy:** Nullable String předaný required parametrem plain varianty nebo null nastavený progress konstruktorem; required připouští null.

**Výstup:** Hodnota pole _ExportProgressDialog.text typu String?.

**Postup:** Plain varianta jej uloží; při null se ukáže výpustka.

**Vedlejší účinky:** Inicializace nebo změna: Konstruktor plain; progress varianta dává null.

**Chyby a meze:** Není průběžný čítač smazaných řádků.

**Volající a návaznosti:** Čtení: _ExportProgressDialog.build.

**Čas a souběh:** Finální reference konfigurace dialogu.

### FIELD-a2b8ec66187d6e18

```dart
final String title;
```

**Účel:** Nadpis jedné varovné odrážky.

**Vstupy:** Povinný poziční String title z konstruktoru _Bullet; bez výchozí null hodnoty.

**Výstup:** Hodnota pole _Bullet.title typu String.

**Postup:** Zobrazí se tučně s odrážkou.

**Vedlejší účinky:** Inicializace nebo změna: Konstruktor _Bullet.

**Chyby a meze:** Není samostatný potvrzovací checkbox.

**Volající a návaznosti:** Čtení: _Bullet.build.

**Čas a souběh:** Neměnná konfigurace konkrétního widgetu.

### FIELD-2a6431786399c30d

```dart
final String body;
```

**Účel:** Tělo jedné varovné odrážky.

**Vstupy:** Povinný poziční String body z konstruktoru _Bullet; bez výchozí null hodnoty.

**Výstup:** Hodnota pole _Bullet.body typu String.

**Postup:** Zobrazí se jako odsazené vysvětlení.

**Vedlejší účinky:** Inicializace nebo změna: Konstruktor _Bullet.

**Chyby a meze:** Textový slib se nesmí považovat za důkaz skutečného výmazu všech kopií.

**Volající a návaznosti:** Čtení: _Bullet.build.

**Čas a souběh:** Finální reference, bez I/O.

### FIELD-ec35fafe1069496f

```dart
final _wordCtrl = TextEditingController();
```

**Účel:** Controller opsaného slova.

**Vstupy:** Nový TextEditingController z přímého initializeru; výchozí text controlleru je prázdný.

**Výstup:** Hodnota pole _DeleteConfirmDialogState._wordCtrl typu TextEditingController.

**Postup:** Začíná prázdný, změny volají _refresh, dispose jej uvolní.

**Vedlejší účinky:** Inicializace nebo změna: Field initializer a uživatelská editace.

**Chyby a meze:** Délka pole je 20; samotný controller neověřuje server.

**Volající a návaznosti:** Čtení: _canSubmit a pole slova.

**Čas a souběh:** Žije v jednom State závěrečného dialogu.

### FIELD-9747d56a8cdd87a8

```dart
final _passwordCtrl = TextEditingController();
```

**Účel:** Controller zadávaného hesla.

**Vstupy:** Nový TextEditingController z přímého initializeru; heslo se neobnovuje z úložiště.

**Výstup:** Hodnota pole _DeleteConfirmDialogState._passwordCtrl typu TextEditingController.

**Postup:** Začíná prázdný, vrací se přesný text bez trim.

**Vedlejší účinky:** Inicializace nebo změna: Field initializer a editace uživatele.

**Chyby a meze:** Heslo se zde nepersistuje; dispose není nulování všech String kopií.

**Volající a návaznosti:** Čtení: _canSubmit a submit callback.

**Čas a souběh:** Po zavření může vrácený String dál existovat v rodičovském Future.

### FIELD-e2e3b33b1922cb60

```dart
bool _obscure = true;
```

**Účel:** Viditelnost rozepsaného hesla.

**Vstupy:** Explicitní bool s initializerem true pro skryté heslo.

**Výstup:** Hodnota pole _DeleteConfirmDialogState._obscure typu bool.

**Postup:** Start true, ikonový callback neguje hodnotu.

**Vedlejší účinky:** Inicializace nebo změna: Field initializer a setState viditelnosti.

**Chyby a meze:** Nemění vlastní text nebo správnost hesla.

**Volající a návaznosti:** Čtení: obscureText a příslušná ikona.

**Čas a souběh:** Lokální krátkodobý stav dialogu.

### FIELD-c41e050ebe6cca95

```dart
final String title;
```

**Účel:** Text sekčního nadpisu.

**Vstupy:** Povinný poziční String title z konstruktoru _SectionHeader; bez implicitního null.

**Výstup:** Hodnota pole _SectionHeader.title typu String.

**Postup:** Build převádí na velká písmena.

**Vedlejší účinky:** Inicializace nebo změna: Poziční konstruktor _SectionHeader.

**Chyby a meze:** Není navigační ani destruktivní akce.

**Volající a návaznosti:** Čtení: _SectionHeader.build.

**Čas a souběh:** Finální vstup widgetu.



[Současné návaznosti výmazu účtu](smazani-uctu-dolozeny-stav.md) doplňují předkrok exportu karantény a Syai, hranice lokálního purge a serverového dočištění.
