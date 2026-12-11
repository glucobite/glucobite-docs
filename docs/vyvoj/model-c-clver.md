# Model C: samostatné potvrzení CLVer

[Vývoj](README.md) · [Čtyři potvrzovací kohorty](model-c-nove-potvrzeni.md) · [Kalibrace M3-v2](model-c-m3-v2.md) · [Úplná reference](../reference/backend/model-c-clver.md)

`nightly_model_c_confirm_clver.py` obsahuje samostatný potvrzovací protokol CLVer se stejnou cílovou kalibrací na šestnácti osobách jako předchozí M3-v2 potvrzení. V [současném snímku](../zmeny/vydani.md) je dostupná předběžná kontrola `preflight`; vlastní režimy `primary` a `reproduce` zastaví ochrana historické verze labelu. Úspěšný preflight není potvrzení modelu, platnosti labelu ani klinické vhodnosti.

## Co kontrolují jednotlivé režimy

Všechny režimy nejprve ověří šest SHA: specifikaci, rodičovskou hypotézu, ZIP, rozbalenou CGM tabulku, rozbalenou dávkovou tabulku a seznam účastníků. ZIP a rozbalené soubory jsou samostatné vstupy s vlastními otisky; tento skript nic nerozbaluje ani neporovnává jednotlivé členy ZIP s rozbalenými soubory. Výchozí cesty pouze ukazují na již připravený ingest.

Potom se čtou hlavičky tří tabulek. Kontrola vyžaduje přesné názvy potřebných sloupců, ale ne jejich pořadí, jedinečnost ani úplný obsah. Teprve po SHA a hlavičkách se větve oddělí:

| Režim | Chování v současném kódu |
|---|---|
| `preflight` | Výchozí režim. Při shodě otisků a potřebných hlaviček vypíše `preflight: PASS` a vrátí se. Ochranu historického labelu nevolá. |
| `primary` | Po stejném ověření vstupů volá ochranu historického labelu; současný label v2 je odmítnut před ingestem a zápisem ledgeru. |
| `reproduce` | Má stejnou současnou ochranu jako primární režim; nespouští aktuální přepočet starého potvrzení. |

Hashování již čte celé vstupní soubory. Selhání souboru, SHA nebo hlavičky tedy může předcházet chybě labelu. Preflight není kontrola pouze názvů cest a nemá se popisovat jako nulové čtení dat.

## Výběr CGM

Tabulka `DeviceCGM.txt` má povinné názvy `RecID`, `PtID`, `DeviceDtTm`, `RecordType`, `Value`, `Units`, `ISIG` a `Unusable`. Vlastní načítání používá pouze ID osoby, čas, typ, hodnotu a příznak nepoužitelnosti. Povinná přítomnost `Units` neznamená, že se jeho hodnoty kontrolují nebo přepočítávají; protokol interpretuje `Value` jako mg/dl podle svého zmrazeného zdroje.

Pandas čte po 400 000 řádcích, jako text, v Latin-1 se svislítkovým oddělovačem a bez automatického převodu obvyklých textů na chybějící hodnoty. Řádek musí současně splnit:

- `RecordType` po oříznutí a sjednocení velikosti písmen je `cgm`;
- `Unusable` po stejné úpravě není jedna z hodnot `1`, `true`, `yes`, `y`;
- číselná hodnota je v rozsahu 9 až 720 mg/dl včetně;
- čas se podařilo převést a ID osoby není po oříznutí prázdné.

Jiné neznámé texty příznaku, například `maybe`, nejsou automaticky odmítnuty. Tato funkce nerozhoduje klinický význam každého možného příznaku. Hodnoty se seskupí po osobách, jednotlivé části tabulky se uchovávají v paměti pro následné spojení.

Časy přijímají formát měsíc/den/rok a 12hodinový čas se sekundami a AM/PM. Neúspěšný převod dává NaT a následný filtr jej vyloučí. Neexistuje obecný fallback na ISO, který obsahuje jiný potvrzovací skript. Ověření při dokumentování použilo pandas 2.3.3, jehož převod poskytl nanosekundové hodnoty; tato konkrétní verze je součástí důkazu provedení.

CGM audit uvádí celkový počet, přijaté řádky, jiné typy, explicitní nepoužitelnost a neplatnou hodnotu nebo čas. **Prázdné ID s jinak platným CGM se odmítne, ale nemá samostatné vylučovací počítadlo.** Součet uvedených přijatých a odmítnutých kategorií proto nemusí odpovídat celkovému počtu. Rozdíl sám neznamená, že byl takový řádek použit ve výpočtu.

## Dokončené bolusy a seznam účastníků

`DevicePumpBOLUSCOMPLETED.txt` používá `PtID`, `DeviceDtTm`, `InsulinDelivered` a `BolusType`; hlavička vyžaduje také `RecID`. Na rozdíl od CGM se dávková tabulka čte celá. Přijme jen neprázdné ID, platný čas, konečné kladné množství a typ přesně `Standard` po oříznutí. Velikost písmen se nesjednocuje: `standard` není přijato jako `Standard`.

Více dokončených bolusů stejné osoby se shodným časem se sloučí maximem `InsulinDelivered`. Hodnoty 2 U a 3 U tak dávají jednu událost 3 U. Nečtou se bazální ani souhrnné inzulinové tabulky. Souhrn uchovává počty všech typů v původních řádcích, přijatých standardních dávek před a po sloučení i počet všech ostatních řádků.

Osoby s přijatým CGM a bolusem postupují do [builderu v2](../medicina/model-c-riziko.md), dostanou předponu `CLVer:` a obvyklou šestici normalizovaných polí: příznaky, labely, časy, pozdější inzulin, jeho příznak a osoby. ID má kapacitu 96 znaků. Prázdný výsledek má features 0 × 51. Před normalizací se neuplatňuje seznam účastníků jako povolená množina osob.

`PtRoster.txt` slouží pouze k početnímu srovnání. Čte se druhé pole každého datového řádku bez ohledu na pořadí názvů v hlavičce. Kontrola hlavičky přitom vyžaduje jen přítomnost `RecID` a `PtID`. U prohozených sloupců tak preflight hlavičku přijme, ale počet může být založen na `RecID`. Pevné otisky konkrétního protokolu brání svévolné záměně skutečného souboru; samostatné helpery nejsou obecným robustním CSV rozhraním.

Souhrn `model_c_prior_use_audit` obsahuje pevně zapsané tvrzení o předchozím použití CLVer pro Model B a nepoužití pro Model C. Funkce sama historii přístupu nevyhledává a takový audit neprovádí. Je to deklarace protokolu, která potřebuje samostatný historický důkaz; není to měření vzniklé při načtení tabulek.

## Zdrojové učení a dva cílové panely

Vývojové vstupy jsou ověřené cache DCLP3, DCLP5, Flair a Loop. Hlavní běh vyžaduje přesně tyto názvy bez ohledu na velikost písmen. V každé studii oddělí zdrojové fit a kalibrační osoby, společně naučí logistickou pipeline a na zdrojových kalibračních osobách Plattův převod s rovnou celkovou vahou studií. Přesný výpočet a omezení malých zdrojových skupin popisuje [M3-v2](model-c-m3-v2.md).

CLVer role používají pevný název studie `CLVer` a deterministický výběr. Prvních šestnáct osob kalibruje cílový převod, zbytek hodnotí. Podpora vyžaduje osm hodnoticích osob a dvacet pozitivních oken. Nedostatek vrací `insufficient_support` před predikcí, s metrikami a parametry `None`. Dostatečná podpora spustí cílový ridge-Platt s penalizací 20 a rovnou celkovou vahou kalibračních osob.

Výsledek `pass` nebo `fail` vychází z biasu, ECE a podporovaných rizikových pásem společné [kalibrační brány](model-c-nocni-pso.md#podmínky-úspěchu). Hodnoticí labely do cílového fitu nevstupují. Absolutní větev však explicitně nevyžaduje obě hodnoticí třídy; při dostatečném počtu výhradně pozitivních oken může vzniknout AUROC NaN. Podpora pozitivních oken není záruka definované diskriminační metriky.

Samostatný `zero_shot_discrimination` používá všechny cílové příklady, pouze zdrojový model a zdrojový Plattův převod. Popisuje AUROC alespoň 0,60, AUPRC/četnost alespoň 1,50 a přísně vyšší pozorovanou četnost nejvyššího než nejnižšího podporovaného pásma při alespoň dvou pásmech. Nevytváří osobní skóre vůči vlastní historii a nemění formální verdikt. Neprázdná jednotřídní data označí jako nehodnotitelná; prázdná matice ale může selhat při predikci ještě před tímto vlastním rozlišením.

## Jeden úspěch nestačí pro celkový průchod

Skript rozlišuje `PASS_CLVER_ABSOLUTE_GATE`, `FAIL_CLVER_ABSOLUTE_GATE` a `INSUFFICIENT_SUPPORT_CLVER`. Zvlášť tvoří celkový M3-v2 stav. Konstantní počet předchozích úspěšných potvrzovacích kohort je zde nula, požadované minimum dvě. CLVer může přidat nanejvýš jeden úspěch.

Při nezměněných konstantách tedy **ani úspěšný CLVer nepřepne celkový stav na GO**. Skript nenačítá průběžně rostoucí registr předchozích úspěchů a jeho konstanta se sama neaktualizuje podle pozdějšího výsledku jiné studie. Obecná větev pro dosažení dvou úspěchů je v kódu přítomna, ale její dosažitelnost se musí posoudit podle těchto konkrétních konstant.

V reportu zůstává `serving_approved=false` i `m4_started=false`. Historická formulace doporučení nebo preflight PASS není oprávnění začít zobrazovat absolutní procenta uživateli.

## Artefakty a reprodukce

Zachovaná primární větev za ochranou zapisuje ledger před ingestem. Jeho obsah zahrnuje pevné datum, specifikaci a SHA skriptu. Kontrola existence před atomickým zápisem nezajišťuje výhradní vznik souboru proti souběžnému procesu.

Reprodukce vyžaduje bajtově totožný ledger včetně aktuálního SHA skriptu. Na rozdíl od čtyřkohortního skriptu nemá větev technického dodatku. Vyžaduje současně normalizované NPZ i souhrn a ověřuje jejich logický a souborový otisk proti souhrnu. Chybějící nebo změněná cache vede k chybě, nikoli novému ingestu. Samotný souhrn nemá nezávislý podpis; jde o kontrolu vnitřní shody uložených artefaktů.

Zdrojový model se znovu vytváří z vývojových cache. Jeden hlavní běh neprovádí sám dvě nezávislá učení ani porovnání dvou reportů, přestože specifikace uvádí požadavek dvou bajtově totožných běhů. Jeho splnění potřebuje doklad samostatného opakování. Výsledkový JSON a Markdown se zapisují jednotlivě atomicky, celý souborový výstup není jedna transakce.

Renderer obsahuje tabulky ingestu, absolutní kalibrace a zero-shot metrik, celkový počet úspěchů a doporučení. Věty o nepoužité kohortě, dřívější nedostupnosti OneDrive ZIP a použití duplicitní kopie jsou pevný text převzatý z protokolu; renderer tyto skutečnosti právě nezjišťuje. Do čistopisu současného provozního návodu z nich nelze odvodit obecný pokyn k práci s archivy nebo jejich nynější dostupnost.

## Rozsah provedené kontroly

Prošlo 42 syntetických kontrol původního parseru a pandas ingestu, filtrů, builderu v2, hlaviček, NPZ, skutečného malého zdrojového modelu a cílového fitu, metrik a rendereru. Původní preflight se provedl se skutečnými novými hlavičkami a výslovně náhradními výsledky SHA; primární i reprodukční main jen po odmítnutí historického labelu. Skutečné CLVer tabulky, archiv, vývojová cache ani větev za ochranou se při dokumentování nespouštěly. Z toho nevzniklo nové klinické potvrzení.

Navazující [protokol IOBP2](model-c-iobp2.md) čte jiný původní inzulinový proud s odděleným dodaným bolusem a bazálem. Má také vlastní manifest a přímo implementované porovnání bajtové shody obou reportů a manifestu při reprodukci.
