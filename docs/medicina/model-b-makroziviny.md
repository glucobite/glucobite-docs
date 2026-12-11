# Model B: odhad tuků a bílkovin podle názvu jídla

[Model B](model-b-kontrakt.md) · [Osobní data a sacharidy](../vyvoj/model-b-data.md) · [Průzkumné analýzy](model-b-explorace.md) · [Reference](../reference/backend/model-b-explorace.md)

ID: `CALC-MODEL-B-MACRO-PRIOR`. Celá implementace `backend/services/model_b_macro_prior.py`, verze `model-b-nutrition25-macro-prior-v1`, podle [snímku V1](../zmeny/vydani.md). Tento modul odhaduje složení jídla pomocí podobnosti názvu s referenční tabulkou Nutrition #25. Nepřijímá dávku inzulinu, CGM, budoucí výsledek ani výzkumný label. Odhad tak může být samostatným výzkumným příznakem, ale **není změřeným složením konkrétní porce**.

„Prior“ zde znamená předběžný odhad z jiné nutriční tabulky. Funkce sama nevolá AI, internet ani uživatelský potravinový katalog. Pracuje s dodaným názvem, samostatně získanými sacharidy a referencemi načtenými ze souborů. Chybějící shoda zůstává chybějící. O tom, zda lze jídlo zpracovat bez tohoto volitelného příznaku, rozhoduje navazující analýza, nikoli nutriční helper.

## Jaké soubory se skutečně používají

Loader čte UTF-8 s případným BOM a oddělovačem `|`. Potřebuje tabulku potravin a tabulku jídel; tabulka složek je volitelná. Vstupy se pouze čtou. Chyba souboru se propouští, ale chybějící nutriční sloupec obvykle znamená vyřazení řádku přes prázdnou hodnotu, nikoli explicitní chybu celé hlavičky.

| Tabulka | Pole a role |
|---|---|
| Potraviny | FoodName, ParentFoodFileID, FoodGrams, TotFat, TotCarb, TotProtein, volitelně GlyIndexGR a GlyLoadGR. Jen tato tabulka vytváří názvové reference. |
| Složky | FoodName, FoodGrams, TotFat, TotCarb, TotProtein. Slouží pouze k inventurním počtům. Nevstupuje do sousedů ani odhadu. |
| Jídla | TotalFat, TotalCarbs, TotalProtein. Z platných řádků vzniká 99. percentil tuku a bílkovin, kterým se omezují odhady. Název jídla se zde nepáruje. |

Číselný parser toleruje desetinnou čárku, ale odmítá NaN, nekonečno, prázdný a nečíselný text. Potravina musí mít neprázdný normalizovaný název, ParentFoodFileID prázdné nebo přesně `0`, kladnou hmotnost a všechny tři nezáporné makroživiny se součtem ostře větším než 0,05 g. Pro každou živinu se kontroluje nejvýše 100 g na 100 g a součet hustot nejvýše 125 g na 100 g. Jde o filtry implementace, nikoli tvrzení, že připuštěný řádek byl laboratorně ověřen.

Reference se sdružují podle normalizovaného názvu. Každé pole hmotnosti a makroživin dostane vlastní medián, počet vzorků je počet použitelných řádků a zobrazovaný název pochází z prvního řádku. Výsledné mediány tak nemusí pocházet z jedné původní potraviny. GI a GL se počítají pouze z kladných hodnot; nula je v těchto dvou polích považována za chybějící údaj.

Složky mají obdobné základní kontroly, ale **nemají filtr hustoty**. Proto inventurní počet použitelných složek není přímo porovnatelný s přísnějším počtem použitelných potravin. Tabulka jídel vyžaduje konečné nezáporné tuky, sacharidy a bílkoviny a součet >0,05; hmotnost ani hustotu nekontroluje.

99. percentil používá lineární interpolaci mezi seřazenými hodnotami s indexem `0,99 × (n−1)`. Pro tuky 20 a 40 g je tedy 39,8 g. Bez použitelných jídel je limit **0**, nikoli chybějící hodnota. Dobrý názvový odhad pak může zůstat dostupný, ale oba výsledné odhady se oříznou na nulu. Tato situace nesmí být ve výkladu zaměněna za důkaz beztukového jídla.

## Normalizace českého a referenčního názvu

Postup nejprve až dvakrát zkusí opravit chybně dekódované UTF-8 přes cp1252, převede text na malá písmena, pomocí NFKD odstraní diakritiku a ponechá písmena a–z, číslice a plus. Ostatní znaky nahradí mezerami. Potom v pevném pořadí překládá vybrané české fráze, následně jednotlivá slova, a odstraňuje seznam nevýznamových nebo značkových slov.

Nejde o obecný překladač češtiny. Například „Kuřecí řízek – obalovaný“ se změní na `breaded chicken schnitzel breaded`; opakované slovo se v samotném normalizovaném textu neodstraní. „Lidl doma“ se po stop slovech změní na prázdný název, takže odhad není dostupný. Pořadí frází může ovlivnit překrývající se výrazy.

Pro podobnost se používají tři reprezentace:

- Množina slov alespoň o třech znacích. Opakované slovo tu již nemá větší váhu.
- Množina znakových úseků délky 3, 4 a 5, s dvěma mezerami přidanými na oba okraje názvu.
- „Kotvy“ ze slovníku druhů jídel, například pizza, burger, chicken, cheese, nuts, cake, potato nebo meat. Kontrola je výskyt podřetězce, nikoli celého slova; `meatless` tak obsahuje kotvu `meat`.

Pokud mají dotaz i reference alespoň jednu kotvu, ale žádnou společnou, reference se vynechá. Nemá-li jedna strana kotvu, tato brána ji nevyřadí. Název s podobnými písmeny tedy není vždy přípustný soused.

## Skóre, sousedé a vlastní odhad

Slovní skóre je Jaccardova podobnost `počet společných slov / počet všech různých slov`. Znakové skóre je `počet společných n-gramů / sqrt(počet n-gramů dotazu × počet n-gramů reference)`. Prázdné množiny mají skóre nula. Kombinace je:

`S = min(1; 0,35 × slovní skóre + 0,65 × znakové skóre + 0,05 × počet společných kotev)`.

Přijímají se reference se skóre alespoň 0,28. Seřadí se sestupně podle skóre, při shodě podle normalizovaného názvu; používá se nejvýše 25 sousedů. Váha každého je `S² × ln(1 + počet vzorků reference)`. Tuk, bílkoviny, referenční sacharidy, GI a GL dostanou samostatný vážený medián. GI/GL ignorují reference, kde dané pole chybí.

Vážený medián vrací první seřazenou hodnotu, jejíž kumulativní váha dosáhne alespoň poloviny. Dvě různé hodnoty se stejnou vahou tak vrátí nižší, nikoli jejich aritmetický průměr. Pomocná funkce sama neprovádí úplnou validaci konečnosti; běžná čistota pochází z loaderu.

Z referenčních sacharidů C se určí přepočet porce. Pokud C ≥5 g a osobní sacharidy P >0, je `měřítko = min(3; max(0,5; P/C))`; jinak je 1. Tuk a bílkoviny se vynásobí měřítkem a omezí příslušným 99. percentilem celé tabulky jídel. **GI, GL a pole reference_carbs_g se tímto měřítkem nenásobí.** Výstup GL tedy není nově dopočítaná glykemická zátěž skutečné osobní porce.

Parametr personal_carbs_g nemá samostatnou kontrolu konečnosti: NaN nebo záporná hodnota ponechají měřítko 1, kladné nekonečno při referenci alespoň 5 g vede na horní mez 3. Správné sacharidy musí zajistit volající. Totéž platí pro smysluplný počet sousedů a podobnostní limit při odchylce od výchozích hodnot.

## Co znamená „confidence“ a dostupnost

Třída důvěry vychází jen z **nejvyššího** skóre názvové podobnosti: high od 0,62 včetně, med od 0,42 včetně, jinak low. Není to kalibrovaná pravděpodobnost správnosti gramů, počet nezávislých ověření ani odhad chyby porce. Přesná názvová shoda s neodpovídající osobní porcí může stále dostat high.

Výsledek uvádí původní/normalizovaný název, dostupnost, tuk, bílkoviny, referenční sacharidy, GI/GL, nejlepší podobnost, třídu, měřítko, kotvy, nejvýše pět názvů a skóre sousedů a důvod. Do mediánu přitom může přispět až 25 sousedů: seznam pěti není kompletní vysvětlení všech vah. Vlastní čas dostupnosti ani otisk referenčních souborů tento objekt nenese; časovou použitelnost a původ balíku musí doložit vyšší vrstva.

Prázdný normalizovaný název vrací `empty_normalized_name`; žádný přijatý soused `no_reference_above_similarity_threshold`. Dostupný odhad nese `available_static_nutrition25_prior`. Chybějící makroživina je None, ne automaticky nula. Loader však může vytvořit nulový limit při prázdné tabulce jídel, jak je popsáno výše.

## Výpočtový příklad a ověření

Dvě referenční potraviny stejného názvu mají tuky 10/20 g, bílkoviny 5/15 g a sacharidy 20/40 g. Sloučená reference má 15, 10 a 30 g. Při osobních sacharidech 60 g je měřítko 2, tuk 30 g a bílkoviny 20 g, pokud je percentilové limity neomezí. Při 300 g sacharidů se měřítko zastaví na 3; s limitem tuku 39,8 g je výsledkem 39,8 g místo 45 g.

Společné dokumentační ověření s bezpečnostním auditem a v2 analýzou provedlo 100 kontrol původních těl. Pro tuto část vytvořilo pouze nové malé tabulky a ověřilo seskupení, meze hustoty, mediány, percentil, normalizaci, škálování, chybějící údaje a provenienci výsledku. Skutečná Nutrition #25, osobní exporty ani modelový trénink se v dokumentačním ověření neotevíraly. Výzkumné filtry a třídy podobnosti jsou projektové volby; nejsou klinickou validací odhadu živin.

Nad tímto odhadem stojí [samostatný experiment](../vyvoj/model-b-makro-experiment.md): porovnává core a rozšířenou regresi, definuje pozdní cíl a odděluje osobní validaci od celé development asociace.
