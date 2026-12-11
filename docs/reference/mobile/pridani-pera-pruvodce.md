# Přidání pera: úplná reference průvodce

[Technika](../../technika/pridani-pera-pruvodce.md) · [Uživatelský postup](../../uzivatel/inzulin-a-pera.md#přidat-pero)

Reference popisuje 89 definic v osmi oblastech a propojuje 58 anonymních funkcí s jejich událostmi. Dva již dříve přijaté pomocné symboly pro důvody doporučení zůstávají uvedené jako kontext. Výklad je zkontrolovaný podle celého aktuálního zdroje; aplikace ani telefon nebyly spuštěny. Původní inventurní signatura se zachovává v pracovní evidenci, níže je navíc přesná hlavička bez úvodních komentářů.

<a id="symbol-51fa40094b5e38c3"></a>
## applyAutoPrimeForFirstImport

`SYMBOL-51fa40094b5e38c3` · řádky 35–60 · function

```dart
Future<List<AutoPrimeMarked>> applyAutoPrimeForFirstImport({
  required InsulinDoseDao dao,
  required UserSettingsService settings,
  required String penSerial,
  required PenAutoPrimeSettings rule,
  required List<InsulinDose> inserted,
})
```

**Účel:** Uloží zvolené automatické prostřiky a použije je na první nové dávky.

**Vstupy a jednotky:** DAO, UserSettingsService, sériové ID pera, pravidlo PenAutoPrimeSettings a seznam již vložených InsulinDose.

**Výsledek:** `Future<List<AutoPrimeMarked>>`. Prázdný seznam při vypnutém pravidle, prázdném sériovém ID, chybějících nových dávkách nebo zachycené chybě.

**Postup a větvení:** Vstupní guardy, pak await setPenAutoPrimeSettings a applyAutoPrimeAfterScan nad inserted.

**Účinky:** Nastavení v úložišti a případné změny isPrime přes callee.

**Chyby a meze:** Zachycená chyba vrací prázdný seznam i po možné dílčí změně. Tento seznam tedy nedokládá nulové účinky. Funkce nepotvrzuje klinickou správnost klasifikace.

**Volající:** _importDosesWithSelectedType před spuštěním sync.

**Čas a souběh:** Sekvenční zápis pravidla před klasifikací; bez vlastní transakce nebo per-account snapshotu.

<a id="symbol-82f22780f64d88a3"></a>
## undoWholeAutoPrimeImport

`SYMBOL-82f22780f64d88a3` · řádky 62–78 · function

```dart
Future<int> undoWholeAutoPrimeImport(
  List<AutoPrimeMarked> marks, {
  required Future<bool> Function(AutoPrimeMarked mark) undo,
})
```

**Účel:** Zkusí vrátit každé označení prostřiku z prvního importu.

**Vstupy a jednotky:** Seznam AutoPrimeMarked a asynchronní callback undo, který vrací bool.

**Výsledek:** `Future<int>` počet true výsledků.

**Postup a větvení:** Projde značky v pořadí a na každý undo počká. Výsledek true zvýší počet; výjimku zaloguje a pokračuje další značkou.

**Účinky:** Účinky určuje undo; typicky isPrime a následný sync.

**Chyby a meze:** Nulový či částečný výsledek nevyhazuje. Nevrací import dávek jako takový a neprovádí rollback všech označení najednou.

**Volající:** _undoAllAutoPrimes předává undoAutoPrimeAndResync.

**Čas a souběh:** Sekvenční operace, každá může mít vlastní dílčí přenos nebo chybu.

<a id="symbol-55f2ec474ac83826"></a>
## AddPenWizardPage

`SYMBOL-55f2ec474ac83826` · řádky 96–122 · class

```dart
class AddPenWizardPage extends StatefulWidget
```

**Účel:** Vstupní pětidílný průvodce přidáním konfigurace a volitelným importem.

**Vstupy a jednotky:** Nepovinný key, initialPenId, initialDoses a initialModelRaw.

**Výsledek:** StatefulWidget AddPenWizardPage.

**Postup a větvení:** Založí stav průvodce. Konstruktor předává počáteční data; import již načtených dávek se nabízí pouze při neprázdném seznamu dávek.

**Účinky:** Konfigurace a dávky se ukládají v různých akcích state.

**Chyby a meze:** Samotný initialPenId nevynucuje import již načteného seznamu. Konstrukce widgetu nečte NFC ani nezapisuje dávku.

**Volající:** InsulinPensPage a dva vstupy z pen_scan_helper.

**Čas a souběh:** Vlastní state po dobu route; bez generačního hlídání účtu v tomto widgetu.

<a id="symbol-7666f76ec7df1559"></a>
## AddPenWizardPage.new

`SYMBOL-7666f76ec7df1559` · řádky 99–104 · constructor

```dart
const AddPenWizardPage({
    super.key,
    this.initialPenId,
    this.initialDoses,
    this.initialModelRaw,
  })
```

**Účel:** Předá nepovinný snímek dříve načteného neznámého pera.

**Vstupy a jednotky:** Nepovinné sériové ID a diagnostický model typu String?, seznam `List<InsulinDose>?` a key.

**Výsledek:** Const AddPenWizardPage.

**Postup a větvení:** Pouze přiřadí tři final argumenty.

**Účinky:** Žádná persistence nebo NFC v konstruktoru.

**Chyby a meze:** Neověřuje shodu sériového ID všech předaných dávek ani původ účtu.

**Volající:** Přímé přidání bez argumentů a volající po skenu neznámého pera, který předává kopii seznamu.

**Čas a souběh:** Seznam se předává jako objekt. Volající po skenu neznámého pera jej kopíruje; konstruktor další kopii nevytváří.

<a id="symbol-e1e9caaae15c07e1"></a>
## AddPenWizardPage.createState

`SYMBOL-e1e9caaae15c07e1` · řádky 120–121 · method

```dart
State<AddPenWizardPage> createState()
```

**Účel:** Vytvoří lokální stav průvodce.

**Vstupy a jednotky:** Widgetové argumenty.

**Výsledek:** _AddPenWizardPageState.

**Postup a větvení:** Nová instance s vlastními controllery a výchozími hodnotami.

**Účinky:** Načítání zařízení zde neprobíhá.

**Chyby a meze:** Žádné automatické obnovení starého rozpracovaného průchodu.

**Volající:** Flutter createState.

**Čas a souběh:** Počáteční data se použijí později v initState.

<a id="symbol-365b62c701567373"></a>
## _AddPenWizardPageState

`SYMBOL-365b62c701567373` · řádky 124–1536 · class

```dart
class _AddPenWizardPageState extends State<AddPenWizardPage>
```

**Účel:** Vlastní pět kroků, sken, import, draft a dokončení pera.

**Vstupy a jednotky:** Controllery, název, typ, podtyp, barva, model, nepovinná data z předchozího skenu a služby GetIt.

**Výsledek:** Widgetový strom a asynchronní průchod.

**Postup a větvení:** State drží 29 vlastních polí; celý soubor 32 včetně tří argumentů widgetu. Krok 0, prázdný typ, blue, scan flags a počty; náplň zapnutá a 300/300/50 U, jehla vypnutá/4, prostřik vypnutý.

**Účinky:** Může ukládat dávky před konfigurací a spouštět samostatné návaznosti.

**Chyby a meze:** Křížek a systémový návrat nevracejí všechny již provedené kroky. Průvodce nemá společnou transakci pro celý průchod. Chybu NFC při skenu převede nejprve přes `textChybyNfcPera` (chybějící nebo vypnuté NFC česky s radou); když helper text nevrátí, ponechá text driveru, jinak „Pero nenalezeno“ nebo „Chyba NFC“.

**Volající:** AddPenWizardPage.createState.

**Čas a souběh:** Brány _scanning, _finishing, _autoPrimeUndoing a _recommendingThreshold chrání různé operace. Nemají společný generační identifikátor požadavku.

<a id="symbol-e2ce3421c0020c5e"></a>
## _AddPenWizardPageState.initState

`SYMBOL-e2ce3421c0020c5e` · řádky 169–181 · method

```dart
void initState()
```

**Účel:** Převezme sériové ID a diagnostický model z předchozího skenu a odhadne model pera.

**Vstupy a jednotky:** initialPenId, initialModelRaw a množství z initialDoses; při chybějícím seznamu použije prázdný seznam.

**Výsledek:** void; _scannedPenId,_modelRaw,_penModel.

**Postup a větvení:** Po super přiřadí argumenty a zavolá NovoPen6NfcDriver.detectModel.

**Účinky:** Pouze lokální state; bez NFC.

**Chyby a meze:** Detekce modelu je heuristika callee, nikoli nový doklad podporovaného zařízení.

**Volající:** Flutter initState.

**Čas a souběh:** Jednorázový snímek počátečních argumentů, bez didUpdateWidget.

<a id="symbol-15aeea2ec7002950"></a>
## _AddPenWizardPageState._insulinNameForDose

`SYMBOL-15aeea2ec7002950` · řádky 183–187 · method

```dart
String _insulinNameForDose(String insulinType, String penName)
```

**Účel:** Vybere insulinName pro označení typu importovaných dávek.

**Vstupy a jednotky:** insulinType a penName.

**Výsledek:** Pro rapid vrací penName, pro long vrací Bazální a pro ostatní hodnoty Smíšený.

**Postup a větvení:** Dvě přesné rovnosti a fallback.

**Účinky:** Čistý text, žádný serverový výpočet.

**Chyby a meze:** Neznámý či prázdný typ také vrátí Smíšený. Funkce neověřuje skutečný obsah pera.

**Volající:** Konstrukce dávek se zvoleným typem a pozdější serverové mapování podtypu při dokončení.

**Čas a souběh:** Synchronní snímek vstupů.

<a id="symbol-50db3c553f0c95f8"></a>
## _AddPenWizardPageState.dispose

`SYMBOL-50db3c553f0c95f8` · řádky 189–201 · method

```dart
void dispose()
```

**Účel:** Při odchodu zruší případné čtení a uvolní controllery.

**Vstupy a jednotky:** Příznak _scanning, případný _driver a pět TextEditingController.

**Výsledek:** void.

**Postup a větvení:** Při probíhajícím čtení požádá dostupný driver o cancelScan bez čekání na dokončení. Uvolní pět controllerů a zavolá super.dispose.

**Účinky:** Žádost o nativní cancel může následovat, ne undo již vložených dávek.

**Chyby a meze:** Není await cancel ani rollback importu, skladů nebo už uložené konfigurace.

**Volající:** Flutter dispose při zavření route.

**Čas a souběh:** Import a síťové kroky mohou pokračovat po dispose. Jen některé pozdější změny UI kontrolují mounted.

<a id="symbol-0367b86b910e9119"></a>
## _AddPenWizardPageState._canGoNext

`SYMBOL-0367b86b910e9119` · řádky 203–246 · getter

```dart
bool get _canGoNext
```

**Účel:** Rozhodne, zda lze tlačítkem Další opustit současný krok.

**Vstupy a jednotky:** Současný krok, texty, typ, podtyp, barva a přepínače hlídání.

**Výsledek:** bool.

**Postup a větvení:** Krok 0 vyžaduje neprázdný oříznutý název. Krok 1 vyžaduje typ a u rapid také nenulový podtyp. Krok 2 vyžaduje neprázdnou barvu. Krok 3 při zapnuté náplni odmítá neparsovatelnou či nekladnou plnou kapacitu a zůstatek, zůstatek nad kapacitou a neprázdný neparsovatelný nebo záporný práh. Zapnutá jehla vyžaduje kladné celé číslo. Krok 4 vrací true; jiné indexy false.

**Účinky:** Pouze parsuje texty, přičemž čárku převádí na tečku. Nic neukládá.

**Chyby a meze:** Neověřuje isFinite, horní mez prahu vůči kapacitě ani limit jehly 30. Dokončení předchozí kroky znovu nevaliduje. Odmítací podmínky proto nejsou obecnou validací konečných čísel.

**Volající:** _buildNavButtons pro kroky 0 až 3.

**Čas a souběh:** Synchronně při build; uložení může použít jiné pozdější hodnoty.

<a id="symbol-18da3b5bb2c6a984"></a>
## _AddPenWizardPageState._next

`SYMBOL-18da3b5bb2c6a984` · řádky 248–252 · method

```dart
void _next()
```

**Účel:** Posune index kroku dopředu nejvýše na 4.

**Vstupy a jednotky:** _currentStep.

**Výsledek:** void.

**Postup a větvení:** Při indexu menším než 4 zavolá setState a zvýší index o jedna.

**Účinky:** Jen navigační state.

**Chyby a meze:** Sama neověří _canGoNext; to dělá sestavení tlačítka. Neresetuje již uložený scan/import výsledek.

**Volající:** Tlačítko Další v navigační liště.

**Čas a souběh:** Synchronní; návrat ke změně typu nepřepíše dříve vložené dávky.

<a id="symbol-30963092ffadbe28"></a>
## _AddPenWizardPageState._next.@setState:1

`SYMBOL-30963092ffadbe28` · řádky 250–250 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.navigation.next-state`.

**Účel:** Zvýší číslo kroku.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** _currentStep++.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Validaci sama nedělá; neresetuje hotový import.

**Volající:** _AddPenWizardPageState._next v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-07bba6ffa8f50a6e"></a>
## _AddPenWizardPageState._back

`SYMBOL-07bba6ffa8f50a6e` · řádky 254–258 · method

```dart
void _back()
```

**Účel:** Posune index kroku zpět nejméně na 0.

**Vstupy a jednotky:** _currentStep.

**Výsledek:** void.

**Postup a větvení:** Při indexu větším než 0 zavolá setState a sníží index o jedna.

**Účinky:** Pouze navigační state.

**Chyby a meze:** Nevrací dávky, označení prostřiků ani scanDone. Skryté tlačítko při scanning je pouze UI brána.

**Volající:** Tlačítko Zpět v navigační liště.

**Čas a souběh:** Hodnoty draftu přetrvávají mezi kroky.

<a id="symbol-7ca4b32f9bb7b679"></a>
## _AddPenWizardPageState._back.@setState:1

`SYMBOL-7ca4b32f9bb7b679` · řádky 256–256 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.navigation.back-state`.

**Účel:** Sníží číslo kroku.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** _currentStep--.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Nevrací dříve vložené dávky nebo scanDone.

**Volající:** _AddPenWizardPageState._back v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-16072631998095cf"></a>
## _AddPenWizardPageState._startScan

`SYMBOL-16072631998095cf` · řádky 260–394 · method

```dart
Future<void> _startScan()
```

**Účel:** Provede nový NFC pokus a poté import se zvoleným typem.

**Vstupy a jednotky:** PenScanGate, driver, současný rozpracovaný formulář a služby GetIt.

**Výsledek:** `Future<void>`; scan/error/count/model state.

**Postup a větvení:** Odmítnutí tryBegin nastaví scanDone a chybu. Při získání brány resetuje příznaky a získá driver. Vnitřní try/finally uvolní bránu po readDoses. Po kontrole mounted převezme model a uloží neúplné záznamy; známé dávky předá společnému importu. Platné sériové ID bez známých dávek je samostatná úspěšná větev. Ostatní výsledky zobrazí jako chybu; chybějící nebo vypnuté NFC a nespuštěnou čtečku česky přes [`textChybyNfcPera`](pero-texty.md#symbol-e7bf6070694e28cf) (současný kód repozitáře, `1d4fc0e26`). Výsledek s chybou nic neimportuje ani neukládá neúplné záznamy.

**Účinky:** NFC pouze při skutečném běhu aplikace, zápis unknownstore a následné dávky přes helper; v tomto auditu nic spuštěno.

**Chyby a meze:** Konstrukce driveru nebo získání služby GetIt může selhat před vnitřním try/finally a ponechat získanou bránu. Importní chyba může nastat po dílčích zápisech. Počet neúplných záznamů je délka vstupního seznamu, nikoli počet nových zápisů úložiště.

**Volající:** Zahájit skenování a opakování pokusu bez předaných dávek.

**Čas a souběh:** Brána se uvolní po nativním čtení, ještě před importem. UI má vlastní příznak _scanning. Křížek zůstává dostupný; mounted nevrací již provedené zápisy.

<a id="symbol-638cd031af10abb5"></a>
## _AddPenWizardPageState._startScan.@setState:1

`SYMBOL-638cd031af10abb5` · řádky 265–270 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.scan.gate-rejected-state`.

**Účel:** Zobrazí důvod odmítnuté brány čtení.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** Nastaví scanDone=true a scanError podle remainingPause>0: zaokrouhlí ms nahoru na sekundy; jinak alreadyRunning.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Bránu nezískala, proto ji nesmí endovat; toto scanDone později dovolí Hotovo i bez čtení.

**Volající:** _AddPenWizardPageState._startScan v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-2ac8990e85593310"></a>
## _AddPenWizardPageState._startScan.@setState:2

`SYMBOL-2ac8990e85593310` · řádky 273–281 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.scan.begin-state`.

**Účel:** Přepne průvodce do nového pokusu.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** Scanning=true,done=false,error=null,new/duplicates/unknown=0,transferring=false.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Sama nemaže starý serial, model nebo seznam automatických prostřiků.

**Volající:** _AddPenWizardPageState._startScan v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-80d76bead81d06cf"></a>
## _AddPenWizardPageState._startScan.@onTransferStarted:1

`SYMBOL-80d76bead81d06cf` · řádky 291–293 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.scan.transfer-started`.

**Účel:** Přizná přechod od přikládání k přenosu.

**Vstupy a jednotky:** Bez parametrů zdriveru.

**Výsledek:** void.

**Postup a větvení:** Pokud mounted, setState transferring=true.

**Účinky:** UI stav.

**Chyby a meze:** Není doklad dokončení přenosu, importu nebo potvrzení serveru.

**Volající:** _AddPenWizardPageState._startScan v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Callback během await readDoses.

<a id="symbol-3da9baa3804746dc"></a>
## _AddPenWizardPageState._startScan.@onTransferStarted:1.@setState:1

`SYMBOL-3da9baa3804746dc` · řádky 292–292 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.scan.transfer-commit`.

**Účel:** Nastaví příznak probíhajícího přenosu.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** _transferring=true.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Pouze pracovní UI stav; žádný samostatný save nebo serverové potvrzení.

**Volající:** _AddPenWizardPageState._startScan.@onTransferStarted:1 v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-a08dcb2dd03c5b0c"></a>
## _AddPenWizardPageState._startScan.@map:1

`SYMBOL-a08dcb2dd03c5b0c` · řádky 309–309 · callback

```dart
(d)
```

Stabilní role: `add-pen-wizard.scan.model-amount-map`.

**Účel:** Poskytne množství pro heuristiku detekce modelu.

**Vstupy a jednotky:** InsulinDose d.

**Výsledek:** double amount v U.

**Postup a větvení:** Vrátí d.amount.

**Účinky:** Bez změny dávky.

**Chyby a meze:** Hodnota se zde nezaokrouhluje ani nevaliduje.

**Volající:** _AddPenWizardPageState._startScan v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní lazy map pro detectModel.

<a id="symbol-e79105e6686f13cf"></a>
## _AddPenWizardPageState._startScan.@setState:3

`SYMBOL-e79105e6686f13cf` · řádky 331–338 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.scan.import-success-state`.

**Účel:** Uloží výsledek importu ze skutečného čtení.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** Scanning/transferring=false,done=true,newCount,dupCount,unknown.length.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Unknown délka není počet právě přidaných úložiště neúplných záznamů řádků; counts nejsou potvrzení serveru.

**Volající:** _AddPenWizardPageState._startScan v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-c02d77f994acacfe"></a>
## _AddPenWizardPageState._startScan.@setState:4

`SYMBOL-c02d77f994acacfe` · řádky 342–349 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.scan.identity-only-success-state`.

**Účel:** Zobrazí úspěšný serial bez známých dávek.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** Scanning/transferring=false,done=true,new=duplicate=0,unknown.length.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Nula nových neznamená, že inzulin nebyl podán; unknown mohou existovat.

**Volající:** _AddPenWizardPageState._startScan v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-43a4daa073029501"></a>
## _AddPenWizardPageState._startScan.@setState:5

`SYMBOL-43a4daa073029501` · řádky 353–367 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.scan.driver-error-state`.

**Účel:** Převede neúspěšný výsledek driveru na chybu skenu.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** Scanning/transferring=false,done=true; PEN_ENDED používá specializovaný text, potom text z `textChybyNfcPera` pro `NFC_UNAVAILABLE`, `NFC_DISABLED` a `INIT_ERROR`, jinak scan.error nebo Pero nenalezeno. Převod kódů je jen v současném kódu repozitáře; APK 1.41.0+55 ukazovalo scan.error přímo, například „INIT_ERROR: NFC not available“.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** ScanDone zde znamená konec pokusu, ne úspěch. Hotovo zůstává dostupné.

**Volající:** _AddPenWizardPageState._startScan v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-953054d80c91f03f"></a>
## _AddPenWizardPageState._startScan.@setState:6

`SYMBOL-953054d80c91f03f` · řádky 371–382 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.scan.platform-error-state`.

**Účel:** Ukáže chybu platformního volání.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** Scanning/transferring=false,done=true; error=`textChybyNfcPera(e.code, e.message)`, jinak e.message nebo Chyba NFC. Driver platformní výjimky kanálu čtení zachytává sám, proto kódy NFC běžně přicházejí cestou předchozí karty.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Pokud už se před chybou něco uložilo, UI tuto skutečnost nevrací zpět.

**Volající:** _AddPenWizardPageState._startScan v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-83ffe4d03d1bc613"></a>
## _AddPenWizardPageState._startScan.@setState:7

`SYMBOL-83ffe4d03d1bc613` · řádky 386–391 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.scan.other-error-state`.

**Účel:** Ukáže obecnou chybu čtení nebo následků.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** Scanning/transferring=false,done=true,error=Chyba: e.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Výjimka může být až po dílčím importu; neznamená nulový počet zapsaných řádků.

**Volající:** _AddPenWizardPageState._startScan v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-cb86d05da54ebdff"></a>
## _AddPenWizardPageState._importSeededDoses

`SYMBOL-cb86d05da54ebdff` · řádky 396–429 · method

```dart
Future<void> _importSeededDoses()
```

**Účel:** Naimportuje předané dávky bez nového NFC čtení.

**Vstupy a jednotky:** Seznam initialDoses a současný typ a název ve formuláři.

**Výsledek:** `Future<void>`; počet nových/duplicit nebo scanError.

**Postup a větvení:** Při null nebo prázdném seznamu skončí. Jinak nastaví probíhající import, zruší scanDone a chybu a vynuluje počty. Počká na společný import a při mounted zobrazí výsledek; chybu zachytí a při mounted zobrazí.

**Účinky:** Místní dávky a samostatné návaznosti společného importu.

**Chyby a meze:** Nemá vstupní kontrolu _scanning ani PenScanGate. UI skryje tlačítko až po překreslení. Sériové ID pochází z initState; shodu všech předaných dávek neověřuje.

**Volající:** Uložit dávky (počet) a opakování při neprázdném předaném seznamu.

**Čas a souběh:** Neprovádí nový NFC read ani haptiku. Dispose při _scanning žádá zrušení případného driveru, ale při této cestě driver nemusí existovat.

<a id="symbol-f7981cb899eb9c04"></a>
## _AddPenWizardPageState._importSeededDoses.@setState:1

`SYMBOL-f7981cb899eb9c04` · řádky 404–410 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.seed.begin-state`.

**Účel:** Zahájí import již předaných dávek.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** Scanning=true,done=false,error=null,new=duplicate=0.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Neprovádí nový PenScanGate ani NFC. Nečistí všechny starší příznaky jako live scan.

**Volající:** _AddPenWizardPageState._importSeededDoses v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-e0c4c3670dbd2fb7"></a>
## _AddPenWizardPageState._importSeededDoses.@setState:2

`SYMBOL-e0c4c3670dbd2fb7` · řádky 414–419 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.seed.success-state`.

**Účel:** Zapíše počty z předaného importu.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** Scanning=false,done=true,newCount,dupCount.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Počty znamenají místní vložení/duplikáty, ne serverové přijetí.

**Volající:** _AddPenWizardPageState._importSeededDoses v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-7f3eeed5bdf826a6"></a>
## _AddPenWizardPageState._importSeededDoses.@setState:3

`SYMBOL-7f3eeed5bdf826a6` · řádky 422–426 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.seed.error-state`.

**Účel:** Ukáže selhání importu předaných záznamů.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** Scanning=false,done=true,error=Chyba: e.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Dříve uložené řádky se nevracejí; retry opakuje import se sdílenou deduplikací.

**Volající:** _AddPenWizardPageState._importSeededDoses v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-00336f4766105ceb"></a>
## _AddPenWizardPageState._importDosesWithSelectedType

`SYMBOL-00336f4766105ceb` · řádky 431–565 · method

```dart
Future<(int, int)> _importDosesWithSelectedType(
    List<InsulinDose> doses,
  )
```

**Účel:** Přerazítkuje importované dávky vybraným typem a spustí následné evidence.

**Vstupy a jednotky:** Seznam InsulinDose, DAO, aktuální účet a současný typ, podtyp, název, sériové ID a pravidlo prostřiku.

**Výsledek:** `Future<(newCount,dupCount)>` po importu a pokusu náplně.

**Postup a větvení:** Kopie dávek převezmou zvolený typ a název a zachovají množství, čas, zdroj, sériové ID, klíč a poznámku. Společný import dostane userId bez pendingSuggestionId. Jeho callee ukládá zdroj novopen6 a před návratem se pro nově vložené dávky pokouší podle samostatných pravidel zrušit odpovídající dnešní připomínku dávky. U nových dávek může nejprve uložit a použít pravidlo prostřiků. Kladný počet nových záznamů spustí synchronizaci a celý přepočet IOB bez čekání. Následuje přímý pokus o odečet náplně a připomínky; při debtSettled se posune časová značka pera.

**Účinky:** Vložení dávek, případné zrušení dnešní připomínky dávky přes importní helper, nastavení prostřiků, isPrime, synchronizace, IOB, náplň, připomínky náplně/jehly a časová značka jsou oddělené kroky.

**Chyby a meze:** Společná transakce chybí. Synchronní chyba získání služby nebo zahájení asynchronního kroku může přerušit návaznosti po vložení. Bool přepočtu IOB se nevyhodnocuje. Prostřik se dále započítává do spotřeby náplně.

**Volající:** Nový NFC sken a import již předaných dávek.

**Čas a souběh:** Typ a název se kopírují před prvním await. Pozdější sériové ID a pravidlo se čtou z měnitelného stavu. Brána čtení je již uvolněná. Časová značka vychází jen z nově vložených dávek a posune se pouze po debtSettled true.

<a id="symbol-b4f330d25eff284a"></a>
## _AddPenWizardPageState._importDosesWithSelectedType.@setState:1

`SYMBOL-b4f330d25eff284a` · řádky 486–489 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.prime.mark-results-state`.

**Účel:** Převezme seznam automaticky označených prostřiků.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** _autoPrimes=marks; _autoPrimesUndone=false.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Prázdný seznam z volané funkce může skrývat chybu po dílčí změně; není transakční důkaz.

**Volající:** _AddPenWizardPageState._importDosesWithSelectedType v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-da467bbe58c0e3b2"></a>
## _AddPenWizardPageState._importDosesWithSelectedType.@then:1

`SYMBOL-da467bbe58c0e3b2` · řádky 502–502 · callback

```dart
(_)
```

Stabilní role: `add-pen-wizard.import.sync-completed`.

**Účel:** Přijme dokončení Future běžné synchronizace bez další UI reakce.

**Vstupy a jednotky:** Výsledek sync Future ignorován.

**Výsledek:** void.

**Postup a větvení:** Prázdné tělo.

**Účinky:** Žádný přímý nový efekt.

**Chyby a meze:** Dokončení není vyhodnocené potvrzení každé právě vložené dávky.

**Volající:** _AddPenWizardPageState._importDosesWithSelectedType v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Future.then po unawaited sync, po uložení nových řádků.

<a id="symbol-0b87b61223025ca3"></a>
## _AddPenWizardPageState._importDosesWithSelectedType.@onError:1

`SYMBOL-0b87b61223025ca3` · řádky 503–503 · callback

```dart
(e)
```

Stabilní role: `add-pen-wizard.import.sync-error-log`.

**Účel:** Zaloguje asynchronní chybu běžného sync.

**Vstupy a jednotky:** Dynamické e.

**Výsledek:** void zdebugPrint.

**Postup a větvení:** Vypíše AddPenWizard Sync error.

**Účinky:** Pouze diagnostický zápis.

**Chyby a meze:** Žádný error banner, rollback nebo opakování tohoto callbacku.

**Volající:** _AddPenWizardPageState._importDosesWithSelectedType v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Běží později, nezadržuje návrat importní metody.

<a id="symbol-1c3fb643566a8994"></a>
## _AddPenWizardPageState._importDosesWithSelectedType.@then:2

`SYMBOL-1c3fb643566a8994` · řádky 511–511 · callback

```dart
(_)
```

Stabilní role: `add-pen-wizard.import.full-iob-completed`.

**Účel:** Ignoruje bool výsledku spuštění celého přepočtu IOB.

**Vstupy a jednotky:** Bool ztriggerFullRecalculation.

**Výsledek:** void.

**Postup a větvení:** Prázdné then tělo.

**Účinky:** Žádný přímý UI efekt.

**Chyby a meze:** False od callee se nevyhodnotí; true vyjadřuje úspěšný HTTP status podle callee, nikoli ověření dokončeného přepočtu.

**Volající:** _AddPenWizardPageState._importDosesWithSelectedType v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Unawaited Future po novém importu.

<a id="symbol-b05f8715b1cd64f1"></a>
## _AddPenWizardPageState._importDosesWithSelectedType.@onError:2

`SYMBOL-b05f8715b1cd64f1` · řádky 512–512 · callback

```dart
(e)
```

Stabilní role: `add-pen-wizard.import.full-iob-error-log`.

**Účel:** Zaloguje případnou propagovanou chybu přepočtu.

**Vstupy a jednotky:** Dynamické e.

**Výsledek:** void.

**Postup a větvení:** DebugPrint FullIOBerror.

**Účinky:** Pouze log.

**Chyby a meze:** Callee běžnou chybu HTTP zachytí a vrátí false, což sem jako výjimka nemusí přijít.

**Volající:** _AddPenWizardPageState._importDosesWithSelectedType v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Asynchronní chyba nezadržuje import ani závěrečný save.

<a id="symbol-47e9cb81c7944b01"></a>
## _AddPenWizardPageState._importDosesWithSelectedType.@map:1

`SYMBOL-47e9cb81c7944b01` · řádky 554–554 · callback

```dart
(d)
```

Stabilní role: `add-pen-wizard.watermark.timestamp-map`.

**Účel:** Vybere epochové milisekundy nově vložených dávek.

**Vstupy a jednotky:** Record amount,timestamp.

**Výsledek:** int millisecondsSinceEpoch.

**Postup a větvení:** Vrátí timestamp.millisecondsSinceEpoch.

**Účinky:** Bez zápisu a bez změny času dávky.

**Chyby a meze:** Nemění timezone ani filtr před kotvou; ty patří předchozímu náplňovému callee.

**Volající:** _AddPenWizardPageState._importDosesWithSelectedType v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Map nad inserted po debtSettled větvi.

<a id="symbol-0223bf6077bec721"></a>
## _AddPenWizardPageState._importDosesWithSelectedType.@reduce:1

`SYMBOL-0223bf6077bec721` · řádky 555–555 · callback

```dart
(a, b)
```

Stabilní role: `add-pen-wizard.watermark.max-reduce`.

**Účel:** Získá nejvyšší epochový čas nových dávek.

**Vstupy a jednotky:** Dva int timestampy a,b vms.

**Výsledek:** int max(a,b).

**Postup a větvení:** a>b?a:b.

**Účinky:** Bez I/O.

**Chyby a meze:** Redukce se volá jen pro neprázdný newCartridgeDoses; nejde o max všech skenovaných duplicit.

**Volající:** _AddPenWizardPageState._importDosesWithSelectedType v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní redukce před await setPenDoseWatermark.

<a id="symbol-67204b87a893fe22"></a>
## _AddPenWizardPageState._offerStockForPen

`SYMBOL-67204b87a893fe22` · řádky 567–588 · method

```dart
Future<void> _offerStockForPen(double unitsPerItem)
```

**Účel:** Nabídne zásobu náhradních náplní po uloženém peru.

**Vstupy a jednotky:** unitsPerItem typu double, současný typ, podtyp, název a context.

**Výsledek:** `Future<void>` z showSupplyStockPrompt.

**Postup a větvení:** Rapid a long předá přímo. Jiný typ odhaduje z podtypu nebo názvu přes guessInsulinTypeFromName. Nabídku otevře pro kind insulin s názvem z pomocné funkce.

**Účinky:** Otevře další user-driven formulář, který může založit nový skladový řádek.

**Chyby a meze:** Smíšený typ nemusí vždy předat null, ačkoli komentář tak cestu zjednodušuje. Nejde o odečet používané náplně. Tato metoda sama chyby nezachytává.

**Volající:** _finish po addPenConfig a pokusu uložit zapnuté pravidlo prostřiků.

**Čas a souběh:** Na nabídku se čeká po místním uložení pera. Zrušení nabídky přidané pero neodstraní.

<a id="symbol-459755a906318f68"></a>
## _AddPenWizardPageState._suggestedInsulinLabel

`SYMBOL-459755a906318f68` · řádky 590–609 · method

```dart
String _suggestedInsulinLabel()
```

**Účel:** Sestaví předvolbu názvu skladového inzulinu.

**Vstupy a jednotky:** Současný _insulinType, _insulinSubtype a controller názvu.

**Výsledek:** Čtyři rozpoznané rychlé značky; jinak u rapid název nebo Rychlý inzulín. U long Bazální inzulín, u ostatních oříznutý název.

**Postup a větvení:** Rozliší fiasp, novorapid, humalog a apidra, potom použije náhradní hodnotu podle typu.

**Účinky:** Bez zápisu.

**Chyby a meze:** Lyumjev nemá vlastní větev ani samostatnou kartu v průvodci. Název nepotvrzuje typ skutečné skladové položky.

**Volající:** _offerStockForPen suggestedLabel.

**Čas a souběh:** Čte současný draft při otevření nabídky, ne nepřepisovatelný save snapshot.

<a id="symbol-b1d1cffdbbbd760c"></a>
## _AddPenWizardPageState._finish

`SYMBOL-b1d1cffdbbbd760c` · řádky 611–745 · method

```dart
Future<void> _finish({bool skippedScan = false})
```

**Účel:** Uloží konfiguraci, nabídne sklad a ukončí průvodce s odděleným mapováním.

**Vstupy a jednotky:** skippedScan pouze pro diagnostický zápis, formulář, sériové ID ze skenu nebo náhradní časové ID, nastavení a navigace.

**Výsledek:** `Future<void>`; za běžné cesty pop(true) po místním uložení a zavření nabídky zásob.

**Postup a větvení:** Synchronně nastaví _finishing. Před try zachytí navigaci, messenger a překlady. V try parsuje čísla s náhradami 300, plná kapacita, 50 a 4; zůstatek omezí na 0 až kapacita. Počká na addPenConfig, pokus uložení zapnutých prostřiků a při mounted na nabídku zásob. Poté volá zachycený pop(true) bez nové kontroly mounted. U rapid s konkrétním podtypem spustí serverové mapování bez čekání. Catch může zobrazit chybu, finally uvolní příznak.

**Účinky:** Konfigurace, volitelné nastavení prostřiků, zásoby a mapování podtypu. Dříve vložené dávky nevrací ani neopravuje.

**Chyby a meze:** Chyba zachycení služeb před try může ponechat _finishing true. Finish neopakuje _canGoNext a parsuje texty i při vypnutém hlídání. Pop po souběžném odchodu může zasáhnout jinou route. Chyba po uložení nedokládá, že pero uloženo nebylo.

**Volající:** Přeskočit sken a Hotovo, včetně stavu po chybě skenu.

**Čas a souběh:** Čekání na zásoby oddálí pop. Příznak chrání opakovaný _finish, nezamyká křížek, návrat a editaci. Dřívější importy mohou přetrvat i při výsledku route false.

<a id="symbol-c5f6ac3b7071ceb3"></a>
## _AddPenWizardPageState._finish.@then:1

`SYMBOL-c5f6ac3b7071ceb3` · řádky 726–726 · callback

```dart
(_)
```

Stabilní role: `add-pen-wizard.finish.subtype-success-log`.

**Účel:** Zaloguje úspěšně vrácené mapování podtypu.

**Vstupy a jednotky:** PenSubtypeMapping ignorovaný.

**Výsledek:** void.

**Postup a větvení:** DebugPrint upsertSubtypeOK.

**Účinky:** Pouze log.

**Chyby a meze:** Žádný viditelný snackbar nebo potvrzení serverové zálohy.

**Volající:** _AddPenWizardPageState._finish v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Po pop(true), backgroundPUT s nenull rapid podtypem kroměother.

<a id="symbol-9d1d8dc7af518eb1"></a>
## _AddPenWizardPageState._finish.@onError:1

`SYMBOL-9d1d8dc7af518eb1` · řádky 727–728 · callback

```dart
(e)
```

Stabilní role: `add-pen-wizard.finish.subtype-error-log`.

**Účel:** Skryje propagovanou chybu mapování do diagnostiky.

**Vstupy a jednotky:** Dynamické e.

**Výsledek:** void.

**Postup a větvení:** DebugPrint upsertSubtypeerrorignored.

**Účinky:** Pouze log.

**Chyby a meze:** Úspěšné místní přidání se nevrátí; uživatel nemusí vidět rozdíl mapování.

**Volající:** _AddPenWizardPageState._finish v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Asynchronně po zavření průvodce.

<a id="symbol-b762c1f74297a20a"></a>
## _AddPenWizardPageState.build

`SYMBOL-b762c1f74297a20a` · řádky 747–810 · method

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí rámec, pět ukazatelů a navigaci průvodce.

**Vstupy a jednotky:** Context, překlady, téma a stav.

**Výsledek:** Scaffold s křížkem, ukazateli, AnimatedSwitcher a spodní navigací.

**Postup a větvení:** Pět pruhů odpovídá současnému kroku. Obsah má klíč kroku a animaci 200 ms; spodní odsazení vychází z MediaQuery.

**Účinky:** Křížek může vrátit false. Ostatní účinky nastávají až při akcích.

**Chyby a meze:** Křížek je dostupný i během čtení nebo dokončování. Již vložené dávky tím nezmizí.

**Volající:** Flutter build.

**Čas a souběh:** Změna kroku zachová controllery, stav a výsledek skenu. Vykreslení ani přístupnost nebyly v aplikaci testovány.

<a id="symbol-4bcbe62e3b91776c"></a>
## _AddPenWizardPageState.build.@onPressed:1

`SYMBOL-4bcbe62e3b91776c` · řádky 757–757 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.navigation.close-false`.

**Účel:** Zavře průvodce křížkem s výsledkem false.

**Vstupy a jednotky:** BuildContext.

**Výsledek:** void.

**Postup a větvení:** Navigator.pop(context,false).

**Účinky:** Odchod způsobí dispose a případnou žádost cancel.

**Chyby a meze:** Nemaže už importované dávky, úložiště neúplných záznamů ani již uložené pero; není zakázané při finishing/scanning.

**Volající:** _AddPenWizardPageState.build v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní kliknutí kdykoli je appbar dosažitelný.

<a id="symbol-b9fedc6627defc46"></a>
## _AddPenWizardPageState.build.@generate:1

`SYMBOL-b9fedc6627defc46` · řádky 766–783 · callback

```dart
(i)
```

Stabilní role: `add-pen-wizard.navigation.progress-segment`.

**Účel:** Vykreslí jeden z pěti indikátorů kroku.

**Vstupy a jednotky:** Indexi,currentstep,theme.

**Výsledek:** Expanded barevnýpruh.

**Postup a větvení:** Done index<current primary,active poloprůhledná primary,jinak surfaceContainerHighest.

**Účinky:** PouzeUI.

**Chyby a meze:** Indikátor není samostatně klikací a nepotvrzuje operace.

**Volající:** _AddPenWizardPageState.build v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní List.generate5 při build.

<a id="symbol-0fab4eaefa515f9b"></a>
## _AddPenWizardPageState._buildStep

`SYMBOL-0fab4eaefa515f9b` · řádky 812–827 · method

```dart
Widget _buildStep(AppLocalizations l10n, ThemeData theme)
```

**Účel:** Vybere tělo aktuálního kroku.

**Vstupy a jednotky:** Současný krok, překlady a téma.

**Výsledek:** Widget pro kroky 0 až 4; jinak SizedBox.shrink.

**Postup a větvení:** Přepne mezi názvem, typem, barvou, náplní s jehlou a skenem.

**Účinky:** Pouze sestavení widgetů.

**Chyby a meze:** Neověřuje dokončení předchozích akcí a neresetuje výsledky.

**Volající:** build AnimatedSwitcher.

**Čas a souběh:** Synchronní aktuální state.

<a id="symbol-2f1521cee9420dbd"></a>
## _AddPenWizardPageState._buildNameStep

`SYMBOL-2f1521cee9420dbd` · řádky 831–887 · method

```dart
Widget _buildNameStep(AppLocalizations l10n, ThemeData theme)
```

**Účel:** Zobrazí název a volitelný model pera.

**Vstupy a jednotky:** Controller názvu s výchozím NovoPen 6, model, překlady a téma.

**Výsledek:** Sloupec s textovým polem o nejvýše 50 znacích a dvěma ChoiceChip.

**Postup a větvení:** Model lze vybrat nebo zrušit. Při výběru přejmenuje název pouze tehdy, pokud přesně odpovídá jednomu ze dvou známých modelů. Echo Plus zobrazí upozornění.

**Účinky:** Callbacky mění formulář; NFC se nečte.

**Chyby a meze:** Model není povinný ani fyzicky prokázaný. Automatické přejmenování vyžaduje přesnou shodu dvou názvů.

**Volající:** Krok 0.

**Čas a souběh:** Nic neukládá; při návratu z jiného kroku formulář přetrvá.

<a id="symbol-7b18de54b14f676c"></a>
## _AddPenWizardPageState._buildNameStep.@onChanged:1

`SYMBOL-7b18de54b14f676c` · řádky 853–853 · callback

```dart
(_)
```

Stabilní role: `add-pen-wizard.name.changed`.

**Účel:** Překreslí validaci po změně textu jména.

**Vstupy a jednotky:** NovýString text ignorován,controller jej drží.

**Výsledek:** void.

**Postup a větvení:** setState prázdné tělo.

**Účinky:** Rebuild pro canGoNext.

**Chyby a meze:** Zde neukládá jméno ani nevaliduje zařízení.

**Volající:** _AddPenWizardPageState._buildNameStep v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** TextFieldchange před importem/save.

<a id="symbol-532ce80763b6cee2"></a>
## _AddPenWizardPageState._buildNameStep.@onChanged:1.@setState:1

`SYMBOL-532ce80763b6cee2` · řádky 853–853 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.name.rebuild`.

**Účel:** Oznámí změnu controlleru názvu.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** Prázdná closure; data už drží controller.

**Účinky:** Žádná další mutace v těle; okolní setState vyvolá rebuild po změně controlleru.

**Chyby a meze:** Pouze pracovní UI stav; žádný samostatný save nebo serverové potvrzení.

**Volající:** _AddPenWizardPageState._buildNameStep.@onChanged:1 v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-48301024bec877bb"></a>
## _AddPenWizardPageState._buildNameStep.@onSelected:1

`SYMBOL-48301024bec877bb` · řádky 868–877 · callback

```dart
(on)
```

Stabilní role: `add-pen-wizard.model.chip-select`.

**Účel:** Vybere nebo odvybere model a případně přejmenuje výchozí jméno.

**Vstupy a jednotky:** Boolon,uzavřené m.

**Výsledek:** void.

**Postup a větvení:** SetState:model=on?m:null; při on a přesné shodě jména s jedním ze dvou modelů přepíše jméno na displayName(m).

**Účinky:** Pouze draft model/jméno.

**Chyby a meze:** Vlastní upravený název nepřepisuje; nejde o výsledek NFC.

**Volající:** _AddPenWizardPageState._buildNameStep v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** ChoiceChip změna před finalsave; původní stepresult přetrvává.

<a id="symbol-851e62def62402a2"></a>
## _AddPenWizardPageState._buildNameStep.@onSelected:1.@setState:1

`SYMBOL-851e62def62402a2` · řádky 868–877 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.model.commit-draft`.

**Účel:** Převezme výběr modelu do draftu.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** Model on?m:null a podmíněná změna známého výchozího názvu.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Pouze pracovní UI stav; žádný samostatný save nebo serverové potvrzení.

**Volající:** _AddPenWizardPageState._buildNameStep.@onSelected:1 v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-16920a3f137f7496"></a>
## _AddPenWizardPageState._echoPlusWarning

`SYMBOL-16920a3f137f7496` · řádky 889–914 · method

```dart
Widget _echoPlusWarning(AppLocalizations l10n, ThemeData theme)
```

**Účel:** Vykreslí aplikační upozornění k Echo Plus.

**Vstupy a jednotky:** Překlady a téma.

**Výsledek:** Card info s penReadEchoPlusWarning.

**Postup a větvení:** Sestaví ikonu a text z ARB s barvami tématu.

**Účinky:** Pouze UI.

**Chyby a meze:** Text o ověřené podpoře je vlastní aplikační tvrzení. Tento přezkum nepřidává ověření zařízení ani klinickou autoritu.

**Volající:** Krok názvu a skenu podle modelu.

**Čas a souběh:** Bez dotazu na zařízení nebo validace verze.

<a id="symbol-5d8d0d065751958e"></a>
## _AddPenWizardPageState._undoAllAutoPrimes

`SYMBOL-5d8d0d065751958e` · řádky 916–927 · method

```dart
Future<void> _undoAllAutoPrimes()
```

**Účel:** Spustí návrat označení celého prvního importu a označí UI jako vrácené.

**Vstupy a jednotky:** Seznam _autoPrimes a příznak _autoPrimeUndoing.

**Výsledek:** `Future<void>`.

**Postup a větvení:** Při probíhajícím vracení nebo prázdném seznamu skončí. Nastaví příznak a počká na undoWholeAutoPrimeImport s undoAutoPrimeAndResync. Po kontrole mounted uvolní příznak a nastaví _autoPrimesUndone true.

**Účinky:** Jednotlivé isPrime/marker/sync změny přes callee.

**Chyby a meze:** Výsledný počet vrácených záznamů ignoruje. UI může označit vrácení i při nule či částečném úspěchu. Samotné dávky se nemažou.

**Volající:** Vrátit celé načtení.

**Čas a souběh:** Vstupní brána je synchronní a chrání pouze tuto akci. Při unmount se vrátí bez resetu již neviditelného stavu.

<a id="symbol-d4c9cc5c41250205"></a>
## _AddPenWizardPageState._undoAllAutoPrimes.@setState:1

`SYMBOL-d4c9cc5c41250205` · řádky 920–920 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.prime.undo-begin`.

**Účel:** Zablokuje druhé hromadné vracení označení.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** _autoPrimeUndoing=true.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Pouze pracovní UI stav; žádný samostatný save nebo serverové potvrzení.

**Volající:** _AddPenWizardPageState._undoAllAutoPrimes v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-c58cfa425bf065ac"></a>
## _AddPenWizardPageState._undoAllAutoPrimes.@setState:2

`SYMBOL-c58cfa425bf065ac` · řádky 923–926 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.prime.undo-finished-ui`.

**Účel:** Označí UI jako vrácené bez kontroly počtu.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** _autoPrimeUndoing=false; _autoPrimesUndone=true.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Vrácený počet n se v rodiči ignoroval; zobrazené vrácení může být při částečném či nulovém úspěchu.

**Volající:** _AddPenWizardPageState._undoAllAutoPrimes v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-c99225b9d8b6c4d1"></a>
## _AddPenWizardPageState._buildTypeStep

`SYMBOL-c99225b9d8b6c4d1` · řádky 931–1031 · method

```dart
Widget _buildTypeStep(AppLocalizations l10n, ThemeData theme)
```

**Účel:** Zobrazí rapid/long/mixed a pět rapid podtypů.

**Vstupy a jednotky:** Současný typ, podtyp, překlady a téma.

**Výsledek:** Sloupec typů a podmíněné karty rychlých podtypů.

**Postup a větvení:** Nabízí rapid, long a mixed. Rapid má fiasp, novorapid, humalog, apidra a other s vlastními popisky.

**Účinky:** Pouze draft po tap.

**Chyby a meze:** Nabídka se liší od správy per: nemá samostatný Lyumjev. Popisky nejsou úplnou osobní tabulkou IOB.

**Volající:** Krok 1.

**Čas a souběh:** Změna typu nemaže dřívější podtyp ani zpětně nepřepisuje již vložené dávky.

<a id="symbol-089db0908375a39a"></a>
## _AddPenWizardPageState._subtypeCard

`SYMBOL-089db0908375a39a` · řádky 1033–1080 · method

```dart
Widget _subtypeCard(
    ThemeData theme, {
    required String value,
    required String title,
    required String subtitle,
    required IconData icon,
    required Color color,
  })
```

**Účel:** Sestaví jednu volbu rapid podtypu.

**Vstupy a jednotky:** Hodnota, nadpis, podnadpis, ikona, barva a téma.

**Výsledek:** InkWell zvýrazněný při přesné shodě.

**Postup a větvení:** Klepnutí nastaví _insulinSubtype. Výběr odliší rámeček o šířce 2 místo 1 a ikona potvrzení; barva textu vychází z tématu.

**Účinky:** Pouze draft.

**Chyby a meze:** Neověřuje parametry výrobku ani konkrétního uživatele.

**Volající:** _buildTypeStep pro pět hodnot.

**Čas a souběh:** Klepnutí je synchronní. Import a uložení mají vlastní časové hranice.

<a id="symbol-7e5e40532e50165c"></a>
## _AddPenWizardPageState._subtypeCard.@onTap:1

`SYMBOL-7e5e40532e50165c` · řádky 1043–1043 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.subtype.select`.

**Účel:** Vybere konkrétní rapid podtyp.

**Vstupy a jednotky:** Uzavřený wirevalue.

**Výsledek:** void.

**Postup a větvení:** setState _insulinSubtype=value.

**Účinky:** Pracovní podtyp.

**Chyby a meze:** Neověřuje klinické parametry ani fyzický obsah.

**Volající:** _AddPenWizardPageState._subtypeCard v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Tap karty z pevné nabídky 5 hodnot.

<a id="symbol-a72ffc61eed0a923"></a>
## _AddPenWizardPageState._subtypeCard.@onTap:1.@setState:1

`SYMBOL-a72ffc61eed0a923` · řádky 1043–1043 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.subtype.commit`.

**Účel:** Přiřadí rapid podtyp.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** _insulinSubtype=value.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Pouze pracovní UI stav; žádný samostatný save nebo serverové potvrzení.

**Volající:** _AddPenWizardPageState._subtypeCard.@onTap:1 v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-b6577943e5333028"></a>
## _AddPenWizardPageState._typeCard

`SYMBOL-b6577943e5333028` · řádky 1082–1133 · method

```dart
Widget _typeCard(
    ThemeData theme, {
    required IconData icon,
    required Color color,
    required String title,
    required String subtitle,
    required String value,
  })
```

**Účel:** Sestaví jednu rapid/long/mixed volbu.

**Vstupy a jednotky:** Nadpis, podnadpis, hodnota, ikona, barva a téma.

**Výsledek:** Card s InkWell a ikonou potvrzení při shodě.

**Postup a větvení:** Klepnutí nastaví _insulinType. Vybraná karta má elevation 4, ostatní 1.

**Účinky:** Pouze draft.

**Chyby a meze:** Nemaže _insulinSubtype, nevaliduje hodnoty zdroje ani historické importy.

**Volající:** _buildTypeStep.

**Čas a souběh:** Bez await nebo reimportu.

<a id="symbol-9e0636dd5247c4d7"></a>
## _AddPenWizardPageState._typeCard.@onTap:1

`SYMBOL-9e0636dd5247c4d7` · řádky 1102–1102 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.type.select`.

**Účel:** Vybere rapid,long nebo mixed.

**Vstupy a jednotky:** Uzavřený wirevalue.

**Výsledek:** void.

**Postup a větvení:** setState _insulinType=value.

**Účinky:** Pracovní typ.

**Chyby a meze:** Nemaže dřívější rapid podtyp ani neopravuje dávky uložené před návratem do kroku.

**Volající:** _AddPenWizardPageState._typeCard v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní změna před další navigací.

<a id="symbol-dd22dbcf7443df22"></a>
## _AddPenWizardPageState._typeCard.@onTap:1.@setState:1

`SYMBOL-dd22dbcf7443df22` · řádky 1102–1102 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.type.commit`.

**Účel:** Přiřadí typ inzulinu.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** _insulinType=value.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Pouze pracovní UI stav; žádný samostatný save nebo serverové potvrzení.

**Volající:** _AddPenWizardPageState._typeCard.@onTap:1 v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-39ca21eee68978f6"></a>
## _AddPenWizardPageState._buildColorStep

`SYMBOL-39ca21eee68978f6` · řádky 1137–1161 · method

```dart
Widget _buildColorStep(AppLocalizations l10n, ThemeData theme)
```

**Účel:** Zobrazí sdílený volič a aktuální náhled barvy.

**Vstupy a jednotky:** _penColor, téma a překlady.

**Výsledek:** Sloupec s PenColorSelector.

**Postup a větvení:** Náhled používá parseColor a callback přiřazuje barvu.

**Účinky:** Mění barvu rozpracované konfigurace.

**Chyby a meze:** Barva neurčuje typ inzulinu. Nadřazená validace ověřuje pouze neprázdnost.

**Volající:** Krok 2.

**Čas a souběh:** Bez ukládání nebo NFC.

<a id="symbol-91e1dbe61287587f"></a>
## _AddPenWizardPageState._buildColorStep.@onChanged:1

`SYMBOL-91e1dbe61287587f` · řádky 1157–1157 · callback

```dart
(v)
```

Stabilní role: `add-pen-wizard.color.select`.

**Účel:** Převezme hodnotu sdíleného barevného voliče.

**Vstupy a jednotky:** Stringv.

**Výsledek:** void.

**Postup a větvení:** setState _penColor=v.

**Účinky:** Draftbarva.

**Chyby a meze:** Není změna typu nebo dávky; konečné uložení přijde až později.

**Volající:** _AddPenWizardPageState._buildColorStep v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Lokální změna kroku 2.

<a id="symbol-2d18d24990032c47"></a>
## _AddPenWizardPageState._buildColorStep.@onChanged:1.@setState:1

`SYMBOL-2d18d24990032c47` · řádky 1157–1157 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.color.commit`.

**Účel:** Přiřadí barvu pera.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** _penColor=v.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Pouze pracovní UI stav; žádný samostatný save nebo serverové potvrzení.

**Volající:** _AddPenWizardPageState._buildColorStep.@onChanged:1 v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-2caca2e78e6e22e3"></a>
## _AddPenWizardPageState._recommendThreshold

`SYMBOL-2caca2e78e6e22e3` · řádky 1165–1201 · method

```dart
Future<void> _recommendThreshold()
```

**Účel:** Pokusí se převzít doporučený práh ze spotřeby a vysvětlí selhání.

**Vstupy a jednotky:** Typ inzulinu, text prahu, příznak doporučování a InsulinCartridgeService.

**Výsledek:** `Future<void>`; nový text nebo důvod lowData či error.

**Postup a větvení:** Po vstupní bráně nastaví probíhající doporučení a smaže důvod. Počká na recommendThresholdU. Kladný výsledek zapíše, celé číslo bez desetinné nuly. Jinak nastaví lowData bez změny textu. Chybu převede na error a ve finally uvolní příznak; po unmount přímo bez setState.

**Účinky:** Čte statistickou službu a mění rozpracovaný formulář.

**Chyby a meze:** Komentář o ponechání 50 U je zkratka: ve skutečnosti ponechá současný text. Nekontroluje klinickou přijatelnost ani neomezuje práh kapacitou.

**Volající:** Doporučit v kroku 3.

**Čas a souběh:** Brání druhému současnému doporučení. Během čekání se mohou změnit typ a krok; výsledek nemá generační kontrolu.

<a id="symbol-e6b170e9317723e7"></a>
## _AddPenWizardPageState._recommendThreshold.@setState:1

`SYMBOL-e6b170e9317723e7` · řádky 1169–1172 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.threshold.recommend-begin`.

**Účel:** Zahájí doporučovací pokus.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** _recommendingThreshold=true; _thresholdHint=null.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Pouze pracovní UI stav; žádný samostatný save nebo serverové potvrzení.

**Volající:** _AddPenWizardPageState._recommendThreshold v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-93f9a3954577ff3b"></a>
## _AddPenWizardPageState._recommendThreshold.@setState:2

`SYMBOL-93f9a3954577ff3b` · řádky 1177–1187 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.threshold.recommend-result`.

**Účel:** Převezme kladný doporučený práh nebo označí nedostatek dat.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** Rec>0→text fixed 0 pokud je celočíselné,jinak rec.toString, hint null; jinak hint lowData bez přepsání textu.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Při rec<=0 se nevrací automaticky 50 U, zachová současný text; bez horního omezení kapacitou.

**Volající:** _AddPenWizardPageState._recommendThreshold v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-00450fce6fb7f07e"></a>
## _AddPenWizardPageState._recommendThreshold.@setState:3

`SYMBOL-00450fce6fb7f07e` · řádky 1191–1193 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.threshold.recommend-error`.

**Účel:** Přizná chybu doporučení přeložitelným důvodem.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** _thresholdHint=AddPenThresholdHint.error.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Původní text prahu zůstává; není to léčebné doporučení.

**Volající:** _AddPenWizardPageState._recommendThreshold v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-fa29ba4367547a21"></a>
## _AddPenWizardPageState._recommendThreshold.@setState:4

`SYMBOL-fa29ba4367547a21` · řádky 1196–1196 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.threshold.recommend-unlock`.

**Účel:** Uvolní doporučovací UI po dokončení.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** _recommendingThreshold=false.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Unmount větev rodiče nastaví příznak přímo, bez této closure.

**Volající:** _AddPenWizardPageState._recommendThreshold v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-6efb45439098bbe7"></a>
## _AddPenWizardPageState._buildCartridgeNeedleStep

`SYMBOL-6efb45439098bbe7` · řádky 1203–1318 · method

```dart
Widget _buildCartridgeNeedleStep(AppLocalizations l10n, ThemeData theme)
```

**Účel:** Zobrazí náplň, práh a jehlu podle přepínačů.

**Vstupy a jednotky:** Přepínače hlídání, čtyři číselné controllery, důvod a příznak doporučování.

**Výsledek:** Sloupec kroku náplně a jehly.

**Postup a větvení:** Zapnutá náplň zobrazuje kapacitu, zůstatek, práh a Doporučit. Zapnutá jehla zobrazuje limit. Čísla parsují jiné metody; ruční změna prahu maže důvod doporučení.

**Účinky:** Pouze změny draftu.

**Chyby a meze:** Vstupy samy nezaručují konečná čísla. Jehla nemá mez 30 jako editor stávajícího pera. Hlídání náplně je ve výchozím stavu zapnuté.

**Volající:** Krok 3.

**Čas a souběh:** Doporučení může doběhnout po navigaci. Text důvodu při build překládá již přijatý helper.

<a id="symbol-399946e5447f3041"></a>
## _AddPenWizardPageState._buildCartridgeNeedleStep.@onChanged:1

`SYMBOL-399946e5447f3041` · řádky 1230–1230 · callback

```dart
(v)
```

Stabilní role: `add-pen-wizard.cartridge.tracking-toggle`.

**Účel:** Zapne nebo vypne zadávání náplně.

**Vstupy a jednotky:** Boolv.

**Výsledek:** void.

**Postup a větvení:** setState _cartridgeTracking=v.

**Účinky:** Draftboolean, hodnoty controllerů zůstávají.

**Chyby a meze:** Nevynuluje texty; finish je parsuje i když tracking false, ačkoli příslušná nullable pole konfigurace pak nepoužije.

**Volající:** _AddPenWizardPageState._buildCartridgeNeedleStep v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní přepínač kroku 3.

<a id="symbol-5ddf22b847eddf8a"></a>
## _AddPenWizardPageState._buildCartridgeNeedleStep.@onChanged:1.@setState:1

`SYMBOL-5ddf22b847eddf8a` · řádky 1230–1230 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.cartridge.tracking-commit`.

**Účel:** Přiřadí hlídání náplně.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** _cartridgeTracking=v.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Pouze pracovní UI stav; žádný samostatný save nebo serverové potvrzení.

**Volající:** _AddPenWizardPageState._buildCartridgeNeedleStep.@onChanged:1 v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-e997825ef97b0146"></a>
## _AddPenWizardPageState._buildCartridgeNeedleStep.@onChanged:2

`SYMBOL-e997825ef97b0146` · řádky 1244–1244 · callback

```dart
(_)
```

Stabilní role: `add-pen-wizard.cartridge.full-input`.

**Účel:** Překreslí validaci po změně plného objemu.

**Vstupy a jednotky:** String text ignorován,controller drží hodnotu.

**Výsledek:** void.

**Postup a větvení:** setState prázdná closure.

**Účinky:** Rebuild.

**Chyby a meze:** Hodnota není validovaná tímto callbackem a sama se nezapisuje.

**Volající:** _AddPenWizardPageState._buildCartridgeNeedleStep v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** TextFieldchange; _canGoNext se vyhodnotí znovu při build.

<a id="symbol-eb698107847acebb"></a>
## _AddPenWizardPageState._buildCartridgeNeedleStep.@onChanged:2.@setState:1

`SYMBOL-eb698107847acebb` · řádky 1244–1244 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.cartridge.full-rebuild`.

**Účel:** Oznámí změnu plného objemu.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** Prázdná closure.

**Účinky:** Žádná další mutace v těle; okolní setState vyvolá rebuild po změně controlleru.

**Chyby a meze:** Pouze pracovní UI stav; žádný samostatný save nebo serverové potvrzení.

**Volající:** _AddPenWizardPageState._buildCartridgeNeedleStep.@onChanged:2 v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-5b10747541e66625"></a>
## _AddPenWizardPageState._buildCartridgeNeedleStep.@onChanged:3

`SYMBOL-5b10747541e66625` · řádky 1259–1259 · callback

```dart
(_)
```

Stabilní role: `add-pen-wizard.cartridge.remaining-input`.

**Účel:** Překreslí validaci po změně zůstatku.

**Vstupy a jednotky:** String ignorován.

**Výsledek:** void.

**Postup a větvení:** setState prázdné tělo.

**Účinky:** Rebuild.

**Chyby a meze:** Krok vyžaduje kladný zůstatek, na rozdíl od editoru stávajícího pera s přípustnou 0.

**Volající:** _AddPenWizardPageState._buildCartridgeNeedleStep v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Změna controlleru předDalší.

<a id="symbol-99f6561cd6286f5e"></a>
## _AddPenWizardPageState._buildCartridgeNeedleStep.@onChanged:3.@setState:1

`SYMBOL-99f6561cd6286f5e` · řádky 1259–1259 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.cartridge.remaining-rebuild`.

**Účel:** Oznámí změnu zbývajícího množství.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** Prázdná closure.

**Účinky:** Žádná další mutace v těle; okolní setState vyvolá rebuild po změně controlleru.

**Chyby a meze:** Pouze pracovní UI stav; žádný samostatný save nebo serverové potvrzení.

**Volající:** _AddPenWizardPageState._buildCartridgeNeedleStep.@onChanged:3 v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-abb1f5832abce801"></a>
## _AddPenWizardPageState._buildCartridgeNeedleStep.@onChanged:4

`SYMBOL-abb1f5832abce801` · řádky 1278–1280 · callback

```dart
(_)
```

Stabilní role: `add-pen-wizard.threshold.manual-input`.

**Účel:** Po ruční změně prahu zruší starou nápovědu.

**Vstupy a jednotky:** NovýString ignorovaný,controller.

**Výsledek:** void.

**Postup a větvení:** setState thresholdHint=null.

**Účinky:** Rebuild a smazání hintu.

**Chyby a meze:** Nezaručuje konečnost nebo klinickou platnost čísla, jen přestane ukazovat minulý důvod.

**Volající:** _AddPenWizardPageState._buildCartridgeNeedleStep v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Práce s thresholdcontrollerem i během asyncrecommend může být později přepsaná výsledkem.

<a id="symbol-b3607be4d463cac6"></a>
## _AddPenWizardPageState._buildCartridgeNeedleStep.@onChanged:4.@setState:1

`SYMBOL-b3607be4d463cac6` · řádky 1278–1280 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.threshold.clear-hint`.

**Účel:** Smaže přeložitelný hint po ruční změně.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** _thresholdHint=null.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Pouze pracovní UI stav; žádný samostatný save nebo serverové potvrzení.

**Volající:** _AddPenWizardPageState._buildCartridgeNeedleStep.@onChanged:4 v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-eb6e0635921ef89e"></a>
## _AddPenWizardPageState._buildCartridgeNeedleStep.@onChanged:5

`SYMBOL-eb6e0635921ef89e` · řádky 1302–1302 · callback

```dart
(v)
```

Stabilní role: `add-pen-wizard.needle.tracking-toggle`.

**Účel:** Zapne nebo vypne evidenci jehly v novém peru.

**Vstupy a jednotky:** Boolv.

**Výsledek:** void.

**Postup a větvení:** setState _needleTracking=v.

**Účinky:** Draftboolean.

**Chyby a meze:** Zde není reset existující jehlové připomínky jako ve správě per; jde o novou konfiguraci.

**Volající:** _AddPenWizardPageState._buildCartridgeNeedleStep v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Krok3; počet se při finish doplní modelovýmdefaultem0.

<a id="symbol-64f9c5b1c4dfed33"></a>
## _AddPenWizardPageState._buildCartridgeNeedleStep.@onChanged:5.@setState:1

`SYMBOL-64f9c5b1c4dfed33` · řádky 1302–1302 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.needle.tracking-commit`.

**Účel:** Přiřadí hlídání jehly.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** _needleTracking=v.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Pouze pracovní UI stav; žádný samostatný save nebo serverové potvrzení.

**Volající:** _AddPenWizardPageState._buildCartridgeNeedleStep.@onChanged:5 v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-feb009adfd75fdc7"></a>
## _AddPenWizardPageState._buildCartridgeNeedleStep.@onChanged:6

`SYMBOL-feb009adfd75fdc7` · řádky 1314–1314 · callback

```dart
(_)
```

Stabilní role: `add-pen-wizard.needle.limit-input`.

**Účel:** Překreslí validaci kladného celého limitu jehly.

**Vstupy a jednotky:** String ignorován.

**Výsledek:** void.

**Postup a větvení:** Prázdné setState.

**Účinky:** Rebuild.

**Chyby a meze:** UI zde nemá rozsah 1 až 30 stepper; validace jen parseint>0, výchozí hodnota 4 není schválení reuse.

**Volající:** _AddPenWizardPageState._buildCartridgeNeedleStep v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** TextFieldchange kroku 3.

<a id="symbol-80f97d9f85129281"></a>
## _AddPenWizardPageState._buildCartridgeNeedleStep.@onChanged:6.@setState:1

`SYMBOL-80f97d9f85129281` · řádky 1314–1314 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.needle.limit-rebuild`.

**Účel:** Oznámí změnu textového limitu.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** Prázdná closure.

**Účinky:** Žádná další mutace v těle; okolní setState vyvolá rebuild po změně controlleru.

**Chyby a meze:** Pouze pracovní UI stav; žádný samostatný save nebo serverové potvrzení.

**Volající:** _AddPenWizardPageState._buildCartridgeNeedleStep.@onChanged:6 v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-7178790b24575b60"></a>
## _AddPenWizardPageState._buildScanStep

`SYMBOL-7178790b24575b60` · řádky 1322–1500 · method

```dart
Widget _buildScanStep(AppLocalizations l10n, ThemeData theme)
```

**Účel:** Rozliší nový NFC sken, import předaných dávek, čekání, výsledek, chybu a vrácení prostřiků.

**Vstupy a jednotky:** Neprázdnost předaných dávek, stavové příznaky, počty, model a pravidlo prostřiků.

**Výsledek:** Sloupec kroku 4.

**Postup a větvení:** Neprázdný předaný seznam nabízí Uložit dávky, jinak Zahájit skenování. Pravidlo prostřiku lze měnit před pokusem. Probíhající akce ukazuje čekání. Dokončená větev bez chyby zobrazí počty, neúplné záznamy a případné vrácení prostřiků. Chyba nabízí opakování odpovídající cesty.

**Účinky:** Callbacky importují nebo vracejí označení; samotné sestavení widgetů tyto účinky nemá.

**Chyby a meze:** Úspěšná ikona nepotvrzuje serverové přijetí. Počet neúplných záznamů je délka seznamu ze skenu. Chybový stav může povolit Hotovo; návrat do předchozího kroku starý výsledek nemaže.

**Volající:** _buildStep case 4.

**Čas a souběh:** Změna typu automaticky nespustí nový sken. UI a operace netvoří jednu transakci.

<a id="symbol-9b232e472e31c5de"></a>
## _AddPenWizardPageState._buildScanStep.@onChanged:1

`SYMBOL-9b232e472e31c5de` · řádky 1342–1342 · callback

```dart
(v)
```

Stabilní role: `add-pen-wizard.prime.rule-select`.

**Účel:** Převezme volitelné pravidlo pro první načtení.

**Vstupy a jednotky:** PenAutoPrimeSettings v.

**Výsledek:** void.

**Postup a větvení:** setState _autoPrime=v.

**Účinky:** Pouze draft do zahájeníimportu či finish.

**Chyby a meze:** Nastavení je skutečně zapisované v applyFirstImport před importními následky, takže není vždy až při konečném uložení.

**Volající:** _AddPenWizardPageState._buildScanStep v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Sekce se nabízí jen!scanning&&!scanDone.

<a id="symbol-23a4ac6226f7a99e"></a>
## _AddPenWizardPageState._buildScanStep.@onChanged:1.@setState:1

`SYMBOL-23a4ac6226f7a99e` · řádky 1342–1342 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.prime.rule-commit`.

**Účel:** Přiřadí pravidlo prostřiku.

**Vstupy a jednotky:** Zachycené proměnné a state průvodce.

**Výsledek:** void.

**Postup a větvení:** _autoPrime=v.

**Účinky:** Mutuje lokální state a vyvolá rebuild.

**Chyby a meze:** Pouze pracovní UI stav; žádný samostatný save nebo serverové potvrzení.

**Volající:** _AddPenWizardPageState._buildScanStep.@onChanged:1 v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Synchronní setState closure; mounted a pořadí spravuje okolní metoda.

<a id="symbol-886a00959e8cc8d4"></a>
## _AddPenWizardPageState._buildNavButtons

`SYMBOL-886a00959e8cc8d4` · řádky 1504–1535 · method

```dart
Widget _buildNavButtons(AppLocalizations l10n)
```

**Účel:** Sestaví Zpět, Další, Přeskočit sken a Hotovo podle stavu.

**Vstupy a jednotky:** Současný krok, _scanning, _scanDone, _canGoNext a překlady.

**Výsledek:** Row navigačních tlačítek.

**Postup a větvení:** Zpět je dostupné od druhého kroku mimo _scanning. Další se zobrazuje před krokem 4 a řídí validací. V kroku 4 mimo _scanning je před dokončeným pokusem Přeskočit sken, jinak Hotovo.

**Účinky:** Callbacky mění krok nebo volají _finish.

**Chyby a meze:** _finishing se nepromítá do zákazu tlačítek. Hotovo nevyžaduje nepřítomnost chyby ani úspěšný import. skippedScan je jen diagnostický parametr.

**Volající:** Build spodní lišty.

**Čas a souběh:** _scanning řídí spodní navigaci; nezamyká křížek ani systémový návrat.

<a id="symbol-fbf0344fa8898e57"></a>
## _AddPenWizardPageState._buildNavButtons.@onPressed:1

`SYMBOL-fbf0344fa8898e57` · řádky 1521–1521 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.finish.skip-scan`.

**Účel:** Dokončí bez povinného úspěšného výsledku skenu.

**Vstupy a jednotky:** Bezargumentů,uzavřený state.

**Výsledek:** `Future<void>` _finish(skippedScan:true).

**Postup a větvení:** Pouze deleguje finish s diagnostickým příznakem.

**Účinky:** Může uložit konfiguraci a nabídnout zásoby.

**Chyby a meze:** Flag nevnucuje ruční náhradní ID; počáteční serial se zachová. Nic nesmaže již vložené záznamy.

**Volající:** _AddPenWizardPageState._buildNavButtons v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Dostupné krok4,!scanning,!scanDone; finishingguard ažuvnitřhelperu.

<a id="symbol-27a2cb01a90e3ba9"></a>
## _AddPenWizardPageState._buildNavButtons.@onPressed:2

`SYMBOL-27a2cb01a90e3ba9` · řádky 1529–1529 · callback

```dart
()
```

Stabilní role: `add-pen-wizard.finish.after-attempt`.

**Účel:** Dokončí po libovolném ukončeném pokusu.

**Vstupy a jednotky:** Bezargumentů.

**Výsledek:** `Future<void>` _finish().

**Postup a větvení:** Deleguje bez dodatečné kontroly scanError.

**Účinky:** Místní konfigurace a oddělené následky.

**Chyby a meze:** Hotovo může být dostupné i po chybě čtení/importu; není automaticky potvrzení úspěšného importu.

**Volající:** _AddPenWizardPageState._buildNavButtons v konkrétním widgetovém nebo kolekčním místě.

**Čas a souběh:** Krok4,!scanning,scanDone; UI tlačítko nepřechází na disabled kvůli finishing.

## Již přijatý kontext bez nových významů

- `SYMBOL-532863f7315aa95f` — AddPenThresholdHint; původní reference: `obsah/reference/mobile/rucni-glykemie-a-texty.md`.
- `SYMBOL-d4f01be815c0714a` — addPenThresholdHintText; původní reference: `obsah/reference/mobile/rucni-glykemie-a-texty.md`.

## Vlastní pole a jejich životní cyklus

32 doplňkových deklarací = 3 argumenty widgetu a 29 polí stavu; nejsou nové raw identity. Původní komentované deklarace a UTF-16 spany zachovává supplementary-deklarace.json.

| Vlastník / pole | Typ a výchozí stav | Jednotky, omezení a význam | Životní cyklus a meze |
|---|---|---|---|
| `AddPenWizardPage.initialModelRaw` | `String?`, null | Bez jednotky; diagnostický model z minulého skenu, ne ověřená identita. | initState→_modelRaw/detectModel; nečte NFC. |
| `AddPenWizardPage.initialPenId` | `String?`, null | Sériový identifikátor; null dovolí manual-epochms při finish, neprázdnost zde není validovaná. | initState→_scannedPenId; sám nevolí seed UI. |
| `AddPenWizardPage.initialDoses` | `List<InsulinDose>?`, null | Předané dávky U a DateTime, konstruktor nekopíruje ani nekontroluje shodu serialů/účtu. | Neprázdný seznam volí seed import, null/prázdný nový sken; známý caller kopíruje list. |
| `_AddPenWizardPageState._nameController` | `TextEditingController`, NovoPen 6 | Text trimovaný při importu/finish; UI maxLength 50, další vyžaduje nonempty. | Dispose; změny draftu nepřejmenují dřívější vložené dávky. |
| `_AddPenWizardPageState._currentStep` | `int`, 0 | Index kroků 0..4; ukazatel není potvrzení uložených operací. | _next/_back mění jen index; návrat nezruší import. |
| `_AddPenWizardPageState._insulinType` | `String`, '' | rapid/long/mixed z UI; obecná validace jen nonempty. | Import čte před await, pozdější finish může použít změněný draft. |
| `_AddPenWizardPageState._insulinSubtype` | `String?`, null | Pět rapid hodnot fiasp/novorapid/humalog/apidra/other. | Rapid vyžaduje nonnull; přepnutí typu hodnotu nemaže; do nonrapid dávky/config se nepřenáší. |
| `_AddPenWizardPageState._penColor` | `String`, blue | Klíč či vlastní barva ze sdíleného selectoru, bez klinického významu. | Draft; getter validuje pouze nonempty; finish kopíruje. |
| `_AddPenWizardPageState._scanning` | `bool`, false | Lokální scan/import progress; seed import také true. | Skryje většinu nav akcí; X nezakazuje; dispose žádá cancel nullable driveru. |
| `_AddPenWizardPageState._scanDone` | `bool`, false | Pokus skončil, zahrnuje chyby i odmítnutí brány. | Přepíná Skip/Hotovo, nezaručuje success; Back jej nemaže. |
| `_AddPenWizardPageState._newDoses` | `int`, 0 | Počet nových místních známých dávek dle import helperu. | Reset na začátku pokusu; není server ACK nebo počet fyzických podání. |
| `_AddPenWizardPageState._duplicates` | `int`, 0 | Počet helperem přeskočených již známých dávek. | Reset při pokusu; není neexistence dávky. |
| `_AddPenWizardPageState._scanError` | `String?`, null | Zobrazovaný popis chyby; null je podmínka úspěšné UI větve. | Set po gate/read/import chybě; Hotovo se jeho přítomností neblokuje. |
| `_AddPenWizardPageState._scannedPenId` | `String?`, null | Seed či scan serial; zachován při novém pokusu do nového výsledku. | Finish null nahradí manual-epochms; skippedScan jej nenuluje. |
| `_AddPenWizardPageState._finishing` | `bool`, false | Synchronní reentry guard _finish. | Nezamyká pole/X/back; true před capture Navigator/messenger/l10n, finally jen po vstupu do try. |
| `_AddPenWizardPageState._penModel` | `String?`, null | Model z manuální volby či detectModel; heuristika, ne device validation. | initState a live scan; finish kopíruje; ne explicitní doseStepU. |
| `_AddPenWizardPageState._modelRaw` | `String?`, null | Raw diagnostický model seedu nebo skenu. | Přenese se do PenConfig, ne univerzální validace skutečného pera. |
| `_AddPenWizardPageState._unknownCount` | `int`, 0 | Délka scan.unknownSizeDoses, nikoli výsledek počtu nových zápisů unknown store. | Live scan reset/commit; seed cesta takový nový seznam nezpracuje. |
| `_AddPenWizardPageState._driver` | `NovoPen6NfcDriver?`, null | Lazy nativní read adaptér; pouhá deklarace zařízení nečte. | Vzniká live scan před vnitřním finally; dispose může unawaited cancelScan. |
| `_AddPenWizardPageState._transferring` | `bool`, false | UI rozlišení čekání na přiložení a přenosu. | Transfer callback při mounted; není potvrzení uložených dávek. |
| `_AddPenWizardPageState._autoPrime` | `PenAutoPrimeSettings`, PenAutoPrimeSettings.off | Vlastní volitelné heuristické pravidlo: limit množství v U a samostatné časové okno v minutách. Nejde o rychlost U/min. | První inserted import může uložit pravidlo a označit již před finish; samostatně ukládá i enabled finish. |
| `_AddPenWizardPageState._autoPrimes` | `List<AutoPrimeMarked>`, const [] | Vrácené značky první klasifikace, ne nutně úplný seznam všech dílčích změn při chybě. | Commit po apply helperu; používá Undo; dávky samotné neodstraňuje. |
| `_AddPenWizardPageState._autoPrimesUndone` | `bool`, false | Stav souhrnné UI hlášky vrácení. | Po cyklu true bez vyhodnocení počtu n; nemá sílu potvrzení všech změn. |
| `_AddPenWizardPageState._autoPrimeUndoing` | `bool`, false | Samostatný guard souhrnného vracení označení. | True před await, mounted commit false; neblokuje všechny nav/finish operace. |
| `_AddPenWizardPageState._cartridgeTracking` | `bool`, true | Výchozí zapnutí odhadu náplně. | Při false validace polí přeskočí; finish je přesto parsuje, config full/rem/thr/anchor null. |
| `_AddPenWizardPageState._cartridgeFullController` | `TextEditingController`, 300 | U; čárka→tečka; UI odmítá null/<=0, ale nekontroluje isFinite. | Finish parse fallback 300; také unitsPerItem pro sklad i když tracking off; dispose. |
| `_AddPenWizardPageState._cartridgeRemainingController` | `TextEditingController`, 300 | U; UI odmítá null/<=0/>full; nejde o fyzické měření. | Finish fallback full, omezení na 0 až full; dispose; tracking off config null. |
| `_AddPenWizardPageState._lowThresholdController` | `TextEditingController`, 50 | U; prázdné povoleno, jinak parse a >=0 přes odmítací podmínky; bez isFinite/full cap. | Finish náhradní hodnota 50; recommend<=0/catch ponechá text; ruční změna smaže hint; dispose. |
| `_AddPenWizardPageState._thresholdHint` | `AddPenThresholdHint?`, null | Přijatý enum lowData/error, překládá přijatý helper. | Recommending a ruční vstup mění; lowData nezaručuje text 50. |
| `_AddPenWizardPageState._recommendingThreshold` | `bool`, false | Samostatná doporučovací brána. | Zakazuje jen tlačítko Doporučit; finally false i po unmount, bez epoch pro změnu typu. |
| `_AddPenWizardPageState._needleTracking` | `bool`, false | Zapnutí počítadla připomínky; není odborné schválení reuse. | Finish ukládá max/anchor jen při true, počítadlo má PenConfig výchozí hodnotu 0. |
| `_AddPenWizardPageState._needleMaxController` | `TextEditingController`, 4 | Počet; UI int>0, bez editorového horní mez 30. | Finish int náhradní hodnota 4, nullable podle needleTracking; dispose. |
