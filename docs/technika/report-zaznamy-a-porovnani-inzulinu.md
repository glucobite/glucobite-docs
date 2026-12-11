# Zaznamenané události a průzkumné porovnání inzulinu

[Reporty](reporty.md) · [Wellness skóre](report-wellness.md) · [Jídla a přiřazení dávek](report-jidla-a-parovani-davek.md) · [Reference](../reference/backend/report-jadro-davky-jidla.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-jadro-davky-jidla-20261023)

Tato část zprávy popisuje, co bylo zaznamenáno, a jak se liší vybrané skupiny dnů. Nepřítomnost záznamu není důkazem nepodání inzulinu nebo příčinou psychického stavu. Porovnání skupin nepředstavuje samostatné stanovení inzulinové rezistence.

## CALC-REPORT-ENGAGEMENT-COUNTS — kalendářní počty

Hlavní builder prochází uzavřené místní dny reportového období. Pro každý den provede dva počty: nesmazané, neprostřikové InsulinDose se source='novopen6' podle **času podání** a nesmazané MealEvent podle jejich času. Denní interval je od místní půlnoci včetně do další bez pravého kraje; další půlnoc se odvozuje kalendářně v reportové zóně.

Počet dávkových řádků není počet přiložení telefonu k peru. Jedno NFC načtení může přinést více starších dávek. Tento výstup nepoužívá počet NFC interakcí ani nezjišťuje dávky z jiného či nenačteného pera.

| Pole | Výpočet a jednotka |
|---|---|
| avg_recorded_pen_doses_per_day | Součet vybraných dávkových záznamů / všechny prošlé kalendářní dny, jedna desetina |
| days_with_recorded_pen_dose | Dny s alespoň jedním takovým záznamem |
| days_without_recorded_pen_dose | Prošlé dny s počtem 0 |
| avg_meal_logs_per_day | Součet jídelních událostí / všechny prošlé dny, jedna desetina |
| days_with_zero_meals | Dny bez jídelního záznamu |
| avg_cgm_coverage_pct | Převzaté pokrytí celého období na jednu desetinu; není novým průměrem denních procent |

Do jmenovatele průměrů vstupují i nulové dny. Sedm dnů se dvěma dávkovými řádky denně proto dá průměr 2,0. Sedm dnů bez záznamů dává sedm dnů bez záznamu; výpočet z toho nevytváří nové tvrzení o skutečné léčbě. Staré burnout_risk a NFC pojmenované aliasy se nevytvářejí.

### Trend počtů

Časový bod poloviny je `period_from + days/2` dnů. Podle počátku dne před či za tímto bodem vzniknou dvě skupiny dávkových a jídelních počtů. Od alespoň sedmi prošlých dnů se porovnávají jejich průměry. Pokud první průměr příslušné složky je kladný a pokles `(první−druhý)/první` je **striktně nad 20 %**, složka je klesající. Stačí jedna klesající složka, aby engagement_trend bylo declining; jinak stable. Pod sedmi dny zůstává insufficient_data.

Přesný pokles 5→4 je 20 % a tuto podmínku nesplní. Pokles 5→3 ji splní. Raw název stable zde znamená jen nesplnění tohoto pravidla; nulové záznamy v obou polovinách tak mohou být stable. Není to klinický ani psychologický závěr. Výpočet nemá samostatnou bránu úplnosti záznamů, která by z nulových dnů udělala neznámé dny.

## CALC-REPORT-IR-EXPLORATORY — porovnání skupin dnů

Blok ir_modifier_data je vlastní **průzkumný** ukazatel projektu. Vzniká v rozšířené větvi s více než deseti CGM body. Vychází z denních Wellness výsledků, nikoli ze souhrnného GlucoBite Wellness Score. Dny se score=None nejdou do žádné ze dvou skupin a jsou uvedeny ve wellness_unavailable_days.

Skupiny jsou určeny datovým pravidlem:

- good_days: známé denní skóre≥60;
- bad_days: známé denní skóre<60.

Tyto interní názvy nehodnotí člověka ani nezaručují skutečný „dobrý/špatný“ zdravotní den. Každá skupina musí mít nejméně **pět dnů** už v tomto počátečním rozdělení. Úplnost všech dávek v těchto dnech se tím neprokazuje. Data TDD se dále hledají v hotových denních součtech a AUC v čistých, známých odezvách nesmazaných jídel za časové okno reportu.

### První metoda: TDD na součet AUC

Původní `denni_auc_jidel_b245` sečte AUC jídel podle jejich místního dne. Plocha je v mmol/L·min; nejde o sacharidy či velikost porce. Tento konkrétní IR dotaz přidává čistotu a známou AUC, ale nemá vlastní 70% coverage podmínku jídelního žebříčku.

Pro den se známou TDD a kladnou souhrnnou AUC vznikne:

`efektivita_dne = TDD_dne / součet_AUC_jídel_dne`.

Obě skupiny musí mít opět alespoň pět takto použitelných dnů. Nejprve se vezme **prostý průměr denních poměrů**, nikoli poměr součtu TDD a součtu AUC. Je-li průměr první skupiny kladný:

`ir_modifier = round((průměr_druhé / průměr_první −1) ×100,1)`.

ir_method je tdd_per_meal_auc. Například 20 U při AUC 100 a 40 U při stejné AUC dávají 100% rozdíl. Pokud druhá skupina má i dvojnásobnou AUC 200, rozdíl poměrů je 0 %. To vysvětluje aritmetiku; není to validace této normalizace jako medicínské míry rezistence.

### Náhradní metoda a nedostatek dat

Pokud nelze v obou skupinách získat pět kladných AUC poměrů, ale existuje alespoň pět TDD hodnot v každé, použije se stejný relativní vzorec nad průměry TDD. Metoda je tdd_fallback a ir_modifier_note přizná nedostupnou normalizaci na Meal AUC.

Bez obou minim zůstane ir_modifier=None a note=malo_dat. Výstup navíc rozlišuje počet dnů ve skupině před výběrem a good_days_used/bad_days_used skutečně použitých zvolenou metodou. Raw TDD průměry zůstávají pomocnými hodnotami i u AUC metody. Jde o další jmenovatele; počet Wellness dnů nemusí být počet dnů s TDD a kladnou AUC.

Celý inline úsek nemá vlastní catch pro chybu tohoto dotazu či chybné hodnoty; takovou chybu nelze automaticky vydávat za úspěšné „málo dat“. Dokumentační ověření používalo výslovné paměťové odpovědi, nikoli skutečnou DB.

## Ověření a návaznosti

Společných 45 kontrol s [jídelním žebříčkem](report-jidla-a-parovani-davek.md) vykonalo původní vymezené bloky včetně obou metod IR a původního denního AUC helperu. Prověřeny přesné hranice 7 dnů / 20 % / 5 dnů, nuly a neznámé, denominátory a současné názvy polí. SQL se pouze kompilovalo pro PostgreSQL a řádky byly explicitně předvybrané RAM vstupy. Jde o charakterizaci současného kódu, ne celé sestavení reportu, aktuální data uživatele či klinické převzetí.
