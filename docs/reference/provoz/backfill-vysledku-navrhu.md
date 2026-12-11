# Reference doplnění vazeb a výsledků bolusových návrhů

[Reference](../README.md) · [Bolusový router](../backend/bolus-router.md) · [Potvrzení návrhu](../backend/bolus-potvrzeni-korekce.md) · [Životní cyklus backendu](../backend/zivotni-cyklus.md) · [Zálohy](../../provoz/zalohy.md)

**Vlastník oblasti:** vývoj / správa serverových dat.  
**Dokumentovaný stav:** vlastní úplná četba `backend/scripts/backfill_bolus_outcomes.py:1–205` z 6. listopadu 2026, `source-only`.  
**SHA-256:** `a398b79669aa6bbf26124bf6a78db021b29b49dcaa477f12d55d86cba5510f98`, `9523 B`.  
**Stav ověření:** 12 ručních hraničních kontraktů `NOT_EXECUTED`; žádný běh skriptu, DB, algoritmu nebo práce se skutečnými dávkami či zdravotními daty.

Skript má dvě vlastní fáze: může časově navázat dosud nepropojený záznam dávky na návrh a poté může doplnit pole výsledku návrhu pomocí importovaného výpočetního helperu. Párování, filtry, transakční pořadí a čítače popisuje tato reference. Správnost výpočtu, klinický význam výsledku, skutečný původ dávky ani oprávněnost časové vazby z četby tohoto skriptu nevyplývají.

Nejde o návod nebo doporučení backfill spouštět. Skutečné účty, návrhy, dávky, měření, prostředí, DB a klíče nebyly otevřeny. Importované modely, session, `_compute_outcome`, `_max_mezera_min` a hodnoty jejich politik `SETTLE_HOURS`, `MIN_READINGS`, `MAX_MEZERA_MIN` nebyly čteny ani vykonány. Návazné produkční reference poskytují kontext; jejich význam ani starší výpočtové důkazy se zde znovu nepřejímají.

<a id="local-pymodule-backend-scripts-backfill-bolus-outcomes-py"></a>
## Modul, režimy a vstupní hranice

**Existující místní klíč:** `LOCAL:PYMODULE:backend/scripts/backfill_bolus_outcomes.py`, původ `pracovni/registry/moduly-python.json#/357`. Modul není další funkcí ani novým kanonickým ID. Obsahuje čtyři kořenové callable definice a jednu vnořenou lambdu.

Na úrovni modulu se importují standardní knihovny a rozhraní SQLAlchemy, databáze, modelů a úlohy monitoru. Samotný import může mít delegované účinky; tuto implementaci script neizoluje a zde se nečetla. Vlastní tělo dotazů běží až přes následná volání. Vstupní podmínka `__main__` volá `main()`; nevytváří žádný jiný scheduler nebo průběžný monitor.

| Vstup parseru | Výchozí vlastní chování | Použití |
|---|---|---|
| `--user` | `None`, typ `int` | Jedno výslovné ID, nebo seznam aktivních ID z modelu `User` |
| `--relink-window-min` | `0`, typ `int` | Kladná hodnota povolí časové párování; nula i záporná hodnota jej ve `_run` přeskočí |
| `--apply` | `False`, akce `store_true` | Normální závěr session provede `commit`; jinak provede `rollback` |

Časové párování je tedy ve výchozím parserovém stavu vypnuté; fáze doplnění výsledků vypnutá není. Číselné ID nebo kladné časové okno zde nemá další vlastní validaci rozsahu. Žádné konkrétní uživatelské ID nebo provozní okno se v tomto dokladu nepředává.

Označení `DRY-RUN` není popis čistě čtecího běhu: helper párování může měnit ORM vazby a volat `flush` i v tomto režimu. Závěrečný `rollback` patří až do normálně dokončené větve `_run`. Ani jeho přítomnost nedokládá chování všech DB triggerů, nepřečtených závislostí nebo cleanup při výjimce.

<a id="symbol-c188eaea10752359"></a>
## `_relink_user`: časově nejbližší dosud volná dávka

**ID:** `SYMBOL-c188eaea10752359` · **Umístění:** řádky `63–102`.  
**Rozhraní:** asynchronní `_relink_user(session, user_id: int, window_min: int) -> tuple[int, int]`. Volá ji `_run` pouze při kladném `window_min`.

Z minutového vstupu vytvoří `timedelta`. Nejprve načte všechny `BolusSuggestion` se stejným `user_id`, `suggested_dose > 0`, `outcome IS NULL` a bez existujícího `InsulinDose`, jehož `bolus_suggestion_id` odkazuje na tento návrh. Tato vnitřní podmínka existence další příznaky dávky nefiltruje: i vazba, která by nesplnila pozdější kandidátní filtry, může návrh vyřadit už zde. Výsledky jsou řazeny vzestupně podle `created_at` a načteny přes `.all()`, bez vlastní stránkovací smyčky.

Každý návrh používá `created_at` jako časovou kotvu; `None` se přeskočí. Kandidátní dávka musí splnit všechny uvedené predikáty: stejné `user_id`, `is_deleted == False`, `is_prime == False`, `insulin_type == "rapid"`, dosud `bolus_suggestion_id IS NULL` a čas mezi `anchor - win` a `anchor + win` včetně obou mezí. `rapid` je softwarový uložený popisek, nikoli nové odborné doporučení.

Při prázdném seznamu kandidátů návrh přeskočí. Jinak `min` s níže uvedenou lambdou vybere nejmenší absolutní časovou vzdálenost. Kandidátní dotaz nemá vlastní `order_by`; při shodné vzdálenosti `min` ponechá první položku vráceného seznamu, ale tento skript pořadí takové shody nepinuje. Vlastní kritérium neporovnává velikost dávky s doporučením, typ jídla nebo jiný důkaz společné události. Časově nejbližší proto neznamená nezávisle potvrzenou správnou vazbu.

Vybranému objektu nastaví `bolus_suggestion_id = sug.id`, zvýší `linked` a zavolá `await session.flush()`. Tento helper nemá parametr `apply`; flush provádí při každé navázané položce i tehdy, když volající později normálně rollbackuje. Sám nevolá commit ani rollback.

**Návrat:** `(len(sug_rows), linked)`. První člen počítá všechny původně vybrané návrhy, tedy i přeskočené pro chybějící kotvu nebo kandidáty. Druhý počítá přiřazení provedená před následným flush; při výjimce se dvojice nevrací. Čítače nejsou doklad uloženého konečného stavu.

**Chyby a účinky:** dotazy, mutace ORM atributu a flush jsou delegované operace se skutečným datovým dopadem při budoucím běhu. Chyby DB, atributů, neslučitelných časů nebo aritmetiky se neodchytávají. Vlastní kód neprovádí normalizaci naivních a aware časů, retry, zámek nebo řešení souběžného párování. Tento doklad žádnou takovou operaci nevykonal.

<a id="symbol-68910fd3853ac192"></a>
### Vnořený klíč výběru nejbližšího času

**ID:** `SYMBOL-68910fd3853ac192` · **Umístění:** řádek `98`, owner `_relink_user`.

Lambda přijme kandidátní objekt `d` a vrátí `abs((d.timestamp - anchor).total_seconds())`. Uzavírá aktuální `anchor` ze smyčky; `min` ji v daném volání spotřebuje synchronně. Nemá vlastní DB volání, mutaci, assert ani samostatný testový lifecycle. Chyby časové aritmetiky neodchytává. Jde o řadicí klíč, nikoli nezávislý výpočet správnosti dávky.

<a id="symbol-19b1033cdaad2853"></a>
## `_outcome_user`: výběr oken a delegované doplnění výsledku

**ID:** `SYMBOL-19b1033cdaad2853` · **Umístění:** řádky `105–153`.  
**Rozhraní:** asynchronní `_outcome_user(session, user_id: int) -> tuple[int, int]`; volá ji `_run` po případném párování stejného uživatele.

Jednou na začátku každého volání získá `datetime.now(timezone.utc)`. Z něj odečte importované `SETTLE_HOURS`. Dotaz spojí návrhy a dávky přes `bolus_suggestion_id` a vyžaduje stejné předané ID na obou modelech, `outcome IS NULL`, `suggested_dose > 0`, `InsulinDose.is_deleted == False` a čas dávky nejvýše do této meze. V této fázi vlastní dotaz neopakuje filtr `is_prime` ani `insulin_type == "rapid"` z párovacího helperu. Podmínky obou fází nejsou zaměnitelné.

Joined řádky načte všechny a řadí vzestupně podle času dávky. Množina `seen` potlačí další řádky téhož návrhu. ID vloží do `seen` a zvýší `candidates` ještě před kontrolou dostupnosti měření; pro jeden návrh tak zkouší první vrácené časové okno. Pokud kontrola tohoto okna nevyjde, pozdější joined varianta pro stejný návrh už se nezkouší. U shodných časů není přidáno druhé stabilizační řazení.

Pro vybrané `dose_ts` končí okno v `dose_ts + SETTLE_HOURS`. Dotaz na `GlucoseReading` používá stejné ID, `source != "manual"`, `is_calibration == False`, `is_deleted == False` a inkluzivní časové meze. Řadí podle timestamp a načte dvojice hodnoty/času; `manual` je pouze softwarový filtr zdroje. Skutečné hodnoty se v této práci nečetly.

Hodnoty převádí přes `float`. Při počtu menším než `MIN_READINGS` okno přeskočí. Jinak předá seznam timestampů a obě meze do `_max_mezera_min`; výsledek větší než `MAX_MEZERA_MIN` způsobí další přeskočení. Rovnost na obou kontrolních mezích sama tyto podmínky nepřeskočí. Číselné hodnoty importovaných mezí ani jejich odborná opora se zde neodvozují.

Potom přiřadí do `sug.outcome` přesně výsledek `_compute_outcome(values, sug.current_cgm)`, nastaví `outcome_evaluated_at` na počáteční `now` a zvýší `computed`. `current_cgm` zde nemá samostatnou lokální kontrolu. Z přiřazení ani názvu helperu se nevyvozuje typ, úplnost nebo medicínská správnost jeho výsledku; importované tělo zůstalo mimo rozsah.

**Návrat:** `(candidates, computed)`. `candidates` je počet různých návrhů dosažených z joined dotazu před kontrolou kvality okna, nikoli počet všech návrhů nebo jen kvalitních oken. `computed` počítá dokončená místní přiřazení výsledku a času; nepožaduje samostatně, aby vrácený výsledek nebyl `None`. Žádný čítač neznamená nezávisle ověřený výsledek nebo commit.

**Účinky a chyby:** čte řádky a mění ORM atributy; sám nemá explicitní flush, commit nebo rollback. Automatické účinky session nejsou tím potvrzené ani vyloučené. Chyby převodu `float`, čtení atributu, query, časů a obou importovaných helperů propouští. Nemá fallback pro chybné hodnoty ani vlastní pokračování po výjimce.

<a id="symbol-a3a2db01da4b88f0"></a>
## `_run`: rozsah uživatelů a závěr transakce

**ID:** `SYMBOL-a3a2db01da4b88f0` · **Umístění:** řádky `156–191`.  
**Rozhraní:** asynchronní `_run(user: Optional[int], window_min: int, apply: bool) -> None`; volá ji `main` přes `asyncio.run`.

Vytiskne označení režimu a informaci, zda je časové párování zapnuté. Uvnitř jednoho `async with AsyncSessionLocal()` použije buď `[user]`, pokud vstup není `None`, nebo načte vzestupně všechna `User.id` s `is_active == True`. Výslovné ID nemá v této větvi vlastní kontrolu aktivity nebo existence. Modul tak neprochází pouze aktivní uživatele za všech režimů.

Pro každé ID zavolá `_relink_user` pouze při `window_min > 0`; poté vždy `_outcome_user`. Součty skládá ze čtyř vrácených čítačů. Dílčí řádek pro uživatele vytiskne jen tehdy, pokud byl nenulový počet kandidátů párování nebo výsledků, nikoli pouze podle počtu změn. Tento řádek vzniká před konečným commit/rollback a není potvrzenkou uložené změny.

Až po celé smyčce následuje jediný explicitní `await session.commit()` při `apply=True`, jinak jediný `await session.rollback()`. Tyto příkazy nejsou v `finally`: výjimka dříve ve smyčce je přeskočí. Další cleanup při opuštění async kontextu je chováním nepřečteného `AsyncSessionLocal`; tento kód sám ho neimplementuje a nezaručuje. Nejde o per-user commit a dřívější flush není totéž co tento závěrečný commit.

Globální souhrny tiskne až po úspěšném opuštění session kontextu. Rozlišují navázané návrhy a přiřazené výsledky, nikoli klinické výsledky pacientů. V nezápisovém režimu následuje pevná programová zpráva o dry-run; její výzva ke spuštění s přepínačem zde není přebírána jako provozní doporučení. Selhání výstupu po commitu nemusí znamenat, že commit nenastal.

Při normálním doběhnutí `_run` implicitně vrací `None`. Neobsahuje vlastní obsluhu výjimek, readiness čekání, retry nebo mechanismus pokračování od uloženého kurzoru. Čtení návrhů, uživatelů i měření používá seznamy; nemá vlastní stránkovaný průchod pro velký rozsah.

<a id="symbol-717083b3e410262c"></a>
## `main`: parser a modulový vstup

**ID:** `SYMBOL-717083b3e410262c` · **Umístění:** řádky `194–201`.  
**Rozhraní:** `main() -> None`, bez formálních parametrů. `parse_args` při budoucím běhu čte argumenty procesu podle tabulky výše. Tato práce parser nevykonala.

Po parsování předá `_run(args.user, args.relink_window_min, args.apply)` do `asyncio.run`. Vlastní tělo `main` neobsahuje přímý dotaz ani čtení adresáře, konfiguračního souboru nebo klíče; datové operace provádí navazující vlastní `_run` a jeho helpery, jak je popsáno výše. Další účinky importovaných závislostí zde přezkoumány nejsou. Výjimky parseru a asynchronního runneru neodchytává, nemá vlastní návratové číselné kódy. Vstupní podmínka `__main__` volá přímo `main()`, normální návrat je `None`.

## Rozsah identity a dokladu

Šest existujících klíčů má v soukromé evidenci oddělené historické a současné rozsahy. Současný wholefile hash odpovídá uloženému descriptoru `manifest-current.json#/files/623` z 23. října 2026. Původní per-ID capture na tehdejší bajty však nebyl nezávisle navázán; shoda descriptoru nepřenáší automaticky starý význam, klinický souhlas nebo review importovaných funkcí. LOCAL není povýšen na nové kanonické ID.

Doklad potvrzuje vlastní řídicí tok a uvedené software predikáty. Neprokazuje provedenou změnu vazeb, dopočet skutečných výsledků, správnost matematického algoritmu, oprávnění operátora, bezpečnost nasazení nebo obnovitelnost dat. Všech 12 ručních NR zůstává `NOT_EXECUTED`; žádná dávka ani doporučená hodnota nebyla v této práci počítána nebo měněna.
