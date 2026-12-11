# Model A-v2: čas, vstupy a kontextové příznaky

[Přehled experimentu](model-a-wearable.md) · [Hodnocení](model-a-wearable-hodnoceni.md) · [Úplná reference](../reference/backend/model-a-wearable.md)

Všechny příznaky se vztahují k okamžiku rozhodnutí, cílem je CGM přibližně o 30 minut později. Implementace zde vytváří vlastní výzkumné vzorky a nepoužívá přímo společný `cgm_backtest.build_samples`. Význam stejného názvu příznaku proto vždy posuzujeme podle tohoto adaptéru.

## Dvě časové osnovy CGM

| Parametr | D1NAMO a PhysioCGM | Racial #24 |
|---|---|---|
| Nominální krok | 5 minut | 15 minut |
| Lags v minutách | 0, 5, 10, 15, 20, 25, 30 | 0, 15, 30, 45, 60 |
| Historické okno | 30 minut | 60 minut |
| Tolerance každého lagu i cíle | ±2,5 minuty | ±7,5 minuty |
| Největší dovolená mezera mezi rozhodnutím a cílem | 10 minut | 20 minut |
| Nová session | Mezera přísně přes 30 minut | Mezera přísně přes 30 minut |
| Počet CGM příznaků | 18 | 16 |

Nejbližší bod v toleranci se vybere vyhledáním sousedů v seřazené řadě. Při stejné vzdálenosti vyhraje dřívější bod; nevyhovující hledání vrátí index −1. Builder nepřijme lag z budoucnosti, cíl musí být za rozhodnutím a všechny lagy i cíl musejí patřit do stejné session. Cíl je skutečné měření v toleranci, ne interpolovaná hodnota přesně v `t+30`.

CGM se nejdříve očistí od neplatných časů/hodnot a nekonečen, omezí na 0,5–40 mmol/l, stabilně seřadí a při shodě času ponechá poslední platnou hodnotu. Pokud je už připojena kontextová matice, musejí její délky souhlasit s původní CGM a CGM musí být předem platná, seřazená a bez duplicit. Jakákoli změna jejího pořadí nebo délky při očistě vyvolá `ValueError`, aby se kontext neposunul k jinému měření.

Pro celou historii i posledních 30 minut jsou vyžadovány alespoň tři body ve stejné session. OLS sklon z posledních 30 minut musí být konečný. Mezery v historii se zahrnou do příznaku; explicitní limit 10/20 minut se kontroluje na cestě od rozhodnutí k budoucímu cíli. Není to samostatné plošné omezení každé historické mezery.

## Přesný seznam CGM příznaků

Za jednotlivými lagy následuje vždy jedenáct hodnot:

| Příznak | Výpočet a jednotka |
|---|---|
| `ols_slope_30m` | OLS sklon CGM proti času v minutách za posledních 30 minut, mmol/l/min. |
| `history_mean_*m` | Průměr všech bodů v historickém okně, mmol/l. |
| `history_std_*m` | Populační směrodatná odchylka (`ddof=0`), mmol/l. |
| `history_min_*m`, `history_max_*m` | Minimum a maximum, mmol/l. |
| `history_range_*m` | Maximum minus minimum, mmol/l. |
| `delta_5m` nebo `delta_15m` | Aktuální lag minus předchozí nominální lag, mmol/l. |
| `delta_30m` | Aktuální lag minus lag 30 minut, mmol/l. |
| `acceleration_proxy_*m` | Poslední lagový rozdíl minus předchozí lagový rozdíl, mmol/l; není dělen časem na fyzikální zrychlení. |
| `history_point_count` | Počet skutečných bodů historie. |
| `history_max_gap_minutes` | Největší mezera mezi sousedními historickými body v minutách. |

OLS je `suma((t−průměr_t)×(g−průměr_g)) / suma((t−průměr_t)²)`. Samostatný helper vrací NaN při méně než dvou konečných hodnotách nebo nulovém časovém rozptylu. Builder má přísnější požadavek nejméně tří nedávných bodů.

Vzorek uchová zdroj, osobu, ID s časem zaokrouhleným na milisekundy, rozhodovací a cílový čas, budoucí hodnotu, kotvu a příznaky rapid/L1/L2. Rapid je absolutní sklon nejméně 0,10 mmol/l/min; L1 a L2 jsou budoucí CGM přísně pod 3,9 a 3,0 mmol/l. Blok bootstrapu je osoba a celá hodina `floor(decision_seconds/3600)`, nikoli klouzavých 60 minut od prvního vzorku. Numerické hodnoty a příznaky matice se ukládají jako float32, čas zůstává v sekundách s původní přesností.

## Kontext v posledních 30 minutách

Kontextové body se vybírají z uzavřeného intervalu `[t−30 minut, t]`. Budoucí bod se nezahrne. O dostupnosti rozhoduje přítomnost alespoň jedné hodnoty v okně, která projde následujícím rozsahem:

| Rodina | Přijatý číselný rozsah v adaptéru | Vytvářené hodnoty |
|---|---|---|
| Tep | 25–250 | Průměr, populační odchylka, OLS sklon za minutu, flag. |
| Aktivita | 0–20 | Stejné čtyři hodnoty. D1/Physio používají Zephyr Activity, Racial METs; nejsou zde převedeny na společnou fyzikální veličinu. |
| EDA/GSR | 0–100 | Průměr, odchylka, sklon, flag. |
| Teplota | 10–45 | Průměr, odchylka, sklon, flag. |
| Spánek | 0–1 | Průměr jako podíl a flag; bez dalšího skóre spánku. |

Rozsahy jsou filtry tohoto kódu, nikoli klinicky doporučené meze. Neplatná hodnota se změní na NaN. Chybějící rodina má NaN v číselných příznacích a flag 0; nepoužitelný kontext sám nevyřazuje CGM okno ani osobu. Jeden platný bod dává průměr, nulovou odchylku, NaN sklon a flag 1. Duplicity kontextových časů se při agregaci samostatně neodstraňují, takže více řádků má více příspěvků do průměru.

`deployable_context` má 12 hodnot: po třech numerických pro tep, aktivitu a teplotu a tři dostupnostní flagy. `autonomic_context` má všech 13 numerických hodnot a pět flagů, celkem 18. Modely tedy mají při pětiminutové CGM 30 nebo 36 příznaků a při patnáctiminutové 28 nebo 34. Chybějící hodnoty dostane přímo LightGBM; žádný mediánový doplněk ani denní průměr se zde nevytváří.

## D1NAMO

CGM loader čte devět přesně pojmenovaných `glucose.csv` souborů osob 001–009 v klinickém ZIP. Bere jen řádky `type=cgm`, glukózu už v mmol/l a čas z data a času s volitelnými sekundami. Chybu konkrétního čísla nebo času přeskočí; chybějící požadovaný ZIP člen selže. Časy označí UTC, neprovádí převod místního časového pásma.

Ze senzorového ZIP čte všechny členy končící `_Summary.csv`, podle cesty určí osobu a použije `Time`, `HR`, `Activity`, `GSR`, `SkinTemp`. Čas má formát den/měsíc/rok, hodiny:minuty:sekundy.zlomek a parsuje se jako UTC. Neplatné časy se vyřadí, numerické chyby se převedou na NaN. Členy i výsledné časy mají stabilní pořadí. Samostatná diagnostika znovu čte sloupec Time a počítá jeho chyby.

## Racial #24

`FDataCGM.txt` používá pipe oddělovač, textové `PtID`, `DeviceDaysFromEnroll`, `DeviceTm`, `Glucose`. Relativní čas je počet dnů krát 86 400 plus čas dne; CGM se dělí 18. `FDataAccel.txt` přidává `DeviceDtDaysFromEnroll`, `DeviceTime`, `SkinTempAvg`, `GSRAvg`, `Sleep` a `METs`. Kontext se čte po 250 000 řádcích, po osobách spojí a stabilně seřadí. ID zůstává textové, včetně úvodních nul. Nejde o společný absolutní kalendář různých osob.

Spánek přijme po převodu na malá písmena pouze `true` a `false`; mezery se v tomto kroku neořezávají a jiné kódy zůstanou chybějící. Tep zdroj tohoto adaptéru neposkytuje. Pomocný parser času hledá číselný vzor hodin, minut a sekund, ale **neověřuje jejich běžné hodinové rozsahy**. Syntetické `25:70:00` převedl na 94 200 sekund bez chyby. Audit počítající pouze NaN to neoznačí jako chybný čas.

## PhysioCGM

Vnější ZIP obsahuje členy `*_processed.zip`. Musejí být uloženy metodou ZIP_STORED, aby mohl společný helper vytvořit čtecí pohled na jejich bajtový úsek bez rozbalení na disk. Uvnitř se řadí `.pkl` členy a deserializují přes `pickle.loads`. Je to čtení důvěryhodných výzkumných artefaktů s možností deserializace Python objektů, nikoli parser vhodný pro libovolný uživatelský upload.

Rozhodovací čas je `Timestamp`, CGM je `glucose/18`. Pro každý bod se vytváří vlastní kontext: tep přednostně E4 HR, při **chybějící struktuře** pak Zephyr Summary HR; aktivita Zephyr Summary Activity; EDA E4 EDA; teplota E4 TEMP. Pokud E4 struktura existuje, ale její hodnoty jsou prázdné či neplatné, Zephyr fallback se nepoužije. Spánek nemá tento mapper k dispozici. CGM se seřadí společně s připojeným kontextem; duplicitní či neplatné časy mohou vést k odmítnutí zarovnání builderem.

## Co přesně prokazuje kauzální audit

D1NAMO a Racial audit kontrolují okna vybraná podle podmínky času `<= t`; počítají rozhodnutí, okna s kontextem a zahrnuté body. Physio audit navíc projde **všechny** časové proudy v `e4` a `zephyr`, nikoli jen rodiny z finálního modelu, a počítá body za rozhodnutím jako porušení. Jeho „timestamp-only“ režim znamená, že z obsahu nepočítá MAE ani cílové metriky; společný iterator přesto deserializuje celé pickle objekty.

Stage 1 dovolí zmrazení jen při nulovém počtu vykázaných porušení a chyb parsování. Samostatné minimum množství dat zde není. U Physio navíc `windows_with_context` kopíruje počet zkontrolovaných oken, i když neobsahují žádný proud. Syntetický objekt s `Timestamp='NaT'` a bez proudů nevyvolal parsovací chybu a započítal se jako okno s kontextem. Proto není název pole sám důkazem dostupných senzorů nebo úplné validace chybějících časů.

Tato kontrola ověřuje vztah **časů měření**. Adaptéry nemají samostatný doklad času, kdy senzorový údaj skutečně dorazil do běžící aplikace. Neprokazují tedy samy latenci přenosu ani shodnou dostupnost v reálném čase na telefonu.
