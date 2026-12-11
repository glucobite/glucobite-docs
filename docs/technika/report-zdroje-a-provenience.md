# Zdroje dat a význam počtů v reportu

[Technika](README.md) · [Reporty](reporty.md) · [Uživatelský návod](../uzivatel/report-a-sdileni.md) · [Reference sedmi definic](../reference/backend/report-zdroje-metadata.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-zdroje-metadata-20261023)

Úvodní přehled zdrojů pomáhá čtenáři zjistit, z čeho se zpráva skládá a které části chybějí. Není to nezávislá kontrola spojení se zařízením ani jednotná tabulka počtu skutečně naměřených dnů každé metriky. Jednotlivé řádky mají různé jmenovatele a některé přebírají souhrnný počet příbuzných dat.

## CALC-REPORT-SOURCE-DISPLAY — od období k popisnému řádku

Hlavní builder předává počty a vybrané zdroje do `_build_data_sources_used`. Ta sestaví dvanáct řádků se společnými poli `source`, `source_label`, `days`, `available`, `unit`. Pole days tedy nemusí znamenat dny. Renderer podle jednotky použije dny, noci nebo počet událostí.

| Řádek | Zdroj/název v tomto přehledu | Co znamená počet |
|---|---|---|
| CGM | Dodaný primární zdroj, případně řetězec segmentů | Zaokrouhlený ekvivalent plně pokrytých dnů |
| Inzulin | Statický název NovoPen 6 NFC | Celá délka období, pokud main našel alespoň jednu rychlou dávku |
| Jídla | Ruční zadání | Počet předaných jídel, jednotka x; main používá zobrazený počet uzavřených dnů |
| Spánek | Dodaný primární zdroj z per-nočního sloučení | Počet předaných nocí, jednotka noci |
| Tepová frekvence | Health Connect | Dny HC tepové řady; nepopisuje veškerý tep Garmin |
| Stres | Garmin | Různá místní data se známým stresem v období |
| Body Battery | Garmin | **Stejný počet jako stres**, nikoli vlastní počet dnů Body Battery |
| Kroky | Zdroj předaný resolverem | Předaný počet dnů s kroky |
| HRV / teplota / SpO2 Oura | Oura Ring | Všechny tři řádky přebírají stejný zobrazený počet dnů Oura |
| Krevní tlak | Ruční měření | Počet předaných měření, jednotka x |

Statický název inzulinu neověřuje původ každé dávky. Samotný řádek tudíž nedokládá, že všechny dávky období vznikly NFC načtením. Stejně tak společný počet Oura není samostatné ověření platného HRV, teploty a SpO2 každý uvedený den. Přesnost těchto metrik je nutné posuzovat v jejich vlastní části zprávy a podle jejího skutečného výběru dat.

## Tři stavy dostupnosti

U řádků wearables se dostupnost určuje ze společného registru podporovaných zdrojů:

| available | Význam v implementaci | Výsledek tabulky |
|---|---|---|
| True | Předaný počet je kladný | Název zdroje a počet s jednotkou |
| False | Počet je nulový a podporovaný zdroj je používán/připojen bez dat; také kompatibilní větev bez přehledu | „data chybí“ |
| None | Nulový počet a žádný podporovaný zdroj není používán ani připojen | Řádek se vůbec nevykreslí |

Kladný počet má přednost před kontrolou stavů přehledu. To je skutečné pořadí vyhodnocení, nikoli další ověření jeho správnosti. Barevná tečka je zelená až od pěti dnů; dostupný řádek s menším počtem zůstává oranžový. Chybějící data jsou rovněž oranžová. Barva zde není diagnóza ani měření poruchovosti sběru.

Tepová frekvence má podporovaný zdroj pouze Health Connect. Používání Garmin samo o sobě proto tento HC řádek neoznačí jako chybějící. Ostatní metriky přebírají podporované zdroje z registru priorit, nepřepočítávají znovu vítěze resolveru.

## CGM: ekvivalent dnů, úseky a názvy

Při kladné délce období platí:

`zobrazené dny CGM = round(délka období × pokrytí v procentech / 100)`.

Ve čtrnáctidenním období při 50% pokrytí vznikne 7. Tento výsledek neříká, že přesně sedm kalendářních dat obsahovalo měření. Při 1% pokrytí vyjde 0, ale available zůstane True, protože pokrytí je kladné. Python round u přesné poloviny používá zaokrouhlení k sudému celému číslu. Jde o popisný ekvivalent; vlastní definici [pokrytí a výběru CGM](report-cgm-vyber-a-pokryti.md) toto sestavení nemění.

`_cgm_source_label` mapuje prefix dexcom na Dexcom a libre na FreeStyle Libre 2+. Chybějící nebo prázdný název používá historický Libre popisek. Z takové výchozí hodnoty nelze dovodit nově ověřený model senzoru. Neznámý řetězec se zachová a prefixy rozlišují velikost písmen.

Původní vlastnické úseky jsou polootevřené `[začátek,konec)`. Pro zobrazení se oříznou na reportové období v reportové zóně. Datum „do“ vzniká odečtením jedné sekundy od výlučného konce; pro běžnou půlnoční hranici jde o poslední zahrnutý den. Počet dnů segmentu je rozdíl těchto kalendářních dat plus jedna. Počet points se pouze převezme ze segmentu; po ořezu se znovu nepočítá.

Kadence v minutách je `round(1440 / expected_per_day, 1)`: 288 očekávaných bodů za den znamená 5 minut, 1440 znamená minutu. Neznámý nebo nulový očekávaný počet dává neznámou kadenci. Samotný payload nepřevádí kadenci na nově změřené pokrytí.

Při více segmentech se sestaví řetězec lidských názvů, například FreeStyle Libre 2+ → Dexcom. Sousední stejné názvy se potlačí. Příznak multi_source však znamená **více segmentů**, nikoli počet různých modelů či různých lidských názvů. I dva segmenty Dexcom mohou mít multi_source=True a jediný název Dexcom. Neplatný segment uvnitř zpracování způsobí zalogování a prázdný celý payload; předchozí platné segmenty se nevrátí jako částečný výsledek.

## Uzavřené dny R-1.9: zobrazení a analytický vzorek

R-1.9 upravuje popisný počet, nikoli původní analytická data. U denního seznamu Oura se počítají položky s datumem před dnešním místním datem a výsledek se omezí dosavadním počtem. Seznam není deduplikován. Prázdný čitelný seznam znamená známou nulu. Nečitelný seznam nebo jediná vadná položka obnoví celý dosavadní počet, ne částečný součet.

U přehledu nositelných zdrojů se použije registrovaný count_data_days s horní mezí `period_to − 1 µs`. Každému zdroji se doplní days_closed_r19, souhrnná věta se obnoví z tohoto počtu, ale původní days a state zůstanou pro další analýzu stejné. Vynechaný či neznámý zdroj si ponechá dosavadní počet. Při selhání counteru zůstane dosavadní počet a provede se log a pokus o rollback. Lookup a sestavení souhrnné věty leží mimo tento záchyt; nelze slibovat odolnost vůči všem neplatným tvarům vstupu.

Tato úprava neznamená automatické odstranění dneška z každého souvisejícího analytického výpočtu. Rozlišení zobrazeného počtu a analytického období je již evidované ve FIND-D3-41; nevzniká z něj nový duplicitní nález.

## Konkrétní omezení Body Battery — FIND-D3-672

Hlavní dotaz `_stress_days` počítá různá místní data Garmin realtime záznamů se známým stress. Nepodmiňuje je známým body_battery; oba modelové sloupce jsou samostatně nullable. Hlavní call tento stresový počet předává do metadat a řádek Body Battery jej přímo použije i pro dostupnost, je-li has_garmin=True.

Syntetický úzký důkaz původního dotazu, hlavního callu a tabulkového cyklu ukázal: explicitní paměťová odpověď stress_days=3 bez vstupu platnosti Body Battery dá řádek Body Battery s Garmin (3d). SQL se pouze kompilovalo, žádná skutečná databáze se nečetla a nebyl prokázán konkrétní pacientský výskyt. Doložená implementační mez je přesná: **údaj v tomto řádku není nezávislým počtem dnů se známou Body Battery**. Aplikace se při dokumentování neměnila.

## Ověření a jeho rozsah

Prošlo 74 společných syntetických kontrol sedmi původních reportových definic, původních čistých funkcí registru a priorit, úzkého hlavního dotazu/callu a původního tabulkového cyklu. Registrové názvy pocházely z původních literálů. Count callbacky, log a rollback byly výslovné paměťové náhrady; modelové symboly byly neprůhledné nosiče a SQL se jen kompilovalo pro PostgreSQL. Jediný jazykový helper pro noci byl při úzkém HTML ověření výslovný nosič, proto z něj nevyvozujeme ověření celého překladu.

Nevznikl nový test skutečného účtu, připojení, databáze, celého reportu, telefonu, prohlížeče či nasazení ani klinické převzetí. [Podrobnosti ověření](../vyvoj/overeni-dokumentace.md#overeni-report-zdroje-metadata-20261023).
