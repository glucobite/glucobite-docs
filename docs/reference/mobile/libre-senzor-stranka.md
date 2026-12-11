# Reference stránky FreeStyle Libre

[Technický kontext](../../technika/libre-senzor-stranka.md) · [Uživatelský postup](../../uzivatel/libre-pripojeni.md) · [Služba LibreLinkUp](librelinkup-sluzba.md)

Celý vlastní modul mobile/lib/presentation/pages/cgm/sensor_libre_page.dart: 73 definic včetně 23 callbacků. Popis vychází z aktuálního zdroje a skutečných volajících míst; neproběhlo přihlášení, HTTP, práce s účtem či telefonní ověření. Přesné původní podpisy a identifikátory uchovává zdrojový registr. Zde jsou čitelné deklarace bez úvodních komentářů a anotací.

<a id="symbol-90dbdd8aa80f0c22"></a>
## SensorLibrePage

`SYMBOL-90dbdd8aa80f0c22` · řádky 33–53 · deklarace 37

```dart
class SensorLibrePage extends StatelessWidget
```

**Účel:** Vstupní stránka detailu FreeStyle Libre vlastní lokální SettingsCubit a předává vykreslení stavovému pohledu.

**Vstupy:** Volitelný Flutter key; služby jsou vyhledány až při vytváření cubitu.

**Výstup:** StatelessWidget pro registrovanou /sensor-libre.

**Postup a návaznosti:** build obalí _SensorLibreView do BlocProvider s pěti závislostmi SettingsCubit.

**Vedlejší účinky:** Při realizaci stromu vzniká cubit a zahajuje čtení nastavení; instance není vlastníkem globální LLU služby.

**Chyby a meze:** Chybějící registrace GetIt nebo chybějící prostředí Bloc nejsou zde zachyceny.

**Volající a použití:** app_router.dart route /sensor-libre; SensorHubPage na ni naviguje z karty FreeStyle Libre.

**Čas a souběh:** Widget sám nemá časovač; životnost cubitu spravuje BlocProvider.

<a id="symbol-fda9382444a61bd4"></a>
## SensorLibrePage.new

`SYMBOL-fda9382444a61bd4` · řádky 38–38 · deklarace 38

```dart
const SensorLibrePage({super.key})
```

**Účel:** Sestaví konfiguračně prázdnou stránku Libre se stabilním Flutter klíčem.

**Vstupy:** Nepovinný key předaný StatelessWidget.

**Výstup:** Konstantně konstruovatelný SensorLibrePage.

**Postup a návaznosti:** Předá key rodiči; tělo nečte služby.

**Vedlejší účinky:** Žádný login, čtení databáze ani vytvoření cubitu v konstruktoru.

**Chyby a meze:** Neprovádí validaci účtu nebo dostupnosti poskytovatele.

**Volající a použití:** Routerový builder volá const SensorLibrePage().

**Čas a souběh:** Synchronní konstrukce; asynchronní načítání začne až ve stromu build.

<a id="symbol-bfbd5b28610ef5d8"></a>
## SensorLibrePage.build

`SYMBOL-bfbd5b28610ef5d8` · řádky 40–52 · deklarace 41

```dart
Widget build(BuildContext context)
```

**Účel:** Vloží samostatný SettingsCubit pro připojovací ovladače této stránky.

**Vstupy:** BuildContext; GetIt registrace UserSettingsService, AuthRepository, AppSettingsNotifier, LibreLinkUpService, ProfileRepository.

**Výstup:** BlocProvider obklopující const _SensorLibreView.

**Postup a návaznosti:** Připraví create callback a dítě; callback vrací cubit po zahájení loadSettings.

**Vedlejší účinky:** Realizace provideru spustí čtení nastavení; samotný build nevolá připojení.

**Chyby a meze:** GetIt chyby a asynchronní chyby loadSettings se zde nepřekládají na hlášku.

**Volající a použití:** Flutter render SensorLibrePage; create callback je samostatný symbol.

**Čas a souběh:** loadSettings není v create awaitováno; nemá společnou dokončovací bariéru s _loadData pohledu.

<a id="symbol-7a408c4ac9bf9935"></a>
## SensorLibrePage.build.@create:1

`SYMBOL-7a408c4ac9bf9935` · řádky 43–49 · deklarace 43

```dart
(_)
```

Stabilní událost: `llu.detail.settings.create`.

**Účel:** Při požadavku provideru vytvoří SettingsCubit a zahájí loadSettings.

**Vstupy:** Ignorovaný provider BuildContext; pět registrovaných služeb.

**Výstup:** Nový SettingsCubit; kaskáda vrací cubit, nikoli Future loadSettings.

**Postup a návaznosti:** Předá přesné služby konstruktoru a zavolá ..loadSettings().

**Vedlejší účinky:** Načítá místní nastavení; následné onChange cubitu může vyvolat best-effort pushDebounced nastavení, je-li služba registrována.

**Chyby a meze:** Chybějící služba propaguje; Future loadSettings zde nemá catch ani await.

**Volající a použití:** BlocProvider.create v SensorLibrePage.build.

**Čas a souběh:** Jedna instance podle životnosti provideru; callback neserializuje ostatní stránková čtení.

<a id="symbol-3d71329e13ebdc49"></a>
## _SensorLibreView

`SYMBOL-3d71329e13ebdc49` · řádky 55–61 · deklarace 56

```dart
class _SensorLibreView extends StatefulWidget
```

**Účel:** Privátní stavový pohled drží snímek detailu nezávislý na BlocBuilder připojovací sekce.

**Vstupy:** Žádná vlastní konfigurace.

**Výstup:** StatefulWidget s _SensorLibreViewState.

**Postup a návaznosti:** createState vytvoří správce načítání a lokálních čísel.

**Vedlejší účinky:** Samotná definice neodebírá stream LLU.

**Chyby a meze:** Není zde vlastní fallback při chybě vytvoření stavu.

**Volající a použití:** Dítě SensorLibrePage.build.

**Čas a souběh:** Aktualizace horních karet závisejí na setState a novém načtení, nikoli na automatickém tikání LLU.

<a id="symbol-3e680ce28d77d75f"></a>
## _SensorLibreView.new

`SYMBOL-3e680ce28d77d75f` · řádky 57–57 · deklarace 57

```dart
const _SensorLibreView()
```

**Účel:** Vytvoří interní pohled detailu bez parametrů.

**Vstupy:** Žádné vstupy ani veřejný key.

**Výstup:** Konstantní _SensorLibreView.

**Postup a návaznosti:** Prázdný const konstruktor.

**Vedlejší účinky:** Žádný datový nebo síťový účinek.

**Chyby a meze:** Neověřuje, zda existuje přihlášená služba.

**Volající a použití:** SensorLibrePage.build.

**Čas a souběh:** Synchronní; initState vykoná až framework.

<a id="symbol-966eb76d2f069365"></a>
## _SensorLibreView.createState

`SYMBOL-966eb76d2f069365` · řádky 59–60 · deklarace 60

```dart
State<_SensorLibreView> createState()
```

**Účel:** Přidělí čerstvý stav detailu nové instanci pohledu.

**Vstupy:** Frameworková výzva createState.

**Výstup:** _SensorLibreViewState.

**Postup a návaznosti:** Vrátí nový stav s výchozím loading=true a prázdnými údaji.

**Vedlejší účinky:** Vytváří stav, ne připojení.

**Chyby a meze:** Bez vlastní validace či zachycení chyby.

**Volající a použití:** Flutter pro _SensorLibreView.

**Čas a souběh:** Každá nová životnost pohledu má nový počáteční snímek.

<a id="symbol-16b093f9ffbc8301"></a>
## _SensorLibreViewState

`SYMBOL-16b093f9ffbc8301` · řádky 63–469 · deklarace 63

```dart
class _SensorLibreViewState extends State<_SensorLibreView>
```

**Účel:** Spravuje místní snímek identifikace, dnešních bodových statistik, poslední LLU hodnoty a serverové výstrahy.

**Vstupy:** Globální služby a lokální čas; cílové meze jsou v mmol/l.

**Výstup:** Stav pro build, _loadData a oddělené _loadServerPatientStatus.

**Postup a návaznosti:** Inicializuje nullable čísla, cíle 3.9/10.0, tracked=null, liveFamilies prázdné a server status=null.

**Vedlejší účinky:** Čte DAO/nastavení/evidenci; pouze serverový status používá síťovou delegaci.

**Chyby a meze:** Vnější _loadData nemá catch/finally; může ponechat spinner. Chyba tracked čtení je naopak zachycena.

**Volající a použití:** _SensorLibreView.createState; lifecycle a ovladače Obnovit data/pull-to-refresh.

**Čas a souběh:** Žádný StreamSubscription, časovač nebo observer návratu aplikace; dvě počáteční Future jsou nezávislé.

<a id="symbol-626f674967aa403e"></a>
## _SensorLibreViewState.initState

`SYMBOL-626f674967aa403e` · řádky 89–94 · deklarace 90

```dart
void initState()
```

**Účel:** Při otevření detailu současně zahájí místní čtení a samostatné zjištění serverového výběru člověka.

**Vstupy:** Nově připojený State; dědičný initState.

**Výstup:** void; obě Future pokračují bez čekání na dokončení initState.

**Postup a návaznosti:** Volá super, _loadData a unawaited(_loadServerPatientStatus()).

**Vedlejší účinky:** Rozběhne DAO/úložiště a případný GET status přes LLU.

**Chyby a meze:** unawaited nepotlačuje výjimku; status služba běžné chyby převádí na null, _loadData nemá vnější catch.

**Volající a použití:** Flutter lifecycle _SensorLibreViewState.

**Čas a souběh:** Pomalý server neblokuje dokončení místního načtení; nejsou svázány jedním účtovým či relačním tokenem stránky.

<a id="symbol-58183a9d51058e53"></a>
## _SensorLibreViewState._loadData

`SYMBOL-58183a9d51058e53` · řádky 96–168 · deklarace 96

```dart
Future<void> _loadData()
```

**Účel:** Načte snímek LLU a spočítá prosté statistiky všech nesmazaných místních bodů od začátku dne.

**Vstupy:** GetIt LLU/GlucoseReadingDao/UserSettingsService, nepovinná SensorSessionService; lokální DateTime.now; cíle mmol/l.

**Výstup:** `Future<void>`; při mounted přepíše snímek a ukončí loading. Při prázdné řadě avg/min/max/tir zůstávají null.

**Postup a návaznosti:** Loading=true; await cíle; vezme sensorInfo/lastReading z paměti; try activeForFamily(libre), await liveSensorFamilies; inclusive DAO od místní půlnoci do nového now; sum/n, reduce min/max, 100*count(low<=v<=high)/n; mounted setState.

**Vedlejší účinky:** Pouze čtení vstupů a místní UI stav. Nevolá LLU graph/login/history ani serverový status. DAO filtruje isDeleted=false, nikoli zdroj/kalibraci/kvalitu/uživatele v tomto dotazu.

**Chyby a meze:** Selhání tracked lookup vede na null; ostatní chyby bez finally mohou nechat loading=true. Žádný vlastní finite filtr ani kontrola pořadí mezí.

**Volající a použití:** initState; RefreshIndicator.onRefresh; FilledButton Obnovit data.

**Čas a souběh:** Meze, LLU snímek a now nejsou odebrány atomicky; souběžná načtení nemají generation/CAS/singleflight a pozdější dokončení může přepsat stav starším snímkem.

<a id="symbol-2ae9c3a7ac3e1d03"></a>
## _SensorLibreViewState._loadData.@setState:1

`SYMBOL-2ae9c3a7ac3e1d03` · řádky 97–97 · deklarace 97

```dart
()
```

Stabilní událost: `llu.detail.snapshot.loading`.

**Účel:** Zobrazí začátek místního načítání celé stránky.

**Vstupy:** Uzavřený _SensorLibreViewState bez parametrů callbacku.

**Výstup:** void; _loading=true.

**Postup a návaznosti:** Přímé přiřazení uvnitř setState.

**Vedlejší účinky:** Vyvolá rebuild a dočasně skryje seznam i jeho ovladače pod spinner.

**Chyby a meze:** Samotný callback neověřuje mounted; je volán hned na vstupu _loadData.

**Volající a použití:** První setState v _loadData.

**Čas a souběh:** Synchronní před prvním await; není mutexem pro už zahájenou Future.

<a id="symbol-43fa6f5ddcd82985"></a>
## _SensorLibreViewState._loadData.@map:1

`SYMBOL-43fa6f5ddcd82985` · řádky 142–142 · deklarace 142

```dart
(r)
```

Stabilní událost: `llu.detail.today.value`.

**Účel:** Vybere z každého DAO řádku samotnou glykémii pro dnešní statistiku.

**Vstupy:** GlucoseReadingRow r; value v mmol/l.

**Výstup:** r.value jako prvek seznamu values.

**Postup a návaznosti:** Přímá projekce bez filtrování.

**Vedlejší účinky:** Nemění řádek ani původní databázi.

**Chyby a meze:** Nekontroluje finite, zdroj, kalibraci ani stáří uvnitř dne.

**Volající a použití:** todayReadings.map v _loadData; toList provede enumeraci.

**Čas a souběh:** Synchronně v pořadí DAO; každá vrácená položka má stejnou bodovou váhu.

<a id="symbol-94b58eb989484c68"></a>
## _SensorLibreViewState._loadData.@fold:1

`SYMBOL-94b58eb989484c68` · řádky 143–143 · deklarace 143

```dart
(s, v)
```

Stabilní událost: `llu.detail.today.sum`.

**Účel:** Sečte hodnoty dnešní řady pro aritmetický průměr.

**Vstupy:** Akumulátor s začíná 0.0; další value v mmol/l.

**Výstup:** s+v.

**Postup a návaznosti:** `fold<double>` přičítá každou hodnotu; dělení počtem je až v _loadData.

**Vedlejší účinky:** Pouze akumulace v paměti.

**Chyby a meze:** Nezachycuje NaN/nekonečno či numerické přetečení vstupů.

**Volající a použití:** `values.fold<double>` v neprázdné větvi _loadData.

**Čas a souběh:** Pořadové sčítání bez časových vah nebo resamplingu.

<a id="symbol-d903bfc60a1101a2"></a>
## _SensorLibreViewState._loadData.@reduce:1

`SYMBOL-d903bfc60a1101a2` · řádky 145–145 · deklarace 145

```dart
(a, b)
```

Stabilní událost: `llu.detail.today.minimum`.

**Účel:** Vybere menší ze dvou kandidátů pro minimum dne.

**Vstupy:** Dvě double hodnoty a,b v mmol/l.

**Výstup:** a při a<b, jinak b.

**Postup a návaznosti:** Porovnání redukce; při rovnosti přebírá druhý operand.

**Vedlejší účinky:** Pouze výběr hodnoty v RAM.

**Chyby a meze:** NaN se neodstraňuje; pravidlo není nový kvalitativní filtr. reduce je voláno jen při neprázdné řadě.

**Volající a použití:** První values.reduce v _loadData.

**Čas a souběh:** Jednorázová synchronní redukce nad již odebraným seznamem.

<a id="symbol-d40d6c258cd6ba2f"></a>
## _SensorLibreViewState._loadData.@reduce:2

`SYMBOL-d40d6c258cd6ba2f` · řádky 146–146 · deklarace 146

```dart
(a, b)
```

Stabilní událost: `llu.detail.today.maximum`.

**Účel:** Vybere větší ze dvou kandidátů pro maximum dne.

**Vstupy:** Double a,b v mmol/l.

**Výstup:** a při a>b, jinak b.

**Postup a návaznosti:** Samostatné maximum; rovnost přebírá b.

**Vedlejší účinky:** Bez zápisu nebo změny pořadí bodů.

**Chyby a meze:** Žádná explicitní finite kontrola; prázdná řada se k reduce nedostane.

**Volající a použití:** Druhé values.reduce v _loadData.

**Čas a souběh:** Synchronní výpočet pouze při místním obnovení.

<a id="symbol-5a983beea6edcca4"></a>
## _SensorLibreViewState._loadData.@where:1

`SYMBOL-5a983beea6edcca4` · řádky 148–148 · deklarace 148

```dart
(v)
```

Stabilní událost: `llu.detail.today.in-range`.

**Účel:** Zařadí bod do osobního cílového pásma dnešního bodového TIR.

**Vstupy:** v, tirLow, tirHigh v mmol/l z dříve načteného nastavení.

**Výstup:** bool v>=tirLow && v<=tirHigh.

**Postup a návaznosti:** Obě meze jsou zahrnuté; následné length je počet bodů.

**Vedlejší účinky:** Nemění žádné nastavení ani bod.

**Chyby a meze:** Neověřuje low<=high; NaN podmínku nesplní. Neprovádí časovou interpolaci.

**Volající a použití:** values.where v _loadData; výsledek vstupuje do inRange/n*100.

**Čas a souběh:** Každý záznam má váhu jedna bez ohledu na interval nebo duplicity mezi zdroji.

<a id="symbol-aae7178063a76699"></a>
## _SensorLibreViewState._loadData.@setState:2

`SYMBOL-aae7178063a76699` · řádky 153–166 · deklarace 153

```dart
()
```

Stabilní událost: `llu.detail.snapshot.commit`.

**Účel:** Po dokončení čtení nahradí celý místní snímek detailu jedním setState.

**Vstupy:** Uzavřené sensor,tracked,liveFamilies,lastReading,avg,min,max,tir,tirLow,tirHigh.

**Výstup:** void; jedenáct datových položek a příznak loading přepíše novými hodnotami.

**Postup a návaznosti:** Nastaví loading=false, všechny snapshotové reference/čísla a cílové meze.

**Vedlejší účinky:** Naplánuje rebuild; prázdná řada odstraní předchozí statistické karty.

**Chyby a meze:** Vnější if(mounted) chrání setState po dispose; neověřuje aktuálnost účtu nebo pořadí souběžných čtení.

**Volající a použití:** Závěrečný setState v _loadData.

**Čas a souběh:** Synchronní commit UI až po všech await; LLU snapshot byl odebrán dříve než DAO/čas.

<a id="symbol-190ea71eaf2e1f4a"></a>
## _SensorLibreViewState._loadServerPatientStatus

`SYMBOL-190ea71eaf2e1f4a` · řádky 170–176 · deklarace 172

```dart
Future<void> _loadServerPatientStatus()
```

**Účel:** Jednou načte serverem hlášený stav volby člověka nezávisle na místních statistikách.

**Vstupy:** LibreLinkUpService z GetIt; fetchServerPatientStatus vrací String? včetně nerozpoznaného řetězce.

**Výstup:** `Future<void>`; mounted uloží status, null zůstává neznámý.

**Postup a návaznosti:** Await serverového helperu a oddělený setState; žádný další refresh lokálních hodnot.

**Vedlejší účinky:** Případný GET /libre/status delegovaný serverDio; stránka neprovádí login ani změnu vazby.

**Chyby a meze:** Helper vrací null při chybě/chybějícím klientu/nevhodné odpovědi; GetIt chybu metoda nezachytí.

**Volající a použití:** Pouze initState; Obnovit data tuto metodu nevolá.

**Čas a souběh:** Bez účtového generačního nebo relačního snapshot guardu stránky; mounted chrání pouze existenci UI.

<a id="symbol-0c4387d0c77f8d5c"></a>
## _SensorLibreViewState._loadServerPatientStatus.@setState:1

`SYMBOL-0c4387d0c77f8d5c` · řádky 175–175 · deklarace 175

```dart
()
```

Stabilní událost: `llu.detail.server-status.commit`.

**Účel:** Přenese výsledek GET status do serverové výstrahy stránky.

**Vstupy:** Uzavřený String? status.

**Výstup:** void; _serverPatientStatus=status.

**Postup a návaznosti:** Přímé přiřazení.

**Vedlejší účinky:** Rebuild může ukázat warning jen pro dvě přesné textové hodnoty.

**Chyby a meze:** null ani neznámý řetězec nezobrazí zelené potvrzení; vnější mounted není potvrzení správného účtu.

**Volající a použití:** setState v _loadServerPatientStatus.

**Čas a souběh:** Po jednom await; nemá kontrolu stáří odpovědi nebo epochy LLU.

<a id="symbol-ab268a740a1b4d9f"></a>
## _SensorLibreViewState.build

`SYMBOL-ab268a740a1b4d9f` · řádky 178–448 · deklarace 179

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí informační karty Libre, místní statistiky a připojovací sekci.

**Vstupy:** Místní snapshot stavu, aktuální isLoggedIn/isPolling globální služby, l10n/theme.

**Výstup:** Scaffold FreeStyle Libre; při loading spinner, jinak ListView s pull-to-refresh.

**Postup a návaznosti:** Identita; token/timer stav; dvě serverové výstrahy; tracked životnost nebo LLU fallback; display gate hodnoty; dnešní statistiky; Obnovit data; LibreConnectionSection. Hodnoty mmol/L (poslední, průměr, min/max a cílové pásmo) vypisuje na jednu desetinu přes `mmolUi`: desetinná čárka podle jazyka aplikace (en tečka), hodnota ani zaokrouhlení se nemění.

**Vedlejší účinky:** Build čte service flags, ale neodebírá stream a nespouští fetch. Kliknutí delegují další symboly.

**Chyby a meze:** Chybějící poslední hodnota (null) kartu vynechá; číselná nula sama tuto přítomnostní bránu neblokuje. Časově nepoužitelná přítomná hodnota ukáže CgmValueTooOldPanel. Chybějící l10n/GetIt nejsou zachyceny.

**Volající a použití:** Flutter _SensorLibreViewState; lokální setState po načtení nebo statusu.

**Čas a souběh:** Časová gate, remaining a timeAgo se přepočítají jen při buildu. Změna samotného BlocBuilder dítěte neaktualizuje celý rodičovský snapshot; serverový status může zůstat starý.

<a id="symbol-e2e97ee83bd34e82"></a>
## _SensorLibreViewState._formatDate

`SYMBOL-e2e97ee83bd34e82` · řádky 450–455 · deklarace 450

```dart
String _formatDate(DateTime dt)
```

**Účel:** Zformátuje absolutní okamžik jako datum a minuty v pásmu telefonu.

**Vstupy:** DateTime dt; libovolný UTC/lokální okamžik.

**Výstup:** Text d.m.yyyy HH:mm bez sekund a označení pásma.

**Postup a návaznosti:** toLocal; den/měsíc bez nulování, hodina/minuta padLeft(2,0).

**Vedlejší účinky:** Pouze formátování pro aktivaci a očekávaný konec.

**Chyby a meze:** Nevyhodnocuje věrohodnost data ani čerstvost; nezachycuje platformové chyby převodu.

**Volající a použití:** _SensorLibreViewState.build pro activatedAt a endsAt/expiresAt.

**Čas a souběh:** Pásmo aktuálního zařízení; ne uživatelské serverové IANA pásmo a ne důkaz fyzické expirace.

<a id="symbol-e51dea0387f7b8af"></a>
## _SensorLibreViewState._timeAgo

`SYMBOL-e51dea0387f7b8af` · řádky 457–462 · deklarace 457

```dart
String _timeAgo(DateTime dt)
```

**Účel:** Vyjádří stáří posledního LLU měření krátkým textem.

**Vstupy:** DateTime dt; aktuální hodiny telefonu.

**Výstup:** <1 min, N min nebo Hh Mmin.

**Postup a návaznosti:** now.difference(dt); inMinutes<1 první větev, <60 druhá, jinak celé inHours a zbytek minut.

**Vedlejší účinky:** Bez perzistence nebo časovače.

**Chyby a meze:** Záporný rozdíl včetně velké budoucnosti sám vrátí <1 min; předcházející display gate v běžném UI omezuje budoucnost.

**Volající a použití:** Aktuální hodnota v _SensorLibreViewState.build.

**Čas a souběh:** Duration.inMinutes/inHours truncují; přesně 60 minut už hodinový formát. Text sám při běhu stránky nestárne bez buildu.

<a id="symbol-7bb23b3d50c527c4"></a>
## _SensorLibreViewState._glucoseColor

`SYMBOL-7bb23b3d50c527c4` · řádky 466–468 · deklarace 466

```dart
Color _glucoseColor(double value)
```

**Účel:** Zvolí zobrazovací barvu aktuální glykémie z tématu.

**Vstupy:** Double value v mmol/l.

**Výstup:** Přes `context.gb.forGlucose(value, low: 3.9, high: 10.0)` barva zóny tématu: pod 3,9 `gluLow`, nad 10,0 `gluHigh`, jinak `gluIn` (světlý i tmavý režim).

**Postup a návaznosti:** `glucoseZone` provede dvě ostrá porovnání; přesně 3,9 a 10,0 patří do cílového pásma. Prahy zůstaly stejné, změnila se jen barva (dřív pevné `Colors.red`, `Colors.orange` a `Colors.green`).

**Vedlejší účinky:** Jen barva čísla; neovládá alarm nebo dávku.

**Chyby a meze:** Není finite validátor; NaN obě porovnání mine. Nepoužívá osobní tirLow/tirHigh.

**Volající a použití:** build u časově zobrazitelné _lastGlucose.

**Čas a souběh:** Synchronní, bez stavu; jde o vlastní UI meze, nikoli doloženou klinickou klasifikaci.

<a id="symbol-0da49814c3e465e6"></a>
## _InfoRow

`SYMBOL-0da49814c3e465e6` · řádky 471–511 · deklarace 471

```dart
class _InfoRow extends StatelessWidget
```

**Účel:** Sjednocuje dvousloupcový informační řádek detailu.

**Vstupy:** Povinný text label/value a nepovinná ikona/barva.

**Výstup:** StatelessWidget s fixní šířkou popisku a roztaženou hodnotou.

**Postup a návaznosti:** build vytvoří Row, případně ikonu, SizedBox o šířce 100 a Expanded hodnoty.

**Vedlejší účinky:** Žádná interakce nebo datový dotaz.

**Chyby a meze:** Widget neověřuje délku/obsah textu; malé šířky a velké písmo vyžadují pozdější vizuální ověření.

**Volající a použití:** Stav připojení, data životnosti a statistiky v hlavním build.

**Čas a souběh:** Nesleduje změny hodnot nezávisle na rodičovském buildu.

<a id="symbol-23b768d1bb41f6b8"></a>
## _InfoRow.new

`SYMBOL-23b768d1bb41f6b8` · řádky 472–477 · deklarace 472

```dart
const _InfoRow({
    required this.label,
    required this.value,
    this.icon,
    this.iconColor,
  })
```

**Účel:** Uloží texty a volitelnou dekoraci jednoho informačního řádku.

**Vstupy:** label a value String; icon IconData?; iconColor Color?.

**Výstup:** Konstantně konstruovatelný _InfoRow.

**Postup a návaznosti:** Inicializuje čtyři final pole bez transformace.

**Vedlejší účinky:** Neformátuje ani nemaskuje předaný text.

**Chyby a meze:** Nevaliduje osobní údaje/jednotky; za správnou přípravu odpovídá caller.

**Volající a použití:** _SensorLibreViewState.build.

**Čas a souběh:** Synchronní konstrukce bez času nebo streamu.

<a id="symbol-1f1ec244b51ef601"></a>
## _InfoRow.build

`SYMBOL-1f1ec244b51ef601` · řádky 484–510 · deklarace 485

```dart
Widget build(BuildContext context)
```

**Účel:** Nakreslí informační řádek s tlumeným popiskem a hlavní hodnotou.

**Vstupy:** BuildContext/theme a uložená čtyři pole.

**Výstup:** Padding s Row; ikona pouze je-li icon nenull.

**Postup a návaznosti:** Popisek má šířku 100 logických pixelů, hodnota Expanded, theme bodySmall/bodyMedium.

**Vedlejší účinky:** Pouze vizuální strom; žádné tlačítko.

**Chyby a meze:** Nemá vlastní ellipsis/scroll pro popisek ani zachycení layout problému.

**Volající a použití:** Flutter _InfoRow.

**Čas a souběh:** Překreslení podle rodiče/theme, žádné periodické přepočítávání.

<a id="symbol-7dad9faf600afcfe"></a>
## _RemainingBar

`SYMBOL-7dad9faf600afcfe` · řádky 513–560 · deklarace 517

```dart
class _RemainingBar extends StatelessWidget
```

**Účel:** Představuje záložní proužek životnosti odvozené z LLU modelu, když není zvolena místní evidence.

**Vstupy:** Duration remaining a int totalDays; běžný caller je dodá z LluSensorInfo.

**Výstup:** StatelessWidget s podílem, barvou a textem d/h.

**Postup a návaznosti:** build počítá podíl zbývajících celých hodin a modelových dní.

**Vedlejší účinky:** Nenastavuje termín, senzor ani připomínku.

**Chyby a meze:** Konstrukce nevynucuje kladné totalDays ani nezáporné remaining; běžný service getter clamping zajišťuje pro svůj vstup.

**Volající a použití:** Fallback větev životnosti hlavního build; tracked větev používá jiný společný widget.

**Čas a souběh:** Bez časovače; vstup remaining je spočítaný callerem při buildu.

<a id="symbol-1073526aa753ad58"></a>
## _RemainingBar.new

`SYMBOL-1073526aa753ad58` · řádky 518–518 · deklarace 518

```dart
const _RemainingBar({required this.remaining, required this.totalDays})
```

**Účel:** Zachytí dobu do konce a modelový jmenovatel pro fallback odpočtu.

**Vstupy:** required remaining Duration a totalDays int.

**Výstup:** Konstantní _RemainingBar.

**Postup a návaznosti:** Přímé přiřazení final polí.

**Vedlejší účinky:** Žádný přístup k LLU nebo evidenci.

**Chyby a meze:** Žádný assert totalDays>0 či remaining>=0.

**Volající a použití:** _SensorLibreViewState.build s _sensor.remaining a modelLifetimeDays.

**Čas a souběh:** Jednotkou jmenovatele jsou dny, vstupní doba je Duration; asynchronní práce žádná.

<a id="symbol-5324bfbc8c57a444"></a>
## _RemainingBar.build

`SYMBOL-5324bfbc8c57a444` · řádky 523–559 · deklarace 524

```dart
Widget build(BuildContext context)
```

**Účel:** Spočítá a vykreslí fallback podíl zbývající životnosti.

**Vstupy:** remaining Duration, totalDays, BuildContext/theme.

**Výstup:** LinearProgressIndicator a text Nd Hh; zelený/oranžový/červený.

**Postup a návaznosti:** remainingDays=inHours/24; fraction=(remainingDays/totalDays).clamp(0,1); text inDays a inHours%24; `good` při > 0.3, `warn` při > 0.1, jinak `bad` z tématu `context.gb`.

**Vedlejší účinky:** Pouze obraz; žádná změna hardwaru, dat nebo alarmů.

**Chyby a meze:** Nevynucuje validitu libovolných vstupů; běžná cesta používá kladných 14/15 aplikačních dní. Minuty se nezobrazují.

**Volající a použití:** Flutter _RemainingBar, pouze LLU fallback bez tracked session.

**Čas a souběh:** Používá celé hodiny a dny Duration po 24 hodinách; přesně 30 % je oranžové a 10 % červené. Žádné automatické tikání.

<a id="symbol-d288ce98bb47eb6e"></a>
## lluPripojenoPodtitulek

`SYMBOL-d288ce98bb47eb6e` · řádky 588–593 · deklarace 592

```dart
String lluPripojenoPodtitulek(String pripojeno, String email)
```

**Účel:** Připojí maskovaný e-mail k přeloženému slovu připojeno.

**Vstupy:** pripojeno String a email String, který maskLluEmail trimuje.

**Výstup:** Text pripojeno + mezery/em dash + maskovaný účet.

**Postup a návaznosti:** Deleguje maskLluEmail; vlastní kód jen interpoluje.

**Vedlejší účinky:** Nesahá do úložiště a nemění přihlašovací údaje.

**Chyby a meze:** Maska není ověření účtu ani anonymizace všech údajů obrazovky; zde se nevaliduje email.

**Volající a použití:** _LluCredentialsTile.build při state.lluLoggedIn.

**Čas a souběh:** Synchronní nad snapshotem SettingsState, který může být odlišný od aktuálního tokenu služby.

<a id="symbol-389762aaf9339c87"></a>
## LibreConnectionSection

`SYMBOL-389762aaf9339c87` · řádky 595–615 · deklarace 596

```dart
class LibreConnectionSection extends StatelessWidget
```

**Účel:** Veřejná sekce propojí režim připojení a LLU ovladače se SettingsCubit.

**Vstupy:** Nepovinný Flutter key; očekávaný předek `BlocProvider<SettingsCubit>`.

**Výstup:** StatelessWidget s BlocBuilder.

**Postup a návaznosti:** Při loading nezobrazí nic, jinak informativní režim a přihlašovací dlaždici.

**Vedlejší účinky:** Sama nezakládá cubit ani nepřipojuje účet.

**Chyby a meze:** Chybějící provider je chybou okolí; sekce nemá vlastní error stav.

**Volající a použití:** Aktivně _SensorLibreViewState.build; veřejnost také dovoluje přímé widgetové použití.

**Čas a souběh:** Poslouchá emitované SettingsState; globální LLU změna bez emitu nepřekreslí sekci sama.

<a id="symbol-1736e4bdfbc79d48"></a>
## LibreConnectionSection.new

`SYMBOL-1736e4bdfbc79d48` · řádky 597–597 · deklarace 597

```dart
const LibreConnectionSection({super.key})
```

**Účel:** Vytvoří znovupoužitelnou připojovací sekci se zadaným klíčem.

**Vstupy:** Nepovinný key.

**Výstup:** const LibreConnectionSection.

**Postup a návaznosti:** Předá key rodiči.

**Vedlejší účinky:** Bez čtení, loginu či zápisu.

**Chyby a meze:** Existenci cubitu konstruktor nekontroluje.

**Volající a použití:** Hlavní build detailu Libre.

**Čas a souběh:** Synchronní; odběr stavu až v buildu.

<a id="symbol-e01f8ce9c6f4944d"></a>
## LibreConnectionSection.build

`SYMBOL-e01f8ce9c6f4944d` · řádky 599–614 · deklarace 600

```dart
Widget build(BuildContext context)
```

**Účel:** Přihlásí sekci k emitům SettingsCubit a předá vykreslení callbacku.

**Vstupy:** BuildContext s dostupným SettingsCubit.

**Výstup:** `BlocBuilder<SettingsCubit,SettingsState>`.

**Postup a návaznosti:** Vrátí BlocBuilder s jediným builder callbackem.

**Vedlejší účinky:** Frameworkový odběr stavu cubitu; ne stream měření LLU.

**Chyby a meze:** Bez místního catch pro nedostupný provider.

**Volající a použití:** Flutter LibreConnectionSection.

**Čas a souběh:** Není zde buildWhen ani ruční časovač; překreslení řídí BlocBuilder.

<a id="symbol-313da866c046890a"></a>
## LibreConnectionSection.build.@builder:1

`SYMBOL-313da866c046890a` · řádky 602–612 · deklarace 602

```dart
(context, state)
```

Stabilní událost: `llu.detail.connection-state.render`.

**Účel:** Z aktuálního SettingsState sestaví ovladače připojení nebo prázdné místo během načítání.

**Vstupy:** BuildContext a SettingsState state.

**Výstup:** SizedBox.shrink při isLoading, jinak Column režim+credentials.

**Postup a návaznosti:** Jediná isLoading brána; _ConnectionModeTile je const, _LluCredentialsTile dostane state.

**Vedlejší účinky:** Při přechodu na přihlášený stav může formulář s controllery zmizet a být zlikvidován.

**Chyby a meze:** Prázdné místo nehlásí chybu loadSettings; při nedokončeném čtení může přetrvat.

**Volající a použití:** BlocBuilder.builder v LibreConnectionSection.build.

**Čas a souběh:** Synchronní reakce na emit; neprovádí _loadData rodiče ani fresh server status.

<a id="symbol-96834d7f7bdde038"></a>
## _ConnectionModeTile

`SYMBOL-96834d7f7bdde038` · řádky 619–634 · deklarace 621

```dart
class _ConnectionModeTile extends StatelessWidget
```

**Účel:** Zobrazuje pouze pevnou informaci o současné cestě připojení Libre.

**Vstupy:** Žádná vlastní data ani stav connectionMode.

**Výstup:** StatelessWidget _ConnectionModeTile.

**Postup a návaznosti:** ListTile nemá onTap a vypisuje l10n režim + internetovou cestu.

**Vedlejší účinky:** Nemění uložený legacy connectionMode.

**Chyby a meze:** Z komentáře neodvozuje podporu přímého BLE; v tomto widgetu taková volba není.

**Volající a použití:** Builder LibreConnectionSection.

**Čas a souběh:** Statický popis při buildu, ne detektor reálné dostupnosti sítě.

<a id="symbol-2ac320c22b00ae2d"></a>
## _ConnectionModeTile.new

`SYMBOL-2ac320c22b00ae2d` · řádky 622–622 · deklarace 622

```dart
const _ConnectionModeTile()
```

**Účel:** Vytvoří statickou informační dlaždici způsobu připojení.

**Vstupy:** Žádné parametry.

**Výstup:** const _ConnectionModeTile.

**Postup a návaznosti:** Prázdný const konstruktor.

**Vedlejší účinky:** Nevytváří picker ani nečte preferenci.

**Chyby a meze:** Žádná kontrola internetového spojení.

**Volající a použití:** LibreConnectionSection builder.

**Čas a souběh:** Synchronní konstrukce bez stavu.

<a id="symbol-a1fa1fe1f6302ca3"></a>
## _ConnectionModeTile.build

`SYMBOL-a1fa1fe1f6302ca3` · řádky 624–633 · deklarace 625

```dart
Widget build(BuildContext context)
```

**Účel:** Vypíše Režim připojení a aktuální český popis Libre přes LibreLinkUp.

**Vstupy:** BuildContext s AppLocalizations.

**Výstup:** ListTile s cloud_sync ikonou, titulkem a podtitulkem; bez akce.

**Postup a návaznosti:** Použije settingsConnectionMode a wizardV2CgmLibreSub.

**Vedlejší účinky:** Žádný setter connectionMode, síťová kontrola ani žádost o Bluetooth.

**Chyby a meze:** Chybějící l10n propaguje; text potřebuje internet neověřuje okamžitou dostupnost.

**Volající a použití:** Flutter _ConnectionModeTile.

**Čas a souběh:** Při změně locale se překládá v buildu, jinak jde o informaci bez pollingu.

<a id="symbol-de528b4df8d2f87c"></a>
## _LluCredentialsTile

`SYMBOL-de528b4df8d2f87c` · řádky 636–713 · deklarace 636

```dart
class _LluCredentialsTile extends StatelessWidget
```

**Účel:** Zobrazuje stav přihlášení a podle něj přihlašovací formulář či odhlášení a výstrahy osoby.

**Vstupy:** Povinný SettingsState snapshot; cubit a služby získají child build/gettery.

**Výstup:** StatelessWidget _LluCredentialsTile.

**Postup a návaznosti:** LoggedIn řídí podtitulek, ikonu, warningy a volbu login/logout.

**Vedlejší účinky:** Akce delegují _chooseAndConnect nebo _logoutLlu; třída nevlastní vlastní auth stav.

**Chyby a meze:** SettingsState flag není serverové potvrzení ani jistota příchodu nové glykémie.

**Volající a použití:** Builder LibreConnectionSection.

**Čas a souběh:** Reakce na emity cubitu, nikoli samostatný odběr global service streamů.

<a id="symbol-f4243b001c0442ff"></a>
## _LluCredentialsTile.new

`SYMBOL-f4243b001c0442ff` · řádky 637–637 · deklarace 637

```dart
const _LluCredentialsTile({required this.state})
```

**Účel:** Předá konkrétní SettingsState do dlaždice LLU.

**Vstupy:** required state SettingsState.

**Výstup:** const _LluCredentialsTile.

**Postup a návaznosti:** Uloží state jako final referenci.

**Vedlejší účinky:** Žádné čtení úložiště nebo připojení.

**Chyby a meze:** Neověřuje soulad snapshotu s tokenem/patient ID služby.

**Volající a použití:** LibreConnectionSection builder.

**Čas a souběh:** Synchronní; nové zobrazení vyžaduje nový build/stav.

<a id="symbol-07306648263896d2"></a>
## _LluCredentialsTile.build

`SYMBOL-07306648263896d2` · řádky 641–712 · deklarace 642

```dart
Widget build(BuildContext context)
```

**Účel:** Sestaví ovladače a upozornění přihlášení LLU z cubitu.

**Vstupy:** state.lluLoggedIn,lluEmail; cubit patientStatus/options/confirmation; l10n/theme.

**Výstup:** Column s LibreLinkUp přihlášení, maskou emailu, výstrahami, formulářem nebo Odhlásit.

**Postup a návaznosti:** LoggedIn přidá check; missing ukáže výstrahu; confirmation přidá Vybrat člověka; loggedOut ukáže one-person warning a _LluLoginForm; jinak logout tlačítko.

**Vedlejší účinky:** Zpřístupní callbacky k síti/perzistenci přes cubit; build je nespouští.

**Chyby a meze:** Neukazuje samostatně result.message ani serverError ze služby. Pokud cubit neemitne, změna patientStatus sama není subscription trigger.

**Volající a použití:** Flutter _LluCredentialsTile; SettingsCubit emity.

**Čas a souběh:** Horní snapshot detailu se tímto child buildem neobnovuje. LoggedIn reprezentuje stav cubitu, ne atomickou shodu všech vrstev.

<a id="symbol-9a12e933f6de5d65"></a>
## _LluCredentialsTile.build.@onAction:1

`SYMBOL-9a12e933f6de5d65` · řádky 677–684 · deklarace 677

```dart
()
```

Stabilní událost: `llu.detail.patient.confirm.open`.

**Účel:** Po Vybrat člověka otevře opětovné potvrzení ze seznamu dostupného v cubitu.

**Vstupy:** Uzavřený context,cubit; aktuální lluPatientOptions.

**Výstup:** `Future<void>` z _chooseAndConnect.

**Postup a návaznosti:** Sestaví LluConnectResult selectionRequired s options a deleguje chooser loop.

**Vedlejší účinky:** Může otevřít modal a po volbě znovu přihlásit/persistovat přes cubit.

**Chyby a meze:** Nezískává nejprve fresh options; chybějící uložené credentials může následné lluChoosePatient vrátit jako loginFailed bez další nové hlášky v loopu.

**Volající a použití:** LluPatientWarningCard.onAction při loggedIn && confirmationNeeded.

**Čas a souběh:** Žádný samostatný busy guard, generation nebo debounce v callbacku; podmínky služby/cubitu jsou samostatné.

<a id="symbol-e3509ae2bdc8b09e"></a>
## _LluCredentialsTile.build.@onPressed:1

`SYMBOL-e3509ae2bdc8b09e` · řádky 706–706 · deklarace 706

```dart
()
```

Stabilní událost: `llu.detail.logout.request`.

**Účel:** Po Odhlásit spustí místní a serverové odpojení přes helper.

**Vstupy:** Uzavřený BuildContext a SettingsCubit.

**Výstup:** `Future<void>` z _logoutLlu.

**Postup a návaznosti:** Přímá delegace; žádný potvrzovací modal.

**Vedlejší účinky:** Následná operace může zastavit poll, vyčistit credentials a poslat DELETE.

**Chyby a meze:** Callback nechycuje výjimku ani neblokuje další stisk busy příznakem.

**Volající a použití:** OutlinedButton.onPressed v přihlášené _LluCredentialsTile.

**Čas a souběh:** Asynchronní bez vlastního mutexu; odchod ze stránky sám nezruší požadavek.

<a id="symbol-e6c89d072c86ee68"></a>
## LluPatientWarningCard

`SYMBOL-e6c89d072c86ee68` · řádky 715–762 · deklarace 716

```dart
class LluPatientWarningCard extends StatelessWidget
```

**Účel:** Sjednocuje vzhled informačních a varovných LLU sdělení s nepovinnou akcí.

**Vstupy:** text, icon, actionLabel?, onAction?, key?.

**Výstup:** StatelessWidget LluPatientWarningCard.

**Postup a návaznosti:** Card+Row s ikonou a textem; tlačítko jen při obou actionLabel/onAction.

**Vedlejší účinky:** Samotná karta stav nemění; předaná akce je až uživatelský krok.

**Chyby a meze:** Nezaručuje pravdivost libovolného předaného textu ani doručení alarmu.

**Volající a použití:** Serverové warningy detailu a lokální warningy _LluCredentialsTile.

**Čas a souběh:** Bez vlastního streamu nebo časovače; dostupnost warningu určuje caller.

<a id="symbol-4ad22c7998909ba0"></a>
## LluPatientWarningCard.new

`SYMBOL-4ad22c7998909ba0` · řádky 717–723 · deklarace 717

```dart
const LluPatientWarningCard({
    super.key,
    required this.text,
    this.icon = Icons.warning_amber_rounded,
    this.actionLabel,
    this.onAction,
  })
```

**Účel:** Připraví výstražnou kartu s výchozí warning ikonou.

**Vstupy:** required text; icon výchozí warning_amber_rounded; actionLabel/onAction volitelné; key.

**Výstup:** const LluPatientWarningCard.

**Postup a návaznosti:** Inicializace final polí; nevynucuje pár actionLabel/onAction.

**Vedlejší účinky:** Neregistruje notifikaci a nic neodesílá.

**Chyby a meze:** Neúplný pár akce je povolen a build tlačítko vynechá.

**Volající a použití:** Hlavní build a _LluCredentialsTile warning větve.

**Čas a souběh:** Synchronní bez stavové změny.

<a id="symbol-cf3826dbf571cfc9"></a>
## LluPatientWarningCard.build

`SYMBOL-cf3826dbf571cfc9` · řádky 730–761 · deklarace 731

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí lokální výstrahu a jen úplnou dvojici text/handler akce.

**Vstupy:** Theme/l10n nepřímo text calleru; text/icon/actionLabel/onAction.

**Výstup:** Card s ikonou theme.colorScheme.error, Expanded text a případným TextButton.

**Postup a návaznosti:** actionLabel!=null && onAction!=null vede na zarovnané tlačítko s předanou callback funkcí.

**Vedlejší účinky:** Bez DB/sítě; kliknutí až předává řízení handleru.

**Chyby a meze:** Chybějící akce není chybou; samotná červená ikona nemá klinický diagnostický význam.

**Volající a použití:** Flutter LluPatientWarningCard.

**Čas a souběh:** Synchronní build podle předaného snapshotu.

<a id="symbol-8265c0df671b0f7c"></a>
## _chooseAndConnect

`SYMBOL-8265c0df671b0f7c` · řádky 764–802 · deklarace 766

```dart
Future<void> _chooseAndConnect(
  BuildContext context,
  SettingsCubit cubit,
  LluConnectResult result,
)
```

**Účel:** Opakuje dialog podle výsledku potřebujícího volbu člověka a samostatně oznámí výsledek změny účtu.

**Vstupy:** BuildContext,SettingsCubit,počáteční LluConnectResult.

**Výstup:** `Future<void>`; nepředává finální LluConnectResult calleru.

**Postup a návaznosti:** Zachytí l10n před await; while needsPatientChoice kontroluje mounted, čeká dialog s notFound; null smaže jen pending cubitu a ukáže NothingSaved; ID await lluChoosePatient; po loopu accountChanged ukáže příslušný SnackBar.

**Vedlejší účinky:** Modal, opakované login/choice operace přes cubit, SnackBary; cancel nerollbackuje auth token/mirror nebo dřívější serverovou vazbu.

**Chyby a meze:** Žádný catch pro dialog/lluChoosePatient; běžné jiné chybové výsledky loop ukončí bez zobrazení message. Výrok Nic se neuložilo není plošná transakční garance.

**Volající a použití:** _LluLoginFormState._prihlasit a potvrzovací akce _LluCredentialsTile.

**Čas a souběh:** Mounted před dialogem a při SnackBar; není busy/epoch vlastník. Cubit kontroluje AccountScope po connect, nikoli každý pozdější storage write.

<a id="symbol-8cda559025dcab23"></a>
## _logoutLlu

`SYMBOL-8cda559025dcab23` · řádky 804–811 · deklarace 805

```dart
Future<void> _logoutLlu(BuildContext context, SettingsCubit cubit)
```

**Účel:** Vyžádá odhlášení cubitu a při false nabídne opakování serverové části.

**Vstupy:** BuildContext; SettingsCubit; před await zachycený l10n a ScaffoldMessenger?.

**Výstup:** `Future<void>`; při serverOk nebo messenger=null skončí bez SnackBar.

**Postup a návaznosti:** Await cubit.lluLogout; false s messengerem deleguje _showServerDisconnectFailed.

**Vedlejší účinky:** Místní disconnect/mirror cleanup, server DELETE a secure credential deletes jsou delegovány; UI state se mění až podle cubitu.

**Chyby a meze:** Bez catch: selhání clearLluCredentials může nastat po místním/serverovém efektu a tuto warning větev obejít. Po await neprovádí context.mounted ani messenger.mounted kontrolu.

**Volající a použití:** Odhlásit callback _LluCredentialsTile.

**Čas a souběh:** Bez busy flagu, transakce nebo zrušení při odchodu. Návrat true je smlouva helperu včetně no-server-client no-request větve.

<a id="symbol-fc5bccc1c51b3c12"></a>
## _showServerDisconnectFailed

`SYMBOL-fc5bccc1c51b3c12` · řádky 813–837 · deklarace 813

```dart
void _showServerDisconnectFailed(
  ScaffoldMessengerState messenger,
  SettingsCubit cubit,
  AppLocalizations l10n,
)
```

**Účel:** Zobrazí desetisekundovou chybu serverového odpojení s opakovací akcí.

**Vstupy:** ScaffoldMessengerState,cubit a dříve získané AppLocalizations.

**Výstup:** void; do fronty messengeru přidá SnackBar.

**Postup a návaznosti:** Text ServerDisconnectFailed, trvání 10 sekund, akce Zkusit znovu s async callbackem.

**Vedlejší účinky:** Pouze naplánuje zobrazení; samotné vložení SnackBar síť nevolá.

**Chyby a meze:** Nekontroluje, zda messenger ještě žije, ani necatchuje jeho chybu; neslibuje fyzické doručení uživateli.

**Volající a použití:** _logoutLlu a vlastní opakovací callback při dalším false.

**Čas a souběh:** Deset sekund je doba UI SnackBar, nikoli timeout DELETE nebo automatické periodické retry.

<a id="symbol-77b49a29205edab2"></a>
## _showServerDisconnectFailed.@onPressed:1

`SYMBOL-77b49a29205edab2` · řádky 824–833 · deklarace 824

```dart
()
```

Stabilní událost: `llu.detail.server-disconnect.retry`.

**Účel:** Po Zkusit znovu zopakuje pouze serverové odpojení a zobrazí výsledek.

**Vstupy:** Uzavřený messenger,cubit,l10n.

**Výstup:** `Future<void>`; při true nový Serverová záloha odpojena, při false další stejný warning.

**Postup a návaznosti:** Await lluRetryServerDisconnect; if true showSnackBar else _showServerDisconnectFailed.

**Vedlejší účinky:** Deleguje server DELETE; neopakuje formulářové vymazání credentials.

**Chyby a meze:** Bez catch či mounted kontroly; opakování nemá vlastní zachycenou generaci účtu. true při chybějícím serverDio může nastat i bez requestu.

**Volající a použití:** SnackBarAction.onPressed vytvořená _showServerDisconnectFailed.

**Čas a souběh:** Čeká na jednotlivý pokus; neobsahuje automatický timer/backoff/limit počtu dalších ručních opakování.

<a id="symbol-4a6619c8a7b01654"></a>
## showLluPatientChoiceDialog

`SYMBOL-4a6619c8a7b01654` · řádky 839–854 · deklarace 841

```dart
Future<String?> showLluPatientChoiceDialog(
  BuildContext context,
  List<LluPatientOption> patients, {
  bool notFound = false,
})
```

**Účel:** Otevře sdílený modal volby LLU člověka a vrátí jeho ID nebo null.

**Vstupy:** BuildContext,`List<LluPatientOption>` patients,notFound=false.

**Výstup:** `Future<String?>` ze showDialog.

**Postup a návaznosti:** `showDialog<String>` s barrierDismissible=false a builderem LluPatientChoiceDialog.

**Vedlejší účinky:** Vloží dialog do navigace, nic nepersistuje ani nepřipojuje.

**Chyby a meze:** Kliknutí mimo dialog jej nezavře; nepřítomnost PopScope zde neprokazuje blokovaný systémový Zpět. Seznam může být prázdný.

**Volající a použití:** _chooseAndConnect; WizardV2 CgmConnectStep choosePatient callback; legacy WizardPage v alternativní router větvi.

**Čas a souběh:** Future končí pop výsledkem; skutečnou síťovou volbu vykoná až caller podle navráceného ID.

<a id="ui-87f681f40cd3e3d7"></a>
**Otevření dialogu `UI-87f681f40cd3e3d7`** (`showDialog<String>`, `sensor_libre_page.dart:846`, vlastník `showLluPatientChoiceDialog`): Výběr „koho sledovat“ u účtu LibreLinkUp. `showDialog<String>` s `barrierDismissible: false` ukáže `LluPatientChoiceDialog` se seznamem pacientů, volitelně s upozorněním, že dřívější volba nebyla nalezena (`notFound`). Potvrzení `sensorLibreFollow` je aktivní až po výběru a vrátí `patientId`; „Zrušit“ vrátí `null` a nic se neuloží.

<a id="symbol-68407fad361f28c8"></a>
## showLluPatientChoiceDialog.@builder:1

`SYMBOL-68407fad361f28c8` · řádky 849–852 · deklarace 849

```dart
(_)
```

Stabilní událost: `llu.patient.dialog.content`.

**Účel:** Sestaví obsah modalu ze zachycené nabídky lidí.

**Vstupy:** Ignorovaný dialog BuildContext, uzavřené patients a notFound.

**Výstup:** LluPatientChoiceDialog.

**Postup a návaznosti:** Předá seznam a bool přímo konstruktoru.

**Vedlejší účinky:** Žádná datová mutace, nový fetch ani login.

**Chyby a meze:** Nevaliduje jedinečnost či neprázdnost ID; to je kontrakt přijaté nabídky.

**Volající a použití:** showDialog.builder uvnitř showLluPatientChoiceDialog.

**Čas a souběh:** Žádný automatický refresh seznamu během otevřeného dialogu.

<a id="symbol-e6832068253c7d5e"></a>
## LluPatientChoiceDialog

`SYMBOL-e6832068253c7d5e` · řádky 856–868 · deklarace 856

```dart
class LluPatientChoiceDialog extends StatefulWidget
```

**Účel:** Představuje stavový dialog s výběrem jediného ID a dvěma výsledkovými tlačítky.

**Vstupy:** patients `List<LluPatientOption>`,notFound bool,key.

**Výstup:** StatefulWidget LluPatientChoiceDialog.

**Postup a návaznosti:** createState vytvoří _LluPatientChoiceDialogState s nevybraným ID.

**Vedlejší účinky:** Dialog samotný nepřipojuje účet; vrací hodnotu navigací.

**Chyby a meze:** Neobsahuje předvolbu osoby, network retry ani validaci aktuální existence ID u providera.

**Volající a použití:** Builder showLluPatientChoiceDialog; sdílený s oběma průvodci.

**Čas a souběh:** Výběr žije po dobu konkrétního modalu a nový dialog začíná bez volby.

<a id="symbol-55de179bda4798f8"></a>
## LluPatientChoiceDialog.new

`SYMBOL-55de179bda4798f8` · řádky 857–861 · deklarace 857

```dart
const LluPatientChoiceDialog({
    super.key,
    required this.patients,
    this.notFound = false,
  })
```

**Účel:** Zachytí seznam lidí a příznak chybějící dřívější volby pro modal.

**Vstupy:** required patients,notFound výchozí false,nepovinný key.

**Výstup:** const LluPatientChoiceDialog.

**Postup a návaznosti:** Uloží předanou referenci seznamu bez kopie a bez výběru ID.

**Vedlejší účinky:** Žádná persistence nebo síť.

**Chyby a meze:** Nevynucuje neprázdný seznam ani unikátní ValueKey.

**Volající a použití:** showLluPatientChoiceDialog builder.

**Čas a souběh:** Synchronní; seznam není automaticky načítán znovu.

<a id="symbol-890f69e63a6ff7fa"></a>
## LluPatientChoiceDialog.createState

`SYMBOL-890f69e63a6ff7fa` · řádky 866–867 · deklarace 867

```dart
State<LluPatientChoiceDialog> createState()
```

**Účel:** Vytvoří stav s dosud nevybranou osobou.

**Vstupy:** Flutter požadavek createState.

**Výstup:** Nový _LluPatientChoiceDialogState.

**Postup a návaznosti:** Vrací nový stav; _selected nullable není inicializován ID.

**Vedlejší účinky:** Žádný login ani zápis.

**Chyby a meze:** Nekontroluje validitu seznamu widgetu.

**Volající a použití:** Framework pro LluPatientChoiceDialog.

**Čas a souběh:** Pro novou životnost modalu je Sledovat deaktivované do výběru.

<a id="symbol-bc7dd5a82d5e7ed3"></a>
## _LluPatientChoiceDialogState

`SYMBOL-bc7dd5a82d5e7ed3` · řádky 870–922 · deklarace 870

```dart
class _LluPatientChoiceDialogState extends State<LluPatientChoiceDialog>
```

**Účel:** Udržuje jen dočasně zvolený patientId v jednom dialogu.

**Vstupy:** widget.patients a notFound; _selected String? začíná null.

**Výstup:** Stav pro AlertDialog a navigační výsledek.

**Postup a návaznosti:** Tap přiřadí ID; Cancel vrátí null; Follow vrátí uložený String.

**Vedlejší účinky:** Mění pouze lokální výběr.

**Chyby a meze:** Neověřuje po výběru, zda ID stále existuje u providera; to řeší další connect.

**Volající a použití:** LluPatientChoiceDialog.createState.

**Čas a souběh:** Nemá asynchronní čtení, časovač nebo automatický výběr prvního člověka.

<a id="symbol-c05e6fb0b548cdf3"></a>
## _LluPatientChoiceDialogState.build

`SYMBOL-c05e6fb0b548cdf3` · řádky 873–921 · deklarace 874

```dart
Widget build(BuildContext context)
```

**Účel:** Nakreslí otázku, případné notFound upozornění, výběrové řádky a Zrušit/Sledovat.

**Vstupy:** l10n,widget.patients/notFound,_selected.

**Výstup:** AlertDialog se scrollovatelným obsahem; Sledovat disabled při null.

**Postup a návaznosti:** Každý řádek key llu_patient_ID,radio ikona,label; při neprázdném displayName navíc initials; notFound přidá text; actions pop null nebo ID.

**Vedlejší účinky:** Zaregistruje lokální tap/pop callbacky; neodesílá ID serveru.

**Chyby a meze:** Prázdný seznam dovoluje jen zrušení. Prázdný String ID po zvolení již není null a tlačítko samo tuto hodnotu neodmítá; běžné service options emptyID filtrují.

**Volající a použití:** Flutter _LluPatientChoiceDialogState; nabídku připravuje LLU služba.

**Čas a souběh:** Volba není potvrzena klepnutím na řádek; až Sledovat uzavírá Future. Žádný interní busy stav modalu.

<a id="symbol-329e24ea8d7908c2"></a>
## _LluPatientChoiceDialogState.build.@onTap:1

`SYMBOL-329e24ea8d7908c2` · řádky 902–902 · deklarace 902

```dart
()
```

Stabilní událost: `llu.patient.row.tap`.

**Účel:** Po klepnutí na řádek požádá o přepnutí lokálního radio výběru.

**Vstupy:** Uzavřená položka p a stav dialogu.

**Výstup:** void přes setState.

**Postup a návaznosti:** setState s vnořeným callbackem uloží p.patientId.

**Vedlejší účinky:** Rebuild radio ikon a aktivace Sledovat.

**Chyby a meze:** Nevaliduje ID ani neprovádí připojení.

**Volající a použití:** ListTile.onTap pro každou nabídnutou osobu.

**Čas a souběh:** Synchronní; stejná callback definice se instancuje pro každý řádek.

<a id="symbol-108c1dca25786103"></a>
## _LluPatientChoiceDialogState.build.@onTap:1.@setState:1

`SYMBOL-108c1dca25786103` · řádky 902–902 · deklarace 902

```dart
()
```

Stabilní událost: `llu.patient.selection.assign`.

**Účel:** Zapíše konkrétní patientId do dočasného dialogového stavu.

**Vstupy:** Uzavřený p.patientId String.

**Výstup:** Hodnota přiřazení String, použita jako void callback setState.

**Postup a návaznosti:** _selected=p.patientId.

**Vedlejší účinky:** Jen lokální paměť dialogu.

**Chyby a meze:** Nedělá kontrolu aktuálního účtu/ID; nezapisuje user settings.

**Volající a použití:** Vnořený setState uvnitř onTap; samostatná AST definice na stejném řádku 900.

**Čas a souběh:** Synchronní tělo, nikoli druhý nezávislý uživatelský krok.

<a id="symbol-546dc2a508de57ef"></a>
## _LluPatientChoiceDialogState.build.@onPressed:1

`SYMBOL-546dc2a508de57ef` · řádky 910–910 · deklarace 910

```dart
()
```

Stabilní událost: `llu.patient.dialog.cancel`.

**Účel:** Zavře výběrový modal bez navráceného ID.

**Vstupy:** BuildContext dialogu.

**Výstup:** void; Navigator.pop bez hodnoty vede k null pro čekající `Future<String?>`.

**Postup a návaznosti:** Vyhledá Navigator a popne dialog.

**Vedlejší účinky:** Zruší jen tuto navigační volbu; caller rozhodne o pending údajích.

**Chyby a meze:** Není rollback globální LLU auth nebo uložené dřívější vazby.

**Volající a použití:** TextButton Zrušit v dialogu.

**Čas a souběh:** Synchronní ukončení modalu; neabortuje již dokončený login před jeho otevřením.

<a id="symbol-bc5ef31c946a435f"></a>
## _LluPatientChoiceDialogState.build.@callback:1

`SYMBOL-bc5ef31c946a435f` · řádky 916–916 · deklarace 916

```dart
()
```

Stabilní událost: `llu.patient.dialog.confirm`.

**Účel:** Potvrdí dosavadní výběr jako návratovou hodnotu modalu.

**Vstupy:** BuildContext a _selected String?; callback dostupný pouze když _selected!=null.

**Výstup:** void; pop vrátí zvolené ID čekajícímu calleru.

**Postup a návaznosti:** Navigator.pop(_selected).

**Vedlejší účinky:** Zavře dialog; vlastní serverový nebo místní zápis zde není.

**Chyby a meze:** Připojení může následně selhat nebo znovu požadovat výběr; návrat ID není auth/HTTP ACK.

**Volající a použití:** FilledButton Sledovat; raw název @callback:1 je zachován, stabilní role explicitně potvrzení.

**Čas a souběh:** Synchronně; čekající _chooseAndConnect nebo WizardCubit pokračuje až po uzavření Future.

<a id="symbol-fc8fed4c12ef3964"></a>
## jePlatnyLluEmail

`SYMBOL-fc8fed4c12ef3964` · řádky 924–937 · deklarace 928

```dart
bool jePlatnyLluEmail(String email)
```

**Účel:** Odmítne zjevně chybný tvar e-mailu před přihlášením z detailu.

**Vstupy:** String email; trim pouze lokální kopie.

**Výstup:** bool; true není potvrzení existence nebo přijatelnosti účtu.

**Postup a návaznosti:** Odmítne empty/RegExp whitespace; vyžaduje právě jeden @ s neprázdnou levou částí; doména musí obsahovat tečku a nesmí začít/končit tečkou.

**Vedlejší účinky:** Žádná síť nebo změna původního String.

**Chyby a meze:** Není úplný RFC/DNS validátor; například vnitřní opakované tečky sám nevylučuje. Neprovádí ověření hesla.

**Volající a použití:** _LluLoginFormState._prihlasit; ve zdroji veřejný čistý helper.

**Čas a souběh:** Synchronní kontrola znaků, bez času, mezipaměti a stavu účtu.

<a id="symbol-085b1e271b189e00"></a>
## _LluLoginForm

`SYMBOL-085b1e271b189e00` · řádky 939–946 · deklarace 939

```dart
class _LluLoginForm extends StatefulWidget
```

**Účel:** Vlastní přihlašovací formulář detailu s cubitem předaným rodičem.

**Vstupy:** required SettingsCubit cubit.

**Výstup:** StatefulWidget _LluLoginForm.

**Postup a návaznosti:** createState vytvoří controllery, lokální error a busy příznak.

**Vedlejší účinky:** Životní cyklus child formuláře spravuje textové controllery; nevlastní globální LLU service.

**Chyby a meze:** Nevytváří vlastní cubit; očekává použitelného předaného vlastníka.

**Volající a použití:** _LluCredentialsTile.build pouze při !state.lluLoggedIn.

**Čas a souběh:** Přechod na loggedIn formulář odstraní; návrat na loggedOut vytvoří novou prázdnou instanci.

<a id="symbol-18e2e87fad110f68"></a>
## _LluLoginForm.new

`SYMBOL-18e2e87fad110f68` · řádky 940–940 · deklarace 940

```dart
const _LluLoginForm({required this.cubit})
```

**Účel:** Předá cubit do nové instance formuláře.

**Vstupy:** required cubit SettingsCubit.

**Výstup:** const _LluLoginForm.

**Postup a návaznosti:** Uloží final referenci bez načítání credentials.

**Vedlejší účinky:** Neplní email/heslo z úložiště.

**Chyby a meze:** Neověřuje stav isClosed předané instance.

**Volající a použití:** Nepřihlášená větev _LluCredentialsTile.

**Čas a souběh:** Synchronní; formulářové texty začínají prázdné v novém State.

<a id="symbol-f1fcaa0f0b738d82"></a>
## _LluLoginForm.createState

`SYMBOL-f1fcaa0f0b738d82` · řádky 944–945 · deklarace 945

```dart
State<_LluLoginForm> createState()
```

**Účel:** Přidělí přihlašovacímu formuláři čerstvé controllery a stav.

**Vstupy:** Frameworkový požadavek createState.

**Výstup:** _LluLoginFormState.

**Postup a návaznosti:** Vrátí novou instanci stavu.

**Vedlejší účinky:** Constructory TextEditingController vytvoří prázdné textové buffery.

**Chyby a meze:** Žádné ověření loginu nebo čtení uloženého hesla.

**Volající a použití:** Flutter _LluLoginForm.

**Čas a souběh:** Nová životnost child formuláře, ne nová LLU relace sama o sobě.

<a id="symbol-a7c38bc36499b1ce"></a>
## _LluLoginFormState

`SYMBOL-a7c38bc36499b1ce` · řádky 948–1046 · deklarace 948

```dart
class _LluLoginFormState extends State<_LluLoginForm>
```

**Účel:** Spravuje dva lokální textové controllery, e-mailovou chybu a spinner přihlášení.

**Vstupy:** widget.cubit; email/password text z UI.

**Výstup:** State pro build, _prihlasit a dispose.

**Postup a návaznosti:** Počáteční prázdné controllery,isLoading=false,error=null; validace pak try/finally a chooser.

**Vedlejší účinky:** Drží citlivé texty jen jako běžný formulářový stav; disposer je uvolní, nejde o důkaz fyzického přepsání paměti.

**Chyby a meze:** Pole hesla nemá vlastní neempty validaci; obecná catch hláška neznamená rollback vedlejších účinků cubitu.

**Volající a použití:** _LluLoginForm.createState.

**Čas a souběh:** Busy příznak chrání zobrazené tlačítko během await lluLogin, ale je vypnut před následným chooser loopem.

<a id="symbol-0088bdb488d7236f"></a>
## _LluLoginFormState.dispose

`SYMBOL-0088bdb488d7236f` · řádky 954–959 · deklarace 955

```dart
void dispose()
```

**Účel:** Uvolní oba controllery při odstranění login formuláře.

**Vstupy:** Stav s _emailController a _passwordController.

**Výstup:** void.

**Postup a návaznosti:** dispose email; dispose password; super.dispose.

**Vedlejší účinky:** Ukončí životnost textových controllerů.

**Chyby a meze:** Neodhlašuje LLU, nemaže secure storage a nestornuje právě běžící Future.

**Volající a použití:** Flutter lifecycle _LluLoginFormState; např. po emitu loggedIn.

**Čas a souběh:** Pozdější finally kontroluje mounted; již zahájená služba přesto může dokončit připojení/perzistenci.

<a id="symbol-d750a762dffa4c70"></a>
## _LluLoginFormState._prihlasit

`SYMBOL-d750a762dffa4c70` · řádky 961–997 · deklarace 964

```dart
Future<void> _prihlasit()
```

**Účel:** Validuje e-mail, spustí cubit login a poté obslouží případnou volbu člověka.

**Vstupy:** Text emailu trimovaný, heslo přesně bez trim; l10n,widget.cubit.

**Výstup:** `Future<void>`; invalid email inline chyba, null result obecný SnackBar, jinak chooser.

**Postup a návaznosti:** Invalid->setState error/return; loading=true,error=null; try await lluLogin; catch vypíše pouze runtimeType; finally mounted loading=false; po mounted guard null->failed SnackBar, else await _chooseAndConnect.

**Vedlejší účinky:** Delegované provider/server/storage/history operace; lokální spinner,field error,SnackBar. Neprokazuje jejich atomické provedení.

**Chyby a meze:** Catch pokrývá lluLogin včetně případné storage chyby po vedlejších účincích; chooser už je mimo try. Běžný nenull loginFailed se obecnou null hláškou nezobrazuje. Metoda nemá vlastní vstupní if(_isLoading)return; deaktivace tlačítka je jen větev následného buildu.

**Volající a použití:** Přihlásit tlačítko _LluLoginFormState.build.

**Čas a souběh:** Busy se vrací ve finally i po výjimce; formulář může být mezitím disposed kvůli cubit emitu, mounted pak zastaví jen navazující UI.

<a id="symbol-c09028ce8b389372"></a>
## _LluLoginFormState._prihlasit.@setState:1

`SYMBOL-c09028ce8b389372` · řádky 968–968 · deklarace 968

```dart
()
```

Stabilní událost: `llu.detail.login.email.invalid`.

**Účel:** Ukáže inline chybu neplatného tvaru e-mailu.

**Vstupy:** Přeložený registerInvalidEmail z dříve načteného l10n.

**Výstup:** Přiřazení String do _emailChyba pro setState.

**Postup a návaznosti:** Nastaví Zadejte platný e-mail.; caller pak skončí.

**Vedlejší účinky:** Rebuild dekorace Email; žádný požadavek.

**Chyby a meze:** Neoznačuje chybu hesla ani neověřuje účet.

**Volající a použití:** Invalid větev _prihlasit před síťovým voláním.

**Čas a souběh:** Synchronně; spinner se v této větvi nově nezapíná.

<a id="symbol-f72c9de58a0c397a"></a>
## _LluLoginFormState._prihlasit.@setState:2

`SYMBOL-f72c9de58a0c397a` · řádky 971–974 · deklarace 971

```dart
()
```

Stabilní událost: `llu.detail.login.busy.begin`.

**Účel:** Vymaže starou e-mailovou chybu a přepne formulář do busy stavu.

**Vstupy:** Uzavřený formulářový stav.

**Výstup:** void; error=null,isLoading=true.

**Postup a návaznosti:** Dvě přiřazení uvnitř setState.

**Vedlejší účinky:** Následný rebuild deaktivuje tlačítko a zobrazí spinner.

**Chyby a meze:** Nezamyká textová pole ani další mimoformulářové akce.

**Volající a použití:** _prihlasit po úspěšné syntaktické validaci.

**Čas a souběh:** Před await lluLogin; neudržuje busy až do konce chooser flow.

<a id="symbol-6742b86f7a5e6883"></a>
## _LluLoginFormState._prihlasit.@setState:3

`SYMBOL-6742b86f7a5e6883` · řádky 984–984 · deklarace 984

```dart
()
```

Stabilní událost: `llu.detail.login.busy.end`.

**Účel:** Ukončí lokální spinner po dokončení nebo výjimce lluLogin.

**Vstupy:** Uzavřený stav; vnější finally a mounted.

**Výstup:** Přiřazení false jako void setState callback.

**Postup a návaznosti:** _isLoading=false.

**Vedlejší účinky:** Znovu zpřístupní Přihlásit, pokud formulář stále existuje.

**Chyby a meze:** Neznamená úspěšnou autentizaci nebo uložení; mounted je pouze podmínka živého widgetu.

**Volající a použití:** finally _prihlasit.

**Čas a souběh:** Vykonáno před null-result hláškou a před _chooseAndConnect; nemá vlastní generační kontrolu.

<a id="symbol-192c4159896a18c0"></a>
## _LluLoginFormState.build

`SYMBOL-192c4159896a18c0` · řádky 999–1045 · deklarace 1000

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí pole Email/Heslo a přihlašovací tlačítko s lokální validací.

**Vstupy:** l10n,controllery,_emailChyba,_isLoading.

**Výstup:** Column se dvěma TextField a plnošířkovým FilledButton.

**Postup a návaznosti:** Email keyboard/email error/onChanged; heslo obscureText; tlačítko null při busy jinak _prihlasit; spinner nebo Přihlásit.

**Vedlejší účinky:** Zadání mění controllery; neváže přímo každý znak do secure storage.

**Chyby a meze:** Heslo bez validatoru, pole nejsou disabled při busy; keyboard/email neprokazuje platnost. Chybová message service result není samostatně vykreslena.

**Volající a použití:** Flutter _LluLoginFormState.

**Čas a souběh:** Aktuální field text se přečte při _prihlasit; není zde debounce, automatický login ani návratový lifecycle observer.

<a id="symbol-8b3e697f2ab01fdc"></a>
## _LluLoginFormState.build.@onChanged:1

`SYMBOL-8b3e697f2ab01fdc` · řádky 1014–1016 · deklarace 1014

```dart
(_)
```

Stabilní událost: `llu.detail.login.email.change`.

**Účel:** Po editaci Email pole odstraní dříve zobrazenou syntaktickou chybu.

**Vstupy:** Ignorovaný nový String z TextField.onChanged; aktuální _emailChyba.

**Výstup:** void; při nenull chybě setState, jinak bez účinku.

**Postup a návaznosti:** if error!=null zavolá vnořené přiřazení null.

**Vedlejší účinky:** Pouze lokální dekorace pole; nekontroluje novou hodnotu hned při každém znaku.

**Chyby a meze:** Odstranění textu chyby neznamená nově platný e-mail nebo účet.

**Volající a použití:** TextField Email.onChanged.

**Čas a souběh:** Synchronní odezva na psaní, bez ukládání nebo síťového ověřování.

<a id="symbol-445e57821ecd2dab"></a>
## _LluLoginFormState.build.@onChanged:1.@setState:1

`SYMBOL-445e57821ecd2dab` · řádky 1015–1015 · deklarace 1015

```dart
()
```

Stabilní událost: `llu.detail.login.email-error.clear`.

**Účel:** Vymaže uložený text inline e-mailové chyby.

**Vstupy:** Uzavřený formulářový stav.

**Výstup:** Přiřazení null jako void callback setState.

**Postup a návaznosti:** _emailChyba=null.

**Vedlejší účinky:** Rebuild odstraní errorText, controllery ponechá.

**Chyby a meze:** Nemění heslo,email,busy ani auth stav.

**Volající a použití:** Vnořený setState v Email.onChanged při existující chybě.

**Čas a souběh:** Synchronní; není samostatný validační nebo přihlašovací krok.
