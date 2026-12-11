# Pacientský profil: celá současná obrazovka

[Návod pro uživatele](../../uzivatel/profil-pohlavi-a-tehotenstvi.md) · [Technický tok](../../technika/profil-mobil-demografie.md) · [Profil a měření](../../uzivatel/profil-a-mereni.md)

Každá současná definice má individuální osmipolový výklad a úplný prototyp. Pole se počítají zvlášť; anonymní role se již počítají mezi definicemi. Jde o současné statické čtení bez aplikace, účtu nebo zařízení. Starší izolované důkazy se vztahují ke svým původním otiskům.

## SYMBOL-72874f7483ade16a

`korekcniCilPopis`

```dart
String korekcniCilPopis(double stredRozmezi, {AppLocalizations? l10n, String jazyk = 'cs'})
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 46–56; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Sestaví vysvětlení korekčního cíle pro jídlo, nalačno i noc a vloží střed osobního pásma na jedno desetinné místo.

**Vstupy:** Double střed pásma z (low+high)/2; volitelně `l10n` (jazyk textu) a `jazyk` (jen desetinný oddělovač, výchozí `cs`).

**Výstup:** String z ARB `profileCorrectionTargetDesc` v jazyce předaného `l10n` (bez něj česky, česká podoba beze změny) s číslem na jedno desetinné místo přes `mmolText(stredRozmezi, jazyk)` a jednotkou mmol/L.

**Postup:** Text nepočítá dávku a nedokládá individuální doporučenou hodnotu; od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) je lokalizovaný přes ARB. APK 1.46.2+62 (nainstalované 17. 11. 2026) má text pevně česky a číslo vždy s desetinnou čárkou.

**Vedlejší účinky:** Pouze tvorba textu.

**Chyby a meze:** Nevaliduje konečnost ani klinickou vhodnost čísla.

**Volající a návaznosti:** Popis korekčního cíle v build profilu, který předává `AppLocalizations.of(context)` a kód jazyka aplikace.

**Čas a souběh:** Synchronní při sestavení aktuálního pásma.

## SYMBOL-901158ad9fb3e847

`ProfilePage`

```dart
class ProfilePage extends StatelessWidget
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 58–70; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Vstupní stránka pacientského zdravotního profilu; není stránkou identity účtu.

**Vstupy:** Key a později registrovaný ProfileRepository.

**Výstup:** StatelessWidget ProfilePage.

**Postup:** Při vytvoření poskytne vlastní ProfileCubit a spustí načtení serveru.

**Vedlejší účinky:** Konstrukce nic neukládá; provider pak zahájí load.

**Chyby a meze:** Dostupnost DI není ověřena konstruktorem.

**Volající a návaznosti:** Router /profile, Menu, avatar Přehledu, karta kontroly a dávky, ISF dialog.

**Čas a souběh:** Vlastní Cubit pro připojený provider, bez společné transakce.

## SYMBOL-ce38bc4c71193d8f

`ProfilePage.new`

```dart
const ProfilePage({super.key})
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 59–59; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Konstruuje neměnný widget s volitelným klíčem.

**Vstupy:** Volitelný super.key.

**Výstup:** Konstantně konstruovatelný ProfilePage.

**Postup:** Sama konstrukce nemá datový účinek.

**Vedlejší účinky:** Pouze vznik konfigurace widgetu.

**Chyby a meze:** Neověřuje síť, token nebo databázi.

**Volající a návaznosti:** Router a přímý MaterialPageRoute v ISF dialogu.

**Čas a souběh:** Načtení nastane až v provideru, ne konstrukcí.

## SYMBOL-e365dda6253acf0e

`ProfilePage.build`

```dart
Widget build(BuildContext context)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 61–69; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Zabalí _ProfileView do BlocProvider s repository ze společného getIt a novým Cubitem.

**Vstupy:** BuildContext a `getIt<ProfileRepository>`().

**Výstup:** BlocProvider s vnitřní _ProfileView.

**Postup:** Nový Cubit ihned zahájí load; stránka sama v tomto místě nepřistupuje k databázi.

**Vedlejší účinky:** Create callback poskytovatele zahájí load.

**Chyby a meze:** Chybějící DI může vyhodit; chybu GET zachytí load.

**Volající a návaznosti:** Flutter pro ProfilePage.

**Čas a souběh:** Build nečeká na mapu serverového profilu.

## SYMBOL-18e6e66b72108602

`ProfilePage.build.@create:1`

```dart
(_)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 64–66; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Založí Cubit s dostupnou repository a ihned zavolá load.

**Vstupy:** Ignorovaný kontext callbacku a getIt repository.

**Výstup:** Nový ProfileCubit po zahájení load.

**Postup:** Vrací poskytovaný Cubit; HTTP výsledek se projeví jeho stavem.

**Vedlejší účinky:** Spouští asynchronní načtení profilu.

**Chyby a meze:** Výsledek GET není návratovou mapou closure.

**Volající a návaznosti:** BlocProvider.create v ProfilePage.build.

**Čas a souběh:** Cascade ..load() nečeká na dokončení serverového požadavku.

## SYMBOL-e6de196dc4230ec0

`_ProfileView`

```dart
class _ProfileView extends StatefulWidget
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 72–77; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Stavová část formuláře oddělená od poskytovatele Cubitu.

**Vstupy:** Bez vlastních parametrů; Cubit z nadřazeného provideru.

**Výstup:** StatefulWidget vnitřního formuláře.

**Postup:** Nese lokální editaci přes _ProfileViewState.

**Vedlejší účinky:** Konstrukce nemá síťový účinek.

**Chyby a meze:** Neobnovuje rozepsaný text po zničení State.

**Volající a návaznosti:** ProfilePage.build jako child.

**Čas a souběh:** Editace žije v konkrétní _ProfileViewState.

## SYMBOL-674c49120920cd78

`_ProfileView.new`

```dart
const _ProfileView()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 73–73; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Vytvoří konstantní vnitřní widget.

**Vstupy:** Žádné vlastní argumenty.

**Výstup:** Konstantně konstruovatelná _ProfileView.

**Postup:** Nemá externí parametry ani datový zápis.

**Vedlejší účinky:** Pouze konfigurace widgetu.

**Chyby a meze:** Nespouští load ani validaci.

**Volající a návaznosti:** Child provideru ProfilePage.

**Čas a souběh:** State přiděluje následné createState.

## SYMBOL-c9a0eb85ec286066

`_ProfileView.createState`

```dart
State<_ProfileView> createState()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 75–76; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Vrátí novou _ProfileViewState pro ovladače a výběry formuláře.

**Vstupy:** Životní cyklus připojené _ProfileView.

**Výstup:** Nová `State<_ProfileView>` typu _ProfileViewState.

**Postup:** Nový stav začíná výchozím osobním pásmem 3,9–10 a neinicializovaným formulářem.

**Vedlejší účinky:** Field inicializátory vytvoří controllery a výchozí hodnoty.

**Chyby a meze:** Defaulty nepotvrzují načtený serverový profil.

**Volající a návaznosti:** Flutter pro nový StatefulWidget.

**Čas a souběh:** _initialized je false až do prvního loaded.

## SYMBOL-72e4b1193feaa0e6

`_ProfileViewState`

```dart
class _ProfileViewState extends State<_ProfileView>
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 79–917; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Drží celý rozepsaný zdravotní profil včetně nových voleb pohlaví a těhotenství.

**Vstupy:** Controllery, data, cíle, hodiny a demografické capability/kódy.

**Výstup:** State celého rozepsaného profilu.

**Postup:** Začíná pásmem 3.9–10.0, oknem 6–20 a limitem 500. Po prvním loaded naplní pole; odděleně načte místní poslední měření. Nadpis, popis a zdroj korekčního cíle bere od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z ARB (`profileCorrectionTargetTitle`, `profileCorrectionTargetDesc`, `profileCorrectionTargetSource`) v jazyce aplikace, česky beze změny; APK 1.46.2+62 (nainstalované 17. 11. 2026) je má pevně česky.

**Vedlejší účinky:** Místní editace a několik oddělených ukládacích větví.

**Chyby a meze:** Nemá společný rollback s PUT ani generační zámek operace.

**Volající a návaznosti:** _ProfileView.createState a Flutter.

**Čas a souběh:** Pozdější loaded sám znovu nenaplní initialized pole.

## SYMBOL-550bcb3526f998a6

`_ProfileViewState.dispose`

```dart
void dispose()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 117–126; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Uvolní šest ovladačů číselných polí a zavolá dispose rodiče.

**Vstupy:** Šest controllerů vlastněných State.

**Výstup:** void po dispose a super.dispose.

**Postup:** Nerušení již spuštěných síťových a lokálních operací není totéž co uvolnění ovladačů.

**Vedlejší účinky:** Uvolní váhu, výšku, HbA1c, ISF, ICR a limit sacharidů.

**Chyby a meze:** Neruší spuštěný GET, PUT, DAO práci ani připomínky.

**Volající a návaznosti:** Flutter při odstranění State.

**Čas a souběh:** Uvolnění controlleru nečeká na všechny Futures.

## SYMBOL-cf6344505de884b7

`_ProfileViewState._populateFromData`

```dart
void _populateFromData(Map<String, dynamic>? data)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 128–186; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Naplní texty a volby mapou ze serveru: váhu/výšku/HbA1c přes toString, ISF/ICR přes toStringAsFixed(1), čas kontroly převede do lokálního času. V současném kódu repozitáře ([v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)) všech pět číselných textů projde [`_ui`](#symbol-e436dbf44becd11f), takže v cs a sk obsahují desetinnou čárku.

**Vstupy:** Nullable `Map<String,dynamic>` ze serverového stavu.

**Výstup:** void, naplněná pole a capability.

**Postup:** Čísla převádí toString, ISF/ICR jednou desetinou a v současném kódu repozitáře pak `_ui`, datum kontroly do místního času. Uložení a validátory polí čtou čárku i tečku (`replaceAll(',', '.')`), takže čárka hodnotu nemění. sex a pregnancy_status podporuje podle containsKey i při null. Raw String uloží beze změny, jiný typ převede na null.

**Vedlejší účinky:** Texty, data, cíle, hodiny a raw String demografie.

**Chyby a meze:** String/num cast může selhat; null data nic nevyčistí. Neznámý String nenormalizuje pro payload.

**Volající a návaznosti:** První loaded listeneru.

**Čas a souběh:** ISF/ICR zaokrouhlí na jednu desetinu před pozdějším opětovným odesláním.

## SYMBOL-00f7eaf287f8cfad

`_ProfileViewState._loadLatestReadings`

```dart
Future<void> _loadLatestReadings()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 188–208; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Sekvenčně načte poslední lokální váhu a HbA1c a po úspěchu obou přepíše těmito body pole z serverového profilu.

**Vstupy:** WeightDao a Hba1cDao z getIt.

**Výstup:** `Future<void>`, případně nové místní texty a datum.

**Postup:** Po await ověří mounted. Chybu kteréhokoli čtení potlačí a neaplikuje ani první získaný údaj; null jednotlivý bod pole nemění. Chybí porovnání stáří se serverovým profilem nebo kontrola, zda už člověk začal text přepisovat.

**Vedlejší účinky:** Dvě sekvenční čtení a jedna změna State.

**Chyby a meze:** Catch druhého čtení zabrání použití i již získané váhy; bez generační ochrany a ochrany rozepsané editace.

**Volající a návaznosti:** Unawaited po prvním loaded.

**Čas a souběh:** Po obou await kontroluje mounted; bod může později přepsat již editovaný text.

## SYMBOL-6071084e91171c4d

`_ProfileViewState._loadLatestReadings.@setState:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 196–204; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Použije poslední místní váhu/HbA1c a datum do polí formuláře.

**Vstupy:** Nullable wLatest a hLatest po obou úspěšných čteních.

**Výstup:** void, přepsaná dostupná pole a HbA1c datum.

**Postup:** Voláno až po obou úspěšných čteních a kontrole mounted; chybějící bod přeskočí. Text vznikne z `_fmtNum` a v současném kódu repozitáře projde `_ui` (čárka podle jazyka).

**Vedlejší účinky:** Pouze místní State a controllery.

**Chyby a meze:** Null bod přeskočí; mounted hlídá vnější metoda.

**Volající a návaznosti:** setState v _loadLatestReadings.

**Čas a souběh:** Synchronní až po obou čteních, nevytváří nový bod.

## SYMBOL-e436dbf44becd11f

`_ProfileViewState._ui`

```dart
String _ui(String text)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 210–212 v současném kódu repozitáře ([v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)).

**Účel:** Upraví předvyplňovaný číselný text na desetinnou čárku podle jazyka obrazovky.

**Vstupy:** Hotový text z toString, toStringAsFixed(1) nebo _fmtNum.

**Výstup:** String z `desetinnaCarkaVTextuUi`; pro en a bez lokalizace beze změny.

**Postup:** Každou dvojici číslice-tečka-číslice nahradí čárkou; čísla neparsuje ani nezaokrouhluje.

**Vedlejší účinky:** Čte lokalizaci z context; nic neukládá.

**Chyby a meze:** Uložení funguje jen proto, že _save i validátory nahrazují čárku tečkou před `double.tryParse`. Zaokrouhlení ISF/ICR provádí volající.

**Volající a návaznosti:** _populateFromData, _loadLatestReadings.@setState:1; [desetinná čárka v mobilu](jednotky-a-desetinna-carka.md#mista-n10).

**Čas a souběh:** Synchronně při předvyplnění.

## SYMBOL-3ee959d77acbb6a2

`_ProfileViewState._fmtNum`

```dart
static String _fmtNum(double v)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 214–216; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Hodnotu double bez zlomkové části vykreslí bez .0; jinak použije běžný toString.

**Vstupy:** Double v poslední váhy nebo HbA1c.

**Výstup:** String bez .0 pro celé číslo, jinak toString.

**Postup:** Tento helper neomezuje desetinná místa jako předvyplnění ručního ISF/ICR.

**Vedlejší účinky:** Pouze formátování.

**Chyby a meze:** Nevaliduje rozsah a neomezuje všechna čísla na jednu desetinu.

**Volající a návaznosti:** _loadLatestReadings.@setState:1.

**Čas a souběh:** Synchronní pro konkrétní bod, bez časového přepočtu.

## SYMBOL-5b0286d3ae69ae22

`_ProfileViewState._pickDate`

```dart
Future<void> _pickDate(BuildContext context,
      {required DateTime? current,
      required void Function(DateTime) onPicked,})
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 218–228; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Otevře výběr historického data od roku 1900 do včerejška; počáteční je stávající datum, jinak rok 1990.

**Vstupy:** Context, nullable current a povinný onPicked(DateTime).

**Výstup:** `Future<void>`, případně zavolá onPicked.

**Postup:** Zrušení nic nemění. Vybraný den předá volajícímu; neprovádí serverový zápis. Tentýž helper slouží i HbA1c, takže se liší od trendového formuláře povolujícího dnešek.

**Vedlejší účinky:** Otevře kalendář a deleguje změnu.

**Chyby a meze:** Při zrušení nic; bez mounted před onPicked a bez clamp current mimo meze.

**Volající a návaznosti:** Data narození, diagnózy a odběru HbA1c.

**Čas a souběh:** Rozsah 1900 až včerejšek, default 1990; neukládá server.

<a id="ui-800898f38e1a2520"></a>
**Otevření dialogu `UI-800898f38e1a2520`** (`showDatePicker`, `profile_page.dart:215`, vlastník `_ProfileViewState._pickDate`): **Spouštěč:** `_ProfileViewState._pickDate`, kterou volají pole data narození, data diagnózy a data odběru HbA1c. **Druh a obsah:** `showDatePicker` od roku 1900 do včerejška, výchozí je uložené datum, jinak rok 1990. **Účinek:** vybraný den předá zpětnému volání `onPicked`, které změní jen stav formuláře; na server se nic neposílá. **Zrušení:** nic nemění. Rozsah deklarace v kartě výše je posunutý; platí HEAD ř. 212–222 (FIND-D3-2221).

## SYMBOL-7b81dd52a8a6ddb3

`_ProfileViewState._pickAppointment`

```dart
Future<void> _pickAppointment(BuildContext context)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 230–259; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Vybere datum kontroly od dneška do 1. ledna roku nyní+5 a potom lokální čas. Výchozí datum je uložený termín, jinak za 30 dní; minulou počáteční hodnotu posune na nyní.

**Vstupy:** Context, rozepsaný termín a místní nynější čas.

**Výstup:** `Future<void>`, případně nový termín ve State.

**Postup:** Po datovém pickeru kontroluje konkrétní context.mounted; po časovém mounted stavu. Zrušení data skončí, ale zrušení času přesto uloží vybraný den v 9:00. Čas dnešního dne může být dřívější než nyní.

**Vedlejší účinky:** Dva pickery a setState termínu.

**Chyby a meze:** Zrušený čas použije 9:00; dnešní minulý čas se neodmítá.

**Volající a návaznosti:** Tap Termín příští kontroly.

**Čas a souběh:** Po datu context.mounted, po čase State.mounted; horní datum 1. leden roku +5.

<a id="ui-edc5447ca79ef6d6"></a>
**Otevření dialogu `UI-edc5447ca79ef6d6`** (`showDatePicker`, `profile_page.dart:230`, vlastník `_ProfileViewState._pickAppointment`): **Spouštěč:** dlaždice „Termín příští kontroly“ (`_pickAppointment`). **Druh a obsah:** první krok, `showDatePicker` od dneška do 1. ledna roku za pět let. Výchozí je uložený termín, jinak za 30 dní; minulá výchozí hodnota se posune na nyní. **Zrušení:** zrušení data skončí bez změny. Komentář u prvního hlídače odkazuje na „řádek 372“ s `BlocConsumer.builder`; na HEAD je builder na ř. 444 (platí kód, FIND-D3-2220).

<a id="ui-5fd54f9f4877ee74"></a>
**Otevření dialogu `UI-5fd54f9f4877ee74`** (`showTimePicker`, `profile_page.dart:239`, vlastník `_ProfileViewState._pickAppointment`): **Druh a obsah:** druhý krok, `showTimePicker` s výchozím časem z výchozího data. **Účinek:** do stavu formuláře se uloží vybraný den s vybraným časem; uložení na server a do místního nastavení dělá až Uložit. **Zrušení:** zrušení času přesto uloží vybraný den v 9:00. Rozsah deklarace v kartě výše je posunutý; platí HEAD ř. 226–253 (FIND-D3-2221).

## SYMBOL-85a0134d4d6d4348

`_ProfileViewState._pickAppointment.@setState:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 250–258; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Uloží vybraný den kontroly s časem pickeru nebo 9:00 po zrušení času.

**Vstupy:** Vybrané datum a nullable TimeOfDay.

**Výstup:** void, nový místní DateTime kontroly.

**Postup:** Zatím mění pouze lokální stav formuláře.

**Vedlejší účinky:** Jediný zápis _nextAppointmentAt.

**Chyby a meze:** Null čas znamená 9:00; bez kontroly budoucího okamžiku.

**Volající a návaznosti:** setState uvnitř _pickAppointment.

**Čas a souběh:** Teprve save převede do UTC a epoch millis.

## SYMBOL-b8cf7c2de1fdc738

`_ProfileViewState._showHelpDialog`

```dart
void _showHelpDialog(BuildContext context, String title, String content)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 261–270; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Otevře posuvné modální vysvětlení s předaným titulkem a obsahem a tlačítkem OK.

**Vstupy:** Context a String title/content.

**Výstup:** void po zahájení `showDialog<void>`.

**Postup:** Zavření nemění profil; obsah je textový a může pocházet z lokalizace nebo pevného řetězce.

**Vedlejší účinky:** Otevře modalitu nápovědy.

**Chyby a meze:** Nekontroluje klinickou správnost obecného textu.

**Volající a návaznosti:** Ikony ISF, ICR a maximálních sacharidů.

**Čas a souběh:** Na uzavření dialogu nečeká a nemění profil.

<a id="ui-b0b7324bd8179e0f"></a>
**Otevření dialogu `UI-b0b7324bd8179e0f`** (`showDialog<void>`, `profile_page.dart:256`, vlastník `_ProfileViewState._showHelpDialog`): **Spouštěč:** ikony nápovědy u ISF, ICR a maximálních sacharidů volají `_showHelpDialog` s titulkem a textem. **Druh a obsah:** `showDialog<void>` s titulkem, posuvným textem a tlačítkem „OK“. **Účinek a zrušení:** OK i klepnutí mimo dialog jen zavřou; profil se nemění a metoda na zavření nečeká. Rozsah deklarace v kartě výše je posunutý; platí HEAD ř. 255–264 (FIND-D3-2221).

## SYMBOL-2b72b78e287b92d5

`_ProfileViewState._showHelpDialog.@builder:1`

```dart
(ctx)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 264–268; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Sestaví AlertDialog s nadpisem, posuvným vysvětlením a OK.

**Vstupy:** Dialogový ctx a zachycený title/content.

**Výstup:** AlertDialog s posuvným obsahem a OK.

**Postup:** Modalita nemění hodnoty formuláře.

**Vedlejší účinky:** Pouze tvorba dialogového UI.

**Chyby a meze:** Nevaliduje ani neukládá profil.

**Volající a návaznosti:** builder v _showHelpDialog.

**Čas a souběh:** Textový snímek jedné otevřené nápovědy.

## SYMBOL-4a64ea2b0cbf1348

`_ProfileViewState._showHelpDialog.@builder:1.@onPressed:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 267–267; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Zavře nápovědu přes Navigator.pop jejího kontextu.

**Vstupy:** Zachycený ctx nápovědy.

**Výstup:** void, Navigator.pop dialogu.

**Postup:** Vrací se k rozepsanému formuláři.

**Vedlejší účinky:** Navigační ukončení modality.

**Chyby a meze:** Není potvrzením hodnoty nebo uložení profilu.

**Volající a návaznosti:** Tlačítko OK nápovědy.

**Čas a souběh:** Synchronní událost bez síťového požadavku.

## SYMBOL-95bd75ed8829c70b

`_ProfileViewState._save`

```dart
void _save(BuildContext context)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 272–347; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Chrání úspěšné předchozí načtení, inicializaci a validaci. Z polí vytvoří částečný payload, prázdnou váhu/výšku/HbA1c vynechá, ale ISF/ICR a termín posílá i jako null.

**Vstupy:** Context, canSave, initialized a validovaný Form.

**Výstup:** void, zahájí PUT a místní větve.

**Postup:** Po branách sestaví částečný payload. sex/pregnancy posílá jen při capability; raw male vynutí pregnancy_status=null. Cíle, hodiny a limit vždy, korekční cíl jen nenull. Spustí místní zápisy i body vedle PUT bez společné transakce.

**Vedlejší účinky:** Cílové SecureStorage, termín/připomínky, PUT, DAO a sync.

**Chyby a meze:** Prázdnou váhu/výšku/HbA1c vynechá, ISF/ICR a termín mohou být null; neznámá demografie může narazit na Literal.

**Volající a návaznosti:** Uložit profil přes submit callback.

**Čas a souběh:** Na save před _insertReadings nečeká; místní účinky mohou předcházet odmítnutí PUT, bez původní generace.

## SYMBOL-f5a2a46264c8b1e7

`_ProfileViewState._save.@callback:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 325–328; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Sekvenčně uloží termín do nastavení a až poté přeplánuje připomínky.

**Vstupy:** Zachycené settings a rozepsaný termín.

**Výstup:** `Future<void>` předaný unawaited.

**Postup:** Celý future běží unawaited vedle PUT; nemá společný rollback.

**Vedlejší účinky:** Nejdřív místní termín, pak přeplánování připomínek.

**Chyby a meze:** Bez catch; druhá chyba nevrátí už uložený termín.

**Volající a návaznosti:** Ihned vyvolaná async closure v _save.

**Čas a souběh:** Vnitřně sekvenční, vůči PUT a bodům souběžná.

## SYMBOL-ce6847127d1037d5

`_ProfileViewState._insertReadings`

```dart
Future<void> _insertReadings({double? w, double? hba1c})
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 349–401; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Přidá místní datovaný bod váhy a/nebo HbA1c a při alespoň jednom zápisu spustí synchronizaci bez čekání na výsledek.

**Vstupy:** Nullable double w/hba1c, DAO, AccountScope a SyncService.

**Výstup:** `Future<void>`, nula až dva body.

**Postup:** Váha 20–300 má čas nyní a vynechá se při shodě poslední do 0,001 kg. HbA1c 3–20 má vybraný přesný čas, jinak nyní; shoda vyžaduje číslo do 0,001 i přesný DateTime. Nové body dostávají nový UUID a aktuálního uživatele. Jediný catch může po chybě váhy přeskočit HbA1c; chybu potlačí.

**Vedlejší účinky:** Čte poslední, případně vloží s UUID/userId a spustí sync.

**Chyby a meze:** Jeden catch může po chybě váhy přeskočit HbA1c; resolve SyncService po catch může selhat zvlášť.

**Volající a návaznosti:** _save po zahájení Cubit.save.

**Čas a souběh:** Po await znovu čte aktivní userId bez zachycené generace; pozdější sync má vlastní ochranu.

## SYMBOL-3e86959cea9548b0

`_ProfileViewState._insertReadings.@then:1`

```dart
(_)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 399–399; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Záměrně ignoruje dokončený výsledek synchronizace zahájené profilem.

**Vstupy:** Úspěšný SyncResult ignorovaný parametrem _.

**Výstup:** void, skutečně prázdné tělo.

**Postup:** Přijme hodnotu výsledku a neprovede žádný příkaz.

**Vedlejší účinky:** Žádný další zápis ani zpráva.

**Chyby a meze:** Nevyhodnotí partial/offline výsledek jako chybu profilu.

**Volající a návaznosti:** then na sync Future.

**Čas a souběh:** Až po dokončení sync, na který save nečeká.

## SYMBOL-b41dea9b4d807448

`_ProfileViewState._insertReadings.@onError:1`

```dart
(_)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 399–399; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Ukončí chybovou větev spuštěné synchronizace bez další hlášky profilu.

**Vstupy:** Chyba sync Future ignorovaná parametrem _.

**Výstup:** void, skutečně prázdné tělo.

**Postup:** Přijme chybu Future a neprovede žádný příkaz; UI se zde dále nemění.

**Vedlejší účinky:** Potlačí chybu této Future bez zprávy.

**Chyby a meze:** Nechytá předchozí synchronní resolve `getIt<SyncService>`().

**Volající a návaznosti:** onError v then řetězci _insertReadings.

**Čas a souběh:** Pozdější chyba sync není důkaz výsledku PUT.

## SYMBOL-ca83504c846a1622

`_ProfileViewState.build`

```dart
Widget build(BuildContext context)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 403–916; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Sestaví celý zdravotní formulář včetně pohlaví a těhotenství a reakcí na Cubit.

**Vstupy:** Context, ProfileState a místní hodnoty.

**Výstup:** Scaffold s BlocConsumer a formulářovou větví.

**Postup:** Listener naplní pole jen při prvním loaded; saved ukáže úspěch a error desetisekundovou zprávu bez přepsání rozepsaného textu. Formulář skrývá initial/loading a stav bez hasLoaded nebo inicializace. Pozdější loadError při obou true už sám větev chyby nevyvolá. Nadpis, popis a zdroj korekčního cíle bere od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z ARB (`profileCorrectionTargetTitle`, `profileCorrectionTargetDesc`, `profileCorrectionTargetSource`) v jazyce aplikace, česky beze změny; APK 1.46.2+62 (nainstalované 17. 11. 2026) je má pevně česky.

**Vedlejší účinky:** Render; listener později mění pole a snackbary.

**Chyby a meze:** Obecná privacy věta nezohledňuje místní ukládání ani opt-in darování.

**Volající a návaznosti:** Flutter pro _ProfileViewState.

**Čas a souběh:** Během saving blokuje submit, ne celý formulář.

## SYMBOL-05ee6cd47371b7eb

`_ProfileViewState.build.@listener:1`

```dart
(context, state)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 410–449; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Reaguje na loaded/saved/error: poprvé naplní pole, při uložení ukáže potvrzení a při chybě zachová texty.

**Vstupy:** Nový stav Cubitu, context a _initialized.

**Výstup:** void, případné naplnění nebo hláška.

**Postup:** Chybový SnackBar trvá deset sekund, předchozí se skryje a nabízí Zavřít.

**Vedlejší účinky:** První loaded setState a místní latest, saved zelená zpráva, error červená na 10 s.

**Chyby a meze:** GET null je úspěšně načtený dosud prázdný profil; další loaded nepřepisuje initialized pole.

**Volající a návaznosti:** BlocConsumer.listener.

**Čas a souběh:** Místní latest může doběhnout později; saved potvrzuje PUT, ne ostatní větve.

## SYMBOL-d667e43de67298b3

`_ProfileViewState.build.@listener:1.@setState:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 412–415; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Poprvé převede serverovou mapu do polí a nastaví _initialized=true.

**Vstupy:** state.data prvního loaded.

**Výstup:** void, naplnění a _initialized=true.

**Postup:** Poté rodič spustí asynchronní přednost místních měření.

**Vedlejší účinky:** Volá populate a nastaví příznak.

**Chyby a meze:** Cast chyba před přiřazením může zabránit inicializaci.

**Volající a návaznosti:** setState prvního loaded.

**Čas a souběh:** Synchronní; teprve potom se spustí místní latest.

## SYMBOL-a431f62eed884dbb

`_ProfileViewState.build.@builder:1`

```dart
(context, state)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 450–913; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Volí spinner, chybovou plochu nebo celý editovatelný formulář podle status/hasLoaded/_initialized.

**Vstupy:** ProfileState, controllery a místní volby.

**Výstup:** Spinner, vstupní chyba nebo Form.

**Postup:** Samotné loadError po předchozím úspěchu není zvláštní podmínka ukrytí formuláře. Nadpis, popis a zdroj korekčního cíle bere od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z ARB (`profileCorrectionTargetTitle`, `profileCorrectionTargetDesc`, `profileCorrectionTargetSource`) v jazyce aplikace, česky beze změny; APK 1.46.2+62 (nainstalované 17. 11. 2026) je má pevně česky.

**Vedlejší účinky:** Vytvoří aktuální widgetovou větev.

**Chyby a meze:** Po initial/loading rozhoduje hasLoaded a initialized, nikoli samotný pozdější loadError.

**Volající a návaznosti:** BlocConsumer.builder.

**Čas a souběh:** Capability pochází z prvního naplnění; při saving ostatní pole zůstávají editovatelná.

## SYMBOL-b31f0a1606192353

`_ProfileViewState.build.@builder:1.@onRetry:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 461–461; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Vyvolá další load aktuálního Cubitu.

**Vstupy:** Context aktuálního ProfileCubit.

**Výstup:** `Future<void>` z load, UI cestou ignorovaná.

**Postup:** Opakuje serverové načtení, sám nic neukládá.

**Vedlejší účinky:** Nový GET profilu.

**Chyby a meze:** Nespouští PUT ani nepotvrzuje dostupnost před dokončením.

**Volající a návaznosti:** Zkusit znovu v ProfileLoadErrorView.

**Čas a souběh:** Cubit přejde do loading; callback nemá vlastní timeout.

## SYMBOL-f5bf5d1913698e71

`_ProfileViewState.build.@builder:1.@validator:1`

```dart
(v)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 489–496; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Validuje nepovinnou váhu převodem čárky na tečku a mezemi 20–300 kg.

**Vstupy:** Nullable text váhy.

**Výstup:** String chyby nebo null.

**Postup:** Prázdný text dovolí; neplatný formát nebo rozsah vrátí českou chybu.

**Vedlejší účinky:** Lokální parse s čárkou převedenou na tečku.

**Chyby a meze:** Prázdné dovolí; neplatný formát a mimo 20–300 odmítne, bez obecného isFinite guardu.

**Volající a návaznosti:** Form.validate a váhové pole.

**Čas a souběh:** Synchronní před ukládáním.

## SYMBOL-d25db1888215434b

`_ProfileViewState.build.@builder:1.@validator:2`

```dart
(v)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 511–518; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Validuje nepovinnou výšku 50–250 cm, přijímá desetinnou čárku.

**Vstupy:** Nullable text výšky.

**Výstup:** String chyby nebo null.

**Postup:** Při prázdném textu neblokuje formulář.

**Vedlejší účinky:** Pouze parse a kontrola 50–250 cm.

**Chyby a meze:** Prázdné dovolí; jde o technické meze, ne doporučení.

**Volající a návaznosti:** Form.validate a pole výšky.

**Čas a souběh:** Prázdná výška později vynechá payload a starou automaticky nemaže.

## SYMBOL-5a6d2abd673b654a

`_ProfileViewState.build.@builder:1.@onTap:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 533–537; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Otevře výběr data narození se stávající hodnotou.

**Vstupy:** Context a stávající _birthDate.

**Výstup:** `Future<void>` z pickeru.

**Postup:** Úspěšný výběr se přenese následujícím onPicked do stavu.

**Vedlejší účinky:** Otevře kalendář narození.

**Chyby a meze:** Nekontroluje vztah narození a diagnózy.

**Volající a návaznosti:** ListTile Datum narození.

**Čas a souběh:** Změna až onPicked, žádné trvalé uložení tapem.

## SYMBOL-2bd463eb03675fc2

`_ProfileViewState.build.@builder:1.@onTap:1.@onPicked:1`

```dart
(d)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 536–536; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Přiřadí vybrané datum narození do _birthDate.

**Vstupy:** Vybrané datum narození d.

**Výstup:** void, delegace do setState.

**Postup:** Callback onPicked i vnitřní setState patří témuž lokálnímu kroku; žádný zápis serveru.

**Vedlejší účinky:** Předává místní změnu narození.

**Chyby a meze:** Vnější picker nemá mounted před callbackem.

**Volající a návaznosti:** onPicked narození.

**Čas a souběh:** Po await kalendáře; server až pozdější save.

## SYMBOL-e6bd1217213d9454

`_ProfileViewState.build.@builder:1.@onTap:1.@onPicked:1.@setState:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 536–536; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Přiřadí vybrané datum narození do _birthDate.

**Vstupy:** Zachycené datum d.

**Výstup:** void, _birthDate=d.

**Postup:** Callback onPicked i vnitřní setState patří témuž lokálnímu kroku; žádný zápis serveru.

**Vedlejší účinky:** Jediné přiřazení State.

**Chyby a meze:** Nemění zmrazené věkové pásmo existujícího dárce.

**Volající a návaznosti:** Vnořený setState narození.

**Čas a souběh:** Synchronní část stejné volby, nikoli další uživatelská operace.

## SYMBOL-35514b916e7565e7

`_ProfileViewState.build.@builder:1.@onPohlavi:1`

```dart
(v)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 545–545; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Převezme změnu pohlaví z nového pole profilu.

**Vstupy:** Nullable pohlaví v z dropdownu.

**Výstup:** void, delegace do setState.

**Postup:** Zavolá setState s přiřazením _pohlavi=v; těhotenství v této akci nemaže.

**Vedlejší účinky:** Mění místní pohlaví a závislé zobrazení.

**Chyby a meze:** Samo nemaže _tehotenstvi a neposílá PUT.

**Volající a návaznosti:** PohlaviTehotenstviPole.onPohlavi.

**Čas a souběh:** Male skryje pole, stará místní hodnota může znovu vyjít najevo po návratu.

## SYMBOL-471ec11156366421

`_ProfileViewState.build.@builder:1.@onPohlavi:1.@setState:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 545–545; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Provede vlastní místní zápis zvoleného pohlaví.

**Vstupy:** Zachycený nullable String v.

**Výstup:** void, _pohlavi=v.

**Postup:** Přiřadí _pohlavi=v bez další podmínky.

**Vedlejší účinky:** Jediné přiřazení místního kódu.

**Chyby a meze:** Bez normalizace neznámého kódu nebo čištění těhotenství.

**Volající a návaznosti:** setState uvnitř onPohlavi.

**Čas a souběh:** Synchronní před dalším build; payload určí až save.

## SYMBOL-d8359dba9da9a094

`_ProfileViewState.build.@builder:1.@onTehotenstvi:1`

```dart
(v)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 546–546; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Převezme změnu volitelného stavu těhotenství.

**Vstupy:** Nullable těhotenství v z dropdownu.

**Výstup:** void, delegace do setState.

**Postup:** Zavolá setState s přiřazením _tehotenstvi=v.

**Vedlejší účinky:** Mění pouze rozepsané těhotenství.

**Chyby a meze:** Volba sama není souhlas nebo povolení cycle.

**Volající a návaznosti:** PohlaviTehotenstviPole.onTehotenstvi.

**Čas a souběh:** Skrytí pole samo nezruší dosavadní hodnotu ve State.

## SYMBOL-39c5f5fe5136af5a

`_ProfileViewState.build.@builder:1.@onTehotenstvi:1.@setState:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 546–546; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Provede místní přiřazení kódu těhotenství.

**Vstupy:** Zachycený nullable String v.

**Výstup:** void, _tehotenstvi=v.

**Postup:** Přiřadí _tehotenstvi=v bez další validace.

**Vedlejší účinky:** Jediné místní přiřazení.

**Chyby a meze:** Nevytváří menstruaci nebo zdravotní odhad.

**Volající a návaznosti:** setState uvnitř onTehotenstvi.

**Čas a souběh:** Při raw male save pošle null bez změny této proměnné.

## SYMBOL-12a2d1b992d52e4f

`_ProfileViewState.build.@builder:1.@onTap:2`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 566–570; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Otevře historický picker data diagnózy.

**Vstupy:** Context a _diabetesOnsetDate.

**Výstup:** `Future<void>` historického pickeru.

**Postup:** Nemění datum narození; vzájemnou chronologii zde nekontroluje.

**Vedlejší účinky:** Otevře datum diagnózy.

**Chyby a meze:** Bez kontroly pořadí vůči narození nebo začátku darovaných dat.

**Volající a návaznosti:** ListTile Datum diagnózy DM1.

**Čas a souběh:** Editace sama nepřepočítá zmrazené pásmo identity dárce.

## SYMBOL-f726b2ca47d74dec

`_ProfileViewState.build.@builder:1.@onTap:2.@onPicked:1`

```dart
(d)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 569–569; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Přiřadí datum diagnózy do _diabetesOnsetDate.

**Vstupy:** Vybrané datum diagnózy d.

**Výstup:** void, delegace změny State.

**Postup:** Lokální editace se pošle až přes _save.

**Vedlejší účinky:** Předá datum do místní editace.

**Chyby a meze:** Nemá vlastní catch ani mounted.

**Volající a návaznosti:** onPicked diagnózy.

**Čas a souběh:** Po pickeru, před případným save.

## SYMBOL-48374abc22f3262c

`_ProfileViewState.build.@builder:1.@onTap:2.@onPicked:1.@setState:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 569–569; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Přiřadí datum diagnózy do _diabetesOnsetDate.

**Vstupy:** Zachycené DateTime d.

**Výstup:** void, _diabetesOnsetDate=d.

**Postup:** Lokální editace se pošle až přes _save.

**Vedlejší účinky:** Jediné přiřazení.

**Chyby a meze:** Nezapisuje historii konfigurace ani identitu dárce.

**Volající a návaznosti:** Vnořený setState diagnózy.

**Čas a souběh:** Synchronní krok jedné volby.

## SYMBOL-553c023a8e62a565

`_ProfileViewState.build.@builder:1.@onPressed:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 597–598; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Vymaže lokálně termín příští kontroly.

**Vstupy:** Context a dosavadní termín.

**Výstup:** void, delegace vyčištění.

**Postup:** Až uložení odešle null a přenastaví místní připomínky.

**Vedlejší účinky:** Požádá o místní null termínu.

**Chyby a meze:** Ještě neruší serverový termín ani připomínky.

**Volající a návaznosti:** Ikona Zrušit termín.

**Čas a souběh:** Trvalý účinek až save; opuštění jej nepotvrdí.

## SYMBOL-5cfb789685e15f54

`_ProfileViewState.build.@builder:1.@onPressed:1.@setState:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 598–598; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Provede _nextAppointmentAt=null v setState.

**Vstupy:** Bez dalších parametrů.

**Výstup:** void, _nextAppointmentAt=null.

**Postup:** Jde o vnitřní callback tlačítka zrušení termínu.

**Vedlejší účinky:** Vyčistí termín ve State.

**Chyby a meze:** Nemění narození, diagnózu nebo odběr.

**Volající a návaznosti:** setState ikony kontroly.

**Čas a souběh:** Následný save vždy odešle null pro vyčištění termínu.

## SYMBOL-df124e921dce19c7

`_ProfileViewState.build.@builder:1.@onTap:3`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 603–603; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Spustí dvoustupňový picker kontroly.

**Vstupy:** Context a rozepsaný termín.

**Výstup:** `Future<void>` z _pickAppointment.

**Postup:** Zrušení výběru času má výchozí 9:00; zrušení data skončí.

**Vedlejší účinky:** Otevře den a pak čas kontroly.

**Chyby a meze:** Zrušení času použije 9:00, zrušení data nemění termín.

**Volající a návaznosti:** Tap dlaždice kontroly.

**Čas a souběh:** Výběr je ještě možné změnit nebo neuložit.

## SYMBOL-93828f980081f058

`_ProfileViewState.build.@builder:1.@validator:3`

```dart
(v)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 622–629; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Validuje nepovinné HbA1c 3–20 procent.

**Vstupy:** Nullable HbA1c text v procentech.

**Výstup:** String chyby nebo null.

**Postup:** Prázdné se neodesílá; hodnota v mmol/mol se automaticky nepřevede.

**Vedlejší účinky:** Parse čárky a rozsah 3–20 %.

**Chyby a meze:** Prázdné dovolí, mmol/mol nepřevádí a nepotvrzuje serverové přijetí.

**Volající a návaznosti:** Form.validate a HbA1c pole.

**Čas a souběh:** Synchronní, datum odběru je samostatná volba.

## SYMBOL-ddf3bf3644245ece

`_ProfileViewState.build.@builder:1.@onTap:4`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 644–648; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Otevře picker data laboratorního odběru.

**Vstupy:** Context a _hba1cDate.

**Výstup:** `Future<void>` z _pickDate.

**Postup:** V tomto profilu končí včerejškem, odlišně od trendového přidávání.

**Vedlejší účinky:** Otevře datum odběru.

**Chyby a meze:** Kalendář profilu končí včerejškem, grafový formulář má jiné meze.

**Volající a návaznosti:** ListTile Datum odběru HbA1c.

**Čas a souběh:** Nevkládá bod ani neodesílá profil.

## SYMBOL-0aa42a3fc198e950

`_ProfileViewState.build.@builder:1.@onTap:4.@onPicked:1`

```dart
(d)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 647–647; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Přiřadí vybraný datum odběru.

**Vstupy:** Vybrané datum d.

**Výstup:** void, delegace do setState.

**Postup:** OnPicked a setState jsou dva inventurní symboly téhož kroku; lokální historie později porovnává přesný DateTime.

**Vedlejší účinky:** Předává _hba1cDate.

**Chyby a meze:** Bez samostatného mounted před setState.

**Volající a návaznosti:** onPicked odběru.

**Čas a souběh:** Přesný DateTime později vstoupí do lokální duplicity.

## SYMBOL-07bb41a9312a0364

`_ProfileViewState.build.@builder:1.@onTap:4.@onPicked:1.@setState:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 647–647; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Přiřadí vybraný datum odběru.

**Vstupy:** Zachycené DateTime d.

**Výstup:** void, _hba1cDate=d.

**Postup:** OnPicked a setState jsou dva inventurní symboly téhož kroku; lokální historie později porovnává přesný DateTime.

**Vedlejší účinky:** Jediné přiřazení.

**Chyby a meze:** Neprovádí konverzi HbA1c ani DAO insert.

**Volající a návaznosti:** Vnořený setState odběru.

**Čas a souběh:** Serverový den a přesný místní čas mají různé role.

## SYMBOL-203a291431e103ab

`_ProfileViewState.build.@builder:1.@onPressed:2`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 653–653; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Přejde na /hba1c-weight-trend.

**Vstupy:** Context s GoRouter.

**Výstup:** `Future<Object?>` z context.push, UI cestou ignorovaná.

**Postup:** Navigace sama nevytváří nový bod.

**Vedlejší účinky:** Navigace na /hba1c-weight-trend.

**Chyby a meze:** Navigace neukládá formulář ani nezakládá bod.

**Volající a návaznosti:** HbA1c & váha — vývoj.

**Čas a souběh:** Návrat sám neresetuje initialized a nespustí nové latest.

## SYMBOL-fa99eda7a2d9c2ef

`_ProfileViewState.build.@builder:1.@onLowChanged:1`

```dart
(v)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 667–667; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Převezme změnu dolní meze osobního pásma.

**Vstupy:** Double v dolní meze.

**Výstup:** void, delegace do setState.

**Postup:** Změní pouze _targetLow; existující korekční cíl zde nepřizpůsobí.

**Vedlejší účinky:** Předává _targetLow=v.

**Chyby a meze:** Neupravuje starý korekční cíl.

**Volající a návaznosti:** onLowChanged pásma.

**Čas a souběh:** Pouze místní změna do save.

## SYMBOL-007edb8c84fb0154

`_ProfileViewState.build.@builder:1.@onLowChanged:1.@setState:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 667–667; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Převezme změnu dolní meze osobního pásma.

**Vstupy:** Zachycená double v.

**Výstup:** void, _targetLow=v.

**Postup:** Změní pouze _targetLow; existující korekční cíl zde nepřizpůsobí.

**Vedlejší účinky:** Jediný zápis dolní meze.

**Chyby a meze:** Bez clamp _targetPostmeal.

**Volající a návaznosti:** Vnořený setState onLowChanged.

**Čas a souběh:** Synchronní před přestavbou korekčního slideru.

## SYMBOL-8024235b51690c8e

`_ProfileViewState.build.@builder:1.@onHighChanged:1`

```dart
(v)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 668–668; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Převezme změnu horní meze osobního pásma.

**Vstupy:** Double v horní meze.

**Výstup:** void, delegace do setState.

**Postup:** Změní pouze _targetHigh; existující korekční cíl zde nepřizpůsobí.

**Vedlejší účinky:** Předává _targetHigh=v.

**Chyby a meze:** Nevynuluje ani neupraví korekční cíl.

**Volající a návaznosti:** onHighChanged pásma.

**Čas a souběh:** Místní změna není automatický PUT.

## SYMBOL-c1a40915f47ca955

`_ProfileViewState.build.@builder:1.@onHighChanged:1.@setState:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 668–668; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Převezme změnu horní meze osobního pásma.

**Vstupy:** Zachycená double v.

**Výstup:** void, _targetHigh=v.

**Postup:** Změní pouze _targetHigh; existující korekční cíl zde nepřizpůsobí.

**Vedlejší účinky:** Jediné přiřazení horní meze.

**Chyby a meze:** Nevaliduje ostatní načtené hodnoty.

**Volající a návaznosti:** Vnořený setState onHighChanged.

**Čas a souběh:** Synchronní před dalším build.

## SYMBOL-d36982c2295d1ad7

`_ProfileViewState.build.@builder:1.@onReset:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 669–672; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Vrátí osobní pásmo na 3,9–10,0.

**Vstupy:** Pevné resetové meze.

**Výstup:** void, delegace resetu.

**Postup:** Neodstraní ruční ISF/ICR ani korekční cíl.

**Vedlejší účinky:** Mění pásmo na 3.9 a 10.0.

**Chyby a meze:** Nemaže ISF/ICR, korekční cíl nebo prahy alarmů.

**Volající a návaznosti:** Reset ADA v osobním pásmu.

**Čas a souběh:** Uložení až submit; nejde o osobní léčebné doporučení.

## SYMBOL-55e21a58932cc08c

`_ProfileViewState.build.@builder:1.@onReset:1.@setState:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 669–672; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Vrátí osobní pásmo na 3,9–10,0.

**Vstupy:** Dvě pevné double 3.9 a 10.0.

**Výstup:** void, přepsané obě meze.

**Postup:** Neodstraní ruční ISF/ICR ani korekční cíl.

**Vedlejší účinky:** Dva synchronní zápisy State.

**Chyby a meze:** Starý target_postmeal mimo nové pásmo neclampuje.

**Volající a návaznosti:** Vnořený setState resetu.

**Čas a souběh:** Další build použije nové meze korekčního slideru.

## SYMBOL-22f908567a419848

`_ProfileViewState.build.@builder:1.@onChanged:1`

```dart
(v)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 696–696; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Převezme posuvník korekčního cíle a zaokrouhlí jej na jedno desetinné místo.

**Vstupy:** Double v posuvníku korekčního cíle.

**Výstup:** void, delegace zaokrouhlení.

**Postup:** Min/max má z osobního pásma; krok je odvozen z rozdílu *10, s počtem dílků 1–200.

**Vedlejší účinky:** Změní target_postmeal přes setState.

**Chyby a meze:** Nepočítá novou inzulinovou dávku.

**Volající a návaznosti:** onChanged Korekčního cíle.

**Čas a souběh:** Hodnota se odešle až při save.

## SYMBOL-7955868a6a9ba5bf

`_ProfileViewState.build.@builder:1.@onChanged:1.@setState:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 696–696; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Převezme posuvník korekčního cíle a zaokrouhlí jej na jedno desetinné místo.

**Vstupy:** Zachycená double v.

**Výstup:** void, parse toStringAsFixed(1) do _targetPostmeal.

**Postup:** Min/max má z osobního pásma; krok je odvozen z rozdílu *10, s počtem dílků 1–200.

**Vedlejší účinky:** Jediný místní zápis na jednu desetinu.

**Chyby a meze:** Nemění osobní pásmo ani všechny léčebné parametry.

**Volající a návaznosti:** Vnořený setState korekce.

**Čas a souběh:** Synchronní při události posuvníku.

## SYMBOL-956c0c96960bacf0

`_ProfileViewState.build.@builder:1.@onPressed:3`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 726–731; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Otevře ISF nápovědu z lokalizovaného profileIsfHelpBody.

**Vstupy:** Context a l10n.profileIsfHelpBody.

**Výstup:** void, otevřená nápověda ISF.

**Postup:** Předaný text nevypočítává ani nemění parametr.

**Vedlejší účinky:** Zahájí textový dialog.

**Chyby a meze:** Obecný popis není důkaz zvoleného zdroje konkrétního návrhu dávky.

**Volající a návaznosti:** Suffix ikona ISF.

**Čas a souběh:** Text se čte při stisku, parametr se tím nemění.

## SYMBOL-5d4978ce1aee8195

`_ProfileViewState.build.@builder:1.@validator:4`

```dart
(v)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 738–746; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Validuje ruční ISF 0,5–10; prázdný či whitespace text znamená automatickou cestu.

**Vstupy:** Nullable text ISF.

**Výstup:** String chyby nebo null.

**Postup:** Double.tryParse umí NaN, které nepřekročí porovnávací meze a lokální validator ho pustí; serverový finite guard je jiná vrstva.

**Vedlejší účinky:** Parse čárky a kontrola 0.5–10.0.

**Chyby a meze:** Trim-prázdné přijme; parsovatelné NaN porovnání neodmítne, server má finite guard.

**Volající a návaznosti:** Form.validate, ruční ISF.

**Čas a souběh:** Null později odstraní ruční hodnotu, nezaručí dostupný odhad.

## SYMBOL-7b8c0a7403d781b7

`_ProfileViewState.build.@builder:1.@onPressed:4`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 758–765; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Otevře pevnou českou ICR nápovědu s Rule of 500 a uvedeným typickým rozpětím 8–15.

**Vstupy:** Context a pevná česká ICR nápověda.

**Výstup:** void, otevřený dialog.

**Postup:** Jde o text implementace, ne univerzální doporučení této dokumentace ani nově odborně ověřené rozpětí.

**Vedlejší účinky:** Volá _showHelpDialog s Rule of 500.

**Chyby a meze:** Text není osobní doporučení ani záruka této větve kalkulačky.

**Volající a návaznosti:** Suffix ikona ICR.

**Čas a souběh:** Bez síťové operace a přepočtu parametru.

## SYMBOL-9f3b4f0bca815a0c

`_ProfileViewState.build.@builder:1.@validator:5`

```dart
(v)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 770–778; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Validuje ruční ICR 0,1–50 s možností prázdného automatického vstupu.

**Vstupy:** Nullable text ICR.

**Výstup:** String chyby nebo null.

**Postup:** Stejná mezera pro NaN jako u ISF; místní přijatelnost není důkaz přijetí serverem.

**Vedlejší účinky:** Parse čárky a rozsah 0.1–50.0.

**Chyby a meze:** Prázdné přijme; NaN může projít porovnáními, finite je další serverová vrstva.

**Volající a návaznosti:** Form.validate, ICR.

**Čas a souběh:** I nedotčené předvyplněné ICR save odešle znovu.

## SYMBOL-51868183494e15b0

`_ProfileViewState.build.@builder:1.@generate:1`

```dart
(i)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 795–795; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Vytvoří jednu číselnou hodinu nabídky začátku okna.

**Vstupy:** Index i od 0 do 18.

**Výstup:** Int i+5, hodina 5 až 23.

**Postup:** Pro index vrátí i + 5.

**Vedlejší účinky:** Čistá aritmetika.

**Chyby a meze:** Neověřuje konec okna.

**Volající a návaznosti:** List.generate nabídky Začátek.

**Čas a souběh:** Jedna deklarace pro 19 položek, nikoli 19 nových funkcí.

## SYMBOL-61b6c9b337d04b7f

`_ProfileViewState.build.@builder:1.@map:1`

```dart
(h)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 795–797; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Vykreslí jednu nabídnutou hodinu začátku okna.

**Vstupy:** Celá hodina h z generate začátku.

**Výstup:** `DropdownMenuItem<double>` s HH:00.

**Postup:** Převede h na double a text hodiny doplní zleva nulou na dvě číslice s :00.

**Vedlejší účinky:** Pouze tvorba položky.

**Chyby a meze:** Neřeší serverovou hodinu mimo nabídku.

**Volající a návaznosti:** map nabídky Začátek.

**Čas a souběh:** Zápis _eatStart provádí až onChanged.

## SYMBOL-837b6b3673f185ce

`_ProfileViewState.build.@builder:1.@onChanged:2`

```dart
(v)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 799–799; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Převezme nenulově zvolený začátek stravovacího okna.

**Vstupy:** Nullable double v ze začátku.

**Výstup:** void, při nenull v setState.

**Postup:** Nekontroluje pořadí vzhledem ke konci; null výběr ignoruje.

**Vedlejší účinky:** Mění místní začátek okna.

**Chyby a meze:** Null ignoruje a nevyžaduje start před end.

**Volající a návaznosti:** DropdownButton Začátek.

**Čas a souběh:** Bez automatického serverového uložení.

## SYMBOL-fb101e2f47117f7a

`_ProfileViewState.build.@builder:1.@onChanged:2.@setState:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 799–799; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Převezme nenulově zvolený začátek stravovacího okna.

**Vstupy:** Nenulová double v po podmínce.

**Výstup:** void, _eatStart=v.

**Postup:** Nekontroluje pořadí vzhledem ke konci; null výběr ignoruje.

**Vedlejší účinky:** Jediné přiřazení.

**Chyby a meze:** Neupravuje _eatEnd ani pravidla reportu.

**Volající a návaznosti:** Vnořený setState začátku.

**Čas a souběh:** Synchronní před přestavbou popisku.

## SYMBOL-9e05952ffadcf004

`_ProfileViewState.build.@builder:1.@generate:2`

```dart
(i)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 813–813; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Vytvoří jednu číselnou hodinu nabídky konce okna.

**Vstupy:** Index i od 0 do 18.

**Výstup:** Int i+5, hodina 5 až 23.

**Postup:** Pro index vrátí i + 5.

**Vedlejší účinky:** Čistý výpočet nabídky.

**Chyby a meze:** Není časovačem nebo plánem jídla.

**Volající a návaznosti:** List.generate nabídky Konec.

**Čas a souběh:** Jedna deklarace pro všech 19 hodnot.

## SYMBOL-11426ec18349e8c2

`_ProfileViewState.build.@builder:1.@map:2`

```dart
(h)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 813–815; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Vykreslí jednu volbu konce stravovacího okna.

**Vstupy:** Celá hodina h z generate konce.

**Výstup:** `DropdownMenuItem<double>` s HH:00.

**Postup:** Použije h.toDouble a dvoumístnou hodinu doplněnou :00.

**Vedlejší účinky:** Pouze vytvoření položky.

**Chyby a meze:** Neověřuje vztah ke zvolenému začátku.

**Volající a návaznosti:** map nabídky Konec.

**Čas a souběh:** Synchronní, nic neukládá.

## SYMBOL-6a31f4fa66b59472

`_ProfileViewState.build.@builder:1.@onChanged:3`

```dart
(v)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 817–817; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Převezme nenulově zvolený konec stravovacího okna.

**Vstupy:** Nullable double v konce.

**Výstup:** void, při nenull v setState.

**Postup:** Nemění začátek a společná validace chybí.

**Vedlejší účinky:** Místní editace konce okna.

**Chyby a meze:** Null ignoruje; společná validace pořadí chybí.

**Volající a návaznosti:** DropdownButton Konec.

**Čas a souběh:** Payload vznikne až při submit.

## SYMBOL-1bf443f128a51fc1

`_ProfileViewState.build.@builder:1.@onChanged:3.@setState:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 817–817; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Převezme nenulově zvolený konec stravovacího okna.

**Vstupy:** Nenulová double v.

**Výstup:** void, _eatEnd=v.

**Postup:** Nemění začátek a společná validace chybí.

**Vedlejší účinky:** Jediný místní zápis.

**Chyby a meze:** Sám neinterpretuje interval přes půlnoc.

**Volající a návaznosti:** Vnořený setState konce.

**Čas a souběh:** Synchronní změna s budoucím vlivem na report po uložení.

## SYMBOL-477b95bec189eb64

`_ProfileViewState.build.@builder:1.@onPressed:5`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 844–850; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Otevře nápovědu limitu sacharidů s účelem ochrany překlepu a rozsahem 50–2000.

**Vstupy:** Context a vysvětlení sacharidového stropu.

**Výstup:** void, otevřený dialog.

**Postup:** Výchozí 500 je aplikační limit, nikoli doporučená porce.

**Vedlejší účinky:** Zahájí _showHelpDialog.

**Chyby a meze:** 50–2000 a default 500 nejsou doporučenou porcí.

**Volající a návaznosti:** Suffix ikona Max. sacharidy na jídlo.

**Čas a souběh:** Bez změny controlleru nebo serveru.

## SYMBOL-f07aafad3e824b6f

`_ProfileViewState.build.@builder:1.@validator:6`

```dart
(v)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 853–860; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Vyžaduje celé číslo 50–2000, prázdný text dovolí jako budoucí default 500.

**Vstupy:** Nullable String limitu sacharidů.

**Výstup:** String chyby nebo null.

**Postup:** Odmítá desetinný formát i chybný rozsah; originální callback prověřen.

**Vedlejší účinky:** Trim, int.tryParse a meze 50–2000.

**Chyby a meze:** Prázdné přijme; desetinný nebo nečíselný formát odmítne.

**Volající a návaznosti:** Form.validate a sacharidový limit.

**Čas a souběh:** Prázdný save následně použije 500 g.

## SYMBOL-b2f5b303d51334c0

`_ProfileViewState.build.@builder:1.@callback:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 896–896; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Vyvolá _save s kontextem, pouze když canSave umožňuje stisk.

**Vstupy:** Context; callback existuje pouze při canSave.

**Výstup:** void po zahájení _save.

**Postup:** Samotná metoda znovu hlídá canSave, inicializaci a validaci.

**Vedlejší účinky:** Spustí PUT a místní větve.

**Chyby a meze:** Save opět hlídá initialized a validate; stisk nezaručuje úspěch.

**Volající a návaznosti:** Tlačítko Uložit profil.

**Čas a souběh:** Bez await výsledku PUT; saving blokuje druhý submit.

## SYMBOL-5dad357639315220

`ProfileLoadErrorView`

```dart
class ProfileLoadErrorView extends StatelessWidget
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 919–965; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Chybová plocha pro dosud nenačtený profil s hláškou a opakováním, bez tlačítka uložit.

**Vstupy:** Required onRetry, nullable message a key.

**Výstup:** StatelessWidget vstupní chyby.

**Postup:** Samotná plocha nerozhoduje, kdy se zobrazí; to je podmínka rodičovského buildu.

**Vedlejší účinky:** Jen prezentace a možnost dalšího load.

**Chyby a meze:** Samotný widget nerozhoduje o hasLoaded.

**Volající a návaznosti:** Chybová větev profilu.

**Čas a souběh:** Brána před prvním naplněním není rollback pozdějšího save.

## SYMBOL-6a080d6e54b4e291

`ProfileLoadErrorView.new`

```dart
const ProfileLoadErrorView({
    super.key,
    required this.onRetry,
    this.message,
  })
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 922–926; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Přijme povinný callback opakování a nepovinný text chyby/klíč.

**Vstupy:** super.key, required VoidCallback onRetry, String? message.

**Výstup:** Konstantně konstruovatelný ProfileLoadErrorView.

**Postup:** Text chyby neinterpretuje jako datový příkaz.

**Vedlejší účinky:** Jen uchování konfigurace.

**Chyby a meze:** Konstruktor neprovádí retry.

**Volající a návaznosti:** Builder při !hasLoaded nebo !_initialized.

**Čas a souběh:** Lokalizace se získá až při build.

## SYMBOL-38bc49271ef27382

`ProfileLoadErrorView.build`

```dart
Widget build(BuildContext context)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 931–964; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Vykreslí ikonu odpojení, lokalizovaný nadpis, vlastní či výchozí zprávu a lokalizované sdělení, že nic nebylo uloženo.

**Vstupy:** Context/l10n a message/onRetry.

**Výstup:** Center s chybovým textem a tlačítkem.

**Postup:** Tlačítko se stabilním klíčem profile_retry_button volá onRetry. Tvrzení nic neuloženo se týká této vstupní chybové plochy, ne všech pozdějších místních účinků _save.

**Vedlejší účinky:** Render, až stisk spustí retry.

**Chyby a meze:** Věta o neukládání se týká této vstupní brány, ne pozdějších místních účinků.

**Volající a návaznosti:** Flutter pro ProfileLoadErrorView.

**Čas a souběh:** Aktuální jazyk při sestavení, bez časovače.

## SYMBOL-2f1f566b0a2a570b

`_SectionHeader`

```dart
class _SectionHeader extends StatelessWidget
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 967–985; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Vzhledový prvek názvu sekce profilu.

**Vstupy:** Required String title.

**Výstup:** StatelessWidget _SectionHeader.

**Postup:** Nenese výpočet ani datový stav.

**Vedlejší účinky:** Bez datového účinku.

**Chyby a meze:** Není samostatnou ukládací akcí.

**Volající a návaznosti:** Sekce formuláře.

**Čas a souběh:** Neměnná konfigurace daného widgetu.

## SYMBOL-c7924069781f4688

`_SectionHeader.new`

```dart
const _SectionHeader(this.title)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 968–968; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Uloží povinný nadpis title.

**Vstupy:** Poziční String title.

**Výstup:** Konstantně konstruovatelný _SectionHeader.

**Postup:** Bez síťových či místních zápisů.

**Vedlejší účinky:** Přiřazení title.

**Chyby a meze:** Nevaliduje nebo nepřekládá text.

**Volající a návaznosti:** Hlavičky ve formuláři.

**Čas a souběh:** Konstruktor nemá async práci.

## SYMBOL-2dc67d89ccdadd76

`_SectionHeader.build`

```dart
Widget build(BuildContext context)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 971–984; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Vykreslí nadpis s mezerami, primární barvou tématu a tučným menším písmem.

**Vstupy:** Context s tématem a uložený title.

**Výstup:** Padding s Text.

**Postup:** Výsledek je pouze Widget. Nezaručuje otestovanou čitelnost při zvětšení písma.

**Vedlejší účinky:** Pouze render.

**Chyby a meze:** Neprokazuje čitelnost na konkrétním telefonu.

**Volající a návaznosti:** Flutter pro hlavičku.

**Čas a souběh:** Synchronní bez persistence.

## SYMBOL-c6ee6ac11860affa

`_TargetRangeSlider`

```dart
class _TargetRangeSlider extends StatelessWidget
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 987–1062; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Vzhledová a vstupní část osobního pásma se dvěma hodnotami a třemi callbacks.

**Vstupy:** Dvě double meze a tři callbacky.

**Výstup:** StatelessWidget dvou posuvníků.

**Postup:** Navzdory historickému komentáři sám nezapisuje server ani SecureStorage; mění hodnoty rodiče přes callbacks.

**Vedlejší účinky:** Změny deleguje rodiči.

**Chyby a meze:** Historický komentář není přímým zápisem SecureStorage.

**Současný kód** (HEAD `472c9978d`; je i ve vydaném APK 1.44.0+58): Popisky dolní a horní meze i štítky posuvníků formátuje `mmolUi` (jedno místo, čárka podle jazyka); hodnoty mezí se nemění.

**Volající a návaznosti:** _ProfileViewState.build.

**Čas a souběh:** Trvalé uložení až rodičovské save.

## SYMBOL-9ef0256c9948a03a

`_TargetRangeSlider.new`

```dart
const _TargetRangeSlider({
    required this.targetLow,
    required this.targetHigh,
    required this.onLowChanged,
    required this.onHighChanged,
    required this.onReset,
  })
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 989–995; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Přijme obě meze a callbacks pro dolní/horní změnu a reset.

**Vstupy:** Required meze, dva `ValueChanged<double>` a VoidCallback reset.

**Výstup:** Konstantně konstruovatelný _TargetRangeSlider.

**Postup:** Nekontroluje, zda předané hodnoty leží v rozsazích sliderů.

**Vedlejší účinky:** Pouze konfigurace hodnot/callbacků.

**Chyby a meze:** Nevaliduje vstup vůči min/max sliderů.

**Volající a návaznosti:** Sestavení pásma v profilu.

**Čas a souběh:** Hodnoty předá příštímu build bez clamp.

## SYMBOL-8acb3400850ad9e2

`_TargetRangeSlider.build`

```dart
Widget build(BuildContext context)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 1003–1061; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Zobrazí dolní posuvník 3,5–5,0 po 0,1, horní 7,0–15,0 po 0,1 a Reset ADA.

**Vstupy:** Context/theme a pět konfigurací.

**Výstup:** Column se dvěma Slider, resetem a texty.

**Postup:** Callbacks pustí změnu jen s přísně větším odstupem než 1 mmol/l. Reset v rodiči nastaví 3,9/10. Text panelu obsahuje historické označení ADA 2024 a pevné TITR; to se samo nestává novou odbornou revizí.

**Vedlejší účinky:** Render a delegace změn.

**Chyby a meze:** Serverové meze jsou širší; skutečný pád telefonu nebyl proveden. ADA/TITR panel není nová odborná revize.

**Současný kód** (HEAD `472c9978d`; je i ve vydaném APK 1.44.0+58): Texty „Dolní mez“ a „Horní mez“ a štítky obou posuvníků formátuje `mmolUi(context, …)`; jde jen o zobrazení.

**Volající a návaznosti:** Flutter pro _TargetRangeSlider.

**Čas a souběh:** Žádná druhá místní kopie mezí, vše řídí rodič.

## SYMBOL-de6eae376bb4db4b

`_TargetRangeSlider.build.@onChanged:1`

```dart
(v)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 1028–1030; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Předá dolní mez rodiči pouze pokud je menší než horní minus 1.

**Vstupy:** Double v dolního slideru.

**Výstup:** void, případně onLowChanged(v).

**Postup:** Rovný odstup 1 nepřijme. Nemění korekční cíl ani server.

**Vedlejší účinky:** Delegace pouze při v < targetHigh - 1.0.

**Chyby a meze:** Rovný odstup 1.0 nestačí; korekční cíl nemění.

**Volající a návaznosti:** Dolní Slider.onChanged.

**Čas a souběh:** Synchronní nad právě předanou horní mezí.

## SYMBOL-026ab9dd5dca95bb

`_TargetRangeSlider.build.@onChanged:2`

```dart
(v)
```

Zdroj `mobile/lib/presentation/pages/profile/profile_page.dart`, deklarace 1042–1044; SHA-256 `85aba8dadc27471cbe5642182a211f70931dc57ae10927f1fb21e0b79f93b4c3`.

**Účel:** Předá horní mez rodiči pouze pokud je větší než dolní plus 1.

**Vstupy:** Double v horního slideru.

**Výstup:** void, případně onHighChanged(v).

**Postup:** Rovnost nestačí; jinak vstup ponechá beze změny.

**Vedlejší účinky:** Delegace při v > targetLow + 1.0.

**Chyby a meze:** Rovnost nestačí; bez serverového zápisu.

**Volající a návaznosti:** Horní Slider.onChanged.

**Čas a souběh:** Synchronní při tažení.

## Pole a konstanty

### FIELD-803a782068adfd67

```dart
/// ⭐ B1 (medicínský audit M-013, 2. 10. 2026): posuvník
/// `target_postmeal` je ve skutečnosti KOREKČNÍ CÍL — kalkulačka na něj
/// počítá každou korekci (po jídle, nalačno i v noci), viz
/// `_vyber_korekce` v `backend/services/bolus_calculator_service.py`.
/// Dřív se posuvník jmenoval jako cíl „2–3 h po jídle“ a pod ním byl
/// nedoložený řádek konzervativní / standardní / agresivní hodnoty.
/// Sloupec v DB se NEPŘEJMENOVÁVÁ.
/// Jen text — hodnota ani výpočet se nemění. // TODO l10n
const String kKorekcniCilNadpis = 'Korekční cíl';
```

**Účel:** Název korekčního cíle.

**Vstupy:** Typ String; inicializace/předání: Pevný text Korekční cíl.

**Výstup:** Hodnota pole kKorekcniCilNadpis typu String.

**Postup:** Pevný text Korekční cíl.

**Vedlejší účinky:** Změna: Top-level const initializer.

**Chyby a meze:** Historické API pole zůstává target_postmeal.

**Volající a návaznosti:** Čtení: Nadpis korekčního posuvníku.

**Čas a souběh:** Neměnná konstanta, bez I/O.

### FIELD-9d64e64eb36cc173

```dart
/// B1: zdroj hodnoty — místo nedoloženého „Doporučení“. // TODO l10n
const String kKorekcniCilZdroj =
    'Hodnotu si nastavte podle doporučení svého lékaře.';
```

**Účel:** Odkaz uživatele na doporučení lékaře.

**Vstupy:** Typ String; inicializace/předání: Pevný vysvětlující text.

**Výstup:** Hodnota pole kKorekcniCilZdroj typu String.

**Postup:** Pevný vysvětlující text.

**Vedlejší účinky:** Změna: Top-level const initializer.

**Chyby a meze:** Není výpočet nebo osobní doporučení hodnoty.

**Volající a návaznosti:** Čtení: Text pod korekčním cílem.

**Čas a souběh:** Neměnný text pro celý modul.

### FIELD-e5b81417199f2d74

```dart
final _formKey = GlobalKey<FormState>();
```

**Účel:** Klíč validace formuláře.

**Vstupy:** Typ `GlobalKey<FormState>`; inicializace/předání: Vznikne nový klíč pro State.

**Výstup:** Hodnota pole _ProfileViewState._formKey typu `GlobalKey<FormState>`.

**Postup:** Vznikne nový klíč pro State.

**Vedlejší účinky:** Změna: Field initializer.

**Chyby a meze:** Nenull reference neznamená aktuálně připojený FormState.

**Volající a návaznosti:** Čtení: Form.key a _save.validate.

**Čas a souběh:** Vlastněn jedním _ProfileViewState.

### FIELD-20bb386ed3a1c606

```dart
final _weightCtrl = TextEditingController();
```

**Účel:** Rozepsaná váha.

**Vstupy:** Typ TextEditingController; inicializace/předání: Start prázdný, server toString, místní latest může přepsat.

**Výstup:** Hodnota pole _ProfileViewState._weightCtrl typu TextEditingController.

**Postup:** Start prázdný, server toString, místní latest může přepsat.

**Vedlejší účinky:** Změna: Initializer, populate, latest a editace.

**Chyby a meze:** Prázdný save vynechá váhu; není automatické smazání.

**Volající a návaznosti:** Čtení: Form validator, _save a textové pole.

**Čas a souběh:** Controller uvolní dispose, pozdní latest nemá ochranu editace.

### FIELD-2761054fa94fb856

```dart
final _heightCtrl = TextEditingController();
```

**Účel:** Rozepsaná výška.

**Vstupy:** Typ TextEditingController; inicializace/předání: Start prázdný, populate toString.

**Výstup:** Hodnota pole _ProfileViewState._heightCtrl typu TextEditingController.

**Postup:** Start prázdný, populate toString.

**Vedlejší účinky:** Změna: Initializer, populate a editace.

**Chyby a meze:** Prázdné neodesílá null a starou výšku samo nemaže.

**Volající a návaznosti:** Čtení: Validator, _save a textové pole.

**Čas a souběh:** Životnost State, dispose uvolní controller.

### FIELD-313ae99dda3e70ab

```dart
final _hba1cCtrl = TextEditingController();
```

**Účel:** Rozepsaný laboratorní HbA1c.

**Vstupy:** Typ TextEditingController; inicializace/předání: Start prázdný, populate nebo poslední místní bod.

**Výstup:** Hodnota pole _ProfileViewState._hba1cCtrl typu TextEditingController.

**Postup:** Start prázdný, populate nebo poslední místní bod.

**Vedlejší účinky:** Změna: Initializer, populate, latest a editace.

**Chyby a meze:** Jednotka %, nikoli GMI nebo mmol/mol.

**Volající a návaznosti:** Čtení: Validator, _save a textové pole.

**Čas a souběh:** Asynchronní latest může přepsat rozepsaný text, dispose uvolní.

### FIELD-cdc5f4bbfa17d006

```dart
DateTime? _birthDate;
```

**Účel:** Vybrané datum narození.

**Vstupy:** Typ DateTime?; inicializace/předání: Start null; nenull serverový String tryParse nebo picker.

**Výstup:** Hodnota pole _ProfileViewState._birthDate typu DateTime?.

**Postup:** Start null; nenull serverový String tryParse nebo picker.

**Vedlejší účinky:** Změna: Populate a onPicked narození.

**Chyby a meze:** Null se při save vynechá; změna nepřepočítává stará pásma dárce.

**Volající a návaznosti:** Čtení: Popisek a _save yyyy-MM-dd.

**Čas a souběh:** Rozepsaný State bez vlastní perzistence.

### FIELD-b495f84833be2972

```dart
DateTime? _diabetesOnsetDate;
```

**Účel:** Vybrané datum diagnózy.

**Vstupy:** Typ DateTime?; inicializace/předání: Start null; tryParse nenull data nebo picker.

**Výstup:** Hodnota pole _ProfileViewState._diabetesOnsetDate typu DateTime?.

**Postup:** Start null; tryParse nenull data nebo picker.

**Vedlejší účinky:** Změna: Populate a onPicked diagnózy.

**Chyby a meze:** Bez místní kontroly vztahu k narození.

**Volající a návaznosti:** Čtení: Popisek a _save yyyy-MM-dd.

**Čas a souběh:** Lokální datum, serverové uložení až submit.

### FIELD-bf7a42c9bcb277d3

```dart
DateTime? _hba1cDate;
```

**Účel:** Datum odběru HbA1c.

**Vstupy:** Typ DateTime?; inicializace/předání: Start null; populate nebo místní latest či picker.

**Výstup:** Hodnota pole _ProfileViewState._hba1cDate typu DateTime?.

**Postup:** Start null; populate nebo místní latest či picker.

**Vedlejší účinky:** Změna: Populate, latest a onPicked odběru.

**Chyby a meze:** Duplicitní bod porovnává přesný DateTime, ne jen den.

**Volající a návaznosti:** Čtení: Popisek, payload a _insertReadings.

**Čas a souběh:** Při null používá nový historický bod nynější čas.

### FIELD-4df053f30801dd59

```dart
DateTime? _nextAppointmentAt;
```

**Účel:** Termín příští kontroly.

**Vstupy:** Typ DateTime?; inicializace/předání: Start null; načtený čas toLocal, picker nebo vyčištění.

**Výstup:** Hodnota pole _ProfileViewState._nextAppointmentAt typu DateTime?.

**Postup:** Start null; načtený čas toLocal, picker nebo vyčištění.

**Vedlejší účinky:** Změna: Populate, _pickAppointment a zrušení termínu.

**Chyby a meze:** Zrušený čas pickeru znamená 9:00, ne zrušený termín.

**Volající a návaznosti:** Čtení: Popisek, _save, místní nastavení a připomínka.

**Čas a souběh:** Save vždy odesílá UTC nebo null; místní větev běží samostatně.

### FIELD-b77616a0534fbf58

```dart
double _targetLow = 3.9;
```

**Účel:** Dolní mez osobního pásma.

**Vstupy:** Typ double; inicializace/předání: Default/reset 3.9, serverový num nebo callback.

**Výstup:** Hodnota pole _ProfileViewState._targetLow typu double.

**Postup:** Default/reset 3.9, serverový num nebo callback.

**Vedlejší účinky:** Změna: Initializer, populate, onLowChanged a reset.

**Chyby a meze:** Server připustí širší 2–5 než UI 3.5–5; před renderem bez clamp.

**Volající a návaznosti:** Čtení: Slidery, popisky, korekční střed a _save.

**Čas a souběh:** Místní storage se zapisuje vedle PUT, bez rollback.

### FIELD-079ce75c33fa9939

```dart
double _targetHigh = 10.0;
```

**Účel:** Horní mez osobního pásma.

**Vstupy:** Typ double; inicializace/předání: Default/reset 10.0, serverový num nebo callback.

**Výstup:** Hodnota pole _ProfileViewState._targetHigh typu double.

**Postup:** Default/reset 10.0, serverový num nebo callback.

**Vedlejší účinky:** Změna: Initializer, populate, onHighChanged a reset.

**Chyby a meze:** Server 5.5–20, UI 7–15; bez clamp.

**Volající a návaznosti:** Čtení: Pásmo, korekční slider, střed a _save.

**Čas a souběh:** Neopravuje současně starý korekční cíl.

### FIELD-0d42b3ae70ebc81d

```dart
double? _targetPostmeal;
```

**Účel:** Samostatný korekční cíl.

**Vstupy:** Typ double?; inicializace/předání: Default null, serverová hodnota nebo jedna desetina slideru.

**Výstup:** Hodnota pole _ProfileViewState._targetPostmeal typu double?.

**Postup:** Default null, serverová hodnota nebo jedna desetina slideru.

**Vedlejší účinky:** Změna: Populate a onChanged korekčního cíle.

**Chyby a meze:** Null zobrazí střed, ale save ho samostatně nepošle.

**Volající a návaznosti:** Čtení: Slider, popisek a podmíněný payload.

**Čas a souběh:** Změna pásma/reset tento starý cíl nezmění.

### FIELD-64249d010a59a848

```dart
double _eatStart = 6.0;
```

**Účel:** Začátek stravovacího okna.

**Vstupy:** Typ double; inicializace/předání: Default 6.0, serverový num nebo zvolená hodina.

**Výstup:** Hodnota pole _ProfileViewState._eatStart typu double.

**Postup:** Default 6.0, serverový num nebo zvolená hodina.

**Vedlejší účinky:** Změna: Initializer, populate a dropdown.

**Chyby a meze:** UI nabízí 5–23 celé, server 0–24; bez start<end kontroly.

**Volající a návaznosti:** Čtení: Dropdown a vždy odesílaný payload.

**Čas a souběh:** Lokální změna do submit, bez časovače jídla.

### FIELD-f4e8c836db1ff1ce

```dart
double _eatEnd = 20.0;
```

**Účel:** Konec stravovacího okna.

**Vstupy:** Typ double; inicializace/předání: Default 20.0, serverová nebo vybraná hodina.

**Výstup:** Hodnota pole _ProfileViewState._eatEnd typu double.

**Postup:** Default 20.0, serverová nebo vybraná hodina.

**Vedlejší účinky:** Změna: Initializer, populate a dropdown.

**Chyby a meze:** Bez společné validace vůči začátku; nepovoluje nebo nezakazuje jídlo.

**Volající a návaznosti:** Čtení: Dropdown a _save payload.

**Čas a souběh:** Rozepsané nastavení, žádné automatické podávání.

### FIELD-8bb46dd85e68d719

```dart
final _isfCtrl = TextEditingController();
```

**Účel:** Rozepsané ruční ISF.

**Vstupy:** Typ TextEditingController; inicializace/předání: Start prázdný; server předvyplní jednu desetinu.

**Výstup:** Hodnota pole _ProfileViewState._isfCtrl typu TextEditingController.

**Postup:** Start prázdný; server předvyplní jednu desetinu.

**Vedlejší účinky:** Změna: Initializer, populate a editace.

**Chyby a meze:** Prázdné pošle null; nepřesnost předvyplnění se může uložit i při jiné editaci.

**Volající a návaznosti:** Čtení: Pole, validator a _save.

**Čas a souběh:** Dispose uvolní; zdroj konkrétní dávky určuje kalkulačka.

### FIELD-da95c1d6522087ac

```dart
final _icrCtrl = TextEditingController();
```

**Účel:** Rozepsané ICR.

**Vstupy:** Typ TextEditingController; inicializace/předání: Start prázdný; num.toStringAsFixed(1).

**Výstup:** Hodnota pole _ProfileViewState._icrCtrl typu TextEditingController.

**Postup:** Start prázdný; num.toStringAsFixed(1).

**Vedlejší účinky:** Změna: Initializer, populate a editace.

**Chyby a meze:** Prázdné pošle null; nezaručuje dostupný automatický odhad.

**Volající a návaznosti:** Čtení: Pole, validator a _save.

**Čas a souběh:** Dispose uvolní; save vždy odešle aktuální textovou konverzi.

### FIELD-1fdd8e329948c156

```dart
final _carbsMaxCtrl = TextEditingController(text: '500');
```

**Účel:** Rozepsaný limit sacharidů.

**Vstupy:** Typ TextEditingController; inicializace/předání: Start text 500; server num.toInt do textu.

**Výstup:** Hodnota pole _ProfileViewState._carbsMaxCtrl typu TextEditingController.

**Postup:** Start text 500; server num.toInt do textu.

**Vedlejší účinky:** Změna: Initializer, populate a editace.

**Chyby a meze:** Prázdné použije 500, validovaný vyplněný rozsah 50–2000.

**Volající a návaznosti:** Čtení: Textové pole, validator a _save.

**Čas a souběh:** Lokální controller, uvolněný dispose, nikoli doporučená porce.

### FIELD-5b4b034e81f4cf8a

```dart
bool _initialized = false;
```

**Účel:** Dokončené první naplnění formuláře.

**Vstupy:** Typ bool; inicializace/předání: Start false, první loaded po populate nastaví true.

**Výstup:** Hodnota pole _ProfileViewState._initialized typu bool.

**Postup:** Start false, první loaded po populate nastaví true.

**Vedlejší účinky:** Změna: Initializer a listener setState.

**Chyby a meze:** Není síťový lock ani příznak dokončení všech DAO čtení.

**Volající a návaznosti:** Čtení: Builder a _save gate.

**Čas a souběh:** Pozdější loaded jej sám neresetuje.

### FIELD-2c374a190b62f213

```dart
bool _umiPohlavi = false;
```

**Účel:** Podpora pole sex serverovou odpovědí.

**Vstupy:** Typ bool; inicializace/předání: Start false, data.containsKey(sex).

**Výstup:** Hodnota pole _ProfileViewState._umiPohlavi typu bool.

**Postup:** Start false, data.containsKey(sex).

**Vedlejší účinky:** Změna: Initializer a populate.

**Chyby a meze:** True i při null; odlišné od nenull hodnoty kontaktu darování.

**Volající a návaznosti:** Čtení: Viditelnost pole a _save podmínka.

**Čas a souběh:** Snímek první načtené mapy, bez živé aktualizace.

### FIELD-a7945f691af6c79f

```dart
bool _umiTehotenstvi = false;
```

**Účel:** Podpora pregnancy_status serverem.

**Vstupy:** Typ bool; inicializace/předání: Start false, data.containsKey(pregnancy_status).

**Výstup:** Hodnota pole _ProfileViewState._umiTehotenstvi typu bool.

**Postup:** Start false, data.containsKey(pregnancy_status).

**Vedlejší účinky:** Změna: Initializer a populate.

**Chyby a meze:** Nejde o souhlas nebo účinnou cycle kategorii.

**Volající a návaznosti:** Čtení: Widget capability a _save podmínka.

**Čas a souběh:** Snímek první načtené mapy v tomto State.

### FIELD-efb9121f6a486b6a

```dart
String? _pohlavi;
```

**Účel:** Raw rozepsaný kód pohlaví.

**Vstupy:** Typ String?; inicializace/předání: Start null; libovolný String ze serveru nebo událost volby.

**Výstup:** Hodnota pole _ProfileViewState._pohlavi typu String?.

**Postup:** Start null; libovolný String ze serveru nebo událost volby.

**Vedlejší účinky:** Změna: Populate a onPohlavi.

**Chyby a meze:** Neznámý String se pro zobrazení schová pod Neuvedeno, payload jej bez editace zachová.

**Volající a návaznosti:** Čtení: Widget display a _save, pomocník těhotenství.

**Čas a souběh:** Přepnutí na male samo nemaže _tehotenstvi.

### FIELD-d1e03e7fe9d242b5

```dart
String? _tehotenstvi;
```

**Účel:** Raw rozepsaný kód těhotenství.

**Vstupy:** Typ String?; inicializace/předání: Start null; libovolný String z mapy nebo výběr.

**Výstup:** Hodnota pole _ProfileViewState._tehotenstvi typu String?.

**Postup:** Start null; libovolný String z mapy nebo výběr.

**Vedlejší účinky:** Změna: Populate a onTehotenstvi.

**Chyby a meze:** Neznámý String může server odmítnout; male posílá null bez změny tohoto pole.

**Volající a návaznosti:** Čtení: Widget a tehotenstviKOdeslani při _save.

**Čas a souběh:** Skrytí volby neznamená zeroizaci ani odvolání souhlasu.

### FIELD-be5e44c80ccaca5f

```dart
final VoidCallback onRetry;
```

**Účel:** Akce opakování načtení.

**Vstupy:** Typ VoidCallback; inicializace/předání: Povinná reference konstruktoru.

**Výstup:** Hodnota pole ProfileLoadErrorView.onRetry typu VoidCallback.

**Postup:** Povinná reference konstruktoru.

**Vedlejší účinky:** Změna: Required ProfileLoadErrorView.new.

**Chyby a meze:** Nemá implicitní default null.

**Volající a návaznosti:** Čtení: Tlačítko profile_retry_button.

**Čas a souběh:** Callback čte aktuální context poskytovatele po stisku.

### FIELD-fc9efaca325ecaba

```dart
final String? message;
```

**Účel:** Volitelné vlastní vysvětlení chyby.

**Vstupy:** Typ String?; inicializace/předání: Nepovinný argument, implicitně null.

**Výstup:** Hodnota pole ProfileLoadErrorView.message typu String?.

**Postup:** Nepovinný argument, implicitně null.

**Vedlejší účinky:** Změna: ProfileLoadErrorView.new.

**Chyby a meze:** Text není typ chyby nebo příkaz serveru.

**Volající a návaznosti:** Čtení: build místo výchozí Zkontrolujte připojení.

**Čas a souběh:** Neměnná konfigurace této chyby.

### FIELD-62b93f53a5cf5c56

```dart
final String title;
```

**Účel:** Nadpis jedné sekce.

**Vstupy:** Typ String; inicializace/předání: Povinný poziční argument.

**Výstup:** Hodnota pole _SectionHeader.title typu String.

**Postup:** Povinný poziční argument.

**Vedlejší účinky:** Změna: _SectionHeader.new.

**Chyby a meze:** Neovládá navigaci nebo ukládání.

**Volající a návaznosti:** Čtení: _SectionHeader.build.

**Čas a souběh:** Finální text konfigurace widgetu.

### FIELD-696551cf0fa14548

```dart
final double targetLow;
```

**Účel:** Předaná dolní mez slideru.

**Vstupy:** Typ double; inicializace/předání: Required hodnota rodičovského _targetLow.

**Výstup:** Hodnota pole _TargetRangeSlider.targetLow typu double.

**Postup:** Required hodnota rodičovského _targetLow.

**Vedlejší účinky:** Změna: _TargetRangeSlider.new.

**Chyby a meze:** Není clampována konstruktorem.

**Volající a návaznosti:** Čtení: Slider.value, popisek, kontrola horní změny.

**Čas a souběh:** Finální snímek jedné konfigurace, další rebuild ji může nahradit.

### FIELD-ca899ca1dc8d2e5d

```dart
final double targetHigh;
```

**Účel:** Předaná horní mez slideru.

**Vstupy:** Typ double; inicializace/předání: Required hodnota rodičovského _targetHigh.

**Výstup:** Hodnota pole _TargetRangeSlider.targetHigh typu double.

**Postup:** Required hodnota rodičovského _targetHigh.

**Vedlejší účinky:** Změna: _TargetRangeSlider.new.

**Chyby a meze:** Není validována vůči min/max v konstruktoru.

**Volající a návaznosti:** Čtení: Slider.value, popisek, kontrola dolní změny.

**Čas a souběh:** Finální konfigurace, žádná druhá trvalá kopie.

### FIELD-cf26a6d24298ac32

```dart
final ValueChanged<double> onLowChanged;
```

**Účel:** Akce změny dolní meze.

**Vstupy:** Typ `ValueChanged<double>`; inicializace/předání: Required reference rodiče.

**Výstup:** Hodnota pole _TargetRangeSlider.onLowChanged typu `ValueChanged<double>`.

**Postup:** Required reference rodiče.

**Vedlejší účinky:** Změna: _TargetRangeSlider.new.

**Chyby a meze:** Sama neprovádí PUT ani SecureStorage.

**Volající a návaznosti:** Čtení: Dolní onChanged po striktní podmínce.

**Čas a souběh:** Synchronní delegace jedné události.

### FIELD-2f7151641b871360

```dart
final ValueChanged<double> onHighChanged;
```

**Účel:** Akce změny horní meze.

**Vstupy:** Typ `ValueChanged<double>`; inicializace/předání: Required reference rodiče.

**Výstup:** Hodnota pole _TargetRangeSlider.onHighChanged typu `ValueChanged<double>`.

**Postup:** Required reference rodiče.

**Vedlejší účinky:** Změna: _TargetRangeSlider.new.

**Chyby a meze:** Rovnost odstupu 1 není přijata.

**Volající a návaznosti:** Čtení: Horní onChanged po striktní podmínce.

**Čas a souběh:** Synchronní předání rodiči.

### FIELD-0404dbcd31e9fdd1

```dart
final VoidCallback onReset;
```

**Účel:** Akce resetu osobního pásma.

**Vstupy:** Typ VoidCallback; inicializace/předání: Required callback rodičovského resetu.

**Výstup:** Hodnota pole _TargetRangeSlider.onReset typu VoidCallback.

**Postup:** Required callback rodičovského resetu.

**Vedlejší účinky:** Změna: _TargetRangeSlider.new.

**Chyby a meze:** Není defaultním výpočtem dávky ani resetem alarmů.

**Volající a návaznosti:** Čtení: TextButton Reset ADA.

**Čas a souběh:** Sám widget neurčuje trvalost; save je samostatný.

