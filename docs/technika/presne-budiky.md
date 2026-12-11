# Společný plánovač časovaných oznámení

[Připomínky na pozadí](cgm-pripominky-a-kontroly.md) · [Životní cyklus CGM](cgm-zivotni-cyklus.md) · [Reference 35 definic](../reference/mobile/presne-budiky.md) · [Uživatelský postup](../uzivatel/upozorneni.md)

Soubor exact_alarm_scheduler.dart poskytuje společný popis oznámení, rozhraní pro zobrazení a plánování a pomocnou evidenci výskytů. Používá jej denní připomínka dávky i obecná fronta časovaných oznámení. Výpočet dávky nebo vyhodnocení glykemického prahu má jiného vlastníka.

Pojem „přesný budík“ označuje požadovaný způsob plánování. Konkrétní doručení zůstává závislé na pluginu, oprávněních, systému a nastavení kanálu. Místní marker neznamená potvrzený zvuk nebo přečtení.

## Pět různých objektů a stavů

| Prvek | Co obsahuje | Kdo jej používá |
|---|---|---|
| NotificationSpec | Titulek, tělo, kanál, požadovanou důležitost, vibrace a payload | Okamžité show i plánovaný budík používají stejný popis. |
| NotificationGateway | Rozhraní show, scheduleExact, cancel a pendingAlarmIds | Volající může použít produkční plugin nebo výslovné testovací rozhraní. |
| ArmedOccurrence | Notifikační ID a nullable histId jednoho výskytu | Propojuje přesný cílový čas s oznámením a historií. |
| Předvolby armed/series | Primární čas nebo mapa dalších časů a výskytů | Koordinují plánovač a záložní doručení smyčkou. |
| Předvolba claim | Textový nárok na jeden časový stamp | Omezuje některé souběžné pokusy; není atomický zámek. |

NotificationSpec neobsahuje akční tlačítka. Aktuální cesta spoléhá na klepnutí a payload směrovaný dalšími částmi aplikace. Odstraněné tlačítkové postupy se tím neobnovují.

<a id="specifikace"></a>
## Obsah a požadované vlastnosti oznámení

**Pravidlo `CALC-EXACT-ALARM-SPEC`** převádí textovou importance na dvojici enumů předávaných Android detailu.

| Vstup importance | Importance | Priority |
|---|---|---|
| max | max | max |
| default | defaultImportance | defaultPriority |
| high a všechny ostatní řetězce | high | high |

I řetězec low tedy v této třídě spadne do high. Podporované textové varianty jsou max, high a default; nelze předpokládat obecné mapování libovolného názvu Android důležitosti.

Výchozí importance je high, vibrace true a popis kanálu prázdný. ToDetails předá prázdný popis jako null a použije BigTextStyleInformation se stejným titulkem a tělem. WithPayload vytvoří novou specifikaci se změněným nullable payloadem a zachová ostatních sedm polí. Nemění původní objekt.

Tyto hodnoty jsou parametry předané pluginu. Není tím potvrzeno, že existující systémový kanál právě má stejné uživatelské nastavení nebo že se oznámení zobrazilo daným způsobem. Převod Android detailů sám nepočítá pravidlo odeslání.

<a id="utc-planovani"></a>
## Jednorázový okamžik v UTC

**Pravidlo `CALC-EXACT-ALARM-UTC-SCHEDULE`** vezme požadovaný DateTime a vytvoří tz.TZDateTime.from(fireAt, tz.UTC). Převod zachovává epochový okamžik; nepřesouvá připomínku na jinou hodinu v původním místním dni.

Cílový okamžik musí být přísně po aktuálním čase v UTC. Minulý nebo právě nebudoucí cíl vrací false před voláním pluginu. Zde se neuplatňuje vlastní tolerance pro opožděný termín. Pravidla náhradního okamžitého doručení má volající.

Potom se zavolá zonedSchedule s režimem exactAllowWhileIdle a interpretací absoluteTime, převzatým payloadem a stejnými detaily jako pro okamžité show. V tomto wrapperu se nenastavuje opakování ani matchDateTimeComponents. Série dalších dní proto vzniká z jednotlivých výskytů v navazujícím plánovači, nikoli opakovacím pravidlem této metody.

Úspěšný návrat volání pluginu vede k true. Výjimka se zachytí a vrací false. Metoda sama nemá samostatnou kontrolu konkrétní platformy; výsledek závisí na použité implementaci pluginu. Ve zdroji se neprovádí nové načtení databáze profilových pásem. Skutečný převod přes UTC byl izolovaně vykonán původní místní knihovnou timezone 0.9.4, bez inicializace datového balíku pásem.

## Rozdílné chybové výsledky gateway

| Volání | Chyba produkčního wrapperu | Co výsledek dokládá |
|---|---|---|
| show | Výjimka pokračuje volajícímu. | Požadavek na okamžité zobrazení přes plugin; čtení a zvuk se nepotvrzují. |
| scheduleExact | Vrací false. | Při true prošlo plánovací volání pro budoucí okamžik. |
| cancel | Výjimku potlačí. | Návrat void nepotvrzuje skutečné zrušení každého nativního účinku. |
| pendingAlarmIds | Vrací null. Úspěšný seznam převádí na množinu ID. | Null je neznámý výsledek, prázdná množina je úspěšná odpověď bez položek. |

Rozhraní NotificationGateway umožňuje jinou testovací implementaci. Pokud tato implementace úmyslně vyhodí chybu z cancel či pending, ověřuje tím hranici volajícího; nesmí se tím přepsat skutečné zachytávání v produkčním PluginNotificationGateway.

<a id="evidence-vyskytu"></a>
## Primární čas a série jednotlivých výskytů

**Pravidlo `CALC-EXACT-ALARM-SERIES`** používá klíč exact_alarm_armed_baseId pro jeden epochový čas v milisekundách a exact_alarm_series_baseId pro JSON mapu dalších časů. Každá položka série má tvar textový epochový čas → [notifId, histId]. HistId může být null.

SetArmed uloží čas, nebo při null odstraní klíč. IsArmedFor kontroluje jen přesnou shodu primárního markeru. Výskyt v sérii se přes tuto jednoduchou funkci nepozná. ArmedOccurrenceFor nejprve ověří primární shodu a použije dodané primaryHistId; teprve jinak hledá přesný čas v sérii. Primární shoda má při současné existenci obou záznamů přednost.

ArmedSeries zpracovává mapu z JSON. Neparsovatelný klíč, hodnota mimo seznam, prázdný seznam nebo null ID se přeskočí. Číselné ID se převede přes toInt, bez vlastní kontroly rozsahu. Chybný typ číselného ID nebo histId ale může vyvolat výjimku uvnitř celého parsování; catch potom vrátí prázdnou mapu i bez dříve úspěšně přečtených položek. Nejde o částečný výsledek s označením jedné chybné položky.

**Omezení FIND-D3-686:** první prefs.getString stojí před tímto try. Typová nebo jiná chyba tohoto čtení tedy může pokračovat volajícímu, přestože komentář metody uvádí, že nevyhazuje. Izolovaný případ s nesprávným typem hodnoty tuto hranici potvrdil. Neprokazuje tím vznik takto chybné předvolby na skutečném telefonu.

SetArmedSeries uloží JSON celé dodané mapy; prázdná mapa odstraní klíč. ForgetOccurrence odstraní pouze záznam shodného času z primárního markeru a případně ze série. Nezruší sám pluginový budík, neposune ostatní časy a neobnoví dřívější stav při chybě dalšího kroku. Tyto zápisy nejsou transakce a bool výsledky úložiště se zde neověřují.

<a id="pending-signal"></a>
## Co znamená chybějící ID v pending

WasDelivered je malé rozhodovací pravidlo: null seznam znamená false; jinak vrátí, zda ID v množině chybí. Samo se pluginu neptá, nečte historii a nezná čas výskytu.

Přečtený místní zdroj flutter_local_notifications 17.2.4 potvrzuje, že pendingNotificationRequests vychází z uloženého plánovacího seznamu pluginu. Vedle něj existuje jiná metoda pro aktivní oznámení. Receiver jednorázové notifikace po svém zpracování odstraní položku plánovací cache. Absence ID tak pomáhá koordinovat dvě cesty doručení, ale neposkytuje potvrzení, že člověk zprávu viděl, slyšel nebo podle ní provedl úkon.

Konstanta fallbackGrace má tři minuty. Samotný ExactAlarmScheduler nic tři minuty nečeká; tuto přednost budíku vyhodnocuje [doručovací helper denní připomínky](cgm-pripominky-a-kontroly.md#prednost-budiku). Bez rozlišení odpovědností nelze z jedné prázdné množiny nebo markeru odvozovat úplný stav doručení.

<a id="narok"></a>
## Nárok na jeden stamp a jeho uvolnění

**Pravidlo `CALC-EXACT-ALARM-CLAIM`** vytvoří text stamp|isolateTag|sequence a uloží jej pod notif_claim_key. Potom reloadne prefs a přečte hodnotu zpět. Vrátí false pouze tehdy, když nalezne jiný text, jehož první složku lze převést na stejný stamp. Starý stamp, neparsovatelný stamp, chybějící hodnota nebo chyba vedou k true.

Tento postup nezajišťuje atomickou výlučnost. Tag a pořadí jsou pomocné značky běhu, nikoli přihlašovací údaj nebo identita pacienta. Uvolnění pouze zkusí odstranit daný klíč a potlačí chybu; neověřuje vlastníka. Volající proto musí sám respektovat pořadí operací a své chybové hranice. [Denní doručení](cgm-pripominky-a-kontroly.md#zapis-a-chyba) uvádí také návraty, které mohou jeho pozdější uvolnění přeskočit.

## Payload a historie

PayloadWithHistId dekóduje nepovinný základní JSON objekt, zachová jeho ostatní položky a doplní nebo přepíše histId přes NotificationCenter.payloadFor. Null, prázdný text, nevalidní JSON nebo JSON jiného typu vedou k objektu obsahujícímu jen histId.

Tento helper je čisté sestavení řetězce. Nezobrazuje notifikaci, nezapisuje historii a nesahá do předvoleb. Zápis historie je další výslovné volání volajícího. Stejné histId propojuje plánovaný payload a následnou historii; samo nepředstavuje důkaz úspěšné persistence nebo přečtení.

## Platnost a rozsah ověření

41 nových případů vykonalo původní celý modul s RAM poskytovateli Flutter detailů, pluginu a předvoleb a se skutečným zkopírovaným jádrem timezone 0.9.4. Původní NotificationCenter.bigText a payloadFor byly podpůrné funkce. Ověřen je převod parametrů, zachování okamžiku přes UTC, jednotlivé chybové výsledky gateway, payload a nové hranice parsování série. Testy minulosti a budoucnosti používaly původní hodiny s širokým odstupem; neprohlašují přesnou runtime rovnost hranice.

Osm scheduler helperů již bylo podpůrně vykonáno v dřívějších 104 případech denních připomínek. Tento důkaz se připojuje odkazem a počet případů se znovu nepřičítá. Vlastnictví typů, abstraktní smlouvy, prázdný soukromý konstruktor a diagnostické toString mají příslušně zdrojový druh důkazu. Nové volání na telefonu, skutečný alarm, plánovací cache, zvuk, úložiště účtu nebo klinická zkouška neproběhly.

Vlastník: společné časované notifikace. Přezkum 23.10.2026; [evidence](../vyvoj/overeni-dokumentace.md#overeni-presne-budiky-20261023) a [matice vydání](../zmeny/vydani.md). Původní source-only přezkum nativního receiveru není vykonání Androidu.

Konkrétní [denní připomínka](denni-pripominka-stav.md#dorovnani) kombinuje tyto helpery s vlastními značkami dne, odložením a historií. Absence pending ID není potvrzením přečtení oznámení.

[Víceúčelová fronta](fronta-planovanych-oznameni.md) používá tyto helpery s vlastní politikou: při neznámém pending budoucí položky přenasazuje. Značky a nároky jedné instance samy neposkytují transakční ochranu celého JSON seznamu.
