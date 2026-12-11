# Kalendářní měsíce a srovnání s předchozím obdobím

[Životní cyklus reportu](reporty.md) · [AGP okna](report-agp-okna.md) · [Souhrnné ukazatele](report-souhrnne-ukazatele.md) · [Uložené snímky](report-snimky.md) · [Reference](../reference/backend/report-trend-agp.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-trend-agp-20261023)

Dlouhodobá měsíční řada, hodnoty předchozího období a uložené snímky jsou tři různé zdroje porovnání. Měsíční řada znovu počítá CGM a inzulin pro kalendářní měsíce. Předchozí období znovu počítá stejné množství uzavřených dnů před právě zvoleným oknem. Snímek uchovává výběr hodnot při některém sestavení a má [vlastní kompatibilitu](report-snimky.md).

## Kalendářní okna a čtení dat

`_calendar_month_windows` pracuje v reportové zóně. Poslední měsíc určí okamžik period_to−1 mikrosekunda: report končící 1.března o půlnoci proto končí únorem. Starší měsíce mají hranice první den 00:00 až první den dalšího měsíce, poslední je oříznut koncem reportu. Vrací je od nejstaršího. Dny jsou rozdíl místních kalendářních dat, nikoli počet UTC hodin/24.

Únor 2024 má 29 dnů. Březen 2026 v Praze má 31 dnů a 743 hodin, říjen 31 dnů a 745 hodin. Pokud report končí 15.října o půlnoci, poslední měsíční okno obsahuje 14 uzavřených říjnových dnů. Přímý pomocný vstup s částečným dnem nezapočítá tuto část jako celý další den. Nulové months_back vrátí prázdná okna; hlavní trendový obal pro takové přímé volání vlastní validaci nemá a může vyvolat IndexError. Běžná interní cesta žádá 12 měsíců.

`get_historical_trend` nejprve zkusí jeden streamovaný CGM dotaz pro celkové okno. Bere source,value,timestamp,quality_flag, filtruje účet, vynechává manual/mock, kalibrační a smazané řádky, má obě časové meze a řazení vzestupně. Dávky streamu jsou po 10 000 řádcích. Původní čistý helper potom z těchto řádků zvolí senzorové segmenty a výsledná čtení mimo hlavní event loop.

Při chybě této rychlé části nastoupí původní cesta se samostatným načtením arbitráže a CGM řádků. Měsíční producent pak stejnou logiku použije nad výsledky. Úspěšná rychlá cesta i starší cesta mají dočasný kontext pro celý rozsah historie; po návratu, chybě nebo CancelledError se vrací hlavní kontext. Chyba samotného měsíčního výpočtu se automaticky neopakuje jako další rychlý pokus.

## CALC-REPORT-MONTHLY-TREND — co říká měsíční řádek

Měsíční producent přijímá již vybraná CGM data, nebo je načte jedním dotazem. TDD načte jedním samostatným dotazem pro celé okno: účet, nesmazaná/neprostřiková dávka, obě meze a vzestupný čas. Následně bisect_left na obou hranicích vybere řádky jednotlivého měsíce. Bod právě na začátku patří měsíci, bod právě na konci dalšímu. Předpokladem je seřazený vstup.

| Stav měsíce | Výstup |
|---|---|
| Méně než 100 CGM bodů | has_data=False, název měsíce, pokrytí a chybějící hodiny; bez glykemických metrik a TDD |
| Alespoň 100 bodů | has_data=True a vážené metriky; při pokrytí<70% navíc low_coverage=True |
| Méně než 10 dnů s alespoň 70 % časovým pokrytím | GMI=None i při has_data=True |
| Alespoň 10 takových dnů | GMI z původního průměru, na jednu desetinu procenta |

Hranice 100 bodů není totéž co dobré pokrytí celého měsíce. Sto bodů z jednoho dne může dát has_data=True, low_coverage=True a GMI=None. Příznak s daty se tedy nemá překládat jako dostatečná historie ke všem závěrům.

Váhy, průměr a výběrovou SD/CV dodávají stejné původní statistické funkce jako hlavní report. Měsíční TIR ale **vždy používá standardní 3,9–10,0 mmol/L**, bez aktuálního osobního cíle. Výstup sám nese tir_scale.kind=international a obě meze. TBR je kumulativní pod 3,9. TIR/TBR/CV/TDD/GMI se zaokrouhlují na jednu desetinu, průměrná glykémie na dvě. Počet hypo událostí je délka výsledku původního detektoru; jeho vlastní [definice epizody](report-epizody-zotaveni-frekvence.md) není nahrazena počtem nízkých bodů.

TDD se v měsíci seskupí do místních dnů a průměruje přes dny s vybranou zaznamenanou TDD. Dávky 20 U v jednom dni a 60 U mixed v jiném dají 40 U/den se záznamem; ne 80/31 U. Měsíční absence glykemické brány 100 bodů ovšem vynechá celý numerický řádek včetně TDD, i kdyby dávkové záznamy existovaly.

`has_historical` znamená, že alespoň některý měsíc **před posledním** má has_data=True. Jediný použitelný aktuální měsíc tento příznak nenastaví. Nejde o ověření souvislé 12měsíční historie ani o změnu metrik oproti minule.

## CALC-REPORT-PREVIOUS-PERIOD — předchozí hodnoty, nikoli delta

Konec předchozího okna je začátek aktuálního. Začátek se posune o stejný počet místních kalendářních dnů a převede do UTC, včetně změny letního času. Pro toto okno se dočasně vybere vlastní CGM zdroj a provede půlotevřený dotaz i pokrytí. Kontext se potom obnoví.

Nejprve se uplatní počet bodů: pod 100 vrací available=False, reason=insufficient_data a časové meze s pokrytím. Teprve od 100 se zkouší pokrytí<70%, které vrací low_coverage. Přesně 70 % podmínku splňuje; výpočet pak pokračuje. U těchto neúspěšných bran se TDD dotaz již neprovádí.

Použitelný výsledek obsahuje vážené předchozí hodnoty. TIR používá předané osobní meze z reportu, pevné TBR1 zahrnuje veškerý čas pod 3,9 včetně pod 3,0 a TBR2 je jeho podmnožina. TIR scale se označí international jen tehdy, pokud se obě meze liší od 3,9 a 10,0 každá o méně než 0,05; jinak personal. Toto označení tolerance nemění samotné předané meze pro výpočet.

GMI zůstane None pod deseti pokrytými dny. Plně pokrytý předchozí sedmidenní úsek tak může mít available=True a známý TIR, ale neznámé GMI. Podmínky obecné dostupnosti a konkrétní metriky jsou různé. TDD používá stejné typy a dny s dávkovými daty jako hlavní souhrn; hypo_count původní detektor.

Pole tir_pct,tbr1_pct,gmi_pct,cv_pct,avg_cgm,tdd a hypo_count jsou **hodnoty předchozího období**. Rozdíl vůči současnému stavu počítá až renderer. Nelze je číst jako již odečtené zlepšení nebo zhoršení. Výstup přidává popis tir_scale a tbr1_definition=lt_3_9_cumulative, aby byly veličiny dohledatelné.

## Ověření a odborný stav

Prošlo 51 společných kontrol původních jedenácti definic s [AGP](report-agp-okna.md). Byly použity původní časové váhy, pokrytí, denní TDD, jedno-dotazová arbitráž, AGP a hypo adaptér nad umělými řádky. Chybějící SciPy větev se třemi a více předchozími body nevstoupila do běhu; nedošlo k instalaci ani falešné náhradě. Přesná hranice 69,9/70 pokrytí byla v jednom cíleném případu dodána poskytovatelem pro ověření pořadí bran; další číselné případy používaly skutečný původní výpočet pokrytí.

SQL se pouze kompilovalo a streamové řádky byly již předvybrané a seřazené. Paměťová zkouška neověřila skutečné databázové filtry, výkon roční historie, produkční CPU konfiguraci, HTTP, telefon nebo klinickou významnost rozdílů. [Rozsah důkazu](../vyvoj/overeni-dokumentace.md#overeni-report-trend-agp-20261023).
