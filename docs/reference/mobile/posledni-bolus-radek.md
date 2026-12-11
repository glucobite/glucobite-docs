# Poslední bolus: místní časový řádek a jeho DAO dotaz

[Reference](../README.md) · [Technický tok](../../technika/posledni-bolus-radek.md) · [Přehled](../../uzivatel/prehled.md) · [Korekce](../../uzivatel/korekce.md)

Řádek doplňuje časový kontext k IOB. Čte místní dávky; neurčuje velikost dalšího inzulinu, nemění IOB a nemá akci po klepnutí. Tato reference pokrývá celý soubor widgetu o 170 řádcích a novou metodu DAO se dvěma callbacky: celkem 21 vlastních logických jednotek. Pole a konstanty jsou vysvětlené pod vlastníky, nikoli vedené jako vymyšlené funkce. Šest anonymních rolí widgetu a dvě DAO role mají samostatné stabilní kotvy. Všechny příklady jsou **NOT_EXECUTED**.

- [`casPoslednihoBolusu`](#symbol-c41175fe979033dd)
- [`textPoslednihoBolusu`](#symbol-2414b09b78f91728)
- [`PosledniBolusRadek`](#symbol-17bdbad95e7a8b16)
- [`PosledniBolusRadek.new`](#symbol-126d5173d13d073e)
- [`PosledniBolusRadek.createState`](#symbol-7951cbd72fab72b1)
- [`_Stav`](#symbol-5a4fdb35e901eccc)
- [`_PosledniBolusRadekState`](#symbol-77486476ac79b9df)
- [`_PosledniBolusRadekState._ted`](#symbol-1ca30ccdb2ea6bd2)
- [`_PosledniBolusRadekState.initState`](#symbol-352f2eb9fe16163a)
- [`_PosledniBolusRadekState.initState.@Timer:1`](#symbol-69dc22dfce0487ea)
- [`_PosledniBolusRadekState.initState.@Timer:1.@setState:1`](#symbol-a1ee4d45a9301761)
- [`_PosledniBolusRadekState._prihlas`](#symbol-bca27865b902555d)
- [`_PosledniBolusRadekState._prihlas.@listen:data`](#symbol-4e875137da05ec79)
- [`_PosledniBolusRadekState._prihlas.@listen:data.@setState:1`](#symbol-19f702b1403c3b68)
- [`_PosledniBolusRadekState._prihlas.@listen:error`](#symbol-b9dc74b0ebba5948)
- [`_PosledniBolusRadekState._prihlas.@listen:error.@setState:1`](#symbol-a0215fa195492f39)
- [`_PosledniBolusRadekState.dispose`](#symbol-97bc9eb4d14e95da)
- [`_PosledniBolusRadekState.build`](#symbol-9321908b220d8608)
- [`InsulinDoseDao.watchPosledniRychleDavky`](#symbol-826b1d80a4ec79b0)
- [`InsulinDoseDao.watchPosledniRychleDavky.@where:1`](#symbol-de9570e5a7c28d33)
- [`InsulinDoseDao.watchPosledniRychleDavky.@orderBy:1`](#symbol-8a83ecb70260d9d4)

<a id="symbol-c41175fe979033dd"></a>
## `casPoslednihoBolusu`

**ID:** `SYMBOL-c41175fe979033dd` · **Zdroj:** `mobile/lib/presentation/widgets/posledni_bolus_radek.dart:32–39`.

```dart
DateTime? casPoslednihoBolusu(List<InsulinDoseRow> davky, DateTime ted) {
```

**Účel:** Vybere čas první přijatelné rychlé dávky z předaného pořadí.

**Vstupy:** `List<InsulinDoseRow>` davky a `DateTime` ted; očekává sestupné pořadí.

**Výsledek:** DateTime první vyhovující dávky nebo null.

**Postup:** Prochází list bez třídění; vyřadí isDeleted, isPrime, insulinType odlišný od přesného rapid a timestamp po ted; první zbývající vrátí.

**Účinky:** Nic nemění, nečte DB ani hodiny.

**Chyby a meze:** Neověřuje amount, userId, source nebo syncStatus. Prázdný nebo samými budoucími dávkami obsazený omezený vstup dává null; nejde o důkaz absence veškeré historie.

**Volající a návaznosti:** build po watchPosledniRychleDavky; testovací zdroj musí dodat správné pořadí.

**Čas a souběh:** timestamp == ted je přijatý. V budoucím okamžiku může tentýž uložený řádek začít vyhovovat bez nové emise streamu.

**Příklad a kontrola (NOT_EXECUTED):** První dávka v neuspořádaném dodaném seznamu může být starší než druhá; helper vrátí první způsobilou, protože sám netřídí.


<a id="symbol-2414b09b78f91728"></a>
## `textPoslednihoBolusu`

**ID:** `SYMBOL-2414b09b78f91728` · **Zdroj:** `mobile/lib/presentation/widgets/posledni_bolus_radek.dart:42–54`.

```dart
String textPoslednihoBolusu(AppLocalizations l10n, DateTime? cas, DateTime ted)
```

**Účel:** Převede čas poslední dávky na lokalizovaný relativní popisek.

**Vstupy:** AppLocalizations, nullable cas a ted.

**Výsledek:** Lokalizovaný string bez číselné velikosti dávky.

**Postup:** null vrátí posledniBolusZadnyZaznam. difference.inSeconds <60 dává právě teď; jinak celočíselné minuty, <60 min, <1440 min hodiny a zbytek minut, jinak celé uplynulé dny.

**Účinky:** Pouze výpočet textu; bez změny IOB.

**Chyby a meze:** Sama budoucnost neodmítá: záporné stáří též spadne do právě teď. Caller proto nejdřív vybírá casPoslednihoBolusu. Nemá horní mez stáří ani vlastní zachycení chyb.

**Volající a návaznosti:** build a šest lokalizačních klíčů posledniBolus*.

**Čas a souběh:** Podíly se zkracují dolů pro nezáporné stáří; den je 24 uplynulých hodin, nikoli změna kalendářního data. Nečte nastavené pacientské pásmo ani hodiny sama.

**Příklad a kontrola (NOT_EXECUTED):** Při známém stáří 3 600 sekund vrátí česká lokalizace „Poslední bolus před 1 h 0 min“; pro null se místo čísla použije „nevíme“.


<a id="symbol-17bdbad95e7a8b16"></a>
## `PosledniBolusRadek`

**ID:** `SYMBOL-17bdbad95e7a8b16` · **Zdroj:** `mobile/lib/presentation/widgets/posledni_bolus_radek.dart:58–84`.

```dart
class PosledniBolusRadek extends StatefulWidget {
```

**Účel:** Nese konfiguraci samostatného textového řádku posledního místního bolusu.

**Vstupy:** key; volitelné zdroj, ted, styl a zarovnani.

**Výsledek:** StatefulWidget a createState pro vlastní stav.

**Postup:** zdroj je nullable továrna `Stream<List<InsulinDoseRow>>`, ted nullable továrna `DateTime`, styl nullable `TextStyle` a zarovnani nullable `TextAlign`; static klic je `ValueKey<String>(run6_posledni_bolus)`.

**Účinky:** Samotná konfigurace nemá I/O; odběr zahajuje stav.

**Chyby a meze:** Není samostatný vypínač řádku, filtr velikosti IOB ani tap handler. Žádné ověření účtu v této třídě.

**Volající a návaznosti:** Dashboard _IobCard, meal _buildReady/_buildNoDataDisclaimer, Korekce _Navrh.

**Čas a souběh:** Čtyři nalezená místa používají výchozí zdroj i hodiny; Dashboard pouze TextAlign.end. Změna zdroj na stejném State se sama nepřihlásí znovu.

**Příklad a kontrola (NOT_EXECUTED):** Přehled používá výchozí DAO i hodiny a zadá pouze zarovnání doprava; dvě vložené instance mají dva vlastní stavy.


<a id="symbol-126d5173d13d073e"></a>
## `PosledniBolusRadek.new`

**ID:** `SYMBOL-126d5173d13d073e` · **Zdroj:** `mobile/lib/presentation/widgets/posledni_bolus_radek.dart:59–65`.

```dart
const PosledniBolusRadek({super.key, this.zdroj, this.ted, this.styl, this.zarovnani})
```

**Účel:** Uloží volitelné parametry widgetu bez jejich vyhodnocení.

**Vstupy:** super.key a zdroj/ted/styl/zarovnani, vše volitelné.

**Výsledek:** Konstantně konstruovatelný PosledniBolusRadek.

**Postup:** Přímý constructor s this parametry; pole jsou finální.

**Účinky:** Žádný odběr streamu, DB nebo časovač.

**Chyby a meze:** Nevynucuje registraci DAO ani přítomnost lokalizací; řeší až stav/build.

**Volající a návaznosti:** Čtyři aktuální UI vložení.

**Čas a souběh:** Továrny zdroj a ted se při konstrukci nevolají.

**Příklad a kontrola (NOT_EXECUTED):** Vytvoření const PosledniBolusRadek() samo neotevře DB ani timer; ty vznikají až při životním cyklu State.


<a id="symbol-7951cbd72fab72b1"></a>
## `PosledniBolusRadek.createState`

**ID:** `SYMBOL-7951cbd72fab72b1` · **Zdroj:** `mobile/lib/presentation/widgets/posledni_bolus_radek.dart:83–83`.

```dart
State<PosledniBolusRadek> createState() => _PosledniBolusRadekState();
```

**Účel:** Vytvoří samostatný stav této instance řádku.

**Vstupy:** Žádné explicitní argumenty.

**Výsledek:** Nový _PosledniBolusRadekState.

**Postup:** Vrátí instanci vlastní State třídy.

**Účinky:** Příprava objektu stavu, nikoli samotného odběru.

**Chyby a meze:** Bez vlastní chybové větve.

**Volající a návaznosti:** Flutter při připojení widgetu.

**Čas a souběh:** Nový State má vlastní subscription a timer; není sdílený mezi kartami.

**Příklad a kontrola (NOT_EXECUTED):** Nový createState začne s nacita a prázdným listem; nepřevezme subscription jiné karty.


<a id="symbol-5a4fdb35e901eccc"></a>
## `_Stav`

**ID:** `SYMBOL-5a4fdb35e901eccc` · **Zdroj:** `mobile/lib/presentation/widgets/posledni_bolus_radek.dart:86–86`.

```dart
enum _Stav { nacita, data, chyba, bezDb }
```

**Účel:** Pojmenuje čtyři rozlišitelné stavy načtení řádku.

**Vstupy:** nacita, data, chyba, bezDb.

**Výsledek:** Enum _Stav.

**Postup:** nacita je výchozí, data po emisi, chyba po rozpoznané chybě, bezDb při chybějící DI registraci.

**Účinky:** Žádné I/O.

**Chyby a meze:** nacita a bezDb se vykreslí prázdně, nejsou převedeny na nulu ani tvrzení o nepodané dávce.

**Volající a návaznosti:** State._stav a build switch.

**Čas a souběh:** Enum nemá přechody sám; změny vlastní init/stream callbacky.

**Příklad a kontrola (NOT_EXECUTED):** Prázdný list přijatý ze streamu je data, zatímco dosud nevydaná první emise je nacita; jejich zobrazení se liší.


<a id="symbol-77486476ac79b9df"></a>
## `_PosledniBolusRadekState`

**ID:** `SYMBOL-77486476ac79b9df` · **Zdroj:** `mobile/lib/presentation/widgets/posledni_bolus_radek.dart:88–171`.

```dart
class _PosledniBolusRadekState extends State<PosledniBolusRadek> {
```

**Účel:** Drží odběr, časovač, stav a poslední dávkové řádky jedné instance.

**Vstupy:** Konfigurace widgetu, lokální stream a Flutter lifecycle.

**Výsledek:** Text nebo prázdný SizedBox podle stavu a lokalizace.

**Postup:** Pole _sub nullable subscription; _obnova nullable Timer; _stav začíná nacita; _davky začíná const[]. init přihlásí jednou, timer překresluje, build vybere čas, dispose ruší.

**Účinky:** Odběr místního streamu a minutový časovač; ladicí logy při chybě.

**Chyby a meze:** Nemá vlastní retry, načítací timeout, onDone, didUpdateWidget ani account generation guard. _davky je reference na poslední předaný list, nikoli kopie.

**Volající a návaznosti:** PosledniBolusRadek.createState a Flutter.

**Čas a souběh:** Odběr patří životnosti State. Účetní oddělení je v externím lifecycle místní databáze, ne v _stav nebo listech řádku.

**Příklad a kontrola (NOT_EXECUTED):** Po onError se uložený starší list neztratí z paměti, ale chybový stav jej nezobrazí jako stále platný čas.


<a id="symbol-1ca30ccdb2ea6bd2"></a>
## `_PosledniBolusRadekState._ted`

**ID:** `SYMBOL-1ca30ccdb2ea6bd2` · **Zdroj:** `mobile/lib/presentation/widgets/posledni_bolus_radek.dart:94–94`.

```dart
DateTime _ted() => (widget.ted ?? DateTime.now)();
```

**Účel:** Získá aktuální čas pro relativní popisek.

**Vstupy:** Aktuální widget.ted nebo DateTime.now.

**Výsledek:** DateTime vrácený továrnou.

**Postup:** Vybere nenulový widget.ted, jinak DateTime.now, a zavolá jej.

**Účinky:** Při defaultu čte systémové hodiny.

**Chyby a meze:** Výjimky dodané továrny nezachycuje; nedělá UTC konverzi nebo úpravu časové zóny.

**Volající a návaznosti:** build pouze ve stavu data.

**Čas a souběh:** Při každém data build čte čas znovu, nemusí být shodný mezi dvěma kartami.

**Příklad a kontrola (NOT_EXECUTED):** Dodaná továrna času se čte při každém data build; její nahrazení nepřipojuje nový dávkový stream.


<a id="symbol-352f2eb9fe16163a"></a>
## `_PosledniBolusRadekState.initState`

**ID:** `SYMBOL-352f2eb9fe16163a` · **Zdroj:** `mobile/lib/presentation/widgets/posledni_bolus_radek.dart:97–104`.

```dart
void initState() {
```

**Účel:** Zahájí odběr a pravidelnou obnovu textu.

**Vstupy:** Flutter initState a konfigurace widgetu.

**Výsledek:** void; uložený periodický Timer.

**Postup:** super.initState, _prihlas, poté Timer.periodic(Duration(minutes:1), callback).

**Účinky:** Spuštění odběru a časovače.

**Chyby a meze:** Nekryje výjimku uniklou z _prihlas; v takovém případě se řádek s timerem nemusí dokončit. Bez lifecycle pozorovatele.

**Volající a návaznosti:** Flutter po vytvoření State.

**Čas a souběh:** Timer má minutu od registrace, není zarovnaný na změnu čísla minuty; přesná obnova při návratu z pozadí se neslibuje.

**Příklad a kontrola (NOT_EXECUTED):** Pokud stream první emisi nikdy nepošle, založený minutový timer sám nenahradí nacita stav zprávou ani dalším dotazem.


<a id="symbol-69dc22dfce0487ea"></a>
## `_PosledniBolusRadekState.initState.@Timer:1`

**ID:** `SYMBOL-69dc22dfce0487ea` · **Zdroj:** `mobile/lib/presentation/widgets/posledni_bolus_radek.dart:101–103`.

**Callback v příslušném místě volání:**

```dart
(_) {
  if (mounted && _stav == _Stav.data) setState(() {});
}
```

**Účel:** Vyvolá minutové překreslení jen pro živý datový stav.

**Vstupy:** Timer tick, mounted a _stav.

**Výsledek:** void.

**Postup:** Při mounted && _stav==data zavolá setState s prázdným callbackem.

**Účinky:** Požadavek na nový build; žádné nové načtení DB nebo synchronizace.

**Chyby a meze:** Ve stavu nacita/bezDb/chyba nic nepřepne ani neopakuje dotaz.

**Volající a návaznosti:** Timer.periodic v initState.

**Čas a souběh:** Frekvence přibližně minuta při běhu event loop; zpoždění a suspend nejsou timeout chyby.

**Příklad a kontrola (NOT_EXECUTED):** Minutový tick ve stavu chyba nevyvolá retry; ve stavu data pouze požádá o nové zobrazení stáří.


<a id="symbol-a1ee4d45a9301761"></a>
## `_PosledniBolusRadekState.initState.@Timer:1.@setState:1`

**ID:** `SYMBOL-a1ee4d45a9301761` · **Zdroj:** `mobile/lib/presentation/widgets/posledni_bolus_radek.dart:102–102`.

**Callback v příslušném místě volání:**

```dart
() {}
```

**Účel:** Označí widget k překreslení beze změny jeho dat.

**Vstupy:** Žádné parametry; přístup k živému State z timeru.

**Výsledek:** void.

**Postup:** Prázdné tělo callbacku setState.

**Účinky:** Samotný callback nic nemění; obalové setState naplánuje build s novým časem.

**Chyby a meze:** Není dotaz na novou dávku ani oprava chyby streamu.

**Volající a návaznosti:** Minutový callback po mounted/data guardu.

**Čas a souběh:** Aktualizace relativního času z posledního uloženého listu.

**Příklad a kontrola (NOT_EXECUTED):** Prázdné setState tělo nepřepíše _davky; příští build počítá stáří téhož posledního listu.


<a id="symbol-bca27865b902555d"></a>
## `_PosledniBolusRadekState._prihlas`

**ID:** `SYMBOL-bca27865b902555d` · **Zdroj:** `mobile/lib/presentation/widgets/posledni_bolus_radek.dart:106–138`.

```dart
void _prihlas() {
```

**Účel:** Přihlásí zdroj dávkových řádků pro tuto instanci.

**Vstupy:** widget.zdroj, jinak GetIt.instance a InsulinDoseDao.

**Výsledek:** void; subscription v _sub, případně bezDb nebo chyba.

**Postup:** V setup try zavolá dodanou továrnu; jinak bez registrace DAO nastaví bezDb a skončí, s DAO vezme watchPosledniRychleDavky(). Poté mimo try připojí stream.listen s datovým a chybovým callbackem.

**Účinky:** Lokální odběr a debugPrint při setup chybě.

**Chyby a meze:** Setup výjimka nastaví chyba bez setState (běží z init). Synchronous listen výjimka již není v try. Bez automatického retry nebo onDone. Pozdější registrace DAO sama nový odběr nezpůsobí.

**Volající a návaznosti:** initState; dodaný zdroj je vstup pro obaly, aktuální UI používá DAO.

**Čas a souběh:** Přihlásí jednou. Změna widget.zdroj se bez nového State nepromítne. Nenese snapshot aktuálního userId ani account generation.

**Příklad a kontrola (NOT_EXECUTED):** Výjimka továrny zdroj přejde na chyba, ale případná synchronní výjimka samotného listen leží mimo tento try.


<a id="symbol-4e875137da05ec79"></a>
## `_PosledniBolusRadekState._prihlas.@listen:data`

**ID:** `SYMBOL-4e875137da05ec79` · **Zdroj:** `mobile/lib/presentation/widgets/posledni_bolus_radek.dart:126–132`.

**Callback v příslušném místě volání:**

```dart
(davky) {
  if (!mounted) return;
  setState(() {
    _davky = davky;
    _stav = _Stav.data;
  });
}
```

**Účel:** Převezme novou dávkovou emisi, pokud State žije.

**Vstupy:** `davky:List<InsulinDoseRow>`, mounted.

**Výsledek:** void.

**Postup:** Při !mounted se vrátí, jinak setState přepne _davky a stav data.

**Účinky:** Lokální stav a překreslení.

**Chyby a meze:** Nevaliduje pořadí a nedělá kopii, filtr či DB/účtovou kontrolu.

**Volající a návaznosti:** stream.listen datová větev v _prihlas.

**Čas a souběh:** Pozdější emise po chybě obnoví datový stav; nepřidává vlastní čas záznamu načtení.

**Příklad a kontrola (NOT_EXECUTED):** Nová emise [] po dřívější chybě přepne stav na data a zobrazí chybějící kandidát, nikoli starou chybu.


<a id="symbol-19f702b1403c3b68"></a>
## `_PosledniBolusRadekState._prihlas.@listen:data.@setState:1`

**ID:** `SYMBOL-19f702b1403c3b68` · **Zdroj:** `mobile/lib/presentation/widgets/posledni_bolus_radek.dart:128–131`.

**Callback v příslušném místě volání:**

```dart
() {
  _davky = davky;
  _stav = _Stav.data;
}
```

**Účel:** Uloží dávkový list a označí dostupná data.

**Vstupy:** davky z vnějšího callbacku.

**Výsledek:** void.

**Postup:** _davky=davky; _stav=_Stav.data.

**Účinky:** Změna dvou polí State v rámci setState.

**Chyby a meze:** Prázdný list je stav data, ne načítání nebo chyba.

**Volající a návaznosti:** Datový listen callback po mounted guardu.

**Čas a souběh:** Reference listu se uchovává, nikoli zamrazený snímek; prázdno se ukáže jako neznámý záznam.

**Příklad a kontrola (NOT_EXECUTED):** Uložení prázdného listu nastavuje současně _davky=[] a _stav=data; nejde o čekání na první emisi.


<a id="symbol-b9dc74b0ebba5948"></a>
## `_PosledniBolusRadekState._prihlas.@listen:error`

**ID:** `SYMBOL-b9dc74b0ebba5948` · **Zdroj:** `mobile/lib/presentation/widgets/posledni_bolus_radek.dart:133–136`.

**Callback v příslušném místě volání:**

```dart
(Object e) {
  debugPrint('[PosledniBolus] čtení dávek: $e');
  if (mounted) setState(() => _stav = _Stav.chyba);
}
```

**Účel:** Zviditelní chybu čtení místo nulového nebo starého času.

**Vstupy:** Object e ze streamu a mounted.

**Výsledek:** void.

**Postup:** debugPrint chyby; při mounted setState na chyba.

**Účinky:** Ladicí log a změna zobrazení.

**Chyby a meze:** Log nastane i před mounted kontrolou. Nenahrazuje data nulou, neruší vlastní subscription ani nespouští retry. Výjimku loggeru či setState sám nekryje.

**Volající a návaznosti:** stream.listen onError.

**Čas a souběh:** Stávající list může zůstat v paměti, ale build jej ve stavu chyba neukáže. Pozdější data mohou chybu překrýt.

**Příklad a kontrola (NOT_EXECUTED):** Chybová emise po úspěšných datech nahradí čas textem „záznamy dávek nejde načíst“; sama nezahajuje nové přihlášení.


<a id="symbol-a0215fa195492f39"></a>
## `_PosledniBolusRadekState._prihlas.@listen:error.@setState:1`

**ID:** `SYMBOL-a0215fa195492f39` · **Zdroj:** `mobile/lib/presentation/widgets/posledni_bolus_radek.dart:135–135`.

**Callback v příslušném místě volání:**

```dart
() => _stav = _Stav.chyba
```

**Účel:** Přepne existující stav do chyby.

**Vstupy:** Vnější stream error callback.

**Výsledek:** void.

**Postup:** Při obalovém mounted guardu nastaví _stav=chyba.

**Účinky:** Změna stavu pro příští build.

**Chyby a meze:** Nevynuluje _davky a neověřuje, zda chyba byla dočasná.

**Volající a návaznosti:** setState uvnitř onError.

**Čas a souběh:** Trvá do další datové emise nebo zániku State; minutový timer ji sám neopraví.

**Příklad a kontrola (NOT_EXECUTED):** Po přepnutí do chyba minutový timer _stav nezmění; nová datová emise jej změnit může.


<a id="symbol-97bc9eb4d14e95da"></a>
## `_PosledniBolusRadekState.dispose`

**ID:** `SYMBOL-97bc9eb4d14e95da` · **Zdroj:** `mobile/lib/presentation/widgets/posledni_bolus_radek.dart:141–145`.

```dart
void dispose() {
```

**Účel:** Uvolní minutový časovač a odběr.

**Vstupy:** Nullable _obnova a _sub.

**Výsledek:** void.

**Postup:** Cancel timeru; unawaited(_sub?.cancel()); super.dispose().

**Účinky:** Ukončení odběru a pravidelných ticků.

**Chyby a meze:** Na dokončení Future cancel nečeká a vlastní zachycení jeho chyby nemá.

**Volající a návaznosti:** Flutter dispose.

**Čas a souběh:** Data/error callbacky kontrolují mounted před setState; to není samostatný guard vlastnictví účtu.

**Příklad a kontrola (NOT_EXECUTED):** Odstranění řádku zahájí zrušení odběru a zruší timer; dispose nečeká na dokončení vrácené Future.


<a id="symbol-9321908b220d8608"></a>
## `_PosledniBolusRadekState.build`

**ID:** `SYMBOL-9321908b220d8608` · **Zdroj:** `mobile/lib/presentation/widgets/posledni_bolus_radek.dart:148–170`.

```dart
Widget build(BuildContext context) {
```

**Účel:** Vykreslí popisek nebo přesně stanovený prázdný stav.

**Vstupy:** BuildContext, lokalizace, _stav a _davky; widget styl/zarovnani/ted.

**Výsledek:** Text s klíčem run6_posledni_bolus nebo SizedBox.shrink().

**Postup:** Bez l10n nebo v nacita/bezDb vrátí prázdno; v chyba vybere text nelze načíst; v data jednou získá ted, vybere čas a vytvoří relativní text. Text má zadané zarovnani, styl nebo DT.font11.5/`gb.text3`.

**Účinky:** Čte hodiny jen v data větvi; běžné vykreslení textu.

**Chyby a meze:** Není tlačítko, GestureDetector ani navigace. Nemá vlastní hranici stáří nebo podmínku IOB>0. Výjimky hodin/formatteru zde nezachytí.

**Volající a návaznosti:** Flutter; helpery casPoslednihoBolusu a textPoslednihoBolusu.

**Čas a souběh:** Údaj vychází z lokálního streamu, nikoli ze současného serverového IOB nebo hodinek. Načítání se neslibuje pouze zlomek sekundy: může zůstat bez první emise.

**Příklad a kontrola (NOT_EXECUTED):** Bez lokalizace se nevykreslí ani chybový text; při datech bez vhodného kandidáta se s lokalizací naopak vypíše „nevíme“.


<a id="symbol-826b1d80a4ec79b0"></a>
## `InsulinDoseDao.watchPosledniRychleDavky`

**ID:** `SYMBOL-826b1d80a4ec79b0` · **Zdroj:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:849–860`.

```dart
Stream<List<InsulinDoseRow>> watchPosledniRychleDavky({int limit = 5}) {
```

**Účel:** Sleduje omezený seznam nejnovějších místních rychlých dávek.

**Vstupy:** limit:int s výchozí hodnotou 5; připojená tabulka insulinDosesTable.

**Výsledek:** `Stream<List<InsulinDoseRow>>`.

**Postup:** select tabulky, where isDeleted=false, isPrime=false a insulinType=rapid, orderBy timestamp DESC, limit(limit), watch().

**Účinky:** Reaktivní lokální DB čtení; bez zápisu či HTTP.

**Chyby a meze:** Bez filtru timestamp<=now, userId, serveru, amount, source, syncStatus nebo farmakologického okna. Limit před budoucím filtrem widgetu může vytěsnit starší platnou dávku. Parametr limit sám nevaliduje.

**Volající a návaznosti:** PosledniBolusRadekState._prihlas přes registrovaný DAO singleton.

**Čas a souběh:** Dotaz není omezen na dnešek. Emise závisí na DB; timer řádku neobnovuje SQL. Neznámé pořadí při shodných časech nemění samotné zobrazené stáří.

**Příklad a kontrola (NOT_EXECUTED):** Pět budoucích rapid řádků obsadí výchozí limit; šestý starší platný záznam se do vstupu widgetu nedostane.


<a id="symbol-de9570e5a7c28d33"></a>
## `InsulinDoseDao.watchPosledniRychleDavky.@where:1`

**ID:** `SYMBOL-de9570e5a7c28d33` · **Zdroj:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:852–855`.

**Callback v příslušném místě volání:**

```dart
(t) =>
  t.isDeleted.equals(false) &
  t.isPrime.equals(false) &
  t.insulinType.equals('rapid')
```

**Účel:** Vybere nesmazaný rychlý inzulin bez prostřiku.

**Vstupy:** Drift alias t tabulky.

**Výsledek:** Složený Drift boolean výraz.

**Postup:** isDeleted.equals(false) & isPrime.equals(false) & insulinType.equals(rapid).

**Účinky:** Pouze konstrukce WHERE výrazu.

**Chyby a meze:** Neověřuje skutečné podání, velikost dávky, vlastníka ani čas.

**Volající a návaznosti:** where v watchPosledniRychleDavky.

**Čas a souběh:** Budoucnost se zde nefiltruje, což je důležité před následným LIMIT.

**Příklad a kontrola (NOT_EXECUTED):** Nesmazaná rapid dávka amount=0 bez prostřiku projde tímto WHERE; množství není součástí jeho podmínky.


<a id="symbol-8a83ecb70260d9d4"></a>
## `InsulinDoseDao.watchPosledniRychleDavky.@orderBy:1`

**ID:** `SYMBOL-8a83ecb70260d9d4` · **Zdroj:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:857–857`.

**Callback v příslušném místě volání:**

```dart
(t) => OrderingTerm.desc(t.timestamp)
```

**Účel:** Určí sestupné pořadí podle času dávky.

**Vstupy:** Drift alias t tabulky.

**Výsledek:** OrderingTerm.desc(t.timestamp) uvnitř orderBy seznamu.

**Postup:** Řadicí callback vrátí sestupný timestamp.

**Účinky:** Pouze konstrukce ORDER BY.

**Chyby a meze:** Žádný druhý řadicí klíč a žádná časová nebo účtová podmínka.

**Volající a návaznosti:** orderBy v watchPosledniRychleDavky.

**Čas a souběh:** Řazení před LIMIT 5 vybírá i případné budoucí řádky; nevybírá první nebudoucí řádek globálně.

**Příklad a kontrola (NOT_EXECUTED):** V budoucnu uložený timestamp se řadí před starší časy a může obsadit limit, protože callback nekontroluje současný čas.

