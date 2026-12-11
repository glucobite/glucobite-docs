# Varování u neúplné dávky pera: úplná reference

[Souvislosti a postupy](../../technika/prehled-dotazy-a-varovani.md) · [Přehled](../../uzivatel/prehled.md)

Celý zdroj `mobile/lib/presentation/widgets/pen_unknown_iob_warning.dart`, SHA-256 `5d6821164bf968613b43a62ded2f2b8e14f3e0e20b8b4f3ac86a462914667dbd` (repozitář, HEAD `c23642ff8`; od vydaného APK 1.44.0+58 se soubor změnil jen barvami, viz odstavec Vzhled). 11 vlastních definic; pasivní AST a individuální čtení. Nejde o provedený telefonní test. Zdrojový rozsah může zahrnovat připojený komentář; prototyp níže je čistá deklarace.

**Vzhled podle stavu aplikace:** Ve vydaném APK 1.44.0+58 (nainstalováno 6. 11. 2026) už existuje volba Tmavý / Světlý / Podle systému, a varování u neúplné dávky pera v něm už mění barvu textu podle režimu: v tmavém jantarová #FBBF24 zadaná v kódu, ve světlém tmavá jantarová `gb.warn` z tématu. Podklad #33FBBF24 je zadaný v kódu, stejný v obou režimech. V repozitáři, v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 a v novějších, včetně APK 1.46.2+62 nainstalovaného 17. 11. 2026, dostaly tytéž hodnoty jen pojmenované tokeny (commit `481c51fa1`), takže se vzhled nemění v žádném režimu. Jantarový text v tmavém režimu a podklad mají tokeny `SemanticColors.iobVarovaniJantar` a `iobVarovaniJantarPodklad` se stejnou hodnotou; ve světlém režimu bere text `gb.warn` jako už v 1.44.0+58. Výpočet dávky, vstupy, zaokrouhlení, jednotky, výchozí hodnoty ani texty hodnot se tím nemění; jde jen o vzhled. Repozitář hlídá test [`mobile/test/core/theme/p5c_nula_barev_natvrdo_2026_11_10_test.dart`](../testy/mobil-barvy-z-tematu-rucni-glykemie-metadata-darovani-skener-texty-a-id-aplikace.md#symbol-cea14343a4a14d47) (v `lib/` mimo téma žádné barvy natvrdo kromě zdůvodněných výjimek); tato dokumentace ho nespouštěla a vzhled na telefonu neověřovala.

<a id="symbol-20563d0efbcef390"></a>
## `PenUnknownIobWarning`

**ID:** `SYMBOL-20563d0efbcef390`. **Zdroj:** řádky 12–29.

```dart
class PenUnknownIobWarning extends StatefulWidget
```

**Účel:** Upozorní na otevřený nedávný záznam pera bez známého množství.

**Vstupy a typy:** key, volitelné PenUnknownDoseStore store a DateTime Function() now.

**Výsledek:** StatefulWidget s varováním a tlačítkem Doplnit, jinak shrink.

**Postup a větve:** Stav čte openWithin6h, ukáže obecný text a předá nejnovější otevřený záznam do ručního formuláře.

**Vedlejší účinky:** Sama deklarace bez I/O; stav čte secure storage a otevírá navigaci.

**Chyby a meze:** Skrytí není důkaz úplné historie nebo nulového IOB. Default store čtecí chybu převádí na prázdný seznam.

**Volající a návaznosti:** Přehled v běžné i varovné větvi IOB, Korekce a dvě větve MealInsightCard.

**Čas a souběh:** Od 25.10 používá lifecycle obnovu; UI samotné nemění matematiku IOB ani návrh množství.

<a id="symbol-fea5cc2dcea0cc49"></a>
## `PenUnknownIobWarning.new`

**ID:** `SYMBOL-fea5cc2dcea0cc49`. **Zdroj:** řádky 21–21.

```dart
const PenUnknownIobWarning({super.key, this.store, this.now})
```

**Účel:** Uloží volitelné úložiště a hodiny varování.

**Vstupy a typy:** super.key, PenUnknownDoseStore? store a DateTime Function()? now.

**Výsledek:** Konstantně konstruovatelný PenUnknownIobWarning.

**Postup a větve:** Předá key a přiřadí obě nullable pole.

**Vedlejší účinky:** Žádné čtení secure storage.

**Chyby a meze:** Dostupnost úložiště nebo platnost času nekontroluje.

**Volající a návaznosti:** DashboardPage, KorekcePage, MealInsightCard a testovací volající.

**Čas a souběh:** State vybere store jednou jako late final; nové widget.store se do něj automaticky nepromítne.

<a id="symbol-76d9a9a17c404304"></a>
## `PenUnknownIobWarning.createState`

**ID:** `SYMBOL-76d9a9a17c404304`. **Zdroj:** řádky 27–28.

```dart
State<PenUnknownIobWarning> createState()
```

**Účel:** Vytvoří stav varování bez předběžného načtení.

**Vstupy a typy:** Implicitní PenUnknownIobWarning.

**Výsledek:** _PenUnknownIobWarningState.

**Postup a větve:** Vrátí nový State s prázdným _open a odloženou inicializací _store.

**Vedlejší účinky:** Pouze alokace.

**Chyby a meze:** Nemá vlastní catch.

**Volající a návaznosti:** Flutter při připojení widgetu.

**Čas a souběh:** První secure čtení začíná až initState; úvodní prázdný stav je skrytý.

<a id="symbol-12a491125912cf25"></a>
## `_PenUnknownIobWarningState`

**ID:** `SYMBOL-12a491125912cf25`. **Zdroj:** řádky 31–105.

```dart
class _PenUnknownIobWarningState extends State<PenUnknownIobWarning>
    with ObnovaPrehleduMixin<PenUnknownIobWarning>
```

**Účel:** Drží snapshot nedávných otevřených záznamů a cestu do doplnění.

**Vstupy a typy:** Widget, vybraný _store, kontext a seznam _open.

**Výsledek:** Widget a navigace ručního zápisu.

**Postup a větve:** Init/resume načte openWithin; build zobrazí text, _fill vybere first a po návratu z formuláře znovu načte.

**Vedlejší účinky:** Secure čtení a Navigator.push; případné uložení dávky patří cílové stránce.

**Chyby a meze:** Nemá vlastní error/loading/busy stav; injektovaný store může vyhodit výjimku.

**Volající a návaznosti:** PenUnknownIobWarning.createState a vlastní UI/lifecycle callbacky.

**Čas a souběh:** Bez vlastního časovače, serializace čtení a didUpdateWidget. _store zůstává výběrem při první inicializaci.

<a id="symbol-ea00aca407b5ff09"></a>
## `_PenUnknownIobWarningState.naObnovuPrehledu`

**ID:** `SYMBOL-ea00aca407b5ff09`. **Zdroj:** řádky 33–36.

```dart
void naObnovuPrehledu()
```

**Účel:** Po sdíleném návratu z pozadí spustí nové čtení otevřených záznamů.

**Vstupy a typy:** Signál mixinu a připravený State.

**Výsledek:** void přes unawaited(_reload()).

**Postup a větve:** Zahájí _reload a jeho Future nevrací sdílenému koordinátoru.

**Vedlejší účinky:** Může zahájit secure storage čtení a pozdější setState.

**Chyby a meze:** Unawaited samo chybu nezachytí; _reload vlastní catch nemá. Default store však běžné chyby čtení převádí na [].

**Volající a návaznosti:** ObnovaPrehleduMixin._poSignaluObnovy.

**Čas a souběh:** Podléhá společnému 60s omezení, nečeká na úspěch jiných karet ani na jejich výsledek.

<a id="symbol-6b1d810666721d32"></a>
## `_PenUnknownIobWarningState.initState`

**ID:** `SYMBOL-6b1d810666721d32`. **Zdroj:** řádky 42–46.

```dart
void initState()
```

**Účel:** Při připojení varování začne první čtení.

**Vstupy a typy:** Flutter init a widget.store/now.

**Výsledek:** void.

**Postup a větve:** super.initState přes mixin a unawaited(_reload()).

**Vedlejší účinky:** Registrace sdíleného posluchače a secure čtení.

**Chyby a meze:** Žádný vlastní catch nad Future.

**Volající a návaznosti:** Flutter po createState.

**Čas a souběh:** První build může být shrink, než dojde odpověď; úvodní prázdno nemá loading indikátor.

<a id="symbol-1c80b31b6953b4d9"></a>
## `_PenUnknownIobWarningState._reload`

**ID:** `SYMBOL-1c80b31b6953b4d9`. **Zdroj:** řádky 48–54.

```dart
Future<void> _reload()
```

**Účel:** Obnoví seznam otevřených dávek ve varovném okně.

**Vstupy a typy:** _store.openWithin(kIobWarningWindow, now:widget.now?.call()).

**Výsledek:** Future\<void>; při mounted přiřadí celý načtený seznam _open.

**Postup a větve:** Await openWithin s6h oknem a injektovanými hodinami; pokud mounted, setState s výsledkem. Default store řadí čas sestupně a filtruje včetně hranic nyní−6h až nyní+5min.

**Vedlejší účinky:** Čtení secure storage přes store a změna UI.

**Chyby a meze:** Vlastní catch není. Default all při chybě vrátí [] a úspěšný návrat tak může dosavadní varování skrýt.

**Volající a návaznosti:** initState, naObnovuPrehledu a _fill po návratu formuláře.

**Čas a souběh:** Bez generačního tokenu či zámku; starší čtení může doběhnout později. Samotný běh hodin nevyvolá expirační reload.

<a id="symbol-e04635fa33195f4d"></a>
## `_PenUnknownIobWarningState._reload.@setState:1`

**ID:** `SYMBOL-e04635fa33195f4d`. **Zdroj:** řádky 53–53.

```dart
()
```

**Účel:** Promítne nově načtený seznam do varování.

**Vstupy a typy:** Zachycený List\<PenUnknownDose> list.

**Výsledek:** void.

**Postup a větve:** Přiřadí _open=list beze změny pořadí.

**Vedlejší účinky:** setState a následný build.

**Chyby a meze:** Nerozlišuje úspěšné prázdno od prázdna, kterým default store zastoupil chybu.

**Volající a návaznosti:** setState uvnitř _reload po kontrole mounted.

**Čas a souběh:** Pořadí a výběr první položky přebírá od store, nezjišťuje jiné změny během navigace.

<a id="symbol-279d0cf65e3ae988"></a>
## `_PenUnknownIobWarningState._fill`

**ID:** `SYMBOL-279d0cf65e3ae988`. **Zdroj:** řádky 56–69.

```dart
Future<void> _fill()
```

**Účel:** Otevře doplnění nejnovější položky z načteného varovného seznamu.

**Vstupy a typy:** Snapshot _open, Navigator kontext a _store.

**Výsledek:** Future\<void>; čeká na uzavření formuláře a následný reload.

**Postup a větve:** Prázdný seznam → return. Vezme first, push MaterialPageRoute\<void> s initialTime/id/store; po libovolném návratu await _reload.

**Vedlejší účinky:** Navigace do InsulinEntryPage a následné čtení secure storage. Sama dávku nevkládá.

**Chyby a meze:** Nemá busy/navigation guard ani catch. Otevření či zrušení formuláře nepotvrzuje doplnění; návratový výsledek nevyhodnocuje.

**Volající a návaznosti:** Tlačítko Doplnit v build.

**Čas a souběh:** Po návratu nehlídá mounted před zahájením reload; samotný reload hlídá mounted až před setState. Při více otevřených záznamech řeší nejnovější první.

<a id="symbol-096c8ed1f165ac13"></a>
## `_PenUnknownIobWarningState._fill.@builder:1`

**ID:** `SYMBOL-096c8ed1f165ac13`. **Zdroj:** řádky 61–65.

```dart
(_)
```

**Účel:** Sestaví ruční formulář pro konkrétní neúplný záznam.

**Vstupy a typy:** Ignorovaný BuildContext _; zachycený PenUnknownDose d a _store.

**Výsledek:** InsulinEntryPage.

**Postup a větve:** Předá initialTime=d.timestamp, unknownDoseId=d.id a unknownDoseStore=_store; množství ani typ nepředává.

**Vedlejší účinky:** Tvorba cílového widgetu bez přímého zápisu dávky.

**Chyby a meze:** Předvolby formuláře nejsou známá velikost z pera; uživatel musí zkontrolovat skutečný údaj.

**Volající a návaznosti:** MaterialPageRoute.builder uvnitř _fill.

**Čas a souběh:** ID a čas jsou snapshot při stisku, ne čerstvý výběr při pozdějším vykreslení formuláře.

<a id="symbol-8dc1eb9b62e94da8"></a>
## `_PenUnknownIobWarningState.build`

**ID:** `SYMBOL-8dc1eb9b62e94da8`. **Zdroj:** řádky 71–104.

```dart
Widget build(BuildContext context)
```

**Účel:** Zobrazí obecné varování a akci Doplnit.

**Vstupy a typy:** BuildContext, _open a kIobWarningWindow.inHours.

**Výsledek:** Shrink při prázdném listu; jinak žlutě laděný Container s ikonou, textem a TextButton.

**Postup a větve:** Po neprázdné podmínce získá l10n!, předá 6 jako hours do penReadIobUnknownWarning a připojí _fill.

**Vedlejší účinky:** Pouze zobrazení; množství IOB se tu nepřepočítává.

**Chyby a meze:** Bez označení chyby načtení, počtu položek nebo konkrétního pera. Lokalizace jsou nutné až ve viditelné větvi.

**Volající a návaznosti:** Flutter po _reload a změnách kontextu; caller widgety v Přehledu/Korekci/jídelním návrhu.

**Čas a souběh:** Build sám okno nepřepočte a tlačítko nemá busy stav; text posledních 6h zjednodušuje toleranci +5min ve store.

## Stavová a konfigurační pole

| Pole | Typ a význam | Omezení |
|---|---|---|
| `PenUnknownIobWarning.store` | `PenUnknownDoseStore?`. Volitelný PenUnknownDoseStore pro injekci do varování. | Null vybere default store; _store se jednou zachytí a při pozdějším widget.store nepřepne. |
| `PenUnknownIobWarning.now` | `DateTime Function()?`. Volitelné DateTime Function() hodiny varovného filtru. | Při každém reload se předají do openWithin; default hodiny i UTC převod řeší store. |
| `_PenUnknownIobWarningState._store` | `PenUnknownDoseStore`. Late final PenUnknownDoseStore vybraný z widget.store nebo default při první potřebě. | Stejný objekt se předá do formuláře i následného reload; bez didUpdateWidget přepnutí. |
| `_PenUnknownIobWarningState._open` | `List<PenUnknownDose>`. List\<PenUnknownDose>, výchozí const[], pak snapshot z openWithin. | Default store sestupně řadí a filtruje 6h/+5min; first je nejnovější. Chyba default čtení se může promítnout jako []. |

## Stálé role anonymních funkcí

- `pen.unknown.warning.load.commit` → [_PenUnknownIobWarningState._reload.@setState:1](#symbol-e04635fa33195f4d).
- `pen.unknown.warning.fill.page-builder` → [_PenUnknownIobWarningState._fill.@builder:1](#symbol-096c8ed1f165ac13).
