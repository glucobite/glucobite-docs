# Společná pravidla stavů a souhrnů dohledu

**Výpočtová identita:** `CALC-DASHBOARD-OUTCOME-DISPLAY` — Zobrazený součet výsledků a procento hit mezi rozhodnutými.

[Technika](README.md) · [Systém](../dohled/system.md) · [Pacienti](../dohled/pacienti.md) · [Reference všech funkcí](../reference/dohled/pravidla.md)

Vlastník: vývoj a provoz dohledu. Platnost podle [evidence vydání](../zmeny/vydani.md). Modul policy.py sjednocuje některé názvy, kategorie a číselné prahy pro šablony i provozního hlídače. Sám nepřijímá senzorová měření, neposílá upozornění a nepřevádí provozní odznak na potvrzení zdravotního stavu člověka.

## Barva stránky a posouzení komponenty

Pro vizuální kritický stav jsou aktuálně uvedeny error, down, failed, conflict, rolled_back, critical a nově misconfigured. Varovné jsou stale, degraded, unknown, not_instrumented. not_started a not_configured nejsou v těchto dvou množinách. Jsou to seznamy určené pro čtení odznaků, nikoli kompletní definice každého provozního poplachu. Datovaná změna 5. 11. 2026 se týká pouze přidaného členu předávaného jako criticalStates; ostatní stavové větve se nově neověřovaly.

Zvláštní helper is_unhealthy pro databázi, migrace, plánovač a úložiště bere jako zdravý jen přesný text ok,active,running,clear. Jiný text včetně prázdného je nezdravý. None či netext však vrací False: nepřítomný údaj se zde sám nestane explicitním důkazem poruchy. Tento rozdíl se musí respektovat při přidávání nového stavu do backendu.

browser_policy předává prohlížeči seřazené seznamy, mez nulového párování, dva cykly stagnace a obnovu po 60000ms. Neexportuje všechny další prahy uvedené v modulu. Samotný návrat této mapy nespouští časovač ani změnu vzhledu; to dělá frontend.

## CGM skupina a očekávané zdroje

**Hranice aktualizace 5. 11. 2026:** Pět globálních definic má nový datovaný zdrojový kontext. Následující dřívější tabulka větví a syntetické příklady jsou zachovaná historická evidence; znovu neběžely. Nové příklady jsou pouze `NOT_EXECUTED`. Podrobnosti jsou v [datovaném katalogu](../instalace/pravidla-dohledu.md#policy-globaly-20261105).

classify_ingest pracuje s dvojicemi klíč/stav. Jeho tělo zůstalo byteově shodné, ale globální CGM množina nyní obsahuje dexcom, libre a syai. Příslušnost do této množiny se posuzuje na dvou stávajících místech klasifikátoru; podrobné podmínky, prahy a výsledky starého přezkumu se tímto novým source čtením neobnovují. Nový klíč není důkazem dostupnosti senzoru nebo více zařízení téhož člověka.

Ve druhém průchodu rozděluje zdroje následovně:

| Podmínka | Kategorie výsledku |
|---|---|
| not_configured | not_configured; informace, že zdroj není očekávaný z konfigurace |
| Jiný stav než stale/unknown | Nevzniká kandidát poplachu touto cestou |
| stale/unknown, ale zdroj není v předané watched množině | Tento zdroj se přeskočí |
| stale/unknown a výslovná výjimka Health Connect | exempt_silent |
| stale/unknown jedné CGM rodiny, ale skupina má tekoucí rodinu | cgm_backup_lost — mlčící záloha |
| Zbývající stale/unknown | alerting — kandidát dalšího posouzení hlídačem |

Výsledek dále nese cgm_flowing a glucose_flowing True/False/None. Názvem glucose_flowing se zde označuje skupinová klasifikace provozních stavů; nevzniká měření aktuální glykémie. Rodiny se posuzují přes platformní vstup, takže tekoucí Dexcom a mlčící Libre nejsou důkazem dvou senzorů téhož člověka.

watched omezuje až druhý průchod. Tekoucí rodina může ovlivnit posouzení zálohy, i když sama ve watched není. Pravidlo očekávanosti za posledních 30 dnů je vstup z hlídače, ne výpočet přímo uvnitř classify_ingest. Pořadí i duplicitní klíče se zachovají. Neplatná délka dvojice vyvolá chybu; chybějící či netextový klíč se mění na prázdný text.

Syntetický příklad dexcom=ok,libre=stale dává tekoucí skupinu a Libre jako mlčící zálohu. Dvojice dexcom=stale,libre=unknown nemá tekoucí rodinu a obě položky mohou být kandidáty upozornění. Pokud ale hlídač předá prázdnou watched množinu, seznam alerting je prázdný i při glucose_flowing=False.

Důležitou mezí je nečekaný textový stav: například dexcom=down není vyloučen množinou stale/unknown, takže se v tomto helperu započítá jako tekoucí. Současný kód není uzavřený seznam povolených čerstvých stavů. Tato větev byla ověřena synteticky; neznamená to, že backend právě takový stav skutečně posílá.

## Co říká souhrnná věta na Systému

ingest_group_summary volá klasifikátor bez watched a sestaví větu o CGM, jména tekoucích a mlčících zdrojů, výjimky a nenakonfigurované zdroje. Jeho state je vždy None, aby samotná skupinová věta neurčovala barvu platformy.

Text „poplach JDE ven“ není potvrzenkou odeslání. Šablonový helper nezná běžící úlohu, kanály, očekávané zdroje ani výsledek doručení. Skutečný hlídač může předat watched a má další stavové podmínky. Knihovna je společná, ale vstupy obrazovky a hlídače nemusejí být totožné.

Health Connect má stále explicitní výjimku v INGEST_FRESHNESS_EXEMPT. Jeho stav může být viditelný a současně nevytvořit tento poplach čerstvosti. Historická věta ve zdroji o čekání na první build se nepřebírá jako aktuální důkaz stavu telefonu. Účinná výjimka se ukončí změnou kódu; novější APK ji samo ze slovníku neodstraní. Jiná per-pacientská kontrola Health Connectu může mít vlastní pravidlo.

## Garmin po metrikách a odmítnuté vzorky

garmin_metric_summary vyžaduje metrics:list. Chybějící pole znamená present=False; prázdný list znamená present=True s nulovým počtem řádků. Samotná přítomnost rozpisu tedy není důkaz, že všech jedenáct metrik měří a přichází. Zpracovávají se jen dict položky s textovým klíčem.

Do seznamu stale vstupuje pouze přesný stav stale. Do unknown pouze unknown_metric, tedy zvláštní kategorie metriky, jejíž čas sonda nedohledala. Historický zobrazovaný text o tom, že ji nikdo nikdy neposlal, je širší než skutečný rozsah vyhledání; staré osiřelé zařízení může v sondě chybět. Jiný neznámý stav nebo chybějící state se zobrazí s otazníkem, ale do tohoto seznamu se automaticky nepřidá. age_seconds se přenáší bez další validace a souhrn z něj znovu nepočítá čerstvost. Prahy skutečné sondy uvádí [Systém](../dohled/system.md).

garmin_reject_summary zpracuje rejected dict, jeho stav, total,batches,časy,by_reason a unknown_metrics. Známé stavy jsou ok,rejecting,unknown; jiný text normalizuje na unknown. Počty musí být int mimo bool, jinak pro total/batches vznikne 0 nebo se dílčí položka přeskočí. Záporný int však projde a stav se nepřepočítává z total. Příznak ok s kladným total je tak na úrovni helperu možný; důvěryhodnost kombinace musí zajistit zdroj.

Chybějící rejected vrací technické nulové počty s present=False a unknown. Tyto nuly nejsou pozorované období bez odmítnutí. Čas se přijímá jako text bez parsování. Důvody zahrnují i zahození vzdálenosti při zachované aktivitě a deduplikaci uvnitř dávky, které se nemají bez dalšího vydávat za ztrátu celé aktivity.

## Výsledky vyhodnocených upozornění

Tato část popisuje zobrazení již dodaných počtů z backendu. Nejde o klinickou citlivost ani o důkaz slyšitelnosti alarmu. Rozhodnutí, které úlohy výsledky vůbec měří a jak přiřazují hit/miss/unknown, vzniká v jiné vrstvě.

Pro každý outcome dict helper přijme celočíselné hit,miss,unknown mimo bool; jiné typy nahradí nulou. measured musí být přesně True. Celkem T=hit+miss+unknown, rozhodnuté D=hit+miss. Při D≠0 je podíl round(100×hit/D,1), při D=0 zůstává None. Neznámé výsledky tedy nejsou ve jmenovateli podílu.

| Vstup | Řádek a význam |
|---|---|
| measured=True, všechny počty 0 | unknown — zatím žádný vyhodnocený výsledek |
| measured=True,hit=3,miss=1,unknown=6 | measured,celkem 10; podíl 75 % ze 4 rozhodnutých, nikoli 30 % ze všech |
| measured=True,hit=0,miss=0,unknown=5 | measured,celkem 5, podílNone; nelze napsat 0 % |
| measured=False, všechny počty 0 | Řádek se skryje, ale present může zůstatTrue |
| measured=False,hit=1 | not_measured, přesto technický výstup obsahuje 100 %; data nejsou vnitřně kontrolována |

Záporné počty nejsou odmítnuty: hit=2,miss=−1 dává 200 %. Tento syntetický příklad dokládá omezení validace, nikoli skutečně dosaženou úspěšnost. Bez ověření nezápornosti a významu vstupů se výstup nesmí používat jako samostatný důkaz účinnosti. Řádky se řadí podle názvu úlohy, nikoli podle podílu nebo závažnosti.

## Sdílené provozní prahy

Následující hodnoty jsou konstanty aktuálního kódu. Nejsou nastavením načteným ze skutečného serveru ani klinickými prahy. Přesné hrany a kombinace vyhodnocuje příslušný spotřebitel.

| Oblast | Hodnota | Spotřebitel a účel |
|---|---|---|
| Párování stínu | minimum 30 způsobilých; poměr pod 0,35; uvolnění od 0,55; dva nízké cykly | Stavový detektor hlídače; v pásmu mezi mezemi se stav zachovává. |
| Nulové párování | párovaných nejvýše 0 při existujících pokusech | Samostatné základní vyhodnocení zdroje ve hlídači. |
| Očekávaný ingest |30 dní =2592000s | Výběr sledovaných zdrojů v hlídači. |
| Hlavní záloha / NAS / server |36h /52h /52h | Čtečky potvrzenek a navazující hlídač. |
| Zálohové selhání do telefonu |2 po sobě nebo 52h od úspěchu | Pravidla pro zálohy s deníkem; samotná konstanta neprovede odeslání. |
| Certifikát |48h stáří dokladu,21 dní varování | Kontrola dokladu a platnosti; očekávaný vydavatel obsahuje Let's Encrypt jako pravidlo této instalace. |
| Úklid / noční testy |180h /26h | Stáří provozních dokladů; testová brána má také minimum 100 prošlých. |
| Nové a rostoucí chyby |1 učící cyklus; nový typ nejméně1; růst nejméně 25 a faktor 3 | Výběr změn chyb pro oznámení. |
| Omezení opakování chyb |6h na klíč,30min mezi zprávami | Stav hlídače, nikoli filtr HTTP endpointu. |
| Pacientský poplach | pouze critical; nejvýše 3 důvody v textu | Závažnost dodává pacientská služba. |
| Ztráta oprávnění hlídače |2 cykly | Vlastní diagnostika hlídače. |

Do zpráv se standardně vypisují nejvýše tři zdroje či názvy chyb; prosté ingest_source_list samo tento limit nemá. consent_collection a klíče začínající apk_outdated: jsou bez časových připomínek. Výjimka se týká opakování, nikoli prvního oznámení a zotavení.

## Rozsah ověření

Původní celý modul prošel 102 izolovanými kontrolami se syntetickými daty. Ověřeny byly skupiny zdrojů, výjimky, chyby typů, formátování rozpisů, ručně odvozené podíly a export browserových pravidel. Stavové automaty hlídače, skutečný backend, šablony a doručení jsou samostatné důkazy. Aplikace nebyla při dokumentování měněna.

Serverovou část téhož průchodu popisuje [jádro dohledové služby](dohled-server-jadro.md): jiné pořadí stavů, přesné hranice čerstvosti, metadata kohorty a převod výsledků úloh před zpracováním klientem.

[Úplný katalog pevných pravidel](../instalace/pravidla-dohledu.md) propojuje každou konstantu a mapu s významem a spotřebitelem; nejde o nové proměnné prostředí.
