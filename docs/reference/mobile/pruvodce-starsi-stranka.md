# Starší WizardPage: všech 84 identit

[Reference](../README.md) · [Uživatelský průchod](../../uzivatel/prvni-spusteni-v1.md) · [Modul a ukládání](../../technika/pruvodce-v1-a-sdilena-data.md) · [Pole, role a příklady](pruvodce-v1-pole-a-callbacky.md)

Podmíněně dosažitelná V1 při WIZARD_V2=false. Výchozí V2 používá jiné stránkové pořadí; sdílený Cubit má [samostatnou referenci](pruvodce-sdileny-cubit.md).

Každá karta má zachované raw ID a přesný rozsah existující AST. Literální callback má jako čistý prototyp přesný seznam parametrů; jeho skutečný návrat popisuje výstup. Třídní deklarace není další samostatně vykonaná operace. Stav ověření všech níže uvedených karet: **NOT_EXECUTED**, zdrojově přezkoumáno 26. října 2026.

<a id="symbol-606a4156d2364e55"></a>

## WizardPage

`SYMBOL-606a4156d2364e55` · `class` · řádky 21–38

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
class WizardPage extends StatelessWidget
```

**Účel:** Veřejný vstup do záložní šestikrokové stránky V1.

**Vstupy:** Volitelný zděděný Key; služby se získávají až v provider factory z getIt, locale z vnějšího context.

**Výstup:** Třídní deklarace WizardPage; sama nevrací runtime výsledek. Instanční konstruktor a jednotlivé metody mají své samostatné karty.

**Postup:** build sestaví BlocProvider s WizardCubit, detectLanguage a neawaitovaným loadExisting; podstrom tvoří _WizardView.

**Vedlejší účinky:** Samotná deklarace/const konstrukce nic neukládá. I/O může začít při lazy vyhodnocení provider factory, ne pouhým vytvořením Widget objektu.

**Chyby a omezení:** Dosažitelnost je /wizard při WIZARD_V2=false. Z toho nelze tvrdit, že je V1 nainstalovaná nebo výchozí; chybějící DI či lokalizace mohou zabránit sestavení.

**Volající a vazby:** AppRouter /wizard false větev; běžný default true otevírá jinou WizardV2Page.

**Čas a souběh:** Widget je immutable popis UI. Cubit vlastní provider, nikoli globálně sama WizardPage.

**Příklady a kontrola:** [CASE-WIZARD-V1-01](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-01), [CASE-WIZARD-V1-44](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-44). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-5120f138bf40d7de"></a>

## WizardPage.new

`SYMBOL-5120f138bf40d7de` · `constructor` · řádky 22–22

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
const WizardPage({super.key});
```

**Účel:** Nakonfiguruje instanci WizardPage pro její popsanou roli: Veřejný vstup do záložní šestikrokové stránky V1.

**Vstupy:** key: Key? — Zděděný identifikační klíč widgetu, předaný přes super.key.

**Výstup:** Instance WizardPage. Konstruktor je const podle zdroje a negarantuje novou alokaci při každém použití.

**Postup:** Převezme key do konfigurace widgetu; bez invokace případně předaného onTap.

**Vedlejší účinky:** Vlastní tělo nevolá aplikační storage/API. Vytváří konfiguraci nebo předává počáteční stav; následné efekty jsou v metodách této instance.

**Chyby a omezení:** Required/type kontrakt není validace věcného obsahu. Dosažitelnost je /wizard při WIZARD_V2=false. Z toho nelze tvrdit, že je V1 nainstalovaná nebo výchozí; chybějící DI či lokalizace mohou zabránit sestavení.

**Volající a vazby:** AppRouter /wizard false větev; běžný default true otevírá jinou WizardV2Page.

**Čas a souběh:** Synchronní konstrukce před build/lifecycle. Nevytváří automaticky State a nečeká na žádný callback.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `key`: `Key?` | nepovinný; default null; nullable=true | Zděděný identifikační klíč widgetu, předaný přes super.key. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"null"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-01](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-01), [CASE-WIZARD-V1-44](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-44). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-2c738e12a034ca57"></a>

## WizardPage.build

`SYMBOL-2c738e12a034ca57` · `method` · řádky 24–37

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
Widget build(BuildContext context);
```

**Účel:** Vytvoří poskytovatele sdíleného Cubitu a kořen starého UI.

**Vstupy:** BuildContext context pro locale a podstrom; čtyři služby jsou v getIt. Context z create callbacku je ignorován, factory uzavírá vnější context tohoto build.

**Výstup:** Widget `BlocProvider<WizardCubit>` s child const _WizardView.

**Postup:** Vrátí BlocProvider s create closure, která zkonstruuje Cubit, zavolá detectLanguage a zahájí loadExisting. Samotný provider má knihovní lazy defaulttrue a vlastní jeho close.

**Vedlejší účinky:** Registruje factory; při její lazy aktivaci se spustí načítání a případné profilové/místní efekty Cubitu. Není to zde awaitovaný restore všech nastavení.

**Chyby a omezení:** Chybějící DI registrace/lokalizace mohou selhat. Cascade Future loadExisting není awaitován ani zde ošetřen; nečeká na něj první vykreslení. V2 volí jinou stránku.

**Volající a vazby:** Flutter sestavení WizardPage vybrané false větví AppRouter /wizard.

**Čas a souběh:** Build je synchronní; životní cyklus Cubitu je navázán na provider a jeho async load může pokračovat při práci UI.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `context`: `BuildContext` | povinný; nullable=false | Kontext sestavení; konkrétní Theme/l10n/Bloc požadavky jsou popsány ve vstupní a algoritmické ose. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický kontext odpovídajícího widgetu"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-1bd630265ae3223d"></a>

## WizardPage.build.@create:1

`SYMBOL-1bd630265ae3223d` · `callback` · řádky 27–34

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
(_)
```

**Účel:** Vyrobí jednu providerem vlastněnou instanci sdíleného Cubitu pro V1.

**Vstupy:** Formální BuildContext _ je ignorován; uzavírá vnější build context pro locale a používá getIt čtyř služeb.

**Výstup:** WizardCubit, nikoli Future: cascade vrací receiver, i když loadExisting samo vrací Future.

**Postup:** Konstruktor se čtyřmi službami, detectLanguage(Localizations.localeOf(vnějšícontext)), neawaitované loadExisting a vrácení téhož Cubitu.

**Vedlejší účinky:** Vytvoření stavu a zahájení načítání, případného GET profilu a místních zápisů přes loadExisting.

**Chyby a omezení:** Nenese await/catch načítání; chyba DI nebo locale může být synchronní a chyba load Future není touto factory převedena na UI stav. Nepoužívá V2 restore wrapper.

**Volající a vazby:** BlocProvider.create vrácený WizardPage.build, standardně lazy při první potřebě hodnoty.

**Čas a souběh:** Synchronně vrací Cubit dříve, než nutně doběhne načítání; provider jej později close-uje.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `_`: `BuildContext` | povinný; nullable=false | Formální context je ignorován; locale používá vnější context build. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický kontext"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-06](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-06). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-acb8d455cc300c94"></a>

## _WizardView

`SYMBOL-acb8d455cc300c94` · `class` · řádky 40–45

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
class _WizardView extends StatefulWidget
```

**Účel:** Stateful obal pro životní cyklus staré stránky a jejího PageControlleru.

**Vstupy:** Bez vlastních constructor argumentů; očekává nadřazený provider WizardCubit.

**Výstup:** Třídní deklarace _WizardView; sama nevrací runtime výsledek. Instanční konstruktor a jednotlivé metody mají své samostatné karty.

**Postup:** createState vytváří _WizardViewState, ve kterém jsou animace, listener, šest stránek a spodní lišta.

**Vedlejší účinky:** Deklarace ani const obal samy neukládají nastavení nebo nevyžadují síť.

**Chyby a omezení:** Není to resumabilní WizardController V2. Neperzistuje historii nebo aktuální krok.

**Volající a vazby:** WizardPage.build jako child poskytovatele.

**Čas a souběh:** Nový State při vložení do stromu; jeho controller se uklidí při dispose State.

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-4e921cd2f8b789d2"></a>

## _WizardView.new

`SYMBOL-4e921cd2f8b789d2` · `constructor` · řádky 41–41

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
const _WizardView();
```

**Účel:** Nakonfiguruje instanci _WizardView pro její popsanou roli: Stateful obal pro životní cyklus staré stránky a jejího PageControlleru.

**Vstupy:** Bez explicitních parametrů; žádná vlastní konfigurace.

**Výstup:** Instance _WizardView. Konstruktor je const podle zdroje a negarantuje novou alokaci při každém použití.

**Postup:** Převezme žádné vlastní argumenty do konfigurace widgetu; bez invokace případně předaného onTap.

**Vedlejší účinky:** Vlastní tělo nevolá aplikační storage/API. Vytváří konfiguraci nebo předává počáteční stav; následné efekty jsou v metodách této instance.

**Chyby a omezení:** Required/type kontrakt není validace věcného obsahu. Není to resumabilní WizardController V2. Neperzistuje historii nebo aktuální krok.

**Volající a vazby:** WizardPage.build jako child poskytovatele.

**Čas a souběh:** Synchronní konstrukce před build/lifecycle. Nevytváří automaticky State a nečeká na žádný callback.

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-8f59a3831a809fde"></a>

## _WizardView.createState

`SYMBOL-8f59a3831a809fde` · `method` · řádky 43–44

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
State<_WizardView> createState();
```

**Účel:** Připraví State pro řízení stránek V1.

**Vstupy:** Bez explicitních parametrů; instance _WizardView je vazbou frameworku.

**Výstup:** Nový _WizardViewState jako `State<_WizardView>`.

**Postup:** Jednoduchý výraz vytvoření State; PageController se vytvoří až jeho initState.

**Vedlejší účinky:** Alokace lokálního State objektu, bez datového zápisu nebo síťové činnosti.

**Chyby a omezení:** Není to veřejné obnovení uloženého progresu. Životní cyklus připojení a dispose zajišťuje Flutter, ne přímý caller dokumentačního příkladu.

**Volající a vazby:** Flutter StatefulWidget lifecycle po vložení _WizardView z WizardPage.

**Čas a souběh:** Synchronní vytvoření před initState a prvním build; metoda sama žádnou animaci nezahájí.

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-5df7a33374a3085c"></a>

## _WizardViewState

`SYMBOL-5df7a33374a3085c` · `class` · řádky 47–113

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
class _WizardViewState extends State<_WizardView>
```

**Účel:** Koordinuje šest stránek V1 a animaci podle currentStep.

**Vstupy:** Late final PageController; WizardState z BlocConsumer, lokalizace a BuildContext.

**Výstup:** Třídní deklarace _WizardViewState; sama nevrací runtime výsledek. Instanční konstruktor a jednotlivé metody mají své samostatné karty.

**Postup:** initState založí controller, listenWhen sleduje jen změnu indexu, listener spustí animaci, builder sestaví PageView a _BottomBar; dispose controller uvolní.

**Vedlejší účinky:** Mění lokální pozici stránky a životní cyklus controlleru. Datové zápisy patří Cubitu a callbackům, ne samotnému typu.

**Chyby a omezení:** Bez swipe, perzistovaného progresu či V2 krokových bran. Animace vyžaduje připojený controller a není tímto typem awaitovaná.

**Volající a vazby:** Stateful _WizardView.createState; Flutter lifecycle a BlocConsumer callbacky.

**Čas a souběh:** Controller vzniká jednou pro State; zaniká při dispose. Přestavby samy nevytvářejí nový controller.

**Příklady a kontrola:** [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-24](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-24), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-815e035cb841343e"></a>

## _WizardViewState.initState

`SYMBOL-815e035cb841343e` · `method` · řádky 50–54

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
void initState();
```

**Účel:** Založí jediný PageController této State instance.

**Vstupy:** Bez parametrů; zděděný Flutter lifecycle a late final _pageController.

**Výstup:** void po super.initState a přiřazení PageController().

**Postup:** Nejprve super.initState, potom nový controller bez explicitního načtení currentStep nebo uloženého V2 progresu.

**Vedlejší účinky:** Lokální controller pro PageView, žádná persistence, požadavek ani aktualizace WizardState.

**Chyby a omezení:** Předpokládá standardní jednorázový initState; není to reset Cubitu nebo reload dat při každé změně stránky.

**Volající a vazby:** Flutter lifecycle _WizardViewState.

**Čas a souběh:** Synchronně před prvním build; controller je později zrušen v dispose téže instance.

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-c190c2bccc1fa29b"></a>

## _WizardViewState.dispose

`SYMBOL-c190c2bccc1fa29b` · `method` · řádky 56–60

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
void dispose();
```

**Účel:** Uvolní controller starého PageView.

**Vstupy:** Bez parametrů; controller vytvořený v initState.

**Výstup:** void po dispose controlleru a super.dispose.

**Postup:** Volá _pageController.dispose(), potom super.dispose().

**Vedlejší účinky:** Ruší lokální zdroj pro řízení stránky. Cubit vlastní jiný BlocProvider a není zavírán touto metodou; LLU služba se zde neodpojuje.

**Chyby a omezení:** Neprovádí rollback průběžně uložených voleb ani obecné cancellation rozpracovaných Future. Odpovídá běžnému lifecycle s vytvořeným controllerem.

**Volající a vazby:** Flutter při ukončení této State instance.

**Čas a souběh:** Synchronní úklid; není await na dokončení synchronizace nebo cloudových operací.

**Příklady a kontrola:** [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-87469b6b8ed23ac9"></a>

## _WizardViewState._animateToPage

`SYMBOL-87469b6b8ed23ac9` · `method` · řádky 62–68

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
void _animateToPage(int page);
```

**Účel:** Předá požadovaný index lokálnímu PageControlleru s animací.

**Vstupy:** Povinný int page, obvykle state.currentStep z listeneru. _pageController musí mít odpovídající připojenou pozici.

**Výstup:** void. `Future<void>` vrácený knihovní animateToPage tato metoda nevrací ani neawaituje.

**Postup:** Volá animateToPage(page,duration:300ms,curve:Curves.easeInOut). Nepřepisuje při tom index Cubitu.

**Vedlejší účinky:** Změna polohy PageView přes controller; bez uloženého progresu nebo formulářových zápisů.

**Chyby a omezení:** Vlastní bounds/hasClients kontrola ani catch nejsou. Lokální Flutter API vyžaduje připojený controller; před layoutem může jen uložit startovní pozici. Předaná 300ms není měřený čas dokončení.

**Volající a vazby:** _WizardViewState.build listener při změně currentStep.

**Čas a souběh:** Zahájí/předá pohyb synchronně a nečeká na konec Future, takže další změna kroku se zde neblokuje.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `page`: `int` | povinný; nullable=false | Požadovaný index v1 stránky; metoda sama bounds nekontroluje. Jednotka: index od 0. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `2` |

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-839d62456da6bd18"></a>

## _WizardViewState.build

`SYMBOL-839d62456da6bd18` · `method` · řádky 70–112

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
Widget build(BuildContext context);
```

**Účel:** Sestaví rámec šesti V1 stránek a oddělenou spodní navigaci.

**Vstupy:** BuildContext context, AppLocalizations a WizardCubit/State z provideru; existující _pageController.

**Výstup:** Widget `BlocConsumer<WizardCubit,WizardState>`.

**Postup:** listenWhen porovná currentStep; listener zavolá animaci; builder vrací Scaffold/SafeArea s indikátorem, neswipovatelným PageView se šesti pevnými dětmi a _BottomBar.

**Vedlejší účinky:** Registruje listener a builder; datové efekty mají vlastní callbacky. Žádná perzistence kroku nebo podmíněné vynechání LLU podle sensorType.

**Chyby a omezení:** Nenese V2 WizardController ani brány profilu/oprávnění. Chybějící provider/lokalizace brání správnému sestavení; async efekty dětí zde nejsou obecně ošetřeny.

**Volající a vazby:** Flutter pro State _WizardView; změny sdíleného stavu následně aktivují BlocConsumer.

**Čas a souběh:** Synchronní tvorba rámce; listener reaguje jen na změnu indexu, builder nemá vlastní buildWhen a reaguje i na ostatní emitnuté stavy.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `context`: `BuildContext` | povinný; nullable=false | Kontext sestavení; konkrétní Theme/l10n/Bloc požadavky jsou popsány ve vstupní a algoritmické ose. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický kontext odpovídajícího widgetu"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-24](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-24). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-7d7c623df30b3171"></a>

## _WizardViewState.build.@listenWhen:1

`SYMBOL-7d7c623df30b3171` · `callback` · řádky 75–75

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
(prev, curr)
```

**Účel:** Vybere jen změny indexu pro animující listener.

**Vstupy:** WizardState prev a curr; žádné další uzavřené hodnoty nebo služba.

**Výstup:** bool: prev.currentStep != curr.currentStep.

**Postup:** Jediné porovnání indexů. Změny jazyka, cílů nebo loginu samy nedávají true.

**Vedlejší účinky:** Bez mutace, I/O nebo animace; pouze podmínka následujícího listeneru.

**Chyby a omezení:** Není buildWhen a nebrání přestavbě formuláře při jiných změnách. Neověřuje platnost indexu nebo splnění kroku.

**Volající a vazby:** BlocConsumer.listenWhen v _WizardViewState.build.

**Čas a souběh:** Synchronně při posuzování změny emitnutého stavu, bez await.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `prev`: `WizardState` | povinný; nullable=false | Porovnává se pouze currentStep. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický předchozí/nový stav"` |
| `curr`: `WizardState` | povinný; nullable=false | Porovnává se pouze currentStep. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický předchozí/nový stav"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-49a631135f091904"></a>

## _WizardViewState.build.@listener:1

`SYMBOL-49a631135f091904` · `callback` · řádky 76–76

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
(context, state)
```

**Účel:** Předá nový index animaci stránky.

**Vstupy:** BuildContext context se nepoužívá; WizardState state dodá currentStep. Uzavírá this pro _animateToPage/controller.

**Výstup:** void, protože volaná _animateToPage vrací void; nevrací potvrzení konce animace.

**Postup:** Zavolá _animateToPage(state.currentStep), bez další větve nebo změny Cubitu.

**Vedlejší účinky:** Nepřímo řízení PageView polohy. Bez ukládání dat nebo síťového požadavku.

**Chyby a omezení:** Nemá vlastní mounted/hasClients guard nebo catch; spoléhá na platný lifecycle State/controlleru. Neprovádí validaci kroku.

**Volající a vazby:** BlocConsumer.listener po splněném listenWhen změny indexu.

**Čas a souběh:** Synchronní předání; podkladový animate Future není tímto listenerem awaitován.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `context`: `BuildContext` | povinný; nullable=false | Context dodaný frameworkovým callbackem. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický widgetový kontext"` |
| `state`: `WizardState` | povinný; nullable=false | Immutable snapshot dodaný Bloc callbackem; konkrétní čtená pole viz význam. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický WizardState"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-bd3fcc8584f3a45d"></a>

## _WizardViewState.build.@builder:1

`SYMBOL-bd3fcc8584f3a45d` · `callback` · řádky 77–110

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
(context, state)
```

**Účel:** Sestaví konkrétní V1 rámec pro přijatý stav.

**Vstupy:** BuildContext context a WizardState state; zachycené l10n a State._pageController.

**Výstup:** Scaffold se SafeArea/Column, indikátorem, Expanded PageView a _BottomBar.

**Postup:** Předá state.currentStep a totalSteps = 6 indikátoru; PageView má controller a NeverScrollableScrollPhysics, šest pevných kroků od Welcome po Done; BottomBar zůstává mimo stránky.

**Vedlejší účinky:** UI popis bez přímého storage/API volání. Tlačítkové a připojovací efekty jsou ve vlastních callbackách.

**Chyby a omezení:** Neobsahuje V2 filtr kroků, obnovu progresu ani validační gate. Samotné vykreslení závěru nepotvrzuje uložené nastavení.

**Volající a vazby:** BlocConsumer.builder v _WizardViewState.build.

**Čas a souběh:** Synchronně při přestavbě; listener se zvlášť filtruje podle indexu, tento builder vlastní buildWhen nemá.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `context`: `BuildContext` | povinný; nullable=false | Context dodaný frameworkovým callbackem. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický widgetový kontext"` |
| `state`: `WizardState` | povinný; nullable=false | Immutable snapshot dodaný Bloc callbackem; konkrétní čtená pole viz význam. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický WizardState"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-24](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-24). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-7e30c545d6cf42f6"></a>

## _StepIndicator

`SYMBOL-7e30c545d6cf42f6` · `class` · řádky 117–150

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
class _StepIndicator extends StatelessWidget
```

**Účel:** Vykreslí šestikrokový pruh jako postupně aktivní segmenty.

**Vstupy:** Povinné currentStep:int a totalSteps:int; aktuální caller dodává index a WizardState.totalSteps=6.

**Výstup:** Třídní deklarace _StepIndicator; sama nevrací runtime výsledek. Instanční konstruktor a jednotlivé metody mají své samostatné karty.

**Postup:** build generuje totalSteps Expanded segmentů; index i<=currentStep má primary barvu, ostatní surfaceContainerHighest.

**Vedlejší účinky:** Jen UI popis, bez změny kroku nebo ukládání. Segmenty nejsou tlačítka pro skok.

**Chyby a omezení:** Konstruktor index ani počet nevaliduje. Aktivní segment vyjadřuje pozici, nikoli ověření všech předchozích údajů.

**Volající a vazby:** _WizardViewState builder nad stavem V1.

**Čas a souběh:** Synchronní přepočet při sestavení z dodaných čísel; bez animace nebo časového zdroje v tomto widgetu.

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-aa80fe219535aaa2"></a>

## _StepIndicator.new

`SYMBOL-aa80fe219535aaa2` · `constructor` · řádky 118–121

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
const _StepIndicator({ required this.currentStep, required this.totalSteps, });
```

**Účel:** Nakonfiguruje instanci _StepIndicator pro její popsanou roli: Vykreslí šestikrokový pruh jako postupně aktivní segmenty.

**Vstupy:** currentStep: int — Poslední vizuálně aktivní index v podmínce i<=currentStep; platný v1 rozsah 0–5 dodává caller.; totalSteps: int — Počet generovaných segmentů; dnešní caller předává WizardState.totalSteps=6.

**Výstup:** Instance _StepIndicator. Konstruktor je const podle zdroje a negarantuje novou alokaci při každém použití.

**Postup:** Převezme currentStep, totalSteps do konfigurace widgetu; bez invokace případně předaného onTap.

**Vedlejší účinky:** Vlastní tělo nevolá aplikační storage/API. Vytváří konfiguraci nebo předává počáteční stav; následné efekty jsou v metodách této instance.

**Chyby a omezení:** Required/type kontrakt není validace věcného obsahu. Konstruktor index ani počet nevaliduje. Aktivní segment vyjadřuje pozici, nikoli ověření všech předchozích údajů.

**Volající a vazby:** _WizardViewState builder nad stavem V1.

**Čas a souběh:** Synchronní konstrukce před build/lifecycle. Nevytváří automaticky State a nečeká na žádný callback.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `currentStep`: `int` | povinný; nullable=false | Poslední vizuálně aktivní index v podmínce i<=currentStep; platný v1 rozsah 0–5 dodává caller. Jednotka: index od 0. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `1` |
| `totalSteps`: `int` | povinný; nullable=false | Počet generovaných segmentů; dnešní caller předává WizardState.totalSteps=6. Jednotka: počet. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `6` |

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-6473976bedbfa3ee"></a>

## _StepIndicator.build

`SYMBOL-6473976bedbfa3ee` · `method` · řádky 126–149

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
Widget build(BuildContext context);
```

**Účel:** Vytvoří barevné segmenty postupového pruhu.

**Vstupy:** BuildContext pro Theme; constructor currentStep a totalSteps.

**Výstup:** Widget Padding s Row a seznamem Expanded segmentů.

**Postup:** List.generate(totalSteps) vytvoří pro každé i segment active při i<=currentStep; primary nebo surfaceContainerHighest, výška 4, okraje 2 a radius 2.

**Vedlejší účinky:** Pouze UI rozložení; index ani data neposouvá.

**Chyby a omezení:** Bez vlastní validace totalSteps/indexu; List.generate nemá pro záporný počet smysluplný seznam. Segmenty nejsou klikací ani důkazem splnění validace kroku.

**Volající a vazby:** _WizardViewState builder vytváří _StepIndicator; Flutter volá build.

**Čas a souběh:** Synchronně pro aktuální vstupy, žádný timer, async úloha nebo síť.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `context`: `BuildContext` | povinný; nullable=false | Kontext sestavení; konkrétní Theme/l10n/Bloc požadavky jsou popsány ve vstupní a algoritmické ose. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický kontext odpovídajícího widgetu"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-8c679f38628af552"></a>

## _StepIndicator.build.@generate:1

`SYMBOL-8c679f38628af552` · `callback` · řádky 132–146

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
(i)
```

**Účel:** Vytvoří právě jeden segment indikátoru podle jeho pořadí.

**Vstupy:** int i z List.generate; zachycené currentStep, ThemeData theme a implicitní instance widgetu.

**Výstup:** Expanded obsahující Container segmentu; nejde o bool predikát nebo async callback.

**Postup:** isActive=i<=currentStep; barva primary či surfaceContainerHighest, výška 4, horizontal margin 2 a radius 2.

**Vedlejší účinky:** Pouze alokace widgetového popisu segmentu. Nekliká na krok a nezvyšuje index.

**Chyby a omezení:** Spoléhá na indexy generované platným totalSteps. Aktivní vzhled neprokazuje dokončenou validaci nebo uložené údaje.

**Volající a vazby:** List.generate(totalSteps, callback) v _StepIndicator.build.

**Čas a souběh:** Synchronně jednou pro každý generovaný index při tomto build; nic nepersistuje mezi průchody.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `i`: `int` | povinný; nullable=false | Pořadí segmentu z List.generate; porovnání i<=currentStep. Jednotka: index od 0. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `2` |

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-681ab70c193bf7d7"></a>

## _BottomBar

`SYMBOL-681ab70c193bf7d7` · `class` · řádky 154–225

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
class _BottomBar extends StatelessWidget
```

**Účel:** Zobrazuje staré Zpět/Přeskočit/Další/Hotovo a váže je na konkrétní dokončovací cesty.

**Vstupy:** Povinná AppLocalizations l10n; WizardState a WizardCubit z provideru.

**Výstup:** Třídní deklarace _BottomBar; sama nevrací runtime výsledek. Instanční konstruktor a jednotlivé metody mají své samostatné karty.

**Postup:** Zpět mimo první krok; Přeskočit při canSkip a ne poslední; Další do posledního; Hotovo na posledním a disable pouze podle isSaving. Click handlery po await spouštějí neawaitovaný sync a mounted navigaci.

**Vedlejší účinky:** Deklarace sama nic nevykoná; její callbacky mohou změnit completed flag, seeding, spustit sync a přejít na dashboard.

**Chyby a omezení:** Žádná obecná formulářová nebo V2 brána. isSaving zde nevypíná všechny ostatní ovládací prvky; skip není stejný jako completeWizard ani rollback.

**Volající a vazby:** _WizardViewState builder pod PageView.

**Čas a souběh:** UI sleduje stav přes BlocBuilder; async efekty vznikají až při příslušném kliknutí, jejich části nejsou všechny awaitované.

**Příklady a kontrola:** [CASE-WIZARD-V1-43](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-43). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-bc513706f7bd949b"></a>

## _BottomBar.new

`SYMBOL-bc513706f7bd949b` · `constructor` · řádky 155–155

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
const _BottomBar({required this.l10n});
```

**Účel:** Nakonfiguruje instanci _BottomBar pro její popsanou roli: Zobrazuje staré Zpět/Přeskočit/Další/Hotovo a váže je na konkrétní dokončovací cesty.

**Vstupy:** l10n: AppLocalizations — Zachycený překladač popisků Zpět/Přeskočit/Další/Hotovo pro tuto instanci.

**Výstup:** Instance _BottomBar. Konstruktor je const podle zdroje a negarantuje novou alokaci při každém použití.

**Postup:** Převezme l10n do konfigurace widgetu; bez invokace případně předaného onTap.

**Vedlejší účinky:** Vlastní tělo nevolá aplikační storage/API. Vytváří konfiguraci nebo předává počáteční stav; následné efekty jsou v metodách této instance.

**Chyby a omezení:** Required/type kontrakt není validace věcného obsahu. Žádná obecná formulářová nebo V2 brána. isSaving zde nevypíná všechny ostatní ovládací prvky; skip není stejný jako completeWizard ani rollback.

**Volající a vazby:** _WizardViewState builder pod PageView.

**Čas a souběh:** Synchronní konstrukce před build/lifecycle. Nevytváří automaticky State a nečeká na žádný callback.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `l10n`: `AppLocalizations` | povinný; nullable=false | Zachycený překladač popisků Zpět/Přeskočit/Další/Hotovo pro tuto instanci. Jednotka: lokalizační objekt. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický l10n"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-f19d4ee5ea7173da"></a>

## _BottomBar.build

`SYMBOL-f19d4ee5ea7173da` · `method` · řádky 159–224

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
Widget build(BuildContext context);
```

**Účel:** Připraví navigační tlačítka a jejich přesně odlišné dokončovací handlery.

**Vstupy:** BuildContext pro BlocBuilder, field l10n; stav currentStep/canSkip/isLastStep/isSaving a Cubit.

**Výstup:** Widget BlocBuilder, jehož builder vrací Padding/Row.

**Postup:** Registruje builder s podmínkami Zpět, prostřední Přeskočit, Další nebo poslední Hotovo. Při isSaving je disabled jen poslední finish callback a mění se jeho child na spinner.

**Vedlejší účinky:** build samotný nevolá complete/skip/sync; vytvoří jejich callbacky. Zpět/Další jsou přímé tear-off metody.

**Chyby a omezení:** Nemá obecnou formulářovou bránu ani zablokování všech ostatních tlačítek během ukládání. Chyba awaitovaného complete/skip v callbacku nemá zde UI catch.

**Volající a vazby:** _WizardViewState jako spodní část V1 mimo samotný PageView.

**Čas a souběh:** Přestavby podle emitů Cubitu; vlastní click handlery mohou pokračovat po await a kontrolují mounted až před navigací.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `context`: `BuildContext` | povinný; nullable=false | Kontext sestavení; konkrétní Theme/l10n/Bloc požadavky jsou popsány ve vstupní a algoritmické ose. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický kontext odpovídajícího widgetu"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-43](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-43). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-72b4b439daaa8d3b"></a>

## _BottomBar.build.@builder:1

`SYMBOL-72b4b439daaa8d3b` · `callback` · řádky 162–222

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
(context, state)
```

**Účel:** Vytvoří aktuální sadu navigačních tlačítek V1.

**Vstupy:** BuildContext context, WizardState state; this.l10n. Cubit získá context.read uvnitř callbacku.

**Výstup:** Padding s Row tlačítek a Spacer.

**Postup:** Zpět mimo první; skip pouze canSkip a !isLast; Další pokud !isLast; jinak Hotovo s null onPressed při saving a spinnerem místo textu.

**Vedlejší účinky:** Registruje přímé tear-off a dva async handlery. Samotné sestavení neukládá flag ani nestartuje sync.

**Chyby a omezení:** isSaving zde neblokuje automaticky Zpět/Další/skip. Žádná V2 brána nebo kontrola vyplněného připojení.

**Volající a vazby:** BlocBuilder.builder widgetu _BottomBar.

**Čas a souběh:** Synchronní přestavba podle stavu; efekty jednotlivých kliknutí probíhají až později.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `context`: `BuildContext` | povinný; nullable=false | Context dodaný frameworkovým callbackem. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický widgetový kontext"` |
| `state`: `WizardState` | povinný; nullable=false | Immutable snapshot dodaný Bloc callbackem; konkrétní čtená pole viz význam. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický WizardState"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-43](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-43). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-169b820069a4595f"></a>

## _BottomBar.build.@builder:1.@onPressed:1

`SYMBOL-169b820069a4595f` · `callback` · řádky 178–186

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
()
```

**Účel:** Obslouží Přeskočit celé V1 nastavení a následný odchod.

**Vstupy:** Bez formálních parametrů; uzavřený cubit a builder context. Přístup k SyncService přes getIt.

**Výstup:** Asynchronní dokončení těla (`Future<void>`); framework onPressed nečeká na jeho výsledek.

**Postup:** Await cubit.v1SkipWizard; debugPrint; zahájí sync().catchError s vlastním fallbackem bez await; při context.mounted go('/dashboard').

**Vedlejší účinky:** Může zapsat completed flag, zahájit obecný sync a navigovat. Nedělá rollback dřívějších voleb a nevolá plné completeWizard.

**Chyby a omezení:** Chyba awaitovaného skipu nebo synchronního getIt/navigace zde nemá catch. Catch na sync neřeší selhání flagu. Odchod nečeká na úspěch synchronizace.

**Volající a vazby:** TextButton Přeskočit v _BottomBar při prostředním kroku 1–4.

**Čas a souběh:** Nejprve await flagu, potom neblokující sync a mounted navigace. Má možnost pokračovat po zániku původního UI, ale go se tehdy přeskočí.

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-2bbdd3966768a998"></a>

## _BottomBar.build.@builder:1.@onPressed:1.@catchError:1

`SYMBOL-2bbdd3966768a998` · `callback` · řádky 184–184

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
(_)
```

**Účel:** Vytvoří náhradní sync výsledek při odmítnutí Future po přeskočení V1.

**Vstupy:** Chybový argument _ z Future.catchError je ignorován; nemá uzavřený mutable stav.

**Výstup:** Const SyncResult(error:'skip-sync'); není to void, bool nebo potvrzení úspěchu.

**Postup:** Jediný výraz vytvoření výsledku s error; pushed/pulled zůstanou 0 a fullSuccessfalse podle konstruktoru.

**Vedlejší účinky:** Žádný zápis, další síť, emise ani uživatelská hláška. Navazující Future není callerem dále čten.

**Chyby a omezení:** Zachytí pouze chybu připojeného sync Future; normálně vrácený SyncResult(error:'offline') tímto callbackem neprochází. Nevrací zpět skip nebo navigaci.

**Volající a vazby:** catchError na SyncService.sync z V1 skip onPressed.

**Čas a souběh:** Synchronní fallback až při chybě Future, případně po odchodu na dashboard.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `_`: `dynamic` | povinný; nullable=true | Chybový argument Future.catchError, v těle ignorovaný. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetická výjimka"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-468ac11b0c5d4bbd"></a>

## _BottomBar.build.@builder:1.@callback:1

`SYMBOL-468ac11b0c5d4bbd` · `callback` · řádky 200–210

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
()
```

**Účel:** Obslouží Hotovo na poslední V1 stránce.

**Vstupy:** Bez parametrů; uzavírá cubit a builder context, SyncService získá z getIt.

**Výstup:** Asynchronní dokončení těla (`Future<void>`); pro onPressed se nepoužívá návratová hodnota ani potvrzení sync.

**Postup:** Await completeWizard; debugPrint; zahájí sync().catchError bez await; pokud mounted, context.go('/dashboard').

**Vedlejší účinky:** Plný dokončovací tok Cubitu, potom obecný sync a navigace. Tato síťová činnost nevzniká jen zobrazením _Step6Done.

**Chyby a omezení:** Disabled při zachyceném state.isSaving, ale metoda nemá vlastní zámek nebo catch chyb completeWizard. Completed flag a dílčí zápisy mohou před pozdější chybou již existovat.

**Volající a vazby:** FilledButton Hotovo v _BottomBar při isLastStep a !isSaving.

**Čas a souběh:** Navigace čeká na lokální completeWizard, nikoli na jeho profile PUT/heartbeat ani následný sync. Mounted se kontroluje až před go.

**Příklady a kontrola:** [CASE-WIZARD-V1-43](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-43). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-f744f51b3fbfd911"></a>

## _BottomBar.build.@builder:1.@callback:1.@catchError:1

`SYMBOL-f744f51b3fbfd911` · `callback` · řádky 207–207

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
(_)
```

**Účel:** Převede chybu obecného syncu po Hotovo na nečtený chybový výsledek.

**Vstupy:** Chybový argument _ se ignoruje; žádné další formální nebo zachycené vstupy.

**Výstup:** Const SyncResult(error:'wizard-sync') s výchozími nulovými počty a fullSuccessfalse.

**Postup:** Vrátí pouze náhradní hodnotu pro chybový Future; žádný retry nebo UI stav.

**Vedlejší účinky:** Bez dalšího zápisu/navigace. Chyba se touto hodnotou nepřeposílá do viditelného stavu průvodce.

**Chyby a omezení:** Zdejší catch řeší jen výjimku Future, ne běžný partial/offline SyncResult nebo předchozí lokální chybu. Nevytváří doklad synchronizovaného profilu.

**Volající a vazby:** catchError na SyncService.sync zahájeném v Hotovo handleru V1.

**Čas a souběh:** Běží až po odmítnutí Future a není awaitován průvodcem; může skončit po odchodu stránky.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `_`: `dynamic` | povinný; nullable=true | Chybový argument Future.catchError, v těle ignorovaný. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetická výjimka"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-43](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-43). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-43a59d9e4f377d9b"></a>

## _Step1Welcome

`SYMBOL-43a59d9e4f377d9b` · `class` · řádky 229–286

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
class _Step1Welcome extends StatelessWidget
```

**Účel:** Nabídne jazyk na úvodní stránce V1.

**Vstupy:** Bez vlastních polí; l10n/theme a sdílený Cubit/State z context.

**Výstup:** Třídní deklarace _Step1Welcome; sama nevrací runtime výsledek. Instanční konstruktor a jednotlivé metody mají své samostatné karty.

**Postup:** build s BlocBuilder zobrazí uvítání a SegmentedButton cs/en/sk; callback předá selected.first do setLanguage.

**Vedlejší účinky:** Vykreslení bez vlastní persistence; následný jazykový callback použije zapisující Cubit setter.

**Chyby a omezení:** Nevytváří účet, nepřihlašuje a neověřuje kompatibilitu telefonu. UI seznam je omezen, samotný setter jiný řetězec nekontroluje.

**Volající a vazby:** První dítě PageView v _WizardViewState.

**Čas a souběh:** Synchronní stavba UI; změna locale se uloží asynchronně mimo samotný build.

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-bf55d652020ed20e"></a>

## _Step1Welcome.new

`SYMBOL-bf55d652020ed20e` · `constructor` · řádky 230–230

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
const _Step1Welcome();
```

**Účel:** Nakonfiguruje instanci _Step1Welcome pro její popsanou roli: Nabídne jazyk na úvodní stránce V1.

**Vstupy:** Bez explicitních parametrů; žádná vlastní konfigurace.

**Výstup:** Instance _Step1Welcome. Konstruktor je const podle zdroje a negarantuje novou alokaci při každém použití.

**Postup:** Převezme žádné vlastní argumenty do konfigurace widgetu; bez invokace případně předaného onTap.

**Vedlejší účinky:** Vlastní tělo nevolá aplikační storage/API. Vytváří konfiguraci nebo předává počáteční stav; následné efekty jsou v metodách této instance.

**Chyby a omezení:** Required/type kontrakt není validace věcného obsahu. Nevytváří účet, nepřihlašuje a neověřuje kompatibilitu telefonu. UI seznam je omezen, samotný setter jiný řetězec nekontroluje.

**Volající a vazby:** První dítě PageView v _WizardViewState.

**Čas a souběh:** Synchronní konstrukce před build/lifecycle. Nevytváří automaticky State a nečeká na žádný callback.

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-6633f7044f2e6bf6"></a>

## _Step1Welcome.build

`SYMBOL-6633f7044f2e6bf6` · `method` · řádky 232–285

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
Widget build(BuildContext context);
```

**Účel:** Sestaví uvítání a volbu jazyka.

**Vstupy:** BuildContext pro lokalizaci/theme a BlocBuilder pro WizardState.language.

**Výstup:** Widget BlocBuilder s uvítací Padding/Column v callbacku.

**Postup:** Zobrazí ikonu a dva uvítací texty; SegmentedButton má cs/en/sk a selected={state.language}; callback vezme selected.first a předá setLanguage.

**Vedlejší účinky:** Samotný build neukládá jazyk. Zápis i změna aplikačního locale nastanou v následném setteru.

**Chyby a omezení:** Není přihlášením, registrací nebo odborným potvrzením. Callback předpokládá neprázdný výběr a handler zde neawaituje jeho Future.

**Volající a vazby:** První krok PageView V1; Flutter/BlocBuilder zajišťují přestavby.

**Čas a souběh:** Synchronní příprava widgetů; async změna jazyka probíhá nezávisle na tlačítku Další.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `context`: `BuildContext` | povinný; nullable=false | Kontext sestavení; konkrétní Theme/l10n/Bloc požadavky jsou popsány ve vstupní a algoritmické ose. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický kontext odpovídajícího widgetu"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-15d0d1d2ef3b39a7"></a>

## _Step1Welcome.build.@builder:1

`SYMBOL-15d0d1d2ef3b39a7` · `callback` · řádky 238–283

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
(context, state)
```

**Účel:** Vytvoří uvítací obsah pro konkrétní jazykový stav.

**Vstupy:** BuildContext context a WizardState state; zachycené l10n/theme z outer build; Cubit načte context.read.

**Výstup:** Padding s Column uvítacích textů a `SegmentedButton<String>`.

**Postup:** Zobrazí welcomeTitle/subtitle a languageLabel; vytvoří tři segmenty cs/en/sk, selected množinu se state.language a callback selected.first.

**Vedlejší účinky:** Žádný zápis při sestavení. Změna locale je až efekt jazykového handleru a Cubitu.

**Chyby a omezení:** Předpokládá dostupný provider a podporovanou vybranou hodnotu. Není inicializace účtu nebo validace ostatních kroků.

**Volající a vazby:** BlocBuilder.builder v _Step1Welcome.build.

**Čas a souběh:** Synchronně při přestavbě tohoto kroku; asynchronní load může později dodat jiný jazykový stav.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `context`: `BuildContext` | povinný; nullable=false | Context dodaný frameworkovým callbackem. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický widgetový kontext"` |
| `state`: `WizardState` | povinný; nullable=false | Immutable snapshot dodaný Bloc callbackem; konkrétní čtená pole viz význam. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický WizardState"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-1cd9f79a4f7f4d83"></a>

## _Step1Welcome.build.@builder:1.@onSelectionChanged:1

`SYMBOL-1cd9f79a4f7f4d83` · `callback` · řádky 276–278

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
(selected)
```

**Účel:** Předá jednu vybranou jazykovou hodnotu zapisujícímu setteru.

**Vstupy:** `Set<String>` selected z SegmentedButton, zachycený cubit; očekává alespoň jeden prvek z cs/en/sk.

**Výstup:** void callback; spustí Future setLanguage, ale blok jej nevrací ani neawaituje.

**Postup:** Pouze cubit.setLanguage(selected.first). Volby dalších prvků množiny sám neřeší.

**Vedlejší účinky:** Nepřímo emise jazyka, locale a místní zápis přes Cubit/Notifier. Callback sám neukládá jiné nastavení.

**Chyby a omezení:** Prázdná množina může selhat na first; není zde catch async zápisu. Viditelný výběr není samostatným potvrzením úspěšné persistence.

**Volající a vazby:** SegmentedButton.onSelectionChanged uvítací V1 stránky.

**Čas a souběh:** Setter je zahájen při interakci; přechod Další na jeho Future výslovně nečeká.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `selected`: `Set<String>` | povinný; nullable=false | Neprázdný výběr; použije se first bez vlastní ochrany. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `["cs"]` |

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-0ec5aa4335310a32"></a>

## _Step2Glucose

`SYMBOL-0ec5aa4335310a32` · `class` · řádky 290–459

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
class _Step2Glucose extends StatelessWidget
```

**Účel:** Spojí volbu jednotky, dva cíle, náhled a absolutní trendové prahy na druhé V1 stránce.

**Vstupy:** Bez polí konstruktoru; čte WizardState a pevné rozsahy WizardState/sliderů, lokalizaci a theme.

**Výstup:** Třídní deklarace _Step2Glucose; sama nevrací runtime výsledek. Instanční konstruktor a jednotlivé metody mají své samostatné karty.

**Postup:** Jednotky mmol/L nebo mg/dL; jednotkové meze low/high (popisky cílů přes `desetinnaCarkaVTextuUi`, trendové prahy přes `mmolUi`: pro jazyk `en` tečka, jinak čárka; posuvník ukládá číslo beze změny); dva vždy stejně číslované trendové slidery. Callbacky volají příslušné settery; náhled je pouze vizuální poměr.

**Vedlejší účinky:** build nevykoná uložení; registruje měnící callbacky. Zobrazená thumb value je clamp, nikoli přepsání stavu.

**Chyby a omezení:** Meze a defaulty jsou vlastností tohoto UI, ne klinickým pravidlem. Rising/falling suffix při mg/dL neodpovídá kanonickému významu jejich čísel; zadání cíle není odborně potvrzený léčebný plán.

**Volající a vazby:** Druhé dítě starého PageView; sdílený Cubit používá V2 jinými samostatnými kroky.

**Čas a souběh:** Přestavuje se při změnách stavu; settery persistují průběžně, ne až po kliknutí Další.

**Příklady a kontrola:** [CASE-WIZARD-V1-11](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-11), [CASE-WIZARD-V1-14](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-14). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-e6400955148d7b95"></a>

## _Step2Glucose.new

`SYMBOL-e6400955148d7b95` · `constructor` · řádky 291–291

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
const _Step2Glucose();
```

**Účel:** Nakonfiguruje instanci _Step2Glucose pro její popsanou roli: Spojí volbu jednotky, dva cíle, náhled a absolutní trendové prahy na druhé V1 stránce.

**Vstupy:** Bez explicitních parametrů; žádná vlastní konfigurace.

**Výstup:** Instance _Step2Glucose. Konstruktor je const podle zdroje a negarantuje novou alokaci při každém použití.

**Postup:** Převezme žádné vlastní argumenty do konfigurace widgetu; bez invokace případně předaného onTap.

**Vedlejší účinky:** Vlastní tělo nevolá aplikační storage/API. Vytváří konfiguraci nebo předává počáteční stav; následné efekty jsou v metodách této instance.

**Chyby a omezení:** Required/type kontrakt není validace věcného obsahu. Meze a defaulty jsou vlastností tohoto UI, ne klinickým pravidlem. Rising/falling suffix při mg/dL neodpovídá kanonickému významu jejich čísel; zadání cíle není odborně potvrzený léčebný plán.

**Volající a vazby:** Druhé dítě starého PageView; sdílený Cubit používá V2 jinými samostatnými kroky.

**Čas a souběh:** Synchronní konstrukce před build/lifecycle. Nevytváří automaticky State a nečeká na žádný callback.

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-32bbbecbedf4ba85"></a>

## _Step2Glucose.build

`SYMBOL-32bbbecbedf4ba85` · `method` · řádky 293–458

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
Widget build(BuildContext context);
```

**Účel:** Připraví společný V1 formulář jednotek, cílových hodnot a absolutních trendových prahů.

**Vstupy:** BuildContext pro l10n/theme, WizardState přes BlocBuilder a konstanty z WizardState.

**Výstup:** Widget BlocBuilder s formulářem SingleChildScrollView v callbacku.

**Postup:** Callback podle glucoseUnit vybere rozsahy low/high, formát 1 des. nebo celé mg/dL (desetinná čárka mimo jazyk `en` přes `desetinnaCarkaVTextuUi` a `mmolUi`, jen text) a slidery 30/54 či 90/162 dílků; přidá náhled a vždy pevné trendové rozsahy 4–12 a2.5–6 s0.1.

**Vedlejší účinky:** Vytváří formulář a handler vazby; změny se ukládají až při jejich volání. Clamp pouze pro slider value sám nemění stav.

**Chyby a omezení:** V tomto UI není tlačítko restoreRecommendedTargets ani potvrzovací validace při Další. Trendový suffix mg/dL neznamená převod jeho čísel; nejde o nové klinické meze.

**Volající a vazby:** Druhá stránka starého PageView.

**Čas a souběh:** Synchronní build; pozdější async load/setter může znovu přepsat zobrazené hodnoty.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `context`: `BuildContext` | povinný; nullable=false | Kontext sestavení; konkrétní Theme/l10n/Bloc požadavky jsou popsány ve vstupní a algoritmické ose. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický kontext odpovídajícího widgetu"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-11](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-11), [CASE-WIZARD-V1-14](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-14). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-67168e6c4abf9261"></a>

## _Step2Glucose.build.@builder:1

`SYMBOL-67168e6c4abf9261` · `callback` · řádky 299–456

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
(context, state)
```

**Účel:** Sestaví konkrétní hodnoty a callbacky glykemického formuláře.

**Vstupy:** BuildContext context a WizardState state; zachycené l10n/theme; lokální cubit a isMmol=state.glucoseUnit=='mmol/L'.

**Výstup:** SingleChildScrollView s cílovými a trendovými slidery, vysvětlením a _TargetRangePreview.

**Postup:** Zvolí mmoly nebo mg/dL rozsahy low/high, zobrazí texty (desetinná čárka mimo jazyk `en` přes `desetinnaCarkaVTextuUi` a `mmolUi`) a clamp thumb. Přidá jednotkový výběr, čtyři změnové callbacky; rising/falling mají stále stejné číselné rozsahy a suffix ze state.glucoseUnit.

**Vedlejší účinky:** Pouze UI a registrace callbacků. Dataflow do storage/API určuje Cubit, ne tento render.

**Chyby a omezení:** Nevaliduje cíle při Další a nepřepíše stav z clampu. Trendové prahy jsou kanonicky mmol/L i tehdy, když starý suffix říká mg/dL. Nenabízí restoreRecommendedTargets.

**Volající a vazby:** BlocBuilder.builder v _Step2Glucose.build.

**Čas a souběh:** Synchronně pro jeden immutable state snapshot; callbacky low/high zachycují isMmol z tohoto sestavení.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `context`: `BuildContext` | povinný; nullable=false | Context dodaný frameworkovým callbackem. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický widgetový kontext"` |
| `state`: `WizardState` | povinný; nullable=false | Immutable snapshot dodaný Bloc callbackem; konkrétní čtená pole viz význam. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický WizardState"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-11](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-11). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-1328373573d5cae1"></a>

## _Step2Glucose.build.@builder:1.@onSelectionChanged:1

`SYMBOL-1328373573d5cae1` · `callback` · řádky 337–339

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
(selected)
```

**Účel:** Zahájí změnu jednotky cílového rozmezí.

**Vstupy:** `Set<String>` selected; zachycený cubit. UI nabízí mmol/L nebo mg/dL a očekává neprázdný výběr.

**Výstup:** void callback; `Future<void>` setGlucoseUnit je zde ignorovaný.

**Postup:** cubit.setGlucoseUnit(selected.first), bez obnovení defaultů nebo další větve.

**Vedlejší účinky:** Nepřímo převedený stav a místní zápisy jednotky/low/high. Absolutní trendové prahy se tímto handlerem nepřevádějí.

**Chyby a omezení:** Nemá guard prázdné množiny ani catch chyb setteru. Jedna hodnota v UI neznamená atomické uložení všech tří klíčů.

**Volající a vazby:** SegmentedButton.onSelectionChanged v _Step2Glucose builderu.

**Čas a souběh:** Zahájí asynchronní setter při volbě; další UI akce na jeho dokončení nejsou zde navázány.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `selected`: `Set<String>` | povinný; nullable=false | Neprázdný výběr; použije se first bez vlastní ochrany. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `["mg/dL"]` |

**Příklady a kontrola:** [CASE-WIZARD-V1-11](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-11). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-8837fe2c54f9fb5e"></a>

## _Step2Glucose.build.@builder:1.@onChanged:1

`SYMBOL-8837fe2c54f9fb5e` · `callback` · řádky 364–366

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
(v)
```

**Účel:** Předá dolní hodnotu cíle po UI zaokrouhlení.

**Vstupy:** double v ze Slideru; zachycený cubit a bool isMmol z aktuálního sestavení.

**Výstup:** Kontextový void onChanged; výraz zahájí `Future<void>` setGlucoseTargetLow, framework jej neawaituje.

**Postup:** double.parse(v.toStringAsFixed(isMmol?1:0)) a volání setGlucoseTargetLow s výsledkem v zobrazovací jednotce.

**Vedlejší účinky:** Nepřímo emise a kanonický místní zápis low přes setter; zde žádný samostatný profilový PUT nebo změna high.

**Chyby a omezení:** Počet desetinných míst je UI formát, ne klinická validace. Sám nehlídá finite/rozsah/vztah k high a nechytá chyby setteru.

**Volající a vazby:** Dolní cílový Slider.onChanged ve v1 _Step2Glucose.

**Čas a souběh:** Zaokrouhlení proběhne synchronně při události; potom se zahájí asynchronní setter bez čekání na jeho dokončení. isMmol je zachycená hodnota konkrétního sestavení builderu.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `v`: `double` | povinný; nullable=false | Hodnota slideru, kterou callback zaokrouhlí před předáním setteru. Jednotka: zobrazovací jednotka. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `4.0` |

**Příklady a kontrola:** [CASE-WIZARD-V1-11](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-11). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-3e43ca2c8fc3aa48"></a>

## _Step2Glucose.build.@builder:1.@onChanged:2

`SYMBOL-3e43ca2c8fc3aa48` · `callback` · řádky 390–392

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
(v)
```

**Účel:** Předá horní cíl po zaokrouhlení podle zobrazení.

**Vstupy:** double v a zachycené isMmol/cubit; vstup má jednotku právě zobrazeného slideru.

**Výstup:** Void callback kontextu Slideru; zahájený `Future<void>` setGlucoseTargetHigh se nepoužije jako potvrzení.

**Postup:** Formát 1 des. pro mmol,0 pro mg/dL, zpětný double.parse a setGlucoseTargetHigh.

**Vedlejší účinky:** Nepřímý zápis pouze horního cíle a změna stavu; nedělá vlastní zápis alarm threshold.

**Chyby a omezení:** Nenese low<high/finite kontrolu nebo catch. Při změně jednotky za běhu není tento callback obecnou serializační branou.

**Volající a vazby:** Horní cílový Slider.onChanged v _Step2Glucose.

**Čas a souběh:** Zaokrouhlení synchronní, persistence asynchronní přes setter; na její dokončení Další výslovně nečeká.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `v`: `double` | povinný; nullable=false | Hodnota slideru, kterou callback zaokrouhlí před předáním setteru. Jednotka: zobrazovací jednotka. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `9.0` |

**Příklady a kontrola:** [CASE-WIZARD-V1-11](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-11). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-60f30069c1afbead"></a>

## _Step2Glucose.build.@builder:1.@onChanged:3

`SYMBOL-60f30069c1afbead` · `callback` · řádky 430–432

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
(v)
```

**Účel:** Předá absolutní práh stoupání zaokrouhlený na 1 des..

**Vstupy:** double v ze stále číslovaného rising slideru 4–12; zachycený cubit.

**Výstup:** Void onChanged; setter vrací ignorovaný `Future<void>`.

**Postup:** double.parse(v.toStringAsFixed(1)) → setAlertRisingThreshold. Podle glucoseUnit se zde nepřevádí.

**Vedlejší účinky:** Nepřímo stav a dvě místní kopie absolutního mmol/L prahu přes _settings.

**Chyby a omezení:** mg/dL suffix starého UI neznamená mg/dL vstup této logiky. Nejde o mmol/L/min; bez vlastního catch nebo ověření doručení alarmu.

**Volající a vazby:** Rising Slider.onChanged v1 _Step2Glucose.

**Čas a souběh:** Synchronní formát a zahájení async zápisu při každém eventu, bez debounce či mutexu.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `v`: `double` | povinný; nullable=false | Hodnota slideru, kterou callback zaokrouhlí před předáním setteru. Jednotka: mmol/L. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `4.0` |

**Příklady a kontrola:** [CASE-WIZARD-V1-14](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-14). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-aa831bb8221e1d72"></a>

## _Step2Glucose.build.@builder:1.@onChanged:4

`SYMBOL-aa831bb8221e1d72` · `callback` · řádky 449–451

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
(v)
```

**Účel:** Předá absolutní práh klesání s jedním desetinným místem.

**Vstupy:** double v ze falling slideru 2.5–6.0 a zachycený cubit.

**Výstup:** Void onChanged s neawaitovaným `Future<void>` setAlertFallingThreshold.

**Postup:** double.parse(v.toStringAsFixed(1)) → setAlertFallingThreshold, bez jednotkové větve.

**Vedlejší účinky:** Nepřímo změna stavu, secure-storage a kanonického prefs prahu v mmol/L.

**Chyby a omezení:** Není to rychlost poklesu ani klinická kontrola hodnoty. UI label při mg/dL a skutečná interpretace čísel se liší; zde se to neopravuje.

**Volající a vazby:** Falling Slider.onChanged v1 _Step2Glucose.

**Čas a souběh:** Synchronní event část, potom async persistence bez čekání nebo vlastní obsluhy chyby.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `v`: `double` | povinný; nullable=false | Hodnota slideru, kterou callback zaokrouhlí před předáním setteru. Jednotka: mmol/L. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `4.0` |

**Příklady a kontrola:** [CASE-WIZARD-V1-11](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-11). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-4b05f558f4c1e092"></a>

## _TargetRangePreview

`SYMBOL-4b05f558f4c1e092` · `class` · řádky 461–514

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
class _TargetRangePreview extends StatelessWidget
```

**Účel:** Zobrazí červený/zelený/oranžový poměrový náhled zvoleného cíle.

**Vstupy:** Povinné double low/high a String unit v zobrazovací jednotce.

**Výstup:** Třídní deklarace _TargetRangePreview; sama nevrací runtime výsledek. Instanční konstruktor a jednotlivé metody mají své samostatné karty.

**Postup:** Pro mmol/L používá totalMax = 15, jinak 270; zlomky clamp 0..1, zelený rozdíl clamp 0..1 a tři flex váhy round*100 clamp 1..99.

**Vedlejší účinky:** Pouze matematika rozložení a widgety; žádné měření, databáze nebo přepis cíle.

**Chyby a omezení:** Váhy se dále normalizují rozložením Row. Barevný podíl není TIR, procento skutečných měření ani přesná klinická plocha; konstruktor nehlídá low<high.

**Volající a vazby:** _Step2Glucose builder s právě zobrazenými low/high/unit.

**Čas a souběh:** Synchronní vizuální výpočet při build, bez historického časového okna.

**Příklady a kontrola:** [CASE-WIZARD-V1-15](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-15). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-1bcfd7c6d920fd05"></a>

## _TargetRangePreview.new

`SYMBOL-1bcfd7c6d920fd05` · `constructor` · řádky 462–466

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
const _TargetRangePreview({ required this.low, required this.high, required this.unit, });
```

**Účel:** Nakonfiguruje instanci _TargetRangePreview pro její popsanou roli: Zobrazí červený/zelený/oranžový poměrový náhled zvoleného cíle.

**Vstupy:** low: double — Dolní zobrazovaný cíl použitý pro vizuální zlomek low/totalMax; bez zdejší validace hodnoty.; high: double — Horní zobrazovaný cíl; s low určuje zelený rozdíl zlomků. Není načtené CGM maximum.; unit: String — Pouze mmol/L volí totalMax = 15, jiný řetězec větev 270. Nejde o jednotkový validátor.

**Výstup:** Instance _TargetRangePreview. Konstruktor je const podle zdroje a negarantuje novou alokaci při každém použití.

**Postup:** Převezme low, high, unit do konfigurace widgetu; bez invokace případně předaného onTap.

**Vedlejší účinky:** Vlastní tělo nevolá aplikační storage/API. Vytváří konfiguraci nebo předává počáteční stav; následné efekty jsou v metodách této instance.

**Chyby a omezení:** Required/type kontrakt není validace věcného obsahu. Váhy se dále normalizují rozložením Row. Barevný podíl není TIR, procento skutečných měření ani přesná klinická plocha; konstruktor nehlídá low<high.

**Volající a vazby:** _Step2Glucose builder s právě zobrazenými low/high/unit.

**Čas a souběh:** Synchronní konstrukce před build/lifecycle. Nevytváří automaticky State a nečeká na žádný callback.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `low`: `double` | povinný; nullable=false | Dolní zobrazovaný cíl použitý pro vizuální zlomek low/totalMax; bez zdejší validace hodnoty. Jednotka: mmol/L nebo mg/dL podle unit. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `4.0` |
| `high`: `double` | povinný; nullable=false | Horní zobrazovaný cíl; s low určuje zelený rozdíl zlomků. Není načtené CGM maximum. Jednotka: mmol/L nebo mg/dL podle unit. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `9.0` |
| `unit`: `String` | povinný; nullable=false | Pouze mmol/L volí totalMax15, jiný řetězec větev270. Nejde o jednotkový validátor. Jednotka: kód zobrazovací jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"mmol/L"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-075687e5c969717a"></a>

## _TargetRangePreview.build

`SYMBOL-075687e5c969717a` · `method` · řádky 472–513

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
Widget build(BuildContext context);
```

**Účel:** Vypočte pouze vizuální váhy barevného náhledu cíle.

**Vstupy:** BuildContext pro l10n/theme; low/high/unit z konstruktoru, bez měřených CGM dat.

**Výstup:** Widget Column s Text a ClipRRect obsahujícím Row tří Flexible barevných bloků.

**Postup:** totalMax = 15 při mmol/L, jinak 270. low/high zlomky clamp 0..1; zelený rozdíl clamp 0..1. Flex každého bloku je zaokrouhlený podíl*100 omezený 1..99, oranžový ze 1-highFraction.

**Vedlejší účinky:** Žádná persistence, síť nebo změna modelu; jen velikosti UI bloků.

**Chyby a omezení:** Nejde o TIR nebo procento měření. Všechny bloky mají nejméně váhu 1, takže výsledná normalizovaná šířka nemusí přesně odpovídat původnímu zlomku; nevaliduje low<high nebo jednotku.

**Volající a vazby:** Náhled v _Step2Glucose builderu.

**Čas a souběh:** Synchronní aritmetika při build, bez historie, intervalu sledování nebo načítání dat.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `context`: `BuildContext` | povinný; nullable=false | Kontext sestavení; konkrétní Theme/l10n/Bloc požadavky jsou popsány ve vstupní a algoritmické ose. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický kontext odpovídajícího widgetu"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-15](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-15). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-179deee56171c3a3"></a>

## _Step3Pen

`SYMBOL-179deee56171c3a3` · `class` · řádky 518–583

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
class _Step3Pen extends StatelessWidget
```

**Účel:** Nabídne první volbu typu pera a odpovídající informační kartu.

**Vstupy:** Bez vlastních polí; penType ze sdíleného stavu, l10n a konstanta kPenTypeEchoPlus.

**Výstup:** Třídní deklarace _Step3Pen; sama nevrací runtime výsledek. Instanční konstruktor a jednotlivé metody mají své samostatné karty.

**Postup:** NovoPen6, aktivní EchoPlus a none; vybraná konfigurace řídí kartu. Každý tap jen setPenType s konkrétním řetězcem.

**Vedlejší účinky:** Sama nevykonává NFC ani import. Volba může následně persistovat pen_type přes Cubit.

**Chyby a omezení:** Nezakládá pojmenované pero, náplň ani dávku. Zdrojový komentář staré připravované podpory nelze použít jako dnešní stav EchoPlus; text omezeného ověření zůstává podle l10n.

**Volající a vazby:** Třetí dítě PageView V1.

**Čas a souběh:** Synchronní render a samostatná asynchronní volba; žádné čekání na skutečné přiložení pera.

**Příklady a kontrola:** [CASE-WIZARD-V1-20](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-20), [CASE-WIZARD-V1-21](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-21). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-a687bac476682cb5"></a>

## _Step3Pen.new

`SYMBOL-a687bac476682cb5` · `constructor` · řádky 519–519

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
const _Step3Pen();
```

**Účel:** Nakonfiguruje instanci _Step3Pen pro její popsanou roli: Nabídne první volbu typu pera a odpovídající informační kartu.

**Vstupy:** Bez explicitních parametrů; žádná vlastní konfigurace.

**Výstup:** Instance _Step3Pen. Konstruktor je const podle zdroje a negarantuje novou alokaci při každém použití.

**Postup:** Převezme žádné vlastní argumenty do konfigurace widgetu; bez invokace případně předaného onTap.

**Vedlejší účinky:** Vlastní tělo nevolá aplikační storage/API. Vytváří konfiguraci nebo předává počáteční stav; následné efekty jsou v metodách této instance.

**Chyby a omezení:** Required/type kontrakt není validace věcného obsahu. Nezakládá pojmenované pero, náplň ani dávku. Zdrojový komentář staré připravované podpory nelze použít jako dnešní stav EchoPlus; text omezeného ověření zůstává podle l10n.

**Volající a vazby:** Třetí dítě PageView V1.

**Čas a souběh:** Synchronní konstrukce před build/lifecycle. Nevytváří automaticky State a nečeká na žádný callback.

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-5f10949d4af84dc0"></a>

## _Step3Pen.build

`SYMBOL-5f10949d4af84dc0` · `method` · řádky 521–582

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
Widget build(BuildContext context);
```

**Účel:** Sestaví aktuální tři volby pera staré stránky.

**Vstupy:** BuildContext pro l10n/theme a BlocBuilder pro penType; konstanta kPenTypeEchoPlus=novopen_echo_plus.

**Výstup:** Widget BlocBuilder, jehož callback vrací Padding s kartami a podmíněnými vysvětlivkami.

**Postup:** NovoPen6, EchoPlus a ruční/none mají vždy aktivní _PenOption. Vybraný NovoPen6 nebo EchoPlus přidá svou _InfoCard; tappnutí předá konkrétní typ do setPenType.

**Vedlejší účinky:** Jen tvorba UI; žádné NFC čtení nebo založení jednotlivého pera přímo v build.

**Chyby a omezení:** Text připravenosti starého historického EchoPlus není aktuální stav. Volba typu neprokazuje kompatibilitu konkrétního pera ani uskutečněné načtení dávky.

**Volající a vazby:** Třetí stránka PageView V1.

**Čas a souběh:** Synchronní render nad současným penType; uložení volby proběhne v async setteru.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `context`: `BuildContext` | povinný; nullable=false | Kontext sestavení; konkrétní Theme/l10n/Bloc požadavky jsou popsány ve vstupní a algoritmické ose. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický kontext odpovídajícího widgetu"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-20](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-20), [CASE-WIZARD-V1-21](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-21). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-befcd4d436373b3b"></a>

## _Step3Pen.build.@builder:1

`SYMBOL-befcd4d436373b3b` · `callback` · řádky 527–580

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
(context, state)
```

**Účel:** Sestaví tři konkrétní volby pera a jejich podmíněné popisy.

**Vstupy:** BuildContext context, WizardState state; zachycené l10n/theme. Lokální Cubit získá přes context.read.

**Výstup:** Padding s Column tří _PenOption a případných _InfoCard.

**Postup:** NovoPen6 je selected při novopen6, EchoPlus při novopen_echo_plus, none při none. Dvě chytrá pera mají své informační karty; callbacky předají pevné hodnoty typu.

**Vedlejší účinky:** Bez zápisu nebo skenu při renderu. Jen registry předaných tap callbacků.

**Chyby a omezení:** Nezakládá PenConfig ani dávku. Text omezeného ověření EchoPlus není důkaz nového zařízení otestovaného v dokumentačním běhu.

**Volající a vazby:** BlocBuilder.builder v _Step3Pen.build.

**Čas a souběh:** Synchronně pro dodaný snapshot penType; pozdější uložení volby běží v Cubitu.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `context`: `BuildContext` | povinný; nullable=false | Context dodaný frameworkovým callbackem. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický widgetový kontext"` |
| `state`: `WizardState` | povinný; nullable=false | Immutable snapshot dodaný Bloc callbackem; konkrétní čtená pole viz význam. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický WizardState"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-20](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-20), [CASE-WIZARD-V1-21](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-21). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-88cba44f6862fe00"></a>

## _Step3Pen.build.@builder:1.@onTap:1

`SYMBOL-88cba44f6862fe00` · `callback` · řádky 552–552

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
()
```

**Účel:** Zvolí typ NovoPen6.

**Vstupy:** Bez formálních parametrů; zachycený cubit a pevný řetězec novopen6.

**Výstup:** Kontextový VoidCallback; výraz zahájí Future setPenType, který karta neawaituje.

**Postup:** Volá cubit.setPenType('novopen6') bez dalšího skenu nebo dialogu.

**Vedlejší účinky:** Nepřímý stav/storage pen_type; žádný NFC import nebo účetní pohyb náplně.

**Chyby a omezení:** Nezachytí chybu setteru a neověřuje fyzické pero. Výběr typu není přidáním konkrétního pera do seznamu.

**Volající a vazby:** onTap první _PenOption v1 stránky pera.

**Čas a souběh:** Zahájení setteru při tap; jeho dokončení není podmínkou běžného Další.

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-11b1770c6c509ea6"></a>

## _Step3Pen.build.@builder:1.@onTap:2

`SYMBOL-11b1770c6c509ea6` · `callback` · řádky 565–565

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
()
```

**Účel:** Zvolí dnes aktivní typ NovoPen EchoPlus.

**Vstupy:** Bez parametrů; zachycený cubit a kPenTypeEchoPlus s hodnotou novopen_echo_plus.

**Výstup:** VoidCallback kontextu karty; neawaitovaný Future setPenType.

**Postup:** Předá kPenTypeEchoPlus do Cubitu. Není to historický prázdný disabled callback.

**Vedlejší účinky:** Nepřímá změna pen_type a následně vybraný vzhled/vysvětlivka; neprovádí načtení dávky.

**Chyby a omezení:** Výběr sám nedokládá klinickou nebo hardware validaci EchoPlus. Nemá catch zápisu ani modelové párování pera.

**Volající a vazby:** onTap druhé _PenOption ve _Step3Pen.

**Čas a souběh:** Synchronně zahájí async setter při interakci; žádné vlastní čekání na NFC.

**Příklady a kontrola:** [CASE-WIZARD-V1-20](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-20). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-e1352b34126fb789"></a>

## _Step3Pen.build.@builder:1.@onTap:3

`SYMBOL-e1352b34126fb789` · `callback` · řádky 575–575

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
()
```

**Účel:** Zvolí ruční zadávání bez vybraného typu pera.

**Vstupy:** Bez parametrů; cubit a pevné none.

**Výstup:** Void callback s ignorovaným Future setPenType.

**Postup:** cubit.setPenType('none'). Nevyvolává smazání PenConfig nebo dávky.

**Vedlejší účinky:** Místní typ a paměťový stav přes setter; dříve vytvořená pera touto funkcí nezanikají.

**Chyby a omezení:** Není kompletní odpojení zařízení nebo úklid již načtených dat. Případnou chybu zápisu callback neobsluhuje.

**Volající a vazby:** onTap třetí _PenOption Nemám pero / ruční zadávání.

**Čas a souběh:** Event pouze zahájí uložení; průvodce nemusí čekat před dalším krokem.

**Příklady a kontrola:** [CASE-WIZARD-V1-21](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-21). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-791cabf514425ec3"></a>

## _PenOption

`SYMBOL-791cabf514425ec3` · `class` · řádky 585–647

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
class _PenOption extends StatelessWidget
```

**Účel:** Opakovaně použitá karta jedné V1 volby pera.

**Vstupy:** Povinné title, subtitle, IconData icon, bool isSelected a VoidCallback onTap. Vlastní enabled je pevně true a není parametrem konstruktoru.

**Výstup:** Třídní deklarace _PenOption; sama nevrací runtime výsledek. Instanční konstruktor a jednotlivé metody mají své samostatné karty.

**Postup:** build vytvoří Card/ListTile, ikonu a vybraný vzhled; onTap předá callback. Zachovaný disabled badge je pro dnešní fixed enabled = true nedosažitelná větev.

**Vedlejší účinky:** Vlastní karta nic neukládá; při tap provede předaný callback její caller, kterým jsou zde settery penType.

**Chyby a omezení:** Nekontroluje pravdivost názvu/podpory pera ani výsledek NFC. Žádný současný caller nemůže konstruktoru předat enabled = false.

**Volající a vazby:** Tři instance v _Step3Pen pro novopen6, novopen_echo_plus a none.

**Čas a souběh:** Synchronní render; callback se nevyvolává vytvořením objektu nebo sestavením karty.

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-554099f0498ad4aa"></a>

## _PenOption.new

`SYMBOL-554099f0498ad4aa` · `constructor` · řádky 586–592

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
const _PenOption({ required this.title, required this.subtitle, required this.icon, required this.isSelected, required this.onTap, });
```

**Účel:** Nakonfiguruje instanci _PenOption pro její popsanou roli: Opakovaně použitá karta jedné V1 volby pera.

**Vstupy:** title: String — Zobrazený název varianty pera, bez potvrzení fyzického modelu.; subtitle: String — Doplňující popis varianty z aktuálního callera/lokalizace.; icon: IconData — Prezentační ikona pera, nikoli výsledek NFC.; isSelected: bool — Určuje barvu/elevation a check-circle, ne uloženou novou PenConfig.; onTap: VoidCallback — Předaná volba typu; při vytvoření karty se nevolá. Contextový návrat void neznamená čekání na Future zahájený uvnitř.

**Výstup:** Instance _PenOption. Konstruktor je const podle zdroje a negarantuje novou alokaci při každém použití.

**Postup:** Převezme title, subtitle, icon, isSelected, onTap do konfigurace widgetu; bez invokace případně předaného onTap.

**Vedlejší účinky:** Vlastní tělo nevolá aplikační storage/API. Vytváří konfiguraci nebo předává počáteční stav; následné efekty jsou v metodách této instance.

**Chyby a omezení:** Required/type kontrakt není validace věcného obsahu. Nekontroluje pravdivost názvu/podpory pera ani výsledek NFC. Žádný současný caller nemůže konstruktoru předat enabled = false.

**Volající a vazby:** Tři instance v _Step3Pen pro novopen6, novopen_echo_plus a none.

**Čas a souběh:** Synchronní konstrukce před build/lifecycle. Nevytváří automaticky State a nečeká na žádný callback.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `title`: `String` | povinný; nullable=false | Zobrazený název varianty pera, bez potvrzení fyzického modelu. Jednotka: text. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"Syntetická volba"` |
| `subtitle`: `String` | povinný; nullable=false | Doplňující popis varianty z aktuálního callera/lokalizace. Jednotka: text. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"Popis syntetické volby"` |
| `icon`: `IconData` | povinný; nullable=false | Prezentační ikona pera, nikoli výsledek NFC. Jednotka: UI konstanta. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický icon"` |
| `isSelected`: `bool` | povinný; nullable=false | Určuje barvu/elevation a check-circle, ne uloženou novou PenConfig. Jednotka: vizuální příznak. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `true` |
| `onTap`: `VoidCallback` | povinný; nullable=false | Předaná volba typu; při vytvoření karty se nevolá. Contextový návrat void neznamená čekání na Future zahájený uvnitř. Jednotka: callback bez parametrů. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický onTap"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-c2d5b9b7fbb2c929"></a>

## _PenOption.build

`SYMBOL-c2d5b9b7fbb2c929` · `method` · řádky 603–646

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
Widget build(BuildContext context);
```

**Účel:** Vykreslí jednotlivou pen kartu a předá její tap.

**Vstupy:** BuildContext pro Theme/l10n; title/subtitle/icon/isSelected/onTap a fixed enabled = true.

**Výstup:** Widget Opacity s Card/ListTile.

**Postup:** Opacity a badge mají enabled větev, ale současné pole je trvale true. Barva/elevation a check-circle závisí na isSelected; ListTile dostane onTap.

**Vedlejší účinky:** Jen vytvoření UI a vazby na předaný callback; nevolá jej při renderu.

**Chyby a omezení:** Disabled větev zůstává v těle, ale nynější konstruktor ji neumí zvolit. Výběr nevaliduje pero ani dávky; chyby případného následného callbacku tato metoda nezachytí.

**Volající a vazby:** Tři _PenOption instance z _Step3Pen.

**Čas a souběh:** Synchronně při build; funkce onTap běží až při interakci.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `context`: `BuildContext` | povinný; nullable=false | Kontext sestavení; konkrétní Theme/l10n/Bloc požadavky jsou popsány ve vstupní a algoritmické ose. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický kontext odpovídajícího widgetu"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-e4b0ab61ec62e641"></a>

## _Step4Sensor

`SYMBOL-e4b0ab61ec62e641` · `class` · řádky 651–714

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
class _Step4Sensor extends StatelessWidget
```

**Účel:** Zobrazí omezený výběr senzoru zachované V1 varianty.

**Vstupy:** Bez vlastních polí; sensorType ze state a lokalizované texty.

**Výstup:** Třídní deklarace _Step4Sensor; sama nevrací runtime výsledek. Instanční konstruktor a jednotlivé metody mají své samostatné karty.

**Postup:** Volitelné Libre2Plus a none; Libre3 a DexcomG7 jsou enabled = false, isSelected = false a dodané no-op callbacks. Vybraná možnost mění jen sensorType.

**Vedlejší účinky:** build nevytváří CGM připojení; aktivní tap předá výběr ukládajícímu setteru.

**Chyby a omezení:** Disabled dlaždice není tvrzení o dostupnosti senzoru v celé dnešní aplikaci. Dříve načtený jiný sensorType může zůstat zachovaný, aniž má tato stránka označenou volbu.

**Volající a vazby:** Čtvrté dítě PageView V1; není to širší CgmSourceStep V2.

**Čas a souběh:** Synchronní UI. Další může přejít na LLU krok i při none; seznam kroků se tu podle senzoru nemění.

**Příklady a kontrola:** [CASE-WIZARD-V1-22](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-22). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-13b89729ccbb4bff"></a>

## _Step4Sensor.new

`SYMBOL-13b89729ccbb4bff` · `constructor` · řádky 652–652

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
const _Step4Sensor();
```

**Účel:** Nakonfiguruje instanci _Step4Sensor pro její popsanou roli: Zobrazí omezený výběr senzoru zachované V1 varianty.

**Vstupy:** Bez explicitních parametrů; žádná vlastní konfigurace.

**Výstup:** Instance _Step4Sensor. Konstruktor je const podle zdroje a negarantuje novou alokaci při každém použití.

**Postup:** Převezme žádné vlastní argumenty do konfigurace widgetu; bez invokace případně předaného onTap.

**Vedlejší účinky:** Vlastní tělo nevolá aplikační storage/API. Vytváří konfiguraci nebo předává počáteční stav; následné efekty jsou v metodách této instance.

**Chyby a omezení:** Required/type kontrakt není validace věcného obsahu. Disabled dlaždice není tvrzení o dostupnosti senzoru v celé dnešní aplikaci. Dříve načtený jiný sensorType může zůstat zachovaný, aniž má tato stránka označenou volbu.

**Volající a vazby:** Čtvrté dítě PageView V1; není to širší CgmSourceStep V2.

**Čas a souběh:** Synchronní konstrukce před build/lifecycle. Nevytváří automaticky State a nečeká na žádný callback.

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-9f3b8e9a23598e55"></a>

## _Step4Sensor.build

`SYMBOL-9f3b8e9a23598e55` · `method` · řádky 654–713

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
Widget build(BuildContext context);
```

**Účel:** Připraví viditelné V1 možnosti senzoru a jejich enable stav.

**Vstupy:** BuildContext pro l10n/theme a BlocBuilder pro sensorType.

**Výstup:** Widget BlocBuilder s Padding/Column v callbacku.

**Postup:** Libre2Plus aktivní s libre2, Libre3 a DexcomG7 disabled/isSelected = false s prázdným callbackem, žádný senzor aktivní s none. Suffix Libre používá dnešní lokalizaci cloud/internet, nikoli starý BLE komentář.

**Vedlejší účinky:** Samotné sestavení nevyvolá login/poller, nečte zařízení a nemění stored sensorType.

**Chyby a omezení:** Tato omezená nabídka není stav celého produktu. Metoda neschová následující LLU krok při none a nevynucuje připojení před Další.

**Volající a vazby:** Čtvrté dítě v1 PageView; samostatný CgmSourceStep patří V2.

**Čas a souběh:** Synchronní render, pozdější výběr ukládá Cubit a jeho Future zde neawaituje build.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `context`: `BuildContext` | povinný; nullable=false | Kontext sestavení; konkrétní Theme/l10n/Bloc požadavky jsou popsány ve vstupní a algoritmické ose. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický kontext odpovídajícího widgetu"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-22](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-22). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-1a7e90ef91412cbc"></a>

## _Step4Sensor.build.@builder:1

`SYMBOL-1a7e90ef91412cbc` · `callback` · řádky 660–711

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
(context, state)
```

**Účel:** Sestaví omezené v1 senzorové možnosti pro předaný stav.

**Vstupy:** BuildContext context, WizardState state a zachycené l10n/theme; Cubit z context.read.

**Výstup:** Padding s Column čtyř _SensorOption.

**Postup:** Libre2Plus porovnává libre2 a none porovnává none. Libre3 a DexcomG7 dostanou isSelected = false, enabled = false a prázdné callbacky, bez ohledu na dříve načtený jiný typ.

**Vedlejší účinky:** Žádné automatické připojení nebo zápis při renderu; dvě aktivní akce míří pouze na setSensorType.

**Chyby a omezení:** Není to úplný katalog dnešních CGM podporovaných jinde. Zdejší seznam ani jeho vzhled neověřují připojení nebo oprávnění.

**Volající a vazby:** BlocBuilder.builder v _Step4Sensor.build.

**Čas a souběh:** Synchronní render; seznam šesti stran PageView tímto není upravován.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `context`: `BuildContext` | povinný; nullable=false | Context dodaný frameworkovým callbackem. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický widgetový kontext"` |
| `state`: `WizardState` | povinný; nullable=false | Immutable snapshot dodaný Bloc callbackem; konkrétní čtená pole viz význam. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický WizardState"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-22](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-22). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-1d1e7f0d471a9b60"></a>

## _Step4Sensor.build.@builder:1.@onTap:1

`SYMBOL-1d1e7f0d471a9b60` · `callback` · řádky 684–684

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
()
```

**Účel:** Zvolí místní typ Libre2 pro aktivní Libre2Plus kartu.

**Vstupy:** Bez parametrů; zachycený cubit a pevný libre2.

**Výstup:** Kontextový VoidCallback s neawaitovaným Future setSensorType.

**Postup:** Předá libre2 do Cubitu. Nevolá LLU connect nebo Bluetooth operaci.

**Vedlejší účinky:** Nepřímý zápis sensor_type a změna stavu; může změnit vybraný vzhled.

**Chyby a omezení:** Nevyplní cloudové údaje a nezaručí příjem měření. Zastaralý BLE komentář není popisem této akce; dnešní text nabídky odkazuje na internetový LLU.

**Volající a vazby:** onTap aktivní první _SensorOption stránky V1.

**Čas a souběh:** Zahájí async setter při tap, bez čekání na fyzický senzor.

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-80ef9dbf23c36cb0"></a>

## _Step4Sensor.build.@builder:1.@onTap:2

`SYMBOL-80ef9dbf23c36cb0` · `callback` · řádky 691–691

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
()
```

**Účel:** Zachová povinný placeholder callback neaktivní karty Libre3.

**Vstupy:** Bez parametrů i zachycených hodnot; tělo je prázdné.

**Výstup:** void; žádná návratová data nebo Future.

**Postup:** Prázdný blok (). V aktuálním calleru je enabled = false, takže _SensorOption jej ani nepředá ListTile.onTap.

**Vedlejší účinky:** Žádný zápis, změna sensorType, login nebo navigace.

**Chyby a omezení:** Přítomnost raw callbacku není dosažitelná podporovaná akce Libre3 na této stránce. Neznamená nepodporu Libre3 v celé aplikaci.

**Volající a vazby:** Předán druhé _SensorOption jako onTap, ale její současná disabled větev drží ListTile.onTap null.

**Čas a souběh:** Synchronní no-op i při hypotetickém přímém zavolání; v běžné známé UI vazbě se nespouští.

**Příklady a kontrola:** [CASE-WIZARD-V1-22](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-22). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-28629a450172ca24"></a>

## _Step4Sensor.build.@builder:1.@onTap:3

`SYMBOL-28629a450172ca24` · `callback` · řádky 699–699

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
()
```

**Účel:** Je no-op placeholder pro neaktivní DexcomG7 položku V1.

**Vstupy:** Bez parametrů a bez capture Cubitu; prázdné tělo.

**Výstup:** void bez výsledku či potvrzení.

**Postup:** Prázdný blok; enabled = false v _SensorOption odpojí tap handler od ListTile.

**Vedlejší účinky:** Nedělá nic s Dexcom účtem, lokálním source type nebo měřením.

**Chyby a omezení:** Nelze jej vydávat za připojení Dexcom. Zdejší historická nabídka je oddělená od dnešní aktivní V2 a senzorových stránek.

**Volající a vazby:** onTap třetí _SensorOption, momentálně nepřipojený k uživatelskému tapu kvůli disabled stavu.

**Čas a souběh:** Synchronní prázdný callback; žádná odložená práce.

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-34192b1c23b6aa61"></a>

## _Step4Sensor.build.@builder:1.@onTap:4

`SYMBOL-34192b1c23b6aa61` · `callback` · řádky 706–706

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
()
```

**Účel:** Zvolí none jako místní senzorový typ.

**Vstupy:** Bez parametrů; zachycený cubit a pevné none.

**Výstup:** Void callback kontextu karty s ignorovaným Future setSensorType.

**Postup:** cubit.setSensorType('none'); žádná další službová akce.

**Vedlejší účinky:** Nepřímo uloží sensor_type a změní state. Nesmaže dřívější CGM data ani existující připojení.

**Chyby a omezení:** Tato volba není skutečné odpojení polleru nebo serverové zálohy a neskryje následující LLU stránku V1.

**Volající a vazby:** onTap čtvrté aktivní _SensorOption Nemám senzor.

**Čas a souběh:** Zahájí zápis při tap; může zůstat nezávislý na jiné už běžící CGM činnosti.

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-c51c2e54e87f9720"></a>

## _SensorOption

`SYMBOL-c51c2e54e87f9720` · `class` · řádky 716–775

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
class _SensorOption extends StatelessWidget
```

**Účel:** Karta senzoru s explicitně vypínatelným tapem.

**Vstupy:** Povinné title, subtitle, isSelected a VoidCallback onTap; enabled má defaulttrue.

**Výstup:** Třídní deklarace _SensorOption; sama nevrací runtime výsledek. Instanční konstruktor a jednotlivé metody mají své samostatné karty.

**Postup:** build řídí opacity a badge podle enabled, vybraný vzhled podle isSelected; ListTile.onTap je při disabled null, jinak předaný callback.

**Vedlejší účinky:** Pouze prezentace/forwarding. Ani disabled dodaný callback se při build nevykoná.

**Chyby a omezení:** Nekontroluje existenci nebo oprávnění fyzického senzoru. Dosažitelný disabled stav je UI vlastnost, nikoli potvrzená chyba serveru nebo OS.

**Volající a vazby:** Čtyři karty _Step4Sensor.

**Čas a souběh:** Synchronní výběr vzhledu; žádná periodická kontrola nebo online načítání.

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-46178329519eecaf"></a>

## _SensorOption.new

`SYMBOL-46178329519eecaf` · `constructor` · řádky 717–723

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
const _SensorOption({ required this.title, required this.subtitle, required this.isSelected, required this.onTap, this.enabled = true, });
```

**Účel:** Nakonfiguruje instanci _SensorOption pro její popsanou roli: Karta senzoru s explicitně vypínatelným tapem.

**Vstupy:** title: String — Název jedné omezené nabídky senzoru V1.; subtitle: String — Popis připojení nebo Brzy k dispozici; zobrazení samo nezjišťuje online stav.; isSelected: bool — Vybraný vzhled; disabled Libre3/G7 dostávají v současném calleru vždy false.; onTap: VoidCallback — Požadovaný callback karty; při enabled = false se předání na ListTile nahradí null.; enabled: bool — Na rozdíl od _PenOption jde o skutečný parametr: false zeslabí kartu, přidá badge a odebere tap.

**Výstup:** Instance _SensorOption. Konstruktor je const podle zdroje a negarantuje novou alokaci při každém použití.

**Postup:** Převezme title, subtitle, isSelected, onTap, enabled do konfigurace widgetu; bez invokace případně předaného onTap.

**Vedlejší účinky:** Vlastní tělo nevolá aplikační storage/API. Vytváří konfiguraci nebo předává počáteční stav; následné efekty jsou v metodách této instance.

**Chyby a omezení:** Required/type kontrakt není validace věcného obsahu. Nekontroluje existenci nebo oprávnění fyzického senzoru. Dosažitelný disabled stav je UI vlastnost, nikoli potvrzená chyba serveru nebo OS.

**Volající a vazby:** Čtyři karty _Step4Sensor.

**Čas a souběh:** Synchronní konstrukce před build/lifecycle. Nevytváří automaticky State a nečeká na žádný callback.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `title`: `String` | povinný; nullable=false | Název jedné omezené nabídky senzoru V1. Jednotka: text. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"Syntetická volba"` |
| `subtitle`: `String` | povinný; nullable=false | Popis připojení nebo Brzy k dispozici; zobrazení samo nezjišťuje online stav. Jednotka: text. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"Popis syntetické volby"` |
| `isSelected`: `bool` | povinný; nullable=false | Vybraný vzhled; disabled Libre3/G7 dostávají v současném calleru vždy false. Jednotka: vizuální příznak. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `true` |
| `onTap`: `VoidCallback` | povinný; nullable=false | Požadovaný callback karty; při enabledfalse se předání na ListTile nahradí null. Jednotka: callback bez parametrů. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický onTap"` |
| `enabled`: `bool` | nepovinný; default true; nullable=false | Na rozdíl od _PenOption jde o skutečný parametr: false zeslabí kartu, přidá badge a odebere tap. Jednotka: příznak. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `false` |

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-66a3257a94cbabf6"></a>

## _SensorOption.build

`SYMBOL-66a3257a94cbabf6` · `method` · řádky 731–774

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
Widget build(BuildContext context);
```

**Účel:** Vykreslí jednu senzorovou kartu v aktivní nebo vypnuté podobě.

**Vstupy:** BuildContext pro Theme/l10n a pět konstruktorových voleb včetně enableddefaulttrue a required onTap.

**Výstup:** Widget Opacity s Card/ListTile a případným Brzy k dispozici badge.

**Postup:** enabled = false dává opacity 0.5 a onTap:null; jinak předá onTap. isSelected nezávisle volí primaryContainer/elevation2 a check-circle.

**Vedlejší účinky:** Pouze UI. Dodaný no-op callback disabled položek není při build zavolán ani při běžném tapu připojen přes ListTile.

**Chyby a omezení:** Neprovádí automatické připojení ani dotaz na dostupnost senzoru. Text a enabled jsou vstupy callera, ne nový online test.

**Volající a vazby:** Čtyři _SensorOption instance z _Step4Sensor.

**Čas a souběh:** Synchronní stavba; bez vlastní async práce, časovače nebo persistovaného stavu.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `context`: `BuildContext` | povinný; nullable=false | Kontext sestavení; konkrétní Theme/l10n/Bloc požadavky jsou popsány ve vstupní a algoritmické ose. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický kontext odpovídajícího widgetu"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-ab46966df7304e58"></a>

## _InfoCard

`SYMBOL-ab46966df7304e58` · `class` · řádky 779–813

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
class _InfoCard extends StatelessWidget
```

**Účel:** Zobrazí pomocné vysvětlení zvolené varianty pera.

**Vstupy:** Povinný String text; obsah je textový vstup callera, nikoli zde sestavovaná odborná rada.

**Výstup:** Třídní deklarace _InfoCard; sama nevrací runtime výsledek. Instanční konstruktor a jednotlivé metody mají své samostatné karty.

**Postup:** build sestaví terciární Card s informační ikonou a Expanded Text.

**Vedlejší účinky:** Žádný vlastní zápis, síť, navigace nebo callback.

**Chyby a omezení:** Nenese tlačítko ani stav potvrzeného přečtení. Zobrazená věta není ověření provedeného skenu, dávky nebo odborného souhlasu.

**Volající a vazby:** _Step3Pen při zvoleném NovoPen6 nebo EchoPlus.

**Čas a souběh:** Synchronní vykreslení; při změně volby může být karta odstraněna bez rušení dřívějších zápisů.

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-d62156c463e23cc6"></a>

## _InfoCard.new

`SYMBOL-d62156c463e23cc6` · `constructor` · řádky 780–780

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
const _InfoCard({required this.text});
```

**Účel:** Nakonfiguruje instanci _InfoCard pro její popsanou roli: Zobrazí pomocné vysvětlení zvolené varianty pera.

**Vstupy:** text: String — Doslovný zobrazovaný informační obsah; nemá callback potvrzení ani perzistovaný flag přečtení.

**Výstup:** Instance _InfoCard. Konstruktor je const podle zdroje a negarantuje novou alokaci při každém použití.

**Postup:** Převezme text do konfigurace widgetu; bez invokace případně předaného onTap.

**Vedlejší účinky:** Vlastní tělo nevolá aplikační storage/API. Vytváří konfiguraci nebo předává počáteční stav; následné efekty jsou v metodách této instance.

**Chyby a omezení:** Required/type kontrakt není validace věcného obsahu. Nenese tlačítko ani stav potvrzeného přečtení. Zobrazená věta není ověření provedeného skenu, dávky nebo odborného souhlasu.

**Volající a vazby:** _Step3Pen při zvoleném NovoPen6 nebo EchoPlus.

**Čas a souběh:** Synchronní konstrukce před build/lifecycle. Nevytváří automaticky State a nečeká na žádný callback.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `text`: `String` | povinný; nullable=false | Doslovný zobrazovaný informační obsah; nemá callback potvrzení ani perzistovaný flag přečtení. Jednotka: text. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"Syntetická informace"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-5b79f3965f5e829c"></a>

## _InfoCard.build

`SYMBOL-5b79f3965f5e829c` · `method` · řádky 784–812

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
Widget build(BuildContext context);
```

**Účel:** Vytvoří vysvětlující informační kartu bez akce.

**Vstupy:** BuildContext pro Theme a povinné text pole widgetu.

**Výstup:** Widget Card s Padding/Row, info ikonou a Expanded Text.

**Postup:** Použije tertiaryContainer a onTertiaryContainer, zobrazí dodaný text bez formulářového pole nebo callbacku.

**Vedlejší účinky:** Žádný vlastní emit, zápis, navigace nebo API požadavek.

**Chyby a omezení:** Není to potvrzení přečtení, sken nebo ověření textu. Obsah a jeho aktuální platnost určují přiřazené lokalizace/callery.

**Volající a vazby:** Podmíněné informační karty _Step3Pen pro dvě chytrá pera.

**Čas a souběh:** Synchronní prezentace při build; nezakládá pozadí ani následnou úlohu.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `context`: `BuildContext` | povinný; nullable=false | Kontext sestavení; konkrétní Theme/l10n/Bloc požadavky jsou popsány ve vstupní a algoritmické ose. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický kontext odpovídajícího widgetu"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-d028ba29faffae7f"></a>

## _Step5Llu

`SYMBOL-d028ba29faffae7f` · `class` · řádky 817–822

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
class _Step5Llu extends StatefulWidget
```

**Účel:** Stateful vstup do LLU formuláře páté V1 stránky.

**Vstupy:** Bez constructor parametrů; sdílený Cubit/State je nadřazenou závislostí.

**Výstup:** Třídní deklarace _Step5Llu; sama nevrací runtime výsledek. Instanční konstruktor a jednotlivé metody mají své samostatné karty.

**Postup:** createState vytvoří _Step5LluState s email/password controllery; vlastní formulář a dialog vazby řeší State.

**Vedlejší účinky:** Const konstrukce ani deklarace sama neprovádí login nebo čtení hesla z úložiště.

**Chyby a omezení:** Nejde o souhlasový nebo zdrojový krok V2. Krok existuje i při sensorType none; obal sám žádný takový guard neobsahuje.

**Volající a vazby:** Páté dítě PageView V1.

**Čas a souběh:** State a controllery jsou vázané na přítomnost widgetu; login Future má vlastní odlišný životní cyklus.

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-3c52732c7d13d4b1"></a>

## _Step5Llu.new

`SYMBOL-3c52732c7d13d4b1` · `constructor` · řádky 818–818

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
const _Step5Llu();
```

**Účel:** Nakonfiguruje instanci _Step5Llu pro její popsanou roli: Stateful vstup do LLU formuláře páté V1 stránky.

**Vstupy:** Bez explicitních parametrů; žádná vlastní konfigurace.

**Výstup:** Instance _Step5Llu. Konstruktor je const podle zdroje a negarantuje novou alokaci při každém použití.

**Postup:** Převezme žádné vlastní argumenty do konfigurace widgetu; bez invokace případně předaného onTap.

**Vedlejší účinky:** Vlastní tělo nevolá aplikační storage/API. Vytváří konfiguraci nebo předává počáteční stav; následné efekty jsou v metodách této instance.

**Chyby a omezení:** Required/type kontrakt není validace věcného obsahu. Nejde o souhlasový nebo zdrojový krok V2. Krok existuje i při sensorType none; obal sám žádný takový guard neobsahuje.

**Volající a vazby:** Páté dítě PageView V1.

**Čas a souběh:** Synchronní konstrukce před build/lifecycle. Nevytváří automaticky State a nečeká na žádný callback.

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-5a79cdc5d07a8750"></a>

## _Step5Llu.createState

`SYMBOL-5a79cdc5d07a8750` · `method` · řádky 820–821

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
State<_Step5Llu> createState();
```

**Účel:** Vytvoří lokální State pro e-mailový a heslový formulář.

**Vstupy:** Bez explicitních parametrů; vazba na _Step5Llu přes Flutter.

**Výstup:** Nový _Step5LluState jako `State<_Step5Llu>`.

**Postup:** Pouze instanciace State; dva controllery vzniknou až v jeho initState.

**Vedlejší účinky:** Lokální alokace, bez načtení hesla, loginu nebo storage.

**Chyby a omezení:** Nevyplní automaticky účet a neřeší souhlas/aktivaci CGM. Nelze ji vydávat za připojovací akci.

**Volající a vazby:** Flutter lifecycle pro páté dítě v1 PageView.

**Čas a souběh:** Synchronně před initState a prvním build této State instance.

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-99599288b8655155"></a>

## _Step5LluState

`SYMBOL-99599288b8655155` · `class` · řádky 824–969

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
class _Step5LluState extends State<_Step5Llu>
```

**Účel:** Vlastní textové controllery, jednorázové předvyplnění e-mailu a připojovací ovládání V1.

**Vstupy:** Late final email/password controllery a bool _initialized=false; Cubit/State, lokalizace, theme a BuildContext.

**Výstup:** Třídní deklarace _Step5LluState; sama nevrací runtime výsledek. Instanční konstruktor a jednotlivé metody mají své samostatné karty.

**Postup:** initState vytvoří controllery; první builder zkopíruje email ze state a označí initialized. Textová pole volají paměťové settery; přihlášení dodá mounted chooser a ukáže stav. dispose controllery uvolní.

**Vedlejší účinky:** Místní controller text a initialized jsou vlastní UI účinky. Login, uložení údajů a historie patří volanému Cubitu/službě.

**Chyby a omezení:** Jednorázový email se po pozdějším loadExisting automaticky znovu nevyplní; heslo se z úložiště nenačítá. Vlastní email pattern validace ani obecný try/finally login tlačítka zde nejsou.

**Volající a vazby:** _Step5Llu.createState a Flutter/BlocBuilder lifecycle.

**Čas a souběh:** Controllery žijí po dobu State. Tlačítko je blokováno při loggingIn; chooser ověřuje mounted až při svém zavolání.

**Příklady a kontrola:** [CASE-WIZARD-V1-25](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-25). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-e18870d4fe60af99"></a>

## _Step5LluState.initState

`SYMBOL-e18870d4fe60af99` · `method` · řádky 829–834

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
void initState();
```

**Účel:** Připraví prázdné controllery textových polí LLU.

**Vstupy:** Bez parametrů; late final _emailController/_passwordController, field _initialized je již false.

**Výstup:** void po super.initState a dvou přiřazeních controllerů.

**Postup:** super.initState; TextEditingController() pro email a pro password. E-mail ze state kopíruje až první builder.

**Vedlejší účinky:** Jen dva místní UI objekty; heslo z secure storage se nečte.

**Chyby a omezení:** Není načtení existujícího připojení nebo ověření přihlašovacích údajů. Předpokládá standardní lifecycle jedné State instance.

**Volající a vazby:** Flutter pro _Step5LluState.

**Čas a souběh:** Synchronně jednou před build; uvolnění obou objektů provede dispose.

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-3937f04ca6152df2"></a>

## _Step5LluState.dispose

`SYMBOL-3937f04ca6152df2` · `method` · řádky 836–841

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
void dispose();
```

**Účel:** Uvolní oba textové controllery LLU formuláře.

**Vstupy:** Bez parametrů; controllery dříve vytvořené initState.

**Výstup:** void po obou dispose a super.dispose.

**Postup:** Volá emailController.dispose, passwordController.dispose a následně super.dispose.

**Vedlejší účinky:** Úklid UI prostředků. Nevymaže uložené LLU údaje, neodpojí relaci a nezastaví poller.

**Chyby a omezení:** Neruší obecně již běžící Cubit Future. Dialog callback zvlášť kontroluje mounted až při volání; jiné pozdní emit mohou mít vlastní omezení.

**Volající a vazby:** Flutter při zániku této State instance, ne explicitní tlačítko Odpojit.

**Čas a souběh:** Synchronní cleanup bez čekání na login, historii nebo síť.

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-01007e5174190d05"></a>

## _Step5LluState.build

`SYMBOL-01007e5174190d05` · `method` · řádky 843–968

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
Widget build(BuildContext context);
```

**Účel:** Připraví připojovací formulář, jeho chooser a zobrazení LLU stavu.

**Vstupy:** BuildContext pro l10n/theme/BlocBuilder; state.lluEmail/status/error, dva controllery a _initialized.

**Výstup:** Widget BlocBuilder, jehož callback vrátí SingleChildScrollView.

**Postup:** Callback jednorázově vyplní email controller ze state, zobrazí cloudový popis a varování, dvě TextField s přímými paměťovými settery, login tlačítko disabled při loggingIn a čtyřstavový indikátor. Chooser vrací null při unmounted, jinak standardní dialog.

**Vedlejší účinky:** Registrace callbacků; builder může změnit controller text a initialized. Login/storage efekty vznikají až přes Cubit. Heslo je v poli obscureText.

**Chyby a omezení:** Nemá email pattern validátor ani vlastní try/finally loginu. Jednorázový email nesleduje pozdější změnu state automaticky. Text Přeskočit — nastavit později je zde jen Text, nikoli další tlačítko nebo samostatný handler.

**Volající a vazby:** Flutter páté stránky V1 a přestavby BlocBuilder při změně WizardState.

**Čas a souběh:** Synchronní build; během loginu mění jen zobrazený enable/spinner. Dialog a síť patří pozdějším async callbackům.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `context`: `BuildContext` | povinný; nullable=false | Kontext sestavení; konkrétní Theme/l10n/Bloc požadavky jsou popsány ve vstupní a algoritmické ose. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický kontext odpovídajícího widgetu"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-25](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-25). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-86996386674ffd85"></a>

## _Step5LluState.build.@builder:1

`SYMBOL-86996386674ffd85` · `callback` · řádky 849–966

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
(context, state)
```

**Účel:** Vykreslí formulář z aktuálního LLU stavu a jednorázově předvyplní e-mail.

**Vstupy:** BuildContext context a WizardState state; zachycené l10n/theme, this controllery/initialized. Cubit získá context.read.

**Výstup:** SingleChildScrollView s varováním, textovými poli, login tlačítkem a _LluStatusIndicator.

**Postup:** Pokud !initialized, controller.email.text=state.lluEmail a initialized = true; heslo nedoplní. TextField onChanged jsou přímé paměťové settery. Při loggingIn je login disabled; jinak callback s chooserem. Skip věta je Text, ne tlačítko.

**Vedlejší účinky:** Mění pouze místní controller/initialized a registruje akce. Připojení a persistence začínají až tlačítkovým callbackem/Cubitem.

**Chyby a omezení:** Pozdější změny emailu v state controller automaticky nezrcadlí. Formulář sám neověřuje email pattern a nemá finally pro každou login výjimku.

**Volající a vazby:** BlocBuilder.builder ve _Step5LluState.build.

**Čas a souběh:** Synchronní render; jednorázové předvyplnění po dobu této State instance. V době asynchronního load se může zafixovat dosavadní email.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `context`: `BuildContext` | povinný; nullable=false | Context dodaný frameworkovým callbackem. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický widgetový kontext"` |
| `state`: `WizardState` | povinný; nullable=false | Immutable snapshot dodaný Bloc callbackem; konkrétní čtená pole viz význam. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický WizardState"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-25](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-25). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-411554941053112a"></a>

## _Step5LluState.build.@builder:1.@callback:1

`SYMBOL-411554941053112a` · `callback` · řádky 930–939

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
()
```

**Účel:** Zahájí LLU login a předá UI chooser sledované osoby.

**Vstupy:** Bez formálních parametrů; uzavírá cubit a builder context potřebný pro dialog.

**Výstup:** Kontextový onPressed void; výraz volá `Future<void>` lluLogin, framework jej zde neawaituje.

**Postup:** Předá do lluLogin pojmenovaný choosePatient callback. Ten kontroluje mounted a jinak vrací Future dialogu s patients/notFound.

**Vedlejší účinky:** Nepřímo cloudový pokus, případný dialog, stav UI a podmíněné uložení údajů/historie podle Cubitu.

**Chyby a omezení:** Tlačítko je disabled pouze pro loggingIn stav. Tato closure nemá vlastní try/catch, email validátor ani odpojovací logiku; budoucí chyby se zde nemění na Snackbar.

**Volající a vazby:** FilledButton.icon.onPressed v LLU kroku V1 při stavu mimo loggingIn.

**Čas a souběh:** Zahájí asynchronní tok při kliknutí; čekání na síť/dialog/history řídí Cubit, ne tento expression callback.

**Příklady a kontrola:** [CASE-WIZARD-V1-25](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-25). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-0de02620f40e5f3d"></a>

## _Step5LluState.build.@builder:1.@callback:1.@choosePatient:1

`SYMBOL-0de02620f40e5f3d` · `callback` · řádky 931–938

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
(patients, notFound)
```

**Účel:** Zprostředkuje výběr jedné osoby z výsledku LLU.

**Vstupy:** `List<LluPatientOption>` patients a bool notFound; zachycený BuildContext z builderu.

**Výstup:** `Future<String?>`: null při unmounted nebo zrušení dialogu, jinak vybrané patientId.

**Postup:** Nejprve context.mounted; při false return null. Jinak return showLluPatientChoiceDialog(context,patients,notFound:notFound). Dialog vyžaduje vybranou položku pro Sledovat a umožňuje Zrušit.

**Vedlejší účinky:** Otevření UI dialogu; sama nepíše přihlašovací údaje, nepřipojuje poller a nevolá server.

**Chyby a omezení:** Mounted kontrola je před zobrazením, ne obecná generační kontrola celého připojení. Zrušení je null, nikoli prázdná identita nebo důkaz nulových účinků dřívějšího cloudového pokusu.

**Volající a vazby:** WizardCubit.lluLogin while(needsPatientChoice) přes předanou WizardLluPatientChooser.

**Čas a souběh:** Async návrat čeká na rozhodnutí dialogu; při notFound může caller celý výběr opakovat bez zdejšího limitu.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `patients`: `List<LluPatientOption>` | povinný; nullable=false | Nabídka sledovaných osob z výsledku LLU, zde pouze předaná dialogu. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetická seznamová nabídka"` |
| `notFound`: `bool` | povinný; nullable=false | True znamená, že původně zvolená osoba nebyla nalezena; předáno dialogu. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `false` |

**Příklady a kontrola:** [CASE-WIZARD-V1-25](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-25). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-6ce502bdd6ae6bce"></a>

## _LluStatusIndicator

`SYMBOL-6ce502bdd6ae6bce` · `class` · řádky 971–1059

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
class _LluStatusIndicator extends StatelessWidget
```

**Účel:** Převede čtyři LLU stavy na text, ikonu a případné vysvětlení chyby.

**Vstupy:** Povinný LluLoginStatus status a String error; pro překlad vybraných kódů také AppLocalizations.

**Výstup:** Třídní deklarace _LluStatusIndicator; sama nevrací runtime výsledek. Instanční konstruktor a jednotlivé metody mají své samostatné karty.

**Postup:** notLoggedIn/loggingIn/loggedIn/error mají různé widgety. Error neprázdný missingCredentials/accountChanged nahradí lokalizací, jinak použije původní řetězec.

**Vedlejší účinky:** Pouze zobrazení. Neopakuje login, neposílá údaje a neověřuje serverovou zálohu.

**Chyby a omezení:** LoggedIn je stav předaný Cubitem, nikoli potvrzení dokončené historie, čerstvé glykémie nebo doručeného serverového push. Neznámý kód se může ukázat doslova.

**Volající a vazby:** _Step5LluState builder jako souhrn status/error.

**Čas a souběh:** Synchronní přepočet při předání nových vstupů; spinner je vizuální prvek, ne vlastní timer nebo poller.

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-66eef8053c7fe52c"></a>

## _LluStatusIndicator.new

`SYMBOL-66eef8053c7fe52c` · `constructor` · řádky 972–972

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
const _LluStatusIndicator({required this.status, required this.error});
```

**Účel:** Nakonfiguruje instanci _LluStatusIndicator pro její popsanou roli: Převede čtyři LLU stavy na text, ikonu a případné vysvětlení chyby.

**Vstupy:** status: LluLoginStatus — Jeden ze čtyř sdílených LLU stavů; není výsledek zde nově provedeného online ověření.; error: String — Prázdná hodnota skryje detail chyby; dva známé kódy se lokalizují, jiný řetězec se vypíše.

**Výstup:** Instance _LluStatusIndicator. Konstruktor je const podle zdroje a negarantuje novou alokaci při každém použití.

**Postup:** Převezme status, error do konfigurace widgetu; bez invokace případně předaného onTap.

**Vedlejší účinky:** Vlastní tělo nevolá aplikační storage/API. Vytváří konfiguraci nebo předává počáteční stav; následné efekty jsou v metodách této instance.

**Chyby a omezení:** Required/type kontrakt není validace věcného obsahu. LoggedIn je stav předaný Cubitem, nikoli potvrzení dokončené historie, čerstvé glykémie nebo doručeného serverového push. Neznámý kód se může ukázat doslova.

**Volající a vazby:** _Step5LluState builder jako souhrn status/error.

**Čas a souběh:** Synchronní konstrukce před build/lifecycle. Nevytváří automaticky State a nečeká na žádný callback.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `status`: `LluLoginStatus` | povinný; nullable=false | Jeden ze čtyř sdílených LLU stavů; není výsledek zde nově provedeného online ověření. Jednotka: enum. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický status"` |
| `error`: `String` | povinný; nullable=false | Prázdná hodnota skryje detail chyby; dva známé kódy se lokalizují, jiný řetězec se vypíše. Jednotka: chybový text/kód. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"Syntetická chyba"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-f14011d1d55dac6f"></a>

## _LluStatusIndicator.build

`SYMBOL-f14011d1d55dac6f` · `method` · řádky 977–1058

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
Widget build(BuildContext context);
```

**Účel:** Zobrazí stav LLU bez nové autentizace nebo síťové kontroly.

**Vstupy:** BuildContext pro l10n/theme a konstruktorové LluLoginStatus status/String error.

**Výstup:** Widget Row pro nepřihlášen/přihlašuji/přihlášen, Column pro chybu.

**Postup:** Switch přes čtyři enum hodnoty. U chyby ukáže obecný neúspěch a pro neprázdný error lokalizuje dva známé kódy, jinak vypíše původní text.

**Vedlejší účinky:** Pouze text, ikony a spinner. Nemění Cubit, uložené údaje ani připojení.

**Chyby a omezení:** Indikátor neověřuje čerstvá data, dokončenou historii nebo serverError. Prázdný error ponechá jen obecný nadpis chyby; neznámý kód se ukáže doslova.

**Volající a vazby:** _Step5LluState builder předává právě svůj state.lluStatus a state.lluError.

**Čas a souběh:** Synchronní převod vstupů na UI při přestavbě; spinner nezakládá vlastní úlohu.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `context`: `BuildContext` | povinný; nullable=false | Kontext sestavení; konkrétní Theme/l10n/Bloc požadavky jsou popsány ve vstupní a algoritmické ose. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický kontext odpovídajícího widgetu"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-6a5457048766ac5d"></a>

## _Step6Done

`SYMBOL-6a5457048766ac5d` · `class` · řádky 1076–1110

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
class _Step6Done extends StatelessWidget
```

**Účel:** Zobrazuje závěrečný statický text V1 před skutečným dokončovacím kliknutím.

**Vstupy:** Bez vlastních polí a bez načítání Cubitu; potřebuje pouze lokalizaci a theme.

**Výstup:** Třídní deklarace _Step6Done; sama nevrací runtime výsledek. Instanční konstruktor a jednotlivé metody mají své samostatné karty.

**Postup:** build vrátí potvrzovací ikonu, wizardDoneTitle a wizardDoneSubtitle. Tlačítko Hotovo je odděleně ve _BottomBar.

**Vedlejší účinky:** Sama neukládá completed flag, alarmy, profil ani neprovádí sync.

**Chyby a omezení:** Text Vše je nastaveno je již na této stránce před kliknutím Hotovo. Není důkazem úspěšné persistence, připojení nebo oprávnění.

**Volající a vazby:** Šesté a poslední dítě starého PageView při indexu 5.

**Čas a souběh:** Synchronní statická prezentace; přechod na tuto stránku není volání completeWizard.

**Příklady a kontrola:** [CASE-WIZARD-V1-34](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-34). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-f11db07ebf690c67"></a>

## _Step6Done.new

`SYMBOL-f11db07ebf690c67` · `constructor` · řádky 1077–1077

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
const _Step6Done();
```

**Účel:** Nakonfiguruje instanci _Step6Done pro její popsanou roli: Zobrazuje závěrečný statický text V1 před skutečným dokončovacím kliknutím.

**Vstupy:** Bez explicitních parametrů; žádná vlastní konfigurace.

**Výstup:** Instance _Step6Done. Konstruktor je const podle zdroje a negarantuje novou alokaci při každém použití.

**Postup:** Převezme žádné vlastní argumenty do konfigurace widgetu; bez invokace případně předaného onTap.

**Vedlejší účinky:** Vlastní tělo nevolá aplikační storage/API. Vytváří konfiguraci nebo předává počáteční stav; následné efekty jsou v metodách této instance.

**Chyby a omezení:** Required/type kontrakt není validace věcného obsahu. Text Vše je nastaveno je již na této stránce před kliknutím Hotovo. Není důkazem úspěšné persistence, připojení nebo oprávnění.

**Volající a vazby:** Šesté a poslední dítě starého PageView při indexu 5.

**Čas a souběh:** Synchronní konstrukce před build/lifecycle. Nevytváří automaticky State a nečeká na žádný callback.

**Příklady a kontrola:** [CASE-WIZARD-V1-02](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-02), [CASE-WIZARD-V1-19](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-19), [CASE-WIZARD-V1-45](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-45). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-1a885fb205333e30"></a>

## _Step6Done.build

`SYMBOL-1a885fb205333e30` · `method` · řádky 1079–1109

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_page.dart`  
SHA256: `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`

```dart
Widget build(BuildContext context);
```

**Účel:** Vykreslí závěrečnou statickou stránku V1.

**Vstupy:** BuildContext pro lokalizaci a Theme, bez přístupu ke Cubitu nebo service.

**Výstup:** Widget Padding s Column, ikonou a dvěma texty.

**Postup:** Zobrazí check-circle ikonu, wizardDoneTitle a wizardDoneSubtitle; žádný vlastní callback nebo tlačítko.

**Vedlejší účinky:** Žádný datový, síťový nebo navigační účinek. Hotovo je v samostatném _BottomBar.

**Chyby a omezení:** Text Vše je nastaveno je součást renderu před completeWizard. Není výstup kontrol persistence, alarmů nebo skutečně připojeného senzoru.

**Volající a vazby:** Šesté dítě v1 PageView při posledním indexu 5.

**Čas a souběh:** Synchronní render bez čekání na ukládání; samotné dosažení stránky neoznačí průvodce dokončeným.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `context`: `BuildContext` | povinný; nullable=false | Kontext sestavení; konkrétní Theme/l10n/Bloc požadavky jsou popsány ve vstupní a algoritmické ose. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický kontext odpovídajícího widgetu"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-34](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-34). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

