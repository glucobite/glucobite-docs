# Denní profily reportu a chyba jednoduché extrapolace

[Reporty](reporty.md) · [CGM výběr a pokrytí](report-cgm-vyber-a-pokryti.md) · [Wellness](report-wellness.md) · [Reference řazení](../reference/backend/report-denni-profily.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-jadro-denni-profily-20261023)

Denní profil spojuje křivku CGM, značky podaných dávek, vzorkovanou IOB řadu a souhrn dne. Je součástí rozšířené větve hlavního reportu, která se spouští při více než deseti přijatých CGM bodech za období. Samotná přítomnost několika bodů v jednom dni ještě nezaručuje klinicky dostatečné pokrytí.

## CALC-REPORT-DAILY-PROFILES — vstupy a zobrazený den

Hlavní builder načte CGM, dávky a IOB za období, rozdělí je podle místního data pacienta a denní smyčka používá tyto připravené skupiny. CGM cesta pro křivku připouští i podezřelé řádky, aby bylo možné ve vykreslení zachovat skutečné mezery. Vlastní metriky používají jen čisté body podle původního `cgm_reading_is_suspect` a sdílené množiny ingest guardu.

| Výstup | Význam |
|---|---|
| date/date_label/day_name | Místní datum a popisek dne v reportové zóně |
| cgm_points | Všechny načtené body dne; podezřelá hodnota má y=None |
| reading_count | Počet čistých bodů, nikoli počet všech bodů křivky |
| tir_percent | Osobní cílové pásmo, časově vážené a zaokrouhlené na jednu desetinu |
| avg_glucose | Časově vážený průměr čistých hodnot, jedna desetina mmol/L |
| coverage_pct / missing_hours / expected_readings | Výstup původního CGM coverage helperu pro dané denní okno |
| low_coverage | Předané denní pokrytí je pod 70 % |
| has_hypo a související příznaky | Původní denní karta z detekovaných epizod a hodnot; epizoda přiřazená dni svého začátku |
| dose_points | Minuta, dávka na jednu desetinu U a původní insulin_type |
| iob_points | Vybrané IOB vzorky s hodnotou na dvě desetiny U |
| prediction_accuracy | Chyba jednoduché extrapolace vůči dostupným bodům o 30 minut později |

Den bez čistých bodů se do daily_profiles vůbec nevloží, i kdyby obsahoval pouze podezřelá měření. U dne s čistými body zůstanou podezřelé body v křivce jako mezery, ale nezvýší reading_count a nevstoupí do TIR či průměru. Nula tedy není náhradní kreslenou hodnotou takového bodu.

Časové váhy pro den vznikají původním `gs.vahy_casem` s denními hranicemi. Počet bodů není časová váha a osobní TIR není totéž co standardní TIR 3,9–10,0. [Definice časových vah](../medicina/cgm-a-cas.md) a [měřítka reportu](../medicina/statistiky.md) vysvětlují navazující matematiku.

## Minuty, dávky a IOB

Souřadnice x vzniká celočíselným počtem minut od cur_day. U načtených UTC timestampů jde o uplynulý čas vůči místní půlnoci. Při podzimním 25hodinovém dni proto může bod stále ve stejném místním datu mít x=1440 nebo více. Nelze automaticky přisoudit každému takovému bodu následující kalendářní den. Ověření doložilo původní výpočet x=1440 pro 23:00 místního podzimního dne; vykreslení celé osy telefonu či prohlížeče tím ověřeno nebylo.

IOB řada zachová první bod a další až po alespoň 15 uplynulých minutách od posledního uloženého. Nejde o interpolaci do pevných čtvrthodin. Například vstup v 0/10/15/29/30 minutách ponechá 0/15/30. Hodnota se zaokrouhlí na dvě desetiny. Dávkové body mají amount na jednu desetinu a zachovávají původní typ; denní smyčka sama znovu neklasifikuje typy ani nerozhoduje o vazbě dávky k jídlu.

## Co přesně měří prediction_accuracy

Jde o popis chyby jednoduché lineární extrapolace; tato denní část nemá nový modelový artefakt ani samostatné doporučení dávky. Čisté body se seřadí podle timestampu a pro každý sousední pár s odstupem `0<dt≤10min` se vypočte:

`slope = (aktuální hodnota − předchozí hodnota) / dt` v mmol/L za minutu.

`predikce = round(max(1.5, min(25.0, aktuální hodnota + slope × 30)), 1)`.

Chyba se započítá jen tehdy, pokud slovník skutečných čistých bodů obsahuje klíč `int(minuta aktuálního bodu)+30`. Časy jsou převedené na celé minuty; nejde o hledání nejbližšího bodu, interpolaci ani obecnou toleranci ±několik minut. Více bodů v jedné celočíselné minutě přepíše hodnotu slovníku posledním bodem při jeho sestavení. Při přesunu mezi dny se cíl nehledá v následující denní skupině.

Z absolutních chyb se vrátí:

- mean_error a median_error na jednu desetinu mmol/L;
- within_1_pct jako podíl chyb ≤ 1,0 mmol/L, zaokrouhlený na celé procento;
- n_predictions jako počet skutečně spárovaných chyb, nikoli všech vypočtených extrapolací.

Příklad: 6,0 v 0 min, 6,5 v 5 min a 9,5 v 35 min dává extrapolaci 9,5 a chybu 0. Pokud poslední bod přijde až v 36 min, tato předpověď nemá přesný cílový klíč a chyba se nezapočítá. Při velkém sklonu se porovnává už oříznutá a zaokrouhlená předpověď, nikoli původní neohraničená přímka.

Bez spárovaných chyb je prediction_accuracy prázdný slovník, ne potvrzená nulová chyba. Pomocné predikční body se v této smyčce vypočítají, ale **prediction_30_points se do reportu nevkládá**. Tyto případy ověřují software a jeho výběr párů, nikoli predikční vhodnost pro rozhodování o léčbě.

<a id="wellness-posledni-den-find673"></a>
## Vliv denního počtu na souhrnné Wellness — FIND-D3-673

Hlavní builder nejprve nastaví n jako celkový počet CGM bodů. U každého vloženého denního profilu stejnou proměnnou n přepíše počtem čistých bodů daného dne. Před voláním souhrnného Wellness ji na celkový počet neobnoví. Volání pak při n>1 předá standardní TIR, ale jinak osobní cgm.tir_percent; také cgm_readings dostane tento denní počet.

Rozhoduje tedy **poslední den, který skutečně obsahoval čisté body**, ne nutně poslední kalendářní den období. Prázdný nebo pouze podezřelý konečný den počet z dřívějšího profilu nepřepíše.

| Syntetická varianta 14denního období | Celkové body | Čisté body posledního neprázdného dne | Pokrytí | Předaný TIR | Původní skóre |
|---|---:|---:|---:|---:|---:|
| 13 plných dnů a jeden bod poslední den | 3745 | 1 | 92,9 % | Osobní 0 % | 40 |
| Stejná řada plus další stejně vysoký bod za 5 min | 3746 | 2 | 93,0 % | Standardní 100 % | 100 |

Všechny hodnoty CGM byly 9,0 mmol/L. Osobní rozsah byl 3,9–8,0 a standardní 3,9–10,0; žádná hypo ani Oura složka. Obě varianty splnily více než 10 bodů i pokryvovou bránu. Rozdíl 40/100 proto není zamýšleným přepočtem standardního TIR podle osobního cíle. Je doloženou návazností přepsané proměnné. Při shodě osobního a standardního cíle se tento konkrétní rozdíl neprojeví.

Ověření vykonalo celý původní denní while, původní počáteční přiřazení n, navazující původní Wellness call a skutečný původní helper. Načtení dat a jejich rozdělení do dnů byly explicitní syntetické vstupy; celý core, databáze, report či reálný pacient nebyly spuštěny. Aplikace se neměnila. [Souhrnné a denní Wellness](report-wellness.md) tento aktuální limit zohledňuje.

## Co bylo převzato

Prošlo 30 společných kontrol původních vymezených částí. Novou jednotlivou významovou kartu získal pouze callback řazení na 9539; hlavní core a jeho dalších sedm symbolů zůstávají mimo toto dílčí převzetí. Malé denní fixtures ověřují přímo smyčku a netvrdí, že by se celý report s několika body dostal přes svoji nadřazenou bránu. Samostatná velká reprodukce nálezu ji splňuje.

Kontroly zahrnují chybějící/suspect data, zachované mezery, osobní TIR, váhy/pokrytí, predikční odstupy a přesné minuty, ořez a rounding, IOB výběr, dávkové body a souřadnici přechodu času. Původní klinické/coverage pomocníky jsme nepočítali jako nové karty. Jazykový popisek všedních dnů byl explicitní nosič; celé překlady, vykreslení, DB query, API, účet, telefon, síť, cache, souběh, nasazení ani klinické převzetí tím ověřeny nebyly.
