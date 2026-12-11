# Kandidáti na nezapsaná jídla v reportu

[Technika](README.md) · [Reporty](reporty.md) · [Souvislosti epizod](report-tar-souvislosti.md) · [ISF a denní AUC](report-isf-auc.md) · [Reference](../reference/backend/report-phantom-isf-auc.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-phantom-isf-20261023)

**CALC-REPORT-PHANTOM-CANDIDATES.** Detektor pro report vybírá dávky, které nejsou propojené s jídlem v deníku a splní některé CGM pravidlo. „Phantom“ je jeho interní označení. Výstup je kandidát; nedokazuje, že člověk jedl, co jedl ani proč glykémie stoupla.

Kategorie high/medium/low/low-delayed jsou názvy větví. Kód tu nepočítá pravděpodobnost, kalibraci „jistoty“ ani klinicky ověřenou přesnost. Čísla a časová okna níže jsou projektové heuristiky tohoto detektoru.

## Vstup a párování

`_detect_phantom_meals` dostává již vybrané rychlé dávky a vzestupně seřazené CGM. Sám neprovádí výběr účtu, období, typů inzulinu, prostřiků, zdroje či kvality. Požaduje atribut `meal_event_id`: pouze **None** dovolí kandidáta. Existující odkaz na jídlo jej vyřadí i při velkém vzestupu. Nulový číselný odkaz není None; chybějící atribut není automaticky nepropojená dávka.

Starý argument `meal_times` zůstává pro kompatibilitu, ale párování už nijak neřídí. Přítomnost časově blízkého jídla sama nezaručuje vyřazení, pokud dávka nemá odkaz. Není platná dřívější definice založená na absenci jídla v ±60 minutách.

Pro každý pomocný okamžik vnořený `_nearest_cgm` hledá nejbližší bod do **±7,5 minuty včetně**. Remíza připadne dřívějšímu bodu, při duplicitním čase prvnímu řádku. Vrací původní bod, ne interpolaci. Bez takového CGM kolem času dávky se dávka vynechá. Výsledek závisí na řazení a kvalitě vstupů; helper je sám neopravuje.

## Rozhodování a přesné hranice

Každá úspěšná větev vyžaduje dávku **striktně nad 5 U**. Přesně 5 neprojde. Rozdíl CGM se nejprve zaokrouhlí na dvě desetiny a až potom se porovná s hranicí. První úspěšná větev rozhodne; nižší se nevyhodnocují.

| Pořadí | Větev | Rozdíl CGM |
|---|---|---|
| 1 | high | Hodnota u dávky minus bod kolem 45 min před ní, striktně >2,5 mmol/L |
| 2 | medium | Hodnota u dávky minus bod kolem 60 min před ní, striktně >1,5 |
| 3 | low | Hodnota u dávky minus bod kolem 90 min před ní, striktně >1,0 |
| 4 | low-delayed | Podmínka pre30 níže a maximum dostupných bodů kolem +90/+135/+180 min minus hodnota u dávky **≥1,5** |

Rozdíl 2,504 se zaokrouhlí na 2,50 a high nesplní; 2,506 na 2,51 a splní. Dávka 5,01 U může kritérium splnit, ačkoli ve výsledném amount na jednu desetinu bude 5,0. Přesnost vytištěného čísla není přesností rozhodovací hranice.

Opožděná větev nejprve porovná CGM u dávky s bodem kolem 30 minut před ní. Zaokrouhlený rozdíl musí být **≤1,0**; pokles tuto podmínku také splňuje. Chybějící předchozí bod má odlišný problém popsaný níže.

Následné maximum se vybírá pouze z nejbližších bodů kolem tří určených časů. Není to maximum celé oblasti 90–180 minut. Vysoký bod například ve 110. minutě může zůstat mimo všechny tři tolerance. Naopak jediný dostupný bod za 90, 135 nebo 180 minut stačí; není vlastní brána pokrytí, souvislosti, dvou měření či potvrzeného jídla. Detektor nemá vstup IOB nebo DIA a skutečný aktivní inzulin zde nepočítá.

## FIND-D3-667 — chybějící pre30 vypadá jako stabilita

Pokud se bod před 30 minutami nenajde, kód použije pro rozdíl znovu hodnotu u dávky. Výsledkem je **0**, takže pre-podmínka automaticky projde. To neprokazuje stabilní průběh před dávkou.

Syntetický případ s dávkou 6 U, CGM 6,0 v čase dávky a 7,5 za 90 minut, **bez jakýchkoli předchozích CGM bodů**, vytvořil low-delayed kandidáta. Původní úzký HTML box přesto napsal „CGM stabilní před bolusem“. Dva body tak stačily nejen k nálezu, ale i k nedoloženému popisu stability.

Ověření vykonalo původní výpočet i příslušný původní box. U boxu byly počty a formátování výslovné paměťové nosiče a citace pouze označený marker; nevykonával se celý report ani se tím neověřovala fyziologická tvrzení. Aplikace zůstala nezměněná. Příručka proto odlišuje skutečně známý předchozí rozdíl a chybějící předchozí data; zamýšlené chování vyžaduje posouzení.

## Výstup a navazující použití

Výsledkem je nový slovník: celkový počet, čtyři dílčí počty a kandidáti s ISO timestamp dávky, amount na jednu desetinu, zaokrouhleným rozdílem CGM a kategorií. Kandidáti zůstávají v pořadí vstupních dávek; detektor je sám neřadí. Stejné vstupy nemění a neprovádí IO, databázové zápisy, logování ani vlastní cache či souběh.

Hlavní builder deleguje výpočet do CPU cesty. Ta se v novém izolovaném ověření neprováděla. HTML vytváří hypotetický přepočet podílu korekčních bolusů: z čitatele odečte počet kandidátů, nejméně na nulu, ale **celkový jmenovatel zůstává**. Není to potvrzené přepárování skutečných jídel nebo změna záznamů.

Další původní úsek builderu může po low-delayed kandidátovi změnit dosud Nezjistena hypo za **3–6 hodin včetně**, pokud je `iob_2h_before` neznámé nebo pod 1,5 U. Používá kompatibilní raw klíč `Pozdni tail efekt (tucne jidlo)`. Současná krátká zobrazovací mapa jej překládá neutrálně jako dávku bez zapsaného jídla 3–6 h před hypem. Samotný detektor složení nezměřil a raw název není platný důkaz tučného jídla. Izolovaně byl vykonaný tento parent If, nikoli celý následující fallback či výsledný report.

## Ověření a použitelnost

Společný výsledek obsahuje 74 nových případů pro tuto část a [ISF/AUC přenos](report-isf-auc.md). Zahrnuje všechny větve, rovnosti a rounding, nepropojení, ignorovaný starý argument, časové tolerance a duplicity, chybějící data, pořadí, původní box a přesné brány post219. Staré helpery a jejich případy se znovu nepočítají.

Detekce není podklad k potvrzení konkrétního jídla, jeho složení nebo změně dávky. Prahy vycházejí z kódu a historie projektu; tento přezkum neprovedl klinickou validaci či vymezení populace. Nedošlo ke čtení skutečných dat ani změně událostí. [Rozsah ověření](../vyvoj/overeni-dokumentace.md#overeni-report-phantom-isf-20261023).


## Následující záložní klasifikace

[M241 a primární hypo souvislosti](report-hypo-souvislosti.md) popisují další krok builderu. M241 zachová již vybranou kategorii včetně výsledku post219; řeší jen přesně Nezjistena. Jeho dávková alternativa používá časový počet jídel, nikoli canonical meal_event_id, takže se s phantom linkage nesmí zaměnit.
