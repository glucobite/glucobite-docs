# Wellness: dvě vlastní výpočtové karty

[Medicínské výpočty](README.md) · [Jak číst report](../uzivatel/report-a-sdileni.md) · [Úplný datový průchod a meze](../technika/report-wellness.md) · [Pět implementačních definic](../reference/backend/report-wellness.md)

Tyto karty popisují **experimentální kompozitní ukazatele GlucoBite**. Přesná reprodukce kódu neprokazuje jejich klinickou použitelnost ani vhodnost konkrétních vah pro určitou populaci. V této práci není doložena klinická validace ani odborné převzetí těchto skóre. Výsledek není návrhem změny léčby.

<a id="calc-report-wellness-period"></a>
## CALC-REPORT-WELLNESS-PERIOD — souhrnné skóre za období

**Účel a stav:** aktivní vlastní experimentální souhrn v reportu. Zobrazené číslo má neutrální podobu a interní štítek; staré slovní verdikty nejsou současným výkladem v HTML. Nejde o průměr denních wellness čísel.

**Implementace a použití:** `export_report._calc_gbite_wellness`, vnitřní `_status` a `_contrib`, minimum `wellness_min_measured_days`; hlavní builder plní `advanced.gbite_wellness`, renderer jej čte do souhrnného boxu. [Signatury, parametry a přesná umístění](../reference/backend/report-wellness.md). Platnost vychází z aktuálního zdrojového snímku a [evidence vydání](../zmeny/vydani.md); izolovaný běh není nové potvrzení nasazení.

**Vstupy a předzpracování:** mezinárodní TIR v procentech, počet dnů období a změřených dnů, začátky již detekovaných hypo epizod, procento časového pokrytí, počet CGM bodů, stav Oura a agregované readiness/sleep score v bodech 0–100 a HRV trend. Glykémie, z níž vznikají pásma a epizody, má jednotku mmol/L. Helper sám data nenačítá, neověřuje jejich čerstvost a není jejich schémovým validátorem. [Výběr CGM](../technika/report-cgm-vyber-a-pokryti.md) a [epizody](epizody.md) mají samostatné kontrakty.

TIR hlavní volání bere při více než jednom bodu z pevného pásma 3,9–10,0 mmol/L. Dny bez hypo jsou z předaného počtu `quality.valid_days`, nikoli z počtu dnů s alespoň 70 % pokrytí. Od počtu změřených dnů se odečte počet různých štítků dnů začátku epizod, nejméně do nuly. Přesah epizody přes půlnoc sám další den neodečte. Duplicitní začátek ve stejném formátu dne má jediný příspěvek; konzistenci formátu musí zajistit producent.

**Výpočet:** normalizace složek je TIR `min(TIR/70,1)`, bez hypo `dny_bez_začátku_hypo/změřené_dny`, readiness/100, sleep score/100 a HRV 1 při stoupání, 0,8 při stabilitě a 0,4 při klesání. Původní váhy jsou 30, 20, 20, 15 a 15. Nedostupné Oura hodnoty se vynechají. Pro dostupné složky se spočítá:

`skóre = clamp(round(100 × Σ(normalizace × váha) / Σ(dostupné_váhy)), 0, 100)`.

Příspěvky v rozpisu jsou `round(normalizace × původní_váha)` a nejsou samy přeškálované na 100. Parametry a váhy jsou pevná pravidla této implementace; helper nedostává uživatelské nastavení jejich vah. Python používá zaokrouhlení půlek k sudému celému číslu.

**Brány a jejich pořadí:** předaný počet CGM bodů nejvýše nula vyvolá časný `no_cgm`. Komponenty jinak vzniknou před závěrečnou bránou. Při předaném pokrytí se číslo vydá jen při pokrytí alespoň 70 % a při předaném počtu změřených dnů alespoň `ceil(0,7 × dny_období)`, nejméně 1. Za 14 dnů je minimum 10, za 30 dnů 21. Při odmítnutí zůstanou rozpisy v JSON, ale `score=0/unavailable=true/low_coverage` není výsledná nula. `coverage=None` vypne obě závěrečné brány; hlavní volání jej běžně předává.

**Výstup a hraniční stavy:** celé body 0–100, dostupnost, důvod, komponenty a metadata sestavy. Bez prstenu mohou glykemické složky představovat úplnou sestavu, při připojeném prstenu bez některých hodnot je sestava neúplná. Čísla různých sestav nejsou vzájemně srovnatelná; také změna sestavy téhož člověka může změnit číslo. Chybějící wearable hodnota není nula. Při `measured_days=0` je složka „bez hypo“ neznámá. Přímé `tir=None` má v helperu kompatibilní náhradu normalizací 0,5, zatímco známé TIR 0 má nula bodů; hlavní volání dodává číselný TIR. Přímý nesoulad stavu Oura a dodané hodnoty se neodmítá.

**Příklad s mezikroky:** TIR 70 %, žádný den se začátkem hypo a sestava bez Oury: 30 + 20 = 50 bodů ze známého maxima 50; výsledkem je 100. Pokud se přidá readiness 50, přibude 10 bodů z maxima 20: 60/70 × 100 = 85,714…, tedy 86. Nezměněné CGM samo nezaručuje nezměněné skóre po změně zdrojů.

**Omezení a známý nesoulad:** nezávislá nejistota tohoto kompozitního skóre se nepočítá. Výsledek neprokazuje příčinu obtíží, skutečnou přítomnost/nošení zařízení ani bezpečí nepozorovaných dnů. Platná nula se v aktuálním rendereru skryje kvůli podmínce `score>0` (FIND-D3-655). Absence boxu proto není spolehlivý údaj o datové dostupnosti.

**Podklady, populace a ověření:** uvedené váhy, normalizace, sestava a brány jsou pravidla aplikace doložená implementací; z obecného zdroje k TIR nevyplývá validita celé kompozice ani všech jejích vah. Konkrétní populace klinické validace není touto evidencí doložena. Testovány byly syntetické hodnoty, nikoli záznamy osob. [82 společných izolovaných případů a rozsah důkazu](../vyvoj/overeni-dokumentace.md#overeni-report-wellness-20261023) pokrývají obě karty dohromady; nejde o 82 případů na každou kartu. Skutečné UI, telefon, celý report a klinické převzetí se nově neověřovaly.

<a id="calc-report-wellness-daily"></a>
## CALC-REPORT-WELLNESS-DAILY — denní skóre a označené dny

**Účel a stav:** aktivní vlastní experimentální podklad denního grafu a skupin pro průzkumné porovnání inzulinu. `is_red_flag` je samostatný popisný příznak; není synonymem skóre pod 60 ani alarmovou detekcí hypoglykémie.

**Implementace:** `export_report.calc_wellness_scores`, dvě omezené query na CGM a Garmin, původní `glucose_band_percentages` a `_calculate_cgm_coverage`; navazují `wellness_scores`, počty označených dnů, rozdělení `good_days/bad_days` a renderer. [Celý postup](../technika/report-wellness.md).

**Vstupy a předzpracování:** ID účtu, session a časové hranice. Začátek se sníží na místní půlnoc; konec zůstane pravým otevřeným okrajem. Dynamický CGM výběr předpokládá nastavený reportový kontext. Po načtení se hodnoty dělí podle místního data. Den bez CGM se vynechá. TIR a podíl nízkých hodnot jsou podíly **bodů**, bez časových vah; pokrytí se ale počítá z časů. Garmin hodnoty mají vlastní bodové škály; denní průměr vynechá `None` a zahrne skutečnou nulu. Není zde samostatný limit stáří každého denního vstupu ani potvrzení nošení zařízení.

**Matematika a parametry:** pevné body `T=min(40,TIR/70×40)`, `H=max(0,30−TBR×7,5)`, `B=min(20,průměr_BB/100×20)`, `S=max(0,10−průměr_stresu/10)`. TIR je podíl bodů včetně hranic 3,9 a 10,0 mmol/L, TBR podíl pod 3,9 mmol/L. Neznámé B/S se vynechají. Výsledek je `round(100×(T+H+dostupné_B+S)/max_points)`, kde maximum je 70/80/90/100 podle přítomnosti složek. Závěrečný clamp chybí; funkce předpokládá vstupy v doméně. Pokrytí již zaokrouhlené na jedno desetinné místo musí dosáhnout 70 %; jinak je `score=null`.

**Výstup, označení a návaznost:** vyhodnocený den se označí při `TIR<50` nebo `TBR>5` nebo dostupném průměru `BB<25`. Nevyhodnocený den se označí jen při přítomnosti bodu pod 3,0 mmol/L. Podmínka není potvrzením délky epizody; u vyhodnoceného dne tento ojedinělý bod sám nenahrazuje tři procentní/BB podmínky. Pro navazující rozdělení dnů platí skóre alespoň 60 proti méně než 60, `null` nejde do žádné skupiny.

**Příklady:** plně pokrytý den s TIR 100 %, bez nízkých bodů a BB 20 bez stresu: T=40, H=30, B=4, dostupné maximum 90, skóre `round(74/90×100)=82`, ale den je označen kvůli BB pod 25. Den s TIR 50 %, TBR 5 %, BB 25 a stresem 100 má T≈28,571, H=0, B=5, S=0 a maximum 100; výsledkem je 34 a označení je nepravdivé. Rovnost 50/5/25 nesplňuje ostré podmínky.

**Hraniční stavy a rizika:** při různé hustotě měření se bodové podíly mohou lišit od časově vážených souhrnů. Řídký den není nulové skóre. Při částečném konci se brána poměřuje s celým dnem. Současná denní cesta také používá jmenovatel 24 hodin i na DST: původní jarní 23hodinový den s 966 minutami podpory má skutečných 70 %, ale denní wellness vyhlásí 67,1 % a nevyhodnotí se. Podzimní 25hodinový den s 1 008 minutami podpory má skutečných 67,2 %, ale denní wellness ukáže 70,0 % a vyhodnotí se. Jiný `_dny_s_daty` nad stejnými časy rozhodne opačně. To je FIND-D3-656, bez opravy aplikace.

**Podklady, populace, nejistota a ověření:** všechny váhy, red podmínky a dělení 60 jsou zde popsaná vlastní pravidla; neplyne z nich ověřená klinická škála či diagnostický práh pro populaci. Statistický interval nejistoty skóre se nevydává. Software a aritmetika byly ověřené izolovaně v rámci stejných 82 případů; query filtry také na syntetických UTC datech v SQLite v paměti s explicitním časovým nosičem. PostgreSQL, celý report, skutečný účet, telefon, nasazení a klinická vhodnost tím potvrzené nejsou. Současné formule a prezentace mají přednost před historickými komentáři o neutrálních náhradách wearable hodnot, barevných verdiktech či totožné DST bráně.
