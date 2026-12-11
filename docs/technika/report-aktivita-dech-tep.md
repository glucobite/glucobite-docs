# Kroky, dech, saturace a klidový tep v reportu

[Technický přehled](README.md) · [Reporty](reporty.md) · [Priorita zdrojů](priorita-wearables.md) · [Reference devíti definic](../reference/backend/report-wearable-schema.md) · [Datové struktury](report-datove-struktury.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-wearable-schema-20261023)

Tato část popisuje agregované denní údaje z nositelné elektroniky a jejich vztah k CGM. Korelace kroků není vyhodnocením konkrétní sportovní aktivity. Dech, saturace a klidový tep mají samostatné datové podmínky; přítomnost jedné metriky nezaručuje přítomnost ostatních. Jde o popis zaznamenaných dat, bez odvození diagnózy či změny dávky.

## CALC-REPORT-STEPS-CGM — kroky a denní glykémie

**Účel a implementace:** aktivní popis souvislosti z `calculate_activity_cgm`. Bere ID účtu, session, začátek jako datetime a preference zdrojů. Kroky mají jednotku počet za den, průměr CGM mmol/L a r je bezrozměrné. Hlavní report výsledek uloží do `advanced.activity_cgm`.

**Čas a zdroj:** resolver vybere pro každý den jeden zdroj od místního data začátku **do dnešního místního data včetně**. Funkce nemá argument `period_to`. Tím se její konec liší od jiných uzavřených reportových souhrnů. Pokud je celá denní řada kroků prázdná, použije Garmin realtime `MAX(steps)` po místních dnech od `since`; tato záložní query nemá horní časovou mez. Pokud nějaký den z resolveru existuje, jednotlivé díry se tímto fallbackem nedoplňují.

**Párování a výpočet:** známá nula kroků zůstává známým dnem. Pro příslušná místní data jedna CGM query počítá bodový SQL průměr s `CGM_SENSOR_ONLY`; není zde vlastní brána 70 % pokrytí dne. Různé zdroje kroků se v jednom dni nesčítají. Páry se řadí podle data a průměr CGM se zaokrouhlí na dvě desetinná místa před Pearsonovým výpočtem.

Je potřeba pět párů. r se zaokrouhlí na tři místa, nulový rozptyl vrátí dostupné r=0.0. Průměr kroků se zaokrouhlí na celé kroky. Každý pár nese `steps_source`; celkový zdroj je vybrán podle počtu dnů. Nedostatek párů vrátí `available=false`, zachované páry a původ, bez n. Následující druhá větev `n<5` je za toutéž předchozí kontrolou nedosažitelná.

**Příklad a omezení:** modelových 0/1000/2000/3000/4000 kroků a stejné dny s průměry 6/7/8/9/10 mmol/L tvoří pět párů a r=1. Vyřazení nuly by změnilo rozsah dat. Pět shodných počtů kroků naopak vrátí dostupné r=0, i když nulový rozptyl neumožňuje určit korelaci standardním vzorcem. Tato starší konvence se liší od moderního helperu vracejícího neznámé r. Současné HTML navazuje vlastním intervalovým výkladem; starší datový text není důkazem příčiny.

Výběr dnů, minimum pěti a zaokrouhlení jsou pravidla implementace. Tato evidence nepotvrzuje kauzální vztah, populační platnost ani změnu citlivosti na inzulin. [Korelační matematika a meze](../medicina/report-souvislosti.md).

## CALC-REPORT-RESTING-RESPIRATION — dech vůči vlastní starší řadě

**Účel a implementace:** aktivní popis v `_calc_breathing_block`, výstup `advanced.breathing.respiration`. Resolver samostatně vybírá denní minima a denní průměry podle preference zdroje. Jednotkou jsou dechy/min. Helper sám neověřuje nošení zařízení, čerstvost každého záznamu ani klinickou přesnost.

Při alespoň pěti dostupných denních minimech vznikne souhrn: `resting_avg` je prostý průměr **denních minim**, `resting_min` jejich minimum. `daily_avg` je jiná veličina, průměr samostatné řady denních průměrů. Nemusí vycházet ze stejných dnů ani stejných vítězů zdroje.

**Baseline a pořadí:** po seřazení dat se poslední tři pozorování porovnají se všemi staršími pozorováními. Starší část musí mít nejméně tři hodnoty. Teprve pak se počítá `mean(poslední_tři) − mean(starší) ≥ 2 dechy/min`. Porovnání používá nezaokrouhlené hodnoty, výpis se zaokrouhlí na jednu desetinu. Poslední tři znamenají tři dostupná pozorování, **nikoli nutně tři sousední kalendářní dny**. Baseline nemá pevnou délku sedmi dnů.

Pět hodnot umožní základní souhrn, ale po odečtení posledních tří zůstanou pouze dvě starší: `baseline`, `recent_3d` i `elevated_vs_baseline` zůstanou `null`. Nejde o výsledek „není zvýšený“. Šest hodnot 12/12/12/14/14/14 dá baseline 12, recent 14 a příznak true na hranici 2. Stejné hodnoty v týdenních rozestupech dají stejné rozhodnutí.

Minimum pěti/tří a rozdíl 2 jsou zde projektová pravidla. Výstup neuvádí interval nejistoty a sám nedokládá infekci ani potřebu změny léčby. Aktuální HTML používá neutrální text a u krátké baseline výslovně říká, že porovnání nelze udělat. Historické hodnotící barvy či kauzální vysvětlení nejsou současným stavem.

## CALC-REPORT-SPO2-DAILY — souhrn denních saturací

**Účel a vstupy:** samostatná část téhož helperu, procenta SpO₂. Resolver zvlášť získává denní průměry, minima a počty měření. Různé mapy se nepárují po společných dnech a nemusí mít stejné zdroje. Souhrn není průměrem všech surových vzorků váženým jejich počtem.

**Matematika:** avg je prostý průměr dostupných denních průměrů na jednu desetinu. Lowest je minimum samostatné řady denních minim, days počet denních průměrů, low_days počet nezaokrouhlených průměrů pod 95 %. Počet měření je součet `int(value)` zvláštní mapy počtů.

Průměr se vydá při známém součtu alespoň 30. **Zcela prázdná mapa počtů tuto bránu vypne.** Komentář zmiňuje Oura bez dodávaného počtu, podmínka v těle ale kontroluje prázdnou mapu, nikoli jméno zdroje. Neprázdná mapa se známou nulou je jiná větev: vrátí nedostatečný počet 0. Přesně 30 umožní vydání. Bez vydaného průměru zůstane `spo2_insufficient` s počtem a požadovanými 30.

Modelové denní průměry 95 a 94 % bez mapy počtů dávají avg 94,5 %, days 2, low_days 1 a neznámý počet měření. Jeden den s avg 94 % a známým počtem 29 průměr nevydá; při 30 jej vydá. Stejně jako práh low_days 95 je minimum počtu pravidlo programu. Z reprodukce neplyne klinická použitelnost zařízení, diagnóza ani populační norma.

### FIND-D3-659 — proč může vysvětlení malého počtu chybět

Helper může vrátit současně dostupný dech a `spo2_insufficient`. Současné HTML ale nejprve vstoupí do větve `breathing.available`; v ní nevypíše průměr nedostatečné saturace ani její upozornění. Větev s výslovným „saturace se měřila jen…“ je až následující `elif` a už se neprovede.

Původní helper nad modelem pěti dechových dnů a jedním měřením SpO₂ tak zachoval `spo2_insufficient.measurements=1`, ale původní úzký prezentační blok varování vynechal. Bez dechových dnů stejný počet varování vytvořil. Ztráta textu neznamená ztrátu metadat; nepřítomnost průměru v reportu přesto nemusí mít viditelné vysvětlení. Aplikace se touto prací neměnila. Nešlo o skutečná data, celý report ani telefon.

## CALC-REPORT-RESTING-HR — klidový tep jednoho převažujícího zdroje

**Účel a vstupy:** `_calc_resting_hr_block` bere účet, session, kalendářní rozsah, preference a přehled přítomnosti zařízení. Vyřešené denní hodnoty mají jednotku tepů/min. Nejde o zprůměrování různě definovaných klidových tepů přes zařízení.

Bez hodnot vrací stav `expected_no_data`, pokud je zdroj očekávaný, `not_collected`, pokud se nesbírá, jinak `unknown`. Hlavní hodnota zůstává neznámá. To se liší od naměřené nuly i od technického selhání. Přítomnost zařízení a dostupnost hodnot jsou dvě samostatné informace.

**Výpočet a původ:** za každý zdroj vznikne prostý průměr, minimum a maximum, zaokrouhlené na jednu desetinu. Primárním zdrojem je zdroj s nejvíce dny; při shodě rozhoduje pevné pořadí `SOURCE_IDS`, nikoli nově uživatelská preference. Hlavní číslo a rozsah se vezmou pouze z něj. Například Oura 50/60/70 a Garmin 100/100 dávají hlavní Oura průměr 60, nikoli směsných 76. `source_days=3`, zatímco `days=5` zahrnuje všechny vyřešené dny.

Denní řada, samostatné souhrny zdrojů a segmenty zachovají původ. `mixed=true` znamená více zdrojů; `switches` počet změn mezi segmenty dostupných dnů. Chybějící noc mezi dvěma dny stejného zdroje segment nerozdělí. Dva zdroje se stejným počtem dnů mohou mít hlavní zdroj podle registru, i když seznam preference začíná jiným zdrojem.

**Zlom Garmin metody:** dny do 27. 8. 2026 včetně a pozdější dny se počítají odděleně. `garmin_method_change` se objeví už při jednom dni před zlomem, i pokud období nemá novější Garmin den. Samotná přítomnost pole tedy neznamená, že řada v tomto reportu skutečně překročila zlom. Popis historické metody je evidence projektu, nikoli nová nezávislá validace fyziologické veličiny.

**Chyby a nouzová cesta:** helper výjimku nechytá a nevrací None. Úzký rodičovský try při selhání vytvoří `state=fallback` a použije známý Oura `avg_rhr` z dřívějšího bloku nebo neznámou hodnotu. Původ a důvod jsou přiznané a technická třída chyby se zapíše do degradací. Nouzová hodnota není neoznačenou náhradou téhož měřítka.

## Selhání sekce není běžné chybění dat

`_record_degraded` zapisuje do sdíleného seznamu pouze název sekce a třídu výjimky; zprávu s hodnotami výjimky neexportuje. Také zkusí strukturovaný log. Je to best effort: pokud selže logger po append, záznam v seznamu zůstane; pokud selže samotný sběrač, další logování se už neprovede. Funkce nededuplikuje, necommituje a chytá pouze `Exception`.

`quality.degraded_sections` tedy obsahuje doložená technická selhání nepovinných částí, zatímco běžně prázdný resolver může znamenat neznámá či nesbíraná data bez výjimky. Prázdný seznam degradací sám nedokazuje kompletní sběr všech metrik. [Datový kontrakt kvality](report-datove-struktury.md).

## Rozsah ověření a platnosti

Nových 58 syntetických případů společně pokrylo čtyři helpery, pět datových tříd, původní souhrny provenience a úzké rodičovské try i dechovou prezentační větev. Počet se nezapočítává zvlášť ke každé výpočtové kartě. Scalar resolver, přítomnostní registr, pořadí a popisky zdrojů byly výslovné paměťové nosiče; nejde o nové ověření celé centrální služby. Query se sestavily a kompilovaly pro PostgreSQL, ale nevykonávaly se nad DB.

Datové třídy běžely s Pydantic 2.14.0 dostupným v ověřovacím prostředí; tím není potvrzena verze na nasazeném serveru. Hodiny pro datum aktivity byly výslovně zastavené v paměti. Barvy a náhradní text v úzké prezentační reprodukci byly označené nosiče. Neběžela aplikace/config/skutečné modely, skutečné záznamy, účty, integrace, síť, ingest, celý builder/report/HTML/PDF, prohlížeč, telefon, cache, souběh, executor, nasazení ani klinické převzetí. Výpočtová shoda není klinická validace těchto souhrnů.
