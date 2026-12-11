# Model C M1-v2: rozšířené příznaky a hlavní logistický model

[Vývoj](README.md) · [Společný postup M1](model-c-m1.md) · [Příznaky a metriky](../medicina/model-c-riziko.md) · [Úplná reference skriptů](../reference/backend/model-c-m1.md)

M1-v2 je vývojová varianta odhadu rizika s 51 příznaky. Jejím hlavním modelem je logistická regrese; LightGBM se hodnotí jako sekundární srovnání. Postup vznikl při již známých výsledcích předchozí M1, proto se nepovažuje za nový nezávislý potvrzovací test. Současný popis se vztahuje ke [snímku kódu](../zmeny/vydani.md) a nepřepočítává historické kohortní výsledky.

## Co musí být určeno před čtením výsledků

`model_c_m1_v2_risk_backtest.py` před zahájením ověří SHA celého zmrazeného JSON zadání. Vedle toho porovná pořadí základních 22 příznaků a přidaných 29 příznaků s implementací a zkontroluje označení zmrazení před prvním během M1-v2. Nesoulad ukončí běh ještě před skenováním výsledků studie. Samotný příznak v JSON ovšem není nezávislým časovým důkazem; ten patří do evidence verzí a běhů.

Specifikace určuje logistiku s L2 regularizací, C=1 a vyvážením tříd; základní četnost a klinické pravidlo jako povinná srovnání; LightGBM mimo bránu; 4 000 bootstrap opakování; kalibrační meze a citlivostní vyřazení následných 2 U. Technické identifikátory a otisky se udržují v manifestu snímku, nikoli opisováním do návodu ke spuštění.

Pět vnějších skupin a vnitřní kalibrační osoby se vybírají stejnými funkcemi jako v M1. Není to načtení uložených M1 OOF predikcí: skript znovu připraví matici, provede fity a vytvoří vlastní výsledky. Hlavní běh přebírá vývojová ID z M0; jejich průnik s uzamčenými ID a případný průnik načtených příkladů s uzamčenými ID jsou chybou. Osobní souhrn z M0 nezmění veřejný verdikt.

## Co se změnilo v modelu

Základních 22 sloupců doplňuje delší CGM historie, příznaky její dostupnosti, pokles a projekce CGM, vzdálenost od hranic a interakce dávky a aktivního inzulinu. [Každý příznak a jeho časové meze](../medicina/model-c-riziko.md#rozšířených-29-příznaků-m1-v2) jsou popsány samostatně. Chybějící dlouhá historie vytváří NaN a odpovídající příznak nedostupnosti; nevymýšlí měření z hodinek a sama nevyřazuje příklad.

Logistický řetězec nejprve nahradí chybějící hodnoty mediánem naučeným pouze z fit osob, zachová i celé prázdné sloupce, standardizuje a provede regresi. Surové predikce se kalibrují pouze na vnitřních kalibračních osobách. LightGBM dostává stejných 51 sloupců a vlastní kalibraci. Base-rate a pravidlo se odvozují z fit skupiny. Přítomnost rozšířených sloupců není dokladem lepšího výsledku.

Vedle počtů oken a labelů report ukazuje dostupnost 60minutové a 120minutové historie: podíl řádků, kde příslušný flag přesáhne 0,5. Nejde o počet původních měření ani o podíl celého časového záznamu osoby.

## Sedm kontrol a globální rozhodnutí

Jedna studie musí současně splnit kladnou dolní mez 95% rozdílu osobního makro AUPRC proti base-rate a proti klinickému pravidlu, absolutní bias nejvýše 1 procentní bod, ECE nejvýše 1,5 procentního bodu, Brier nejvýše base-rate, úplné konečné OOF predikce a oddělení osob. Všech sedm kontrol je povinných. Pro globální GO do M2 jsou nutné alespoň dvě úspěšné studie.

Srovnání logistiky s LightGBM se vypočítá a zobrazí, ale neovlivní přijetí. Studie tedy může projít i tehdy, když sekundární LightGBM dosáhne lepšího rozlišování. Je to výslovná vlastnost této varianty, nikoli totéž rozhodnutí jako v [předchozí M1](model-c-m1.md#osm-povinných-kontrol-jedné-studie).

Skript očekává přítomnost obou povinných intervalů. Když bootstrap vrátí prázdný slovník, vznikne `KeyError`; chybějící číselná dolní mez může způsobit `TypeError`. Takový běh nemá dokončený verdikt. Nelze ho označit jako PASS a nelze předpokládat, že se vždy vytvoří hezký report NO-GO. Základní M1 má pro chybějící srovnání výslovnou neúspěšnou kontrolu; v této větvi je chování odlišné.

ECE používá současnou sdílenou metriku, která nerozděluje shodná rizika mezi různé intervaly. Její verze se zapisuje do výsledkového JSON. Starší report bez tohoto údaje automaticky nedokládá výsledek nynější metriky. Podobně aktuální label přebírá ze sdíleného kontraktu: shodné jméno fáze nebo staré datum v hlavičce nezaručuje totožnost cíle.

## Jak číst koeficienty

Z každého průchodu se vezme 51 standardizovaných koeficientů logistické regrese. Jiná šířka je chyba. Souhrn uvádí průměr, průměr absolutní velikosti, minimum, maximum a směrovou shodu. Ta je větším z podílu kladných a podílu záporných koeficientů. Nulový koeficient nepřidává hlas ani jednomu směru; samé nuly mají shodu 0, nikoli 100 %.

Řádky jsou seřazeny podle průměrné absolutní velikosti sestupně a při shodě podle názvu. Markdown zobrazuje prvních deset, JSON uchovává všechny. Koeficienty popisují modelové logaritmické šance před Plattovou transformací v příslušné standardizaci. Jejich znaménko není důkazem příčinného účinku inzulinu nebo jiného vstupu; jednotlivé průchody také mají vlastní fit průměry a odchylky.

## Soubory a hranice ověření

Scanner, dávkování přípravy po dvaceti osobách, řazení a atomický NPZ zápis navazují na [M1](model-c-m1.md#cache-otisky-a-opakovatelnost). Klíč navíc zahrnuje SHA zmrazené specifikace a verze M1-v2. Konečná cache stále nekontroluje explicitní seznam požadovaných ID při každém zásahu. `_load_or_build_study` zde vrací přímo pole; na rozdíl od základní varianty nevrací druhý údaj o opětovném použití cache.

JSON report, Markdown, split a manifest se zapisují každý zvlášť. Manifest obsahuje verze, otisky specifikace, vstupních souborů, logických matic a výstupů. Osobní text se šesti pozitivními příklady je pevná historická formulace šablony; skutečný počet je nutné číst z datových položek. Datum v programu je také konstanta. Neexportují se produkční váhy, nezapisuje se do serveru a `serving_approved=false` zůstává povinnou součástí výsledku.

Ověření dokumentace skutečně provedlo pět oddělených průchodů nad 40 vymyšlenými osobami, malé fity obou knihoven, scanner nad novou syntetickou Parquet tabulkou a renderer. Ověřilo také hranice kalibrace, chybějící intervaly, nepovinnou roli LightGBM a koeficienty. Úplný kohortní běh a klinická účinnost tím ověřeny nejsou.

Na vývojovou variantu navazuje [chráněný protokol M2](model-c-m2.md). Jeho historický hlavní běh dnes odmítne odlišnou verzi labelu před otevřením výzkumných dat; GO z vývojového reportu tuto ochranu neruší.
