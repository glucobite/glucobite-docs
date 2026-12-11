# Reportová glykémie nalačno: denní mediány a chybějící IOB

[Technika](README.md) · [Reporty](reporty.md) · [Večerní párování](report-vecerni-parovani.md) · [CGM výběr a pokrytí](report-cgm-vyber-a-pokryti.md) · [Reference](../reference/backend/report-vecer-nalacno.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-vecer-nalacno-20261023)

**CALC-REPORT-FASTING-GLUCOSE.** Tato statistika vybírá záznamy v místním čase 02:00–05:00 a vytváří medián pro každý den. „Nalačno“ je název projektového datového výběru, nikoli potvrzení skutečného lačnění, správnosti bazální dávky nebo nepřítomnosti inzulinu. Přesné podmínky a známý rozpor s textem karty jsou podstatné pro jeho čtení.

## Čas, zdroj a query

`_calc_fasting_stats` dostává CGM již od hlavního výběru. Sama nově neřeší jeho zdroj, kvalitu, deduplikaci ani omezení na reportovou periodu. Z dodaných bodů vybere podle aktuálního reportového pásma **[02:00,05:00)**. Když nic nezůstane, vrátí neznámé statistiky a 0 dnů bez query.

Jinak čte dvě sady účtu: nesmazaná jídla v **[period_from,period_to)** a IOB timeline v **[period_from−15min,period_to+15min]**, u IOB oba kraje včetně a řazení podle času. Skutečné DB filtrování zde nebylo vykonáno, pouze query sestaveny a kompilovány; následující paměťová logika byla skutečná původní funkce.

Pro každý CGM bod v čase t vyřadí jídlo v **[t−2h,t)**. Přesně dvě hodiny staré jídlo se zahrne do vylučující podmínky; záznam v témže okamžiku jako CGM už není „předchozí“. Rychlé dávkové timestampy se pro případnou zálohu sloučí do setu a řadí; jejich množství se tu neposuzuje.

## Dva inzulinové režimy

Raw práh v U je:

    IOB_práh = max(0,5 U; 0,03 × průměrná_denni_TDD_U)

Porovnání používá nezaokrouhlený práh; `iob_threshold_used` jej tiskne na dvě desetiny. Například TDD 16,8 dává raw 0,504 U a publikovaných 0,50. Blízký IOB 0,503 je pod raw mezí, ačkoli zobrazená přesnost rozdíl nezachytí. Jde o přesnost výstupu, ne o nové nastavení.

Volba režimu je **globální pro celý dodaný interval**:

| Režim | Jak se zvolí | Co vyřadí konkrétní CGM bod |
|---|---|---|
| IOB | Existuje libovolný IOB řádek v původním **[period_from,period_to] včetně**, nezávisle na vzdálenosti od bodu | Nejbližší známý IOB do ±15 min je ≥raw práh |
| Dávková záloha | Takový IOB řádek neexistuje | Rychlá dávka v předchozím [t−2h,t) |

Nejbližší IOB vybírá dva sousedy indexu, při stejné vzdálenosti dřívější. Hranice 15 minut je včetně. Vybraný None se nepřeskočí ve prospěch jiného známého řádku; známá nula je skutečně nízký IOB.

**V IOB režimu chybějící blízký údaj bod ponechá a nepřejde na kontrolu rychlé dávky.** Známý nízký IOB také může dovolit bod, před kterým dávka zaznamenána je. Popis „vždy bez rychlé dávky v předchozích dvou hodinách“ proto nevystihuje oba režimy.

## FIND-D3-668 — vzdálený IOB může změnit zařazení bez znalosti blízkého IOB

Původní funkce dostala tři místní noci s CGM 6/7/8 mmol/L a dávku 30 minut před každým bodem, bez jídla. Bez IOB řádků aktivovala dávkovou zálohu a všechny body vyřadila: **0 dnů**.

Po přidání **jediného vzdáleného IOB řádku uvnitř období**, bez jakéhokoli IOB v ±15 minutách od těchto tří CGM bodů, přepnula do globálního IOB režimu. Neznámý blízký IOB všechny body ponechal: **3 dny, medián 7,0**. Dávky zůstaly stejné. Původní úzká HTML karta přesto napsala „bez jídla a rychlé dávky v předchozích 2 h“.

Také řádek přesně na period_to může globální režim přepnout, zatímco samotný IOB řádek v pozdějším patnáctiminutovém bufferu už ne. Rozhodnutí tedy neznamená, že je IOB známý u konkrétního zahrnutého CGM.

Jde o doloženou softwarovou větev a nesoulad s bezpodmínečným popisem karty. Ověření používalo syntetické řádky, nikoli skutečného pacienta či živou DB. Žádný kód se neměnil. Další posouzení má vyjasnit per-reading neznalost, případnou zálohu a přesnost výkladu; příručka z neznámého IOB nedělá známou nepřítomnost inzulinu.

## Denní souhrn a minimum

Ponechané body se seskupí podle **místního data** a pro každý den vznikne jejich medián. Počet bodů různých dnů nemění váhu dne: i den s jediným bodem má jeden denní medián. Není vlastní minimum pokrytí dne či tříhodinového okna.

Pro výstup musí zůstat alespoň **tři různé dny**. Pod minimem zůstává skutečný počet, ale medián/průměr/CV jsou None a kompatibilní stability je insufficient_data. Není to známá absence výkyvů nebo nulová glykémie.

Z denních mediánů se vypočte:

    výsledný_medián = round(median(denní_mediány), 1)
    výsledný_průměr = round(mean(denní_mediány), 1)
    SD = výběrová_standardní_odchylka(raw denních_mediánů)
    CV = round(100 × SD / již_zaokrouhlený_výsledný_průměr, 1)

Při průměru ≤0 vrací CV 0; normální fyziologickou validitu vstupu to neprokazuje. Tři denní mediány 6/7/8 dávají výsledný medián/průměr 7 a sample SD 1, tedy CV 14,3 %. Denní mediány 4,04/5,04/6,04 mají raw průměr 5,04, ale publikovaný průměr 5,0 a CV 20,0, protože dělení používá již zaokrouhlenou hodnotu.

Kompatibilní raw stability je stable pro CV<20 a variable jinak. **Současná HTML šablona tento verdikt nepoužívá**; pozdější kód jej nahradil neutrálním popisem kolísání mezi dny. Staré slovní hodnocení se proto nepřebírá jako aktuální UI. HTML zároveň ukazuje především medián; vypočtený průměr není automaticky samostatně zobrazenou hodnotou.

## Ověření a použitelnost

Prošlo 63 nových společných případů této části a [večerního párování](report-vecerni-parovani.md). Patří sem minimum, rovné váhy dnů, sample SD a pořadí rounding, oba inzulinové režimy, globální hranice, known 0/None, nearest remízy a tolerance, levý/pravý dvouhodinový kraj a původní karta. Přípravný 60/60 výsledek se nepočítá; finální 63 přidaly tři konkrétní hraniční kontroly.

Query se skutečně kompilovaly pro PostgreSQL, **žádná nebyla provedena**. Odpovědi byly explicitní paměťové řádky. Úzká původní karta měla přiznané neutrální textové/barevné nosiče, marker místo neprovedené interpretační části a jednoduchý formátovač; nebyl to celý locale či reportový renderer. Parametrická DB služba IOB neběžela, čisté původní historické třídy byly skutečné závislosti.

Projektové minimum tří dnů, okno 02–05, práh a kompatibilní CV pravidlo nejsou tímto během klinicky ověřené pro určitou populaci. Bez app/config/skutečných modelů/DB/API, skutečných účtů/dat/integrací/sítě, celého reportu/HTML/PDF, telefonu/browseru, cache/souběhu/nasazení či odborného převzetí. [Evidence a omezení](../vyvoj/overeni-dokumentace.md#overeni-report-vecer-nalacno-20261023).
