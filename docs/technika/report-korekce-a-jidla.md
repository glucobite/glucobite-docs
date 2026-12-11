# Hodnocení korekcí, skupiny jídel a PPG souhrn

[Technika](README.md) · [Reporty](reporty.md) · [AUC jedné odezvy](../medicina/auc-odezva-jidla.md) · [Časové CGM bloky](report-cgm-casove-bloky.md) · [Reference devíti definic](../reference/backend/report-korekce-jidla-bloky.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-korekce-jidla-bloky-20261023)

Tři reportové výstupy používají rozdílné jednotky a jmenovatele. Korekce se hodnotí po dávkách s následným měřením. Žebříček jídel seskupuje odezvy s dostatečným pokrytím v 90 dnech. PPG shrnuje známé vrcholy čistých jídel vybraného období. Jejich procenta nejsou vzájemně zaměnitelná ani samostatným důkazem správnosti dávkování či účinnosti konkrétního jídla.

## CALC-REPORT-CORRECTION-EVALUATION — poslední měření a senzorová epizoda

Hlavní builder pro korekce načítá kombinaci původního CGM_SENSOR_ONLY a jediné výslovné ruční výjimky `glukometr_pro_korekce_clause`: source='manual' a is_deleted=false. Tato výjimka sama nemá vlastní quality či kalibrační podmínku. Po načtení rozdělí řady podle source. Tento kontrakt nedokládá nezávisle přesnost či klinickou validitu ručního měření.

Čistá funkce `vyhodnot_korekce_b241` používá:

1. **Jídlo od dávky do +3 h včetně** korekci vyřadí; zahrne i simultánní jídlo.
2. Hledá měření v **[+30 min,+3 h]**, oba kraje včetně. Bez bodu se korekce nehodnotí.
3. Koncem je **poslední měření** ze senzoru nebo glukometru; žádný průměr či minimum.
4. „Do hypa“ znamená, že původní senzorová hypo epizoda svými pozorovanými nízkými timestampy zasahuje do okna. Epizody se vytvářejí jen z řady senzoru.
5. Pokud taková epizoda není, konec v **3,9–10,0 mmol/L včetně** se počítá jako úspěch.

Ruční nízký bod sám nevytvoří senzorovou epizodu, ale může být nízkým hodnoceným koncem, který nesplnil úspěch. Proto součet úspěšných a „do hypa“ nemusí být počet všech hodnocených. Tentýž bod nebo epizoda může hodnotit více překrytých korekcí; nezávislost se nekontroluje.

Řazení kombinované řady je stabilní a senzorová řada se vloží před ruční. Při **stejném posledním timestampu** tak vyhraje ruční bod vložený později. Nejde o nový obecný výběr senzoru ani o klinicky validovanou prioritu přesnosti.

Společné jádro hypo je [časově vážené](report-epizody-zotaveni-frekvence.md). Nelze tvrdit, že každá epizoda vyžaduje určitý počet čtení: například jeden patnáctiminutový historický bod může podle původních vah splnit 15minutovou podmínku. Komentář „jedno čtení nestačí“ není univerzální náhradou skutečného algoritmu.

Výstupem jsou čtyři počty: vyhodnocene, uspesne, vyrazene_jidlo a do_hypa. Procento až hlavní builder počítá z hodnocených korekcí; bez nich má kompatibilní raw 0. Samotná nula bez jmenovatele nesmí být vykládána jako změřená nulová účinnost. Čistá funkce nemá IO ani zápisy, vstupy nemění, neplatné časy/hodnoty ale mohou propagovat chybu.

## CALC-REPORT-MEAL-RANKING — skupiny a vrcholy jídel

### Výběr a vykázané vynechání

Query používá **[reference_dt−90dnů,reference_dt)** podle času jídla, nikoli calculated_at odezvy. Musí jít o účet, nesmazané jídlo, čistou odezvu se známou AUC a známým pokrytím **alespoň 70 %**. Práh je původní sdílená konstanta Meal AUC, zde se nevytváří vlastní kopie ani se pokrytí znovu neměří.

`_pocet_jidel_pod_pokrytim` má stejné základní omezení a počítá jinak způsobilé odezvy s pokrytím None či pod 70. Nejde o počet všech nezaznamenaných nebo nečistých jídel, chybějících odezev či odezev bez AUC. Hlavní builder tento počet předá jako sourozenecké pole seznamu, aby renderer mohl vynechání přiznat.

### Přesný klíč skupiny a čísla

Klíčem je **(meal_id,meal_name_snapshot)**. Stejné ID s jiným historickým názvem proto vytvoří dvě skupiny, nikoli jednu. Legacy události bez ID se seskupují podle názvu, prázdný název se přejmenuje na Neuvedeno. Skupina se zahrne od **dvou výskytů**; renderer tabulky následně požaduje alespoň **dvě skupiny**, takže tyto dvě brány se nesmějí zaměnit.

AUC průměr a medián jsou na jednu desetinu v mmol/L·min. Výskyty mají stejnou váhu; není přepočet na porci, gramy či množství inzulinu. Průměr vrcholu používá jen známé peaky, na jednu desetinu. `last_seen` je formát přímo z dodaného timestampu bez nového lokálního převodu.

Podíly mají společný jmenovatel **výskytů se známým peakem**:

    success_count = počet peaků ≤ osobní horní mez
    tar_count = počet peaků > osobní horní mez
    procenta = příslušný počet / počet známých peaků ×100

Zaokrouhlují se na jednu desetinu. Bez známých peaků jsou obě procenta None, nikoli naměřená 0. Počet výskytů může být vyšší než jejich peakový jmenovatel. Přesně 10,0 při osobní mezi 10,0 patří do success části; to se liší od níže uvedeného PPG `<10` pravidla.

### Trend a první desítka

Od tří výskytů se porovná průměr první a poslední třetiny v načteném časovém pořadí; velikost třetiny je max(1,n//3). Procentní změna dělí max(první_průměr,1). Pokles nejméně 10 % vrací raw improving, růst nejméně 10 % worsening, jinak stable. Při první AUC pod 1 jde stále o tento vlastní jmenovatel, ne obvyklou relativní změnu z nuly.

Aktuální HTML raw improving/worsening překládá neutrálně jako „AUC klesá/roste“, bez starého závěru o lepší či horší kompenzaci. Skupiny se seřadí podle **průměrné AUC sestupně** a ponechá se jen prvních deset. Teprve nad touto desítkou se dopočítává contribution.

### FIND-D3-669 — počet výskytů není celkový čas nad rozmezím

`tar_contribution_pct` je:

    100 × tar_count této skupiny / součet tar_count pouze skupin v top10

Není to čas CGM v hyperglykémii, nepočítá trvání a nezahrnuje všechny jiné skupiny mimo top10. Dvě skupiny s počty nad mezí 2 a 1 daly **66,7 % a 33,3 %**. Původní `_agg_row` přesto vypsal tooltip „67 % celkového času v hyperglykémii“ a původní top box „největší podíl na čase nad rozmezím“.

Oba původní úzké HTML úseky byly skutečně vykonány po původní agregaci. U jedenácti stejně četných skupin po řezu zůstalo deset a každá dostala 10 %, protože jmenovatel už neobsahoval jedenáctou. Nejde o důkaz skutečného pacientského času ani celého reportu. Příručka číslo označuje jako podíl počtů v omezené desítce; kód ani tooltip se neopravovaly.

Bez jakéhokoli TAR počtu používá contribution fallback 0 i když mohou chybět známé peaky. Výklad musí zároveň zkontrolovat známý peakový jmenovatel a samotné tar_rate, ne číst příspěvek 0 jako univerzálně potvrzený výsledek.

## CALC-REPORT-PPG-SUMMARY — vrcholy čistých odezev

PPG souhrn dostává všechny odezvy nesmazaných jídel účtu v **[period_from,period_to)** podle času jídla. Teprve helper zvolí is_clean=true a známý peak. **Nemá vlastní 70% coverage gate** žebříčku. Aktuální HTML vyžaduje alespoň tři takto vybrané známé čisté peaky.

Průměr peaku zaokrouhluje na jednu desetinu. Peaky **striktně pod 10** tvoří pct_meals_in_range_2h, peaky **≥10** tvoří pct_meals_above_10. Používá pevnou mez, ne osobní horní cíl, a názvy kompatibilních klíčů samy nevysvětlují skutečnou nerovnost. Tři známé peaky 8/9/12 dají 66,7 % pod 10 a 33,3 % v druhé části.

Bez vybraných peaků helper vrací samé numerické nuly včetně count 0, ale HTML má samostatnou bránu množství dat. Průměr času do peaku se počítá jen ze známých peak_time_min a zaokrouhluje na celé minuty. Pokud nějaké časy chybí, jmenovatel času je menší než počet peaků.

### FIND-D3-670 — tříhodinový peak s dvouhodinovou definicí

Původní MealResponse producent bere maximum v **[jídlo,jídlo+180min]**. PPG helper tento peak převezme; nezkracuje jej na 120 minut a nehledá hodnotu přesně ve dvou hodinách.

Původní úzké producer assignments nad vybranou syntetickou řadou daly peak **12 mmol/L ve 150. minutě**. Tři takové čisté response vstoupily do PPG s průměrem peaku 12 a času 150 minut. Původní consumer, formátovací assignments a karta přesto definovaly peak jako nejvyšší CGM „do 2 h po jídle“ a označily podíl „za 2 h“.

Vykonaly se tyto úzké původní producer a renderer úseky, nikoli celý přepočet čistoty/zdrojů, skutečné uložení nebo report. Rozpor je v časové definici výstupu, ne v doložené klinické reakci konkrétního člověka. Příručka uvádí skutečné 180minutové původní maximum; kód zůstává beze změny.

### FIND-D3-671 — neznámý čas se zobrazí jako nula minut

Když existují alespoň tři známé čisté peaky, ale **všechny peak_time_min jsou None**, helper vrátí avg_time_to_peak_min=0.0. Počet peaků přitom splní minimum a původní karta vypíše **0 min**, což neodpovídá známému změřenému času.

Model MealResponse peak_time_min výslovně dovoluje jako nullable; bylo přečteno schéma, neprovedlo se skutečné uložení přes DB/API. Původní helper i aktuální consumer/formátování/karta byly nad tímto syntetickým tvarem vykonány. Částečná neznalost zase dělí průměr pouze známými časy. Příručka proto rozlišuje známou nulu od náhradní nuly při prázdném časovém jmenovateli; další posouzení má vyjasnit výstup neznalosti a UI.

## Ověření a meze

Prošlo 72 nových společných případů těchto tří výpočtů a [časových CGM bloků](report-cgm-casove-bloky.md). Původní CGM jádro a celá čistá GS knihovna byly skutečné závislosti; jejich staré karty/případy se znovu nepočítají. Zahrnuta jsou okna a shody timestampů, kombinace senzoru/manual, epizody, coverage query, grouping, známé jmenovatele, top10, trend, pevné/osobní meze, PPG čas a původní HTML ukázky.

SQL se skutečně sestavilo a kompilovalo pro PostgreSQL, **neprovádělo se**. Odpovědi byly explicitní paměťové tuple/skaláry, modelové tabulky nosiče. Producer důkaz vykonal jen pět původních window/peak assignments s předem vybranou CGM řadou; ne celé zdrojové/pokryvové brány, clean výpočet, API či save. U rendererů byly barvy/escape/threshold a klinický citační marker přiznané nosiče, nikoli celý locale či HTML report.

Bez aplikace/config/skutečných modelů/DB/API, skutečných účtů/dat/integrací/sítě, browseru/telefonu, cache/souběhu/nasazení nebo klinického převzetí. Pravidla jsou popisem softwaru a vlastních heuristik; samotná standardní mez nedokazuje validitu celého hodnocení či vhodnou populaci. [Důkaz a omezení](../vyvoj/overeni-dokumentace.md#overeni-report-korekce-jidla-bloky-20261023).
