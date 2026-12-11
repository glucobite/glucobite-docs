# Řízení mobilní kalkulačky a potvrzení návrhu

**Výpočtová identita:** `CALC-BOLUS-MOBILE-INPUT-SELECTION` — Zvolená glykémie, její čerstvost a trend posílaný serverové kalkulačce.

[Technika](README.md) · [Datový kontrakt](kalkulacka-mobilni-kontrakt.md) · [Návod](../uzivatel/jidlo-a-navrh.md) · [Výpočet](../medicina/davka.md) · [Reference 55 symbolů](../reference/mobile/kalkulacka-rizeni.md)

BolusCalculatorCubit získává podklady telefonu, volá server a převádí odpověď na stav obrazovky. Stejná třída obsluhuje jídlo i samostatnou korekci. Dávku počítá server; mobil samostatně vybírá měření, počítá IOB přes sdílený kalkulátor a vytváří vstupní trend. **Přijetí návrhu není záznam skutečně podané injekce.**

Tato kapitola popisuje celý řídicí modul včetně všech stavových tříd. Původní kód prošel 118 izolovanými kontrolami s pevnými hodinami a výslovnými paměťovými náhradami okolí. Náhrada IOB i selektoru CGM ověřuje jejich propojení, ne jejich matematiku a vlastní volbu priorit; ty mají [samostatný výklad priorit](priority-zdroju.md) a [výpočet IOB](../medicina/iob.md). Skutečné úložiště, HTTP, účet, Flutter ani klinické použití tímto během ověřeny nebyly.

## Přehled stavů

| Stav | Co znamená | Co se předává obrazovce |
|---|---|---|
| Initial | Ještě se nenačítalo | Žádné číslo |
| Loading | Probíhá získání návrhu nebo pomocných údajů | Žádné číslo |
| GlukometrKonflikt | Je nutná volba mezi dvěma čerstvými údaji | Obě měření/časy a IOB |
| StaleCgm | Není vhodně čerstvý vstup nebo jej odmítl server | Poslední známá hodnota/stáří a IOB |
| IobUnsynced | Server nepotvrdil úplnost dávkových podkladů | IOB, nesynchronizovaná část, počet, důvod |
| EatCarbs | Server vrátil větev sacharidů | Návrh, gramy, důvod a původ glykémie |
| Ready | Serverová odpověď má požadovaný tvar | Návrh, upravitelná dávka a snímek vstupů |
| NoData | Číslo nevzniklo z jiného důvodu | Zpráva a podklady pro nápovědu |
| Error | Výpočet či potvrzení selhalo | Chybová zpráva |

Ready nezaručuje, že je návrh stále platný v okamžiku dalšího klepnutí. Má časy od serveru a lokální snímek glykémie/dávek; confirmDose je znovu kontroluje.

copyWith mění pouze editedDose, skrytí recovery banneru, potvrzuji a dva příznaky odkrytí. Null argument znamená ponechat původní hodnotu. Návrh, čas měření, otisk a ostatní podklady zůstávají stejné; nová data vyžadují nový průchod načtením.

NoData.needsIcr/needsIsf/needsCarbs jsou přesné testy řetězců v missingInputs. canFixInProfile je true jen pro ICR nebo ISF. Samotné chybějící sacharidy či historie neaktivují odkaz do profilu.

## Načtení jídelního návrhu

1. Uloží se poslední požadavek: serverové ID, porce, volitelné sacharidy a UUID již zapsaného jídla. Korekční režim se vypne, stav přejde na Loading.
2. Pokud existují nesynchronizované dávky a registrovaný SyncService, spustí se sync s čekáním nejvýše 10 s. Chyba či timeout této přípravné fáze nezastaví další čtení.
3. Načtou se kandidáti glykémie, dávky pro IOB, jejich otisk a znovu nesynchronizované dávky. IOB se počítá stejným sdíleným kalkulátorem pro celý a čekající seznam.
4. Vybere se čerstvá glykémie nebo se zobrazí konflikt či chybějící měření. Bez zvoleného měření se suggest vůbec nevolá.
5. Pro glukometr se odešle stable/0 a stav si poznamená, že trend chybí. Pro senzor se spočítá trend. Zkusí se získat krok výchozího pera.
6. API dostane jídlo a přesný živý kontext včetně časů a souhrnu čekajících dávek.
7. Serverový cgmStale vede na StaleCgm. Poté mají iobAuthorityUncertain nebo serverLedgerBehind přednost před číslem i před gramy sacharidů.
8. Zkusí se doplnit nemoc z Oura, recovery a nedávná léčba hypoglykémie. Tyto údaje číslo návrhu nemění.
9. eatCarbsInstead vytvoří EatCarbs; jinak hasSuggestion vytvoří Ready; jinak NoData.

IOB dotazy používají okno podle nejdelší aktivní DIA, nikoli pevně pět hodin. Starý název přenášeného pole client_dose_count_5h zůstává zachovaný. Nejnovější čas dávky bere Cubit z prvního řádku seznamu DAO, jehož pořadí je proto součástí předpokladu.

Přípravný timeout čekání na sync sám nezaručuje zrušení již běžící synchronizace. Rozhodnutí o úplnosti dávkových podkladů navíc dělá server; samotné úspěšné či neúspěšné volání sync není léčebný verdikt.

## Výběr senzoru a glukometru

_nactiKandidaty načte getRecentForArbitration. DAO vrací nesmazané řádky za posledních 45 minut, od nejnovějších, s limitem 200. SQL neodstraňuje kalibrace; filtruje je až výběr.

Ruční kandidát je nejnovější source=manual a isCalibration=false. Senzorový kandidát prochází CgmSourcePreference a CgmSourceSelector. Cubit před každým výběrem smaže zapamatované ID zdroje. Zvolený model dohledá zpět v původních řádcích podle timestamp a rawSource, aby zachoval identitu měření.

Když selektor nic nezvolí, fallback vezme první nemanuální a nekalibrační řádek v seznamu. Když ani ten není, zkusí getLastReading a stejný filtr. U prázdného vstupního seznamu vrací null hned, bez tohoto druhého dotazu. Fallback neprokazuje, že je zdroj registrovaný; čerstvost se kontroluje následně.

### Přesná hranice čerstvosti

jeCerstva převádí rozdíl času na **celé minuty směrem k nule** a přijímá 0 až 15. Ve skutečné implementaci tedy:

| Čas měření vůči nynějšku | Výsledek |
|---|---|
| Chybí | Nečerstvé |
| Stáří přesně 15 min | Čerstvé |
| Stáří 15 min 59 s | Čerstvé |
| Stáří přesně 16 min | Nečerstvé |
| 59 s v budoucnosti | Čerstvé, rozdíl se zkrátí na 0 |
| 1 min v budoucnosti | Nečerstvé |

Text „do 15 minut“ v komentáři není přesný sekundový limit. Stejný typ zkrácení času ovlivňuje i stáří záchranných sacharidů. Tato hranice je implementační vlastnost, nikoli rozšíření doporučení pro měření; eviduje ji FIND-D3-384.

### Konflikt dvou měření

Pokud jsou obě hodnoty známé a čerstvé, konflikt nastane při absolutním rozdílu alespoň 2 mmol/l nebo ruční hodnotě pod 3,9 mmol/l. Porovnání rozdílu používá toleranci 1e−9, aby například 8,1−6,1 nebylo kvůli double chybně vyhodnoceno jako méně než 2.

Bez konfliktu mají dvě čerstvá měření prioritu CGM. Jen čerstvý glukometr se použije s chybějícím trendem. Čisté rozhodnutí samo neověřuje konečnost ani fyziologické rozmezí; očekává validní uložené vstupy.

Volba uživatele se pamatuje k času glukometru v mikrosekundách. Nový bod senzoru ji nezruší; nové ruční měření s jiným časem ano. Jakmile konflikt pomine, volba se vymaže a další konflikt vyžaduje novou odpověď. Klíč neobsahuje hodnotu měření ani účet. Volba vyvolá nové načtení odpovídajícího návrhu.

## Trend předávaný serveru

Metoda se dotazuje na 25 minut dat. Navzdory staršímu komentáři „poslední 4 měření“ žádný limit čtyř bodů neaplikuje. DAO vrací čas vzestupně. Se známým ID senzoru zůstávají všechny řádky, jejichž zdrojové aliasy vedou na stejné ID. Bez známého ID zůstávají nemanuální a nekalibrační řádky; mohou zahrnovat různé neznámé zdroje.

Z nejstaršího a nejnovějšího ponechaného bodu vznikne:

~~~text
dt = celé minuty mezi posledním a prvním bodem
rychlost = (poslední glykémie − první glykémie) / dt
rising: rychlost > 0,03 mmol/l/min
falling: rychlost < −0,03 mmol/l/min
stable: ostatní
~~~

Méně než dva body, dt<=0 nebo chyba čtení vrací stable/0. Není to důkaz skutečně stabilní glykémie; je to náhradní vstup. Například rozdíl 1 mmol/l za 119s se dělí jednou celou minutou, nikoli 119/60. Tato aritmetika se nepřepisuje podle obecného popisu jiných trendů v aplikaci.

Známá větev filtru kontroluje jen zdrojové ID, **ne isCalibration**. Kalibrační řádek stejného známého zdroje tedy může ovlivnit výsledek, zatímco v neznámé větvi by byl odstraněn. DAO jej samo nefiltruje. FIND-D3-385 dokládá tuto podmíněnou cestu, nikoli výskyt chyby v konkrétních datech pacienta.

## Volitelné informativní údaje

Nemoc, recovery a nedávná léčba hypoglykémie se načítají až po serverovém návrhu. Chyby jednotlivých služeb se tolerují a dávku nemění. Jídelní průchod ale na jejich Future **sekvenčně čeká**, takže označení „non-blocking“ ve starších komentářích platí pro neblokování při chybě, nikoli pro okamžité vykreslení výsledku. Pomalá Oura může nechat kartu na Loading; Cubit zde nemá vlastní krátký timeout. FIND-D3-388.

Léčba hypoglykémie se hledá přes getLatestSince(now−2h). DAO vynechává smazané záznamy, řadí sestupně a nemá horní časovou hranici. Cubit odmítne až záporný počet celých minut; budoucí záznam do 59s může proto v banneru vypadat jako právě provedený. Žádné gramy této léčby se tímto kódem nepřičítají ke vstupu jídla.

Pokud server uvede eatCarbsInstead, ale nepošle gramy, mobil použije fallback 15g. Pro jídlo je záložní důvod „Vysoky IOB.“. Jedná se o chování programu při neúplné odpovědi; dokumentace z toho nevytváří samostatné léčebné doporučení.

## Samostatná korekce

loadKorekce nastaví korekční režim a vymaže poslední jídelní požadavek. Používá stejný postup čtení/sync/volby glykémie/IOB a trendu. API dostane kontext bez ID jídla, porce, sacharidů a UUID jídla.

Pořadí odpovědí je nevim_cgm nebo stale → nevim_iob nebo nejistý IOB → hypo nebo eatCarbsInstead → známý číselný stav s oběma časy → NoData. Pro EatCarbs má message přednost před reason a gramy mají stejný fallback 15. Ready doplní nedávnou léčbu, ale neprovádí zde Oura a recovery dotazy.

Obecné prepocitat je určeno poslednímu jídelnímu požadavku. V korekčním režimu je tento požadavek null, takže samo nic neudělá. Vybrání glykémie ve stavu konfliktu však výslovně volá loadKorekce a správný režim zachová.

## Co znamená potvrzení

confirmDose funguje pouze ve stavu Ready, s nenull suggestionId a potvrzuji=false. Druhé současné potvrzení vrátí null. První nastaví potvrzuji=true, potom:

1. Zkontroluje, že návrh podle expiresAt ještě nevypršel.
2. Znovu načte senzorového a ručního kandidáta. Použije stejný druh jako původní návrh.
3. Znovu načte dávky a vypočte IOB.
4. Odmítne chybějící měření, jiný čas v milisekundách, změnu glykémie větší než 0,001mmol/l, jiný otisk dávek nebo změnu IOB větší než 0,3U.
5. Zavolá confirmSuggestion s číslem editedDose ze zachyceného Ready a s nově ověřenými měřením/časem/IOB.
6. Po úspěchu ještě zkontroluje isClosed. Je-li stále otevřený, zaloguje přijetí a vrátí původní suggestion.

Návratová suggestedDose proto nemusí odpovídat upravené actual_dose; původní návrh se tímto klientským návratem nepřepisuje. V logu se uloží rozdíl zaokrouhlený na dvě místa a overridden při abs rozdílu>0,01.

Po úspěchu zůstává potvrzuji=true: navazující karta má dokončit zavření a předání výsledku. Při chybě se Ready nahradí Error. Pro další pokus je nutné nové načtení.

Kontrola času proběhne před asynchronním čtením, ne ještě jednou těsně před POST. Tato metoda také znovu nevyhodnocuje celý konflikt obou zdrojů ani nečte nový trend; porovnává dříve použitý druh a uvedené podklady. Konečnou serverovou validaci a oddělení skutečně podané dávky popisuje [API](../api/kalkulacka.md).

Otisk dávek tvoří seřazené řetězce UUID, množství, typu, názvu, podtypu, času v mikrosekundách a příznaku prostřiku. Pořadí řádků ani změna syncStatus jej neovlivní. Není kryptografický; slouží k porovnání lokálního snímku, nikoli jako důkaz pravosti dat.

## Odkrytí stropu, úprava a souběh

prepnoutStropOdkryt změní pouze zobrazení. První odkrytí s ID označí jako „zapsané“ již před síťovým voláním. Při chybě zůstane flag true, takže další schování/odkrytí v témže Ready POST neopakuje. Zobrazené odkrytí proto nedokládá, že server má čas kliknutí. FIND-D3-386.

updateDose samo nekontroluje rozsah, konečnost nebo probíhající potvrzení. Před přímým voláním během potvrzování chrání příslušné ovládání karty, nikoli tato metoda. Stejně tak metoda odkrytí nemá vlastní guard potvrzuji. prepocitat jej naopak má.

Načítací metody nemají generační čítač, zámek ani rušení starého požadavku. Dva souběžné průchody mohou skončit v opačném pořadí a starší odpověď přepsat novější Ready. Kontrola toto doložila řízeným doručením dvou odpovědí; FIND-D3-387. Po dobu souběhu sdílejí i režim a paměť posledního požadavku.

emit po uzavření Cubitu nic neudělá. Běžící načítání však pokračuje přes await a může ještě zavolat API nebo logger. V testu uzavření během čtení potlačilo nový stav, ale ne následný suggest. FIND-D3-389. Samotný příznak isClosed zde není rušení HTTP ani ochrana generace účtu; popis neříká, že byl takový požadavek odeslán v reálném účtu.

## Chyby a záznamy

Jídelní průchod rozlišuje síťový timeout, chybu spojení, chybnou HTTP odpověď, zrušení a ostatní Dio chyby. U badResponse hledá neprázdný message, potom detail jako text, potom detail.message a detail.reason. Nezpracuje seznam validačních položek FastAPI ani celé textové tělo; použije obecnou zprávu. Některé fallbacky stále nemají diakritiku.

Korekční průchod používá stejný výběr serverového textu, ale jiné obecné zprávy. Potvrzení má dvě vlastní obecné zprávy: odmítnutí přenosu/platnosti a nemožnost bezpečně ověřit lokální podklady. Text chyby sám není důkaz, že se na serveru nic nezapsalo.

_logEvent volá registrovaný AppEventLogger bez čekání. Wrapper chytá synchronní chyby; skutečný logger chrání své asynchronní DB operace vlastním try/catch. Načtení a přijetí zapisují různé typy událostí, aby je šlo rozlišit.

## Rozsah ověření

118 kontrol zahrnuje časové hranice a konflikt, pořadí stavů, kontext obou API, informativní údaje, chybové zprávy, revalidaci změněných vstupů, otisk, trend, pozdní odpovědi, uzavření a odkrytí. První přípravný příkaz byl odmítnut před spuštěním kvůli interpolaci nástroje. První skutečný běh se zastavil kvůli nesjednoceným hodinám testu: DTO ještě porovnávalo skutečný čas s umělým časem Cubitu. Po výslovném sjednocení hodin v obou místech prošlo 118/118; původní nosič i diagnostika jsou zachované.

Nové kontroly neověřují matematiku náhradního IOB, skutečnou prioritu zdrojů, produkční autorizaci, fyzickou injekci ani klinickou správnost prahů. Tyto meze jsou součástí důkazu, nikoli vynechaný popis implementace.

Navazující [celá karta návrhu](karta-navrhu.md) ukazuje, jak se stavy vykreslují, jak se předává upravená dávka a jaké vedlejší zápisy následují po confirmDose.

## Náhradní vysvětlení korekce

Když jiná větev nevrátí připravený návrh, NoData upřednostní nenull navrh.message. Jinak používá „Korekci teď nespočítám — server neposlal výsledek. Zkuste to znovu nebo rozhodněte sami.“ I prázdný nenull řetězec tuto náhradu potlačí. Chyba Dio se nejprve překládá přes _serverMessage; bez použitelného vysvětlení vznikne „Korekci se nepodařilo spočítat (typ). Zkuste to znovu.“ Vykání těchto pevných českých textů nezměnilo podmínky připraveného výsledku, přednost serveru ani nutnost obou časů pro Ready. Popis této hlášky není nové doporučení léčby.
