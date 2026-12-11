# Bodové rizikové skóre a historický noční vzorec

[Medicínská příručka](README.md) · [Alarmy a telefon](alarmy.md) · [Serverové podklady](../technika/statistiky-signaly-trendy.md) · [Reference](../reference/backend/statistiky-signaly-trendy.md)

Tato dvě pravidla poskytují podklady pro dodatečná upozornění GlucoBite. **Jde o vlastní heuristiky aplikace.** Skóre 0–100 není procentní pravděpodobnost hypoglykémie. Historická časová dvojice dávky a nízkého bodu neprokazuje příčinnou souvislost. Dokumentace zde dokládá chování kódu, nikoli kalibraci nebo klinickou účinnost těchto pravidel.

## CALC-HYPO-RISK-SCORE — výběr CGM

Jádro calculate_risk_score používá skutečný čas serveru v UTC. Načte nejvýše 60 posledních CGM řádků účtu od now−20 minut včetně. Dotaz nemá horní časovou mez ani podmínky smazání, kalibrace nebo quality_flag. Následný výběr zdroje tyto podmínky nepřidává. V syntetických příkladech prošly smazané, kalibrační, příznakové i budoucí řádky. Nejde o důkaz jejich přítomnosti v reálné databázi.

Profilová preference rozhoduje přes sdílené select_for_alarm. Čerstvý preferovaný senzor má přednost i před nižším čtením druhého senzoru. Při ztrátě čerstvosti preferovaného zdroje může být vybrán druhý. Bez nastavené preference a při více čerstvých zdrojích se použije nejnižší čerstvá hodnota. Přesná pravidla a rodiny zdrojů jsou v [prioritě CGM](../technika/cgm-zdroje-a-kvalita.md).

Limit 60 je aplikován ještě před výběrem zdroje. V syntetickém případě 60 novějších řádků jedné rodiny vytlačilo řádek preferované rodiny z načtené sady, přestože byl časově čerstvý. Výběrový helper potom nemohl zohlednit řádek, který nedostal. Jde o vlastnost kombinace databázového limitu a rozdílných kadencí.

Bez čerstvého alarmového výběru se použije select_current pro dostupná starší data. Z načtené sady se ponechá vybraný senzor **a ruční či neznámé zdroje**. Hodnotu určí první, tedy nejnovější z nich. Novější ruční bod tak může předstihnout starší vybraný senzor. Rozšířené okno končí na 20 minutách; přesně 20 projde, starší bod ne.

Cgm_age_min je rozdíl now−čas použitého bodu, oříznutý nejméně na 0 a zaokrouhlený na desetinu minuty. Budoucí bod proto vykáže stáří 0. Timestamp celé odpovědi je čas výpočtu, který nesmí být zaměněn za čas měření.

## Trend a jeho hranice

Při čerstvém výběru se trend počítá ze všech načtených řádků jeho rodiny. Ve starší záložní větvi pouze z prvních čtyř ponechaných řádků. Není proto správné pro celý endpoint tvrdit „poslední čtyři body“. Řada má sestupné pořadí času.

Při alespoň dvou bodech je rychlost `(nejnovější hodnota − nejstarší hodnota řady) / rozdíl minut`. Pokud časový rozdíl není kladný, rychlost je 0. Při jednom bodu zůstává trend neznámý.

| Rychlost v mmol/l/min | Výstup |
|---|---|
| r < −0,2 | rapidly_falling |
| −0,2 ≤ r < −0,1 | falling |
| r > 0,1 | rising |
| Ostatní včetně −0,1 a0,1 | stable |

Přesně−0,2 je běžný pokles, nikoli rychlý. Rozdílná délka série může změnit klasifikaci: poslední čtyři konstantní body nevyloučí rychlý pokles, pokud čerstvá větev přidá starší vyšší pátý bod.

## Bodování a precedence

CGM příspěvek používá první splněnou větev; následující CGM větve se už nepřičítají.

| Vstup | Podmínka | Body |
|---|---|---:|
| CGM, první větev | hodnota<4,5 a trend falling nebo rapidly_falling | 40 |
| CGM, druhá větev | jinak hodnota<4,0 | 35 |
| CGM, třetí větev | jinak hodnota<5,0 a rapidly_falling | 25 |
| IOB | >2 U | 30 |
| IOB | jinak >1 U | 15 |
| Body Battery | <25, jinak <40 | 20 v obou větvích; liší se text. |
| Stres | >70 | 10 |

CGM je v mmol/l. Neznámá hodnota příspěvek nepřidá. IOB se čte z posledního uloženého IOBTimeline od now−10 minut; nepřepočítává se zde z dávek. Body Battery a stres se čtou společně z posledního legacy GarminRealtimeReading od now−15 minut. Ani jeden dotaz nemá horní now. Není zaručeno, že všechny vstupy vznikly ve stejném okamžiku; pro IOB a Garmin odpověď nevrací samostatná stáří.

Úroveň je critical od 70 bodů, high od 50, medium od 30, jinak low. Výstupní score se omezuje na 100. Z jednotlivých dostupných příspěvků může vzniknout například 60/high i bez jakékoli CGM hodnoty. Při úplné absenci vstupů vychází 0/low. **Low proto samo neznamená, že byla nepřítomnost rizika ověřena dostatečnými daty.**

Syntetické mezní příklady: stabilní CGM3,99 přidá 35 bodů, stabilní 4,0 žádné. CGM4,5 s běžným poklesem nepřidá 40; CGM4,49 ano. IOB přesně 2 U přidá 15, až více než 2 U přidá 30. Body Battery25 a39 přidají stejně 20, hodnota 40 žádné. Stres 70 nepřidá nic,71 přidá 10. Současný pokles nízkého CGM, IOB>2, BB<40 a stres>70 dávají 100.

Tato funkce neodesílá oznámení. [Monitor](../technika/prepocty-monitory.md) a [mobilní alarmová cesta](alarmy.md) mají vlastní hranice, přepínače a omezení opakování. Výstupní contributing_factors vysvětluje přičtené body; není náhradou informace o chybějících vstupech.

## CALC-NIGHT-HYPO-PATTERN — historická dvojice

Funkce pracuje v časovém pásmu profilu. Načte patnáct dní podkladů a zkoumá čtrnáct minulých večerů, dnešní večer ne. Zdrojem dávek je rapid, množství alespoň 1 U, nesmazaná dávka a is_prime přesně False. Toto je skutečný filtr; starší komentář o neexistujícím příznaku prostřiku již nepopisuje současný dotaz.

Pro jeden večer hledá dávku mezi 18:00 a22:00 včetně. Pro navazující noc hledá jednotlivý CGM bod pod 3,9 mmol/l mezi 22:00 a06:00 včetně. Bod musí následovat **přísně po dávce**, nejvýše však o180 minut. První vhodná dvojice započítá den jednou; další body či dávky téhož večera počet nezvýší. Should_alert je true od dvou dnů.

Průnik těchto podmínek je užší než celé uvedené noční okno. Nejpozdější večerní dávka je 22:00 a nejdelší odstup tři hodiny, takže nejpozdější odpovídající nízký bod je 01:00. Dávka 18:00 a bod22:00 spolu neprojdou, protože odstup je čtyři hodiny. Dávka 19:00 a bod22:00 projdou přesně na 180 minutách. Dávka 22:00 a bod22:00 neprojdou, ale 22:01 už časovou podmínku splní. Dávka 22:00 s bodem 01:01 neprojde.

CGM dotaz vylučuje ruční zdroj, kalibrace, uživatelem smazané body a budoucí čas. Záměrně nepřebírá statistický filtr quality_flag, nevyřazuje mock a neomezuje se na preferovaný senzor. Proto může vzorec reagovat na nízký bod jiné rodiny zdroje, který se nepoužil pro statistický souhrn. Aktuální dotaz dávky nemá horní now; jednotlivá minulá večerní okna ale další časový výběr omezují.

**Jeden nízký bod stačí.** Tento algoritmus nepoužívá [epizodové jádro s patnáctiminutovým trváním](epizody.md). Pattern_count není počet prokázaných epizod a neudává délku poklesu, závažnost, úplnost nočního záznamu ani pravděpodobnost opakování. Bez odpovídajícího podkladu vrací 0 a false; to samo nepotvrzuje bezproblémové noci.

## Důkaz a jeho hranice

126 izolovaných kontrol společné sady zahrnulo původní výběr CGM, bodování, profilové časové okno, podmínky noční dvojice a další čtecí operace routeru. Vstupy byly syntetické, SQL běželo jen v RAM SQLite a navazující externí čtečky byly výslovně nahrazené. Celá sada není 126 klinických scénářů ani studie účinnosti.

V této dokumentaci není doložena kalibrace skóre na pravděpodobnost, senzitivita/specifita nočního vzorce ani přenositelnost vah do jiné populace. Hodnoty prahů jsou přesně popsány jako rozhodnutí implementace. Doručení, souhlas, oprávnění a chování zařízení zůstávají samostatnými částmi řetězce.
