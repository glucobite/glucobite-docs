# Reference jídelních oken, nočních souhrnů a souběhu dávek

[Reference](../README.md) · [Modulový kontext a čtyři výpočtové karty](../../technika/report-jidlo-noc-stacking.md) · [Zobrazení stackingu](../../medicina/report-souvislosti.md)

Šest definic: tři producenti, diagnostický formátovač a dva řadicí callbacky. Výklad zachovává odlišná noční okna, datové větve a jmenovatele. Předchozí epizodové jádro a prezentační karta stackingu nejsou nové duplicitní karty.

## Modul `backend/routers/export_report.py`

<a id="symbol-47f99d03f88588f6"></a>
### `_calc_eating_window`

**ID:** `SYMBOL-47f99d03f88588f6` · **Umístění:** `backend/routers/export_report.py:5006`

```python
_calc_eating_window(meal_times: list, cgm_rows: list, rapid_doses: list | None=None) -> dict
```

Shrne zaznamenané časy jídel, různá jídelní okna a dvě odlišné noční analýzy. Neurčuje skutečný úplný jídelní režim ani příčinu noční glykémie.

**Vstupy, výsledek, účinky a meze:** Vstupy jsou meal_times, cgm_rows a volitelné rapid_doses. Časy jídel převádí do reportové zóny a z minut tvoří desetinné hodiny; naivní čas pro tuto část bere jako UTC. Bez jídel vrátí jen days_with_data=0. Pro každý zaznamenaný den vezme první a poslední čas. Průměr prvního používá pouze první čas před 12:00, průměr posledního pouze poslední po 11:00; průměr délky okna dny splňující obě podmínky. Jediné jídlo v 11:30 tak může dát nulové okno. Průměry posledního času pracovních/víkendových dnů naproti tomu používají všechny zaznamenané dny. Pozdní je poslední jídlo po 19, early počet je do 17 včetně; aktuální UI ale cílové okno čte z profilu.

Podíl nocí po pozdním jídle bere [22:00,04:00) a nejméně tři body. Současné pole _d86 používá průměr nad 10 nebo maximum nad 11 mmol/L; staré pole s průměrem nad 9 zůstává pro kompatibilitu. Jmenovatelem jsou pouze pozdní dny se třemi nočními body, nikoli všechny pozdní dny.

Korelace používá jiné okno: [22:00,06:00] včetně obou krajů. Vyřadí poslední čas nejvýše 11, pro noc potřebuje tři body. Noční rapid bez jídla v ±30 minutách vytváří dvouhodinové vyloučení včetně obou krajů. Clean páry použije jen při alespoň pěti takových nocích; jinak se vrátí ke všem raw párům. Pearson potřebuje pět párů, nulový rozptyl vrací None, r zaokrouhlí na dvě místa. Skupinové noční průměry berou tentýž vybraný podklad, poslední jídlo před 18 proti od 18 a nejméně dva páry. Návrat neobsahuje příznak, který podklad byl zvolen. Aktuální HTML při fallbacku přesto může tvrdit vyloučení korekcí, FIND-D3-661.

CGM řeže bisectem při seřazených časech, jinak použije lineární fallback. Vstupy nemění, neukládá a nemá cache; data jsou bodová bez vlastní brány pokrytí. S debug příznakem loguje modelové podklady přes _hhmm; při chybějícím avg_first může jeho číselný formát vyvolat TypeError. Další typové chyby, například naivní jídla proti aware dávkám při pozdějším porovnání původních meal_times, se šíří. Tato reprodukce nečetla skutečné logy ani nastavení prostředí.

**Souvislosti:** [Čtyři výpočtové karty a časy](../../technika/report-jidlo-noc-stacking.md), [epizody a L2](../../technika/report-epizody-zotaveni-frekvence.md), [zobrazení a jmenovatel stackingu](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-jidlo-noc-stacking-20261023).

<a id="symbol-51a44476d36fd400"></a>
### `_calc_eating_window._hhmm`

**ID:** `SYMBOL-51a44476d36fd400` · **Umístění:** `backend/routers/export_report.py:5141`

```python
_hhmm(h)
```

Formátuje desetinnou hodinu pro volitelný diagnostický log jídelního okna. Není hlavním prezentačním formátovačem reportu.

**Vstupy, výsledek, účinky a meze:** Vstup h je desetinná hodina nebo None. None vrátí pomlčku, jinak formátuje int(h) a int((h % 1) ×60) na dvě číslice. Minuty usekne, nezaokrouhluje; plovoucí aritmetika tedy může ovlivnit krajní minutu. Nemá validaci rozsahu, IO ani stav. Rodič jej volá jen ve větvi _REPORT_DEBUG_LOGS; v nové sadě byl příznak i logger výslovný paměťový nosič. Další formát avg_first:.2f v téže větvi samostatně nepřijímá None.

**Souvislosti:** [Čtyři výpočtové karty a časy](../../technika/report-jidlo-noc-stacking.md), [epizody a L2](../../technika/report-epizody-zotaveni-frekvence.md), [zobrazení a jmenovatel stackingu](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-jidlo-noc-stacking-20261023).

<a id="symbol-137690a1cdc312a7"></a>
### `_calc_night_safety`

**ID:** `SYMBOL-137690a1cdc312a7` · **Umístění:** `backend/routers/export_report.py:5287`

```python
_calc_night_safety(cgm_rows, rapid_doses, okno: tuple=denni_okna.NOC, hypo_events: list | None=None, udalosti_l2: list | None=None) -> dict
```

Sestaví souhrn již detekovaných epizod pro konkrétní denní okno a připojí minimum CGM a blízké rapid dávky. Neprokazuje bezpečí nepozorovaného času.

**Vstupy, výsledek, účinky a meze:** Vstupy jsou cgm_rows, rapid_doses, okno (výchozí NOC 00–06 bez pravého okraje) a volitelné hypo_events/udalosti_l2. Hlavní caller předává dříve vypočtené seznamy pro noc a samostatný pozdní večer 22–24. Vybere CGM podle místní hodiny; bez těchto bodů vrátí min_cgm=None a nulové počty i při dodaných epizodách. Minimum se zaokrouhlí na jednu desetinu.

None u rodičovských epizod spustí detect_hypo_events nad celou časově seřazenou řadou. None u L2 spustí nezávislý detektor nad celou předanou řadou. Prázdný seznam znamená známý prázdný podklad a detekci vynechá. Do okna patří epizody podle startovní hour, nikoli každý překryv. Hypo_l2 je počet nezávislých L2 událostí, ne počet rodičovských epizod s nízkým nadirem. Pres_pulnoc se počítá ze startovně zařazených rodičovských událostí. Max délku zaokrouhlí na celé minuty, při hodnotě nad 240 navíc zkusí strukturované varování.

Post_late_bolus_hypo počítá epizody s alespoň jednou dodanou rapid dávkou 1–3 hodiny před startem včetně krajů; dávce nevyžaduje vlastní pozdněvečerní hodinu a epizodu nezapočte za dvě dávky dvakrát. Rozdíl naive/aware vyvolávající TypeError u konkrétní dávky přeskočí. Funkce neukládá, necommituje a nevyhodnocuje dávku; jiné chyby se šíří. Nová sada používala již spočtené seznamy a v jednom fallback testu explicitní paměťové detektory. Původní epizodové jádro ani SciPy se zde znovu nevykonávaly.

**Souvislosti:** [Čtyři výpočtové karty a časy](../../technika/report-jidlo-noc-stacking.md), [epizody a L2](../../technika/report-epizody-zotaveni-frekvence.md), [zobrazení a jmenovatel stackingu](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-jidlo-noc-stacking-20261023).

<a id="symbol-085679ea5d9c2522"></a>
### `_calc_night_safety.lambda#1`

**ID:** `SYMBOL-085679ea5d9c2522` · **Umístění:** `backend/routers/export_report.py:5319`

```python
lambda r
```

Vybere čas měření jako klíč pro seřazení celé CGM řady před volitelnou náhradní detekcí epizod.

**Vstupy, výsledek, účinky a meze:** Vstup r je CGM objekt, návrat r.timestamp. Callback nic nepřevádí ani nemutuje, pořadí vytvoří sorted v rodiči. Použije se jen pokud rodič nedostal hypo_events. Chybějící timestamp vyvolá AttributeError, vzájemně neporovnatelné časy mohou způsobit chybu řazení. Nový fallback test ověřil seřazení s výslovným náhradním detektorem, nikoli nový běh skutečného detekčního jádra.

**Souvislosti:** [Čtyři výpočtové karty a časy](../../technika/report-jidlo-noc-stacking.md), [epizody a L2](../../technika/report-epizody-zotaveni-frekvence.md), [zobrazení a jmenovatel stackingu](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-jidlo-noc-stacking-20261023).

<a id="symbol-43065d9679159d58"></a>
### `_calc_stacking_stats`

**ID:** `SYMBOL-43065d9679159d58` · **Umístění:** `backend/routers/export_report.py:5357`

```python
_calc_stacking_stats(user_id: int, db, rapid_doses: list, avg_daily_rapid_tdd: float=0.0) -> dict
```

Spočítá podíl rapid dávek podaných při známém IOB nad dynamickým prahem. Odděluje neznámý IOB a zachovává širší souhrn než zobrazený seznam událostí.

**Vstupy, výsledek, účinky a meze:** Async vstupy jsou user_id, db, rapid_doses a avg_daily_rapid_tdd v U/den. Práh je max(1,5 U,0,1×průměrná rapid TDD). Threshold_method je dynamic_10pct_tdd jen při raw desetině striktně nad 1,5. Threshold_used se vypisuje na dvě desetinná místa. Bez dávek vrátí prázdný souhrn a neprovede query.

Pro každou dávku vyhledá poslední IOB z [čas dávky−20 min, čas dávky−1 min], oba kraje včetně, podle timestamp DESC LIMIT1 a účtu. None je neznámý IOB; nula známá. Známý IOB nejprve zaokrouhlí na dvě místa a až pak porovná striktně s raw prahem. Combined_iob je round(zaokrouhlený IOB + skutečná dodaná amount,2), zatímco dose_u se vypíše na jednu desetinu. Událost nese původní datetime, ISO a místní formátovaný čas.

Procento je počet událostí / dávky se známým IOB ×100 na jednu desetinu. Neznámé dávky nejsou ve jmenovateli. Pokud není známý IOB u žádné, has_data=False s počtem neznámých; při alespoň jednom známém je True i při nulovém počtu událostí. Průměr IOB a maximum kombinace jsou ze všech nalezených událostí. Detaily se řadí chronologicky podle datetime a vrací se prvních, tedy nejstarších dvacet. Souhrnná maxima nemusejí být v tomto výřezu vidět.

Minimum dvaceti známých dávek je samostatná již popsaná prezentační brána, ne podmínka tohoto datového procenta. Funkce nemění vstupní dávky, nic neukládá/commituje a nemá cache. Query a typové chyby se šíří. Nově se query pouze kompilovaly, IOB hodnoty byly výslovné paměťové odpovědi; nešlo o skutečné časové načtení DB či přepočet účinku inzulinu.

**Souvislosti:** [Čtyři výpočtové karty a časy](../../technika/report-jidlo-noc-stacking.md), [epizody a L2](../../technika/report-epizody-zotaveni-frekvence.md), [zobrazení a jmenovatel stackingu](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-jidlo-noc-stacking-20261023).

<a id="symbol-6ebe303fcae19ea0"></a>
### `_calc_stacking_stats.lambda#1`

**ID:** `SYMBOL-6ebe303fcae19ea0` · **Umístění:** `backend/routers/export_report.py:5420`

```python
lambda x
```

Uspořádá nalezené události chronologicky podle původního datetime, aby pořadí nezáviselo na zápisu ISO offsetu.

**Vstupy, výsledek, účinky a meze:** Vstup x je slovník události, návrat x[timestamp_dt]. Sorted vytvoří nový seznam a rodič z něj vybere prvních dvacet. Neřadí podle formátovaného místního času ani ISO řetězce a nepřepočítává IOB. Chybějící klíč vyvolá KeyError, směs neporovnatelných naive/aware časů může vyvolat TypeError. Bez vlastních vedlejších účinků či IO.

**Souvislosti:** [Čtyři výpočtové karty a časy](../../technika/report-jidlo-noc-stacking.md), [epizody a L2](../../technika/report-epizody-zotaveni-frekvence.md), [zobrazení a jmenovatel stackingu](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-jidlo-noc-stacking-20261023).

