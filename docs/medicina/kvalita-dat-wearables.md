# Kvalita dat hodinek a prstenu

[Matematická příručka](README.md) · [Registr a reportové stavy](../technika/registr-wearables.md) · [Volba denní hodnoty](../technika/priorita-wearables.md) · [Report pro uživatele](../uzivatel/report-a-sdileni.md)

Číslo „kvalita dat“ popisuje relativní množství přijatých záznamů. Pro každý zdroj je 100 % jeho vlastní nejbohatší den ve vybraném období. **Není to hodnocení zdravotního stavu, přesnosti přístroje, úplnosti všech metrik ani procento doby nošení.** Stejné procento u dvou lidí nebo ve dvou různých obdobích může znamenat jiný objem dat.

Vlastník: serverový report. Implementace je v wearable_source_registry.py; [úplná reference](../reference/backend/registr-wearables.md) popisuje jednotlivé funkce a chyby. Karta zachycuje aktuální zdrojový stav. Izolované aritmetické kontroly jsou součástí 77 kontrol registru; klinická validace této vlastní heuristiky doložena není.

## CALC-WEARABLE-DATA-QUALITY — vstupy a jednotky

Vstupem je vlastník, období, časové pásmo, přehled používaných zdrojů a mapa objemů po kalendářních dnech. Zdroj v reportovém stavu not_used se vynechá. Zdroj connected_no_data je zahrnut s 0 %. Pozastavený nebo odpojený zdroj s historickými daty může být used a do výpočtu vstoupit; jednorázově vynechaný zdroj nevstupuje.

| Zdroj | Přednostní objem dne | Náhrada, pokud v celém období nejsou vzorky |
|---|---|---|
| Oura | Počet řádků tepových vzorků | Přítomnost spánku + přítomnost readiness, tedy 0, 1 nebo 2. |
| Garmin | Počet řádků realtime | Přítomnost denního souhrnu, tedy 0 nebo 1. |
| Health Connect | Počet řádků tepu | Přítomnost denního souhrnu s aspoň jednou naměřenou hodnotou, tedy 0 nebo 1. Podmínka hodnoty platí pro současný kód repozitáře (N19, [v původní evidenci run5: nenasazeno](../zmeny/vydani.md#run5-nenasazeno); nasazeno s backendem 1.53.0 1. listopadu 2026 a obsaženo i v backendu 1.55.1, nasazeném 12. listopadu 2026, viz [evidence vydání](../zmeny/vydani.md)). |

Rozhodnutí o náhradě platí pro **celé období**. Jakmile existuje alespoň jedna položka mapy vzorků, denní souhrny nedoplní díry v ostatních dnech. Vzorkový a denní způsob se uvnitř období nekombinují.

Současný výstup jednotku odvozuje staticky z registru: „vzorků tepu“, „minutových vzorků“ nebo „vzorků tepu z telefonu“. Při denní náhradě se tento popisek nezmění. Hodnota nejlepšího dne 2 u Oury proto může znamenat dvě přítomné denní tabulky, nikoli dva tepové vzorky. Je to omezení současného výstupu, které je nutné při čtení detailu zohlednit.

## Přesný postup

1. Z období se vytvoří uzavřený seznam lokálních dat. Reportový obal od lokálního konce odečte jeden den, protože očekává výlučnou koncovou půlnoc.
2. Pro každý den se vezme int(objem nebo 0). Chybějící datum tedy přispívá nulou; položky mimo interval se ignorují.
3. Nejlepší objem B je maximum denních objemů. Při shodě se za nejlepší označí první den chronologicky.
4. Pro kladné B je denní procento zaokrouhlení 100 × objem / B na jedno desetinné místo.
5. Procento zdroje je průměr těchto již zaokrouhlených denních procent, znovu zaokrouhlený na jedno desetinné místo.
6. Celkové procento je prostý průměr zahrnutých zdrojů, opět na jedno desetinné místo. Zdroj s častějším vzorkováním nemá větší váhu.

Výstup zdroje obsahuje quality_pct, best_day, best_day_volume, days_with_data, days_total a daily_pct. Souhrn má overall_pct, detaily zdrojů, basis se jmény zdrojů a vysvětlení individuálního základu.

Prázdný nebo obrácený interval vrací quality_pct=None a nula dnů. Při neprázdném intervalu a B<=0 vrací 0 %, nejlepší den None a denní nuly. Zahrnutému zdroji bez spočítaného procenta souhrn přiřadí 0 %. Neexistuje-li žádný zahrnutý zdroj, overall_pct=None; není to 0 ani 100.

## Modelový příklad

| Den | Počet záznamů | Procento vůči nejlepšímu dni |
|---|---:|---:|
| 1 | 100 | 100 % |
| 2 | 50 | 50 % |
| 3 | žádný | 0 % |

Kvalita tohoto zdroje je (100 + 50 + 0) / 3 = 50 %. Pokud druhý zahrnutý zdroj má 80 %, celek je 65 %. Pokud je druhý připojený, ale bez dat, jeho příspěvek je 0 % a celek 25 %. Pokud jej pacient vůbec nepoužívá a v období nejsou jeho data, není ve jmenovateli a celek zůstane 50 %.

Změna vybraného období může změnit nejlepší den, a tím i procenta pro tentýž dřívější den. Pokud období obsahuje den s neobvykle vysokým množstvím nebo duplicitami, sníží se relativní procenta ostatních dnů. Stejně tak pravidelně nižší sběr může dosahovat 100 %, pokud nemá v období bohatší referenční den.

## Meze a neúplnost

Počet zahrnuje řádky, nikoli ověřenou dobu validního signálu. Samotná přítomnost denního souhrnu nepotvrzuje všechny jeho metriky. Počítání nehodnotí fyziologickou správnost, kalibraci, souvislé pokrytí, počet zařízení ani shodu času s realitou.

Vlastní čistá funkce neomezuje záporné vstupy. Při kladném nejlepším dni by záporný objem dal záporné denní procento; běžné databázové COUNT produkuje nezáporné počty. Přímý volající s neobvyklým vstupem tedy nemá automatickou validaci.

Chybu načtení objemu reportový obal loguje a nahrazuje prázdnou mapou. Výsledných 0 % proto může znamenat jak žádné záznamy, tak selhání dotazu. Výpočet sám nevrací samostatný příznak této chyby. Ochrana před pádem nezaručuje znalost skutečné úplnosti.

Počet „dnů s daty“ v přehledu zdrojů má jiné skládání než zdejší days_with_data: bere maximum dvojice dílčích počtů a u denních tabulek má jiné zacházení s koncem období. Nejde o totožný ukazatel a čísla nemusejí souhlasit. [Technická kapitola](../technika/registr-wearables.md) uvádí konkrétní podmínky.

Tato heuristika je součástí popisu dat ve zprávě. Sama není měřením účinku léčby a nedokládá správnost či úplnost následných zdravotních závěrů. Při interpretaci je třeba číst současně zdroj, období, nejlepší objem, skutečné pokrytí požadované veličiny a důvod chybění.

## Jak se kvalita a dostupnost projeví v reportu

[Reportové odznaky a chybějící sekce](../technika/report-dostupnost.md) mají vlastní pravidla. Procentní odznaky používají hranice 50/80 a zaokrouhlují až po výběru barvy; tečka zdroje vyžaduje počet 5. Tyto výstupy nelze zaměnit s relativním objemem vůči vlastnímu nejlepšímu dni ani s klinickým hodnocením. Příslušná karta CALC-REPORT-DOSTUPNOST vysvětluje také rozdíl neznámého přehledu a známého nepoužívání.
