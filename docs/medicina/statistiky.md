# Glykemické statistiky a jejich jmenovatele

[Matematická příručka](README.md) · [Vstupy, čas a pokrytí](cgm-a-cas.md) · [Reporty](../uzivatel/statistiky.md)

**ID:** `CALC-BANDS`, `CALC-MEAN-SD-CV`, `CALC-GMI`, `CALC-GRI`, `CALC-RISK-INDICES`, `CALC-AGP`, `CALC-CONGA-MODD`. Výsledky závisejí na zvoleném zdroji, okně a filtrech. Níže uvedené vzorce popisují implementaci; pravidla zobrazení mohou výsledek skrýt pro nedostatek dat.

## Procenta pásem

Pro hodnotu `vᵢ` a její váhu `wᵢ` je podíl pásma `100 × Σ(wᵢ pro body v pásmu) / Σwᵢ`. Bez předaných vah má každý bod váhu jedna. Vstupní `None` se vynechá. Neodpovídá-li délka vah počtu hodnot, helper odmítne vstup. Při nekladném celkovém součtu předaných vah se nízkoúrovňový helper vrací k bodovým vahám; volající má zabránit interpretaci nepoužitelného okna jako kvalitního výsledku.

| Pole | Přesná podmínka | Vztah k ostatním |
|---|---|---|
| `tir` | `tir_low ≤ v ≤ tir_high` | Osobní cíl, pokud jej volající předal |
| `below_target` | `v < tir_low` | Spolu s TIR a osobním TAR rozděluje celé hodnocené období |
| `tar1` | `v > tir_high` | Souhrn nad osobním cílem; název neznamená vždy mezinárodní úroveň 1 |
| `tbr1` | `v < 3.9` mmol/L | Souhrn pod 3,9 včetně úrovně pod 3,0 |
| `tbr2` | `v < 3.0` | Podmnožina předchozího, nesčítat s ním jako dvě oddělená pásma |
| `tar_std` | `v > 10.0` | Mezinárodní souhrn nad 10,0 |
| `tar_std_l1` | `10.0 < v ≤ 13.9` | Samostatná vyšší oblast bez hodnot nad 13,9 |
| `tar2` | `v > 13.9` | Mezinárodní vyšší stupeň |
| `titr` | `3.9 ≤ v ≤ 7.8` | Užší interval s pevnými hranicemi |

Při osobním cíli 4,5–8,0 nemá součet `tbr1 + tir + tar1` důvod být 100 %. Správný osobní rozklad je `below_target + tir + tar1`. Pokud je osobní dolní mez pod 3,9, údaj pod 3,9 není podmnožinou osobního „pod cílem“; formulace „z toho“ by byla chybná.

**Příklad:** pro sedm stejně vážených hodnot 2,9; 3,0; 3,9; 7,8; 10,0; 13,9; 14,0 je standardní TIR 3/7 = 42,857 %, pod 3,9 jsou 2/7 a pod 3,0 je 1/7. Nad 10,0 jsou 2/7, nad 13,9 je 1/7. Přesná hodnota 3,9 a 10,0 je v cíli; 13,9 není ve vyšším stupni hyperglykémie.

Konsenzus stanovuje standardní hranice a cíle pro odlišené populace. Současné ADA doporučení uvádí pro mnoho netěhotných dospělých TIR nad 70 %, s individuální úpravou cílů podle rizik a situace. To neznamená, že každému osobnímu intervalu v GlucoBite přísluší stejný klinický cíl. [ADA 2026, oddíl 6, doporučení 6.3 a tabulka CGM metrik](https://diabetesjournals.org/care/article/49/Supplement_1/S132/163927/6-Glycemic-Goals-Hypoglycemia-and-Hyperglycemic) (`L4-20`).

## Průměr, směrodatná odchylka a CV

Pro kladné váhy:

```text
W = součet w
průměr = součet(w × v) / W
jmenovatel rozptylu = W − součet(w²) / W
SD = odmocnina[součet(w × (v − průměr)²) / jmenovatel]
CV = 100 × SD / průměr
```

Bez vah používá GlucoBite výběrovou směrodatnou odchylku s dělením `n−1`. Jediná hodnota vrací SD i CV nula; to je limit helperu, nikoli důkaz stabilní glykémie. Prázdný helper vrací trojici nul a musí být odlišen vyšší datovou bránou. Při nulovém průměru vrací CV nula; fyziologickou přijatelnost vstupu má ověřit předchozí vrstva.

Pro [4, 6, 8] bez vah je průměr 6 mmol/L, výběrová SD 2 mmol/L a CV 33,333 %. Při nestejné kadenci časové váhy mění jak průměr, tak efektivní jmenovatel SD. Report a hlavní serverová statistika používají časové váhy; **`cgm_window_stats` pro sdílené 24hodinové zobrazení používá po výběru jednoho zdroje bodové hodnoty bez vah**. Rozdíl není chyba zaokrouhlení a nesmí se skrýt prohlášením o univerzální shodě všech obrazovek.

## GMI a jeho dostupnost

Implementace nejprve převede průměr z mmol/L sdíleným faktorem 18,0 a spočítá `GMI % = 3.31 + 0.02392 × průměr v mg/dL`. Pro druhou jednotku používá `GMI mmol/mol = (GMI % − 2.15) × 10.929`. Funkce `gmi_zaokrouhlene` nejdříve zaokrouhlí procenta na jedno desetinné místo a teprve z nich počítá zaokrouhlené mmol/mol; přímé dosazení nezaokrouhleného čísla proto nemusí dát stejný celý výsledek.

Původ procentního vztahu je v práci [Bergenstal a kol., 2018](https://pubmed.ncbi.nlm.nih.gov/30224348/) (`L4-04`, rovnice uvedená také u obrázku 1). GMI je regresní odhad z CGM a může se od laboratorního HbA1c lišit. Publikace uvádí i přímou rovnici v mmol/mol; zde je třeba zachovat skutečné pořadí převodů aplikace.

`gmi_stav`: nejméně 14 kvalifikovaných dnů → `ok`, 10–13 → `orientacni`, méně než 10 → `malo_dat`. Kompatibilní vstup `None` vrací `ok`; neznámý počet proto sám neprokazuje kvalitu. Report v označených větvích skrývá GMI při `malo_dat`. Náhled exportu v aplikaci ale může u prázdného nebo krátkého období ukázat „0,0 %“ nebo číslo z příliš malého počtu měření; „0,0 %“ tam znamená chybějící data ([známý problém V14](../zmeny/zname-problemy.md#odhad-gmi-se-může-ukázat-i-bez-dostatku-měření)). Rozhraní může nést číslo i samostatný stav, které musí klient číst společně.

## GRI

`GRI = min(100, 3×TBR2 + 2.4×(TBR1−TBR2) + 1.6×TAR2 + 0.8×(TAR1−TAR2))`.

V tomto vztahu musí TAR1 reprezentovat standardní souhrn nad 10,0, nikoli libovolný osobní cíl. Report pro tento účel zvlášť odvozuje standardní TAR. Argumenty jsou procentní body, nikoli zlomky 0–1. Helper nemá samostatnou dolní saturaci neplatných vstupů; nekonzistentní podmnožiny nemá vytvářet volající.

Zóny v kódu: do 20 včetně zelená, do 40 žlutá, do 60 oranžová, do 80 červená a nad 80 tmavě červená. Barva musí být doprovázena názvem/číslem. Pro TBR1=4, TBR2=1, TAR1=25 a TAR2=5 vychází 34,2, tedy druhá zóna. Citace původu `L4-06` je v [bibliografii](zdroje.md); barevná klasifikace sama neposkytuje individuální dávkový postup.

## LBGI, HBGI a ADRR

Primární podklad [L4-09](zdroje.md#l4-09) má přečtený abstrakt a vybrané části autorské primární textové kopie. Následující rovnice popisuje implementaci; její přesné koeficienty nejsou tímto čtením nově ověřeny. Samostatná klinická validace a zdroje pro další indexy tím nejsou přejaty.

`calculate_lbgi_hbgi` převede kladné mmol/L na mg/dL, použije `f = 1.509 × (ln(g)^1.084 − 5.381)` a riziko `10×f²`. Záporné `f` přispívá do LBGI, kladné do HBGI; obě sumy se dělí **celkovým počtem platných kladných hodnot**, nikoli jen počtem hodnot v příslušném ocasu. Výstup se zaokrouhlí na dvě místa. Bez platných hodnot helper vrací nuly; čtenářská vrstva musí rozlišit absenci dat.

ADRR seskupí body do místních kalendářních dnů. Pro den s alespoň třemi použitelnými hodnotami sečte maximum nízkého a vysokého rizika, potom průměruje způsobilé dny a zaokrouhlí na dvě místa. Bez způsobilého dne vrací nedostupný výsledek. Kategorie jsou pod 20 nízká, od 20 do méně než 40 střední, od 40 vysoká. Jde o odlišný ukazatel od GRI; stejné číslo neznamená stejnou kategorii rizika.

## CONGA a MODD

Reportový CONGA(n) hledá předchozí měření ve vzdálenosti `n hodin ±7,5 minuty`. Implementace bere poslední dřívější bod uvnitř tohoto tolerančního okna; obecně to nemusí být bod nejbližší přesnému odstupu n hodin. Následně počítá výběrovou SD rozdílů. Při méně než deseti párech vrací `null` a skutečný počet párů. Report počítá horizonty 1, 2 a 4 hodiny, výsledek na tři desetinná místa.

MODD používá obdobné párování kolem 24 hodin a průměruje absolutní rozdíly, na dvě místa. Není to párování stejné místní hodiny za všech změn letního času: odstup je časových 24 hodin. Nízkoúrovňová funkce bez párů vrací 0,0; tato hodnota bez počtu/dostupnosti dat neprokazuje shodu dnů. Vstupní řada musí být seřazená, protože párování používá binární hledání.

Obecný `glucose_stats.conga` naopak hledá bod nejbližší přesnému cíli. Obě implementace mohou na nepravidelných datech vybrat různé páry. Referenční kontrola musí porovnat párování, ne pouze totožnost názvu ukazatele.

## Percentily a AGP

Nevážený percentil používá lineární interpolaci v pozici `p/100 × (n−1)` seřazené řady. Vážený percentil interpoluje mezi středy váhových intervalů po normalizaci jejich krajních středů; při stejných vahách odpovídá uvedené lineární interpolaci.

Aktivní reportové AGP používá 96 patnáctiminutových slotů místního dne a percentily 5, 25, 50, 75 a 95. Váhy se odvodí nad celým zvoleným oknem. Slot potřebuje data alespoň ze sedmi různých dnů a alespoň jednu kladnou váhu. Reportová varianta vrací nedoložené sloty s `null`, mobilní API je může vynechat. Samotné zachování neznámé hodnoty nezaručuje mezeru ve všech obrázcích: [malá SVG miniatura](../technika/report-grafy.md) ji při výběru bodů odstraní a křivku spojí přes nevyhodnocený čas. Její číselný popisek Medián je navíc průměrem zobrazených slotových mediánů. Bez jediného způsobilého slotu je výsledek prázdný. Celková brána kvalifikovaných dnů může AGP dále skrýt.

Starší obecný helper `agp_percentiles` s jinou velikostí slotu není specifikací aktivního reportu. Pro nalezení aktuální cesty slouží `_agp_body` v `export_report.py` a jeho volající. Souhrnný profil není skutečný den ani předpověď budoucího průběhu.

**Kontrola:** implementace `services/glucose_stats.py`, `cgm_window_stats.py`, `routers/statistics.py` a uvedené helpery `export_report.py` přečteny. Zvlášť se evidují syntetické výsledky, hranice zobrazení v reportu a odborná revize. Starší nálezy a měnící se texty reportu jsou oddělené od této specifikace vzorců.

[Úplná reference a hranice volání](../technika/cgm-statistiky-knihovna.md) doplňují historické dokumentační ověření se 165 kontrolami tehdejší knihovny a hodinkové služby. Převod 18,0 byl zkontrolován staticky; změna se promítá do GMI a rizikových transformací, takže starší kontrola není novým numerickým ověřením dnešního výsledku. Správný osobní rozklad vyžaduje uspořádané meze a platné nezáporné váhy. Vážený percentil na rozdíl od pásem nekontroluje stejnou délku vstupů; průměr a pásma také jinak zacházejí s jednotlivými zápornými vahami. Tyto meze nízkoúrovňových funkcí se nesmějí vydávat za validaci libovolných importovaných dat.

[Cesta serverového souhrnu](../technika/statistiky-cgm-api.md) rozlišuje sensor_active_percent od days_with_data: první používá reportový odhad podle kadence a segmentů, druhý samostatné časové pokrytí 24hodinových úseků. Denní TIR navíc přiděluje již spočítané váhy do data timestampu bez nového ořezu o půlnoci.

[Reportová pravidla barev a cílů](report-prahy.md) doplňují prezentační vrstvu: standardní versus osobní TIR, přesnou rovnost na 70, sdílené prahy TBR/TAR, CV a neutrální odstíny SD. [Historie reportů](../technika/report-snimky.md) navíc podmiňuje srovnání metodikou a uloženými osobními mezemi.

## Mezilehlé podíly v odpovědi API

Serverový CGM souhrn navíc vrací `tbr_3_0_3_9_percent` a `tar_nad_cilem_do_13_9_percent`. Jde o rozdíly nezaokrouhlených kumulativních podílů, teprve potom zaokrouhlené na desetinu. Horní pole je při osobním tir_high>13,9 výslovně null. [Samostatná karta](mezilehla-cgm-pasma.md) uvádí úplné intervaly, prázdná data, kompatibilitu a nezávislé příklady. Dosavadní TBR1/TBR2 a TAR1/TAR2 tím nezískávají význam navzájem oddělených oblastí.


[Technický průchod MODD, CONGA a bloků](../technika/report-numerika-a-bloky.md) doplňuje konkrétní párovací příklady, kontrakt společného seznamu časů, odlišné zacházení s nulou v API/HTML a 81 syntetických případů. Nejde o novou klinickou validaci. Poslední vhodný partner může být jiný než časově nejbližší, proto porovnání implementací musí sjednotit také páry.


[Konkrétní producent souhrnu reportu](../technika/report-souhrnne-ukazatele.md) používá časové váhy, GMI nejprve zaokrouhlí v procentech a z něj převádí mmol/mol. Do GRI předává standardní pásma nezávislá na osobním cíli. Při nejvýše jednom bodu zůstávají některé výchozí nuly DTO; nejde o naměřenou nulovou glykémii.
