# Korekce: stránka a čekající přiřazení dávky

[Reference](../README.md) · [Vydání a platnost](../../zmeny/vydani.md)

Úplná významová reference obou modulů. [Uživatelský postup](../../uzivatel/korekce.md) a [technické párování](../../technika/korekce-a-pero.md) propojují stav stránky se skutečným záznamem. 65 izolovaných kontrol vykonalo celý původní tokenový modul a potvrzovací helper s výslovnými náhradami periferií. Flutter zobrazení, skutečné preference, NFC a server se nespouštěly. Vlastník: mobilní korekce; platnost podle současného zdrojového snímku, nikoli tvrzení o nasazení této změny.

**Vzhled podle stavu aplikace:** Ve vydaném APK 1.44.0+58 (nainstalováno 6. 11. 2026) už existuje volba Tmavý / Světlý / Podle systému, ale stránka korekce používá barvy zadané přímo v kódu, stejné v obou režimech. V repozitáři, v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 a v novějších, včetně APK 1.46.2+62 nainstalovaného 17. 11. 2026, bere stránka barvy z tématu (commity `01fca8606`). Rámeček léčby hypa (světle modrý) a oranžový rámeček upozornění mají tokeny `SemanticColors.korekceLecbaHypa` a `SemanticColors.korekceUpozorneni` se stejnou hodnotou jako dřív, v obou režimech. Výpočet dávky, vstupy, zaokrouhlení, jednotky, výchozí hodnoty ani texty hodnot se tím nemění; jde jen o vzhled. Repozitář hlídá test [`mobile/test/core/theme/p5c_nula_barev_natvrdo_2026_11_10_test.dart`](../testy/mobil-barvy-z-tematu-rucni-glykemie-metadata-darovani-skener-texty-a-id-aplikace.md#symbol-cea14343a4a14d47) (v `lib/` mimo téma žádné barvy natvrdo kromě zdůvodněných výjimek); tato dokumentace ho nespouštěla a vzhled na telefonu neověřovala.

## `mobile/lib/core/services/korekce_token.dart` — celý modul

<a id="symbol-774a99f6bedb4645"></a>

### `PendingNavrhKlice`

Identita `SYMBOL-774a99f6bedb4645`.

```dart
class PendingNavrhKlice
```

Jmenuje čtyři společné preference čekajícího návrhu: ID, čas přijetí v milisekundách a druh s vlastním ID.

**Účinky, chyby a čas:** Pouze konstanty; vsechny je seznam pro odstranění při změně účtu. Čas i ID sdílí návrh jídla, druh korekce platí jen pro stejné ID.

**Návaznosti a ověření:** KorekceToken, NFC sken a AccountSwitchCleanup; nemá vazbu na skutečné podání inzulinu ani klinickou platnost návrhu.

<a id="symbol-0f41ca26613f34d6"></a>

### `KorekceToken`

Identita `SYMBOL-0f41ca26613f34d6`.

```dart
class KorekceToken
```

Nese ID přijaté korekce a čas stisku, od kterého odvozuje uzavřené okno −2 až +10 minut pro čas dávky v peru.

**Účinky, chyby a čas:** Nemá automatický časovač ani horní stáří při načtení. Konstruktor sám nevaliduje kladnost ID; čas se při čtení preferencí ověřuje zvlášť.

**Návaznosti a ověření:** Používá jej přijetí návrhu a následný import nových dávek. Ověřeno původním modulem s náhradními periferiemi.

<a id="symbol-3cbb56b5a6510866"></a>

### `KorekceToken.new`

Identita `SYMBOL-3cbb56b5a6510866`.

```dart
const KorekceToken({required this.suggestionId, required this.tuknuti})
```

Uloží povinné suggestionId a tuknuti do neměnného nosiče.

**Účinky, chyby a čas:** Const konstruktor bez I/O a další validace; lze vytvořit i syntetický neplatný identifikátor.

**Návaznosti a ověření:** Při načtení nebo v ověření; aktuální serverová revalidace není úlohou tohoto typu.

<a id="symbol-48f9875f62780eec"></a>

### `KorekceToken.oknoOd`

Identita `SYMBOL-48f9875f62780eec`.

```dart
DateTime get oknoOd
```

Vrátí čas ťuknutí minus konstantní dvě minuty.

**Účinky, chyby a čas:** Čistý DateTime výpočet; pracuje s okamžikem, nikoli s časem skenu.

**Návaznosti a ověření:** Dolní hranice výběru; ověřena i mikrosekunda těsně před ní.

<a id="symbol-71c5e6a66095b8f2"></a>

### `KorekceToken.oknoDo`

Identita `SYMBOL-71c5e6a66095b8f2`.

```dart
DateTime get oknoDo
```

Vrátí čas ťuknutí plus konstantních deset minut.

**Účinky, chyby a čas:** Čistý DateTime výpočet, nezaokrouhluje na celé minuty.

**Návaznosti a ověření:** Horní hranice výběru a rozhodnutí o ukončení prázdného čekání.

<a id="symbol-c840ce27d201016b"></a>

### `KorekceToken.vOkne`

Identita `SYMBOL-c840ce27d201016b`.

```dart
/// Čas dávky z pera patří do okna (obě hranice včetně).
  bool vOkne(DateTime casDavky)
```

Určí, zda čas dávky není před oknoOd ani po oknoDo.

**Účinky, chyby a čas:** Čistý boolean, obě hranice zahrnuté. Nezkoumá nynější čas ani shodu množství s návrhem.

**Návaznosti a ověření:** Filtr původních rychlých dávek; rozšířená technická kapitola vymezuje pozdní sken.

<a id="symbol-ddf181196e49a10d"></a>

### `KorekceToken.ulozit`

Identita `SYMBOL-ddf181196e49a10d`.

```dart
/// Uloží token korekce. Pořadí zápisu: druh a jeho id PŘED id návrhu ⇒
  /// přerušený zápis nikdy neudělá z tokenu jídla korekci.
  static Future<void> ulozit(
    SharedPreferences prefs, {
    required int suggestionId,
    required DateTime tuknuti,
  })
```

Postupně zapíše druh, ID druhu, čas ťuknutí a až nakonec sdílené ID návrhu.

**Účinky, chyby a čas:** Čtyři asynchronní zápisy bez transakce. Výjimka se předává volajícímu; návratová boolean hodnota jednotlivých set metod se nekontroluje. Přerušení před změnou ID nerozpozná předchozí jídlo jako novou korekci.

**Návaznosti a ověření:** potvrditKorekci ukládá až po serverovém přijetí. Synteticky ověřeno pořadí, přerušení každého zápisu a samostatně návrat false.

<a id="symbol-f7c3b1b2b73a67f0"></a>

### `KorekceToken.nacti`

Identita `SYMBOL-f7c3b1b2b73a67f0`.

```dart
/// Platný token korekce, nebo `null` (žádný token / token jídla).
  static KorekceToken? nacti(SharedPreferences prefs)
```

Vrátí token jen pro existující ID, druh korekce, stejné druhId a kladný čas v milisekundách.

**Účinky, chyby a čas:** Čte preference a při chybě typu či čtení vrátí null s debug logem. Nevaliduje kladnost ID ani stáří; nevykoná žádný zápis.

**Návaznosti a ověření:** NFC před importem rozliší korekci a starší společnou větev. Null znamená nepřítomnost rozpoznané korekce, ne důkaz žádného návrhu.

<a id="symbol-74025d1f34f35a4c"></a>

### `KorekceToken.zrusit`

Identita `SYMBOL-74025d1f34f35a4c`.

```dart
/// Smaže token — jen když v prefs pořád leží TENTÝŽ návrh [suggestionId]
  /// (⛔ nesmaže novější token jídla). Vrací `true`, když se mazalo.
  static Future<bool> zrusit(SharedPreferences prefs, int suggestionId)
```

Odstraní všechny čtyři klíče, pokud stále odpovídá sdílené ID; při novějším ID smaže pouze starou značku druhu, pokud k rušenému návrhu patří.

**Účinky, chyby a čas:** Vrací true jen při větvi mazání společného tokenu. Čtyři odstraňování nejsou atomická; výjimky propouští. Kontrola ID se provede před await, není databázovým zámkem.

**Návaznosti a ověření:** Tlačítko Zrušit a spotřebování po skenu. Novější token jídla je v běžné postupné cestě zachován; serverový návrh se neruší.

<a id="symbol-d6254461ead6f050"></a>

### `vyberDavkuProKorekci`

Identita `SYMBOL-d6254461ead6f050`.

```dart
/// ⭐ U2-4: PRVNÍ (nejstarší) nová rychlá dávka skenu, jejíž čas v peru je
/// v okně [token]. Prostřiky ([prostrikKlice] = idempotency klíče dávek, které
/// pravidlo pera právě označilo) se nepočítají — prostřik není píchnutí.
/// `null` = v okně nic.
InsulinDose? vyberDavkuProKorekci({
  required KorekceToken token,
  required Iterable<InsulinDose> noveDavky,
  Set<String> prostrikKlice = const <String>{},
})
```

Z nových dávek vybere nejstarší rapid s množstvím nad nulou, časem v okně a klíčem mimo předanou množinu prostřiků; při prázdném výběru null.

**Účinky, chyby a čas:** Vytvoří a seřadí nový seznam, původní kolekci nemění. Nemá filtr konkrétního pera ani porovnání množství s přijatým návrhem. Neoznačený prostřik zůstává kandidátem.

**Návaznosti a ověření:** Volající předává pouze inserted z aktuálního deduplikovaného importu a klíče nových automatických prostřiků. Není to hledání všech historických dávek.

<a id="symbol-ac7fccd19daa2875"></a>

### `vyberDavkuProKorekci.@sort:1`

Identita `SYMBOL-ac7fccd19daa2875`.

```dart
(a, b)
```

Porovná timestamp dvou kandidátů vzestupně.

**Účinky, chyby a čas:** Čistý compareTo; shodný čas nemá druhý identifikátor pro pořadí.

**Návaznosti a ověření:** Volba prvního prvku nového seřazeného seznamu.

<a id="symbol-07e950557127d584"></a>

### `KorekcePrirazeniStav`

Identita `SYMBOL-07e950557127d584`.

```dart
enum KorekcePrirazeniStav
```

Rozlišuje přiřazeno, čekáme a okno prošlo.

**Účinky, chyby a čas:** Výčtový typ neobsahuje stav síťové chyby ani nezapsaného odkazu. prirazeno může vzniknout i při DAO výsledku nula.

**Návaznosti a ověření:** NFC hláška mapuje první a třetí stav, při čekání mlčí. Popsané omezení je důležité pro interpretaci úspěchu.

<a id="symbol-f76cd8e30f80c326"></a>

### `KorekcePrirazeni`

Identita `SYMBOL-f76cd8e30f80c326`.

```dart
class KorekcePrirazeni
```

Přenáší stav, volitelnou vybranou dávku a volitelný token do hlášky po skenu.

**Účinky, chyby a čas:** Neměnný nosič; nevyžaduje dávku při prirazeno konstrukční validací.

**Návaznosti a ověření:** Producent priraditKorekciPoSkenu a spotřebitel _korekceHlaska; žádná samostatná synchronizace.

<a id="symbol-788afe6cde847b31"></a>

### `KorekcePrirazeni.new`

Identita `SYMBOL-788afe6cde847b31`.

```dart
const KorekcePrirazeni(this.stav, {this.davka, this.token})
```

Vytvoří výsledek s povinným stavem a volitelnými davka/token.

**Účinky, chyby a čas:** Const konstruktor bez I/O, nezaručuje konzistenci kombinace polí.

**Návaznosti a ověření:** Hlásící helper se proto zvlášť chrání proti chybějící dávce či tokenu.

<a id="symbol-585732a15c089c37"></a>

### `priraditKorekciPoSkenu`

Identita `SYMBOL-585732a15c089c37`.

```dart
/// ⭐ U2-4: po skenu pera přiřadí čekající korekci PRVNÍ dávce v okně.
///
/// * Odkaz na návrh (`bolus_suggestion_id`) se zapíše na řádek dávky, který
///   ještě neodešel (sync se spouští až po téhle funkci).
/// * Token se spotřebuje hned (⛔ druhá dávka v okně už nic nedostane).
/// * „Skutečně podáno" = JEN množství přiřazené dávky; odesílá se na pozadí
///   (⛔ nečeká se na síť, ať se nezdrží sync).
Future<KorekcePrirazeni> priraditKorekciPoSkenu({
  required SharedPreferences prefs,
  required KorekceToken token,
  required InsulinDoseDao dao,
  required List<InsulinDose> noveDavky,
  required PotvrditPodano potvrdit,
  Set<String> prostrikKlice = const <String>{},
  DateTime? ted,
})
```

Vybere dávku, pokusí se k novému místnímu řádku dopsat návrh, spotřebuje token a spustí druhé potvrzení skutečného množství na pozadí.

**Účinky, chyby a čas:** Nečeká na síť. Bez kandidáta a při nynějším čase přísně za koncem okna ruší čekání; přesně na hranici ještě čeká. Kandidát se přiřadí i při pozdním skenu. DAO výjimka propaguje; nulový počet změn jen loguje a dále vrátí prirazeno. Chyba potvrzení se pouze loguje.

**Návaznosti a ověření:** NFC volá po importu/prostřicích a před svým spuštěním synchronizace. Toto pořadí samo nezastavuje jiné souběžné synchronizace. Izolované kontroly neprovádějí skutečný Drift ani HTTP.

<a id="symbol-97bfdc0d06ee1d0d"></a>

### `priraditKorekciPoSkenu.@callback:1`

Identita `SYMBOL-97bfdc0d06ee1d0d`.

```dart
()
```

Zavolá potvrdit se suggestionId a množstvím jediné vybrané dávky.

**Účinky, chyby a čas:** Future.sync zachytí také synchronní výjimku callbacku a sjednotí ji s asynchronní chybou.

**Návaznosti a ověření:** Nesměšuje součet celého skenu s množstvím korekce; obě chybové formy ověřeny.

<a id="symbol-cd39b97b0d150659"></a>

### `priraditKorekciPoSkenu.@catchError:1`

Identita `SYMBOL-cd39b97b0d150659`.

```dart
(Object e)
```

Zapíše selhání druhého potvrzení do debug logu.

**Účinky, chyby a čas:** Neobnoví token, nevytvoří vlastní trvalou frontu, nezmění již vrácený stav a nezobrazí hlášku uživateli.

**Návaznosti a ověření:** Týká se tohoto doplňujícího potvrzení; běžný sync vložené dávky má oddělenou cestu.

## `mobile/lib/presentation/pages/korekce/korekce_page.dart` — celý modul

<a id="symbol-2c20d619f146f3b1"></a>

### `KorekceTlacitko`

Identita `SYMBOL-2c20d619f146f3b1`.

```dart
class KorekceTlacitko
```

Vstupní tlačítko kalkulačky korekce pro vložení do přehledu.

**Účinky, chyby a čas:** Widget s volitelným margin, bez výpočtu nebo zápisu.

**Návaznosti a ověření:** Otevírá pojmenovanou route korekce; registrace a alternativní vstup přes + jsou popsány v návodu.

<a id="symbol-b307b74c5b30ea16"></a>

### `KorekceTlacitko.new`

Identita `SYMBOL-b307b74c5b30ea16`.

```dart
const KorekceTlacitko({
    super.key,
    this.margin = EdgeInsets.zero,
  })
```

Vytvoří tlačítko s volitelným klíčem a vnějším odsazením, výchozí nula.

**Účinky, chyby a čas:** Const konstruktor; žádné účinky mimo konfiguraci widgetu.

**Návaznosti a ověření:** Ovlivňuje rozvržení místa, kde je tlačítko vloženo.

<a id="symbol-a5eec4597755e998"></a>

### `KorekceTlacitko.build`

Identita `SYMBOL-a5eec4597755e998`.

```dart
@override
  Widget build(BuildContext context)
```

Sestaví kompaktní obrysové tlačítko s ikonou a lokalizovaným popiskem i tooltipem.

**Účinky, chyby a čas:** Čte lokalizaci; stisk mění navigaci. Statický rozbor, bez měření přístupnosti na zařízení.

**Návaznosti a ověření:** Text, tooltip, minimální výška 32 a šířka od obsahu; nevyvolává přímo API.

<a id="symbol-faea93721a2fff6e"></a>

### `KorekceTlacitko.build.@onPressed:1`

Identita `SYMBOL-faea93721a2fff6e`.

```dart
()
```

Po stisku otevře route korekce pomocí pushNamed.

**Účinky, chyby a čas:** Navigační účinek; předchozí stránka zůstává na zásobníku.

**Návaznosti a ověření:** Inicializaci kalkulačky provádí cílová KorekcePage.

<a id="symbol-fcbeb2fe549c7b85"></a>

### `KorekcePage`

Identita `SYMBOL-fcbeb2fe549c7b85`.

```dart
class KorekcePage
```

Stránka samostatné korekce s vlastním správcem stavu a horním nadpisem.

**Účinky, chyby a čas:** Při vytvoření správce nejprve nejvýše 3 s čeká na převod fronty Syai do místní DB (`SyaiDoDb.predVstupemDavky`, ZK-6), potom začne čtení vstupů a požadavek na výpočet; samotná stránka nepodává inzulin.

**Návaznosti a ověření:** Cubit bere API a místní DAO ze sdíleného registru závislostí.

<a id="symbol-f4ee1b656f05709a"></a>

### `KorekcePage.new`

Identita `SYMBOL-f4ee1b656f05709a`.

```dart
const KorekcePage({super.key})
```

Vytvoří bezstavovou stránku s volitelným klíčem.

**Účinky, chyby a čas:** Const konstruktor bez I/O.

**Návaznosti a ověření:** Vlastní výpočet se rozbíhá až v provider create.

<a id="symbol-e09825fd7d1831e7"></a>

### `KorekcePage.build`

Identita `SYMBOL-e09825fd7d1831e7`.

```dart
@override
  Widget build(BuildContext context)
```

Vytvoří BlocProvider a Scaffold s SafeArea a lokalizovaným názvem.

**Účinky, chyby a čas:** Životní cyklus správce vlastní provider; načítání spouští create. Nesdílí automaticky rozepsaný stav karty jídla.

**Návaznosti a ověření:** Tělo tvoří KorekceObsah; staticky ověřeno bez spuštění Flutter.

<a id="symbol-cfefef8921a547ea"></a>

### `KorekcePage.build.@create:1`

Identita `SYMBOL-cfefef8921a547ea`.

```dart
(_)
```

Sestaví BolusCalculatorCubit z API, glucoseDao a insulinDao a vrátí ho; `loadKorekce` zavolá až po `SyaiDoDb.predVstupemDavky` (ZK-6) a jen tehdy, když Cubit mezitím nebyl zavřen.

**Účinky, chyby a čas:** Převod fronty Syai může před načtením vstupů zapsat do DB novější glykémii, která pak do výpočtu vstoupí. Po 3 s nebo při chybě se pokračuje s tím, co v DB je (převod nehází). Vzorec výpočtu se nemění. Na tomto místě nečeká na výsledek (`unawaited`).

**Návaznosti a ověření:** Správce hlásí stavy pro spinner, výsledek, konflikt a chyby.

<a id="symbol-4aadeab46ee5f215"></a>

### `KorekceObsah`

Identita `SYMBOL-4aadeab46ee5f215`.

```dart
class KorekceObsah
```

Vykresluje obrazovku podle stavu kalkulačky.

**Účinky, chyby a čas:** Nemá vlastní uložený klinický údaj; obnovuje se prostřednictvím BlocBuilder.

**Návaznosti a ověření:** Veřejný widget umožňuje oddělené testování se zadaným správcem; zde pouze čtení UI.

<a id="symbol-6c34ef445586d2be"></a>

### `KorekceObsah.new`

Identita `SYMBOL-6c34ef445586d2be`.

```dart
const KorekceObsah({super.key})
```

Vytvoří kontejner obsahu s volitelným klíčem.

**Účinky, chyby a čas:** Const konstruktor bez účinků.

**Návaznosti a ověření:** Vyžaduje nadřazený BlocProvider.

<a id="symbol-69a335ffcb2b1856"></a>

### `KorekceObsah.build`

Identita `SYMBOL-69a335ffcb2b1856`.

```dart
@override
  Widget build(BuildContext context)
```

Připojí posluchač BolusCalcState a deleguje vytvoření konkrétní větve.

**Účinky, chyby a čas:** Čte reaktivní stav; vlastní síť nebo zápis nespouští.

**Návaznosti a ověření:** Vnitřní builder určuje také zákaz návratu během potvrzování.

<a id="symbol-991dab8cb4dc0230"></a>

### `KorekceObsah.build.@builder:1`

Identita `SYMBOL-991dab8cb4dc0230`.

```dart
(context, state)
```

Mapuje initial/loading na spinner, ready na návrh, eatCarbs na hypo, staleCGM/IOB/noData/error na konkrétní vysvětlení a konflikt na volbu zdroje.

**Účinky, chyby a čas:** PopScope zakáže opuštění jen pro ready s potvrzuji=true. Scroll obsah zachová použití na menším prostoru; nevymýšlí nulu při absenci dat.

**Návaznosti a ověření:** Podrobné významy a dostupné akce popisuje uživatelský návod Korekce bez jídla.

<a id="symbol-dcffc3379fc56f94"></a>
### `_u`

**ID:** `SYMBOL-dcffc3379fc56f94` · **Zdroj:** `mobile/lib/presentation/pages/korekce/korekce_page.dart:162–162`. Statické čtení 29. 10. 2026; současné tělo nebylo spuštěno.

Signatura: `String _u(BuildContext context, double x)`

**Účel:** Převede hodnotu na číselný text pro obrazovku Korekce podle jazyka v kontextu.

**Vstupy a předpoklady:** BuildContext a double x; jednotku i okolní překlad doplňuje volající.

**Výstup:** String z mmolUi s jedním desetinným místem.

**Postup:** Deleguje mmolUi(context,x); ten vybere locale.languageCode nebo en a použije mmolText.

**Vedlejší účinky:** Čte lokalizaci přes Flutter kontext, sám nic neukládá.

**Chyby a meze:** Nemění předané číslo, jednotku ani dávku. Nemá vlastní kontrolu konečnosti, fyziologického rozsahu či čerstvosti a nepřevádí mg/dL na mmol/L. Chyby kontextu či delegace sám nezachytává.

**Souvislosti a skuteční volající:** Korekce: aktuální glykémie/cíl, hlavní dávka, zmírnění korekce, potvrzovací tlačítko a konflikt CGM/glukometr.

**Čas a souběh:** Synchronní návrat bez hodin, čekání nebo vlastního sdíleného stavu; žádná nová runtime zkouška.

[Číselné zobrazení a příklady](../../technika/zobrazeni-cisel.md) · [Evidence vydání](../../zmeny/vydani.md).

<a id="symbol-344c77687b8b7cb1"></a>

### `potvrditKorekci`

Identita `SYMBOL-344c77687b8b7cb1`.

```dart
/// ⭐ B10 (NOC-OTAZKY B15): potvrzení korekce přes stávající `/confirm`
/// (revalidace v `confirmDose`) + `pending_bolus_suggestion_*` — dávka
/// z pera / ruční zápis se pak spáruje s návrhem (M18 „skutečně podáno").
/// [stranaPlati] = stránka je pořád otevřená; jinak se ⛔ nic nezapíše.
///
/// ⭐ U2-4 (7. 10. 2026): token nese druh `korekce` a čas ŤUKNUTÍ
/// ([tuknuti], výchozí = začátek volání) ⇒ sken pera přiřadí PRVNÍ dávku
/// v okně [ťuknutí − 2 min; ťuknutí + 10 min] podle času v peru
/// (`core/services/korekce_token.dart`). Ruční zápis páruje jako dřív.
/// [zapamatovano] = token se opravdu uložil (jinak stránka otevře ruční
/// zápis jako dřív — DK11, nic nezmizí).
Future<({BolusSuggestionResponse odpoved, bool zapamatovano})?>
    potvrditKorekci(
  BolusCalculatorCubit cubit, {
  required bool Function() stranaPlati,
  Future<SharedPreferences> Function() nactiPrefs =
      SharedPreferences.getInstance,
  DateTime? tuknuti,
})
```

Zachytí čas ťuknutí, počká na confirmDose a při platné stránce uloží token; vrátí přijatou odpověď a příznak zapamatovano, nebo null.

**Účinky, chyby a čas:** Kontroluje otevřený Cubit/stránku po serveru, po získání prefs a po zápisu. Výjimka uložení vede k false a ručnímu zápisu, nikoli k odvolání serverového přijetí. Boolean false z jednotlivých set metod neověřuje.

**Návaznosti a ověření:** Původní tělo vykonáno s náhradním Cubitem/prefs. Výpočet a serverová revalidace samotného confirmDose jsou mimo rozsah těchto 65 kontrol.

<a id="symbol-0f5f63483aa5d5ab"></a>

### `korekceZapamatovanoSnackBar`

Identita `SYMBOL-0f5f63483aa5d5ab`.

```dart
/// ⭐ U2-4: hláška po „Dám si" — „Zapamatováno …" + „Zrušit" (zruší jen
/// párování s dávkou z pera; přijatý návrh na serveru zůstává).
SnackBar korekceZapamatovanoSnackBar(
  AppLocalizations l10n, {
  required int suggestionId,
  Future<SharedPreferences> Function() nactiPrefs =
      SharedPreferences.getInstance,
})
```

Vytvoří osmivteřinovou hlášku Zapamatováno s akcí Zrušit pro konkrétní ID návrhu.

**Účinky, chyby a čas:** Tvorba UI sama nic nemaže; akce ruší pouze místní čekající token. Neodesílá serverovou změnu.

**Návaznosti a ověření:** _Navrh._prijmout zobrazí přes předem získaný messenger po zavření stránky. Nepřítomný messenger znamená, že hláška nevznikne.

<a id="symbol-73450cdeff18e3bb"></a>

### `korekceZapamatovanoSnackBar.@onPressed:1`

Identita `SYMBOL-73450cdeff18e3bb`.

```dart
()
```

Po Zrušit načte preference a odstraní odpovídající čekání.

**Účinky, chyby a čas:** Výjimku pouze zapíše do logu; nenásleduje zvláštní potvrzení smazání ani odvolání serverového návrhu.

**Návaznosti a ověření:** KorekceToken.zrusit chrání běžnou postupnou cestu proti smazání novějšího tokenu jídla.

<a id="symbol-8428c7b14fe815d0"></a>

### `_Navrh`

Identita `SYMBOL-8428c7b14fe815d0`.

```dart
class _Navrh
```

Zobrazí připravený výsledek korekce a umožní přijetí či zavření.

**Účinky, chyby a čas:** Čte BolusCalcReady a předané serverové výklady; nemá vlastní dávkový vzorec.

**Návaznosti a ověření:** Skládá IOB limit, Na pero, upozornění, zdroj glykémie, poslední bolus, varování o dávkách v karanténě a rozpad do jedné obrazovky.

<a id="symbol-32e22df9b34d1f76"></a>

### `_Navrh.new`

Identita `SYMBOL-32e22df9b34d1f76`.

```dart
const _Navrh({required this.state})
```

Přijme povinný ready state pro zobrazení.

**Účinky, chyby a čas:** Const konstruktor bez I/O.

**Návaznosti a ověření:** Bez ready state se používá jiná větev KorekceObsah.

<a id="symbol-4c192fd1395d34e5"></a>

### `_Navrh.build`

Identita `SYMBOL-4c192fd1395d34e5`.

```dart
@override
  Widget build(BuildContext context)
```

Sestaví glykémii/cíl, řádek zdroje glykémie (`ZdrojGlykemieKartyDavky`), poslední bolus (`PosledniBolusRadek`), varování o neznámé dávce z pera a o dávkách v karanténě (`KarantenaDavkyIobVarovani`), dávku, důvod nuly, rozpad, zdroj ISF, stropy a upozornění; přijetí zobrazí jen pro stav davka s kladným návrhem.

**Účinky, chyby a čas:** Chybějící suggestedDose převádí lokálně na 0; abs(dávka)<0,05 vypíše 0 U. Na pero zobrazí jen při shodě s editedDose. V současném kódu (je i ve vydaném APK 1.44.0+58, [evidence vydání](../../zmeny/vydani.md#nasazeni-run8-20261106)) prochází věta serveru o důvodu nuly, vysvětlení a text rozpadu `desetinnaCarkaVTextuUi` a čísla glykémie, cíle a dávky formátuje `_u(context, …)`: mimo en se zobrazí s desetinnou čárkou, dávka ani text serveru se nemění. Zdroj glykémie, poslední bolus a varování jsou jen text; do výpočtu nevstupují. Rozpad vyžaduje všechny čtyři údaje; zmírnění při rozdílu alespoň 0,05. Opakované varování ze stropového boxu potlačí. V potvrzování zakáže obě tlačítka.

**Návaznosti a ověření:** Má podrobnou společnou medicínskou kartu; UI není důkaz klinické správnosti. Pravidlo skrytí není dodatečným dávkovým limitem.

<a id="symbol-94451a24da9f1183"></a>

### `_Navrh.build.@callback:1`

Identita `SYMBOL-94451a24da9f1183`.

```dart
()
```

Předá stisk přijetí do _prijmout, pouze když potvrzování právě neběží.

**Účinky, chyby a čas:** Navigace a uložení následují až v asynchronním handleru.

**Návaznosti a ověření:** Text tlačítka používá editedDose, zatímco velké číslo suggestedDose.

<a id="symbol-9b0b30d66bb07475"></a>

### `_Navrh.build.@callback:2`

Identita `SYMBOL-9b0b30d66bb07475`.

```dart
()
```

Zavře stránku přes context.pop.

**Účinky, chyby a čas:** Nevytvoří záznam dávky, token ani serverové odvolání.

**Návaznosti a ověření:** Během potvrzování je tento callback nahrazen null.

<a id="symbol-876b5f0989d0947f"></a>

### `_Navrh._prijmout`

Identita `SYMBOL-876b5f0989d0947f`.

```dart
/// Potvrzení přes stávající `/confirm` (NOC-OTAZKY B15) + `pending_*`
  /// (párování dávky z pera s návrhem).
  ///
  /// ⭐ U2-4 (majitel 4. 10. 2026): stránka se ZAVŘE a ukáže „Zapamatováno …
  /// Zrušit" — dřív `pushReplacementNamed('insulin-entry')` (ruční zápis).
  /// Bez pera jde korekce zapsat ručně jako dřív (zápis dávky páruje token).
  /// Když se token neuložil, otevře se ruční zápis jako dřív (DK11).
  Future<void> _prijmout(BuildContext context)
```

Zachytí čas, route, Cubit, lokalizaci a messenger; vyčká potvrzení a zvolí odchod s hláškou nebo náhradní ruční zápis.

**Účinky, chyby a čas:** Null/neplatný context ukončí akci. Zapamatovano=false či chybějící ID přesměruje na insulin-entry, jinak pop a snackbar. Na skutečný import dávky nečeká.

**Návaznosti a ověření:** Staticky přečtená celá navigační větev; pomocník potvrzení skutečně ověřen, widget a router nikoli vykonány.

<a id="symbol-012a18cac5dc6bde"></a>

### `_Navrh._prijmout.@stranaPlati:1`

Identita `SYMBOL-012a18cac5dc6bde`.

```dart
()
```

Určí, zda je kontext připojený a route stále aktuální.

**Účinky, chyby a čas:** Čisté čtení stavu Flutter; při chybějící route false.

**Návaznosti a ověření:** Předává se potvrditKorekci a kontroluje se opakovaně přes async hranice.

<a id="symbol-42c7dc6902515c1b"></a>

### `_StropBox`

Identita `SYMBOL-42c7dc6902515c1b`.

```dart
class _StropBox
```

Zvýrazní varování omezení aktivního inzulinu a volitelné odkrytí mezivýsledku.

**Účinky, chyby a čas:** Nezruší limit, přepíná pouze viditelnost vysvětlení. Text varování i detailu zobrazí přes `desetinnaCarkaVTextuUi` (mimo en desetinná čárka).

**Návaznosti a ověření:** Vstupem IobStrop a aktuální odkryto z Cubitu.

<a id="symbol-ed461815fb292dca"></a>

### `_StropBox.new`

Identita `SYMBOL-ed461815fb292dca`.

```dart
const _StropBox({required this.strop, required this.odkryto})
```

Uloží povinný limit a stav odkrytí.

**Účinky, chyby a čas:** Const konfigurace bez I/O.

**Návaznosti a ověření:** Pouze pro neprázdný serverový objekt stropu.

<a id="symbol-59ebbf7ef7589228"></a>

### `_StropBox.build`

Identita `SYMBOL-59ebbf7ef7589228`.

```dart
@override
  Widget build(BuildContext context)
```

Vykreslí varovani a při dostupném textOdkryti také tlačítko a případně detail.

**Účinky, chyby a čas:** Pokud detail chybí, není co odkrývat. Ikona a popisek se mění podle odkryto; čísla nepřepočítává. V současném kódu repozitáře zobrazí varování i detail přes `desetinnaCarkaVTextuUi` (mimo en desetinná čárka).

**Návaznosti a ověření:** Používá sdílený oranžový _Box; význam omezení odkazuje na pravidlo IOB.

<a id="symbol-382055c4544fe498"></a>

### `_StropBox.build.@onPressed:1`

Identita `SYMBOL-382055c4544fe498`.

```dart
()
```

Zavolá Cubit.prepnoutStropOdkryt.

**Účinky, chyby a čas:** Mění místní stav zobrazení, žádný serverový parametr.

**Návaznosti a ověření:** Následující překreslení ukáže nebo skryje text.

<a id="symbol-e94f71a7747e84af"></a>

### `_zachranaTextCs`

Identita `SYMBOL-e94f71a7747e84af`.

```dart
/// Záložní český text upozornění na léčbu hypa (stejný jako app_cs.arb),
/// když v kontextu nejsou lokalizace.
String _zachranaTextCs(int minuty)
```

Vrátí český text upozornění na dřívější léčbu hypoglykémie se zadanými minutami.

**Účinky, chyby a čas:** Čistá textová interpolace, bez validace minut a bez přepočtu dávky.

**Návaznosti a ověření:** Záloha pouze při chybějícím lokalizačním kontextu; nejde o nový odborný závěr dokumentace.

<a id="symbol-82e6aec0780918ba"></a>

### `_ZachranaBox`

Identita `SYMBOL-82e6aec0780918ba`.

```dart
class _ZachranaBox
```

Zvýrazní záznam nedávné léčby hypoglykémie před výsledkem korekce.

**Účinky, chyby a čas:** Informativní modrý box; žádný účinek na číslo návrhu.

**Návaznosti a ověření:** Vstupní minuty pocházejí z ready state, nikoli z vlastního dotazu widgetu.

<a id="symbol-fdd03f72e42d932b"></a>

### `_ZachranaBox.new`

Identita `SYMBOL-fdd03f72e42d932b`.

```dart
const _ZachranaBox({required this.minuty})
```

Přijme povinný počet minut od záznamu rescue.

**Účinky, chyby a čas:** Const konstruktor bez kontroly rozsahu.

**Návaznosti a ověření:** Nenulový údaj vybírá nadřazený _Navrh.

<a id="symbol-d16860ca333e7cf7"></a>

### `_ZachranaBox.build`

Identita `SYMBOL-d16860ca333e7cf7`.

```dart
@override
  Widget build(BuildContext context)
```

Použije lokalizovaný disclaimer nebo českou zálohu a vykreslí jej s ikonou náplasti.

**Účinky, chyby a čas:** Čte téma/text; bez I/O. Barvu doplňuje výslovné znění, informace tedy není jen barevná.

**Návaznosti a ověření:** Statický výklad, skutečná čitelnost při zvětšeném písmu čeká na UI kontrolu.

<a id="symbol-ecbd3e08ebd7fbf7"></a>

### `_Box`

Identita `SYMBOL-ecbd3e08ebd7fbf7`.

```dart
class _Box
```

Společný oranžový kontejner varování s povinným textem a volitelným obsahem.

**Účinky, chyby a čas:** Pouze vzhled bez klinické klasifikace či ukládání.

**Návaznosti a ověření:** Používá se pro strop, omezení dávky i hypo větev.

<a id="symbol-a3a9fd41b91b2a2c"></a>

### `_Box.new`

Identita `SYMBOL-a3a9fd41b91b2a2c`.

```dart
const _Box({super.key, required this.text, this.child})
```

Uloží text, volitelný child a klíč.

**Účinky, chyby a čas:** Const konstruktor; žádný výběr významu barvy.

**Návaznosti a ověření:** Význam textu určuje volající větev.

<a id="symbol-c3a2368caa68e6f7"></a>

### `_Box.build`

Identita `SYMBOL-c3a2368caa68e6f7`.

```dart
@override
  Widget build(BuildContext context)
```

Vykreslí tučný text a připojí child, pokud existuje.

**Účinky, chyby a čas:** Pouze rozvržení, oranžový rám a pozadí; nefiltruje prázdný text.

**Návaznosti a ověření:** Výklad příslušné výstrahy je u producenta dat.

<a id="symbol-10636dc41de34cd5"></a>

### `_Hypo`

Identita `SYMBOL-10636dc41de34cd5`.

```dart
class _Hypo
```

Zobrazí stav, kdy server namísto inzulinového návrhu vrátil informaci k sacharidům.

**Účinky, chyby a čas:** Nemá tlačítko přijetí inzulinu ani automatický záznam příjmu sacharidů.

**Návaznosti a ověření:** BolusCalcEatCarbs z nadřazené stavové větve.

<a id="symbol-4651c129954e48c9"></a>

### `_Hypo.new`

Identita `SYMBOL-4651c129954e48c9`.

```dart
const _Hypo({required this.state})
```

Přijme povinný BolusCalcEatCarbs.

**Účinky, chyby a čas:** Const konstruktor bez I/O.

**Návaznosti a ověření:** Hodnotu doporučených gramů dodal server.

<a id="symbol-73cabc15fbeda8f1"></a>

### `_Hypo.build`

Identita `SYMBOL-73cabc15fbeda8f1`.

```dart
@override
  Widget build(BuildContext context)
```

Vloží recommendedCarbsG do lokalizovaného textu, případný neprázdný důvod a tlačítko Zavřít.

**Účinky, chyby a čas:** Pouze zobrazení; kontrola prázdného důvodu vynechá prázdný řádek.

**Návaznosti a ověření:** Dokumentace vysvětluje tento softwarový stav, nepředepisuje vlastní léčbu.

<a id="symbol-eb3aa265c9954c24"></a>

### `_Hypo.build.@onPressed:1`

Identita `SYMBOL-eb3aa265c9954c24`.

```dart
()
```

Zavře hypo větev stránky.

**Účinky, chyby a čas:** Nevytvoří rescue záznam.

**Návaznosti a ověření:** Skutečný příjem se eviduje v samostatném postupu.

<a id="symbol-3a114dfd8a813a11"></a>

### `_Nevim`

Identita `SYMBOL-3a114dfd8a813a11`.

```dart
class _Nevim
```

Zobrazí nemožnost návrhu, volitelný detail a akce pro nové načtení nebo ruční glykémii.

**Účinky, chyby a čas:** Chybějící výsledek nezobrazuje jako nulu; vždy zachovává vysvětlující text.

**Návaznosti a ověření:** Používají jej stale CGM, nesladěný IOB, noData a chyba.

<a id="symbol-89bfca352fae5133"></a>

### `_Nevim.new`

Identita `SYMBOL-89bfca352fae5133`.

```dart
const _Nevim({
    super.key,
    required this.text,
    this.detail,
    this.zadatGlykemii = false,
  })
```

Přijme text, volitelný detail a přepínač zadatGlykemii s výchozím false.

**Účinky, chyby a čas:** Const nosič konfigurace, bez I/O.

**Návaznosti a ověření:** Přepínač zapíná pouze explicitní stale CGM větev.

<a id="symbol-a77df1451c6ed611"></a>

### `_Nevim.build`

Identita `SYMBOL-a77df1451c6ed611`.

```dart
@override
  Widget build(BuildContext context)
```

Vykreslí vysvětlení, případný detail, volitelný vstup glukometru a vždy Spočítat znovu.

**Účinky, chyby a čas:** Stisk nového výpočtu volá loadKorekce; otevření ručního formuláře samo hodnotu nevytvoří.

**Návaznosti a ověření:** Čte Cubit z kontextu; výjimky síťového výpočtu zpracovává správce stavu.

<a id="symbol-a4214feb60e01ffa"></a>

### `_Nevim.build.@onPressed:1`

Identita `SYMBOL-a4214feb60e01ffa`.

```dart
()
```

Otevře pojmenovanou stránku manual-glucose.

**Účinky, chyby a čas:** Navigace bez zápisu glykémie.

**Návaznosti a ověření:** Po záznamu je k dispozici opětovné načtení výpočtu.

<a id="symbol-b3fc822947b3d9c5"></a>

### `_Konflikt`

Identita `SYMBOL-b3fc822947b3d9c5`.

```dart
class _Konflikt
```

Zobrazí nesoulad CGM a glukometru a umožní určit vstup pro výpočet.

**Účinky, chyby a čas:** Neprovádí sám detekci konfliktu ani trvalou změnu priorit zdrojů.

**Návaznosti a ověření:** Povinný BolusCalcGlukometrKonflikt již obsahuje obě hodnoty.

<a id="symbol-107a028020b10fde"></a>

### `_Konflikt.new`

Identita `SYMBOL-107a028020b10fde`.

```dart
const _Konflikt({required this.state})
```

Přijme stav konfliktu se dvěma glykémiemi.

**Účinky, chyby a čas:** Const konstruktor bez účinků.

**Návaznosti a ověření:** Používá jej stavový přepínač KorekceObsah.

<a id="symbol-cbff4c1adeb605ef"></a>

### `_Konflikt.build`

Identita `SYMBOL-cbff4c1adeb605ef`.

```dart
@override
  Widget build(BuildContext context)
```

Zobrazí obě hodnoty na jedno desetinné místo a volby Ze senzoru / Z glukometru.

**Účinky, chyby a čas:** Výběr předává správci; samo nevytváří dávku ani nové měření.

**Návaznosti a ověření:** Prahy vzniku konfliktu patří do společného rozhodování o vstupu, ne do tohoto rendereru.

<a id="symbol-43ba04e0a621766f"></a>

### `_Konflikt.build.@onPressed:1`

Identita `SYMBOL-43ba04e0a621766f`.

```dart
()
```

Předá Cubitu volbu cgm.

**Účinky, chyby a čas:** Vyvolá navazující zpracování vybraného zdroje.

**Návaznosti a ověření:** Pouze pro aktuální konflikt podle životního cyklu správce.

<a id="symbol-edc7fec4c65e8801"></a>

### `_Konflikt.build.@onPressed:2`

Identita `SYMBOL-edc7fec4c65e8801`.

```dart
()
```

Předá Cubitu volbu glukometr.

**Účinky, chyby a čas:** Vyvolá navazující zpracování, nesyntetizuje trend glukometru.

**Návaznosti a ověření:** Příslušné upozornění na chybějící trend se zobrazuje u výsledku.
