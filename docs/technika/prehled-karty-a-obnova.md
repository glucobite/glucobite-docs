# Jak Přehled sestavuje a obnovuje karty

[Uživatelský průchod](../uzivatel/prehled-obnova-a-karty.md) · [DashboardBloc](dashboard-bloc.md) · [Zobrazovací pravidla](../medicina/prehled-vizualni-pravidla.md) · [Reference všech jednotek](../reference/mobile/prehled-reference.md)

Přehled má dvě významně odlišné vrstvy. `DashboardBloc` vlastní základní datový stav CGM, grafu, IOB, statistik a dalších hodnot. Některé podřízené karty si udržují vlastní cache a načítají údaje nezávisle. `ObnovaPrehledu` doplňuje těmto kartám společný signál návratu z pozadí.

Přítomnost změny ve zdroji, sestavení APK a instalace na telefonu jsou oddělené důkazy. [Evidence vydání](../zmeny/vydani.md) uvádí doložené prostředí. V tomto dokumentačním úseku nebyl spuštěn kód aplikace ani Flutter test; neproběhl síťový požadavek aplikace ani zásah do skutečných dat. Pasivní syntaktická inventura je samostatný doklad čtení zdrojů.

## Vlastnictví dat a komponent

```mermaid
flowchart TD
    Router[Router a hlavní navigace] --> Page[DashboardPage: BlocProvider]
    Page --> Bloc[DashboardBloc: události a datové streamy]
    Dao[Místní DAO a repository] --> Bloc
    Sluzby[Sync, nastavení, CGM a API] --> Bloc
    Bloc --> View[_DashboardViewState: hlavička a období]
    Layout[DashboardLayoutStore] --> Content[_DashboardContent: pevné a přesouvatelné karty]
    View --> Content
    Content --> Cgm[CGM readout, graf a TIR]
    Content --> Karty[Samostatně načítané karty]
    Api[Server, lokální evidence a preference] --> Karty
    Obnova[ObnovaPrehledu: UI lifecycle a společná brzda] --> Mixin[ObnovaPrehleduMixin: void hook]
    Mixin --> Karty
```

`DashboardPage.build` vytvoří bloc z DAO, repository, synchronizace, konektivity, CGM integrace, nastavení a Dio a přidá `DashboardStarted`. `_DashboardViewState` vlastní scroll controller, observer lifecycle, listener nastavení a startovní consent sekvenci. `_DashboardContent` přijme neměnný datový snapshot a rozvržení, neukládá vlastní kopii datového bloc.

Obsah při `!hasAnyData && currentGlucose == null` vrátí prázdný CGM stav. Předchozí vnější builder může vrátit loading nebo error místo celého obsahu. Takové větve vynechávají i ostatní karty. V běžné větvi je nahoře CGM, potom upozornění při skrytém IOB, pizza dotaz, zrušená připomínka, otázka prioritního senzoru, pruh zastavených účelů, podmíněná léčba hypa a nemocový banner. Přesouvatelné karty potom procházejí `layout.order` a `renderOf`. `KeyedSubtree` s id karty a indexem její části zachovává stav při přesunu.

## Dvě cesty návratu do popředí

Rodičovský `_DashboardViewState.didChangeAppLifecycleState` reaguje na `paused` a na **každý** `resumed`. Při resumed přidává události nastavení a popředí do bloc a spouští další delegace: jednorázový CGM fetch, volitelný Health Connect, Oura foreground sync, reconciliaci notifikací, zpracování čekajících odečtů náplně a kontrolu rozporů zdrojů. Každá služba má vlastní brány a zacházení s chybami. Pořadí jejich odstartování neznamená stejné pořadí dokončení.

Nový `ObnovaPrehledu` je jiný observer. Pro něj musí od posledního resumed nastat `paused`, `hidden` nebo `detached`; samotný `inactive` takový příznak nevytvoří. Při následném resumed příznak nejprve smaže a potom zkouší časovou brzdu. Z odmítnutého rychlého návratu nezůstává příznak čekající na pozdější opakované resumed.

```mermaid
stateDiagram-v2
    [*] --> BezPozadi
    BezPozadi --> BezPozadi: inactive / resumed bez příznaku
    BezPozadi --> ByloPozadi: paused / hidden / detached
    ByloPozadi --> ByloPozadi: inactive
    ByloPozadi --> BezPozadi: resumed; reset příznaku; zkusit brzdu
```

Test o dialogu proto dokládá jen izolovaný notifier a připojenou kartu. Není důkazem, že po systémovém dialogu žádná jiná část Přehledu nespustí síťovou nebo notifikační činnost.

## Společná časová brzda

`ObnovaPrehledu.instance` drží `_posledni`, vložitelné `_hodiny`, `_bylNaPozadi`, počet odběratelů a `ValueNotifier<int> signal`. Výchozí brzda je 60 sekund.

Při přímém `obnovPoNavratu()` platí:

1. Načte se `ted` a dosavadní `posledni`.
2. Pokud poslední čas existuje, hodiny nešly dozadu a odstup je **menší** než brzda, metoda vrátí false.
3. Jinak uloží `ted`, zvýší čítač signálu a vrátí true.

Rovnost 60 sekund je tedy povolená. Posun hodin dozadu také projde. Přímé zavolání metody nepotřebuje lifecycle příznak; ten je podmínkou observer cesty.

Každé `ObnovaPrehleduMixin.initState` po `super.initState` zavolá `zaznamenejNacteni` a přihlásí callback. Tím posune **společný** poslední čas, ještě než skutečný loader příslušné karty dokončí práci. Nejde o čas posledního úspěšného fetch ani o samostatné stopky každé karty. Nově připojená karta tak může odložit další návratový signál i ostatním.

Další cache zůstávají účinné. Například Oura API klient má vlastní cache; společný signál proto nemusí vždy znamenat nový síťový GET nebo nový serverový výpočet. Souhrnný signal není potvrzením dokončení celé obrazovky.

## Kontrakt mixinu a úklid

Hook je deklarovaný přesně jako `void naObnovuPrehledu()`. Mixin po signálu zkontroluje `mounted` a zavolá jej. Konkrétní stav může spustit asynchronní metodu přes `unawaited`, ale mixin její Future nečeká, neagreguje chyby a nekoordinuje společný úspěch.

První `prihlas` přidá řadič do `WidgetsBinding`. `odhlas` odebere callback a při nulovém počtu i observer. Čítač není množina unikátních callbacků: API samo nezakazuje duplicitní přihlášení a nekontroluje párovost všech odhlášení. Běžný mixin páruje svůj konkrétní callback. Sdílený notifier se zde nedisponuje a už rozběhnuté requesty se odhlášením neruší.

`nastavProTest` nastaví hodiny, vynuluje poslední čas a background příznak. Neresetuje signal, count ani observer, a není to produkční reset aplikace. Obecné tvrzení komentáře „nikdy nevyhazuje“ není implementováno univerzálním try/catch kolem vložených hodin a všech frameworkových cest.

## Co jednotlivé karty obnovují

| Stav nebo komponenta | Vstup obnovy | Co se načte | Výsledek chyby nebo prázdna |
|---|---|---|---|
| Oura readiness | init, Oura sync listener, resume hook | `getLatest` | Chyba i available=false ponechají poslední cache. |
| Možná nemoc | init, Oura sync listener, resume hook | `getSickDayCheck` | Propagovaná chyba ponechá cache; model s detected=false ji smaže. Model stejně vyhodnotí i chybějící/null pole detected. Dismissed flag se neresetuje. |
| Ranní skóre | init, Oura sync listener, resume hook | `getMorningStrain` | Chyba/available=false ponechá cache; view samostatně aplikuje brány. |
| Skrytá IOB výjimka | init, resume hook | `PenUnknownDoseStore.openWithin` | Propagovaná výjimka ponechá `_warn`. Výchozí store ale storage/JSON chybu převádí na prázdný seznam, který flag nastaví na false. |
| Recent feed | init, resume hook | Rescue za klouzavé tři dny | Chyba loguje a zachová rescue cache. Dávky a jídla mají jiné aktualizační vstupy. |
| Náplně | init, resume hook | Configs per | Propagovaná výjimka ponechá seznam. Výchozí služba však chybu čtení/JSON převádí na []; tento vrácený výsledek cache odstraní. |
| Zásoby | init, resume hook | Serverový list, pak `saveMirror` | UI se změní po obou vrácených výsledcích. Selhání mirroru drží staré UI i po GET. Klient převádí tělo jiného typu než List na []; po úspěšném mirroru může cache zmizet. |
| Životnost senzoru | init, revision, resume hook | `getActive`, potom živé rodiny | Propagovaná výjimka zachová dvojici cache. Výchozí getAll ale storage/JSON chybu převádí na []; po následném úspěšném liveness čtení může prázdná evidence starou nahradit. |
| Pizza dotaz | init, resume hook | Serverové dotazy a lokální odbyté položky | Během `_ukladam` hook skončí; chyby neclearují už uložený dotaz. |
| Zrušená připomínka | init, změna zrušení, widget update, resume hook | Lokální prefs a dnešní zrušení | Hook vynutí přestavbu i bez změny obsahu, důležité po půlnoci. |
| Neznámá dávka IOB | init, po ručním doplnění, resume hook | Lokální unknown-dose store | `_reload` nemá vlastní catch. Propagovaná výjimka cache nepřepíše, ale default `all()` při storage/JSON chybě vrací [] a varování pak může zmizet. |

Poslední tři widgety jsou navazující komponenty a mají vlastní úplné reference. Tento modul je znovu nepočítá jako nově popsané symboly. Seznam jedenácti připojených stavů neznamená, že všech jedenáct současně existuje v libovolném rozvržení a konfiguraci.

V lokálních loaderech této oblasti není generation counter nebo single-flight zámek. `mounted` brání pozdnímu setState po zániku, ale nebrání tomu, aby starší request dokončený později přepsal novější výsledek. Oura sync signál, společný návrat a revision mohou vstoupit souběžně.

## Graf, feed a skryté varovné karty

CGM karta samostatně používá zobrazovací gate pro hlavní i každé dual číslo. Dual má v pořadí větví přednost před tooOld hlavního reading. Graf nadále dostává `chartReadings`. Osy, vyhlazování a redukce bodů jsou [vizuální pravidla](../medicina/prehled-vizualni-pravidla.md), nevytvářejí nové raw údaje ani nemění alarmové vstupy.

Recent feed kombinuje stream posledních 30 dávek z DAO, jídla z widgetu a cache třídenního rescue GET. Neparsovatelný timestamp rescue vyřadí. Po sestupném řazení deleguje výřez sedmi samostatných položek společnému `vyrezVypisu`. Přiřazené dávky pro součet u jídla získává samostatným streamem podle viditelných meal serverID; není omezený na stejných 30 kandidátů. Klíč cache je jejich `join(',')`, bez sort/dedupe. Chybějící součet zůstává neznámý, nikoli nula.

Dočasné odkrytí prostřiků žije v této instanci feedu a ruší se při tab signálu. Trvalá preference je sdílený notifier; feed jej nevlastní a nedisponuje.

Náplňová a senzorová karta v režimu onlyWhenWarning vyžadují alespoň jednu varovnou položku, ale pak vykreslí všechny zbylé sledované položky. Zásobová karta už obsahuje jen serverové `is_low==true`. Skrytý IOB slot se váže na unknown dávku; nevztahuje se automaticky na nenačtené parametry. Podrobnosti mají [jednotlivé reference](../reference/mobile/prehled-reference.md).

**Nabídka darování na Přehledu.** V APK 1.46.1+61 (zdroj `e0aa438f1`, soubor shodný s commitem `f08e31bac` z 13. 11. 2026) vkládá `CgmCombinedCard` hned za pruh platnosti přihlášení widget `DarovaniKarta`. Od commitu `6e7f910f1` z 16. 11. 2026, který obsahuje APK 1.46.2+62 (nainstalované u majitele 17. 11. 2026), je widget mimo CGM kartu: `_DashboardContent.build` ho vkládá v pevném horním bloku hned za `CgmCombinedCard(state: state)`, protože CGM karta s pevnou výškou 312 s ním přetékala. Karta nepatří do `DashboardBloc` ani do rozvržení Přehledu: sama čte a zapisuje čtyři klíče v `SharedPreferences` a načítá se jen jednou při vzniku svého stavu (`initState`); signál `ObnovaPrehledu` ji znovu nenačítá. V APK 1.46.1+61 je widget jen ve větvi `CgmCombinedCard` s aktuální hodnotou (`state.currentGlucose != null`); bez CGM dat se nesestaví a čas prvního Přehledu se neuloží. V nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) se sestaví vždy, když Přehled místo prázdného stavu ukazuje seznam karet (`state.hasAnyData` nebo aktuální hodnota), tedy i při CGM kartě bez dat. Při prvním vzniku bez uloženého času si jen uloží čas prvního Přehledu. Nejdřív po 24 hodinách se zeptá serveru na stav darování (`DonationApiClient.getStatus`) a ukáže se jen při `available` a bez `maDarovani` (zapnuté darování, identita dárce nebo udělený souhlas). Jakákoli chyba znamená, že se neukáže. Teď ne ji odloží o 30 dní a podruhé vypne; Už se neptat ji vypne hned; Zjistit víc se počítá jako Teď ne a otevře `/donation`. Starší APK 1.46.0+60 (`2aef011b2`) widget nemá. [Karty widgetu a testu](../reference/mobile/prehled-darovani-karta.md).

## Priority a dva stavy uložení

Prioritní otázka do načtení `_pref` nic nekreslí. `didUpdateWidget` načte preference znovu při rozdílu `freshSourceIds.join(',')`, takže záleží i na pořadí; není to obecný listener všech cizích změn preference.

Volba `_choose` má busy guard. Po lokálním `choose` okamžitě odstartuje `CgmPriorityServerSync.saveAndPush`, ještě před mounted kontrolou. Při připojeném stavu uloží lokální UI a zavolá onChosen, potom čeká na odesílání. Zánik obrazovky proto neruší už zahájené místní/pending uložení. Síťovou obnovu a ochranu proti starší serverové volbě vlastní existující helper. Výchozí mirror bez DI `ProfileRepository` úspěšně skončí bez HTTP.

`_later` zkusí uložit snooze, ale i při chybě nastaví paměťový odklad. Klepnutí na reminder smaže jen paměťový čas. Tyto rozdíly nelze prezentovat jako jeden atomický serverový commit.

## Uložení a soukromí

Místní CGM/dávky/jídla přicházejí přes existující DAO a repository. Rozvržení, preferovaná CGM a některé připomínkové/unknown evidence používají lokální úložiště svých služeb. Zásoby vytvářejí zrcadlo pro background monitor. Tato prezentační vrstva nezavádí vlastní izolaci účtů; přebírá ji od existujícího [životního cyklu účtu](prihlaseni-mobilu.md).

Názvy jídel, poznámky k léčbě, serial pera a data měření mohou obsahovat osobní údaje. Pro screenshoty a příklady použijte syntetický účet a syntetické hodnoty. Kód ani tato dokumentace neopravňují zveřejnit skutečnou historii.

## Rozsah testových podkladů

Nový testový modul definuje čtyři notifier případy, sedm widgetových případů a dva strukturní případy, dohromady 13 scénářů ve 46 vlastních jednotkách. V tomto dokumentování nebyly spuštěny. Fake clock, mock SharedPreferences, vložený loader a fake pizza klient nahrazují skutečné okolí.

Strukturní kontrola mixinu hledá jeho jméno v deklaraci jedenácti stavových tříd. Druhá kontrola hledá nepřítomnost řetězce `obnova_prehledu` ve dvou službách. To není test úplného transitivního call graphu, výpočtu dávky, skutečného Android lifecycle nebo klinické bezpečnosti. Commit obsahuje autorův datovaný zápis o analyze a testech; nový nezávislý výsledek zde nevznikl. Starší runtime doklady helperů zůstávají omezené na původní SHA a původní prostředí.

Pro podrobné prototypy, vstupy, výstupy, callback role, chyby a souběh pokračujte do [úplného indexu 323 jednotek](../reference/mobile/prehled-reference.md). Nová analytická očekávání a zbývající potřebné průchody jsou vedeny v interní evidenci dokumentace odděleně od výsledků aplikace.
