# Model B: tři průzkumné fáze F1, F2 a F3

[Vývoj](README.md) · [M0 a rozdělení dat](model-b-m0.md) · [Šest variant outcome](../medicina/model-b-explorace.md) · [Kontext](../medicina/model-b-kontext.md) · [Reference 36 symbolů](../reference/backend/model-b-tri-faze.md)

ID: `WORKFLOW-MODEL-B-THREE-PHASE`. Platnost podle [snímku V1](../zmeny/vydani.md). Skript `backend/scripts/model_b_v2_three_phase.py` zkoumá, kolik použitelných epizod zbude při různých výsledkových oknech, jaký kontext z hodinek je u rozhodnutí dostupný a které vstupy souvisejí s pozorovaným TIR. Neučí model, nemění dávku ani neaktivuje serving. Výstupem je šest reportových souborů a manifest.

„Development“ zde znamená data vyhrazená pro výzkumný vývoj. „Holdout“ je oddělená část, jejíž výsledky se tímto postupem nemají otevřít pro ladění. „Confounder“ v této implementaci označuje další jídlo či bolus, který vstoupí do sledovaného výsledkového okna; nejde o úplné statistické odstranění všech příčin zkreslení.

## Načtení a zachování rozdělení

Hlavní funkce nejprve vyžaduje [platnou hlavičku osobního výzkumného exportu](osobni-vyzkumny-export.md). Poté načte dřívější M0 manifest a adaptéry. Osobní časová hranice se musí shodovat s předaným priorem a příznak otevření holdoutu musí být přesně False. Veřejné osoby přebírají role z prioru; skript kontroluje shodný seznam odložených osob a rovněž False.

Tato ochrana se týká role dat a nevyhodnocení holdout outcomes. Adaptéry mohou surové soubory načíst před následným omezením na development. Není to oprávnění k fyzickému čtení jen části souboru. Samotný pomocník `_load_development`, který používají také jiné skripty, nekontroluje exportní hlavičku; musí ji zajistit jeho volající.

Pro osobní epizody jsou zapnuté tři explicitní rekonstrukce: IOB podle podání, CGM pouze z minulosti a výsledkového okna. Pro veřejnou AZT1D větev se používá striktní kontrakt. Z normalizovaných CGM se připraví mapy senzorových relací, aby všech šest variant pracovalo se stejným podkladem. Přesný výběr a omezení dat vysvětlují [osobní/veřejné adaptéry](model-b-data.md).

## F1: kolik dat přežije změnu okna

Pro každou [variantu](../medicina/model-b-explorace.md) vznikají tři souhrny: osobní, veřejný a spojený. Vedle počtu kandidátů a přijatých epizod obsahují nezávislé bloky, délky oken, výsledky TIR a bezpečnostní události. F1 přidá rozdíl přijatých epizod a bloků proti `frozen_60_240` ve stejné populaci.

Základem F3 je `segmented_first_confounder_min60`: výsledek se ukončí u první následné akce a musí zůstat nejméně 60 minut primárního výsledkového okna. Taková analýza neprohlašuje změnu zmrazeného `postmeal_tir_60_240_pct`. Varianta s budoucím confounderem jako příznakem není přípustná pro model, který má rozhodovat před touto budoucí událostí. Grace varianta připouští vymezené zbytkové ovlivnění a zůstává citlivostní analýzou.

**Zkrácení okna zkrátí také sledovanou bezpečnost.** Počet L1, L2 či prudkých změn uvnitř cenzorovaného horizontu se nedá vydávat za stejně definovaný počet v celém původním +0 až +240 min okně. Vyšší počet přijatých epizod tedy není sám o sobě lepší důkaz bezpečnosti.

Pole `passes_volume_but_not_l2` testuje alespoň 300 přijatých epizod, alespoň 300 bloků a méně než 20 L2. Je to konkrétní popisný výřez F1. Současná [M1 brána](model-b-m1.md) počítá vlastní podporu před fitem a minimum L2 v ní není; F1 tento samostatný postup neřídí.

## F2: dostupnost volitelného kontextu

F2 připraví pro každou osobní development akci všech 19 [kontextových příznaků](../medicina/model-b-kontext.md). Chybějící příznak má NaN, dostupnostní flag a provenienci. Chybějící hodinky nebo celý optional export samy nevyřazují jídlo. Prázdný seznam všech osobních akcí však současný report nedokáže sestavit: při výpočtu nejnižšího a nejvyššího času nastane chyba.

Souhrn u každého příznaku uvádí počet dostupných akcí, podíl ze všech snímků, počet dostupných původně frozen-clean epizod a rozdělení zdrojů. Availability patterns ukazují, které kombinace příznaků přicházejí společně. Tyto počty měří dostupnost, nikoli přesnost predikce či klinický přínos. Stav `MEASURED` se nastavuje už při přítomnosti optional souboru; soubor jen s hlavičkou tak může mít tento stav a nulovou coverage.

Pro noční a readiness hodnoty vzniká navíc druhá diagnostická větev. První používá fyzicky rekonstruovanou dostupnost definovanou kontextovým adaptérem. Druhá nahradí dostupnost zaznamenaným příjmem `ingested_at`, pokud existuje, jinak původním available_at. Rozdíl počtů ukazuje dopad historického opožděného importu. Nejde o důkaz, že údaj byl ve skutečné aplikaci už tehdy zobrazen.

Příklad: noc skončí v 10:00, dávka je ve 12:00, ale řádek dorazí do DB až následující den. Výzkumná fyzická rekonstrukce může hodnotu použít, recorded větev ji ve 12:00 nemá. Tato odchylka je součástí metodiky a musí být vidět při interpretaci výsledku. Rozdíl počtů se neomezuje na nezáporné hodnoty.

Pro pět denních příznaků diagnostika rozlišuje:

- akci před první exportovanou nocí nebo dnem;
- chybějící vhodnou noc v intervalu [t−36 h,t] nebo readiness aktuálního/předchozího místního dne;
- chybějící metriku v nejnovějším vybraném záznamu;
- jiný, zatím nezařazený důvod.

Pro výběr noci rozhoduje nejpozdější konec a při shodě název zdroje; pro readiness nejpozdější místní datum a zdroj. Starší záznam se nedoplňuje jen proto, že má hodnotu, která nejnovějšímu chybí. Počty chybějících údajů se evidují i po místních datech akce.

F2 kontroluje u dostupných hodnot časy `observed_at` a `available_at` z provenance proti času rozhodnutí. Porušení uloží do seznamu, samotná reportová funkce kvůli němu nevyhodí výjimku. Kauzální výběr provádí původní kontextový helper před reportem; seznam porušení je samostatná diagnostika, kterou je nutné číst.

Obsahový otisk kontextu zahrnuje verzi kontraktu a seřazená jména se SHA všech přítomných optional souborů. Změna jediného bajtu mění otisk. Toto pole je ve F2 JSON a přes hash reportu vstupuje do výsledného manifestu. Je podrobnější než stopa volitelného kontextu v samostatném M1 skriptu.

## F3: popisné vztahy a jejich přesný význam

F3 používá přijaté segmentované epizody. Timing rozděluje podle **čas dávky minus čas jídla**:

| Skupina | Přesné meze |
|---|---|
| dávka před jídlem | rozdíl ≤−5 min |
| blízko jídla | −5 min < rozdíl ≤+5 min |
| dávka po jídle | rozdíl >+5 min |

Přesně −5 min patří do první skupiny. Kontinuální příznak `prebolus_minutes` má naopak znaménko **jídlo minus dávka**. Pro tutéž dávku 10 min před jídlem tedy timing skupina vychází z −10, kontinuální korelace z +10. Tato odlišnost nesmí převrátit interpretaci znaménka korelace.

Souhrny skupin obsahují počet epizod, průměr a medián dostupného TIR a podíl L1/L2. U TIR se vynechá None; rizikový jmenovatel tvoří všechny epizody skupiny a událostí je pouze hodnota přesně True. Nejde o standardizaci na stejného pacienta ani o kauzální odhad účinku časování.

Šest základních korelací pracuje s předstihem dávky, sacharidy, skutečnou dávkou, kauzálním IOB, CGM a sklonem CGM. Počítají se samostatně v osobní, veřejné a spojené větvi. Kontextové korelace se počítají jen v osobní větvi a jen pro dostupný příznak. Základní vstupní příznaky se filtrují na konečnost, TIR se v tomto helperu filtruje pouze proti None; upstream musí zajistit platné číselné outcome. Ne-konečná cílová hodnota může vést k NaN korelaci.

Pořadí nejvýše osmi signálů vyžaduje n≥20 a Spearman ρ jiné než None. Řadí podle absolutní hodnoty ρ, při shodě podle názvu. Tento výběr nemá intervaly spolehlivosti ani opravu na mnoho porovnání. Velikost asociace se nesmí zaměnit za účinnost příznaku v modelu. Pole shody směru mezi osobní a veřejnou větví je neznámé, pokud některá korelace chybí; nula se považuje za slučitelnou s oběma směry.

IOB se seskupuje na <0,5 U, 0,5 až <2 U a ≥2 U. V tomto callbacku se None převádí na nulu, proto se platnost IOB musí vyřešit už při přijetí epizody. Surová chybějící hodnota není obecně totéž co doložené nulové IOB.

## Proxy pozdního vzestupu

Na původních frozen-clean přijatých epizodách se zvolí CGM relace podle stavu v okamžiku rozhodnutí. Porovnají se maxima ve dvou oknech: [jídlo+60,jídlo+120) a [jídlo+120,jídlo+240]. Každé musí mít alespoň dvě hodnoty. Epizoda s nejvýše 30 g sacharidů je označená jako proxy pozdního vzestupu, pokud pozdní maximum převyšuje časné alespoň o 1,0 mmol/l.

Například 30 g, časné maximum 6 a pozdní 7 mmol/l splňuje obě rovné hranice. Tato funkce znovu samostatně nekontroluje všechny mezery a dostupnost bodů; opírá se o předchozí frozen-clean kontrakt. Vrací hodnotitelné počty, četnost mezi low-carb epizodami a medián rozdílu maxim. Bez hodnotitelných dat je podíl technicky 0 a medián None.

**Tvar křivky nedokládá množství ani účinek tuku a bílkovin.** Gramáže v tomto podkladu chybějí. Stejně tak se několik dávek k jednomu jídlu automaticky nepřekóduje na jednu akci: pro dělenou dávku je potřeba samostatný verzovaný kontrakt.

## Výstupy, spuštění a čtení reportu

Vstupy hlavní funkce jsou public-data-root, personal-export-dir, offline-carbs-csv a split-manifest. Výstupy se volí f1-json/f1-markdown, f2-json/f2-markdown, f3-json/f3-markdown a manifest. Výchozí názvy pod repo/docs jsou MODEL-B-V2-F1-CONFOUNDING-VYSTUP, MODEL-B-V2-F2-KONTEXT-VYSTUP, MODEL-B-V2-F3-EXPLORACE-VYSTUP a MODEL-B-V2-3FAZE-MANIFEST.

Každý soubor se uloží pomocí ověřovaného atomického zápisu. Sedm souborů však není jedna transakce: pozdější chyba může zanechat část nové sady. Manifest ukládá hashe osobního zdroje, AZT archivu, offline sacharidů, prior splitu a šesti serializovaných reportů. Jména výstupních souborů mají být rozlišitelná, protože klíčem artefaktového slovníku je basename. Chybějící optional soubor má hash None.

Reportové datum RUN_DATE je pevná hodnota 2026-07-20. Není spolehlivým časem nového spuštění; skutečný běh potřebuje vlastní časový záznam. Úspěšný procesní kód 0 znamená dokončení výstupů, nikoli schválení modelu.

Při čtení generovaného reportu mají přednost konkrétní vypočtená pole před pevnými historickými větami rendereru. Současný generátor obsahuje například konstantu 11 L2, tři vícedávková jídla a pevné shrnutí nejsilnějších korelací. Syntetický report s nulou L2, nulou vícedávkových jídel a bez HR tato tvrzení stále vytiskne. Proto je nelze převzít jako aktuální výsledek nové kohorty. Příručka zde popisuje poslední implementovaný algoritmus a jeho omezení; nevytváří nový skutečný kohortní výsledek.

## Ověření této kapitoly

Celý skript a návazné již popsané moduly byly zkontrolovány. 60 syntetických kontrol prošlo přes původní varianty, CGM kontrakt, kontextové CSV adaptéry, reportové výpočty i všechny tři renderery. Ověřily přesné časové hrany, opačné znaménko timing veličin, fyzickou/recorded dostupnost, otisky kontextu, prázdné vstupy, korelace a proxy růstu. Skutečný osobní export, kohortní běh, trénink, serverové nasazení a klinické posouzení nebyly součástí tohoto ověření.
