# Pravidla čísel, grafu a barev hlavního přehledu

[Detail současného rendereru, barev a časové obnovy](prehled-vizualni-pravidla.md) doplňuje místní odchylky, meze kalendářního odpočtu a analytická očekávání. Existující CALC identity se zachovávají.

[Matematická příručka](README.md) · [Uživatelský přehled](../uzivatel/prehled.md) · [Serverové statistiky](statistiky.md) · [Výběr CGM a stáří](cgm-a-cas.md)

Tato pravidla popisují konkrétní vykreslení mobilu. Jejich doložení v kódu není doložením klinické vhodnosti prahů. Vlastní zobrazovací heuristiky nemají automaticky platnost externího konsenzu.

## CALC-DASH-INPUT: vstupní množina

`GlucoseReadingDao.watchLastHours(hours)` čte nesmazané záznamy s časem alespoň rovnym `now − hours`, chronologicky. V této cestě nefiltruje zdroj, rodinu senzoru, ruční měření ani horní hranici času. Hranice DAO se určí při založení streamu; při běžné nové emisi ji Bloc pro statistiky zpřesní aktuálním časem a použije body přísně novější než začátek okna.

Aktuální velká hodnota se vybírá přes `CgmSourceSelector`, ale `chartReadings`, `calculateTir` a `calculateStats` dostávají jinou množinu. `calculateTrend` dostává celou přijatou řadu. Odebrání informace o zdroji při tvorbě `GlucoseReading` znamená, že tyto pomocné funkce už zdroje nerozliší. Toto je doložený rozdíl proti serverovému výběru CGM; nevykládat jako společný algoritmus všech komponent.

Mimo okno grafu může aktuální hodnotu nastavit ještě záložní čtení nejnovějšího řádku bez výběru zdroje: při startu Přehledu a v současném kódu repozitáře (N4, [nevydáno](../zmeny/vydani.md#run5-nenasazeno)) také po každém doběhnutém syncu, je-li řádek novější než zobrazená hodnota. Taková hodnota je starší než okno grafu, do grafu, TIR, statistik ani šipky nevstupuje a karta ji kvůli stáří nevykreslí jako číslo. Vydané APK 1.41.0+55 záložní hodnotu čte jen při startu. [Postup a meze](../technika/dashboard-bloc.md#posledni-znama-hodnota).

Při změně cílových mezí `_onSettingsUpdated` aktualizuje zónu a nastavení, ale v této obsluze nepřepočítá již uložený TIR. Nová emise historie jej přepočítá. Minutový staleness tick aktualizuje stáří a seznam čerstvých zdrojů, nikoli sám celý klouzavý výpočet TIR. Neaktuální emise tak může do další změny zachovat starší souhrn.

## CALC-DASH-TIR: bodové podíly

Pro N bodů je `v cíli = 100 × počet(low ≤ G ≤ high) / N`, `pod = 100 × počet(G < low) / N`, `nad = 100 × počet(G > high) / N`. Těsné pásmo používá samostatné konstanty 3,9–7,8 mmol/l včetně hranic. Žádný bod zde nedostává váhu podle délky do dalšího měření.

Příklad při cíli 3,9–10,0 mmol/l: hodnoty 3,8; 3,9; 10,0; 10,1 mají podíly 25 % pod, 50 % v cíli a 25 % nad. Časové mezery mezi nimi tento výsledek nemění. Dvě rodiny senzorů s rozdílnou četností mohou změnit podíly pouhým počtem záznamů. Prázdný vstup vrací všechny podíly 0, což znamená absenci výpočtových dat, nikoli 0 % klinického rizika. Pro časově vážené souhrny použijte odpovídající [serverovou kartu](statistiky.md).

`calculateStats` vrací prostý aritmetický průměr zaokrouhlený na jednu desetinu mmol/l, nezměněné minimum, maximum a počet bodů. Prázdný vstup vrací i pro tato čísla nuly a počet 0. Hodnota count je proto zásadní pro odlišení prázdného výpočtu.

<a id="sipka-prehledu"></a>
## CALC-DASH-TREND: poslední tři body

Trend potřebuje alespoň tři body; bere poslední tři v dodaném pořadí, ale sklon odvozuje jen z prvního a posledního z této trojice: `(G3 − G1) / ((t3 − t1) v minutách)`. Nulový časový rozdíl nebo méně bodů vrací neznámý trend. Funkce sama neomezuje maximální mezeru a nekontroluje, že body patří stejnému senzoru.

| Rychlost v mmol/l/min | Výstup |
|---|---|
| Více než 0,17 | Rychlý růst |
| Více než 0,06 až 0,17 včetně | Růst |
| Od −0,06 do 0,06 včetně | Stabilní |
| Od −0,17 včetně do méně než −0,06 | Pokles |
| Méně než −0,17 | Rychlý pokles |

Stará aktuální hodnota potlačí šipku v hlavním jednozdrojovém zobrazení. Tato prezentace nenahrazuje samostatný výpočet trendu pro korekční upozornění, alarm nebo Garmin.

## CALC-DASH-SMOOTH: pouze kreslení

Z bodů novějších než začátek výřezu se vytvoří x jako záporný počet celých minut do dneška. Body se seřadí podle x. Vyhlazení při alespoň třech bodech provede **čtyři průchody**. V každém se vnitřní bod se dvěma sousedy na obou stranách nahradí `(G[i−2] + 2G[i−1] + 3G[i] + 2G[i+1] + G[i+2]) / 9`; blíže okraji se použije `(G[i−1] + 2G[i] + G[i+1]) / 4`. První a poslední bod se nemění. Vzdálenost bodů v čase váhy nemění.

Příklad tří bodů `[4, 12, 4]` dává po jednotlivých průchodech prostředek 8, 6, 5 a 4,5 mmol/l. Původní hodnota 12 zůstane v databázi i statistice, ale křivka ji takto nezobrazuje. Při méně než třech bodech se vyhlazení neprovede. Chybějící časové intervaly tento filtr zvlášť neodděluje.

Pro okno alespoň 24 h a více než 150 bodů vykreslí každý druhý bod a vždy poslední. Barva kresleného bodu se určí vůči osobnímu cíli až z výsledku tohoto zpracování. Jednotlivé barevné úseky se oddělují při změně zóny, nikoli podle délky mezery. Při zapnutém vyhlazení používají úseky s více než dvěma body také zakřivení knihovny grafu. Plynulá čára ani její barva proto nejsou samostatným měřením.

Svislá osa přidává přibližně 1 mmol/l kolem dat a zahrnuje okraje osobního cíle; zaokrouhluje na půl mmol/l. Dolní hranici omezí na 2–20, horní na 4–22 mmol/l, poté zajistí alespoň 4 mmol/l rozsahu. Výjimečné hodnoty mimo výřez proto nemusí být plně viditelné. Vodorovná osa je 3/12/24 h s popisky po 1/2/4 hodinách. Dotykové vybírání bodů je vypnuto.

## CALC-DASH-COLOR: vlastní prahy prezentace

| Hodnota | Implementovaná barva / podmínka | Meze interpretace |
|---|---|---|
| IOB | >5 U token DT.bad, >2 až 5 U DT.warn, ostatní hodnoty v běžné větvi DT.text | Pevné prahy nepoužívají hmotnost ani osobní ISF. Nejsou doporučením k další dávce ani potvrzením bezpečné nuly. |
| Oura Readiness | ≥70 zelená, ≥50 až <70 oranžová, <50 červená | Místní dělení přijatého skóre; při chybějícím skóre se tato část neukáže. |
| Oura teplotní odchylka | >0,5 °C zvýrazněna červeně a textem; rovnost není varování | Odchylka od osobního základu dodaná integrací, nikoli naměřená absolutní tělesná teplota. |
| Garmin Body Battery | ≥75 zelená, ≥50 žlutá, ≥25 oranžová, jinak červená | Prezentace přijatého skóre, ne diagnóza. |
| Garmin stres | ≤25 klid/zelená, ≤50 nízký/žlutá, ≤75 střední/oranžová, jinak vysoký/červená | Skóre přijaté z Garminu, nevydávat za laboratorní či klinickou veličinu. |
| Garmin tep | Červené číslo nezávisle na hodnotě | Červená zde označuje veličinu; sama neznamená tachykardii. |

Záhlaví Garminu je staré při více než 15 **celých** minutách od timestampu celku. Jednotlivá veličina dostane poznámku, pokud zaostává nejméně o 5 celých minut proti tomuto záhlaví; sedmidenní klidový tep je z poznámky vyňat. Denní součty s jiným místním dnem se nahradí pomlčkou a případně údajem včera. Pozastavený zdroj má v záhlaví stav pozastavení a potlačí časová varování, ale samotný známý údaj může zůstat. Zdroj označený „nepoužívám“ se v této kartě skryje.

Ranní skóre má vlastní serverový výpočet. Mobil jen interpretuje `risk_level` (high/elevated/mild/jiné), hlídá dostupnost skóre, počet neznámých složek nejvýše jedna a stáří. Barevnou třídu zobrazuje pro dnešní podklad; v tolerovaném starším či neznámém stavu zešedne a přidá informaci o stáří. Tato podmínka vykreslení není validací modelu.

**ID stránky:** CALC-DASH-DISPLAY. **Vlastník:** mobil / medicínská interpretace. **Ověření:** statické větve podle `DashboardBloc`, `MockCgmService`, `_CgmZoneChart`, `_IobCard`, `_OuraReadinessBadgeState`, `GarminCiqDashboardCard`; základní čisté Dart výpočty mají samostatnou syntetickou evidenci. Graf ani barvy nebyly nově ověřeny na zařízení; klinická revize vlastních prahů neprovedena. **Vydání:** [evidence](../zmeny/vydani.md).


U současné číselné hodnoty IOB je běžná větev neutrální i při 0 U. Hranice zůstávají striktně nad 2 a nad 5 U; barva nevyjadřuje osobní bezpečnostní cíl ani doporučení další dávky. Getter má deset vykonaných hraničních kontrol se symbolickými tokeny, nikoli měření kontrastu nebo ověření klinické vhodnosti. [Přesná karta a její omezení](../reference/mobile/iob-prehled-karta.md).


[Rychlost pro predikci a trendová upozornění](cgm-rychlost.md) používá jinou vstupní sérii a výpočet než zdejší šipka posledních tří bodů.

[Úplný řadič hlavního Přehledu](../technika/dashboard-bloc.md) vysvětluje, odkud vstupy přicházejí, kdy se skutečně přepočítají, jak se liší aktuální CGM od grafové série a co se zachovává při prázdném nebo chybovém výsledku.

[Individuální helpery čísel a vykreslování Přehledu](../reference/mobile/cgm-prehled-helpery.md) odlišují mock statistiku,providerové metriky,časovou osu a barvy. Tato vybraná reference není označením celého Dashboard UI za hotové nebo klinicky ověřené.
