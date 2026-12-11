# CGM podle místních hodin: časové bloky reportu

[Technika](README.md) · [Reporty](reporty.md) · [CGM zdroj a pokrytí](report-cgm-vyber-a-pokryti.md) · [Knihovna statistik](cgm-statistiky-knihovna.md) · [Korekce, jídla a PPG](report-korekce-a-jidla.md) · [Reference](../reference/backend/report-korekce-jidla-bloky.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-korekce-jidla-bloky-20261023)

**CALC-REPORT-CGM-TIME-BLOCK.** `_calc_block_stats` vybírá CGM podle místní hodiny a spočítá procenta pásem i průměr. Není to detektor počtu hypo/hyper epizod. Stejný časový blok může mít jiný počet řádků, vážené minuty a samostatně určené epizody; tyto veličiny se nemají zaměnit.

## Výběr a váhy

Hodina každého bodu vzniká skutečným to_local(timestamp) v aktuálním reportovém pásmu. Běžný interval je **[hour_start,hour_end)**. Pokud start≥end, použije se wrap podmínka h≥start nebo h<end; **shodný začátek a konec tím vybere celý den**, nikoli prázdné okno. Vlastní rozsah hodin funkce nevaliduje.

Aktuální hlavní builder používá společná okna: noc 00–06, pozdní večer 22–24 a den bez pozdního večera 06–22. Starý příklad „noc 22–06“ v komentáři není současnou jedinou noční definicí.

Váhy jsou buď již předané pro **celé období**, nebo se dopočítají původní gs.vahy_casem nad celou CGM řadou. Teprve potom se vyberou váhy bodů v bloku. Nejde o nový výpočet vah pouze ze zúženého bloku. Čas, který váha bodu zastupuje přes hodinovou hranici, se zde dále neořezává; výběr rozhoduje podle hodiny timestampu bodu.

Funkce nově nefiltruje zdroj, quality flags, období či duplicitní timestampy. Očekává už vybrané CGM a zarovnané váhy. `reading_count` je počet vybraných řádků, nikoli součet minut, počet unikátních timestampů nebo počet epizod.

## Pásma, jmenovatel a průměr

Původní glucose_band_percentages a mean_sd_cv počítají matematiku. Meze se rozlišují:

| Výstup | Přesné pravidlo |
|---|---|
| TIR | Osobní low≤hodnota≤high |
| below_target | Pod osobní low |
| TAR1 | Nad osobní high |
| TBR1 | Pod fixních 3,9 mmol/L, kumulativně včetně TBR2 |
| TBR2 | Pod fixních 3,0 mmol/L |

Procenta mají vážený jmenovatel vybraných hodnot a tisknou se na jednu desetinu. Průměr je Σ(hodnota×váha)/Σ(váha), na dvě desetiny. Například hodnoty 3 a 6 s vahami 1 a 2 dávají průměr **5**, TIR 66,7 % a TBR1 33,3 % při standardním osobním rozmezí.

Rozklad celku je **below_target+TIR+TAR1**, nikoli TBR1+TIR+TAR1 při odlišné osobní low. Při low=3,0 může být hodnota 3,0 současně uvnitř osobního TIR a pod fixní hranicí TBR1. Není správné tato překrývající se procenta sčítat jako celek.

Při prázdném bloku se vracejí kompatibilní nuly a count 0. Nejsou dokladem naměřené nulové glykémie či nepřítomnosti hypo. Nejsou-li kladné váhy, původní knihovna může přejít na starý bodový fallback; časová interpretace proto předpokládá platné původní váhy. Kratší seznam vah může propagovat ValueError, delší se při zip výběru odřízne. Běžný hlavní builder předává zarovnaný seznam; přímé neplatné vstupy nejsou tvrzením skutečné chyby v provozu.

## Ověření a použitelnost

Část ze společných **72 nových kontrol** prověřila originální váhovou knihovnu, hodinové kraje a wrap, shodné hodiny, osobní versus fixní meze, pořadí původních celoperiodových vah, nulové váhy a chyby zarovnání. Knihovna nebyla nahrazená numerickým mockem; celé čisté zdrojové tělo bylo načtené s předem ověřenými importy a literálními globálními hodnotami. Znovu se nezapočítávají její staré významové karty a případy.

Tento výpočet nemá IO, nemění CGM a nevytváří nové parametry. Softwarem potvrzená aritmetika sama nezajišťuje klinické pokrytí, validitu senzoru nebo správnou interpretaci osobních cílů; tyto brány patří do okolního výběru a odborných karet. Bez skutečných dat/účtů/DB, aplikace/config/modelů, integrací/sítě, celého reportu/HTML/PDF, browseru/telefonu, cache/souběhu/nasazení nebo klinického převzetí. [Evidence a přesný rozsah](../vyvoj/overeni-dokumentace.md#overeni-report-korekce-jidla-bloky-20261023).
