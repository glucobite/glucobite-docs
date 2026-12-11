# Čerstvost připojených účtů a souhrny chyb

**Výpočtové identity:** `CALC-DASHBOARD-INGEST-USERS` — Podíl čerstvých připojených účtů a stáří; `CALC-DASHBOARD-ERROR-CHANNELS` — Rozdělení technických chyb a stav sběru.

[Technika](README.md) · [Reference funkcí](../reference/dohled/server-ingest-chyby.md) · [Systém](../dohled/system.md) · [Chyby appky](../dohled/chyby.md) · [Platformní sondy](dohled-server-system.md)

Čerstvost ingestů odpovídá na otázku, jak velká část připojených účtů má nedávná data. Přehled chyb odpovídá na jinou otázku: které technické problémy se nejčastěji zaznamenaly a zda je doložen sběr. Ani jedna odpověď neověřuje doručení pacientského alarmu nebo správnost zdravotního výpočtu. Vlastník kapitoly je vývoj backendu a dohledu; platnost se řídí [maticí vydání](../zmeny/vydani.md).

## Od aktivního účtu k procentu čerstvých

Backend nejprve načte ID aktivních účtů. Neúspěch tohoto úvodního dotazu vrátí unknown bez dat. Pro Dexcom, Libre, Garmin, Ouru a Health Connect potom vyhledá poslední čas jednotlivých aktivních účtů v posledních 90 dnech. CGM vybírá povolené živé zdroje příslušné rodiny. U Oury a Health Connectu jde o čas vytvoření databázového řádku, ne automaticky o den měření.

Jestliže registr wearables zná množinu připojených účtů, tato množina tvoří jmenovatel. Účty s historií, které už zdroj odpojily, se z dat pro agregát odstraní. Připojený účet bez jediného známého času zůstane ve jmenovateli. Pokud registr pro zdroj odpověď nemá nebo selže, použije se počet účtů s dostupným posledním časem v okně. To je užší a jinak definovaná skupina; dlouhý výpadek za hranicí okna se v tomto náhradním jmenovateli nezachová.

Známá prázdná množina připojených znamená not_configured. Prázdná historie bez znalosti připojení znamená unknown. Úspěšný prázdný registr není porucha. Při prázdném seznamu aktivních účtů se jednotlivé historické SQL dotazy vůbec neprovedou.

## Výpočet a jeho hranice

Výchozí prahy ze zdrojové konfigurace jsou 1800 sekund pro CGM, 10800 sekund pro Garmin a 129600 sekund pro denní zdroje. Skutečná konfigurace instance může hodnoty změnit; její soukromé hodnoty nebyly načítány. Čerstvost vyžaduje přísně menší stáří než práh. Rovnost už nevyhovuje.

Procento je `round(100 × fresh_users / connected_users, 1)`. Medián a p90 se počítají pouze z dostupných časů, lineární interpolací přes seřazená stáří; výsledek se zaokrouhlí na čtyři desetinná místa. Chybějící čas nepřidává nekonečno ani nulu. Při stáří 1799 a 1800 sekund a prahu 1800 je čerstvý jeden ze dvou účtů: 50 %, medián 1799,5 sekundy a p90 1799,9 sekundy.

Naivní čas se interpretuje jako UTC. Budoucí čas není horním SQL filtrem odstraněn a stáří se v této cestě neomezí na nulu. Proto může vzniknout záporné stáří, které splní podmínku čerstvosti. Tento výsledek nepotvrzuje správnost hodin zdroje.

`pipeline_state = ok` vznikne už při jediném čerstvém účtu. Když jsou připojené účty, ale žádný není čerstvý, je pipeline stale. Samostatné `state = ok` u řádku znamená úspěšně sestavený agregát a může být současně s pipeline stale. Ani hlavní ok/fresh neznamená, že všechny zdroje fungují: obálka přejde na unknown teprve při všech neznámých zdrojích. Některý známý not_configured ji může ponechat ok vedle jiných unknown.

Medián se může jevit příznivě, přestože velká část připojených účtů nemá vůbec žádný čas. Čtenář musí vždy spojit procento, počet připojených a stáří. Účet bez dat totiž ovlivní procento, ale nevstoupí do mediánu.

## Dvě různé otázky o Garminu

V této kartě se pro každého připojeného účtu zavolá přehled jednotlivých metrik a vybere se **nejstarší známý čas**. Metrika, která se nikdy nezjistila, do minima nevstupuje. Když není známá žádná, účet nevytvoří stáří, ale může zůstat ve jmenovateli. Jedna chyba při získávání metrik zneplatní agregát Garminu jako celku.

Tento nejstarší čas se porovná s jediným nastaveným Garmin prahem, výchozími třemi hodinami. Nejde o stejnou klasifikaci jako v panelu Tok dat ze zdrojů: ten hodnotí každou metriku podle její kadence a SpO₂ dává denní prahy 36/72 hodin. Známá jednodenní SpO₂ tak může snížit procento čerstvých účtů v této kartě, i když její samostatný denní semafor ještě není starý.

Příklad: účet A má kroky před minutou a SpO₂ před dnem, účet B kroky před 20 sekundami. Pro agregát vstoupí 86400 a 20 sekund; medián je 43210 sekund a čerstvý je jeden ze dvou účtů. Nejnovější kroky účtu A nepřepíší jeho starší známou metriku. Tento postup je pravidlo provozního dohledu, nikoli odborné hodnocení SpO₂.

Jednotlivé SQL sondy i čtení metrik mají vlastní `_probe`; callback pro stejnou izolaci dostane i registr připojení. Testy ověřily orchestraci s náhradní DB odpovědí, nikoli skutečné transakce PostgreSQL. Horní metadata anonymizace používají nejvyšší počet připojených přes zdroje, nikoli sjednocení osob. Rozhodující je metadata a počet konkrétního zdroje. Současná větev k-potlačování je vypnutá; alternativní větev zůstává v kódu.

## Jak se rozdělí diagnostika na dva kanály

`get_app_errors` načte stav serverového sběrače a seznam jeho zdrojů. Repository spočítá řádky a součet výskytů za zvolené okno, poté totéž pouze pro serverové zdroje. Mobilní výsledek je rozdíl se spodní mezí nula. Počet výskytů se může lišit od počtu řádků kvůli slučování opakovaných chyb.

Devět společných tabulek rozděluje data podle druhu chyby, endpointu, obrazovky, verze, modelu zařízení, výrobce, systému, zdroje a platformy. Tři serverové tabulky mají vlastní výběr podle druhu, obrazovky/loggeru a endpointu, aby se neztratily mezi četnými mobilními chybami. Každá obsahuje nejvýše deset skupin. Řazení a agregaci obstará [datová vrstva](diagnostika-vymaz.md).

Projekce vrací klíč, počet řádků, počet výskytů a poslední čas. Neznámou kategorii převádí na pomlčku. Ve společných řezech připojí počet různých modelů zařízení. Jediný model může používat mnoho lidí; tento údaj není počet zařízení ani osob. Doprovodné hodnoty z jiných pozic repository tuple se do odpovědi nepřenášejí, stejně jako šifrované zprávy a stacky.

Vnitřní služba zná okna 7/30/60/90 dní. Neznámý vnitřní vstup použije sedm dní, ale ponechá původní text window; veřejná správní route hodnoty omezuje. Uživatelská stránka nabízí vlastní výběr 7/30/90 dní. Časové počty mají dolní mez, bez samostatného odmítnutí budoucích záznamů. U sloučeného řádku se započte celý occurrence_count, nikoli rozpad jednotlivých opakování podle jejich času.

## Kdy je sběr známý a kdy jen prázdný

| Vstup serverové pipeline | Stav serverového kanálu |
|---|---|
| alive | ok |
| disabled, not_started | not_instrumented |
| degraded, starting | degraded |
| stalled, unknown nebo jiný stav | unknown |

Mobilní kanál je ok při alespoň jednom řádku; při nule not_instrumented. Celkový stav je horší z obou kanálů. Proto i živý serverový sběrač může dát celkově not_instrumented, pokud v okně nejsou mobilní řádky. Freshness celé odpovědi je fresh pouze při celkovém ok.

Kód obsahuje příznak empty_but_instrumented pro nulový celkový počet a celkové ok. Za běžných nezáporných počtů se tato kombinace nemůže vytvořit, protože nula mobilních řádků už nastaví horší stav. Příslušný text v šabloně tedy není příslibem dosažitelné zelené prázdné obrazovky.

Při výjimce ze získání pipeline se zároveň vyprázdní seznam serverových zdrojů. Serverový počet se pak nastaví na nulu a všechny celkové řádky vyjdou jako mobilní. Server zůstane unknown; jeho číselné rozdělení však není spolehlivou klasifikací. Při problému repository nebo neplatném tvaru skupiny se místo dílčího výsledku vrátí unknown bez celého payloadu. Neplatný úspěšný návrat pipeline, například None, má další mez: použití `.get` je až mimo ochranné try a může uniknout jako výjimka.

Čítače pipeline popisují běžící proces od startu, tabulky databázi v daném časovém okně. Projekce přenáší captured, written, dropped, pending, počet flushů, odfiltrovaný šum, časy a poslední chybu. Skutečný sběrač ukládá do poslední chyby název třídy výjimky. Význam čítačů a možné ztráty rozebírá [serverová telemetrie](telemetrie-server.md); tato čtecí projekce je sama nemění.

## Doklad a meze kontroly

Čtyři původní symboly prošly 50 izolovanými kontrolami, včetně hraniční rovnosti, chybějících dat, alternativní suppression, selhání zdroje, stavů pipeline a tvaru výstupu. Všechny databázové výsledky, připojené účty, časy a chybové události byly syntetické. Neproběhl přístup ke skutečné databázi, logům ani soukromé konfiguraci. Výsledek je technickým ověřením popsaných větví, bez provozního nebo klinického schválení.
