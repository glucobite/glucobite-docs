# Jak aplikace vyhodnocuje jedno jídlo

[Medicínská příručka](README.md) · [Vznik protokolu](../technika/protokol-jidla.md) · [Přestavba po opravě](../technika/prestavba-historie-jidel.md) · [Reference](../reference/backend/protokoly-jidel.md)

Karta `CALC-MEAL-OUTCOME` popisuje vlastní implementaci GlucoBite v `meal_protocol_service`. Výsledek označuje použitelnost konkrétního jídelního protokolu pro historii aplikace. Není samostatným posouzením celkové kompenzace diabetu. Stav produktu: aktivní serverový výpočet. Odborný stav: zde doložená implementace a syntetická kontrola; klinická revize tohoto pravidla nebyla provedena.

## Vstupní data a čas

Základní okno trvá od času jídelní události do 240 minut po ní, obě meze včetně. Hodnotitel čte glykémii v mmol/l. Vyřazuje smazané body, kalibrace, zdroj `manual` a příznaky, které vylučuje společný filtr kvality statistik. Příznak `trend_unreliable` sám do vylučované čtveřice nepatří. Přesný výklad zdrojů a příznaků doplňuje [příjem CGM](../technika/cgm-zdroje-a-kvalita.md).

Nad těmito daty se vybere **jeden zdroj**. Názvy jednotlivých příjmů se normalizují na ID zdroje, neznámý název zůstává samostatným klíčem. Volba senzoru má toto pořadí:

1. Nejsou-li body, žádný zdroj se nevybere.
2. Je-li zastoupen právě jeden zdroj, vrátí se tento zdroj; dostatek jeho dat se kontroluje následně.
3. Při více zdrojích má přednost preferovaný zdroj, pokud sám splňuje podmínky pokrytí.
4. Jinak se z vyhovujících ostatních zdrojů vybere největší časové pokrytí, potom nejvíce odlišných časů a při další shodě lexikograficky nejvyšší ID.
5. Pokud nevyhoví žádný zdroj samostatně, výsledek zůstane bez použitelného senzoru. Dvě neúplné křivky se nesloží do jedné.

V této implementaci se rozlišuje normalizovaný zdroj dat; výběr sám neprovádí další rozdělení podle fyzického výrobního čísla senzoru.

## Dostatek dat se měří časem

Nechť čas jídla je nula a vybrané časy bodů jsou `tᵢ` v minutách. Časy mimo interval `[0,240]` se nezapočtou a stejné časy se pro pokrytí sloučí. Každý bod pokrývá interval:

```text
Iᵢ = [max(0, tᵢ − 7,5), min(240, tᵢ + 7,5)]
pokrytí = délka sjednocení všech Iᵢ / 240
```

Největší díra je největší rozestup mezi sousedními odlišnými časy, včetně začátku okna až prvního bodu a posledního bodu až konce. Data stačí právě tehdy, když:

```text
pokrytí ≥ 0,70 a současně největší díra ≤ 30 minut
```

Plná křivka po jedné, pěti i patnácti minutách má 100% pokrytí. Jediný bod uprostřed okna pokryje 15/240 = 6,25 %. Pravidelné body po 30 minutách sice splní mez jednotlivé díry, ale nepokryjí potřebných 70 % času.

Poloměr 7,5 minuty, čtyřhodinové okno, minimální pokrytí a maximální díra jsou zde pevné parametry implementace. Tato karta jim nepřipisuje validaci léčebného rozhodování pouze na základě číselné shody s jinými metrikami.

## Stav při nedostatku dat

Při nedostatečném pokrytí hodnotitel změří stáří podle `created_at` protokolu:

| Stáří | Výsledek | Změna protokolu |
|---|---|---|
| Méně než 24 hodin | `ceka_na_data` | Tato větev sama nic nepřepíše |
| Alespoň 24 hodin | `nelze_posoudit` | `success=NULL`, metriky prázdné, `outcome_evaluated=True` |

Čekání tedy není neúspěch. Po konečném „nelze posoudit“ se položka už nevybírá jako běžný čekající protokol; znovu ji může posoudit příslušná přestavba nebo ruční přehodnocení.

Při běžném založení protokolu se `created_at` nastaví na čas jídla. Při pozdější aktualizaci již existujícího protokolu se však tento sloupec nepřepíše. Po přesunu starého jídla na nový čas tak může stáří a skutečné nové okno nesouhlasit. Synteticky bylo doloženo, že takový protokol může bez CGM okamžitě dostat „nelze posoudit“. Tuto současnou hranici není správné v návodu popsat jako spolehlivé čekání 24 hodin od každého nově opraveného času jídla.

Samotný `vyhodnot_protokol` neobsahuje minimální čekání čtyř hodin a dotaz na CGM zde neořezává koncem `now`. Běžné frontové a přestavovací volání vybírají starší protokoly předem. Přímý volající musí tyto podmínky znát; ochrana není součástí každého jednotlivého helperu.

## TIR a výsledek „úspěch“

Po splnění datové brány se místní jídelní TIR počítá **z počtu bodů**, nikoli délky času:

```text
TIR = round(100 × počet bodů s 3,9 ≤ CGM ≤ 7,8 / počet vybraných bodů, 1)
úspěch = TIR ≥ 70 a bez záchrany a minimum CGM ≥ 3,9
```

„Bez záchrany“ znamená nulový počet nesmazaných rescue událostí účtu v celém okně 0–240 minut. Na množství události tato podmínka nezávisí. Maximum a minimum jsou extrémy vybraných hodnot; čas maxima je zaokrouhlený minutový odstup prvního maxima podle pořadí časového výběru.

Tato metrika má jiné rozmezí a jiný účel než obecné TIR souhrny v [kapitole statistik](statistiky.md). Komentář zdroje odkazující na ADA není sám odborným dokladem celé této kombinace: čtyřhodinové okno, horní mez 7,8, rescue podmínka, minimální hodnota a následný výběr dávkové historie jsou konkrétní pravidla aplikace.

Časová brána a bodový TIR se nesmějí zaměnit. Při proměnlivé kadenci má hustěji naměřená část okna větší váhu v TIR. Syntetický příklad s 17 body mimo rozmezí po 15 minutách a dalšími 61 body v rozmezí během první hodiny dává 61/78 = 78,2 %. V tomto helperu neprobíhá časové převážení ani odstranění všech duplicitních měření pro výpočet TIR.

## AUC, epizody a trend

AUC je plocha nad výchozí glykémií v mmol/l·min. Výchozí hodnota se bere z téhož vybraného zdroje: nejbližší bod v ±7,5 minutách kolem jídla, při stejné vzdálenosti přednostně před jídlem. Pokud není, použije se uložené `cgm_before`, případně 6,0. Uložené `cgm_before` se tím nezmění.

Pro každý sousední pár se spočítá:

```text
příspěvek = (max(0, v₁ − baseline) + max(0, v₂ − baseline)) / 2 × Δt
```

Započítají se jen rozestupy `0 < Δt ≤ 20 min`; součet se zaokrouhlí na jedno desetinné místo. Implementace ořezává rozdíly v koncových bodech před lichoběžníkem. Není to přesné rozdělení úseku v místě průchodu baseline. Například hodnoty 4 a 8 při baseline 6 a rozestupu 10 minut dají v tomto kódu 10 mmol/l·min.

Epizoda TAR má hodnoty striktně nad 10,0 po alespoň 30 minut; epizoda TBR striktně pod 3,9 po alespoň 15 minut. Délka souvislé řady je čas posledního minus prvního bodu plus jedna typická kadence. Kadence je medián kladných rozestupů nejvýše 20 minut z celé předané křivky. Nesplněná hodnota nebo mezera větší než 20 minut epizodu přeruší. Jediný bod bez odhadnutelné kadence proto sám nevytváří patnáctiminutovou epizodu.

Trend se počítá z prvního a posledního bodu stejného zdroje v posledních 25 minutách před jídlem včetně času jídla. Rychlost je rozdíl mmol/l dělený skutečnými minutami. Nad +0,03 je `rising`, pod −0,03 `falling`, mezi nimi včetně obou hranic `stable`; rychlost se ukládá na čtyři desetinná místa. Méně než dva časy nebo nulový časový rozestup znamenají chybějící trend.

AUC, epizody ani trend přímo neurčují zdejší boolean `success`. Některé vstupují do zobrazovaného skóre:

```text
skóre = 0,5 × TIR
      + (20, pokud nebyla záchrana, jinak 0)
      + (15, pokud nebyla TBR epizoda, jinak 0)
      + (0, pokud byla TAR epizoda a TIR < 70, jinak 10)
      + min(5, max(0, minimum − 3,9) × 3)
výstup = round(min(100, skóre), 1)
```

Skóre a úspěch jsou různé výstupy. Synteticky může záchrana změnit úspěch na neúspěch, zatímco skóre zůstane 80. Koeficienty skóre jsou vlastní implementační pravidlo, nikoli zde odborně validovaný souhrnný klinický ukazatel.

## Fronta a ověření

Jedno frontové volání vybírá nejvýše 20 nevyhodnocených vlastních protokolů striktně starších než čtyři hodiny. Řadí je podle `created_at` a ID. V paměti procesu si pamatuje poslední dvojici, aby dvacet čekajících položek trvale neblokovalo pozdější. Na konci fronty se vrací na začátek; restart tuto paměť ztratí.

Zachycená chyba mladší položky ponechá možnost opakování. Chyba položky staré alespoň 24 hodin nastaví neúspěch, skóre nula a vyhodnoceno; jde o jinou větev než běžné „nelze posoudit“ při málu dat. Celá dávka má jeden závěrečný commit, bez savepointu pro každou položku.

Kanonické dokumentační ověření se 182 kontrolami zahrnuje původní aritmetiku, datové brány, stavové větve a souvislosti se [druhou dávkou](druha-davka.md). SQL dotazy se sestavovaly nad minimálními mapami, výsledkové řádky a okolní služby byly výslovné náhrady. Skutečný PostgreSQL, klinická data ani telefonní průchod se tím neověřovaly. Časová platnost je uvedena ve [společném manifestu](../zmeny/vydani.md).

[Čtení odezvy a agregace časování](../technika/statistiky-jidla-api.md) rozlišuje uložené vyhodnocené jídlo od všech zapsaných jídel. Klasifikace časování má překryv: −10 minut patří do early i optimal. Ukazatel data-quality počítá tři podmínky dostupnosti; není to procento klinické úplnosti. Matematický popis a syntetické příklady jsou v odkazované kartě.

Samostatná [tříhodinová statistická odezva](auc-odezva-jidla.md) v MealResponse používá minimum před jídlem jako baseline, okno180 minut a jiný výpočet pokrytí. AUC ani kritérium dostatku dat tohoto protokolu se s ní nesmějí ztotožnit.
