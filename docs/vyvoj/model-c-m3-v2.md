# Model C M3-v2: vývoj kalibrace pro novou populaci

[Vývoj](README.md) · [M1-v2](model-c-m1-v2.md) · [Chráněný protokol M3](model-c-m3.md) · [Úplná reference](../reference/backend/model-c-m3-v2.md)

Tento skript vybírá kalibrační hypotézu pro budoucí nezávislý test. Pracuje se čtyřmi vývojovými cache M1-v2 a zkoumá přenos modelu mezi studiemi. Nemění potvrzovací verdikt M3, neaktivuje model a jeho úspěšné dokončení neznamená schválené absolutní procento rizika. Popis odpovídá [dokumentovanému snímku](../zmeny/vydani.md).

## Přesně vymezené vstupy

`model_c_m3_v2_calibration_research.py` přijímá M0 split, zmrazenou M1-v2 specifikaci, její výsledkový manifest a adresář vývojových NPZ. První tři soubory musejí mít pevně očekávané historické SHA. Manifest nesmí tvrdit otevření uzamčených výsledků. Pro každou studii DCLP3, DCLP5, Flair a Loop se hledá právě jedna cache s logickým otiskem uvedeným v tomto manifestu.

Vyhledávač načte všechny NPZ v zadaném adresáři kromě názvů obsahujících `-part-` a teprve potom porovná logický hash. Správný vývojový adresář je proto důležitým předpokladem: tato funkce neověřuje oprávněný původ každého kandidáta ještě před jeho otevřením. Chybějící shoda i dvě shodné cache vyvolají chybu. Poškozený kandidát může ukončit hledání chybou při načtení.

Načtené příkladové osoby musejí být podmnožinou development ID, nesmějí zasahovat do uzamčených ID a matice musí mít 51 sloupců. Nevyžaduje se přesná shoda všech souhrnných osob. Identita vstupu se váže na staré cache; skript nevytváří nové labely a není novým během současného datového builderu. Sám neimportuje ochranu historického labelu používanou hlavními M2/M3 skripty. Současnou sdílenou kalibrační metriku však používá, takže je třeba rozlišovat identitu cache a verzi výpočtu nad ní.

Vstupní rozhraní nepožaduje M2 testovací predikce ani již použité externí výsledky PEDAP, ReplaceBG a T1D-UOM. Výstup zaznamenává původní hashe, konkrétní cache, počty a rozsah vývojových vstupů. To není povolení prohledávat adresář obsahující jiné výzkumné role.

## Jeden model pro každou vynechanou studii

Postup čtyřikrát určí jednu studii jako cílovou. Na zbývajících třech vybere podle otisku ID oddělené fit a kalibrační osoby. Kalibrační počet je větší z osmi a zaokrouhlených 20 % osob. Malý vstup proto může nechat prázdný fit; skript nemá obecné automatické přerozdělení, které by takový problém vyřešilo.

Fit příklady ze tří zdrojových studií se v této vývojové fázi spojí. Logistický model používá 51 příznaků, medián chybějících hodnot a standardizaci naučenou pouze z fit dat, L2 regularizaci s C=1 a vyvážení tříd. Samotný fit není vážen na stejný celkový příspěvek každé studie. Rovnoměrné vážení studií přichází až u jedné varianty následné kalibrace.

Model předpoví zdrojové kalibrační příklady a všechny příklady cílové studie. Cílové labely jej neučí. Z výstupů zdrojových kalibračních osob vzniknou tři základní kalibrační varianty. Pomocná predikční struktura uchovává cílové pravděpodobnosti, labely, osoby a časy, zdrojové kalibrační parametry a počty; nezapisuje produkční balík modelu.

## Osm porovnávaných metod

| Identifikátor | Jak používá zdrojovou a cílovou kalibraci |
|---|---|
| `source_row_platt` | Plattova kalibrace podle jednotlivých zdrojových řádků; žádné cílové kalibrační osoby. |
| `source_domain_balanced_platt` | Plattova kalibrace se stejnou celkovou vahou každé zdrojové studie. |
| `source_minimax_intercept` | Předchozí varianta s dalším posunem interceptu, který omezuje nejhorší absolutní průměrný bias zdrojové studie. |
| `target_intercept_ridge20_n4` | Ze zdrojové vyvážené varianty upraví pouze intercept na čtyřech cílových osobách, s penalizací 20. |
| `target_intercept_ridge20_n8` | Stejná úprava na osmi cílových osobách. |
| `target_intercept_ridge20_n16` | Stejná úprava na šestnácti cílových osobách. |
| `target_intercept_unshrunk_n16` | Posun interceptu na šestnácti osobách bez penalizace; citlivostní varianta. |
| `target_platt_ridge20_n16` | Na šestnácti osobách upraví intercept i sklon, s penalizací 20 směrem k původnímu převodu. |

U cílových úprav mají osoby stejnou celkovou váhu: každý jejich řádek dostane převrácenou hodnotu počtu řádků osoby a váhy se přenásobí tak, aby se jejich součet rovnal počtu všech řádků. Stejný princip po studiích používá zdrojová vyvážená kalibrace. Neznamená to současně stejné vážení studií i osob ve všech částech postupu.

Pro každou cílovou studii se provede pět deterministických rozdělení. Prvních šestnáct osob se vždy vyhradí pro možné kalibrační použití a ostatní pro hodnocení. Kandidát se čtyřmi nebo osmi osobami využije jen začátek tohoto seznamu. Nevyužité kalibrační osoby se nevracejí do hodnoticí skupiny; všechny metody v daném opakování se tedy hodnotí na stejných osobách. Pokud má cílová studie nejvýše šestnáct osob, hodnoticí skupina může být prázdná a běh není obecně chráněn před následnou chybou metrik.

## Převody pravděpodobností a numerické podmínky

`logit(p)` počítá logaritmus poměru p/(1−p) po omezení pravděpodobnosti do intervalu 10⁻⁷ až 1−10⁻⁷. Opačný sigmoid je implementován odděleně pro kladná a záporná čísla, aby zbytečně nepřetékal exponenciální výpočet. NaN se tím nepovažuje za platnou pravděpodobnost.

Plattova kalibrace fituje logistickou regresi jednoho logitového vstupu s C=1 000 000. Cílový posun interceptu používá Newtonovy kroky: gradient obsahuje vážený rozdíl predikce a labelu a penalizaci odchylky od předchozího posunu. Penalizace 20 stahuje úpravu směrem k nule. U varianty se sklonem se společně řeší dva parametry a penalizace je směruje k interceptu 0 a sklonu 1.

Oba vlastní Newtonovy postupy mají nejvýše sto kroků a toleranci 10⁻¹². Interceptová větev skončí i při Hessianu nejvýše 10⁻¹². Neprovádějí úplnou validaci nezáporné penalizace, vah nebo úspěšné konvergence. Dvouparametrový postup může vyvolat chybu singulární matice a neomezuje sklon na kladné hodnoty. Tyto funkce nejsou obecně odolným veřejným API pro libovolná čísla.

Minimax posun nejprve spočte samostatný nepenalizovaný posun každé zdrojové studie. Poté v intervalu mezi nejmenším posunem minus 0,5 a největším plus 0,5 minimalizuje největší absolutní rozdíl průměrného rizika a četnosti mezi studiemi, doplněný malou vahou průměrné chyby. Neoptimalizuje AUPRC ani nejhorší chybu jednotlivého pacienta. Neúspěch optimalizátoru SciPy je explicitní chyba.

## Jak vznikne vítěz

Celkem vzniká 4 × 5 × 8 = 160 hodnoticích pokusů. Každý má AUPRC, AUROC, kalibrační tabulku a pět stejných [rizikových pásem jako M3](model-c-m3.md#kalibrace-v-pěti-pásmech). Podpora pásma je nejméně 200 oken a 20 pozitivních výsledků; absolutní chyba a podhodnocení smějí být nejvýše 3 procentní body.

Zdejší vývojová brána má pouze tři kontroly: absolutní bias nejvýše 1 procentní bod, ECE nejvýše 1,5 procentního bodu a úspěšná podporovaná pásma. **Neobsahuje podmínku Brierova skóre proti base-rate ani důkaz zlepšení proti pravidlu pomocí bootstrapu.** Není tedy zaměnitelná s potvrzovací branou M1-v2, M2 nebo M3. Nepodporované pásmo má zde `passes_safety_gate=false`; u M3 mělo tuto položku `None`.

Pro kandidáta se nejprve průměrují chyby pěti opakování v každé cílové studii. Potom se vezme nejhorší z těchto cílových průměrů po normalizaci příslušnými limity. Vyhraje nejnižší taková hodnota; při shodě nižší průměrné Brierovo skóre, nižší předepsaná složitost a název. Není to maximum ze všech jednotlivých opakování. Počet průchodů se reportuje, ale není podmínkou, že lze vůbec vybrat vítěze. Nejlepší kandidát může být vybrán, i když žádný nepřekročí požadovanou kvalitu.

Pokud některé pokusy nemají žádné podporované pásmo, souhrn průměruje prázdný seznam a může vytvořit NaN. Další řazení, formátování a kanonická serializace takového výsledku nelze bez kontroly považovat za dokončený platný report. Společný výpočet ECE je současný sdílený helper; historický název cache sám nedokládá totožnost nových metrik se starým během.

## Relativní skóre vůči vlastní historii

Vedle absolutní kalibrace se ve dvaceti cílových opakováních zkoumá relativní skóre. Pro každou osobu se seřadí predikce podle času. Před aktuálním řádkem se vytvoří základ jako průměr předchozích predikcí doplněný zdrojovým průměrem s vahou 32 příkladů. Aktuální pravděpodobnost se vydělí tímto základem, nejméně však 10⁻⁶. Teprve potom se aktuální predikce přidá do historie.

Výpočet nepoužívá cílové labely. Při dvou řádcích se stejným časem ale stabilní řazení ponechá jejich vstupní pořadí a druhý už zahrne první do historie; nejde o striktní filtr pouze menších časů. Zdrojový prior je průměr zdrojových kalibrovaných řádků. Relativní skóre není procento a hodnota 2 neznamená dvě procenta rizika.

Tabulka rozlišuje skóre pod 0,5; 0,5 až pod 1; 1 až pod 2; a nejméně 2. Ukazuje pozorovanou četnost a její poměr k průměru cílových labelů. Kontrola monotónnosti porovnává pouze neprázdná pásma, bez minimální podpory a intervalu nejistoty; může být pravdivá i pro jediné neprázdné pásmo. Pole `absolute_probability_claim_supported` zůstává `false`.

## Výstupní hypotéza a meze šablon

Hypotéza zaznamenává vybranou metodu, parametry, počet cílových kalibračních osob, požadavek jejich oddělení od budoucího hodnocení, budoucí nezávislou kohortu a původ vstupů. Pevně zachovává `m3_verdict_changed=false` a `serving_approved=false`.

Její obecný popis zdrojové kalibrace vždy uvádí vyvážení studií, i kdyby vyhrál `source_row_platt`. Markdown hypotézy navíc obecně popisuje cílovou úpravu interceptu i pro kandidáta bez cílových osob. Konkrétní identifikátor kandidáta a implementace mají proto přednost před takovou obecnou šablonovou větou; automaticky vytvořený text potřebuje před použitím jako nový závazný protokol kontrolu.

Výsledkový Markdown očekává číselný průměrný lift pásma ≥2×. Pokud takové pásmo nemá žádný hodnotitelný řádek, souhrn vrací `None`, ale renderer jej formátuje jako číslo a vyvolá `TypeError`. Nedokončený renderer není nový NO-GO ani platně vydaná hypotéza.

## Opakovatelnost, soubory a ověření

`run` skutečně provádí dvě oddělené sestavy čtyř modelů i celého hodnocení, porovná kanonické výsledky a souhrny predikčních struktur a teprve potom vytvoří report a hypotézu. Toto je opakování fitů; u M2/M3 se porovnávala dvě hodnocení jednou vytvořených predikcí. Logický hash zdejšího souhrnu zahrnuje cílové labely, osoby, časy a surové pravděpodobnosti, ale samostatně nezahrnuje zdrojové kalibrační parametry. Úplná shoda analýz je další, odlišnou kontrolou.

`--dry-run` provede všechny výpočty i tvorbu textů a pouze neuloží finální výstupy. Běžná větev odmítne existující některý z pěti cílů před začátkem. Poté zapisuje report JSON/Markdown, hypotézu JSON/Markdown a manifest každý zvlášť atomicky; sada není jedna transakce. Datum je v programu pevné. Manifest uvádí vývojové verze a knihovny, ne produkční aktivaci modelu.

Při dokumentování prošlo 54 kontrol. Skutečně proběhly malé fity scikit-learn a SciPy, příprava čtyř modelů s vynechanou cílovou studií a všech 160 hodnoticích pokusů na čtyřech vymyšlených kohortách. Původní loader nejprve odmítl jejich jinou lineage; jeho další ověření dostalo výslovně syntetické očekávané otisky. Skutečné výzkumné cache se nečetly. Celý dvojitý `run`, hlavní zapisovací běh, produkce ani klinická vhodnost tím ověřeny nejsou.

Navazující [potvrzovací protokol PSO3/PSO4](model-c-nocni-pso.md) používá pevně zvolenou metodu se šestnácti cílovými kalibračními osobami. Jeho hlavní běh dnes zastavuje ochrana historické verze labelu.

Samostatné [relativní review](model-c-relativni.md) používá průběžný percentil vůči vlastní historii a osobní bootstrapové brány. Není totožné s vývojovým poměrem skóre k průběžnému průměru popsaným výše.
