# Model B: audit nízkých glykémií a průzkumné varianty

[Model B](model-b-kontrakt.md) · [Makroživiny](model-b-makroziviny.md) · [Model C a label](model-c-kontrakt.md) · [Reference](../reference/backend/model-b-explorace.md)

ID: `CALC-MODEL-B-SAFETY-V2`. Celé moduly `backend/services/model_b_safety_audit.py` a `backend/services/model_b_v2_analysis.py`, podle [snímku V1](../zmeny/vydani.md). První zjišťuje pozorované nízké úseky a souvislost s minulými bolusy. Druhý porovnává alternativní časová okna nebo pravidla rušivých událostí. **Nemění zmrazený hlavní kontrakt B a neposkytuje nové uživatelské dávkové doporučení.**

Rušivou událostí se zde myslí další zaznamenané jídlo nebo bolus, který může ovlivnit sledovaný výsledek po původním jídle. Neznamená to chybu pacienta. Zkrácený průzkumný výsledek odpovídá jiné otázce než původní čtyřhodinový výsledek, a nesmí jej v reportu tiše nahradit.

## Jak bezpečnostní audit hledá nízké úseky

Vstupem je stejně dlouhá posloupnost časů a hodnot mmol/l. Python datetime musí mít časové pásmo a převede se na UTC; NumPy datetime64 se chápe jako nanosekundová časová osa a převádí se do UTC bez původní informace o pásmu. Prázdný vstup je platný prázdný audit. Nestejná délka, bezpásmový datetime nebo sestupné pořadí platných časů vyvolají chybu.

Před výpočtem se odstraní nekonečné hodnoty, NaN a NumPy NaT. Platné záznamy musí již být časově seřazené; stejné časy se nededuplikují. Výchozí práh je ostře pod 3,0 mmol/l, minimální délka 15 min a největší mezera mezi sousedními body 10 min. Modul nevytváří interpolaci ani nepřidává čas do dalšího normálního bodu.

Souvislá řada se přeruší přechodem mezi hodnotou pod prahem a hodnotou na prahu či nad ním nebo mezerou >10 min. Délka je čas posledního nízkého bodu minus čas prvního. První nebo poslední bod celého záznamu a mezera >10 min vytvářejí příznak oříznuté hranice. Každý úsek obsahuje začátek, konec, délku, minimum, počet bodů, mezery před/po a oba hraniční příznaky.

Výstup má tři seznamy:

| Seznam | Význam |
|---|---|
| confirmed | Nízká řada trvá alespoň 15 min. Může současně mít oříznutou hranici. |
| short_fragments | Všechny kratší nízké řady. |
| ambiguous_short_fragments | Podmnožina krátkých řad s oříznutím alespoň na jedné straně. Chybějící okolí neumožňuje spolehlivě určit skutečné trvání. |

Krátký úsek obklopený blízkými normálními body není nejasný fragment. Naproti tomu potvrzený úsek při hranici dat se nepřesouvá do nejasných jen kvůli oříznutí: již pozorovaná délka pod prahem stačila.

Odstranění NaN před výpočtem může spojit nízké body přes chybějící hodnotu, pokud výsledná mezera nepřekročí 10 min. Příklad v minutách 0, 5, 10, 15 s hodnotami 2,9; NaN; 2,9; 2,9 vytvoří potvrzený úsek od 0 do 15. Naproti tomu mezera 15 min vytvoří oddělené fragmenty. Jde o skutečné pořadí filtrů implementace, nikoli o pravidlo „každá chybějící hodnota okamžitě ukončí epizodu“.

## Zpětná rekonstrukce bolusového IOB

`causal_iob_from_boluses` přijímá časy, jednotky a okamžik hodnocení. Vyžaduje stejné délky a časová pásma. Sčítá konečné kladné dávky ostře uvnitř `(hodnocení−300 min; hodnocení)`, jejichž věk je menší než DIA zvoleného inzulinového podtypu. Dávka přesně při hodnocení i přesně na levé hraně se vynechá. Každý příspěvek je dávka krát [biexponenciální zbývající podíl](iob.md); součet se zaokrouhluje na šest míst.

Jde o **fyzickou rekonstrukci minulých bolusů**. Vstup neobsahuje available_at ani důkaz úplnosti inzulinového pokrytí, proto funkce nedokládá, že všechna data byla známa online nebo že nechybí další dávka. Nezahrnuje bazál. Po změně B7 z 2. října 2026 zůstává výzkumný modul výslovně na globálních parametrech podtypů, nikoli na novém individuálním nastavení uživatele. To chrání význam již definovaných výzkumných příznaků.

Samostatné `has_prior_bolus` odpovídá jen na existenci časové značky v intervalu `[hodnocení−240 min; hodnocení)`. Levá hrana je zde na rozdíl od IOB **včetně**, částku funkce vůbec nedostává. Výsledek proto neprokazuje kladný ani aktivní inzulin. Konstanty 0,1 U a citlivostní 0,5 U vymezují plánované hodnocení aktivního IOB ve vyšším auditu; samotná existence minulého času tyto prahy nevyhodnocuje.

## Sběr rušivých událostí pro v2

Jídlo se počítá, pokud je ostře po původním jídle a nejpozději na konci sledování. Bolus se počítá, pokud má delivery_kind `bolus`, je ostře po původní dávce a nejpozději na konci. Dostupnost nahrání, částku, smazání ani další příznaky tento sběrač sám nekontroluje; očekává již zpracovaný `PublicSubject` a seznam jídel.

Události se řadí časem, potom druhem a množstvím, kde chybějící množství jídel dostane pro řazení −1. Duplicitní časy jídel se neslučují. Varianty nejprve seberou události do původního konce +240 min, takže ve výsledné kartě zůstávají i ty, které leží až za zkráceným oknem. To umožňuje auditovat, jak zkrácení změnilo výběr epizod.

## Šest variant a jejich přijetí

Každá varianta stále volá původní `evaluate_observed_episode`. Nezpůsobilá epizoda se nepřijme ani při vynucené průzkumné výjimce. Způsobilost zahrnuje původní kontroly vstupu, dostupnosti příznaků, IOB a pokrytí outcome; „přijatelná pro průzkum“ je další oddělený příznak.

| Varianta | Okno a přesné pravidlo |
|---|---|
| `frozen_60_240` | Původní konfigurace. Přijme způsobilou čistou pozorovací trojici. Název vyjadřuje výchozí konfiguraci; helper nezakazuje volajícímu předat jinou base_config. |
| `short_60_120` | Změní konec outcome na +120 min; začátek ponechá podle base_config, obvykle +60. Vyžaduje čistotu v tomto novém okně. |
| `short_60_180` | Stejně s koncem +180 min. |
| `segmented_first_confounder_min60` | Ukončí okno v první rušivé události, nejpozději +240. Od začátku outcome musí zbývat alespoň 60 min; pak přijme způsobilou epizodu i s událostí přesně na koncové hraně. |
| `confounder_adjustment_feature_60_120` | Konec +120, povolená rušivá událost a vždy future_information_feature=True. Retrospektivní úprava, nikoli dostupný příznak v čase dávky. |
| `grace_tail30_small_bolus1u` | Původní okno. Každé další jídlo musí být ostře po +210 min; každý další bolus také ostře po +210 a nejvýše 1 U. Všechny události musí vyhovět. |

Segmentace zahrnuje CGM bod **přesně v okamžiku** dalšího jídla nebo dávky. Kód jej považuje za bod před jejich účinkem a zachovává tím reálné pokrytí koncového bodu. Neodečítá mikrosekundu. Například další jídlo v +120 dává přesně 60minutové okno +60 až +120; segment se přijme, ačkoli vnitřní epizoda nadále správně uvádí koncový confounder. Další jídlo v +119 vede na `segment_below_minimum_60m`. Tato brzká větev vrací původní epizodu a samostatně délku možného segmentu, ne nový kratší outcome.

Grace v +210 událost ještě nepovolí, v +211 již může. Pro další jídlo nemá mez sacharidů ani velikosti; pro bolus má pouze horní mez ≤1 U a nepřidává novou kontrolu kladnosti. Tyto výjimky jsou projektové průzkumné volby. Přijetí grace neznamená, že výsledek nebyl dalším jídlem ovlivněn.

Retrospektivní varianta smí přijmout epizodu s dalším jídlem například v +90 min, pokud ostatní kontraktové podmínky platí. Výslovné future_information_feature zabraňuje interpretaci jako čistého online prediktoru. V reportu se tento počet uvádí samostatně a nelze jej sloučit s počtem epizod bez budoucích informací.

## Souhrny, nezávislost a korelace

`summarize_variant` rozlišuje kandidáty, měřitelné epizody a průzkumně přijaté epizody. Pro přijaté uvádí počet budoucích příznaků, přítomnost libovolné rušivé události v původním okně, L1/L2 a prudké změny. Počet propojených časových bloků počítá společná funkce B z [kontraktu](model-b-kontrakt.md), takže mnoho překrývajících se jídel nemusí znamenat mnoho nezávislých příkladů.

Procenta jsou počet událostí / počet přijatých ×100 a při prázdném jmenovateli **0**. Nulu v prázdném souboru je tedy nutné číst spolu s počtem; není důkazem nulového rizika. Příznak události se počítá přes `is True`, nikoli libovolnou pravdivou hodnotu. Souhrn TIR a délky uvádí počet konečných hodnot, minimum, medián, aritmetický průměr a maximum; bez hodnot jsou statistiky None. Čísla se zaokrouhlují na čtyři místa a důvody přijetí/vyřazení se počítají pro všechny kandidáty.

Korelační helper vrací počet vstupních párů, Pearsonovo r a Spearmanovo rho. Pearson potřebuje stejně dlouhé řady alespoň tří prvků a kladný rozptyl obou; jinak vrací None. Spearman je Pearson aplikovaný na pořadí, při shodách používá průměrné pořadí. Například 2, 2, 4 dostanou 1,5; 1,5; 3. Vnější `correlation` při různých délkách vyvolá ValueError.

Korelace **nefiltruje NaN ani nekonečno**, na rozdíl od souhrnu hodnot. Počet n tedy není automaticky počet platných párů a r může být NaN. Nevrací interval nejistoty, p-hodnotu ani korekci opakovaných pozorování jedné osoby. Souvislost mezi dvěma poli také sama neukazuje příčinný vliv jídla nebo dávky.

## Ověření a platnost

Tyto moduly a nutriční odhad prošly společně 100 syntetickými kontrolami. Pro v2 kontroly použily původní těla skutečného CGM/B kontraktu a nové umělé CGM/bolusové události. Ověřeny byly přesné hrany 15/10/120/210/240 min, rozdíl krátkého a nejasného úseku, fyzické IOB, všech šest variant, viditelnost budoucího příznaku, souhrny a korelace. Skutečná data, trénink, aplikace ani pacientský zásah se nespouštěly.

Práh L2 vychází z [uvedených klinických definic](zdroje.md); mezery, délky průzkumných oken a grace pravidla jsou rozhodnutí projektu. Aktuální label C má vlastní podmínku nového začátku po dávce. Bezpečnostní audit B, základní B outcome a label C proto nelze zaměňovat jen proto, že používají stejný práh 3,0 mmol/l.

Celý postup nad osobní a veřejnou vývojovou větví, dostupnost kontextu a tvorbu reportů popisují [tři fáze F1/F2/F3](../vyvoj/model-b-tri-faze.md).

Celý [audit L2 podpory](../vyvoj/model-b-l2-audit.md) vysvětluje samostatné surveillance epizody, předchozí inzulin, konflikty senzorů a oddělení veřejných studií.
