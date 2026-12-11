# Reference phantom kandidátů, výběru ISF a denního AUC

[Reference](../README.md) · [Kandidáti na nezapsaná jídla](../../technika/report-phantom-jidla.md) · [ISF a denní AUC](../../technika/report-isf-auc.md)

Pět definic odděluje heuristický detektor, jeho nearest closure, výběr použitelného ISF pro událost, serializaci orientačních odhadů a místní denní součet AUC.

## Modul `backend/routers/export_report.py`

<a id="symbol-83811cfcddda5352"></a>
### `_detect_phantom_meals`

**ID:** `SYMBOL-83811cfcddda5352` · **Umístění:** `backend/routers/export_report.py:6429`

```python
_detect_phantom_meals(rapid_doses: list, cgm_rows: list, meal_times: list) -> dict
```

Hledá kandidáty na nezapsané jídlo podle nepropojené rychlé dávky a vybraných rozdílů CGM. Vlastní názvy high/medium/low/low-delayed označují heuristické větve, nikoli kalibrovanou pravděpodobnost nebo potvrzené jídlo (CALC-REPORT-PHANTOM-CANDIDATES).

**Vstupy, výsledek, účinky a meze:** Vstupy: již vybrané rapid_doses s timestamp/amount v U a meal_event_id, již vzestupné cgm_rows s timestamp/value v mmol/L; meal_times je nečtený kompatibilní seznam. Zvažuje jen meal_event_id is None, ne časovou absenci jídel. Vnořený nearest hledá bod v ±450s včetně, při remíze dřívější. Bez CGM u dávky vynechá kandidáta. V pořadí prvního úspěchu testuje dávku striktně >5 U a rozdíl hodnot u dávky proti bodu před 45 min >2.5, jinak před 60 min >1.5, jinak před 90 min >1.0 mmol/L. Každý rozdíl zaokrouhluje na 2 desetiny PŘED nerovností. Pokud nic nevyhrálo, delayed větev vyžaduje dávku >5, zaokrouhlený rozdíl proti pre 30 min <=1.0; CHYBĚJÍCÍ pre30 nahradí hodnotou u dávky, tedy rozdílem 0. Následně hledá jen body kolem +90/+135/+180 min, nikoli maximum celého intervalu; maximum dostupných minus hodnota u dávky po round 2 musí být >=1.5 (zde rovnost včetně). Jeden následný bod stačí, není vlastní minimum pokrytí/počet/IOB/DIA ani potvrzení jídla. Vrací nový slovník count/čtyři počty a seznam timestamp ISO, amount na 1 desetinu,cgm_rise/confidence v pořadí vstupních dávek; input nemění, bez IO/cache/log/souběhu/retry. Neřadí/nevaliduje časy či kvalitu a chyby typů/chybějících atributů propaguje. Hlavní builder spouští přes CPU delegaci; tato delegace nebyla znovu vykonána. Jeho úzký post219If může delayed kandidátem přepsat dosud Nezjistena hypo za 3–6h i s neznámým IOB; pozdější celý fallback nebyl vykonán. Původní HTML box přesto u missing-pre větve říká stabilní CGM, FIND-D3-667. Nových 74 společných případů zahrnuje výpočet, nestedlookup, původní box a post219fragment s výslovnými nosiči, ne celý report.

**Souvislosti:** [Phantom karta a meze](../../technika/report-phantom-jidla.md), [ISF/AUC přenos a jednotky](../../technika/report-isf-auc.md), [metodika ISF](../../medicina/isf.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-phantom-isf-20261023).

<a id="symbol-f7eb0c83134068cb"></a>
### `_detect_phantom_meals._nearest_cgm`

**ID:** `SYMBOL-f7eb0c83134068cb` · **Umístění:** `backend/routers/export_report.py:6469`

```python
_nearest_cgm(target_ts)
```

Vybere nejbližší CGM bod k jednomu pomocnému času phantom detektoru bez skenování celé CGM řady pro každou dávku.

**Vstupy, výsledek, účinky a meze:** Closure čte cgm_rows, předpočítané vzestupné _pm_ts a poloměr _PM_WIN 450 sekund. bisect_left(target−okno)/bisect_right(target+okno) zahrne oba kraje, uvnitř porovnává absolutní rozdíl a přepíše jen při striktně menší vzdálenosti. Remíza a shodný timestamp proto ponechají první v seřazeném vstupu. Vrací původní objekt nebo None, nekopíruje jej; bez IO/mutace/validace/retry. Neprovádí fallback na jiný známý value, interpolaci, kontrolu kvality či kontinuitu. Neplatné nebo naive/aware časy mohou vyvolat TypeError, neseřazený index může dát chybné kandidáty. Časové hledání O(log n+k); samotná funkce není nezávislým veřejným API, ověřuje se v původním outeru pomocí hraničních/tie/duplicate příkladů ze 74 společných kontrol.

**Souvislosti:** [Phantom karta a meze](../../technika/report-phantom-jidla.md), [ISF/AUC přenos a jednotky](../../technika/report-isf-auc.md), [metodika ISF](../../medicina/isf.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-phantom-isf-20261023).

<a id="symbol-4da50607196d0a6d"></a>
### `_isf_report_pro_udalost`

**ID:** `SYMBOL-4da50607196d0a6d` · **Umístění:** `backend/routers/export_report.py:6554`

```python
_isf_report_pro_udalost(odhad, ts, tz)
```

Vybere z už spočítaného ISF odhadu hodnotu pro textové posouzení konkrétní události v reportu: použitelný místní blok, jinak použitelný celý den. Sama nenavrhuje ani nemění dávku (CALC-REPORT-ISF-BRIDGES).

**Vstupy, výsledek, účinky a meze:** odhad je IsfOdhad nebo None, ts datetime události a tz pacientská ZoneInfo. None vrátí None. Přes původní isf_service.blok_dne najde místní blok; pokud je u.pouzitelny a u.isf truthy, vrátí float hodnotu. Jinak totéž z denního odhadu. Nečte samotný počet/minimum, důvěřuje bool použitelnosti; noční strop z dávkového návrhu se zde neuplatňuje. Výslovná 0 je falsy a může vést k denní záloze či None; skutečné korekce mají jiné validační meze služby. Původní blok_dne interpretuje naive jako UTC. Jakákoli chyba ve výběru či převodu spadne do catch, jednou logger.warning s exc_info=True a vrátí None; např. chybějící klíč bloku přeruší try dříve než denní záloha. Logger byl v nové fixture výslovný RAM collector, ne provozní log. Bez DB/sítě/zápisu, změny odhadu, retry/souběhu; main přebírá stejný odhad jako ISF sekce a čas z eventu, nikoli průměr starých denních snapshotů. Kódem již překonaný komentář o starém fallbacku se nepřebírá. Původní datové třídy, konstruktor _uroven a blokové mapování byly vykonané jako staré závislosti v 74 společných případech, ne nově počítané karty služby.

**Souvislosti:** [Phantom karta a meze](../../technika/report-phantom-jidla.md), [ISF/AUC přenos a jednotky](../../technika/report-isf-auc.md), [metodika ISF](../../medicina/isf.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-phantom-isf-20261023).

<a id="symbol-8b05c04cf68a4537"></a>
### `denni_auc_jidel_b245`

**ID:** `SYMBOL-8b05c04cf68a4537` · **Umístění:** `backend/routers/export_report.py:6587`

```python
denni_auc_jidel_b245(rows) -> dict
```

Sečte dodané plochy odezvy jídel po místních kalendářních dnech, aby navazující reportové srovnání používalo stejné datum jako denní dávky a wellness (CALC-REPORT-DAILY-MEAL-AUC).

**Vstupy, výsledek, účinky a meze:** Vstup jsou dvojice (auc_value,timestamp_jidla); u MealResponse jde o AUC v mmol/L·min z odděleného původního producenta. None v kterékoli položce přeskočí; hodnotu převede float a přičte pod str(to_local(ts).date()). Vrací novou mapu ISOden→součet v původních jednotkách; prázdno {}, známá 0 zůstává. Žádné zaokrouhlení/dělení počtem jídel, ořez/normalizace, vlastní období, čistota/kvalita/pokrytí či deduplikace: opakovaný řádek se přičte opakovaně a záporný přímý vstup sám neodmítne. Main před tím vybírá čisté nesmazané odezvy/jídla účtu v [period_from,period_to) podle času jídla; tato query nebyla zde vykonána. Další IR poměr/minima skupin vznikají až ve volajícím, helper je nevytváří. Pásmo čte přes původní reportový ContextVar, nejde o UTC datum. Bez IO/mutace/retry/souběhu; chybný float/čas propaguje ValueError/TypeError. Kontroly lokální půlnoci, zimního času, obou opakovaných podzimních hodin, neznámých/nuly/duplicit a raw součtu patří do 74 společných případů.

**Souvislosti:** [Phantom karta a meze](../../technika/report-phantom-jidla.md), [ISF/AUC přenos a jednotky](../../technika/report-isf-auc.md), [metodika ISF](../../medicina/isf.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-phantom-isf-20261023).

<a id="symbol-138e4eab4fb94e88"></a>
### `isf_z_odhadu_b243`

**ID:** `SYMBOL-138e4eab4fb94e88` · **Umístění:** `backend/routers/export_report.py:6609`

```python
isf_z_odhadu_b243(odhad) -> tuple
```

Převádí jediný aktuální odhad čistých korekcí na kompatibilní reportová pole isf_estimates a isf_timeline. Neodhaduje ISF znovu a nesčítá staré denní snímky (CALC-REPORT-ISF-BRIDGES).

**Vstupy, výsledek, účinky a meze:** Vstup IsfOdhad nebo None; původní isf_service dodá minima 5 blok /10 den a místní blokové hodiny. None vrátí prázdné estimates/by_block, overall/count None, stav nepodarilo_se a zdroj isf_service, nikoli 0 nebo starou náhradu. Jinak projde pevně noc/rano/odpoledne/vecer; blok se známým isf non-None vypíše i při pouzitelny=False, confidence low (true → high), samples int(count or 0), hodnota na 2 desetiny, raw rozsah pokud je známý, jinak [None,None]. Blok bez čísla se vynechá. Den se známým isf také vypíše bez podmínky použitelnosti, overall na 2 desetiny, počet denních korekcí nebo 0. Stav ok znamená existuje libovolný blokový nebo denní údaj včetně 0, nikoli splněné minimum/použitelnost; jinak malo_korekci. Nekontroluje shodu počtu/bool použitelnosti, rozsahů nebo finite hodnot. Žádný IO/mutace/záloha/retry; vadný ne-None objekt může vyvolat AttributeError/ValueError bez lokálního catch. Main odhad načítá k period_to s vlastním ošetřením chyby; JSON používá tato pole, HTML má ještě samostatný adv.isf_odhad override z artifact builderu, proto tento serializer sám není důkaz finálního HTML. Původní datové třídy a _uroven byly v 74 společných případech skutečné dependency, ne fake klinické počty; minimum softwarem není klinické převzetí.

**Souvislosti:** [Phantom karta a meze](../../technika/report-phantom-jidla.md), [ISF/AUC přenos a jednotky](../../technika/report-isf-auc.md), [metodika ISF](../../medicina/isf.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-phantom-isf-20261023).

