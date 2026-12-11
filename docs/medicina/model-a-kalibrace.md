# Model A: kvantily a kalibrace intervalů

[Výpočet predikce](model-a.md) · [M4 hodnocení](model-a-hodnoceni.md) · [Tvorba balíku](../vyvoj/model-a-artefakty.md)

ID: `CALC-MODEL-A-CALIBRATION`. Vlastník: výzkum modelů. Platnost: [snímek V1](../zmeny/vydani.md). Implementace: `backend/services/m3_calibration.py`. Jde o výzkumnou přípravu intervalů a aplikaci již zmrazeného profilu; tato kapitola nedokládá klinické schválení konkrétního balíku.

## Co se kalibruje

Bodový odhad odpovídá jedním číslem na otázku „jaká bude CGM za 30 minut“. Kvantilové modely odhadují různé polohy jejího rozdělení. Kalibrace upravuje dolní a horní mez podle chyb na vyhrazených vzorcích. Neopravuje měření senzoru ani osobní ISF.

Program trénuje sedm samostatných regresorů LightGBM pro kvantily 0,05; 0,10; 0,25; 0,50; 0,75; 0,90 a 0,95. Používají stejné [CGM příznaky](model-a.md), cíl v mmol/l, ztrátu `quantile` a příslušné `alpha`. Pevná sada parametrů je shodná s [populačním kandidátem](model-a-vyzkum.md), kromě účelové funkce. K fit je zapotřebí alespoň 100 úplných příznakových řádků. Méně řádků znamená `ValueError`, nikoli slabší automaticky přijatý model.

Při predikci se všech sedm výstupů každého vzorku vzestupně setřídí a znovu přiřadí vzestupným kvantilům. Tím se odstraní jejich křížení; nemění se tím automaticky jejich empirické pokrytí. Řádek s nekonečným/NaN výstupem se vynechá. Prázdná matice nyní selže při změně tvaru NumPy ještě před zamýšleným návratem prázdné predikce. Tento vstup proto není úspěšný výsledek s nulovým počtem.

| Nominální interval | Dolní / horní kvantil |
|---|---|
| 50 % | 0,25 / 0,75 |
| 80 % | 0,10 / 0,90 |
| 90 % | 0,05 / 0,95 |

Výběr kalibračních osob je deterministický podle hashe verze, identifikátoru foldu a osoby. Z unikátních alespoň tří trénovacích osob vybere `max(1, min(n−2, round(n×fraction)))`, výchozí podíl 20 %. Alespoň dvě osoby tedy zůstávají mimo tento výběr. Helper sám neprovádí fit a nekontroluje, zda volající vybrané osoby opravdu oddělil od trénování.

## Symetrické skóre a přesný výběr posunu

Pro dolní odhad L, horní H a pozorování y program počítá:

```text
score = max(L − y, y − H, 0)
p = min(1, ceil((n + 1) × nominal) / n)
qhat = NumPy quantile(scores, p, method="higher")
upravený interval = [L − qhat, H + qhat]
```

Skóre a posun mají jednotku mmol/l. Přidání nuly znamená, že tato symetrická varianta pouze zachová nebo rozšíří původní interval. Pro L=4, H=8 je při y=6 skóre 0 a při y=10 skóre 2. Prázdný seznam skóre se odmítá. Obecný helper neověřuje rozsah nominálního pokrytí ani konečnost všech vstupů; běžná cesta předává pevné tři nominální hodnoty a předem filtrované predikce.

Výraz `higher` je součástí skutečného algoritmu. Nelze jej v nezávislé implementaci bez kontroly nahradit prostým „vezmi ceil((n+1)×nominal)-tý prvek“. Například skóre 1 až 10 a nominal 0,8 dávají p=0,9 a výsledek **10**, zatímco devátý pořadový prvek je 9. Dokumentační zkouška tento rozdíl reprodukuje.

Metoda CQR spojuje kvantilovou regresi s oddělenou kalibrační množinou. Původní práce připouští záporné společné skóre a formuluje záruku marginálního pokrytí za předpokladu zaměnitelnosti vzorků. GlucoBite má vlastní ořez skóre, volbu diskrétního kvantilu a časově závislé CGM vzorky; samotný odkaz na CQR proto není důkazem 80/90% pokrytí jeho nasazených intervalů. [Romano, Patterson a Candès, CQR, 2019, §1 a §4](https://papers.neurips.cc/paper/8613-conformalized-quantile-regression.pdf).

## Pevné profily a jejich pásma

Každý profil obsahuje globální záložní posuny a mapu pásem. Pásmo smí použít aktuální kotvu, aktuální sklon a syrovou kvantilovou šířku. Zařazení se neřídí budoucí skutečností.

| Metoda | Rozdělení nebo úprava |
|---|---|
| `global_symmetric` | Jedno globální pásmo a symetrický posun. |
| `mondrian_current_zone` | Kotva <3,9 → hypo_now; >10 → hyper_now; včetně obou mezí normo_now. |
| `normalized_local_difficulty` | Skóre se vydělí níže uvedenou škálou; při aplikaci se posun touto škálou opět násobí. |
| `asymmetric_falling_low_*` | Kotva <5,5 nebo sklon <−0,05 mmol/l/min → falling_low, jinak other. Dolní a horní ocas mají oddělené podepsané posuny. |

Škála pro každý nominální interval je:

```text
raw_width = max(0,1; H − L)
scale = max(0,25; raw_width + 0,75×max(0; 5,5−kotva)
                            + 5×max(0; −sklon))
```

Číselné konstanty jsou zmrazené projektové parametry. Pro šířku 4, kotvu 4,5 a sklon −0,1 vychází scale=5,25. Ostatní metody používají scale=1.

V každém pásmu je ve výchozím stavu potřeba alespoň 100 kalibračních skóre. Jinak mapka jeho nominálních posunů zůstane prázdná a aplikace použije globální symetrickou zálohu. Profil proto může obsahovat název pásma, aniž by měl jeho samostatně odhadnuté meze. Neznámá metoda nebo prázdná kalibrační množina vyvolá chybu.

## Asymetrické ocasy

Dolní skóre je L−y, horní y−H; obě mohou být záporná. Posun se tedy může zmenšovat dovnitř intervalu. Pro nominal p je celkové povolené nepokrytí α=1−p. Tabulka uvádí podíl α přidělený dolnímu ocasu v pásmu falling_low; horní dostane zbytek. V pásmu other jsou podíly vždy 50/50.

| Metoda | 50% interval | 80% interval | 90% interval |
|---|---:|---:|---:|
| moderate | 25 % | 25 % | 25 % |
| hybrid | 25 % | 10 % | 10 % |
| strong | 10 % | 10 % | 10 % |
| tail075 | 25 % | 10 % | 7,5 % |
| tail050 | 25 % | 10 % | 5 % |
| tail025 | 25 % | 10 % | 2,5 % |
| tail010 | 25 % | 10 % | 1 % |

Například pro hybrid, falling_low a 80% interval je dolní nepokrytí 0,02 a horní 0,18. Jde o parametr fitu ocasu, nikoli změřenou četnost chyb. Posuny se vybírají stejným kvantilovým helperem s nominální hodnotou `1−miscoverage`; nepokrytí musí ležet ostře mezi 0 a 1.

## Vnoření a vztah k serving výstupu

Profilová cesta nejprve překřížený interval stáhne na jeho střed. Potom 80% interval rozšíří tak, aby obsahoval 50%, a 90% tak, aby obsahoval výsledný 80%. Vrací všechny tři. Tyto operace zajišťují pořadí mezí, nikoli správnost klinické predikce.

Lehký serving používá stejný pevný profilový výpočet. Následně ještě zahrne samostatný bodový odhad do 80% intervalu a kontroluje jeho šířku. Výzkumné pevné kvantilové meze a konečný uložený 80% interval se tedy mohou lišit kvůli této obálce. Starší `calibrate_predictions` používá symetrické posuny a samo vnoření dodatečně nevynucuje.

## Adaptace v čase

Výzkumné helpery umějí průběžnou adaptaci zvlášť pro skupinu zadanou volajícím; bez explicitní mapy ve starší variantě jde o senzorovou session. Zpracují rozhodnutí chronologicky. Před každým rozhodnutím přenesou do historie předchozí výsledky s `prior.target_at <= current.decision_at`. Každý posun využije posledních nejvýše 500 skóre. Starší symetrická varianta potřebuje alespoň 100, profilová svůj `minimum_band_scores`.

Důležitou hranicí je **plánovaný target_at**. Tyto helpery samy nečekají na `label.timestamp` nebo jeho `available_at`. Label z tolerance například +32,5 min tak mohou použít již v rozhodnutí +30 min. Syntetická zkouška tento průchod doložila. Označení adaptace jako plně kauzální potřebuje další kontrolu skutečné dostupnosti; samotný aktuální helper ji nezaručuje.

Profilová adaptace rozlišuje historii každého pásma a nominální hladiny. Asymetrická větev aktualizuje dolní a horní posun samostatně. Pokud ale původní asymetrický profil nemá posuny daného pásma, použije symetrickou zálohu; jeho ukládání historie nadále vytváří dolní/horní skóre. Tato větev proto nevytvoří chybějící symetrickou historii a sama nepřejde na nově odhadnutou asymetrickou větev. Pevný serving adaptaci nepoužívá.

## Hodnocení a ověření

`summarize_coverage` vybírá raw/fixed/adaptive meze a vrací pozorované pokrytí a průměrnou šířku pro celý soubor, rapid a budoucí hodnoty <3,9. Počítá každý vybraný vzorek stejně. Jeho jmenovatel není totožný s M4 helperem, který vynechává neplatné intervaly. Kontrola křížení kvantilů počítá vadné vzorky; kontrola vnoření testuje celý řetězec L90≤L80≤L50≤H50≤H80≤H90. U poslední funkce pouze text `adaptive` volí adaptivní meze, jakýkoli jiný text použije fixed.

Syntetické kontroly ověřují aritmetiku, hranice, vnoření, oddělení skupin, výběr kvantilů a chybové větve. Náhradní regresor prověřuje pouze rozměry a tok přípravy modelu; skutečná přesnost LightGBM, pacientské vstupy, odborné přijetí a nová M3 brána tímto během ověřeny nebyly.

[Úplná reference 31 symbolů kalibrace](../reference/backend/model-a-kalibrace.md) propojuje pravidla s konkrétními signaturami a volajícími.
