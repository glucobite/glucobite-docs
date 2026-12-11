# Jídlo s AI: úplný navigační modul

[Reference](../README.md) · [Technický průchod](../../technika/jidlo-s-ai.md) · [Uživatelský postup](../../uzivatel/jidlo-s-ai.md)

25 karet celého modulu.58 izolovaných kontrol společného toku s vybranými metodami asistenta. Původní kód, explicitní RAM widget/navigace/SQL řádky; skutečný Flutter render ani DB neběžely.

## Modul `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart`

<a id="symbol-d5d988ab3a16dfb5"></a>
### `_katalogVychozi`

**ID:** `SYMBOL-d5d988ab3a16dfb5` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:41`

```dart
Future<List<MealEntity>> _katalogVychozi()
```

Načte první emisi aktivních jídel lokálního repository.

**Vstupy, výsledek, účinky a meze:** GetIt MealRepository.watchMeals().first →Future<List\<MealEntity>>. Funkce nemá vlastní catch ani timeout; chybu převádí na[] až stavový _katalog. Nepřenáší katalog poskytovateli AI.

**Souvislosti:** [Navigace, seznam názvů a odpovědi](../../technika/jidlo-s-ai.md); [kontrola a zápis](../../technika/rychle-jidlo-obrazovky.md).

<a id="symbol-11fb5d7ce8f8248a"></a>
### `_poctyZaznamuVychozi`

**ID:** `SYMBOL-11fb5d7ce8f8248a` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:45`

```dart
Future<Map<int, int>> _poctyZaznamuVychozi()
```

Připraví místní četnost konzumací podle kladného katalogového ID.

**Vstupy, výsledek, účinky a meze:** SQL SELECT meal_id,COUNT(*) n WHERE is_deleted=0 AND meal_id>0 GROUP BY meal_id; výsledky mapuje na Map<int,int>. V této funkci není user_id filtr ani časové omezení. Výjimka vracíconst{}. Účel řazení jmen, nikoli přenos četností do AI. V testu SQL text a RAM řádky, skutečný SQL engine neběžel.

**Souvislosti:** [Navigace, seznam názvů a odpovědi](../../technika/jidlo-s-ai.md); [kontrola a zápis](../../technika/rychle-jidlo-obrazovky.md).

<a id="symbol-c089693459abec97"></a>
### `_otevritVychozi`

**ID:** `SYMBOL-c089693459abec97` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:71`

```dart
Future<Object?> _otevritVychozi(BuildContext context, WidgetBuilder b)
```

Předá další stránku společnému otevření přes celou obrazovku.

**Vstupy, výsledek, účinky a meze:** BuildContext a WidgetBuilder →otevritPresCelouObrazovku<Object?>. Vrací výsledek route, nepočítá ani nezapisuje jídlo.

**Souvislosti:** [Navigace, seznam názvů a odpovědi](../../technika/jidlo-s-ai.md); [kontrola a zápis](../../technika/rychle-jidlo-obrazovky.md).

<a id="symbol-e305a949404a9535"></a>
### `JidloSAiPage`

**ID:** `SYMBOL-e305a949404a9535` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:74`

```dart
class JidloSAiPage
```

Složí asistenta, místní katalog a kontrolu jídla do jednoho postupu.

**Vstupy, výsledek, účinky a meze:** StatefulWidget s injektovatelnými službami, katalogem, četnostmi, navigací, hodinami a fotografií. Vlastní dávku nepočítá; skládá callbacky společné AsistentPage.

**Souvislosti:** [Navigace, seznam názvů a odpovědi](../../technika/jidlo-s-ai.md); [kontrola a zápis](../../technika/rychle-jidlo-obrazovky.md).

<a id="symbol-d0e5e6e8b27d9782"></a>
### `JidloSAiPage.new`

**ID:** `SYMBOL-d0e5e6e8b27d9782` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:75`

```dart
const JidloSAiPage({
    super.key,
    this.asistent,
    this.siwc,
    this.katalog,
    this.poctyZaznamu,
    this.otevrit,
    this.hodiny,
    this.vybratFotku,
    this.prevestFotku,
  })
```

Převezme optional závislosti toku Jídlo s AI.

**Vstupy, výsledek, účinky a meze:** Const, null hodnoty znamenají produkční defaulty. Konstruktor ještě nečte katalog, čas ani síť.

**Souvislosti:** [Navigace, seznam názvů a odpovědi](../../technika/jidlo-s-ai.md); [kontrola a zápis](../../technika/rychle-jidlo-obrazovky.md).

<a id="symbol-b16aee6156feb352"></a>
### `JidloSAiPage.createState`

**ID:** `SYMBOL-b16aee6156feb352` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:97`

```dart
State<JidloSAiPage> createState()
```

Vytvoří nový stav s vlastní cache odeslaných názvů.

**Vstupy, výsledek, účinky a meze:** Nová instance; čas je zachycen až initState.

**Souvislosti:** [Navigace, seznam názvů a odpovědi](../../technika/jidlo-s-ai.md); [kontrola a zápis](../../technika/rychle-jidlo-obrazovky.md).

<a id="symbol-22ee797e8cc8ce70"></a>
### `_JidloSAiPageState`

**ID:** `SYMBOL-22ee797e8cc8ce70` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:101`

```dart
class _JidloSAiPageState
```

Drží čas začátku a jediný poslední seznam odeslaných jmen.

**Vstupy, výsledek, účinky a meze:** Late final _cas a měnitelný List\<String> _odeslaneNazvy. Seznam není uložen samostatně pro každou odpověď; starší bubliny se posuzují proti poslednímu seznamu. Bez generačního čítače účtu/dotazu.

**Souvislosti:** [Navigace, seznam názvů a odpovědi](../../technika/jidlo-s-ai.md); [kontrola a zápis](../../technika/rychle-jidlo-obrazovky.md).

<a id="symbol-c6dbe0b5b87ddc0d"></a>
### `_JidloSAiPageState.initState`

**ID:** `SYMBOL-c6dbe0b5b87ddc0d` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:105`

```dart
void initState()
```

Zachytí okamžik otevření celého AI postupu.

**Vstupy, výsledek, účinky a meze:** Super.initState, potom vložené hodiny nebo DateTime.now. Pozdější odpověď ani další dotaz tento čas automaticky neposunou.

**Souvislosti:** [Navigace, seznam názvů a odpovědi](../../technika/jidlo-s-ai.md); [kontrola a zápis](../../technika/rychle-jidlo-obrazovky.md).

<a id="symbol-fa64206d49fccfc8"></a>
### `_JidloSAiPageState._katalog`

**ID:** `SYMBOL-fa64206d49fccfc8` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:114`

```dart
Future<List<MealEntity>> _katalog()
```

Načte katalog pro hledání, odeslání jmen nebo ověření odpovědi.

**Vstupy, výsledek, účinky a meze:** Vložený provider nebo _katalogVychozi. Libovolnou chybu převede na prázdný list; caller tak může pokračovat bez katalogu. Každé volání čte znovu.

**Souvislosti:** [Navigace, seznam názvů a odpovědi](../../technika/jidlo-s-ai.md); [kontrola a zápis](../../technika/rychle-jidlo-obrazovky.md).

<a id="symbol-88cf7e7206ea9806"></a>
### `_JidloSAiPageState._otevrit`

**ID:** `SYMBOL-88cf7e7206ea9806` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:122`

```dart
Future<Object?> _otevrit(WidgetBuilder b)
```

Otevře navazující stránku na contextu vnějšího toku.

**Vstupy, výsledek, účinky a meze:** Vložený nebo default navigátor, předá builder a vrátí Future<Object?>. Sám nehlídá mounted; volající mají rozdílné kontroly.

**Souvislosti:** [Navigace, seznam názvů a odpovědi](../../technika/jidlo-s-ai.md); [kontrola a zápis](../../technika/rychle-jidlo-obrazovky.md).

<a id="symbol-3a3164a3766fd7a8"></a>
### `_JidloSAiPageState._nazvyProAi`

**ID:** `SYMBOL-3a3164a3766fd7a8` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:125`

```dart
Future<List<String>> _nazvyProAi()
```

Připraví jména katalogu a uloží je jako poslední seznam pro shodu.

**Vstupy, výsledek, účinky a meze:** Await katalog, await vložené/default četnosti, nazvyProAi, potom přiřazení _odeslaneNazvy a return. Výchozí četnosti mají catch, libovolný vložený provider nikoli; při throw zůstává předchozí seznam. Vnější AsistentPage může přitom odeslat[].

**Souvislosti:** [Navigace, seznam názvů a odpovědi](../../technika/jidlo-s-ai.md); [kontrola a zápis](../../technika/rychle-jidlo-obrazovky.md).

<a id="symbol-006e1886c79da4b8"></a>
### `_JidloSAiPageState._quickAdd`

**ID:** `SYMBOL-006e1886c79da4b8` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:134`

```dart
Future<void> _quickAdd(MealEntity jidlo)
```

Otevře běžný výběr s již zvolenou katalogovou položkou.

**Vstupy, výsledek, účinky a meze:** Předá MealEntity a původní _cas přes _otevrit. Výsledek nepoužije k uzavření vnějšího AI toku.

**Souvislosti:** [Navigace, seznam názvů a odpovědi](../../technika/jidlo-s-ai.md); [kontrola a zápis](../../technika/rychle-jidlo-obrazovky.md).

<a id="symbol-63ea19ea23cc58b9"></a>
### `_JidloSAiPageState._quickAdd.@_otevrit:1`

**ID:** `SYMBOL-63ea19ea23cc58b9` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:135`

```dart
(_)
```

Vytvoří QuickAddPage s předvýběrem a časem začátku.

**Vstupy, výsledek, účinky a meze:** PredvybraneJidlo=jidlo, casJidla=_cas. Builder sám nezapisuje a nepředává výživový odhad AI.

**Souvislosti:** [Navigace, seznam názvů a odpovědi](../../technika/jidlo-s-ai.md); [kontrola a zápis](../../technika/rychle-jidlo-obrazovky.md).

<a id="symbol-92039ba099d4bf13"></a>
### `_JidloSAiPageState._zadatRucne`

**ID:** `SYMBOL-92039ba099d4bf13` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:138`

```dart
void _zadatRucne()
```

Otevře ruční formulář jako alternativu k AI.

**Vstupy, výsledek, účinky a meze:** Unawaited _otevrit s původním časem. Návratový výsledek neuzavírá vnější tok a chyba navigace nemá vlastní catch.

**Souvislosti:** [Navigace, seznam názvů a odpovědi](../../technika/jidlo-s-ai.md); [kontrola a zápis](../../technika/rychle-jidlo-obrazovky.md).

<a id="symbol-e2e39cea0be4380b"></a>
### `_JidloSAiPageState._zadatRucne.@_otevrit:1`

**ID:** `SYMBOL-e2e39cea0be4380b` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:139`

```dart
(_)
```

Vytvoří JidloBezKataloguPage se zachyceným časem.

**Vstupy, výsledek, účinky a meze:** Cas=_cas; jiné závislosti jsou defaultní. Nepřenáší poslední AI odhad do ručních sacharidů.

**Souvislosti:** [Navigace, seznam názvů a odpovědi](../../technika/jidlo-s-ai.md); [kontrola a zápis](../../technika/rychle-jidlo-obrazovky.md).

<a id="symbol-224bbd300aa6b6af"></a>
### `_JidloSAiPageState._predDotazem`

**ID:** `SYMBOL-224bbd300aa6b6af` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:141`

```dart
Future<bool> _predDotazem(BuildContext ctx, String text)
```

Nabídne podobná katalogová jídla před textovým AI dotazem.

**Vstupy, výsledek, účinky a meze:** PodobnaJidla nad čerstvým katalogem; prázdné nebo !ctx.mounted→true. Modal vybere MealEntity/true/null. MealEntity otevře QuickAdd a vrátífalse, true povolíAI, null/ostatní false zachová draft. Chyby navigace propouští. Samotná metoda nezamyká opakované vyvolání.

**Souvislosti:** [Navigace, seznam názvů a odpovědi](../../technika/jidlo-s-ai.md); [kontrola a zápis](../../technika/rychle-jidlo-obrazovky.md).

<a id="ui-0f8d85f1999fe280"></a>

**Místo otevření (spodní panel)** `UI-0f8d85f1999fe280` · `showModalBottomSheet` · `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:146`: před textovým dotazem na AI, když katalog obsahuje podobná jídla, otevře spodní panel „Máte v katalogu podobné jídlo“ s volbou „Použít …“ u každého podobného jídla a volbou „Ne, zeptat se AI“. Volba jídla otevře rychlé přidání a dotaz na AI se nepošle; „Ne, zeptat se AI“ dotaz pustí; zavření panelu dotaz nepošle a text ponechá.

<a id="symbol-b983c9ad0d70a293"></a>
### `_JidloSAiPageState._predDotazem.@builder:1`

**ID:** `SYMBOL-b983c9ad0d70a293` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:149`

```dart
(sheet)
```

Sestaví nabídku podobných jídel a pokračování k AI.

**Vstupy, výsledek, účinky a meze:** SafeArea/Column s názvem, vysvětlením, řádky názvu a výchozí porce, poslední volbou AI. Zachycený seznam podobna se během otevřeného modalu neobnovuje. RAM konstrukce ověřena, skutečný render ne.

**Souvislosti:** [Navigace, seznam názvů a odpovědi](../../technika/jidlo-s-ai.md); [kontrola a zápis](../../technika/rychle-jidlo-obrazovky.md).

<a id="symbol-67aa66f84c6e9594"></a>
### `_JidloSAiPageState._predDotazem.@builder:1.@onTap:1`

**ID:** `SYMBOL-67aa66f84c6e9594` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:175`

```dart
()
```

Vrátí konkrétní MealEntity z modalu podobnosti.

**Vstupy, výsledek, účinky a meze:** Navigator.of(sheet).pop(podobna[i].jidlo). Teprve rodič otevře QuickAdd; callback sám nevytváří event.

**Souvislosti:** [Navigace, seznam názvů a odpovědi](../../technika/jidlo-s-ai.md); [kontrola a zápis](../../technika/rychle-jidlo-obrazovky.md).

<a id="symbol-043b3ae4f5d71524"></a>
### `_JidloSAiPageState._predDotazem.@builder:1.@onTap:2`

**ID:** `SYMBOL-043b3ae4f5d71524` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:181`

```dart
()
```

Potvrdí pokračování textového dotazu k AI.

**Vstupy, výsledek, účinky a meze:** Pop(true) přes context modalu, odlišné od null při jeho zavření.

**Souvislosti:** [Navigace, seznam názvů a odpovědi](../../technika/jidlo-s-ai.md); [kontrola a zápis](../../technika/rychle-jidlo-obrazovky.md).

<a id="symbol-082d60f8c3ce8b8f"></a>
### `_JidloSAiPageState._poOdpovedi`

**ID:** `SYMBOL-082d60f8c3ce8b8f` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:195`

```dart
Future<void> _poOdpovedi(
    BuildContext ctx,
    AsistentOdpoved odpoved,
    ZamerFotky? zamer,
  )
```

Ověří katalogovou shodu a vybere QuickAdd nebo kontrolu návrhu.

**Vstupy, výsledek, účinky a meze:** OveritShodu proti posledním odeslaným názvům a znovu načtenému katalogu. Při shodě/mounted dialog: true→QuickAdd+return, null→return, false pokračuje. Navrhnull nebo vnější !mounted→return; jinak otevře kontrolu s časem/záměrem/ručním callbackem. Výsledektrue a mounted vyžádá maybePop vnějšího toku. Chyby se propouštějí.

**Souvislosti:** [Navigace, seznam názvů a odpovědi](../../technika/jidlo-s-ai.md); [kontrola a zápis](../../technika/rychle-jidlo-obrazovky.md).

<a id="ui-40add84d83639678"></a>

**Místo otevření (dialog)** `UI-40add84d83639678` · `showDialog` · `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:209`: když odpověď AI ukáže na ověřené jídlo z katalogu, otevře dialog „AI to poznala jako jídlo z vašeho katalogu“ s volbou „Použít z katalogu“ a, pokud AI poslala i návrh, „Zkontrolovat odhad AI“. Použití otevře rychlé přidání katalogového jídla; kontrola pokračuje na obrazovku kontroly odhadu; zavření dialogu zůstane v konverzaci.

<a id="symbol-2329ceda1e00cb83"></a>
### `_JidloSAiPageState._poOdpovedi.@builder:1`

**ID:** `SYMBOL-2329ceda1e00cb83` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:211`

```dart
(d)
```

Sestaví potvrzení shody názvu vrácené AI.

**Vstupy, výsledek, účinky a meze:** AlertDialog vždy obsahuje Použít z katalogu; Zkontrolovat odhad AI pouze při nenull návrhu. Samotný dialog neporovnává nutriční hodnoty.

**Souvislosti:** [Navigace, seznam názvů a odpovědi](../../technika/jidlo-s-ai.md); [kontrola a zápis](../../technika/rychle-jidlo-obrazovky.md).

<a id="symbol-9ec9e14edd99c834"></a>
### `_JidloSAiPageState._poOdpovedi.@builder:1.@onPressed:1`

**ID:** `SYMBOL-9ec9e14edd99c834` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:219`

```dart
()
```

Vrátí false pro kontrolu AI odhadu místo katalogového jídla.

**Vstupy, výsledek, účinky a meze:** Pop(false); tlačítko existuje jen při návrhu. Nejde o zrušení celého rozhovoru.

**Souvislosti:** [Navigace, seznam názvů a odpovědi](../../technika/jidlo-s-ai.md); [kontrola a zápis](../../technika/rychle-jidlo-obrazovky.md).

<a id="symbol-ae73bdea552107e1"></a>
### `_JidloSAiPageState._poOdpovedi.@builder:1.@onPressed:2`

**ID:** `SYMBOL-ae73bdea552107e1` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:224`

```dart
()
```

Vrátí true pro použití ověřené katalogové položky.

**Vstupy, výsledek, účinky a meze:** Pop(true); rodič pak otevře běžné rychlé přidání. Bez přímého zápisu.

**Souvislosti:** [Navigace, seznam názvů a odpovědi](../../technika/jidlo-s-ai.md); [kontrola a zápis](../../technika/rychle-jidlo-obrazovky.md).

<a id="symbol-2abf3fe5f2c8c62e"></a>
### `_JidloSAiPageState._poOdpovedi.@_otevrit:1`

**ID:** `SYMBOL-2abf3fe5f2c8c62e` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:239`

```dart
(_)
```

Vytvoří kontrolu odhadu s původním časem a ruční alternativou.

**Vstupy, výsledek, účinky a meze:** Předá navrh beze změny, _cas, zamer a _zadatRucne. Kontrolní stránka má vlastní validaci a uložení.

**Souvislosti:** [Navigace, seznam názvů a odpovědi](../../technika/jidlo-s-ai.md); [kontrola a zápis](../../technika/rychle-jidlo-obrazovky.md).

<a id="symbol-0a48fc55f13b5633"></a>
### `_JidloSAiPageState.build`

**ID:** `SYMBOL-0a48fc55f13b5633` · **Umístění:** `mobile/lib/presentation/pages/rychle_jidlo/jidlo_s_ai_page.dart:252`

```dart
Widget build(BuildContext context)
```

Zapojí sdílenou konverzační stránku do režimu záznamu jídla.

**Vstupy, výsledek, účinky a meze:** Asistent/SIWC/fotografické závislosti, vlastní lokalizovaný nadpis/úvod a4callbacky názvy/před dotazem/po odpovědi/ručně. Neobsahuje druhou implementaci chatu. V RAM byl vykonán builder, bez skutečného Flutteru.

**Souvislosti:** [Navigace, seznam názvů a odpovědi](../../technika/jidlo-s-ai.md); [kontrola a zápis](../../technika/rychle-jidlo-obrazovky.md).

