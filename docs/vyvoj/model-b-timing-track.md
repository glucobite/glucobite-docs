# Model B: celý experiment s načasováním dávky

[Vývoj](README.md) · [Výpočty timingu](../medicina/model-b-timing.md) · [Dávkový simulátor](model-b-simulator-track.md) · [Reference 43 symbolů](../reference/backend/model-b-timing-track.md)

ID: `WORKFLOW-MODEL-B-TIMING-TRACK`. Platnost podle [snímku V1](../zmeny/vydani.md). `backend/scripts/model_b_timing_public_simulator.py` spojuje dvě oddělené otázky: jak souvisí zaznamenaný čas bolusu s výsledkem ve veřejných datech a jak dopadne stejná dávka podaná v různou dobu ze stejného virtuálního stavu. Neučí model a nevytváří uživatelskou radu.

Veřejná větev je observační. Simulátorová větev může porovnat alternativy pouze uvnitř simulátoru. Jejich shodný směr není klinickým potvrzením vhodného času podání. Význam podepsaného timingu, přesný výběr jídel a bolusu, časová pásma výsledků a bootstrap už popisuje [výpočtová karta](../medicina/model-b-timing.md); zde je jejich úplné zapojení do běhu.

## Pevná specifikace a oddělení vyhrazených osob

Před čtením outcome se ověří přesný SHA-256 `MODEL-B-TIMING-FROZEN-SPEC.json`. Kontrola dále požaduje obě pravdivá pole o zmrazení před veřejnými a simulátorovými výsledky a shodný katalog časů −30, −15, 0. Nesoulad je RuntimeError. Ostatní pravidla jsou v implementaci a sdílených helperech; samotné načtení spec je automaticky nepřevádí na parametry.

Identifikátory development a sealed holdout osob pro Loop se převezmou z manifestu Modelu C M0. Plný `run` nejprve odmítne jejich překryv a po načtení výsledných polí ještě odmítne přítomnost sealed osoby v outcome. Do skutečného scanneru předává pouze development ID. Samostatný přípravný příkaz bere development seznam ze stejného manifestu, ale jeho vlastní tělo znovu nekontroluje průnik s holdout seznamem; předpokládá správný manifest.

Inventura dostupnosti polí je oddělená od outcome analýzy. Pro DCLP3, DCLP5, Flair a Loop spočítá v celém harmonizovaném zdroji řádky, kladné sacharidy, neprázdný meal label a kladný bolus. Není omezena na development osoby, nepočítá však jejich TIR ani timingový efekt. Tento rozdíl je nutný při výkladu tvrzení o neotevření vyhrazených outcome.

## Co skutečně načítá veřejný scanner

PyArrow čte pouze `id`, `date`, `CGM`, `carbs` a `bolus` s filtrem `source_file == Loop` a ID v předaném seznamu. Dávka má nejvýše 131 072 řádků a vlastní Arrow vlákna jsou vypnutá. Jedna osoba může pokračovat přes více dávek; její řádky ale musejí být souvislé. Pokud se již uzavřené ID znovu objeví, scanner vyvolá chybu. Stejně odmítne vyžádanou osobu, která nebyla nalezena.

Po dokončení osoby předá všechna její pole do `build_subject_timing_episodes`. To slučuje sacharidové shluky, vybírá bolus a hodnotí outcome podle [samostatné karty](../medicina/model-b-timing.md). Zdejší bolus je **jeden největší vhodný bolus v −45 až +60 minutách**, nikoli součet −45 až +30 používaný v [TN12](model-b-tn12.md). Tyto audity mají různé definice epizody.

Výsledky se převádějí do NumPy polí. ID osob mají pevnou šířku 64 Unicode znaků, timingová pásma a sacharidová strata 32 znaků; dlouhé texty se mohou při převodu zkrátit. Časy jsou int64 nanosekundy, většina spojitých hodnot float32, L1/L2 uint8 a počet bodů int16. Převod tudíž není bezeztrátové uchování všech původních desetinných míst nebo libovolně dlouhých ID.

Vedle patnácti epizodových polí se ukládá sedm souhrnných polí po osobách: ID, počet kladných sacharidových řádků, shluků, shluků alespoň 10 g a vyloučení kvůli dávce, dalšímu jídlu či outcome. Sloučení dávek setřídí epizody podle osoby a času jídla a souhrny podle osoby. Prázdný seznam dávek není zvlášť ošetřen a vyvolá chybu.

## Veřejná cache a dílčí příprava

Veřejný klíč obsahuje verzi timing helperu, hash zmrazené specifikace, hash Parquetu, hash split manifestu a označení Loop. Po dvaceti osobách se ukládají dílčí NPZ; název dílu navíc obsahuje počáteční index a krátký hash ID. Plné zpracování používá jeden worker s `max_tasks_per_child=1`, aby se po každé úloze uvolnila paměť Arrow procesu.

NPZ se zapisuje komprimovaně přes dočasný soubor, flush/fsync a replace. Načítá se s `allow_pickle=False` a vyžaduje shodný uložený klíč. Tato cesta nemá stejné opakování a zpětné porovnání bajtů jako společný `verified_atomic_write` pro JSON. Poškozený NPZ může vyvolat chybu místo automatického přepočtu.

Při nalezení finální cache se explicitně předaný seznam osob znovu neporovná s jejím obsahem. Očekává se, že vychází z manifestu, jehož hash je v klíči. Přímý helper se stejným klíčem a jinými ID vrátí původní cache; plný run alespoň provede následnou kontrolu sealed ID. Cache klíč zahrnuje identitu vstupů, nikoli hash každého použití aktuálního kódu.

`--prepare-public-batch-start` zpracuje jeden úsek dvaceti development osob přímo v aktuálním procesu. Index musí být v rozsahu. Opakované spuštění se shodným klíčem použije existující díl. Běžný běh díly spojí a uloží finální NPZ. Logický hash výsledných polí zahrnuje setříděné názvy, dtype, tvar i bajty; nezávisí na pořadí položek mapy, ale závisí na reprezentaci a přesném obsahu polí.

## Veřejné srovnání a skutečný význam podpory

Pro každé ze tří nereferenčních timingových pásem se proti dávce v 0 až +15 minutách spočte rozdíl TIR, času nad 10 mmol/l a rizik L1/L2. Nejprve se porovnají průměry stejné osoby v obou pásmech, potom stejně vážené rozdíly osob. Bootstrap používá 5 000 výběrů a seed 20260720; další tři metriky mají postupně seed +1/+2/+3.

Podpora vyžaduje nejméně 20 osob, které mají obě pásma, a nejméně 200 epizod ve zkoumaném i referenčním pásmu. Počty 200 se vztahují na celé pásmo, nikoli nutně jen na těchto dvacet párovatelných lidí. Měřitelná asociace navíc vyžaduje interval TIR ostře celý nad nebo pod nulou. Rovnost konce intervalu nule nestačí.

Popisné průměry pásem a sacharidových strat mají stejnou váhu epizod, hlavní kontrast stejnou váhu osob. Mohou proto mít odlišný směr. Skript se neupravuje o všechny příčiny volby času dávky; další bolusy v outcome zůstávají součástí péče a reportují se jako rušivý faktor. Tuky a bílkoviny se zde neodhadují ze samotných sacharidů.

Seznam `eligible_public_studies` vzniká pouze z přítomnosti kladných sacharidů **nebo neprázdného meal labelu** v inventuře. `cross_study_consistency_available=True` znamená, že tuto podmínku splnily alespoň dvě studie. **Neznamená skutečně spočtenou shodu dvou studií:** vlastní outcome scanner a analýza v tomto skriptu zpracovávají pouze Loop. Další study-specific kontrast se zde nevytváří. Syntetická změna jediného počtu meal labelů dokázala tento příznak zapnout beze změny analyzovaných epizod.

## Simulátor: jedna dávka, tři časy

Scénáře a třicet virtuálních pacientů se převezmou z dávkového simulátoru. Jejich vytvoření, fyziologický bazál, Quest CR/CF, deterministický seed a přípravná dávka fungují obdobně jako v [dávkovém běhu](model-b-simulator-track.md). Společný snímek je však již **30 minut před jídlem**.

V této kotvě jsou plánované sacharidy známy. Ze současných CGM příznaků a příčinně dostupného IOB se spočte právě jedna pevná dávka. Ze stejného hluboce zkopírovaného stavu se potom aplikuje v −30, −15 nebo 0 minutách. V pozdějších větvích se dávka z nových CGM nepřepočítává. Mění se čas fyzického podání, nikoli velikost dávky.

Po podání se prostředí posune do +240 minut od jídla. Běžný výsledek projde společným B kontraktem; plánované jídlo má dostupnost v kotvě −30, dávka svůj skutečný čas. TIR a čas nad 10 jsou z +60 až +240, bezpečnostní hodnoty z 0 až +240. Chybějící příznaky/IOB, nulová pravidlová dávka, přípravný terminální stav nebo nesoulad kotvy s kadencí je chyba.

Terminální větev po kotvě dostane TIR 0. Při posledním latentním BG pod 10 mg/dl má L1/L2 100 % a TAR 0; ostatní terminální případ má L1/L2 0 a TAR 100 %. To je penalizační klasifikace, nikoli odvození patnáctiminutové klinické události. Minimum/maximum berou dostupná bezpečnostní měření; pokud k předčasnému konci dojde ještě před prvním měřením v bezpečnostním okně, prázdný seznam může způsobit chybu min/max.

## Simulátorová cache a analýza

Klíč simulátoru zde na rozdíl od dávkového cache hitu zahrnuje hashe čtyř parametrických CSV, verzi timingu, frozen spec a katalog dvojic pacient/scénář. Jednotlivé úlohy mají vlastní klíč; finální surface ukládá seřazené epizody. Shodný uložený klíč ale stále není úplná validace obsahu: loader neověřuje správné ID uvnitř epizody ani úplný počet 120 epizod při finálním cache hitu. Počet a strukturu musí zachovat důvěryhodný předchozí běh.

Nové úlohy používají procesový pool i při jednom workeru; `max(1, workers)` chrání tuto vnitřní větev. Přípravný příkaz umožňuje rozsah indexů a volbu základní nebo reprodukční cache. Index musí být v katalogu a počet kladný; přesah konce se zkrátí řezem. Runtime/importní cesty jsou součástí provozního kontextu, nejsou povolením spouštět jej nad produkcí.

Analýza uvádí bodové průměry podle času, výsledky scénářů a párové rozdíly −15 proti 0 a −30 proti 0 se shlukovým bootstrapem podle virtuálního pacienta. `scenario_count` je počet epizod pacient×scénář, nikoli počet různých typů scénáře. Při plném katalogu je 120, zatímco scénářových typů jsou čtyři. `fat_or_protein_stratum_available=False` a `clinical_evidence=False` zůstávají pevné.

## Současný verdikt V6 a reportové meze

Oprava V6-B RS02 vyžaduje, aby se veřejná podpora, interval vylučující nulu a shodný simulátorový směr týkaly **téhož kontrastu**: pod −15 min proti simulátoru −30, pásmo −15 až <0 proti simulátoru −15. Podpora silného pozdního kontrastu se nesmí přenést na předjídelní. U simulátoru se pro tuto bránu porovnává pouze znaménko bodového rozdílu, nikoli statistická významnost jeho intervalu.

Při alespoň jednom takto podpořeném směru, měřitelné veřejné asociaci a cross-study=False vrací `TIMING_EFFECT_DIRECTION_SUPPORTED_BUT_NOT_POPULATION_CONFIRMED`. Ve všech ostatních případech včetně cross-study=True vrací `TIMING_EFFECT_INCONCLUSIVE`. Kód nemá pozitivní větev potvrzené populace. Návrh timing feature pro B v2, klinický důkaz i serving zůstávají false.

Markdown renderer kromě vypočtených tabulek obsahuje pevné interpretační věty: že je způsobilý pouze Loop, že se průměr vážený osobami obrací proti celkovému průměru epizod a že oba simulátorové povrchy vznikly nezávisle. Nová data tyto věty nepřepisují. Původní renderer nad naším umělým jednoznačně kladným kontrastem stále vypsal tvrzení o opačném směru. Čtenář má vycházet z konkrétních přepočtených polí a ověřeného průběhu, nikoli považovat tyto věty za další automatický test.

## Reprodukce, zápisy a ověření

Plný run dvakrát analyzuje stejná veřejná pole a vyžaduje shodu kanonického JSON. Načte dvě simulátorové cache, porovná kanonicky serializované epizody a dvakrát analyzuje stejné simulátorové epizody. Druhá cache může být předem existující a skript nevynucuje odlišnou cestu; shoda tak sama nedokazuje čerstvé nezávislé vygenerování fyziologie. Hash celého surface souboru a shoda logických epizod jsou dvě různá porovnání.

Vzniká JSON report, Markdown a manifest s hashi zdrojů a obou reportů, verzí Python/NumPy/simglucose, výzkumnými rolemi a omezeními. Každý používá ověřovaný atomický zápis; trojice není transakce. Reportové `RUN_DATE` zůstává 20. července 2026. CLI při současném zadání obou přípravných režimů provede veřejný, protože jej testuje první. Technicky dokončený běh vrací 0 i pro neprůkazný vědecký verdikt.

Samostatné dokumentační ověření provedlo **58 úspěšných kontrol**. Použilo skutečný Arrow scanner nad vymyšleným Parquetem, původní bootstrapy, obě analýzy, NPZ/JSON cache a renderer. Ověřilo i původní run ochranu před překryvem rolí a sealed outcome v cache. Plný run, procesový pool a fyziologie se nespouštěly. Tyto kontroly navazují na dřívější 102 kontrol čistých timing/simulátorových helperů a nejsou novým hodnocením skutečné kohorty.
