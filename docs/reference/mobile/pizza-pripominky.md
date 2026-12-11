# Reference pizza připomínek a jejich textů

Vlastník oblasti: mobilní připomínky. Stav: úplný zdrojový přezkum a samostatná nezávislá kontrola všech 75 významů; nové vykonané aplikační případy 0.

[Celý životní cyklus](../../technika/pizza-pripominky.md) · [Mobilní model a API](pozdni-vzestup-model-klient.md) · [Společná fronta](fronta-planovanych-oznameni.md)

Tato reference doplňuje všech 75 dosud nepopsaných definic obou skutečných modulů: 4 třídy, 5 konstruktorů, 34 metod, 5 funkcí a 27 callbacků. Scope nemá vlastní getter ani enum. Typedef SecondDoseLookup je smlouva přijatého callbacku a je popsán v návaznostech; syntaktický registr mu nepřiděluje další vlastní ID. Všechna původní ID zůstávají zachovaná, nalezené aliasy 0.

Stav ke 24. říjnu 2026: oba zdroje přečteny celé, včetně skutečných volajících. Syntax analyzer našel 75 definic a žádnou diagnostiku. Nově nebyl vykonán Dart kód aplikace, HTTP, DB, prefs, notifikace nebo telefon. Textové a časové prahy jsou pravidla implementace s konkrétním zdrojovým důkazem, nikoli klinicky schválené pokyny.

## Již existující autority

| Závislost | Původní karta |
|---|---|
| `SecondDoseBasis.isScaled` | [Původní význam](pozdni-vzestup-model-klient.md#symbol-e13175fff6dcc9c2) |
| `SecondDoseExplainer.sentence` | [Původní význam](pozdni-vzestup-model-klient.md#symbol-e019d01294b8a2d2) |
| `DelayedAbsorptionInfo.fromJson` | [Původní význam](pozdni-vzestup-model-klient.md#symbol-5c249a131a9cd3be) |
| `DelayedAbsorptionApiClient.get` | [Původní význam](pozdni-vzestup-model-klient.md#symbol-93c3c12cb61b780d) |
| `NotificationCenter.tapTargetFor` | [Původní význam](prihlaseni-navaznosti.md#symbol-cd64037dd2b3b21c) |
| `NotificationCenter.record` | [Původní význam](historie-a-klepnuti.md#symbol-46fdd28872f11bc3) |
| `ScheduledNotificationQueue.enqueue` | [Původní význam](fronta-planovanych-oznameni.md#symbol-490d1e899fb4a518) |
| `ScheduledNotificationQueue.cancel` | [Původní význam](fronta-planovanych-oznameni.md#symbol-ebde9e83f21ea23d) |
| `ScheduledNotificationQueue.forget` | [Původní význam](fronta-planovanych-oznameni.md#symbol-a29c6bf377638158) |

<a id="symbol-76fbda276fb62ac2"></a>
### `PizzaTextKontext`

**ID:** `SYMBOL-76fbda276fb62ac2` · **Druh:** class · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:28`

```dart
class PizzaTextKontext
```

Nese snapshot podkladů textu připomínky v okamžiku jeho zachycení.

**Vstupy:** Čas zachycení, počet jídel, serverové maximum/TDD a příznaky, důvod bez čísla, CGM/šipka/čas, IOB, čas zápisu jídla a jazyk.

**Výstup:** Nosič final hodnot předávaný plánovači; sám neobsahuje počet jednotek hlavního plánu.

**Postup:** Konstruktor jen uloží hodnoty, factory zInfo přenese model a vytvoří větu původu. Počet jednotek dose se dál předává samostatně.

**Vedlejší účinky:** Pouze paměť; žádné čtení DB nebo aktuálních senzorů.

**Chyby a meze:** Nenull context neznamená čerstvé nebo úplné CGM. Final pole nejsou validace kladnosti, času nebo klinické způsobilosti.

**Volající a návaznosti:** MealInsightCard vytváří zInfo ze stavu karty; _scheduleReminder a _ulozKontext z něj ukládají textový snapshot.

**Čas a souběh:** Jde o stav zachycený při plánování, který má přežít restart; nepředstavuje automaticky stav v době doručení.

<a id="symbol-6c9484db67ae757a"></a>
### `PizzaTextKontext.new`

**ID:** `SYMBOL-6c9484db67ae757a` · **Druh:** constructor · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:53`

```dart
const PizzaTextKontext({
    required this.zachyceno,
    this.sampleCount = 0,
    this.usualMax,
    this.aboveUsualMax = false,
    this.tddAvg,
    this.aboveTdd40 = false,
    this.doseNote,
    this.cgm,
    this.cgmArrow,
    this.cgmTime,
    this.iob,
    this.mealCreatedAt,
    this.lang = 'cs',
  })
```

Sestaví přímý snapshot textového kontextu s kompatibilními výchozími hodnotami.

**Vstupy:** Required zachyceno; optional sampleCount=0, oba warning flags=false, lang=cs, ostatní čísla/texty/časy null.

**Výstup:** const PizzaTextKontext.

**Postup:** Přiřadí jednotlivá final pole bez odvození dose, nadMax nebo nadTdd40.

**Vedlejší účinky:** Pouze vytvoření objektu.

**Chyby a meze:** Dovolí i vzájemně nekonzistentní příznaky a hodnoty. Neprovede lokalizaci textu doseNote ani časovou normalizaci.

**Volající a návaznosti:** Factory zInfo a přímé zdrojové testovací vstupy; nový blok je nespouštěl.

**Čas a souběh:** Neváže zachyceno na now ani na čas jídla; konkrétní kotvu určuje caller.

<a id="symbol-ba83e2b74899e55e"></a>
### `PizzaTextKontext.zInfo`

**ID:** `SYMBOL-ba83e2b74899e55e` · **Druh:** constructor · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:69`

```dart
factory PizzaTextKontext.zInfo(
    DelayedAbsorptionInfo? info, {
    required DateTime zachyceno,
    double? cgm,
    String? cgmArrow,
    DateTime? cgmTime,
    double? iob,
    DateTime? mealCreatedAt,
    String lang = 'cs',
  })
```

Přenese serverové vysvětlení druhé dávky a aktuální data karty do textového snapshotu.

**Vstupy:** Nullable DelayedAbsorptionInfo a required zachyceno; optional CGM/IOB/čas zápisu a lang=cs.

**Výstup:** Nový PizzaTextKontext s metadata poli a případným doseNote.

**Postup:** Z info přenese sampleCount/max/flags/TDD; chybějící info dá count 0 a flags false. Při nenull info volá SecondDoseExplainer.sentence s basis, počtem, multiplier a range. Ostatní vstupy převezme.

**Vedlejší účinky:** Paměťová konstrukce; server ani DAO nevolá.

**Chyby a meze:** Používá sentence, nikoli note s přidanými oběma warning větami. Chyba explaineru z přímo neplatného modelu může propadnout; factory ji neobaluje.

**Volající a návaznosti:** MealInsightCard:1201 po přijetí návrhu, s CGM/IOB ze stavu a lokalizačním languageCode.

**Čas a souběh:** Caller předává DateTime.now pro zachycení i čas zápisu; tento model je sám neodvozuje z perzistentního createdAt.

<a id="symbol-17ad543c9bf9b5b8"></a>
### `PizzaEffectReminderService`

**ID:** `SYMBOL-17ad543c9bf9b5b8` · **Druh:** class · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:190`

```dart
class PizzaEffectReminderService
```

Udržuje jeden lokální pizza plán vázaný na jídelní událost a jeho textový snapshot.

**Vstupy:** Nullable serverové číslo, delay minut, čas a UUID jídla, porce, zdroj a context; prefs, fronta, gateway a API lookup.

**Výstup:** Jeden pending stav pod pizza_pending_* a notifikační ID 30; případné nahrazení, okamžité show nebo zrušení.

**Postup:** Po potvrzení dialogu uloží plán a frontu. Úprava jídla může přeplánovat čas nebo nejprve odstranit číslo a potom zkusit serverový refresh. Startup podle termínu a fired markeru doplní show nebo obnoví plán. Texty rozlišují běžnou, budíkovou a opožděnou větev.

**Vedlejší účinky:** Prefs, HTTP přes sdílený ApiClient, notifikační fronta/OS, historie a dialog. Nově zde žádná z těchto operací neběžela.

**Chyby a meze:** Jde o singleton statického stavu pro jeden plán, ne frontu všech jídel. Nemá vlastní account-generation guard ani obecný catch. Původní komentáře o regulatorním stavu nebo zaručeném doručení nejsou důkazem takového stavu.

**Volající a návaznosti:** MealInsightCard, deník úprav/smazání, startup BackgroundCgmService, nastavení vypnutí a account cleanup.

**Čas a souběh:** Odděluje čas jídla, zachycení textu, plánovaný fireAt a skutečné pozdější doručení. Nemá vlastní Timer; použije společnou frontu a OS scheduler.

<a id="symbol-1687006ac26c62d3"></a>
### `PizzaEffectReminderService._`

**ID:** `SYMBOL-1687006ac26c62d3` · **Druh:** constructor · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:191`

```dart
PizzaEffectReminderService._()
```

Zabrání vytváření instancí statické služby pizza připomínky.

**Vstupy:** Bez argumentů; soukromý konstruktor.

**Výstup:** Soukromá instance bez dalších vlastních polí, pokud by ji třída vytvořila.

**Postup:** Prázdné tělo, veřejné operace jsou static.

**Vedlejší účinky:** Žádné IO nebo plánování.

**Chyby a meze:** Není initialize nebo lifecycle hook a sám nevytváří pending plán.

**Volající a návaznosti:** V čtené aplikaci není volán jako součást DI; používají se static metody.

**Čas a souběh:** Nezachycuje účet nebo čas, nemá dispose.

<a id="symbol-8ac1952179a01fd7"></a>
### `PizzaEffectReminderService._setOrRemoveDouble`

**ID:** `SYMBOL-8ac1952179a01fd7` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:255`

```dart
static Future<void> _setOrRemoveDouble(
    SharedPreferences prefs,
    String key,
    double? v,
  )
```

Zapíše známé double metadata kontextu nebo odstraní neznámou hodnotu.

**Vstupy:** Předané prefs, String key a double? v.

**Výstup:** Future\<void> po setDouble nebo remove.

**Postup:** Nenull v uloží přes setDouble; null odstraní key. Výsledek bool zápisu nevyhodnocuje.

**Vedlejší účinky:** Změna jedné prefs hodnoty.

**Chyby a meze:** Nekontroluje konečnost nebo klinický rozsah. Nemá catch ani rollback více kontextových polí.

**Volající a návaznosti:** _ulozKontext pro maximum, TDD, CGM, IOB a refresh serverových metadat pro nové číslo.

**Čas a souběh:** Jednotlivý await není atomickou součástí celého snapshotu a nemá vlastní reload.

<a id="symbol-ca82d3678a61b8df"></a>
### `PizzaEffectReminderService._setOrRemoveInt`

**ID:** `SYMBOL-ca82d3678a61b8df` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:267`

```dart
static Future<void> _setOrRemoveInt(
    SharedPreferences prefs,
    String key,
    int? v,
  )
```

Uloží epochový čas kontextu, pokud je známý, nebo odstraní jeho klíč.

**Vstupy:** Prefs, key a int? v.

**Výstup:** Future\<void>.

**Postup:** Nenull v předá setInt, jinak remove; návrat bool ignoruje.

**Vedlejší účinky:** Jeden prefs zápis nebo výmaz.

**Chyby a meze:** Neověří, že jde o kladný epochový čas. Výjimka úložiště propadne nadřazenému ukládání.

**Volající a návaznosti:** _ulozKontext pro cgmTime a mealCreatedAt převedené na epoch ms.

**Čas a souběh:** Nevykoná převod pásma; dostává již číselné millisecondsSinceEpoch.

<a id="symbol-c93d9a63a24d2a2e"></a>
### `PizzaEffectReminderService._setOrRemoveString`

**ID:** `SYMBOL-c93d9a63a24d2a2e` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:279`

```dart
static Future<void> _setOrRemoveString(
    SharedPreferences prefs,
    String key,
    String? v,
  )
```

Ponechá jen neprázdné textové metadata a jinak odstraní starou hodnotu.

**Vstupy:** Prefs, key a String? v.

**Výstup:** Future\<void> po setString/remove.

**Postup:** Nenull a isNotEmpty uloží beze změny; null nebo přesně prázdný String odstraní.

**Vedlejší účinky:** Zápis textu do prefs.

**Chyby a meze:** Neprovádí trim; řetězec tvořený mezerami se uloží. Není to obsahová sanitizace nebo překlad.

**Volající a návaznosti:** _ulozKontext pro doseNote a cgmArrow.

**Čas a souběh:** Samostatná operace bez transakce nebo vlastní kontroly generace účtu.

<a id="symbol-c3e4e0dd83d51f11"></a>
### `PizzaEffectReminderService._ulozKontext`

**ID:** `SYMBOL-c3e4e0dd83d51f11` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:292`

```dart
static Future<void> _ulozKontext(
    SharedPreferences prefs,
    PizzaTextKontext? k,
  )
```

Nahradí či vymaže uložený snapshot vstupů pro text pizza plánu.

**Vstupy:** Prefs a nullable PizzaTextKontext k.

**Výstup:** Future\<void>; změna 13 kontextových klíčů.

**Postup:** Null sekvenčně odstraní všechny _kontextKeys a skončí. Jinak uloží čas zachycení, count a flags, jazyk; nullable doubles/texty/časy zpracují setOrRemove helpery.

**Vedlejší účinky:** Více postupných prefs zápisů; žádná DB nebo síť.

**Chyby a meze:** Není transakce a nevyhodnocuje bool úložiště. Selhání uprostřed může ponechat směs polí; nevymaže samo meal link, dose nebo suggestionId.

**Volající a návaznosti:** _scheduleReminder před uložením ostatního pending stavu. Nový plán bez context jej maže, řízené přeplánování jej může zachovat.

**Čas a souběh:** Ukládá zachycený stav, nikoli data nově načtená v čase notifikace; epochy neobsahují vlastní identitu účtu.

<a id="symbol-133e91574cf79639"></a>
### `PizzaEffectReminderService._ms`

**ID:** `SYMBOL-133e91574cf79639` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:326`

```dart
static DateTime? _ms(int? v)
```

Převede nullable epochové milisekundy z prefs na DateTime.

**Vstupy:** int? v.

**Výstup:** DateTime?; null zůstane null.

**Postup:** Nenull volá DateTime.fromMillisecondsSinceEpoch(v) bez isUtc=true.

**Vedlejší účinky:** Pouze paměťová konverze.

**Chyby a meze:** Nevaliduje stáří, kladnost ani rozsah podporovaný DateTime. Nula není považována za chybějící.

**Volající a návaznosti:** textyZPrefs pro čas kontextu, měření a zápisu jídla.

**Čas a souběh:** Výsledný DateTime je místní projekce epochového okamžiku.

<a id="symbol-75d6ff7fe30d9d90"></a>
### `PizzaEffectReminderService.textyZPrefs`

**ID:** `SYMBOL-75d6ff7fe30d9d90` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:338`

```dart
static PizzaNotifikace textyZPrefs(
    SharedPreferences prefs, {
    required double? dose,
    required DateTime fireAt,
    String? source,
    bool portionChanged = false,
    bool portionRescaled = false,
  })
```

Sestaví běžný text z uloženého kontextu plánu a samostatně dodaného čísla.

**Vstupy:** Prefs, required nullable dose a fireAt; source a flags portionChanged/portionRescaled default false.

**Výstup:** PizzaNotifikace title/body, případně s českým prefixem o serverovém přepočtu.

**Postup:** Čas reference je uložený kontextAt nebo now. Jen při dose==null zvolí důvod:změna porce, declared, uložený doseNote nebo fallback. Předá uložené CGM/IOB/max/TDD a časy do pizzaNotifikace, zPlanovani=true, sCgmRadkem podle přítomnosti contextAt. Obvyklý čas je mealTime+uložený delay(default 0), jinak fireAt. Nenull dose a portionRescaled přidá českou větu před body.

**Vedlejší účinky:** Synchronní čtení předané prefs cache a tvorba textu.

**Chyby a meze:** Neodebírá dávky z DB:podanoPoPrvni zůstává výchozí 0. CGM se posuzuje proti snapshot času, ne pozdějšímu doručení. Vysvětlení přidá jen při null, ale pure formatter číslo>0 testuje zvlášť; nenull nula tedy není stejná větev.

**Volající a návaznosti:** _scheduleOsNotification a krátce opožděné startup show. Sdílený pure formatter má vlastní kartu.

**Čas a souběh:** Nedělá reload. Snapshot CGM/IOB se při běžném přeplánování téhož jídla může ponechat. Část vložených vět je pevně česká i při lang=en/sk.

<a id="symbol-171e52a38f43d47b"></a>
### `PizzaEffectReminderService._serverLookup`

**ID:** `SYMBOL-171e52a38f43d47b` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:438`

```dart
static Future<DelayedAbsorptionInfo?> _serverLookup({
    required int mealId,
    required double portion,
  })
```

Požádá o serverový přepočtený pohled druhé dávky pro konkrétní jídlo a množství.

**Vstupy:** Required server mealId a double portion; DI ApiClient.dio a serverLookupTimeout default 4 s.

**Výstup:** Future<DelayedAbsorptionInfo?> z DelayedAbsorptionApiClient.get.

**Postup:** Až při volání získá sdílený Dio, pak GET /api/v1/meals/{mealId}/delayed-absorption s query portions=portion a timeout options.

**Vedlejší účinky:** HTTP GET a převod serverového modelu; neprovádí lokální přepočet jednotek.

**Chyby a meze:** Bez vlastního catch/retry/account guardu. API wrapper nastaví send/receiveTimeout, ne connectTimeout; celkový Future.timeout doplňuje až caller.

**Volající a návaznosti:** _refreshSecondDoseFromServer pokud není secondDoseLookupOverride. ApiClient/model již mají dřívější karty a důkazy.

**Čas a souběh:** Čtyřsekundový limit je mutable test seam. Zde se nevytváří CancelToken a timeout čekání není fyzické zrušení requestu.

<a id="symbol-7badf964b1a55c0a"></a>
### `PizzaEffectReminderService.scheduleForTest`

**ID:** `SYMBOL-7badf964b1a55c0a` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:455`

```dart
static Future<void> scheduleForTest({
    required double? dose,
    required int delayMin,
    required DateTime? mealTime,
    required DateTime now,
    int? suggestionId,
    String? source,
    String? mealEventLocalUuid,
    double? portion,
    String? mealName,
    PizzaTextKontext? kontext,
  })
```

Zpřístupní stejný plánovací postup bez potvrzovacího dialogu.

**Vstupy:** Required nullable dose, delayMin, nullable mealTime a explicitní now; optional suggestion, source, UUID, porce, jméno a context.

**Výstup:** Future\<void> přímo z _scheduleReminder.

**Postup:** Spočítá fireAt pomocí computeFireAt a všechny vstupy předá hlavnímu ukládání.

**Vedlejší účinky:** Skutečné prefs/fronta/OS vedlejší účinky pokud by byl volán; v tomto bloku nikoli.

**Chyby a meze:** visibleForTesting není běhový guard. Nevynucuje enabled preferenci ani dialogový souhlas. Chyby delegované metody propadnou.

**Volající a návaznosti:** Zdrojové testy pizza_effect_reminder_service_test, pizza_notifikace_2026_10_02, notifikace_v1 a další; žádný zde neběžel.

**Čas a souběh:** Explicitní now řídí pouze výpočet termínu; další závislosti mohou použít skutečné hodiny.

<a id="symbol-acf3ad29dc61e19b"></a>
### `PizzaEffectReminderService.computeFireAt`

**ID:** `SYMBOL-acf3ad29dc61e19b` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:488`

```dart
static DateTime computeFireAt({
    required DateTime? mealTime,
    required int delayMin,
    required DateTime now,
  })
```

Určí termín od času jídla s nejmenším náskokem jedné minuty před now.

**Vstupy:** Required nullable mealTime, int delayMin a DateTime now.

**Výstup:** DateTime max((mealTime??now)+delay minut, now+1 min).

**Postup:** Kotva je mealTime nebo now; porovná fireAt.isBefore(earliest) a vybere earliest nebo původní fireAt.

**Vedlejší účinky:** Čistý výpočet, bez plánování.

**Chyby a meze:** Nevaliduje delayMin ani budoucí čas jídla. Záporný delay může být oříznut náskokem, ne odmítnut. Rovnost s earliest zůstává původním fireAt.

**Volající a návaznosti:** scheduleForTest, showReminderDialog a onMealEventEdited při změně času.

**Čas a souběh:** Používá Duration minut a zachová epochový okamžik. MinLead je 1 min; není to tvrzení o skutečné rychlosti doručení.

<a id="symbol-b39dd95269ef27bc"></a>
### `PizzaEffectReminderService.showReminderDialog`

**ID:** `SYMBOL-b39dd95269ef27bc` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:514`

```dart
static Future<void> showReminderDialog(
    BuildContext context, {
    required double? suggestedSecondDose,
    required int delayMin,
    required int? suggestionId,
    String? source,
    DateTime? mealTime,
    String? mealEventLocalUuid,
    double? portion,
    String? doseNote,
    String? mealName,
    PizzaTextKontext? kontext,
  })
```

Získá UI potvrzení a teprve při Ano uloží nový pizza plán.

**Vstupy:** BuildContext; required nullable suggestedSecondDose, delayMin, suggestionId; source, meal time/UUID/portion, note/name/context.

**Výstup:** Future\<void>; žádný plán při vypnutí, unmounted, Ne nebo zavření dialogu; jinak _scheduleReminder.

**Postup:** Načte enabled default true. Spočítá now/fireAt i overdue před otevřením dialogu, ověří mounted a awaituje showDialog\<bool>. Builder složí čas, zdroj, volitelné nenull číslo a note. Potvrzené true předá dříve vypočtený fireAt a vstupy ukládání.

**Vedlejší účinky:** UI dialog, čtení prefs a při souhlasu prefs/fronta/OS plány.

**Chyby a meze:** Bez catch; po await dialogu znovu nekontroluje enabled, mounted nebo čerstvost termínu. Číslo dialog zobrazuje při nenull, bez testu >0/finite. Samotný dialog je česky a dávku neukládá.

**Volající a návaznosti:** MealInsightCard:1186 pouze při detected=true, nenull suggestedDelayMin a mounted. Context dostává CGM/IOB ze stavu karty.

**Čas a souběh:** Čekání člověka může posunout now za předem spočtený termín. Potvrzení dialogu se nevztahuje k automatickému zápisu dávky.

<a id="symbol-188eb2f711e85259"></a>
### `PizzaEffectReminderService.showReminderDialog.@builder:1`

**ID:** `SYMBOL-188eb2f711e85259` · **Druh:** callback · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:542`

```dart
(ctx)
```

Vykreslí konkrétní potvrzovací dialog pizza plánu se dvěma tlačítky.

**Stálá role callbacku:** `pizza.dialog.renderPlanConfirmation`

**Vstupy:** Dialogový BuildContext ctx; uzavřené source, delay, time, fireAt, overdue, nullable číslo a doseNote.

**Výstup:** AlertDialog s Ano/Ne.

**Postup:** Sestaví sourceSentence a timingSentence. Nenull suggestedSecondDose ukáže najedno desetinné místo, v současném kódu repozitáře (úprava `0e3e13f3d`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)) přes `mmolUi(ctx, …)` s oddělovačem podle jazyka aplikace (cs/sk čárka, en a bez lokalizace tečka); nenull note přidá i prázdný řetězec. Tlačítka vracejí Navigator.pop false/true.

**Vedlejší účinky:** Tvorba widgetů; plán se ukládá až rodičem po výsledku.

**Chyby a meze:** Nefiltruje finite nebo >0 čísla a věty nepřekládá; podle jazyka se mění jen desetinný oddělovač. Dialogový pop neukládá dávku ani nezaručuje platnost serverového podkladu.

**Volající a návaznosti:** showReminderDialog přes showDialog\<bool>.

**Čas a souběh:** Používá časy zachycené před otevřením; během čekání dialogu se samy neobnoví.

<a id="symbol-8179dce18b09ae0c"></a>
### `PizzaEffectReminderService.showReminderDialog.@builder:1.@onPressed:1`

**ID:** `SYMBOL-8179dce18b09ae0c` · **Druh:** callback · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:569`

```dart
()
```

Uzavře dialog výsledkem Ne.

**Stálá role callbacku:** `pizza.dialog.declinePlan`

**Vstupy:** Bez argumentů; uzavřený dialogový ctx.

**Výstup:** void; výsledek showDialog\<bool> je false.

**Postup:** Navigator.pop(ctx, false).

**Vedlejší účinky:** Zavření dialogové route.

**Chyby a meze:** Callback sám nezapisuje prefs nebo inzulin. False nevytvoří plán.

**Volající a návaznosti:** TextButton Ne.

**Čas a souběh:** Synchronní UI akce; neaktualizuje předem vypočtený fireAt.

<a id="symbol-3f65d9cf0c83d7c4"></a>
### `PizzaEffectReminderService.showReminderDialog.@builder:1.@onPressed:2`

**ID:** `SYMBOL-3f65d9cf0c83d7c4` · **Druh:** callback · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:573`

```dart
()
```

Uzavře dialog výsledkem Ano.

**Stálá role callbacku:** `pizza.dialog.acceptPlan`

**Vstupy:** Bez argumentů; uzavřený dialogový ctx.

**Výstup:** void; výsledek showDialog\<bool> je true.

**Postup:** Navigator.pop(ctx, true).

**Vedlejší účinky:** Zavření dialogové route.

**Chyby a meze:** Callback sám nezapisuje prefs nebo inzulin. Plán vytvoří až rodič po true; další await může selhat.

**Volající a návaznosti:** FilledButton Ano.

**Čas a souběh:** Synchronní UI akce; neaktualizuje předem vypočtený fireAt.

<a id="symbol-e016ea56d3827a33"></a>
### `PizzaEffectReminderService._hhmm`

**ID:** `SYMBOL-e016ea56d3827a33` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:596`

```dart
static String _hhmm(DateTime t)
```

Vypíše hodinu a minutu data pro dialogové a stavové věty služby.

**Vstupy:** DateTime t.

**Výstup:** String HH:mm.

**Postup:** Použije hour/minute.toString().padLeft(2, '0') a dvojtečku.

**Vedlejší účinky:** Pouze formátování.

**Chyby a meze:** Neprovádí toLocal/toUtc a neuvádí datum nebo časové pásmo. Je to jiná vlastní definice než stejně pojmenovaná funkce v pure text modulu.

**Volající a návaznosti:** _timingSentence, _dayHhmm a textZrusenePripominky.

**Čas a souběh:** Vypisuje komponenty dodaného DateTime, ne novou aktuální hodinu.

<a id="symbol-ddb97b9d53e518ee"></a>
### `PizzaEffectReminderService._timingSentence`

**ID:** `SYMBOL-ddb97b9d53e518ee` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:598`

```dart
static String _timingSentence({
    required int delayMin,
    required DateTime? mealTime,
    required DateTime fireAt,
    required bool overdue,
  })
```

Vysvětlí v potvrzovacím dialogu kotvu plánu a jeho konkrétní hodinu.

**Vstupy:** delayMin, nullable mealTime, fireAt a callerem určený overdue.

**Výstup:** Jedna ze tří českých vět.

**Postup:** Bez mealTime:Za přibližně delay min v HH:mm. S overdue:čas jídla a tvrzení, že interval už uplynul, připomínka přijde hned v fireAt. Jinak vypíše delay po jídle a výsledný čas.

**Vedlejší účinky:** Pouze String.

**Chyby a meze:** Overdue sama nepřepočítává. Caller jej odvozuje porovnáním s now+minLead, takže slovní už uplynulo může vzniknout i pro termín v příští minutě.

**Volající a návaznosti:** showReminderDialog builder před dotazem Nastavit připomínku?.

**Čas a souběh:** Věta hned označuje vypočtený cíl s náskokem, ne potvrzené nativní doručení.

<a id="symbol-001270493d3813ef"></a>
### `PizzaEffectReminderService._sourceSentence`

**ID:** `SYMBOL-001270493d3813ef` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:621`

```dart
static String _sourceSentence(String? source)
```

Odliší ve schvalovacím dialogu ručně zadaný, naměřený a shodný původ jevu.

**Vstupy:** String? source.

**Výstup:** Jedna ze čtyř českých vět.

**Postup:** Přesné declared uvede uživatelovo zadání; both shodu; detected měření; ostatní včetně null obecně pizza efekt.

**Vedlejší účinky:** Pouze text.

**Chyby a meze:** Neověřuje věrohodnost pole nebo shodu měření. Neznámý budoucí kód se nedoplní vlastní domněnkou o měření.

**Volající a návaznosti:** showReminderDialog v úvodní větě.

**Čas a souběh:** Zdroj je předán jako snapshot serverového modelu; funkce žádnou novou detekci nespouští.

<a id="symbol-f6dfaf6551257180"></a>
### `PizzaEffectReminderService._scheduleReminder`

**ID:** `SYMBOL-f6dfaf6551257180` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:637`

```dart
static Future<void> _scheduleReminder({
    required double? dose,
    required int delayMin,
    required DateTime fireAt,
    required int? suggestionId,
    String? source,
    String? mealEventLocalUuid,
    DateTime? mealTime,
    double? portion,
    String? mealName,
    bool portionChanged = false,
    bool portionRescaled = false,
    bool keepMealLink = false,
    PizzaTextKontext? kontext,
    bool? keepKontext,
  })
```

Uloží úplný nebo řízeně zachovaný pending plán a nahradí časované ID 30.

**Vstupy:** Required nullable dose, delayMin, fireAt, nullable suggestionId; source, meal link, flags, context a keepKontext/keepMealLink.

**Výstup:** Future\<void>; nové prefs hodnoty a požadavek _scheduleOsNotification.

**Postup:** Context nenull uloží, jinak jej maže pokud !(keepKontext??keepMealLink). Nullable dose/source odstraní starý klíč; delay/fireAt vždy uloží. SuggestionId zapisuje jen při nenull, starý při null neodstraní. Pokud !keepMealLink, každý chybějící link údaj vymaže. PortionChanged nastaví nebo odstraní; portionRescaled uchová jen s nenull dose. Nakonec await plánování fronty.

**Vedlejší účinky:** Mnoho sekvenčních prefs zápisů a následné enqueue/OS schedule.

**Chyby a meze:** Není transakce ani rollback a bool výsledky úložiště ignoruje. Selhání může nechat prefs a frontu nesouhlasit. Nullable suggestionId zde neumí vyčistit starou identitu. Sama enabled preferenci neověřuje.

**Volající a návaznosti:** Dialog Ano, scheduleForTest, snooze, úprava jídla a úspěšný serverový refresh.

**Čas a souběh:** Všechna jídla sdílejí jeden pending slot a ID 30. Nový plán nahrazuje předchozí; keepMealLink je výslovné zachování téhož jídla, ne vícepoložková fronta.

<a id="symbol-f3af1b685d99da48"></a>
### `PizzaEffectReminderService._dayHhmm`

**ID:** `SYMBOL-f3af1b685d99da48` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:736`

```dart
static String _dayHhmm(DateTime t)
```

Doplní den a měsíc k hodině pro identifikaci starého plánu.

**Vstupy:** DateTime t.

**Výstup:** String D. M. HH:mm bez roku.

**Postup:** Vloží day, month a výsledek vlastního _hhmm.

**Vedlejší účinky:** Pouze text v paměti.

**Chyby a meze:** Neuvádí rok, pásmo nebo vlastní převod do místního času; po více letech není absolutní identifikací okamžiku.

**Volající a návaznosti:** lateNotificationBody, alarmNotificationBody a vzdálenější datum textZrusenePripominky.

**Čas a souběh:** Formátuje plánovaný čas dodaný callerem, nikoli skutečné doručení.

<a id="symbol-2907a19f58ed8838"></a>
### `PizzaEffectReminderService.lateNotificationTitle`

**ID:** `SYMBOL-2907a19f58ed8838` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:737`

```dart
static String lateNotificationTitle()
```

Označí opožděnou notifikaci jako dřívější plán druhé dávky.

**Vstupy:** Bez argumentů.

**Výstup:** Pevný český titulek 🍕 Pizza efekt — plán druhé dávky (doručeno opožděně).

**Postup:** Vrátí konstantní String.

**Vedlejší účinky:** Žádné plánování nebo změna dávky.

**Chyby a meze:** Nerozhoduje, zda je doručení skutečně pozdní; až caller vyhodnotí hranici.

**Volající a návaznosti:** _scheduleOsNotification jako lateTitle a opožděný checkPendingOnStartup.

**Čas a souběh:** Tento text neexpiruje uložené číslo a nezjišťuje aktuální stav člověka.

<a id="symbol-0fbaf85ec268d966"></a>
### `PizzaEffectReminderService.lateNotificationBody`

**ID:** `SYMBOL-0fbaf85ec268d966` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:755`

```dart
static String lateNotificationBody({
    required double? dose,
    required DateTime fireAt,
    DateTime? mealTime,
    String? mealName,
    bool portionChanged = false,
    bool portionRescaled = false,
    String jazyk = 'cs',
  })
```

Vypíše opožděně doručený plán s jeho časem, kotvou jídla a zachovaným číslem.

**Vstupy:** Nullable dose, fireAt; optional mealTime/name a portionChanged/portionRescaled default false. V současném kódu repozitáře (úprava `0e3e13f3d`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)) také `jazyk` s výchozí hodnotou `cs`.

**Výstup:** České tělo začínající Plán z … a končící NEJDE o aktuální doporučení, rozhodněte podle glykémie.

**Postup:** Trim neprázdné jméno přidá k jídlu; mealTime přidá HH:mm. Nenull dose vypíše najedno desetinné místo a případný serverový přepočet; ve vydaném APK 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře (od úpravy `0e3e13f3d`, tedy poprvé ve vydaném APK 1.42.0+56 a i ve vydaném APK 1.44.0+58) přes `mmolText(dose, jazyk)`, tedy s čárkou pro každý jazyk kromě `en` (ve vydaném APK 1.41.0+55 vždy s tečkou). Bez dose má změněná porce zvláštní důvod, jinak bez naměřeného čísla. Připojí datum/hodinu plánu a označení opoždění.

**Vedlejší účinky:** Čistá tvorba String; bez IO.

**Chyby a meze:** Nevyhodnocuje >0 nebo finite ani klinickou platnost; nenull nula se zde vypíše. Číslo při opoždění nesnižuje ani neodstraňuje. Nepřidává aktuální CGM/IOB nebo odečet nových dávek.

**Volající a návaznosti:** Předem uložená lateBody fronty a startup při zpoždění alespoň 15 min. Oba volající předávají jazyk `pizza_pending_lang` uložený při naplánování, jinak `cs`.

**Čas a souběh:** Čas plánu zachovává; není pokynem, že se uvedené množství má podat v aktuálním okamžiku. Věty jsou pevně české; jazyk plánu určuje v současném kódu repozitáře jen desetinný oddělovač.

<a id="symbol-c4bfc7364f9470b5"></a>
### `PizzaEffectReminderService.alarmNotificationBody`

**ID:** `SYMBOL-c4bfc7364f9470b5` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:790`

```dart
static String alarmNotificationBody({
    required String body,
    required DateTime fireAt,
  })
```

Doplní systémovému budíku upozornění na možné opožděné doručení s plánovaným časem.

**Vstupy:** Předem sestavené body a fireAt.

**Výstup:** String původní body plus nový řádek ⏰ Plán na … a podmíněné vysvětlení opoždění.

**Postup:** Bez změny připojí datum/hodinu a pevnou českou větu Přišlo-li to později … NEJDE o aktuální doporučení.

**Vedlejší účinky:** Pouze textová projekce.

**Chyby a meze:** Sama nezná aktuální now a nerozhoduje, zda se skutečně opozdilo. Původní číslo/CGM ze snapshotu ponechá v body.

**Volající a návaznosti:** _scheduleOsNotification předává výsledek jako alarmBody společné frontě.

**Čas a souběh:** Systém dostane tuto variantu už při plánování; nevyžaduje Dart výpočet při pozdějším nativním doručení.

<a id="symbol-826ea337e4a9066b"></a>
### `PizzaEffectReminderService.isLateDelivery`

**ID:** `SYMBOL-826ea337e4a9066b` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:800`

```dart
static bool isLateDelivery({required DateTime fireAt, required DateTime now})
```

Zařadí opoždění do textové varianty od přesné hranice patnácti minut.

**Vstupy:** Required fireAt a now.

**Výstup:** bool now.difference(fireAt)>=Duration(minutes:15).

**Postup:** Porovná celý Duration včetně rovnosti; nepoužívá zkrácené inMinutes.

**Vedlejší účinky:** Čistý časový test.

**Chyby a meze:** Komentář o víc než 15 min je užší než skutečný >=. Budoucí fireAt vrátí false. Není to expirace nebo validace dávky.

**Volající a návaznosti:** checkPendingOnStartup; fronta používá stejnou hodnotu lateAfter vlastním doručovacím pravidlem.

**Čas a souběh:** Na přesných 15 min už true; 15 minus libovolný kladný zlomek ne. Pracuje s předanými okamžiky bez nového now.

<a id="symbol-a0ed707f471a014e"></a>
### `PizzaEffectReminderService._scheduleOsNotification`

**ID:** `SYMBOL-a0ed707f471a014e` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:813`

```dart
static Future<void> _scheduleOsNotification(
    double? dose,
    DateTime fireDt,
    String? source, {
    bool portionChanged = false,
    bool portionRescaled = false,
  })
```

Předá frontě běžný, budíkový a opožděný obsah jednoho pizza plánu.

**Vstupy:** Nullable dose, fireDt, source, flags porce; prefs snapshot a optional gatewayOverride.

**Výstup:** Future\<void> z enqueue ID 30 v kanálu pizza_effect_reminder.

**Postup:** Načte prefs a mealTime; vytvoří textyZPrefs. Enqueue předá běžný title/body, alarmBody s časem, enabledPrefKey=pizza_effect_notifications, payload kind=pizza_effect, lateAfter 15 min a lateTitle/lateBody; v současném kódu repozitáře dostane lateBody jazyk plánu `pizza_pending_lang` (jinak `cs`) jen pro desetinný oddělovač. Gateway může být přepsaná testovým seam.

**Vedlejší účinky:** Prefs čtení, uložení společné fronty a požadavek OS exact plánování. Historie ještě nemusí být zapsána.

**Chyby a meze:** Bez catch a bez vlastního enabled guardu; enqueue nezačne globálně dokazovat skutečné doručení. Opakované volání stejného ID nahrazuje položku s novým histId a fired resetem, není no-op ani více plánů.

**Volající a návaznosti:** _scheduleReminder a budoucí checkPendingOnStartup.

**Čas a souběh:** Text se sestaví při plánování. Pozdější smyčka může vybrat lateBody, OS má předem alarmBody; oba mohou mít odlišné doslovné znění.

<a id="symbol-588d1f0d035c746c"></a>
### `PizzaEffectReminderService._fireNotification`

**ID:** `SYMBOL-588d1f0d035c746c` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:864`

```dart
static Future<void> _fireNotification({
    required String title,
    required String body,
  })
```

Okamžitě zobrazí startup fallback a uklidí pending stav bez zavření právě ukázané tile.

**Vstupy:** Required title a body, static gatewayOverride nebo plugin.

**Výstup:** Future\<void>; show ID 30, pokus o historii a vymazaný pending stav.

**Postup:** Vytvoří histId a payload kind=pizza_effect; await gateway.show se specifikací high/vibrate true; await NotificationCenter.record; pak _clearPendingState.

**Vedlejší účinky:** Notifikační show, historie a prefs/fronta úklid.

**Chyby a meze:** Bez vlastního catch. Show chyba přeruší úklid; record vlastní chybu pohltí a úklid přesto může proběhnout. Tato metoda nezískává claim a sama nezapisuje fired marker nebo nekontroluje nativní pending.

**Volající a návaznosti:** checkPendingOnStartup v již splatné větvi bez odpovídajícího fired markeru.

**Čas a souběh:** Dokončené show nedokazuje lidské přečtení. Forget úklid nevolá plugin.cancel, aby nová tile zůstala; na rozdíl od explicitního cancel.

<a id="symbol-3fec70c49247b455"></a>
### `PizzaEffectReminderService.snooze`

**ID:** `SYMBOL-3fec70c49247b455` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:902`

```dart
static Future<void> snooze()
```

Posune existující pending pizza plán o 15 min od aktuálního volání.

**Vstupy:** Prefs s nenull pendingFireAt, dose/delay/source/suggestion/flags a zachovanou meal vazbou.

**Výstup:** Future\<void>; bez fireAt no-op, jinak náhradní plán.

**Postup:** Existence fireAt stačí. _scheduleReminder dostane now+15 min, uložený delay nebo 15, uložená metadata a keepMealLink=true; implicitně tím zachová i context.

**Vedlejší účinky:** Prefs a opětovné enqueue/OS plánování ID 30.

**Chyby a meze:** Nekontroluje enabled nebo actual fired stav. Nevyžaduje nenull dose, právo na plán má i větev bez čísla. Chyby úložiště nebo plánování propadnou.

**Volající a návaznosti:** Veřejný kompatibilní vstup; nové notifikace nemají snooze tlačítko a v běžných app callsites nebylo nové volání nalezeno.

**Čas a souběh:** Zpoždění od jídla nepřepisuje; nový dočasný cíl je 15 min od now, aby pozdější úprava času stále znala původní kotvu.

<a id="symbol-223a30108a233b4d"></a>
### `PizzaEffectReminderService.onMealEventEdited`

**ID:** `SYMBOL-223a30108a233b4d` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:940`

```dart
static Future<void> onMealEventEdited({
    required String localUuid,
    required DateTime newEventTime,
    required double newPortion,
    int? mealId,
  })
```

Přeplánuje dosud nesplatný plán stejného jídla a při změně porce nejprve odstraní staré číslo.

**Vstupy:** UUID, newEventTime, newPortion a optional server mealId; uložený pending stav.

**Výstup:** Future\<void>; no-op pro jinou vazbu, chybějící/stará data nebo termín<=now; jinak náhradní plán a možný serverový lookup.

**Postup:** Reload prefs; ověří UUID, fireAt a now<fireAt, nenull delay. PortionChanged je sticky flag nebo abs(stored-new)>1e-6 při známé storedPortion. TimeChanged je odlišná epoch nebo chybějící čas. Bez obou změn return. Nový čas přepočte jen pokud timeChanged. Await _scheduleReminder s dose null při změně porce, keepKontext=true a novou vazbou. Teprve poté při portionChanged a kladném mealId await server refresh.

**Vedlejší účinky:** Prefs změny, fronta/OS a případně HTTP GET; již uložený jídelní řádek sama nemění.

**Chyby a meze:** Splatný termín zde znamená guard, nikoli důkaz doručení. Neznámá storedPortion sama změnu neprokáže. Bez catch celého těla; uložení plánu může selhat před lookupem. Nové nenull číslo pochází výhradně ze serverové odpovědi.

**Volající a návaznosti:** RecordHistoryPage po úspěšném ulozitUpravuJidla a překladu serverMealId; caller má try/catch a zavírá list až po await.

**Čas a souběh:** Úprava může čekat na lookup nejvýše podle Future timeoutu; fronta už má mezitím verzi bez čísla. Rychlé další editace ošetřuje refresh snapshot guardy, ne atomická DB transakce.

<a id="symbol-f6c404d039f73063"></a>
### `PizzaEffectReminderService.serverMealIdProZaznam`

**ID:** `SYMBOL-f6c404d039f73063` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:1031`

```dart
static int? serverMealIdProZaznam({
    required int eventMealId,
    required String mealNameSnapshot,
    ({int localId, int? serverId, String name})? jakoLokalniId,
    ({int localId, int? serverId, String name})? jakoServeroveId,
  })
```

Rozliší lokální, serverovou a zápornou dočasnou identitu katalogového jídla bez tiché volby nejasné položky.

**Vstupy:** eventMealId, mealNameSnapshot a optional recordy jakoLokalniId/jakoServeroveId s localId, serverId, name.

**Výstup:** int? serverové ID nebo null pro nejasné/nepřiřazené jídlo.

**Postup:** Záporné event ID vrátí negované bez kontroly jména, nula null. Kladné vyžaduje neprázdné normalizované jméno. Lokální interpretace potřebuje kladný SID a jméno; serverová potřebuje SID==event ID a jméno. Když sedí obě, povolí jen stejné localId a vrátí lokální SID. Jinak jediný shodný výklad, nebo null.

**Vedlejší účinky:** Čisté rozhodnutí nad předanými recordy; žádný DAO lookup zde.

**Chyby a meze:** Jméno neprokazuje globální jedinečnost. Lokální record helper sám netestuje na localId==eventMealId, spoléhá na skutečný caller getById. Null neznamená automatickou opravu katalogu.

**Volající a návaznosti:** RecordHistoryPage.serverMealIdProUpravuJidla před HTTP refresh, načítá oba DAO výklady; SyncService ukládá záporné značky v jiné oblasti.

**Čas a souběh:** Nezachycuje účet. Snapshot dvou callerových lookupů není v této funkci zamčený nebo znovu načtený.

<a id="symbol-d1ebfbea2d59bfc9"></a>
### `PizzaEffectReminderService.serverMealIdProZaznam.norm`

**ID:** `SYMBOL-d1ebfbea2d59bfc9` · **Druh:** function · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:1047`

```dart
String norm(String s)
```

Normalizuje pouze okraje a velikost písmen názvu pro rozlišení identity jídla.

**Vstupy:** String s.

**Výstup:** String s.trim().toLowerCase().

**Postup:** Trim a lowercase bez dalších úprav.

**Vedlejší účinky:** Pouze paměť.

**Chyby a meze:** Neodstraňuje diakritiku, nesjednocuje vnitřní mezery a neověřuje totožnost dvou různých jídel stejného názvu.

**Volající a návaznosti:** serverMealIdProZaznam pro snapshot i obě kandidátní jména.

**Čas a souběh:** Synchronní lokální funkce, používá jen předané texty.

<a id="symbol-850cbebcb040858c"></a>
### `PizzaEffectReminderService._refreshSecondDoseFromServer`

**ID:** `SYMBOL-850cbebcb040858c` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:1083`

```dart
static Future<void> _refreshSecondDoseFromServer({
    required int mealId,
    required String localUuid,
    required double portion,
    required int delayMin,
    required DateTime fireAt,
  })
```

Doplní serverové číslo pro novou porci pouze do stále odpovídajícího nesplatného plánu.

**Vstupy:** Server mealId, UUID, portion, delayMin, fireAt; lookup override nebo API; timeout default 4 s.

**Výstup:** Future\<void>; return bez změny při lookup chybě/nepřijatém basis/čísle/stale plánu, jinak náhradní plán s portionRescaled=true.

**Postup:** Pouze lookup await je v try/catch s Future.timeout. Nenull view musí mít SecondDoseBasis.isScaled, jde tedy o scaled_to_portion nebo scaled_above_usual_max. Dose musí být konečná >0. Potom reload prefs a ověřit UUID, storedPortion s tolerancí 1e-6, exact fireAt a now<fireAt. Zapíše nový count, max/TDD a flags; _scheduleReminder(dose, portionRescaled:true, keepMealLink:true).

**Vedlejší účinky:** HTTP, typový model, prefs a znovuzařazení OS plánu.

**Chyby a meze:** Komentář o jakékoli spolehlivě pohlcené výjimce je příliš široký:po lookup catch už chyby prefs/metadata/schedule mohou uniknout. Timeout neruší rozpracovaný request. Guardy a následné await zápisy nejsou jedna transakce, proto nejsou univerzální ochranou každého souběhu.

**Volající a návaznosti:** onMealEventEdited až po úspěšném naplánování bez starého čísla; API/model mají vlastní původní karty.

**Čas a souběh:** Po návratu sítě porovnává stále požadovaný čas a porci. Neaktualizuje zachycené CGM/IOB nebo doseNote, jen metadata náležející novému serverovému číslu.

<a id="symbol-b4c91201eed9b0f0"></a>
### `PizzaEffectReminderService.onMealEventDeleted`

**ID:** `SYMBOL-b4c91201eed9b0f0` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:1151`

```dart
static Future<void> onMealEventDeleted(String localUuid)
```

Zruší pizza plán, pokud patří právě smazané místní jídelní události.

**Vstupy:** localUuid a prefs pendingMealUuid.

**Výstup:** Future\<void>; no-op při jiné vazbě, jinak cancelReminder.

**Postup:** Získá a reloadne prefs, přesně porovná UUID a awaituje cancelReminder, loguje.

**Vedlejší účinky:** Prefs/fronta/OS tile rušení; nemění znovu jídelní DB řádek.

**Chyby a meze:** Bez vlastního catch; caller jej přidává po označení jídla deleted. Nemá časový guard jako editace, takže může zrušit i stále navázanou již viditelnou tile.

**Volající a návaznosti:** RecordHistoryPage:2049 po uložení místního tombstonu.

**Čas a souběh:** Nečeká na serverové DELETE nebo sync, ruší místní připomínku podle lokální identity.

<a id="symbol-d0c094653c2db95a"></a>
### `PizzaEffectReminderService.checkPendingOnStartup`

**ID:** `SYMBOL-d0c094653c2db95a` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:1172`

```dart
static Future<void> checkPendingOnStartup({DateTime? now})
```

Obnoví budoucí pizza plán nebo vyřeší již splatný pending stav při startu.

**Vstupy:** Optional now; reload prefs s fireAt, dose/source/flags, enabled default true a fired markerem fronty.

**Výstup:** Future\<void>; no-op, rušení, úklid, okamžité show nebo nové enqueue.

**Postup:** Bez fireAt vrátí ještě před enabled kontrolou. Vypnuto→cancel. Při now>=fireAt a wasFired(ID 30, exactfireAt) pouze clearPendingState. Jinak již splatný plán okamžitě show:od 15 min late text (v současném kódu repozitáře s jazykem plánu pro desetinný oddělovač), kratší zpoždění textyZPrefs. Budoucí plán vždy _scheduleOsNotification.

**Vedlejší účinky:** Prefs, fronta, nativní show/schedule a historie dle větve.

**Chyby a meze:** Není obecný catch; BGS caller jej má. WasFired je místní marker, ne lidská doručenka. Startup show větev sama nezískává claim a nekontroluje pending OS budík/grace; nelze ji popsat jako stejnou deduplikaci celého drain.

**Volající a návaznosti:** BackgroundCgmService.initialize:1059 po reconcileScheduledNotifications; další runtime zde nebyl vykonán.

**Čas a souběh:** Rovnost s fireAt je splatná; rovnost zpoždění 15 min už late. Budoucí obnova znovu nahradí ID 30, komentář idempotentní neznamená žádný další prefs/native zápis.

<a id="symbol-dc109145f42045ba"></a>
### `PizzaEffectReminderService._removePendingKeys`

**ID:** `SYMBOL-dc109145f42045ba` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:1241`

```dart
static Future<void> _removePendingKeys(SharedPreferences prefs)
```

Odstraní všechny vlastní pending údaje pizza plánu včetně textového kontextu.

**Vstupy:** Předané SharedPreferences.

**Výstup:** Future\<void>.

**Postup:** Sekvenčně remove dose, delay, fireAt, suggestion, source, UUID, čas, porci, flags, jméno a všech 13 _kontextKeys.

**Vedlejší účinky:** Prefs výmazy; bez pluginu nebo frontového zrušení v tomto těle.

**Chyby a meze:** Bez catch nebo transakce; první výjimka může zanechat část polí. Bool výsledky remove se ignorují. Enabled preference zůstává.

**Volající a návaznosti:** _clearPendingState a cancelReminder po vlastním zacházení s frontou.

**Čas a souběh:** Nezruší nově vznikající async zápis jiného calleru; nemá generaci nebo kontrolu vlastníka plánu.

<a id="symbol-e97dbd4d3be160ad"></a>
### `PizzaEffectReminderService._clearPendingState`

**ID:** `SYMBOL-e97dbd4d3be160ad` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:1252`

```dart
static Future<void> _clearPendingState()
```

Vyčistí evidenci dokončeného plánu se zachováním právě zobrazené tile.

**Vstupy:** Static ID 30 a aktuální prefs.

**Výstup:** Future\<void>.

**Postup:** Získá prefs; await ScheduledNotificationQueue.forget(30, prefs); potom _removePendingKeys.

**Vedlejší účinky:** Odstranění fronty a armed/claim evidence plus pending klíče. Forget nevolá plugin.cancel a fired marker ponechá.

**Chyby a meze:** Bez catch; partial úklid je možný. Název clear není rušení nativní tile ani historie; z neúspěšného bool remove nevznikne potvrzení perzistentního výmazu.

**Volající a návaznosti:** _fireNotification po show/record a startup větev s přesným fired markerem.

**Čas a souběh:** Po show zachovává UI oznámení ke čtení. Není totéž co explicitní cancelReminder.

<a id="symbol-b937f410e4963d98"></a>
### `PizzaEffectReminderService.cancelReminder`

**ID:** `SYMBOL-b937f410e4963d98` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:1259`

```dart
static Future<void> cancelReminder()
```

Výslovně odvolá pizza plán včetně zobrazené tile a vlastních prefs.

**Vstupy:** ID 30, static plugin a optional gatewayOverride.

**Výstup:** Future\<void>.

**Postup:** Nejprve ScheduledNotificationQueue.cancel s plugin/gateway; pak získá prefs a _removePendingKeys.

**Vedlejší účinky:** Rušení fronty, OS a fired/armed/claim metadat; pending prefs výmaz.

**Chyby a meze:** Bez celkového catch nebo rollback. Produkční gateway.cancel své platformní chyby potlačí, takže void sám není důkaz fyzického zrušení. Historii ani enabled flag nemaže.

**Volající a návaznosti:** onMealEventDeleted, onNotificationsDisabled, vypnutý startup a account_switch_cleanup.

**Čas a souběh:** Souběžný nový plán může sdílet stejné ID a klíče; zde není snapshotový guard nebo mutex.

<a id="symbol-7c450f611dc2930d"></a>
### `PizzaEffectReminderService.onNotificationsDisabled`

**ID:** `SYMBOL-7c450f611dc2930d` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:1276`

```dart
static Future<DateTime?> onNotificationsDisabled()
```

Odvolá plán při vypnutí přepínače a vrátí jeho čas pro uživatelskou odezvu.

**Vstupy:** Prefs fireAt a přesný fired marker ID 30.

**Výstup:** Future<DateTime?>; null bez uloženého termínu nebo s fired markerem, jinak lokální DateTime bývalého plánu.

**Postup:** Reload prefs; načte fireAt, odvodí uzDoruceno jen z wasFired; vždy await cancelReminder; pak volí návrat.

**Vedlejší účinky:** Zrušení fronty/OS a pending stavu.

**Chyby a meze:** Sama nezapisuje enabled=false, to musí udělat caller. Vrácený termín není potvrzení, že nikdy nebylo OS show; fired marker není univerzální nativní ani lidská doručenka.

**Volající a návaznosti:** NotificationsPage:546 po setBool false; pro nenull výsledek zobrazí textZrusenePripominky ve SnackBar.

**Čas a souběh:** Čas čte před cancel a může vrátit i minulý nesignovaný plán bez fired markeru. Nehodnotí jeho stáří vůči now.

<a id="symbol-b5a0a69a0c66adce"></a>
### `PizzaEffectReminderService.textZrusenePripominky`

**ID:** `SYMBOL-b5a0a69a0c66adce` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:1289`

```dart
static String textZrusenePripominky(DateTime fireAt, DateTime now)
```

Připraví českou zpětnou vazbu o odvolaném termínu pizza plánu.

**Vstupy:** DateTime fireAt a now.

**Výstup:** String Zrušena i dnešní/zítřejší připomínka nebo připomínka s datem.

**Postup:** Rozdíl lokálních půlnocí.inDays určí den<=0, den 1 nebo další den. Hodiny 2, 3, 4, 12, 13, 14, 20, 21, 22, 23 použijí ve, jiné v; vzdálenější datum _dayHhmm.

**Vedlejší účinky:** Pouze textová tvorba.

**Chyby a meze:** Minulost označí dnešní. DST může změnit inDays sousedních půlnocí; nejde o kalendářní pořadové číslo dne. Funkce sama zrušení neprovádí ani neověřuje.

**Volající a návaznosti:** NotificationsPage po nenull návratu onNotificationsDisabled.

**Čas a souběh:** Nepoužívá globální now, formátuje oba výslovně dodané vstupy; bez roku a bez lokalizačního přepínače.

<a id="symbol-77ccd0d06c84da33"></a>
### `PizzaEffectReminderService.getPendingSuggestionId`

**ID:** `SYMBOL-77ccd0d06c84da33` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/pizza_effect_reminder_service.dart:1305`

```dart
static Future<int?> getPendingSuggestionId()
```

Zpřístupní uloženou vazbu pending plánu na původní suggestion pro následné sledování.

**Vstupy:** SharedPreferences klíč pizza_pending_suggestion_id.

**Výstup:** Future<int?> hodnoty z cache.

**Postup:** Získá prefs a vrátí getInt; neudělá reload ani další podmínku.

**Vedlejší účinky:** Čtení prefs.

**Chyby a meze:** Netestuje existenci fireAt nebo UUID. _scheduleReminder při null novém suggestionId starý klíč nemaže, takže návrat nemusí dokazovat vazbu právě potvrzeného nového plánu.

**Volající a návaznosti:** Veřejný helper pro override tracking; v cíleném hledání mobile/lib mimo definici nebyl aktuální invocation caller nalezen.

**Čas a souběh:** Hodnota může být starší cache; vlastní účetní generaci nebo timestamp nenese.

<a id="symbol-91741c6b39639814"></a>
### `PizzaNotifikace`

**ID:** `SYMBOL-91741c6b39639814` · **Druh:** class · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:23`

```dart
class PizzaNotifikace
```

Vrací dvojici výsledných textů pizza oznámení bez vedlejšího účinku.

**Vstupy:** String title a body.

**Výstup:** Objekt se dvěma final poli.

**Postup:** Nosič vytvoří pure formatter nebo obal, který přidává větu o přepočtu; není to NotificationSpec ani doručenka.

**Vedlejší účinky:** Pouze paměť.

**Chyby a meze:** Obsahuje text, nemá zdrojovou identitu, časovou validaci, prioritu kanálu nebo sám bezpečnostní posouzení čísla.

**Volající a návaznosti:** pizzaNotifikace a PizzaEffectReminderService.textyZPrefs.

**Čas a souběh:** Final String reference zachovávají sestavený text; pozdější změna CGM je automaticky nepřepočte.

<a id="symbol-f5b52e2fcdf77227"></a>
### `PizzaNotifikace.new`

**ID:** `SYMBOL-f5b52e2fcdf77227` · **Druh:** constructor · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:27`

```dart
const PizzaNotifikace({required this.title, required this.body})
```

Sestaví neměnný nosič titulku a těla.

**Vstupy:** Required title a body jako String.

**Výstup:** const PizzaNotifikace.

**Postup:** Přímo přiřadí obě pole.

**Vedlejší účinky:** Žádné IO nebo notifikační volání.

**Chyby a meze:** Nekontroluje prázdnost, délku ani obsah; formát a pravdivost textu řeší caller.

**Volající a návaznosti:** Pure pizzaNotifikace a textyZPrefs při prefixu portionRescaled.

**Čas a souběh:** Synchronní konstrukce bez zachycení now.

<a id="symbol-ba2f66e3949e244c"></a>
### `_hhmm`

**ID:** `SYMBOL-ba2f66e3949e244c` · **Druh:** function · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:39`

```dart
String _hhmm(DateTime t)
```

Vypíše čas CGM, jídla nebo obvyklého plánu uvnitř pure textového modulu.

**Vstupy:** DateTime t.

**Výstup:** String HH:mm.

**Postup:** Hodinu a minutu doplní padLeft na 2 znaky a spojí dvojtečkou.

**Vedlejší účinky:** Pouze formátování.

**Chyby a meze:** Nevykoná převod pásma a nepřidá datum. Nezaměňovat s vlastní stejnojmennou static metodou služby.

**Volající a návaznosti:** pizzaNotifikace pro titulek, CGM řádky i větu o zpětném zápisu.

**Čas a souběh:** Používá časové komponenty dodaného snapshotu, ne živé hodiny.

<a id="symbol-70da5a1a9b23e22d"></a>
### `_u`

**ID:** `SYMBOL-70da5a1a9b23e22d` · **Druh:** function · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:42`

```dart
String _u(double v, String jazyk)
```

Naformátuje jednotkové číslo na jedno desetinné místo a zvolí desetinný oddělovač.

**Vstupy:** double v a String jazyk.

**Výstup:** String s jedním desetinným místem pro běžné konečné číslo.

**Postup:** v.toStringAsFixed(1); pouze přesné en nechá tečku, jinak replaceAll tečky čárkou.

**Vedlejší účinky:** Pouze text, žádné zaokrouhlení uložené dávky.

**Chyby a meze:** Nevaliduje finite nebo kladnost; speciální hodnoty předané přímo mohou být textově zobrazené. jazyk en-US nepovažuje za en.

**Volající a návaznosti:** pizzaNotifikace pro dávku, odečet, CGM, IOB, maximum a TDD.

**Čas a souběh:** Výstup je vizuální zaokrouhlení; další aritmetika odečtu předtím používá původní double hodnoty.

<a id="symbol-3ecf56defc7f727a"></a>
### `_zJidel`

**ID:** `SYMBOL-3ecf56defc7f727a` · **Druh:** function · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:48`

```dart
String _zJidel(int n, String jazyk)
```

Vytvoří jazykovou frázi o počtu podkladových jídel.

**Vstupy:** int n a jazyk.

**Výstup:** String from N meal(s), z N jedla/jedál nebo z N jídla/jídel.

**Postup:** Přesné en a sk mají vlastní větev, jinak čeština. Jednotné číslo zvolí pouze n==1.

**Vedlejší účinky:** Žádné IO nebo změna počtu.

**Chyby a meze:** Neověřuje kladnost ani správnost serverového počtu. Běžný caller jej volá jen při pocetJidel>0.

**Volající a návaznosti:** pizzaNotifikace při kladném čísle a kladném počtu jídel.

**Čas a souběh:** Jde o formátování přijatého sample count, ne nový výběr nebo agregaci protokolů.

<a id="symbol-1884c23a39437808"></a>
### `pizzaNotifikace`

**ID:** `SYMBOL-1884c23a39437808` · **Druh:** function · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:69`

```dart
PizzaNotifikace pizzaNotifikace({
  required DateTime ted,
  String? jidlo,
  DateTime? casJidla,
  double? obvyklaDavka,
  int pocetJidel = 0,
  double podanoPoPrvni = 0,
  double? cgm,
  String? sipka,
  DateTime? casCgm,
  double? iob,
  double? osobniMax,
  bool nadOsobnimMax = false,
  double? tddAvg,
  bool nadTdd40 = false,
  DateTime? casZapisuJidla,
  DateTime? obvyklyCas,
  String? vysvetleniBezCisla,
  bool zPlanovani = false,
  bool sCgmRadkem = true,
  String jazyk = 'cs',
})
```

Sestaví text druhé dávky a jejího kontextu z výslovně předaných hodnot.

**Vstupy:** Required ted; optional jméno/čas jídla, obvyklaDavka, sampleCount, podanoPoPrvni default 0, CGM/čas/šipka, IOB, maximum/TDD flags, zápis/obvyklý čas, důvod, jazyk a textové přepínače.

**Výstup:** PizzaNotifikace(title, body); řádky v pevném pořadí.

**Postup:** Titulek podle neprázdného trim jména a času. CGM přijme jen s časem nejvýše ted+1 min a stářím<=15 min. Nízké g<4.5 přidá první varování. Kladné x vypíše jako obvyklou dávku; kladné y přidá max(0, x-y), pak převzaté flags maxima a TDD s nenull podklady. Jinak důvod a rozhodovací větu. Poté volitelný CGM/IOB řádek; nakonec zpětný zápis při zpoždění>30 min a obvyklém čase<=ted. Join novým řádkem.

**Vedlejší účinky:** Čistá paměťová funkce; nečte aktuální senzory, DB nebo historii dávek.

**Chyby a meze:** Toto jsou vlastní textové brány implementace, ne klinicky schválená doporučení. Neověřuje finite hodnoty. Flags nad maximum/TDD pouze přebírá, neporovnává x s hranicí. sCgmRadkem=false vypne CGM řádek, ale ne samostatné první low varování. Samotný formát neupravuje serverové číslo, x-y je jen zobrazený zbytek.

**Volající a návaznosti:** textyZPrefs předává snapshot a podanoPoPrvni nechává 0; další nalezené invocation místa jsou zdrojové testy, které zde neběžely.

**Čas a souběh:** CGM tolerance je uzavřené stáří−1 až+15 min, včetně jedné minuty budoucnosti navzdory komentáři. Retrolog má přísnou 30 min mez. zPlanovani mění slovní čas, nikoli načtení nových dat.

<a id="symbol-3cf37417ecf076b8"></a>
### `_Texty`

**ID:** `SYMBOL-3cf37417ecf076b8` · **Druh:** class · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:181`

```dart
class _Texty
```

Sdružuje pevné jazykové texty a osm formátovacích callbacků pro pure pizza text.

**Vstupy:** Tři String štítky a osm String-returning funkcí pro low, dávku, odečet, maximum, TDD, CGM, missing CGM a retrolog.

**Výstup:** Tři statické jazykové sady cs/en/sk dostupné přes pro.

**Postup:** Sady mají shodné role callbacků a různé doslovné texty; výpočet podmínek zůstává v pizzaNotifikace.

**Vedlejší účinky:** Pouze paměťové nosiče a String interpolace.

**Chyby a meze:** Přepnutí sady nezmění dávku nebo prahy. Komentář o překladu k revizi není doklad dokončeného jazykového ani klinického schválení.

**Volající a návaznosti:** pizzaNotifikace vybírá pro(jazyk); constructor sady je interní.

**Čas a souběh:** Není AppLocalizations ani reaktivní listener jazyka; konkrétní sada se vybírá při tvorbě textu.

<a id="symbol-f3a65dcacf5b98bf"></a>
### `_Texty.new`

**ID:** `SYMBOL-f3a65dcacf5b98bf` · **Druh:** constructor · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:195`

```dart
const _Texty({
    required this.titulek,
    required this.jidloV,
    required this.rozhodni,
    required this.nizko,
    required this.obvykla,
    required this.odecteno,
    required this.nadMax,
    required this.nadTdd40,
    required this.cgm,
    required this.cgmChybi,
    required this.zpetne,
  })
```

Připojí všechny textové role jedné jazykové sady.

**Vstupy:** 11 required hodnot: 3 String štítky a 8 callbacků.

**Výstup:** const _Texty s final referencemi.

**Postup:** Přímo přiřadí pole bez dalšího vyhodnocení callbacků.

**Vedlejší účinky:** Pouze konstrukce objektu.

**Chyby a meze:** Nevaliduje význam textů ani shodu parametrů s klinickým kontextem. Callbacky dostávají již naformátované řetězce.

**Volající a návaznosti:** Statické _cs, _en, _sk sady stejného modulu.

**Čas a souběh:** Nevytváří timer nebo snapshot hodin; časové fráze dostane z calleru.

<a id="symbol-ed0e40e6aa4ea958"></a>
### `_Texty.pro`

**ID:** `SYMBOL-ed0e40e6aa4ea958` · **Druh:** method · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:209`

```dart
static _Texty pro(String jazyk)
```

Vybere přesnou anglickou, slovenskou nebo záložní českou sadu.

**Vstupy:** String jazyk.

**Výstup:** Jedna z referencí _en, _sk, _cs.

**Postup:** Switch en→_en, sk→_sk, jinak _cs.

**Vedlejší účinky:** Žádné prefs nebo změna globálního locale.

**Chyby a meze:** Nedělí regionální tagy; en-US nebo neznámá hodnota použije cs. Nemění případný vložený český důvod od služby.

**Volající a návaznosti:** pizzaNotifikace na začátku sestavení.

**Čas a souběh:** Sada odpovídá právě dodanému String, ne automaticky pozdější změně nastavení aplikace.

<a id="symbol-65798d2bed389aad"></a>
### `_Texty.@nizko:1`

**ID:** `SYMBOL-65798d2bed389aad` · **Druh:** callback · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:224`

```dart
(g, kdy)
```

Formátuje výraznou poznámku nízké glykémie v češtině.

**Stálá role callbacku:** `pizza.text.cs.lowWarning`

**Vstupy:** g a nullable kdy jako již formátované String.

**Výstup:** String jazykové sady cs.

**Postup:** Dvě textové varianty podle kdy==null:aktuální je nízko, nebo historická byla v čase. Obě obsahují větu o zvážení 15–30 min a malého jídla.

**Vedlejší účinky:** Pouze interpolace textu; bez IO nebo mutace dávky.

**Chyby a meze:** Null kdy volí přítomný čas, nenull i prázdný zvolí historickou variantu. Hranici 4.5 ani čerstvost zde znovu neověřuje.

**Volající a návaznosti:** První řádek pizzaNotifikace při přijatém CGM pod 4.5. Sada _cs.

**Čas a souběh:** Snapshotové řetězce z calleru; výběr časové varianty není nový dotaz nebo kontrola skutečného doručení.

**Přesný aktuální textový callback (zdroj, nevykonán):**

```dart
(g, kdy) => kdy == null
        ? '⚠️ Glykémie je nízko ($g). Dávku řídíte vy — zvažte odložit o '
            '15–30 min nebo nejdřív něco malého sníst.'
        : '⚠️ Glykémie byla v $kdy nízko ($g). Dávku řídíte vy — zvažte odložit '
            'o 15–30 min nebo nejdřív něco malého sníst.'
```

<a id="symbol-c44a6ef2383eedba"></a>
### `_Texty.@obvykla:1`

**ID:** `SYMBOL-c44a6ef2383eedba` · **Druh:** callback · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:229`

```dart
(x, zN)
```

Vypíše obvyklou druhou dávku a volitelný počet podkladových jídel v češtině.

**Stálá role callbacku:** `pizza.text.cs.usualDose`

**Vstupy:** x a nullable zN jako String.

**Výstup:** String jazykové sady cs.

**Postup:** Vloží x U; nenull zN doplní v závorce za jednotkami.

**Vedlejší účinky:** Pouze interpolace textu; bez IO nebo mutace dávky.

**Chyby a meze:** Nekontroluje x>0 a neshromažďuje měření. Dávku nebo pluralitu už připravil rodič.

**Volající a návaznosti:** Kladná dávková větev pizzaNotifikace před odečtem. Sada _cs.

**Čas a souběh:** Snapshotové řetězce z calleru; výběr časové varianty není nový dotaz nebo kontrola skutečného doručení.

**Přesný aktuální textový callback (zdroj, nevykonán):**

```dart
(x, zN) => 'Obvyklá druhá dávka: $x U${zN != null ? ' ($zN)' : ''}.'
```

<a id="symbol-67cd6b331d96a491"></a>
### `_Texty.@odecteno:1`

**ID:** `SYMBOL-67cd6b331d96a491` · **Druh:** callback · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:230`

```dart
(y, zbyva)
```

Vysvětlí už podané množství a zobrazený zbytek v češtině.

**Stálá role callbacku:** `pizza.text.cs.givenAfterMeal`

**Vstupy:** y a zbyva jako hotové String v U.

**Výstup:** String jazykové sady cs.

**Postup:** Vypíše již podáno po jídle a šipkou zbývající množství s označením odečtu.

**Vedlejší účinky:** Pouze interpolace textu; bez IO nebo mutace dávky.

**Chyby a meze:** Sama neodečítá ani nečte dávky z DB. Zbyva musí být dříve vypočtené max(0, x-y).

**Volající a návaznosti:** pizzaNotifikace pouze při kladném x i y. Sada _cs.

**Čas a souběh:** Snapshotové řetězce z calleru; výběr časové varianty není nový dotaz nebo kontrola skutečného doručení.

**Přesný aktuální textový callback (zdroj, nevykonán):**

```dart
(y, zbyva) =>
        'Po jídle už podáno $y U → zbývá $zbyva U (odečteno).'
```

<a id="symbol-3b6bbc45450605fa"></a>
### `_Texty.@nadMax:1`

**ID:** `SYMBOL-3b6bbc45450605fa` · **Druh:** callback · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:232`

```dart
(m)
```

Uvede upozornění nad dodaným osobním maximem v češtině.

**Stálá role callbacku:** `pizza.text.cs.aboveUsualMax`

**Vstupy:** m jako již formátovaný String U.

**Výstup:** String jazykové sady cs.

**Postup:** Text varuje před vyšším číslem než dosavadní druhá dávka tohoto jídla a vloží max m U.

**Vedlejší účinky:** Pouze interpolace textu; bez IO nebo mutace dávky.

**Chyby a meze:** Nepočítá nebo neporovnává maximum; serverový příznak rozhodl rodič. Neoznačovat m za nově normalizovanou hranici.

**Volající a návaznosti:** pizzaNotifikace při x>0, nadOsobnimMax a nenull osobniMax. Sada _cs.

**Čas a souběh:** Snapshotové řetězce z calleru; výběr časové varianty není nový dotaz nebo kontrola skutečného doručení.

**Přesný aktuální textový callback (zdroj, nevykonán):**

```dart
(m) =>
        '⚠️ Vyšší než vaše dosavadní druhá dávka u tohoto jídla (max. $m U).'
```

<a id="symbol-1a3a9a432544b06d"></a>
### `_Texty.@nadTdd40:1`

**ID:** `SYMBOL-1a3a9a432544b06d` · **Druh:** callback · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:234`

```dart
(d, s)
```

Uvede text upozornění nad 40 % průměrné denní dávky v češtině.

**Stálá role callbacku:** `pizza.text.cs.aboveTdd40`

**Vstupy:** d a s jako String pro dávku a průměrnou TDD.

**Výstup:** String jazykové sady cs.

**Postup:** Vloží d U a s U do věty více než 40 % průměrné denní dávky.

**Vedlejší účinky:** Pouze interpolace textu; bez IO nebo mutace dávky.

**Chyby a meze:** Žádnou 40% mez ani její zaokrouhlení nepočítá. I nekonzistentní flag se může projevit v textu, proto není callback validační brána.

**Volající a návaznosti:** pizzaNotifikace při x>0, nadTdd40 a nenull tddAvg. Sada _cs.

**Čas a souběh:** Snapshotové řetězce z calleru; výběr časové varianty není nový dotaz nebo kontrola skutečného doručení.

**Přesný aktuální textový callback (zdroj, nevykonán):**

```dart
(d, s) =>
        '⚠️ $d U je víc než 40 % vaší průměrné denní dávky ($s U).'
```

<a id="symbol-83ddb89be4f81dc9"></a>
### `_Texty.@cgm:1`

**ID:** `SYMBOL-83ddb89be4f81dc9` · **Druh:** callback · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:236`

```dart
(g, kdy, iob, {required zPlanovani})
```

Vypíše dostupné CGM s časem a volitelným IOB v češtině.

**Stálá role callbacku:** `pizza.text.cs.cgmAvailable`

**Vstupy:** g, kdy, nullable iob a required zPlanovani bool.

**Výstup:** String jazykové sady cs.

**Postup:** Nenull iob přidá za CGM. zPlanovani vybere při naplánování, jinak teď; čas měření vypíše v obou větvích.

**Vedlejší účinky:** Pouze interpolace textu; bez IO nebo mutace dávky.

**Chyby a meze:** Nenačte živé CGM a nevaliduje jeho stáří nebo jednotku. Jazykový přítomný čas je jen zvolený textový režim.

**Volající a návaznosti:** pizzaNotifikace při sCgmRadkem a nenull přijatém g/čase. Sada _cs.

**Čas a souběh:** Snapshotové řetězce z calleru; výběr časové varianty není nový dotaz nebo kontrola skutečného doručení.

**Přesný aktuální textový callback (zdroj, nevykonán):**

```dart
(g, kdy, iob, {required zPlanovani}) {
      final i = iob != null ? ', aktivní inzulin $iob U' : '';
      return zPlanovani
          ? 'Při naplánování: CGM $g ($kdy)$i.'
          : 'Teď: CGM $g ($kdy)$i.';
    }
```

<a id="symbol-cc9553c4b55fdae5"></a>
### `_Texty.@cgmChybi:1`

**ID:** `SYMBOL-cc9553c4b55fdae5` · **Druh:** callback · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:242`

```dart
(posledni, iob, {required zPlanovani})
```

Vysvětlí chybějící CGM s případným časem posledního měření a IOB v češtině.

**Stálá role callbacku:** `pizza.text.cs.cgmUnavailable`

**Vstupy:** nullable posledni, nullable iob a required zPlanovani.

**Výstup:** String jazykové sady cs.

**Postup:** Nenull posledni doplní závorce; nenull iob další větu. zPlanovani zvolí při naplánování nebylo k dispozici, jinak teď nemám.

**Vedlejší účinky:** Pouze interpolace textu; bez IO nebo mutace dávky.

**Chyby a meze:** Čas posledni může patřit odmítnutému zastaralému nebo budoucímu vstupu. Text sám neprokazuje výpadek senzoru ani dostupnost dat v jiné službě.

**Volající a návaznosti:** pizzaNotifikace při zapnutém CGM řádku bez přijatého g/času. Sada _cs.

**Čas a souběh:** Snapshotové řetězce z calleru; výběr časové varianty není nový dotaz nebo kontrola skutečného doručení.

**Přesný aktuální textový callback (zdroj, nevykonán):**

```dart
(posledni, iob, {required zPlanovani}) {
      final p = posledni != null ? ' (poslední $posledni)' : '';
      final i = iob != null ? ' Aktivní inzulin $iob U.' : '';
      return zPlanovani
          ? 'Při naplánování CGM nebylo k dispozici$p.$i'
          : 'CGM teď nemám$p.$i';
    }
```

<a id="symbol-ffe700d6d4ec0645"></a>
### `_Texty.@zpetne:1`

**ID:** `SYMBOL-ffe700d6d4ec0645` · **Druh:** callback · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:249`

```dart
(obvykly)
```

Přidá větu o zpětném zápisu a již uplynulém obvyklém čase v češtině.

**Stálá role callbacku:** `pizza.text.cs.mealLoggedLate`

**Vstupy:** String obvykly HH:mm.

**Výstup:** String jazykové sady cs.

**Postup:** Vloží obvyklý čas do věty jídlo zapsané zpětně a upozorní, že už uplynul.

**Vedlejší účinky:** Pouze interpolace textu; bez IO nebo mutace dávky.

**Chyby a meze:** Sama neporovnává časy; hranici>30 min a obvykly<=ted vyhodnotil rodič. Neplánuje nový termín.

**Volající a návaznosti:** Poslední řádek pizzaNotifikace při splněném retrolog guardu. Sada _cs.

**Čas a souběh:** Snapshotové řetězce z calleru; výběr časové varianty není nový dotaz nebo kontrola skutečného doručení.

**Přesný aktuální textový callback (zdroj, nevykonán):**

```dart
(obvykly) => 'Jídlo zapsané zpětně — obvyklý čas druhé dávky '
        '($obvykly) už uplynul, zohledněte to.'
```

<a id="symbol-1bb8e87d555f7e33"></a>
### `_Texty.@nizko:2`

**ID:** `SYMBOL-1bb8e87d555f7e33` · **Druh:** callback · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:257`

```dart
(g, kdy)
```

Formátuje výraznou poznámku nízké glykémie v angličtině.

**Stálá role callbacku:** `pizza.text.en.lowWarning`

**Vstupy:** g a nullable kdy jako již formátované String.

**Výstup:** String jazykové sady en.

**Postup:** Dvě textové varianty podle kdy==null:aktuální je nízko, nebo historická byla v čase. Obě obsahují větu o zvážení 15–30 min a malého jídla.

**Vedlejší účinky:** Pouze interpolace textu; bez IO nebo mutace dávky.

**Chyby a meze:** Null kdy volí přítomný čas, nenull i prázdný zvolí historickou variantu. Hranici 4.5 ani čerstvost zde znovu neověřuje.

**Volající a návaznosti:** První řádek pizzaNotifikace při přijatém CGM pod 4.5. Sada _en.

**Čas a souběh:** Snapshotové řetězce z calleru; výběr časové varianty není nový dotaz nebo kontrola skutečného doručení.

**Přesný aktuální textový callback (zdroj, nevykonán):**

```dart
(g, kdy) => kdy == null
        ? '⚠️ Glucose is low ($g). The dose is your call — consider waiting '
            '15–30 min or eating something small first.'
        : '⚠️ Glucose was low at $kdy ($g). The dose is your call — consider '
            'waiting 15–30 min or eating something small first.'
```

<a id="symbol-b7164448ea2c3dcd"></a>
### `_Texty.@obvykla:2`

**ID:** `SYMBOL-b7164448ea2c3dcd` · **Druh:** callback · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:262`

```dart
(x, zN)
```

Vypíše obvyklou druhou dávku a volitelný počet podkladových jídel v angličtině.

**Stálá role callbacku:** `pizza.text.en.usualDose`

**Vstupy:** x a nullable zN jako String.

**Výstup:** String jazykové sady en.

**Postup:** Vloží x U; nenull zN doplní v závorce za jednotkami.

**Vedlejší účinky:** Pouze interpolace textu; bez IO nebo mutace dávky.

**Chyby a meze:** Nekontroluje x>0 a neshromažďuje měření. Dávku nebo pluralitu už připravil rodič.

**Volající a návaznosti:** Kladná dávková větev pizzaNotifikace před odečtem. Sada _en.

**Čas a souběh:** Snapshotové řetězce z calleru; výběr časové varianty není nový dotaz nebo kontrola skutečného doručení.

**Přesný aktuální textový callback (zdroj, nevykonán):**

```dart
(x, zN) => 'Usual second dose: $x U${zN != null ? ' ($zN)' : ''}.'
```

<a id="symbol-6707e229c20e82f0"></a>
### `_Texty.@odecteno:2`

**ID:** `SYMBOL-6707e229c20e82f0` · **Druh:** callback · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:263`

```dart
(y, zbyva)
```

Vysvětlí už podané množství a zobrazený zbytek v angličtině.

**Stálá role callbacku:** `pizza.text.en.givenAfterMeal`

**Vstupy:** y a zbyva jako hotové String v U.

**Výstup:** String jazykové sady en.

**Postup:** Vypíše již podáno po jídle a šipkou zbývající množství s označením odečtu.

**Vedlejší účinky:** Pouze interpolace textu; bez IO nebo mutace dávky.

**Chyby a meze:** Sama neodečítá ani nečte dávky z DB. Zbyva musí být dříve vypočtené max(0, x-y).

**Volající a návaznosti:** pizzaNotifikace pouze při kladném x i y. Sada _en.

**Čas a souběh:** Snapshotové řetězce z calleru; výběr časové varianty není nový dotaz nebo kontrola skutečného doručení.

**Přesný aktuální textový callback (zdroj, nevykonán):**

```dart
(y, zbyva) =>
        'Already given after the meal: $y U → $zbyva U left (subtracted).'
```

<a id="symbol-e3e7a57a35513d42"></a>
### `_Texty.@nadMax:2`

**ID:** `SYMBOL-e3e7a57a35513d42` · **Druh:** callback · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:265`

```dart
(m)
```

Uvede upozornění nad dodaným osobním maximem v angličtině.

**Stálá role callbacku:** `pizza.text.en.aboveUsualMax`

**Vstupy:** m jako již formátovaný String U.

**Výstup:** String jazykové sady en.

**Postup:** Text varuje před vyšším číslem než dosavadní druhá dávka tohoto jídla a vloží max m U.

**Vedlejší účinky:** Pouze interpolace textu; bez IO nebo mutace dávky.

**Chyby a meze:** Nepočítá nebo neporovnává maximum; serverový příznak rozhodl rodič. Neoznačovat m za nově normalizovanou hranici.

**Volající a návaznosti:** pizzaNotifikace při x>0, nadOsobnimMax a nenull osobniMax. Sada _en.

**Čas a souběh:** Snapshotové řetězce z calleru; výběr časové varianty není nový dotaz nebo kontrola skutečného doručení.

**Přesný aktuální textový callback (zdroj, nevykonán):**

```dart
(m) =>
        '⚠️ Higher than your largest second dose for this meal so far '
        '(max. $m U).'
```

<a id="symbol-8ea74b9bda3643f3"></a>
### `_Texty.@nadTdd40:2`

**ID:** `SYMBOL-8ea74b9bda3643f3` · **Druh:** callback · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:268`

```dart
(d, s)
```

Uvede text upozornění nad 40 % průměrné denní dávky v angličtině.

**Stálá role callbacku:** `pizza.text.en.aboveTdd40`

**Vstupy:** d a s jako String pro dávku a průměrnou TDD.

**Výstup:** String jazykové sady en.

**Postup:** Vloží d U a s U do věty více než 40 % průměrné denní dávky.

**Vedlejší účinky:** Pouze interpolace textu; bez IO nebo mutace dávky.

**Chyby a meze:** Žádnou 40% mez ani její zaokrouhlení nepočítá. I nekonzistentní flag se může projevit v textu, proto není callback validační brána.

**Volající a návaznosti:** pizzaNotifikace při x>0, nadTdd40 a nenull tddAvg. Sada _en.

**Čas a souběh:** Snapshotové řetězce z calleru; výběr časové varianty není nový dotaz nebo kontrola skutečného doručení.

**Přesný aktuální textový callback (zdroj, nevykonán):**

```dart
(d, s) =>
        '⚠️ $d U is more than 40 % of your average daily dose ($s U).'
```

<a id="symbol-21fdcdf585fff080"></a>
### `_Texty.@cgm:2`

**ID:** `SYMBOL-21fdcdf585fff080` · **Druh:** callback · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:270`

```dart
(g, kdy, iob, {required zPlanovani})
```

Vypíše dostupné CGM s časem a volitelným IOB v angličtině.

**Stálá role callbacku:** `pizza.text.en.cgmAvailable`

**Vstupy:** g, kdy, nullable iob a required zPlanovani bool.

**Výstup:** String jazykové sady en.

**Postup:** Nenull iob přidá za CGM. zPlanovani vybere při naplánování, jinak teď; čas měření vypíše v obou větvích.

**Vedlejší účinky:** Pouze interpolace textu; bez IO nebo mutace dávky.

**Chyby a meze:** Nenačte živé CGM a nevaliduje jeho stáří nebo jednotku. Jazykový přítomný čas je jen zvolený textový režim.

**Volající a návaznosti:** pizzaNotifikace při sCgmRadkem a nenull přijatém g/čase. Sada _en.

**Čas a souběh:** Snapshotové řetězce z calleru; výběr časové varianty není nový dotaz nebo kontrola skutečného doručení.

**Přesný aktuální textový callback (zdroj, nevykonán):**

```dart
(g, kdy, iob, {required zPlanovani}) {
      final i = iob != null ? ', insulin on board $iob U' : '';
      return zPlanovani
          ? 'When scheduled: CGM $g ($kdy)$i.'
          : 'Now: CGM $g ($kdy)$i.';
    }
```

<a id="symbol-029abe46f6f04b82"></a>
### `_Texty.@cgmChybi:2`

**ID:** `SYMBOL-029abe46f6f04b82` · **Druh:** callback · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:276`

```dart
(posledni, iob, {required zPlanovani})
```

Vysvětlí chybějící CGM s případným časem posledního měření a IOB v angličtině.

**Stálá role callbacku:** `pizza.text.en.cgmUnavailable`

**Vstupy:** nullable posledni, nullable iob a required zPlanovani.

**Výstup:** String jazykové sady en.

**Postup:** Nenull posledni doplní závorce; nenull iob další větu. zPlanovani zvolí při naplánování nebylo k dispozici, jinak teď nemám.

**Vedlejší účinky:** Pouze interpolace textu; bez IO nebo mutace dávky.

**Chyby a meze:** Čas posledni může patřit odmítnutému zastaralému nebo budoucímu vstupu. Text sám neprokazuje výpadek senzoru ani dostupnost dat v jiné službě.

**Volající a návaznosti:** pizzaNotifikace při zapnutém CGM řádku bez přijatého g/času. Sada _en.

**Čas a souběh:** Snapshotové řetězce z calleru; výběr časové varianty není nový dotaz nebo kontrola skutečného doručení.

**Přesný aktuální textový callback (zdroj, nevykonán):**

```dart
(posledni, iob, {required zPlanovani}) {
      final p = posledni != null ? ' (last $posledni)' : '';
      final i = iob != null ? ' Insulin on board $iob U.' : '';
      return zPlanovani
          ? 'No current CGM when scheduled$p.$i'
          : 'No current CGM$p.$i';
    }
```

<a id="symbol-02fe0aa92e3e9c0c"></a>
### `_Texty.@zpetne:2`

**ID:** `SYMBOL-02fe0aa92e3e9c0c` · **Druh:** callback · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:283`

```dart
(obvykly)
```

Přidá větu o zpětném zápisu a již uplynulém obvyklém čase v angličtině.

**Stálá role callbacku:** `pizza.text.en.mealLoggedLate`

**Vstupy:** String obvykly HH:mm.

**Výstup:** String jazykové sady en.

**Postup:** Vloží obvyklý čas do věty jídlo zapsané zpětně a upozorní, že už uplynul.

**Vedlejší účinky:** Pouze interpolace textu; bez IO nebo mutace dávky.

**Chyby a meze:** Sama neporovnává časy; hranici>30 min a obvykly<=ted vyhodnotil rodič. Neplánuje nový termín.

**Volající a návaznosti:** Poslední řádek pizzaNotifikace při splněném retrolog guardu. Sada _en.

**Čas a souběh:** Snapshotové řetězce z calleru; výběr časové varianty není nový dotaz nebo kontrola skutečného doručení.

**Přesný aktuální textový callback (zdroj, nevykonán):**

```dart
(obvykly) => 'Meal logged late — the usual time of the second '
        'dose ($obvykly) has already passed, take that into account.'
```

<a id="symbol-f9aac3ad35d38321"></a>
### `_Texty.@nizko:3`

**ID:** `SYMBOL-f9aac3ad35d38321` · **Druh:** callback · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:291`

```dart
(g, kdy)
```

Formátuje výraznou poznámku nízké glykémie v slovenštině.

**Stálá role callbacku:** `pizza.text.sk.lowWarning`

**Vstupy:** g a nullable kdy jako již formátované String.

**Výstup:** String jazykové sady sk.

**Postup:** Dvě textové varianty podle kdy==null:aktuální je nízko, nebo historická byla v čase. Obě obsahují větu o zvážení 15–30 min a malého jídla.

**Vedlejší účinky:** Pouze interpolace textu; bez IO nebo mutace dávky.

**Chyby a meze:** Null kdy volí přítomný čas, nenull i prázdný zvolí historickou variantu. Hranici 4.5 ani čerstvost zde znovu neověřuje.

**Volající a návaznosti:** První řádek pizzaNotifikace při přijatém CGM pod 4.5. Sada _sk.

**Čas a souběh:** Snapshotové řetězce z calleru; výběr časové varianty není nový dotaz nebo kontrola skutečného doručení.

**Přesný aktuální textový callback (zdroj, nevykonán):**

```dart
(g, kdy) => kdy == null
        ? '⚠️ Glykémia je nízko ($g). Dávku riadite vy — zvážte odložiť o '
            '15–30 min alebo najprv zjesť niečo malé.'
        : '⚠️ Glykémia bola o $kdy nízko ($g). Dávku riadite vy — zvážte '
            'odložiť o 15–30 min alebo najprv zjesť niečo malé.'
```

<a id="symbol-88f72f012575ffc3"></a>
### `_Texty.@obvykla:3`

**ID:** `SYMBOL-88f72f012575ffc3` · **Druh:** callback · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:296`

```dart
(x, zN)
```

Vypíše obvyklou druhou dávku a volitelný počet podkladových jídel v slovenštině.

**Stálá role callbacku:** `pizza.text.sk.usualDose`

**Vstupy:** x a nullable zN jako String.

**Výstup:** String jazykové sady sk.

**Postup:** Vloží x U; nenull zN doplní v závorce za jednotkami.

**Vedlejší účinky:** Pouze interpolace textu; bez IO nebo mutace dávky.

**Chyby a meze:** Nekontroluje x>0 a neshromažďuje měření. Dávku nebo pluralitu už připravil rodič.

**Volající a návaznosti:** Kladná dávková větev pizzaNotifikace před odečtem. Sada _sk.

**Čas a souběh:** Snapshotové řetězce z calleru; výběr časové varianty není nový dotaz nebo kontrola skutečného doručení.

**Přesný aktuální textový callback (zdroj, nevykonán):**

```dart
(x, zN) => 'Obvyklá druhá dávka: $x U${zN != null ? ' ($zN)' : ''}.'
```

<a id="symbol-89d09dcccddca16e"></a>
### `_Texty.@odecteno:3`

**ID:** `SYMBOL-89d09dcccddca16e` · **Druh:** callback · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:297`

```dart
(y, zbyva)
```

Vysvětlí už podané množství a zobrazený zbytek v slovenštině.

**Stálá role callbacku:** `pizza.text.sk.givenAfterMeal`

**Vstupy:** y a zbyva jako hotové String v U.

**Výstup:** String jazykové sady sk.

**Postup:** Vypíše již podáno po jídle a šipkou zbývající množství s označením odečtu.

**Vedlejší účinky:** Pouze interpolace textu; bez IO nebo mutace dávky.

**Chyby a meze:** Sama neodečítá ani nečte dávky z DB. Zbyva musí být dříve vypočtené max(0, x-y).

**Volající a návaznosti:** pizzaNotifikace pouze při kladném x i y. Sada _sk.

**Čas a souběh:** Snapshotové řetězce z calleru; výběr časové varianty není nový dotaz nebo kontrola skutečného doručení.

**Přesný aktuální textový callback (zdroj, nevykonán):**

```dart
(y, zbyva) =>
        'Po jedle už podané $y U → zostáva $zbyva U (odpočítané).'
```

<a id="symbol-bd08b9a7b0a677c9"></a>
### `_Texty.@nadMax:3`

**ID:** `SYMBOL-bd08b9a7b0a677c9` · **Druh:** callback · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:299`

```dart
(m)
```

Uvede upozornění nad dodaným osobním maximem v slovenštině.

**Stálá role callbacku:** `pizza.text.sk.aboveUsualMax`

**Vstupy:** m jako již formátovaný String U.

**Výstup:** String jazykové sady sk.

**Postup:** Text varuje před vyšším číslem než dosavadní druhá dávka tohoto jídla a vloží max m U.

**Vedlejší účinky:** Pouze interpolace textu; bez IO nebo mutace dávky.

**Chyby a meze:** Nepočítá nebo neporovnává maximum; serverový příznak rozhodl rodič. Neoznačovat m za nově normalizovanou hranici.

**Volající a návaznosti:** pizzaNotifikace při x>0, nadOsobnimMax a nenull osobniMax. Sada _sk.

**Čas a souběh:** Snapshotové řetězce z calleru; výběr časové varianty není nový dotaz nebo kontrola skutečného doručení.

**Přesný aktuální textový callback (zdroj, nevykonán):**

```dart
(m) =>
        '⚠️ Vyššia než vaša doterajšia druhá dávka pri tomto jedle '
        '(max. $m U).'
```

<a id="symbol-95b6dd4f13ab0822"></a>
### `_Texty.@nadTdd40:3`

**ID:** `SYMBOL-95b6dd4f13ab0822` · **Druh:** callback · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:302`

```dart
(d, s)
```

Uvede text upozornění nad 40 % průměrné denní dávky v slovenštině.

**Stálá role callbacku:** `pizza.text.sk.aboveTdd40`

**Vstupy:** d a s jako String pro dávku a průměrnou TDD.

**Výstup:** String jazykové sady sk.

**Postup:** Vloží d U a s U do věty více než 40 % průměrné denní dávky.

**Vedlejší účinky:** Pouze interpolace textu; bez IO nebo mutace dávky.

**Chyby a meze:** Žádnou 40% mez ani její zaokrouhlení nepočítá. I nekonzistentní flag se může projevit v textu, proto není callback validační brána.

**Volající a návaznosti:** pizzaNotifikace při x>0, nadTdd40 a nenull tddAvg. Sada _sk.

**Čas a souběh:** Snapshotové řetězce z calleru; výběr časové varianty není nový dotaz nebo kontrola skutečného doručení.

**Přesný aktuální textový callback (zdroj, nevykonán):**

```dart
(d, s) =>
        '⚠️ $d U je viac než 40 % vašej priemernej dennej dávky ($s U).'
```

<a id="symbol-6337f0737fbc5a1d"></a>
### `_Texty.@cgm:3`

**ID:** `SYMBOL-6337f0737fbc5a1d` · **Druh:** callback · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:304`

```dart
(g, kdy, iob, {required zPlanovani})
```

Vypíše dostupné CGM s časem a volitelným IOB v slovenštině.

**Stálá role callbacku:** `pizza.text.sk.cgmAvailable`

**Vstupy:** g, kdy, nullable iob a required zPlanovani bool.

**Výstup:** String jazykové sady sk.

**Postup:** Nenull iob přidá za CGM. zPlanovani vybere při naplánování, jinak teď; čas měření vypíše v obou větvích.

**Vedlejší účinky:** Pouze interpolace textu; bez IO nebo mutace dávky.

**Chyby a meze:** Nenačte živé CGM a nevaliduje jeho stáří nebo jednotku. Jazykový přítomný čas je jen zvolený textový režim.

**Volající a návaznosti:** pizzaNotifikace při sCgmRadkem a nenull přijatém g/čase. Sada _sk.

**Čas a souběh:** Snapshotové řetězce z calleru; výběr časové varianty není nový dotaz nebo kontrola skutečného doručení.

**Přesný aktuální textový callback (zdroj, nevykonán):**

```dart
(g, kdy, iob, {required zPlanovani}) {
      final i = iob != null ? ', aktívny inzulín $iob U' : '';
      return zPlanovani
          ? 'Pri naplánovaní: CGM $g ($kdy)$i.'
          : 'Teraz: CGM $g ($kdy)$i.';
    }
```

<a id="symbol-1e02cd1b223ab80f"></a>
### `_Texty.@cgmChybi:3`

**ID:** `SYMBOL-1e02cd1b223ab80f` · **Druh:** callback · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:310`

```dart
(posledni, iob, {required zPlanovani})
```

Vysvětlí chybějící CGM s případným časem posledního měření a IOB v slovenštině.

**Stálá role callbacku:** `pizza.text.sk.cgmUnavailable`

**Vstupy:** nullable posledni, nullable iob a required zPlanovani.

**Výstup:** String jazykové sady sk.

**Postup:** Nenull posledni doplní závorce; nenull iob další větu. zPlanovani zvolí při naplánování nebylo k dispozici, jinak teď nemám.

**Vedlejší účinky:** Pouze interpolace textu; bez IO nebo mutace dávky.

**Chyby a meze:** Čas posledni může patřit odmítnutému zastaralému nebo budoucímu vstupu. Text sám neprokazuje výpadek senzoru ani dostupnost dat v jiné službě.

**Volající a návaznosti:** pizzaNotifikace při zapnutém CGM řádku bez přijatého g/času. Sada _sk.

**Čas a souběh:** Snapshotové řetězce z calleru; výběr časové varianty není nový dotaz nebo kontrola skutečného doručení.

**Přesný aktuální textový callback (zdroj, nevykonán):**

```dart
(posledni, iob, {required zPlanovani}) {
      final p = posledni != null ? ' (posledné $posledni)' : '';
      final i = iob != null ? ' Aktívny inzulín $iob U.' : '';
      return zPlanovani
          ? 'Pri naplánovaní CGM nebolo k dispozícii$p.$i'
          : 'CGM teraz nemám$p.$i';
    }
```

<a id="symbol-5eb31556cc63a959"></a>
### `_Texty.@zpetne:3`

**ID:** `SYMBOL-5eb31556cc63a959` · **Druh:** callback · **Deklarace:** `mobile/lib/core/utils/pizza_notification_text.dart:317`

```dart
(obvykly)
```

Přidá větu o zpětném zápisu a již uplynulém obvyklém čase v slovenštině.

**Stálá role callbacku:** `pizza.text.sk.mealLoggedLate`

**Vstupy:** String obvykly HH:mm.

**Výstup:** String jazykové sady sk.

**Postup:** Vloží obvyklý čas do věty jídlo zapsané zpětně a upozorní, že už uplynul.

**Vedlejší účinky:** Pouze interpolace textu; bez IO nebo mutace dávky.

**Chyby a meze:** Sama neporovnává časy; hranici>30 min a obvykly<=ted vyhodnotil rodič. Neplánuje nový termín.

**Volající a návaznosti:** Poslední řádek pizzaNotifikace při splněném retrolog guardu. Sada _sk.

**Čas a souběh:** Snapshotové řetězce z calleru; výběr časové varianty není nový dotaz nebo kontrola skutečného doručení.

**Přesný aktuální textový callback (zdroj, nevykonán):**

```dart
(obvykly) => 'Jedlo zapísané spätne — obvyklý čas druhej dávky '
        '($obvykly) už uplynul, zohľadnite to.'
```
