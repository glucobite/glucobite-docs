# Společná obnova Přehledu

[Jak číst Přehled](../../uzivatel/prehled-obnova-a-karty.md) · [Technické souvislosti](../../technika/prehled-karty-a-obnova.md) · [Úplná mapa oblasti](prehled-reference.md)

Tato stránka vysvětluje vlastní jednotky současného zdroje včetně pomocných funkcí a callbacků. Prototypy zachovávají deklarované typy; neodvozené typy anonymních parametrů se nedoplňují odhadem. Čtení zdroje a analytické příklady nejsou novým spuštěním aplikace.

## Odpovědnost modulu

Řadič patří popředí UI a vydává společný signál. Jednotlivé karty vlastní načítání a své cache. Podrobný stavový tok a limity brzdy uvádí technická část.

## Jednotky

<a id="symbol-735b0f0c4bf8f060"></a>
### `ObnovaPrehledu`

**ID:** `SYMBOL-735b0f0c4bf8f060`. **Zdroj:** `mobile/lib/presentation/widgets/obnova_prehledu.dart:26`.

```dart
class ObnovaPrehledu with WidgetsBindingObserver
```

**Účel:** Sdružuje signál obnovy karet po skutečném návratu aplikace z pozadí.

**Vstupy:** Lifecycle, vložitelné hodiny a brzda Duration, výchozích 60 s.

**Výstup:** Sdílený ValueNotifier\<int> a evidence odběratelů.

**Postup:** První odběratel připojí observer, paused/hidden/detached označí pozadí a resumed zkusí časovou bránu.

**Účinky:** Mění interní čas, příznak, počet a notifier; sama nenačítá zdravotní data.

**Chyby a meze:** Neověřuje párovost callbacků ani úspěch asynchronních loaderů.

**Volající a návaznosti:** ObnovaPrehleduMixin a izolované testové instance.

**Životní cyklus a souběh:** Singleton žije napříč kartami; brzda je společná a měří okamžik signálu nebo zaznamenání načtení.

<a id="symbol-a3b633723216d71e"></a>
### `ObnovaPrehledu.new`

**ID:** `SYMBOL-a3b633723216d71e`. **Zdroj:** `mobile/lib/presentation/widgets/obnova_prehledu.dart:27`.

```dart
ObnovaPrehledu({DateTime Function()? hodiny, this.brzda = kBrzda})
      : _hodiny = hodiny ?? DateTime.now
```

**Účel:** Vytvoří řadič obnovy s volitelnými hodinami.

**Vstupy:** hodiny DateTime Function()?, brzda Duration s výchozím kBrzda.

**Výstup:** Nová ObnovaPrehledu s výchozími prázdnými příznaky.

**Postup:** Dosadí DateTime.now, pokud nebyly vloženy hodiny.

**Účinky:** Inicializuje notifier a lokální stav; nepřihlásí observer.

**Chyby a meze:** Nevaliduje zápornou nebo nulovou brzdu ani vyhazující hodiny.

**Volající a návaznosti:** Singleton instance a testy hlavní skupiny notifieru.

**Životní cyklus a souběh:** Samostatná instance nesdílí poslední čas s jinou instancí.

<a id="symbol-5c3629f92df8e00b"></a>
### `ObnovaPrehledu.prihlas`

**ID:** `SYMBOL-5c3629f92df8e00b`. **Zdroj:** `mobile/lib/presentation/widgets/obnova_prehledu.dart:49`.

```dart
void prihlas(VoidCallback naObnovu)
```

**Účel:** Přihlásí kartu k signálům obnovy.

**Vstupy:** VoidCallback naObnovu; tentýž objekt je potřeba při odhlášení.

**Výstup:** void; listener je registrován.

**Postup:** Přidá listener, zvýší počet a při prvním pozorování připojí sebe do WidgetsBinding.

**Účinky:** Mutuje notifier, počet a registr observerů.

**Chyby a meze:** Duplicitní registrace nezakazuje; nejde o množinu unikátních karet.

**Volající a návaznosti:** ObnovaPrehleduMixin.initState; izolované widgetové testy prostřednictvím mixinu. Přímé signal.addListener v notifier testech tuto metodu nevolá.

**Životní cyklus a souběh:** Bezprostředně nespustí obnovení; signál přijde až později.

<a id="symbol-862a56183d4d7a28"></a>
### `ObnovaPrehledu.odhlas`

**ID:** `SYMBOL-862a56183d4d7a28`. **Zdroj:** `mobile/lib/presentation/widgets/obnova_prehledu.dart:59`.

```dart
void odhlas(VoidCallback naObnovu)
```

**Účel:** Odhlásí callback a případně zastaví pozorování lifecycle.

**Vstupy:** VoidCallback naObnovu dříve přidaný přes prihlas.

**Výstup:** void; poslední odběratel odstraní observer.

**Postup:** Odebere listener, sníží kladný počet a při nule odebere observer.

**Účinky:** Změna listenerů, počtu a _pozoruji.

**Chyby a meze:** Nepárové odhlášení může počet snížit i bez odpovídajícího listeneru.

**Volající a návaznosti:** Mixin.dispose a vlastní lifecycle úklid testovaných karet.

**Životní cyklus a souběh:** Nezruší rozběhnuté asynchronní načítání ani nedisponuje samotný notifier.

<a id="symbol-b251a8b0dced7a71"></a>
### `ObnovaPrehledu.zaznamenejNacteni`

**ID:** `SYMBOL-b251a8b0dced7a71`. **Zdroj:** `mobile/lib/presentation/widgets/obnova_prehledu.dart:70`.

```dart
void zaznamenejNacteni()
```

**Účel:** Označí okamžik počátečního načtení pro společnou časovou brzdu.

**Vstupy:** Aktuální hodnota vložených hodin.

**Výstup:** void; _posledni obsahuje tento čas.

**Postup:** Jediným přiřazením uloží _hodiny().

**Účinky:** Přepíše společný poslední čas bez vyvolání signálu.

**Chyby a meze:** Nečeká na skutečný výsledek načítání a neoznačuje jeho úspěch.

**Volající a návaznosti:** Mixin.initState a přímé notifier testy.

**Životní cyklus a souběh:** Nově připojená karta tím může odložit obnovení všech ostatních.

<a id="symbol-dbf84ea858778d33"></a>
### `ObnovaPrehledu.didChangeAppLifecycleState`

**ID:** `SYMBOL-dbf84ea858778d33`. **Zdroj:** `mobile/lib/presentation/widgets/obnova_prehledu.dart:75`.

```dart
void didChangeAppLifecycleState(AppLifecycleState state)
```

**Účel:** Rozpozná skutečné pozadí před návratem do popředí.

**Vstupy:** AppLifecycleState od WidgetsBinding.

**Výstup:** void; resumed může vyvolat signál.

**Postup:** paused/hidden/detached nastaví příznak, inactive jej nemění; resumed bez příznaku skončí, jinak jej smaže a zavolá obnovPoNavratu.

**Účinky:** Mutuje příznak a případně notifier prostřednictvím časové brány.

**Chyby a meze:** Obyčejný inactive/resumed dialog neobnovuje karty touto cestou.

**Volající a návaznosti:** Framework observer z prihlas; statické testy lifecycle.

**Životní cyklus a souběh:** Příznak se smaže i při odmítnutí kvůli brzdě; nečeká na další resumed.

<a id="symbol-19d64ada0d4b2740"></a>
### `ObnovaPrehledu.obnovPoNavratu`

**ID:** `SYMBOL-19d64ada0d4b2740`. **Zdroj:** `mobile/lib/presentation/widgets/obnova_prehledu.dart:92`.

```dart
bool obnovPoNavratu()
```

**Účel:** Rozhodne, zda nyní vydat společný signál obnovy.

**Vstupy:** _hodiny(), _posledni a brzda; bez požadavku na lifecycle příznak.

**Výstup:** bool: false při příliš časném návratu, true při vydání signálu.

**Postup:** Je-li čas stejný nebo pozdější a odstup menší než brzda, odmítne; jinak uloží čas a zvýší signal.value.

**Účinky:** Vydá synchronní notifikaci listenerům a posune společnou brzdu.

**Chyby a meze:** Hodiny posunuté dozadu jsou povolené; úspěch loaderů nekontroluje.

**Volající a návaznosti:** didChangeAppLifecycleState a přímé notifier testy.

**Životní cyklus a souběh:** Přesná rovnost 60 s projde; poslední čas se zapíše před reakcemi listenerů.

<a id="symbol-bf5fcec8bd12c70f"></a>
### `ObnovaPrehledu.nastavProTest`

**ID:** `SYMBOL-bf5fcec8bd12c70f`. **Zdroj:** `mobile/lib/presentation/widgets/obnova_prehledu.dart:108`.

```dart
void nastavProTest({DateTime Function()? hodiny})
```

**Účel:** Přenastaví testové hodiny a časové příznaky singletonu.

**Vstupy:** Volitelné hodiny DateTime Function()?.

**Výstup:** void; bez argumentu opět DateTime.now.

**Postup:** Dosadí hodiny, _posledni=null a _bylNaPozadi=false.

**Účinky:** Změní testovací stav instance.

**Chyby a meze:** Neresetuje signal, odběratele ani observer; nenahrazuje řádný dispose widgetů.

**Volající a návaznosti:** setUp a tearDown nového staticky čteného testového souboru.

**Životní cyklus a souběh:** Viditelné pro testy; nemá být uživatelským resetem aplikace.

<a id="symbol-42ba8ef6fea56c75"></a>
### `ObnovaPrehledu.pocetOdberatelu`

**ID:** `SYMBOL-42ba8ef6fea56c75`. **Zdroj:** `mobile/lib/presentation/widgets/obnova_prehledu.dart:116`.

```dart
int get pocetOdberatelu
```

**Účel:** Zpřístupní počet přihlášení pro ověření úklidu.

**Vstupy:** Interní _odberatelu.

**Výstup:** int počet evidovaných přihlášení.

**Postup:** Vrátí čítač beze změny.

**Účinky:** Žádný zápis.

**Chyby a meze:** Není důkaz počtu unikátních callbacků nebo právě probíhajících fetchů.

**Volající a návaznosti:** Test odhlášení CartridgeStatusCard po odstranění widgetu.

**Životní cyklus a souběh:** Snímek čítače v okamžiku čtení.

<a id="symbol-8202d4def3a37718"></a>
### `ObnovaPrehleduMixin`

**ID:** `SYMBOL-8202d4def3a37718`. **Zdroj:** `mobile/lib/presentation/widgets/obnova_prehledu.dart:124`.

```dart
mixin ObnovaPrehleduMixin<T extends StatefulWidget> on State<T>
```

**Účel:** Připojuje životní cyklus konkrétní stavové karty ke společné obnově.

**Vstupy:** State\<T extends StatefulWidget> s implementací void hooku.

**Výstup:** Mixin s initState, dispose a callbackem.

**Postup:** Při inicializaci zaznamená čas a přihlásí callback; při dispose jej odhlásí.

**Účinky:** Vlastní pouze registraci listeneru, nikoli data karty.

**Chyby a meze:** Nezajišťuje debounce jednotlivých loaderů, čekání na síť ani jejich zrušení.

**Volající a návaznosti:** Sedm stavů Dashboardu, SensorStatusCard a externí pizza/připomínka/unknown IOB widgety.

**Životní cyklus a souběh:** Každá připojená instance posouvá společnou brzdu singletonu.

<a id="symbol-55adddf0437275fe"></a>
### `ObnovaPrehleduMixin.naObnovuPrehledu`

**ID:** `SYMBOL-55adddf0437275fe`. **Zdroj:** `mobile/lib/presentation/widgets/obnova_prehledu.dart:126`.

```dart
void naObnovuPrehledu()
```

**Účel:** Stanoví povinnou reakci karty na signál obnovy.

**Vstupy:** Implicitní stav konkrétní implementace.

**Výstup:** Abstraktní void, nikoli Future\<void>.

**Postup:** Tělo musí dodat používající stavová třída.

**Účinky:** Určuje kontrakt, sama nemá vykonatelné tělo.

**Chyby a meze:** Volající nemůže čekat na dokončení asynchronní práce přes tento návratový typ.

**Volající a návaznosti:** _poSignaluObnovy volá konkrétní implementaci.

**Životní cyklus a souběh:** Loader lze odstartovat přes unawaited, jeho dokončení ale koordinuje až samotná karta.

<a id="symbol-00ea8ef898c5f9be"></a>
### `ObnovaPrehleduMixin.initState`

**ID:** `SYMBOL-00ea8ef898c5f9be`. **Zdroj:** `mobile/lib/presentation/widgets/obnova_prehledu.dart:129`.

```dart
void initState()
```

**Účel:** Přihlásí vznikající stav k obnově.

**Vstupy:** State inicializovaný frameworkem a sdílený singleton.

**Výstup:** void; nová registrace.

**Postup:** Zavolá super.initState a kaskádou zaznamenejNacteni a prihlas(_poSignaluObnovy).

**Účinky:** Posune společný čas a přidá callback/observer.

**Chyby a meze:** Zaznamenání času není potvrzení úspěšného počátečního načtení.

**Volající a návaznosti:** Framework při vzniku každé karty používající mixin.

**Životní cyklus a souběh:** Registruje se před navazující prací initState konkrétní karty po super.

<a id="symbol-15bf6a319696d58e"></a>
### `ObnovaPrehleduMixin.dispose`

**ID:** `SYMBOL-15bf6a319696d58e`. **Zdroj:** `mobile/lib/presentation/widgets/obnova_prehledu.dart:137`.

```dart
void dispose()
```

**Účel:** Ukončí odběr signálů zanikající karty.

**Vstupy:** Stávající _poSignaluObnovy a singleton.

**Výstup:** void; listener už nemá kartu volat.

**Postup:** Odhlásí callback a pak zavolá super.dispose.

**Účinky:** Případně odstraní poslední lifecycle observer.

**Chyby a meze:** Neběží zde cancel síťových požadavků; loadery musí samy hlídat mounted.

**Volající a návaznosti:** Framework po vyřazení příslušného State.

**Životní cyklus a souběh:** Odhlášení předchází dokončení základního dispose.

<a id="symbol-5315ee966681c0fa"></a>
### `ObnovaPrehleduMixin._poSignaluObnovy`

**ID:** `SYMBOL-5315ee966681c0fa`. **Zdroj:** `mobile/lib/presentation/widgets/obnova_prehledu.dart:142`.

```dart
void _poSignaluObnovy()
```

**Účel:** Bezpečně předá vydaný signál stále připojené kartě.

**Vstupy:** mounted a implementovaný void hook.

**Výstup:** void; při mounted=false nic neudělá.

**Postup:** Jediný guard mounted a zavolání naObnovuPrehledu.

**Účinky:** Spustí reakci karty, typicky asynchronní načítání.

**Chyby a meze:** Neobklopuje hook vlastním try/catch ani nesbírá výsledky fetchů.

**Volající a návaznosti:** ValueNotifier signal z prihlas.

**Životní cyklus a souběh:** Jde o synchronní listener; asynchronní práce pokračuje mimo něj.

## Datová pole a konstanty

Pole nejsou nové spustitelné symboly. Typy, nullability a deklarované inicializátory pocházejí z jediného uloženého syntaktického inventáře. Konstruktorové defaulty a praktický význam doplňují jednotlivé kontrakty.

### `ObnovaPrehledu.instance`

**Typ:** `ObnovaPrehledu`. **Deklarovaný inicializátor:** `ObnovaPrehledu()`.

Sdílený řadič obnovy UI karet s výchozími systémovými hodinami.

Statický final singleton, žije mimo jednotlivý State; nemá reset celé instance při odhlášení karty.

### `ObnovaPrehledu.kBrzda`

**Typ:** `Duration`. **Deklarovaný inicializátor:** `Duration(seconds: 60)`.

Výchozí minimální odstup 60 sekund mezi zaznamenáním načtení nebo vydaným signálem a dalším signálem.

Const Duration; rovnost 60s je povolena, netýká se všech foreground činností Dashboardu.

### `ObnovaPrehledu.brzda`

**Typ:** `Duration`. Inicializace je popsána v kontraktu.

Konkrétní brzda této instance v jednotkách Duration.

Final, výchozí kBrzda z konstruktoru; rozsah ani zápornost nevaliduje.

### `ObnovaPrehledu._hodiny`

**Typ:** `DateTime Function()`. Inicializace je popsána v kontraktu.

Funkce poskytující aktuální DateTime pro časovou bránu.

Nenullová mutable factory; konstruktor nebo nastavProTest dosadí DateTime.now, testy mohou přepsat.

### `ObnovaPrehledu.signal`

**Typ:** `ValueNotifier<int>`. **Deklarovaný inicializátor:** `ValueNotifier<int>(0)`.

Rostoucí celé pořadí vydaných signálů, nikoli počet dokončených fetchů.

Final ValueNotifier\<int> začíná 0; každý povolený návrat zvyšuje value, sám se při posledním odhlášení nedisponuje.

### `ObnovaPrehledu._posledni`

**Typ:** `DateTime?`. Inicializace je popsána v kontraktu.

Nullable poslední zaznamenaný čas pro společnou brzdu.

Null znamená žádný základ; mění zaznamenejNacteni a povolený obnovPoNavratu před načtením výsledků.

### `ObnovaPrehledu._bylNaPozadi`

**Typ:** `bool`. **Deklarovaný inicializátor:** `false`.

Příznak, že od posledního resumed nastal paused, hidden nebo detached.

Defaultfalse; inactive nemění, resumed jej před pokusem o signál resetuje.

### `ObnovaPrehledu._odberatelu`

**Typ:** `int`. **Deklarovaný inicializátor:** `0`.

Počet volání přihlášení po odečtení odhlášení, ne množina callbacků.

Default 0, inkrement/dekrement s dolní kontrolou; bez validace párovosti a duplicit.

### `ObnovaPrehledu._pozoruji`

**Typ:** `bool`. **Deklarovaný inicializátor:** `false`.

Evidence, zda je tento řadič registrován ve WidgetsBinding.

Defaultfalse; nastaví první prihlas a vynuluje poslední odhlas.
