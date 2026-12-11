# Souhrnné ukazatele a úplnost reportu

[Tok reportu](report-jadro-tok.md) · [Statistické vzorce](../medicina/statistiky.md) · [Asistent a výživa](report-asistent-a-zdroje-vyzivy.md) · [Reference](../reference/backend/report-jadro-zaklad.md)

Souhrnná čísla nevznikají všechna nad stejnými řádky ani stejným jmenovatelem. Počet dnů s CGM, počet dnů s dávkou a procento splněných podmínek úplnosti odpovídají různým otázkám. Následující výklad popisuje aktivní softwarovou cestu zdokumentovaného snímku, nikoli klinickou validaci dostatečnosti podkladů.

## CGM: nejprve zdroj, čas a počet bodů

Vstupem jsou chronologické čisté senzorové řádky po výběru jednoho zdroje na časový segment. Počet total_readings je počet těchto řádků. Pokrytí používá původní coverage helper, skutečné časové okno a senzorové segmenty s jejich kadencí. Z téhož výsledku se přebírají expected_readings_per_day, missing_hours, missing_days a sparse_time_percent. Počet dnů s daty se zvlášť počítá původním pravidlem alespoň 70% pokrytého času místního dne.

Při nula nebo jednom bodu se uvedené počty a pokrytí naplní, ale brána n>1 nepustí výpočet souhrnného průměru, SD, CV, GMI a pásem. V DTO pak zůstávají jejich numerické výchozí nuly, GRIzone green a standardní TAR None. Není to důkaz skutečně nulové glykémie, nulového rizika nebo žádného času nad cílem. Výstup vyžaduje návazné brány zobrazení.

Od dvou bodů se použijí časové váhy původního gs.vahy_casem oříznuté obdobím. Průměr a SD se zobrazují na dvě desetiny, CV na jednu. GMI se nejprve zaokrouhlí na jednu desetinu procenta a **teprve tento zaokrouhlený údaj** se převádí do mmol/mol a zaokrouhlí na celé číslo. Dva stejně vážené body 6 a 10 mmol/L dávají průměr 8, SD2,83, CV35,4%, GMI6,8% a 51 mmol/mol. Vzorec a obecné limity GMI mají [stávající výpočtové karty](../medicina/statistiky.md).

Osobní TIR/TAR používají cíle profilu. TBR<3,9, TBR<3,0, TITR3,9–7,8 a standardní TAR>10,0 zůstávají pevné. below_target_percent je osobní dolní pásmo a nesmí se automaticky nahradit TBR<3,9. GRI vstupuje se zaokrouhlenými **standardními** procenty, nikoli osobním TAR. U dvou bodů 12 mmol/L a osobního horního cíle 13 proto TIR=100%, osobní TAR=0%, standardní TAR=100% a GRI=80. Změna osobního horního cíle sama GRI nemění.

## CALC-REPORT-TDD-SUMMARY — zaznamenané dávky a jejich dny

Výběr dávek používá účet, is_deleted=False, is_prime IS False a interval podání `[od,do)`. Prostřik pera se nezapočítá. Klasifikaci typů dodává původní insulin_types: rapid a vyjmenované kompatibilní názvy rychlých inzulinů se porovnávají bez ohledu na velikost písmen; bazální skupina obsahuje long/slow. TDD má vlastní množinu typů, která zahrnuje i mixed. Neznámý typ do těchto součtů nevstoupí.

Denní TDD se seskupí podle místního data podání a každý den se zaokrouhlí na jednu desetinu U. Průměr TDD je průměr těchto denních hodnot, opět na jednu desetinu. **Dny bez zaznamenané TDD se do tohoto jmenovatele nedoplňují nulou.** Průměry rychlého a bazálního inzulinu používají počet stejných TDD dnů, nejméně 1, ale své vlastní částky. Proto report za 14 dnů s 20U v jednom dni a 20U ve čtvrtém dni dává průměr 20U/den se záznamem; ne 40/14U.

Bazální podíl je round(průměr_bazálu / průměr_TDD ×100,1), bolusový obdobně. Bez kladné TDD vznikne 0. Stav basal_status používá raw hranice <30=low,30..50 včetně=ok,>50=high. Jde o projektové popisné pravidlo, nikoli pokyn měnit léčbu. U samých mixed 40U je TDD40U, ale obě oddělené skupiny 0; součet rychlého a bazálního podílu proto nemusí být 100%. Komentář o přibližné rovnosti těchto součtů není univerzální invariant pro mixed.

Rychlé dávky se pro souhrn jídlo/korekce klasifikují podle `meal_event_id is not None`. Známá vazba znamená jídelní bolus; chybějící korekční. Počet korekcí / všechny vybrané rychlé dávky ×100 dává correction_ratio na jednu desetinu. Průměr částek jen korekčních dávek tvoří correction_avg_u na jednu desetinu U; bez nich 0. Ani časová blízkost jídla sama zde nepřepisuje uloženou vazbu. [Jiný proximální žebříček jídel](report-jidla-a-parovani-davek.md) má odlišný účel a pravidla.

## CALC-REPORT-MISSED-SUMMARY — uložené události možného vynechání

Tento blok není nový detektor nepodání dávky. Načítá uložené MissedBolusEvent v účtu a období, řadí sestupně a počítá všechny vybrané řádky. Konkrétní dotaz má horní mez **včetně** period_to; liší se tak od hlavního půlotevřeného CGM a dávkového výběru.

Jmenovatel missed_pct je počet dříve vybraných MealResponse řádků, nikoli počet všech jídelních událostí. Vzorec je round(počet_uložených_událostí / počet_MealResponse ×100,1), při nulovém jmenovateli 0. Poměr nemá strop 100%. Dvě uložené události a jedna odezva tedy aritmeticky dají 200%; to nelze vydávat za procento všech skutečných jídel bez inzulinu.

Detailní seznam obsahuje nejvýše 10 nejnovějších událostí, zatímco celkový počet zahrnuje všechny. Pro každý detail se dohledá jídelní událost podle id a použije její snapshot názvu; při nenalezení pomlčka. Uložený vzestup CGM se zaokrouhlí na jednu desetinu mmol/L, ale raw nula se kvůli truthy podmínce převede na None. Severity se pouze přebírá. Vznik původní události a doložení podání dávky jsou jiné kroky systému.

## CALC-REPORT-COMPLETENESS — čtyři nebo pět podmínek

Základ tvoří čtyři pravdivostní faktory:

- CGM pokrytí za období≥70%;
- alespoň jedna vybraná rychlá dávka;
- počet jídelních záznamů≥počet_dnů×0,3;
- alespoň jeden IOB záznam.

Pokud přehled zdrojů výslovně označuje Garmin jako not_used, pátý faktor se vynechá. Jinak se přidá podmínka alespoň jednoho Garmin záznamu. Při chybějícím či prázdném přehledu zůstává kompatibilní chování s pěti faktory. Completeness je počet splněných podmínek / počet zahrnutých podmínek ×100, na jednu desetinu. Bez používaného Garminu lze dosáhnout 100% ze čtyř; s připojeným Garminem bez dat stejné čtyři splněné podmínky dávají 80% z pěti.

Chybějící bazální dávka vyvolá upozornění, ale sama není pátou nebo šestou podmínkou. Proto může být completeness 100% i s varováním no_basal. Naproti tomu has_insulin_data konkrétně znamená rychlé dávky, nikoli libovolný inzulin v TDD. Bazál či mixed bez rychlé dávky tuto podmínku nesplní.

| Pole | Co skutečně vyjadřuje |
|---|---|
| valid_days | Počet vložených denních TIR položek; postačuje vybraný bod v daném dni |
| days_with_data | Zvlášť spočtené dny s alespoň 70% pokrytého času |
| cgm_coverage_pct | Pokrytí celého základního CGM období |
| completeness_pct | Podíl splněných čtyř/pěti podmínek |
| has_meal_data / has_iob_data / has_garmin_data | Nenulový příslušný analytický počet |
| warnings | Zprávy k uvedeným podmínkám a chybějícímu bazálu |
| degraded_sections | Vybrané zachycené chyby nepovinných sekcí, ne všechny možné potíže |

Některé kompatibilní analytické počty jídel, IOB a Garminu nemají stejnou horní mez jako hlavní CGM období. Jejich nenulovost proto sama neprokazuje přítomnost těchto dat právě v uzavřených dnech titulku. Zobrazované počty v řádcích zdrojů mají navíc [vlastní pravidla](report-zdroje-a-provenience.md). Skóre se také liší od [třífaktorového statistického API](statistiky-jidla-api.md) a od [individuální kvality wearables](../medicina/kvalita-dat-wearables.md).

## CALC-REPORT-PROFILE-CONTEXT — hmotnost, roky a aktuální parametry

TDD/kg je round(průměr_TDD / aktuální_profilová_hmotnost_kg,2), pokud existuje nenulová hmotnost a kladná průměrná TDD. Jinak zůstane None. Čitatel nadále znamená zaznamenanou TDD za dny s daty a hmotnost je dnešní profilová hodnota; nejde o váhový historický průběh každého dne. Například 40U a 60 kg dávají 0,67U/kg/den. Slovní interpretaci dodává samostatný helper; tímto během se nově neověřovala její klinická vhodnost.

Délka DM1 je počet dokončených roků od uloženého data začátku vzhledem k dnešnímu datu v reportové zóně. Den před desátým výročím vrátí 9, v den výročí 10. Pole dm1_unawareness_risk zůstává None; ze samotné délky onemocnění se zde neodvozuje nová kategorie rizika.

Profilový blok popisuje také dominantní typ aktivního inzulinu a aktuální DIA/vrchol z efektivních IOB nastavení. Typ nejprve určí nejčastější podtyp v mapování per, při absenci mapování z rozpoznaných názvů rychlých dávek, jinak použije NovoRapid. Je to souhrn současných parametrů, nikoli automatické tvrzení, že každá historická dávka měla právě toto nastavení. Tento výběr byl čten ve zdroji, nebyl nově celý vykonán v syntetickém testu.

Samostatný kompatibilní profilový gmi_hba1c_delta porovnává GMI se známou hodnotou a datem HbA1c v profilu. Odečítá procentní hodnoty a zaokrouhlí rozdíl na jednu desetinu. Abs(delta)≤0,3 dostane text Dobrá shoda, kladný větší rozdíl text GMI nadhodnocuje HbA1c, záporný GMI podhodnocuje HbA1c. Reliable je pouze podmínka počet_dnů_od_odběru≤120; tento konkrétní blok neodmítá záporný věk budoucího data. Příznak není nezávislý důkaz spolehlivosti měření nebo zaměnitelnosti GMI a HbA1c. [Samostatný přehled posledních laboratoří](report-laboratorni-souhrny.md) používá jiný výběr kandidáta a nesmí se s tímto profilovým objektem slít.

## Ověření a odborný stav

Původní vymezené bloky se vykonaly v 68 společných kontrolách s [asistentem a výživou](report-asistent-a-zdroje-vyzivy.md). Očekávání zahrnovala samostatně odvozené jmenovatele a hranice, prázdná data, jednu CGM hodnotu, duplicitu času, mixed, vazbu dávky, nepoužívaný Garmin, chybějící bazál, výročí a 120 dnů. SQL se pouze kompilovalo a jeho odpovědi dodala výslovná umělá data. Důkaz popisuje software; nenahrazuje klinické přezkoumání vlastních prahů či vhodnosti interpretací pro konkrétního člověka. [Přesný rozsah](../vyvoj/overeni-dokumentace.md#overeni-report-jadro-zaklad-20261023).
