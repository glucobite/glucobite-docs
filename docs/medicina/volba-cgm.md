# Výběr CGM v mobilu a informační neshoda senzorů

[Matematická příručka](README.md) · [Senzory – návod](../uzivatel/senzory.md) · [Čas a kvalita](cgm-a-cas.md) · [Alarmové brány](alarmy.md) · [Uložení priority](../technika/priority-zdroju.md)

**ID:** CALC-CGM-MOBILE-SELECTION, CALC-CGM-MOBILE-DISCREPANCY. Aktivní mobilní pravidlo vybírá vstup pro další části aplikace. Neodhaduje skutečnou glykémii sloučením senzorů a neověřuje jejich klinickou přesnost. Implementace: celý cgm_source_priority.dart a identity v cgm_source_liveness.dart; [úplná reference](../reference/mobile/priority-cgm.md).

## Vstupy, identity a validace

Každý bod má source, hodnotu v mmol/l, timestamp měření a isCalibration. V tomto nosiči není uživatel, příznak smazání ani kvalita senzoru. Odpovědnost za jejich filtrování nesou dotazy a adaptéry volajících. Selector sám hodnotu nepřevádí z mg/dl, neomezuje její fyziologický rozsah a neodmítá všechny nefinitní vstupy.

Známé identity jsou Libre a Dexcom. Libre slučuje libre_api, libre2, libre3, libre_ble, ble, nfc a historické juggluco_bridge. Dexcom slučuje dexcom_share a dexcom_g7. Ruční, testovací a neznámý štítek není kandidátem arbitráže těchto dvou rodin. Čerstvost se počítá jako rozdíl now − timestamp, tedy trvání mezi okamžiky, nikoli rozdíl zobrazených hodin.

## Aktuální hodnota pro obrazovku

1. Vyřadí se kalibrace a nerozpoznané zdroje.
2. Z každé identity se ponechá striktně nejnovější bod. Při shodném čase vyhraje první vstupní řádek, bez průměrování.
3. Kandidáti se seřadí podle katalogu Libre, Dexcom. Výchozí latest vybere nejnovější timestamp; při rovnosti zůstane Libre.
4. Při konkrétní preferenci vyhraje její kandidát, pokud stáří není větší než 15 minut. Přesně 15 minut je ještě přijato. Záporné stáří tímto krokem projde bez další dolní meze.
5. Chybějící nebo starý preferovaný zdroj nastaví fellBack a ponechá nejnovější dostupný bod. Pokud je jediný bod právě starý preferovaný senzor, chosen se tím nemusí změnit.
6. Samostatně se vyhodnotí informační neshoda mezi kandidáty. Při žádném známém bodu vznikne prázdný výběr s value=null.

Výsledná aktuální hodnota nemusí být čerstvá. Její zobrazení, povolení návrhu a povolení alarmu mají další podmínky; nenulový výsledek selektoru není jejich náhradou.

## Řady pro alarmy

Vyloučení kalibrací níže platí pro příznak skutečně předaný v `CgmRowLike`. Současný mapový převod pozadí jej nepřenáší; serverová položka označená jako kalibrační proto může přijít jako běžný bod. [Přesná mez této cesty](../technika/cgm-alarm-adaptery.md#kalibracni-priznak) rozlišuje schopnost selectoru a předaná pole (FIND-D3-676).

Alarmový vstup nejprve odmítne timestamp pozdější než now + 2 minuty. Přesně dvě minuty do budoucnosti ponechá. Potom použije výše popsaný výběr a sestaví řady jednotlivých identit bez kalibrací, sestupně podle času. Duplicitní epochové milisekundy v jedné identitě se zahazují s ponecháním prvního vstupu; mikrosekundově odlišná razítka mohou splynout. Samotný výběr kandidáta přitom porovnává přesný DateTime. U takových umělých vstupů se proto první bod alarmové řady může hodnotou lišit od kandidáta obrazovky.

| Situace | Mobilní výběr pro alarmové volající |
|---|---|
| Konkrétní priorita, její poslední bod nejvýše 15 min | Jedna řada preferovaného senzoru. Nižší číslo druhého senzoru samo prioritu nepřebije. |
| Prioritní starší/chybí, dostupný jiný senzor | Řada vybraného jiného zdroje; fellBack=true jen při skutečné změně identity. |
| Jen starý preferovaný bod | Řada může být vrácena, ale fellBack=false; navazující brána stáří rozhoduje zvlášť. |
| Latest a aspoň dva známé senzory s posledním bodem nejvýše 15 min | Každá čerstvá identita má vlastní řadu pro samostatné vyhodnocení. |
| Latest a jen jedna čerstvá identita | Jeden výběr; nevzniká mapa více zdrojů. |
| Žádná známá identita | Kompatibilní řada všech zbývajících nekalibračních bodů, i manual/server/mock, bez deduplikace. sourceId=null. |

Vícezdrojový režim neposuzuje všechny body historie jako čerstvé. O zařazení rozhodne poslední bod řady; zbytek historie se předá dál. AlarmTargets řadí jednotlivé zdroje od vyšší poslední hodnoty k nižší. Brány opakování, prahy, trend a predikce se provádějí následně. Drží se oddělené řady, nikoli trend vypočtený střídáním dvou senzorů.

Rozdíl proti serveru je záměrně popsaný: serverový select_for_alarm při latest a více čerstvých zdrojích vrací jednu nižší hodnotu pro svůj výstup, mobil předává více samostatných řad. Server také odmítá starý výsledek ve své alarmové funkci; mobilní selector tuto úplnou odpovědnost nepřebírá. [Serverová reference a filtry](../technika/cgm-zdroje-a-kvalita.md).

## Informační neshoda

Mobil porovnává jen kandidáty se stářím od −2 do +15 minut včetně. Dvojice musí být měřena nejvýše 10 minut od sebe. Pro nižší hodnotu L a vyšší H se použije:

~~~text
rozdíl = H − L
mez = max(1,7 mmol/l; 0,15 × L)
neshoda platí právě při rozdíl ≥ mez
~~~

Hranice se posuzuje před zaokrouhlením. Zobrazený rozdíl se zaokrouhlí na dvě desetinná místa. Při více než dvou kandidátech algoritmus porovnává nový syrový rozdíl s již zaokrouhleným rozdílem dosavadního vítěze; není to dokonale totéž jako maximum všech syrových rozdílů. Současný známý katalog má dvě identity. Toto omezení je relevantní pro budoucí rozšíření nebo přímé volání s vlastními kandidáty.

Serverová detekce má toleranci jedné minuty do budoucnosti, mobil dvou. Není proto správné bez rozlišení komponent napsat jedno společné okno. Oba mají stejný číselný práh rozdílu; tím se však neprokazuje stejný vstup ani stejné alarmové chování.

## Syntetické příklady

| Vstup | Očekávaný výsledek |
|---|---|
| Preferované Libre 5,0 před přesně 15 min, Dexcom 3,0 nyní | Vybere Libre; po dalších 1 s bez nového Libre vybere Dexcom. |
| Latest, Libre 3,0 před minutou, Dexcom 8,0 nyní | Obrazovka vybere Dexcom; mobilní alarmové výběry zahrnou obě identity odděleně. |
| Preferované Libre 5,0 s časem +121 s, Dexcom 3,0 nyní | Obrazovkový selector může zvolit Libre, alarmový jej před výběrem vyřadí. |
| Dva čerstvé body 5,0 a 6,699 | Rozdíl 1,699 je pod mezí 1,7, bez neshody. |
| Dva čerstvé body 5,0 a 6,701 | Rozdíl projde; výstupní delta je 1,70 mmol/l. |
| Dva čerstvé body 20,0 a 23,0 | Relativní mez je 3,0; rovnost ji splní. |
| Rozdíl 3,0, časy vzdálené 10 min 1 s | Dvojice se neporovná, bez ohledu na velikost rozdílu. |

Číselné hranice používají double; při přípravě očekávání je třeba odlišit matematickou rovnost od její binární reprezentace. Příklady jsou softwarové testy, nikoli doporučení konkrétního postupu léčby.

## Výzva k volbě priority

Otázka je skryta při konkrétní preferenci nebo méně než dvou známých čerstvých identitách dodaných volajícím. Latest se dvěma senzory znamená výraznou otázku, případně krátkou připomínku do skončení odkladu. Později ukládá teď + 24 hodin; jde o trvání, nikoli garantovaný budík či následující místní kalendářní den. Přesně v čase konce odkladu je stav opět ask. Výslovná volba latest se nerozlišuje od dosud nenastavené priority.

## Podklady a meze odborného odůvodnění

Prahy 15/10/2 minut, 1,7 mmol/l a 15 % jsou vlastní pravidla produktu. Komentář, který je zdůvodňuje obecnou hodnotou MARD a ISO 15197, není validací algoritmu. Veřejný rozsah [ISO 15197:2013](https://www.iso.org/standard/54976.html) se týká systémů měřících glukózu ve vzorku kapilární krve. Z něj nelze přímo odvodit mez neshody dvou kontinuálních senzorů v této aplikaci (SOURCE-CGM-ISO15197-SCOPE).

[Reiterer a kol., 2017](https://pubmed.ncbi.nlm.nih.gov/27566735/) zkoumají nejistotu MARD pomocí klinických dat a simulací; zdůrazňují závislost na návrhu a referenčních měřeních. Tento primární výzkum nedokládá práh GlucoBite ani automatický převod MARD na dvě směrodatné odchylky rozdílu dvou různých senzorů. Citace byla ověřena v abstraktu; přístup k plnému textu PMC blokovala kontrolní stránka. Počet a skladbu původního klinického vzorku z tohoto čtení nedokládáme (SOURCE-CGM-MARD-REITERER).

Vlastní odborné odůvodnění a ověření parametrů GlucoBite zůstává neuzavřené (FIND-D3-212). Absence hlášky proto není důkaz shody se skutečnou hodnotou ani normové přesnosti. Výstup nerozhoduje, který senzor je správný. Nejde o schválený diagnostický test či kalibraci.

## Stav kontroly

Celý mobilní algoritmus byl přečten a původní implementace prošla časovými, číselnými a stavovými příklady v dokumentačním ověření [122 kontrol priorit](../vyvoj/overeni-dokumentace.md#overeni-priority-zdroju). Tento počet zahrnuje také související preference a wearable UI metody; nejde o 122 klinických scénářů. Nebyl proveden nový test na telefonu, skutečné doručení oznámení ani odborné převzetí. Zdrojová a provozní platnost se řídí [přehledem vydání](../zmeny/vydani.md).
