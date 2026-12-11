# Pravidlo podobnosti ruční dávky a dávky z pera

[Matematická příručka](README.md) · [Uživatelská kontrola](../uzivatel/dvoji-zapis-davky.md) · [Datový průchod](../technika/dvoji-zapis-davky.md) · [IOB](iob.md)

**ID:** `CALC-DOUBLE-DOSE-CANDIDATE`. **Vlastník:** mobil / evidence inzulinu. **Platnost:** [doložené vydání](../zmeny/vydani.md), přezkum zdroje 20. října 2026. Výstupem je kandidát k otázce a případné zvýraznění. Není to výpočet doporučené dávky ani důkaz, kolikrát byl inzulin skutečně podán.

## Vstupy a přesné rozhodnutí

Pravidlo dostává dvě množství \(U_r,U_p\) v inzulinových jednotkách U, dva časové okamžiky \(t_r,t_p\) a dva volitelné řetězce typu inzulinu. Index r označuje ruční záznam, p záznam pera.

Podobnost projde právě tehdy, když:

1. \(|U_r-U_p| \leq 0{,}5 + 10^{-9}\ \mathrm{U}\).
2. \(|t_r-t_p| \leq 30\ \mathrm{min}\).
3. Po odstranění krajních mezer jsou oba typy shodné, nebo je alespoň jeden prázdný či chybí.

Pořadí kontrol je množství → čas → známé typy. Rozšíření o \(10^{-9}\) U je numerická tolerance implementace. Časová rovnost přesně 30 minut prochází; další mikrosekunda již neprochází. Typ se porovnává s rozlišením velikosti písmen. Pravidlo neporovnává konkrétní obchodní název ani podtyp inzulinu.

Samotný helper nevaliduje konečnost a kladnost množství. Pro běžný průchod očekává již uložené dávkové záznamy. Chybějící typ oslabuje kontrolu shody; nezmění se automaticky na „neznámý výsledek“. Úprava textu množství na jednu desetinnou číslici nastává až v dialogu a neovlivňuje tento výpočet.

## Výběr z více záznamů

Kandidát musí být nesmazanou ruční dávkou bez sériového čísla pera a nesmí být prostřikem. Paměť odpovědí „dvě dávky“ vyloučí právě danou dvojici identit. Pro jednu importovanou dávku se vybírá nejmenší absolutní vzdálenost času; množství se v rámci přijaté tolerance dále nehodnotí.

Každý ruční řádek lze v jednom průchodu použít nejvýše jednou. Při několika dávkách pera může výsledek záviset na pořadí vstupu. Při shodných vzdálenostech skenovací třídění nemá další pravidlo; průchod historií ponechává první dosud nalezený ruční řádek. To jsou vlastnosti výběru kandidáta, nikoli klinická pravidla.

## Nezávisle stanovené příklady

| Ruční záznam | Záznam pera | Očekávání z pravidla |
|---|---|---|
| 4 U, 12:00, rapid | 4 U, 12:10, rapid | Kandidát. |
| 4 U, 12:00, rapid | 4,5 U, 12:30, rapid | Kandidát na obou mezích včetně. |
| 4 U, 12:00, rapid | 4,50000001 U, 12:10, rapid | Odmítnut rozdílem množství. |
| 4 U, 12:00, rapid | 4 U, 12:30:00,000001, rapid | Odmítnut časovým rozdílem. |
| 4 U, 12:00, rapid | 4 U, 12:10, basal | Odmítnut rozdílem známých typů. |
| 4 U, 12:00, typ chybí | 4 U, 12:10, basal | Kandidát; chybějící typ neblokuje. |
| Ruční záznam 11:50 a jiný 11:59 | Pero 12:00, obě množství podobná | Vybere ruční 11:59. |
| Jeden ruční záznam a dvě stejně vhodné dávky pera | Obě v dodaném pořadí | Ruční záznam dostane první vhodná dávka, druhá ho znovu nedostane. |

Příklady včetně mikrosekundové meze byly součástí 52 izolovaných kontrol původního Dartu. Testovací DAO a úložiště byly v paměti; tím se neověřilo zaokrouhlování času ve skutečné databázi ani přesnost hodin konkrétního pera.

## Vliv na další výstupy a původ pravidla

Samotná kandidatura ponechá oba záznamy aktivní. Teprve výslovné potvrzení smazání ručního záznamu mění aktivní data a tím navazující výběr dávek pro IOB. Výpočetní model IOB se touto funkcí nemění. Načtení z pera samo také nedokládá, že celý zaznamenaný objem byl skutečně podán do těla.

Okno 30 minut, tolerance 0,5 U, zacházení s chybějícím typem a výběr nejbližšího záznamu jsou **vlastní pravidlo GlucoBite**. V pracovní časové ose je doložené rozhodnutí majitele a implementace U14; není zde tvrzeno klinické odvození těchto mezí z externí studie. Matematická a softwarová kontrola nepředstavují odborné schválení citlivosti či specificity rozpoznávání duplicit.
