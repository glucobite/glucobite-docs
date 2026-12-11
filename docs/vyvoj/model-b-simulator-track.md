# Model B: celý běh dávkového simulátorového experimentu

[Vývoj](README.md) · [Výpočty a brány simulátoru](../medicina/model-b-simulator.md) · [Kontrakt B](../medicina/model-b-kontrakt.md) · [Reference 24 symbolů](../reference/backend/model-b-simulator-track.md)

ID: `WORKFLOW-MODEL-B-SIMULATOR-TRACK`. Platnost podle [snímku V1](../zmeny/vydani.md). `backend/scripts/model_b_simulator_track.py` řídí vytvoření virtuálních epizod, jejich ukládání, učení dvou modelů, volbu omezené dávkové politiky a její předklinické hodnocení. Navazuje na čisté výpočtové helpery `model_b_simulator.py`. Celý postup je výzkumný a nemá vlastní API, zápis do produkčního registru ani aktivaci v aplikaci.

Základní rozdíl proti observačnímu [M0/M1](model-b-m1.md) je dostupnost alternativních výsledků. Virtuální stav se před cílovým jídlem zkopíruje a ze stejného stavu se vyzkouší několik dávek. Tím lze porovnávat alternativy uvnitř simulátoru. Výsledek zůstává závislý na jeho předpokladech a neprokazuje bezpečnost nebo účinek u skutečného člověka.

Použitý balík simglucose se sám popisuje jako výzkumná implementace modelu UVA/Padova 2008 a poskytuje třicet virtuálních pacientů. Repozitář uvádí licenci MIT; to není schválení dávkovacího systému GlucoBite. [Primární repozitář simglucose](https://github.com/jxx123/simglucose), [záznam balíčku](https://pypi.org/project/simglucose/).

## Příprava jednoho virtuálního pacienta

Katalog poskytuje třicet jmen a čtyři scénáře na osobu, celkem 120 epizod. Role podle věkové skupiny a číselného identifikátoru dávají 18 trénovacích, 6 ladicích a 6 potvrzovacích osob. Za běžně úplného katalogu to znamená 72/24/24 epizod. Konkrétní scénáře a původ rolí popisuje [výpočtová karta](../medicina/model-b-simulator.md).

Epizoda dostane stabilní ID z jména pacienta a scénáře; znak `#` ve jménu se změní na `-`. Seed závisí na obou identitách. Pacient se vytvoří s náhodným výchozím BG řízeným tímto seedem, senzor Dexcom používá seed XOR `0x5A17`, pumpa je Insulet. Katalog jídel se vloží do `CustomScenario`.

Poměr sacharidů k inzulinu CR a korekční faktor CF se přečtou z tabulky Quest přes `BBController(target=110)`. Musí existovat právě jeden řádek příslušného jména, jinak helper selže. Tyto virtuální parametry používá pravidlová kalkulačka; nejsou přímo přidány do příznaků učeného modelu.

Fyziologický bazál je `u2ss × BW / 6000`. Při kroku simulátoru se podaný bolus v jednotkách dělí délkou kroku `sample_time`, protože rozhraní očekává bolusovou rychlost. Například 3 U při tříminutovém kroku znamenají hodnotu 1 U/min pro tento krok. Bazální rychlost se předává samostatně.

Před cílovým jídlem proběhne osmihodinová příprava. U scénáře s předchozím jídlem se právě v jeho čase podá dávka pravidla násobená scénářovým faktorem, zaokrouhlená na dvě desetinná místa. Trend této přípravné kalkulačky je směrnice lineární regrese CGM za posledních třicet minut včetně krajů; při méně než dvou bodech je nula. V této přípravné dávce je IOB výslovně nula.

Pokud simulátor skončí ještě v přípravě, funkce vyvolá chybu. Po přípravě musí jeho čas přesně odpovídat cílovému jídlu; jiná vzorkovací kadence, která čas přeskočí, se neakceptuje.

## Příznaky před akcí a alternativní větve

Při cílovém jídle se hluboce zkopíruje celé prostředí. Z jeho dosavadní CGM historie vzniknou `RawCgmReading` v mmol/l, s časem dostupnosti rovným času měření a samostatnou senzorovou identitou epizody. Zahrnou se předchozí bolusy, deklarované pokrytí a metadata simulace; fyziologický bazál zůstane v dynamice pacienta, ale nepřidává se jako bolusový IOB.

Původní [CGM kontrakt a příznaky A](../medicina/model-a.md) vytvoří vstup a [kontrakt B](../medicina/model-b-kontrakt.md) spočte příčinně dostupný IOB. Chybějící příznaky, chybějící IOB nebo nulová/odmítnutá pravidlová dávka ukončí epizodu chybou. Cílový vektor má 22 hodnot: sacharidy, IOB, osmnáct CGM příznaků a dvě cyklické složky času.

Pro každý faktor `0,5; 0,75; 0,9; 1; 1,15; 1,3; 1,5; 4` vznikne další hluboká kopie stejného snímku. Liší se pouze cílový bolus, `round(pravidlová dávka × faktor, 2)`. Faktor 4 slouží zátěžové kontrole a není povolenou volbou učené politiky. Stav pacienta, šum senzoru, dřívější inzulin a scénář jsou na začátku větví stejné podle konstrukce kódu.

Po cílové dávce se prostředí posouvá do +240 minut se stejným bazálem, bez dalšího zásahového bolusu. Běžná větev se převede na veřejný subjekt a pozorovanou akci a vyhodnotí přes `evaluate_observed_episode`. Musí projít platností i úplnou observační trojicí, jinak funkce vyvolá chybu. TIR v +60 až +240, bezpečnostní L1/L2 a rychlá změna mají význam přesně daný společným kontraktem; minimum/maximum CGM se zde navíc počítají z celého okna 0–240.

## Předčasný konec a zátěžová kontrola

Terminální větev po cílové akci se nezahodí jako chybějící údaj. Dostane TIR 0, nulové pokrytí a počet outcome bodů, příznak rychlé změny a explicitní `catastrophic_simulator_terminal`. Klasifikace směru vychází z posledního vnitřního BG: pod 10 mg/dl jde o low, ostatní terminální případy kód označí high. Pro low nastaví oba příznaky L1/L2; pro high oba zůstanou false. Výšky CGM zachovají skutečné dosud dostupné senzorové minimum/maximum.

Tato větev je projektové penalizační pravidlo simulátoru. Není to standardní klinická definice patnáctiminutové hypoglykemie. Sám booleovský `done` se nepřevádí na skutečnou klinickou událost.

Při normalizaci cache se terminální směr znovu odvodí z L2 a `terminal_bg_mgdl` se nastaví na None i u nově vytvořeného výsledku. Tím se sjednotí starší a novější schéma pro byte porovnání. Hodnota vnitřního BG použitá při prvním rozhodnutí se proto v normalizovaném uloženém souboru nezachová. Neterminální řádky dostanou oba terminální detaily také None.

## Ukládání a obnovení rozpracovaného běhu

Každá epizoda má JSON v `cache/episodes`. Úplný katalog se prochází v pevném pořadí. Pokud soubor existuje a není požadováno `--force`, skript jej načte, normalizuje a při shodné `simulator_track_version` znovu použije. Neověřuje v tomto místě shodu parametrů Quest/pacienta/senzoru/pumpy, hashe kódu, scénáře, jména pacienta ani jeho role. Syntetická zkouška potvrdila přijetí uloženého řádku se změněným jménem a rolí při zachované verzi.

Čtyři parametrické CSV knihovny se samostatně hashují pro report. Tento nový otisk však není součástí podmínky pro přijetí staré epizody. Report s aktuálními hashi parametrů tak sám nedokazuje, že podle nich vznikla každá obnovená větev. Při změně metody musí správce před výkladem výsledků doložit původ cache; pouhé zachování verze není obsahová kontrola.

Nové epizody se při jednom workeru generují v témže procesu, jinak přes `ProcessPoolExecutor`. Po každém výsledku se atomicky zapíše epizoda a `progress.json`. `--generate-only --max-new N` dovoluje doplnit omezený počet chybějících epizod a vrátit partial. Plný běh vyžaduje přesný počet úloh; neúplná cache je chyba. Limit `--max-new` se při běžném analytickém běhu nepředává, platí pouze pro generate-only větev.

Výsledný seznam epizod je uspořádán podle katalogu. Mapa souborových hashů však zahrnuje **všechny** JSON soubory v `episodes`, i nesouvisející soubor, který nebyl použit jako epizoda. Datasetový digest je SHA nad setříděnými názvy a jejich hashi. Dodatečný soubor tak může změnit datasetový hash bez změny analytických řádků.

## Dva modely a oddělení rolí

`_arrays` vytváří z každé množiny matici vstupů, pravidlovou dávku a simulátorový oracle faktor. Oracle používá alternativní budoucí výsledky; jeho bezpečnostní pořadí vysvětluje [výpočtová karta](../medicina/model-b-simulator.md). Učí se dvě regrese na train:

| Model | Cíl a použití |
|---|---|
| behavior clone | napodobuje pravidlovou dávku v U; při hodnocení se predikce vydělí pravidlovou dávkou a omezí nejbližším povoleným faktorem |
| learned policy | předpovídá oracle faktor; jeho odchylka od 1 se před omezením zeslabí laděným shrinkage |

Oba modely používají LightGBM s L1 regresní ztrátou, 120 stromy, learning rate 0,04, nejvýše 7 listy, hloubkou 3, minimem 5 vzorků v listu, L2 penalizací 1, seedem 20260718 a jedním výpočetním vláknem. Fit má explicitní názvy 22 příznaků. Přesné chování knihovny patří k zaznamenané verzi prostředí.

Na tune se porovnají shrinkage `0; 0,5; 0,75; 1`. Faktor před zaokrouhlením je `1 + shrinkage × (predikce − 1)`. Nula tedy vždy vrátí pravidlo. Přednost má varianta, jejíž **bodové počty** L1 i L2 nepřesáhnou pravidlo; potom vyšší rozdíl TIR a při shodě menší shrinkage. V tomto výběru se nepožaduje interval spolehlivosti. Model se po zvolení shrinkage znovu na train+tune neučí.

Kód skutečně fituje pouze train a shrinkage volí na tune. Tvrzení reportu, že potvrzovací osoby byly „poprvé otevřeny až po zmrazení“, je ale silnější než provedený postup: všechny jejich výsledky jsou již v načtených surfaces a `_arrays(confirm)` počítá i jejich oracle před prvním fitem. Tento oracle se do fitu ani volby shrinkage nepředává; čtení potvrzovacích výsledků však není technicky odloženo. Funkce navíc přijímá role z uložených řádků a deklarovaný nulový překryv osob samostatně netestuje.

## Potvrzení, intervaly a význam verdiktu

Na confirm se vyhodnotí zmrazená politika a behavior clone proti faktoru 1. Bodové reporty průměrují epizody. Hlavní párovaný bootstrap nejprve průměruje epizody jednotlivých virtuálních pacientů a pak stejně váží pacienty, takže při nerovných počtech epizod jde o jiný způsob vážení. TIR a rozdíly rizik jsou v procentních bodech. L1 a L2 používají seed bootstrapu posunutý o 1 a 2.

Předklinická brána požaduje alespoň 6 potvrzovacích osob a 20 epizod, dolní 95% mez rozdílu TIR ≥2 pp, horní meze L1 ≤1 pp a L2 ≤0,5 pp a alespoň 10 L2 epizod při zátěžovém faktoru 4. Všechny podmínky jsou současné a rovnosti procházejí. Úplná definice je v [kartě simulátoru](../medicina/model-b-simulator.md).

`PROMISING_PRECLINICAL_APPROACH` znamená splnění těchto projektových podmínek uvnitř simulátoru. Ani při úspěchu se nezmění `clinical_evidence=False`, `serving_approved=False`, `model_registry_written=False` ani `production_or_shadow_integration=False`. Zápis výzkumných vah do cache není nasazení modelu.

## Co ověřuje opakování a jaké soubory vznikají

Volitelná druhá cache poskytne další mapu souborových hashů; při rozdílu běh skončí chybou. Skript ale nevynucuje jinou cestu ani čerstvé vygenerování. Bez `--force` lze v obou umístěních znovu načíst staré soubory. Pole `independent_simulator_surface_byte_identical` tedy dokládá provedené porovnání předaných cache, nikoli samo o sobě nový nezávislý fyziologický běh. Bez druhé cache má hodnotu None.

Poté se stejná tabulka surfaces dvakrát analyzuje a skutečně dvakrát fituje. Kanonické JSON výsledky i bajty modelu musí být totožné, jinak se výstupy nevydají. Tato kontrola potvrzuje determinismus fitu a analýzy daného vstupu; není druhou nezávislou potvrzovací studií.

| Výstup | Obsah |
|---|---|
| `MODEL-B-SIMULATOR-VYSTUP.json` | role, nastavení, modelové otisky, metriky, páry, gate a reprodukce |
| `MODEL-B-SIMULATOR-VYSTUP.md` | čitelný report; některé věty o katalogu a prvním otevření confirm jsou pevné |
| `MODEL-B-SIMULATOR-MANIFEST.json` | dataset, parametrické hashe, scénáře, role, meze a hashe JSON/Markdown reportu |
| `cache/learned-policy.txt` | skutečně serializované výzkumné váhy learned policy; behavior clone se samostatně neukládá |

Vše se zapisuje ověřovaným atomickým zápisem jednotlivých souborů. Po dokončení se tři reportové soubory ještě celé přečtou a porovnají a vyžaduje se koncový LF. Čtyři soubory dohromady nejsou transakce. Pevné reportové datum je 18. července 2026, nikoli systémový čas běhu. Nulový návratový kód CLI znamená dokončený technický postup i při negativním vědeckém verdiktu.

## Ověření této dokumentace

Dokumentační ověření provedlo **60 úspěšných kontrol** na vymyšlených response tabulkách. Skutečně proběhly malé fity instalovaného LightGBM, celý `_analyse`, původní renderer a dvojí fit/zápis z `run`. Pouze poskytovatel surfaces a parametrických hashů byl v této poslední zkoušce nahrazen syntetickým vstupem; to je výslovně uvedeno ve výsledku. Ověřilo se také obnovení cache, normalizace, jednotky kroku a pořadí čtení confirm.

Fyziologie simglucose, procesový pool, úplné CLI a původní kohorta simulovaných větví se nespouštěly. Získaný kladný gate nad záměrně příznivou umělou tabulkou je kontrola rozhodovacího kódu, nikoli nový předklinický výsledek GlucoBite. Všechny zápisy byly omezené na `docs/dokumentace-v1/pracovni/overeni/model-b-simulator-track`.
