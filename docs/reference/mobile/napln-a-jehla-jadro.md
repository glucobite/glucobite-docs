# Reference jádra evidence náplně a jehly

[Stavy, odečet a výpočty](../../technika/napln-a-jehla-jadro.md) · [Samostatné připomínky](pripominky-zivotni-cyklus.md)

Celý aktuální zdroj má 496 řádků a 34 dosud nepopsaných definic: 1 enum, 2 třídy, 2 konstruktory, 1 getter, 13 metod a 15 callbacků. Pět hodnot enumu je individuálně vysvětleno uvnitř jeho karty; raw registr jim další samostatné ID nepřiděluje. Všechny původní ID, signatury a spany jsou zachované. Shodné aliasy a identity overrides 0.

Ke 24. říjnu 2026 pouze čtení zdrojů, callerů a read-only Git. Parser syntax jednou 34/0; žádný původní helper, test, NFC, DB, storage, síť, účet nebo notifikace nebyly vykonány. Starší důkazy závislostí se nepřehrávají a nezapočítávají jako nová ověření tohoto jádra.

## Zachované autority

| Závislost | Původní karta |
|---|---|
| `UserSettingsService._safeRead` | [Původní význam](mistni-nastaveni.md#symbol-c67d4dab5d66e7e7) |
| `UserSettingsService.getPenConfigs` | [Původní význam](mistni-nastaveni.md#symbol-5293c14ac068d6a6) |
| `UserSettingsService.setPenConfigs` | [Původní význam](mistni-nastaveni.md#symbol-e99e722ffa554eaa) |
| `UserSettingsService.getPenPendingDeducts` | [Původní význam](mistni-nastaveni.md#symbol-890d49d2db146a30) |
| `UserSettingsService.getPenPendingDeduct` | [Původní význam](mistni-nastaveni.md#symbol-34bdb3752cfaee63) |
| `UserSettingsService.setPenPendingDeduct` | [Původní význam](mistni-nastaveni.md#symbol-91446977957bd442) |
| `PenConfigSyncService.onLocalChange` | [Původní význam](pera-zaloha.md#symbol-69507fc57406c602) |
| `InsulinDoseDao.getForStatistics` | [Původní význam](inzulinove-davky-dao.md#symbol-5d7d2245584c7b14) |
| `InsulinCartridgeReminderService.evaluateAfterDose` | [Původní význam](pripominky-zivotni-cyklus.md#symbol-22bfaceaacf7eb99) |
| `InsulinCartridgeReminderService.evaluateNeedleAfterDose` | [Původní význam](pripominky-zivotni-cyklus.md#symbol-10126b129a2fd5b8) |

<a id="symbol-433a75b0089842c2"></a>
### `CartridgeDeductOutcome`

**ID:** `SYMBOL-433a75b0089842c2` · **Druh:** enum · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:16`

```dart
enum CartridgeDeductOutcome
```

Rozlišuje účetní výsledek základního NFC odečtu od prostého nenalezení změněného pera.

**Vstupy:** Pět hodnot enumu: applied, trackingOff, nothingToDeduct, penNotFound a failed.

**Výstup:** Typ stavu v NfcCartridgeDeductResult; debtSettled přijme první tři.

**Postup:** applied znamená kladný součet pro náplň a dokončený setPenConfigs; trackingOff vypnutou cartridge část; nothingToDeduct žádný vhodný součet; penNotFound prázdné/nenalezené ID; failed vyrábí catch obálky.

**Vedlejší účinky:** Samotný enum nic nezapisuje a neprovádí odečet.

**Chyby a meze:** TrackingOff může současně doprovázet uložený inkrement jehly. Applied není doklad fyzické spotřeby nebo atomického vyrovnání všech klíčů.

**Volající a návaznosti:** onNfcDosesImported, applyNfcDeductWithDebt, result.debtSettled a oba NFC callery.

**Čas a souběh:** Popisuje výsledek konkrétního volání, nikoli trvalý stav dluhu nebo generaci účtu.

<a id="symbol-be8e9b41a416feb9"></a>
### `NfcCartridgeDeductResult`

**ID:** `SYMBOL-be8e9b41a416feb9` · **Druh:** class · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:34`

```dart
class NfcCartridgeDeductResult
```

Nese stav NFC odečtu, případně aktualizované pero a započtený součet jednotek.

**Vstupy:** outcome, optional pen a deductedUnits.

**Výstup:** Immutable nosič final polí s getterem debtSettled.

**Postup:** Constructor uloží hodnoty; pen je vráceno po změně náplně nebo jehly a dokončení setPenConfigs, ne při každé settled odpovědi.

**Vedlejší účinky:** Pouze objekt; připomínky spouští až caller podle nenull pen.

**Chyby a meze:** DeductedUnits je součet před clampem zůstatku, ne nutně rozdíl starého a nového remaining. Getter neověřuje persistenci znovu.

**Volající a návaznosti:** Základní NFC metoda a debt wrapper; PenScanHelper i AddPenWizard kontrolují debtSettled a pen.

**Čas a souběh:** Snapshot výsledku po jedné sekvenci await; nic nesleduje a nepotvrzuje serverový sync.

<a id="symbol-1f8e7dd77511c332"></a>
### `NfcCartridgeDeductResult.new`

**ID:** `SYMBOL-1f8e7dd77511c332` · **Druh:** constructor · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:35`

```dart
const NfcCartridgeDeductResult(
    this.outcome, {
    this.pen,
    this.deductedUnits = 0,
  })
```

Sestaví explicitní výsledek bez odvozování stavu z pen.

**Vstupy:** Povinné positional outcome; pen=null a deductedUnits=0 jako default.

**Výstup:** const NfcCartridgeDeductResult.

**Postup:** Pouze přiřadí final pole; výsledek může být např. trackingOff s nenull pen při změně jehly.

**Vedlejší účinky:** Alokace bez I/O.

**Chyby a meze:** Nekontroluje nezápornost jednotek ani konzistenci outcome a pen u přímého calleru.

**Volající a návaznosti:** Všechny návratové větve onNfcDosesImported a catch/early-return applyNfcDeductWithDebt.

**Čas a souběh:** Nevytváří timestamp, účetní zámek ani auditní doručenku.

<a id="symbol-30036568bef1a757"></a>
### `NfcCartridgeDeductResult.debtSettled`

**ID:** `SYMBOL-30036568bef1a757` · **Druh:** getter · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:54`

```dart
bool get debtSettled
```

Určí, zda výsledek patří mezi tři účetně vyřízené stavy.

**Vstupy:** Pouze uložené outcome.

**Výstup:** bool: true pro applied, trackingOff, nothingToDeduct; false pro penNotFound, failed.

**Postup:** Tři porovnání spojená OR; pen ani deductedUnits do rozhodnutí nevstupují.

**Vedlejší účinky:** Bez zápisu. Wrapper při false zkusí obnovit dluh; současný wrapper při true už dluh po odečtu nenuluje.

**Chyby a meze:** True neznamená nulový secure-storage klíč: když nulování před odečtem selhalo, původní dluh může zůstat i po settled nových dávkách.

**Volající a návaznosti:** applyNfcDeductWithDebt, PenScanHelper a AddPenWizard; wizard podle něj řídí pokus o watermark.

**Čas a souběh:** Synchronní vlastnost snapshotu, bez opětovného čtení úložiště nebo kontroly pořadí.

<a id="symbol-a500064c1f698150"></a>
### `InsulinCartridgeService`

**ID:** `SYMBOL-a500064c1f698150` · **Druh:** class · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:69`

```dart
class InsulinCartridgeService
```

Spravuje lokální odhad zůstatku náplně, počítadlo jehly, dluh NFC odečtu a statistický návrh zásobního prahu.

**Vstupy:** Injektované UserSettingsService a InsulinDoseDao; konkrétní typ/ID pera, částky a časy od callerů.

**Výstup:** Metody vracejí PenConfig?, NfcCartridgeDeductResult, bool nebo statistická double; žádný stream.

**Postup:** Konfigurace/dluh ukládá settings, poslední ruční výběr prefs. Default full a debt cap 300 U, výstražný default 50 U, rezerva 3 dny, default jehly 4 vpichy; statistiky používají 30denní DAO okno.

**Vedlejší účinky:** Čte/píše secure storage a preference, čte dávky z DAO a loguje změny. setPenConfigs může nepřímo vyvolat registrovaný debounce serverové zálohy; služba sama HTTP nevolá.

**Chyby a meze:** Není fyzický měřič, automatické dávkování nebo klinicky ověřený limit jehly. Nemá transakci mezi dluhem a perem, serializaci ani vlastní account/generation guard.

**Volající a návaznosti:** Injection singleton; ruční InsulinEntry, běžný PenScanHelper, AddPenWizard a statistické části InsulinPensPage. Připomínky mají samostatnou službu.

**Čas a souběh:** Časy změn bere z DateTime.now; import porovnává s uloženými kotvami. Souběžné read-modify-write mohou přepsat jiné změny.

<a id="symbol-fb6327ec3df92441"></a>
### `InsulinCartridgeService.new`

**ID:** `SYMBOL-fb6327ec3df92441` · **Druh:** constructor · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:70`

```dart
InsulinCartridgeService({
    required UserSettingsService settings,
    required InsulinDoseDao doseDao,
  })  : _settings = settings,
        _doseDao = doseDao
```

Přijme úložiště nastavení a DAO pro budoucí operace s náplní.

**Vstupy:** Required settings a doseDao.

**Výstup:** InsulinCartridgeService s final referencemi.

**Postup:** Initializer pouze přiřadí _settings a _doseDao.

**Vedlejší účinky:** Bez čtení nebo registrace listeneru.

**Chyby a meze:** Nekontroluje DB dostupnost, účet nebo hook zálohování; dependency chyby se projeví až v metodách.

**Volající a návaznosti:** Injection registruje singleton a předává tentýž service do InsulinCartridgeReminderService.

**Čas a souběh:** Konstruktor nespouští timer nebo background práci.

<a id="symbol-c8de8bf28650fb23"></a>
### `InsulinCartridgeService.onDoseRecorded`

**ID:** `SYMBOL-c8de8bf28650fb23` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:96`

```dart
Future<PenConfig?> onDoseRecorded({
    required String? penSerial,
    required double amountU,
    required String insulinType,
    // I15: true → tato dávka je 1. vpich novou jehlou (reset počítadla
    // PŘED inkrementem; výsledný count = 1).
    bool resetNeedle = false,
  })
```

Přiřadí kladnou zaznamenanou dávku k peru a odečte náplň či zvýší počet vpichů podle jeho zapnutého hlídání.

**Vstupy:** Nullable penSerial, amountU, insulinType, resetNeedle=false. Čas dávky ani příznak priming nepřijímá.

**Výstup:** Future<PenConfig?>; null pro nekladnou částku, žádná pera, nenalezený target nebo obě hlídání off; jinak updated snapshot.

**Postup:** Explicitní neprázdné serial hledá první přesnou shodu bez type filtru. Bez serial vybere kandidáty správného typu s některým hlídáním; více kandidátů preferuje last_pen_for_type, jinak první. Remaining/full/300 minus amount clamp od nuly; jehla reset 0 nebo dosavadní count, pak +1.

**Vedlejší účinky:** Volá _replacePen, po ručním výběru uloží poslední ID do prefs; při resetNeedle nastaví lokální now. Změna konfigurace může vyvolat backup hook, připomínky spouští až caller.

**Chyby a meze:** Bez catch a isFinite validace; explicitní chybné serial nemá fallback. _replacePen při zmizelém peru tiše skončí, ale metoda přesto může vrátit updated. Uložení posledního ID může selhat až po konfiguraci.

**Volající a návaznosti:** InsulinEntry._deductCartridge volá s penSerial:null a _newNeedle, poté vyhodnotí samostatné připomínky; není DB insert uvnitř služby.

**Čas a souběh:** Nevylučuje historickou dávku podle času výměny, časový vstup chybí. Dvě čtení konfigurace a zápis nejsou jedna transakce; žádný vlastní dedup.

<a id="symbol-0a89e198f0954588"></a>
### `InsulinCartridgeService.onDoseRecorded.@where:1`

**ID:** `SYMBOL-0a89e198f0954588` · **Druh:** callback · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:120`

```dart
(p)
```

Vybere pro ruční dávku pera správného typu s aktivním hlídáním náplně nebo jehly.

**Stálá role callbacku:** `cartridge.manual-dose.filter-tracked-type`

**Vstupy:** Každé p z pens a zachycené insulinType.

**Výstup:** bool (trackingEnabled || needleTrackingEnabled) && insulinType shoda.

**Postup:** Vyžaduje současně shodu typu a alespoň jedno hlídání; zachová pořadí vstupního listu.

**Vedlejší účinky:** Pouze filtruje kandidáty v paměti.

**Chyby a meze:** Nerozhoduje podle názvu, modelu, podtypu nebo množství zbývajícího inzulínu.

**Volající a návaznosti:** onDoseRecorded pouze ve větvi bez neprázdného penSerial.

**Čas a souběh:** Synchronní predikát nad již načteným snapshotem, bez dalšího I/O.

<a id="symbol-e51d1f73eb12ec8f"></a>
### `InsulinCartridgeService.onDoseRecorded.@firstWhere:1`

**ID:** `SYMBOL-e51d1f73eb12ec8f` · **Druh:** callback · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:129`

```dart
(p)
```

Najde mezi více ručními kandidáty poslední použité ID pera.

**Stálá role callbacku:** `cartridge.manual-dose.match-last-pen`

**Vstupy:** Kandidát p a zachycené lastId z prefs.

**Výstup:** bool p.penId == lastId.

**Postup:** Přesná shoda ID; firstWhere vrací první vyhovující kandidát.

**Vedlejší účinky:** Pouze porovnání v paměti.

**Chyby a meze:** Null nebo zastaralé lastId nevyhodí chybu, protože call má vlastní orElse.

**Volající a návaznosti:** onDoseRecorded po _getLastPenForType, pouze pokud cand.length > 1.

**Čas a souběh:** Kandidáti už jsou vyfiltrováni do cand. Preference se načte až při cand.length > 1 a před následným firstWhere; callback ji znovu neobnovuje.

<a id="symbol-254be927399c1539"></a>
### `InsulinCartridgeService.onDoseRecorded.@orElse:1`

**ID:** `SYMBOL-254be927399c1539` · **Druh:** callback · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:130`

```dart
()
```

Poskytne první vhodné pero, když uložené poslední ID mezi kandidáty není.

**Stálá role callbacku:** `cartridge.manual-dose.fallback-first-pen`

**Vstupy:** Zachycený cand s délkou větší než 1.

**Výstup:** cand.first jako PenConfig.

**Postup:** Vrátí první podle uloženého pořadí; žádná další preference.

**Vedlejší účinky:** Bez I/O nebo změny konfigurace.

**Chyby a meze:** Bezpečnost cand.first plyne z vnější podmínky >1, nikoli z vlastní kontroly callbacku.

**Volající a návaznosti:** firstWhere.orElse v onDoseRecorded.

**Čas a souběh:** Synchronní fallback v jednom snapshotu; nemusí to být naposledy používané nebo nejplnější pero.

<a id="symbol-bdf55ec370501a34"></a>
### `InsulinCartridgeService.onNfcDosesImported`

**ID:** `SYMBOL-bdf55ec370501a34` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:179`

```dart
Future<NfcCartridgeDeductResult> onNfcDosesImported({
    required String penSerial,
    required List<({double amount, DateTime timestamp})> doses,
    double carryUnits = 0,
  })
```

Započte předané nové NFC dávky do náplně a jehly s nezávislými časovými kotvami.

**Vstupy:** Neprázdné penSerial, list recordů amount/timestamp a carryUnits=0.

**Výstup:** Future\<NfcCartridgeDeductResult>; při změně vrátí pen až po await setPenConfigs, jinak stav bez pen.

**Postup:** Nejdřív empty-ID/empty-work větve, pak první konfigurace podle ID. Náplň: kladný carry plus kladné dávky, které nejsou před cartridgeChangedAt; next clamp od nuly. Jehla: počet kladných dávek, které nejsou před needleChangedAt; carry vpich nepřidává.

**Vedlejší účinky:** Při changed zapíše celý list konfigurací a loguje. Nevytváří DB dávky, nečte/nenuluje dluh a nespouští připomínky.

**Chyby a meze:** Metoda nemá vlastní catch: výjimka, kterou závislost propustí, se propaguje. Konkrétní UserSettingsService ale běžné chyby storage/JSON při getPenConfigs převádí na prázdný list, takže zde mohou skončit jako penNotFound. failed vzniká až v obálce. Bez dedup, isFinite guardu nebo horního limitu carry. deductedUnits je součet před clampem a nemusí odpovídat skutečnému snížení zůstatku.

**Volající a návaznosti:** applyNfcDeductWithDebt pro běžný scan; AddPenWizard volá přímo s nově vloženými dávkami a bez carry.

**Čas a souběh:** Rovnost timestamp s kotvou se započte, jen isBefore se vynechá. Carry nemá timestamp filtr. Novost dávky musí zajistit caller; opakovaný stejný vstup může odečítat znovu.

<a id="symbol-f16d3e0b645d7022"></a>
### `InsulinCartridgeService.onNfcDosesImported.@indexWhere:1`

**ID:** `SYMBOL-f16d3e0b645d7022` · **Druh:** callback · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:195`

```dart
(p)
```

Vyhledá index konfigurace pera pro NFC balíček.

**Stálá role callbacku:** `cartridge.nfc-deduct.match-pen`

**Vstupy:** p z pens a penSerial vstupní metody.

**Výstup:** bool přesné shody p.penId s penSerial.

**Postup:** indexWhere skončí na první shodě; negativní index vnější metoda převádí na penNotFound.

**Vedlejší účinky:** Bez zápisu nebo normalizace ID.

**Chyby a meze:** Nevynucuje unikátnost více konfigurací se stejným ID a nekontroluje insulinType.

**Volající a návaznosti:** onNfcDosesImported po getPenConfigs.

**Čas a souběh:** Porovnání jednoho načteného listu; během await zápisu se znovu neověřuje existence pera.

<a id="symbol-2b1bbfd46b36556f"></a>
### `InsulinCartridgeService.applyNfcDeductWithDebt`

**ID:** `SYMBOL-2b1bbfd46b36556f` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:286`

```dart
Future<NfcCartridgeDeductResult> applyNfcDeductWithDebt({
    required String penSerial,
    required List<({double amount, DateTime timestamp})> insertedDoses,
  })
```

Obalí běžný NFC odečet přesunem starého dluhu před odečet a pokusem o obnovu dluhu při nevyřízeném výsledku.

**Vstupy:** penSerial a insertedDoses, které caller již skutečně vložil do DB.

**Výstup:** Future\<NfcCartridgeDeductResult>; empty ID vrátí penNotFound, zachycený odečet failed. Výsledek nemá zvláštní stav selhání zápisu dluhu.

**Postup:** Načte owed, chybu přečtení loguje s owed=0; sečte jen kladné nové částky bez časového filtru. Při owed>0 nejdřív nastaví dluh 0; pouze úspěšný await nastaví carried=owed. Zavolá základní odečet. Při !debtSettled zkusí uložit clamp(owed+sumInserted,0,300).

**Vedlejší účinky:** Oddělené secure-storage zápisy dluhu a konfigurace; catch loguje maskSerial. Připomínky zůstávají mimo tento try, takže jejich chyba sama nevyrobí dluh.

**Chyby a meze:** Úspěšné přednulování a pozdější odečet nejsou atomické; přerušení mezi nimi může dluh ztratit. Neúspěšná obnova může po failed ponechat jiný stav než návrat napovídá. Settings může chybu read skrýt jako prázdnou mapu.

**Volající a návaznosti:** Běžný PenScanHelper pro serialMatchedConfig == true; insertedDoses skládá z imported.inserted, nikoli z raw watermark seznamu. Wizard tuto obálku nevolá.

**Čas a souběh:** Při selhání přednulování se owed do tohoto odečtu nepředá a na true výsledku se pak už nemaže; může zůstat do příště. Bez locku/generačního guardu nebo transakce s DB importem.

<a id="symbol-a59948acbf55e39f"></a>
### `InsulinCartridgeService.applyNfcDeductWithDebt.@fold:1`

**ID:** `SYMBOL-a59948acbf55e39f` · **Druh:** callback · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:306`

```dart
(a, d)
```

Sečte kladné částky nového skenu pro případnou obnovu dluhu.

**Stálá role callbacku:** `cartridge.nfc-debt.sum-positive-inserted-units`

**Vstupy:** Akumulátor a, record d; počáteční hodnota fold je 0.

**Výstup:** a + d.amount pouze když amount > 0, jinak a.

**Postup:** Filtruje kladnost přes ternární výraz; nepřihlíží k času výměny náplně/jehly.

**Vedlejší účinky:** Pouze výpočet sumInserted v paměti.

**Chyby a meze:** Součet není totéž jako pozdější časově způsobilý odečet. Nevynucuje konečnost nebo jedinečnost rekordů.

**Volající a návaznosti:** applyNfcDeductWithDebt před early-return a přednulováním owed.

**Čas a souběh:** Synchronní agregace celého insertedDoses snapshotu; výsledný dluh se až potom omezuje stropem 300 U.

<a id="symbol-284a3820d5fb0a0c"></a>
### `InsulinCartridgeService.changeCartridge`

**ID:** `SYMBOL-284a3820d5fb0a0c` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:363`

```dart
Future<PenConfig?> changeCartridge(String penId, {double? fullU})
```

Nastaví nalezenému peru novou plnou náplň a potom se pokusí zahodit dluh staré náplně.

**Vstupy:** penId a optional fullU.

**Výstup:** Future<PenConfig?>; null při nenalezeném ID, jinak updated po uložení konfigurace i pokusu o dluh.

**Postup:** Volba objemu fullU ?? stávající full ?? 300; nastaví full i remaining na objem, cartridgeChangedAt=now a trackingEnabled=true. Po setPenConfigs zkusí setPenPendingDeduct(id,0).

**Vedlejší účinky:** Zápis konfigurace může vyvolat backup hook; zvláštní zápis dluhu. Jehlu, nízký práh, zásoby a notifikační frontu nemění.

**Chyby a meze:** Objem neclampuje ani nevaliduje konečnost. Chyba konfigurace propaguje; chyba nulování dluhu se pouze loguje a updated se přesto vrátí. Nenulový starý dluh může přežít novou náplň.

**Volající a návaznosti:** Ve skutečných mobile/lib voláních nebyla nalezena aktivní vnější invokace této metody; komentář zmiňuje historickou notifikační akci. UI používá vlastní save + onCartridgeReplacedInUi.

**Čas a souběh:** Now je čas provedení, ne čas uživatelem zpětně zadané výměny. Oba zápisy jsou oddělené; bez serializace vůči NFC.

<a id="symbol-2b78d72c4592806d"></a>
### `InsulinCartridgeService.changeCartridge.@indexWhere:1`

**ID:** `SYMBOL-2b78d72c4592806d` · **Druh:** callback · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:365`

```dart
(p)
```

Najde index pera pro přímou výměnu náplně.

**Stálá role callbacku:** `cartridge.replace.match-pen`

**Vstupy:** Konfigurace p a požadované penId.

**Výstup:** bool p.penId == penId.

**Postup:** Přesná shoda; první výskyt vyhrává.

**Vedlejší účinky:** Žádná změna během vyhledávání.

**Chyby a meze:** Nevytváří chybějící pero a neověřuje jedinečnost. Vnější metoda z -1 vrátí null.

**Volající a návaznosti:** changeCartridge po načtení settings.

**Čas a souběh:** Synchronní před zápisem full/remaining; nesrovnává datum výměny nebo účet.

<a id="symbol-deceb76d656b0d78"></a>
### `InsulinCartridgeService.onCartridgeReplacedInUi`

**ID:** `SYMBOL-deceb76d656b0d78` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:396`

```dart
Future<bool> onCartridgeReplacedInUi(String penId)
```

Po již uložené výměně nebo ruční korekci zůstatku z UI požádá o smazání starého dluhu.

**Vstupy:** String penId; metoda sama nemá PenConfig nebo výměnný objem.

**Výstup:** Future\<bool>: true po dokončení setteru, false po zachycené výjimce.

**Postup:** Try await _settings.setPenPendingDeduct(penId,0), return true; catch maskovaně loguje a vrátí false.

**Vedlejší účinky:** Pouze zapisuje mapu dluhu, neukládá náplň, neodečítá zásoby a neruší připomínku.

**Chyby a meze:** True není nový read-back důkaz; prázdné ID settings bez zápisu přijme. commitPenEdit návratový bool tohoto callbacku ignoruje a po úspěšném save sám vrací true.

**Volající a návaznosti:** InsulinPensPage commitPenEdit předává tear-off po savePen; cartridge.nulovatDluhPoUlozeni zahrnuje i potvrzenou ruční korekci.

**Čas a souběh:** Volat má smysl po uložené nové pravdě UI; dva kroky nejsou transakce. Metoda nevlastní account/generation guard.

<a id="symbol-dbd0af8b86a7ae07"></a>
### `InsulinCartridgeService.changeNeedle`

**ID:** `SYMBOL-dbd0af8b86a7ae07` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:410`

```dart
Future<PenConfig?> changeNeedle(String penId)
```

Vynuluje počet vpichů a zapne hlídání nové jehly nalezeného pera.

**Vstupy:** String penId.

**Výstup:** Future<PenConfig?>; null pokud pero není, jinak uložený updated snapshot.

**Postup:** První shoda ID; copyWith count=0, needleChangedAt=now, needleTrackingEnabled=true; uloží celý list.

**Vedlejší účinky:** Zápis konfigurace a možný backup hook. Zrušení připomínky jehly provádí caller zvlášť.

**Chyby a meze:** Bez catch, bez změny max vpichů nebo dluhu náplně. Zápis nebo lookup úložiště může selhat mimo tuto metodu.

**Volající a návaznosti:** InsulinEntry fallback při _newNeedle a žádném target výsledku z ruční dávky; poté volá resetNeedleForPen.

**Čas a souběh:** Tato metoda nastaví count 0; onDoseRecorded(resetNeedle:true) nastavuje po resetu count 1. Now je provedení změny.

<a id="symbol-4a9c262dfc5478a5"></a>
### `InsulinCartridgeService.changeNeedle.@indexWhere:1`

**ID:** `SYMBOL-4a9c262dfc5478a5` · **Druh:** callback · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:412`

```dart
(p)
```

Vyhledá konfiguraci pro samostatnou výměnu jehly.

**Stálá role callbacku:** `cartridge.needle-replace.match-pen`

**Vstupy:** p a zachycené penId.

**Výstup:** bool rovnosti ID.

**Postup:** První přesná shoda indexWhere, bez podmínky needleTrackingEnabled.

**Vedlejší účinky:** Pouze čtení objektu v paměti.

**Chyby a meze:** Hlídání může být dosud vypnuté; vnější changeNeedle ho po nalezení zapne. Chybějící ID vede na null.

**Volající a návaznosti:** changeNeedle nad listem settings.

**Čas a souběh:** Synchronní; nesrovnává časy staré jehly nebo dávky.

<a id="symbol-920c4603645d540f"></a>
### `InsulinCartridgeService.correctRemaining`

**ID:** `SYMBOL-920c4603645d540f` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:425`

```dart
Future<PenConfig?> correctRemaining(String penId, double remainingU)
```

Nahradí ručně evidovaný zůstatek ne zápornou hodnotou bez změny data výměny.

**Vstupy:** penId a double remainingU.

**Výstup:** Future<PenConfig?>; null pokud ID chybí, jinak updated po await zápisu.

**Postup:** Najde první pero; copyWith remainingU.clamp(0.0,double.infinity).toDouble(); uloží list.

**Vedlejší účinky:** Zápis PenConfig a možný backup hook.

**Chyby a meze:** Neomezuje na cartridgeFullU, neověřuje isFinite, nezapíná tracking, nemaže dluh a neruší připomínku. Aktivní přímý vnější caller nebyl v mobile/lib nalezen; UI ukládá vlastní draft.

**Volající a návaznosti:** Ve zdroji existuje jako public helper, vlastní tělo používá indexWhere a setPenConfigs.

**Čas a souběh:** Nemění cartridgeChangedAt ani needleChangedAt; nemá ochranu proti souběžnému odečtu.

<a id="symbol-b3fdce1b18b5cc57"></a>
### `InsulinCartridgeService.correctRemaining.@indexWhere:1`

**ID:** `SYMBOL-b3fdce1b18b5cc57` · **Druh:** callback · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:427`

```dart
(p)
```

Vybere první pero, jehož ruční zůstatek má být opraven.

**Stálá role callbacku:** `cartridge.correct-remaining.match-pen`

**Vstupy:** p a požadované penId.

**Výstup:** bool rovnosti p.penId a penId.

**Postup:** Přesný indexWhere bez dalších podmínek tracking/type.

**Vedlejší účinky:** Bez I/O nebo změny kandidáta.

**Chyby a meze:** Více shod nezpracuje; neexistující ID řeší vnější null větev.

**Volající a návaznosti:** correctRemaining po settings.getPenConfigs.

**Čas a souběh:** Synchronní krok před jednotlivým read-modify-write, bez nového načtení před zápisem.

<a id="symbol-5fb5654e9d23f1aa"></a>
### `InsulinCartridgeService.averageDailyU`

**ID:** `SYMBOL-5fb5654e9d23f1aa` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:439`

```dart
Future<double> averageDailyU(String type)
```

Spočítá odhad průměrné denní spotřeby z dostupných neprostřikových dávek vybraného typu.

**Vstupy:** String type; now z DateTime.now a DAO okno od now−30 dní do now včetně.

**Výstup:** Future\<double>; 0 při nulovém počtu typed řádků, jinak total / max(days,1).

**Postup:** DAO vylučuje isDeleted/isPrime a řadí sestupně; služba filtruje exact insulinType, sečte amount, vezme nejstarší timestamp a vytvoří lokální DateTime jeho data o půlnoci. Days je now.difference(půlnoc).inDays.

**Vedlejší účinky:** Čtení DAO, žádný zápis. Výpočet zahrnuje všechna pera daného typu v dostupné DB, nemá penSerial parametr.

**Chyby a meze:** Není pevný dělitel 30 ani počet dnů s dávkou; jediná dávka stačí k nenulovému výpočtu. Žádný klinický target, minimální velikost vzorku nebo vlastní konečnostní filtr. Chyby DAO propagují.

**Volající a návaznosti:** recommendThresholdU a InsulinPensPage statistika/badge; slouží k orientační projekci zásoby, nikoli k návrhu dávky.

**Čas a souběh:** Každé volání má vlastní now. Půlnoc je konstruktor místního DateTime; inDays měří celé trvání, ne explicitní kalendářní či profilovou časovou zónu.

<a id="symbol-15edc9f41e9d0a21"></a>
### `InsulinCartridgeService.averageDailyU.@where:1`

**ID:** `SYMBOL-15edc9f41e9d0a21` · **Druh:** callback · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:445`

```dart
(r)
```

Omezí denní spotřebu na požadovaný typ inzulínu.

**Stálá role callbacku:** `cartridge.daily-average.filter-type`

**Vstupy:** DAO row r a type.

**Výstup:** bool r.insulinType == type.

**Postup:** Exact string match po DAO filtru deleted/prime a okna.

**Vedlejší účinky:** Pouze filtr listu v paměti.

**Chyby a meze:** Neodděluje konkrétní pero, podtyp nebo zdroj dávky.

**Volající a návaznosti:** averageDailyU před sum/min.

**Čas a souběh:** Zachovává pořadí DAO snapshotu; časový filtr už vykonal DAO.

<a id="symbol-63ec3334e7f29dfe"></a>
### `InsulinCartridgeService.averageDailyU.@fold:1`

**ID:** `SYMBOL-63ec3334e7f29dfe` · **Druh:** callback · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:447`

```dart
(s, r)
```

Sečte množství všech typově vybraných dávek pro denní průměr.

**Stálá role callbacku:** `cartridge.daily-average.sum-units`

**Vstupy:** Akumulátor s, row r a počáteční 0.

**Výstup:** s + r.amount jako double.

**Postup:** Přičítá každé amount bez další podmínky kladnosti.

**Vedlejší účinky:** Čistá aritmetika nad listem.

**Chyby a meze:** Nepřidává isFinite/positive guard a nepočítá různé dny; filtry prime/deleted pocházejí z DAO.

**Volající a návaznosti:** averageDailyU po typed.isEmpty guardu.

**Čas a souběh:** Synchronní sumace snapshotu, ne průběžná denní agregace.

<a id="symbol-a6e143ee77fdd5d8"></a>
### `InsulinCartridgeService.averageDailyU.@map:1`

**ID:** `SYMBOL-a6e143ee77fdd5d8` · **Druh:** callback · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:449`

```dart
(r)
```

Vydělí timestampy typově vybraných řádků pro hledání nejstarší dávky.

**Stálá role callbacku:** `cartridge.daily-average.select-timestamp`

**Vstupy:** Jeden typed row r.

**Výstup:** r.timestamp jako DateTime.

**Postup:** Pouhý výběr pole před reduce.

**Vedlejší účinky:** Žádná změna časové zóny nebo DB.

**Chyby a meze:** Nevytváří seznam unikátních kalendářních dnů a nezaokrouhluje čas.

**Volající a návaznosti:** averageDailyU po neprázdném typed guardu.

**Čas a souběh:** Předává původní timestamp; lokální půlnoc se konstruuje až ve vnější metodě.

<a id="symbol-cdfd8d4aca5a8be3"></a>
### `InsulinCartridgeService.averageDailyU.@reduce:1`

**ID:** `SYMBOL-cdfd8d4aca5a8be3` · **Druh:** callback · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:450`

```dart
(a, b)
```

Vybere dřívější ze dvou timestampů, aby denní dělitel začínal nejstarším záznamem.

**Stálá role callbacku:** `cartridge.daily-average.earliest-timestamp`

**Vstupy:** DateTime a a b z mapovaných typed řádků.

**Výstup:** a pokud a.isBefore(b), jinak b.

**Postup:** Opakované minimum; při stejném okamžiku vybere b.

**Vedlejší účinky:** Čisté porovnání okamžiků.

**Chyby a meze:** Reduce je bezpečný díky předchozímu typed.isEmpty guardu; sám prázdný vstup neřeší.

**Volající a návaznosti:** averageDailyU v typed.map(timestamp).reduce.

**Čas a souběh:** Neopírá se o první/poslední pozici DAO sortu a nevybírá nejstarší den celé historie mimo 30denní okno.

<a id="symbol-989b250885a4424a"></a>
### `InsulinCartridgeService.averageDoseU`

**ID:** `SYMBOL-989b250885a4424a` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:458`

```dart
Future<double> averageDoseU(String type)
```

Spočítá průměrnou velikost jedné neprostřikové dávky vybraného typu v posledním 30denním okně.

**Vstupy:** String type; vlastní now, DAO from now−30 dní/to now.

**Výstup:** Future\<double>; 0 pro žádné typed řádky, jinak total / typed.length.

**Postup:** Stejný DAO filtr deleted/prime a inclusive čas jako denní průměr, exact typ, fold amount, dělení počtem řádků.

**Vedlejší účinky:** Čtení DAO bez zápisu nebo změny náplně.

**Chyby a meze:** Žádný minimální počet vzorků, penId filtr nebo klinická dávková rada; výjimka DAO propaguje a částky se znovu nevalidují.

**Volající a návaznosti:** PenCartridgeSection._loadStats pro počet přibližných dávek u remaining / avgDose.

**Čas a souběh:** Vlastní now znamená jiné okamžité okno než samostatně volaný averageDailyU; výsledky nejsou jeden atomický statistický snapshot.

<a id="symbol-fbc4606adcd00195"></a>
### `InsulinCartridgeService.averageDoseU.@where:1`

**ID:** `SYMBOL-fbc4606adcd00195` · **Druh:** callback · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:464`

```dart
(r)
```

Vyfiltruje typ pro průměr jedné dávky.

**Stálá role callbacku:** `cartridge.dose-average.filter-type`

**Vstupy:** Row r a zachycené type.

**Výstup:** bool r.insulinType == type.

**Postup:** Přesné typové porovnání, bez penSerial/podtypu.

**Vedlejší účinky:** Pouze výběr řádků po DAO načtení.

**Chyby a meze:** Nečiní množství dávky platným nebo klinicky vhodným.

**Volající a návaznosti:** averageDoseU před empty guardem a sumací.

**Čas a souběh:** Synchronně nad druhým, samostatně načteným 30denním oknem.

<a id="symbol-3e62270a77e7fe49"></a>
### `InsulinCartridgeService.averageDoseU.@fold:1`

**ID:** `SYMBOL-3e62270a77e7fe49` · **Druh:** callback · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:466`

```dart
(s, r)
```

Získá součet jednotek pro průměr jedné dávky.

**Stálá role callbacku:** `cartridge.dose-average.sum-units`

**Vstupy:** Akumulátor s a typed row r; fold začíná 0.

**Výstup:** s + r.amount.

**Postup:** Přičte bez vlastního kladnostního filtru; vnější metoda následně dělí počtem rows.

**Vedlejší účinky:** Bez I/O a bez vedlejší změny.

**Chyby a meze:** Nejde o součet zůstatků per nebo celkovou spotřebu včetně prostřiků, protože DAO prime vyloučilo.

**Volající a návaznosti:** averageDoseU po ověření neprázdného typed listu.

**Čas a souběh:** Jednorázová synchronní sumace; žádné vážení podle času.

<a id="symbol-b0c12634c6e5bf83"></a>
### `InsulinCartridgeService.recommendThresholdU`

**ID:** `SYMBOL-b0c12634c6e5bf83` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:472`

```dart
Future<double> recommendThresholdU(String type)
```

Odvodí orientační zásobní práh ze tří násobků denní spotřeby.

**Vstupy:** String type; await averageDailyU(type).

**Výstup:** Future\<double>: 0 pro avg <= 0, jinak (avg * 3).roundToDouble().

**Postup:** Použije konstantu recommendReserveDays=3, ne current full/remaining; zaokrouhlí na celé jednotky reprezentované double.

**Vedlejší účinky:** Nepřímo čte DAO; pouze návrh čísla, sám práh neuloží ani nespustí upozornění.

**Chyby a meze:** Žádný clamp na plný objem, minimální počet dnů nebo odborná validace. Avg <=0 může být prázdno i součet nekladných dat; chyba/nemající konečnostní guard z averageDailyU se zde neopravuje.

**Volající a návaznosti:** PenCartridgeSection._loadStats a AddPenWizard._recommendThreshold; UI teprve přijme/zobrazí návrh. Připomínkový service čte uložený threshold nezávisle.

**Čas a souběh:** Každý návrh znovu načte vlastní now okno přes averageDailyU; není to nastavená periodická aktualizace prahu.

<a id="symbol-de4d1893fc130404"></a>
### `InsulinCartridgeService._replacePen`

**ID:** `SYMBOL-de4d1893fc130404` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:479`

```dart
Future<void> _replacePen(PenConfig updated)
```

Nahradí první konfiguraci shodného ID novým snapshotem pera.

**Vstupy:** PenConfig updated; znovu načte aktuální list settings.

**Výstup:** Future\<void>; nenalezené ID tiše skončí.

**Postup:** getPenConfigs, první indexWhere, případně list[idx]=updated a await setPenConfigs.

**Vedlejší účinky:** Celolistový secure-storage zápis a případný backup hook.

**Chyby a meze:** Updated vzniklo dříve a může přepsat mezitím změněná pole téhož pera. Chybějící ID se nehlásí, chyby zápisu jinak propagují.

**Volající a návaznosti:** Pouze onDoseRecorded; ten potom vrátí updated i při tichém nenalezení.

**Čas a souběh:** Nové načtení chrání jen výchozí ostatní položky, není to compare-and-swap nebo zámek proti dalšímu zápisu.

<a id="symbol-2853246f564c82ff"></a>
### `InsulinCartridgeService._replacePen.@indexWhere:1`

**ID:** `SYMBOL-2853246f564c82ff` · **Druh:** callback · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:481`

```dart
(p)
```

Najde aktuální index pera odpovídajícího updated snapshotu.

**Stálá role callbacku:** `cartridge.replace-snapshot.match-pen`

**Vstupy:** p z nově načteného listu a updated.penId.

**Výstup:** bool p.penId == updated.penId.

**Postup:** První shoda přesného ID.

**Vedlejší účinky:** Bez změny listu během hledání.

**Chyby a meze:** Neověřuje, zda ostatní pole odpovídají původnímu stavu před odečtem.

**Volající a návaznosti:** _replacePen v ruční cestě onDoseRecorded.

**Čas a souběh:** Synchronní predikát po druhém čtení; neposkytuje verzi/generaci pro následný zápis.

<a id="symbol-eb26ece62108d69b"></a>
### `InsulinCartridgeService._getLastPenForType`

**ID:** `SYMBOL-eb26ece62108d69b` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:487`

```dart
Future<String?> _getLastPenForType(String type)
```

Načte poslední ručně vybrané ID pera pro jeden typ inzulínu.

**Vstupy:** String type skládající suffix klíče last_pen_for_$type.

**Výstup:** Future<String?>; chybějící klíč vrátí null.

**Postup:** SharedPreferences.getInstance a getString přesného odvozeného klíče.

**Vedlejší účinky:** Čtení běžných prefs, oddělených od secure-storage PenConfig.

**Chyby a meze:** Bez reload, catch, account suffixu nebo validace existence ID. Neplatné ID řeší až fallback firstWhere.

**Volající a návaznosti:** onDoseRecorded jen při více ručních kandidátech.

**Čas a souběh:** Může vycházet z cache aktuálního isolatu; samo neřídí změnu účtu ani souběh writerů.

<a id="symbol-18e4805048da48ba"></a>
### `InsulinCartridgeService._setLastPenForType`

**ID:** `SYMBOL-18e4805048da48ba` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_service.dart:492`

```dart
Future<void> _setLastPenForType(String type, String penId)
```

Zapamatuje ID pera vybraného pro ruční dávku určitého typu.

**Vstupy:** String type a penId.

**Výstup:** Future\<void>; bool vrácené setString se nevyhodnotí.

**Postup:** getInstance, await setString(last_pen_for_$type, penId).

**Vedlejší účinky:** Zápis běžné preference po pokusu o uložení konfigurace.

**Chyby a meze:** Bez catch, reload, identifikátoru účtu nebo potvrzení read-back. False ze setteru nevyvolá vlastní chybu, výjimka propaguje.

**Volající a návaznosti:** onDoseRecorded pro null/prázdné penSerial po _replacePen.

**Čas a souběh:** Není součást transakce s konfigurací; chyba může přijít až po již uloženém odečtu.
