# Vývojářská bezpečnostní pojistka, retry a skriptový dataset — reference

Individuální zdrojová reference. Aplikace, testy, HTTP, SQL ani export nebyly spuštěny. Přesné SHA a rozsahy jsou uchovány v neveřejné pracovní evidenci. [Kontext modulu](../../technika/kostry-a-dataset.md) · [Hlavní reference](../README.md).

<a id="SYMBOL-6ca6ed1c97d2ddfa"></a>
## SAFETY_NEVER_GATED

`SYMBOL-6ca6ed1c97d2ddfa` · `backend/services/safety_gates.py:18–27` · SHA256 `1d3bd08db853c61ea82961ccaccca42874543df42e8a0227bd5d804961902b73`

Signatura: `SAFETY_NEVER_GATED: frozenset[str]`

**Účel:** Uchovává osm bezpečnostních a klinických klíčů, které budoucí omezovací kód nemá uzamknout.

**Vstupy:** Statická deklarace bez vstupu: hypo, hyper, urgent-low, signal-loss a rapid-change alarm, Model C warning, basic CGM a bezpečnost bolus kalkulátoru.

**Výstup:** Neměnná množina osmi řetězců; sama nevrací rozhodnutí pro uživatele ani tarif.

**Postup:** `frozenset` vznikne při importu modulu. Členství čtou dvě funkce níže.

**Vedlejší účinky:** Jen vytvoření konstanty při importu; žádné DB, HTTP, log, dávka, IOB ani alarmová akce.

**Chyby a meze:** Samotná existence množiny nic nevynucuje. V aktuálním produkčním hledání nebyl nalezen caller nové brány.

**Skuteční volající:** `je_bezpecnostni`, `over_ze_neni_bezpecnostni` a statický D11 test. Test v tomto auditu neběžel.

**Čas a souběh:** Bez času, cache, await a mutace.

<a id="SYMBOL-0e5c91273b2379a5"></a>
## je_bezpecnostni

`SYMBOL-0e5c91273b2379a5` · `backend/services/safety_gates.py:30–32` · SHA256 `1d3bd08db853c61ea82961ccaccca42874543df42e8a0227bd5d804961902b73`

Signatura: `je_bezpecnostni(nazev: str) -> bool`

**Účel:** Ověří, zda převedený klíč patří do `SAFETY_NEVER_GATED`.

**Vstupy:** Anotace říká `str`, ale tělo přijme i objekt s atributem `value`; jinak použije `str(nazev)`.

**Výstup:** `True` jen při přesném členství; neprovádí `strip`, změnu velikosti písmen ani enum validaci.

**Postup:** `str(getattr(nazev, "value", nazev)) in SAFETY_NEVER_GATED`.

**Vedlejší účinky:** Vlastní I/O nemá; cizí `value` nebo `__str__` mohou mít své chování.

**Chyby a meze:** Výjimka z cizího atributu nebo převodu se propaguje. Funkce nic sama neblokuje.

**Skuteční volající:** Jen D11 test v prohledaném aktuálním backendu; žádný produkční caller nalezen.

**Čas a souběh:** Synchronní členství bez hodin a sdílené mutace.

<a id="SYMBOL-ad8bfa20417cec75"></a>
## over_ze_neni_bezpecnostni

`SYMBOL-ad8bfa20417cec75` · `backend/services/safety_gates.py:35–41` · SHA256 `1d3bd08db853c61ea82961ccaccca42874543df42e8a0227bd5d804961902b73`

Signatura: `over_ze_neni_bezpecnostni(nazev: str) -> str`

**Účel:** Vývojářsky odmítne bezpečnostní klíč před budoucím omezením a jiný klíč vrátí.

**Vstupy:** Stejný převod přes `value` nebo `str` jako u předchozí funkce.

**Výstup:** Převedený řetězec, pokud není v bezpečnostní množině.

**Postup:** Převod, `assert klic not in SAFETY_NEVER_GATED`, návrat klíče.

**Vedlejší účinky:** Žádné vlastní I/O ani změna aplikačního stavu.

**Chyby a meze:** Pro bezpečnostní klíč vyhodí `AssertionError` v běžném režimu. Python `-O` assert odstraní; funkce proto není optimalizačně nezávislá autorizační brána.

**Skuteční volající:** Jen D11 test v prohledaném aktuálním backendu; produkční caller nenalezen.

**Čas a souběh:** Synchronní, bez await, timeoutu a locku.

## _cgm_rows

`SYMBOL-1dc0ef8ef276768d` · `backend/services/deid_dataset.py:60–85` · SHA256 `b0a0bb8c76ff498a01487906ffe19375b2bec522faae2d64e630b93ba2fc7628`

Signatura: `_cgm_rows(db: AsyncSession, uid: int) -> list[dict]`

**Účel:** Ze zadaného účtu vybere pro skriptový dataset CGM hodnoty s časem,zdrojem a zachovaným příznakem kvality.

**Vstupy:** AsyncSession db,uid:int. SELECT timestamp,value,source,quality_flag; vlastní filtr uid,is_deleted ISFalse,is_calibration ISFalse,source!='mock'.

**Výstup:** list dict {t:timestamp.isoformat(),v:value,src:source,q:quality_flag}; hodnota v modelu mmol/L,bez převodu. q=None zůstává absencí uložené značky kvality; pomocník tím neprovádí nové měření ani nezávislé potvrzení kvality. Podezřelé flagy se zde nevyhazují.

**Postup:** Jedno awaitdb.execute,order_by(timestamp),.all; list comprehension převádí pouze čas,ostatní hodnoty přímo přenese. Bez range,limit,dedup nebo prioritizace zdrojů.

**Vedlejší účinky:** DB SELECT a načtení všech odpovídajících řádků do RAM; sama nepíše audit/soubor ani necommituje.

**Chyby a meze:** Bez catch; DB,isoformat nebo nečekaný tuple se propaguje. Neověřuje finite/pozitivitu ani časovou pravidelnost; SQL !=mock nepřidává explicitní OR sourceISNULL.

**Skuteční volající:** Jen build_deid_dataset, po eligibility a suppression bráně. Helper sám souhlas ani anonymizaci účtu neověřuje.

**Čas a souběh:** Řadí chronologicky podle timestamp bez druhého tie-break; isoformat zachovává stav offsetu objektu, nenormalizuje na UTC. Await je uvnitř callerovy session,bez vlastní snapshot/lock garance.

## _insulin_rows

`SYMBOL-8bd1c1a5859bf6a3` · `backend/services/deid_dataset.py:88–109` · SHA256 `b0a0bb8c76ff498a01487906ffe19375b2bec522faae2d64e630b93ba2fc7628`

Signatura: `_insulin_rows(db: AsyncSession, uid: int) -> list[dict]`

**Účel:** Vybere terapeutické nesmazané nemockové dávky pro dataset včetně uloženého snímku sacharidů dávky.

**Vstupy:** db:AsyncSession,uid:int; SELECT timestamp,amount,insulin_type,meal_carbs_snapshot pro user_id a is_deletedISFalse,is_primeISFalse,source!='mock'.

**Výstup:** list {t:iso,amount:a,type:ty,carbs:c}; amount je modelové IU,carbs je uložený nullable snapshot v gramech. None se nenahrazuje nulou.

**Postup:** Jedno awaitquery s order_by(timestamp),all; přímo mapuje tuple. Neprovádí nový meal link,IOB ani rozlišení typu podle léčebného účinku.

**Vedlejší účinky:** Jen SELECT a RAM; žádný vlastní zápis či změna dávky/primeflag. Výběr ignoruje prostřiky explicitním filtrem.

**Chyby a meze:** Bez lokálního catch a validace rozsahu/finite; chyby DB/iso/tuple se propagují. Neověřuje klinickou správnost dávky nebo snapshotu.

**Skuteční volající:** build_deid_dataset jako druhý per-user výběr. Přímý helper nepoužívá consent gate a nemá HTTP autentizaci.

**Čas a souběh:** Čas se jen isoformat bez normalizace zóny; všechny dávky bez časového okna. Bez tie-break při shodném timestamp;žádný lock nebo commit.

## _meal_rows

`SYMBOL-d4112ffbdcbc2875` · `backend/services/deid_dataset.py:112–138` · SHA256 `b0a0bb8c76ff498a01487906ffe19375b2bec522faae2d64e630b93ba2fc7628`

Signatura: `_meal_rows(db: AsyncSession, uid: int) -> list[dict]`

**Účel:** Pro dataset sestaví jídelní porce a dostupné katalogové sacharidy; historické události počítá z právě načteného katalogu.

**Vstupy:** db,uid; nejprve všechny Meal uživatele bez active filtru; pak nesmazané MealEvent s deleted_atISNULL. meal_id se hledá v katalogové mapě jen při truthy ID.

**Výstup:** list {t,portion,unit,carbs}; portion je uložená velikost,unit přenesený portion_unit str,carbs floatgramy neboNone. Název/poznámku přímo nevydává, ale unit je textové pole, nikoli deidentifikační allowlist.

**Postup:** catalog{id:m}; eventsorderbytimestamp. CatNone→carbsNone, jinak resolve_meal_carbs:kladné cg/dpv/pv a shodné jednotky→float(cg)*float(pv)/float(dpv),jinakNone. Estimated carbs ani historický snapshot se zde nepoužije.

**Vedlejší účinky:** Dva SELECT a celá katalogová mapa/event list do RAM. Nic neukládá; nezamyká katalog. Text jednotky v exportním výstupu není automaticky očištěn od možného vlastního obsahu.

**Chyby a meze:** Bez catch; DB,konverze nebo helper chyby se propagují. Neznámé sacharidy zůstávají None; shoda jednotek je přesná rovnost, žádné konverze porce↔gramy.

**Skuteční volající:** build_deid_dataset po _insulin_rows. resolve_meal_carbs už existuje jako samostatný starý symbol; jeho karta/důkaz zůstává beze změny.

**Čas a souběh:** Chronologické události bez časového okna,isooffset beze změny. Pozdější změna katalogových carbs/defaultportion může změnit další extrakci stejné události; nejde o point-in-time dataset z této funkce.

## _rescue_rows

`SYMBOL-6735032db08106df` · `backend/services/deid_dataset.py:141–181` · SHA256 `b0a0bb8c76ff498a01487906ffe19375b2bec522faae2d64e630b93ba2fc7628`

Signatura: `_rescue_rows(db: AsyncSession, uid: int) -> list[dict]`

**Účel:** Vybere nesmazanou léčbu hypoglykémie pro dataset s gramy,původem gramáže,typem sacharidu a pomocným počtem.

**Vstupy:** db,uid; SELECT timestamp,carbs_grams,carbs_source,carb_type,amount kde user_id a is_deletedISFalse. Není zde filtr mock,kvality,ověřenosti ani časového okna.

**Výstup:** list {t,g,src,ctype,count}; g a count převede float jen pokud nejsouNone,0zachová; src/ctype přenese přímo. g jsou gramy,count kusy/pomocné množství bez jednotné porovnatelnosti.

**Postup:** Jedno awaitquery,orderbytimestamp,all a comprehension. Nevyvozuje gramy z count ani z výchozí položky katalogu; neznámé g zůstáváNone.

**Vedlejší účinky:** Jen SELECT a RAM; note a unit_type se do projekce nedostanou. Žádná změna rescue nebo léčebná rada.

**Chyby a meze:** Bez catch; float/iso/DB chyby se propagují. Neomezuje záporné/nefinite hodnoty nebo srcenum; značku declared/catalog/estimated nevydává za měření ani sám nefiltruje.

**Skuteční volající:** build_deid_dataset jako čtvrtý per-user stream. Konsument by musel samostatně rozlišovat původ a neznámégramy; existence datasetu neprokazuje takový trénink.

**Čas a souběh:** Řazení podle eventtimestamp,žádná normalizace zóny/dedup/tie-break nebo společný časový filtr.

## build_deid_dataset

`SYMBOL-d9c0ececd55a5715` · `backend/services/deid_dataset.py:184–248` · SHA256 `b0a0bb8c76ff498a01487906ffe19375b2bec522faae2d64e630b93ba2fc7628`

Signatura: `build_deid_dataset(db: AsyncSession) -> dict`

**Účel:** Sestaví skriptový pseudonymní dataset všech aktuálně eligible a nepotlačených účtů a přidá souhrnný audit extrakce.

**Vstupy:** AsyncSessiondb. eligible_training_user_ids bere nejnovější consentid pro model_training se statusemgranted a odečte reconsent zastavené účely;active_suppressed_subject_ids jsou nesuperseded tombstones. Konfigurační hodnoty nebyly čteny.

**Výstup:** dict dataset_id='glucobite-personal',subjects,counts; každý subject má subject_id,dataset_id,cgm,insulin,meals,rescue,metadata s4počty. Nuly platí i pro prázdné seznamy. Pseudonym není formální ověření anonymity nebo právního souladu.

**Postup:** Sorted eligible; jednou suppression set;pro uid spočítá pseudonym a přeskočí suppressed;await 4helpery sériově;zvýšípočty,přidásubject;awaitAuditService.log(actiondataset.extracted,entity_typedataset,new_valuesoučty);vrátídataset. Neověřuje zde consent_enforced flag z komentáře.

**Vedlejší účinky:** DB čtení plus audit přes AuditService→AuditRepository.create→db.add+flush; sama necommituje/nepíše soubor. Caller skript _run při --apply zapíše soubor,registruje artefakt acommituje; i dry-run nejprve sestaví všechny řady a připraví audit v session.

**Chyby a meze:** Bez catch; chyba gate,pseudonymu,streamu či auditu přeruší celek bez vrácení částečného datasetu. Pseudonym helper bere nastavený key,fallbackJWT,pak doslovný fallback; skutečný klíč nebyl zjišťován. Neprovádí anonymizační validaci volných textů a nefiltruje meal unit.

**Skuteční volající:** Jediný nalezený externí executable caller backend/scripts/export_deid_dataset.py:_run25. Není HTTProute ani scheduler. utils.pseudonym je pouze reexport, ne šestá vlastní definice tohoto modulu.

**Čas a souběh:** Eligibility/suppression se načtou před sériovou extrakcí a znovu se během ní nekontrolují. Bez explicitního jednotného snapshotu/locku/limitů; plný dataset drží vRAM. Přesné eventčasy se vydávají bez posunu a pseudonym deterministicky propojuje běhy při stejném klíči.

## with_retry

`SYMBOL-6b76d0ba28501907` · `backend/utils/retry.py:11–61` · SHA256 `01f0dfd693e07da484341a765389038ece436a223417c241acc1d7efa77289be`

Signatura: `with_retry(max_attempts: int=3, backoff: float=1.0) -> Callable`

**Účel:** Vytvoří nepoužívaný parametrizovaný dekorátor pro opakování asynchronní funkce po běžných výjimkách.

**Vstupy:** max_attempts:int default 3,backoff:float default 1.0 v sekundách. Neověřuje kladnost,typ,finite ani maximální součet čekání.

**Výstup:** Callable decorator zachycující parametry; při samotném with_retry se cílová funkce nevolá a nečeká.

**Postup:** Definuje decorator, uvnitř wrapper s exponenciálním čekáním a vrací decorator. Nevytváří úlohu fire_and_forget a nenastavuje timeout.

**Vedlejší účinky:** Samotná factory žádné vlastní I/O; logování/sleep patří až do wrapperu. Modul má při importu logger, ale zde nebyl importován.

**Chyby a meze:** Špatné parametry typicky selžou až při běhu wrapperu, nikoli během factory; žádná vlastní validační výjimka.

**Skuteční volající:** V omezeném produkčním hledání jen vlastní definice a ukázka v docstringu. Odstraněné HA/Influx integrace jsou historický komentář, ne aktivní callery.

**Čas a souběh:** Synchronní vytváření closure, nikoli background worker. Parametry jsou zachycené pro každou vzniklou dekoraci; produkční osvědčení se z existence nevyvozuje.

## with_retry.decorator

`SYMBOL-33ae028003b30ccb` · `backend/utils/retry.py:31–59` · SHA256 `01f0dfd693e07da484341a765389038ece436a223417c241acc1d7efa77289be`

Signatura: `decorator(func: Callable[..., Any]) -> Callable[..., Any]`

**Účel:** Zabalí konkrétní callable do asynchronního retry wrapperu a zachová metadata functools.wraps.

**Vstupy:** func:Callable[...,Any], v praxi očekává awaitovatelný návrat. max_attempts/backoff zachyceny z outer factory.

**Výstup:** Async wrapper(*args,**kwargs) s metadaty původní func; nevrací výsledek func během dekorace.

**Postup:** Použije @functools.wraps(func) na vnořený wrapper a vrátí jej. Vlastní obsluha pokusů je oddělené tělo wrapperu.

**Vedlejší účinky:** Vytvoří uzávěr a metadata nového callable; žádná síť/DB či sleep během dekorace.

**Chyby a meze:** Nekontroluje, že func je async; případná wraps/metadatová chyba se propaguje. Chybná awaitovatelnost se projeví až při wrapper invokaci.

**Skuteční volající:** Vrácený with_retry; skutečné použití dekorátoru v produkčních modulech nalezeno nebylo. Role remaining.retry.decorate je identita vnořeného helperu, ne zjištěná provozní událost.

**Čas a souběh:** Synchronní dekorace bez await. max_attempts/backoff sdílí zachycením; jednotlivá wrapper volání mají vlastní last_exc.

## with_retry.decorator.wrapper

`SYMBOL-d8614028be887d51` · `backend/utils/retry.py:33–57` · SHA256 `01f0dfd693e07da484341a765389038ece436a223417c241acc1d7efa77289be`

Signatura: `wrapper(*args: Any, **kwargs: Any) -> Any`

**Účel:** Opakuje awaitované volání po Exception, mezi zbývajícími pokusy čeká exponenciálně a po vyčerpání znovu vyhodí poslední chybu.

**Vstupy:** *args/**kwargs se beze změn předají func;max_attempts a backoff z closure. Výchozí 3 pokusy mají mezi neúspěchy čekání 1s a2s, bez jitteru.

**Výstup:** První úspěšný návrat func i včetně None; při všech neúspěších výjimka. Žádný souhrn výsledků ani potvrzení idempotence.

**Postup:** for attempt in range(max_attempts): try return awaitfunc; except Exception uložílast_exc, pokud zbývá pokus loguje warning a awaitsleep(backoff*2**attempt). Po smyčce loguje error a raiselast_exc.

**Vedlejší účinky:** Opakuje všechny vedlejší účinky func, včetně případně již provedeného zápisu před chybou. Warning/error obsahují funkci,pokusy,čekání a str výjimky;awaitsleep uvolňuje eventloop. Nezajišťuje transakci ani dedup.

**Chyby a meze:** Chytá Exception, nikoli BaseException; zrušení úlohy se v podporované Python3.12řadě nechytá jako běžná chyba. Logging a sleep v except nejsou dalším try chráněné. max_attempts<=0 vede po smyčce k raiseNone/TypeError; sync návrat může vyvolat opakovaný awaitTypeError.

**Skuteční volající:** Vrací with_retry.decorator; žádné aktivní externí invocation doloženo. Není to běžící retry politika provideru nebo scheduleru.

**Čas a souběh:** Sériové pokusy; n-1maxčekání s exponenciálním backoff, bez vlastního timeoutu,cancel shield,limitu paralelních volání či přetrvání po restartu. Doba func není započtený deadline.
