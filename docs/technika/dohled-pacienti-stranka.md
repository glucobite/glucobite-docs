# Jak se vykresluje provozní stav pacientů

[Technická příručka](README.md) · [Návod správce](../dohled/pacienti.md) · [Reference šablony](../reference/dohled/patients-stranka.md) · [Přenos a validace](dohled-api-klient.md)

Pacientská stránka přebírá provozní stav od backendu. Sama neurčuje noční okno, nepočítá mezery v CGM, nečte oprávnění Androidu a neověřuje zvuk alarmu. Vysvětluje, co server o telefonu a jeho datech ví. Vlastník: vývoj dohledu; [platnost](../zmeny/vydani.md) rozlišuje nasazení od provedeného testu.

## Vstupy a zobrazení seznamu

Sources.patients poskytuje stavy, pseudonymy, noční metriky a hlášení telefonu. Sources.system samostatně poskytuje nejnovější APK. Platná verze se proto může zobrazit i při stale systému, pokud obálka obsahuje data bez error_code. Nejde o nově zjištěnou instalaci telefonu.

První brána je unknown pacientské odpovědi: seznam se nevypíše ani při přiložených datech. Další je disabled, potom prázdný seznam. Ostatní stavy včetně stale a suppressed seznam samy nevylučují. Tato šablona není obsahové bezpečnostní síto; [API klient](dohled-api-klient.md) má vlastní kontroly a popsané omezení u zastaralé odpovědi.

Souhrnné počty stavů se přebírají z counts, nevypočítávají ze seznamu. Chybějící klíč má 0, explicitní None se může vypsat doslova. Pořadí pacientů zůstává vstupní: text nejhorší nahoře předpokládá seřazený backend. Přesný interval noci pod tabulkou pochází pouze od prvního pacienta; jiné časové pásmo dalšího řádku z něj nelze odvozovat.

## Délky a neznámé hodnoty

Délky se formátují na celé sekundy, od minuty na celé minuty, od hodiny na hodiny a zbývající minuty. Zaokrouhluje se dolů podle jednotlivé větve, nikoli na nejbližší jednotku. Například 3599 sekund je 59min a86400 sekund24h0min. Dny se nezavádějí. Toto formátování neurčuje kritický práh.

Explicitní None má pomlčku. Chybějící povinný atribut je jiný případ: například vynechané cgm.age_seconds může vyvolat UndefinedError a render ukončit. U obecných příznaků flag naopak šablona výslovně zpracuje Undefined iNone jako nevíme. Přímé syntetické testy těchto hranic obcházejí klientský validátor, neprokazují skutečný incident.

Age_text přidá před ke stáří z backendu. Until_text rozliší za/před podle znaménka. Tyto údaje se samy neodpočítávají podle browserových hodin. Absolutní časy zpracovává společné local_time a potom browserový skript.

## Odznak pacienta a dílčí příznaky

Patient_badge používá pět stavů Funguje, Vidět neřešit hned, Alarmy NEFUNGUJÍ, Nevíme a Ještě nezačal. Třída status-badge vstupuje do souhrnného pruhu. Silný kritický text je názvem rozhraní pro backendovou klasifikaci; render nedokládá, že byl telefonní alarm změřen nebo že odešla správní notifikace.

Důvody jsou převzaté kódy s českým vysvětlením. Nový neznámý kód zůstane čitelný. Prázdný seznam u ok zobrazí Žádný nález, u ostatních stavů přizná nejistotu. Šablona důvody neznovuodvozuje z dílčích hodnot.

Flag má tři větve: chybějící/None neznámé, jinak pravdivé kladné, ostatní záporné. Není to striktní boolean validace: syntetický neprázdný string false je kladný. Flag používá patient-flag; sám nebarví horní pruh. To vysvětluje, proč může být v detailu neznámé oprávnění, aniž se automaticky změnil celkový odznak.

## CGM, hlášení telefonu, noc a watchdog

Karta CGM uvádí stáří serverového záznamu. Název zdroje preferuje hlášení telefonu, potom serverové cgm.source. Připojení ukáže pouze při přítomném cgm_source_connected. Čerstvý serverový záznam nemusí znamenat běžící aplikaci na telefonu.

Když heartbeat supported není pravdivé, monitoring zůstává neznámý, i kdyby přiložené booleany bylyFalse. Při podpořeném hlášení se zapnutí monitoringu a služba na popředí ukážou odděleně. None se nepřekládá jako VYPNUTO. Podobně noční karta přebírá mezeru, pokrytí a počet měření; nevytváří důkaz skutečného vyhodnocení alarmu.

Watchdog má toto pořadí:

| Podklad | Výsledek |
|---|---|
| Telefon se nikdy nehlásil | Nevíme, i kdyby byl přiložen termín |
| Pravdivý armed_for | Relativní termín vůči source.as_of a oznámená historie spuštění |
| Bez termínu, monitoring potvrzený | Nenasazená |
| Bez termínu a bez potvrzeného monitoringu | Nevíme |

Minulý armed_for zůstává v nasazené větvi a ukáže před. Nečitelný pravdivý čas může také vybrat tuto větev, ale relativní hodnota bude pomlčka. Kombinace časů s pásmem a bez pásma způsobí v původním seconds_between TypeError; ověřeno až při renderu celé stránky. Není to nový důkaz výskytu této kombinace v produkci. Počet vystřelení a poslední termín jsou hlášené, nikoli aktuálně odečtené z Androidu.

## Oprávnění a očekávané zdroje

Šest oprávnění se zobrazuje jednotlivě: oznámení, baterie, přesné budíky, obejití Nerušit, nízký alarm a Health Connect. Falsy celý blok znamená nevíme, nikoli šest zákazů. Health Connect je v textu oddělen od oprávnění CGM alarmu.

Chybějící sources má samostatnou poznámku. Consent musí být přesněgranted; missing znamená Bez souhlasu, ostatní hodnoty nezjištěný souhlas. V obou případech se položky skryjí. Granted s prázdnými items také nepředstavuje zdravý stav zdrojů.

Očekávané položky ukazují stav podle mapy policy, stáří, případný absolutní čas a kotvu, chybějící metriky, poznámku a detekci. Bez známého stáří se kotva nevypíše. Značka source-flag není status-badge, tedy přímo nebarví platformu. Nečekané zdroje se přeskočí v hlavním seznamu a vypíší z odděleného not_expected; poznámka o druhé rodině CGM pochází z odpovídající položky. Šablona oba seznamy nekontroluje proti sobě a nepřepočítává jejich očekávání.

## Verze a hranice soukromí

Kompatibilita APK je výsledek pevné matice; Nová APK? porovnává hlášenou verzi se samostatným údajem backendu. Widget se skryje pouze při skutečném booleanFalse has_garmin. None a chybějící údaj jej neskryjí; taktéž syntetická 0 není totožná sFalse. [Reference verzí](dohled-verze.md) vysvětluje staré či chybějící časy a známé kombinace.

Stránka ukazuje také OS/SDK, poslední chybový kód, čas a nenulový počet následných chyb. Vše jsou hlášené údaje. Pseudonym ani text o absenci zdravotních hodnot nejsou automatickou zárukou anonymity provozních metadat. Zobrazený footer nedokládá provedenou sanitizaci; tu je nutné hodnotit podle konkrétní cesty API.

## Ověření

Celá šablona má 25 jednotek včetně 5 maker a116 kontrol původního Jinja vykreslení. Použity byly původní verze/filtry a dvě časové funkce vybrané z main přes AST; main ani skutečná aplikace se nespouštěly. Data, pseudonymy a časy jsou syntetické. Nový telefonní průchod, klinická/právní revize, browserové pixely a skutečná oznámení provedeny nebyly. Stránka nemá grafy, takže export CSV grafů není exportem této pacientské tabulky.
