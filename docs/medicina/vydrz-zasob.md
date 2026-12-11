# Výdrž skladových zásob a nízký stav

[Matematická příručka](README.md) · [Zásoby pro uživatele](../uzivatel/zasoby.md) · [Technika](../technika/zasoby.md) · [Reference](../reference/backend/zasoby.md)

**ID:** CALC-SUPPLY-DAYS. Vstupem jsou evidované skladové kusy a zaznamenané dávky; výstupem odhad dní a příznak is_low. Jde o software pro evidenci, nikoli výpočet potřebné léčebné dávky. Pravidla odpovídají současnému routeru v [doloženém snímku](../zmeny/vydani.md).

## Jednotky a výchozí hodnoty

| Vstup | Senzor | Inzulin |
|---|---|---|
| quantity | Počet zásobních senzorů; server dovoluje i zlomek | Počet zásobních per nebo náplní; není to počet IU |
| Kapacita kusu | days_per_item, při chybějící hodnotě 14 dní | units_per_item, při chybějící hodnotě 300 IU |
| low_threshold | Práh v kusech, při založení výchozí 2 | Práh v odhadovaných dnech, při založení výchozí 14 |
| Historie spotřeby | Pro tento výpočet se nepoužívá | Vlastní nesmazané dávky bez prostřiků od UTC nyní minus 14 dní |

Čtrnáctidenní senzorový fallback je serverová hodnota pro nevyplněný údaj. Mobilní předvolba konkrétního modelu může být jiná. Ani 300 IU nelze považovat za univerzální skutečný obsah každého výrobku; používá se hodnota konkrétní položky.

## Senzory

Označme Q počet kusů a D dní na kus. Server vrací round(Q × D, 1). Nízký stav se porovnává přímo Q ≤ práh v kusech. Dva senzory po 15 dnech znamenají odhad 30 dní; při prahu 2 kusy je is_low=True. Půl kusu po 10 dnech dává 5 dní, protože server zlomek nezakazuje. Jde o aritmetický kontrakt, nikoli doporučení půlit fyzický senzor.

## Průměr inzulinu

Dotaz je omezen účtem, is_deleted=False, is_prime=False a dolním časem včetně přesné hranice. Horní mez času chybí: omylem zaznamenaná budoucí dávka se může do vstupu dostat. Zvolený čtrnáctidenní interval není čtrnáct pevných kalendářních dnů od půlnoci.

Dávky se poté rozdělí po místních dnech Europe/Prague. Tato cesta nepředává individuální profilové pásmo. Rychlá množina zahrnuje rapid, novorapid, humalog, apidra, fiasp, lispro a aspart; bazální long a slow. Porovnání názvů je bez rozlišení velikosti písmen. Celková spotřeba zahrnuje navíc mixed v plné hodnotě, bez rozdělení na rychlou a bazální část. Neznámý typ se do celkového součtu nepřidá.

Pro každý typ se nejprve zaokrouhlí denní součet na desetinu IU. Průměr je součet těchto denních hodnot dělený počtem dnů s danými daty, znovu zaokrouhlený na desetinu. Chybějící dny se nepřidávají jako nula a jednotlivé typy mají různé jmenovatele.

Příklad syntetických tří dní:

| Místní den | Rychlý inzulin | Bazální | Mixed | Celkem |
|---|---:|---:|---:|---:|
| A | 12 IU | 20 IU | — | 32 IU |
| B | 8 IU | — | 40 IU | 48 IU |
| C | — | 30 IU | — | 30 IU |

Rychlý průměr je (12+8)/2 = 10 IU/den. Bazální je (20+30)/2 = 25 IU/den. Celkový je (32+48+30)/3 po zaokrouhlení 36,7 IU/den. Součet průměrů 10+25 není celkový průměr. Prázdná složka nebo výsledek nekladný po zaokrouhlení znamená neznámou spotřebu; například 0,04 IU za jediný den se zaokrouhlí na nulu a neposkytne použitelný průměr.

## Rezerva, výdrž a pořadí zaokrouhlení

Rezerva je round(Q × jednotky na kus, 1). Pro položku typu rapid se použije rychlý průměr, long bazální, při neurčeném či historicky neznámém typu celkový. Dny = round(rezerva / kladný průměr, 1). Při dvou kusech po 300 IU a rychlé spotřebě 10 IU/den tak vyjde 60 dní, pro bazální spotřebu 20 IU/den 30 dní.

Nízký stav se porovnává až z výsledných zaokrouhlených dní. V původním Pythonu ověřené hodnoty 140,49 IU při průměru 10 vytvoří rezervu 140,5 a 14,1 dne; 140,39 vytvoří 140,4 a 14,0 dne. Při prahu 14 je první stav dostatečný, druhý nízký. Pořadí zaokrouhlení nelze nahradit jediným zaokrouhlením původního podílu. Python pracuje s binárními float; hraniční desetinné vstupy je nutné reprodukovat stejnou implementací.

## Neznámé a nulové údaje

Bez kladné spotřeby je days_left=null. U kladného počtu kusů přitom zůstane is_low=False; neznámý odhad tedy není potvrzení dostatečné zásoby. Při quantity ≤ 0 je is_low vždy True, i když spotřebu neznáme. reserve_iu se dá vypočítat i bez historie.

Výstupní units_per_item/days_per_item může zůstat null, přestože výpočet použil fallback. avg_daily_use je přesný alias avg_daily. Klient nesmí null přepsat na číselnou nulu nebo chybějící kapacitu interpretovat jako nulový obsah.

## Souvislosti a ověření

Aktivní náplň pera používá jinou místní třicetidenní projekci; skladová položka není její kopie. Zásoba se odečítá po kusech pomocí consume, nikoli automaticky o každou jednotku uložené dávky v tomto routeru. [Technický popis](../technika/zasoby.md) vysvětluje souběh, účtenky a opakování.

Původní funkce a Pydantic modely byly ověřeny ve 109 kontrolách společně s databázovými operacemi nad syntetickou paměťovou databází. Ověření neprokazuje úplnost zaznamenaných dávek, skutečný obsah skladu, budoucí spotřebu ani klinickou přijatelnost odhadu. Zdrojem pravidla je implementace; nejde o převzaté klinické doporučení.
