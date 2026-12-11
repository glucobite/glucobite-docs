# AGP v mobilu a ve zprávě: okno, čas a mezery

[Společný report](report-jadro-tok.md) · [AGP a grafy](report-grafy.md) · [Měsíce a předchozí období](report-historicka-obdobi.md) · [Reference](../reference/backend/report-trend-agp.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-trend-agp-20261023)

AGP skládá opakované denní průběhy do jednoho grafu podle místního času. Percentily nejsou jednotlivým skutečným dnem. Sdílený výpočet používá patnáctiminutové sloty, časové váhy a nejméně sedm různých místních dnů pro vyplnění slotu. Rozdíl mobilu a reportu je v požadovaném časovém okně a v tom, jak se vracejí prázdné sloty. Matematika percentilů a grafu má [samostatnou kartu](report-grafy.md).

## Mobilní datová cesta

get_agp_data přijímá počet dnů; deklarace endpointu používá výchozích 14 a rozmezí 7–90. Po zjištění zóny účtu vezme jeden aktuální UTC čas a odečte days+1 dnů. Pro days=14 tedy jde o posledních 15×24 hodin končících právě teď, nikoli přesně čtrnáct uzavřených kalendářních dnů reportu.

Před dotazem se pro toto okno zvolí senzorové zdroje. Dotaz vybírá údaje účtu od since včetně a před now, senzorový filtr a vzestupné timestamp. Budoucí čtení od now výše tuto horní mez nesplní. Prázdný seznam vstupů vrací[]. Výpočet v režimu s_mezerami=False vrátí jen vyplněné sloty, které se validují na AGPDataPoint s číselnými percentily. Do mobilní odpovědi se nedoplňují null buňky za chybějící čas.

## Současná reportová cesta

Aktuální volající v report_html předává get_agp_data_internal **obě hranice základního reportového DTO**. AGP tak používá stejné uzavřené místní období a půlotevřené hranice jako tento report. Vyžádá si vlastní senzorovou arbitráž přesně pro tyto meze; po dotazu obnoví původní CGM kontext.

Předat pouze jednu mez je ValueError. Nastavení časové zóny proběhne ještě před tímto ověřením; nejde o čistou validaci bez změny kontextu. Podporované starší přímé volání bez obou mezí má klouzavý začátek now−(days+1) a horní mez nově odečteného now. Toto kompatibilní volání vlastní CGM kontext přepíše bez stejného obalového obnovení. Nesmí se podle něj obecně popsat dnešní HTML cesta, která meze předává.

Reportový výpočet používá s_mezerami=True. Existuje-li alespoň jeden vyplněný slot, vrátí všech 96 slotů a nedoložené percentily mají None. Bez jediného použitelného slotu vrátí[]; nevytváří 96 prázdných bodů, které by působily jako přítomný průběh. Sedm umělých hodnot 8 mmol/L vždy v 10:00 v sedmi různých dnech dalo jeden vyplněný slot s mediánem 8; reportová varianta měla ostatní časy jako mezery. Šest dnů nestačilo v žádné variantě.

## Proč je arbitráž navázaná na okno

Hlavní report, měsíční historie a předchozí období mohou číst různé části minulosti. Převzít vlastníka senzoru pouze z hlavních dnů by mohlo ztratit starší úsek jiného senzoru. `_cgm_sources_for_window` proto dočasně nastaví primární zdroj a segmenty daného okna a potom vrátí předchozí hodnoty. Nemění při tom zónu reportu.

Běžná chyba načtení arbitráže se zaloguje a výpočet pokračuje se stávajícím CGM kontextem. Není to nově úspěšně určený vlastník zdroje. Při výjimce nebo zrušení uvnitř již otevřeného kontextu se původní hodnoty obnoví a výjimka pokračuje dál. Vnořené kontexty se vracejí postupně. Tyto vlastnosti byly skutečně ověřeny nad contextvars; nejde o změnu preferencí uživatele ani zápis do databáze.

## Ověření a meze

Součástí 51 společných kontrol byly původní endpointová těla, jejich callback, původní AGP výpočet a Pydantic DTO. SQL se pouze kompilovalo a řádky byly již vybrané umělé odpovědi. Přímé vyvolání těla není kontrolou HTTP autorizace nebo validace Query rozsahu. Zkouška nepoužila účet, skutečný profil či CGM, produkční executor, mobilní obrazovku, tisk nebo klinické přezkoumání sedmidenního prahu. [Důkaz a rozsah](../vyvoj/overeni-dokumentace.md#overeni-report-trend-agp-20261023).
