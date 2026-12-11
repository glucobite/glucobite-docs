# Spánek, ranní glykémie a Body Battery v reportu

[Technický přehled](README.md) · [Reporty](reporty.md) · [Volba wearable zdrojů](priorita-wearables.md) · [Reference 11 definic](../reference/backend/report-spanek-bb.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-spanek-bb-20261023)

Tato část reportu spojuje různé datové cesty: délku spánku s ranní průměrnou glykémií, procento hlubokého spánku s již spočteným ranním vzestupem, přehled fází spánku a Body Battery před hypo epizodami. Každá cesta má vlastní jmenovatel, datové minimum a zacházení s chybějící hodnotou. Samotný název „korelace“ nezaručuje stejný výpočet ani statistickou interpretaci.

## Jak se vybere noc a její zdroj

Tři kompatibilní obaly routeru delegují do centrální služby. `_wearable_source_registry` převádí její registr do staršího tvaru seznamů trojic; nevytváří další autoritu priorit. `resolved_daily` předává metriku, data a volbu zdroje a vrací staré `{date: {value, source}}`. `_resolved_sleep_by_date` vrací délku a fáze noci v sekundách od jednoho vítězného zdroje.

Centrální spánkový resolver zkouší zdroje podle priority. Explicitní preference může vybraný zdroj přesunout dopředu a ostatní ponechat jako zálohu. Bez ní je pořadí Oura, Garmin, Health Connect. Zdroje s chybějící či nekladnou délkou dané noci vynechá. U vítěze převezme také jeho fáze: chybějící REM z Oury nedoplní REM z Garminu. Klíčem je datum probuzení a datové hranice resolveru jsou včetně obou kalendářních dat.

```mermaid
flowchart TD
    A[Nastavení zdrojů a období reportu] --> B[Korelace délky spánku a ranní glykémie]
    A --> C[Přehled fází spánku]
    B --> D[Společný resolver s předanou preferencí]
    C --> D
    E[Korelace hlubokého spánku a ranního vzestupu] --> F[Společný resolver bez předané preference]
    D --> G[Jeden vítěz délky i fází pro noc]
    F --> H[Výchozí pořadí Oura, Garmin, Health Connect]
    H --> G
```

Diagram zachycuje současné odlišné volání; není návrhem změny. Obě související korelace mohou kvůli tomuto rozdílu použít jiné spánkové zdroje ve stejném reportu. Podrobnosti jsou níže u FIND-D3-657. [Centrální výběr a fallback](priorita-wearables.md).

## CALC-REPORT-SLEEP-MORNING — délka spánku a ranní průměr

**Účel a implementace:** aktivní reportový popis souvislosti, producent `calc_sleep_cgm_corr`. Vstupy jsou účet, session, začátek období jako datetime, poslední kalendářní datum a volba zdroje. Není to predikce dalšího rána ani doporučení délky spánku. [Přesná signatura](../reference/backend/report-spanek-bb.md).

Resolver se volá od `to_local(since).date()` do `today_date` včetně, čímž se nepřenáší předchozí UTC datum do místního letního období. Je potřeba alespoň pět nocí s délkou; jinak producent nevytváří CGM query. Délky v sekundách jsou ze zdroje vítězného pro danou noc.

**Výběr CGM a párování:** jedna agregovaná query vybírá místní data probuzení a časy **06:00 až 10:00 včetně obou okrajů**, v zóně reportu. Používá senzorový a kvalitativní filtr `CGM_SENSOR_ONLY`. Průměr je SQL `avg` bodů v mmol/L, bez R5 časových vah a bez vlastní podmínky 70 % pokrytí rána. Datum noci se neposouvá o další den. Ráno bez průměru se vynechá a musí zbýt alespoň pět párů.

Starší `_sleep_morning_window` vytváří aware hranice 06:00/10:00 v zóně reportu; aktuální agregovaná query používá stejné hodiny přímo v SQL. Pražské letní okno odpovídá 04:00–08:00 UTC a zimní 05:00–09:00 UTC. Jméno pomocníka není důvodem měřit pevné UTC hodiny pro všechny profily.

**Matematika a pořadí zaokrouhlení:** každou délku producent nejprve převede na hodiny a zaokrouhlí na jedno desetinné místo. Ranní glykémii zaokrouhlí na dvě místa. Teprve nad těmito dvojicemi počítá:

`r = Σ((x−průměr_x) × (y−průměr_y)) / sqrt(Σ(x−průměr_x)² × Σ(y−průměr_y)²)`.

Datové `r` zaokrouhlí na tři desetinná místa. Při nulovém rozptylu libovolné řady vrátí **0 a dostupný výsledek**; moderní korelační pomocník má pro stejnou situaci neznámé `r`. Pět skutečně různých délek 8,00/8,01/8,02/8,03/8,04 hodiny se před tímto výpočtem změní na pět hodnot 8,0 a tedy na datové r=0. Tato nula nemusí znamenat prokázanou nepřítomnost souvislosti.

**Výstup a prezentace:** dostupný objekt obsahuje `available`, `r`, `n`, `nights_with_data`, `avg_sleep`, `pairs` a starší `interpretation` podle ±0,3. Nedostatek počátečních nocí má jiný tvar než nedostatek spárovaných rán; n není ve všech nedostupných větvích. Současné HTML přes `korelace_z_r_n_r14` a `korelace_veta_r14` vytváří intervalový výklad z r/n a používá neutrální prezentaci. Starší datové znaménkové věty samy nejsou kompletním současným výkladem panelu.

**Příklad a meze:** syntetické délky 4/5/6/7/8 hodin a stejné dny s ranními průměry 6/7/8/9/10 mmol/L dávají pět párů a r=1. Nevypovídá to o příčině. Výběr bodů, datová minima a zaokrouhlení jsou aplikační postup; samotná implementace ani pět párů nedokládají klinickou validitu či použitelnost pro určitou populaci. Nově se neověřovaly skutečné SQL agregace v PostgreSQL ani celý HTML panel. [Obecná korelační pravidla](../medicina/report-souvislosti.md).

## CALC-REPORT-SLEEP-PHASES — průměrný podíl fází

**Účel a vstupy:** aktivní popis délky a složení zaznamenaných nocí, producent `calc_sleep_phases`. Bere stejné datumové hranice a uživatelskou preferenci jako předchozí cesta. Data jsou v sekundách a fáze pocházejí od stejného zdroje jako vítězná délka; nejde o spojené maximum přes zařízení ani hodnocení normálnosti spánku.

**Která noc se zahrne:** kód považuje noc za noc s fázemi jen tehdy, když `deep is not None`. Noc se známým nulovým hlubokým spánkem se zahrne. Noc se známým REM a lehkým spánkem, ale neznámým hlubokým spánkem se nezahrne. Počet takových nocí je `nights_with_phases`; alespoň tři nastaví `has_enough_data=true`. Průměry mohou vzniknout i z jedné či dvou nocí, ačkoli prezentační brána jejich výpis nepovolí.

**Výpočet:** pro každou zahrnutou noc s kladnou celkovou délkou `T` vznikne `round(100 × délka_fáze / T, 1)`, délka noci v hodinách také na jednu desetinu. Potom se pro každou řadu zvlášť spočítá prostý průměr nočních procent či hodin a zaokrouhlí znovu na jednu desetinu. Noci se neváží jejich délkou. Procenta nejsou omezena na 0–100 a součet se nenormalizuje.

Příklad: dvě noci s délkami 2 a 10 hodin, každá s jednou hodinou hlubokého spánku, mají podíly 50 a 10 %. Jejich průměr je 30 %, nikoli `2/12 × 100 ≈ 16,7 %`. Průměr délky je 6 hodin. Dvě noci ale nesplňují prezentační minimum tří.

**FIND-D3-658 — neznámé fáze a nulové procento:** u zahrnuté noci producent používá `rem or 0` a `light or 0`. Přestože resolver neznámé hodnoty předal jako `None`, průměr je promění na nulu. Tři noci po osmi hodinách, každá se dvěma hodinami hlubokého spánku a neznámým REM i lehkým spánkem, vracejí dostupný souhrn s deep 25 %, REM 0 % a light 0 %. Samotná nula v tomto výstupu proto není důkazem skutečně naměřené nulové fáze. Tato reprodukce prošla původním spánkovým resolverem; nešlo o změnu kódu ani o skutečné osoby.

**Zdroje a výstupy:** `sources` uvádí setříděné unikátní vítěze zahrnutých fázových nocí. Pokud žádné takové noci nejsou, uvede zdroje všech dostupných nocí a vrátí nedostupnost s důvodem bez průměrů. Popisky pocházejí z centrálních názvů zdrojů. Současný renderer vyžaduje příznak dostatku a známé průměry všech tří fází; zbytek do 100 % označuje „bdění / ostatní“. Popisek zbytku sám neobnovuje chybějící měření jednotlivých fází.

**Podklad a použitelnost:** pravidlo výběru hlubokého spánku, minimum tří nocí a zacházení s `None` jsou vlastní pravidla programu. Nezávislá nejistota souhrnu se nevypočítává. Zdejší evidence nedokládá klinickou normu fází ani ekvivalenci různých zařízení. Rozdílné algoritmy zařízení a změna zdroje mohou změnit složení; proměna neznámých fází na nulu dále omezuje interpretaci.

## CALC-REPORT-DEEP-DAWN — hluboký spánek a ranní vzestup

**Účel a implementace:** aktivní průzkumná korelace, `_compute_dawn_sleep_correlation`. Spojuje procento hlubokého spánku s mapou již spočtených ranních vzestupů v mmol/L. `cgm_rows` zůstává v podpisu, ale je nepoužitý. Prázdná mapa nespouští starší náhradní výpočet z oken 02–04 a 06–08. [Jak vzniká dnešní ranní vzestup](report-oura-a-rano.md).

Páruje **datum probuzení** s textovou podobou klíče mapy vzestupů. Nulový vzestup je známá hodnota. Požaduje známý hluboký spánek a kladnou délku noci. Procento hlubokého spánku počítá z poměru sekund bez předchozího zaokrouhlení; teprve společný korelační helper zaokrouhluje výstup.

Je třeba pět párů. Pod minimum vrátí neznámé r a průměr známých vzestupů na dvě desetinná místa, pokud nějaké jsou. Při dostatku používá `korelace_s_nejistotou(min_n=5)`: r, 95% interval a sílu podle intervalu. Nulový rozptyl je zde neznámý výsledek i při pěti nocích. Tato cesta se tedy liší od staršího r=0 u délky spánku. Datové minimum je vlastní brána; samo nezaručuje klinickou spolehlivost ani příčinu.

**FIND-D3-657 — jiná volba zdroje v témže reportu:** helper nepřijímá `user_prefs` a společný spánkový resolver volá bez nich. Naproti tomu `calc_sleep_cgm_corr` a `calc_sleep_phases` předávají `_dsp_prefs` z hlavního builderu. Korelace hlubokého spánku proto může při stejné dostupnosti zařízení použít výchozí Oura místo uživatelem zvoleného Health Connect. V jejím výsledku není samostatný přehled původu použitých nocí.

Syntetických pět nocí s daty obou zdrojů a preferencí Health Connect dalo v přehledu fází zdroj Health Connect a v korelaci délky s ranní glykémií r=1. Korelace hlubokého spánku použila výchozí Oura a r=−1. Procenta hlubokého spánku ze zvoleného Health Connect nad stejnými vzestupy by dala r=+0,98. Nejde o srovnání téže veličiny mezi délkou a hlubokým spánkem: rozhodující je odlišný vítěz zdroje a opačné znaménko **pro stejnou hlubokou fázi a stejné vzestupy**. To doložil původní resolver a korelační helper s výslovnými paměťovými query odpověďmi, nikoli skutečný report z produkce.

**Výstup a omezení:** `n_pairs`, `r`, interval, `sila`, průměr vzestupů a výklad síly. Slovo „dostatek“ zde znamená dostupný výpočet r, ne prokázaný klinický vztah. Výpočet nemá vlastní dodatečný filtr pokrytí CGM ani kauzální interpretaci; spoléhá na již vybranou mapu vzestupů. Neprovádí změnu léčby ani aktualizaci dat. [Moderní korelace a její meze](../medicina/report-souvislosti.md).

## CALC-REPORT-BB-BEFORE-HYPO — Body Battery před epizodami

**Účel:** aktivní popis spárovaných událostí z `calculate_bb_hypo_correlation`. Přes název funkce nejde o Pearsonovu korelaci, předpovědní model ani odhad, že nízká BB způsobila hypo. BB je bodový údaj Garminu; glykémie nadiru epizody je v mmol/L.

Pro každou dodanou hypo epizodu producent provede jednu query na průměr BB v intervalu **[začátek−2 hodiny, začátek)**. Filtruje účet a nenulové BB, skutečnou nulu zahrne. Parametr `since` nepoužívá; čas určí start události a předchozí kontext může sahat před začátek reportu. Bez řádků se konkrétní epizoda vynechá. Události se tady nededuplikují ani nově nedetekují.

**Matematika:** klasifikace `low_bb` je `nezaokrouhlený_průměr < 40`. Vypsaný `bb_before` je průměr zaokrouhlený na jedno místo. Podíl je `round(100 × počet_spárovaných_low / počet_všech_spárovaných, 1)`. Tři epizody s BB 0, 39,99 a 40 proto mají dvě low a 66,7 %. Zobrazená 39,99 se přitom změní na 40,0, ale low zůstane pravda. Přesně 40 před zaokrouhlením low není.

Pokud se ze tří epizod podaří spárovat jen jednu a ta má BB 20, podíl je 100 % **z jediné spárované epizody**, nikoli ze všech tří. Funkce nevydává interval nejistoty ani minimum několika párů. Tyto prahy a okna jsou aplikační heuristiky, bez zde doložené klinické validace pro populaci.

**Nula událostí a datová mezera:** bez hypo vrátí nedostupnou analýzu s `data_gap=false`, protože není co párovat. Pokud hypo existují, ale žádná nemá BB, vrátí `data_gap=true`. V dostupném výstupu pole `data_gap` ani důvod nepřidává. Chybějící analýza tedy nemusí znamenat problém sběru z hodinek.

Položka `hypo_time` pouze ořízne hodiny a minuty z původního ISO startu, bez převodu do zóny reportu. HTML serializuje tyto položky, ale současná konfigurace BB grafu z nich nevytváří značky hypo; to je dříve doložený FIND-D3-648, který se zde nezapočítává znovu. Samotná existence JSON není důkazem zobrazené značky.

## Hodinový průběh Body Battery

`get_bb_timeline` vytváří samostatnou hodinovou řadu. Seskupí Garmin hodnoty přes SQL `date_trunc('hour', timestamp)` a bodový `avg`, řadí hodiny a zaokrouhluje BB na jednu desetinu. Zahrnuje obě meze `since ≤ timestamp ≤ period_to`; tato pravá mez se liší od běžného půlotevřeného reportového okna. Neprovádí vlastní převod do zóny profilu před seskupením, takže serverový časový kontext PostgreSQL je relevantní pro přesné hodinové klíče.

Bez řádků vrací prázdný seznam. Nemá vlastní procento pokrytí ani minimální počet bodů na hodinu a nepřipojuje hypo značky. Zdejší ověření dotaz sestavilo a zkompilovalo, ale nespouštělo PostgreSQL ani nově neověřovalo serverovou časovou zónu. Výstup ISO času a známá BB 0 se zachovají.

## Hranice softwarového a odborného ověření

Všech 11 vlastních definic má samostatné významové karty. Prošlo 60 nových syntetických případů původních těl, původního výběru spánkových zdrojů a korelačních/časových závislostí. Spánková větev centrálního registru se rekonstruovala z přesného původního výrazu nad explicitními SQLAlchemy sloupci; nevykonával se celý registr ani skutečné modely. Popisky zdrojů byly výslovné prezentační nosiče. Pro obal scalar `resolved_daily` byla odpověď služby výslovně nahrazená paměťovou funkcí; nevzniklo nové ověření celé scalar služby.

SQL query se sestavily a kompilovaly pro PostgreSQL; všechny odpovědi byly vymyšlené a v paměti, skutečná query agregace ani DB neběžela. Nebyla importovaná aplikace/config/skutečné ORM, nebyla použitá skutečná data/účty/integrace/síť. Nově neběžel celý report/HTML/PDF, prohlížeč, telefon, ingest, cache, souběh, executor nebo nasazení. Žádný ze čtyř výpočtových souhrnů tím nedostal klinické schválení či ověřenou populační platnost.

Historie dokládá přesun priority do centrální služby, opravené datum probuzení, změnu ranního vzestupu a aktuální intervalové/neutrální texty. Historický komentář či důvod změny není potvrzení dnešního běhu nebo nasazení. [Evidence ověření a omezení](../vyvoj/overeni-dokumentace.md#overeni-report-spanek-bb-20261023).
