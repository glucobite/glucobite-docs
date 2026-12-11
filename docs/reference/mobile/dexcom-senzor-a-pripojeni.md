# Dexcom: přesná reference detailu a připojení

[Rozcestník](../../README.md) · [Technické souvislosti](../../technika/dexcom-senzor-a-pripojeni.md) · [Mobilní Share služba](dexcom-share-sluzba.md) · [Postup pro uživatele](../../uzivatel/dexcom.md)

Popis vychází ze zdrojového snímku ověřeného 25. 10. 2026; dostupnost v konkrétní instalaci se samostatně ověřuje podle její verze. Oba soubory obsahují dohromady 68 inventarizovaných položek a 40 doplňkových polí. Uložený AST určuje přesný rozsah; význam každé položky je přezkoumán individuálně. Konstruktor, State a callback proto mají samostatný záznam. Pozice callbacku v názvu je inventární identita; stabilní roli uvádí příslušný záznam. Žádný průchod na telefonu se při tomto přezkumu neprováděl.

<a id="symbol-365e7606cf0ee6aa"></a>

## SYMBOL-365e7606cf0ee6aa — SensorDexcomPage

Zdroj: `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 31–37. SHA-256 `c9f587fd91ddb75ca68d96e1e700d6a897658d026c1f9a29a9caef4d1794c6cc`.

```dart
class SensorDexcomPage extends StatefulWidget
```

**Účel:** Otevírá samostatný detail Dexcomu včetně připojovací dlaždice.

**Vstupy:** Volitelný widget key; další stav získá vlastní State.

**Výstup:** StatefulWidget pro route /sensor-dexcom.

**Postup a větve:** createState vytvoří jeden _SensorDexcomPageState.

**Vedlejší účinky:** Samotný obal nic nestahuje ani neukládá.

**Chyby a omezení:** Přítomnost route není důkaz dostupného cloudu nebo podpory fyzického senzoru.

**Volající:** AppRouter builder; SensorHubPage otevře route.

**Životní cyklus:** Žije do odstranění stránky z navigace.


<a id="symbol-872ca48e86aa42ea"></a>

## SYMBOL-872ca48e86aa42ea — SensorDexcomPage.new

Zdroj: `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 33–33. SHA-256 `c9f587fd91ddb75ca68d96e1e700d6a897658d026c1f9a29a9caef4d1794c6cc`.

```dart
const SensorDexcomPage({super.key})
```

**Účel:** Sestaví neměnný obal detailu Dexcomu.

**Vstupy:** Volitelný super.key.

**Výstup:** Nový const SensorDexcomPage.

**Postup a větve:** Předá klíč StatefulWidget.

**Vedlejší účinky:** Žádné I/O ani inicializace služby.

**Chyby a omezení:** Nekontroluje účet, dostupnost DAO ani připojení.

**Volající:** AppRouter builder pro /sensor-dexcom.

**Životní cyklus:** Konstrukce před createState.


<a id="symbol-1c530d9b3a8811ad"></a>

## SYMBOL-1c530d9b3a8811ad — SensorDexcomPage.createState

Zdroj: `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 35–36. SHA-256 `c9f587fd91ddb75ca68d96e1e700d6a897658d026c1f9a29a9caef4d1794c6cc`.

```dart
State<SensorDexcomPage> createState()
```

**Účel:** Při připojení widgetu vytvoří jeho místní stav.

**Vstupy:** Instance SensorDexcomPage.

**Výstup:** Nový _SensorDexcomPageState.

**Postup a větve:** Vrátí novou instanci bez parametrů.

**Vedlejší účinky:** Alokace State, zatím bez I/O.

**Chyby a omezení:** Nevytváří novou DexcomShareService; ta zůstává singletonem.

**Volající:** Flutter lifecycle SensorDexcomPage.

**Životní cyklus:** Každé nové připojení stránky má nový snapshot.


<a id="symbol-926e31c6c48a265f"></a>

## SYMBOL-926e31c6c48a265f — _SensorDexcomPageState

Zdroj: `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 39–580. SHA-256 `c9f587fd91ddb75ca68d96e1e700d6a897658d026c1f9a29a9caef4d1794c6cc`.

```dart
class _SensorDexcomPageState extends State<SensorDexcomPage>
```

**Účel:** Vlastní místní snímek připojení, hodnot, historie, denní statistiky a životnosti.

**Vstupy:** Singleton služby, UserSettings, DAO a volitelná SensorSessionService.

**Výstup:** Načítaný/načtený strom stránky.

**Postup a větve:** initState spustí _loadData; build skládá karty a samostatnou DexcomConnectionTile.

**Vedlejší účinky:** Při načtení čte místní úložiště a mění svůj State.

**Chyby a omezení:** Nemá subscription, vlastní timer, souhrnný catch ani callback z připojovací dlaždice.

**Volající:** SensorDexcomPage.createState; jeho metody a refresh.

**Životní cyklus:** Asynchronní snímek; mounted chrání konečné UI, nikoli celé čtení nebo konzistenci více await.


<a id="symbol-8ecb26ecceecb786"></a>

## SYMBOL-8ecb26ecceecb786 — _SensorDexcomPageState.initState

Zdroj: `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 79–83. SHA-256 `c9f587fd91ddb75ca68d96e1e700d6a897658d026c1f9a29a9caef4d1794c6cc`.

```dart
void initState()
```

**Účel:** Zahájí první načtení detailu.

**Vstupy:** Nově připojený State.

**Výstup:** void; zahájená _loadData Future.

**Postup a větve:** Zavolá super.initState a _loadData bez await.

**Vedlejší účinky:** Čtení začne v delegované metodě.

**Chyby a omezení:** Nemá vlastní catch; chybu načítání nepřevádí na chybovou obrazovku.

**Volající:** Flutter při vytvoření _SensorDexcomPageState.

**Životní cyklus:** Jen při init; nikoli automaticky při změně služby nebo dni.


<a id="symbol-be83c120c90d6ced"></a>

## SYMBOL-be83c120c90d6ced — _SensorDexcomPageState._loadData

Zdroj: `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 85–179. SHA-256 `c9f587fd91ddb75ca68d96e1e700d6a897658d026c1f9a29a9caef4d1794c6cc`.

```dart
Future<void> _loadData()
```

**Účel:** Sestaví aktuální místní snímek detailu Dexcomu.

**Vstupy:** Connected/region/cíle ze settings; 12 posledních dexcom_share řádků; všechny nesmazané řádky dne z DAO; service stav; zaznamenaná Dexcom session.

**Výstup:** Future\<void>; poslední hodnota, historie, trend, denní statistiky a flags v State.

**Postup a větve:** Loading=true; sekvenční settings a DAO; den je místní půlnoc..now včetně; vyfiltruje přesný source; počítá bodový průměr/min/max a inclusive inRange/N*100. Nejnovější DB řádek má přednost před service lastReading. Historii obrátí pro calculateTrend. Zkusí activeForFamily(dexcom), načte živé rodiny a mounted publikuje.

**Vedlejší účinky:** Čte místní DB/preferences/služby; loading dočasně odstraní tile, jeho remount může samostatně GET server status. Sama nevolá Dexcom fetch/login.

**Chyby a omezení:** Výjimka mimo úzký session catch může ponechat loading=true. Nefiltruje konečnost ani kalibrační body; nemá request generation/single-flight; pozdější odpověď může přepsat novější snapshot.

**Volající:** initState; RefreshIndicator; tlačítko Obnovit při _connected.

**Životní cyklus:** Jednotlivé await nejsou atomický snímek; konečná mounted kontrola neověří stejný účet ani pořadí souběžných reloadů.


<a id="symbol-5c013002d03c19bc"></a>

## SYMBOL-5c013002d03c19bc — _SensorDexcomPageState._loadData.@setState:1

Zdroj: `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 86–86. SHA-256 `c9f587fd91ddb75ca68d96e1e700d6a897658d026c1f9a29a9caef4d1794c6cc`.

```dart
()
```

Stabilní role: `dexcom.detail.load.begin`.

**Účel:** Označí reload detailu jako rozpracovaný.

**Vstupy:** Mounted State.

**Výstup:** void; _loading=true.

**Postup a větve:** Přiřadí true jedinému flagu.

**Vedlejší účinky:** SetState.

**Chyby a omezení:** Ostatní snapshot pole nevyčistí.

**Volající:** _loadData před prvním await.

**Životní cyklus:** Synchronně po vstupní mounted kontrole.


<a id="symbol-66e7c259a92437b4"></a>

## SYMBOL-66e7c259a92437b4 — _SensorDexcomPageState._loadData.@where:1

Zdroj: `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 110–110. SHA-256 `c9f587fd91ddb75ca68d96e1e700d6a897658d026c1f9a29a9caef4d1794c6cc`.

```dart
(r)
```

Stabilní role: `dexcom.detail.day.filterSource`.

**Účel:** Vybere Dexcom řádky pro dnešní statistiku.

**Vstupy:** Jeden řádek todayAll.

**Výstup:** Bool přesné rovnosti source.

**Postup a větve:** Porovná source s dexcom_share.

**Vedlejší účinky:** Žádné.

**Chyby a omezení:** Sama nefiltruje kalibrace, konečnost ani datum.

**Volající:** Where v _loadData.

**Životní cyklus:** Synchronní filtr načteného seznamu.


<a id="symbol-5c927901b51f2ef9"></a>

## SYMBOL-5c927901b51f2ef9 — _SensorDexcomPageState._loadData.@map:1

Zdroj: `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 114–114. SHA-256 `c9f587fd91ddb75ca68d96e1e700d6a897658d026c1f9a29a9caef4d1794c6cc`.

```dart
(r)
```

Stabilní role: `dexcom.detail.day.extractValue`.

**Účel:** Získá číselnou hodnotu bodu.

**Vstupy:** GlucoseReadingRow r.

**Výstup:** Value v mmol/L.

**Postup a větve:** Přečte r.value.

**Vedlejší účinky:** Žádné.

**Chyby a omezení:** Hodnotu sama nevaliduje.

**Volající:** Map dnešních Dexcom řádků.

**Životní cyklus:** Synchronní projekce.


<a id="symbol-840dc4a390c86220"></a>

## SYMBOL-840dc4a390c86220 — _SensorDexcomPageState._loadData.@fold:1

Zdroj: `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 115–115. SHA-256 `c9f587fd91ddb75ca68d96e1e700d6a897658d026c1f9a29a9caef4d1794c6cc`.

```dart
(s, v)
```

Stabilní role: `dexcom.detail.day.sum`.

**Účel:** Přičte hodnotu do denního součtu.

**Vstupy:** Double součet s a hodnota v.

**Výstup:** s+v.

**Postup a větve:** Sčítá od počáteční nuly.

**Vedlejší účinky:** Žádné.

**Chyby a omezení:** Nejde o časovou váhu; nefinitní vstupy neošetřuje.

**Volající:** Values.fold v _loadData.

**Životní cyklus:** Pořadí sčítání zachovává pořadí seznamu.


<a id="symbol-25f93dc0df648aeb"></a>

## SYMBOL-25f93dc0df648aeb — _SensorDexcomPageState._loadData.@reduce:1

Zdroj: `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 117–117. SHA-256 `c9f587fd91ddb75ca68d96e1e700d6a897658d026c1f9a29a9caef4d1794c6cc`.

```dart
(a, b)
```

Stabilní role: `dexcom.detail.day.minimum`.

**Účel:** Vybere menší hodnotu pro denní minimum.

**Vstupy:** Double a,b.

**Výstup:** a při a<b, jinak b.

**Postup a větve:** Striktní porovnání.

**Vedlejší účinky:** Žádné.

**Chyby a omezení:** Vnější větev zaručí neprázdný seznam; NaN neošetřuje.

**Volající:** Values.reduce pro minimum.

**Životní cyklus:** Synchronní redukce v pořadí řádků.


<a id="symbol-b8f80f03e99ef66a"></a>

## SYMBOL-b8f80f03e99ef66a — _SensorDexcomPageState._loadData.@reduce:2

Zdroj: `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 118–118. SHA-256 `c9f587fd91ddb75ca68d96e1e700d6a897658d026c1f9a29a9caef4d1794c6cc`.

```dart
(a, b)
```

Stabilní role: `dexcom.detail.day.maximum`.

**Účel:** Vybere větší hodnotu pro denní maximum.

**Vstupy:** Double a,b.

**Výstup:** a při a>b, jinak b.

**Postup a větve:** Striktní porovnání.

**Vedlejší účinky:** Žádné.

**Chyby a omezení:** Vnější větev zaručí neprázdný seznam; NaN neošetřuje.

**Volající:** Values.reduce pro maximum.

**Životní cyklus:** Synchronní redukce.


<a id="symbol-353e0fec4bbdea9a"></a>

## SYMBOL-353e0fec4bbdea9a — _SensorDexcomPageState._loadData.@where:2

Zdroj: `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 120–120. SHA-256 `c9f587fd91ddb75ca68d96e1e700d6a897658d026c1f9a29a9caef4d1794c6cc`.

```dart
(v)
```

Stabilní role: `dexcom.detail.day.personalTargetMembership`.

**Účel:** Posoudí bod vůči osobnímu pásmu.

**Vstupy:** Hodnota v a zachycené cíle tirLow/tirHigh.

**Výstup:** Bool v>=tirLow && v<=tirHigh.

**Postup a větve:** Obě hranice zahrne.

**Vedlejší účinky:** Žádné.

**Chyby a omezení:** Počet bodů není časově vážený TIR; cíle nevaliduje.

**Volající:** Values.where pro počet inRange.

**Životní cyklus:** Synchronně před dělením počtem bodů.


<a id="symbol-4ccddda30eef46a4"></a>

## SYMBOL-4ccddda30eef46a4 — _SensorDexcomPageState._loadData.@map:2

Zdroj: `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 138–138. SHA-256 `c9f587fd91ddb75ca68d96e1e700d6a897658d026c1f9a29a9caef4d1794c6cc`.

```dart
(r)
```

Stabilní role: `dexcom.detail.trend.projectHistory`.

**Účel:** Připraví řádek historie pro UI trend.

**Vstupy:** Řádek z history.reversed.

**Výstup:** GlucoseReading s týmž časem a hodnotou.

**Postup a větve:** Zkopíruje dvě pole.

**Vedlejší účinky:** Nový paměťový objekt.

**Chyby a omezení:** Sama neřadí ani nedoplní service current do prázdné historie.

**Volající:** Map před calculateTrend.

**Životní cyklus:** Obrácené pořadí DAO newest-first.


<a id="symbol-895d7bd81706e133"></a>

## SYMBOL-895d7bd81706e133 — _SensorDexcomPageState._loadData.@setState:2

Zdroj: `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 158–177. SHA-256 `c9f587fd91ddb75ca68d96e1e700d6a897658d026c1f9a29a9caef4d1794c6cc`.

```dart
()
```

Stabilní role: `dexcom.detail.load.publishSnapshot`.

**Účel:** Publikuje načtený snímek detailu.

**Vstupy:** Lokální výsledky čtení a service flags.

**Výstup:** void; snapshot a loading=false.

**Postup a větve:** Přiřadí životnost, rodiny, stav, historii, bod, trend, statistiky a cíle.

**Vedlejší účinky:** SetState.

**Chyby a omezení:** Nekontroluje účet nebo pořadí souběžných reloadů.

**Volající:** Konec _loadData po mounted.

**Životní cyklus:** Jeden synchronní publish po více samostatných await.


<a id="symbol-9d9832a8862d2be0"></a>

## SYMBOL-9d9832a8862d2be0 — _SensorDexcomPageState._regionLabel

Zdroj: `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 181–187. SHA-256 `c9f587fd91ddb75ca68d96e1e700d6a897658d026c1f9a29a9caef4d1794c6cc`.

```dart
static String _regionLabel(AppLocalizations l10n, String? region)
```

**Účel:** Převede uložený kód regionu na popisek detailu.

**Vstupy:** AppLocalizations a nullable region String.

**Výstup:** USA pro us, překlad Japonska pro jp, jinak překlad EU.

**Postup a větve:** Použije switch se společnou default větví.

**Vedlejší účinky:** Bez I/O; pouze nový text.

**Chyby a omezení:** Neznámý či null region se zobrazí jako EU; nejde o validaci konfigurace služby.

**Volající:** build detailu při _connected.

**Životní cyklus:** Synchronní, podle aktuálního jazyka při build.


<a id="symbol-df62abdf0cb122a7"></a>

## SYMBOL-df62abdf0cb122a7 — _SensorDexcomPageState.build

Zdroj: `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 189–551. SHA-256 `c9f587fd91ddb75ca68d96e1e700d6a897658d026c1f9a29a9caef4d1794c6cc`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí lokální snímek a samostatnou připojovací dlaždici.

**Vstupy:** Načtená State pole, theme a AppLocalizations.

**Výstup:** Scaffold s loading nebo RefreshIndicator/ListView.

**Postup a větve:** Ukáže identitu, stav, volitelnou zaznamenanou životnost, poslední hodnotu s GlucoseDisplayGate, historii 12 bodů, dnešní statistiku, Obnovit při _connected=true, informaci Share a tile. Barvy vycházejí z osobních cílů a z barev tématu (`context.gb`, světlý i tmavý režim). Hodnoty mmol/L vypíše na jednu desetinu přes `mmolUi`: desetinná čárka podle jazyka aplikace (en tečka), hodnota ani zaokrouhlení se nemění. TIR na celé procento.

**Vedlejší účinky:** Při build neukládá; připojí child tile, jeho lifecycle může číst server status.

**Chyby a omezení:** Staré číslo se skryje jen v aktuální kartě; historie/statistika zůstávají. Poslední stažení je ve skutečnosti timestamp vybraného měření. Stav nahoře nemusí po připojení v podřízené dlaždici odpovídat tile až do reloadu.

**Volající:** Flutter rebuild po _loadData a změnách prostředí.

**Životní cyklus:** Nemá živý stream ani timer. Samotný rebuild znovu vyhodnotí zobrazitelnost, relativní stáří a životnost; uložený _trend se přepočítá pouze v _loadData.


<a id="symbol-c2224cf0d5a56e70"></a>

## SYMBOL-c2224cf0d5a56e70 — _SensorDexcomPageState._fmtDate

Zdroj: `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 553–560. SHA-256 `c9f587fd91ddb75ca68d96e1e700d6a897658d026c1f9a29a9caef4d1794c6cc`.

```dart
String _fmtDate(AppLocalizations l10n, DateTime dt)
```

**Účel:** Zformátuje datum a hodinu životnosti podle jazyka aplikace.

**Vstupy:** AppLocalizations a DateTime.

**Výstup:** Lokalizovaný text dne, měsíce, roku a HH:mm.

**Postup a větve:** Nejprve dt.toLocal, potom delegace textDatumCasuSenzoru.

**Vedlejší účinky:** Bez zápisu.

**Chyby a omezení:** Jde o formátování předaného okamžiku, ne získání aktivace z Dexcom cloudu.

**Volající:** build životnosti u startedAt a evaluate.endsAt.

**Životní cyklus:** Synchronní převod do zóny zařízení při vykreslení.


<a id="symbol-b6c5fcab2b85889f"></a>

## SYMBOL-b6c5fcab2b85889f — _SensorDexcomPageState._fmtClock

Zdroj: `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 562–566. SHA-256 `c9f587fd91ddb75ca68d96e1e700d6a897658d026c1f9a29a9caef4d1794c6cc`.

```dart
String _fmtClock(DateTime dt)
```

**Účel:** Zobrazí místní hodinu měření v mini-historii.

**Vstupy:** DateTime timestamp řádku.

**Výstup:** HH:mm s dvoumístnými částmi.

**Postup a větve:** Použije toLocal a padLeft pro hodinu/minutu.

**Vedlejší účinky:** Pouze nový řetězec.

**Chyby a omezení:** Neuvádí datum, takže samotný řádek nerozlišuje včerejšek od dneška.

**Volající:** build mini-historie pro každý z 12 řádků.

**Životní cyklus:** Nezaokrouhluje čas ani nemění uložené razítko.


<a id="symbol-e47f0ef559b6760a"></a>

## SYMBOL-e47f0ef559b6760a — _SensorDexcomPageState._timeAgo

Zdroj: `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 568–573. SHA-256 `c9f587fd91ddb75ca68d96e1e700d6a897658d026c1f9a29a9caef4d1794c6cc`.

```dart
String _timeAgo(DateTime dt)
```

**Účel:** Převede timestamp na krátký relativní věk.

**Vstupy:** DateTime a skutečné DateTime.now.

**Výstup:** <1 min, celé minuty nebo celé hodiny a zbytek minut.

**Postup a větve:** Rozdíl.inMinutes<1 vrátí první text; <60 vypíše minuty; jinak inHours a inMinutes%60.

**Vedlejší účinky:** Bez I/O.

**Chyby a omezení:** Budoucí timestamp také projde jako <1 min. Tato funkce sama není freshness gate.

**Volající:** build řádku Poslední stažení a aktualizace poslední hodnoty.

**Životní cyklus:** Věk se znovu vypočte jen při volání; bez vlastního timeru.


<a id="symbol-de412aae46b40aa1"></a>

## SYMBOL-de412aae46b40aa1 — _SensorDexcomPageState._glucoseColor

Zdroj: `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 577–579. SHA-256 `c9f587fd91ddb75ca68d96e1e700d6a897658d026c1f9a29a9caef4d1794c6cc`.

```dart
Color _glucoseColor(double value)
```

**Účel:** Přiřadí hodnotě barvu podle osobního pásma.

**Vstupy:** double value v mmol/L a uložená _tirLow/_tirHigh.

**Výstup:** Barva zóny glykémie z tématu přes `context.gb.forGlucose(value, low: _tirLow, high: _tirHigh)`: pod dolním cílem `gluLow`, nad horním cílem `gluHigh`, jinak `gluIn` (stejný semafor jako zbytek aplikace, ve světlém i tmavém režimu).

**Postup a větve:** `glucoseZone` provede dvě striktní porovnání (`< low`, `> high`); oba okraje patří do cílového pásma. Prahy zůstaly stejné, změnila se jen barva (dřív pevné `Colors.red`, `Colors.orange` a `Colors.green`).

**Vedlejší účinky:** Jen Color.

**Chyby a omezení:** Nevytváří alarm a neověřuje konečnost či správné pořadí cílů. NaN mine obě porovnání a dostane barvu cílového pásma.

**Volající:** build aktuální hodnoty a mini-historie.

**Životní cyklus:** Synchronní, používá cíle posledního dokončeného reloadu.


<a id="symbol-f501c5793dadf8a3"></a>

## SYMBOL-f501c5793dadf8a3 — _InfoRow

Zdroj: `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 582–624. SHA-256 `c9f587fd91ddb75ca68d96e1e700d6a897658d026c1f9a29a9caef4d1794c6cc`.

```dart
class _InfoRow extends StatelessWidget
```

**Účel:** Sjednotí vzhled řádku popisek–hodnota v detailu.

**Vstupy:** Required label/value, optional icon/iconColor.

**Výstup:** StatelessWidget.

**Postup a větve:** Předá uložené hodnoty do build řádku.

**Vedlejší účinky:** Samotný model nic nemění.

**Chyby a omezení:** Nevaliduje obsah ani význam zdravotního čísla.

**Volající:** build detailu pro stav, životnost a statistiky.

**Životní cyklus:** Nemá vlastní mutable stav.


<a id="symbol-fe5627912d178c43"></a>

## SYMBOL-fe5627912d178c43 — _InfoRow.new

Zdroj: `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 584–589. SHA-256 `c9f587fd91ddb75ca68d96e1e700d6a897658d026c1f9a29a9caef4d1794c6cc`.

```dart
const _InfoRow({
    required this.label,
    required this.value,
    this.icon,
    this.iconColor,
  })
```

**Účel:** Uloží hodnoty jednoho informačního řádku.

**Vstupy:** String label, String value, volitelná IconData a Color.

**Výstup:** Const _InfoRow.

**Postup a větve:** Přiřadí required i optional fields.

**Vedlejší účinky:** Bez I/O.

**Chyby a omezení:** Nullable ikona neznamená chybějící hodnotu; value je povinný již připravený text.

**Volající:** _InfoRow instance v build detailu.

**Životní cyklus:** Neměnná konstrukce.


<a id="symbol-90c1c4546b99389d"></a>

## SYMBOL-90c1c4546b99389d — _InfoRow.build

Zdroj: `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 596–623. SHA-256 `c9f587fd91ddb75ca68d96e1e700d6a897658d026c1f9a29a9caef4d1794c6cc`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí volitelnou ikonu, 110 px label a roztažitelný text hodnoty.

**Vstupy:** BuildContext/theme a fields řádku.

**Výstup:** Padding s Row a Expanded hodnotou.

**Postup a větve:** Ikona jen při nenull; label pevná šířka 110; value bodyMedium.

**Vedlejší účinky:** Bez úložiště či služby.

**Chyby a omezení:** Samotný widget nezajišťuje měření ani sémantickou čerstvost; fyzická čitelnost zvětšeného písma není tímto přezkumem otestovaná.

**Volající:** Flutter pro jednotlivé _InfoRow.

**Životní cyklus:** Synchronní build, bez timeru.


<a id="symbol-79626b736702c8b9"></a>

## SYMBOL-79626b736702c8b9 — DexcomConnectionTile

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 20–27. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
class DexcomConnectionTile extends StatefulWidget
```

**Účel:** Sdílí připojování a odpojování Dexcomu mezi detailem a průvodcem.

**Vstupy:** Volitelný super.key; DI DexcomShareService a UserSettingsService.

**Výstup:** StatefulWidget s lokální/serverovou informací a dialogem.

**Postup a větve:** createState vytvoří _DexcomConnectionTileState, ten načte dva druhy stavu.

**Vedlejší účinky:** Delegované akce mohou ukládat credentials a komunikovat s oběma cloudy.

**Chyby a omezení:** Její zelené Připojeno není automaticky důkaz aktuální glykémie ani úspěchu serverového sběru.

**Volající:** SensorDexcomPage přímo; CgmConnectStep přes WizardIntegrationConsentGate.

**Životní cyklus:** Vlastní State na každém připojení; neoznamuje změnu nadřazenému detailu.


<a id="symbol-9d02f9c240313252"></a>

## SYMBOL-9d02f9c240313252 — DexcomConnectionTile.new

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 23–23. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
const DexcomConnectionTile({super.key})
```

**Účel:** Vytvoří neměnný obal Dexcom dlaždice.

**Vstupy:** Volitelný super.key.

**Výstup:** Const DexcomConnectionTile.

**Postup a větve:** Předá key do StatefulWidget.

**Vedlejší účinky:** Bez přihlášení nebo síťového volání.

**Chyby a omezení:** Nevykonává souhlasový gate; ten přidává konkrétní caller.

**Volající:** Dexcom detail; Dexcom větev průvodce.

**Životní cyklus:** Před createState.


<a id="symbol-0d2ff08cc8dd6935"></a>

## SYMBOL-0d2ff08cc8dd6935 — DexcomConnectionTile.createState

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 25–26. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
State<DexcomConnectionTile> createState()
```

**Účel:** Vytvoří samostatný stav jedné připojovací dlaždice.

**Vstupy:** Připojovaný DexcomConnectionTile.

**Výstup:** Nový _DexcomConnectionTileState.

**Postup a větve:** Pouhá konstrukce State.

**Vedlejší účinky:** Alokace bez I/O.

**Chyby a omezení:** Služba zůstává DI singletonem, nejde o novou oddělenou relaci služby.

**Volající:** Flutter lifecycle tile.

**Životní cyklus:** Nové připojení resetuje lokální UI snapshot.


<a id="symbol-75690572f812432c"></a>

## SYMBOL-75690572f812432c — _DexcomConnectionTileState

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 29–392. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
class _DexcomConnectionTileState extends State<DexcomConnectionTile>
```

**Účel:** Vlastní flags a poslední zjištěný místní i serverový stav dlaždice.

**Vstupy:** Settings connected/region, service lastReading/server status a uživatelské akce.

**Výstup:** Dlaždice loading/connected/disconnected a zprávy odpojení.

**Postup a větve:** init načte stav; connectdialog reload jen po true; disconnect a stopserver mění své flags odděleně.

**Vedlejší účinky:** Volá službu a aktualizuje State.

**Chyby a omezení:** Nemá subscription, generaci účtu ani vlastní synchronizační zámek. Předpoklady komentáře o nepřerušeném sběru 24/7 nejsou měřením.

**Volající:** DexcomConnectionTile.createState; metody jeho UI.

**Životní cyklus:** Trvá do unmount, např. při reloadu rodiče; mounted brání pouze pozdější UI změně.


<a id="symbol-9efd703e5a0445ec"></a>

## SYMBOL-9efd703e5a0445ec — _DexcomConnectionTileState.initState

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 42–46. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
void initState()
```

**Účel:** Po připojení dlaždice načte aktuálně dostupný stav.

**Vstupy:** Nový tile State.

**Výstup:** void a zahájená _loadStatus Future.

**Postup a větve:** super.initState potom _loadStatus bez await.

**Vedlejší účinky:** Delegované místní čtení a GET server status.

**Chyby a omezení:** Nemá vlastní retry nebo subscribe.

**Volající:** Flutter init tile.

**Životní cyklus:** Jeden pokus na mount; pozdější reload jen po úspěšném dialogu.


<a id="symbol-4ba3e4d0ddfa8974"></a>

## SYMBOL-4ba3e4d0ddfa8974 — _DexcomConnectionTileState._loadStatus

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 48–78. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
Future<void> _loadStatus()
```

**Účel:** Spojí místní connected flag s posledním známým serverovým stavem.

**Vstupy:** UserSettings connected/region, service.lastReading timestamp a fetchServerStatus.

**Výstup:** Future\<void>; _connected,_region,_lastSync,_server,_loading ve State.

**Postup a větve:** Sekvenčně čte settings, region jen při connected. Paměťový čas zachytí před await GET. Mounted publikuje výsledek; při výjimce pouze dokončí loading.

**Vedlejší účinky:** Čte settings a GET server status; neprovádí nový vendor fetch.

**Chyby a omezení:** Catch zachová starší fields či výchozí false; null server slučuje různé chyby. Chybí účetní/pořadový guard.

**Volající:** initState; _openConnectDialog po true výsledku.

**Životní cyklus:** Nevytváří atomický snímek: lokální flag a timestamp mohou předcházet serverové odpovědi.


<a id="symbol-fc31d636c52529c6"></a>

## SYMBOL-fc31d636c52529c6 — _DexcomConnectionTileState._loadStatus.@setState:1

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 67–73. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
()
```

Stabilní role: `dexcom.tile.status.publish`.

**Účel:** Publikuje stav dlaždice.

**Vstupy:** Connected,region,lastSync,server.

**Výstup:** void; snapshot a loading=false.

**Postup a větve:** Pět přiřazení ve State.

**Vedlejší účinky:** SetState.

**Chyby a omezení:** Server=null není známé odpojení; generaci účtu nekontroluje.

**Volající:** Normální konec _loadStatus.

**Životní cyklus:** Čas může být čtený před serverovým GET.


<a id="symbol-29bcae2d296f639c"></a>

## SYMBOL-29bcae2d296f639c — _DexcomConnectionTileState._loadStatus.@setState:2

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 76–76. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
()
```

Stabilní role: `dexcom.tile.status.finishAfterFailure`.

**Účel:** Ukončí loading po chybě statusu.

**Vstupy:** Mounted State.

**Výstup:** void; loading=false.

**Postup a větve:** Změní jediný flag.

**Vedlejší účinky:** SetState.

**Chyby a omezení:** Ponechá starší nebo výchozí ostatní údaje.

**Volající:** Catch v _loadStatus.

**Životní cyklus:** Synchronní chybová větev.


<a id="symbol-404b2011a916eb46"></a>

## SYMBOL-404b2011a916eb46 — _DexcomConnectionTileState._openConnectDialog

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 80–89. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
Future<void> _openConnectDialog()
```

**Účel:** Otevře přihlašovací dialog a po jeho true výsledku obnoví tile.

**Vstupy:** Aktuální BuildContext.

**Výstup:** Future\<void>; dialog může vrátit true, false nebo null.

**Postup a větve:** showDialog barrierDismissible=false; build _DexcomConnectDialog; pouze ok==true awaituje _loadStatus.

**Vedlejší účinky:** Navigační modal; následný místní/GET stavu reload.

**Chyby a omezení:** Tap mimo je zakázán, systémové Zpět zde není explicitně blokované. Zavření již zahájenou službovou Future samo nezruší.

**Volající:** Nepřipojená tile tlačítko Připojit Dexcom.

**Životní cyklus:** Nemá vstupní single-flight ani vlastní mounted kontrolu před následnou _loadStatus.


<a id="ui-4944c9bdcfa0b759"></a>
**Otevření dialogu `UI-4944c9bdcfa0b759`** (`showDialog<bool>`, `dexcom_connection_tile.dart:81`, vlastník `_DexcomConnectionTileState._openConnectDialog`): Přihlašovací dialog Dexcom Share (`showDialog<bool>`, `barrierDismissible: false`) s widgetem `_DexcomConnectDialog`: uživatelské jméno, heslo, „Zrušit“ a „Připojit“. Hodnota `true` znamená úspěšné připojení a dlaždice pak znovu načte stav (`_loadStatus`); jiná hodnota stav nemění.

<a id="symbol-ebe5011aa753e627"></a>

## SYMBOL-ebe5011aa753e627 — _DexcomConnectionTileState._openConnectDialog.@builder:1

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 84–84. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
(_)
```

Stabilní role: `dexcom.tile.connectDialog.build`.

**Účel:** Vytvoří přihlašovací dialog.

**Vstupy:** Ignorovaný context _.

**Výstup:** Const _DexcomConnectDialog.

**Postup a větve:** Vrátí obal widgetu.

**Vedlejší účinky:** Alokace.

**Chyby a omezení:** Sama se nepřihlašuje.

**Volající:** ShowDialog builder v _openConnectDialog.

**Životní cyklus:** Modal lifecycle spravuje Flutter.


<a id="symbol-b29edbb093d7fd1c"></a>

## SYMBOL-b29edbb093d7fd1c — _DexcomConnectionTileState._disconnect

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 91–118. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
Future<void> _disconnect()
```

**Účel:** Zahájí telefonní odpojení a samostatně zjišťuje výsledek serveru.

**Vstupy:** DI DexcomShareService.

**Výstup:** Future\<void>; lokální UI disconnected a fresh/null server status.

**Postup a větve:** Zapne disconnecting, awaituje disconnect a potom GET stavu. Catch dává fresh=null. Mounted nastaví místní false, region a čas null, vypne disconnecting a varuje jen při fresh.connected=true.

**Vedlejší účinky:** Služba může zastavit poller, mazat údaje secure storage a provést DELETE serverového připojení. UI změní vlastní snímek.

**Chyby a omezení:** Lokální UI false není důkaz všech smazaných položek secure storage. Catch/neznámý status nepotvrzuje zastavení serveru. Výsledek rodiče se neobnoví automaticky.

**Volající:** Connected tile tlačítko Odpojit.

**Životní cyklus:** Flag vypíná tlačítko po rebuild; metoda sama nemá vstupní reentry nebo epoch guard.


<a id="symbol-2d7b3d94ba1e91f2"></a>

## SYMBOL-2d7b3d94ba1e91f2 — _DexcomConnectionTileState._disconnect.@setState:1

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 92–95. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
()
```

Stabilní role: `dexcom.tile.disconnect.begin`.

**Účel:** Zahájí UI stav odpojování.

**Vstupy:** Tile State.

**Výstup:** void; disconnecting=true,msg=null.

**Postup a větve:** Zapne flag a smaže starou zprávu.

**Vedlejší účinky:** SetState.

**Chyby a omezení:** Není zámek služby ani účetní kontrola.

**Volající:** Začátek _disconnect.

**Životní cyklus:** Před prvním await.


<a id="symbol-d44d4ce1f6781858"></a>

## SYMBOL-d44d4ce1f6781858 — _DexcomConnectionTileState._disconnect.@setState:2

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 107–117. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
()
```

Stabilní role: `dexcom.tile.disconnect.publish`.

**Účel:** Publikuje odpojenou tile a nový status.

**Vstupy:** Nullable fresh server status.

**Výstup:** void; lokální false, region/čas null, server=fresh.

**Postup a větve:** Dokončí disconnecting; varuje jen při fresh.connected=true.

**Vedlejší účinky:** SetState.

**Chyby a omezení:** Neznámý server není zastavený; lokální false nedokládá dokončené smazání secure údajů.

**Volající:** Konec _disconnect po mounted.

**Životní cyklus:** Snapshot po I/O bez zachycené generace.


<a id="symbol-1d38e4cd0e95c4a0"></a>

## SYMBOL-1d38e4cd0e95c4a0 — _DexcomConnectionTileState._stopServerConnection

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 120–147. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
Future<void> _stopServerConnection()
```

**Účel:** Zkusí zastavit jen serverové připojení právě přihlášeného účtu.

**Vstupy:** Bool výsledku stopServerConnection a následný nullable fetchServerStatus.

**Výstup:** Future\<void>; nový serverový stav a akční věta.

**Postup a větve:** Zapne flag; výjimka DELETE dává ok=false. Následuje GET. Známé fresh.connected=false dává zprávu o zastavení; jinak ok=true dává zprávu o pokračujícím běhu; zbývající větev hlásí selhání.

**Vedlejší účinky:** DELETE/GET přes službu a změna UI. Telefonní poller sama nezastaví.

**Chyby a omezení:** Při ok=true a fresh=null text tvrdí běh, ačkoli nový stav není známý. Není to pozorovaný incident. Požadavek nemá vlastní zachycenou generaci účtu.

**Volající:** Zastavit na serveru v boxu místně odpojené tile se známým serverovým připojením.

**Životní cyklus:** Mounted chrání závěrečné UI; neruší požadavek ani nepotvrzuje stejný účet.


<a id="symbol-60e626bbffab7468"></a>

## SYMBOL-60e626bbffab7468 — _DexcomConnectionTileState._stopServerConnection.@setState:1

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 124–127. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
()
```

Stabilní role: `dexcom.tile.stopServer.begin`.

**Účel:** Zahájí UI pokus zastavení serveru.

**Vstupy:** Tile State.

**Výstup:** void; stoppingServer=true,msg=null.

**Postup a větve:** Zapne flag a smaže zprávu.

**Vedlejší účinky:** SetState.

**Chyby a omezení:** Telefonní připojení ani poller nemění.

**Volající:** Začátek _stopServerConnection.

**Životní cyklus:** Synchronně před I/O.


<a id="symbol-9e87b32a9086e032"></a>

## SYMBOL-9e87b32a9086e032 — _DexcomConnectionTileState._stopServerConnection.@setState:2

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 138–146. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
()
```

Stabilní role: `dexcom.tile.stopServer.publish`.

**Účel:** Převede DELETE a GET na výslednou větu.

**Vstupy:** Ok bool a nullable fresh status.

**Výstup:** void; nový server a zpráva, stopping=false.

**Postup a větve:** Fresh false znamená zastaveno; jinak ok=true znamená text o běhu; jinak selhání.

**Vedlejší účinky:** SetState.

**Chyby a omezení:** Ok=true s fresh=null nerozlišuje neznámý stav od pokračujícího běhu.

**Volající:** Konec _stopServerConnection.

**Životní cyklus:** Po mounted; bez kontroly pořadí či účtu.


<a id="symbol-aed11dba2561b3ac"></a>

## SYMBOL-aed11dba2561b3ac — _DexcomConnectionTileState._regionLabel

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 149–154. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
static String _regionLabel(String? region)
```

**Účel:** Převede kód regionu na popisek dlaždice.

**Vstupy:** Nullable String region.

**Výstup:** USA, Japonsko nebo EU (mimo USA).

**Postup a větve:** Switch us/jp/default EU.

**Vedlejší účinky:** Pouze nový text.

**Chyby a omezení:** Neznámý region vypadá jako EU. Neověřuje platnost konfigurace; text je natvrdo český.

**Volající:** Build připojené tile.

**Životní cyklus:** Synchronní, bez AppLocalizations.


<a id="symbol-bc44e7a48c57ac7e"></a>

## SYMBOL-bc44e7a48c57ac7e — _DexcomConnectionTileState._fmtTime

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 156–159. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
static String _fmtTime(DateTime dt)
```

**Účel:** Vypíše hodinu a minutu z času tile nebo serveru.

**Vstupy:** DateTime dt.

**Výstup:** HH:mm.

**Postup a větve:** Čte dt.hour a dt.minute a doplní dvě místa.

**Vedlejší účinky:** Bez I/O.

**Chyby a omezení:** Nevolá toLocal a neuvádí datum ani pásmo. UTC server last_sync se může lišit od místní historie.

**Volající:** Build tile a _serverStillRunningBox.

**Životní cyklus:** Formátuje zónu předaného objektu; nejde o čas úspěšného GET.


<a id="symbol-5447c6e21ee303d4"></a>

## SYMBOL-5447c6e21ee303d4 — _DexcomConnectionTileState.build

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 161–294. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí načítání a připojenou či nepřipojenou tile.

**Vstupy:** Místní State, serverový stav, zprávy a theme.

**Výstup:** Loading ListTile nebo Card s dostupnými akcemi.

**Postup a větve:** Připojená větev ukáže region, čas, _serverNote a Odpojit; nepřipojená větev ukáže výzvu, serverový box a Připojit Dexcom. Výzva má v současném kódu repozitáře (N14, `1d4fc0e26`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)) lokalizovaný text `run5DexcomPopis` s klíčem `dexcom_tile_popis` (cs „Připojte Dexcom Share — glykémie a alarmy v reálném čase přímo z cloudu Dexcom. Funguje samostatně i vedle jiného senzoru.“). Starší APK 1.41.0+55 mělo pevný český text „jako druhý CGM zdroj vedle Libre“ i tehdy, když byl Dexcom jediným senzorem. Lokalizovaný text je i ve vydaném APK 1.44.0+58 ([evidence vydání](../../zmeny/vydani.md#nasazeni-run8-20261106)).

**Vedlejší účinky:** Build sestaví widgety; akce delegují služby.

**Chyby a omezení:** Bez odběru streamu a bez obnovy rodičova snapshotu. Výzvy real-time/24/7 nejsou měřená garance.

**Volající:** Flutter rebuild tile.

**Životní cyklus:** Flags vypnou tlačítka až při rebuild; nejde o zámek služby.


<a id="symbol-107699e2cb18b1fd"></a>

## SYMBOL-107699e2cb18b1fd — _DexcomConnectionTileState._serverNote

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 296–324. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
Widget _serverNote(BuildContext context)
```

**Účel:** Vysvětlí poslední zjištěný serverový stav připojené tile.

**Vstupy:** Nullable DexcomServerStatus _server.

**Výstup:** Padding s českou větou.

**Postup a větve:** Null hlásí nezjištěný stav, true serverovou cestu a false pouze telefonní cestu.

**Vedlejší účinky:** Nevytváří GET ani změnu připojení.

**Chyby a omezení:** Věta o zastavení obou cest není potvrzení budoucího úspěchu. Connected není nové měření ani garantovaný sběr.

**Volající:** Build pouze připojené tile.

**Životní cyklus:** Poslední snapshot bez vlastního obnovování nebo časového limitu.


<a id="symbol-0e54033031e273b3"></a>

## SYMBOL-0e54033031e273b3 — _DexcomConnectionTileState._serverStillRunningBox

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 326–391. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
Widget _serverStillRunningBox(BuildContext context)
```

**Účel:** Ukáže známou serverovou connection při místním odpojení.

**Vstupy:** Nullable server, stopping flag, zpráva a volitelný lastSync.

**Výstup:** Varovný box, samostatná zpráva nebo prázdný widget.

**Postup a větve:** Null/false server ponechá jen případnou zprávu; true ukáže varování, poslední čas a Zastavit na serveru.

**Vedlejší účinky:** Build nevolá službu; tlačítko deleguje _stopServerConnection.

**Chyby a omezení:** Neznámý status není zastavení. Formát času neprovádí toLocal. Výsledek nepopisuje connection předchozího účtu.

**Volající:** Build nepřipojené tile.

**Životní cyklus:** Nezávisle neobnovuje serverový snapshot.


<a id="symbol-947e9e1b6d960880"></a>

## SYMBOL-947e9e1b6d960880 — _HintBox

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 394–428. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
class _HintBox extends StatelessWidget
```

**Účel:** Zapouzdří stručnou nápovědu jako seznam odrážek.

**Vstupy:** Required List\<String> lines.

**Výstup:** StatelessWidget.

**Postup a větve:** Předá seznam do build.

**Vedlejší účinky:** Bez služeb a úložiště.

**Chyby a omezení:** Nápověda není validátor účtu ani důkaz podpory výrobce.

**Volající:** Přihlašovací dialog.

**Životní cyklus:** Neměnný obal bez vlastního časování.


<a id="symbol-297845e1e9c694cb"></a>

## SYMBOL-297845e1e9c694cb — _HintBox.new

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 396–396. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
const _HintBox({required this.lines})
```

**Účel:** Uloží textové řádky HintBoxu.

**Vstupy:** Required lines.

**Výstup:** Const _HintBox.

**Postup a větve:** Uloží referenci na seznam bez hluboké kopie.

**Vedlejší účinky:** Bez I/O.

**Chyby a omezení:** Nevynucuje neprázdný seznam ani správnost rad.

**Volající:** Build přihlašovacího dialogu.

**Životní cyklus:** Konstrukce před build.


<a id="symbol-c03e66d1a515e196"></a>

## SYMBOL-c03e66d1a515e196 — _HintBox.build

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 400–427. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí rámeček a odrážky nápovědy.

**Vstupy:** Theme a seznam lines.

**Výstup:** Container s řádky.

**Postup a větve:** Každý text dostane odrážku; spodní mezera je 0 při rovnosti textu s lines.last, jinak 6.

**Vedlejší účinky:** Jen widgety.

**Chyby a omezení:** Také dřívější duplicitní text shodný s posledním má mezeru 0; rozhoduje rovnost, nikoli pozice.

**Volající:** Flutter build HintBoxu.

**Životní cyklus:** Synchronní bez mutable stavu.


<a id="symbol-f45d65e7925a8583"></a>

## SYMBOL-f45d65e7925a8583 — _DexcomConnectDialog

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 430–437. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
class _DexcomConnectDialog extends StatefulWidget
```

**Účel:** Zapouzdří přihlašovací formulář a jeho navigační výsledek.

**Vstupy:** Bez vlastních parametrů.

**Výstup:** StatefulWidget; výsledek true, false nebo null.

**Postup a větve:** Vytvoří vlastní stav a deleguje připojení do _submit.

**Vedlejší účinky:** Samotný obal se nepřihlašuje.

**Chyby a omezení:** True neověřuje nové měření ani serverovou zálohu.

**Volající:** Builder _openConnectDialog.

**Životní cyklus:** Trvá do zavření dialogu.


<a id="symbol-09e4a5ea645e2306"></a>

## SYMBOL-09e4a5ea645e2306 — _DexcomConnectDialog.new

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 433–433. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
const _DexcomConnectDialog()
```

**Účel:** Vytvoří dialog bez předvyplněných údajů.

**Vstupy:** Žádné parametry.

**Výstup:** Const _DexcomConnectDialog.

**Postup a větve:** Default konstrukce StatefulWidget.

**Vedlejší účinky:** Nečte secure storage.

**Chyby a omezení:** Nepředvyplňuje dříve uložené jméno a heslo.

**Volající:** Builder _openConnectDialog.

**Životní cyklus:** Před createState.


<a id="symbol-3c0a4f63e73e7e22"></a>

## SYMBOL-3c0a4f63e73e7e22 — _DexcomConnectDialog.createState

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 435–436. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
State<_DexcomConnectDialog> createState()
```

**Účel:** Vytvoří místní stav formuláře.

**Vstupy:** Připojovaný dialog.

**Výstup:** Nový _DexcomConnectDialogState.

**Postup a větve:** Alokuje nový State s vlastními controllery.

**Vedlejší účinky:** Vzniknou lokální textové objekty.

**Chyby a omezení:** DI služba zůstává sdílená, ačkoli formulář má vlastní pole.

**Volající:** Flutter lifecycle dialogu.

**Životní cyklus:** Začne s prázdnými poli, regionem ous a bez chyby.


<a id="symbol-802ca325c0f15b87"></a>

## SYMBOL-802ca325c0f15b87 — _DexcomConnectDialogState

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 439–665. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
class _DexcomConnectDialogState extends State<_DexcomConnectDialog>
```

**Účel:** Vlastní pole, region a průběh přihlašovacího formuláře.

**Vstupy:** Dva controllery, region ous, showAdvanced=false, loading=false a služba.

**Výstup:** AlertDialog a jeho výsledek.

**Postup a větve:** Kontroluje neprázdné trimované jméno a nezměněné heslo; volá službu a odlišuje úspěch, předběhnutí, běžné false a výjimku.

**Vedlejší účinky:** Drží údaje v paměti; jejich uložení a síť řeší služba.

**Chyby a omezení:** Sama nezaručuje úspěch secure persistence nebo serveru; nemá vlastní ochranu generací účtu.

**Volající:** CreateState dialogu.

**Životní cyklus:** Dispose uvolní controllery, ale nezruší již běžící connect.


<a id="symbol-7df1f71736d68b73"></a>

## SYMBOL-7df1f71736d68b73 — _DexcomConnectDialogState.dispose

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 454–459. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
void dispose()
```

**Účel:** Uvolní oba textové controllery.

**Vstupy:** Controllery vlastněné State.

**Výstup:** void.

**Postup a větve:** Dispose jména, dispose hesla, super.dispose.

**Vedlejší účinky:** Uvolnění lokálních objektů.

**Chyby a omezení:** Neodpojí službu a neprovádí DELETE ani cancellation běžící Future.

**Volající:** Flutter dispose dialogu.

**Životní cyklus:** Při odstranění State, ne při běžném rebuild.


<a id="symbol-23f603205c3a0c23"></a>

## SYMBOL-23f603205c3a0c23 — _DexcomConnectDialogState._accountIdHint

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 469–478. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
String get _accountIdHint
```

**Účel:** Vybere nápovědu podle tvaru zadaného identifikátoru.

**Vstupy:** Trimovaný text jména a UUID regex.

**Výstup:** Jedna ze dvou českých rad.

**Postup a větve:** UUID tvar vybere radu ke kontrole hesla/Share; ostatní tvar radu k Account ID a UAM.

**Vedlejší účinky:** Pouze čtení textu.

**Chyby a omezení:** Tvar nepotvrzuje existenci účtu. Jde o radu aplikace, nikoli aktuálně ověřený kontrakt výrobce.

**Volající:** _submit při běžném false nebo výjimce.

**Životní cyklus:** Čte aktuální controller při sestavení chyby.


<a id="symbol-22d8d35ec1e85b88"></a>

## SYMBOL-22d8d35ec1e85b88 — _DexcomConnectDialogState._submit

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 480–533. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
Future<void> _submit()
```

**Účel:** Předá údaje službě a převede výsledek do dialogu.

**Vstupy:** Trimované jméno, heslo beze změny, region, callback předběhnutí a lastError služby.

**Výstup:** Future\<void>; při úspěchu pop(true), jinak chyba a loading=false.

**Postup a větve:** Prázdná pole skončí lokálně. Jinak zapne loading, awaituje connect a po mounted rozliší ok, předběhnutí/account_changed, ostatní false a catch.

**Vedlejší účinky:** Služba může provést login, uložit údaje, spustit poller a POST server; UI mění State a navigaci.

**Chyby a omezení:** Nemá vstupní if(loading) bránu. Zavření dialogu Future neruší. True není nový CGM bod; secure a serverové kroky mohou být best-effort.

**Volající:** Připojit; pole nemají vlastní onSubmitted.

**Životní cyklus:** Příznak předběhnutí patří jednomu volání. Mounted po await chrání pouze UI.


<a id="symbol-3b3b0a0d6e44ed0e"></a>

## SYMBOL-3b3b0a0d6e44ed0e — _DexcomConnectDialogState._submit.@setState:1

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 484–484. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
()
```

Stabilní role: `dexcom.dialog.validateEmpty`.

**Účel:** Ukáže nevyplněná přihlašovací pole.

**Vstupy:** Dialog State po prázdnostní kontrole.

**Výstup:** void; česká výzva.

**Postup a větve:** Nastaví chybu Vyplňte uživatelské jméno i heslo.

**Vedlejší účinky:** SetState.

**Chyby a omezení:** Nevaliduje tvar účtu ani správnost hesla.

**Volající:** Časná větev _submit.

**Životní cyklus:** Před službou a zapnutím loading.


<a id="symbol-f5ae8792e998d946"></a>

## SYMBOL-f5ae8792e998d946 — _DexcomConnectDialogState._submit.@setState:2

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 487–490. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
()
```

Stabilní role: `dexcom.dialog.submit.begin`.

**Účel:** Zahájí UI přihlašovací pokus.

**Vstupy:** Dialog State.

**Výstup:** void; loading=true,error=null.

**Postup a větve:** Dvě přiřazení.

**Vedlejší účinky:** SetState.

**Chyby a omezení:** Není vlastní vstupní reentry brána.

**Volající:** _submit po kontrole prázdných polí.

**Životní cyklus:** Před await connect.


<a id="symbol-dc58a7e532b16209"></a>

## SYMBOL-dc58a7e532b16209 — _DexcomConnectDialogState._submit.@priPredbehnuti:1

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 499–501. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
()
```

Stabilní role: `dexcom.dialog.connect.superseded`.

**Účel:** Označí předběhnutí tohoto connectu.

**Vstupy:** Zachycený lokální predbehnuto.

**Výstup:** void; predbehnuto=true.

**Postup a větve:** Přiřadí lokální flag.

**Vedlejší účinky:** Mutace closure proměnné.

**Chyby a omezení:** Nemění lastError služby a nevrací její dřívější účinky.

**Volající:** Connect callback priPredbehnuti.

**Životní cyklus:** Patří jednomu volání _submit.


<a id="symbol-fa2973bb7085ff7a"></a>

## SYMBOL-fa2973bb7085ff7a — _DexcomConnectDialogState._submit.@setState:3

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 513–516. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
()
```

Stabilní role: `dexcom.dialog.submit.supersededError`.

**Účel:** Ukáže chybu změny účtu nebo novější akce.

**Vstupy:** AppLocalizations a State.

**Výstup:** void; error a loading=false.

**Postup a větve:** Převezme cgmConnectAccountChanged.

**Vedlejší účinky:** SetState.

**Chyby a omezení:** Text není důkaz nulových dřívějších zápisů služby.

**Volající:** _submit při předběhnutí/account_changed.

**Životní cyklus:** Po await pouze při mounted.


<a id="symbol-70948e55f0f25d7a"></a>

## SYMBOL-70948e55f0f25d7a — _DexcomConnectDialogState._submit.@setState:4

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 518–523. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
()
```

Stabilní role: `dexcom.dialog.submit.loginError`.

**Účel:** Ukáže odmítnutí loginu s radou.

**Vstupy:** Aktuální _accountIdHint.

**Výstup:** void; error a loading=false.

**Postup a větve:** Sestaví Přihlášení neprošlo s radou.

**Vedlejší účinky:** SetState.

**Chyby a omezení:** Neurčí skutečnou příčinu false; rada není validátor.

**Volající:** Běžná false větev _submit.

**Životní cyklus:** Radu čte z aktuálního controlleru.


<a id="symbol-c9adf68137b7f302"></a>

## SYMBOL-c9adf68137b7f302 — _DexcomConnectDialogState._submit.@setState:5

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 527–531. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
()
```

Stabilní role: `dexcom.dialog.submit.exceptionError`.

**Účel:** Ukáže obecnou chybu připojení.

**Vstupy:** Aktuální _accountIdHint a State.

**Výstup:** void; error a loading=false.

**Postup a větve:** Síťová/údajová věta s radou.

**Vedlejší účinky:** SetState.

**Chyby a omezení:** Nezachovává typ výjimky ani nedokládá absenci předchozích účinků.

**Volající:** Catch v _submit po mounted.

**Životní cyklus:** Neprovádí rollback služby.


<a id="symbol-deeefac67272ef65"></a>

## SYMBOL-deeefac67272ef65 — _DexcomConnectDialogState.build

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 535–664. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí přihlašovací pole, rady, region a chyby.

**Vstupy:** Controllery a místní flags formuláře.

**Výstup:** AlertDialog s akcemi Zrušit/Připojit.

**Postup a větve:** Ukáže nápovědu, jméno, skryté heslo, přepínač regionu a volitelný seznam ous/us/jp. Loading vypíná pole i akce; chybu zobrazí červeně.

**Vedlejší účinky:** Build pouze sestavuje widgety.

**Chyby a omezení:** Text o G6/G7/ONE+ není nové ověření zařízení. Není zde Form validátor ani PopScope proti systémovému Zpět.

**Volající:** Flutter rebuild dialogu.

**Životní cyklus:** Deaktivace po rebuild není atomický zámek; klikání mimo zakazuje vnější showDialog.


<a id="symbol-5be909f71000b4a6"></a>

## SYMBOL-5be909f71000b4a6 — _DexcomConnectDialogState.build.@callback:1

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 607–607. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
()
```

Stabilní role: `dexcom.dialog.region.toggleTap`.

**Účel:** Obslouží klepnutí na pokročilý region.

**Vstupy:** Aktivní TextButton.

**Výstup:** void.

**Postup a větve:** Zavolá vnitřní setState callback.

**Vedlejší účinky:** UI změna.

**Chyby a omezení:** Loading brána je v build onPressed.

**Volající:** Region TextButton.

**Životní cyklus:** Synchronní tap.


<a id="symbol-9804f3c5f0a3e473"></a>

## SYMBOL-9804f3c5f0a3e473 — _DexcomConnectDialogState.build.@callback:1.@setState:1

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 607–607. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
()
```

Stabilní role: `dexcom.dialog.region.toggleDraft`.

**Účel:** Přepne viditelnost regionového seznamu.

**Vstupy:** Bool _showAdvanced.

**Výstup:** void; negovaná hodnota.

**Postup a větve:** Přiřadí !_showAdvanced.

**Vedlejší účinky:** Tělo setState.

**Chyby a omezení:** Region a uložené údaje nemění.

**Volající:** Vnitřek toggle callbacku.

**Životní cyklus:** Synchronní změna draftu.


<a id="symbol-5379d4b3cce5d4db"></a>

## SYMBOL-5379d4b3cce5d4db — _DexcomConnectDialogState.build.@callback:2

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 627–629. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
(v)
```

Stabilní role: `dexcom.dialog.region.select`.

**Účel:** Přijme výběr regionu.

**Vstupy:** Nullable String v.

**Výstup:** void.

**Postup a větve:** Při nenull v zavolá vnitřní přiřazení.

**Vedlejší účinky:** UI State.

**Chyby a omezení:** Členství v mapě sama netestuje; běžná nabídka obsahuje její klíče.

**Volající:** Dropdown onChanged při !loading.

**Životní cyklus:** Pouze draft před connectem.


<a id="symbol-ef6963c4f0f3e004"></a>

## SYMBOL-ef6963c4f0f3e004 — _DexcomConnectDialogState.build.@callback:2.@setState:1

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 628–628. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
()
```

Stabilní role: `dexcom.dialog.region.assignDraft`.

**Účel:** Uloží nový region do draftu.

**Vstupy:** Nenull v z vnější brány.

**Výstup:** void; _region=v.

**Postup a větve:** Jediné přiřazení.

**Vedlejší účinky:** Tělo setState.

**Chyby a omezení:** Není persistence ani okamžitá změna služby.

**Volající:** Vnitřek výběrového callbacku.

**Životní cyklus:** Synchronní změna draftu.


<a id="symbol-e61493a513cb5d5b"></a>

## SYMBOL-e61493a513cb5d5b — _DexcomConnectDialogState.build.@map:1

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 631–634. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
(e)
```

Stabilní role: `dexcom.dialog.region.option`.

**Účel:** Vytvoří položku regionové nabídky.

**Vstupy:** MapEntry e.

**Výstup:** DropdownMenuItem s key a popiskem.

**Postup a větve:** Přímá projekce e.key/e.value.

**Vedlejší účinky:** Widget alokace.

**Chyby a omezení:** Nevykonává on-line validaci regionu.

**Volající:** Entries.map v build dialogu.

**Životní cyklus:** Zachovává pořadí ous/us/jp.


<a id="symbol-7299a4d74d469998"></a>

## SYMBOL-7299a4d74d469998 — _DexcomConnectDialogState.build.@callback:3

Zdroj: `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 649–649. SHA-256 `a1f7c12826e2325e9f7d33110d5fc9fd4ca3bbaf688533ef4d6a61c68ceb2c7b`.

```dart
()
```

Stabilní role: `dexcom.dialog.cancel`.

**Účel:** Zavře formulář záporným výsledkem.

**Vstupy:** Aktuální context.

**Výstup:** void; Navigator.pop(false).

**Postup a větve:** Pop s false.

**Vedlejší účinky:** Navigace.

**Chyby a omezení:** Zavření neodpojuje službu; loading gate je v build.

**Volající:** Tlačítko Zrušit.

**Životní cyklus:** Dostupné při renderovaném loading=false.


## Pole a jejich smlouvy

Pole doplňují inventář funkcí. Nepředstavují dalších 40 spustitelných funkcí.

### `_SensorDexcomPageState._source`

Typ `String`; výchozí hodnota `dexcom_share`. Zdroj `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 38–38. Zdrojový klíč pro DAO mini-historie a pro následný filtr denních řádků; samotný denní DAO dotaz načítá všechny zdroje.

### `_SensorDexcomPageState._loading`

Typ `bool`; výchozí hodnota `true`. Zdroj `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 40–40. Přepíná celý obsah na spinner a tím odpojuje podřízenou dlaždici.

### `_SensorDexcomPageState._connected`

Typ `bool`; výchozí hodnota `false`. Zdroj `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 43–43. Snapshot místního uloženého příznaku, nikoli potvrzení serveru.

### `_SensorDexcomPageState._isLoggedIn`

Typ `bool`; výchozí hodnota `false`. Zdroj `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 44–44. Snapshot paměťové relace služby při konci načtení.

### `_SensorDexcomPageState._isPolling`

Typ `bool`; výchozí hodnota `false`. Zdroj `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 45–45. Snapshot existence polleru; není počtem nových bodů.

### `_SensorDexcomPageState._region`

Typ `String?`; výchozí hodnota `null`. Zdroj `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 46–46. Načtený jen při místním připojení.

### `_SensorDexcomPageState._lastError`

Typ `String?`; výchozí hodnota `null`. Zdroj `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 47–47. Snapshot chyby služby, zobrazený v detailu pouze při připojení.

### `_SensorDexcomPageState._lastValue`

Typ `double?`; výchozí hodnota `null`. Zdroj `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 50–50. Nejnovější místní bod má přednost před paměťovou hodnotou služby.

### `_SensorDexcomPageState._lastTime`

Typ `DateTime?`; výchozí hodnota `null`. Zdroj `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 51–51. Čas vybraného měření; pohání stáří, nikoli čas dokončení přenosu.

### `_SensorDexcomPageState._trend`

Typ `GlucoseTrend`; výchozí hodnota `unknown`. Zdroj `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 52–52. Výsledek helperu z obrácené mini-historie.

### `_SensorDexcomPageState._history`

Typ `List<GlucoseReadingRow>`; výchozí hodnota `const []`. Zdroj `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 53–53. Nejvýše 12 nesmazaných Dexcom bodů, nejnovější první.

### `_SensorDexcomPageState._avgToday`

Typ `double?`; výchozí hodnota `null`. Zdroj `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 56–56. Bodový průměr dne, null při prázdném dni.

### `_SensorDexcomPageState._minToday`

Typ `double?`; výchozí hodnota `null`. Zdroj `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 57–57. Nejnižší hodnota dne, null při prázdném dni.

### `_SensorDexcomPageState._maxToday`

Typ `double?`; výchozí hodnota `null`. Zdroj `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 58–58. Nejvyšší hodnota dne, null při prázdném dni.

### `_SensorDexcomPageState._tirToday`

Typ `double?`; výchozí hodnota `null`. Zdroj `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 59–59. Procento bodů uvnitř osobních cílů včetně okrajů.

### `_SensorDexcomPageState._tirLow`

Typ `double`; výchozí hodnota `3.9`. Zdroj `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 60–60. Dolní osobní cíl ze settings; stejná hranice pro barvu a TIR.

### `_SensorDexcomPageState._tirHigh`

Typ `double`; výchozí hodnota `10.0`. Zdroj `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 61–61. Horní osobní cíl ze settings; stejná hranice pro barvu a TIR.

### `_SensorDexcomPageState._tracked`

Typ `SensorSession?`; výchozí hodnota `null`. Zdroj `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 70–70. Zaznamenaná aktivní relace rodiny dexcom, případně kompatibilní záznam s neurčeným nebo neznámým typem; není ověřením fyzické identity.

### `_SensorDexcomPageState._liveFamilies`

Typ `Set<String>`; výchozí hodnota `const <String>{}`. Zdroj `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 75–75. Výsledek společného posouzení živých rodin pro interpretaci životnosti.

### `_InfoRow.label`

Typ `String`; výchozí hodnota `required constructor argument`. Zdroj `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 589–589. Povinný již připravený popisek.

### `_InfoRow.value`

Typ `String`; výchozí hodnota `required constructor argument`. Zdroj `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 590–590. Povinný již zformátovaný text; nic nepočítá.

### `_InfoRow.icon`

Typ `IconData?`; výchozí hodnota `null`. Zdroj `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 591–591. Volitelná ikona; null ikonu skryje.

### `_InfoRow.iconColor`

Typ `Color?`; výchozí hodnota `null`. Zdroj `mobile/lib/presentation/pages/cgm/sensor_dexcom_page.dart`, řádky 592–592. Volitelná barva ikony.

### `_DexcomConnectionTileState._loading`

Typ `bool`; výchozí hodnota `true`. Zdroj `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 29–29. Počáteční načítání stavu tile; chyba jej pouze vypne.

### `_DexcomConnectionTileState._connected`

Typ `bool`; výchozí hodnota `false`. Zdroj `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 30–30. Místní uložené připojení; nezávislé na server.connected.

### `_DexcomConnectionTileState._disconnecting`

Typ `bool`; výchozí hodnota `false`. Zdroj `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 31–31. Deaktivuje Odpojit v následujícím rebuild.

### `_DexcomConnectionTileState._region`

Typ `String?`; výchozí hodnota `null`. Zdroj `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 32–32. Region místní connection.

### `_DexcomConnectionTileState._lastSync`

Typ `DateTime?`; výchozí hodnota `null`. Zdroj `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 33–33. Snapshot timestampu service.lastReading před dotazem na server.

### `_DexcomConnectionTileState._server`

Typ `DexcomServerStatus?`; výchozí hodnota `null`. Zdroj `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 37–37. Null znamená neznámý stav; false známé nepřipojení.

### `_DexcomConnectionTileState._stoppingServer`

Typ `bool`; výchozí hodnota `false`. Zdroj `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 38–38. Průběh samostatného serverového DELETE/GET.

### `_DexcomConnectionTileState._serverActionMsg`

Typ `String?`; výchozí hodnota `null`. Zdroj `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 39–39. Poslední zpráva po odpojení nebo serverové akci.

### `_HintBox.lines`

Typ `List<String>`; výchozí hodnota `required constructor argument`. Zdroj `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 395–395. Reference na seznam nápověd; constructor nevytváří hlubokou kopii.

### `_DexcomConnectDialogState._usernameController`

Typ `TextEditingController`; výchozí hodnota `TextEditingController()`. Zdroj `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 437–437. Vlastní text jména; při submit se trimuje.

### `_DexcomConnectDialogState._passwordController`

Typ `TextEditingController`; výchozí hodnota `TextEditingController()`. Zdroj `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 438–438. Heslo zůstane při submit beze změny včetně mezer; pole je vizuálně skryté.

### `_DexcomConnectDialogState._region`

Typ `String`; výchozí hodnota `ous`. Zdroj `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 439–439. Draft regionu; změna se uplatní až při submit.

### `_DexcomConnectDialogState._showAdvanced`

Typ `bool`; výchozí hodnota `false`. Zdroj `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 440–440. Skrývá nebo zobrazuje seznam regionů.

### `_DexcomConnectDialogState._loading`

Typ `bool`; výchozí hodnota `false`. Zdroj `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 441–441. Vypíná pole a tlačítka při rebuild, bez vstupního if guardu metody.

### `_DexcomConnectDialogState._error`

Typ `String?`; výchozí hodnota `null`. Zdroj `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 442–442. Lokální červená zpráva; neobsahuje originální typ výjimky.

### `_DexcomConnectDialogState._regions`

Typ `Map<String,String>`; výchozí hodnota `ous/us/jp`. Zdroj `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 445–449. Pořadí nabízených regionů: EU mimo USA, USA, Japonsko.

### `_DexcomConnectDialogState._uuidRe`

Typ `RegExp`; výchozí hodnota `UUID 8-4-4-4-12 hex`. Zdroj `mobile/lib/presentation/widgets/dexcom_connection_tile.dart`, řádky 461–464. Jen volba rady při chybě, nikoli ověření existence účtu.
