# Ruční jídlo, kontrola AI a předání kartě

[Reference](../README.md) · [Technická kapitola](../../technika/rychle-jidlo-obrazovky.md) · [Ruční návod](../../uzivatel/jidlo-bez-katalogu.md) · [Kontrola AI](../../uzivatel/kontrola-odhadu-ai.md)

Úplný význam tří modulů U8 v současném zdroji.77 izolovaných kontrol původních řídicích metod, ručních callbacků a celého předání kartě; zbývající buildy pouze staticky. Bez skutečného Flutter/SQL/účtu/AI či dávkového výpočtu.

**Vzhled podle stavu aplikace:** Ve vydaném APK 1.44.0+58 (nainstalováno 6. 11. 2026) už existuje volba Tmavý / Světlý / Podle systému, ale jantarový rámeček kontroly odhadu AI používá barvy zadané přímo v kódu, stejné v obou režimech. V repozitáři, v přeskočeném APK 1.45.0+59 a ve vydaných APK od 1.46.0+60, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, bere rámeček barvy z tématu (commity `01fca8606`). Token `SemanticColors.odhadAiUpozorneni` má stejnou hodnotu jako dřív (`Colors.amber`), v obou režimech. Výpočet dávky, vstupy, zaokrouhlení, jednotky, výchozí hodnoty ani texty hodnot se tím nemění; jde jen o vzhled. Repozitář hlídá test [`mobile/test/core/theme/p5c_nula_barev_natvrdo_2026_11_10_test.dart`](../testy/mobil-barvy-z-tematu-rucni-glykemie-metadata-darovani-skener-texty-a-id-aplikace.md#symbol-cea14343a4a14d47) (v `lib/` mimo téma žádné barvy natvrdo kromě zdůvodněných výjimek); tato dokumentace ho nespouštěla a vzhled na telefonu neověřovala.

## Modul `mobile/lib/presentation/pages/rychle_jidlo/jidlo_bez_katalogu_page.dart`

<a id="symbol-5702c8759d6cc588"></a>
### `zapisRychlehoJidlaVychozi`

**ID:** `SYMBOL-5702c8759d6cc588` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_bez_katalogu_page.dart:32`

```dart
ZapisRychlehoJidla zapisRychlehoJidlaVychozi()
```

Zapojí výchozí writer ručního jídla na místní účet a databázi.

**Vstupy, výsledek, účinky a meze:** Vezme AppDatabase a aktuální userId z AccountScope přes GetIt; předá callback sync, bez katalogového API. Zachytí ID při vytvoření writeru. Lookup může vyhodit; samotná factory neukládá.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-058e867b4a225b80"></a>
### `zapisRychlehoJidlaVychozi.@spustitSync:1`

**ID:** `SYMBOL-058e867b4a225b80` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_bez_katalogu_page.dart:36`

```dart
()
```

Po zápisu předá spuštění synchronizace registrované službě.

**Vstupy, výsledek, účinky a meze:** Bezparametrový neasync uzávěr vrací getIt\<SyncService>().sync(). Chyba před vrácením Future je synchronní a může uniknout writeru po commitu; async selhání vrácené Future writer zachytává.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-2397aea38580bb00"></a>
### `JidloBezKataloguPage`

**ID:** `SYMBOL-2397aea38580bb00` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_bez_katalogu_page.dart:39`

```dart
class JidloBezKataloguPage
```

Nabízí jednorázové jídlo z ručně známých celkových sacharidů.

**Vstupy, výsledek, účinky a meze:** StatefulWidget s optional cas/writer/spojením/hodinami/kartou. Nezávisí na přihlášení ChatGPT. Stav validuje vstup, zapisuje jídlo a následně nabízí existující kartu dávky.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-ae470825b9f2d522"></a>
### `JidloBezKataloguPage.new`

**ID:** `SYMBOL-ae470825b9f2d522` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_bez_katalogu_page.dart:40`

```dart
const JidloBezKataloguPage({
    super.key,
    this.cas,
    this.zapis,
    this.jeOnline,
    this.hodiny,
    this.otevritKartu,
  })
```

Převezme volitelný čas a závislosti ručního formuláře.

**Vstupy, výsledek, účinky a meze:** Const constructor; null cas znamená čas initState, null závislosti produkční defaulty. Samotné vytvoření nezapisuje a neověřuje hodnoty.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-e90855d4cc4c28e9"></a>
### `JidloBezKataloguPage.createState`

**ID:** `SYMBOL-e90855d4cc4c28e9` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_bez_katalogu_page.dart:59`

```dart
State<JidloBezKataloguPage> createState()
```

Vytvoří nový stav ručního formuláře.

**Vstupy, výsledek, účinky a meze:** Bez sdílení controllerů s předchozí instancí; inicializace času až initState.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-c875f0d70ebbd342"></a>
### `_JidloBezKataloguPageState`

**ID:** `SYMBOL-c875f0d70ebbd342` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_bez_katalogu_page.dart:63`

```dart
class _JidloBezKataloguPageState
```

Spravuje textová pole, čas, jednotku, chyby a průběh ukládání.

**Vstupy, výsledek, účinky a meze:** Čtyři controllery, jednotka porce, katalog false, ukládání false. Není vlastní generační kontrola účtu ani rušení zápisu. Popis vizuálního stromu je statický; vybrané řídicí metody byly vykonány.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-aa8bcf1f4769a064"></a>
### `_JidloBezKataloguPageState._ted`

**ID:** `SYMBOL-aa8bcf1f4769a064` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_bez_katalogu_page.dart:77`

```dart
DateTime _ted()
```

Vrátí čas z vložených hodin nebo DateTime.now.

**Vstupy, výsledek, účinky a meze:** Volá se pro počáteční čas a později pro posouzení stáří jídla; nemusí jít o tutéž hodnotu. Bez persistence.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-50c00aa55b843027"></a>
### `_JidloBezKataloguPageState.initState`

**ID:** `SYMBOL-50c00aa55b843027` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_bez_katalogu_page.dart:79`

```dart
void initState()
```

Zachytí předaný nebo současný čas jídla.

**Vstupy, výsledek, účinky a meze:** Super.initState, potom _cas=widget.cas??_ted(). Další změna widget.cas nemá vlastní didUpdateWidget obsluhu.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-3586d13292b12b42"></a>
### `_JidloBezKataloguPageState.dispose`

**ID:** `SYMBOL-3586d13292b12b42` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_bez_katalogu_page.dart:85`

```dart
void dispose()
```

Uvolní všechny čtyři textové controllery.

**Vstupy, výsledek, účinky a meze:** Název/sacharidy/porce/poznámka a super.dispose. Běžící Future zápisu se neruší; mounted brány jen zabraňují navazující prezentaci.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-6ce33cfc1f88c3e4"></a>
### `_JidloBezKataloguPageState._ulozit`

**ID:** `SYMBOL-6ce33cfc1f88c3e4` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_bez_katalogu_page.dart:94`

```dart
Future<void> _ulozit()
```

Zkontroluje ruční vstup, zapíše jídlo a následně posoudí nabídku dávky.

**Vstupy, výsledek, účinky a meze:** Busy →return. Název defaultJídlo HH:MM nebo katalogový validátor; sacharidy parser a0<g≤500 bez round; prázdná porce 1, jinak 0.01..2000. Chyby aktualizuje společně a při neplatnosti nevstoupí do writeru. ZapsatRucne v try; chyba při mounted odblokuje a ukáže text. Úspěch ukáže katalogovou zprávu, await nabídku a unawaited maybePop(true), busy zůstávátrue. Čas/jednotku pro kartu čte znovu po await; mohou se lišit od eventu. Pozdější chyba karty leží mimo catch. Hlášku neplatného čísla bere od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z getteru `neplatneCisloHlaska`, tedy z ARB `invalidPositiveNumber` v jazyce aplikace (česky beze změny „Zadejte kladné číslo, např. 0,5“); APK 1.46.2+62 (nainstalované 17. 11. 2026) vrací pevnou českou konstantu `kNeplatneCisloHlaska`.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-edfac36a0c53b10f"></a>
### `_JidloBezKataloguPageState._ulozit.@setState:1`

**ID:** `SYMBOL-edfac36a0c53b10f` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_bez_katalogu_page.dart:133`

```dart
()
```

Promítne současně chyby názvu, sacharidů a porce.

**Vstupy, výsledek, účinky a meze:** Při novém pokusu také odstraní staré chyby, které nyní nemají důvod. Bez zápisu do DB.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-e3f6efbf8e1de6fc"></a>
### `_JidloBezKataloguPageState._ulozit.@setState:2`

**ID:** `SYMBOL-e3f6efbf8e1de6fc` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_bez_katalogu_page.dart:146`

```dart
()
```

Zablokuje další ukládání před zahájením writeru.

**Vstupy, výsledek, účinky a meze:** Nastaví _ukladam=true. Nezablokuje automaticky všechny prvky buildu; ruční čas/jednotka/texty tento příznak nepoužívají.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-aa43a7a0b860f1e7"></a>
### `_JidloBezKataloguPageState._ulozit.@setState:3`

**ID:** `SYMBOL-aa43a7a0b860f1e7` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_bez_katalogu_page.dart:162`

```dart
()
```

Uvolní opakování při zachycené chybě writeru.

**Vstupy, výsledek, účinky a meze:** _ukladam=false jen při mounted. Neodstraňuje případné již uložené eventy, frontu či katalog.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-09f69ef84a8f7094"></a>
### `_JidloBezKataloguPageState._ulozit.@callback:1`

**ID:** `SYMBOL-09f69ef84a8f7094` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_bez_katalogu_page.dart:187`

```dart
()
```

Zjistí výchozí stav spojení pro nabídku karty.

**Vstupy, výsledek, účinky a meze:** GetIt ConnectivityService.isOnline po úspěšném writeru. Chyba lookup/getteru není uvnitř jeho catch. Není důkaz dostupnosti konkrétního serveru.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-65c456b8c80c515d"></a>
### `_JidloBezKataloguPageState.build`

**ID:** `SYMBOL-65c456b8c80c515d` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_bez_katalogu_page.dart:196`

```dart
Widget build(BuildContext context)
```

Sestaví celý ruční formulář a jeho akce.

**Vstupy, výsledek, účinky a meze:** Název, celkové g, porce/jednotka, čas, poznámka, checkbox katalogu a uložit. Katalog/tlačítko podléhají busy; ostatní pole a čas se zde nevypínají. Labely čte z ARB, texty chyb ze stavu. Bez přímého zápisu; skutečný Flutter render neproveden.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-1db03f957f339b04"></a>
### `_JidloBezKataloguPageState.build.@onChanged:1`

**ID:** `SYMBOL-1db03f957f339b04` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_bez_katalogu_page.dart:261`

```dart
(j)
```

Převezme neprázdnou vybranou jednotku.

**Vstupy, výsledek, účinky a meze:** Null ignoruje, jinak setState změna _jednotka. Samotný callback nekontroluje busy a může změnit jednotku během zápisu.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-1ca0db5cba8cedc8"></a>
### `_JidloBezKataloguPageState.build.@onChanged:1.@setState:1`

**ID:** `SYMBOL-1ca0db5cba8cedc8` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_bez_katalogu_page.dart:262`

```dart
()
```

Uloží jednotku do lokálního stavu formuláře.

**Vstupy, výsledek, účinky a meze:** _jednotka=j, bez změny počtu porcí či sacharidů a bez DB.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-ac1d32314fecf4a7"></a>
### `_JidloBezKataloguPageState.build.@onTap:1`

**ID:** `SYMBOL-ac1d32314fecf4a7` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_bez_katalogu_page.dart:274`

```dart
()
```

Otevře výběr hodiny a minuty pro ruční jídlo.

**Vstupy, výsledek, účinky a meze:** Await vybratCasJidla s aktuálním _cas; nenull výsledek při mounted uloží. Busy nekontroluje před ani po čekání.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-0d5f1fb73e18f855"></a>
### `_JidloBezKataloguPageState.build.@onTap:1.@setState:1`

**ID:** `SYMBOL-0d5f1fb73e18f855` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_bez_katalogu_page.dart:276`

```dart
()
```

Nahradí čas ručního jídla vybranou hodnotou.

**Vstupy, výsledek, účinky a meze:** _cas=novy; předaný eventový snímek tím zpětně nemění, následná karta jej ale může číst.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-51a30870608798d8"></a>
### `_JidloBezKataloguPageState.build.@callback:1`

**ID:** `SYMBOL-51a30870608798d8` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_bez_katalogu_page.dart:307`

```dart
(v)
```

Změní volbu uložení ruční katalogové předlohy.

**Vstupy, výsledek, účinky a meze:** Callback je v buildu dostupný jen mimo busy, nullable checkbox hodnota se převede null→false. Samotná změna nic neukládá.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-8d7e04577ca6deff"></a>
### `_JidloBezKataloguPageState.build.@callback:1.@setState:1`

**ID:** `SYMBOL-8d7e04577ca6deff` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_bez_katalogu_page.dart:307`

```dart
()
```

Zapíše místní stav katalogové volby.

**Vstupy, výsledek, účinky a meze:** _doKatalogu=v??false; další uložení ji předá writeru.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-7336cad4196042f1"></a>
### `_JidloBezKataloguPageState.build.@callback:2`

**ID:** `SYMBOL-7336cad4196042f1` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_bez_katalogu_page.dart:315`

```dart
()
```

Spustí uložení z tlačítka bez čekání UI callbacku.

**Vstupy, výsledek, účinky a meze:** Unawaited(_ulozit()); tlačítko i metoda mají busy ochranu. Neošetří zvlášť výjimku z pozdější fáze po writeru.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

## Modul `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart`

<a id="symbol-8c307aeed78f7db8"></a>
### `zapisJidlaZAiVychozi`

**ID:** `SYMBOL-8c307aeed78f7db8` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:41`

```dart
ZapisRychlehoJidla zapisJidlaZAiVychozi()
```

Vytvoří writer pro potvrzené jídlo AI včetně importního klienta.

**Vstupy, výsledek, účinky a meze:** Z GetIt DB/userId/ApiClient.dio a SyncService callback; MealCatalogApiClient přidá serverovou AI katalogovou cestu. Připojení samo nepředstavuje provedený import.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-080ba9393eadc8a8"></a>
### `zapisJidlaZAiVychozi.@spustitSync:1`

**ID:** `SYMBOL-080ba9393eadc8a8` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:46`

```dart
()
```

Spustí synchronizaci po místním zápisu AI jídla.

**Vstupy, výsledek, účinky a meze:** Neasync getIt\<SyncService>().sync() se stejným rozlišením synchronní chyby před Future jako ruční adapter.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-a9ded02c9e2981cb"></a>
### `textChybySacharidu`

**ID:** `SYMBOL-a9ded02c9e2981cb` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:49`

```dart
String textChybySacharidu(AppLocalizations l10n, ChybaSacharidu ch)
```

Převede každý důvod neplatného součtu na českou lokalizovanou větu.

**Vstupy, výsledek, účinky a meze:** Chybi, mimoRozsah, neznamePolozky a zadnaPolozka; úplný switch bez zápisu. Neobsahuje diagnostiku jednotlivého raw katalogového řádku.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-93cc2d3d002e3481"></a>
### `KontrolaOdhaduAiPage`

**ID:** `SYMBOL-93cc2d3d002e3481` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:58`

```dart
class KontrolaOdhaduAiPage
```

Vyžádá kontrolu AI položek a výslovné potvrzení sacharidů.

**Vstupy, výsledek, účinky a meze:** Required AsistentNavrh/cas, optional záměr fotografie, ruční fallback a testovatelné závislosti. Zápis až po _potvrdit; samotné otevření jídlo nevytváří.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-f0b1662a2f9ffec7"></a>
### `KontrolaOdhaduAiPage.new`

**ID:** `SYMBOL-f0b1662a2f9ffec7` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:59`

```dart
const KontrolaOdhaduAiPage({
    super.key,
    required this.navrh,
    required this.cas,
    this.zamer,
    this.zadatRucne,
    this.zapis,
    this.jeOnline,
    this.hodiny,
    this.otevritKartu,
  })
```

Převezme návrh a čas začátku jídla.

**Vstupy, výsledek, účinky a meze:** Const constructor bez kopírování mutable dokumentu; zamer a závislosti optional. Cas se nepřepočítává na okamžik odpovědi.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-c2161c63617a96de"></a>
### `KontrolaOdhaduAiPage.createState`

**ID:** `SYMBOL-c2161c63617a96de` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:88`

```dart
State<KontrolaOdhaduAiPage> createState()
```

Vytvoří nový stav kontroly odhadu.

**Vstupy, výsledek, účinky a meze:** Nové seznamy položek/controllerů/chyb; parsing následuje až initState.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-65389bd24c0b7fa2"></a>
### `_KontrolaOdhaduAiPageState`

**ID:** `SYMBOL-65389bd24c0b7fa2` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:92`

```dart
class _KontrolaOdhaduAiPageState
```

Udržuje původní řádky, upravené platné položky a chyby porcí.

**Vstupy, výsledek, účinky a meze:** Katalog defaulttrue, busyfalse, čas převzatý. Původní raw neplatnosti zůstávají pro zobrazení; pouze platné mají controllery. Bez vlastní generační brány účtu/rušení writeru.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-f9103defeac4e21c"></a>
### `_KontrolaOdhaduAiPageState.initState`

**ID:** `SYMBOL-f9103defeac4e21c` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:104`

```dart
void initState()
```

Rozebere návrh a připraví editaci porcí platných položek.

**Vstupy, výsledek, účinky a meze:** _cas=widget.cas, rozebratNavrhAi; neplatné přeskočí pouze v editovatelném seznamu. Porce formátuje cisloPorce na 2 desetinná místa, ale objekt zachová plnou původní hodnotu. Chyby editace začínají null.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-d016c08e2ef657b1"></a>
### `_KontrolaOdhaduAiPageState.dispose`

**ID:** `SYMBOL-d016c08e2ef657b1` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:118`

```dart
void dispose()
```

Uvolní controllery všech editovatelných porcí.

**Vstupy, výsledek, účinky a meze:** Iteruje _porce, potom super.dispose. Nezruší již běžící writer/import ani nesmaže jídlo.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-a522f2ddf33f8b8a"></a>
### `_KontrolaOdhaduAiPageState._jeOdhad`

**ID:** `SYMBOL-a522f2ddf33f8b8a` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:126`

```dart
bool get _jeOdhad
```

Určí prezentační označení odhadu.

**Vstupy, výsledek, účinky a meze:** True pro záměr talir nebo libovolnou platnou položku s textovým příznakem odhad. Zahrnutí se nefiltruje. Neověřuje původ či správnost dat.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-3cdb39dfe437a828"></a>
### `_KontrolaOdhaduAiPageState._jeOdhad.@any:1`

**ID:** `SYMBOL-3cdb39dfe437a828` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:127`

```dart
(p)
```

Hledá textový příznak odhadu mezi platnými položkami.

**Vstupy, výsledek, účinky a meze:** Vrací p.jeOdhad i u vyloučené položky. Bez zápisu.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-a42685287bac9666"></a>
### `_KontrolaOdhaduAiPageState._chybaPorce`

**ID:** `SYMBOL-a42685287bac9666` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:129`

```dart
bool get _chybaPorce
```

Blokuje potvrzení při libovolné uložené chybě porce.

**Vstupy, výsledek, účinky a meze:** Any nenull v _chybyPorce, bez filtru zahrnuta. Vyřazená položka s chybným polem tedy může blokovat jinak platný součet.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-1dda25017b22ede6"></a>
### `_KontrolaOdhaduAiPageState._chybaPorce.@any:1`

**ID:** `SYMBOL-1dda25017b22ede6` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:129`

```dart
(c)
```

Rozpozná přítomnost textu chyby v jednom poli.

**Vstupy, výsledek, účinky a meze:** c!=null; ani prázdný string by se nepovažoval za bezchybný.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-3a88c6ab3602b17a"></a>
### `_KontrolaOdhaduAiPageState._zmenitPorci`

**ID:** `SYMBOL-3a88c6ab3602b17a` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:131`

```dart
void _zmenitPorci(int i, String text)
```

Ověří zadané množství jedné platné položky.

**Vstupy, výsledek, účinky a meze:** Index a text; parseLocalizedPositive a0.01..2000. Chybný text nastaví hlášku, poslední validní číselnou porci ponechá. Správný přepíše copyWith a odstraní chybu. Samotná metoda nekontroluje busy, UI pole je přitom vypínané.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-ba8d4d6b5b63ff69"></a>
### `_KontrolaOdhaduAiPageState._zmenitPorci.@setState:1`

**ID:** `SYMBOL-ba8d4d6b5b63ff69` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:136`

```dart
()
```

Uloží chybu nebo novou porci a vyvolá přepočet UI.

**Vstupy, výsledek, účinky a meze:** _chybyPorce[i] null/hláška; pouze při nenull porci nahradí _polozky[i]. Původní nutriční základ se nemění. Hlášku neplatného čísla bere od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z getteru `neplatneCisloHlaska`, tedy z ARB `invalidPositiveNumber` v jazyce aplikace (česky beze změny „Zadejte kladné číslo, např. 0,5“); APK 1.46.2+62 (nainstalované 17. 11. 2026) vrací pevnou českou konstantu `kNeplatneCisloHlaska`.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-df80a82b3309dccd"></a>
### `_KontrolaOdhaduAiPageState._potvrdit`

**ID:** `SYMBOL-df80a82b3309dccd` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:142`

```dart
Future<void> _potvrdit()
```

Zapíše člověkem potvrzený součet jako jedno jídlo a nabídne kartu.

**Vstupy, výsledek, účinky a meze:** Busy nebo chyba libovolné porce →return, potom platný součet. Zahrnuté části dají jednotné jméno/porci/makra a optional katalogového kandidáta. Writer v try; chyba odblokuje a oznámí. Úspěch vysvětlí katalog, předá přesné g/čas/UUID a AI=true do společné nabídky, poté maybePop(true). Zapsané jídlo se nevrací zpět při zrušení karty.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-17e752490bdec0c9"></a>
### `_KontrolaOdhaduAiPageState._potvrdit.@where:1`

**ID:** `SYMBOL-17e752490bdec0c9` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:149`

```dart
(p)
```

Vybere zahrnuté platné části pro celé jídlo.

**Vstupy, výsledek, účinky a meze:** p.zahrnuta; raw neplatné řádky do tohoto seznamu už nevstoupily.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-1ea0fd0f89124748"></a>
### `_KontrolaOdhaduAiPageState._potvrdit.@map:1`

**ID:** `SYMBOL-1ea0fd0f89124748` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:152`

```dart
(p)
```

Vybere názvy zahrnutých částí ke spojení.

**Vstupy, výsledek, účinky a meze:** p.nazev, jejich normalizaci/délku řeší nazevSlozenehoJidla.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-adb5b6855d41c39d"></a>
### `_KontrolaOdhaduAiPageState._potvrdit.soucetZnamych`

**ID:** `SYMBOL-adb5b6855d41c39d` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:155`

```dart
double? soucetZnamych(double? Function(PolozkaOdhadu) f)
```

Sečte jedno makro zahrnutých částí bez doplňování neznámých nulou.

**Vstupy, výsledek, účinky a meze:** Callback vybere double?; první null vracínull, jinak součet zaokrouhlí 0.1. Používá již přepočtené a zaokrouhlené gettery položek.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-54586ac37b6a905e"></a>
### `_KontrolaOdhaduAiPageState._potvrdit.@setState:1`

**ID:** `SYMBOL-54586ac37b6a905e` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:168`

```dart
()
```

Zablokuje další potvrzení před zápisem AI jídla.

**Vstupy, výsledek, účinky a meze:** _ukladam=true, v buildu vypne editaci/volby/potvrzení. Nejde o transakci ani zámek účtu.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-058c4bfd022a4151"></a>
### `_KontrolaOdhaduAiPageState._potvrdit.@soucetZnamych:1`

**ID:** `SYMBOL-058c4bfd022a4151` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:178`

```dart
(p)
```

Vybere kcal zahrnuté položky pro společné makro jídla.

**Vstupy, výsledek, účinky a meze:** Getter p.kcal je již přepočtený na snědenou porci. Nullable hodnota přejde do soucetZnamych, kde neznámá zůstává neznámou; callback nic neukládá.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-1aec0e10a14d0d4b"></a>
### `_KontrolaOdhaduAiPageState._potvrdit.@soucetZnamych:2`

**ID:** `SYMBOL-1aec0e10a14d0d4b` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:179`

```dart
(p)
```

Vybere bilkoviny zahrnuté položky pro společné makro jídla.

**Vstupy, výsledek, účinky a meze:** Getter p.bilkoviny je již přepočtený na snědenou porci. Nullable hodnota přejde do soucetZnamych, kde neznámá zůstává neznámou; callback nic neukládá.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-18cb234c41c9780d"></a>
### `_KontrolaOdhaduAiPageState._potvrdit.@soucetZnamych:3`

**ID:** `SYMBOL-18cb234c41c9780d` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:180`

```dart
(p)
```

Vybere tuky zahrnuté položky pro společné makro jídla.

**Vstupy, výsledek, účinky a meze:** Getter p.tuky je již přepočtený na snědenou porci. Nullable hodnota přejde do soucetZnamych, kde neznámá zůstává neznámou; callback nic neukládá.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-355339587740212b"></a>
### `_KontrolaOdhaduAiPageState._potvrdit.@soucetZnamych:4`

**ID:** `SYMBOL-355339587740212b` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:181`

```dart
(p)
```

Vybere vlaknina zahrnuté položky pro společné makro jídla.

**Vstupy, výsledek, účinky a meze:** Getter p.vlaknina je již přepočtený na snědenou porci. Nullable hodnota přejde do soucetZnamych, kde neznámá zůstává neznámou; callback nic neukládá.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-ff6214cc264254b7"></a>
### `_KontrolaOdhaduAiPageState._potvrdit.@soucetZnamych:5`

**ID:** `SYMBOL-ff6214cc264254b7` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:182`

```dart
(p)
```

Vybere gramyPorce zahrnuté položky pro společné makro jídla.

**Vstupy, výsledek, účinky a meze:** Getter p.gramyPorce je již přepočtený na snědenou porci. Nullable hodnota přejde do soucetZnamych, kde neznámá zůstává neznámou; callback nic neukládá.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-a554ee44d11e3d9b"></a>
### `_KontrolaOdhaduAiPageState._potvrdit.@setState:2`

**ID:** `SYMBOL-a554ee44d11e3d9b` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:188`

```dart
()
```

Umožní opakování po zachycené chybě writeru.

**Vstupy, výsledek, účinky a meze:** _ukladam=false při mounted; neprovádí kontrolu, zda některý předchozí zápis již uspěl.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-2ca8ab81335e5fe6"></a>
### `_KontrolaOdhaduAiPageState._potvrdit.@callback:1`

**ID:** `SYMBOL-2ca8ab81335e5fe6` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:215`

```dart
()
```

Načte výchozí online stav pro nabídnutí karty.

**Vstupy, výsledek, účinky a meze:** ConnectivityService.isOnline po writeru; chyby lookup/getteru nejsou uvnitř catch zápisu.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-4842000ba2dbc8aa"></a>
### `_KontrolaOdhaduAiPageState.build`

**ID:** `SYMBOL-4842000ba2dbc8aa` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:223`

```dart
Widget build(BuildContext context)
```

Sestaví kontrolu řádků, součet, čas a potvrzovací akce.

**Vstupy, výsledek, účinky a meze:** Velký součet s případným odhad, chyby a checkbox katalogu. Potvrdit lze jen mimo busy/chyby porcí a s platným g. Čas, katalog, potvrzení a ruční alternativa se při busy vypnou; vizuální render neproveden.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-fb33ab6366b015ee"></a>
### `_KontrolaOdhaduAiPageState.build.@callback:1`

**ID:** `SYMBOL-fb33ab6366b015ee` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:295`

```dart
()
```

Otevře volbu času potvrzovaného jídla.

**Vstupy, výsledek, účinky a meze:** Callback se při busy nevytvoří; po await kontroluje jen nenull/mounted, nikoli znovu busy. Předaný den zachovává helper.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-df65d17aadf1242c"></a>
### `_KontrolaOdhaduAiPageState.build.@callback:1.@setState:1`

**ID:** `SYMBOL-df65d17aadf1242c` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:298`

```dart
()
```

Promítne vybraný čas do kontroly AI.

**Vstupy, výsledek, účinky a meze:** _cas=novy. Původní widget.cas a výživové hodnoty nezmění.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-be338f733eb8007f"></a>
### `_KontrolaOdhaduAiPageState.build.@callback:2`

**ID:** `SYMBOL-be338f733eb8007f` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:318`

```dart
(v)
```

Změní volbu budoucí katalogové předlohy.

**Vstupy, výsledek, účinky a meze:** Dostupné mimo busy, v??false. Volba nerozhoduje, zda vznikne samotný výskyt jídla.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-81ccc5d2aafcc931"></a>
### `_KontrolaOdhaduAiPageState.build.@callback:2.@setState:1`

**ID:** `SYMBOL-81ccc5d2aafcc931` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:318`

```dart
()
```

Uloží do stavu katalogový checkbox.

**Vstupy, výsledek, účinky a meze:** _doKatalogu=v??false; žádný okamžitý import.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-f0ba072ee774e36c"></a>
### `_KontrolaOdhaduAiPageState.build.@callback:3`

**ID:** `SYMBOL-f0ba072ee774e36c` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:326`

```dart
()
```

Spustí potvrzení ověřeného součtu z tlačítka.

**Vstupy, výsledek, účinky a meze:** Unawaited(_potvrdit()); jeho vlastní brány platí i při přímém volání. Pozdější výjimka karty nemá další obsluhu zde.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-ba7f041c490ea789"></a>
### `_KontrolaOdhaduAiPageState._radkyWidgety`

**ID:** `SYMBOL-ba7f041c490ea789` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:350`

```dart
List<Widget> _radkyWidgety(AppLocalizations l10n, ThemeData theme)
```

Sestaví řádky v původním pořadí s odděleným indexem platných položek.

**Vstupy, výsledek, účinky a meze:** Neplatný raw řádek ukáže jméno/obecnou větu bez detailního kódu. Platný ukáže zahrnutí, přepočtené g a pole porce; pole povoleno jen mimo busy a při zahrnutí. Chyba vyloučeného pole zůstává. Bez DB; staticky přečtený build.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-aefa4b71c86b49cb"></a>
### `_KontrolaOdhaduAiPageState._radkyWidgety.@callback:1`

**ID:** `SYMBOL-aefa4b71c86b49cb` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:382`

```dart
(v)
```

Přepne zahrnutí jednoho platného řádku.

**Vstupy, výsledek, účinky a meze:** Při dostupnosti mimo busy použije zachycenou p.copyWith a null→false. Neodstraní chybu porce ani označení odhad.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-e5b4baea2da2ab64"></a>
### `_KontrolaOdhaduAiPageState._radkyWidgety.@callback:1.@setState:1`

**ID:** `SYMBOL-e5b4baea2da2ab64` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:383`

```dart
()
```

Nahradí položku s upraveným zahrnutím.

**Vstupy, výsledek, účinky a meze:** _polozky[idx]=p.copyWith(zahrnuta:v??false). Původní výživový základ a číselná porce zůstávají.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-c2f327a825ae7c8f"></a>
### `_KontrolaOdhaduAiPageState._radkyWidgety.@onChanged:1`

**ID:** `SYMBOL-c2f327a825ae7c8f` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/kontrola_odhadu_ai_page.dart:420`

```dart
(t)
```

Předá text porce a platný index společné validační metodě.

**Vstupy, výsledek, účinky a meze:** _zmenitPorci(idx,t); raw neplatné řádky tento index neposouvají.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

## Modul `mobile/lib/presentation/pages/rychle_jidlo/karta_davky_rychleho_jidla.dart`

<a id="symbol-fc665708091e2542"></a>
### `VstupKartyRychlehoJidla`

**ID:** `SYMBOL-fc665708091e2542` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/karta_davky_rychleho_jidla.dart:17`

```dart
class VstupKartyRychlehoJidla
```

Přenáší snímek již zapsaného jídla do nabídky dávky.

**Vstupy, výsledek, účinky a meze:** Jméno,porce,jednotka,sacharidyG,čas,UUID,optional lokální PK a AI příznak. Sacharidy jsou celkem; tato třída je znovu nenásobí.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-bf88589414446412"></a>
### `VstupKartyRychlehoJidla.new`

**ID:** `SYMBOL-bf88589414446412` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/karta_davky_rychleho_jidla.dart:20`

```dart
const VstupKartyRychlehoJidla({
    required this.nazev,
    required this.porce,
    required this.jednotka,
    required this.sacharidyG,
    required this.cas,
    required this.mealEventLocalUuid,
    this.lokalniMealId,
    this.sacharidyOdhadAi = false,
  })
```

Převezme údaje pro navazující kartu.

**Vstupy, výsledek, účinky a meze:** Const required základní pole; lokalniMealId null, sacharidyOdhadAi false. Bez validace rozsahu, času či identity a bez I/O.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-a1ead82b0bed013e"></a>
### `otevritKartuDavkyVychozi`

**ID:** `SYMBOL-a1ead82b0bed013e` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/karta_davky_rychleho_jidla.dart:51`

```dart
Future<void> otevritKartuDavkyVychozi(
  BuildContext context,
  VstupKartyRychlehoJidla v,
)
```

Otevře existující kartu s explicitními sacharidy a již uloženým UUID.

**Vstupy, výsledek, účinky a meze:** MealInsightCard.show mealId=0, localMealId optional, g beze změny, název/porce/jednotka/čas/UUID/AIflag. Prázdné confirm/cancel callbacky neprovádějí další zápis jídla. Vlastní dávkovou činnost vykonává karta jinde.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-9b6c6ea5f29ffd7c"></a>
### `otevritKartuDavkyVychozi.@onConfirm:1`

**ID:** `SYMBOL-9b6c6ea5f29ffd7c` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/karta_davky_rychleho_jidla.dart:68`

```dart
(_)
```

Při potvrzení karty neprovádí další zápis jídla.

**Vstupy, výsledek, účinky a meze:** Přijatý argument ignoruje, prázdné tělo. Neznamená, že samotná karta nevykonává svou dávkovou logiku.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-aede0f83fc400244"></a>
### `otevritKartuDavkyVychozi.@onCancel:1`

**ID:** `SYMBOL-aede0f83fc400244` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/karta_davky_rychleho_jidla.dart:69`

```dart
()
```

Při zrušení karty ponechá již zapsané jídlo.

**Vstupy, výsledek, účinky a meze:** Bezparametrové prázdné tělo; neprovádí rollback eventu ani katalogu.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-b92bc9ae8422cad3"></a>
### `nabidnoutDavkuPoRychlemJidle`

**ID:** `SYMBOL-b92bc9ae8422cad3` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/karta_davky_rychleho_jidla.dart:72`

```dart
Future<BolusOfferVerdict> nabidnoutDavkuPoRychlemJidle(
  BuildContext context, {
  required VstupKartyRychlehoJidla vstup,
  required bool online,
  required DateTime ted,
  OtevritKartuDavky? otevrit,
})
```

Použije společnou bránu a otevře kartu nebo vysvětlí její nenabídnutí.

**Vstupy, výsledek, účinky a meze:** BuildContext,vstup,online,ted,optionalopener. DecideBolusOffer s hasServerId=false. Neoffer →showBolusNotOffered a vrátíverdikt. Offer →await vložený/default opener a vrátíverdikt. Chyby se propouštějí; bez nového výpočtu nebo zápisu jídla.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-5c1ddc796dde07d2"></a>
### `textUlozeniKatalogu`

**ID:** `SYMBOL-5c1ddc796dde07d2` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/karta_davky_rychleho_jidla.dart:96`

```dart
String? textUlozeniKatalogu(AppLocalizations l10n, VysledekZapisuJidla v)
```

Vybere hlášku podle odděleného výsledku katalogu.

**Vstupy, výsledek, účinky a meze:** Neukladano→null, ulozeno/uzExistuje/nepodarilo pevné lokalizované věty, odmitnuto vloží duvodKatalogu nebo prázdný string. Hláška nepodarilo mluví o spojení, i když stav může mít více technických příčin; nejde o diagnózu sítě.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-c2b675552d778ea5"></a>
### `hhmmRychle`

**ID:** `SYMBOL-c2b675552d778ea5` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/karta_davky_rychleho_jidla.dart:107`

```dart
String hhmmRychle(DateTime t)
```

Formátuje čas pro uživatele jako místní HH:MM.

**Vstupy, výsledek, účinky a meze:** DateTime.toLocal, hour/minute s padLeft2. Neobsahuje den, sekundy ani časovou zónu v textu.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="symbol-28edd05d65cc367e"></a>
### `vybratCasJidla`

**ID:** `SYMBOL-28edd05d65cc367e` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/karta_davky_rychleho_jidla.dart:114`

```dart
Future<DateTime?> vybratCasJidla(BuildContext context, DateTime cas)
```

Vybere hodinu a minutu při zachování vstupního kalendářního dne.

**Vstupy, výsledek, účinky a meze:** ShowTimePicker initialTime.fromDateTime(cas), cancel→null; výsledek nový lokální DateTime(cas.year,month,day,hour,minute). Sekundy se nulují, původní UTC příznak nepřenáší. Komentář o dnešním dni neplatí pro jiný předaný den.

**Souvislosti:** [Řízení formulářů a jeho meze](../../technika/rychle-jidlo-obrazovky.md), [writer a katalog](../../technika/rychle-jidlo.md), [sacharidy](../../medicina/sacharidy-rychleho-jidla.md).

<a id="ui-4eb93fc52c0653b8"></a>

**Místo otevření (výběr času)** `UI-4eb93fc52c0653b8` · `showTimePicker` · `mobile/lib/presentation/pages/rychle_jidlo/karta_davky_rychleho_jidla.dart:116`: sdílený výběr času jídla otevře výběr hodiny a minuty předvyplněný zadaným časem. Potvrzení vrátí nový čas v témž kalendářním dni, zrušení vrátí `null` a volající čas nemění. Volají ho obrazovky jídla bez katalogu a kontroly odhadu AI.

