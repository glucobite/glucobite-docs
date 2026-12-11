# Diagnostické připojení Libre 2 Plus a Libre 3

[Reference](../README.md) · [Technický tok](../../technika/diagnostika-libre-ble-pripojeni.md) · [Libre 2 Plus driver](libre2plus-ble-fragmenty-a-lab.md) · [Libre 3 multi-receiver](libre3-ble-pasivni-multi.md) · [NFC adaptéry](libre3-nfc-adaptery-a-metadata.md)

Tato reference popisuje sedm diagnostických metod a 21 vnořených callbacků v `debug_page.dart`. Dvě metody řídí Libre 3 multi-receiver; další přímé připojení Libre 2 Plus, NFC krok, průvodcovské připojení, odpojení a delegovaný offline test. Jde o caller vrstvu nad samostatně popsanými drivery, nikoli nový přezkum nativní kryptografie nebo měření glykémie.

Routa `/debug` má vlastní redirect: mimo `kDebugMode` vrací `/`. Dosažitelnost této diagnostické stránky proto nelze vydávat za běžný postup v produkčním APK. Velký build a jiné diagnostické akce mají vlastní dokumentaci; zde jsou použity pouze nutné podmínky tlačítek. Všechny příklady jsou **NOT_EXECUTED**: nebyl spuštěn BLE/NFC, zařízení, parser aplikace, kryptografický test ani UI render. Reálné adresy, UID, klíče a obsah pevného ukázkového paketu se do příkladů nekopírují.

## Typy a stavový kontext

Vlastní metody nemají formální argumenty. Asynchronní metody vracejí `Future<void>`, delegovaný offline test `void`. `setState` přijímá `VoidCallback = void Function()`. Status slot přijímá `void Function(Libre3MultiReceiverStatus)`, logový listener zde `void Function(String)` a mapování tokenu vrací `int` ze vstupního `String`. Tyto typy popisují očekávané API kontrakty; nejsou tvrzením o analyzátorem odvozeném typu anonymního výrazu.

Pole patří existujícímu `_DebugPageState`; tabulka zachycuje pouze kontext těchto metod, nikoli nový úplný přezkum celé třídy. UI flag nebo text sám nepotvrzuje přijímaná data.

| Pole | Typ | Zdrojový počáteční stav | Role |
|---|---|---|---|
| `_bleDriver` | `Libre3BleDriver?` | `null` | Diagnostická Libre3 instance; callbacky čtou měnitelné pole. |
| `_isBleRunning` | `bool` | `false` | UI busy flag, ne důkaz spojení. |
| `_bleStatus` | `String` | `'Idle'` | Zobrazená fáze. |
| `_bleScanResult` | `String` | `''` | Spojený multiLog. |
| `_bleNotifCount` | `int` | `0` | Zobrazený driverový počet notifikací. |
| `_l2pBleDriver` | `Libre2PlusBleDriver?` | `null` | Sdílená diagnostická instance obou Libre2 cest. |
| `_l2pBleRunning` | `bool` | `false` | UI busy připojování, ne potvrzení dat. |
| `_l2pBleStatus` | `String` | `'Idle'` | BLE text, který log callback při falseConnected nemaže. |
| `_l2pBleLog` | `String` | `''` | Spojená driverová historie. |
| `_l2pGuideUid` | `String?` | `null` | UID nebo zástupný text po výsledku NFC. |
| `_l2pGuideMac` | `String?` | `null` | MAC z uložených dat nebo oddělené ruční UI cesty. |
| `_l2pGuidePatchInfo` | `String?` | `null` | Textové patchInfo z logu. |
| `_l2pGuideStatus` | `String` | `''` | Text průvodce; není samostatný klinický stav. |
| `_l2pGuideScanning` | `bool` | `false` | UI blokování NFC tlačítka. |
| `_nfcScanResult` | `String` | `''` | NFC souhrn s UTC časem a logy; může obsahovat identifikátory. |

## Přehled individuálních karet

| Jednotka | Druh | Karta |
|---|---|---|
| `_DebugPageState._startBleMultiReceiver` | `method` | [Popis](#symbol-724e31fcb8736445) |
| `_DebugPageState._startBleMultiReceiver.@setState:1` | `callback` | [Popis](#symbol-c5629117147923de) |
| `_DebugPageState._startBleMultiReceiver.@onStatusChange:1` | `callback` | [Popis](#symbol-0bec8e4156d9c304) |
| `_DebugPageState._startBleMultiReceiver.@onStatusChange:1.@setState:1` | `callback` | [Popis](#symbol-12700ee1f561faa8) |
| `_DebugPageState._startBleMultiReceiver.@setState:2` | `callback` | [Popis](#symbol-0d85da952ae28139) |
| `_DebugPageState._disconnectBle` | `method` | [Popis](#symbol-46f97b951e41782e) |
| `_DebugPageState._disconnectBle.@setState:1` | `callback` | [Popis](#symbol-92d735e952426288) |
| `_DebugPageState._connectL2pDirect` | `method` | [Popis](#symbol-f315f88138082923) |
| `_DebugPageState._connectL2pDirect.@setState:1` | `callback` | [Popis](#symbol-8cebfdb8b4b7df02) |
| `_DebugPageState._connectL2pDirect.@listen:1` | `callback` | [Popis](#symbol-0c59489ab432786d) |
| `_DebugPageState._connectL2pDirect.@listen:1.@setState:1` | `callback` | [Popis](#symbol-9634f09424808563) |
| `_DebugPageState._connectL2pDirect.@setState:2` | `callback` | [Popis](#symbol-4f2c6ab0cc35a633) |
| `_DebugPageState._l2pGuideNfcScan` | `method` | [Popis](#symbol-22f8cceacc825a65) |
| `_DebugPageState._l2pGuideNfcScan.@setState:1` | `callback` | [Popis](#symbol-eb25b1b3ea841a2e) |
| `_DebugPageState._l2pGuideNfcScan.@setState:2` | `callback` | [Popis](#symbol-44d2ad5ff0449461) |
| `_DebugPageState._l2pGuideNfcScan.@setState:3` | `callback` | [Popis](#symbol-ce87d0850849407a) |
| `_DebugPageState._l2pGuideConnect` | `method` | [Popis](#symbol-598e8fa0a2a42c12) |
| `_DebugPageState._l2pGuideConnect.@setState:1` | `callback` | [Popis](#symbol-1f6a9c289c346c8a) |
| `_DebugPageState._l2pGuideConnect.@map:1` | `callback` | [Popis](#symbol-8851f536de383e5b) |
| `_DebugPageState._l2pGuideConnect.@setState:2` | `callback` | [Popis](#symbol-9335b16ab62493ac) |
| `_DebugPageState._l2pGuideConnect.@listen:1` | `callback` | [Popis](#symbol-8bdd7eb258fe8f78) |
| `_DebugPageState._l2pGuideConnect.@listen:1.@setState:1` | `callback` | [Popis](#symbol-45e46f604ea9e381) |
| `_DebugPageState._l2pGuideConnect.@setState:3` | `callback` | [Popis](#symbol-9c1c6d7bb1ecfe09) |
| `_DebugPageState._disconnectL2pBle` | `method` | [Popis](#symbol-bd2ea6f8e5111570) |
| `_DebugPageState._disconnectL2pBle.@setState:1` | `callback` | [Popis](#symbol-08e2b91aaeaeeceb) |
| `_DebugPageState._testL2pDecrypt` | `method` | [Popis](#symbol-fb2dada2a139be6f) |
| `_DebugPageState._testL2pDecrypt.@setState:1` | `callback` | [Popis](#symbol-734fb19431701723) |
| `_DebugPageState._connectL2pDirect.@setState:3` | `callback` | [Popis](#symbol-78c861cb9db5e4de) |

<a id="symbol-724e31fcb8736445"></a>
## `_DebugPageState._startBleMultiReceiver`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:203–242`.

```dart
Future<void> _startBleMultiReceiver() async {
```

**Účel:** Zahajuje diagnostický Libre 3 multi-receiver tok s uloženou cílovou adresou.

**Vstupy a typy:** Bez argumentů. Čte _isBleRunning, UserSettingsService a PermissionService z getIt; uložená adresa je nullable String.

**Výstup:** Žádná návratová doménová hodnota; `Future<void>` signalizuje doběhnutí této caller metody, nikoli získání použitelné glykémie.

**Postup a větve:** Při true _isBleRunning hned vrátí Future bez nové akce. Jinak awaituje getLibre3BleAddress, vytvoří nový Libre3BleDriver, nastaví UI running/Starting..., vymaže výpis a vynuluje počet. Awaituje startMultiReceiverSpike(targetAddress:savedAddress,onStatusChange:...). Po návratu při mounted pouze obnoví log, running automaticky nevynuluje.

**Volající a vazby:** UI Connect v sekci Libre 3 BLE (Multi-Receiver), null onPressed při _isBleRunning. Callbacky status a dvě setState zde mají samostatné karty.

**Vedlejší účinky:** Změny UI a delegované driver/úložné operace podle konkrétního postupu. Nejde o výpočet dávky, klinický výsledek nebo změnu aplikace tímto dokumentačním během.

**Čas a souběh:** Přesné await body a guardy popisuje postup. Není zde vlastní timeout, rušení celé operace nebo generation zámek. Případná UI signalizace nenahrazuje skutečný stav spojení a přijímaných dat.

**Chyby a meze:** Busy se nastavuje až po await čtení adresy, takže samotná počáteční podmínka nevylučuje dva souběžné starty. Není catch/finally ani kontrola mounted mezi prvním await a setState. Error ve status objektu a vyhozená výjimka jsou různé cesty.

**Vlastní vnořené karty:** [`_DebugPageState._startBleMultiReceiver.@setState:1`](#symbol-c5629117147923de), [`_DebugPageState._startBleMultiReceiver.@onStatusChange:1`](#symbol-0bec8e4156d9c304), [`_DebugPageState._startBleMultiReceiver.@onStatusChange:1.@setState:1`](#symbol-12700ee1f561faa8), [`_DebugPageState._startBleMultiReceiver.@setState:2`](#symbol-0d85da952ae28139).

**Příklad / kontrola — NOT_EXECUTED:** Po syntetickém normálním návratu driveru bez error statusu se obnoví log, ale _isBleRunning se touto metodou nezmění na false.

<a id="symbol-c5629117147923de"></a>
## `_DebugPageState._startBleMultiReceiver.@setState:1`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:214–219`.

```dart
() {
```

**Úplný očekávaný typový kontrakt:**

```dart
void Function()
```

Aktuální doslovný call-site výřez (komentáře s možnými identifikátory jsou vynechány):

```dart
    setState(() {
      _isBleRunning = true;
      _bleStatus = 'Starting...';
      _bleScanResult = '';
      _bleNotifCount = 0;
    });
```

**Účel:** Označí start Libre 3 diagnostiky.

**Vstupy a typy:** Žádné formální argumenty ani další lokální vstupy; přiřazuje bool flag, String status/výpis a int počítadlo ve stavovém kontextu.

**Výstup:** Žádný datový návrat v cílovém void slotu; stavové změny popisuje postup.

**Postup a větve:** Nastaví _isBleRunning=true, _bleStatus=Starting..., _bleScanResult na prázdný text a _bleNotifCount=0.

**Volající a vazby:** Vlastní caller _DebugPageState._startBleMultiReceiver; přesná vnořená pozice je _DebugPageState._startBleMultiReceiver.@setState:1.

**Vedlejší účinky:** Změny příslušných UI polí nebo předání do vnitřního setState; map pouze převádí token. Vlastní runtime tohoto dokumentačního příkladu nebyl proveden.

**Čas a souběh:** Callback je synchronní vůči svému vyvolání. Nezastavuje rozběhnuté driverové operace a sám nezajišťuje čerstvost dat nebo účtový scope.

**Chyby a meze:** Nemá vlastní try/catch, timeout nebo rollback. Guard mounted je pouze tam, kde jej uvádí vlastní nebo rodičovský postup. Chyba čtení měnitelného driver! zde není obecně vyloučena.

**Příklad / kontrola — NOT_EXECUTED:** Syntetický předchozí počet 8 se vynuluje při startu; nula zde znamená začátek diagnostického počítadla, ne glykémii.

<a id="symbol-0bec8e4156d9c304"></a>
## `_DebugPageState._startBleMultiReceiver.@onStatusChange:1`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:223–233`.

```dart
(status) {
```

**Úplný očekávaný typový kontrakt:**

```dart
void Function(Libre3MultiReceiverStatus status)
```

Aktuální doslovný call-site výřez (komentáře s možnými identifikátory jsou vynechány):

```dart
      onStatusChange: (status) {
        if (!mounted) return;
        setState(() {
          _bleStatus = status.phase;
          _bleNotifCount = status.notificationCount;
          _bleScanResult = _bleDriver!.multiLog.join('\n');
          if (status.error != null) {
            _isBleRunning = false;
          }
        });
      },
```

**Účel:** Přijímá průběžný Libre 3 stav.

**Vstupy a typy:** Jeden status: Libre3MultiReceiverStatus. Zde se čte phase: String, notificationCount: int a error: String?; ostatní DTO pole nejsou nově přezkoumána.

**Výstup:** Žádný datový návrat v cílovém void slotu; stavové změny popisuje postup.

**Postup a větve:** Při !mounted vrátí; jinak synchronně vyvolá vnitřní setState se status objektem.

**Volající a vazby:** Vlastní caller _DebugPageState._startBleMultiReceiver; přesná vnořená pozice je _DebugPageState._startBleMultiReceiver.@onStatusChange:1.

**Vedlejší účinky:** Změny příslušných UI polí nebo předání do vnitřního setState; map pouze převádí token. Vlastní runtime tohoto dokumentačního příkladu nebyl proveden.

**Čas a souběh:** Callback je synchronní vůči svému vyvolání. Nezastavuje rozběhnuté driverové operace a sám nezajišťuje čerstvost dat nebo účtový scope.

**Chyby a meze:** Nemá vlastní try/catch, timeout nebo rollback. Guard mounted je pouze tam, kde jej uvádí vlastní nebo rodičovský postup. Chyba čtení měnitelného driver! zde není obecně vyloučena.

**Vlastní vnořené karty:** [`_DebugPageState._startBleMultiReceiver.@onStatusChange:1.@setState:1`](#symbol-12700ee1f561faa8).

**Příklad / kontrola — NOT_EXECUTED:** Syntetický status při mounted=false nezmění UI; neznamená to zrušení driveru.

<a id="symbol-12700ee1f561faa8"></a>
## `_DebugPageState._startBleMultiReceiver.@onStatusChange:1.@setState:1`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:225–232`.

```dart
() {
```

**Úplný očekávaný typový kontrakt:**

```dart
void Function()
```

Aktuální doslovný call-site výřez (komentáře s možnými identifikátory jsou vynechány):

```dart
        setState(() {
          _bleStatus = status.phase;
          _bleNotifCount = status.notificationCount;
          _bleScanResult = _bleDriver!.multiLog.join('\n');
          if (status.error != null) {
            _isBleRunning = false;
          }
        });
```

**Účel:** Promítá fázi, počet a chybu Libre 3 driveru do UI.

**Vstupy a typy:** Bez formálních argumentů. Zachycuje status: Libre3MultiReceiverStatus a čte jeho phase: String, notificationCount: int, error: String? i aktuální _bleDriver: Libre3BleDriver?.

**Výstup:** Žádný datový návrat v cílovém void slotu; stavové změny popisuje postup.

**Postup a větve:** Zkopíruje phase, notificationCount a aktuální multiLog. Jen při error!=null nastaví running=false; nepřepisuje fázi obecným error textem.

**Volající a vazby:** Vlastní caller _DebugPageState._startBleMultiReceiver; přesná vnořená pozice je _DebugPageState._startBleMultiReceiver.@onStatusChange:1.@setState:1.

**Vedlejší účinky:** Změny příslušných UI polí nebo předání do vnitřního setState; map pouze převádí token. Vlastní runtime tohoto dokumentačního příkladu nebyl proveden.

**Čas a souběh:** Callback je synchronní vůči svému vyvolání. Nezastavuje rozběhnuté driverové operace a sám nezajišťuje čerstvost dat nebo účtový scope.

**Chyby a meze:** Nemá vlastní try/catch, timeout nebo rollback. Guard mounted je pouze tam, kde jej uvádí vlastní nebo rodičovský postup. Chyba čtení měnitelného driver! zde není obecně vyloučena.

**Příklad / kontrola — NOT_EXECUTED:** Syntetický status s error="" stále není null a vynuluje running; status bez error sám running na true ani false nenastavuje.

<a id="symbol-0d85da952ae28139"></a>
## `_DebugPageState._startBleMultiReceiver.@setState:2`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:238–240`.

```dart
() {
```

**Úplný očekávaný typový kontrakt:**

```dart
void Function()
```

Aktuální doslovný call-site výřez (komentáře s možnými identifikátory jsou vynechány):

```dart
      setState(() {
        _bleScanResult = _bleDriver!.multiLog.join('\n');
      });
```

**Účel:** Obnoví závěrečný Libre 3 textový výpis.

**Vstupy a typy:** Bez formálních argumentů. Čte aktuální _bleDriver: Libre3BleDriver? a jeho multiLog: `List<String>`; vykonává se až po rodičovském mounted guardu.

**Výstup:** Žádný datový návrat v cílovém void slotu; stavové změny popisuje postup.

**Postup a větve:** Po await a mounted guardu přepíše pouze _bleScanResult z aktuálního pole driveru.

**Volající a vazby:** Vlastní caller _DebugPageState._startBleMultiReceiver; přesná vnořená pozice je _DebugPageState._startBleMultiReceiver.@setState:2.

**Vedlejší účinky:** Změny příslušných UI polí nebo předání do vnitřního setState; map pouze převádí token. Vlastní runtime tohoto dokumentačního příkladu nebyl proveden.

**Čas a souběh:** Callback je synchronní vůči svému vyvolání. Nezastavuje rozběhnuté driverové operace a sám nezajišťuje čerstvost dat nebo účtový scope.

**Chyby a meze:** Nemá vlastní try/catch, timeout nebo rollback. Guard mounted je pouze tam, kde jej uvádí vlastní nebo rodičovský postup. Chyba čtení měnitelného driver! zde není obecně vyloučena.

**Příklad / kontrola — NOT_EXECUTED:** Syntetický normální návrat zachová running=true, pokud jej předtím žádný error callback nevynuloval.

<a id="symbol-46f97b951e41782e"></a>
## `_DebugPageState._disconnectBle`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:245–256`.

```dart
Future<void> _disconnectBle() async {
```

**Účel:** Odpojuje diagnostický Libre 3 multi-receiver a aktualizuje jeho zobrazený stav.

**Vstupy a typy:** Bez argumentů, nullable pole _bleDriver a jeho multiLog.

**Výstup:** Žádná návratová doménová hodnota; `Future<void>` signalizuje doběhnutí této caller metody, nikoli získání použitelné glykémie.

**Postup a větve:** Při nenulovém driveru awaituje disconnectMultiReceiver. Potom jen při mounted nastaví running=false, Disconnected a text logu. Při null driveru nedělá nic; nepřepisuje ani existující UI stav.

**Volající a vazby:** UI Disconnect se zobrazuje při _isBleRunning. Metoda není odpojení Libre 2 Plus ani zrušení všech libovolných Bluetooth spojení.

**Vedlejší účinky:** Změny UI a delegované driver/úložné operace podle konkrétního postupu. Nejde o výpočet dávky, klinický výsledek nebo změnu aplikace tímto dokumentačním během.

**Čas a souběh:** Přesné await body a guardy popisuje postup. Není zde vlastní timeout, rušení celé operace nebo generation zámek. Případná UI signalizace nenahrazuje skutečný stav spojení a přijímaných dat.

**Chyby a meze:** Nemá catch/finally ani vlastní timeout. Při selhání await se závěrečné UI hodnoty nenastaví. Pole driveru nemaže a nedisposuje zde celý driver.

**Vlastní vnořené karty:** [`_DebugPageState._disconnectBle.@setState:1`](#symbol-92d735e952426288).

**Příklad / kontrola — NOT_EXECUTED:** Syntetické _bleDriver=null znamená návrat bez změny případného starého _bleStatus nebo running.

<a id="symbol-92d735e952426288"></a>
## `_DebugPageState._disconnectBle.@setState:1`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:249–253`.

```dart
() {
```

**Úplný očekávaný typový kontrakt:**

```dart
void Function()
```

Aktuální doslovný call-site výřez (komentáře s možnými identifikátory jsou vynechány):

```dart
        setState(() {
          _isBleRunning = false;
          _bleStatus = 'Disconnected';
          _bleScanResult = _bleDriver!.multiLog.join('\n');
        });
```

**Účel:** Promítne dokončené Libre 3 odpojení.

**Vstupy a typy:** Bez formálních argumentů. Čte _bleDriver: Libre3BleDriver? a multiLog: `List<String>`; rodič již awaitoval odpojení a otestoval mounted.

**Výstup:** Žádný datový návrat v cílovém void slotu; stavové změny popisuje postup.

**Postup a větve:** Po úspěšném await a mounted guardu nastaví running=false, Disconnected a spojí multiLog.

**Volající a vazby:** Vlastní caller _DebugPageState._disconnectBle; přesná vnořená pozice je _DebugPageState._disconnectBle.@setState:1.

**Vedlejší účinky:** Změny příslušných UI polí nebo předání do vnitřního setState; map pouze převádí token. Vlastní runtime tohoto dokumentačního příkladu nebyl proveden.

**Čas a souběh:** Callback je synchronní vůči svému vyvolání. Nezastavuje rozběhnuté driverové operace a sám nezajišťuje čerstvost dat nebo účtový scope.

**Chyby a meze:** Nemá vlastní try/catch, timeout nebo rollback. Guard mounted je pouze tam, kde jej uvádí vlastní nebo rodičovský postup. Chyba čtení měnitelného driver! zde není obecně vyloučena.

**Příklad / kontrola — NOT_EXECUTED:** Syntetický úspěšný návrat disconnect předá Disconnected; tento text sám nedokládá otestování telefonu.

<a id="symbol-f315f88138082923"></a>
## `_DebugPageState._connectL2pDirect`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:259–294`.

```dart
Future<void> _connectL2pDirect() async {
```

**Účel:** Připojuje diagnostický Libre 2 Plus přímo na MAC z průvodcovského stavu.

**Vstupy a typy:** Bez argumentů, čte _l2pBleRunning a nullable _l2pGuideMac. Nečte MAC z pevných ukázkových dat.

**Výstup:** Žádná návratová doménová hodnota; `Future<void>` signalizuje doběhnutí této caller metody, nikoli získání použitelné glykémie.

**Postup a větve:** Při running=true vrátí. Při null nebo prázdné MAC nastaví zprávu o Kroku 1 a vrátí. Jinak dispose původního driveru, vytvoří nový, nastaví running/Connecting..., vymaže log a připojí logStream.listen. Awaituje connectDirect(mac:mac); po mounted guardu nastaví výsledek/log a pouze při false vynuluje running.

**Volající a vazby:** Connect Direct v samostatné sekci Libre 2 Plus BLE. UI volá metodu jen při !running, vlastní busy guard přesto existuje.

**Vedlejší účinky:** Změny UI a delegované driver/úložné operace podle konkrétního postupu. Nejde o výpočet dávky, klinický výsledek nebo změnu aplikace tímto dokumentačním během.

**Čas a souběh:** Přesné await body a guardy popisuje postup. Není zde vlastní timeout, rušení celé operace nebo generation zámek. Případná UI signalizace nenahrazuje skutečný stav spojení a přijímaných dat.

**Chyby a meze:** Vlastní test je jen null/isEmpty, ne validace formátu nebo trim. Nezajišťuje patchInfo, neukládá MAC, nemá catch/timeout/finally. Subscription není uložena; callback čte proměnné pole driveru. Výjimka může ponechat running=true.

**Vlastní vnořené karty:** [`_DebugPageState._connectL2pDirect.@setState:1`](#symbol-8cebfdb8b4b7df02), [`_DebugPageState._connectL2pDirect.@listen:1`](#symbol-0c59489ab432786d), [`_DebugPageState._connectL2pDirect.@listen:1.@setState:1`](#symbol-9634f09424808563), [`_DebugPageState._connectL2pDirect.@setState:2`](#symbol-4f2c6ab0cc35a633), [`_DebugPageState._connectL2pDirect.@setState:3`](#symbol-78c861cb9db5e4de).

**Příklad / kontrola — NOT_EXECUTED:** Syntetická prázdná MAC skončí zprávou bez vytváření driveru. Nenulový symbolický řetězec ADRESA_A projde pouze místním guardem; úspěch driveru se tím netvrdí.

<a id="symbol-8cebfdb8b4b7df02"></a>
## `_DebugPageState._connectL2pDirect.@setState:1`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:264–264`.

```dart
() => _l2pBleStatus = 'Nejdřív proveď Krok 1 (NFC scan)'
```

**Úplný očekávaný typový kontrakt:**

```dart
void Function()
```

Aktuální doslovný call-site výřez (komentáře s možnými identifikátory jsou vynechány):

```dart
      setState(() => _l2pBleStatus = 'Nejdřív proveď Krok 1 (NFC scan)');
```

**Účel:** Hlásí chybějící vstupní MAC pro přímé připojení.

**Vstupy a typy:** Bez formálních argumentů, žádný logový payload. Vykonává se v rodičovské větvi mac==null nebo mac.isEmpty.

**Výstup:** Žádný datový návrat v cílovém void slotu; stavové změny popisuje postup.

**Postup a větve:** V časné null/empty větvi mění pouze _l2pBleStatus na výzvu Kroku 1; nevytváří driver.

**Volající a vazby:** Vlastní caller _DebugPageState._connectL2pDirect; přesná vnořená pozice je _DebugPageState._connectL2pDirect.@setState:1.

**Vedlejší účinky:** Změny příslušných UI polí nebo předání do vnitřního setState; map pouze převádí token. Vlastní runtime tohoto dokumentačního příkladu nebyl proveden.

**Čas a souběh:** Callback je synchronní vůči svému vyvolání. Nezastavuje rozběhnuté driverové operace a sám nezajišťuje čerstvost dat nebo účtový scope.

**Chyby a meze:** Nemá vlastní try/catch, timeout nebo rollback. Guard mounted je pouze tam, kde jej uvádí vlastní nebo rodičovský postup. Chyba čtení měnitelného driver! zde není obecně vyloučena.

**Příklad / kontrola — NOT_EXECUTED:** Syntetický mac="" ponechá předchozí log a driver, mění pouze status.

<a id="symbol-0c59489ab432786d"></a>
## `_DebugPageState._connectL2pDirect.@listen:1`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:277–284`.

```dart
(entry) {
```

**Úplný očekávaný typový kontrakt:**

```dart
void Function(String entry)
```

Aktuální doslovný call-site výřez (komentáře s možnými identifikátory jsou vynechány):

```dart
    _l2pBleDriver!.logStream.listen((entry) {
      if (!mounted) return;
      setState(() {
        _l2pBleLog = _l2pBleDriver!.logHistory.join('\n');
        _l2pBleStatus =
            _l2pBleDriver!.isConnected ? 'Connected' : _l2pBleStatus;
      });
    });
```

**Účel:** Přijímá signál změny Libre 2 Plus logu pro přímou cestu.

**Vstupy a typy:** Jeden entry: String ze `Stream<String>` logStream; zdroj jej v těle nepoužívá. Čte mounted a proměnné pole _l2pBleDriver.

**Výstup:** Žádný datový návrat v cílovém void slotu; stavové změny popisuje postup.

**Postup a větve:** Argument entry:String nepoužívá. Při mounted zavolá vnitřní setState; nemá vlastní onError/onDone, uloženou subscription nebo generation test.

**Volající a vazby:** Vlastní caller _DebugPageState._connectL2pDirect; přesná vnořená pozice je _DebugPageState._connectL2pDirect.@listen:1.

**Vedlejší účinky:** Změny příslušných UI polí nebo předání do vnitřního setState; map pouze převádí token. Vlastní runtime tohoto dokumentačního příkladu nebyl proveden.

**Čas a souběh:** Callback je synchronní vůči svému vyvolání. Nezastavuje rozběhnuté driverové operace a sám nezajišťuje čerstvost dat nebo účtový scope.

**Chyby a meze:** Nemá vlastní try/catch, timeout nebo rollback. Guard mounted je pouze tam, kde jej uvádí vlastní nebo rodičovský postup. Chyba čtení měnitelného driver! zde není obecně vyloučena.

**Vlastní vnořené karty:** [`_DebugPageState._connectL2pDirect.@listen:1.@setState:1`](#symbol-9634f09424808563).

**Příklad / kontrola — NOT_EXECUTED:** Syntetická událost staršího streamu po výměně pole driveru může vést k načtení historie nové instance; není zde vazba na původní entry.

<a id="symbol-9634f09424808563"></a>
## `_DebugPageState._connectL2pDirect.@listen:1.@setState:1`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:279–283`.

```dart
() {
```

**Úplný očekávaný typový kontrakt:**

```dart
void Function()
```

Aktuální doslovný call-site výřez (komentáře s možnými identifikátory jsou vynechány):

```dart
      setState(() {
        _l2pBleLog = _l2pBleDriver!.logHistory.join('\n');
        _l2pBleStatus =
            _l2pBleDriver!.isConnected ? 'Connected' : _l2pBleStatus;
      });
```

**Účel:** Obnovuje přímý log a případně stav Connected.

**Vstupy a typy:** Bez formálních argumentů. Čte aktuální _l2pBleDriver: Libre2PlusBleDriver?, jeho logHistory: `List<String>` a isConnected: bool; entry se nečte.

**Výstup:** Žádný datový návrat v cílovém void slotu; stavové změny popisuje postup.

**Postup a větve:** Spojí aktuální driver.logHistory. Pokud current driver.isConnected je true, nastaví Connected; při false ponechá předchozí status.

**Volající a vazby:** Vlastní caller _DebugPageState._connectL2pDirect; přesná vnořená pozice je _DebugPageState._connectL2pDirect.@listen:1.@setState:1.

**Vedlejší účinky:** Změny příslušných UI polí nebo předání do vnitřního setState; map pouze převádí token. Vlastní runtime tohoto dokumentačního příkladu nebyl proveden.

**Čas a souběh:** Callback je synchronní vůči svému vyvolání. Nezastavuje rozběhnuté driverové operace a sám nezajišťuje čerstvost dat nebo účtový scope.

**Chyby a meze:** Nemá vlastní try/catch, timeout nebo rollback. Guard mounted je pouze tam, kde jej uvádí vlastní nebo rodičovský postup. Chyba čtení měnitelného driver! zde není obecně vyloučena.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické isConnected=false ponechá staré Connected v textu; tento callback sám stav neoznačí Disconnected.

<a id="symbol-4f2c6ab0cc35a633"></a>
## `_DebugPageState._connectL2pDirect.@setState:2`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:271–275`.

```dart
() {
```

**Úplný očekávaný typový kontrakt:**

```dart
void Function()
```

Aktuální doslovný call-site výřez (komentáře s možnými identifikátory jsou vynechány):

```dart
    setState(() {
      _l2pBleRunning = true;
      _l2pBleStatus = 'Connecting...';
      _l2pBleLog = '';
    });
```

**Účel:** Připraví UI pro Libre 2 Plus přímé připojení.

**Vstupy a typy:** Bez formálních argumentů a bez výsledku spojení; přiřazuje počáteční bool/String hodnoty po vytvoření nového driveru.

**Výstup:** Žádný datový návrat v cílovém void slotu; stavové změny popisuje postup.

**Postup a větve:** Nastaví running=true, Connecting... a prázdný log po vytvoření nového driveru.

**Volající a vazby:** Vlastní caller _DebugPageState._connectL2pDirect; přesná vnořená pozice je _DebugPageState._connectL2pDirect.@setState:2.

**Vedlejší účinky:** Změny příslušných UI polí nebo předání do vnitřního setState; map pouze převádí token. Vlastní runtime tohoto dokumentačního příkladu nebyl proveden.

**Čas a souběh:** Callback je synchronní vůči svému vyvolání. Nezastavuje rozběhnuté driverové operace a sám nezajišťuje čerstvost dat nebo účtový scope.

**Chyby a meze:** Nemá vlastní try/catch, timeout nebo rollback. Guard mounted je pouze tam, kde jej uvádí vlastní nebo rodičovský postup. Chyba čtení měnitelného driver! zde není obecně vyloučena.

**Příklad / kontrola — NOT_EXECUTED:** Syntetický neprázdný symbolický adresní vstup vymaže starý text logu, aniž by toto samo potvrdilo spojení.

<a id="symbol-22f8cceacc825a65"></a>
## `_DebugPageState._l2pGuideNfcScan`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:298–373`.

```dart
Future<void> _l2pGuideNfcScan() async {
```

**Účel:** Získává textový NFC diagnostický výpis a připravuje z něj UID, patchInfo a uloženou MAC pro průvodce.

**Vstupy a typy:** Bez argumentů. Libre3NfcScanDriver.gen2ReadAttribute vrací `Future<List<String>>`; settings poskytuje nullable uložené Libre3 UID a Libre2 Plus MAC.

**Výstup:** Žádná návratová doménová hodnota; `Future<void>` signalizuje doběhnutí této caller metody, nikoli získání použitelné glykémie.

**Postup a větve:** Před try nastaví scanning=true a výzvu. Awaituje seznam logů, při !mounted vrátí. Pro UID uznává řádky obsahující přesně UID: nebo uid: a výskyt dvou hex párů oddělených whitespace nebo dvojtečkou; potom bere celý substring za první dvojtečkou a trim. Pro case-insensitive patchinfo bere stejný substring bez hex validace. Pozdější odpovídající řádek přepíše předchozí. UID null doplní z uloženého Libre3 UID; MAC čte z Libre2 Plus nastavení. Vytvoří výpis s UTC časem zpracování a prvními deseti logy, nastaví UI a potom odděleně awaituje zápis nenulového UID a patchInfo.

**Volající a vazby:** Krok 1: NFC scan; tlačítko je vypnuto při _l2pGuideScanning. Gen2 platformní adaptér je již samostatně popsán; nativní NFC a kryptografie se zde znovu nerevidují.

**Vedlejší účinky:** Změny UI a delegované driver/úložné operace podle konkrétního postupu. Nejde o výpočet dávky, klinický výsledek nebo změnu aplikace tímto dokumentačním během.

**Čas a souběh:** Přesné await body a guardy popisuje postup. Není zde vlastní timeout, rušení celé operace nebo generation zámek. NFC souhrn používá DateTime.now().toUtc().toIso8601String pro čas zpracování, nikoli čas měření.

**Chyby a meze:** Řádkový regex není úplná validace UID, nespojuje senzor s účtem a neprokazuje čerstvost NFC. Prázdné uložené UID je nenulové a může vést k OK. Po dalších await settings není nová mounted kontrola. Catch při mounted hlásí NFC chyba i pro selhání persistence; není rollback dříve změněného UI nebo prvního zápisu. Scanning nemá vlastní vstupní guard, try nezačíná před prvním setState.

**Vlastní vnořené karty:** [`_DebugPageState._l2pGuideNfcScan.@setState:1`](#symbol-eb25b1b3ea841a2e), [`_DebugPageState._l2pGuideNfcScan.@setState:2`](#symbol-44d2ad5ff0449461), [`_DebugPageState._l2pGuideNfcScan.@setState:3`](#symbol-ce87d0850849407a).

**Příklad / kontrola — NOT_EXECUTED:** Syntetický log bez UID a dříve uložené symbolické UID_A použije fallback; OK pak nedokazuje, že právě tento sken načetl senzor. Žádná skutečná UID hodnota není součástí příkladu.

<a id="symbol-eb25b1b3ea841a2e"></a>
## `_DebugPageState._l2pGuideNfcScan.@setState:1`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:299–302`.

```dart
() {
```

**Úplný očekávaný typový kontrakt:**

```dart
void Function()
```

Aktuální doslovný call-site výřez (komentáře s možnými identifikátory jsou vynechány):

```dart
    setState(() {
      _l2pGuideScanning = true;
      _l2pGuideStatus = 'Přiložte Libre 2 Plus senzor k telefonu...';
    });
```

**Účel:** Označí začátek NFC průvodcovského čtení.

**Vstupy a typy:** Bez formálních argumentů a bez výsledku NFC; nastavuje počáteční _l2pGuideScanning: bool a status: String.

**Výstup:** Žádný datový návrat v cílovém void slotu; stavové změny popisuje postup.

**Postup a větve:** Nastaví scanning=true a výzvu přiložit senzor. Staré UID/MAC/patchInfo a výpis nečistí.

**Volající a vazby:** Vlastní caller _DebugPageState._l2pGuideNfcScan; přesná vnořená pozice je _DebugPageState._l2pGuideNfcScan.@setState:1.

**Vedlejší účinky:** Změny příslušných UI polí nebo předání do vnitřního setState; map pouze převádí token. Vlastní runtime tohoto dokumentačního příkladu nebyl proveden.

**Čas a souběh:** Callback je synchronní vůči svému vyvolání. Nezastavuje rozběhnuté driverové operace a sám nezajišťuje čerstvost dat nebo účtový scope.

**Chyby a meze:** Nemá vlastní try/catch, timeout nebo rollback. Guard mounted je pouze tam, kde jej uvádí vlastní nebo rodičovský postup. Chyba čtení měnitelného driver! zde není obecně vyloučena.

**Příklad / kontrola — NOT_EXECUTED:** Syntetický nový sken ponechá dosavadní zobrazené UID do pozdějšího výsledku, i když je scanning=true.

<a id="symbol-44d2ad5ff0449461"></a>
## `_DebugPageState._l2pGuideNfcScan.@setState:2`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:347–356`.

```dart
() {
```

**Úplný očekávaný typový kontrakt:**

```dart
void Function()
```

Aktuální doslovný call-site výřez (komentáře s možnými identifikátory jsou vynechány):

```dart
      setState(() {
        _l2pGuideScanning = false;
        _l2pGuideUid = uid ?? '(nenalezeno)';
        _l2pGuidePatchInfo = patchInfo;
        _l2pGuideMac = mac;
        _nfcScanResult = nfcLog.toString(); // M118: BUG C fix
        _l2pGuideStatus = uid != null
            ? 'NFC scan OK ✅${mac == null ? "\n⚠️ MAC neznámá — zadejte ručně nebo skenujte BLE" : ""}'
            : 'Senzor nenalezen\nLog: ${logEntries.take(3).join("\n")}';
      });
```

**Účel:** Zobrazuje výsledek parsování logů a uložených záloh.

**Vstupy a typy:** Bez formálních argumentů. Zachycuje uid: String?, patchInfo: String?, mac: String?, nfcLog: StringBuffer a logEntries: `List<String>`.

**Výstup:** Žádný datový návrat v cílovém void slotu; stavové změny popisuje postup.

**Postup a větve:** Vypne scanning; uloží UID nebo zástupný text, patchInfo, MAC a nfcLog. OK testuje pouze uid!=null. Varování o MAC přidá pouze pro mac==null; při UID null připojí první tři logy.

**Volající a vazby:** Vlastní caller _DebugPageState._l2pGuideNfcScan; přesná vnořená pozice je _DebugPageState._l2pGuideNfcScan.@setState:2.

**Vedlejší účinky:** Změny příslušných UI polí nebo předání do vnitřního setState; map pouze převádí token. Vlastní runtime tohoto dokumentačního příkladu nebyl proveden.

**Čas a souběh:** Callback je synchronní vůči svému vyvolání. Nezastavuje rozběhnuté driverové operace a sám nezajišťuje čerstvost dat nebo účtový scope.

**Chyby a meze:** Nemá vlastní try/catch, timeout nebo rollback. Guard mounted je pouze tam, kde jej uvádí vlastní nebo rodičovský postup. Chyba čtení měnitelného driver! zde není obecně vyloučena.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické uid="" a mac="" zvolí OK bez varování o null MAC, přesto následné connect metody prázdnou MAC odmítají.

<a id="symbol-ce87d0850849407a"></a>
## `_DebugPageState._l2pGuideNfcScan.@setState:3`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:367–370`.

```dart
() {
```

**Úplný očekávaný typový kontrakt:**

```dart
void Function()
```

Aktuální doslovný call-site výřez (komentáře s možnými identifikátory jsou vynechány):

```dart
        setState(() {
          _l2pGuideScanning = false;
          _l2pGuideStatus = 'NFC chyba: $e';
        });
```

**Účel:** Hlásí zachycenou chybu NFC nebo navazujícího uložení.

**Vstupy a typy:** Bez formálních argumentů. Zachycuje e z netypované catch(e) deklarace; zdroj v ní explicitní typ neurčuje. Formátuje jeho text a mění scanning/status.

**Výstup:** Žádný datový návrat v cílovém void slotu; stavové změny popisuje postup.

**Postup a větve:** Při mounted vypne scanning a nastaví NFC chyba s textem e. Již zobrazené UID/MAC/log ani dříve uložené UID nemaže.

**Volající a vazby:** Vlastní caller _DebugPageState._l2pGuideNfcScan; přesná vnořená pozice je _DebugPageState._l2pGuideNfcScan.@setState:3.

**Vedlejší účinky:** Změny příslušných UI polí nebo předání do vnitřního setState; map pouze převádí token. Vlastní runtime tohoto dokumentačního příkladu nebyl proveden.

**Čas a souběh:** Callback je synchronní vůči svému vyvolání. Nezastavuje rozběhnuté driverové operace a sám nezajišťuje čerstvost dat nebo účtový scope.

**Chyby a meze:** Nemá vlastní try/catch, timeout nebo rollback. Guard mounted je pouze tam, kde jej uvádí vlastní nebo rodičovský postup. Chyba čtení měnitelného driver! zde není obecně vyloučena.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické selhání druhého zápisu patchInfo může ponechat první zápis UID a zobrazené údaje vedle nové chybové zprávy.

<a id="symbol-598e8fa0a2a42c12"></a>
## `_DebugPageState._l2pGuideConnect`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:376–423`.

```dart
Future<void> _l2pGuideConnect() async {
```

**Účel:** Propojuje průvodcovskou MAC a volitelné patchInfo s diagnostickým Libre 2 Plus připojením.

**Vstupy a typy:** Bez argumentů. _l2pGuideMac: String?, _l2pGuidePatchInfo: String?, nullable driver a UserSettingsService.

**Výstup:** Žádná návratová doménová hodnota; `Future<void>` signalizuje doběhnutí této caller metody, nikoli získání použitelné glykémie.

**Postup a větve:** Při null nebo prázdné MAC nastaví požadavek Kroku 1 a vrátí. Dispose starého driveru, vytvoří nový. Nenulové patchInfo rozdělí přesně mezerou, každý token int.parse(radix:16), převede na `List<int>` a předá setPatchInfo. Nastaví running a oba connecting texty s MAC; přihlásí log listener. Awaituje connectDirect, po mounted guardu nastaví BLE i guide výsledek/log a pouze při false running=false. Při true potom awaituje uložení MAC.

**Volající a vazby:** Krok 2: BLE připojení, onPressed jen pokud MAC!=null a !running; to není úplně stejný test jako v metodě, která navíc odmítne prázdný řetězec.

**Vedlejší účinky:** Změny UI a delegované driver/úložné operace podle konkrétního postupu. Nejde o výpočet dávky, klinický výsledek nebo změnu aplikace tímto dokumentačním během.

**Čas a souběh:** Přesné await body a guardy popisuje postup. Není zde vlastní timeout, rušení celé operace nebo generation zámek. Případná UI signalizace nenahrazuje skutečný stav spojení a přijímaných dat.

**Chyby a meze:** Nemá vlastní busy guard, catch, timeout nebo rollback. Dvojitá mezera/okrajová mezera může dát prázdný token a FormatException ještě před connecting UI. Nevynucuje byte rozsah, délku patchInfo nebo MAC formát. UI úspěch předchází zápisu MAC; selhání uložení zde nevytvoří vlastní chybový stav.

**Vlastní vnořené karty:** [`_DebugPageState._l2pGuideConnect.@setState:1`](#symbol-1f6a9c289c346c8a), [`_DebugPageState._l2pGuideConnect.@map:1`](#symbol-8851f536de383e5b), [`_DebugPageState._l2pGuideConnect.@setState:2`](#symbol-9335b16ab62493ac), [`_DebugPageState._l2pGuideConnect.@listen:1`](#symbol-8bdd7eb258fe8f78), [`_DebugPageState._l2pGuideConnect.@listen:1.@setState:1`](#symbol-45e46f604ea9e381), [`_DebugPageState._l2pGuideConnect.@setState:3`](#symbol-9c1c6d7bb1ecfe09).

**Příklad / kontrola — NOT_EXECUTED:** Syntetické patchInfo="01  02" vyrobí prázdný token a int.parse může skončit před nastavením running. Jde o ruční odvození, parser ani BLE nebyly spuštěny.

<a id="symbol-1f6a9c289c346c8a"></a>
## `_DebugPageState._l2pGuideConnect.@setState:1`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:379–379`.

```dart
() => _l2pGuideStatus = 'Nejdřív proveď Krok 1 (NFC scan)'
```

**Úplný očekávaný typový kontrakt:**

```dart
void Function()
```

Aktuální doslovný call-site výřez (komentáře s možnými identifikátory jsou vynechány):

```dart
      setState(() => _l2pGuideStatus = 'Nejdřív proveď Krok 1 (NFC scan)');
```

**Účel:** Vyžádá MAC před průvodcovským připojením.

**Vstupy a typy:** Bez formálních argumentů; vykonává se v rodičovské větvi mac==null nebo mac.isEmpty a mění jen guide status: String.

**Výstup:** Žádný datový návrat v cílovém void slotu; stavové změny popisuje postup.

**Postup a větve:** V null/empty větvi mění pouze guide status na požadavek Kroku 1.

**Volající a vazby:** Vlastní caller _DebugPageState._l2pGuideConnect; přesná vnořená pozice je _DebugPageState._l2pGuideConnect.@setState:1.

**Vedlejší účinky:** Změny příslušných UI polí nebo předání do vnitřního setState; map pouze převádí token. Vlastní runtime tohoto dokumentačního příkladu nebyl proveden.

**Čas a souběh:** Callback je synchronní vůči svému vyvolání. Nezastavuje rozběhnuté driverové operace a sám nezajišťuje čerstvost dat nebo účtový scope.

**Chyby a meze:** Nemá vlastní try/catch, timeout nebo rollback. Guard mounted je pouze tam, kde jej uvádí vlastní nebo rodičovský postup. Chyba čtení měnitelného driver! zde není obecně vyloučena.

**Příklad / kontrola — NOT_EXECUTED:** Syntetický mac=null nevytváří driver a nečistí starý BLE log.

<a id="symbol-8851f536de383e5b"></a>
## `_DebugPageState._l2pGuideConnect.@map:1`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:389–389`.

```dart
(h) => int.parse(h, radix: 16)
```

**Úplný očekávaný typový kontrakt:**

```dart
int Function(String h)
```

Aktuální doslovný call-site výřez (komentáře s možnými identifikátory jsou vynechány):

```dart
        _l2pGuidePatchInfo!.split(' ').map((h) => int.parse(h, radix: 16)).toList(),
```

**Účel:** Převádí jeden textový token patchInfo na int radix 16.

**Vstupy a typy:** Jeden h: String z `List<String>` po split mezery. Výsledek int.parse má typ int.

**Výstup:** int: výsledek parsování jednoho tokenu.

**Postup a větve:** Na každý h:String přímo použije int.parse(h,radix:16). Bez trim, catch, omezení délky tokenu nebo rozsahu byte.

**Volající a vazby:** Vlastní caller _DebugPageState._l2pGuideConnect; přesná vnořená pozice je _DebugPageState._l2pGuideConnect.@map:1.

**Vedlejší účinky:** Změny příslušných UI polí nebo předání do vnitřního setState; map pouze převádí token. Vlastní runtime tohoto dokumentačního příkladu nebyl proveden.

**Čas a souběh:** Callback je synchronní vůči svému vyvolání. Nezastavuje rozběhnuté driverové operace a sám nezajišťuje čerstvost dat nebo účtový scope.

**Chyby a meze:** int.parse může vyhodit FormatException; zdejší callback ji nechytá ani token neopravuje.

**Příklad / kontrola — NOT_EXECUTED:** Syntetický prázdný token z dvojité mezery je neplatný; token "100" může dát 256 bez zdejší byte validace. Nic se nespouštělo.

<a id="symbol-9335b16ab62493ac"></a>
## `_DebugPageState._l2pGuideConnect.@setState:2`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:393–398`.

```dart
() {
```

**Úplný očekávaný typový kontrakt:**

```dart
void Function()
```

Aktuální doslovný call-site výřez (komentáře s možnými identifikátory jsou vynechány):

```dart
    setState(() {
      _l2pBleRunning = true;
      _l2pBleStatus = 'Connecting to $mac...';
      _l2pBleLog = '';
      _l2pGuideStatus = 'Připojování k $mac...';
    });
```

**Účel:** Označí průvodcovské připojování.

**Vstupy a typy:** Bez formálních argumentů. Zachycuje lokální mac: String, který už prošel null/empty guardem; ostatní přiřazení jsou počáteční bool/String hodnoty.

**Výstup:** Žádný datový návrat v cílovém void slotu; stavové změny popisuje postup.

**Postup a větve:** Nastaví running=true, oba statusy s adresou a vymaže BLE log. Tato větev následuje až po případném parsování patchInfo.

**Volající a vazby:** Vlastní caller _DebugPageState._l2pGuideConnect; přesná vnořená pozice je _DebugPageState._l2pGuideConnect.@setState:2.

**Vedlejší účinky:** Změny příslušných UI polí nebo předání do vnitřního setState; map pouze převádí token. Vlastní runtime tohoto dokumentačního příkladu nebyl proveden.

**Čas a souběh:** Callback je synchronní vůči svému vyvolání. Nezastavuje rozběhnuté driverové operace a sám nezajišťuje čerstvost dat nebo účtový scope.

**Chyby a meze:** Nemá vlastní try/catch, timeout nebo rollback. Guard mounted je pouze tam, kde jej uvádí vlastní nebo rodičovský postup. Chyba čtení měnitelného driver! zde není obecně vyloučena.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické neplatné patchInfo zabrání dosažení tohoto callbacku; starý UI running tím nemusí dostat nový výsledek.

<a id="symbol-8bdd7eb258fe8f78"></a>
## `_DebugPageState._l2pGuideConnect.@listen:1`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:400–406`.

```dart
(entry) {
```

**Úplný očekávaný typový kontrakt:**

```dart
void Function(String entry)
```

Aktuální doslovný call-site výřez (komentáře s možnými identifikátory jsou vynechány):

```dart
    _l2pBleDriver!.logStream.listen((entry) {
      if (!mounted) return;
      setState(() {
        _l2pBleLog = _l2pBleDriver!.logHistory.join('\n');
        _l2pBleStatus = _l2pBleDriver!.isConnected ? 'Connected ✅' : _l2pBleStatus;
      });
    });
```

**Účel:** Přijímá logové události průvodcovského driveru.

**Vstupy a typy:** Jeden entry: String ze `Stream<String>` logStream; zdroj jej v těle nepoužívá. Čte mounted a proměnné pole _l2pBleDriver.

**Výstup:** Žádný datový návrat v cílovém void slotu; stavové změny popisuje postup.

**Postup a větve:** Argument entry:String nepoužívá. Při mounted spustí vnitřní setState; subscription se neukládá a callback neověřuje generaci driveru.

**Volající a vazby:** Vlastní caller _DebugPageState._l2pGuideConnect; přesná vnořená pozice je _DebugPageState._l2pGuideConnect.@listen:1.

**Vedlejší účinky:** Změny příslušných UI polí nebo předání do vnitřního setState; map pouze převádí token. Vlastní runtime tohoto dokumentačního příkladu nebyl proveden.

**Čas a souběh:** Callback je synchronní vůči svému vyvolání. Nezastavuje rozběhnuté driverové operace a sám nezajišťuje čerstvost dat nebo účtový scope.

**Chyby a meze:** Nemá vlastní try/catch, timeout nebo rollback. Guard mounted je pouze tam, kde jej uvádí vlastní nebo rodičovský postup. Chyba čtení měnitelného driver! zde není obecně vyloučena.

**Vlastní vnořené karty:** [`_DebugPageState._l2pGuideConnect.@listen:1.@setState:1`](#symbol-45e46f604ea9e381).

**Příklad / kontrola — NOT_EXECUTED:** Syntetická pozdní událost nepoužívá přímo entry; čte historii z aktuálního pole driveru, které mohlo být mezitím vyměněno.

<a id="symbol-45e46f604ea9e381"></a>
## `_DebugPageState._l2pGuideConnect.@listen:1.@setState:1`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:402–405`.

```dart
() {
```

**Úplný očekávaný typový kontrakt:**

```dart
void Function()
```

Aktuální doslovný call-site výřez (komentáře s možnými identifikátory jsou vynechány):

```dart
      setState(() {
        _l2pBleLog = _l2pBleDriver!.logHistory.join('\n');
        _l2pBleStatus = _l2pBleDriver!.isConnected ? 'Connected ✅' : _l2pBleStatus;
      });
```

**Účel:** Obnoví průvodcovský log a pozitivní BLE text.

**Vstupy a typy:** Bez formálních argumentů. Čte současný _l2pBleDriver: Libre2PlusBleDriver?, logHistory: `List<String>` a isConnected: bool, nikoli entry.

**Výstup:** Žádný datový návrat v cílovém void slotu; stavové změny popisuje postup.

**Postup a větve:** Spojí logHistory aktuálního driveru. Při isConnected=true nastaví Connected ✅, při false ponechá dosavadní BLE status. Guide status tento callback nemění.

**Volající a vazby:** Vlastní caller _DebugPageState._l2pGuideConnect; přesná vnořená pozice je _DebugPageState._l2pGuideConnect.@listen:1.@setState:1.

**Vedlejší účinky:** Změny příslušných UI polí nebo předání do vnitřního setState; map pouze převádí token. Vlastní runtime tohoto dokumentačního příkladu nebyl proveden.

**Čas a souběh:** Callback je synchronní vůči svému vyvolání. Nezastavuje rozběhnuté driverové operace a sám nezajišťuje čerstvost dat nebo účtový scope.

**Chyby a meze:** Nemá vlastní try/catch, timeout nebo rollback. Guard mounted je pouze tam, kde jej uvádí vlastní nebo rodičovský postup. Chyba čtení měnitelného driver! zde není obecně vyloučena.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické driver.isConnected=false neodstraní starý úspěšný guide status ani samo nezmění BLE text na chybu.

<a id="symbol-9c1c6d7bb1ecfe09"></a>
## `_DebugPageState._l2pGuideConnect.@setState:3`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:411–416`.

```dart
() {
```

**Úplný očekávaný typový kontrakt:**

```dart
void Function()
```

Aktuální doslovný call-site výřez (komentáře s možnými identifikátory jsou vynechány):

```dart
    setState(() {
      _l2pBleStatus = ok ? 'Connected ✅' : 'Connect failed';
      _l2pBleLog = _l2pBleDriver!.logHistory.join('\n');
      _l2pGuideStatus = ok ? 'BLE připojeno ✅' : 'BLE připojení selhalo ❌';
      if (!ok) _l2pBleRunning = false;
    });
```

**Účel:** Promítá bool návrat průvodcovského připojení.

**Vstupy a typy:** Bez formálních argumentů. Zachycuje ok: bool z await connectDirect a čte logHistory: `List<String>` aktuálního nullable driverového pole.

**Výstup:** Žádný datový návrat v cílovém void slotu; stavové změny popisuje postup.

**Postup a větve:** Nastaví BLE i guide success/failure text a log; při false vypne running. Uložení MAC následuje až potom při true.

**Volající a vazby:** Vlastní caller _DebugPageState._l2pGuideConnect; přesná vnořená pozice je _DebugPageState._l2pGuideConnect.@setState:3.

**Vedlejší účinky:** Změny příslušných UI polí nebo předání do vnitřního setState; map pouze převádí token. Vlastní runtime tohoto dokumentačního příkladu nebyl proveden.

**Čas a souběh:** Callback je synchronní vůči svému vyvolání. Nezastavuje rozběhnuté driverové operace a sám nezajišťuje čerstvost dat nebo účtový scope.

**Chyby a meze:** Nemá vlastní try/catch, timeout nebo rollback. Guard mounted je pouze tam, kde jej uvádí vlastní nebo rodičovský postup. Chyba čtení měnitelného driver! zde není obecně vyloučena.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické ok=true nastaví úspěšné UI ještě před await uložení MAC; pozdější chyba úložiště nemá v metodě vlastní catch.

<a id="symbol-bd2ea6f8e5111570"></a>
## `_DebugPageState._disconnectL2pBle`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:426–435`.

```dart
Future<void> _disconnectL2pBle() async {
```

**Účel:** Odpojuje diagnostický Libre 2 Plus driver a obnovuje stav/log.

**Vstupy a typy:** Bez argumentů. Nullable _l2pBleDriver, jeho logHistory a mounted.

**Výstup:** Žádná návratová doménová hodnota; `Future<void>` signalizuje doběhnutí této caller metody, nikoli získání použitelné glykémie.

**Postup a větve:** Awaituje _l2pBleDriver?.disconnect(). Při mounted nastaví running=false, Disconnected a log z _l2pBleDriver!.logHistory. Pole driveru ani guide data nemaže.

**Volající a vazby:** Disconnect v samostatné Libre 2 Plus BLE sekci je viditelný při running. Lifecycle stránky má vlastní dispose jen jako kontext.

**Vedlejší účinky:** Změny UI a delegované driver/úložné operace podle konkrétního postupu. Nejde o výpočet dávky, klinický výsledek nebo změnu aplikace tímto dokumentačním během.

**Čas a souběh:** Přesné await body a guardy popisuje postup. Není zde vlastní timeout, rušení celé operace nebo generation zámek. Případná UI signalizace nenahrazuje skutečný stav spojení a přijímaných dat.

**Chyby a meze:** Nullable await sám nechrání pozdější non-null assertion. Při null driveru a mounted může čtení driver! selhat uvnitř setState poté, co již přiřadilo running/status. Není catch, finally ani rollback. Popis není zjištěný incident na zařízení.

**Vlastní vnořené karty:** [`_DebugPageState._disconnectL2pBle.@setState:1`](#symbol-08e2b91aaeaeeceb).

**Příklad / kontrola — NOT_EXECUTED:** Syntetické mounted=true a driver=null projde nullable await, ale nenulové čtení logHistory není pro tento stav bezpečně obslouženo; nic se nevykonávalo.

<a id="symbol-08e2b91aaeaeeceb"></a>
## `_DebugPageState._disconnectL2pBle.@setState:1`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:429–433`.

```dart
() {
```

**Úplný očekávaný typový kontrakt:**

```dart
void Function()
```

Aktuální doslovný call-site výřez (komentáře s možnými identifikátory jsou vynechány):

```dart
      setState(() {
        _l2pBleRunning = false;
        _l2pBleStatus = 'Disconnected';
        _l2pBleLog = _l2pBleDriver!.logHistory.join('\n');
      });
```

**Účel:** Promítá dokončení Libre 2 Plus odpojení do panelu.

**Vstupy a typy:** Bez formálních argumentů. Čte aktuální _l2pBleDriver: Libre2PlusBleDriver? přes non-null assertion a jeho logHistory: `List<String>`.

**Výstup:** Žádný datový návrat v cílovém void slotu; stavové změny popisuje postup.

**Postup a větve:** Nastaví running=false, Disconnected a pak čte driver!.logHistory. Neuklízí guide UID/MAC/patchInfo.

**Volající a vazby:** Vlastní caller _DebugPageState._disconnectL2pBle; přesná vnořená pozice je _DebugPageState._disconnectL2pBle.@setState:1.

**Vedlejší účinky:** Změny příslušných UI polí nebo předání do vnitřního setState; map pouze převádí token. Vlastní runtime tohoto dokumentačního příkladu nebyl proveden.

**Čas a souběh:** Callback je synchronní vůči svému vyvolání. Nezastavuje rozběhnuté driverové operace a sám nezajišťuje čerstvost dat nebo účtový scope.

**Chyby a meze:** Nemá vlastní try/catch, timeout nebo rollback. Guard mounted je pouze tam, kde jej uvádí vlastní nebo rodičovský postup. Chyba čtení měnitelného driver! zde není obecně vyloučena.

**Příklad / kontrola — NOT_EXECUTED:** Syntetický driver=null může selhat až na čtení logHistory po dvou přiřazeních; nejedná se o ověřený incident.

<a id="symbol-fb2dada2a139be6f"></a>
## `_DebugPageState._testL2pDecrypt`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:438–447`.

```dart
void _testL2pDecrypt() {
```

**Účel:** Deleguje existující offline sestavovací/dešifrovací diagnostiku a obnoví její textový log.

**Vstupy a typy:** Bez argumentů. Použije existující _l2pBleDriver nebo vytvoří nový.

**Výstup:** Žádná návratová doménová hodnota; synchronní void delegace a případná obnova logu.

**Postup a větve:** Operátorem ??= doplní driver, zavolá testAssembleAndDecrypt a teprve potom při mounted přepíše _l2pBleLog z logHistory. Neawaituje Bluetooth operaci a sám nevytváří glykémii.

**Volající a vazby:** Tlačítko Test 46B Offline má ve zdejším call-site callback bez podmínky running. Vlastní výpočet již patří referenci driveru, zde se znovu neprovádí.

**Vedlejší účinky:** Změny UI a delegované driver/úložné operace podle konkrétního postupu. Nejde o výpočet dávky, klinický výsledek nebo změnu aplikace tímto dokumentačním během.

**Čas a souběh:** Přesné await body a guardy popisuje postup. Není zde vlastní timeout, rušení celé operace nebo generation zámek. Případná UI signalizace nenahrazuje skutečný stav spojení a přijímaných dat.

**Chyby a meze:** Není zde catch, návrat výsledku testu ani kontrola připojení. Volaná metoda může měnit své diagnostické struktury. Pevné ukázkové pakety a nativní kryptografické jádro se do tohoto balíku nekopírují a nejsou nově schválené.

**Vlastní vnořené karty:** [`_DebugPageState._testL2pDecrypt.@setState:1`](#symbol-734fb19431701723).

**Příklad / kontrola — NOT_EXECUTED:** Syntetická nulová instance driveru se před delegací vytvoří. Obnova logu pak neznamená validované měření ani nový kryptografický test tohoto dokumentačního běhu.

<a id="symbol-734fb19431701723"></a>
## `_DebugPageState._testL2pDecrypt.@setState:1`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:443–445`.

```dart
() {
```

**Úplný očekávaný typový kontrakt:**

```dart
void Function()
```

Aktuální doslovný call-site výřez (komentáře s možnými identifikátory jsou vynechány):

```dart
      setState(() {
        _l2pBleLog = _l2pBleDriver!.logHistory.join('\n');
      });
```

**Účel:** Zpřístupní historii po delegovaném offline testu.

**Vstupy a typy:** Bez formálních argumentů. Čte _l2pBleDriver: Libre2PlusBleDriver? doplněný rodičem a jeho logHistory: `List<String>` po delegovaném testu.

**Výstup:** Žádný datový návrat v cílovém void slotu; stavové změny popisuje postup.

**Postup a větve:** Při mounted zkopíruje celý logHistory do _l2pBleLog. Nemění running nebo guide údaje.

**Volající a vazby:** Vlastní caller _DebugPageState._testL2pDecrypt; přesná vnořená pozice je _DebugPageState._testL2pDecrypt.@setState:1.

**Vedlejší účinky:** Změny příslušných UI polí nebo předání do vnitřního setState; map pouze převádí token. Vlastní runtime tohoto dokumentačního příkladu nebyl proveden.

**Čas a souběh:** Callback je synchronní vůči svému vyvolání. Nezastavuje rozběhnuté driverové operace a sám nezajišťuje čerstvost dat nebo účtový scope.

**Chyby a meze:** Nemá vlastní try/catch, timeout nebo rollback. Guard mounted je pouze tam, kde jej uvádí vlastní nebo rodičovský postup. Chyba čtení měnitelného driver! zde není obecně vyloučena.

**Příklad / kontrola — NOT_EXECUTED:** Synteticky existující dlouhý log zůstává součástí výpisu; callback sám nevrací bool platnosti dešifrování.

<a id="symbol-78c861cb9db5e4de"></a>
## `_DebugPageState._connectL2pDirect.@setState:3`

**Umístění:** `mobile/lib/presentation/pages/debug/debug_page.dart:289–293`.

```dart
() {
```

**Úplný očekávaný typový kontrakt:**

```dart
void Function()
```

Aktuální doslovný call-site výřez (komentáře s možnými identifikátory jsou vynechány):

```dart
    setState(() {
      _l2pBleStatus = ok ? 'Connected ✅' : 'Connect failed';
      _l2pBleLog = _l2pBleDriver!.logHistory.join('\n');
      if (!ok) _l2pBleRunning = false;
    });
```

**Účel:** Promítne návrat connectDirect do přímého panelu.

**Vstupy a typy:** Bez formálních argumentů. Zachycuje ok: bool z await connectDirect a čte současný _l2pBleDriver: Libre2PlusBleDriver? s logHistory: `List<String>`.

**Výstup:** Žádný datový návrat v cílovém void slotu; stavové změny popisuje postup.

**Postup a větve:** Nastaví Connected ✅ nebo Connect failed, obnoví log a jen při !ok nastaví running=false.

**Volající a vazby:** Vlastní caller _DebugPageState._connectL2pDirect; přesná vnořená pozice je _DebugPageState._connectL2pDirect.@setState:3.

**Vedlejší účinky:** Změny příslušných UI polí nebo předání do vnitřního setState; map pouze převádí token. Vlastní runtime tohoto dokumentačního příkladu nebyl proveden.

**Čas a souběh:** Callback je synchronní vůči svému vyvolání. Nezastavuje rozběhnuté driverové operace a sám nezajišťuje čerstvost dat nebo účtový scope.

**Chyby a meze:** Nemá vlastní try/catch, timeout nebo rollback. Guard mounted je pouze tam, kde jej uvádí vlastní nebo rodičovský postup. Chyba čtení měnitelného driver! zde není obecně vyloučena.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické ok=true zachová running=true; true je driverový návrat, nikoli doklad přijímané glykémie.
