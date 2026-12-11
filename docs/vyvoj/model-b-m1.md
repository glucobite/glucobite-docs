# Model B M1: observační srovnání a signál kontextu

[Vývoj](README.md) · [M0 a původ dat](model-b-m0.md) · [Varianty outcome](../medicina/model-b-explorace.md) · [Kontext](../medicina/model-b-kontext.md) · [Reference M1](../reference/backend/model-b-m1.md)

ID: `WORKFLOW-MODEL-B-M1`. Celý skript `backend/scripts/model_b_m1_baseline_backtest.py` a jeho přímo ověřené návaznosti na načtení/vyhodnocení vývojových variant, podle [snímku V1](../zmeny/vydani.md). M1 řeší dvě oddělené otázky: jak přesně lze napodobit historicky podanou dávku a zda časování s volitelným kontextem zlepšuje předpověď **pozorovaného** TIR nad základními vstupy. Ani jedna otázka neměří přínos jiné nepodané dávky.

Skript učí malé observační modely v paměti, vytváří reporty a manifesty. Modelový artefakt pro nasazení neukládá, do serveru nic neposílá a serving_approved zůstává False. Kladný výzkumný výsledek může povolit další offline metodickou fázi, nikoli uživatelské dávkování.

## Od vstupu k přijetí výzkumné podpory

Osobní export je zde povinný a nejprve prochází [kontrolou hlavičky](osobni-vyzkumny-export.md). Loader převezme osobní hranici a veřejné role z dřívějšího M0 manifestu, porovná, že se nezměnily, a pro vývoj připraví CGM relace. Samostatně pak vyhodnotí všech šest [průzkumných variant](../medicina/model-b-explorace.md), ale pro M1 použije pouze `segmented_first_confounder_min60`.

Osobní větev dovoluje všechny tři explicitní rekonstrukce IOB/CGM/outcome; veřejná používá striktní základní konfiguraci. Do modelových řádků vstupují jen epizody přijaté danou segmentovanou variantou. Původní holdout outcomes se v této cestě nehodnotí; surové zdrojové soubory ale mohou být adaptéry načteny před omezením na vývoj.

**Brána `model-b-m1-gate-v3-current-support` se vyhodnotí z aktuálních přijatých epizod před jakýmkoli fitem.** Nevyužívá dřívější počty z uloženého F1 reportu. Po neúspěchu vyvolá RuntimeError a nepokračuje k učení. Devět položek má tento význam:

| Položka | Podmínka |
|---|---|
| Autorizovaná segmentovaná varianta | Pevná deklarace True. |
| Zmrazený kauzální kontrakt/interpretační hranice | Pevná deklarace True. |
| Úplný osobní export | V samotné `_gate` True; skutečnou hlavičku a načtení musí dříve ověřit hlavní průchod. |
| Přijaté vývojové epizody | alespoň 300 dohromady |
| Nezávislé bloky přijatých epizod | alespoň 300 dohromady |
| Veřejné osoby | alespoň 15 s přijatou epizodou, skutečně spočtené z aktuálního veřejného vstupu |
| L1 epizody | alespoň 20 |
| Prudké změny | alespoň 20 |
| Oddělení L2 do modelu C | Pevná deklarace True; v této bráně se minimum L2 nevyžaduje. |

Jde o vlastní současnou bránu M1. Brána M0 obsahuje odlišnou podmínku alespoň 20 L2; M1 jeho uložený verdikt nepoužívá jako aktuální početní autoritu. Přenos odpovědnosti za L2 je pravidlo rozdělení výzkumu, ne důkaz, že model C už má dostatečnou validaci nebo že dávkový poradce nepotřebuje vlastní bezpečnostní pravidla.

## Přesné příznaky obou úloh

Společný základ má sedm čísel v pevném pořadí: sacharidy g, kauzální IOB U, CGM mmol/l, CGM sklon mmol/l/min, sinus denního času, kosinus denního času a indikátor source_dataset přesně `personal`. Indikátor nerozpoznává libovolný text obsahující slovo personal.

Časový úhel je `2π × (hodina×3600 + minuta×60 + sekunda + mikrosekunda/10⁶) / 86400`. Použije se přímo předaný decision_at, bez dalšího převodu do subject.timezone_name. U běžně normalizovaných epizod jde o UTC hodinu. Naproti tomu [výběr readiness v kontextu](../medicina/model-b-kontext.md) používá místní kalendářní den: tyto časové konstrukce nelze sloučit pod neurčitý popis „vše je místní čas“.

| Model | Vstup a rozměr | Cíl |
|---|---|---|
| Behavior clone | 7 základních + 19 kontextových hodnot =26 | historicky podaná dávka U |
| Outcome core | 7 základních + skutečná podaná dávka + dávka výzkumné kalkulačky =9 | pozorovaný segmentovaný TIR % |
| Outcome context | 9 core + pozorovaný odstup jídla od dávky +19 kontextových hodnot =29 | stejný pozorovaný TIR % |

Kontextový snímek se pro osobní akci připraví k jejímu času dávky. Bez snímku je všech 19 hodnot NaN. Veřejná větev tohoto skriptu snímek nepředává, proto má kontext chybějící. Dostupnostní masky a původ se do uvedených vektorů samostatně nepřidávají; používá se pořadí CONTEXT_FEATURE_NAMES.

Pozorovaný odstup zde znamená **meal_at − decision_at**: dávka 10 min před jídlem má +10. [Samostatný timing experiment](../medicina/model-b-timing.md) používá dávka minus jídlo, tedy pro tutéž událost −10. M1 tento odstup přidává jen do rozšířeného outcome modelu, nikoli do behavior clone. Příznak vychází z pozorované akce a zpětného jídla; nejde o automaticky dostupné online doporučení času.

Přijatá epizoda bez TIR je chyba. Ostatní číselná pole se převádějí na float a jejich vhodnost se předpokládá z předchozího kontraktu. Helper pro vytvoření řádku nepřehodnocuje úplnou způsobilost epizody.

## Učení uvnitř jednoho foldu

„Fold“ je jedna dvojice trénovacích a oddělených validačních dat. Pro každý fold se znovu jen na trénovací části nastaví parametry srovnávací kalkulačky: ICR od 4 do 30 g/U po 1 a ISF od 0,5 do 6 mmol/l/U po 0,25. To je 621 kombinací. Vyhraje nejnižší průměrná absolutní chyba podané dávky, při shodě menší ICR a potom menší ISF.

Tento postup nahrazuje chybějící historický profil parametrů v exportu. Nedokládá shodu s tím, co tehdy ukázalo UI. Přesná výzkumná kalkulačka je v [kontraktu a baseline B](../medicina/model-b-kontrakt.md), včetně nízkého CGM, trendu, IOB, podlahy a stropu dávky.

Behavior a oba outcome modely jsou samostatné deterministické ridge regrese. Z trénovací části se odvodí mediány pro chybějící/ne-konečné příznaky, průměry a směrodatné odchylky. Sloupec zcela bez konečných hodnot dostane medián 0; téměř konstantní sloupec měřítko 1. Tyto hodnoty se beze změny použijí pro validaci. Koeficienty řeší běžné nejmenší čtverce s L2 penalizací 10 a nepenalizovaným interceptem; žádná validační dávka nebo TIR se nepoužije při fitu.

Výsledná behavior predikce se ořízne na 0–25 U, obě outcome predikce na 0–100 %. Tyto stropy jsou ochrana výstupní numeriky výzkumného modelu, nikoli kompletní provozní dávkový guardrail. Ze samotného clippingu nelze odvozovat bezpečné doporučení.

## Veřejná a osobní validace

Veřejné osoby se deterministicky přiřadí do jednoho z pěti hashových foldů podle subject_key a verze M1. Každý obsazený fold je postupně validace, ostatní osoby trénink. Pokud chybí trénink nebo validace, fold se přeskočí. Skript kontroluje prázdný průnik trénovacích a validačních osob a zapíše počty; neukládá celý modelový stav pro serving.

Osobní řádky se seřadí podle rozhodnutí a action_id. Hranice jsou floor(N/4), floor(N/2), floor(3N/4) a N. Tři následné čtvrtiny se postupně validují; první čtvrtina tvoří počáteční historii bez vlastní validační predikce. Do každého tréninku se přidají všechny veřejné vývojové řádky a pouze dřívější osobní řádky s časem **ostře před** začátkem validace −540 min. Rovnost přesně 540 min nestačí.

Embargo 540 min je součet největšího IOB lookbacku 300 a outcome horizontu 240. M1 jej kontroluje rozdílem časů rozhodnutí; samostatné ověření všech referenčních intervalů na každém řádku v této funkci není. Záznam raw_feature_or_outcome_reference_overlap_count=0 je výstupní deklarace konstrukce. Dřívější data stejného osobního subjektu jsou výslovně dovolena a manifest to označuje subject_overlap_count=1, pokud se skutečně použila.

Pro osm osobních akcí se validují indexy 2–7, šest predikcí ve třech dvojicích. Počet počátečních akcí závisí na N. Pevná věta rendereru o „prvních 41 akcích“ není výpočet pro libovolný nový běh.

## MAE a blokový interval nejistoty

První metrika porovnává chybu behavior dávky proti kalkulačce v U. Druhá chybu rozšířeného outcome modelu proti core v procentních bodech TIR. Bodové relativní zlepšení je `100 × (MAE baseline − MAE kandidáta) / MAE baseline`. Je-li baseline MAE nula, helper definuje zlepšení jako 0, nikoli nekonečno. Prázdný soubor má chybějící metriky.

Bootstrap má 4 000 opakování a vybírá celé bloky s opakováním. Všechny řádky vybraného bloku se vloží do výpočtu MAE, takže nejde o průměr pacientských průměrů se stejnými vahami. Pro dávku se používá seed 20260720, pro outcome 20260721. 2,5. a 97,5. percentil tvoří interval relativního zlepšení.

**Blok této metriky je pevný čtyřhodinový epochový koš**, určený source_dataset, subject_key a celou částí timestamp/14 400. Není totožný s propojenou komponentou skutečně překrývajících se oken, kterou M0/v2 používá jako podporu brány. Dvě blízké akce na opačných stranách 04:00 UTC mohou mít rozdílné bootstrap bloky i při překrývajících se výsledkových oknech. Interval proto musí být vykládán podle tohoto konkrétního blokování.

Výsledky se reportují pro veřejnou, osobní i spojenou sadu predikcí. Podpora brány je počet přijatých epizod před fitem, počet skutečně získaných validačních predikcí může být nižší kvůli počáteční osobní čtvrtině nebo přeskočenému foldu.

## Kdy vzniká signál pro další fázi

Pro GO_MODEL_B_M2_SIGNAL musí být vstupní M1 brána kladná a dolní 95% mez relativního zlepšení u **obou** spojených úloh ostře nad 0. Nula ani chybějící interval nestačí. Jinak se vrací STOP_AFTER_M1_NO_STABLE_OUTCOME_SIGNAL. Tento status neříká, že jiná dávka zlepšuje zdraví; vyjadřuje vymezený observační signál pro další offline práci.

Model C zůstává oddělenou rizikovou vrstvou a vlastní provozní bezpečnostní pravidla B zůstávají požadavkem. Tento skript nic neaktivuje. Popsaná rozhodovací podmínka není nový skutečný kohortní výsledek této dokumentace.

## Výstupy a provozní návaznosti

Vstupní parametry jsou public-data-root, personal-export-dir, offline-carbs-csv a prior-split jako u M0. Výstupní parametry report-json, report-md, split-manifest a manifest standardně míří na MODEL-B-M1-BASELINE-VYSTUP.json/.md, MODEL-B-M1-SPLIT-MANIFEST.json a MODEL-B-M1-BASELINE-MANIFEST.json pod docs.

Kromě předaných vstupů manifest na konci stále vyžaduje hash pevné cesty `docs/MODEL-B-V2-F1-CONFOUNDING-VYSTUP.json`. Tento starý F1 artefakt už neřídí vstupní bránu, ale jeho absence přesto může ukončit tvorbu výsledků po provedení fitů. Manifest uchovává hashe osobního vstupu, AZT archivu, prior splitu, F1 artefaktu a tří výstupních serializací. Volitelný kontext načtený z osobní složky nemá v tomto manifestu vlastní úplný obsahový hash; základní osobní source_fingerprint jej podle [adaptéru](model-b-data.md) nezahrnuje.

Zápisy probíhají ověřeně atomicky po souborech v pořadí JSON, Markdown, split, manifest; celá sada není jedna transakce. RUN_DATE je pevně 2026-07-20, nikoli čas nového spuštění. Procesní kód 0 znamená dokončení reportu, nikoli automaticky GO pro M2. Provenience běhu proto potřebuje vedle reportu skutečný čas a ověřené vstupy.

## Ověření dokumentace

Celý skript byl přečten. 47 kontrol použilo původní pomocné funkce, skutečnou NumPy ridge regresi na malých umělých trénovacích datech, aktuální podpůrnou bránu a původní kontraktové souhrny. Ověřeny byly rozměry příznaků, znaménko času, oddělení train/validation, clipping, osobní embargo, bloky a meze aktuální podpory. Hlavní běh nad skutečným exportem, plná kohortní validace, modelové vydání ani nasazení neproběhly.

Sdílené načtení vývojových rolí a původ variant popisuje [orchestrace F1/F2/F3](model-b-tri-faze.md). Její historické pevné věty o čekání M1 na L2 nejsou aktuální bránou tohoto M1 skriptu.
