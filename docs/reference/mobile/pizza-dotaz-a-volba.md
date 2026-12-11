# Otázka k pizza dávce a detailová volba: úplná reference

[Souvislosti a postupy](../../technika/prehled-dotazy-a-varovani.md) · [Přehled](../../uzivatel/prehled.md)

Celý zdroj `mobile/lib/presentation/widgets/pizza_davka_dotaz_karta.dart`, SHA-256 `d216408e19eba402448005cbd631abb9d73e010df61f5f9f8a42ba6592402d8b`. 35 vlastních definic; pasivní AST a individuální čtení. V současném kódu repozitáře (úprava `0e3e13f3d`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)) má soubor SHA-256 `2b3d9d48910f0ce4798eead1964b3e5251914c529a520476c8314ecdc66c7d10`; od popsaného snímku se liší jen importem `mmol_text.dart` a formátem množství v `_PizzaDavkaDotazKartaState.build`. Nejde o provedený telefonní test. Zdrojový rozsah může zahrnovat připojený komentář; prototyp níže je čistá deklarace.

<a id="symbol-70a4f131be8766c0"></a>
## `PizzaDavkaDotazKarta`

**ID:** `SYMBOL-70a4f131be8766c0`. **Zdroj:** řádky 11–39.

```dart
class PizzaDavkaDotazKarta extends StatefulWidget
```

**Účel:** Představuje otázku k již zapsané dávce a její místní odložení nebo přímou serverovou odpověď.

**Vstupy a typy:** Widget přijímá key a margin; sdílený clientOverride je volitelný testovací klient.

**Výsledek:** StatefulWidget, jehož stav ukáže nejvýše jeden neodložený PizzaDotaz.

**Postup a větve:** createState vytváří vlastní stav; ten používá ObnovaPrehleduMixin a klienta API. Server vybírá vhodné dávky, widget z jeho pořadí bere první zbývající.

**Vedlejší účinky:** Sama deklarace nic nečte ani nezapisuje; její stav čte API a preference a při akcích je mění.

**Chyby a meze:** Prázdná karta nerozlišuje úvodní načítání, žádný dotaz a část chyb; pozdější chyba může ponechat starý dotaz.

**Volající a návaznosti:** DashboardPage vkládá konstantní kartu pod hlavními údaji, s margin bottom 12 a klíčem b8_pizza_davka_dotaz.

**Čas a souběh:** Od 25.10 má sdílenou obnovu po pozadí. Nemá vlastní periodický časovač ani výpočet IOB.

<a id="symbol-ef804e1049ad960f"></a>
## `PizzaDavkaDotazKarta.new`

**ID:** `SYMBOL-ef804e1049ad960f`. **Zdroj:** řádky 26–26.

```dart
const PizzaDavkaDotazKarta({super.key, this.margin = EdgeInsets.zero})
```

**Účel:** Uloží konfiguraci obalu otázky.

**Vstupy a typy:** super.key a EdgeInsetsGeometry margin s výchozím EdgeInsets.zero.

**Výsledek:** Konstantní PizzaDavkaDotazKarta.

**Postup a větve:** Předá key rodiči a přiřadí margin; síť ani stav nevytváří.

**Vedlejší účinky:** Žádné vlastní I/O.

**Chyby a meze:** Nekontroluje serverová data, lokalizace ani dostupnost klienta.

**Volající a návaznosti:** DashboardPage při sestavení Přehledu.

**Čas a souběh:** Stejná const instance může při buildu rodiče zachovat stávající State bez didUpdateWidget.

<a id="symbol-2955c6116f5645dd"></a>
## `PizzaDavkaDotazKarta.createState`

**ID:** `SYMBOL-2955c6116f5645dd`. **Zdroj:** řádky 37–38.

```dart
State<PizzaDavkaDotazKarta> createState()
```

**Účel:** Připojí ke kartě nový vlastní stav.

**Vstupy a typy:** Implicitní instance PizzaDavkaDotazKarta.

**Výsledek:** State\<PizzaDavkaDotazKarta> tvořený _PizzaDavkaDotazKartaState.

**Postup a větve:** Vrátí nový stav s nullable dotazem a příznakem ukládání false.

**Vedlejší účinky:** Vytvoření objektu; vlastní síť začne až v initState.

**Chyby a meze:** Nemá vlastní zachytávání chyb vytvoření.

**Volající a návaznosti:** Flutter při připojení tohoto StatefulWidget do stromu.

**Čas a souběh:** Nejde o obnovení již existujícího State při každém buildu.

<a id="symbol-7408265d70556ec1"></a>
## `_PizzaDavkaDotazKartaState`

**ID:** `SYMBOL-7408265d70556ec1`. **Zdroj:** řádky 41–189.

```dart
class _PizzaDavkaDotazKartaState extends State<PizzaDavkaDotazKarta>
    with ObnovaPrehleduMixin<PizzaDavkaDotazKarta>
```

**Účel:** Drží načtený dotaz, obsluhuje odpovědi a zobrazuje stav otázky.

**Vstupy a typy:** widget, context, GetIt ApiClient, SharedPreferences a AppLocalizations.

**Výsledek:** Životní cyklus State a Widget z build.

**Postup a větve:** Init zahájí čtení; _nacti filtruje místně odložená ID; _odpovez ukládá ano/ne; _odbyt skrývá místně.

**Vedlejší účinky:** HTTP čtení/PATCH, preference, setState a SnackBar přes jednotlivé metody.

**Chyby a meze:** Chyby čtení nemají samostatný chybový stav; při pozdějším selhání drží starý dotaz.

**Volající a návaznosti:** PizzaDavkaDotazKarta.createState a callbacky jeho build.

**Čas a souběh:** Mixin registruje sdílenou obnovu. _ukladam brání resume načtení během odpovědi, nikoli všem souběhům čtení.

<a id="symbol-5ad5088a0a5bd8ef"></a>
## `_PizzaDavkaDotazKartaState.naObnovuPrehledu`

**ID:** `SYMBOL-5ad5088a0a5bd8ef`. **Zdroj:** řádky 46–52.

```dart
void naObnovuPrehledu()
```

**Účel:** Po signálu návratu obnoví serverový seznam, pokud právě neukládá odpověď.

**Vstupy a typy:** Implicitní _ukladam a sdílený signál mixinu.

**Výsledek:** void; Future z _nacti se zde nečeká.

**Postup a větve:** Při _ukladam vrátí ihned; jinak vyvolá _nacti.

**Vedlejší účinky:** Může zahájit GET a následné čtení preferencí.

**Chyby a meze:** Vlastní catch není; běžné chyby _nacti zachytí uvnitř. Přeskočený signál nevytváří zdejší frontu obnovy.

**Volající a návaznosti:** ObnovaPrehleduMixin._poSignaluObnovy, který předem hlídá mounted.

**Čas a souběh:** Sdílená brzda 60s je mimo widget. Nejde o zámek proti dvěma již rozběhlým _nacti ani o potvrzení jejich úspěchu.

<a id="symbol-936467e449a024a8"></a>
## `_PizzaDavkaDotazKartaState._client`

**ID:** `SYMBOL-936467e449a024a8`. **Zdroj:** řádky 54–59.

```dart
PizzaLabelApiClient? _client()
```

**Účel:** Vybere dostupného klienta pro otázku.

**Vstupy a typy:** Statický PizzaDavkaDotazKarta.clientOverride a GetIt registrace ApiClient.

**Výsledek:** PizzaLabelApiClient?; null při chybějící registraci.

**Postup a větve:** Nejprve vrátí override; jinak ověří isRegistered\<ApiClient>; z registrovaného sdíleného Dio vytvoří nový obal.

**Vedlejší účinky:** Čte registraci; nezahajuje HTTP.

**Chyby a meze:** Nezachytává výjimku při získání existující registrace ani vytvoření klienta.

**Volající a návaznosti:** _nacti a _odpovez tohoto stavu.

**Čas a souběh:** Volá se znovu pro každou operaci; klient není v tomto stavu uložen jako late final.

<a id="symbol-99dbb41fd2fb6576"></a>
## `_PizzaDavkaDotazKartaState.initState`

**ID:** `SYMBOL-99dbb41fd2fb6576`. **Zdroj:** řádky 61–65.

```dart
void initState()
```

**Účel:** Při připojení karty zahájí první načtení.

**Vstupy a typy:** Flutter životní cyklus a aktuální widget.

**Výsledek:** void.

**Postup a větve:** Nejprve super.initState přes mixin, potom _nacti bez await.

**Vedlejší účinky:** Registrace lifecycle posluchače přes mixin a první GET/prefs čtení.

**Chyby a meze:** Vlastní catch nemá; _nacti zachytí své čtecí chyby.

**Volající a návaznosti:** Flutter po createState.

**Čas a souběh:** Mixin při init zaznamená společný čas a přihlásí stav; načtení je asynchronní a neblokuje první prázdný build.

<a id="symbol-1149274a72babe97"></a>
## `_PizzaDavkaDotazKartaState._nacti`

**ID:** `SYMBOL-1149274a72babe97`. **Zdroj:** řádky 67–86.

```dart
Future<void> _nacti()
```

**Účel:** Načte otázky a vybere první, jejíž serverové ID není místně odložené.

**Vstupy a typy:** Dostupný klient; SharedPreferences string list pizza_dotaz_odbyto_ids.

**Výsledek:** Future\<void>; při úspěchu aktualizuje _dotaz na první položku nebo null.

**Postup a větve:** Nedostupný klient → return. GET dotazy s receiveTimeout8s a Future.timeout10s; načte preference bez reload, převede odložená ID na set řetězců, zachová pořadí vhodných položek, po mounted změní stav.

**Vedlejší účinky:** GET /api/v1/insulin/pizza-dotazy a čtení místní cache preferencí; setState po úspěchu.

**Chyby a meze:** Celý try zachytí všechny chyby a nic nepřepíše. Po dřívějším úspěchu tak může zůstat stará karta; úvodní null zůstává skryté.

**Volající a návaznosti:** initState, naObnovuPrehledu a úspěšná _odpovez.

**Čas a souběh:** Bez generačního čísla požadavku a bez zámku čtení; poslední dokončený výsledek může přepsat novější. Timeout není doklad zrušení serverové práce.

<a id="symbol-6ab4330e71281fd8"></a>
## `_PizzaDavkaDotazKartaState._nacti.@where:1`

**ID:** `SYMBOL-6ab4330e71281fd8`. **Zdroj:** řádky 79–79.

```dart
(d)
```

**Účel:** Vyřadí z čerstvého seznamu jednu místně odloženou dávku.

**Vstupy a typy:** PizzaDotaz d a zachycený Set\<String> odbyto.

**Výsledek:** bool; true právě pokud řetězcové doseId není v setu.

**Postup a větve:** Porovná !odbyto.contains(string interpolace d.doseId).

**Vedlejší účinky:** Žádné I/O ani změna setu.

**Chyby a meze:** Nekontroluje uživatele, platnost časového okna ani serverový štítek; to řeší jiné vrstvy.

**Volající a návaznosti:** Iterable.where uvnitř _nacti.

**Čas a souběh:** Synchronní filtr zachovává relativní pořadí serveru, nic neřadí.

<a id="symbol-405c5e5c1dc0c966"></a>
## `_PizzaDavkaDotazKartaState._nacti.@setState:1`

**ID:** `SYMBOL-405c5e5c1dc0c966`. **Zdroj:** řádky 82–82.

```dart
()
```

**Účel:** Promítne vybranou první otázku do stavu.

**Vstupy a typy:** Zachycený List\<PizzaDotaz> dalsi.

**Výsledek:** void; přiřadí _dotaz.

**Postup a větve:** Prázdný seznam přiřadí null, jinak dalsi.first.

**Vedlejší účinky:** Změna pole uvnitř setState a následný build.

**Chyby a meze:** Vlastní kontrola mounted zde není; provádí ji volající _nacti.

**Volající a návaznosti:** setState po úspěšném načtení a filtrování.

**Čas a souběh:** Přiřadí snapshot výsledku této operace, bez porovnání stáří s jinou odpovědí.

<a id="symbol-70d6b39f0fb457e6"></a>
## `_PizzaDavkaDotazKartaState._odbyt`

**ID:** `SYMBOL-70d6b39f0fb457e6`. **Zdroj:** řádky 88–103.

```dart
Future<void> _odbyt(PizzaDotaz d)
```

**Účel:** Odloží jednu otázku na tomto telefonu bez serverového štítku.

**Vstupy a typy:** PizzaDotaz d; SharedPreferences seznam posledních odložených serverových ID.

**Výsledek:** Future\<void>; po pokusu o uložení kartu skryje.

**Postup a větve:** Přečte kopii listu, připojí doseId, uchová posledních 50 položek a await setStringList. Chybu spolkne; je-li mounted, nastaví _dotaz=null.

**Vedlejší účinky:** Pokus o zápis jediné preference a místní skrytí. Žádný PATCH ani naplánované pozdější oznámení.

**Chyby a meze:** Bool výsledku setStringList nezkoumá. Při výjimce se aktuální karta přesto skryje a po obnovení se může vrátit.

**Volající a návaznosti:** Třetí tlačítko Teď ne v build.

**Čas a souběh:** Bez _ukladam a bez automatického načtení další otázky. Opakovaná ID se nededuplikují; limit je počet uložených položek, nikoli unikátních dávek.

<a id="symbol-0bb0a5e6dbbee62a"></a>
## `_PizzaDavkaDotazKartaState._odbyt.@setState:1`

**ID:** `SYMBOL-0bb0a5e6dbbee62a`. **Zdroj:** řádky 102–102.

```dart
()
```

**Účel:** Skryje právě odloženou otázku po dokončení pokusu o preference.

**Vstupy a typy:** Implicitní State; doseId bylo zpracované v nadřazené _odbyt.

**Výsledek:** void.

**Postup a větve:** Přiřadí _dotaz=null.

**Vedlejší účinky:** setState vyvolá prázdný build karty.

**Chyby a meze:** Neověřuje úspěch zápisu preference; mounted ověřil volající.

**Volající a návaznosti:** setState na konci _odbyt.

**Čas a souběh:** Nečeká na další seznam dotazů a neznamená serverové odmítnutí dávky.

<a id="symbol-9291a31de718f1fb"></a>
## `_PizzaDavkaDotazKartaState._odpovez`

**ID:** `SYMBOL-9291a31de718f1fb`. **Zdroj:** řádky 105–128.

```dart
Future<void> _odpovez(PizzaDotaz d, String label)
```

**Účel:** Uloží odpověď ano/ne k existující dávce a ukáže oddělený výsledek.

**Vstupy a typy:** PizzaDotaz d, String label; UI předává ano nebo ne; lokalizace a volitelný ScaffoldMessenger.

**Výsledek:** Future\<void>; po úspěchu skryje kartu a zkusí načíst další otázku.

**Postup a větve:** Zachytí texty/messenger, nastaví _ukladam=true; zkusí klient.nastav s10s timeoutem. Při chybě ok=false; po mounted odemkne, při ok nastaví _dotaz=null, ukáže příslušný SnackBar a při ok await _nacti.

**Vedlejší účinky:** Přímý PATCH bez zdejší offline fronty, dvě změny UI a SnackBar; případně následný GET.

**Chyby a meze:** Chybějící klient znamená neúspěch. Chybu PATCH/timeout zachytí; timeout nemusí znamenat neprovedený serverový commit. AppLocalizations.of(context)! je před try.

**Volající a návaznosti:** Tlačítka Ano, pizza dávka a Ne, korekce.

**Čas a souběh:** Sama metoda nemá vstupní busy guard; běžné UI vypne tlačítka. Po unmount se neprovádí výsledný UI krok ani další GET.

<a id="symbol-f2a524bae1581365"></a>
## `_PizzaDavkaDotazKartaState._odpovez.@setState:1`

**ID:** `SYMBOL-f2a524bae1581365`. **Zdroj:** řádky 108–108.

```dart
()
```

**Účel:** Přepne kartu do ukládání před PATCH.

**Vstupy a typy:** Implicitní _ukladam.

**Výsledek:** void.

**Postup a větve:** Přiřadí true.

**Vedlejší účinky:** setState zakáže tři tlačítka při následném build.

**Chyby a meze:** Žádný vlastní catch nebo mounted guard.

**Volající a návaznosti:** Úvod _odpovez při stisku aktivního tlačítka.

**Čas a souběh:** Příznak chrání pozdější resume hook; již běžící GET tím nezastaví.

<a id="symbol-72a07bf1da2592c4"></a>
## `_PizzaDavkaDotazKartaState._odpovez.@setState:2`

**ID:** `SYMBOL-72a07bf1da2592c4`. **Zdroj:** řádky 120–123.

```dart
()
```

**Účel:** Dokončí místní stav odpovědi podle zachyceného výsledku.

**Vstupy a typy:** bool ok z dokončeného pokusu PATCH.

**Výsledek:** void.

**Postup a větve:** Vždy _ukladam=false; pouze při ok nastaví _dotaz=null.

**Vedlejší účinky:** setState mění interakci a viditelnost karty.

**Chyby a meze:** Při neúspěchu ponechá původní dotaz; mounted ověřil nadřazený kód.

**Volající a návaznosti:** Druhý setState _odpovez.

**Čas a souběh:** Tento commit neověřuje novým GET přesnou serverovou hodnotu; GET dalšího seznamu následuje zvlášť.

<a id="symbol-853f18deed694c8f"></a>
## `_PizzaDavkaDotazKartaState._hhmm`

**ID:** `SYMBOL-853f18deed694c8f`. **Zdroj:** řádky 130–131.

```dart
static String _hhmm(DateTime t)
```

**Účel:** Vytvoří krátký čas pro text otázky.

**Vstupy a typy:** DateTime t.

**Výsledek:** String HH:MM s nejméně dvěma číslicemi u hodin/minut.

**Postup a větve:** Použije t.hour a t.minute a doplní nuly padLeft.

**Vedlejší účinky:** Žádné I/O ani změna času.

**Chyby a meze:** Neprovádí toLocal, datum ani pásmo do řetězce nepřidává. DTO klient čas převádí doLocal při parsování.

**Volající a návaznosti:** build při tvorbě času dávky a jídla.

**Čas a souběh:** Výsledek je čas zachycené události, nikoli čas načtení nebo nyní.

<a id="symbol-96a65c3843cc521a"></a>
## `_PizzaDavkaDotazKartaState.build`

**ID:** `SYMBOL-96a65c3843cc521a`. **Zdroj:** řádky 133–188.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí jednu otázku a tři akce nebo nulový prostor.

**Vstupy a typy:** BuildContext, nullable _dotaz, _ukladam a widget.margin.

**Výsledek:** SizedBox.shrink při null, jinak Card s textem a tlačítky.

**Postup a větve:** Načte lokalizace, vytvoří množství přes `mmolUi(context, d.amount)` (jedno desetinné místo; od úpravy `0e3e13f3d`, tedy poprvé ve vydaném APK 1.42.0+56, i ve vydaných APK 1.44.0+58 a 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 a v současném kódu repozitáře, čárka v cs/sk, tečka v en a bez lokalizace), HH:MM a jídlo s náhradou em dash. Tři akce jsou při _ukladam null.

**Vedlejší účinky:** Pouze tvorba UI; síť je až v callbacku.

**Chyby a meze:** Nenulové lokalizace jsou vynuceny !. Ve vydaném APK 1.41.0+55 se čárka používá i v en (od úpravy `0e3e13f3d`, tedy poprvé ve vydaném APK 1.42.0+56, i ve vydaných APK 1.44.0+58 a 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře, jen v cs/sk); karta nevysvětluje vlastní chybu načtení.

**Volající a návaznosti:** Flutter build po setState a při závislé změně kontextu.

**Čas a souběh:** Build sám neobnovuje data a nepřehodnocuje serverové šestihodinové okno.

<a id="symbol-94ad91b5d772bd1c"></a>
## `_PizzaDavkaDotazKartaState.build.@callback:1`

**ID:** `SYMBOL-94ad91b5d772bd1c`. **Zdroj:** řádky 169–169.

```dart
()
```

**Účel:** Předá kladnou klasifikaci zobrazené dávky.

**Vstupy a typy:** Zachycený PizzaDotaz d.

**Výsledek:** Future\<void> vrácená _odpovez; tlačítko ji používá jako void callback.

**Postup a větve:** Zavolá _odpovez(d, ano).

**Vedlejší účinky:** Delegovaný PATCH a zpětná vazba.

**Chyby a meze:** Chyby ukládání řeší _odpovez; nevytváří novou dávku.

**Volající a návaznosti:** První FilledButton v build.

**Čas a souběh:** Callback je připojen jen když _ukladam=false; nečeká se na něj z Flutter lifecycle signálu.

<a id="symbol-4972f1fe7aa14efa"></a>
## `_PizzaDavkaDotazKartaState.build.@callback:2`

**ID:** `SYMBOL-4972f1fe7aa14efa`. **Zdroj:** řádky 174–174.

```dart
()
```

**Účel:** Předá zápornou klasifikaci zobrazené dávky.

**Vstupy a typy:** Zachycený PizzaDotaz d.

**Výsledek:** Future\<void> z _odpovez.

**Postup a větve:** Zavolá _odpovez(d, ne).

**Vedlejší účinky:** Delegovaný PATCH; dávka zůstává v historii.

**Chyby a meze:** Nejde o smazání nebo přepnutí na prostřik; chybu ošetří _odpovez.

**Volající a návaznosti:** Druhé OutlinedButton v build.

**Čas a souběh:** Povolený pouze mimo _ukladam; síťový výsledek se hlásí později.

<a id="symbol-3e458868607c42d4"></a>
## `_PizzaDavkaDotazKartaState.build.@callback:3`

**ID:** `SYMBOL-3e458868607c42d4`. **Zdroj:** řádky 179–179.

```dart
()
```

**Účel:** Předá místní odložení zobrazené otázky.

**Vstupy a typy:** Zachycený PizzaDotaz d.

**Výsledek:** Future\<void> z _odbyt.

**Postup a větve:** Zavolá _odbyt(d).

**Vedlejší účinky:** Delegovaný prefs zápis a skrytí.

**Chyby a meze:** Nezapisuje hodnotu ne na server a nevytváří odložený alarm.

**Volající a návaznosti:** Třetí TextButton v build.

**Čas a souběh:** Dostupný mimo _ukladam; samotné _odbyt si busy příznak nenastavuje.

<a id="symbol-02f95b4a8a1b71b0"></a>
## `PizzaLabelVolba`

**ID:** `SYMBOL-02f95b4a8a1b71b0`. **Zdroj:** řádky 191–201.

```dart
class PizzaLabelVolba extends StatefulWidget
```

**Účel:** Umožní přečíst a hned změnit samostatný štítek dávky v editoru Deníku.

**Vstupy a typy:** key a povinný parametr int? serverDoseId.

**Výsledek:** StatefulWidget s volbami ano/ne/null po načtení.

**Postup a větve:** Při existujícím kladném ID stav načte label; uživatelská volba ihned volá PATCH.

**Vedlejší účinky:** Sama deklarace bez I/O, stav komunikuje přímo se serverem.

**Chyby a meze:** Bez platného server ID pouze vysvětlení; chyba prvního čtení nechá volby skryté.

**Volající a návaznosti:** RecordHistoryPage u původní rapid dávky, která není isPrime.

**Čas a souběh:** Nemá ObnovaPrehleduMixin, didUpdateWidget ani vlastní obnovovací timer.

<a id="symbol-ea41b11af41577f2"></a>
## `PizzaLabelVolba.new`

**ID:** `SYMBOL-ea41b11af41577f2`. **Zdroj:** řádky 195–195.

```dart
const PizzaLabelVolba({super.key, required this.serverDoseId})
```

**Účel:** Přenese serverovou identitu dávky do detailové volby.

**Vstupy a typy:** super.key a required int? serverDoseId; required neznamená non-null.

**Výsledek:** Konstantně konstruovatelná PizzaLabelVolba.

**Postup a větve:** Přiřadí nullable ID beze změny či validace.

**Vedlejší účinky:** Žádné vlastní I/O.

**Chyby a meze:** Přípustnost null/nekladného ID řeší build a načtení, ne konstruktor.

**Volající a návaznosti:** Editor dávky v RecordHistoryPage.

**Čas a souběh:** Změna serverDoseId při zachování stejného State nemá v této třídě vlastní reload hook.

<a id="symbol-3c50b833cd129bdf"></a>
## `PizzaLabelVolba.createState`

**ID:** `SYMBOL-3c50b833cd129bdf`. **Zdroj:** řádky 199–200.

```dart
State<PizzaLabelVolba> createState()
```

**Účel:** Vytvoří místní stav editace pizza štítku.

**Vstupy a typy:** Implicitní PizzaLabelVolba.

**Výsledek:** State\<PizzaLabelVolba> typu _PizzaLabelVolbaState.

**Postup a větve:** Vrátí nový stav s _label=null, _nacteno=false a _ukladam=false.

**Vedlejší účinky:** Pouze nový objekt.

**Chyby a meze:** Vlastní catch nemá.

**Volající a návaznosti:** Flutter při připojení widgetu.

**Čas a souběh:** První načtení začne v initState, nikoli samotným vytvořením konfigurace.

<a id="symbol-f38aa86f436f7b37"></a>
## `_PizzaLabelVolbaState`

**ID:** `SYMBOL-f38aa86f436f7b37`. **Zdroj:** řádky 203–313.

```dart
class _PizzaLabelVolbaState extends State<PizzaLabelVolba>
```

**Účel:** Řídí načtení a optimistické ukládání detailového štítku.

**Vstupy a typy:** widget.serverDoseId, klient, kontext a tři stavová pole.

**Výsledek:** Výběr ChoiceChip nebo vysvětlení/skrytí.

**Postup a větve:** Init načte label; _nastav nejprve změní zvolenou hodnotu a při neúspěchu ji vrátí; build vypne volby během čekání.

**Vedlejší účinky:** Přímý GET/PATCH, setState, chybový SnackBar.

**Chyby a meze:** _label=null je platný úspěšně načtený neoznačený stav, zatímco _nacteno=false nehotové čtení.

**Volající a návaznosti:** PizzaLabelVolba.createState, Flutter a callbacky chipů.

**Čas a souběh:** Samostatná operace nezávislá na hlavním Uložit editoru. Žádný vlastní účetní/generační guard požadavků.

<a id="symbol-a5225dbca4326d5d"></a>
## `_PizzaLabelVolbaState._client`

**ID:** `SYMBOL-a5225dbca4326d5d`. **Zdroj:** řádky 208–213.

```dart
PizzaLabelApiClient? _client()
```

**Účel:** Vybere klienta pro detailový štítek.

**Vstupy a typy:** Stejný statický override otázkové karty nebo GetIt ApiClient.

**Výsledek:** PizzaLabelApiClient?; bez registrace null.

**Postup a větve:** Priorita override; poté kontrola registrace a nový klient se sdíleným Dio.

**Vedlejší účinky:** Čtení registrace bez HTTP.

**Chyby a meze:** Chybu získání klienta sama nezachytí.

**Volající a návaznosti:** _nacti a _nastav detailového stavu.

**Čas a souběh:** Každá operace vybírá klienta znovu; netvoří cache načteného labelu.

<a id="symbol-7b987aa1fa8084e4"></a>
## `_PizzaLabelVolbaState.initState`

**ID:** `SYMBOL-7b987aa1fa8084e4`. **Zdroj:** řádky 215–219.

```dart
void initState()
```

**Účel:** Zahájí první načtení štítku v editoru.

**Vstupy a typy:** Implicitní State a widget.serverDoseId.

**Výsledek:** void.

**Postup a větve:** Zavolá super.initState a _nacti bez await.

**Vedlejší účinky:** Může zahájit GET.

**Chyby a meze:** Chyby GET se zachytí v _nacti, vlastní catch zde není.

**Volající a návaznosti:** Flutter po createState.

**Čas a souběh:** Pouze připojení; běžný rebuild ani návrat aplikace automaticky tuto metodu neopakuje.

<a id="symbol-18d8cfdeb9493e02"></a>
## `_PizzaLabelVolbaState._nacti`

**ID:** `SYMBOL-18d8cfdeb9493e02`. **Zdroj:** řádky 221–236.

```dart
Future<void> _nacti()
```

**Účel:** Načte uložený nullable pizza štítek platné serverové dávky.

**Vstupy a typy:** int? serverDoseId, klient a jeho label(id).

**Výsledek:** Future\<void>; úspěch nastaví _label a _nacteno=true.

**Postup a větve:** Null/nekladné ID nebo null klient → return. Await label(id).timeout8s; po mounted setState s načteným l.

**Vedlejší účinky:** GET /doses/id/pizza-label a změna UI.

**Chyby a meze:** Celý pokus zachytí chybu bez hlášky. Úvodní chyba nechá _nacteno=false; starší načtený stav případná chyba sama nemaže.

**Volající a návaznosti:** initState detailu.

**Čas a souběh:** Žádné pozdější automatické načtení při změně ID, resume nebo cizí úpravě; timeout nedokládá zrušení požadavku.

<a id="symbol-8f9bad37708b4641"></a>
## `_PizzaLabelVolbaState._nacti.@setState:1`

**ID:** `SYMBOL-8f9bad37708b4641`. **Zdroj:** řádky 229–232.

```dart
()
```

**Účel:** Zpřístupní detailové volby po úspěšném čtení.

**Vstupy a typy:** Zachycený String? l z klienta.

**Výsledek:** void.

**Postup a větve:** Přiřadí _label=l a _nacteno=true.

**Vedlejší účinky:** setState a následný build.

**Chyby a meze:** Neověřuje enum ano/ne; klient může vrátit jiný String, potom žádný ze tří chipů neodpovídá.

**Volající a návaznosti:** setState uvnitř _nacti po mounted.

**Čas a souběh:** Odlišuje úspěšnou odpověď null od dosud nedokončeného čtení.

<a id="symbol-4a0ade06b57a0ed2"></a>
## `_PizzaLabelVolbaState._nastav`

**ID:** `SYMBOL-4a0ade06b57a0ed2`. **Zdroj:** řádky 238–266.

```dart
Future<void> _nastav(String? label)
```

**Účel:** Ihned zapíše nullable štítek se zobrazením optimistické volby.

**Vstupy a typy:** String? label; widget.serverDoseId; dosavadní _label.

**Výsledek:** Future\<void>; po chybě vrátí staré zvýraznění a ukáže chybu.

**Postup a větve:** Při null ID return; uloží old, načte texty/messenger, nastaví label a busy. Zkusí klient.nastav(id,label).timeout10s; po mounted busy=false a při !ok obnoví old. Pouze chyba ukáže SnackBar.

**Vedlejší účinky:** Přímý PATCH, změna UI; bez místní offline fronty.

**Chyby a meze:** Na rozdíl od build/_nacti uvnitř nekontroluje id<=0. Chybějící klient nebo výjimka je !ok. Výsledek timeout může být na serveru již zapsán.

**Volající a návaznosti:** Tři ChoiceChip callbacky v detailu.

**Čas a souběh:** Chipy jsou během běžného ukládání vypnuté, metoda sama nemá busy guard. Úspěch nevyvolá nové čtení; zavření editoru nevrací commit.

<a id="symbol-df6fbfb504509a34"></a>
## `_PizzaLabelVolbaState._nastav.@setState:1`

**ID:** `SYMBOL-df6fbfb504509a34`. **Zdroj:** řádky 244–247.

```dart
()
```

**Účel:** Ukáže novou detailovou volbu před odpovědí serveru.

**Vstupy a typy:** Zachycený String? label.

**Výsledek:** void.

**Postup a větve:** Nastaví _label=label a _ukladam=true.

**Vedlejší účinky:** setState zvýrazní volbu a zneaktivní chipy.

**Chyby a meze:** Neprokazuje serverové uložení.

**Volající a návaznosti:** První setState _nastav.

**Čas a souběh:** Optimistická změna před zahájením await PATCH; staré zvýraznění si drží nadřazená metoda.

<a id="symbol-dfda720a7fdb50d1"></a>
## `_PizzaLabelVolbaState._nastav.@setState:2`

**ID:** `SYMBOL-dfda720a7fdb50d1`. **Zdroj:** řádky 259–262.

```dart
()
```

**Účel:** Ukončí čekání a případně vrátí předchozí detailovou volbu.

**Vstupy a typy:** bool ok a zachycený String? old.

**Výsledek:** void.

**Postup a větve:** Vždy _ukladam=false; při !ok přiřadí _label=old.

**Vedlejší účinky:** setState obnoví interakci.

**Chyby a meze:** Návrat staré volby je místní reakce na chybu, nikoli serverový rollback; mounted ověřuje volající.

**Volající a návaznosti:** Druhý setState _nastav.

**Čas a souběh:** Při ok ponechá optimistickou hodnotu bez kontrolního GET.

<a id="symbol-558623f80582cddb"></a>
## `_PizzaLabelVolbaState.build`

**ID:** `SYMBOL-558623f80582cddb`. **Zdroj:** řádky 268–312.

```dart
Widget build(BuildContext context)
```

**Účel:** Zobrazí tři vzájemně výlučné volby nebo důvod jejich nedostupnosti.

**Vstupy a typy:** BuildContext, nullable serverDoseId, _nacteno, _label, _ukladam.

**Výsledek:** Vysvětlení při neplatném ID, shrink před načtením, jinak Wrap s nadpisem a ChoiceChip.

**Postup a větve:** Nejprve načte l10n!; null/nekladné ID → hint; !_nacteno → shrink. Jinak porovná _label s ano, ne a null a připojí odpovídající callbacky mimo busy.

**Vedlejší účinky:** Pouze UI.

**Chyby a meze:** Lokalizace jsou povinné i pro větev bez ID. Neznámý String label nezvýrazní žádnou volbu.

**Volající a návaznosti:** Flutter po načtení, optimistické změně nebo změně kontextu.

**Čas a souběh:** Sestavení samo nečte server. Ukládání je oddělené od editorového tlačítka Uložit.

<a id="symbol-a530e4ff886e6c3a"></a>
## `_PizzaLabelVolbaState.build.@callback:1`

**ID:** `SYMBOL-a530e4ff886e6c3a`. **Zdroj:** řádky 294–294.

```dart
(_)
```

**Účel:** Zvolí ano pro druhou dávku.

**Vstupy a typy:** Bool selected od ChoiceChip je pojmenován _ a ignorován.

**Výsledek:** Future\<void> z _nastav.

**Postup a větve:** Vždy zavolá _nastav(ano), i při klepnutí na již vybraný chip.

**Vedlejší účinky:** Delegovaný PATCH.

**Chyby a meze:** Neprovádí přepnutí vybrané hodnoty na null podle selected.

**Volající a návaznosti:** První ChoiceChip detailového build.

**Čas a souběh:** Callback pouze mimo _ukladam; opakování stejné hodnoty může stále odeslat PATCH.

<a id="symbol-4b6732f993e98a3f"></a>
## `_PizzaLabelVolbaState.build.@callback:2`

**ID:** `SYMBOL-4b6732f993e98a3f`. **Zdroj:** řádky 300–300.

```dart
(_)
```

**Účel:** Zvolí ne pro klasifikaci korekce.

**Vstupy a typy:** Ignorovaný bool selected od ChoiceChip.

**Výsledek:** Future\<void> z _nastav.

**Postup a větve:** Vždy zavolá _nastav(ne).

**Vedlejší účinky:** Delegovaný PATCH.

**Chyby a meze:** Sama nezmění množství, čas ani isPrime dávky.

**Volající a návaznosti:** Druhý ChoiceChip detailového build.

**Čas a souběh:** Povolena mimo busy; stisk není až odložený do hlavního Uložit.

<a id="symbol-8af3d521a41027e4"></a>
## `_PizzaLabelVolbaState.build.@callback:3`

**ID:** `SYMBOL-8af3d521a41027e4`. **Zdroj:** řádky 306–306.

```dart
(_)
```

**Účel:** Výslovně odstraní lidskou odpověď.

**Vstupy a typy:** Ignorovaný bool selected od ChoiceChip.

**Výsledek:** Future\<void> z _nastav.

**Postup a větve:** Vždy zavolá _nastav(null).

**Vedlejší účinky:** Delegovaný PATCH s klíčem pizza_label a hodnotou null.

**Chyby a meze:** Neoznačeno není hodnota ne a neznamená vymazání dávky.

**Volající a návaznosti:** Třetí ChoiceChip detailového build.

**Čas a souběh:** Povolena mimo busy; úspěšná změna je samostatná serverová operace.

## Stavová a konfigurační pole

| Pole | Typ a význam | Omezení |
|---|---|---|
| `PizzaDavkaDotazKarta.margin` | `EdgeInsetsGeometry`. Vnější odsazení celé otázkové karty; konstruktor default EdgeInsets.zero, Dashboard bottom 12. | Pouze layout, žádná datová filtrace. |
| `PizzaDavkaDotazKarta.kOdbytoKey` | `inferred String`. Řetězcový prefs klíč pizza_dotaz_odbyto_ids pro List\<String> serverových ID. | Čte se bez reload; zápis uchová posledních 50 položek, nikoli unikátních ID. |
| `PizzaDavkaDotazKarta.clientOverride` | `PizzaLabelApiClient?`. Statický nullable PizzaLabelApiClient pro výslovnou testovací náhradu. | Přednost před GetIt platí i pro detailový widget; nejde o produkční nastavení účtu. |
| `_PizzaDavkaDotazKartaState._dotaz` | `PizzaDotaz?`. Nullable PizzaDotaz posledního úspěšného výběru. | Null znamená skryto; počáteční čtení/část chyb se od absence nerozliší. |
| `_PizzaDavkaDotazKartaState._ukladam` | `bool`. Bool false; běžící odpověď ano/ne dočasně vypne UI a přeskočí resume. | Nechrání současné čtení ani místní odložení; nejde o celkový mutex. |
| `PizzaLabelVolba.serverDoseId` | `int?`. Nullable int serverového ID původní dávky. | Required argument smí být null; null/nekladné ID zobrazí vysvětlení. Stav nereaguje na změnu ID novým načtením. |
| `_PizzaLabelVolbaState._label` | `String?`. Nullable String načtené nebo optimisticky zvolené odpovědi. | Ano/ne jsou serverové hodnoty, null platná absence štítku; načtenost rozlišuje jiné pole. |
| `_PizzaLabelVolbaState._nacteno` | `bool`. Bool false, po úspěšném GET true. | Chyba prvního GET ponechá false a skryje ovladače; neoznačený úspěch null má true. |
| `_PizzaLabelVolbaState._ukladam` | `bool`. Bool false, nastavený při okamžitém PATCH detailového štítku. | Vypne chipy, nezamyká celý editor a neodkládá operaci do hlavního Uložit. |

## Stálé role anonymních funkcí

- `pizza.question.filter.not-dismissed` → [_PizzaDavkaDotazKartaState._nacti.@where:1](#symbol-6ab4330e71281fd8).
- `pizza.question.load.commit-first` → [_PizzaDavkaDotazKartaState._nacti.@setState:1](#symbol-405c5e5c1dc0c966).
- `pizza.question.dismiss.commit-hidden` → [_PizzaDavkaDotazKartaState._odbyt.@setState:1](#symbol-0bb0a5e6dbbee62a).
- `pizza.question.answer.busy-begin` → [_PizzaDavkaDotazKartaState._odpovez.@setState:1](#symbol-f2a524bae1581365).
- `pizza.question.answer.commit-result` → [_PizzaDavkaDotazKartaState._odpovez.@setState:2](#symbol-72a07bf1da2592c4).
- `pizza.question.answer.yes` → [_PizzaDavkaDotazKartaState.build.@callback:1](#symbol-94ad91b5d772bd1c).
- `pizza.question.answer.no` → [_PizzaDavkaDotazKartaState.build.@callback:2](#symbol-4972f1fe7aa14efa).
- `pizza.question.dismiss.local` → [_PizzaDavkaDotazKartaState.build.@callback:3](#symbol-3e458868607c42d4).
- `pizza.detail.load.commit-label` → [_PizzaLabelVolbaState._nacti.@setState:1](#symbol-8f9bad37708b4641).
- `pizza.detail.save.optimistic-begin` → [_PizzaLabelVolbaState._nastav.@setState:1](#symbol-df6fbfb504509a34).
- `pizza.detail.save.complete-or-restore` → [_PizzaLabelVolbaState._nastav.@setState:2](#symbol-dfda720a7fdb50d1).
- `pizza.detail.choice.yes` → [_PizzaLabelVolbaState.build.@callback:1](#symbol-a530e4ff886e6c3a).
- `pizza.detail.choice.no` → [_PizzaLabelVolbaState.build.@callback:2](#symbol-4b6732f993e98a3f).
- `pizza.detail.choice.clear` → [_PizzaLabelVolbaState.build.@callback:3](#symbol-8af3d521a41027e4).
