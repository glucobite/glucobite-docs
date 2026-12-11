# Mezilehlá CGM pásma v odpovědi statistik

[Medicínská a matematická příručka](README.md) · [Všechna pásma a jmenovatele](statistiky.md) · [Serverový průchod](../technika/statistiky-cgm-api.md) · [API kontrakt](../api/schema/CGMStatsResponse.md)

**ID:** CALC-BANDS-INTERVALS-API. Vlastník: statistiky backendu. Platnost: [dokumentovaný snímek](../zmeny/vydani.md). Jde o dvě doplňková pole čtecího GET `/api/v1/statistics/cgm-stats`. Vysvětlují podíl mezi dvěma hranicemi; nemění dřívější kumulativní pole, profilový cíl ani výpočet dávky. Současný mobilní model tato dvě nová pole přímo nečte, takže jejich přítomnost v API není novou ovládací volbou v telefonu.

## Co znamenají dosavadní a nová pole

| Pole odpovědi | Podmínka pro hodnotu v mmol/l | Význam |
|---|---|---|
| tbr1_percent | v < 3,9 | Celý podíl pod 3,9, včetně hodnot pod 3,0 |
| tbr2_percent | v < 3,0 | Podmnožina předchozího podílu |
| tbr_3_0_3_9_percent | 3,0 ≤ v < 3,9 | Jen část mezi dolními pevnými hranicemi |
| tar1_percent | v > tir_high | Celý podíl nad osobním horním cílem |
| tar2_percent | v > 13,9 | Celý podíl nad pevnou hranicí 13,9 |
| tar_nad_cilem_do_13_9_percent | tir_high < v ≤ 13,9 | Jen část mezi osobním horním cílem a 13,9; číselně dostupná při tir_high ≤ 13,9 |

TBR1 a TBR2 se nesčítají: nižší oblast by se započítala dvakrát. Totéž platí pro TAR1 a TAR2, pokud horní osobní mez nepřevyšuje 13,9. Je-li osobní horní mez vyšší, TAR2 už není podmnožinou TAR1. Správný rozklad podle osobního cíle je `below_target_percent + tir_percent + tar1_percent` při platných uspořádaných mezích, s odchylkou možnou po zaokrouhlení. Nová dvě mezilehlá pole sama nejsou rozkladem celku ani příslibem vzájemně nesouvislých pásem při libovolném osobním cíli.

## Vstupy a pořadí výpočtu

Původní handler nejprve pro přihlášený účet získá osobní cíle a vybere přípustná senzorová měření v posuvném okně posledních days dní. HTTP default je 14, rozsah 1–90. Výběr jednoho zdroje v každém okamžiku, kvalita, vyloučení kalibrací a časové meze zůstávají podle [serverového průchodu](../technika/statistiky-cgm-api.md). Tato karta nemění jejich pravidla.

Glykémie mají jednotku mmol/l. Z časů původní `vahy_casem` vytváří váhy v minutách oříznuté celým oknem. Procentní jmenovatel je součet použitých vah; nejde obecně o počet řádků ani o celé kalendářní období včetně mezer. `glucose_band_percentages` nejprve vytvoří nezaokrouhlené kumulativní podíly. Teprve potom handler počítá:

```text
dolní mezilehlý podíl = round(max(0, TBR1 − TBR2), 1)
pokud tir_high ≤ 13,9:
    horní mezilehlý podíl = round(max(0, TAR1 − TAR2), 1)
jinak:
    horní mezilehlý podíl = null
```

Čísla na pravé straně jsou nezaokrouhlené podíly. Starší pole TBR1/TBR2/TAR1/TAR2 se zaokrouhlují nezávisle na jedno desetinné místo. Odečtení již zobrazených čísel proto nemusí dát stejné desetinné číslo. Clamp max(0,…) je prováděcí ochrana záporného rozdílu; není doplněním neznámé hodnoty nulou. Výpočet je bez zápisu, vlastní cache, připomínky nebo léčebné akce; chyby původních závislostí se automaticky nemění na prázdná data.

## Nula, null a prázdná odpověď

| Situace | Dolní nové pole | Horní nové pole | Jak výsledek číst |
|---|---|---|---|
| Současný handler, existují data, tir_high < 13,9 | Vypočtené % | Vypočtené % | Nula znamená nulový podíl v dané části vybraných dat |
| Současný handler, tir_high = 13,9 | Vypočtené % | 0 | Horní interval je prázdný |
| Současný handler, tir_high > 13,9 | Vypočtené % | null | Tento rozklad horních pásem se nepoužije; nejde o důkaz nulového podílu |
| Současný handler, žádná data | 0 | 0 při tir_high ≤13,9, jinak null | total_readings=0 a gmi_stav=malo_dat určují nedostatek dat; nejde o příznivý výsledek |
| Starší payload bez nových polí | Default modelu null | Default modelu null | Nová hodnota není doložená; nedoplňuje se nulou |

`null` tedy nelze automaticky přeložit jako „starý server“. Pro horní pole je to i výslovný platný výsledek současné implementace. Přímé vytvoření modelu bez polí také není totéž jako skutečný výstup nového handleru bez dat. Pydantic přijímá obě nová pole jako nepovinné number nebo null; sám nekontroluje jejich procentní rozsah či vzájemný soulad.

## Syntetické příklady

V tabulce jsou stejná data a stejné váhy pro všechny porovnávané podíly. Jde o aritmetické příklady softwaru, nikoli osobní léčebné cíle.

| Vstup | Nezávislé odvození | Ověřený výstup |
|---|---|---|
| Stejně vážených deset hodnot 2,9; 3,0; 3,899; 3,9; 7,8; 10; 10,0001; 13,9; 13,9001; 15. Horní cíl 10 | Pod 3,9 jsou 3/10, pod 3,0 je 1/10; nad 10 jsou 4/10 a nad 13,9 jsou 2/10 | Dolní mezilehlé 20 %, horní 20 %; kumulativní 30/10 a40/20 % |
| Tatáž řada, horní cíl 8 | Nad 8 je 5/10 a nad 13,9 stále 2/10 | Horní mezilehlé 30 %; dolní se nemění |
| Tatáž řada, horní cíl 14 | Nad 14 je 1/10, nad 13,9 jsou 2/10; podmnožiny se obrátily | Horní mezilehlé null, ne záporné procento ani 0 |
| Šest stejně vážených hodnot 2,5; 3,5; 8; 11; 14; 8, horní cíl 10 | Každé mezilehlé pásmo je 1/6=16,666… %. Kumulativní 2/6 a1/6 se samostatně zobrazí 33,3 a16,7 | Nová pole 16,7 %. Odečtení zobrazených polí dá 16,6 % |
| Hodnoty 2;3,5;15 v časech−30,−25,−15 minut vůči konci okna | Časové váhy 10;7,5;12,5 min, celkem 30. Dolní mezilehlé 7,5/30, nad 13,9 je 12,5/30 | Dolní 25 %, horní 0 %; TBR1 58,3 %, TBR2 33,3 %, TAR1/TAR2 41,7 % |

Přesná hodnota 3,0 už patří do dolního mezilehlého pásma, 3,9 ne. Přesný osobní horní cíl ještě patří do TIR, zatímco 13,9 je zahrnuto v horním mezilehlém pásmu a není v TAR2. Kontroly zahrnují jednotlivé body na těchto hranicích.

## Podklady, populace a meze ověření

Implementace je `backend/routers/statistics.py:CGMStatsResponse/get_cgm_stats` se sdílenou `glucose_stats.glucose_band_percentages/vahy_casem`. Karta dokládá přesnou implementační aritmetiku a datový kontrakt. Odborný původ standardních pásem a použitelnost pro odlišné populace mají [společná karta statistik](statistiky.md) a [bibliografie](zdroje.md). Tato nová pole nezavádějí nový klinicky doložený cíl ani závěr o bezpečnosti osobního nastavení.

Nový běh má 33/33 kontrol: jedno porovnání AST celého routeru,30 vykonaných případů původního handleru/modelu/matematiky a dvě statické kontroly mobilních modelů. Profil a řádky CGM byly výslovné nosiče; algoritmus výběru řádků, SQL, arbitráž zdrojů, pokrytí reportu, HTTP autentizace a telefon v této sadě neběžely. Nejde o nové klinické nebo provozní převzetí. [Přesný rozsah a evidence](../vyvoj/overeni-dokumentace.md#overeni-statistiky-pasma-20261023).
