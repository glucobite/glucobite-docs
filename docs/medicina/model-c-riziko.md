# Model C: od dávkového okna k odhadu rizika

[Medicínská příručka](README.md) · [Definice cíle C](model-c-kontrakt.md) · [Příznaky A](model-a.md) · [Reference implementace](../reference/backend/model-c-riziko.md)

ID: `CALC-MODEL-C-RISK`. Vlastník: offline výzkum. Platnost: [dokumentovaný snímek](../zmeny/vydani.md). Tato karta pokrývá `model_c_risk.py` a `model_c_risk_v2.py`: vznik vzorků, příznaky, malé srovnávací modely a metriky. Model C v doloženém stavu neřídí dávkování a neposílá pacientská varování. Následující pravděpodobnosti jsou výzkumné výstupy, nikoli doporučení podat nebo vynechat inzulin.

## Co se odhaduje

Jeden příklad představuje skutečnou dávku v čase t. Cíl je 1, pokud po t začne úsek CGM pod 3,0 mmol/l, který má **nejméně 15 minut doloženého trvání uvnitř [t, t+240 min]**. Jinak je u způsobilého okna 0. Úsek začínající přesně v t se jako nový následek dávky nepočítá. Cíl popisuje pozorovaný sled událostí; nezjišťuje, jak by se stejný člověk vyvíjel bez dávky. Přesné hranice a krátké nejednoznačné úseky vysvětluje [kontrakt C](model-c-kontrakt.md).

V označeních jsou dvě různá „v2“. Aktuální **verze cíle** vyžaduje dokončení celého nízkého úseku uvnitř okna. **Varianta příznaků M1-v2** přidává delší historii a inzulinové interakce k základnímu M1. M1-v2 není oprávnění znovu otevřít historicky uzavřený potvrzovací dataset. Zmrazené historické protokoly mají vlastní pojistku proti jiné verzi cíle.

## Jak hustý M1 builder připraví příklady

Vstupem jsou stejně interpretované řádky jedné osoby: timestampy v nanosekundách UTC, CGM v mg/dl a dodané dávky v U. Vstupní pole nemají samostatný čas dostupnosti, identitu senzoru ani intervaly úplného záznamu inzulinu. Kauzalita této cesty proto znamená omezení podle fyzických timestampů, ne doloženou dostupnost každého záznamu tehdejšímu telefonu.

1. CGM vyřadí neplatný čas, nekonečnou hodnotu a hodnoty mimo **9–720 mg/dl včetně hranic**. Seřadí časy a při duplicitě času ponechá **nejnižší CGM**. Dávky filtruje na konečné kladné hodnoty a při shodném čase jejich U **sečte**. Oba postupy se liší od obecného vícezdrojového kontraktu A.
2. Pro dávku najde poslední CGM nejpozději v t, starou nejvýše 2,5 min. Sedm bodů pro zpoždění 0, 5, 10, 15, 20, 25 a 30 min vybírá s tolerancí ±2,5 min; všechny musejí být nejvýše v čase kotvy. Při stejné vzdálenosti preferuje pravý, pozdější bod.
3. Podmínku označenou `iob_ok` splní, jestliže řada CGM začala nejpozději v t−300 min. **Neověřuje tím skutečnou úplnost inzulinového streamu.** Tento builder tedy nemá stejný důkaz pokrytí jako přísný `evaluate_dose_action`.
4. Následné okno musí mít první i poslední CGM nejvýše 3 min od své hranice a žádnou vnitřní mezeru větší než 10 min. CGM se nejprve filtrovalo, takže chybějící hodnoty mohou prodloužit tyto mezery. Výjimka Libre 16 min se zde nepoužívá.
5. Ze způsobilých dávek vybírá chronologicky první a pak další nejméně 240 min po předchozí vybrané. Rovnost stačí. Výběr proběhne před vyhodnocením cílů, aby pozitivní výsledek neurčoval výběr dávky. Označení „nezávislé“ znamená tento časový odstup; samo není důkazem statistické nezávislosti všech vlastností člověka.
6. V každém vybraném okně vytvoří cíl podle aktuální definice. Zvlášť sečte další dávky v intervalu **(t, t+240 min]** a označí jejich přítomnost. Další dávka není příznakem pro odhad v čase t; používá se pro rozdělení výsledků při hodnocení.
7. Sestaví CGM příznaky. Když historie dodatečně neprojde, vzorek vyřadí a zvýší `dropped_after_independent_selection_count`. Nevrací se zpět, aby místo něj vybral předtím přeskočenou dávku.

Výsledek `SubjectRiskDataset` obsahuje matici příznaků, binární cíle, časy rozhodnutí, další inzulin a počty kandidátů, způsobilých i ponechaných oken. Počty mají různé jmenovatele. Pro žádný vybraný příklad vrací prázdná pole; předem připravený prázdný výsledek má základní matici tvaru 0×22, rozšířený 0×51.

## Základních 22 příznaků

| Skupina | Význam a jednotky |
|---|---|
| Dávka | Právě posuzované dodané U, po sloučení stejného času. |
| Předchozí IOB | Součet příspěvků dávek ostře mezi t−300 a t. Aktuální dávka je v samostatném prvním sloupci. |
| 18 CGM příznaků | Sedm lagů; OLS sklon; průměr, populační SD, minimum, maximum a rozsah; změny za 5 a 15 min; rozdíl dvou pětiminutových změn; počet bodů a maximální mezera. Jednotky a matematika v [modelu A](model-a.md). |
| Čas dne | Sinus a kosinus úhlu 2π × sekundy od půlnoci / 86 400. Zde se bere **UTC**, nikoli místní pásmo osoby. |

CGM část používá skutečné body od t−30 min po kotvu. Vyžaduje alespoň tři body, rozpětí nejméně 10 min, kladný jmenovatel OLS a mezeru nejvýše 10 min. Sedm lagů je samostatný výběr; jejich existenci nepovažuje za náhradu kontroly celé historie.

IOB v této matici používá globální parametry **novorapid, DIA 300 min a vrchol 75 min**, bez rozlišení podtypu jednotlivé dávky a bez osobního nastavení. Vektorový helper odpovídá exponenciální [IOB křivce](iob.md) v aktivním intervalu; výsledek ukládá jako float32. Označení `causal_iob_units` neprokazuje evidenci všech dávek ani jejich dobovou dostupnost.

## Rozšířených 29 příznaků M1-v2

Rozšíření zachová přesně stejné akce, cíle a prvních 22 sloupců. Následuje 29 sloupců v pevném pořadí, celkem 51. Neupravuje výběr oken podle toho, zda je delší historie dostupná.

| Sloupce | Přesný výpočet |
|---|---|
| Osm hodnot pro 60 min a osm pro 120 min | OLS sklon, průměr, populační SD, rozsah, poslední−první CGM, počet bodů, maximální mezera v minutách, příznak dostupnosti. Alespoň tři body, rozpětí ≥75 % délky okna a mezera ≤10 min. Jinak sedm NaN a dostupnost 0. |
| `fall_rate_30m` | max(−sklon za 30 min, 0), v mmol/l/min. |
| `projected_cgm_30m` | Aktuální CGM + 30 × sklon za 30 min, v mmol/l. Bez dolního či horního ořezu. |
| `projected_cgm_60m_from_60m_slope` | Aktuální CGM + 60 × sklon z delší historie; při chybějícím sklonu NaN. |
| Vzdálenosti od L2 a L1 | CGM−3,0 a CGM−3,9 mmol/l; mohou být záporné. |
| `active_insulin_total_units` | Aktuální dávka + předchozí IOB, v U. |
| `active_insulin_per_cgm` | Aktivní inzulin / max(CGM, 1,0), v U/(mmol/l). Dolní mez jmenovatele je vlastní konstrukce příznaku. |
| `active_insulin_x_fall_rate` | Aktivní inzulin × rychlost poklesu, v U·mmol/l/min. |
| Tři součty nedávného inzulinu | Skutečné U v (t−30, t), (t−60, t) a (t−120, t); obě hrany jsou ostré. |
| `projected_iob_30m_no_future_units` | IOB za 30 min z dávek známých podle fyzického času nejvýše v t; **aktuální dávku zahrnuje**, pozdější nikoli. |
| `projected_iob_drop_30m_units` | Aktuální dávka + předchozí IOB − předchozí řádek tabulky, v U. |

Lineární projekce CGM a poměry slouží jako vstupy regresoru. Nejsou samostatnou predikcí se schváleným klinickým významem. Pole `subsequent_insulin_units` a `later_dose` se do 51sloupcové matice nepřidávají.

## Srovnávací modely a učení

Obě varianty mají konstantní odhad `base_rate`, tedy podíl pozitivních příkladů pouze v trénovací části. Dále mají jednoduché skóre pojmenované v kódu `clinical_rule`. Za každou splněnou podmínku přičte jeden bod:

| Podmínka | Rovnost hranici |
|---|---|
| CGM <5,5 mmol/l | 5,5 bod nepřidá. |
| Předchozí IOB ≥0,5 U | 0,5 bod přidá. |
| OLS sklon <−0,05 mmol/l/min | −0,05 bod nepřidá. |
| Aktuální dávka ≥2 U | 2 bod přidá. |

Pro každé skóre 0…4 spočte `(počet pozitivních + 1) / (počet příkladů + 2)` a nahradí posloupnost jejím kumulativním maximem. Tím vynutí neklesající odhad. Prázdné skóre má před tímto krokem hodnotu 0,5; může proto zvednout i následující skóre. Například dvě pozitivní nuly a dvě negativní jedničky vedou po vynucení monotónnosti na 0,75 pro všech pět skóre. Název helperu není dokladem nezávisle validovaného klinického skóre; tyto čtyři hranice jsou projektová baseline.

Základní M1 fituje logistickou regresi nad šesti sloupci: dávka, IOB, aktuální CGM, sklon, sinus a kosinus času. Před regresí je standardizace trénovacím průměrem a odchylkou. M1-v2 používá všech 51 sloupců, před standardizací imputuje chybějící hodnoty trénovacím mediánem a zachová i zcela prázdné sloupce. Oba modely používají L2, C=1, `lbfgs`, nejvýše 1 000 iterací a vážení tříd `balanced`. Knihovna tím dává třídě k váhu N/(2Nₖ); menší C znamená silnější regularizaci. [Dokumentace scikit-learn 1.7.2](https://scikit-learn.org/1.7/modules/generated/sklearn.linear_model.LogisticRegression.html).

LightGBM dostává celou matici: binární úloha, 180 stromů, learning rate 0,035, 15 listů, hloubka 5, minimum 80 vzorků listu, podíl příznaků 0,90, subsample 1, lambda 1, vyvážené třídy, seed 20260720, jedno vlákno a deterministické sloupcové zpracování. V M1-v2 je tento model sekundárním srovnáním, hlavní model je logistický. Výběr algoritmu sám nepovoluje serving.

Každý učený klasifikátor má vlastní dodatečnou kalibraci: pravděpodobnost se ořízne do [10⁻⁶, 1−10⁻⁶], převede na logit `ln(p/(1−p))` a na oddělených kalibračních datech se naučí další logistická regrese s C=1 000 000, bez vyvažování tříd. Aplikace používá její pravděpodobnost třídy 1. Jde o vlastní implementaci logistické kalibrace nad logitem; funkce nevolá `CalibratedClassifierCV`. Samotná sigmoidní transformace nezaručuje správnou kalibraci na libovolné nové populaci. [Primární dokumentace metody a jejích předpokladů](https://scikit-learn.org/1.7/modules/calibration.html#sigmoid).

Fit helpery předpokládají použitelné třídy, tvary a oddělené datové role. Jediná třída při logistickém učení vyvolá chybu knihovny; helper ji nemění na schválený model. Zápis artefaktů, velikost podpory, výběr studií a konečná brána patří volajícím výzkumným skriptům.

## Dělení osob a kalibrační podmnožina

Vnější fold je první osmibajtová část SHA verze splitu, studie a osoby modulo počet foldů, výchozí 5. Stejná osoba ve stejné studii zůstane ve stejném foldu. Tato metoda neslibuje stejně velké ani neprázdné foldy; nula foldů vyvolá dělení nulou.

Kalibrační osoby se řadí podle dalšího SHA zahrnujícího studii a číslo vnějšího foldu. Pro n předaných osob vezme `min(max(2, ceil(0,2n)), max(1, n−2))` prvních položek. Samotný helper nededuplikuje identifikátory a nemá minimum tří osob: pro jednu předanou osobu ji vybere celou. Oddělení trénovací a kalibrační množiny musí vynutit volající.

## Jak číst výsledky kvality

`auprc` v tomto kódu znamená **average precision (AP)**: součet přes prahy `(přírůstek recall) × precision`. Není to lichoběžníková interpolace plochy PR křivky. [Definice použité funkce](https://scikit-learn.org/1.7/modules/generated/sklearn.metrics.average_precision_score.html). `auroc` je ROC AUC; ani jedna hodnota sama neříká, zda procenta rizika odpovídají četnosti událostí.

Souhrn uvádí počty, prevalenci, AP a ROC AUC ze všech řádků. `macro_positive_subject_auprc` nejprve spočte AP po osobách a pak každé způsobilé osobě přidělí stejnou váhu. Pod názvem `positive_subject_count` se ale počítají pouze osoby s **alespoň jedním pozitivním i jedním negativním** příkladem. Osoba se samými pozitivními příklady se v této metrice vynechá. Při prázdné či jediné třídě nemá obecný souhrn vlastní úplnou ochranu; použitelnost musí ověřit volající.

Párový bootstrap porovnává rozdíl AP kandidáta a baseline uvnitř každé osoby se dvěma třídami. Potřebuje nejméně dvě takové osoby; jinak vrátí prázdný slovník. Losuje osoby s vracením, výchozí počet 4 000, seed 20260720, a průměruje jejich rozdíly. Interval je 2,5. a 97,5. percentil NumPy. Jde o **absolutní rozdíl AP**, ne relativní procentní zlepšení. Každá osoba má stejnou váhu bez ohledu na počet oken.

## Kalibrační tabulka a chyby

`calibration_summary` vyžaduje neprázdná stejně dlouhá jednorozměrná pole, binární cíle, konečné pravděpodobnosti a nejméně jeden požadovaný bin. Konečné pravděpodobnosti mimo [0,1] ořízne. Seřadí je a tvoří přibližně stejně četné skupiny, výchozí požadavek je deset. **Stejnou pravděpodobnost nikdy nerozdělí do více skupin**; počet výsledných skupin proto může být menší.

Pro skupinu b označme počet nᵦ, průměrný odhad pᵦ a podíl pozitivních yᵦ. Výsledky jsou:

- průměrné riziko: 100 × průměr(p), v procentech;
- pozorovaná četnost: 100 × průměr(y), v procentech;
- bias: 100 × (průměr(p)−průměr(y)), v procentních bodech;
- ECE: 100 × Σ nᵦ·|pᵦ−yᵦ| / N, v procentních bodech;
- maximální chyba skupiny: 100 × max |pᵦ−yᵦ|, v procentních bodech;
- Brier: průměr((p−y)²), bezrozměrně.

Procentní ukazatele se ukládají na šest míst, Brier a AP/AUC na osm. Výstup nese verzi metriky `equal-frequency-tie-preserving-v2`. ECE je závislá na zvoleném seskupení a není horní mez chyby jednotlivé předpovědi.

## Referenční příklady a rozsah ověření

| Syntetický vstup | Nezávisle očekávaný výsledek |
|---|---|
| Čtyři hodnoty pod 3,0 v +225, +230, +235 a +240 min | Cíl 1. |
| Začátek v +230 min, dokončení 15 min až za koncem okna | Cíl 0 při jinak způsobilém okně. |
| Dávka 2 U, nulové předchozí IOB, stabilní CGM 6 mmol/l | Aktivní inzulin 2 U; poměr 1/3 U/(mmol/l); lineární CGM za 30 min zůstane 6. |
| Další dávka 3 U za dvě hodiny | Změní hodnoticí příznak dalšího inzulinu, nezmění vstupní příznaky první dávky. |
| Deset odhadů p=0,1 a jeden pozitivní cíl | Jeden nedělitelný bin, ECE 0 a bias 0, nezávisle na pořadí řádků. |
| y=[0,1,1,0], p=[0,1; 0,4; 0,35; 0,8], dva biny | AP=7/12, ROC AUC=0,5, ECE=18,75 p. b., bias=−8,75 p. b., Brier=0,358125. |

Proběhlo 104 izolovaných kontrol těchto dvou modulů a společných pomocníků: syntetické řady, hrany, duplikace, příznaky, metriky a malé skutečné logistické fitování ve scikit-learn 1.7.2. LightGBM byl v kontrole toku nahrazen výslovně označeným konstantním klasifikátorem. Skutečné kohorty, kompletní backtest, produkční data, nasazení a klinická validace součástí tohoto ověření nebyly. Každý vlastní symbol má [samostatnou referenci](../reference/backend/model-c-riziko.md).

Celý vývojový běh nad těmito helpery popisují [M1](../vyvoj/model-c-m1.md) a [M1-v2](../vyvoj/model-c-m1-v2.md): oddělení osob, scanner, cache, závazné brány, koeficienty a omezení výsledkových souborů. Nové syntetické kontroly zde navíc provedly skutečné malé fity LightGBM; neznamenají nový kohortní výsledek.
