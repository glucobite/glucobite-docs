# Dokumenty k darování a jednoduchý renderer

[Uživatelský průchod](../../uzivatel/darovani-stav-a-dokumenty.md) · [Technický kontrakt](../../technika/darovani-dat-obrazovky-a-dokumenty.md) · [Core modely](darovani-dat-modely-a-api.md)

Tato první reference má 20 individuálních definic a 11 doplňkových polí. Každý osmibodový význam vychází z celého připnutého zdroje; syntax parser nebyl typovým ověřením Flutteru a nic se v aplikaci neprovedlo. Role callbacků a pole nezvyšují počet funkcí podruhé.

## Jednotlivé definice

<a id="symbol-1b11a36012266073"></a>

### `otevritDokumentyDarovani`

**ID:** `SYMBOL-1b11a36012266073` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_dokumenty_page.dart:9–19`

**SHA-256 zdroje:** `abb47db3a3ab2142b517d08fdf54c77d81dea178455649f608b14de971079e1d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
Future<void> otevritDokumentyDarovani(
  BuildContext context,
  DonationApiClient api,
)
```

**Účel:** Otevře prohlížeč dokumentů nad stejným HTTP klientem.

**Vstupy:** BuildContext a DonationApiClient api.

**Výstup:** Future\<void> z Navigator.push\<void>.

**Postup:** Push MaterialPageRoute s builderem DarovaniDokumentyPage(nacti:api.getDocuments).

**Vedlejší účinky:** Navigace; načtení spustí lifecycle nové stránky.

**Chyby a meze:** Nedělá kontrolu dostupnosti ani nepovoluje anonymní přístup k API. Návrat Future značí zavření route, nikoli výsledek GET.

**Volající a návaznosti:** Horní lišta darování a dokumentový odkaz v průvodci.

**Čas a souběh:** Route má vlastní životnost; getter klienta nezachytí neměnnou generaci účtu.

<a id="symbol-64cf1878a9e7dcb8"></a>

### `otevritDokumentyDarovani.@builder:1`

**ID:** `SYMBOL-64cf1878a9e7dcb8` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_dokumenty_page.dart:17–17`

**SHA-256 zdroje:** `abb47db3a3ab2142b517d08fdf54c77d81dea178455649f608b14de971079e1d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
(_)
```

**Stabilní role callbacku:** `donation.ui.otevritDokumentyDarovani.builder`. **Vyložený funkční typ:** Widget Function(BuildContext). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Předá konkrétní načítací funkci novému prohlížeči.

**Vstupy:** Ignorovaný route context, zachycený api.

**Výstup:** DarovaniDokumentyPage.

**Postup:** Předá tearoff api.getDocuments jako nacti.

**Vedlejší účinky:** Sestavení widgetu; sám GET nevolá.

**Chyby a meze:** Nevytváří izolovaný transport ani cache dokumentů.

**Volající a návaznosti:** MaterialPageRoute.builder v otevritDokumentyDarovani.

**Čas a souběh:** Synchronní builder; HTTP začne až ve stavové metodě nové stránky.

<a id="symbol-c8d26de80c095a15"></a>

### `DarovaniDokumentyPage`

**ID:** `SYMBOL-c8d26de80c095a15` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_dokumenty_page.dart:21–37`

**SHA-256 zdroje:** `abb47db3a3ab2142b517d08fdf54c77d81dea178455649f608b14de971079e1d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
class DarovaniDokumentyPage extends StatefulWidget
```

**Účel:** Vymezuje prohlížeč dokumentů načítaných podle jazyka aplikace.

**Vstupy:** Callback Future\<DonationDocuments> Function(String jazyk) nacti.

**Výstup:** StatefulWidget s vlastním _DarovaniDokumentyPageState.

**Postup:** Uchová načítač; stav řídí locale, obnovu, chybu a rozbalovací dokumenty. Od RUN10 (e430febf5, 13. 11. 2026) obrazovka nemá pruh NÁVRH.

**Vedlejší účinky:** Samotná konstrukce nečte síť; načítání má vlastní lifecycle.

**Chyby a meze:** Dostupnost při vypnutém darování není přístup bez přihlášení; komentář backend>=1.47.0 není deployment doklad.

**Volající a návaznosti:** otevritDokumentyDarovani a syntetické injektované konstrukce.

**Čas a souběh:** Životnost widgetového stromu; síťové požadavky při dispose nejsou tímto typem rušeny.

<a id="symbol-d0d83429e789afb6"></a>

### `DarovaniDokumentyPage.new`

**ID:** `SYMBOL-d0d83429e789afb6` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_dokumenty_page.dart:30–30`

**SHA-256 zdroje:** `abb47db3a3ab2142b517d08fdf54c77d81dea178455649f608b14de971079e1d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
const DarovaniDokumentyPage({super.key, required this.nacti})
```

**Účel:** Převezme funkci pro načtení dokumentů.

**Vstupy:** key a required callback nacti.

**Výstup:** Konstantně konstruovatelný DarovaniDokumentyPage.

**Postup:** Přímo uloží nacti a super.key.

**Vedlejší účinky:** Žádný HTTP nebo souborový zápis.

**Chyby a meze:** Required neověřuje chování callbacku nebo dosažitelnost serveru.

**Volající a návaznosti:** Route builder a zdrojové testovací švy.

**Čas a souběh:** Synchronní konstrukce.

<a id="symbol-2acd3d392c722fd8"></a>

### `DarovaniDokumentyPage.createState`

**ID:** `SYMBOL-2acd3d392c722fd8` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_dokumenty_page.dart:35–36`

**SHA-256 zdroje:** `abb47db3a3ab2142b517d08fdf54c77d81dea178455649f608b14de971079e1d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
State<DarovaniDokumentyPage> createState()
```

**Účel:** Vytvoří lokální řídicí stav prohlížeče.

**Vstupy:** Bez explicitních argumentů.

**Výstup:** _DarovaniDokumentyPageState.

**Postup:** Přímá konstrukce State.

**Vedlejší účinky:** Žádný vlastní GET.

**Chyby a meze:** Nezískává nové oprávnění ani samostatný API klient.

**Volající a návaznosti:** Flutter při vložení widgetu do stromu.

**Čas a souběh:** Synchronní vytvoření; první načtení následně zahajuje didChangeDependencies.

<a id="symbol-597221b89a961f9b"></a>

### `_DarovaniDokumentyPageState`

**ID:** `SYMBOL-597221b89a961f9b` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_dokumenty_page.dart:39–139`

**SHA-256 zdroje:** `abb47db3a3ab2142b517d08fdf54c77d81dea178455649f608b14de971079e1d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
class _DarovaniDokumentyPageState extends State<DarovaniDokumentyPage>
```

**Účel:** Uchovává jazyk, model a průběh načítání dokumentů.

**Vstupy:** widget.nacti, locale.languageCode a místní loading/model/error/jazyk.

**Výstup:** Prohlížeč s indikátorem, chybou nebo rozbalovacími dokumenty.

**Postup:** Změna jazyka spouští požadavek; retry resetuje loading/chybu. Stav renderuje poslední model podle podmínek build.

**Vedlejší účinky:** Načítání přes callback a lokální setState.

**Chyby a meze:** Chybí číslo požadavku, cancel i reset starého modelu; pořadí dokončení může ovlivnit jazyk, chybu a zobrazený obsah.

**Volající a návaznosti:** DarovaniDokumentyPage.createState.

**Čas a souběh:** Po await se kontroluje mounted, nikoli identita aktuálního jazykového pokusu.

<a id="symbol-628addb763903253"></a>

### `_DarovaniDokumentyPageState.didChangeDependencies`

**ID:** `SYMBOL-628addb763903253` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_dokumenty_page.dart:45–56`

**SHA-256 zdroje:** `abb47db3a3ab2142b517d08fdf54c77d81dea178455649f608b14de971079e1d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
void didChangeDependencies()
```

**Účel:** Zahájí načtení při nové jazykové závislosti.

**Vstupy:** Localizations.localeOf(context).languageCode a předchozí _jazyk.

**Výstup:** void.

**Postup:** Zavolá super; pokud se code liší, uloží jej, přímo nastaví loading=true/chyba=null a spustí _stahni bez await.

**Vedlejší účinky:** Zahájí načítací Future.

**Chyby a meze:** Starý _dokumenty ponechá. Změnu regionu při stejném languageCode nerozlišuje; předchozí požadavek neruší.

**Volající a návaznosti:** Flutter lifecycle závislostí, včetně prvního vložení.

**Čas a souběh:** Přímé přiřazení před build; několik požadavků může běžet souběžně.

<a id="symbol-39e7fec9ed8ef1f7"></a>

### `_DarovaniDokumentyPageState._nacist`

**ID:** `SYMBOL-39e7fec9ed8ef1f7` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_dokumenty_page.dart:58–64`

**SHA-256 zdroje:** `abb47db3a3ab2142b517d08fdf54c77d81dea178455649f608b14de971079e1d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
void _nacist()
```

**Účel:** Spustí nový pokus po zobrazené chybě.

**Vstupy:** Aktuální State a už uložený _jazyk.

**Výstup:** void.

**Postup:** setState reset loading/chyby a samostatně zavolá _stahni.

**Vedlejší účinky:** UI změna a nové načtení callbackem.

**Chyby a meze:** Nemaže model ani nezruší starší dotaz; nemá vlastní guard souběhu.

**Volající a návaznosti:** OutlinedButton Zkusit znovu v chybové větvi dokumentů.

**Čas a souběh:** Nečeká synchronně na Future; další průběh patří _stahni.

<a id="symbol-5902f3e6e6a082e3"></a>

### `_DarovaniDokumentyPageState._nacist.@setState:1`

**ID:** `SYMBOL-5902f3e6e6a082e3` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_dokumenty_page.dart:59–62`

**SHA-256 zdroje:** `abb47db3a3ab2142b517d08fdf54c77d81dea178455649f608b14de971079e1d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.ui._DarovaniDokumentyPageState._nacist.setState`. **Vyložený funkční typ:** void Function() podle požadovaného setState callbacku. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Připraví místní indikátor nového pokusu.

**Vstupy:** Zachycený State.

**Výstup:** void.

**Postup:** _nacita=true a _chyba=null.

**Vedlejší účinky:** Změní stav UI.

**Chyby a meze:** _dokumenty se tím nevyčistí; starý model zůstává v poli, během načítání se jeho obsah neukazuje.

**Volající a návaznosti:** _nacist před startem _stahni.

**Čas a souběh:** Synchronní setState.

<a id="symbol-7ceeb3d99a9055f4"></a>

### `_DarovaniDokumentyPageState._stahni`

**ID:** `SYMBOL-7ceeb3d99a9055f4` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_dokumenty_page.dart:66–82`

**SHA-256 zdroje:** `abb47db3a3ab2142b517d08fdf54c77d81dea178455649f608b14de971079e1d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
Future<void> _stahni()
```

**Účel:** Načte model pro zachycený jazyk a zpracuje návrat nebo chybu.

**Vstupy:** Jazyk _jazyk ?? cs, widget.nacti.

**Výstup:** Future\<void>.

**Postup:** Await nacti(jazyk); při mounted přiřadí model/loading=false. Catch při mounted uloží DonationApiChyba.z(e).kodDuvodu(noveRozhrani:true) a loading=false.

**Vedlejší účinky:** HTTP pouze skrze callback a následný setState.

**Chyby a meze:** Neověřuje jazyk výsledku, verzi ani status approved. Nemá generation guard. Úspěšná větev sama nečistí _chyba nastavenou jiným pokusem; starší výsledek může přepsat novější.

**Volající a návaznosti:** didChangeDependencies a _nacist.

**Čas a souběh:** Mounted brání publikaci po dispose, nikoli pozdnímu návratu jiného jazykového pokusu.

<a id="symbol-01bbaa61657df5d1"></a>

### `_DarovaniDokumentyPageState._stahni.@setState:1`

**ID:** `SYMBOL-01bbaa61657df5d1` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_dokumenty_page.dart:71–74`

**SHA-256 zdroje:** `abb47db3a3ab2142b517d08fdf54c77d81dea178455649f608b14de971079e1d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.ui._DarovaniDokumentyPageState._stahni.setState`. **Vyložený funkční typ:** void Function() podle požadovaného setState callbacku. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Zveřejní vrácený model a ukončí místní indikátor.

**Vstupy:** Zachycený DonationDocuments d a State.

**Výstup:** void.

**Postup:** _dokumenty=d; _nacita=false.

**Vedlejší účinky:** Místní změna UI.

**Chyby a meze:** Nečistí _chyba, neověřuje aktuální _jazyk a nemění server.

**Volající a návaznosti:** Úspěšná větev _stahni po mounted.

**Čas a souběh:** Synchronní; doběhne pro kterýkoli dokončený povolený pokus.

<a id="symbol-dbe9ef9faedf12ca"></a>

### `_DarovaniDokumentyPageState._stahni.@setState:2`

**ID:** `SYMBOL-dbe9ef9faedf12ca` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_dokumenty_page.dart:77–80`

**SHA-256 zdroje:** `abb47db3a3ab2142b517d08fdf54c77d81dea178455649f608b14de971079e1d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.ui._DarovaniDokumentyPageState._stahni.setState:2`. **Vyložený funkční typ:** void Function() podle požadovaného setState callbacku. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Zveřejní vysvětlení neúspěšného načtení.

**Vstupy:** Zachycená chyba e a State.

**Výstup:** void.

**Postup:** Přeloží chybu s noveRozhrani:true do _chyba a nastaví _nacita=false.

**Vedlejší účinky:** Místní změna UI.

**Chyby a meze:** Neodstraní dřívější model a neoznačí, kterému jazyku/pokusu chyba patří.

**Volající a návaznosti:** Catch větev _stahni po mounted.

**Čas a souběh:** Synchronní; stará chyba může doběhnout po novějším úspěchu.

<a id="symbol-b0694cc706034385"></a>

### `_DarovaniDokumentyPageState.build`

**ID:** `SYMBOL-b0694cc706034385` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_dokumenty_page.dart:84–138`

**SHA-256 zdroje:** `abb47db3a3ab2142b517d08fdf54c77d81dea178455649f608b14de971079e1d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
Widget build(BuildContext context)
```

**Účel:** Sestaví stav načítání, chybu s novým pokusem a rozbalovací obsah dokumentů.

**Vstupy:** BuildContext, _dokumenty/_nacita/_chyba a locale texty.

**Výstup:** Scaffold s ListView.

**Postup:** Od RUN10 (e430febf5) bez pruhu NÁVRH: jeNavrh modelu build nečte. Loading ukáže čáru; chyba po konci načítání důvod a Retry. Jen bez chyby a po načtení ukáže verzi (f9DokumentyVerze), prázdnou větu či ExpansionTile s ProstyMarkdown.

**Vedlejší účinky:** Jen sestaví widgety a callback odkazy.

**Chyby a meze:** Model neověřuje právní schválení a obrazovka jeho stav neukazuje. Duplicitní doc.id vytváří duplicitní klíč a chybný tvar může skončit prázdným seznamem.

**Volající a návaznosti:** Flutter rebuild prohlížeče dokumentů.

**Čas a souběh:** Synchronní nad současnými místními poli; nejde o atomický snapshot více žádostí.

<a id="symbol-7341a165dacbc41f"></a>

### `ProstyMarkdown`

**ID:** `SYMBOL-7341a165dacbc41f` · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/prosty_markdown.dart:3–112`

**SHA-256 zdroje:** `27807972abb7fc454b46450365ef425caa7864ccc5f746b689f447ffb2939a01`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
class ProstyMarkdown extends StatelessWidget
```

**Účel:** Zobrazuje omezenou podmnožinu textového formátu bez obecného Markdown enginu.

**Vstupy:** String text.

**Výstup:** StatelessWidget sestavující Column.

**Postup:** Build projde řádky a aplikuje pevné pořadí rozpoznání; inline helper vytváří úseky tučného písma.

**Vedlejší účinky:** Pouze widgety v paměti.

**Chyby a meze:** Není plný Markdown, interpret HTML ani aktivní odkaz. Odstraňuje backticky, oddělovače tabulek a prázdné buňky; komentář nic se nezahodí není doslovný kontrakt.

**Volající a návaznosti:** DarovaniDokumentyPage pro každé doc.bodyMarkdown.

**Čas a souběh:** Při build projde celý text bez limitu délky, cachování nebo lazy zpracování řádků.

<a id="symbol-4e4c609bc3be4a3d"></a>

### `ProstyMarkdown.new`

**ID:** `SYMBOL-4e4c609bc3be4a3d` · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/prosty_markdown.dart:10–10`

**SHA-256 zdroje:** `27807972abb7fc454b46450365ef425caa7864ccc5f746b689f447ffb2939a01`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
const ProstyMarkdown(this.text, {super.key})
```

**Účel:** Převezme text pro omezené formátování.

**Vstupy:** Required poziční String text a optional key.

**Výstup:** Konstantně konstruovatelný ProstyMarkdown.

**Postup:** Uloží text a předá super.key.

**Vedlejší účinky:** Žádné I/O.

**Chyby a meze:** Neomezuje velikost nebo prázdný text a neověřuje původ dokumentu.

**Volající a návaznosti:** ExpansionTile dokumentů a syntetické konstrukce.

**Čas a souběh:** Synchronní konstrukce bez parsování textu.

<a id="symbol-68ee8fa86b4aaf73"></a>

### `ProstyMarkdown.radekNaUseky`

**ID:** `SYMBOL-68ee8fa86b4aaf73` · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/prosty_markdown.dart:20–38`

**SHA-256 zdroje:** `27807972abb7fc454b46450365ef425caa7864ccc5f746b689f447ffb2939a01`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
static List<TextSpan> radekNaUseky(String radek, TextStyle? zaklad)
```

**Účel:** Převede jeden řádek na obyčejné a tučné textové úseky.

**Vstupy:** String radek a nullable TextStyle zaklad.

**Výstup:** List\<TextSpan>.

**Postup:** Odstraní všechny backticky; split na doslovné **. Prázdné díly vynechá. Lichým indexům dá fontWeight700 nad základním nebo prázdným stylem, sudým základ.

**Vedlejší účinky:** Alokuje úseky v paměti.

**Chyby a meze:** Neřeší escapování, vyváženost markerů, Markdown odkazy, kurzívu ani HTML. Neuzavřená ** může zbytek řádku ztučnit; backticky se neukážou.

**Volající a návaznosti:** Lokální build.radek pro všechny zobrazené textové řádky.

**Čas a souběh:** Synchronní lineární zpracování celého řádku; index se počítá před vynecháním prázdných dílů.

<a id="symbol-7359346957ca6dc9"></a>

### `ProstyMarkdown.build`

**ID:** `SYMBOL-7359346957ca6dc9` · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/prosty_markdown.dart:40–111`

**SHA-256 zdroje:** `27807972abb7fc454b46450365ef425caa7864ccc5f746b689f447ffb2939a01`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
Widget build(BuildContext context)
```

**Účel:** Sestaví jednoduché bloky podle pevného pořadí řádkových pravidel.

**Vstupy:** BuildContext, theme.textTheme a text.

**Výstup:** Column zarovnaný vlevo s předem vytvořeným seznamem widgetů.

**Postup:** Split newline, trimRight. Prázdno dá mezeru 6; nadpis #1–6 v prvním sloupci styly Large/Medium/Small; oddělovač Divider; tabulka se zploští; citace kurzíva; odrážka •; číslo N.; jinak prostý řádek.

**Vedlejší účinky:** Vytvoří widgety, bez sítě/souborů.

**Chyby a meze:** Řádky nejsou lazy. Tabulky nemají mřížku ani zachované prázdné buňky; pořadí větví určuje výsledek, vnoření seznamů se nesleduje. Nadpisy 3–6 sdílejí styl; odkazy jsou text.

**Volající a návaznosti:** Flutter při rozbalení dokumentové karty.

**Čas a souběh:** Synchronní průchod celým textem při rebuild; žádný vlastní limit nebo stav parseru mezi řádky.

<a id="symbol-c409422d0fbc70e8"></a>

### `ProstyMarkdown.build.radek`

**ID:** `SYMBOL-c409422d0fbc70e8` · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/prosty_markdown.dart:46–49`

**SHA-256 zdroje:** `27807972abb7fc454b46450365ef425caa7864ccc5f746b689f447ffb2939a01`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
Widget radek(String t, {TextStyle? styl, double odsazeni = 0})
```

**Účel:** Zabalí jeden normalizovaný řádek do odsazení a bohatého textu.

**Vstupy:** String t, nullable styl a double odsazeni default 0; zachycený body styl.

**Výstup:** Padding s Text.rich.

**Postup:** Left odsazení a bottom 4; radekNaUseky(t, styl ?? body) předá TextSpan children.

**Vedlejší účinky:** Pouze widgety.

**Chyby a meze:** Double je logické UI odsazení, nikoli medicínská jednotka; text není SelectableText a helper neotevírá odkazy.

**Volající a návaznosti:** Nadpisová, tabulková, citační, seznamová a prostá větev build.

**Čas a souběh:** Synchronní lokální funkce bez I/O.

<a id="symbol-183fadb4f19948fe"></a>

### `ProstyMarkdown.build.@map:1`

**ID:** `SYMBOL-183fadb4f19948fe` · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/prosty_markdown.dart:79–79`

**SHA-256 zdroje:** `27807972abb7fc454b46450365ef425caa7864ccc5f746b689f447ffb2939a01`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
(b)
```

**Stabilní role callbacku:** `donation.ui.ProstyMarkdown.build.map`. **Vyložený funkční typ:** String Function(String). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Ořízne okrajové mezery jedné tabulkové buňky.

**Vstupy:** String b vzniklý split na znak |.

**Výstup:** String po trim.

**Postup:** Přímo b.trim().

**Vedlejší účinky:** Žádné změny zdrojového textu mimo vytvářenou hodnotu.

**Chyby a meze:** Neřeší escaped pipe ani obsah tabulkových sloupců; navazující filtr prázdné buňky odstraní.

**Volající a návaznosti:** Iterable.map v tabulkové větvi rendereru.

**Čas a souběh:** Synchronní transformace nad jedním řádkem.

<a id="symbol-ff85b94701153702"></a>

### `ProstyMarkdown.build.@where:1`

**ID:** `SYMBOL-ff85b94701153702` · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/prosty_markdown.dart:80–80`

**SHA-256 zdroje:** `27807972abb7fc454b46450365ef425caa7864ccc5f746b689f447ffb2939a01`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
(b)
```

**Stabilní role callbacku:** `donation.ui.ProstyMarkdown.build.where`. **Vyložený funkční typ:** bool Function(String). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Vynechá prázdné oříznuté tabulkové buňky.

**Vstupy:** String b po předchozím trim.

**Výstup:** bool b.isNotEmpty.

**Postup:** Vrátí test neprázdnosti; join následně spojí ponechané buňky znakem prostřední tečky.

**Vedlejší účinky:** Filtruje novou iteraci v paměti.

**Chyby a meze:** Prázdná pozice sloupce se nezachová, proto nelze výsledek číst jako přesnou mřížku zdrojové tabulky.

**Volající a návaznosti:** Iterable.where v tabulkové větvi rendereru.

**Čas a souběh:** Synchronní filtrovaná iterace bez persistence.

## Doplňkové kontrakty polí

<a id="field-a62a89226410cf05"></a>

### `DarovaniDokumentyPage.nacti`

**Místní FIELD ID:** `FIELD-a62a89226410cf05` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_dokumenty_page.dart:32–33`

**SHA-256 zdroje:** `abb47db3a3ab2142b517d08fdf54c77d81dea178455649f608b14de971079e1d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
/// Načtení dokumentů pro jazyk (`cs` | `en` | `sk`).
  final Future<DonationDocuments> Function(String jazyk) nacti;
```

**Účel:** Injektovaný načítač dokumentů podle jazykového kódu.

**Vstupy:** Future\<DonationDocuments> Function(String jazyk). Required Future\<DonationDocuments> Function(String jazyk); běžný route předává api.getDocuments tearoff.

**Výstup:** Hodnota pole DarovaniDokumentyPage.nacti; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Required Future\<DonationDocuments> Function(String jazyk); běžný route předává api.getDocuments tearoff.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Nemá povinný cancel/request-generation parametr; výsledek nemusí sám dokládat jazyk, schválení či dostupné dokumenty.

**Volající a návaznosti:** _DarovaniDokumentyPageState._stahni.

**Čas a souběh:** Final reference konkrétního widgetového snímku; není hlubokou kopií modelu nebo živou synchronizací.

<a id="field-87692a2e8ad6997a"></a>

### `_DarovaniDokumentyPageState._nacita`

**Místní FIELD ID:** `FIELD-87692a2e8ad6997a` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_dokumenty_page.dart:40–40`

**SHA-256 zdroje:** `abb47db3a3ab2142b517d08fdf54c77d81dea178455649f608b14de971079e1d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
bool _nacita = true;
```

**Účel:** Místní příznak běžícího pokusu načtení.

**Vstupy:** bool. Bool začíná true; změna jazyka/retry true, libovolný mounted výsledek/chyba false.

**Výstup:** Hodnota pole _DarovaniDokumentyPageState._nacita; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Bool začíná true; změna jazyka/retry true, libovolný mounted výsledek/chyba false.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Při překryvu více pokusů nemusí odrážet všechny čekající dotazy.

**Volající a návaznosti:** LinearProgressIndicator a podmínky chyby/obsahu v build.

**Čas a souběh:** Místní mutable stav konkrétní obrazovky; účinky nastávají až v uvedené obsluze, bez vlastní serverové transakce.

<a id="field-fb5ad83dfa0bf151"></a>

### `_DarovaniDokumentyPageState._dokumenty`

**Místní FIELD ID:** `FIELD-fb5ad83dfa0bf151` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_dokumenty_page.dart:41–41`

**SHA-256 zdroje:** `abb47db3a3ab2142b517d08fdf54c77d81dea178455649f608b14de971079e1d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
DonationDocuments? _dokumenty;
```

**Účel:** Poslední přijatý dokumentový model.

**Vstupy:** DonationDocuments?. DonationDocuments? začíná null; úspěšný _stahni přiřadí d. Změna jazyka ani chyba jej nemažou.

**Výstup:** Hodnota pole _DarovaniDokumentyPageState._dokumenty; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** DonationDocuments? začíná null; úspěšný _stahni přiřadí d. Změna jazyka ani chyba jej nemažou.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Může být z dřívějšího jazyka nebo pokusu; build ho ukáže jen bez načítání a bez chyby.

**Volající a návaznosti:** Build: version, documents a ProstyMarkdown.

**Čas a souběh:** Místní mutable stav konkrétní obrazovky; účinky nastávají až v uvedené obsluze, bez vlastní serverové transakce.

<a id="field-198aa6ebd6ae7337"></a>

### `_DarovaniDokumentyPageState._chyba`

**Místní FIELD ID:** `FIELD-198aa6ebd6ae7337` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_dokumenty_page.dart:42–42`

**SHA-256 zdroje:** `abb47db3a3ab2142b517d08fdf54c77d81dea178455649f608b14de971079e1d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
String? _chyba;
```

**Účel:** Místní důvod neúspěšného dokumentového dotazu.

**Vstupy:** String?. String? začíná null; locale/retry ho čistí, catch nastaví kodDuvodu(noveRozhrani:true).

**Výstup:** Hodnota pole _DarovaniDokumentyPageState._chyba; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** String? začíná null; locale/retry ho čistí, catch nastaví kodDuvodu(noveRozhrani:true).

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Úspěšný _stahni ho výslovně nečistí; jiný dokončený pokus může vytvořit kombinaci modelu a staré chyby.

**Volající a návaznosti:** Build chybové věty/retry a podmínka ukázání dokumentů.

**Čas a souběh:** Místní mutable stav konkrétní obrazovky; účinky nastávají až v uvedené obsluze, bez vlastní serverové transakce.

<a id="field-1c547e3bc5867a1d"></a>

### `_DarovaniDokumentyPageState._jazyk`

**Místní FIELD ID:** `FIELD-1c547e3bc5867a1d` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_dokumenty_page.dart:43–43`

**SHA-256 zdroje:** `abb47db3a3ab2142b517d08fdf54c77d81dea178455649f608b14de971079e1d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
String? _jazyk;
```

**Účel:** Poslední požadovaný jazykový code.

**Vstupy:** String?. String? začíná null; didChangeDependencies uloží languageCode a _stahni jej zachytí, s fallback cs.

**Výstup:** Hodnota pole _DarovaniDokumentyPageState._jazyk; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** String? začíná null; didChangeDependencies uloží languageCode a _stahni jej zachytí, s fallback cs.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Není jazykový doklad obdrženého modelu a stejný code s jinou oblastí nový dotaz nespustí.

**Volající a návaznosti:** didChangeDependencies porovnání a _stahni argument.

**Čas a souběh:** Místní mutable stav konkrétní obrazovky; účinky nastávají až v uvedené obsluze, bez vlastní serverové transakce.

<a id="field-0273e32758a2a43e"></a>

### `ProstyMarkdown.text`

**Místní FIELD ID:** `FIELD-0273e32758a2a43e` · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/prosty_markdown.dart:12–12`

**SHA-256 zdroje:** `27807972abb7fc454b46450365ef425caa7864ccc5f746b689f447ffb2939a01`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
final String text;
```

**Účel:** Úplný vstupní text jednoho dokumentu.

**Vstupy:** String. Required poziční String; konstruktor jej uloží bez úprav.

**Výstup:** Hodnota pole ProstyMarkdown.text; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Required poziční String; konstruktor jej uloží bez úprav.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Nemá limit délky; zobrazení není bezeztrátová nebo úplná Markdown interpretace.

**Volající a návaznosti:** Build split na řádky.

**Čas a souběh:** Final reference konkrétního widgetového snímku; není hlubokou kopií modelu nebo živou synchronizací.

<a id="field-e6ae7933f48f3db5"></a>

### `ProstyMarkdown._nadpis`

**Místní FIELD ID:** `FIELD-e6ae7933f48f3db5` · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/prosty_markdown.dart:14–14`

**SHA-256 zdroje:** `27807972abb7fc454b46450365ef425caa7864ccc5f746b689f447ffb2939a01`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
static final RegExp _nadpis = RegExp(r'^(#{1,6})\s+(.*)$');
```

**Účel:** Řádkové rozpoznání nadpisů.

**Vstupy:** RegExp. Static final RegExp: první sloupec, 1–6 znaků #, whitespace a zbytek řádku.

**Výstup:** Hodnota pole ProstyMarkdown._nadpis; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Static final RegExp: první sloupec, 1–6 znaků #, whitespace a zbytek řádku.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Odsazený nadpis se nerozpozná; úrovně 3–6 mají shodný titleSmall.

**Volající a návaznosti:** Build větev před oddělovačem/tabulkou.

**Čas a souběh:** Sdílený static final regulární výraz; vytvoření není HTTP nebo souborová operace.

<a id="field-d88fddcf9b466587"></a>

### `ProstyMarkdown._odrazka`

**Místní FIELD ID:** `FIELD-d88fddcf9b466587` · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/prosty_markdown.dart:15–15`

**SHA-256 zdroje:** `27807972abb7fc454b46450365ef425caa7864ccc5f746b689f447ffb2939a01`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
static final RegExp _odrazka = RegExp(r'^\s*[-*+]\s+(.*)$');
```

**Účel:** Řádkové rozpoznání nečíslovaného seznamu.

**Vstupy:** RegExp. Static final RegExp: úvodní whitespace, jeden z - * +, whitespace, obsah.

**Výstup:** Hodnota pole ProstyMarkdown._odrazka; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Static final RegExp: úvodní whitespace, jeden z - * +, whitespace, obsah.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Značka se normalizuje na •, hloubka vnoření se nesleduje.

**Volající a návaznosti:** Build po citační větvi.

**Čas a souběh:** Sdílený static final regulární výraz; vytvoření není HTTP nebo souborová operace.

<a id="field-23d9d1e1b9a4b6c0"></a>

### `ProstyMarkdown._cislo`

**Místní FIELD ID:** `FIELD-23d9d1e1b9a4b6c0` · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/prosty_markdown.dart:16–16`

**SHA-256 zdroje:** `27807972abb7fc454b46450365ef425caa7864ccc5f746b689f447ffb2939a01`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
static final RegExp _cislo = RegExp(r'^\s*(\d+)[.)]\s+(.*)$');
```

**Účel:** Řádkové rozpoznání číslovaného seznamu.

**Vstupy:** RegExp. Static final RegExp: whitespace, číslice, tečka nebo pravá závorka, whitespace a obsah.

**Výstup:** Hodnota pole ProstyMarkdown._cislo; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Static final RegExp: whitespace, číslice, tečka nebo pravá závorka, whitespace a obsah.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Zachová text číslic, normalizuje oddělovač na tečku; nepřepočítává pořadí.

**Volající a návaznosti:** Build po odrážkách.

**Čas a souběh:** Sdílený static final regulární výraz; vytvoření není HTTP nebo souborová operace.

<a id="field-1b9b35718045a265"></a>

### `ProstyMarkdown._oddelovac`

**Místní FIELD ID:** `FIELD-1b9b35718045a265` · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/prosty_markdown.dart:17–17`

**SHA-256 zdroje:** `27807972abb7fc454b46450365ef425caa7864ccc5f746b689f447ffb2939a01`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
static final RegExp _oddelovac = RegExp(r'^\s*(-{3,}|\*{3,}|_{3,})\s*$');
```

**Účel:** Řádkové rozpoznání vodorovné čáry.

**Vstupy:** RegExp. Static final RegExp: alespoň tři stejné hypheny, hvězdičky nebo podtržítka s okrajovými mezerami.

**Výstup:** Hodnota pole ProstyMarkdown._oddelovac; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Static final RegExp: alespoň tři stejné hypheny, hvězdičky nebo podtržítka s okrajovými mezerami.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Může převést doslovnou takovou řádku na Divider; jde o pravidlo rendereru, nikoli bezeztrátový text.

**Volající a návaznosti:** Build před tabulkovou větví.

**Čas a souběh:** Sdílený static final regulární výraz; vytvoření není HTTP nebo souborová operace.

<a id="field-978af944e6d12003"></a>

### `ProstyMarkdown._tabulkaOddelovac`

**Místní FIELD ID:** `FIELD-978af944e6d12003` · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/prosty_markdown.dart:18–18`

**SHA-256 zdroje:** `27807972abb7fc454b46450365ef425caa7864ccc5f746b689f447ffb2939a01`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
static final RegExp _tabulkaOddelovac = RegExp(r'^\s*\|?[\s:|-]+\|?\s*$');
```

**Účel:** Rozpoznání řádku tabulkového oddělovače pro vynechání.

**Vstupy:** RegExp. Static final RegExp dovoluje jen whitespace, dvojtečky, pipe a hypheny s volitelnými krajními pipe.

**Výstup:** Hodnota pole ProstyMarkdown._tabulkaOddelovac; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Static final RegExp dovoluje jen whitespace, dvojtečky, pipe a hypheny s volitelnými krajními pipe.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Použije se jen pokud trimLeft začíná pipe; takový obsah se celý zahodí, prázdné buňky dalších řádků také nejsou zachované.

**Volající a návaznosti:** Build tabulková větev.

**Čas a souběh:** Sdílený static final regulární výraz; vytvoření není HTTP nebo souborová operace.

