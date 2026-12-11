# Výpočtová karta: retrospektivní graf jídla

**Výpočtová identita:** `CALC-MEAL-OCCURRENCE-GRAPH` — Retrospektivní časová osa a dvě zobrazovací osy CGM/IOB.

[Výpočty a medicína](README.md) · [Návod](../uzivatel/vyskyt-jidla.md) · [Technický průchod](../technika/vyskyt-jidla.md) · [IOB model](iob.md)

Tato karta popisuje **zobrazení implementované aplikací**. Graf nevypočítává doporučenou dávku ani nerozhoduje o úspěchu jídla. Spojuje místní podklady, aktuální modelový přepočet IOB a pomocné barevné pásmo. Klinické převzetí tohoto zobrazení nebylo provedeno.

## Vstupy a výstup

Vstupem je čas konkrétní konzumace T, místní glykémie v mmol/l, dostupné dávky s časem/typem/podtypem/prostřikem, aktuální IOB parametry a okolní události jídla/léčby. Výstup je časová osa a dvě křivky v okně −60 až +240 minut.

Seznam glykémií není v tomto modulu filtrován na jediný zdroj. Jídla a léčby mají místní dotazový limit 500. Glykémie ani události nejsou důkazem kompletního serverového podkladu. Chybějící snímek výživy je neznámý údaj a ne nula.

## Čas a IOB

Bod glykémie má souřadnici x=celé minuty(timestamp−T), ořez směrem k nule. IOB se vzorkuje v přesných krocích −60, −55, …, 240, celkem 61 bodů.

Pro každý čas t se použije původní IobCalculator.calculateIob(dávky, now:t). Typy, podtypy, vyloučení prostřiků a vzorec modelu popisuje [samostatná IOB karta](iob.md). Výsledek grafického vzorku má jednu desetinu U.

Dávky se čtou už před začátkem viditelného okna o maximální DIA aktuálních parametrů, nejméně 300 minut. Křivka proto může začínat nenulovým IOB bez viditelného předchozího markeru.

Aktivní parametry jsou dnešní místní stav účtu; při nenačtení se použije záložní tabulka. Graf zde neuchovává verzi parametrů platnou v okamžiku konzumace a neukazuje vlastní varování o použití fallbacku. Změna grafu po úpravě parametrů proto sama neznamená změnu zaznamenané dávky.

## Levá osa a pevná pásma

Bez glykémie je výchozí rozsah [3,12]. S glykémií se nejprve vypočítá:

- dolní mez=clamp(min(glykémie)−1,2,20);
- horní mez=clamp(max(glykémie)+1,4,24);
- dolní mez se případně sníží na 3,4 a horní zvýší na 10,5, aby zůstalo viditelné pevné pásmo;
- pokud je výsledná šířka menší než 4, horní mez se zvýší na dolní+4.

Pevné barevné hranice jsou 3,9 a 10 mmol/l. Jde o konstanty této komponenty, nikoli načtený osobní léčebný cíl. Osové omezení může ponechat původní bod mimo rozsah: syntetická hodnota 30 má horní mez 24, hodnota 1 dolní mez 2. Přesný vizuální výsledek mimo plochu nebyl ověřen.

## Pravá osa a převod IOB na společné plátno

Nechť M je maximum vzorků IOB, počítané od nuly. Horní hodnota pravé osy je 1 U pro M<1, jinak 1,2×M. U přesného 1 U tedy nastává horní mez 1,2 U.

Pro levé meze L,H se vzorek IOB B zobrazí na souřadnici:

y = L + (B / IOBmax) × (H − L)

Pravý popisek používá opačný převod. Obě křivky proto sdílejí polohu na plátně, ale nikoli jednotku.

**Syntetický zobrazovací příklad:** pro glykémie 5–7 mmol/l jsou meze 3,4 a 10,5. Maximum IOB 2 U vytvoří pravou horní mez 2,4 U. Vzorek 2 U se vykreslí na levé souřadnici přibližně 9,317. Neznamená to glykémii 9,317 mmol/l ani návrh dávky 2 U; je to pouze přepočet souřadnic.

## Časové texty a markery

Jiná jídla a léčby mají po ořezu na minuty pásmo −1..1 „při jídle“. Dávky používají ve starším APK 1.41.0+55 −5..5; před tím je text pre-bolus. Ve vydaném APK 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře (N7, [v původní evidenci run5: nenasazeno](../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../zmeny/vydani.md)) to platí jen pro rychlý inzulin; ostatní typy dávek mají pásmo −1..1 jako jiné události a text bez pre-bolus. Nejde o vyhodnocení skutečného úmyslu nebo potvrzeného přiřazení dávky.

Dávkové markery mají zaokrouhlení na celé U, seznam událostí na jednu desetinu. Marker 0 U tak může představovat skutečně zaznamenaných 0,4 U. Pro interpretaci množství je nutné číst původní údaj.

Aktuální jednotkové popisky léčby, například tableta, zde nejsou všechny zobrazené a carbsGrams se nepoužívá. Číslo v řádku léčby není automaticky počet gramů sacharidů.

## Validace a její meze

76 kontrol dokumentačního ověření zahrnulo časové hranice, rozsah dotazů, 61 vzorků, původní IOB filtraci, aktuální parametry, zdroje glykémie, přepočet souřadnic, zaokrouhlení markerů, jednotky léčby a chyby závislostí. První běh prošel celý.

Data i závislosti prostředí byly syntetické. Číselné a datové úseky byly původním kódem; skutečné DAO SQL, grafická knihovna, snímky telefonu a odborné posouzení nebyly vykonány. Podklad není návodem k samostatné změně inzulinové léčby.
