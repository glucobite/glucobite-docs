# Diagnostika reportových výpočtů a zpoždění event loopu

[Reference](../README.md) · [Koordinace reportů](../backend/report-priprava.md) · [Výpočtové karty](../../medicina/README.md)

**Vlastník oblasti:** vývoj / diagnostické porovnání reportových výpočtů.

Soubor `backend/scripts/verify_report_offload.py` je samostatný diagnostický program. Vytváří místní umělý vstup, vykonává dvě odlišné výpočtové cesty, měří jejich trvání a zpoždění dvou asynchronních sond. Potom vypíše rozklad osmi konkrétních volání. Názvy `render_before` a `render_after` zde neznamenají vlastní sestavení HTML/PDF reportu; jejich vlastní těla volají výpočty a zahazují jejich výsledky.

Popsán je celý současný soubor o 373 řádcích k 6. listopadu 2026, SHA `928e4730aeae7c7a033e565ea794161c36063170b9612c04fa9bca19a199578b`. Dokumentace zahrnuje 2 vlastní třídy, 17 definic včetně konstruktorů a vnořených helperů, 8 lambd a modulový kontext: 28 stávajících metadatových identit, nikoli 28 testů nebo nových funkcí. Žádný běh skriptu, reportu, testu, importu, DB nebo výpočtu nebyl proveden.

## Co rozhoduje výsledek programu

Vlastní zdroj neobsahuje `assert` správnosti výpočtových hodnot ani jejich porovnání před/po. Při zapnuté oboustranné cestě rozhoduje pouze současně menší `lag_max` a menší `elapsed` po změně. Zlepšení jen jedné veličiny nestačí. `lag_p95` a `alarm_max` jsou vypisované či vracené metriky, ale nejsou částí tohoto konečného predikátu.

Příznak `--skip-before` vynechá původní cestu a její porovnání; po úspěšném dokončení zbytku `main` vrátí 0. Takový návrat není potvrzením zlepšení. Ani jiný návrat 0 z tohoto programu sám nedokládá numerickou rovnost, klinickou správnost, kompletní report nebo skutečný alarm/CGM provoz. Zde žádný z návratů nevznikl.

## Vstupy a příprava modulu

| Vlastní argument | Zdrojový význam |
|---|---|
| `--days` | `int`, výchozí 90; rozsah uměle generovaného pracovního vstupu. |
| `--cadence` | `int`, výchozí 5 minut; rozestup generovaných časů. Popisky zdroje k názvům přístrojů nejsou ověřením skutečného přenosu z těchto přístrojů. |
| `--skip-before` | `store_true`; přeskočí `render_before` a závěrečný predikát porovnání. |

Parser nemá vlastní `--seed`; běžný `main` používá výchozí seed helperu. Parser nevynucuje kladnost dnů ani kadence. Nulová kadence může skončit dělením nulou, nekladný rozsah může vést k prázdným seznamům a následným chybám. Není zde vlastní vstupní datový soubor, endpoint nebo skutečný účet.

Už na úrovni importu zdroj přidá odvozenou backendovou cestu na začátek `sys.path`, použije `os.environ.setdefault` pro `DATABASE_URL`, `JWT_SECRET_KEY` a `ADMIN_PASSWORD`, zavolá globální `logging.disable(logging.CRITICAL)` a importuje `er`, `gs` a `report_jobs`. Konkrétní fallback hodnoty ani skutečné prostředí nebyly čteny nebo archivovány. `setdefault` by při běhu již přítomnou hodnotu nepřepsal; vlastní modul tyto změny prostředí, cest ani logování později nevrací.

Importované implementace `routers.export_report`, `services.glucose_stats` a `services.report_jobs` nebyly otevřeny ani vykonány. Jejich registrační, DB nebo jiné účinky nelze vyloučit z názvu benchmarku. Hodnota `er.REPORT_TZ`, provedení `run_cpu` a jeho skutečné vlákno či přepínač jsou zde delegované; programový výpis `CPU_OFFLOAD_ENABLED` není doklad běhu. Návazné reference nepředstavují nové převzetí všech těchto závislostí.


<a id="symbol-bff99dc733bcbf22"></a>
## Lehký vstupní objekt: `Reading`

**Identita:** `SYMBOL-bff99dc733bcbf22`. Rozsah 67–72. Deklarované `__slots__` jsou `timestamp` a `value`; nejde o ORM model ani o ověřené CGM měření. Vlastní třída nepřidává další metody.

<a id="symbol-94d69f160b17f9a8"></a>
**Konstruktor `Reading.__init__`, `SYMBOL-94d69f160b17f9a8`, řádky 70–72.** Parametry `ts` a `value` nemají anotace. Přímo je uloží do obou atributů, implicitně vrátí `None`; neprovádí převod, kopii nebo validaci času, jednotek či hodnot.

<a id="symbol-7463dbc819529ebb"></a>
## Lehký dávkový objekt: `Dose`

**Identita:** `SYMBOL-7463dbc819529ebb`. Rozsah 75–87. Má 8 slotů: `timestamp`, `amount`, `insulin_type`, `insulin_name`, `meal_event_id`, `id`, `notes` a `is_prime`. Je to místní objekt pro volaná rozhraní, nikoli skutečný uložený záznam.

<a id="symbol-91c4bccdc794ce6b"></a>
**Konstruktor `Dose.__init__`, `SYMBOL-91c4bccdc794ce6b`, řádky 79–87.** Neanotované `ts` a `amount` uloží beze změny. Dále nastaví softwarový identifikátor `rapid`, pevný fixture popisek a ID, `meal_event_id=None`, `notes=None` a `is_prime=False`. Konkrétní fixture popisek, ID a dávkové hodnoty zůstaly neprůhledné. Návrat je implicitní `None`; vlastní validace nebo zápis do DB zde není.

<a id="symbol-406a2e86f9a2486d"></a>
## Místní umělý vstup: `build_dataset`

**Identita:** `SYMBOL-406a2e86f9a2486d`. Rozsah 90–105. Anotované parametry jsou `days: int`, `cadence_min: int` a `seed: int` s výchozím seed 7. Návrat nemá anotaci; skutečně se sestavuje pětice začátek, konec, seznam `Reading`, seznam `Dose` a seznam časů jídel.

Vlastní `random.Random(seed)` odděluje generátor od globálního RNG. Konec se vezme z aktuálního UTC času a zarovná na začátek dne; začátek se posune o `days`. Počet čtení je celočíselný převod podílu dnů v minutách a kadence, časy se posouvají o tuto kadenci. Samotný seed proto nezaručuje stejné časové značky v různých dnech. Číselné parametry syntetické křivky, vzorové dávky a jejich množství se zde neopisují; nic z toho není pacientský dataset nebo klinický oracle.

Funkce nevaliduje rozsah vstupů. Chyby dělení, převodů nebo časové aritmetiky se propagují; prázdný seznam může být vytvořen bez lokální chyby a selhat až ve volajícím. Výstup se neukládá do souboru ani vlastní DB operace.

<a id="symbol-1de152100d3b7e80"></a>
## Původní časové hledání: `ref_phantom_meals`

**Identita:** `SYMBOL-1de152100d3b7e80`. Rozsah 109–132. Dva parametry ani návrat nemají anotaci. Přijatý seznam dávek sám nefiltruje podle typu, příznaku nebo existující vazby. Pro každou dávku nejprve požaduje dostupné nejbližší čtení přímo v jejím čase; pokud chybí, dávku přeskočí. Pak přičítá dostupná čtení pro čtyři předchozí a tři následující časové offsety.

Offsety před dávkou jsou 45,60,90 a 30 minut, po ní 90,135 a 180 minut. Pořadí je zdrojové, nikoli předpokládané řazení. Výsledkem je celočíselný počet nalezených časových příležitostí; tato vlastní cesta zde nečte glykémii `value` a nevytváří detekované jídelní záznamy. Přípona `ref` není důkazem správné ekvivalentní medicínské reference.

<a id="symbol-b1e93e347b379fea"></a>
## Vnořené hledání: `ref_phantom_meals.nearest`

**Identita:** `SYMBOL-b1e93e347b379fea`. Rozsah 111–118. Neanotovaný `target` porovnává s časem každého řádku v uzavřeném `cgm_rows`. Bere pouze absolutní rozdíl nejvýše 450 sekund; nejlepší řádek nahradí jen při přísně menší vzdálenosti. Při shodě zůstane první z procházených řádků. Vrací řádek nebo `None`, nikoli jeho glykémii. Není zde validace atributů, kompatibility časových zón ani samostatná obsluha chyby.

<a id="symbol-f68041919235cc0f"></a>
## Původní noční agregace: `ref_eating_window_night`

**Identita:** `SYMBOL-f68041919235cc0f`. Rozsah 135–153. Anotovaný je pouze `days: int`; `cgm_rows`, `tz` a návrat anotaci nemají. První místní den se odvodí z prvního řádku přes `astimezone(tz)`; prázdný vstup není ošetřen.

Pro jednotlivé dny prochází interval 22:00 až 06:00 následujícího dne, včetně krajů. U naivních časů při vnitřním průchodu doplní UTC přes `replace`; prvotní odvození dne však tento krok nepoužívá. Nejde tedy o jednotné vlastní pravidlo pro každý výskyt naivního času. Pokud jsou v okně alespoň 3 hodnoty, přidá jejich `statistics.mean` do výsledného seznamu. Časové a číselné chyby se propagují; žádné porovnání výsledku s cestou `render_after` se zde neprovádí.

<a id="symbol-d294b871b6e2310d"></a>
## Původní intervalový průchod: `ref_rebound`

**Identita:** `SYMBOL-d294b871b6e2310d`. Rozsah 156–165. Neanotované seznamy čtení a začátků se procházejí přímo. Pro každý začátek je dolní mez o 30 minut později a horní mez dalších 120 minut za ní. Krajní body jsou zahrnuté. Pokud seznam není prázdný a jeho maximum převýší pevnou programovou podmínku `10.0`, zvýší se počet.

Výsledkem je celé číslo. Hodnota `10.0` je zde popis konkrétního kódového predikátu v jednotkách předaných `value`, nikoli klinické doporučení, převod jednotek nebo skutečné naměřené číslo. Vlastní validace vstupů či dohledání skutečných hypoglykémií zde není; `hypo_starts` poskytuje volající.

<a id="symbol-bd4ee5588162f0e3"></a>
## Společný synchronní blok: `_pure_stats_sync`

**Identita:** `SYMBOL-bd4ee5588162f0e3`. Rozsah 169–188. Parametry `rows`, `values`, `ts_list`, `days` a návrat nemají anotace. Postupně volá importovaná rozhraní pro MODD, CONGA s parametry 1/2/4, hypoglykemické události, heatmapu, rizikové bloky, dawn, noční bezpečnost, LBGI/HBGI a pokrytí CGM. Vrácené výpočtové hodnoty se nepoužívají k assertion ani klinickému verdiktu.

Dále připraví 288 skupin, zařadí řádky pomocí importovaného `_agp_block_index` a pro skupiny se dvěma či více hodnotami volá percentily 5/25/50/75/95. Tyto výsledky také zahazuje. Návrat je implicitní `None`. Nekontroluje platnost indexu skupiny, tvar dat ani úspěch všech matematických předpokladů; atributové, indexové a delegované chyby se propagují. Těla volaných implementací nejsou tímto čtením obnovena.

<a id="symbol-665c3a4176af8c76"></a>
## Synchronní práce uvnitř korutiny: `render_before`

**Identita:** `SYMBOL-665c3a4176af8c76`. Rozsah 191–196. Parametry datasetu ani návrat nemají anotace. Zavolání poskytne korutinu; její tělo zavolá tři vlastní `ref_*` helpery a společný synchronní blok, bez jediného vlastního `await`. Tato korutina proto v rámci vlastního těla nepředává řízení ostatním korutinám. Výpočtové výsledky zahazuje a po vyčkání implicitně vrátí `None`. Neprovádí vlastní HTML/PDF render.

<a id="symbol-5ef0b8d00a47ea30"></a>
## Vyčkávané předání práce: `render_after`

**Identita:** `SYMBOL-5ef0b8d00a47ea30`. Rozsah 199–217. Parametry ani návrat nemají anotace; po vyčkání vrátí implicitní `None`. Ve čtyřech postupných krocích vyčká `report_jobs.run_cpu`: detekci phantom meals, výpočet eating window s předanými rapid dávkami, vlastní vnořený rebound a společný synchronní blok.

Nejde o vlastní paralelní `gather` těchto čtyř výpočtů. Zda `run_cpu` skutečně použije vlákno, záleží na nepřečtené implementaci a jejím přepínači. Popisek „offload“ ani samotný `await` toto nedokládá. Vrácené výpočtové výsledky se neporovnávají s předchozí cestou.

<a id="symbol-3f52986df658e194"></a>
## Vnořený průchod výřezem: `render_after._rebound`

**Identita:** `SYMBOL-3f52986df658e194`. Rozsah 206–214. Nemá parametry ani návratovou anotaci, používá uzavřené `rows`, seznam časů a `hypo_starts`. Má stejnou vlastní hranici intervalu a predikát maxima jako výše popsaný `ref_rebound`, ale hodnoty získává z importovaného `_rc_slice_incl`. Vrací počet, který nadřazená cesta zahodí. Neprokazuje se tím rovnost algoritmů, třídění vstupu nebo správnost hranic nepřečteného helperu.

<a id="symbol-45f8b078ee672b38"></a>
## Sonda plánovaného termínu: `scheduled_tick_probe`

**Identita:** `SYMBOL-45f8b078ee672b38`. Rozsah 221–239. Parametry mají anotace `stop: asyncio.Event`, `overruns: list`, `tick_s: float`; návratová anotace chybí. Sonda plánuje absolutní termín podle `perf_counter`, vyčká nezápornou zbývající dobu a připíše zpoždění v milisekundách do předaného seznamu. Potom posouvá termín, dokud je v budoucnosti.

Při zpoždění se nevytváří samostatný vzorek za každý zmeškaný tick. Jde o místní plánovací sondu, nikoli skutečný alarmový nebo CGM proces. `tick_s` se nevaliduje; při nekladné hodnotě nemusí vnitřní posouvání udělat pokrok. Zrušení a další výjimky se lokálně nezachycují. Mutuje pouze předaný seznam vlastních vzorků.

<a id="symbol-130b2228b0435fdf"></a>
## Pořadová metrika: `pct`

**Identita:** `SYMBOL-130b2228b0435fdf`. Rozsah 242–247. Deklarované vstupy jsou `values: list`, `p: float`, návrat `float`. Pro prázdný seznam vrátí `0.0`. Jinak seřadí kopii, vytvoří index přes Python `round` a `int`, omezí jej mezi první a poslední pozici a vrátí přímo prvek.

Neinterpoluje ani výstup nepřetypovává na `float`; anotace sama toto nezajišťuje. Vstupní seznam nemění. Hodnoty nevhodné k řazení či číselnému kroku mohou vyvolat nezachycenou chybu. Prázdná sonda tak produkuje nulu jako zdrojovou náhradní hodnotu, nikoli doklad nulového skutečného zpoždění.

<a id="symbol-23237eacbb5a0375"></a>
## Jedna měřená cesta: `run_scenario`

**Identita:** `SYMBOL-23237eacbb5a0375`. Rozsah 250–281. `label` má anotaci `str`; `render`, dataset a návrat anotaci nemají. Dataset se rozbalí do osmi složek. Vzniknou dvě sondy s periodami 0.010 a 0.100 sekundy. Po počátečním čekání 0.05 sekundy se měří pouze vyčkání `render`, nikoli tvorba datasetu nebo celý skript. Následuje 0.15 sekundy na doběhnutí sond.

Při normálním pokračování se nastaví stop, zruší obě úlohy a vyčká jejich `gather(return_exceptions=True)`. Vrácené výjimky sond se dál nevyhodnocují. Tento cleanup není v `finally`; při chybě renderu či předchozích čekání není vlastní zastavení sond touto cestou zaručeno.

Text vypíše trvání, medián/p95/maximum hlavní sondy, maximum druhé sondy a počty jejich vzorků. Výsledný slovník má přesné klíče `elapsed`, `lag_max`, `lag_p95`, `alarm_max`. Označení alarm/CGM ve výpisu je software popisek druhé syntetické sondy; není měřením telefonního alarmu, přenosu nebo pacienta. Funkce nemá vlastní kontrolu platnosti měření.

<a id="symbol-d8eb9b2e07ac494d"></a>
## Rozklad osmi vlastních volání: `breakdown`

**Identita:** `SYMBOL-d8eb9b2e07ac494d`. Rozsah 284–305. Neanotovaný dataset rozbalí stejně jako scénář. Každé z níže uvedených osmi vlastních lambda rozhraní zavolá jednou, změří `perf_counter` před a po něm, vypíše dobu a sečte dílčí doby. Návrat je implicitní `None`. Součet není měřením celého reportu ani výsledkem assertions; vrácené hodnoty jednotlivých volání se ignorují. Selhání se propaguje a zbývající položky nemusí být vykonány.

Každý člen má samostatnou stávající identitu. Nejde o osm provedených test cases. Všechny callbacky jsou bez formálních parametrů a bez návratové anotace, uzavírají příslušné složky datasetu a předávají je uvedenému volání:

<a id="symbol-4ec2e2955a87e8cf"></a>
**breakdown.lambda#1 — Detekce phantom meals**, `SYMBOL-4ec2e2955a87e8cf`, řádek 289. Předává `doses`, `rows`, `meals`; vrací delegovaný výsledek. Použité rozhraní: `er._detect_phantom_meals`. Vlastní další ošetření chyby nemá.

<a id="symbol-d00bef8e1172c6a6"></a>
**breakdown.lambda#2 — Eating window**, `SYMBOL-d00bef8e1172c6a6`, řádek 290. Předává `meals`, `rows`, keyword `rapid_doses=doses`; vrací delegovaný výsledek. Použité rozhraní: `er._calc_eating_window`. Vlastní další ošetření chyby nemá.

<a id="symbol-915a4744553a6db6"></a>
**breakdown.lambda#3 — CONGA tří parametrů**, `SYMBOL-915a4744553a6db6`, řádek 291. Vytvoří seznam výsledků volání pro 1/2/4 s `rows` a `ts_list`; to jsou tři callee volání jednoho callbacku. Použité rozhraní: `er._calc_conga`. Vlastní další ošetření chyby nemá.

<a id="symbol-53348ef7e6692b34"></a>
**breakdown.lambda#4 — Heatmapa**, `SYMBOL-53348ef7e6692b34`, řádek 292. Předává `rows`; vrací delegovaný výsledek. Použité rozhraní: `er._calc_heatmap`. Vlastní další ošetření chyby nemá.

<a id="symbol-d8d900bf34fd11b9"></a>
**breakdown.lambda#5 — Hypoglykemické události**, `SYMBOL-d8d900bf34fd11b9`, řádek 293. Předává `rows`; vrací delegovaný výsledek. Použité rozhraní: `er.detect_hypo_events`. Vlastní další ošetření chyby nemá.

<a id="symbol-e87528075fbaa72e"></a>
**breakdown.lambda#6 — MODD**, `SYMBOL-e87528075fbaa72e`, řádek 294. Předává `rows`; vrací delegovaný výsledek. Použité rozhraní: `er.calculate_modd`. Vlastní další ošetření chyby nemá.

<a id="symbol-ed15cbd309d8cb9e"></a>
**breakdown.lambda#7 — AGP skupiny**, `SYMBOL-ed15cbd309d8cb9e`, řádek 295. Volá vlastní helper nad `rows`; vrací jeho seznam. Použité rozhraní: `_agp_only`. Vlastní další ošetření chyby nemá.

<a id="symbol-8c86a79f0fd48635"></a>
**breakdown.lambda#8 — Pokrytí CGM**, `SYMBOL-8c86a79f0fd48635`, řádek 296. Předává `ts_list` a `float(days)`; převod i callee mohou selhat. Použité rozhraní: `er._calculate_cgm_coverage`. Vlastní další ošetření chyby nemá.

<a id="symbol-803f8a26a3d9c92a"></a>
## Samostatný AGP blok: `_agp_only`

**Identita:** `SYMBOL-803f8a26a3d9c92a`. Rozsah 308–313. `rows` a návrat nejsou anotované. Stejně jako společný synchronní blok používá 288 skupin a importovaný index, pro skupiny alespoň se dvěma hodnotami sestaví percentily 5/25/50/75/95 a vrátí vnořený seznam. Tento návrat se odlišuje od `_pure_stats_sync`, který své percentile výsledky zahazuje. Časové indexování a statistická implementace jsou delegované, nejsou tu validovány ani přepočítávány.

<a id="symbol-a332eb35497b5c34"></a>
## Parser, pořadí a ukončovací výsledek: `main`

**Identita:** `SYMBOL-a332eb35497b5c34`. Rozsah 316–369. Nemá formální parametry a deklaruje návrat `int`; protože je asynchronní, před vyčkáním jde o korutinu. `ArgumentParser` využívá neprůhledný modulový docstring jako popis; jeho obsah zde není kopírován a `--help` nebylo voláno.

Po parsování vytvoří dataset a odvozené seznamy hodnot/časů, místní rozvrh umělých začátků a převezme `er.REPORT_TZ`. Skutečná hodnota této zóny nebyla z importu zjišťována. Při běžné cestě vyčká předchozí scénář, následný scénář a potom synchronní rozklad. Při kadenci 1 a alespoň 60 dnech pouze vypíše zvláštní upozornění; nejde o limit, vynechání nebo skutečně změřenou dobu.

Pokud vznikl výsledek předchozí cesty, vypíše poměry trvání a maximálního zpoždění; nulový jmenovatel nahradí v těchto poměrech nulou. Rozhodnutí však používá přímo přísně menší `after["lag_max"]` a přísně menší `after["elapsed"]`, ne tyto poměry. Při splnění obou podmínek vrátí 0, jinak 1. Bez předchozí cesty po úspěšném zbytku vrátí 0 bez takového rozhodnutí. Výjimky parseru, tvorby vstupu, renderů nebo rozkladu nejsou převáděny na tento vlastní 0/1 verdikt.

<a id="local-pymodule-backend-scripts-verify-report-offload-py"></a>
## Modul, důkazní meze a další vazby

**Existující místní klíč:** `LOCAL:PYMODULE:backend/scripts/verify_report_offload.py`, původ `moduly-python.json#/419`. Není další funkcí nebo novým kanonickým ID. Rozsah 1–373 zahrnuje i horní inicializaci a přímý vstup.

Při `__main__` se do `SystemExit` předá výsledek `asyncio.run(main())`. Při jiném importním názvu se `main` touto větví nevolá, ale výše popsané importní vedlejší účinky už nastávají. Vlastní program nemá reset globálního logování/cest/prostředí nebo explicitní správu prostředků nepřečteného CPU helperu.

Současný celý SHA je shodný s uloženým manifestem z 23. října 2026. Historická umístění 28 identit jsou ponechána jako inventární provenience, nikoli hromadně přeznačena za novou RAW-capture/signature nebo SEM epochu. Nepřebírají se těla importovaných algoritmů, obecné reportové API, klinické zdroje či původní benchmarkové výsledky.

Dvacet dva ručních hraničních očekávání je `NOT_EXECUTED`. Klinické fixture hodnoty, skutečné prostředí, hesla, účty, data a výsledky nebyly čteny nebo vytvořeny. Pevné softwarové predikáty a časové/statistické parametry jsou zde popisem programu, nikoli zdravotním oracle. Žádné aktuální časy, PASS, naměřené zrychlení, funkční alarm, DB či celkové matematické schválení z této reference nevznikají.
