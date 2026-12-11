# Model B: experiment s odhadnutými tuky a bílkovinami

[Vývoj](README.md) · [Výpočet odhadu maker](../medicina/model-b-makroziviny.md) · [M1 baseline](model-b-m1.md) · [F1/F2/F3](model-b-tri-faze.md) · [Reference 20 symbolů](../reference/backend/model-b-makro-experiment.md)

ID: `WORKFLOW-MODEL-B-MACRO-EXPERIMENT`. Platnost podle [snímku V1](../zmeny/vydani.md). Skript `backend/scripts/model_b_macro_prior_experiment.py` porovnává, zda statický Nutrition #25 odhad tuku a bílkovin z názvu jídla zlepší observační předpověď průběhu CGM nad stejným základním modelem. Odděleně sleduje souvislost vysokého versus nízkého odhadnutého tuku s pozdním růstem.

Zkoumá se odhad složení, nikoli laboratorně změřené makroživiny konkrétní porce. Vstupní odhad nevychází z dávky ani outcome. To omezuje jednu cestu úniku výsledku do příznaku, ale nedokládá úplnou klinickou validaci, historickou dostupnost názvu nebo přesnost gramáže.

## Vstupy a zmrazená specifikace

Hlavní funkce vyžaduje [platnou hlavičku osobního exportu](osobni-vyzkumny-export.md). Poté porovná přesnou mapu SHA pěti souborů s `MODEL-B-MAKRO-PRIOR-FROZEN-SPEC.json`: tří Nutrition tabulek, M0 prior splitu a offline katalogu sacharidů. Hash se porovnává ve velkých hex písmenech. Nesoulad zastaví běh ještě před odhady a fity.

Specifikace zaznamenává metodu, cíle, hranice a očekávané podklady. Některá její pole se však v běhu jen reportují nebo odpovídají konstantám v kódu. Skript netestuje automaticky shodu všech metodických polí s aktuální implementací. Například hranice high/low fat, minimální 0,5 mmol/l asociace, 4 000 bootstrapů a minimum tří CGM bodů jsou přímo v kódu; část gate limitů se čte ze spec.

Nutrition Master02 poskytuje textové reference potravin, Master03 distribuci jídla pro meze gramáží a Master01 inventář složek. Konstrukce prioru, normalizace češtiny, podobnost, sousedé, škálování a chyby jsou přesně popsány v [samostatné výpočtové kartě](../medicina/model-b-makroziviny.md). Z Nutrition tabulek se zde nevytvářejí CGM ani inzulinové labely. Report neuděluje oprávnění použít odvozený dataset nebo artefakt v produkci.

Katalogový parser přeskočí prázdné ID či prázdný sacharidový odhad, přijme desetinnou čárku a posledním řádkem přepíše duplicitní ID. Sám neodmítá NaN, nekonečno nebo záporné číslo; tyto předpoklady nesmí dokumentace připsat tomuto parseru. Pomocná mapa dávka→událost jídla→katalogové jídlo nefiltruje smazání/prostřik/mock. Skutečně použité akce musí vybrat dřívější osobní adaptér a kontrakt.

## Dvě různé cílové množiny

Pro segmentovaný TIR se vyberou přijaté osobní a veřejné development epizody `segmented_first_confounder_min60`. Pro pozdní růst se použijí pouze přijaté `frozen_60_240` epizody, u nichž lze spočítat úplný pozdní cíl. Tyto dvě množiny mají různou velikost a samostatně se dělí na časové validační části.

Osobní akce se propojí s katalogovým názvem a prior se pro ně znovu škáluje sacharidy konkrétní epizody. Není to prosté převzetí odhadu na výchozí katalogovou porci. Bez názvu či dostupného odhadu zůstává prior chybějící, epizoda se jen kvůli tomu nevyřadí.

Veřejná AZT1D větev nemá příslušnou názvovou vazbu, proto vždy vstupuje bez maker. Veřejné řádky slouží pro trénink základního vztahu; predikční hodnocení této ablace je **pouze na osobní časové validaci**. Počet kombinovaných development epizod není počet osobních jídel ani počet nezávisle ověřených lidí.

## Sedm přidaných příznaků

K devíti vstupům [outcome core M1](model-b-m1.md) se připojí následující hodnoty ve stabilním pořadí:

| Příznak | Konstrukce |
|---|---|
| tuk g | dostupný odhad fat_g |
| bílkoviny g | dostupný odhad protein_g |
| poměr tuku k sacharidům | fat_g / max(1, carbs_g) |
| poměr bílkovin k sacharidům | protein_g / max(1, carbs_g) |
| vysoký tuk | 1 pro fat_g ≥20, jinak 0 |
| vysoké bílkoviny | 1 pro protein_g ≥25, jinak 0 |
| dostupnost | 1 pro dostupný odhad |

Bez odhadu je prvních šest hodnot NaN a poslední 0. Není to sedm nul. Výsledný kandidátní vektor má 16 prvků. Similarity score, confidence, GI/GL ani wearable kontext se do něj nepřidávají. Dostupný objekt s nečíselným tukem či proteinem je vadný vstup, nikoli automatická bezpečná imputace.

## Co přesně je pozdní vzestup

V CGM relaci zvolené v čase rozhodnutí se spočte

`late_mean_delta_mmol = průměr CGM [jídlo+180,jídlo+240] − průměr CGM [jídlo+60,jídlo+120]`.

Obě okna zahrnují obě hrany, každé potřebuje nejméně tři skutečné body a nic se neinterpoluje. Současně helper vrací rozdíl maxim stejných oken; ten se uchová v řádku, ale není primárním targetem modelu. Chybějící zdroj či málo bodů vrací None a epizoda se do této cílové množiny nedostane.

Například časné hodnoty 6, 6 a 9 mají průměr 7, pozdní 10, 10 a 10 průměr 10. Primární cíl je +3 mmol/l, rozdíl maxim pouze +1. Hodnota v +150 min do žádného z obou oken nepatří. Helper znovu nekontroluje všechny mezery a confoundery; platnost plného okna musí zajistit předchozí frozen-clean výběr.

Tento cíl se liší od [F3 proxy](model-b-tri-faze.md), která porovnává maxima v +60 až <120 a +120 až +240 při sacharidech ≤30 g. Dva výsledky se nesmějí sdružit pod jeden neurčitý „pozdní vzestup“ bez uvedení definice.

## Učení a osobní časová validace

V každém foldu se jen z trénovacích řádků odvodí ICR/ISF výzkumné kalkulačky a naučí dva ridge modely: core a core+makra. Mají stejný cíl i validační řádky. Parametry kalkulačky se v této implementaci spočítají dvakrát ze stejného train vstupu, bez využití validation. Imputace, standardizace a L2 penalizace 10 jsou stejné jako u M1.

Osobní řádky se seřadí podle decision_at a action_id. První čtvrtina je počáteční historie, další tři části se postupně validují. Trénink tvoří všechny veřejné development řádky pro daný target a pouze osobní historie ostře před začátkem validace minus 540 minut. Rovnost na hranici se vyloučí. Prázdný train či validation fold se přeskočí.

Předpověď TIR se omezí na 0–100 %, pozdní delta na −15 až +15 mmol/l. Tyto meze chrání numerický výstup experimentu, nejsou dávkové bezpečnostní limity. Skript neukládá nasaditelný modelový balík.

MAE je průměr absolutních chyb. Relativní zlepšení je `100 × (MAE core − MAE makra) / MAE core`; při nulové základní chybě helper definuje 0. Bootstrap má 4 000 opakování a seed 20260722. Páruje chyby obou modelů na stejných řádcích a vybírá celé bloky. Bloky jsou pevné čtyřhodinové koše source|subject|čas rozhodnutí, nikoli komponenty všech překrývajících se oken. Po výběru bloků se MAE počítá ze všech jejich řádků.

## Směrová asociace vysokého a nízkého tuku

Samostatná asociace používá **všechny hodnotitelné osobní full-window development epizody s dostupným priorem**, nikoli jen out-of-sample predikce. Vysoký tuk znamená odhad ≥20 g, nízký ≤10 g. Prostřední odhady se z tohoto porovnání vynechají.

Výsledkem je průměr late_mean_delta ve vysoké skupině minus průměr v nízké. Nejde o efekt úpravy dávky a porovnání se neupravuje o ostatní rozdíly jídel. Bootstrap vybírá stejné čtyřhodinové bloky s opakováním. Replikát bez obou skupin zahodí a reportuje počet skutečně použitých replikátů; ten nemusí být 4 000. Bez některé skupiny je rozdíl i interval None.

Odhadované makroživiny nejsou skutečně změřené porce. Kladná asociace může být hypotézou pro další validaci, ne průkazem příčinného účinku tuku nebo správného přídavného inzulinu.

## Jedenáct podmínek současné brány

Všechny podmínky musí být pravdivé. Čísla níže odpovídají aktuální frozen spec a kódu; názvy jednotlivých checks samy nejsou zdrojem jejich hodnot.

| Podmínka | Mez |
|---|---|
| dostupný prior osobních segmentovaných epizod | ≥50 % |
| osobní out-of-sample predikce pozdního cíle | ≥30 |
| jejich metrické bloky | ≥30 |
| bodové zlepšení MAE pozdního cíle | ≥5 % |
| dolní 95% mez zlepšení MAE | ostře >0 % |
| full-window high-fat řádky | ≥15 |
| full-window low-fat řádky | ≥15 |
| rozdíl high minus low | ≥0,5 mmol/l |
| dolní 95% mez tohoto rozdílu | ostře >0 mmol/l |
| bodové zlepšení MAE segmentovaného TIR | ≥−5 % |
| holdout zůstal zavřený | v této mapě deklarace True; zajišťuje upstream načtení rolí |

TIR noninferiority zde používá bodové zlepšení, nikoli dolní interval jeho nejistoty. Bez predikcí helper vrátí None metriky, ale gate se je pokusí porovnat s číslem a může skončit TypeError; prázdný vstup tedy není spolehlivě převeden na běžný negativní vědecký status.

Kladný výsledek se jmenuje `PROMISING_MACRO_SIGNAL_DEVELOPMENT_ONLY`. Jinak vzniká `NO_STABLE_MACRO_SIGNAL_CLOSE_PERSONAL_PRIOR_BRANCH`. Ani kladný status nemění fázi modelu B: report ponechá M2 STOP a serving_approved=False. Jde o rozhodnutí uvnitř omezené osobní výzkumné větve.

## Artefakty a reprodukovatelnost

Vstupy zahrnují tři nutrition-* cesty, public-data-root, personal-export-dir, offline-carbs-csv, prior-split a frozen-spec. Cíle report-json/report-md/manifest standardně míří do repo/docs pod názvy MODEL-B-MAKRO-PRIOR-VYSTUP a MODEL-B-MAKRO-PRIOR-MANIFEST. Všechny tři soubory se zapisují jednotlivě atomicky; celá sada není jedna transakce.

Pět úvodních hashů dokládá shodu vymezených vstupů se spec. Report přidává osobní source_fingerprint. Skutečný AZT dataset použitý pro train však v těchto input_hashes vlastní obsahový otisk nemá; otisk prior splitu neprokazuje všechny bajty veřejných trénovacích řádků. Stejně tak `second_run_expected_byte_identical=True` je očekávání determinismu, nikoli výsledek dvou porovnaných běhů.

RUN_DATE je pevné 2026-07-22. Renderer uvádí historické počty 697/166/531 a jejich tehdejší interpretaci bez nového výpočtu těchto vět; aktuální počty jsou ve vypočtené sekci dataset. Nový běh proto potřebuje vlastní čas a kontrolu skutečných artefaktů. Procesní návrat 0 značí dokončení výstupů i při negativním statusu.

## Ověření dokumentace

Celý skript i frozen spec byly přečteny, skutečné nutrition a osobní/public exporty otevřeny nebyly. 42 kontrol provedlo původní helpery, malé skutečné ridge fits, časové foldy a přesné gate assignments vybrané z main. Ověřily vektory/chybění, katalogové vazby, příznaky, časové hrany cíle, asociaci, minimum podpory i chování prázdných metrik. Izolovaný výběr session byl nahrazen jednoduchým selektorem. Celý hlavní běh, renderer, nový kohortní výsledek, nasazení a klinické posouzení se netvrdí.
