# Serverové ukazatele možné nemoci

Modul `sick_day_service.py` vybírá informativní severity z uložených Oura nočních údajů a sestavuje jeden český text. Sám nečte aktuální CGM, nepočítá dávku, neprovádí změnu dávky a nepotvrzuje diagnózu. Klinické odkazy a prediktivní tvrzení v úvodním komentáři nebyly v tomto dokumentačním bloku ověřeny ani převzaty jako autorita. Tři individuální funkce popisuje [reference](../reference/backend/ukazatele-mozne-nemoci.md).

Vstupním dnem je lokální kalendářní dnešek zóny profilu, s fallbackem přes nastavenou zónu na Europe/Prague. Sleep query sahá od today−8 do today včetně, tedy až devět kalendářních dat. Potřebuje alespoň tři celkové řádky, první nejnovější je hodnocený a zbytek baseline. Pro baseline HRV i průměrný tep se vezmou truthy hodnoty; bez jedné z těchto řad výsledek není. Proto minimum tří řádků neznamená tři baseline noci. Hodnocená noc smí být přesně tři kalendářní dny stará, starší se zaloguje a odmítne.

Zdejší zacházení s chybějícími údaji se liší od MorningStrain: latest teplota `or0`, HRV a tep `or baseline mean`. Také nula se sloučí s náhradou a nevzniká unknown seznam. Z HRV se tvoří relativní pokles, z tepu relativní růst; nekladná baseline vede k nule podílu. Jde o bezrozměrné podíly, ve výstupu se násobí 100 na procenta. Zdrojové HRV/tep se jednotkově nepřevádějí, teplotní odchylka má zdrojově škálu °C.

| Stupeň | Pořadí a skutečné podmínky |
|---|---|
| urgent | temp>0,8 nebo temp>0,5 a HRV drop>15 % |
| alert | Jinak temp>0,5 nebo HRV drop>20 % nebo RHR rise>10 % |
| warning | Jinak temp>0,3 a HRV drop>10 %, nebo v další větvi temp>0,3 či HRV drop>15 % |
| bez výsledku | Žádný trigger; funkce vrátí None |

Všechna porovnání jsou přísná `>`. Hranice rovnosti nelze přepsat na `>=`. Tyto hodnoty jsou kontraktem implementace, nikoli nově schválenými klinickými prahy. Readiness a sleep score jsou jen doplňková metadata; severity je nepoužívá. Readiness se navíc načte jako nejnovější řádek uživatele bez datumové vazby na sleep nebo today, takže jej nelze nazývat readiness téže hodnocené noci.

Textové ukazatele používají prahy teplota>0,3, HRV drop>10 % a tep rise>10 %, tedy částečně jiné než samotný vznik severity. Hodnoty se formátují česky, teplota na jednu desetinu a procenta na celé číslo. Warning má nadpis Tělo pod zátěží, ostatní severity řetězce Možná nemoc; helper nevaliduje enum. Šablona textu je pro všechny stupně shodná, recommended_actions obsahuje jedinou tutéž větu. Konstanta 11,1 v textu není další test aktuální CGM ani dávkový algoritmus. Funkce nemá locale parametr a nevytváří jazykovou volbu.

API `/api/v1/oura/sick-day-check` předává existující slovník beze změny. None ze služby změní pouze na `detected=false`. Tím se nerozliší nedostatečná baseline, stará data a chybějící trigger; false není potvrzení normálního zdravotního stavu. Route ani služba nemají vlastní obecný catch. Při úspěchu nebo stale stavu služba loguje, DB pouze explicitně čte a nemá vlastní add/update/commit/rollback. Jednotlivé dotazy nemají zaručený vlastní atomický snapshot.

Mobilní klient parsuje text a nadpis a pro starší server má vlastní fallback. Současný dashboard load uloží nový stav jen při detected=true, takže samotný negativní výsledek není z tohoto úseku důkazem odstranění už uloženého banneru. Kalkulačka chybové čtení ignoruje a ukládá informativní text do svého stavu. Tato omezená četba callerů není zkouška vykreslení ani doručení upozornění.

## Stav ověření

Celý vlastní zdroj a všechny individuální významy prošly zdrojovým čtením a jeho nezávislou kontrolou 24.10.2026. Jde o implementační rozbor;nevykonávala se aplikace,skutečná data,DB/SQL,HTTP nebo testy. Přezkum primárních odborných podkladů probíhá samostatně. Úvodní komentář,produktový text a vlastní číselné prahy nejsou klinickým schválením této dokumentace.

<a id="calc-sick-day-indicator-selection"></a>
## Volba informativního stupně možné nemoci

**ID `CALC-SICK-DAY-INDICATOR-SELECTION`.** Oura teplotní odchylka v°C,HRV a průměrný tep relativně k baseline;lokální datum. Sleep/readiness jsou doplňková metadata,ne severity trigger.

Dotaz pokrývá today−8..today a vyžaduje nejméně 3 řádky včetně hodnocené noci; noc stará přesně 3 dny se přijme. Baseline vybírá truthy hodnoty. Chybějící nebo nulovou teplotu nahradí 0, HRV a tep průměrem baseline. Urgent: teplota > 0,8 nebo (teplota > 0,5 a pokles HRV > 15 %); jinak alert: teplota > 0,5 nebo pokles HRV > 20 % nebo růst tepu > 10 %; jinak warning: (teplota > 0,3 a pokles HRV > 10 %) nebo teplota > 0,3 nebo pokles HRV > 15 %. Všechny meze jsou ostré. None zahrnuje nedostatečná i stará data a nepřítomnost spouštěcí podmínky; route jej převádí na detected=false.

Rovnost 0,8 sama není urgent;vše závisí i na dalších podmínkách. Textový práh HRV 10 % není samostatným severity triggerem. Readiness nemusí patřit stejné noci a severity neovlivní. Statický příklad,bez nového vykonání.

Detekční název a detected=false nejsou důkaz nemoci nebo zdraví. Konstanta 11,1 je jen část produktového textu,nikoli další podmínka aktuální glykémie. Funkce dávku nemění;šablona není touto dokumentací klinicky schválena.

[Odborný přezkum a matice tvrzení](../medicina/ranni-zatez-nemoc-upozorneni.md) doplňují cílenou kontrolu komentářů a současných textů. Zkrácené citace Grant/Stone zůstávají neidentifikované; false ani nezobrazený banner nemoc nevylučují. Severity je aplikační označení, nikoli klinická triáž.
