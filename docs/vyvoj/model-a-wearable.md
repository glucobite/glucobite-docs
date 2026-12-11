# Model A-v2: přínos nositelné elektroniky

[Vývoj](README.md) · [Vstupy a příznaky](model-a-wearable-data.md) · [Hodnocení a rozhodovací pravidla](model-a-wearable-hodnoceni.md) · [Úplná reference 68 symbolů](../reference/backend/model-a-wearable.md)

Experiment porovnává predikci CGM za 30 minut ze samotné historie glukózy se stejným typem modelu doplněným o dostupný tep, aktivitu, teplotu a případně elektrodermální aktivitu a spánek. „Ablace“ zde znamená porovnání dvou variant nad stejnými osobami, stejnými okny a stejnými parametry učení. Baseline je nově naučený CGM-only regresor, nikoli persistence nebo již nasazený Model A.

Celý `backend/scripts/model_a_v2_wearable_ablation.py` je samostatný výzkum s rolí `research_only_no_current_model_a_phase_change`. Nevytváří serving balík, nepřepisuje současný shadow model ani M4/M5. Název panelu `deployable_context` je označení výzkumné sady příznaků; nedokládá dostupnost funkce v mobilní aplikaci. Pro běžné používání platí [současný Model A](../technika/model-a.md).

## Poslední doložený výsledek

Souhrnný výstup experimentu má verdikt **INCONCLUSIVE**. Vybrán byl `deployable_context__shallow`. Celková podmínka nezhoršení MAE prošla, ale nepodařilo se doložit požadované alespoň desetiprocentní zlepšení dolní mezí intervalu nejistoty při rychlých změnách CGM.

| Uložený PhysioCGM výsledek | CGM-only | S kontextem |
|---|---:|---:|
| Celková MAE, 30 683 oken | 0,760736 mmol/l | 0,761805 mmol/l |
| MAE při rychlých změnách, 1 165 oken | 1,390252 mmol/l | 1,376379 mmol/l |

Uložený 95% interval relativního zlepšení při rychlých změnách je −0,522693 až 2,602284 %. Interval rozdílu celkových MAE, kontext minus CGM-only, je −0,002137 až 0,004507 mmol/l. První nesplňuje požadovanou dolní mez +10 %; druhý splňuje horní mez +0,05 mmol/l. Rozhodnutí není založeno pouze na bodovém zlepšení přibližně 1 %.

Tato čísla pocházejí z existujícího agregovaného reportu `MODEL-A-V2-WEARABLE-VYSTUP.json/.md`, nikoli z nového přepočtu skutečných dat v dokumentačním běhu. Jejich současné otisky, stejně jako otisky implementace, testového souboru, specifikací, kauzálního manifestu, vývojového reportu a ledgeru, byly porovnány s uloženou evidencí reprodukovatelnosti a souhlasí. Původní predikční cache ani původní kohorty se kvůli dokumentaci nečetly. Evidence uvádí dvě bajtově shodné reprodukce a sedm historicky prošlých testů; tyto historické počty nejsou vydávány za nové spuštění testů.

Pevné `run_date` je 22. července 2026. [Platnost snímku](../zmeny/vydani.md) a interní časová osa odlišují tento údaj od pozdějšího uložení výsledků do historie a od kontroly dokumentace. Žádné nasazení z experimentu se nedokládá.

## Čtyři fáze a jejich soubory

| Příkazová fáze | Co provede | Hlavní výstup |
|---|---|---|
| `stage1` | Zkontroluje časové vztahy ve třech zdrojích, sestaví audit a při nulových vykázaných chybách zmrazí návrh. | `MODEL-A-V2-WEARABLE-CAUSAL-MANIFEST.json`, `…STAGE1-FROZEN-SPEC.json`. |
| `development` | Odděleně hodnotí čtyři kandidáty na Racial #24 a D1NAMO, vybere jednoho a zapíše jeho konfiguraci. | `…DEVELOPMENT.json`, `…STAGE2-FROZEN-SPEC.json`. |
| `confirm` | Zapíše záznam otevření, potom načte PhysioCGM a provede hodnocení po osobách. Uloží predikce a reporty. | `…PHYSIO-OPEN-LEDGER.json`, CSV predikcí a `…VYSTUP.json/.md`. |
| `reproduce` | Načte uložené predikce a podpůrné JSON soubory a znovu vypočte souhrn. | Report JSON/Markdown; volby `--json` a `--md` mohou určit nové cesty. |

Výchozí vstupy jsou pod `dm1-public`, cache pod `data/dm1-public-ingest/model-a-v2-wearable` a reporty pod `docs`. Cesty prvních tří fází nejsou samostatné argumenty CLI. Příkazy proto nejsou neškodný náhled: první tři fáze čtou výzkumné zdroje a zapisují experimentální artefakty. V této dokumentační zakázce běžely pouze jejich izolované původní funkce se všemi cestami přesměrovanými na nově vytvořené syntetické soubory uvnitř dokumentace.

## Co znamená zmrazení a jednorázové otevření

`stage1` i `development` odmítnou běh, pokud již existuje ledger otevření PhysioCGM. `confirm` vyžaduje Stage 2 a odmítne existující ledger. Nový ledger zapisuje **před** načtením surových výsledků a nastaví počet otevření na jedna, počet dalších ladění na nula a zákaz znovuotevření. Selhání pozdějšího načítání nebo učení tedy ledger neodstraní; další standardní confirm bude odmítnut.

Jde o kontrolu existence následovanou atomickým zápisem, nikoli atomické získání výlučného zámku. Čítače nejsou sledováním všech jiných procesů nebo přístupů k datasetu. Reprodukce z uložené cache nevolá loader PhysioCGM ani nový fit, ale čte také specifikace, vývojový report, ledger a kauzální manifest; formulace „pouze cache“ se vztahuje k predikčním datům, ne ke všem čteným souborům.

Soubory obsahují obsahové a souborové otisky. Současná orchestrace však tyto uložené odkazy mezi fázemi **obecně neporovnává s očekávanou hodnotou před použitím**. Vývoj nekontroluje uložený obsahový hash Stage 1. Confirm ze Stage 2 přečte názvy panelu a konfigurace, ale vlastní příznaky, parametry LightGBM a brány vezme z aktuálních konstant kódu. Samotný uložený JSON proto není technickou pojistkou nezměněných parametrů. Aktuální shodu tohoto konkrétního experimentu dokládá samostatně porovnání artefaktů uvedené výše.

Reprodukce načte CSV, vypočte jeho současný hash a zapíše jej do nového reportu. Předem jej neporovná s dříve schváleným hashem cache. Funkce `reproduce_reports` také sama neporovnává výsledné bajty s předchozím reportem; pouze zapisuje a vypíše nové hashe. Bajtová shoda v evidenci výsledku je další provedená kontrola, nikoli automatická záruka každého vyvolání příkazu.

## Bezpečný význam výzkumného výsledku

Confirm není nasazení modelu naučeného na D1NAMO do PhysioCGM bez učení. Na PhysioCGM se pro každou vynechanou osobu znovu učí oba regresory na ostatních tamních osobách; oddělené osoby slouží vnitřní kalibraci. Potvrzuje se tedy zvolený postup a panel na dalším zdroji s osobním oddělením rolí. Trénované modely z této orchestrace nejsou ukládány do serving registru.

Intervaly 50/80/90 % jsou vedlejší popisný výstup. Nejsou podmínkou PASS a neslouží jako rekalibrace nynějšího uživatelského Modelu A. Uložené názvy a licenční poznámky specifikace jsou součástí provenience experimentu; nepředstavují nové povolení distribuce datasetů nebo naučených artefaktů. Pro případné zveřejnění platí [stav vydání a hranice dokumentace](../zmeny/vydani.md).

## Ověření této kapitoly

Vedle úplného čtení kódu, obou specifikací a historie bylo provedeno 94 syntetických kontrol. Zahrnuly původní adaptéry všech tří zdrojů, nově vytvořené vnořené ZIP/pickle soubory, 18/16 CGM příznaků, oddělení osob, skutečné malé LightGBM fitování se standardními konfiguracemi, 2 000 vývojových a 5 000 potvrzovacích bootstrapů a celé čtyři fáze. Confirm měl čtyři vymyšlené osoby a 148 oken; nejde o nový výsledek skutečného PhysioCGM.

Opakovaná reprodukce syntetického reportu byla bajtově shodná a současně byly zakázány nový fit i znovuotevření loaderu. Samostatné negativní zkoušky prokázaly přijetí změněných syntetických parametrů Stage 2 bez kontroly jejich hashe a přijetí změněné syntetické cache do nového reportu. Zjištěné meze jsou evidovány; aplikace se při dokumentování neopravovala.
