# Model B: načasování dávky vůči jídlu

[Výpočty](README.md) · [Kontrakt B](model-b-kontrakt.md) · [Simulátor](model-b-simulator.md) · [Reference funkcí](../reference/backend/model-b-timing-simulator.md)

ID: `CALC-MODEL-B-TIMING`. Zdroje: celé `backend/services/model_b_timing.py`, zmrazená specifikace `docs/MODEL-B-TIMING-FROZEN-SPEC.json` a související větve `backend/scripts/model_b_timing_public_simulator.py`, podle [snímku V1](../zmeny/vydani.md). Jde o oddělený výzkum otázky, zda se výsledek po jídle liší podle času dávky. **Současný výstup nepovoluje nasazení ani nevytváří doporučení, kolik minut před jídlem si má uživatel aplikovat inzulin.**

Veřejná data zachycují již provedené akce. Rozdíl mezi jejich skupinami může mít i jinou příčinu než čas dávky. Simulátor umí ze společného výchozího stavu vytvořit alternativní větve, ale výsledky platí uvnitř jeho modelu. Tyto dva druhy důkazu se proto uchovávají odděleně. Podrobnosti obecného dávkového simulátoru jsou v [samostatné kapitole](model-b-simulator.md).

## Vstup a sjednocení záznamů

Čistý helper přijímá identitu osoby a čtyři stejně dlouhá pole: časy v nanosekundách, CGM v mg/dl, sacharidy v g a bolus v U. Nemá DB, síť ani zápis souboru. Nestejná délka je chyba. Časy stabilně seřadí a stejné okamžiky sloučí: CGM je poslední konečná hodnota v původním pořadí, sacharidy a bolus jsou součtem kladných konečných hodnot. Záporné, nulové a nekonečné množství do součtu nevstoupí.

Tento helper sám neuplatňuje rozsah CGM 9–720 mg/dl z jiného výzkumného adaptéru. Konečná hodnota tedy nemusí být fyziologicky přijatelná. Nejde ani o kontrolu času nahrání: vstup neobsahuje samostatné available_at. Na původu a očištění vstupního datasetu nadále záleží.

## Jak vzniká kandidátní jídlo a přiřazená dávka

Kladné sacharidové řádky se spojí do jednoho shluku, pokud každý následující leží nejvýše 30 minut od předchozího. Čas jídla je čas **prvního** řádku a množství je součet celého shluku. Nejde o maximální celkové trvání 30 minut: řádky v minutách 0, 30 a 60 vytvoří jeden shluk dlouhý hodinu. Kandidát potřebuje alespoň 10 g.

Začátek dalšího shluku nejpozději v čase jídla +240 min kandidáta vyřadí, i kdyby další shluk měl méně než 10 g. Tato kontrola předchází výběru dávky. Jídlo tedy není považováno za samostatný čtyřhodinový pokus, pokud do jeho sledování vstoupilo další evidované jídlo.

Kandidátní bolus musí mít alespoň 0,5 U a ležet v intervalu od 45 minut před jídlem do 60 minut po něm, včetně hran. Vybere se největší dávka; při shodě dávka nejblíže času jídla; při další shodě dřívější čas. Toto pravidlo samo nerozlišuje, zda bolus uživatel zamýšlel jako jídlo nebo korekci. Nejbližší menší dávka tak může prohrát s větší dávkou o hodinu později.

Časový rozdíl je `čas dávky − čas jídla`, v minutách. Pásma a sacharidové vrstvy jsou pevné:

| Veličina | Pásmo | Přesná podmínka |
|---|---|---|
| Čas | `pre_more_than_15m` | rozdíl < −15 min |
| Čas | `pre_0_to_15m` | −15 ≤ rozdíl < 0 min |
| Čas | `at_or_post_0_to_15m` | 0 ≤ rozdíl ≤ 15 min |
| Čas | `post_more_than_15m` | rozdíl >15 min |
| Sacharidy | `10_to_less_than_30` | 10 ≤ g <30 |
| Sacharidy | `30_to_60` | 30 ≤ g ≤60 |
| Sacharidy | `greater_than_60` | g >60 |

Samostatné zařazovací funkce odmítají nekonečné hodnoty, sacharidová i množství pod 10 g. Zařazení časové hodnoty samo neověřuje párovací okno −45 až +60; to vynucuje stavba epizody.

## Co se měří po jídle

Hlavní CGM okno je od +60 do +240 min včetně. Po převodu mg/dl dělením 18 musí zůstat alespoň 29 konečných bodů. Od začátku okna k prvnímu bodu, mezi body ani od posledního bodu ke konci nesmí být mezera větší než 10 min. Bezpečnostní okno je od 0 do +240 min včetně; musí mít data a splnit stejnou kontrolu mezer. Body se nedoplňují interpolací.

| Výstup | Přesná konstrukce |
|---|---|
| TIR | 100 × počet bodů včetně 3,9 a 10,0 mmol/l / počet bodů hlavního okna. |
| Čas nad 10 | 100 × počet bodů ostře >10 mmol/l / počet bodů hlavního okna. |
| Hypo L1 | V bezpečnostním okně existuje souvislá řada pod 3,9 mmol/l, dlouhá alespoň 15 min od prvního do posledního nízkého bodu. |
| Hypo L2 | Stejná podmínka pod 3,0 mmol/l. |
| Předjídelní CGM | Poslední konečný bod nejpozději při jídle; bez samostatného limitu stáří. Bez takového bodu NaN. |
| Pozdější bolus | Součet bolusů ostře po vybrané dávce a nejpozději při jídle +240 min. Není zde automatickou vylučovací podmínkou. |

TIR a hyperglykémie jsou **podíly bodů**, nikoli integrace skutečného času. Nízkou řadu přeruší mezera >10 min nebo bod, který není pod prahem. Nízký bod přesně při jídle se započítává: helper nevyžaduje nový začátek hypoglykémie až po rozhodnutí, na rozdíl od [aktuálního labelu C](model-c-kontrakt.md).

Předjídelní CGM může pocházet například z doby před 500 minutami a přesto být ve výstupním záznamu. Dobré pokrytí budoucího okna samo nedokládá aktuální měření před jídlem. Počítadla výsledku samostatně vysvětlují počty sacharidových řádků/shluků, shluků alespoň 10 g a vyřazení kvůli dávce, dalšímu jídlu nebo outcome.

## Průměry a nejistota

Souhrn každého pásma uvádí počet epizod a unikátních textových identit osob, průměr časového odstupu, TIR a hyperglykémie a procento epizod s L1/L2. Každá epizoda má stejnou váhu, takže osoba s více jídly má ve zdejším souhrnu větší vliv. Prázdné pásmo má nulu epizod/osob a chybějící průměry, nikoli nulové riziko.

Srovnání pásma s referencí naproti tomu nejprve pro každého člověka vypočte jeho průměr v obou pásmech a rozdíl `zkoumané − referenční`. Použije jen osoby, které mají obě pásma. Potom průměruje rozdíly osob se stejnou vahou. Percentilový 95% interval nejistoty vzniká 5 000 opakovanými výběry osob s opakováním, výchozí seed 20260720. Jde o párování **osob**, nikoli o stejné fyzické jídlo provedené dvakrát. Bez párovatelných osob vrací chybějící odhad a počet nula; jedna osoba stačí k matematickému výpočtu, ale nedokládá populační přesnost.

Simulátorové srovnání páruje stejné episode_id v časech −30 nebo −15 min proti 0. Nejprve rozdíly průměruje uvnitř virtuálního pacienta, potom mezi pacienty. Bez úplné dvojice vyvolá chybu. Jedna osoba je v tomto helperu dovolena; obecný dávkový bootstrap vyžaduje alespoň dvě. `episode_count` je počet všech seskupených identit, včetně neúplných dvojic, a proto není spolehlivým počtem párů. Opakovaný řádek stejné identity a času nahradí předchozí; identitu pacienta napříč dvojicí helper zvlášť neporovnává.

## Simulátorové větvení a aktuální rozhodovací brána

Zmrazený protokol jmenuje čtyři veřejné studie DCLP3, DCLP5, Flair a Loop a vývojové identity CM0. Deklaruje také simglucose 0.2.11 jako výzkumnou implementaci modelu UVA/Padova. Označení v protokolu není důkaz klinické ekvivalence simulátoru konkrétnímu člověku.

Orchestrátor timing experimentu vytvoří společný stav v −30 min a z dostupných příznaků a kauzálního IOB spočte jednu pevnou dávku. Pro −30, −15 a 0 min vytvoří hluboké kopie téhož stavu; mění čas podání, ponechává množství a společný výchozí simulátorový stav. Nejde tedy o tři nezávislá nová dávková doporučení. Nedostupný příznak/IOB, nesoulad kroku s kotvou nebo nulová dávka komparátoru ukončují daný výpočet chybou.

Veřejné srovnání potřebuje alespoň 20 párovatelných osob, alespoň 200 epizod ve zkoumaném i referenčním pásmu a 95% interval rozdílu TIR, který nezahrnuje nulu. **Pozdější oprava V6-B RS02 vyžaduje podporu a směr pro tentýž kontrast**: pásmo pod −15 min se mapuje na simulátor −30, pásmo −15 až 0 na simulátor −15. Silný rozdíl pro pozdní dávku nesmí poskytnout podporu předjídelní dávce. U simulátoru se porovnává znaménko bodového odhadu, nevyžaduje se druhý statisticky významný interval.

Aktuální `_overall_verdict` používá `matched-contrast-support-v2`. Při měřitelném veřejném vztahu, alespoň jednom podpořeném shodném směru a současné nedostupnosti shody napříč veřejnými studiemi vrací `TIMING_EFFECT_DIRECTION_SUPPORTED_BUT_NOT_POPULATION_CONFIRMED`; jinak `TIMING_EFFECT_INCONCLUSIVE`. I případ, kdy by příznak cross-study byl True, nynější větev zařadí do druhého výsledku. Kód zde nemá pozitivní stav potvrzené populace. V obou výsledcích zůstává návrh timing příznaku pro B v2 False, clinical_evidence False a serving_approved False.

## Ověření a meze

Dokumentační ověření časování a simulátoru provedlo 102 kontrol původních těl na umělých datech: přesné hrany pásem, řetězení shluků, výběr dávky, 29 proti 28 bodům, stáří CGM, nízké řady, párování, bootstrap, faktory a každou předklinickou bránu. Ověřilo také otisk zmrazeného JSON proti konstantě kódu. Nebyly otevřeny skutečné kohorty ani spuštěn fyziologický engine. Počet kontrol proto nevyjadřuje klinickou validaci ani dokončení celého orchestrátoru.

Hranice 10 g, 0,5 U, časová okna, podpůrné počty a pravidla významnosti jsou projektové výzkumné volby. Klinické prahy L1/L2 a interval 3,9–10 vysvětlují [zdroje a jejich použitelnost](zdroje.md); převzetí prahů nezaručuje správnost tohoto konkrétního experimentálního postupu.

Doplnění ověření zahrnuje deset kontrol původních funkcí _direction a _overall_verdict: přenos podpory mezi pásmy je odmítnut, opačné/stejné směry se odlišují a větev s cross-study=True skutečně zůstává neprůkazná. Tyto kontroly jsou již zahrnuty v uvedených 102.

[Úplná orchestrace timing experimentu](../vyvoj/model-b-timing-track.md) nyní popisuje všechny navazující funkce, Parquet a cache, vyhrazené osoby, reportové meze a dvojí analýzu. Samostatných 58 kontrol skutečně provedlo scanner i obě analýzy nad umělými daty; fyziologie zůstala pouze staticky přečtená.
