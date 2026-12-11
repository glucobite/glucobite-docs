# Inzulinová pera: úplná reference stránky

[Technický výklad](../../technika/inzulinova-pera-stranka.md) · [Průchod správou](../../uzivatel/sprava-inzulinovych-per.md)



<a id="symbol-59a66d60bff770ad"></a>
## zasobaProOdecetNaplne

`SYMBOL-59a66d60bff770ad` · zdrojové řádky 41–57 · function

```dart
int? zasobaProOdecetNaplne(
  List<Map<String, dynamic>> zasoby,
  String insulinType,
)
```

**Účel:** Najde první skladovou položku inzulinu pro rapid/long obsah pera.

**Vstupy a jednotky:** Seznam map serverových zásob, přesný String insulinType.

**Výsledek:** int? id prvního odpovídajícího řádku; jinak null.

**Postup a větvení:** V pořadí seznamu porovná kind==insulin a insulin_type; první id cast num? převede toInt a ihned vrátí i když null.

**Účinky:** Bez zápisu, žádný výběr podle názvu pera či podtypu.

**Chyby a meze:** Chybný typ mapových polí může vyhodit; první shoda s nullid zastaví hledání. Neřeší quantity ani další kandidáty.

**Volající a návaznosti:** _deductInsulinSupply při prvním výběru; retry s již známým id tuto volbu přeskočí.

**Čas a souběh:** Synchronní pořadí vstupu, bez vlastních hodin či přenosu.

<a id="symbol-b19094dbc578e88a"></a>
## InsulinPensPage

`SYMBOL-b19094dbc578e88a` · zdrojové řádky 59–80 · class

```dart
class InsulinPensPage extends StatelessWidget
```

**Účel:** Vstupní StatelessWidget samostatné správy konfigurací per.

**Vstupy a jednotky:** BuildContext a volitelný key; závislosti přes getIt.

**Výsledek:** Strom s vlastním SettingsCubit a _InsulinPensView.

**Postup a větvení:** Skládá poskytovatele a vnitřní stránku, nikoli ovladač NFC.

**Účinky:** Vytvoření stránky spustí asynchronní loadSettings přes create.

**Chyby a meze:** Chybějící registrace nebo chyba načítání není tady zachycena; žádný samostatný error/retry UI.

**Volající a návaznosti:** Route /insulin-pens z menu a oznámení.

**Čas a souběh:** Životnost Cubitu určuje BlocProvider; skutečný telefonní mount nebyl proveden.

<a id="symbol-86340f0a18ba70ec"></a>
## InsulinPensPage.new

`SYMBOL-86340f0a18ba70ec` · zdrojové řádky 62–62 · constructor

```dart
const InsulinPensPage({super.key})
```

**Účel:** Předá key konstrukci stránky.

**Vstupy a jednotky:** Volitelné super.key.

**Výsledek:** Const InsulinPensPage.

**Postup a větvení:** Pouze inicializuje StatelessWidget bez dalších vlastních polí.

**Účinky:** Žádné úložiště ani účet se v konstruktoru nečte.

**Chyby a meze:** Neověřuje přihlášení ani dostupnost služeb.

**Volající a návaznosti:** AppRouter route /insulin-pens.

**Čas a souběh:** Const konstrukce; asynchronní práce až v build/create.

<a id="symbol-085f55ddcda27fce"></a>
## InsulinPensPage.build

`SYMBOL-085f55ddcda27fce` · zdrojové řádky 67–79 · method

```dart
Widget build(BuildContext context)
```

**Účel:** Připojí správu per k vlastnímu načítanému nastavení.

**Vstupy a jednotky:** BuildContext; SettingsService,AuthRepository,AppSettingsNotifier,LLU,ProfileRepository z getIt.

**Výsledek:** BlocProvider\<SettingsCubit> s _InsulinPensView.

**Postup a větvení:** create sestaví cubit a zavolá loadSettings; child je const.

**Účinky:** Zahájí čtení nastavení; nečeká na dokončení v build.

**Chyby a meze:** GetIt chyby a budoucí loadSettings výjimka nemají v tomto těle catch.

**Volající a návaznosti:** Flutter build stránky.

**Čas a souběh:** Vytvoření cubitu je řízené providerem; build zde neimplementuje singleflight.

<a id="symbol-6442680ad717b6aa"></a>
## InsulinPensPage.build.@create:1

`SYMBOL-6442680ad717b6aa` · zdrojové řádky 70–76 · callback

```dart
(_)
```

Stabilní role: `insulin-pens.provider.create-settings`.

**Účel:** Vytvoří stránkový SettingsCubit.

**Vstupy a jednotky:** BuildContext poskytovatele a5 GetIt služeb.

**Výsledek:** SettingsCubit s právě spuštěným loadSettings.

**Postup a větvení:** Sestaví cubit a kaskádou zavolá loadSettings.

**Účinky:** Zahájí asynchronní čtení nastavení.

**Chyby a meze:** Chybějící registrace nebo chyba načítání nemá zde catch.

**Volající a návaznosti:** InsulinPensPage.build podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Provider create při založení cubitu, bez await.

<a id="symbol-49fa7d8c19107067"></a>
## _InsulinPensView

`SYMBOL-49fa7d8c19107067` · zdrojové řádky 82–87 · class

```dart
class _InsulinPensView extends StatefulWidget
```

**Účel:** Odděluje stavový obsah správy per od poskytovatele nastavení.

**Vstupy a jednotky:** Žádné vlastní argumenty.

**Výsledek:** StatefulWidget _InsulinPensView.

**Postup a větvení:** createState vytváří vlastní UI state; načtené konfigurace dostává přes BlocBuilder.

**Účinky:** Samotná deklarace nic neukládá.

**Chyby a meze:** Neobsahuje vlastní repository ani záchrannou větev.

**Volající a návaznosti:** InsulinPensPage.build child.

**Čas a souběh:** Vlastní lokální stav trvá po dobu mountu vnitřní stránky.

<a id="symbol-74d721d37c5ba634"></a>
## _InsulinPensView.new

`SYMBOL-74d721d37c5ba634` · zdrojové řádky 83–83 · constructor

```dart
const _InsulinPensView()
```

**Účel:** Konstruuje vnitřní stavový pohled bez parametrů.

**Vstupy a jednotky:** Žádné parametry.

**Výsledek:** Const _InsulinPensView.

**Postup a větvení:** Deleguje základní konstruktor StatefulWidget.

**Účinky:** Žádný I/O v konstrukci.

**Chyby a meze:** Nepředává perId ani předvýběr z oznámení.

**Volající a návaznosti:** InsulinPensPage.build.

**Čas a souběh:** Stav až následným createState.

<a id="symbol-111bf841a0b08c0c"></a>
## _InsulinPensView.createState

`SYMBOL-111bf841a0b08c0c` · zdrojové řádky 85–86 · method

```dart
State<_InsulinPensView> createState()
```

**Účel:** Vytvoří místní stav seznamu/editoru.

**Vstupy a jednotky:** Žádný vstup kromě widgetu.

**Výsledek:** State<_InsulinPensView> jako _InsulinPensViewState.

**Postup a větvení:** Nová instance state bez předaného aktivního pera.

**Účinky:** Nativní ani síťové volání zde není.

**Chyby a meze:** Nepřináší výběr konkrétního pera z navigace.

**Volající a návaznosti:** Flutter StatefulWidget lifecycle.

**Čas a souběh:** Každý mount má vlastní mapu a review guard.

<a id="symbol-b96459e53f22bb4e"></a>
## effectivePenSubtype

`SYMBOL-b96459e53f22bb4e` · zdrojové řádky 96–112 · function

```dart
String? effectivePenSubtype(
  PenConfig config,
  Map<String, String> serverSubtypes,
)
```

**Účel:** Určí podtyp výhradně z tohoto pera nebo mapování jeho vlastního jména.

**Vstupy a jednotky:** PenConfig; Map<String,String> serverSubtypes.

**Výsledek:** String? lokální nenulový a neprázdný podtyp, pak server pro config.name, jinak null.

**Postup a větvení:** Kontrola jen null/isNotEmpty; neprochází historii nebo jména jiných per.

**Účinky:** Bez zápisu a bez API.

**Chyby a meze:** Prázdné mezery ani neznámé wirehodnoty nekontroluje; local vždy přednost včetně neznámého klíče.

**Volající a návaznosti:** _effectiveSubtype a počáteční selectedSubtype editoru.

**Čas a souběh:** Synchronní snímek dané mapy; pozdější load se do otevřeného draftu automaticky nepromítá.

<a id="symbol-9c28092d79bfa896"></a>
## commitPenEdit

`SYMBOL-9c28092d79bfa896` · zdrojové řádky 114–141 · function

```dart
Future<bool> commitPenEdit({
  required PenConfig updatedPen,
  required bool cartridgeReplaced,
  required Future<void> Function(PenConfig pen) savePen,
  required Future<bool> Function(String penId) onCartridgeReplaced,
})
```

**Účel:** Oddělí úspěch zápisu pera od následného pokusu vyčistit dluh náplně.

**Vstupy a jednotky:** Updated PenConfig; bool cartridgeReplaced zde volaný i při opravě zůstatku; asyncsave a cleanup callbacks.

**Výsledek:** Future\<bool>: false pouze po výjimce savePen, jinak true.

**Postup a větvení:** Await save; při chybě log+false. Při flagtrue awaitcleanup(penId), výjimku jen loguje a boolcleanupignoruje; poté true.

**Účinky:** Může uložit místní konfiguraci a samostatně měnit dluh.

**Chyby a meze:** Není transakce ani rollback; true negarantuje úklid dluhu/server/stock. Výjimka save callbacku sama neprokazuje, že nic dříve nezapsal.

**Volající a návaznosti:** Save callback _showEditDialog; callee SettingsCubit.updatePenConfig a InsulinCartridgeService.onCartridgeReplacedInUi.

**Čas a souběh:** Sekvenční save→cleanup; žádný vlastní mutex nebo idempotency key.

<a id="symbol-1f4beb288bcbc6f7"></a>
## _InsulinPensViewState

`SYMBOL-1f4beb288bcbc6f7` · zdrojové řádky 146–1074 · class

```dart
class _InsulinPensViewState extends State<_InsulinPensView>
```

**Účel:** Drží mapu podtypů a orchestrace seznamu/editoru/odečtu.

**Vstupy a jednotky:** Cubicsettings, lokální configy, GetIt služby, BuildContext.

**Výsledek:** UI seznam a asynchronní operace nad pery.

**Postup a větvení:** Vlastní pole _penSubtypes, jména historie, klient, loadingFuture a jednorázový reviewchecked; editordraft je oddělen. ID pera v seznamu i v editoru zobrazuje přes `zobrazitelneIdPera`: ručně přidané pero s interním ID `manual-…` se ukáže jako „přidáno ručně (bez NFC)“, uložené `penId` se nemění. Necelý počet per v hlášce odečtu zásoby zobrazuje přes `mmolText` podle jazyka.

**Účinky:** Init načte API mapu a DAO jména; save a stock samostatné.

**Chyby a meze:** Není zde aktivní-pero přepínač ani přímé NFC; mounted chrání UI přístup, ne obecně viditelnost nebo transakci.

**Volající a návaznosti:** _InsulinPensView.createState a Flutter callbacky.

**Čas a souběh:** Asynchronní požadavky bez společné generation/account capture; přesný průchod v jednotlivých metodách.

<a id="symbol-05c0428bcee83b98"></a>
## _InsulinPensViewState.initState

`SYMBOL-05c0428bcee83b98` · zdrojové řádky 154–162 · method

```dart
void initState()
```

**Účel:** Připraví klienta podtypů a nezávisle zahájí obě nabídky.

**Vstupy a jednotky:** GetIt\<ApiClient>().dio a aktuální state.

**Výsledek:** void, uložený _subtypesLoading a pozdější jména historie.

**Postup a větvení:** super.initState; vytvoří PenSubtypeApiClient; uloží Future z _loadSubtypes; spustí _loadRapidDoseInsulinNames.

**Účinky:** GET mapování a DAO query prostřednictvím callee.

**Chyby a meze:** Žádné await společného dokončení; obě helpermetody mají vlastní catch.

**Volající a návaznosti:** Flutter initState.

**Čas a souběh:** Paralelní zahájení; editor lze otevřít dřív než přijdou výsledky.

<a id="symbol-cdbefd5c8051e615"></a>
## _InsulinPensViewState._maybeShowSubtypeReview

`SYMBOL-cdbefd5c8051e615` · zdrojové řádky 164–216 · method

```dart
Future<void> _maybeShowSubtypeReview(List<PenConfig> pens)
```

**Účel:** Jednou za uložený místní marker ukáže přehled rychlých per s typem.

**Vstupy a jednotky:** List\<PenConfig>; SharedPreferences marker pen_subtype_review_shown_v1; pendingload mapy.

**Výsledek:** Future\<void>; dialog nebo tichý návrat.

**Postup a větvení:** Vyfiltruje rapid, prázdný seznam ukončí; markertrueukončí; vyčká mapu s ignorováním chyby; mountedguard; ukáže dialog; po jakémkoli zavření zapíše markertrue.

**Účinky:** Čte/zapisuje jediný prefsmarker, zobrazuje dialog.

**Chyby a meze:** Catch loguje; tlačítko Sedí nevaliduje/neukládá typ. Zavření bariérou rovněž může uložit marker. Marker neobsahuje ID účtu/verze pera.

**Volající a návaznosti:** Jednorázový postframecallback z build při prvním neprázdném seznamu.

**Čas a souběh:** Await mapy před dialogem, bez vstupního mountedguard před prefs; žádná nová klinická kontrola.

<a id="ui-19197e8e2cde3835"></a>
**Otevření dialogu `UI-19197e8e2cde3835`** (`showDialog<void>`, `insulin_pens_page.dart:180`, vlastník `_InsulinPensViewState._maybeShowSubtypeReview`): Jednorázová kontrola typů rychlých per (`showDialog<void>`), dokud není nastaven `kPenSubtypeReviewShownKey`. Před otevřením počká na načtení typů a vypíše každé rychlé pero s krátkým štítkem typu nebo „nenastaveno“ a tlačítkem OK. Po zavření se značka uloží; chyba se jen zaloguje.

<a id="symbol-eab5f55c7312540a"></a>
## _InsulinPensViewState._maybeShowSubtypeReview.@where:1

`SYMBOL-eab5f55c7312540a` · zdrojové řádky 168–168 · callback

```dart
(p)
```

Stabilní role: `insulin-pens.review.filter-rapid`.

**Účel:** Vybere jen pera s rapidtypem pro jednorázový přehled.

**Vstupy a jednotky:** PenConfig p.

**Výsledek:** bool.

**Postup a větvení:** Přesná rovnost p.insulinType==rapid.

**Účinky:** Bez zápisu.

**Chyby a meze:** Long a neznámý typ nepřijme, nepoužívá podtyp.

**Volající a návaznosti:** _InsulinPensViewState._maybeShowSubtypeReview podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní predikát nad předaným seznamem.

<a id="symbol-77683df590c613b2"></a>
## _InsulinPensViewState._maybeShowSubtypeReview.@builder:1

`SYMBOL-77683df590c613b2` · zdrojové řádky 182–210 · callback

```dart
(ctx)
```

Stabilní role: `insulin-pens.review.build-dialog`.

**Účel:** Vykreslí přehled rychlých per s aktuálním známým typem.

**Vstupy a jednotky:** Dialogctx, seznamrapid a mapa.

**Výsledek:** AlertDialog.

**Postup a větvení:** Nadpis/text zARB, pro každé jméno a shortlabel nebo nenastaveno; jediné Sedí.

**Účinky:** PouzeUI.

**Chyby a meze:** Sedí neprovádí věcnou kontrolu; typ se upravuje ažsamostatným editorem.

**Volající a návaznosti:** _InsulinPensViewState._maybeShowSubtypeReview podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Stav zachycen v okolním reviewprůchodu po awaitmapě.

<a id="symbol-b34ef3f8481f7534"></a>
## _InsulinPensViewState._maybeShowSubtypeReview.@builder:1.@onPressed:1

`SYMBOL-b34ef3f8481f7534` · zdrojové řádky 206–206 · callback

```dart
()
```

Stabilní role: `insulin-pens.review.close`.

**Účel:** Zavře přehled tlačítkem Sedí.

**Vstupy a jednotky:** Dialogctx.

**Výsledek:** void.

**Postup a větvení:** Navigator.pop(ctx).

**Účinky:** Zavře dialog; okolní helper následně uloží prefsmarker.

**Chyby a meze:** Neukládá typ ani potvrzení fyzického obsahu pera.

**Volající a návaznosti:** _InsulinPensViewState._maybeShowSubtypeReview.@builder:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Marker vznikne i po jiném uzavření dialogu.

<a id="symbol-9cee741a65023411"></a>
## _InsulinPensViewState._loadSubtypes

`SYMBOL-9cee741a65023411` · zdrojové řádky 218–231 · method

```dart
Future<void> _loadSubtypes()
```

**Účel:** Stáhne a nahradí mapu jménoinzulinu→podtyp.

**Vstupy a jednotky:** PenSubtypeApiClient.getSubtypes a mounted.

**Výsledek:** Future\<void>, mapa _penSubtypes.

**Postup a větvení:** Await seznam; při mounted nahradí mapu forkomprehensí, poslední duplicitní jméno vyhraje.

**Účinky:** GET a setState.

**Chyby a meze:** Chyba pouze debugPrint; stará nebo prázdná mapa zůstane, bez banneru/retry.

**Volající a návaznosti:** initState a návrat z úspěšného průvodce.

**Čas a souběh:** Bez epochy a bez sloučení s optimistickými změnami; pozdější odpověď může mapu nahradit.

<a id="symbol-9eafab9b5e1684d8"></a>
## _InsulinPensViewState._loadSubtypes.@setState:1

`SYMBOL-9eafab9b5e1684d8` · zdrojové řádky 222–226 · callback

```dart
()
```

Stabilní role: `insulin-pens.subtypes.replace-map`.

**Účel:** Překreslí serverovou mapu.

**Vstupy a jednotky:** Uzavřené hodnoty a mapu stránky.

**Výsledek:** void.

**Postup a větvení:** Nahradí mapu dvojicemi insulinName:insulinSubtype; poslední duplicitní jméno vítězí.

**Účinky:** Mění pouze mapu stránky.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _InsulinPensViewState._loadSubtypes podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-d31e1a2b42407494"></a>
## _InsulinPensViewState._loadRapidDoseInsulinNames

`SYMBOL-d31e1a2b42407494` · zdrojové řádky 233–243 · method

```dart
Future<void> _loadRapidDoseInsulinNames()
```

**Účel:** Načte nabídku nedávných jmen rychlých dávek.

**Vstupy a jednotky:** GetIt\<InsulinDoseDao>.getRecentRapidInsulinNames implicitně 500 řádků.

**Výsledek:** Future\<void>; _rapidDoseInsulinNames.

**Postup a větvení:** Await DAO, při mounted nahradí seznam. Queryfiltruje !deleted a rapid, ne prime/rejected; řadí timestampdesc a paktrim/dedupe.

**Účinky:** Pouze DAOčtení přes callee a UI state; žádný skutečný SQLběh tohoto auditu.

**Chyby a meze:** Chyba loguje, předchozí seznam zůstane. Jména nejsou důkaz fyzického pera nebo automaticky převzatý typ.

**Volající a návaznosti:** initState a úspěšné dokončení AddPenWizard.

**Čas a souběh:** Limit 500 před dedupe, nikoli 500 unikátních jmen ani kalendářní okno.

<a id="symbol-9378fc5f382d0ebd"></a>
## _InsulinPensViewState._loadRapidDoseInsulinNames.@setState:1

`SYMBOL-9378fc5f382d0ebd` · zdrojové řádky 238–238 · callback

```dart
()
```

Stabilní role: `insulin-pens.names.replace-recent`.

**Účel:** Překreslí nabídku jmen z DAO.

**Vstupy a jednotky:** Uzavřené hodnoty a seznam jmen stránky.

**Výsledek:** void.

**Postup a větvení:** Přiřadí names do _rapidDoseInsulinNames.

**Účinky:** Mění pouze seznam jmen stránky.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _InsulinPensViewState._loadRapidDoseInsulinNames podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-8d9e4bd4d21c5df8"></a>
## _InsulinPensViewState._candidateInsulinNames

`SYMBOL-8d9e4bd4d21c5df8` · zdrojové řádky 245–261 · method

```dart
List<String> _candidateInsulinNames(PenConfig config)
```

**Účel:** Sestaví uspořádanou nabídku jmen pro mapování IOB.

**Vstupy a jednotky:** PenConfig.name a _rapidDoseInsulinNames.

**Výsledek:** List\<String> prvních trimovaných neprázdných různých názvů.

**Postup a větvení:** Nejprve vlastní jméno, potom historie přes lokálníadd se Setem.

**Účinky:** Bez úložiště/API.

**Chyby a meze:** Přesná case-sensitive deduplikace; původní selectedInsulinName používá config.name beztrim, nesprávně historicky uložené mezery se zde nevalidují.

**Volající a návaznosti:** _showEditDialog před otevřením dialogu.

**Čas a souběh:** Jednorázový snímek nabídky při otevření; žádná pozdější subscription.

<a id="symbol-b2cd843c6e16a09a"></a>
## _InsulinPensViewState._candidateInsulinNames.add

`SYMBOL-b2cd843c6e16a09a` · zdrojové řádky 249–254 · function

```dart
void add(String value)
```

**Účel:** Přidá jediné jméno do nabídky, pokud je po trim neprázdné a nové.

**Vstupy a jednotky:** String value; uzavřené seen a names.

**Výsledek:** void; případný nový prvek seznamu.

**Postup a větvení:** Trim; return pro empty/seen; jinak seen.add a names.add.

**Účinky:** Mutuje pouze lokální pracovní kolekce.

**Chyby a meze:** Neslučuje různé velikosti písmen ani obchodní synonyma.

**Volající a návaznosti:** _candidateInsulinNames pro vlastní jméno a každou položku historie.

**Čas a souběh:** Synchronní pořadí prvního výskytu.

<a id="symbol-82d14094cd51310b"></a>
## _InsulinPensViewState._effectiveSubtype

`SYMBOL-82d14094cd51310b` · zdrojové řádky 263–268 · method

```dart
String? _effectiveSubtype(PenConfig config)
```

**Účel:** Použije přesné pravidlo podtypu pro současnou serverovou mapu.

**Vstupy a jednotky:** PenConfig config a _penSubtypes.

**Výsledek:** String? z effectivePenSubtype.

**Postup a větvení:** Jedno delegující volání, lokální podtyp má přednost.

**Účinky:** Bez zápisu.

**Chyby a meze:** Neověřuje validitu wireklíče ani nedoplňuje z historie.

**Volající a návaznosti:** Listbadges a reviewdialog; editor používá také přímo effectivePenSubtype.

**Čas a souběh:** Čte mapu aktuálního build/volání.

<a id="symbol-583660c285c33160"></a>
## _InsulinPensViewState._upsertSubtype

`SYMBOL-583660c285c33160` · zdrojové řádky 270–316 · method

```dart
Future<void> _upsertSubtype(String insulinName, String subtype)
```

**Účel:** Optimisticky změní mapu a aždvakrát zkusí serverový upsert.

**Vstupy a jednotky:** insulinName, subtype a klient; aktuální BuildContext.

**Výsledek:** Future\<void>, snackbar Uloženo✓ nebo chyba po dvou pokusech.

**Postup a větvení:** Při mounted nastaví mapu hned; dva await PUT pokusy, po prvním chybě čekání 2s; hláška úspěchu+return; konečná chybová hláška 6s.

**Účinky:** Mění mapu bez rollbacku, posílá PUT, snackbar.

**Chyby a meze:** Chyby se nezvedají volajícímu; samotný optimistický badge není potvrzení serveru. Serverová odpověď se parsuje v klientu a i parse může selhat po zápisu.

**Volající a návaznosti:** Save editoru jako neawaitovaná metoda.

**Čas a souběh:** Pokračuje i po uzavření dialogu; mounted jen proUI, žádný requestgeneration/account token v této metodě.

<a id="symbol-7b06a14e0a97349c"></a>
## _InsulinPensViewState._upsertSubtype.@setState:1

`SYMBOL-7b06a14e0a97349c` · zdrojové řádky 272–272 · callback

```dart
()
```

Stabilní role: `insulin-pens.subtypes.optimistic-upsert`.

**Účel:** Překreslí optimistický podtyp.

**Vstupy a jednotky:** Uzavřené hodnoty a mapu stránky.

**Výsledek:** void.

**Postup a větvení:** Nastaví _penSubtypes[insulinName]=subtype před PUT.

**Účinky:** Mění pouze mapu stránky.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _InsulinPensViewState._upsertSubtype podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-195f8ff710154746"></a>
## _InsulinPensViewState._deleteSubtype

`SYMBOL-195f8ff710154746` · zdrojové řádky 318–327 · method

```dart
Future<void> _deleteSubtype(String insulinName)
```

**Účel:** Smaže serverové mapování daného jména.

**Vstupy a jednotky:** String insulinName.

**Výsledek:** Future\<void>; po úspěchu odstraní klíč z _penSubtypes.

**Postup a větvení:** Await DELETE percentencoded jména; při mounted setState remove.

**Účinky:** DELETE a lokální mapa; PenConfig tím samo nemění.

**Chyby a meze:** Catch jenlog, žádný chybový snackbar, návrat bool ani rollback; jméno může být společné víceperům.

**Volající a návaznosti:** Save po unset/long a odstranění původního jména při rename.

**Čas a souběh:** Spouštěné bez await a bez seřazení vůči jiným upsert/delete operacím.

<a id="symbol-87ca7c1ae5d7a5de"></a>
## _InsulinPensViewState._deleteSubtype.@setState:1

`SYMBOL-87ca7c1ae5d7a5de` · zdrojové řádky 322–322 · callback

```dart
()
```

Stabilní role: `insulin-pens.subtypes.remove-after-delete`.

**Účel:** Překreslí mapu po DELETE.

**Vstupy a jednotky:** Uzavřené hodnoty a mapu stránky.

**Výsledek:** void.

**Postup a větvení:** Odstraní klíč insulinName ažpo úspěšném DELETE.

**Účinky:** Mění pouze mapu stránky.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _InsulinPensViewState._deleteSubtype podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-cf9059a7f9c1023f"></a>
## _InsulinPensViewState.build

`SYMBOL-cf9059a7f9c1023f` · zdrojové řádky 329–507 · method

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí seznam per a ovladače správy podle SettingsState.

**Vstupy a jednotky:** BuildContext, l10n,Theme,BlocBuilderstate.

**Výsledek:** Scaffold Inzulínová pera; loading neboListView.

**Postup a větvení:** Pokud isLoading, vrátí kolečko. Při prvním neprázdném seznamu naplánuje jednorázový přehled podtypů. Složí informaci, neúplné dávky, prázdný stav s Přidat pero nebo karty konfigurací. ID v kartě zobrazuje přes [`zobrazitelneIdPera`](pero-texty.md#symbol-0976405aafa86839); ruční `manual-…` jako „přidáno ručně (bez NFC)“ (současný kód repozitáře). Spodní Přidat pero přidá jen pro neprázdný seznam.

**Účinky:** Postframe review; jinak pouzeUI a callbacky.

**Chyby a meze:** Počáteční chyba loadSettings zde nemá vlastní chybovou nebo obnovovací UI větev. Klepnutí na řádek otevírá editaci, ne aktivaci pera. Jiné barvy než blue vykreslí jako šedé. Pro rychlé pero je subtypeStr vždy text nebo „?“, takže podmínka subtypeStr==null pro červený text neplatí.

**Volající a návaznosti:** Flutter/BlocBuilder po loadSettings a změnách per.

**Čas a souběh:** Rebuildneprovádí refresh badge statistik automaticky, podrobněBadge load jeninit; postframeguard platíjednouza mount.

<a id="symbol-d8105fbc9597d8bc"></a>
## _InsulinPensViewState.build.@builder:1

`SYMBOL-d8105fbc9597d8bc` · zdrojové řádky 337–504 · callback

```dart
(context, state)
```

Stabilní role: `insulin-pens.list.build-settings-state`.

**Účel:** Zobrazí stránku podle načteného SettingsState.

**Vstupy a jednotky:** BuildContext,state.

**Výsledek:** Loadingwidget nebo seznam.

**Postup a větvení:** Loadingguard; jednorázový postframe; info,unknowncard,empty/add nebo configmap. ID pera v řádku seznamu zobrazuje přes `zobrazitelneIdPera` (ruční `manual-…` jako „přidáno ručně (bez NFC)“).

**Účinky:** Může naplánovat review; ostatní efekty ažv akcích.

**Chyby a meze:** Není samostatné chybové zobrazení načítání ani aktivace vybraného pera.

**Volající a návaznosti:** _InsulinPensViewState.build podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Rebuild po Cubit emit; _subtypeReviewChecked brání druhému plánu za mount.

<a id="symbol-b8670678552b7ba5"></a>
## _InsulinPensViewState.build.@builder:1.@addPostFrameCallback:1

`SYMBOL-b8670678552b7ba5` · zdrojové řádky 345–347 · callback

```dart
(_)
```

Stabilní role: `insulin-pens.review.post-frame`.

**Účel:** Odloží jednorázový přehled per po vykreslení.

**Vstupy a jednotky:** Timestamp callbacku ignorován; zachycený pens.

**Výsledek:** void.

**Postup a větvení:** Unawaited _maybeShowSubtypeReview(pens).

**Účinky:** Prefs čtení a dialog uvnitřhelperu.

**Chyby a meze:** Guard se nastavuje před schedulingem; prázdnárapidmnožina tak nemusí při pozdější změně znovu vyvolatreview.

**Volající a návaznosti:** _InsulinPensViewState.build.@builder:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Callback sám nemá mountedguard; helper jej má ažpo prefs/load.

<a id="symbol-0065ec9a0a54e32c"></a>
## _InsulinPensViewState.build.@builder:1.@onPrimary:1

`SYMBOL-0065ec9a0a54e32c` · zdrojové řádky 391–391 · callback

```dart
()
```

Stabilní role: `insulin-pens.list.empty-add`.

**Účel:** Otevře přidání z prázdného stavu.

**Vstupy a jednotky:** Pagecontext.

**Výsledek:** void.

**Postup a větvení:** _openAddPenWizard(context).

**Účinky:** Navigace.

**Chyby a meze:** Sám neskenuje ani neukládá.

**Volající a návaznosti:** _InsulinPensViewState.build.@builder:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Bez singleflightguardu opakovaného kliknutí.

<a id="symbol-ba1fa35e2c722a94"></a>
## _InsulinPensViewState.build.@builder:1.@map:1

`SYMBOL-ba1fa35e2c722a94` · zdrojové řádky 394–488 · callback

```dart
(config)
```

Stabilní role: `insulin-pens.list.map-config-card`.

**Účel:** Sestaví jednu kartu konfigurace pera.

**Vstupy a jednotky:** PenConfig config a l10n/theme/context.

**Výsledek:** Card ListTile.

**Postup a větvení:** Typ long jinakrapidtext; rapidbadge shortlabel nebo?; jméno/zobrazitelné ID (ruční jako „přidáno ručně (bez NFC)“, klíče widgetů dál s původním penId)/model/warning; podmíněné náplňové a jehlovébadge; edit/delete akce.

**Účinky:** Podwidget náplně může načíst statistiku.

**Chyby a meze:** Customcolor jinánežblue jegray; neznámýrapidpodtyp je?, větev červenéhostylu pro subtypeStrnull se kvůli??nedosáhne.

**Volající a návaznosti:** _InsulinPensViewState.build.@builder:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Podle aktuálního seznamu, childstates bez ValueKey pro fyzickou identitu mohou být znovupoužity.

<a id="symbol-0b5ec61e055475cf"></a>
## _InsulinPensViewState.build.@builder:1.@map:1.@onPressed:1

`SYMBOL-0b5ec61e055475cf` · zdrojové řádky 473–478 · callback

```dart
()
```

Stabilní role: `insulin-pens.list.delete-open`.

**Účel:** Otevře potvrzení smazání vybraného pera.

**Vstupy a jednotky:** Context,cubit,config,l10n.

**Výsledek:** void.

**Postup a větvení:** _confirmDelete se zachyceným config.

**Účinky:** Dialog, samotné mazání ažpotvrzením.

**Chyby a meze:** Nepřepíná aktivní pero.

**Volající a návaznosti:** _InsulinPensViewState.build.@builder:1.@map:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Bez await nebo výběru další konfigurace.

<a id="symbol-0fda49d79ae399f4"></a>
## _InsulinPensViewState.build.@builder:1.@map:1.@onTap:1

`SYMBOL-0fda49d79ae399f4` · zdrojové řádky 480–485 · callback

```dart
()
```

Stabilní role: `insulin-pens.list.edit-open`.

**Účel:** Otevře úpravu příslušného pera.

**Vstupy a jednotky:** Context,cubit,config,l10n.

**Výsledek:** Future\<void> vrácené helperem.

**Postup a větvení:** _showEditDialog se zachyceným config.

**Účinky:** Čte autoPrime a otevře draft.

**Chyby a meze:** Rowtap není výběr pro příští dávku; předchozí config zůstává snímkem.

**Volající a návaznosti:** _InsulinPensViewState.build.@builder:1.@map:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Helper po await kontroluje contextmounted.

<a id="symbol-d37facd5e0051b07"></a>
## _InsulinPensViewState.build.@builder:1.@onPressed:1

`SYMBOL-d37facd5e0051b07` · zdrojové řádky 500–500 · callback

```dart
()
```

Stabilní role: `insulin-pens.list.footer-add`.

**Účel:** Otevře průvodce ze spodního tlačítka.

**Vstupy a jednotky:** Pagecontext.

**Výsledek:** void.

**Postup a větvení:** _openAddPenWizard(context).

**Účinky:** Navigace.

**Chyby a meze:** Tlačítko se skládá jen pro neprázdnápera.

**Volající a návaznosti:** _InsulinPensViewState.build.@builder:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Bez ochrany proti více souběžným navigacím.

<a id="symbol-badb751fd6dd702e"></a>
## _InsulinPensViewState._openAddPenWizard

`SYMBOL-badb751fd6dd702e` · zdrojové řádky 510–521 · method

```dart
void _openAddPenWizard(BuildContext context)
```

**Účel:** Otevře celý průvodce přidáním pera a po true načte nové nabídky.

**Vstupy a jednotky:** BuildContext; Navigator.push\<bool>.

**Výsledek:** async void; účinky po výsledku true.

**Postup a větvení:** Push MaterialPageRoute AddPenWizardPage; při true a context.mounted zahájí neawaitloadSettings a awaitmapuaDAO jména.

**Účinky:** Navigace a následné čtení nastavení/API/DAO.

**Chyby a meze:** False/null neobnovuje; contextmounted nekryje pozdější _loadRapid namespředchozí await; jednotlivéhelperyguardujíUI. Samotné otevření neskenuje.

**Volající a návaznosti:** EmptyCTA a spodní Přidat pero.

**Čas a souběh:** LoadSettings běží souběžně se znovunačtením mapy; na návratu není společný snapshot.

<a id="symbol-2be915d96b2d7a55"></a>
## _InsulinPensViewState._openAddPenWizard.@builder:1

`SYMBOL-2be915d96b2d7a55` · zdrojové řádky 513–513 · callback

```dart
(_)
```

Stabilní role: `insulin-pens.wizard.route-build`.

**Účel:** Založí cílovou stránku přidání.

**Vstupy a jednotky:** Route BuildContext ignorován.

**Výsledek:** Const AddPenWizardPage.

**Postup a větvení:** Vrátí nový průvodce bez stagedpen či dávek.

**Účinky:** Průvodce má vlastní následný průchod.

**Chyby a meze:** Samotný builder neprovádí NFC ani nepředává aktuální pero k editaci.

**Volající a návaznosti:** _InsulinPensViewState._openAddPenWizard podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Zobrazeno Navigator.push, návratbool obslouží parenthelper.

<a id="symbol-0a6dcbd3158e513f"></a>
## _InsulinPensViewState._confirmDelete

`SYMBOL-0a6dcbd3158e513f` · zdrojové řádky 523–549 · method

```dart
void _confirmDelete(
    BuildContext context,
    SettingsCubit cubit,
    PenConfig config,
    AppLocalizations l10n,
  )
```

**Účel:** Požádá o potvrzení místního smazání konfigurace.

**Vstupy a jednotky:** Context,SettingsCubit,PenConfig,l10n.

**Výsledek:** void; dialog Smazat? se jménem.

**Postup a větvení:** Zrušit pouze zavření; potvrzení spustí removePenConfig bez await a ihnedpop.

**Účinky:** Lokální zápis probíhá v callee, následné best-effort backup/autoPrime cleanup; historické dávky tato metoda nemaže.

**Chyby a meze:** Nezobrazuje úspěch/chybu ani neposkytuje undo. Sama nemaže subtype mapu a neresetuje oba remindery.

**Volající a návaznosti:** Deleteicon příslušné karty pera.

**Čas a souběh:** Dialog se zavře před dokončením asynchronního mazání; opakování se neblokuje jedním storage mutexem.

<a id="ui-32d759411e57515b"></a>
**Otevření dialogu `UI-32d759411e57515b`** (`showDialog<void>`, `insulin_pens_page.dart:529`, vlastník `_InsulinPensViewState._confirmDelete`): Potvrzení smazání pera (`showDialog<void>`): titulek `settingsPenConfigDelete` s otazníkem a jméno pera. Zrušení nic nemění. Potvrzení zavolá `SettingsCubit.removePenConfig(penId)` a dialog zavře.

<a id="symbol-7acfd9d6e6d49edc"></a>
## _InsulinPensViewState._confirmDelete.@builder:1

`SYMBOL-7acfd9d6e6d49edc` · zdrojové řádky 531–547 · callback

```dart
(ctx)
```

Stabilní role: `insulin-pens.delete.build-dialog`.

**Účel:** Vykreslí smazání konfigurace se jménem.

**Vstupy a jednotky:** Dialogctx a config.name.

**Výsledek:** AlertDialog Smazat?.

**Postup a větvení:** Název,jméno,Zrušit a Smazat.

**Účinky:** Pouze dialog.

**Chyby a meze:** Žádný text o historických dávkách ani serverovém ACK v tomto UI.

**Volající a návaznosti:** _InsulinPensViewState._confirmDelete podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Dialog může být zrušen i bez akce.

<a id="symbol-d3e3fdcf02c4e666"></a>
## _InsulinPensViewState._confirmDelete.@builder:1.@onPressed:1

`SYMBOL-d3e3fdcf02c4e666` · zdrojové řádky 536–536 · callback

```dart
()
```

Stabilní role: `insulin-pens.delete.cancel`.

**Účel:** Zavře mazání bez spuštění odstranění.

**Vstupy a jednotky:** Dialogctx.

**Výsledek:** void.

**Postup a větvení:** Navigator.pop(ctx).

**Účinky:** Jen navigačnípop.

**Chyby a meze:** Žádný zápis.

**Volající a návaznosti:** _InsulinPensViewState._confirmDelete.@builder:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní kliknutí.

<a id="symbol-2e97a8b889fc2e45"></a>
## _InsulinPensViewState._confirmDelete.@builder:1.@onPressed:2

`SYMBOL-2e97a8b889fc2e45` · zdrojové řádky 540–543 · callback

```dart
()
```

Stabilní role: `insulin-pens.delete.confirm`.

**Účel:** Zahájí odstranění konfigurace a ihned zavře potvrzení.

**Vstupy a jednotky:** cubit a config.penId; ctx.

**Výsledek:** void.

**Postup a větvení:** cubit.removePenConfig bez await; Navigator.pop.

**Účinky:** Lokální odstranění a sync hook v callee.

**Chyby a meze:** Chyba future zde není zachycena, žádný wait/error/undo.

**Volající a návaznosti:** _InsulinPensViewState._confirmDelete.@builder:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Pop nečeká na persistence/server.

<a id="symbol-dbc8e0ba98803cc9"></a>
## _InsulinPensViewState._deductInsulinSupply

`SYMBOL-dbc8e0ba98803cc9` · zdrojové řádky 551–633 · method

```dart
Future<void> _deductInsulinSupply(
    String insulinType, {
    String? klic,
    int? supplyId,
  })
```

**Účel:** Po úspěšném save výměny odečte jednu skladovou náplň s opakovatelným klíčem.

**Vstupy a jednotky:** rapid/long, volitelný klic a supplyId.

**Výsledek:** Future\<void>; žádná shoda=tichonávrat, úspěchdialog, chybaSnackbarretry.

**Postup a větvení:** Mountedvstup; klíčnovyKlicZasob pen-refill jenpokudnull; iddříveznámé nebo prvníshoda list; consume; best-effortlist→mirror; mountedúspěšnýpopup. Catchzachováklíč a aktuálněznáméid v retry.

**Účinky:** Serverlist/consume, lokálnímonitor-mirror aUI; nezapisuje znovu pero/dávku.

**Chyby a meze:** Při selhání před výběremid zůstává idnull a retrylist znovuvybírá. Známéid užnevybírá. Mirrorchybaignorována; mountedpoI/O není obecnývisibilityguard ani serverrollback.

**Volající a návaznosti:** Saveeditoru pouze replacedInDraft, callbackretry.

**Čas a souběh:** Save před tímto voláním, metoda unawaited. Klíč jednéoperace stabilní; nová výměna dostane jinýklíč.

<a id="ui-ad79c7ac8d4c6716"></a>
**Otevření dialogu `UI-ad79c7ac8d4c6716`** (`showDialog<void>`, `insulin_pens_page.dart:598`, vlastník `_InsulinPensViewState._deductInsulinSupply`): Informační dialog po úspěšném odečtu náplně ze zásob (`showDialog<void>`). Titulek `insulinPensDeductedTitle` a text ze `_deductMessage`, tedy zbývající množství a přibližný počet dní; OK dialog zavře. Při chybě odečtu se místo dialogu ukáže SnackBar s „Zkusit znovu“ se stejným klíčem idempotence.

<a id="symbol-92779413c33d3279"></a>
## _InsulinPensViewState._deductInsulinSupply.@builder:1

`SYMBOL-92779413c33d3279` · zdrojové řádky 600–609 · callback

```dart
(ctx)
```

Stabilní role: `insulin-pens.stock.build-success-dialog`.

**Účel:** Ukáže výsledek skladového odečtu.

**Vstupy a jednotky:** Dialogctx,qty,daysLeft,l10n.

**Výsledek:** AlertDialog Odečteno ze zásob.

**Postup a větvení:** _deductMessage a jedinéOK.

**Účinky:** Pouze zobrazení odpovědi consume.

**Chyby a meze:** Neověřuje skutečný obsah pera ani čerstvost monitor mirroru.

**Volající a návaznosti:** _InsulinPensViewState._deductInsulinSupply podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Po consume a pokusu mirror; mountedguard před otevřením.

<a id="symbol-802eba7cd371ea15"></a>
## _InsulinPensViewState._deductInsulinSupply.@builder:1.@onPressed:1

`SYMBOL-802eba7cd371ea15` · zdrojové řádky 605–605 · callback

```dart
()
```

Stabilní role: `insulin-pens.stock.close-success`.

**Účel:** Zavře výsledek skladového odečtu.

**Vstupy a jednotky:** Dialogctx.

**Výsledek:** void.

**Postup a větvení:** Navigator.pop.

**Účinky:** Zavře dialog.

**Chyby a meze:** Odečet nevrací zpět.

**Volající a návaznosti:** _InsulinPensViewState._deductInsulinSupply.@builder:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Po již provedeném consume.

<a id="symbol-d4056e843fdce148"></a>
## _InsulinPensViewState._deductInsulinSupply.@onPressed:1

`SYMBOL-d4056e843fdce148` · zdrojové řádky 619–628 · callback

```dart
()
```

Stabilní role: `insulin-pens.stock.retry-same-operation`.

**Účel:** Zkusí tentýž odečet se zachovanou identitou.

**Vstupy a jednotky:** Zachycený idempotencyKey, odecitanaZasoba a insulinType.

**Výsledek:** void.

**Postup a větvení:** Pokudmounted, unawaited _deductInsulinSupply s původnímklíčem a známým id.

**Účinky:** Nový HTTP pokus, žádný opětovný savepera.

**Chyby a meze:** Idnull při selhání před výběrem znamená znovu list; neznámý commit se neřeší novýmklíčem.

**Volající a návaznosti:** _InsulinPensViewState._deductInsulinSupply podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Stejná operace; nové samostatné výměny mají novéklíče.

<a id="symbol-5dedb0d9692a8c1b"></a>
## _InsulinPensViewState._deductMessage

`SYMBOL-5dedb0d9692a8c1b` · zdrojové řádky 635–651 · method

```dart
static String _deductMessage(
    AppLocalizations l10n,
    double qty,
    double? daysLeft,
  )
```

**Účel:** Vytvoří lokalizované množství a orientační dny po skladovém odečtu.

**Vstupy a jednotky:** doubleqty; nullable doubledaysLeft; l10n.

**Výsledek:** String s plurálem pero/pera/per a případně dny.

**Postup a větvení:** Celočíselné qty bez desetinných míst, jinak `mmolText` s jazykem z `l10n.localeName` na jedno místo (v cs a sk s čárkou, v en s tečkou; N10, je i ve vydaném APK 1.44.0+58); plurálpodle qty.round, textamountsamostatně. Dnyjen>0, floor; jinak koncovátečka.

**Účinky:** Čisté formátování bez odhaduUnebozměn zásob.

**Chyby a meze:** Missingquantity volajícídoplní0; funkce neověřujefinite/negative. Textdnínení klinickýodhad dávky.

**Volající a návaznosti:** Úspěšný skladovýdialog _deductInsulinSupply.

**Čas a souběh:** Žádný čas, používá serverovýdays_left snímek.

<a id="symbol-f353352f27d6684c"></a>
## _InsulinPensViewState._showEditDialog

`SYMBOL-f353352f27d6684c` · zdrojové řádky 653–1067 · method

```dart
Future<void> _showEditDialog(
    BuildContext context,
    SettingsCubit cubit,
    PenConfig config,
    AppLocalizations l10n,
  )
```

**Účel:** Otevře a uloží komplexní draft konfigurace pera s oddělenými následnými kroky.

**Vstupy a jednotky:** Context,cubit,config,l10n; načtenéautoPrime a jméno/podtypnápovědy.

**Výsledek:** Future\<void> dokončí zahájení dialogu; samotný showDialog neníawaitovaný, disposecontrolleru je vthen.

**Postup a větvení:** Pen ID jen zobrazí přes `zobrazitelneIdPera` (ruční jako „přidáno ručně (bez NFC)“) a uloží ho beze změny. ČteautoPrime s fallbackoff; mountedguard; draftjméno/typ/color/model/step, PenCartridgeEditState. OKneprázdnéjméno vytvoříexplicitníPenConfig→saving=true→commit. Při true případněprime settings, neawaitované připomínky/subtypemap/stock a pop; emptynamepouze zavření.

**Účinky:** Lokálníkonfigurace, dluh, settingsprostřiku; potom notifikační, typové a skladové operace samostatně.

**Chyby a meze:** Savingvypneakčnítlačítka, neobsah/formulář, bariéru nebo systémovýback. Nejsou transakce napříčkroky; primefailure popnezabrání; false z úklidu ignorováno; pozdějšíGetIt nebo synchronnícallthrow může nechat dialog saving.

**Volající a návaznosti:** Tap kartypera; UI podsekce a OK callback.

**Čas a souběh:** Statistiky a API nemají společnou request epochu. Mounted není obecný guard viditelnosti. Změny jehly mohou zrušit připomínku ještě před save. Ovladače zůstávají během await save použitelné, přestože OK/Zrušit jsou vypnuté.

<a id="ui-888bf7001bc86b17"></a>
**Otevření dialogu `UI-888bf7001bc86b17`** (`showDialog<void>`, `insulin_pens_page.dart:690`, vlastník `_InsulinPensViewState._showEditDialog`): Editor pera (`showDialog<void>` se `StatefulBuilder`): jméno, ID pera, model, krok, jméno inzulínu, typ, barva, prostřik a stav náplně v `PenCartridgeEditState`. OK během ukládání zablokuje obě tlačítka a zavolá `commitPenEdit`; při neúspěchu ukáže `insulinPensSaveFailed`, po úspěchu s vyměněnou náplní spustí `_deductInsulinSupply`. „Zrušit“ zahodí rozpracované změny.

<a id="symbol-e471e2a6ff3ac0ff"></a>
## _InsulinPensViewState._showEditDialog.@builder:1

`SYMBOL-e471e2a6ff3ac0ff` · zdrojové řádky 692–1059 · callback

```dart
(ctx)
```

Stabilní role: `insulin-pens.edit.build-stateful-dialog`.

**Účel:** Vytvoří vnitřní StatefulBuilder editoru.

**Vstupy a jednotky:** Dialogctx.

**Výsledek:** StatefulBuilder.

**Postup a větvení:** Předá dalšíbuilder a zachycený draft. ID pera v editoru zobrazuje přes `zobrazitelneIdPera` (ruční `manual-…` jako „přidáno ručně (bez NFC)“).

**Účinky:** PouzeUI; controller/draft založené předdialogem.

**Chyby a meze:** showDialog je neawaitovaný; outerhelper se může vrátit dřív než dialog zavře.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Životnost builderu řízená dialogovou route.

<a id="symbol-d89534a659444d65"></a>
## _InsulinPensViewState._showEditDialog.@builder:1.@builder:1

`SYMBOL-d89534a659444d65` · zdrojové řádky 693–1058 · callback

```dart
(ctx, setDialogState)
```

Stabilní role: `insulin-pens.edit.build-fields`.

**Účel:** Vykreslí název, model, typ, mapování, barvu, náplň, jehlu a prostřik.

**Vstupy a jednotky:** Ctx,setDialogState a zachycené draftové hodnoty.

**Výsledek:** AlertDialog.

**Postup a větvení:** Řádek Pen ID ukazuje zobrazitelné ID (ruční jako „přidáno ručně (bez NFC)“). Podmíněněrapidpole, sdílené komponenty a akceOK/Zrušit s savingbránou.

**Účinky:** Samo pouzeUI, podsekce si čtou statistiky.

**Chyby a meze:** Saving vypne pouze dvěakčnítlačítka; pole a vnější dismiss nemají zdebránu.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog.@builder:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Rebuild pouze tohoto dialogového state.

<a id="symbol-99d389bf4de25d6e"></a>
## _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onChanged:1

`SYMBOL-99d389bf4de25d6e` · zdrojové řádky 736–736 · callback

```dart
(v)
```

Stabilní role: `insulin-pens.edit.model-select`.

**Účel:** Převezme vybraný model včetně Nevím.

**Vstupy a jednotky:** String? v.

**Výsledek:** void.

**Postup a větvení:** setDialogState selectedModel=v.

**Účinky:** Draftmodel.

**Chyby a meze:** Neodvozuje jistotu NFC podpory, nemaže modelRaw a sám nemění selectedStep.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog.@builder:1.@builder:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Platí do potvrzení nebo zrušení draftu.

<a id="symbol-2af08e156bbe4d82"></a>
## _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onChanged:1.@setDialogState:1

`SYMBOL-2af08e156bbe4d82` · zdrojové řádky 736–736 · callback

```dart
()
```

Stabilní role: `insulin-pens.edit.model-commit-draft`.

**Účel:** Překreslí model.

**Vstupy a jednotky:** Uzavřené hodnoty a draft dialogu.

**Výsledek:** void.

**Postup a větvení:** selectedModel=v.

**Účinky:** Mění pouze draft dialogu.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onChanged:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-47392647c609c4e2"></a>
## _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onSelectionChanged:1

`SYMBOL-47392647c609c4e2` · zdrojové řádky 760–761 · callback

```dart
(v)
```

Stabilní role: `insulin-pens.edit.insulin-type-select`.

**Účel:** Změní rapid/long větev editoru.

**Vstupy a jednotky:** Set\<String> v.

**Výsledek:** void.

**Postup a větvení:** setDialogState selectedType=v.first.

**Účinky:** Drafttyp a přepočtení UI; podsekce může restartovat stats.

**Chyby a meze:** Podtyp se skrývá, až při save bude prolong uložen null; žádný automatickýmix typ.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog.@builder:1.@builder:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Sekce náplně reaguje async na změnu typu, bez generationguardu.

<a id="symbol-e6fe5c85d28debe5"></a>
## _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onSelectionChanged:1.@setDialogState:1

`SYMBOL-e6fe5c85d28debe5` · zdrojové řádky 761–761 · callback

```dart
()
```

Stabilní role: `insulin-pens.edit.insulin-type-commit-draft`.

**Účel:** Překreslí typ inzulinu.

**Vstupy a jednotky:** Uzavřené hodnoty a draft dialogu.

**Výsledek:** void.

**Postup a větvení:** selectedType=v.first.

**Účinky:** Mění pouze draft dialogu.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onSelectionChanged:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-043e59d61bbce616"></a>
## _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@map:1

`SYMBOL-043e59d61bbce616` · zdrojové řádky 779–785 · callback

```dart
(name)
```

Stabilní role: `insulin-pens.edit.name-option-map`.

**Účel:** Vytvoří jednu nabídku názvu dávky pro IOB.

**Vstupy a jednotky:** String name z candidateInsulinNames.

**Výsledek:** DropdownMenuItem\<String>.

**Postup a větvení:** Hodnota a zkrácenýtext názvu.

**Účinky:** Bez zápisu.

**Chyby a meze:** Nabídka z historie sama nevybírá podtyp pera.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog.@builder:1.@builder:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Seznam byl vytvořen při otevření editoru.

<a id="symbol-7c0a5596abacd8b5"></a>
## _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onChanged:2

`SYMBOL-7c0a5596abacd8b5` · zdrojové řádky 788–798 · callback

```dart
(v)
```

Stabilní role: `insulin-pens.edit.mapping-name-select`.

**Účel:** Převezme vědomě vybrané jméno mapování.

**Vstupy a jednotky:** String? v.

**Výsledek:** void.

**Postup a větvení:** Nullreturn; nastaví selectedInsulinName; vlastní původníjméno→effective config, jinájména→servermap.

**Účinky:** Pouze draftpodtyp a mapovacíjméno.

**Chyby a meze:** Neznámý klíč může dát null; nezapisuje server hned.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog.@builder:1.@builder:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Použije mapu v okamžiku změny; kandidáti nejsou živýstream.

<a id="symbol-1998506942500dae"></a>
## _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onChanged:2.@setDialogState:1

`SYMBOL-1998506942500dae` · zdrojové řádky 790–797 · callback

```dart
()
```

Stabilní role: `insulin-pens.edit.mapping-name-commit-draft`.

**Účel:** Překreslí jméno a jeho navázaný podtyp.

**Vstupy a jednotky:** Uzavřené hodnoty a draft dialogu.

**Výsledek:** void.

**Postup a větvení:** selectedInsulinName=v; vlastní jméno volá effectivePenSubtype, jinak _penSubtypes[v].

**Účinky:** Mění pouze draft dialogu.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onChanged:2 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-71a66b77fd94441e"></a>
## _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@map:2

`SYMBOL-71a66b77fd94441e` · zdrojové řádky 821–828 · callback

```dart
(s)
```

Stabilní role: `insulin-pens.edit.subtype-option-map`.

**Účel:** Vytvoří možnost podtypu ze sdíleného katalogu.

**Vstupy a jednotky:** Record s.value,s.label.

**Výsledek:** DropdownMenuItem\<String>.

**Postup a větvení:** Použije wireklíč a dlouhý popisek.

**Účinky:** Žádný klinický výpočet.

**Chyby a meze:** Text katalogu není individuální DIA/peak parametr ani doporučení obsahu pera.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog.@builder:1.@builder:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní mapování katalogu.

<a id="symbol-e720e3ade9ba619e"></a>
## _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onChanged:3

`SYMBOL-e720e3ade9ba619e` · zdrojové řádky 831–831 · callback

```dart
(v)
```

Stabilní role: `insulin-pens.edit.subtype-select`.

**Účel:** Změní vybraný podtyp včetně Nevyplněno.

**Vstupy a jednotky:** String? v.

**Výsledek:** void.

**Postup a větvení:** setDialogState selectedSubtype=v.

**Účinky:** Pouze draft.

**Chyby a meze:** Null je legitimní volba auto-detekce, serverové mapování se řeší ažsave.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog.@builder:1.@builder:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Nečeká API.

<a id="symbol-0aabb69ec874d95d"></a>
## _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onChanged:3.@setDialogState:1

`SYMBOL-0aabb69ec874d95d` · zdrojové řádky 831–831 · callback

```dart
()
```

Stabilní role: `insulin-pens.edit.subtype-commit-draft`.

**Účel:** Překreslí podtyp.

**Vstupy a jednotky:** Uzavřené hodnoty a draft dialogu.

**Výsledek:** void.

**Postup a větvení:** selectedSubtype=v.

**Účinky:** Mění pouze draft dialogu.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onChanged:3 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-b71b797b2033ccf0"></a>
## _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onSelectionChanged:2

`SYMBOL-b71b797b2033ccf0` · zdrojové řádky 855–856 · callback

```dart
(v)
```

Stabilní role: `insulin-pens.edit.dose-step-select`.

**Účel:** Změní explicitní krok pro řádek Na pero.

**Vstupy a jednotky:** Set\<double> v s0.5 nebo 1.0.

**Výsledek:** void.

**Postup a větvení:** setDialogState selectedStep=v.first.

**Účinky:** Draftkrok v U.

**Chyby a meze:** Nemění základní výpočet dávky a nedokládá fyzický model.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog.@builder:1.@builder:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Krok se persistuje ažhlavnímOK.

<a id="symbol-2174fbf3fdb3fd09"></a>
## _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onSelectionChanged:2.@setDialogState:1

`SYMBOL-2174fbf3fdb3fd09` · zdrojové řádky 856–856 · callback

```dart
()
```

Stabilní role: `insulin-pens.edit.dose-step-commit-draft`.

**Účel:** Překreslí krok pera.

**Vstupy a jednotky:** Uzavřené hodnoty a draft dialogu.

**Výsledek:** void.

**Postup a větvení:** selectedStep=v.first.

**Účinky:** Mění pouze draft dialogu.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onSelectionChanged:2 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-744246e9c53f0df4"></a>
## _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onChanged:4

`SYMBOL-744246e9c53f0df4` · zdrojové řádky 889–889 · callback

```dart
(v)
```

Stabilní role: `insulin-pens.edit.color-select`.

**Účel:** Převezme výsledek sdíleného voliče barvy.

**Vstupy a jednotky:** String v.

**Výsledek:** void.

**Postup a větvení:** setDialogState selectedColor=v.

**Účinky:** Draftbarva.

**Chyby a meze:** Není insulinType a v listtile jiné nežblue zobrazígray.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog.@builder:1.@builder:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Vnější formulář musí být ještěuložen.

<a id="symbol-bb51d44cd5ab0e8f"></a>
## _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onChanged:4.@setDialogState:1

`SYMBOL-bb51d44cd5ab0e8f` · zdrojové řádky 889–889 · callback

```dart
()
```

Stabilní role: `insulin-pens.edit.color-commit-draft`.

**Účel:** Překreslí barvu.

**Vstupy a jednotky:** Uzavřené hodnoty a draft dialogu.

**Výsledek:** void.

**Postup a větvení:** selectedColor=v.

**Účinky:** Mění pouze draft dialogu.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onChanged:4 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-5c48f018003e1ea7"></a>
## _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onChanged:5

`SYMBOL-5c48f018003e1ea7` · zdrojové řádky 898–898 · callback

```dart
()
```

Stabilní role: `insulin-pens.edit.cartridge-child-notify`.

**Účel:** Překreslí editor po mutaci sdíleného náplňového draftu.

**Vstupy a jednotky:** Bez argumentů, cartridge objekt jižzměněn.

**Výsledek:** void.

**Postup a větvení:** setDialogState s prázdnouclosure.

**Účinky:** Jenrebuild, ne dodatkovej save.

**Chyby a meze:** Externí účinky závisí na vlastnící akci, ne na této notifikaci.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog.@builder:1.@builder:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní po dětském callbacku.

<a id="symbol-4ab5ec3f8964de38"></a>
## _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onChanged:5.@setDialogState:1

`SYMBOL-4ab5ec3f8964de38` · zdrojové řádky 898–898 · callback

```dart
()
```

Stabilní role: `insulin-pens.edit.cartridge-notification-rebuild`.

**Účel:** Překreslí sdílený náplňový draft.

**Vstupy a jednotky:** Uzavřené hodnoty a draft dialogu.

**Výsledek:** void.

**Postup a větvení:** Prázdná closure vynutí rebuild; vlastní změnu jižprovedlo dítě.

**Účinky:** Mění pouze draft dialogu.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onChanged:5 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-c5a1cd930e3a361d"></a>
## _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onChanged:6

`SYMBOL-c5a1cd930e3a361d` · zdrojové řádky 906–906 · callback

```dart
()
```

Stabilní role: `insulin-pens.edit.needle-child-notify`.

**Účel:** Překreslí editor po změně jehlového draftu.

**Vstupy a jednotky:** Bez argumentů.

**Výsledek:** void.

**Postup a větvení:** setDialogState s prázdným tělem.

**Účinky:** Rebuild.

**Chyby a meze:** Sama nemění reminder; _onChangeNeedle jej ovšem mění samostatně.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog.@builder:1.@builder:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní po změně dítětem.

<a id="symbol-6833ff4608f99573"></a>
## _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onChanged:6.@setDialogState:1

`SYMBOL-6833ff4608f99573` · zdrojové řádky 906–906 · callback

```dart
()
```

Stabilní role: `insulin-pens.edit.needle-notification-rebuild`.

**Účel:** Překreslí sdílený jehlový draft.

**Vstupy a jednotky:** Uzavřené hodnoty a draft dialogu.

**Výsledek:** void.

**Postup a větvení:** Prázdná closure; data jižmutovalo dítě.

**Účinky:** Mění pouze draft dialogu.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onChanged:6 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-e8e262faa3d53599"></a>
## _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onChanged:7

`SYMBOL-e8e262faa3d53599` · zdrojové řádky 913–913 · callback

```dart
(v)
```

Stabilní role: `insulin-pens.edit.auto-prime-select`.

**Účel:** Převezme změnu volitelného rozpoznávání prostřiku.

**Vstupy a jednotky:** PenAutoPrimeSettings v.

**Výsledek:** void.

**Postup a větvení:** setDialogState autoPrime=v.

**Účinky:** Pouze pracovní nastavení.

**Chyby a meze:** Ukládá se ažpo savepera a jen oproti autoPrimeInitial; žádná klasifikace dávek zde neběží.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog.@builder:1.@builder:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Bez serverového nebo NFC požadavku.

<a id="symbol-238491799d7f19f2"></a>
## _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onChanged:7.@setDialogState:1

`SYMBOL-238491799d7f19f2` · zdrojové řádky 913–913 · callback

```dart
()
```

Stabilní role: `insulin-pens.edit.auto-prime-commit-draft`.

**Účel:** Překreslí nastavení prostřiku.

**Vstupy a jednotky:** Uzavřené hodnoty a draft dialogu.

**Výsledek:** void.

**Postup a větvení:** autoPrime=v.

**Účinky:** Mění pouze draft dialogu.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@onChanged:7 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-8a07f0d3e2500d4f"></a>
## _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@callback:1

`SYMBOL-8a07f0d3e2500d4f` · zdrojové řádky 922–922 · callback

```dart
()
```

Stabilní role: `insulin-pens.edit.cancel`.

**Účel:** Zavře editaci akčním Zrušit.

**Vstupy a jednotky:** Ctx; callbacksestaven jenkdyž!saving.

**Výsledek:** void.

**Postup a větvení:** Navigator.pop(ctx).

**Účinky:** Zahodí neuložený draft a následnéthen uvolní controller.

**Chyby a meze:** Nevrací již provedený reminder reset jehly; systémovýback/bariéra nejsou tímto tlačítkem blokované.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog.@builder:1.@builder:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Po zavření nemusí čekat rozběhnuté asyncstatistiky.

<a id="symbol-10ee82af20ea39ab"></a>
## _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@callback:2

`SYMBOL-10ee82af20ea39ab` · zdrojové řádky 932–1054 · callback

```dart
()
```

Stabilní role: `insulin-pens.edit.save`.

**Účel:** Potvrdí neprázdné jméno a orchestruje oddělené následky.

**Vstupy a jednotky:** Zachycený draft, controller, cubit, services a dialogctx.

**Výsledek:** Future\<void>; při commit false návrat bez zavření, jinak obvyklepop.

**Postup a větvení:** Trimname; empty→pouze zavření. ExplicitníPenConfig se všemi draftpoli, step/modelRaw; saving=true; awaitcommit OR příznaků; false→odemknout+snack. Primepokudzměněn await s catch. Neawaitreminders; mapovacíklíč podle rename/výběru, neawaitovaný upsert/delete; příznak výměny→unawaited odečet skladu.

**Účinky:** Lokálnísave aúkliddluhu, oddělenéprostřikpersistence, reminderAPI, subtypovéHTTP a stock.

**Chyby a meze:** Není transakce. False z úklidu neblokuje; chyba uložení prostřiků ukáže SaveFailed a přesto zavře. Opakovanéobnovování není ACK serveru. Formfields/bariéra při saving nejsou uzamčené. Dvě branchcontexty lze směšovat: updatedPen zachytí před await, pozdější mapování/stock stále čtou mutable selectedType/name/flags. Samotný callback také nemá vstupní if(saving)return; podmínka je při skládání tlačítka.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog.@builder:1.@builder:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Awaitsave přednásledky, kontextmounted jen vybranéUI kroky; unawaited přenosy mohou přežít dialog.

<a id="symbol-c705d98131629577"></a>
## _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@callback:2.@setDialogState:1

`SYMBOL-c705d98131629577` · zdrojové řádky 965–965 · callback

```dart
()
```

Stabilní role: `insulin-pens.edit.save-lock`.

**Účel:** Překreslí příznak ukládání.

**Vstupy a jednotky:** Uzavřené hodnoty a stav hlavního dialogu.

**Výsledek:** void.

**Postup a větvení:** saving=true.

**Účinky:** Mění pouze stav hlavního dialogu.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@callback:2 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-e5147c3d327c714a"></a>
## _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@callback:2.@setDialogState:2

`SYMBOL-e5147c3d327c714a` · zdrojové řádky 979–979 · callback

```dart
()
```

Stabilní role: `insulin-pens.edit.save-unlock-after-failure`.

**Účel:** Překreslí příznak po chybě save.

**Vstupy a jednotky:** Uzavřené hodnoty a stav hlavního dialogu.

**Výsledek:** void.

**Postup a větvení:** saving=false.

**Účinky:** Mění pouze stav hlavního dialogu.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog.@builder:1.@builder:1.@callback:2 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-8afd6854acdf79a8"></a>
## _InsulinPensViewState._showEditDialog.@then:1

`SYMBOL-8afd6854acdf79a8` · zdrojové řádky 1060–1066 · callback

```dart
(_)
```

Stabilní role: `insulin-pens.edit.dispose-name-controller`.

**Účel:** Uvolní controller názvu po libovolném zavření dialogu.

**Vstupy a jednotky:** Výsledekvoid dialogu ignorován.

**Výsledek:** void.

**Postup a větvení:** nameController.dispose().

**Účinky:** Uvolnění UI prostředku.

**Chyby a meze:** Nevrací zpět uloženoukonfiguraci, reminder neboHTTP.

**Volající a návaznosti:** _InsulinPensViewState._showEditDialog podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Future.then po dokončení showDialog; nepo awaitceléhonavazujícího workflow.

<a id="symbol-b20097300cf444b8"></a>
## PenCartridgeEditState

`SYMBOL-b20097300cf444b8` · zdrojové řádky 1077–1129 · class

```dart
class PenCartridgeEditState
```

**Účel:** Mutovatelný draft náplně a jehly pro jediný editor.

**Vstupy a jednotky:** PenConfig a dva vlastní draft příznaky.

**Výsledek:** PenCartridgeEditState; jednotky U, počet záznamů a DateTime.

**Postup a větvení:** Převezme hodnoty konfigurace, doplní práh 50U a limitjehly4; oba změnové příznaky začínají false.

**Účinky:** Samotné změny polí se neukládají do PenConfig.

**Chyby a meze:** Nevaliduje finite, maximum ani vztah remaining/full; připomínka jehly může být změněna jiným helperem už v draftu.

**Volající a návaznosti:** Editor a PenCartridgeSection/_NeedleSection.

**Čas a souběh:** Draft vzniká při otevření; časy se mění jen explicitními akcemi.

<a id="symbol-6d6e09cb124f089f"></a>
## PenCartridgeEditState.new

`SYMBOL-6d6e09cb124f089f` · zdrojové řádky 1078–1090 · constructor

```dart
PenCartridgeEditState(PenConfig config)
      : trackingEnabled = config.trackingEnabled,
        fullU = config.cartridgeFullU,
        remainingU = config.cartridgeRemainingU,
        thresholdU = config.lowThresholdU ??
            InsulinCartridgeService.defaultThresholdU,
        changedAt = config.cartridgeChangedAt,
        // I15: stav jehly.
        needleTrackingEnabled = config.needleTrackingEnabled,
        needleCount = config.needleInjectionCount,
        needleMax = config.needleMaxInjections ??
            InsulinCartridgeService.defaultNeedleMaxInjections,
        needleChangedAt = config.needleChangedAt
```

**Účel:** Zkopíruje aktuální konfiguraci do editovatelného stavu.

**Vstupy a jednotky:** PenConfig config.

**Výsledek:** Nový PenCartridgeEditState.

**Postup a větvení:** Přímé přiřazení náplňových a jehlových polí; threshold null doplní na 50U a needleMax null na 4. Remaining/full ponechá null. Oba příznaky změny mají vlastní výchozí false.

**Účinky:** Bez I/O a bez resetu dluhu.

**Chyby a meze:** Konfigurace se neklonuje pro rollback serveru; lokální pole pouze pracovní.

**Volající a návaznosti:** _showEditDialog před showDialog.

**Čas a souběh:** Časy výměn se přenesou beze změny z původního configu.

<a id="symbol-1b9760c2f3972021"></a>
## PenCartridgeEditState.nulovatDluhPoUlozeni

`SYMBOL-1b9760c2f3972021` · zdrojové řádky 1112–1116 · getter

```dart
bool get nulovatDluhPoUlozeni
```

**Účel:** Rozhodne, zda po save zkusit vynulovat dluh odečtu.

**Vstupy a jednotky:** replacedInDraft a remainingCorrectedInDraft.

**Výsledek:** bool logické OR.

**Postup a větvení:** true po výměně nebo skutečné opravě zůstatku.

**Účinky:** Bez zápisu; actual cleanup provádí commitPenEdit.

**Chyby a meze:** Název parametru cartridgeReplaced v commit nepokrývá celý smysl této brány; stock se řídí jen replacedInDraft.

**Volající a návaznosti:** OK editoru jako argument commitPenEdit.

**Čas a souběh:** Změnový příznak se po další úpravě zpět automaticky nezruší.

<a id="symbol-0e0d0fa481571dbe"></a>
## PenCartridgeEditState.opravitZbyvajici

`SYMBOL-0e0d0fa481571dbe` · zdrojové řádky 1118–1128 · method

```dart
void opravitZbyvajici(double hodnota)
```

**Účel:** Změní draft zůstatku a označí skutečnou změnu.

**Vstupy a jednotky:** double hodnota, nullable remainingU.

**Výsledek:** void; remainingU a případně flag.

**Postup a větvení:** clamp 0 až infinity; pokud nova!=remainingU nastaví true; poté přiřadí.

**Účinky:** Pouze pracovní draft, nemění changedAt nebo sklad.

**Chyby a meze:** Bez horního fullU či isFinite guardu; již true flag se nezruší ani při návratu na původní číslo.

**Volající a návaznosti:** _onCorrectRemaining.

**Čas a souběh:** Synchronní porovnání aktuálního draftu, žádný zápis trvalého času.

<a id="symbol-c64c8718052e48b6"></a>
## PenCartridgeSection

`SYMBOL-c64c8718052e48b6` · zdrojové řádky 1131–1151 · class

```dart
class PenCartridgeSection extends StatefulWidget
```

**Účel:** Zobrazí náplňový draft a statistické odhady.

**Vstupy a jednotky:** penId, insulinType, mutovatelný state, onChanged.

**Výsledek:** StatefulWidget náplňové sekce.

**Postup a větvení:** Obsah a ovladače skládá samostatný state; používá již existující InsulinCartridgeService.

**Účinky:** Widget sám není persistence ani čidlo obsahu.

**Chyby a meze:** penId se v tomto state nevyužívá jako filtr statistických průměrů.

**Volající a návaznosti:** Editor pera.

**Čas a souběh:** Stejný state může při změně typu zahájit novou statistiku.

<a id="symbol-369fa66c51cd9730"></a>
## PenCartridgeSection.new

`SYMBOL-369fa66c51cd9730` · zdrojové řádky 1136–1142 · constructor

```dart
const PenCartridgeSection({
    super.key,
    required this.penId,
    required this.insulinType,
    required this.state,
    required this.onChanged,
  })
```

**Účel:** Předá identitu, typ a sdílený draft náplňové sekci.

**Vstupy a jednotky:** Required penId,insulinType,state,onChanged; volitelný key.

**Výsledek:** Const PenCartridgeSection.

**Postup a větvení:** Pouze uloží argumenty.

**Účinky:** Bez zápisu a bez načítání statistik v konstruktoru.

**Chyby a meze:** Nevyžaduje validní rozsah čísel ani známý insulinType.

**Volající a návaznosti:** _showEditDialog.

**Čas a souběh:** Asynchronní statistika začíná až initState.

<a id="symbol-c46d5d8bff2022e6"></a>
## PenCartridgeSection.createState

`SYMBOL-c46d5d8bff2022e6` · zdrojové řádky 1149–1150 · method

```dart
State<PenCartridgeSection> createState()
```

**Účel:** Vytvoří stav náplňové sekce s nulovými odhady.

**Vstupy a jednotky:** Widgetové argumenty přes State.

**Výsledek:** _PenCartridgeSectionState.

**Postup a větvení:** Nová instance s avgDose/avgDaily/recommend0.

**Účinky:** Žádný I/O v metodě.

**Chyby a meze:** Nula na začátku znamená ještě nenačtený odhad, ne nulovou spotřebu.

**Volající a návaznosti:** Flutter createState.

**Čas a souběh:** Načítání až následným initState.

<a id="symbol-f346ccfcc1f5d88c"></a>
## _PenCartridgeSectionState

`SYMBOL-f346ccfcc1f5d88c` · zdrojové řádky 1153–1398 · class

```dart
class _PenCartridgeSectionState extends State<PenCartridgeSection>
```

**Účel:** Vlastní statistické odhady a ovladače draftu náplně.

**Vstupy a jednotky:** Shared edit state a tři lokální double odhady.

**Výsledek:** Náplňový strom a zprostředkované změny.

**Postup a větvení:** loadStats, projekce, přepínač, doporučení, slider, výměna a korekce.

**Účinky:** Mění pracovní state a volá onChanged; zásoby neodečítá.

**Chyby a meze:** Nemá generation guard, vlastní pen-specific průměr ani ukládání.

**Volající a návaznosti:** PenCartridgeSection.createState.

**Čas a souběh:** Průměry načítá oddělenými await voláními nad typem, ne perem.

<a id="symbol-d6770fbad17fdaa2"></a>
## _PenCartridgeSectionState.initState

`SYMBOL-d6770fbad17fdaa2` · zdrojové řádky 1158–1162 · method

```dart
void initState()
```

**Účel:** Zahájí načtení odhadů spotřeby.

**Vstupy a jednotky:** Widget.insulinType a GetIt služba.

**Výsledek:** void; pozdější stats state.

**Postup a větvení:** super.initState a _loadStats bez await.

**Účinky:** Tři službové dotazy přes helper.

**Chyby a meze:** Zde nečeká ani neukazuje error; helper chybu jen loguje.

**Volající a návaznosti:** Flutter initState.

**Čas a souběh:** Běží souběžně s editací a ostatními API.

<a id="symbol-4567ef05fa7b0f3a"></a>
## _PenCartridgeSectionState.didUpdateWidget

`SYMBOL-4567ef05fa7b0f3a` · zdrojové řádky 1164–1170 · method

```dart
void didUpdateWidget(covariant PenCartridgeSection oldWidget)
```

**Účel:** Znovu načte statistiku při změně rapid/long typu.

**Vstupy a jednotky:** OldWidget a současný widget.

**Výsledek:** void.

**Postup a větvení:** Porovná jen insulinType; při rozdílu _loadStats.

**Účinky:** Asynchronní čtení odhadů.

**Chyby a meze:** Změna penId, samotných dávek nebo jiných polí nový load nevyvolá.

**Volající a návaznosti:** Flutter didUpdateWidget.

**Čas a souběh:** Starý požadavek se neruší a může přepsat novější odhady.

<a id="symbol-1e9fdc6681bc6c02"></a>
## _PenCartridgeSectionState._loadStats

`SYMBOL-1e9fdc6681bc6c02` · zdrojové řádky 1172–1188 · method

```dart
Future<void> _loadStats()
```

**Účel:** Načte tři odhady spotřeby pro aktuální typ inzulinu.

**Vstupy a jednotky:** InsulinCartridgeService a widget.insulinType.

**Výsledek:** Future\<void>; avgDose,avgDaily,recommend.

**Postup a větvení:** Sekvenčně await averageDoseU,averageDailyU,recommendThresholdU; při mounted najednou uloží 3 výsledky.

**Účinky:** Čte DAO přes službu, pak setState.

**Chyby a meze:** Catch jen loguje, předchozí odhady zůstávají. Typ se čte z widgetu před každým await, při změně během běhu mohou mít výsledky různé typy/snímky.

**Volající a návaznosti:** initState a didUpdateWidget.

**Čas a souběh:** Bez request epochy; tři samostatné časové/DB snímky, recommend navíc znovu počítá daily.

<a id="symbol-7a6e33c7c3ae826a"></a>
## _PenCartridgeSectionState._loadStats.@setState:1

`SYMBOL-7a6e33c7c3ae826a` · zdrojové řádky 1179–1183 · callback

```dart
()
```

Stabilní role: `insulin-pens.cartridge.stats-commit`.

**Účel:** Překreslí tři statistické odhady.

**Vstupy a jednotky:** Uzavřené hodnoty a stav náplňové sekce.

**Výsledek:** void.

**Postup a větvení:** _avgDose=avgDose; _avgDaily=avgDaily; _recommend=rec.

**Účinky:** Mění pouze stav náplňové sekce.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _PenCartridgeSectionState._loadStats podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-e94b75b6bae8adcd"></a>
## _PenCartridgeSectionState._projection

`SYMBOL-e94b75b6bae8adcd` · zdrojové řádky 1190–1199 · method

```dart
String _projection(AppLocalizations l10n, double u)
```

**Účel:** Formátuje orientační počet dávek a dnů pro množství U.

**Vstupy a jednotky:** l10n,doubleu; avgDose a avgDaily v U a U/den.

**Výsledek:** String spojený střední tečkou nebo prázdný.

**Postup a větvení:** Pro každý kladný průměr přidá floor(u/průměr); jinak danou část vynechá.

**Účinky:** Čistá prezentace bez léčebného výpočtu.

**Chyby a meze:** Bez isFinite nebo záruky budoucí spotřeby; odhady jsou pro typ napříč pery.

**Volající a návaznosti:** Build zbývajícího množství a prahu.

**Čas a souběh:** Žádný vlastní čas, používá uložené odhady z poslední odezvy.

<a id="symbol-319c35056c343538"></a>
## _PenCartridgeSectionState.build

`SYMBOL-319c35056c343538` · zdrojové řádky 1201–1343 · method

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí přepínač náplně, grafický odhad a draft ovladače.

**Vstupy a jednotky:** State, full/remaining/threshold nullable U a odhady.

**Výsledek:** Column vypnutého hintu nebo plné náplňové sekce.

**Postup a větvení:** Defaultfull300, remaining full, threshold 50; ratio clamp 0..1. Barva <=threshold/2 červená, <=threshold oranžová, jinak zelená. Slider0..full; doporučení jenrecommend>0.

**Účinky:** Callbacky mění draft a oznamují změnu rodiči.

**Chyby a meze:** Zobrazené defaulty nejsou vždy ihned zapsaná pole; recommend může přesáhnoutfull, clamp slideru neomezuje uložený threshold. Invalid full může poškodit slider.

**Volající a návaznosti:** Flutter build PenCartridgeSection.

**Čas a souběh:** Čísla se tisknou 0 desetinných míst; projekcefloor; datum z draftu bez časového pásma profilu.

<a id="symbol-e5953b74601806bd"></a>
## _PenCartridgeSectionState.build.@onChanged:1

`SYMBOL-e5953b74601806bd` · zdrojové řádky 1224–1235 · callback

```dart
(v)
```

Stabilní role: `insulin-pens.cartridge.tracking-toggle`.

**Účel:** Zapne/vypne hlídání v draftu a při zapnutí doplní chybějící hodnoty.

**Vstupy a jednotky:** boolv.

**Výsledek:** void.

**Postup a větvení:** setState tracking=v; ontrue null full→300,null remaining→full,null threshold→50; onChanged.

**Účinky:** Draft, vypnutí hodnoty nemaže.

**Chyby a meze:** Není přímý save ani resetnotifikace v této closure; defaulty nejsou fyzické měření.

**Volající a návaznosti:** _PenCartridgeSectionState.build podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní callback, následné uložení ažhlavníOK.

<a id="symbol-bec31b77655b3eff"></a>
## _PenCartridgeSectionState.build.@onChanged:1.@setState:1

`SYMBOL-bec31b77655b3eff` · zdrojové řádky 1225–1233 · callback

```dart
()
```

Stabilní role: `insulin-pens.cartridge.tracking-commit`.

**Účel:** Překreslí hlídání a jeho defaulty.

**Vstupy a jednotky:** Uzavřené hodnoty a sdílený náplňový draft.

**Výsledek:** void.

**Postup a větvení:** tracking=v; při true doplní pouze null full/remaining/threshold.

**Účinky:** Mění pouze sdílený náplňový draft.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _PenCartridgeSectionState.build.@onChanged:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-0f8526b990b7ebe4"></a>
## _PenCartridgeSectionState.build.@callback:1

`SYMBOL-0f8526b990b7ebe4` · zdrojové řádky 1284–1287 · callback

```dart
()
```

Stabilní role: `insulin-pens.cartridge.apply-recommended-threshold`.

**Účel:** Převezme vypočtený zásobní práh.

**Vstupy a jednotky:** _recommend>0 a sharedstate.

**Výsledek:** void.

**Postup a větvení:** setState thresholdU=_recommend; onChanged.

**Účinky:** Pouze draft.

**Chyby a meze:** Neclampuje hodnotu kfull a není doporučení dávky inzulinu.

**Volající a návaznosti:** _PenCartridgeSectionState.build podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Metoda dostupná po stats; čeká hlavnísave.

<a id="symbol-a8f4c4bb66db6c08"></a>
## _PenCartridgeSectionState.build.@callback:1.@setState:1

`SYMBOL-a8f4c4bb66db6c08` · zdrojové řádky 1285–1285 · callback

```dart
()
```

Stabilní role: `insulin-pens.cartridge.recommended-threshold-commit`.

**Účel:** Překreslí doporučený zásobní práh.

**Vstupy a jednotky:** Uzavřené hodnoty a sdílený náplňový draft.

**Výsledek:** void.

**Postup a větvení:** st.thresholdU=_recommend.

**Účinky:** Mění pouze sdílený náplňový draft.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _PenCartridgeSectionState.build.@callback:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-c0a2323eb7801ab7"></a>
## _PenCartridgeSectionState.build.@onChanged:2

`SYMBOL-c0a2323eb7801ab7` · zdrojové řádky 1298–1301 · callback

```dart
(v)
```

Stabilní role: `insulin-pens.cartridge.threshold-slider`.

**Účel:** Převezme posun UI prahu v U.

**Vstupy a jednotky:** doublev ze Slider0..full.

**Výsledek:** void.

**Postup a větvení:** setState thresholdU=v.roundToDouble; onChanged.

**Účinky:** Draftpráh.

**Chyby a meze:** Divisions je full~/10 profull>=10, ne vždy přesný krok10U; zobrazený clamp neopraví užuložený nadlimitnípráh.

**Volající a návaznosti:** _PenCartridgeSectionState.build podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní, žádnýsamostatnýsave.

<a id="symbol-56fba60cb4332411"></a>
## _PenCartridgeSectionState.build.@onChanged:2.@setState:1

`SYMBOL-56fba60cb4332411` · zdrojové řádky 1299–1299 · callback

```dart
()
```

Stabilní role: `insulin-pens.cartridge.threshold-commit`.

**Účel:** Překreslí zásobní práh.

**Vstupy a jednotky:** Uzavřené hodnoty a sdílený náplňový draft.

**Výsledek:** void.

**Postup a větvení:** st.thresholdU=v.roundToDouble().

**Účinky:** Mění pouze sdílený náplňový draft.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _PenCartridgeSectionState.build.@onChanged:2 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-93f4a4a4471a9036"></a>
## _PenCartridgeSectionState._onChangeCartridge

`SYMBOL-93f4a4a4471a9036` · zdrojové řádky 1345–1375 · method

```dart
Future<void> _onChangeCartridge()
```

**Účel:** Zaznamená výměnu náplně jen do draftu po číselném potvrzení.

**Vstupy a jednotky:** Výsledek _UnitInputDialog s default full nebo 300U.

**Výsledek:** Future\<void>; resultnull nebo<=0 beze změny, jinak nový draft.

**Postup a větvení:** Při validním guardu a mounted zapne tracking, full=remaining=result, changedAt=DateTime.now, replacedInDraft=true; onChanged.

**Účinky:** Žádné zdejší odečtení skladu, zápis pera či reset reminderu.

**Chyby a meze:** Neověřuje finite ani horní mez; více výměn v jednom draftu stále pouze flagtrue.

**Volající a návaznosti:** Náplň vyměněna v editoru.

**Čas a souběh:** Čas zaznamenán při vnitřním potvrzení, ne až při hlavním OK.

<a id="ui-f019ced5f55d5ceb"></a>
**Otevření dialogu `UI-f019ced5f55d5ceb`** (`showDialog<double>`, `insulin_pens_page.dart:1351`, vlastník `_PenCartridgeSectionState._onChangeCartridge`): Výměna náplně (`showDialog<double>`) se sdíleným číselným dialogem `_UnitInputDialog`: objem náplně, výchozí je dosavadní plná náplň nebo výchozí objem. Kladná hodnota změní jen rozpracovaný stav (plná a zbývající náplň, čas výměny, `replacedInDraft`). Dluh staré náplně, připomínka a odečet ze zásob proběhnou až po Uložit; zrušení nebo hodnota ≤ 0 nic nemění.

<a id="symbol-441dc84c773fa38d"></a>
## _PenCartridgeSectionState._onChangeCartridge.@builder:1

`SYMBOL-441dc84c773fa38d` · zdrojové řádky 1353–1357 · callback

```dart
(ctx)
```

Stabilní role: `insulin-pens.cartridge.new-amount-dialog`.

**Účel:** Vytvoří číselný dialog nové náplně.

**Vstupy a jednotky:** Ctx a currentfull nebo 300U.

**Výsledek:** _UnitInputDialog s Vyměnit náplň/Objem náplně(U).

**Postup a větvení:** Předá title,label a initialValue.

**Účinky:** Žádný skladovýodečet.

**Chyby a meze:** Vstupníhodnota je jen předvyplnění, ne detekce fyzickéhoobjemu.

**Volající a návaznosti:** _PenCartridgeSectionState._onChangeCartridge podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Po potvrzení čeká parentguard a hlavnísave.

<a id="symbol-3f5b732342070fe1"></a>
## _PenCartridgeSectionState._onChangeCartridge.@setState:1

`SYMBOL-3f5b732342070fe1` · zdrojové řádky 1367–1373 · callback

```dart
()
```

Stabilní role: `insulin-pens.cartridge.replace-draft`.

**Účel:** Překreslí novou náplň.

**Vstupy a jednotky:** Uzavřené hodnoty a sdílený náplňový draft.

**Výsledek:** void.

**Postup a větvení:** Zapne tracking; full=remaining=result; changedAt=now; replacedInDraft=true.

**Účinky:** Mění pouze sdílený náplňový draft.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _PenCartridgeSectionState._onChangeCartridge podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-1f541b5a542c581d"></a>
## _PenCartridgeSectionState._onCorrectRemaining

`SYMBOL-1f541b5a542c581d` · zdrojové řádky 1377–1397 · method

```dart
Future<void> _onCorrectRemaining()
```

**Účel:** Převezme ruční korekci zbývajícího množství do draftu.

**Vstupy a jednotky:** _UnitInputDialog, initial remaining nebofull/default300.

**Výsledek:** Future\<void>, případně opravený draft.

**Postup a větvení:** Null/negative ukončí; mounted; state.opravitZbyvajici(result), onChanged.

**Účinky:** Bez skladu a bez změny data výměny.

**Chyby a meze:** 0 je povolená; horní mezfull ani finite chybí. Nezměněné číslo nově nenastaví flag, již existujícíflag ale neruší.

**Volající a návaznosti:** Upravit zbývající v editoru.

**Čas a souběh:** Definitivní reset dluhu až hlavní úspěšné uložení.

<a id="ui-eaa63f32c42c3311"></a>
**Otevření dialogu `UI-eaa63f32c42c3311`** (`showDialog<double>`, `insulin_pens_page.dart:1382`, vlastník `_PenCartridgeSectionState._onCorrectRemaining`): Oprava zbývajícího inzulínu (`showDialog<double>`) se stejným `_UnitInputDialog`, výchozí je dosavadní zbytek nebo plná náplň. Hodnota ≥ 0 se do rozpracovaného stavu zapíše přes `opravitZbyvajici`; zrušení nebo záporná hodnota nic nemění.

<a id="symbol-9399b843186a1e78"></a>
## _PenCartridgeSectionState._onCorrectRemaining.@builder:1

`SYMBOL-9399b843186a1e78` · zdrojové řádky 1384–1388 · callback

```dart
(ctx)
```

Stabilní role: `insulin-pens.cartridge.correct-amount-dialog`.

**Účel:** Vytvoří číselný vstup opravy zůstatku.

**Vstupy a jednotky:** Ctx a remaining nebofull/default300U.

**Výsledek:** _UnitInputDialog Upravit zbývající.

**Postup a větvení:** Předá popisek Zbývající inzulín(U) a initial.

**Účinky:** Žádný resetdluhu vbuilderu.

**Chyby a meze:** Null či invalidtext znamená bez následnékorekce; hornímez nekontroluje.

**Volající a návaznosti:** _PenCartridgeSectionState._onCorrectRemaining podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Po návratu parentvoláopravitZbyvajici.

<a id="symbol-1b946d5f71f0960d"></a>
## _PenCartridgeSectionState._onCorrectRemaining.@setState:1

`SYMBOL-1b946d5f71f0960d` · zdrojové řádky 1392–1395 · callback

```dart
()
```

Stabilní role: `insulin-pens.cartridge.correct-draft`.

**Účel:** Překreslí opravený zůstatek.

**Vstupy a jednotky:** Uzavřené hodnoty a sdílený náplňový draft.

**Výsledek:** void.

**Postup a větvení:** st.opravitZbyvajici(result).

**Účinky:** Mění pouze sdílený náplňový draft.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _PenCartridgeSectionState._onCorrectRemaining podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-39066e56b11182e9"></a>
## _UnitInputDialog

`SYMBOL-39066e56b11182e9` · zdrojové řádky 1400–1420 · class

```dart
class _UnitInputDialog extends StatefulWidget
```

**Účel:** Sdílený stavový vstup množství pro náplň nebo korekci.

**Vstupy a jednotky:** title,label,initialValue double v U.

**Výsledek:** Dialog vracející double? přes Navigator.

**Postup a větvení:** Vlastní controller a jeho dispose drží State, návrat může být null.

**Účinky:** Nemá vlastní persistence ani callback do zásob.

**Chyby a meze:** Parser výsledku nekontroluje rozsah nebo finite; to částečně dělají volající.

**Volající a návaznosti:** _onChangeCartridge a _onCorrectRemaining.

**Čas a souběh:** InitialValue se předvyplní zaokrouhlená na celé U.

<a id="symbol-bcbfbc073cdefa2f"></a>
## _UnitInputDialog.new

`SYMBOL-bcbfbc073cdefa2f` · zdrojové řádky 1408–1412 · constructor

```dart
const _UnitInputDialog({
    required this.title,
    required this.label,
    required this.initialValue,
  })
```

**Účel:** Předá texty a předvyplněné množství číselnému dialogu.

**Vstupy a jednotky:** Required Stringtitle,label,doubleinitialValue.

**Výsledek:** Const _UnitInputDialog.

**Postup a větvení:** Přiřadí tři final pole.

**Účinky:** Bez I/O.

**Chyby a meze:** Žádná validace hodnoty při konstrukci.

**Volající a návaznosti:** Náplňový a korekční vnitřní dialog.

**Čas a souběh:** Controller vytvoří initState později.

<a id="symbol-ae1986158a27e34d"></a>
## _UnitInputDialog.createState

`SYMBOL-ae1986158a27e34d` · zdrojové řádky 1418–1419 · method

```dart
State<_UnitInputDialog> createState()
```

**Účel:** Vytvoří vlastníka controlleru číselného dialogu.

**Vstupy a jednotky:** Widget přes State.

**Výsledek:** _UnitInputDialogState.

**Postup a větvení:** Nová instance state.

**Účinky:** Bez měření či čtení pera.

**Chyby a meze:** Neověřuje platnost textových hodnot.

**Volající a návaznosti:** Flutter createState.

**Čas a souběh:** Controller žije až mezi initState/dispose.

<a id="symbol-c3d82306faad0493"></a>
## _UnitInputDialogState

`SYMBOL-c3d82306faad0493` · zdrojové řádky 1422–1466 · class

```dart
class _UnitInputDialogState extends State<_UnitInputDialog>
```

**Účel:** Drží a uvolňuje textové množství v U.

**Vstupy a jednotky:** Latefinal _ctrl a _UnitInputDialog widget.

**Výsledek:** Strom AlertDialog.

**Postup a větvení:** Init předvyplní celé U; build nabízí zrušení a parsování; dispose ruší controller.

**Účinky:** Pouze UI paměť.

**Chyby a meze:** Nemá vlastní validátor, opakovaný chybný text vrátí null a zavře dialog.

**Volající a návaznosti:** _UnitInputDialog.createState.

**Čas a souběh:** Životnost je vlastní dialogový state, ne then nad cizím controllerem.

<a id="symbol-938fac15394b46f0"></a>
## _UnitInputDialogState.initState

`SYMBOL-938fac15394b46f0` · zdrojové řádky 1425–1431 · method

```dart
void initState()
```

**Účel:** Předvyplní množství textem s nulou desetinných míst.

**Vstupy a jednotky:** widget.initialValue.

**Výsledek:** void, inicializovaný TextEditingController.

**Postup a větvení:** super.initState a toStringAsFixed(0).

**Účinky:** Alokuje controller.

**Chyby a meze:** Předvyplnění může zobrazit zaokrouhlenou hodnotu odlišnou od původního desetinného draftu.

**Volající a návaznosti:** Flutter initState.

**Čas a souběh:** Pouze počáteční hodnota, pozdější widget update zde nepřebírá.

<a id="symbol-eec6f2967a330e37"></a>
## _UnitInputDialogState.dispose

`SYMBOL-eec6f2967a330e37` · zdrojové řádky 1433–1437 · method

```dart
void dispose()
```

**Účel:** Uvolní controller číselného dialogu.

**Vstupy a jednotky:** Vlastní _ctrl.

**Výsledek:** void.

**Postup a větvení:** _ctrl.dispose a super.dispose.

**Účinky:** Uvolní UI prostředek.

**Chyby a meze:** Neukládá a neruší již provedené navazující operace.

**Volající a návaznosti:** Flutter unmount dialogu.

**Čas a souběh:** Běží v životním cyklu state po uzavření.

<a id="symbol-2c03d37d05fb8b6b"></a>
## _UnitInputDialogState.build

`SYMBOL-2c03d37d05fb8b6b` · zdrojové řádky 1439–1465 · method

```dart
Widget build(BuildContext context)
```

**Účel:** Zobrazí číselný vstup a vrátí parsovaný údaj.

**Vstupy a jednotky:** Text controlleru a title,label; MaterialLocalizations.

**Výsledek:** AlertDialog; OKvrací double? a Zrušit null.

**Postup a větvení:** Číselná klávesnice, suffixU; OKzamění čárky za tečky a double.tryParse, následně pop.

**Účinky:** Zavírá jen tento vnitřní dialog.

**Chyby a meze:** Neplatný text nemá chybový banner; vrátínull stejně jako zrušení. Number keyboard není finite/range validace.

**Volající a návaznosti:** Flutter dialog build.

**Čas a souběh:** Bez saving guardu; čtení textu při stiskuOK.

<a id="symbol-4f594de9e8ea4d2e"></a>
## _UnitInputDialogState.build.@onPressed:1

`SYMBOL-4f594de9e8ea4d2e` · zdrojové řádky 1453–1453 · callback

```dart
()
```

Stabilní role: `insulin-pens.units.cancel`.

**Účel:** Zavře číselný dialog bez výsledku.

**Vstupy a jednotky:** Context.

**Výsledek:** void.

**Postup a větvení:** Navigator.pop(context).

**Účinky:** Pouzezavření.

**Chyby a meze:** Nepotvrdí změnu vnějšího draftu.

**Volající a návaznosti:** _UnitInputDialogState.build podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní akceZrušit.

<a id="symbol-10158b31fe57320f"></a>
## _UnitInputDialogState.build.@onPressed:2

`SYMBOL-10158b31fe57320f` · zdrojové řádky 1457–1460 · callback

```dart
()
```

Stabilní role: `insulin-pens.units.parse-and-return`.

**Účel:** Vrátí parsované U i s chybějícím validátorem.

**Vstupy a jednotky:** Textctrl; čárka zaměněna zatečku.

**Výsledek:** void, Navigator resultdouble?.

**Postup a větvení:** double.tryParse a pop(context,v).

**Účinky:** Zavře vnitřnídialog.

**Chyby a meze:** Nullinvalidtext se nerozliší odCancel; finite a rozsah se zde neověřují.

**Volající a návaznosti:** _UnitInputDialogState.build podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Jednorázovýtext přiOK.

<a id="symbol-af4fd35c3a589089"></a>
## _CartridgeBadge

`SYMBOL-af4fd35c3a589089` · zdrojové řádky 1468–1475 · class

```dart
class _CartridgeBadge extends StatefulWidget
```

**Účel:** Připojí ke kartě pera orientační náplňový badge.

**Vstupy a jednotky:** PenConfig config.

**Výsledek:** StatefulWidget.

**Postup a větvení:** State načte průměrnou denní spotřebu pro typ.

**Účinky:** V konstrukci nic neodečítá.

**Chyby a meze:** Není měřením fyzického obsahu ani automatickým refresh všech změn.

**Volající a návaznosti:** Seznam jen když trackingEnabled a remaining!=null.

**Čas a souběh:** Badge state má load jen při init, nikoli didUpdateWidget.

<a id="symbol-1a51e088eb4a5567"></a>
## _CartridgeBadge.new

`SYMBOL-1a51e088eb4a5567` · zdrojové řádky 1470–1470 · constructor

```dart
const _CartridgeBadge({required this.config})
```

**Účel:** Předá konfiguraci náplňovému badge.

**Vstupy a jednotky:** Required PenConfig config.

**Výsledek:** Const _CartridgeBadge.

**Postup a větvení:** Přiřadí final config.

**Účinky:** Bez I/O.

**Chyby a meze:** Nekontroluje čísla z konfigurace.

**Volající a návaznosti:** Map seznamu per.

**Čas a souběh:** Stejná instance state může později dostat změněný config bez nového load.

<a id="symbol-7872d10f57d9f7d4"></a>
## _CartridgeBadge.createState

`SYMBOL-7872d10f57d9f7d4` · zdrojové řádky 1473–1474 · method

```dart
State<_CartridgeBadge> createState()
```

**Účel:** Vytvoří stav náplňového badge.

**Vstupy a jednotky:** Widget config.

**Výsledek:** _CartridgeBadgeState s avgDaily0.

**Postup a větvení:** Nová instance.

**Účinky:** Žádné zdejší DB čtení.

**Chyby a meze:** Nula je počáteční neznámý odhad, ne fyzická spotřeba.

**Volající a návaznosti:** Flutter createState.

**Čas a souběh:** Čtení začíná v initState.

<a id="symbol-8bae5d47702de15c"></a>
## _CartridgeBadgeState

`SYMBOL-8bae5d47702de15c` · zdrojové řádky 1477–1530 · class

```dart
class _CartridgeBadgeState extends State<_CartridgeBadge>
```

**Účel:** Drží jeden odhad dní pro kartu pera.

**Vstupy a jednotky:** Config a _avgDaily double.

**Výsledek:** Badge hodnotyU a volitelných dní.

**Postup a větvení:** Load jen při init; build používá aktuální config a uložený průměr.

**Účinky:** Statistický dotaz přes službu.

**Chyby a meze:** Chyba se skryje; po změně typu/stavu bez remountu může zůstat starý průměr.

**Volající a návaznosti:** _CartridgeBadge.createState.

**Čas a souběh:** Bez subscription na dávky a bez generation guardu.

<a id="symbol-4c1b54f886d2e772"></a>
## _CartridgeBadgeState.initState

`SYMBOL-4c1b54f886d2e772` · zdrojové řádky 1480–1484 · method

```dart
void initState()
```

**Účel:** Zahájí statistický odhad dní pro badge.

**Vstupy a jednotky:** Widget.config.insulinType.

**Výsledek:** void; _load Future bez await.

**Postup a větvení:** super.initState a _load.

**Účinky:** Callee čte DAO.

**Chyby a meze:** Metoda sama nemá error UI.

**Volající a návaznosti:** Flutter initState badge.

**Čas a souběh:** Pouze při mountu, ne při každé změně configu.

<a id="symbol-f498d068a43bfa8b"></a>
## _CartridgeBadgeState._load

`SYMBOL-f498d068a43bfa8b` · zdrojové řádky 1486–1494 · method

```dart
Future<void> _load()
```

**Účel:** Načte průměrné denní U pro badge.

**Vstupy a jednotky:** InsulinCartridgeService a config.insulinType.

**Výsledek:** Future\<void>, _avgDaily při mounted.

**Postup a větvení:** Await averageDailyU; setState. Catch bez akce.

**Účinky:** DAO přes službu a lokální state.

**Chyby a meze:** Selhání ponechá starou či 0 hodnotu, bez informace o čerstvosti.

**Volající a návaznosti:** initState badge.

**Čas a souběh:** Jeden asynchronní snímek; bez didUpdateWidget.

<a id="symbol-1529f8cd49319c8d"></a>
## _CartridgeBadgeState._load.@setState:1

`SYMBOL-1529f8cd49319c8d` · zdrojové řádky 1490–1490 · callback

```dart
()
```

Stabilní role: `insulin-pens.cartridge.badge-average-commit`.

**Účel:** Překreslí průměr pro badge.

**Vstupy a jednotky:** Uzavřené hodnoty a stav náplňového badge.

**Výsledek:** void.

**Postup a větvení:** _avgDaily=avg.

**Účinky:** Mění pouze stav náplňového badge.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _CartridgeBadgeState._load podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-c4c839f7ade02b70"></a>
## _CartridgeBadgeState.build

`SYMBOL-c4c839f7ade02b70` · zdrojové řádky 1496–1529 · method

```dart
Widget build(BuildContext context)
```

**Účel:** Formátuje odhad zůstatku a zásobních dnů v seznamu.

**Vstupy a jednotky:** Config, práh default 50U, _avgDaily.

**Výsledek:** Barevný řádek remaining U a případně floor(remaining/avgDaily) dní.

**Postup a větvení:** Null remaining→0 v metodě, ale rodič takový badge nevloží; <=half red, <=threshold orange, jinak green.

**Účinky:** Pouze zobrazení, žádná změna dávky.

**Chyby a meze:** Barvy a dny nejsou klinická klasifikace; žádná finite validace; průměr může být starý.

**Volající a návaznosti:** Flutter badge build.

**Čas a souběh:** UtoStringAsFixed0, dnyfloor; použitý průměr z init load.

<a id="symbol-9a975e3890839ccc"></a>
## _NeedleSection

`SYMBOL-9a975e3890839ccc` · zdrojové řádky 1533–1548 · class

```dart
class _NeedleSection extends StatefulWidget
```

**Účel:** Vloží ovladače jehly nad stejným pracovním draftem.

**Vstupy a jednotky:** penId,state,onChanged.

**Výsledek:** StatefulWidget _NeedleSection.

**Postup a větvení:** Nezávislý state mění jehlová pole a umí resetovat reminder.

**Účinky:** Samotná konstrukce je bez I/O.

**Chyby a meze:** Draft data a reminder nejsou atomické, reset může nastat před hlavním save.

**Volající a návaznosti:** Editor pera.

**Čas a souběh:** Widget sdílí draft po dobu otevřeného editoru.

<a id="symbol-90e15e947e5a98a5"></a>
## _NeedleSection.new

`SYMBOL-90e15e947e5a98a5` · zdrojové řádky 1536–1540 · constructor

```dart
const _NeedleSection({
    required this.penId,
    required this.state,
    required this.onChanged,
  })
```

**Účel:** Předá identitu a draft sekci jehly.

**Vstupy a jednotky:** Required penId,state,onChanged.

**Výsledek:** Const _NeedleSection.

**Postup a větvení:** Přiřadí final pole.

**Účinky:** Bez trvalého zápisu.

**Chyby a meze:** Konstruktor nevaliduje počet nebo limit.

**Volající a návaznosti:** _showEditDialog.

**Čas a souběh:** Žádný vlastní čas v konstrukci.

<a id="symbol-2998b3a5ae9649dc"></a>
## _NeedleSection.createState

`SYMBOL-2998b3a5ae9649dc` · zdrojové řádky 1546–1547 · method

```dart
State<_NeedleSection> createState()
```

**Účel:** Vytvoří obsluhu jehlových ovladačů.

**Vstupy a jednotky:** Widget přes State.

**Výsledek:** _NeedleSectionState.

**Postup a větvení:** Nový state bez kopií draftových čítačů.

**Účinky:** Žádný I/O.

**Chyby a meze:** Stav je sdílený mutable objekt rodiče.

**Volající a návaznosti:** Flutter createState.

**Čas a souběh:** Nevytváří zvláštní persistenci.

<a id="symbol-86d23689198c57a6"></a>
## _NeedleSectionState

`SYMBOL-86d23689198c57a6` · zdrojové řádky 1550–1678 · class

```dart
class _NeedleSectionState extends State<_NeedleSection>
```

**Účel:** Vlastní interakce jehlové části editoru.

**Vstupy a jednotky:** Sharedstate a callback.

**Výsledek:** Jehla UI a asyncreset.

**Postup a větvení:** Buildswitch, počet/limit, plusminus1..30 a výměna.

**Účinky:** Pracovní změny; _onChangeNeedle navíc zruší skutečnou reminder frontu/prefs přes službu.

**Chyby a meze:** Zrušení hlavního dialogu nevrací provedený reset reminderu.

**Volající a návaznosti:** _NeedleSection.createState.

**Čas a souběh:** Čas při zapnutí bez data nebo výměně je DateTime.now.

<a id="symbol-d1ee2b390c7354ab"></a>
## _NeedleSectionState.build

`SYMBOL-d1ee2b390c7354ab` · zdrojové řádky 1551–1660 · method

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí hlídání jehly a její limit jako připomínku.

**Vstupy a jednotky:** needleTrackingEnabled,needleCount,needleMax,needleChangedAt.

**Výsledek:** Column s hintem nebo počtem/limitem a ovladači.

**Postup a větvení:** atLimit count>=max→orange a warning; minus povolené>1, plus<30; data draftu.

**Účinky:** Callbacky mění draft, ne dávky.

**Chyby a meze:** Původní mimořádný limit neclampuje při build; ovladače jsou jen UIhranice. Výchozí 4 není odborné schválení reuse.

**Volající a návaznosti:** Flutter build jehlové sekce.

**Čas a souběh:** Datum výměny z draftu den.měsíc.rok, nikoli timer.

<a id="symbol-97013e8894ccb562"></a>
## _NeedleSectionState.build.@onChanged:1

`SYMBOL-97013e8894ccb562` · zdrojové řádky 1567–1576 · callback

```dart
(v)
```

Stabilní role: `insulin-pens.needle.tracking-toggle`.

**Účel:** Zapne/vypne jehlový draft a při prvním zapnutí dá čas.

**Vstupy a jednotky:** boolv.

**Výsledek:** void.

**Postup a větvení:** setState tracking=v; pokudv a changedAtnull→now; onChanged.

**Účinky:** Draft; count se zapnutím nevynuluje.

**Chyby a meze:** Nevydává odborné doporučení životnosti, nevytváří záznam skutečného vpichu.

**Volající a návaznosti:** _NeedleSectionState.build podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Čas označuje zapnutí bez historie, ne nutně skutečnou výměnu.

<a id="symbol-db329917099ac6f3"></a>
## _NeedleSectionState.build.@onChanged:1.@setState:1

`SYMBOL-db329917099ac6f3` · zdrojové řádky 1568–1574 · callback

```dart
()
```

Stabilní role: `insulin-pens.needle.tracking-commit`.

**Účel:** Překreslí hlídání jehly.

**Vstupy a jednotky:** Uzavřené hodnoty a sdílený jehlový draft.

**Výsledek:** void.

**Postup a větvení:** needleTrackingEnabled=v; při true a nullneedleChangedAt nastavínow.

**Účinky:** Mění pouze sdílený jehlový draft.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _NeedleSectionState.build.@onChanged:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-92644a9bae0be5da"></a>
## _NeedleSectionState.build.@callback:1

`SYMBOL-92644a9bae0be5da` · zdrojové řádky 1615–1618 · callback

```dart
()
```

Stabilní role: `insulin-pens.needle.limit-decrease`.

**Účel:** Sníží připomínkový limit o1.

**Vstupy a jednotky:** needleMax>1.

**Výsledek:** void.

**Postup a větvení:** setState needleMax-=1; onChanged.

**Účinky:** Pouze draft.

**Chyby a meze:** Neodečítá jižzapočítané záznamy a nedokládá bezpečný počet použití.

**Volající a návaznosti:** _NeedleSectionState.build podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** MezUI1, původní mimořádné hodnoty předem neclampuje.

<a id="symbol-576b4fdf121df603"></a>
## _NeedleSectionState.build.@callback:1.@setState:1

`SYMBOL-576b4fdf121df603` · zdrojové řádky 1616–1616 · callback

```dart
()
```

Stabilní role: `insulin-pens.needle.limit-decrease-commit`.

**Účel:** Překreslí snížený limit.

**Vstupy a jednotky:** Uzavřené hodnoty a sdílený jehlový draft.

**Výsledek:** void.

**Postup a větvení:** st.needleMax-=1.

**Účinky:** Mění pouze sdílený jehlový draft.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _NeedleSectionState.build.@callback:1 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-af114a4a4c55e95e"></a>
## _NeedleSectionState.build.@callback:2

`SYMBOL-af114a4a4c55e95e` · zdrojové řádky 1629–1632 · callback

```dart
()
```

Stabilní role: `insulin-pens.needle.limit-increase`.

**Účel:** Zvýší připomínkový limit o1.

**Vstupy a jednotky:** needleMax<30.

**Výsledek:** void.

**Postup a větvení:** setState needleMax+=1; onChanged.

**Účinky:** Pouze draft.

**Chyby a meze:** Mez 30 je vlastníUIhranice, ne klinický limit reuse.

**Volající a návaznosti:** _NeedleSectionState.build podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Bez časovače nebo zápisu připomínky v této closure.

<a id="symbol-ad85ae7724af7d1a"></a>
## _NeedleSectionState.build.@callback:2.@setState:1

`SYMBOL-ad85ae7724af7d1a` · zdrojové řádky 1630–1630 · callback

```dart
()
```

Stabilní role: `insulin-pens.needle.limit-increase-commit`.

**Účel:** Překreslí zvýšený limit.

**Vstupy a jednotky:** Uzavřené hodnoty a sdílený jehlový draft.

**Výsledek:** void.

**Postup a větvení:** st.needleMax+=1.

**Účinky:** Mění pouze sdílený jehlový draft.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _NeedleSectionState.build.@callback:2 podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-4d447550e962ddab"></a>
## _NeedleSectionState._onChangeNeedle

`SYMBOL-4d447550e962ddab` · zdrojové řádky 1662–1677 · method

```dart
Future<void> _onChangeNeedle()
```

**Účel:** Zaznamená do draftu novou jehlu a ihned zkusí reset připomínky.

**Vstupy a jednotky:** widget.state a penId.

**Výsledek:** Future\<void>.

**Postup a větvení:** setState trackingtrue,count 0,changedAtnow; onChanged; await resetNeedleForPen v try/catch.

**Účinky:** Jehlová konfigurace je jen draft, ale fronta/prefs reset je trvalý externí efekt už nyní.

**Chyby a meze:** Reset chybu loguje. Zrušit hlavní dialog neobnoví odloženou připomínku ani cooldown; nejde o nově provedený telefonní incident.

**Volající a návaznosti:** Jehla vyměněna.

**Čas a souběh:** UI draft se změní před await a před hlavnímOK; reset nemá rollback.

<a id="symbol-2f5fe339f4293578"></a>
## _NeedleSectionState._onChangeNeedle.@setState:1

`SYMBOL-2f5fe339f4293578` · zdrojové řádky 1664–1668 · callback

```dart
()
```

Stabilní role: `insulin-pens.needle.replace-draft`.

**Účel:** Překreslí novou jehlu.

**Vstupy a jednotky:** Uzavřené hodnoty a sdílený jehlový draft; následný parentnavícresetuje reminder.

**Výsledek:** void.

**Postup a větvení:** trackingtrue,count 0,changedAt=DateTime.now.

**Účinky:** Mění pouze sdílený jehlový draft; následný parentnavícresetuje reminder.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _NeedleSectionState._onChangeNeedle podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-020c05d5c1497b55"></a>
## _NeedleBadge

`SYMBOL-020c05d5c1497b55` · zdrojové řádky 1680–1711 · class

```dart
class _NeedleBadge extends StatelessWidget
```

**Účel:** Zobrazí jehlový čítač na kartě pera.

**Vstupy a jednotky:** PenConfig config.

**Výsledek:** StatelessWidget badge.

**Postup a větvení:** Build používá count a max/default4.

**Účinky:** Bez zápisu.

**Chyby a meze:** Počet záznamů není automaticky počet skutečných vpichů do těla.

**Volající a návaznosti:** Seznam per při needleTrackingEnabled.

**Čas a souběh:** Vždy současný config z parentbuild, bez vlastních hodin.

<a id="symbol-405865190c63f292"></a>
## _NeedleBadge.new

`SYMBOL-405865190c63f292` · zdrojové řádky 1682–1682 · constructor

```dart
const _NeedleBadge({required this.config})
```

**Účel:** Předá konfiguraci jehlovému badge.

**Vstupy a jednotky:** Required config.

**Výsledek:** Const _NeedleBadge.

**Postup a větvení:** Pouhé přiřazení pole.

**Účinky:** Bez I/O.

**Chyby a meze:** Nevaliduje count/max.

**Volající a návaznosti:** Karta pera.

**Čas a souběh:** Žádný asynchronní životní cyklus navíc.

<a id="symbol-195e6a1dcf410d2d"></a>
## _NeedleBadge.build

`SYMBOL-195e6a1dcf410d2d` · zdrojové řádky 1685–1710 · method

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí 🪡count/max a oranžovou při limitu.

**Vstupy a jednotky:** Count,nullablemax(default 4),Theme.

**Výsledek:** Padding s Row a textem.

**Postup a větvení:** atLimit count>=max; jinak onSurface; čísla se nezaokrouhlují.

**Účinky:** Pouze UI.

**Chyby a meze:** Nehodnotí bezpečnost jehly a nepřepíná nastavení.

**Volající a návaznosti:** Flutter build badge.

**Čas a souběh:** Bez časové čerstvosti nebo datumové korekce.

<a id="symbol-55d1097a76665623"></a>
## PenUnknownDosesCard

`SYMBOL-55d1097a76665623` · zdrojové řádky 1713–1726 · class

```dart
class PenUnknownDosesCard extends StatefulWidget
```

**Účel:** Zobrazí místní otevřené záznamy neznámé velikosti.

**Vstupy a jednotky:** List\<PenConfig> a optional PenUnknownDoseStore.

**Výsledek:** StatefulWidget s doplněním či odmítnutím záznamu.

**Postup a větvení:** Storedefault při chybějícím injektovaném argumentu; seznam není přímo Drift dávkou.

**Účinky:** Po mountu čtení bezpečného úložiště přes callee.

**Chyby a meze:** Semcard nevykonává NFC a není 0U náhradou; její store/model jsou zde jen dependency kontext.

**Volající a návaznosti:** Seznam per před konfiguracemi, může být vidět i bez per.

**Čas a souběh:** Reload jeninit nebo po vlastní akci, bez živého streamu store.

<a id="symbol-5f3c5cb0302e66e3"></a>
## PenUnknownDosesCard.new

`SYMBOL-5f3c5cb0302e66e3` · zdrojové řádky 1717–1717 · constructor

```dart
const PenUnknownDosesCard({super.key, required this.pens, this.store})
```

**Účel:** Předá pera a případný testovací store kartě.

**Vstupy a jednotky:** Optionalkey,requiredpens,optionalstore.

**Výsledek:** Const PenUnknownDosesCard.

**Postup a větvení:** Přiřadí final pole.

**Účinky:** Žádné skutečné úložiště v konstruktoru.

**Chyby a meze:** Pens není filtr otvorených záznamů; slouží k popisu serialu.

**Volající a návaznosti:** ParentListView.

**Čas a souběh:** Store se vybere jednou ve state, ne při každém buildu.

<a id="symbol-34cd71af8db24533"></a>
## PenUnknownDosesCard.createState

`SYMBOL-34cd71af8db24533` · zdrojové řádky 1724–1725 · method

```dart
State<PenUnknownDosesCard> createState()
```

**Účel:** Vytvoří vlastníka otevřených neúplných záznamů.

**Vstupy a jednotky:** Widget.pens/store.

**Výsledek:** _PenUnknownDosesCardState.

**Postup a větvení:** Nová instance s _open prázdný seznam.

**Účinky:** I/O ažinit_reload.

**Chyby a meze:** Prázdný počáteční seznam není potvrzení, že žádné neúplné dávky neexistují.

**Volající a návaznosti:** Flutter createState.

**Čas a souběh:** Bez externí subscription.

<a id="symbol-c22e9f590f26d8db"></a>
## _PenUnknownDosesCardState

`SYMBOL-c22e9f590f26d8db` · zdrojové řádky 1728–1822 · class

```dart
class _PenUnknownDosesCardState extends State<PenUnknownDosesCard>
```

**Účel:** Drží zobrazený snímek neúplných dávek.

**Vstupy a jednotky:** Latefinal store z widget.store nebo nový default, seznam _open.

**Výsledek:** Karta nebo prázdnýwidget.

**Postup a větvení:** Reloadstore,serial→jméno,localtime format,fill a dismiss.

**Účinky:** Čte a může měnit statusstore nebo otevřít ruční dávku.

**Chyby a meze:** Žádný lifecycle reload při pouhém návratu aplikace a žádný catch kolem _reload/_fill/_dismiss. Skutečný store část chyb polyká.

**Volající a návaznosti:** PenUnknownDosesCard.createState.

**Čas a souběh:** Bez requestgeneration, injektovaný nový store po mountu se nepřepne.

<a id="symbol-1f12df6ee4ddbc8f"></a>
## _PenUnknownDosesCardState.initState

`SYMBOL-1f12df6ee4ddbc8f` · zdrojové řádky 1733–1737 · method

```dart
void initState()
```

**Účel:** Zahájí první reload neúplných dávek bez čekání.

**Vstupy a jednotky:** Default nebo injektovaný store.

**Výsledek:** void.

**Postup a větvení:** super.initState a unawaited(_reload()).

**Účinky:** Čte store prostřednictvím helperu.

**Chyby a meze:** Karta do dokončení vypadá prázdná; žádný loading ani error indikátor.

**Volající a návaznosti:** Flutter initState.

**Čas a souběh:** Jednorázově při mountu.

<a id="symbol-83a817b9c035929f"></a>
## _PenUnknownDosesCardState._reload

`SYMBOL-83a817b9c035929f` · zdrojové řádky 1739–1742 · method

```dart
Future<void> _reload()
```

**Účel:** Obnoví zobrazený seznam otevřených záznamů.

**Vstupy a jednotky:** _store.open() bez penSerial filtru.

**Výsledek:** Future\<void>, celý _open při mounted.

**Postup a větvení:** Await seznam a setState.

**Účinky:** Securestore čtení přes callee, žádné provedení tohoto auditu.

**Chyby a meze:** Defaultstore chybu čtení změní na[]; injektovaný throwingstore nemá zde catch. Prázdno může znamenat chybu.

**Volající a návaznosti:** Init, návrat z fill a dismiss.

**Čas a souběh:** Bez epoch, starší dokončení může nahradit novější snímek.

<a id="symbol-952e9431936d3c0b"></a>
## _PenUnknownDosesCardState._reload.@setState:1

`SYMBOL-952e9431936d3c0b` · zdrojové řádky 1741–1741 · callback

```dart
()
```

Stabilní role: `insulin-pens.unknown.reload-commit`.

**Účel:** Překreslí otevřené neúplné záznamy.

**Vstupy a jednotky:** Uzavřené hodnoty a stav karty neznámých dávek.

**Výsledek:** void.

**Postup a větvení:** _open=list.

**Účinky:** Mění pouze stav karty neznámých dávek.

**Chyby a meze:** Neprovádí trvalé uložení ani síťové potvrzení.

**Volající a návaznosti:** _PenUnknownDosesCardState._reload podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Synchronní setState closure; životnost a mounted řeší volající.

<a id="symbol-1ad7c392b5ec35a3"></a>
## _PenUnknownDosesCardState._penName

`SYMBOL-1ad7c392b5ec35a3` · zdrojové řádky 1744–1749 · method

```dart
String _penName(String serial)
```

**Účel:** Najde jméno konfigurace pro serial neúplného záznamu.

**Vstupy a jednotky:** Stringserial a widget.pens.

**Výsledek:** První přesná penIdshoda→name, jinak původníserial.

**Postup a větvení:** For v pořadí per, pakfallbackserial.

**Účinky:** Bez I/O.

**Chyby a meze:** Neověřuje identitu fyzického pera; i smazané pero může dál mít otevřené záznamy.

**Volající a návaznosti:** Build každého řádku unknowncard.

**Čas a souběh:** Synchronní snímek aktuálního widget.pens.

<a id="symbol-fa8167daacb3e96c"></a>
## _PenUnknownDosesCardState._when

`SYMBOL-fa8167daacb3e96c` · zdrojové řádky 1751–1755 · method

```dart
String _when(DateTime t)
```

**Účel:** Formátuje původní čas neúplného záznamu v místním pásmu telefonu.

**Vstupy a jednotky:** DateTimet.

**Výsledek:** String den.měsíc. HH:mm bez roku.

**Postup a větvení:** toLocal, day/month a vnořenétwo pro hodiny/minuty.

**Účinky:** Čistá prezentace.

**Chyby a meze:** Bez profilu/timezone a bez roku může být starší rok nejednoznačný; nepočítá stáří nebo validitu.

**Volající a návaznosti:** Build unknownitem.

**Čas a souběh:** Čas původního záznamu, ne detectedAt.

<a id="symbol-9cc0d73e6ad59aa6"></a>
## _PenUnknownDosesCardState._when.two

`SYMBOL-9cc0d73e6ad59aa6` · zdrojové řádky 1753–1753 · function

```dart
String two(int n)
```

**Účel:** Doplní číselnou složku času na nejméně 2 znaky.

**Vstupy a jednotky:** intn.

**Výsledek:** String padLeft(2,0).

**Postup a větvení:** toString a padLeft.

**Účinky:** Žádný I/O.

**Chyby a meze:** Nevaliduje rozsah hodiny/minuty, ten dodá DateTime.

**Volající a návaznosti:** Lokální _when pro hour a minute.

**Čas a souběh:** Synchronní bez aktuálních hodin.

<a id="symbol-013c41f54cadffcc"></a>
## _PenUnknownDosesCardState._fill

`SYMBOL-013c41f54cadffcc` · zdrojové řádky 1757–1768 · method

```dart
Future<void> _fill(PenUnknownDose d)
```

**Účel:** Otevře ruční zápis s původním časem a ID neúplného záznamu.

**Vstupy a jednotky:** PenUnknownDosed, sdílenýstore acontext.

**Výsledek:** Future\<void>; po jakémkoli návratu reloadkarty.

**Postup a větvení:** Navigator.push\<void> InsulinEntryPage(initialTime:d.timestamp,unknownDoseId:d.id,unknownDoseStore:_store); await a reload.

**Účinky:** Zápis dávky a markResolved případně provede až InsulinEntryPage, ne tento helper.

**Chyby a meze:** Nepředává množství, fyzické pero, name ani insulinType; default typu ve formuláři je třeba zkontrolovat. Návrat sám neprokazuje uložení.

**Volající a návaznosti:** Tlačítko Doplnit.

**Čas a souběh:** Původní timestamp předvyplněn, ne čas otevření; reload ažpo návratu.

<a id="symbol-af7f0f2dd0231ad7"></a>
## _PenUnknownDosesCardState._fill.@builder:1

`SYMBOL-af7f0f2dd0231ad7` · zdrojové řádky 1760–1764 · callback

```dart
(_)
```

Stabilní role: `insulin-pens.unknown.fill-route-build`.

**Účel:** Vytvoří ruční formulář pro konkrétní neúplný záznam.

**Vstupy a jednotky:** d.timestamp,d.id,_store; routescopedcontextignorován.

**Výsledek:** InsulinEntryPage.

**Postup a větvení:** Předá initialTime,unknownDoseId aunknownDoseStore, žádné množství ani typ.

**Účinky:** Vytvoří cíl navigace; sám nic nevloží.

**Chyby a meze:** Formulář může začít rapid/1U; údaje musí uživatel ověřit podle skutečnosti.

**Volající a návaznosti:** _PenUnknownDosesCardState._fill podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Timestamp původníhozáznamu, ne okamžik otevření.

<a id="symbol-8d4fe71ff582e7fc"></a>
## _PenUnknownDosesCardState._dismiss

`SYMBOL-8d4fe71ff582e7fc` · zdrojové řádky 1770–1773 · method

```dart
Future<void> _dismiss(PenUnknownDose d)
```

**Účel:** Označí vybraný neúplný záznam jako nebyla dávka a obnoví kartu.

**Vstupy a jednotky:** PenUnknownDosed astore.

**Výsledek:** Future\<void>.

**Postup a větvení:** AwaitmarkDismissed(d.id), pakreload.

**Účinky:** Změna statusu bezpečného úložiště, nevytváří číselnou dávku.

**Chyby a meze:** Bez potvrzovacího dialogu nebo undo v této kartě; výchozí store může chybu zápisu skrýt, takžezmizení není zaručeno.

**Volající a návaznosti:** Nebyla to dávka.

**Čas a souběh:** Sekvenční dvaawait, bez přepínače busy.

<a id="symbol-9c95b067f6c8d308"></a>
## _PenUnknownDosesCardState.build

`SYMBOL-9c95b067f6c8d308` · zdrojové řádky 1775–1821 · method

```dart
Widget build(BuildContext context)
```

**Účel:** Zobrazí všechny otevřené neúplné záznamy a jejich akce.

**Vstupy a jednotky:** _open,pens,l10n,Theme.

**Výsledek:** SizedBox.shrink pokudempty, jinak počítaná karta s řádky.

**Postup a větvení:** Nadpispočet, vlastní varovnýtext, jméno/fallbackserial a původníčas; Doplnit/Dismiss.

**Účinky:** Callbacky mohou otevřít formulář či měnit store.

**Chyby a meze:** Žádný agefilter14d nebo 6h přímozde; ty patří importu/varovné službě. Žádná automatická dose=0,loaderror UI,společné potvrzení nebo blokace opakovaných kliků.

**Volající a návaznosti:** Flutter build unknowncard.

**Čas a souběh:** Zobrazuje poslední_reload snímek; bez průběžného streamu nebo časovače.

<a id="symbol-629ff76185306409"></a>
## _PenUnknownDosesCardState.build.@onPressed:1

`SYMBOL-629ff76185306409` · zdrojové řádky 1807–1807 · callback

```dart
()
```

Stabilní role: `insulin-pens.unknown.fill-open`.

**Účel:** Otevře doplnění konkrétního záznamu.

**Vstupy a jednotky:** PenUnknownDosed.

**Výsledek:** Future\<void> _fill.

**Postup a větvení:** Deleguje _fill(d).

**Účinky:** Navigace, případnýinsert ažvručnímformuláři.

**Chyby a meze:** Kliknutí není důkaz uložení.

**Volající a návaznosti:** _PenUnknownDosesCardState.build podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Bez vlastníbusybrány; vícekliků může otevřít víceformulářů.

<a id="symbol-d9c46157bf2ea7cb"></a>
## _PenUnknownDosesCardState.build.@onPressed:2

`SYMBOL-d9c46157bf2ea7cb` · zdrojové řádky 1812–1812 · callback

```dart
()
```

Stabilní role: `insulin-pens.unknown.dismiss`.

**Účel:** Označí záznam jako Nebyla to dávka.

**Vstupy a jednotky:** PenUnknownDosed.

**Výsledek:** Future\<void> _dismiss.

**Postup a větvení:** Deleguje _dismiss(d).

**Účinky:** Statusstore přes helper.

**Chyby a meze:** Bez potvrzení čiundo této karty; výchozí store chybu může skrýt.

**Volající a návaznosti:** _PenUnknownDosesCardState.build podle konkrétního widgetového či kolekčního callbacku.

**Čas a souběh:** Bez vlastníbusybrány, žádné vytvoření 0U.

## Doplňkové field a constant smlouvy

40 deklarací z téhož jediného AST jsou pod vlastnictvím výše popsaných tříd a funkcí. Nezakládají nové raw ID. Přesné offsety a deklarace jsou v supplementary-deklarace.json.

| Vlastník | Pole | Smlouva a mez |
|---|---|---|
| modul | `_kSubtypeOptions` | Const alias stejného sdíleného katalogu podtypů; nevytváří jiný seznam ani vlastní DIA/peak parametry. |
| modul | `_kSubtypeShortLabel` | Const alias mapy krátkých popisků sdíleného katalogu; neznámýklíč vrací při lookupnull a rodič používá?. |
| modul | `kPenSubtypeReviewShownKey` | Const String pen_subtype_review_shown_v1; prefs bool marker, ne per-account nebo per-pen revize. |
| _InsulinPensViewState | `_penSubtypes` | Map<String,String> výchozí{}; klíčem je jméno, ne Pen ID. Celá mapa se může nahradit GET odpovědí. |
| _InsulinPensViewState | `_rapidDoseInsulinNames` | List\<String> výchozí[]; nabídka jmen z nejvýše 500rapidřádků, nikoli automatické nastavení obsahu pera. |
| _InsulinPensViewState | `_penSubtypeClient` | Latefinal PenSubtypeApiClient inicializovaný vinitState z GetIt\<ApiClient>.dio; chybějící registrace není zde zachycena. |
| _InsulinPensViewState | `_subtypesLoading` | Future\<void>? výchozínull, zachytí první _loadSubtypes; review jej vyčká, pozdější helperpřenačtení sem novýFuture nepřiřazuje. |
| _InsulinPensViewState | `_subtypeReviewChecked` | Bool výchozífalse; guard jednoho postframe plánu za mount; nastavuje se i když předaný seznam obsahuje jenlongpera. |
| PenCartridgeEditState | `trackingEnabled` | Bool zconfigu; pracovní zapnutí náplňového hlídání. Vypnutí neničí ostatní hodnoty. |
| PenCartridgeEditState | `fullU` | Nullable double U zconfigu; přepínač při null doplní 300, build má také displayfallback300; není automatická finite/uppervalidace. |
| PenCartridgeEditState | `remainingU` | Nullable double U zconfigu; zapnutí při null doplnífull, oprava 0..infinity bez fullcap; zobrazení U se zaokrouhluje. |
| PenCartridgeEditState | `thresholdU` | Nullable double U, konstruktor nullconfig→50; doporučit může přesáhnoutfull, sliderclamp je jenzobrazení. |
| PenCartridgeEditState | `changedAt` | DateTime? zconfigu, výměna nastavínow vdraftu; korekce zůstatku jej nemění. |
| PenCartridgeEditState | `needleTrackingEnabled` | Bool zconfigu; draft hlídání jehly. Při zapnutí bez datum přibude now, countse automaticky nevynuluje. |
| PenCartridgeEditState | `needleCount` | Int počet záznamů zconfigu; výměnadraftu nastaví 0; není to měření skutečných vpichů. |
| PenCartridgeEditState | `needleMax` | Int zconfigu nebo default 4, interaktivní omezení 1..30; původní outofrange se předem neclampuje; není odborné reuse schválení. |
| PenCartridgeEditState | `needleChangedAt` | DateTime? zconfigu, zapnutí bez historie či výměna nastavínow; persistence ažhlavníOK. |
| PenCartridgeEditState | `replacedInDraft` | Bool defaultfalse; vnitřní výměna nastavítrue. Jediná zásobní operace po save, i když vdraftu proběhlo více výměn. |
| PenCartridgeEditState | `remainingCorrectedInDraft` | Bool defaultfalse; nastaví se při skutečné změně currentremaining; návrat na původní číslo užtrueflag neruší. |
| PenCartridgeSection | `penId` | Required String identity konfigurace; vsekci náplně nefiltruje průměr, vsekci jehly určuje reminderreset. |
| PenCartridgeSection | `insulinType` | Required String pro statistiky typu, nikoli filtr konkrétního pera; změna spouští novýload bez epochy. |
| PenCartridgeSection | `state` | Required sdílený PenCartridgeEditState; mutace se přenášejí mezi oběma sekcemi a rodičem, není kopie pro transakci. |
| PenCartridgeSection | `onChanged` | Required VoidCallback; pouze notifikace rodiči po mutaci draftu, ne smlouva uložení nebo serverACK. |
| _PenCartridgeSectionState | `_avgDose` | Double U/dávka, default 0; kladné se použije pro floor projekci;0 neznámá/nedostatek, ne doklad nulového užití. |
| _PenCartridgeSectionState | `_avgDaily` | Double U/den, default 0; typový odhad. Vbadge load jeninit, vsekci 3 samostatné dotazy, žádná záruka aktuálnosti. |
| _PenCartridgeSectionState | `_recommend` | Double U, default 0;>0 povolí Doporučit, samostatný službový round(avgDaily*3); nepřevádí se automaticky na dávku. |
| _UnitInputDialog | `title` | Required String nadpis číselného dialogu, ne data pera. |
| _UnitInputDialog | `label` | Required String popisek množství;suffixU přidávábuild. |
| _UnitInputDialog | `initialValue` | Required double U; controller předvyplní toStringAsFixed(0), tím může dojít k zaokrouhlení. |
| _UnitInputDialogState | `_ctrl` | Latefinal TextEditingController vytvořenýinitState číselného dialogu,dispose vjeho vlastnímdispose. |
| _CartridgeBadge | `config` | Required immutablePenConfig widgetovýsnímek; badge používá currentconfig, svůj odhad nemusí znovunačíst. |
| _CartridgeBadgeState | `_avgDaily` | Double U/den, default 0; typový odhad. Vbadge load jeninit, vsekci 3 samostatné dotazy, žádná záruka aktuálnosti. |
| _NeedleSection | `penId` | Required String identity konfigurace; vsekci náplně nefiltruje průměr, vsekci jehly určuje reminderreset. |
| _NeedleSection | `state` | Required sdílený PenCartridgeEditState; mutace se přenášejí mezi oběma sekcemi a rodičem, není kopie pro transakci. |
| _NeedleSection | `onChanged` | Required VoidCallback; pouze notifikace rodiči po mutaci draftu, ne smlouva uložení nebo serverACK. |
| _NeedleBadge | `config` | Required PenConfig konfigurace pro bezstavový jehlový badge; při build čte současný needleInjectionCount a needleMaxInjections/default 4. Nemá vlastní statistický odhad ani asynchronní načítání. |
| PenUnknownDosesCard | `pens` | Required List\<PenConfig>; jenserial→jméno prounknownkartu, ne filtr otevřených záznamů. |
| PenUnknownDosesCard | `store` | PenUnknownDoseStore? volitelná injekce;null znamená nový defaultstore. Nejde o nový vlastní modul této reference. |
| _PenUnknownDosesCardState | `_store` | Latefinal PenUnknownDoseStore vybraný z initialwidget.store nebo default; po mountu se při změněwidgetstore nepřepne. |
| _PenUnknownDosesCardState | `_open` | List\<PenUnknownDose> výchozíconst[]; snapshot všechope records, initneboakcereload; vlastníloading/error/streamnení. |
