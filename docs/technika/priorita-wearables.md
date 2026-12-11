# Výběr denní hodnoty z hodinek a prstenu

[Technická příručka](README.md) · [Integrace a data](data/integrace.md) · [Proaktivní výpočty](../medicina/proaktivni-signaly.md) · [API](../api/operace/wearables.md) · [Reference](../reference/backend/priorita-wearables.md)

Služba wearable_source_priority rozhoduje, kterou uloženou denní hodnotu převzít při současné přítomnosti více zdrojů. Každý den a každou metriku řeší zvlášť. Hodnoty různých zařízení nesčítá a nevybírá automaticky nejvyšší číslo. Výsledek vždy nese zdroj, aby bylo možné vysvětlit změnu při přechodu zařízení.

Vlastník: serverová integrace wearables. Aktuální služba a router mají 21 nových významových karet. Celek byl ověřen 73 kontrolami se skutečnými SQL dotazy nad SQLite v paměti a čtyřmi původními ORM modely; jejich již existující reference se nezapočítává znovu. Adaptována byla společná Base a JSONB jako JSON, doplněny explicitní nosiče registru, identity a časového kontextu. Nejde o skutečný přenos z hodinek, PostgreSQL migrace nebo klinickou validaci. [Platnost snímku](../zmeny/vydani.md).

## CALC-WEARABLE-SOURCE-RESOLUTION — rozhodovací pravidlo

Volající zadá vlastníka, metriku a interval kalendářních dat včetně obou konců. Každý zdroj poskytuje jeden sloupec jedné denní tabulky. Služba sama neřeší změnu časového pásma ani nepřesouvá noc; používá již uložený sloupec date. Odborný význam jednotlivých agregátů vzniká při sběru a ukládání, zde se pouze vybírají.

| Metrika | Jednotka | Výchozí pořadí a skutečné sloupce |
|---|---|---|
| sleep_duration | s | Oura.total_sleep_seconds → Garmin.sleep_duration_seconds → HC.sleep_duration_seconds |
| sleep_score | body skóre | Jen Oura sleep.score |
| hrv | ms | Jen Oura sleep.average_hrv |
| readiness | body skóre | Jen Oura readiness.score |
| resting_hr | tepů/min | Oura sleep.lowest_heart_rate → Garmin.resting_heart_rate → HC.resting_heart_rate |
| stress | body skóre | Jen Garmin.avg_stress |
| body_battery_high | body skóre | Jen Garmin.body_battery_high |
| body_battery_low | body skóre | Jen Garmin.body_battery_low |
| steps | kroky | Garmin.steps → HC.steps |
| calories | kcal | Garmin.calories → HC.calories |
| floors | patra | Jen Garmin.floors_climbed |
| active_minutes | min | Jen Garmin.active_minutes |
| distance | m | Jen Garmin.distance_meters |
| spo2_avg | % | Oura sleep.spo2_average → Garmin.avg_spo2 → HC.avg_spo2 |
| spo2_min | % | Jen Garmin.min_spo2 |
| spo2_measurements | počet | Jen Garmin.spo2_measurements |
| respiration_avg | dechů/min | Jen Garmin.avg_respiration_rate |
| respiration_min | dechů/min | Jen Garmin.min_respiration_rate |

Oura sleep znamená oura_daily_sleep, Oura readiness oura_daily_readiness, Garmin garmin_daily_data a HC health_connect_daily. Tabulka popisuje **schopnost resolveru číst sloupec**, nikoli potvrzení, že každá sestava či zařízení daný údaj opravdu posílá. Existující Garmin.sleep_score například tento resolver pro metriku sleep_score nečte; registr zde určuje pouze Ouru. Obdobně nemá samostatnou metriku okamžitého tepu.

Registr obsahuje 18 metrik a nemění měření na vzájemně fyziologicky totožná data. U resting_hr může například vítězit jinak definovaný agregát různých zařízení. METRIC_AGGREGATION vrací popisy, které má čtenář vidět vedle čísla. Konstanta RESTING_HR_GARMIN_METHOD_CHANGE označuje 27.8.2026 jako hranici historické metody; samotný resolver staré hodnoty nepřepočítává. Starší Oura sleep.score může mít vlastní historii opravy a záložní score_legacy_readiness; tento resolver čte současné score a sám historickou opravu neprovádí.

## Preference a záloha

Pořadí určuje explicitní argument priority, potom uživatelská preference a nakonec výchozí registr. Preference jen posouvá podporovaný zdroj dopředu. Ostatní zůstávají jako záloha; neznámý nebo pro metriku nepodporovaný zdroj do možností nepřibude.

Profilové preference mají ploché rodiny: sleep pro délku/skóre spánku/readiness, hrv pro HRV, hr pro klidový tep, steps pro kroky/kalorie/patra/aktivní minuty/vzdálenost, stress, bb pro obě Body Battery, spo2 pro tři saturace a respiration pro dechové frekvence. Mobilní aliasy oura_ring a garmin_ciq se převedou na oura a garmin. Přesné řetězce oura, garmin a health_connect jsou také platné. Auto, neznámé hodnoty, neřetězcové hodnoty a vnořený CGM slovník se ignorují. Parser neověřuje název rodiny; nepoužívaný klíč se však neuplatní ve výběru metriky.

Explicitní prázdný seznam priority znamená výchozí pořadí a již nevrací řízení profilové preferenci. Při duplicitě zdroje v explicitním seznamu rozhodne jeho poslední pozice. Mimo uvedené argumenty služba sama profil nenačítá; volající musí user_prefs předat.

Reportové obaly a denní API preference předávají. Proaktivní denní řady je záměrně nepředávají a používají výchozí pořadí. Core resolver zde také nečte připojení nebo záměr zařízení hlídat. Historicky uloženou hodnotu tedy sám nevyřadí jen kvůli odpojení. API se na dostupnost zdrojů ptá zvlášť při vysvětlování chybějícího výsledku.

## Nula, chybějící údaj a svědek měření

Resolver načte všechny podporované zdroje pro vlastníka a interval, nikoli jen první tabulku. None vyřadí. Nulu přijme bez další podmínky u floors, active_minutes, distance a spo2_measurements. U kroků nulu přijme pouze tehdy, když má **stejný řádek stejného zdroje** některý svědecký sloupec odlišný od None:

| Zdroj nulových kroků | Svědecké sloupce |
|---|---|
| Garmin | avg_stress, body_battery_high nebo body_battery_low |
| Health Connect | avg_heart_rate |

Podmínka svědka je pouze non-null. I svědek 0 nebo −1 v syntetickém řádku nulu propustil; nejde o validaci správnosti jeho hodnoty nebo spolehlivý důkaz doby nošení. Chybějící svědecký atribut modelu se přes getattr s fallbackem None vynechá. Chybějící hlavní sloupec metriky nebo chyba dotazu naopak nejsou tímto mechanismem zachyceny.

Doložená Garmin nula kroků vyhraje v běžném pořadí nad 8 000 kroky z HC. Garmin nula bez svědka umožní přechod k HC. Svědek HC nepotvrdí Garmin nulu. Pokud oba zdroje mají jen nulu bez svědka, den se pro steps nevrátí.

U ostatních metrik včetně calories nula není vybrána. Ani Garmin avg_stress nepovolí nulu calories, protože svědecké pravidlo je zde pouze pro steps. Jde o explicitní implementační politiku; tato karta z ní neodvozuje univerzální klinické tvrzení.

Nenulové záporné hodnoty obecný resolver neodmítá a sám nevaliduje fyziologické meze, konečnost, kvalitu nebo čerstvost. V jednotlivém zdroji se hodnoty ukládají do mapy podle date; případný duplicitní den by poslední vrácený řádek přepsal. Skutečné čtyři ORM modely mají unikátní user_id/date, což bylo v paměťovém testu také ověřeno. Výsledná mapa nemá slíbené chronologické pořadí, protože dny skládá ze setu.

## Spánek s fázemi je samostatný průchod

Resolve_daily_sleep používá stejné pořadí jako sleep_duration, ale vyžaduje **kladnou délku**. None, nula a záporná délka vedou k dalšímu zdroji. Tím se liší od obecného resolve_daily, který zápornou sleep_duration sám neodmítá.

Vítězný řádek poskytne duration, deep, rem, light a source. Chybějící fáze se nedoplňují z druhého zařízení. Je-li u Oury kladná délka a deep=None, nebude deep převzat z Garminu. Stejně tak zde není kontrola, zda součet fází odpovídá délce. Původ stejného řádku zabrání smíchání zařízení, sám ale nevaliduje konzistenci upstream dat.

HC má názvy sleep_deep_seconds/sleep_rem_seconds/sleep_light_seconds, Oura a Garmin deep_sleep_seconds/rem_sleep_seconds/light_sleep_seconds. Jednotkou všech vracených délek jsou sekundy. Resolver nepřepočítává datum spánku podle času usnutí či probuzení.

## Původ v delším období

Source_breakdown počítá dny, které poskytl každý zdroj. Primary_source vybere největší počet dnů; při rovnosti známých zdrojů rozhodne pořadí centrálního registru Oura, Garmin, HC, nikoli hodnota metriky ani metrická priorita. Prázdná řada vrací None.

Source_segments seřadí dny a spojí sousední dostupné body stejného zdroje. **Díra v datech úsek nerozdělí.** Dva Garmin dny vzdálené tři kalendářní dny vytvoří jediný úsek from/to s days=2. Days je počet přítomných dat, ne délka kalendářního intervalu. To_legacy_dict zachovává date/value/source pro starší reportové obaly; to_json přidává label zdroje.

<a id="cteni-api-a-omezeni-zon"></a>
## Čtení API a omezení zón

Denní endpoint odvozuje poslední datum podle zóny účtu, načte vlastní profilové preference a používá tento resolver. V současném kódu repozitáře (od revize `7542ac8a`) konstruuje i přehled dostupnosti zdrojů, který vysvětluje prázdné metriky, ve stejné zóně účtu a předá jí její název; profil bez zóny dál vede na Europe/Prague. Backend 1.52.0, nasazený 30. října 2026, přehled konstruoval s pevnou Europe/Prague: izolovaný handler s resolverem zóny Pacific/Honolulu tehdy předal pomocnému přehledu pražské půlnoci. Revizi `7542ac8a` obsahuje i nasazený backend 1.56.11 (8. prosince 2026, Sestava 1.0.0); poprvé byla nasazená s backendem 1.53.0 1. listopadu 2026. Šlo o nesoulad dvou časových cest, ne o důkaz, že samotné čtení denních řádků mění jejich date. [Stav vydání](../zmeny/vydani.md#run5-nenasazeno).

Bezpečnější výklad je rozlišovat datum hodnoty, zónu určení dneška a časový interval pomocné diagnostiky. [API reference](../api/operace/wearables.md) popisuje missing/not_configured a fallback při chybě přehledu. Celý centrální registr připojení a jeho výpočty dostupnosti mají samostatné pokrytí; zde byly jeho odpovědi explicitní náhrady.

73 kontrol dokládá všech 18 mapování, priority a fallback, nuly, svědky, vazbu vlastníka, obě časové hrany, spánkové fáze, unikátní den, provenienci a API varianty. Neověřuje obsah skutečné databáze, nasazení oprav historických dat ani měřicí přesnost zařízení. Klinický význam řady se musí posoudit podle konkrétního zdroje a jeho metody, ne jen podle názvu sloupce.

[Centrální registr dostupnosti](registr-wearables.md) má vlastní dokončenou referenci 57 karet a77 kontrol. Jeho reportové stavy mohou zahrnovat historická data odpojeného či nehlídaného zdroje. Toto samostatné ověření nemění meze původní sady 73 kontrol denního API.


## Konkrétní spánkoví čtenáři reportu

[Reportové obaly a spánkové výpočty](report-spanek-bb.md) ukazují, že společná služba sama nezaručuje stejné předané volby všech čtenářů. Přehled fází a korelace délky spánku předávají preferenci, korelace hlubokého spánku a ranního vzestupu ji nepředává. Resolver ponechává neznámé fáze; následný přehled však chybějící REM/light u známého deep převádí na nulu. Jde o chování konkrétních volajících, nikoli nové pořadí v centrálním registru.
