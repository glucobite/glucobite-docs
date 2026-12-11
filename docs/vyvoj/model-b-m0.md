# Model B M0: datový audit a zachování odděleného hodnocení

[Vývoj](README.md) · [Datové adaptéry](model-b-data.md) · [Osobní export](osobni-vyzkumny-export.md) · [Kontrakt B](../medicina/model-b-kontrakt.md) · [Reference M0](../reference/backend/model-b-m0.md)

ID: `WORKFLOW-MODEL-B-M0`. Celý `backend/scripts/model_b_m0_data_audit.py`, podle [snímku V1](../zmeny/vydani.md). M0 prověřuje, zda existuje dostatečná podpora pro další observační výzkum modelu B. Nevytváří model, uživatelský návrh dávky ani zápis do aplikační DB. Přesto **zapisuje výzkumné soubory**: report JSON, Markdown a manifest rozdělení dat. Označení read-only v jeho výstupu se vztahuje k aplikačním a zdrojovým datům.

Akce znamená skutečně podanou dávku spojenou s jídlem. Výsledek po ní patří celé skutečné léčebné trajektorii. M0 proto nedokazuje, jak by pacient dopadl při jiné nepodané dávce. Jeho kladná brána dovoluje pouze další vymezenou observační práci; není schválením serving nebo klinického používání.

## Pořadí hlavního běhu

1. Zpracuje parametry cest. Pokud osobní složka obsahuje CSV, vyžádá [platnou hlavičku exportu](osobni-vyzkumny-export.md).
2. Načte dřívější osobní i veřejné rozdělení z `--prior-split`. Pouze explicitní první inicializace smí začít bez něj.
3. Zkontroluje inventuru osobních souborů a offline sacharidů. Úplná sada souborů s nekompatibilní strukturou zastaví běh před výpočtem outcome.
4. Je-li osobní vstup připraven, načte jej a zachová nebo vytvoří časové rozdělení. Vyhodnocuje pouze vývojové akce v pěti nastaveních: striktní, tři jednotlivé rekonstrukce a jejich kombinace.
5. Načte veřejný AZT1D, zachová rozdělení osob a vyhodnocuje jen vývojové osoby. Pět osob zůstává ve veřejném holdoutu.
6. Vytvoří inventuru polí MetaboNet, souhrny a devět podmínek M0, sestaví otisky a tři výstupy ověřeně zapíše.

„Holdout zapečetěn“ zde znamená, že M0 nepočítá jeho výsledné epizody pro hodnocení. Základní adaptéry již mohou načíst surové soubory a sestavit kandidáty všech osob/časů před rozdělením. Nejde o technické znepřístupnění bajtů holdoutu nebo oddělené oprávnění operačního systému.

## Cesty a způsob spuštění

| Parametr | Význam a výchozí umístění vůči kořeni repozitáře |
|---|---|
| `--public-data-root` | Kořen AZT1D, výchozí `data/dm1-public`; očekává podadresář azt1d-v1-tabular a downloads/azt1d-v1.zip. |
| `--metabonet-parquet` | Výchozí `dm1-public/metabonet_public.parquet`; jeho kořen není stejný jako výchozí public-data-root. |
| `--personal-export-dir` | Výchozí `data/model-b-m0-export`. |
| `--offline-carbs-csv` | Výchozí `meal_catalog_carbs_estimate.csv` v kořeni. |
| `--prior-split` | Vstupní dosavadní `docs/MODEL-B-M0-SPLIT-MANIFEST.json`; nezávislý na výstupní cestě. |
| `--initialize-split` | Výslovné zahájení dosud neexistujícího rozdělení. Nesmí sloužit k opakování po ztrátě historie. |
| `--output-manifest` | Výstup rozdělení; výchozí stejný kanonický manifest v docs. |
| `--output-json` | Výchozí `docs/MODEL-B-M0-DATA-AUDIT-VYSTUP.json`. |
| `--output-markdown` | Výchozí `docs/MODEL-B-M0-DATA-AUDIT-VYSTUP.md`. |

Dokumentační běh tento hlavní skript nespouštěl a jeho výchozí soubory nepřepisoval. Výše uvedené cesty popisují chování existujícího nástroje. Při budoucím vyhrazeném výzkumném běhu mají konkrétní vstupy, dosavadní manifest a všechny tři cíle tvořit kontrolovaný balík; samotný nový název výstupu nevytváří oprávnění přelosovat data.

## Co je platné předchozí rozdělení

Bez initialize musí být JSON čitelný objekt s personal_time_split a public_subject_split. Osobní část vyžaduje status začínající `SEALED`, čas first_holdout_decision_at a výslovné sealed_holdout_outcomes_opened=False. Veřejná část musí mít neprázdné seznamy textových identit development a holdout, bez duplicit a průniku, a také výslovně False u otevření výsledků.

Initialize odmítá existující prior i existující kanonický manifest, i když se výsledky mají zapisovat jinam. Hlavní funkce navíc odmítá existující výstupní manifest. Chybějící nebo poškozená historie při běžném opakování je chyba, nikoli pokyn vytvořit nové 80/20 rozdělení.

Současná kontrola vyžaduje zapečetěnou **osobní** hranici i pro opakování bez osobního exportu. Manifest s osobním statusem PENDING_REQUIRED_EXPORT po veřejném prvním běhu touto kontrolou neprojde. Tuto větev nelze popsat jako libovolně opakovatelný veřejný audit bez předchozí osobní historie.

## Osobní časové rozdělení a embargo

Akce se seřadí časem dávky a event_id. Při první inicializaci a alespoň pěti akcích tvoří holdout posledních `max(1, ceil(0,20 × počet))` akcí. Jeho první čas dávky je hranice. Vývojová akce musí mít konec svého výsledkového okna, tedy meal_at +240 min, **ostře před** první holdout dávkou −30 min. Dotýkající se okna se nepřijmou; zbytek tvoří embargo.

Při opakování se dřívější časová hranice převezme v UTC a nepřepočítává podle nového počtu akcí. Nové akce při hranici a po ní patří do holdoutu, dřívější musí stále splnit embargo. I zmenšený export s méně než pěti akcemi zachová původní hranici; může přitom mít právě nula přítomných holdout akcí. Zachovaná hranice není tvrzení, že nový balík obsahuje všechny dřívější události.

Při první inicializaci s méně než pěti akcemi helper vrací INSUFFICIENT_ACTIONS_TO_SEAL a prázdnou množinu vývojových ID. Tento výsledek nemá běžná početní pole zapečetěného splitu. Hlavní osobní větev a Markdown ale pro auditovanou osobní sadu tato pole později očekávají; takový malý vstup nemá doložený úspěšný úplný průchod. Není správné slibovat plný report jen proto, že helper vrátil stav nedostatku dat.

Akce holdoutu se do manifestu zapisují jako 20znakové hashové tokeny založené na zdrojovém otisku a action_id. Změna zdroje tedy může změnit token i při stejném ID, zatímco časová hranice zůstane. Uchovává se původní split hash, aktuální content hash a počty vývoje/embarga/holdoutu. Tokenizace nemění skutečnost, že manifest je interní výzkumný artefakt.

Přímý helper toleruje u staršího předaného osobního slovníku chybějící příznak otevření jako False; vstupní `_read_prior_split` jej z načteného manifestu vyžaduje výslovně. Hlavní skript používá přísnější cestu. Odlišné chování přímého programového volání není důvodem obejít kontrolu na vstupu.

## Inventura a pět osobních průchodů

Nutné jsou jídla, dávky, uložené odpovědi, CGM a jediný řádek meta s odpovídající exportní verzí. Předběžná inventura u dávek výslovně ověří amount a meal_event_id a u offline sacharidů pět hlaviček meal_id/name/carbs_grams_estimate/confidence/note. Úplnou typovou a řádkovou validaci potom provádí [osobní adaptér](model-b-data.md). READY v inventuře tedy ještě neznamená úspěšné epizody.

Striktní průchod zachovává původní kontroly dostupnosti. Jednotlivé ablace povolují zvlášť fyzickou rekonstrukci IOB, minulých CGM příznaků nebo hran outcome. Kombinovaný průchod povolí všechny tři. Každá použije stejné vývojové action_id, předem vytvořený CGM kontrakt a relace, takže lze porovnat, která překážka zmizela.

„Záchrana stupně“ znamená pouze, že původní kategorie překážky už danou akci neblokuje. Po odstranění překážky v IOB může následně chybět outcome a epizoda stále není měřitelná. Report proto odděluje odstranění původní překážky, způsobilost a čistou trojici. Mapování kategorií používá řetězce důvodů: IOB pokrytí, vstupní CGM nebo outcome/coverage. Neznámý důvod dostane kategorii None.

M0 souhrn rozlišuje measured_only_clean a rekonstrukční příznaky. Pole ai_reconstructed_clean_triple_count zde znamená přítomnost **libovolného příznaku rekonstrukce**, nikoli důkaz volání AI. Samostatný původ sacharidů a jeho confidence se vykazují zvlášť. Uložené meal_responses slouží ke kontrole vazby, nepoužijí se jako hotový trénovací label.

## Souhrny a devět podmínek brány

Čisté epizody se sčítají po osobách, denní době a původu sacharidů; L1/L2 a prudká změna se počítají při příznaku přesně True. Procenta mají při prázdné podpoře hodnotu 0. Číselné rozdělení dává count/min/medián/max a filtruje None, ale samostatně nefiltruje NaN nebo nekonečno. Správnou konečnost musí dodat dřívější kontrakt.

Objemové a bezpečnostní počty se slučují z veřejného vývoje a auditované osobní větve. Počet nezávislých bloků je součet zdrojových bloků; veřejná podpora osob se posuzuje samostatně.

| Podmínka M0 | Přesná mez nebo význam |
|---|---|
| Jednoznačný outcome bez úniku | Pevná deklarace True v této verzi skriptu. |
| Zmrazený kontrakt a interpretační hranice | Pevná deklarace True, nikoli nově vypočtený test každého souboru. |
| Osobní export | status přesně AUDITED. |
| Čisté vývojové trojice | společně alespoň 300. |
| Nezávislé vývojové bloky | společně alespoň 300. |
| Veřejné osoby s čistou trojicí | alespoň 15. |
| L1 epizody | společně alespoň 20. |
| L2 epizody | společně alespoň 20. |
| Prudké změny | společně alespoň 20. |

Všechny podmínky musí platit. Výstup GO_MODEL_B_M1 opravňuje v tomto protokolu další observační baseline; NO_GO_MODEL_B_M1 ji nepovoluje. M0 sám M1 nespouští a obě větve reportují attempt_executed=False. Hlavní funkce po úspěšném vytvoření reportu vrací procesní kód 0 i při NO_GO. Automatizace proto musí číst verdikt, ne zaměnit úspěšný běh programu za úspěch vědecké brány.

## Výstupy, data a datum

JSON zahrnuje souhrny, původ, manifest i podrobné veřejné vývojové epizody s časy a identitami. Není automaticky anonymním publikačním podkladem. Markdown uvádí zvolené souhrny a interpretační text, ne úplný strojový důkaz. Některé jeho věty jsou pevné historické nebo metodické formulace a nelze je číst jako nové měření pro libovolný dodaný dataset. Například inventura MetaboNet obsahuje pevný status o známých sacharidech, jak vysvětluje [datový adaptér B](model-b-data.md).

`RUN_DATE` a reportové run_date jsou konstantně 2026-07-20; dnešní spuštění je samo nezmění na dnešní datum. K prokázání skutečného běhu je třeba samostatná evidence času, vstupů a výstupních otisků. Stejně tak feature_catalog označení validated znamená katalogový stav této verze, nikoli provedenou klinickou validaci při každém spuštění.

Zapisuje se v pořadí manifest, JSON, Markdown přes ověřený atomický zápis jednotlivého souboru. Ověření zahrnuje dočasný soubor, nahrazení a opětovné přečtení; již totožný soubor se nepřepisuje. Celá trojice ale není jedna databázová transakce: chyba pozdějšího výstupu může ponechat novější předchozí soubor. Výstupní tisk obsahuje verdikt, základní počty a hashe všech tří serializací.

## Ověření dokumentace

Společně s exportní hlavičkou prošlo 76 syntetických kontrol původních těl: ochrana dřívějších rolí, explicitní inicializace, zmenšený export, přesná hranice embarga, nedostatek akcí, souhrny, záchrana stupně a všech devět bran. Celá hlavní funkce a Markdown renderer byly přečteny, ale v tomto běhu nebyly spuštěny nad skutečnými daty. Nejde o nový M0 kohortní výsledek. [Reference](../reference/backend/model-b-m0.md) mapuje všechny vlastní funkce, vnitřní pomocné funkce i řadicí callbacky.

Navazující [M1 observační srovnání](model-b-m1.md) má vlastní bránu nad aktuálními daty: vyžaduje podporu L1 a prudkých změn, minimum L2 v ní není. Proto se podmínky tohoto M0 skriptu nesmějí vydávat za univerzální podmínky všech navazujících fází.

Další zdroje mají samostatné audity: [TN12](model-b-tn12.md) a [CLVer/D1NAMO](model-b-dalsi-kohorty.md). Jejich místní počty a podpůrné brány používají odlišné podmínky; nesčítají se automaticky s původním M0.
