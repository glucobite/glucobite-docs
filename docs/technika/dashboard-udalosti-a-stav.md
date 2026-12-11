# Přehled: jak události nesou data a stav je zpřístupňuje obrazovce

[Technická příručka](README.md) · [Úplná reference 37 jednotek](../reference/mobile/dashboard-udalosti-a-stav.md) · [Přijatý DashboardBloc](dashboard-bloc.md) · [Uživatelský Přehled](../uzivatel/prehled.md)

## Datový kontrakt a vykonaná práce jsou dvě různé věci

`dashboard_event.dart` definuje 20 tříd událostí včetně abstraktního základu a 11 jejich explicitních konstruktorů. `dashboard_state.dart` definuje enum, dvě stavové třídy, jejich dva konstruktory a `copyWith`. Tato kapitola spolu s referencí vlastní všechny tyto deklarace; přijaté algoritmy blocu nebo služeb neobnovuje jako celek.

Vytvoření `DashboardPeriodChanged(12)` pouze uloží číslo 12 do objektu. K novému DB odběru dojde až po předání události přes `add` a obsluze v `DashboardBloc`. Stejně tak vytvoření požadavku Garmin samo neposílá HTTP a vznik `DashboardState` nečte senzor. Datové objekty nemají vlastní timer, síť, DB, dispatch ani úložiště.

```mermaid
flowchart LR
    P[Obrazovka nebo datový proud] --> E[Objekt DashboardEvent]
    E --> A[add do DashboardBloc]
    A --> H[Registrovaná obsluha]
    H --> S[Nový DashboardState]
    S --> U[Obrazovka a karty]
```

Při prvním otevření `DashboardPage` vytvoří bloc z injektovaných DAO/služeb a přidá `DashboardStarted`. Constructor blocu začíná `const DashboardState()` a registruje 19 konkrétních typů obsluh. `DashboardEvent` je abstraktní společný typ, nikoli uzavřený seznam pomocí `sealed`; ostatní deklarované prázdné události nepotřebují smyšlenou samostatnou funkční kartu implicitního konstruktoru.

## Odkud událost přijde a co teprve může udělat obsluha

| Událost | Vlastní payload | Producent a návaznost |
|---|---|---|
| `DashboardStarted` | Žádný | Obrazovka po vytvoření blocu; inicializace a odběry v obsluze |
| `DashboardCgmUpdated` | `GlucoseReading` | Dnešní přímý listener `LibreLinkUpService.glucoseStream`, navzdory staršímu komentáři mock; handler může změnu odmítnout kvůli jiné čerstvé preferované rodině |
| `DashboardDbReadingsUpdated` | `List<GlucoseReadingRow>` | DB stream podle zvolených hodin; obsluha připravuje graf, souhrny a volbu hlavní hodnoty |
| `DashboardMealsUpdated` | `List<dynamic>` | Jídelní proud limit50; handler převádí očekávaný typ přes `cast<MealEventEntity>()` |
| `DashboardSyncStatusChanged` | `bool isSyncing` | Sync stream; při false následuje i dorovnání poslední známé hodnoty |
| `DashboardSyncOutcomeChanged` | Bool + počet domén + blokované položky | Oddělený outcome stream; handler kopíruje tři samostatné údaje |
| `DashboardConnectivityChanged` | `bool isOnline` | Služba konektivity; nepředstavuje kontrolu tokenu nebo backendu |
| `DashboardRefreshRequested` | Žádný | Registrovaný handler pouze podmíněně načítá LLU historii; v omezeném hledání `mobile/lib` nebyl nalezen současný `add` producent |
| `DashboardPeriodChanged` | `int hours` | UI nabízí3/12/24; handler emituje, ukládá a vymění DB odběr |
| `DashboardIobUpdated` | `double iob`, bool parametrů | Proud dávek nebo IOB timer; vlastní výpočet leží mimo nosič |
| `DashboardDosesUpdated` | `List<InsulinDoseRow>` | Samostatný dávkový proud limit30 pro značky grafu; není totožný s IOB vstupem |
| `DashboardSettingsUpdated` | Žádný | Změna nastavení, preference a návrat do popředí; hodnoty čte až obsluha |
| `DashboardStalenessTick` | Žádný | Minutový timer v blocu; objekt sám nepřepočítává čas ani graf |
| `DashboardCgmSourceCheckRequested` | Žádný | Start, tick, resume a návrat z banneru; obsluha vyhodnotí případný text pruhu |
| `DashboardHRTimelineUpdated` | `List<HRDataPoint>` | Health Connect načtení/cache; nenahrazuje kontrolu oprávnění nebo stáří |
| `DashboardGarminCIQUpdated` | `GarminCIQData?` | Handler je registrován, ale v omezeném hledání nebyl nalezen dnešní `add` producent; null přes state copy nesmaže starý snapshot |
| `DashboardGarminCIQRefreshRequested` | Žádný | Start/timer/resume; refresh parsuje odpověď a emituje přímo, bez `DashboardGarminCIQUpdated` mezikroku |
| `DashboardForegroundPaused` | Žádný | Lifecycle `paused`; obsluha ruší dva foreground síťové timery |
| `DashboardForegroundResumed` | Žádný | Lifecycle `resumed` po settings podnětu; obnova pollerů a okamžité žádosti |

Tabulka rozlišuje existenci handleru od doloženého konkrétního producenta. Nenalezený producent v omezeném zdrojovém hledání není tvrzení, že objekt nemůže použít jiný kód nebo sestava. Skutečné klepnutí na sync indikátor není důkaz použití `DashboardRefreshRequested`: dnešní obrazovka volá `SyncService.sync()` přímo, jak popisuje přijatý [tok obnovy](prehled-karty-a-obnova.md).

Konstruktory nevalidují obsah nad rámec deklarovaných typů. `hours` není omezen na nabídku3/12/24, počty nejsou zde kontrolované na nezápornost a příznak částečného selhání se s počty neporovnává. `DashboardIobUpdated` uloží dodané číslo, nepočítá IOB ani léčebnou dávku. Výchozí `parametryNenactene=false` je default argumentu, ne nezávislý test serverových parametrů.

## Dva významy zdroje a času

`GlucoseReading` nese hodnotu v mmol/L a čas měření; import z `mock_cgm_service.dart` neznamená, že tento datový objekt spustí generátor simulovaných dat. Skutečný živý producent události je v dnešním blocu LLU. DB řádky přicházejí samostatnou událostí s vlastním řádkovým kontraktem.

`CgmSourceReading` má čtyři pole: string `source`, double mmol/L `value`, čas měření `timestamp` a vizuální `trend` s defaultem `unknown`. Konstruktor sám zdroj nenormalizuje, neověřuje rozsah, nepřepočítává trend ani nefiltruje stáří. Současný volající zdroj sestavuje přes `_cgmFamily`, které dnes vrací ID registru jako `libre_linkup`/`dexcom_share` nebo raw fallback. Starší komentář v DTO uvádějící jen `libre`/`dexcom` není povinný validovaný obsah stringu.

Název `freshSourceReadings` sám čerstvost nevynucuje. Přijatý producent vybírá čerstvou množinu a obrazovka ještě používá `GlucoseDisplayGate.isDisplayable` před duálním zobrazením při nejméně dvou prvcích. DTO libovolně starý nebo budoucí timestamp neodmítne. Vizuální vícezdrojový readout není sám nový vstup alarmu nebo algoritmu dávky.

## Výchozí stav není výsledek měření

Úplná [tabulka36 polí](../reference/mobile/dashboard-udalosti-a-stav.md#pole-stavu) uvádí typ, default a význam každého pole. `DashboardState()` je `loading`, nemá `currentGlucose`, má prázdné seznamy, `hasAnyData=false`, IOB0, TIR samé nuly a `stats.count=0`. Přitom má výchozí `isOnline=true`, `zone=inRange` a `isDataStale=false`. Tyto hodnoty konstruktoru neprokazují dostupnost backendu, čerstvé měření ani pobyt v cíli. Nula souhrnu při nulovém počtu měření není klinická nula.

`DashboardStatus.loaded` je pouze prezentační fáze. Lze sestavit loaded stav bez hlavní hodnoty a bez dat; constructor vztah nevynucuje. Obrazovka má samostatné větve pro loading/error a další konkrétní čtenáře pro dostupnost hodnoty, stáří a karty. Enum `error` není automatický překlad každé nechycené výjimky obsluhy.

Stejně tak `isSyncing=false` neříká, zda poslední synchronizace uspěla. Outcome flag a počty jsou samostatná data. `iob=0` nesmí pohltit informaci `iobParametryNenactene`; tato kombinace se uchovává odděleně. `rychlostProUpozorneni=null` je neznámý vizuální vstup a liší se od číselné nuly. Korekční profilový cíl je v mmol/L; DTO jej nepočítá a nedokládá vhodnost konkrétní léčby.

## Kopírování a přesný význam null

`copyWith` vytvoří nový obal `DashboardState`. Pro většinu polí používá `argument ?? this.field`, takže vynechání i null ponechají původní hodnotu. Číslo0, bool false a prázdný seznam jsou skutečné nové hodnoty, nikoli chybění.

| Skupina | Co udělá null nebo vynechání | Jak zrušit hodnotu |
|---|---|---|
| Běžná nenull pole | Ponechá původní | Předat novou hodnotu, např.false/0/[] |
| `currentGlucose`, `garminCIQ`, `nextAppointmentAt` | Ponechá původní | Toto `copyWith` nemá clear variantu; nový constructor je odlišná operace |
| `cgmSourceWarning` | Bez clear ponechá původní | `clearCgmSourceWarning=true` má přednost i před zadaným novým textem |
| `korekcniCilProfil` | Bez clear ponechá původní | `clearKorekcniCilProfil=true` |
| `rychlostProUpozorneni` | Bez clear ponechá původní | `clearRychlostProUpozorneni=true` |
| `cgmDiscrepancy` | Bez clear ponechá původní | `clearCgmDiscrepancy=true` |
| `errorMessage` | Vždy převezme parametr; null/vynechání smaže starý text | Předat null nebo jej vynechat |

Pár `cgmPreferenceFellBack` a `cgmPreferenceFellBackFrom` má zvláštní pravidlo. Pokud je předán jakýkoli nenull bool, i false, popisek se převezme přímo včetně null. Bez boolu popisek používá běžné `newLabel ?? oldLabel`, takže samotné null jej nevymaže. Například `copyWith(cgmPreferenceFellBack:false)` zruší příznak i vynechaný starý popisek; `copyWith(cgmPreferenceFellBackFrom:null)` při vynechaném boolu oba staré údaje ponechá. Není zde validační zákaz stavu true s null popiskem; UI pro zobrazení fallback textu vyžaduje obě podmínky.

Nullable Garmin událost se přes `copyWith(garminCIQ:event.data)` proto nestává automatickým povelem smazání. Podobně null termín není obecná kopírovací operace odstranění dříve naplněného termínu. Jde o přesnou smlouvu, nikoli automaticky nový nález chyby; existující algoritmy a známé meze [blocu](dashboard-bloc.md) zůstávají samostatnou evidencí.

## Seznamy, identita a souběh

`final` znamená neměnnou referenci pole. Konstruktor události nebo stavu nevytváří defensive copy seznamu, `copyWith` nevytváří deep copy a přímo sdílí nezměněné objekty i kolekce. Výchozí `const []` je neměnný, ale callerem dodaný mutable seznam takovou záruku nemá. Změna jeho obsahu mimo datový objekt se může projevit i přes jeho final pole. Samotné třídy nemají vlastní equality override nebo `Equatable` základ; tato kapitola tím nestanovuje všechna pravidla frameworkového emit.

Události nenesou userId, účetní epochu, pořadové číslo ani hours původního rows dotazu. Stav nemá společný čas všech domén. Datové objekty proto samy nevylučují pozdní snapshot nebo souběh handlerů; konkrétní řízení životnosti patří blocu, služby a účtovému průchodu. Pořadí `add(SettingsUpdated)` a `add(ForegroundResumed)` z obrazovky není potvrzením, že async settings handler už skončil.

Pause/resume jsou podněty pro foreground práci Přehledu. Přijatá obsluha ruší/obnovuje Garmin a serverový poller; samotný event nezastavuje background alarmy a neukončuje již běžící Future.

## Konkrétní příklady — NOT_EXECUTED

Každá z37 referenčních karet má vlastní vstup a očekávání. Například prázdný seznam rows je snapshot bez bodů, ne měření0. `DashboardGarminCIQUpdated(null)` přijme null payload, ale běžná state copy ponechá dřívější snapshot. Výchozí loaded stav lze vytvořit bez CGM dat; status sám je nedokládá. U copyWith se současně může ponechat glykémie při null a vymazat errorMessage při vynechání — přesně podle odlišných přiřazení.

Vše bylo odvozeno z doslovného zdroje. Nebyla vykonána událost, handler, widget, DB, HTTP, časovač, alarm, zařízení ani algoritmus dávky. Tento kontrakt nedokládá klinickou správnost nebo provozní průchod.
