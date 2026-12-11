# Pravidla čísel, barev a časů na Přehledu

[Jak Přehled používat](../uzivatel/prehled-obnova-a-karty.md) · [Původ dat a metrik](zobrazeni-prehledu.md) · [Architektura obnovy](../technika/prehled-karty-a-obnova.md) · [Jednotlivé funkce](../reference/mobile/prehled-reference.md)

Tato kapitola vysvětluje současná pravidla vykreslení. Barva, odpočet nebo skrytí karty jsou výstupy softwaru s konkrétními omezeními. Neprokazují klinickou vhodnost dávky, přesnost senzoru nebo diagnostickou validitu serverového skóre. Výpočty IOB, TIR, ranní zátěže a životnosti senzorů mají vlastní dokumentaci; zde se znovu nepřidělují jako nové algoritmy.

Všechny níže uvedené příklady jsou syntetická, **analyticky odvozená očekávání**. Aplikace, test ani převzaté tělo funkce se kvůli nim v tomto běhu nevykonaly. Starší existující výpočetní doklady mají vlastní původní SHA a rozsah.

<a id="calc-dash-refresh-gate"></a>
## Kdy dostanou karty signál obnovy

Navržená identita `CALC-DASH-REFRESH-GATE` označuje vlastní technické pravidlo UI, nikoli nový medicínský algoritmus. Implementace je `ObnovaPrehledu.didChangeAppLifecycleState`, `obnovPoNavratu` a mixin.

Vstupy jsou stav lifecycle, poslední čas `p`, současný čas `t` a brzda `b`, standardně 60 s. Observer nejprve vyžaduje předchozí `paused`, `hidden` nebo `detached`; `inactive` samotný nestačí. Při resumed tento příznak smaže. Přímé zavolání `obnovPoNavratu` podmínku pozadí neprovádí.

Samotná časová brána odmítne signál právě tehdy, když:

```text
p existuje AND t >= p AND (t - p) < b
```

Jinak nastaví `p=t`, zvýší `signal.value` a vrátí true. Rovnost brzdy je povolená a hodiny posunuté dozadu také. Každé počáteční připojení karty přes mixin může `p` nastavit znovu. Uložený čas není čas posledního úspěšného HTTP dotazu. Mixin má void hook a asynchronní výsledky nečeká.

| Syntetický vstup | Analytické očekávání |
|---|---|
| Bez posledního času, přímé volání | Signál projde a čas se zapíše. |
| Od posledního zaznamenání uplynulo 59,999 s | Odmítnuto. |
| Uplynulo přesně 60 s | Povoleno. |
| Před 20 s se připojila nová karta, starší karta čeká déle | Odmítnuto společnou brzdou. |
| Hodiny ukazují čas o hodinu dříve než `p` | Povoleno, poslední čas se přepíše. |
| Jen inactive/resumed po pěti minutách | Observer této nové obnovy nevydá signál. Rodičovský Dashboard má jiné resumed činnosti. |

Jde o vlastní provozní heuristiku. Bezprostřední přepnutí karet, jejich úspěch, úplnost přenosu ani chování skutečného Androidu tímto statickým rozborem nejsou ověřeny.

<a id="calc-dash-sync-age"></a>
## Stáří synchronizace v hlavičce

Navržená identita `CALC-DASH-SYNC-AGE` se týká `StreamBuilder` posledního syncu v `_DashboardViewState.build`. Vstup je poslední čas synchronizace ze snapshotu nebo služby, aktuální čas a příznak částečného dokončeného syncu.

Pokud čas chybí, UI použije lokalizaci `cgmAgo(0)` a `stale=false`. To není měřený důkaz posledního přenosu. Jinak se z rozdílu časů formátuje `< 1 min`, celé minuty, hodiny nebo dny. Stale podmínka je **`ago.inMinutes > 15`**; nejde o přesné porovnání s 900 s. Barva stale má přednost před partial: stale je červeně, jinak partial varovně, jinak neutrálně.

| Syntetický vstup | Analytické očekávání |
|---|---|
| Čas neznámý | Textový fallback, stale=false; bez potvrzení aktuálnosti. |
| Stáří 15 min 59 s | `inMinutes=15`, stale=false. |
| Stáří přesně 16 min | stale=true. |
| Stale i partial současně | Vzhled stale má přednost. |
| Datum syncu jednu minutu v budoucnu | Spadne do textu `< 1 min`; tento formatter nemá budoucnostní guard. |

Toto pravidlo se nepoužívá jako čas samotné CGM hodnoty, IOB nebo jednotlivých Oura/senzorových karet. Komponenta nemá vlastní timer, který by text přestavoval každou minutu.

## CGM číslo, trend a dvojí zobrazení

Společný `GlucoseDisplayGate` zůstává existujícím pravidlem. Povoluje číslo do stáří 60 minut včetně a nejvýše pět minut do budoucnosti včetně; null a vzdálenější budoucnost odmítne. CGM karta používá `isDisplayable` pro hlavní reading i pro každou položku dual seznamu. Pokud zbydou alespoň dvě položky, dual větev má přednost před panelem příliš starého hlavního reading. V ostatních případech tooOld nahradí číslo panelem; stale z bloc utlumí jednočíselný readout a odstraní trendovou šipku.

Graf může dál zobrazovat historii. Výpočet alarmu ani IOB se neodvozuje z toho, jestli se velké číslo nakreslilo. `_sourceAndTime` a dual řádek používají přímé celé minuty rozdílu, ne clamping z metody `GlucoseDisplayGate.age`. Proto se nesmí přenést vlastnosti jednoho časového helperu na jiný.

## Vyhlazování a barevné segmenty grafu

Ponechává se identita `CALC-DASH-SMOOTH`. Vstupy jsou grafické body po výběru časového okna, cíle v mmol/L, délka okna v hodinách a přepínač smoothing. X je záporný počet celých minut od nynějšího času. Měření přesně na dolní hraně se vynechá (`isAfter`); bod v budoucnu se předem horní podmínkou nevyloučí, ale má kladné x mimo pevné `maxX=0`.

Historický název `_movingAverage3` dnes znamená **čtyři průchody** `_smoothPass`. Pro vnitřní bod s dvěma sousedy na každé straně se v jednom průchodu použije:

```text
y'[i] = (y[i-2] + 2*y[i-1] + 3*y[i] + 2*y[i+1] + y[i+2]) / 9
```

U vnitřního bodu vedle kraje se použije `(y[i-1] + 2*y[i] + y[i+1]) / 4`. První a poslední bod zůstávají stejné. Všechny vstupy jednoho průchodu pocházejí z předchozího seznamu, ne z již měněných sousedů. X se nemění. Časové vzdálenosti bodů nejsou vahami filtru a mezery se nevyplňují novými měřeními.

Při okně nejméně 24 h a počtu bodů nad 150 graf po vyhlazení ponechá sudé indexy a poslední bod. Není to pevný strop 144 nebo 150 ani desetiminutové časové agregování. Pro 152 bodů zůstane 77, pro 400 bodů 201.

Barva se určí z grafického Y po zpracování: pod dolním cílem červená, nad horním žlutá, obě rovnosti patří do zeleného pásma. Při změně barvy se segment uzavře a další začne aktuálním bodem. Renderer nedopočítá přesný průsečík prahu a nepřidá společný hraniční bod. Jednobodový segment je tečka; zaoblení se použije jen při smoothing a délce segmentu nad dva body. Mezera mezi měřeními sama o sobě segment nepřeruší.

Rozsah Y se odvodí z grafických extrémů s rezervou 1 mmol/L a zaokrouhlením na půlku, rozšíří o cíle, omezí dolní hranu do 2–20 a horní do 4–22. Až potom se vynutí výška alespoň 4; výsledná horní mez tak může být i 24. Zde se neclampují samotné glykémie.

| Syntetický vstup | Analytické očekávání |
|---|---|
| Tři body `[4, 12, 4]`, smoothing zapnuté | Střed po průchodech 8 → 6 → 5 → 4,5; kraje stále 4. |
| Dva body, smoothing zapnuté | Vrátí se stejné body. |
| Smoothing vypnuté | Bez váženého filtru a bez zaoblení segmentů; 24h indexová redukce je samostatná větev. |
| Hodnota přesně na horním cíli | Zelená grafová zóna. |
| Dva sousední body v různých zónách | Dva jednobodové segmenty; průsečík prahu se nevytvoří. |
| Řada s dlouhou časovou mezerou, stejná zóna | Segment není rozdělen jen kvůli této mezeře. |

Jde o vizualizační heuristiku, nikoli rekonstrukci skutečné glykémie. Nezmění raw historii, poslední velké číslo ani vstupní body metrik.

## Různé barvy mají různý význam

Ponechává se existující skupinová identita `CALC-DASH-COLOR`, bez přejmenování na nový společný klinický model.

| Výstup | Přesné místní větve | Meze interpretace |
|---|---|---|
| IOB hodnota | >5 U bad, >2 U warn, jinak neutrální. | Rovnost 2 je neutrální, rovnost 5 warn. Nejde o osobní léčebné limity. |
| Oura Readiness | >=70 zelená, >=50 oranžová, jinak červená. | Převzaté skóre; ne lokálně vypočtený readiness model. |
| Oura teplotní odchylka | Varování až při >0,5 °C. | Odchylka není teploměrem změřená tělesná teplota. |
| Ranní skóre | Není dostupné/null score/>1 neznámá složka/stará noc → skryté. Včera/neznámá noc šedě. Risk high/elevated/mild, jinak low vzhled. | Neznámý risk string má fallback low textu, ne prokázané nízké riziko. Serverové skóre se zde nepočítá. |
| Nemocový banner | urgent červený, alert oranžový, ostatní žluté. | Titulek/text z modelu serverové odpovědi, ne lokální diagnóza. |
| TIR dlaždice Min/Max | Min<3,9 červeně, Max>10,0 žlutě. | Pevné prahy se mohou lišit od osobních cílů grafu. |

Náplňový řádek znovu používá logiku již evidovaného `CALC-PEN-INVENTORY-DISPLAY`: zbytek<=polovina prahu červeně, <=práh oranžově, jinak zeleně; progress `full>0 ? clamp(remaining/full,0,1) : 0`. Text je na celé U, rozhodnutí používá nezaokrouhlený zbytek. Zdejší varianta bez známého zbytku pero vůbec nevybere, zatímco jiné stránky mohou mít odlišný fallback. Není to nové měření fyzické náplně.

Sensor karta deleguje `CALC-SENSOR-EXPECTED-LIFETIME` a existující live/supersession pravidla. Ok je zeleně, ending i overdue varovně. Zobrazení životnosti není potvrzení přesnosti nebo funkční komunikace senzoru.

## Viditelnost není nula

Při `onlyWhenWarning` vyžaduje náplňová/senzorová karta **alespoň jednu** odpovídající položku, ale vykreslí všechny zbylé sledované položky. Zásoby mají jen `is_low==true`. Skrytý IOB slot vyžaduje unknown dávku, nikoli libovolné upozornění. Žádná karta sama svým zmizením nepotvrzuje dostatek zásob nebo nepřítomnost klinického problému.

Léčba hypo se v tomto Dashboard obsahu nabídne, když uložená currentGlucose.value < 4,0. Konkrétní hodnota se předá jen přes display gate. Vnitřní výrazné zvýraznění vyžaduje předanou hodnotu < 3,9; mezi 3,9 a 4,0 tak vzniká obecný text. Tato prezentační podmínka není výpočet léčebného množství a možnost záznamu je dostupná i jinou navigací.

<a id="termin-kontroly"></a>
<a id="calc-dash-appointment-days"></a>
## Termín kontroly a celé dny

Navržená identita `CALC-DASH-APPOINTMENT-DAYS` označuje vlastní prezentační pravidlo `_AppointmentCountdownCard.build`. Bez termínu se karta skryje. Jinak se z polí now a appointmentAt vytvoří dvě lokální půlnoci a použije se `apptDay.difference(today).inDays`. Záporné číslo znamená již proběhlo, nula dnes, jedna zítra, ostatní počet dnů. Větev do 14 dnů mění barvu odpočtu; neposílá notifikaci.

Jde o počet celých 24hodinových úseků mezi lokálními půlnocemi. Komentář o kalendářním rozdílu proto není obecně pravdivý přes změnu letního času. Oficiální Dart dokumentace uvádí, že rozdíl lokálních půlnocí nemusí být násobkem 24 hodin; `inDays` vrací jen celé dny. [DateTime.difference](https://api.dart.dev/dart-core/DateTime/difference.html), [Duration.inDays](https://api.dart.dev/dart-core/Duration/inDays.html).

| Syntetický vstup | Analytické očekávání |
|---|---|
| Dvě stejné lokální půlnoci | 0 a text dnes. |
| Následující půlnoc vzdálená přesně 24 h | 1 a text zítra. |
| Následující kalendářní půlnoc vzdálená 23 h | `inDays=0`, tedy text dnes navzdory jinému datu. |
| Následující půlnoc vzdálená 25 h | `inDays=1`. |
| První minulá kalendářní půlnoc vzdálená jen −23 h | `inDays=0`, nikoli záporný výsledek. |

Příklady předpokládají uvedený skutečný odstup; neprovedl se test na zařízení v konkrétní zóně. Vypsané datum a čas termínu je proto důležitý samostatný údaj. Formatter nepřevádí UTC na local, používá přímo předaná pole DateTime. Tato aktuální mez je zachycena v pracovním nálezu, výpočet aplikace se dokumentováním neměnil.

## Co bylo a nebylo ověřeno

Provedeno bylo celé čtení čtyř primárních zdrojů, individuální významový rozbor a příprava syntetických očekávání. Není to nové vykonání testů, nezávislé měření kontrastu, průchod telefonu, ověření skutečného časového pásma ani odborná klinická revize. Výpočetní a uživatelské důkazy zůstávají oddělené v [evidenci vydání](../zmeny/vydani.md) a interní evidenci dokumentace.
