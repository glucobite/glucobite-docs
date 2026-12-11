# Semafory částí dne a zjednodušená mapa reportu

[Medicínská příručka](README.md) · [Report pro uživatele](../uzivatel/report-a-sdileni.md) · [Statistické váhy](statistiky.md) · [Reference funkcí](../reference/backend/report-semafory.md)

**Karty CALC-REPORT-BLOKY a CALC-REPORT-MAPA.** Aktivní chování [dokumentovaného snímku](../zmeny/vydani.md). Vlastník: reporty, odborné posouzení pravidel. Kontrola kódu a syntetických příkladů 23. října 2026; klinické převzetí neproběhlo.

Report nabízí několik pohledů na stejná měření. Semafory hodnotí pět částí dne pomocí časových vah. Malá mapa v lékařském souhrnu skládá šest čtyřhodinových skupin a počítá jednotlivá měření. Velká hodinová mapa navíc zobrazuje průměr nebo směrodatnou odchylku. Rozdílný výsledek těchto pohledů nemusí být početní chyba: liší se seskupení, jmenovatel i podmínky dostupnosti.

**Zelená malá mapa není obecné potvrzení splnění všech glykemických cílů.** Při odlišné osobní horní mezi má konkrétní doložené omezení popsané níže. Pro výklad je potřeba číst číselné podíly, jejich meze a dostupnost dat.

## Pět částí dne pro semafory

| Část | Začátek včetně | Konec bez této hodiny | Délka pro pokrytí |
|---|---:|---:|---:|
| Noc | 00:00 | 06:00 | 360 min |
| Ráno | 06:00 | 12:00 | 360 min |
| Odpoledne | 12:00 | 18:00 | 360 min |
| Večer | 18:00 | 22:00 | 240 min |
| Pozdní večer | 22:00 | 24:00 | 120 min |

Tabulka pochází ze společných [denních oken](cgm-a-cas.md). Zařazuje se podle místní hodiny měření v časovém pásmu reportu; předvolená záloha pásma a práce s kontextem patří k [jazyku a času reportu](../technika/jazyk-reportu.md). Dnešní semafor nemá blok přes půlnoc. Délka je pevný počet minut podle hodin, nikoli individuálně spočtená délka dne při změně letního času.

## Časové váhy, procenta a pokrytí

Export nejprve zavolá původní vážení nad celou CGM řadou. Získané váhy v minutách rozdělí do částí dne podle časové značky příslušného měření. **Váhu bodu na hranici nerozdělí mezi dva bloky.** Pravidla krajů, duplicit a velkých mezer jsou vysvětlena ve [statistické kartě](statistiky.md); zde se na řadu aplikuje tento již existující algoritmus.

Pro blok s měřeními gᵢ a jejich vahami wᵢ platí:

- Podíl splňující podmínku P = 100 × součet wᵢ pro P(gᵢ) / součet všech wᵢ v bloku.
- Výsledný podíl se zaokrouhlí na jedno desetinné místo.
- Pokrytí = 100 × součet wᵢ v bloku / (počet dní × pevná délka bloku v minutách), nejvýše 100 %.
- Také pokrytí se zaokrouhlí na jedno desetinné místo **před** předáním semaforu.
- Nulový či záporný součet vah dává pomocný podíl 0,0 %. Nedostatek dat musí zároveň vyjádřit stav semaforu; tato nula sama není příznivý výsledek.
- Bez počtu dní je pokrytí neznámé a použije se kompatibilní minimum počtu čtení. Při nekladném počtu dní je pokrytí 0 %.

Syntetické body v 00:00, 00:10 a 00:20 s hodnotami 3, 12 a 12 mmol/L dostanou váhy 12,5; 10; 12,5 min. Součet je 35 min a podíl pod 3,9 vychází 12,5 / 35 × 100 = **35,7 %**, nikoli jeden ze tří bodů, tedy 33,3 %. Pokrytí šestihodinové noci za jeden den je 35 / 360 × 100 = **9,7 %**, takže blok nelze hodnotit.

Dva body v 05:59 a 06:01 dostanou v ověřeném příkladu váhu 8,5 min každý. Celá první váha patří noci, druhá ránu. Jiný příklad se součtem 251,9 min v šestihodinovém bloku má nezaokrouhlené pokrytí přibližně 69,972 %. Předané číslo je již **70,0 %** a kontrolou dostupnosti projde. Je to přesné pořadí současných operací, ne dodatečná tolerance dokumentace.

## Rozhodování semaforu

Vyhodnocení probíhá v tomto pořadí:

1. Je-li známé pokrytí a je menší než 70 %, výsledek je **nelze hodnotit** s důvodem pokrytí, i při vysokém známém TBR/TAR.
2. Jen pokud pokrytí chybí, požaduje se nejméně 12 čtení. Počet menší než 12 nebo chybějící počet dává důvod čtení. Známé pokrytí alespoň 70 % tuto početní podmínku nepoužívá.
3. Při dostatečných datech stačí jediný známý podíl na hranici či nad ní pro **červenou** větev. Seznam porušených podmínek obsahuje všechny takové známé podíly.
4. Není-li porušení, ale některý nutný podíl chybí, výsledek je **nelze hodnotit** s důvodem chybějícího údaje.
5. **Zelená** vyžaduje všechny nutné podíly známé a přísně pod jejich hranicemi.

| Semafor | Podíl | Červená při hodnotě v % |
|---|---|---:|
| Hypoglykémie | Čas s glykémií < 3,0 mmol/L | ≥ 1 |
| Hypoglykémie | Čas s glykémií < 3,9 mmol/L | ≥ 4; při příznaku senior ≥ 1 |
| Hyperglykémie | Čas s glykémií > 13,9 mmol/L | ≥ 5 |
| Hyperglykémie | Čas s glykémií > 10,0 mmol/L | ≥ 25 |

Meze měření jsou přísné: přesně 3,9 nepatří pod 3,9, přesně 10,0 nepatří nad 10,0. Naopak rovnost procentního cíle již spouští červenou. Podíly pod 3,0 jsou podmnožinou podílů pod 3,9; není správné tato dvě procenta sčítat. Stejně se překrývají podíly nad 13,9 a nad 10,0.

Věková skupina je od 65 let včetně senior, pod 18 let pediatrie, jinak dospělí; chybějící věk používá dospělou větev. Samostatný producent bloků přijímá příznak senior, výchozí False. Hlavní builder nejprve vypočítá bloky touto výchozí větví a po získání profilu je při skupině senior znovu vyhodnotí ze stejných procent se senior=True. Nastaví také příznak ve výstupu. Tento druhý krok mění uvedenou mez TBR pod 3,9; nepočítá znovu CGM podíly a neobchází nedostatek dat. Samotné přiřazení skupiny nehodnotí zdravotní stav. [Celý datový průchod](../technika/report-numerika-a-bloky.md).

Počet hypoglykemických nebo hyperglykemických epizod není v této rozhodovací funkci vstupem pro barvu. Podíly, epizody a počet čtení mají odlišné jednotky a význam. [Sestavení bloků](../technika/report-numerika-a-bloky.md) má vlastní ověření s výslovnými paměťovými nosiči událostí. Přesný výpočet celých epizodových adaptérů reportu zůstává samostatnou navazující oblastí; toto ověření je nevykonávalo.

## Osobní a standardní podíly se nezaměňují

Hyperglykemický semafor používá standardní hranici 10,0 mmol/L. Osobní TAR nad nastavenou horní mezí je doplňující údaj. Současný export poskytuje obě čísla. U staršího vstupu bez standardního TAR jej renderer převezme z osobního TAR jen tehdy, když horní mez odpovídá 10,0 s odchylkou menší než 0,05 mmol/L; jinak zůstane standardní podíl neznámý. Chybějící horní mez má kompatibilní výchozí hodnotu 10,0. [Další podrobnosti tolerance](report-prahy.md).

U přehledu osobního rozmezí má podíl pod cílem přednostně vlastní pole below_target_percent. Teprve když chybí a existuje alespoň jedno čtení, vypočte se zaokrouhlený doplněk max(0; 100 − osobní TIR − osobní TAR). Tento údaj není automaticky časem pod pevnou hranicí 3,9 mmol/L.

Přítomnost klíče porusene označuje vstup za již vyhodnocený: normalizátor jej vrátí beze změny, i kdyby hodnota klíče byla prázdná nebo neúplná. Starší vstup bez klíče přepočítá společným semaforem. Z toho plyne požadavek na konzistenci producenta; renderer není nezávislý validátor libovolného JSON.

## Slovní výsledek a souvislost se snídaní

Pro stav low vzniká zelený box s podíly, pro high červený box se seznamem překročených mezí. Jiné stavy, včetně neznámého či staršího medium, přecházejí na vysvětlení nedostatku dat. Obecná věta vybízí k probrání části dne s lékařem. Ze semaforu se zde neodvozuje konkrétní dávka ani automatická změna léčby.

Ranní hypoglykemický box může doplnit již spočtený typický čas prvního jídla, pokud jej dodaný přehled má. Ranní hyperglykemický box může doplnit popis po snídani: vyžaduje alespoň jeden den a číselný medián vrcholu. Text „bývá vysoko“ používá přísně hodnotu > 10,0 mmol/L. Při známém odstupu k vrcholu vypíše celé minuty po odříznutí desetinné části. Tento helper medián nepočítá a sám nevyžaduje více než jeden den. Nelze jej zaměnit za průkaz opakovaného příčinného vzorce.

Šedé stručné karty při důvodu pokrytí ukazují celé procento času se senzorem. U ostatních důvodů ukazují počet CGM čtení, i když vlastním důvodem chybí jedna metrika. Úplný vysvětlující box tento rozdíl rozlišuje podrobněji v [dostupnosti reportu](../technika/report-dostupnost.md).

## Hodinový podklad a malá mapa 7 × 6

Producent hodinové mapy vytvoří všech 168 kombinací dne týdne a hodiny. Měření za celé období seskupí podle jejich místního dne týdne a hodiny. V buňce je aritmetický průměr na jedno desetinné místo, výběrová směrodatná odchylka na dvě místa (jmenovatel n − 1), počet měření, počet pod 3,9 a počet nad osobní horní mezí. Pro jediný bod je SD neznámá; pro prázdnou buňku jsou průměr i SD neznámé a počty nulové.

Zde se nepoužívají časové váhy ani odstranění opakovaných časových značek. Dva stejně časované body přispějí dvakrát. Příznak cells_with_data počítá buňky s nejméně třemi body. [Barvy velké mapy průměru a SD](report-prahy.md) jsou samostatná pravidla.

Malá mapa slučuje pro každý den týdne tyto hodiny:

| Sloupec | Zahrnuté celé hodiny |
|---|---|
| Noc 22–02 | 22, 23, 0, 1 |
| Ráno 02–06 | 2, 3, 4, 5 |
| Ráno 06–10 | 6, 7, 8, 9 |
| Dopoledne 10–14 | 10, 11, 12, 13 |
| Odpoledne 14–18 | 14, 15, 16, 17 |
| Večer 18–22 | 18, 19, 20, 21 |

To jsou jiné skupiny než pět bloků semaforů. V řádku pondělí první sloupec spojuje pondělní 00–02 a pondělní 22–24; nepřipojuje úterní čas. Představuje tedy souhrn hodin stejného dne týdne, nikoli jednu konkrétní noc přes půlnoc.

TBR = 100 × součet hypo_count / součet count; TAR obdobně z tar_count. Obě procenta se zaokrouhlí na jedno místo. Bez měření vznikne (neznámé, neznámé, 0). Pokud starší buňce chybí tar_count, použije se nula; to je kompatibilní chování, nikoli nově zjištěná nepřítomnost vysokých hodnot.

Barvy se vybírají v pořadí:

1. Šedá: TBR neznámé nebo celkem méně než tři měření.
2. Červená: TBR pod 3,9 dosáhne alespoň 4 %, u seniora alespoň 1 %.
3. Žlutá: TAR dosáhne alespoň 25 % **a zároveň** osobní horní mez odpovídá 10,0 s tolerancí < 0,05.
4. Jinak zelená.

Malá mapa neposuzuje samostatně podíl pod 3,0, pokrytí 70 % ani počet různých dní. Tři body mohou pocházet z jedné hodiny jediného dne. Při jiné frekvenci měření může početní podíl dávat jinou váhu částem období než časově vážený semafor.

## Doložené omezení zelené buňky

Při osobní horní mezi odlišné od 10,0 se žlutá větev vypne a zmizí její legenda. Zelená ale stále nese popisek **„V cíli“**. Původní producent, agregace, barva a legenda byly společně vykonány nad třemi vymyšlenými měřeními 14 mmol/L v jedné hodině, s osobní horní mezí 8 mmol/L:

| Údaj | Výsledek |
|---|---:|
| Počet měření | 3 |
| Podíl pod 3,9 | 0 % |
| Podíl nad osobní mezí 8 | 100 % |
| Všechna měření nad standardní mezí 10 | Ano |
| Barva malé mapy | Zelená |
| Text zelené legendy | V cíli |

To je prezentační rozpor **FIND-D3-612**. Zelená v této konfiguraci znamená pouze, že se nezapnula červená větev a není povolena žlutá; nelze ji číst jako doložené splnění osobního či standardního horního cíle. Poznámka reportu o skryté žluté tento rozsah zčásti vysvětluje, ale popisek zelené zůstává. Nejde o doložený incident konkrétního pacienta a aplikace při dokumentování změněna nebyla.

## Odborný podklad a vlastní pravidla programu

Konsenzus L4-01 uvádí celodenní cíle pro různé skupiny osob a v tabulce 2 doporučuje přibližně 14 dní s alespoň 70 % dostupných CGM dat. Tabulka 3 je podkladem uvedených standardních mezí TBR/TAR; skupina starších či vysoce rizikových osob má zvláštní cíle. Citace nepředepisuje automatickou věkovou hranici 65 let ani právě pět bloků GlucoBite. [Battelino et al., 2019, tabulky 2–3](https://pmc.ncbi.nlm.nih.gov/articles/PMC6973648/).

Použití celodenních procentních cílů na kratší bloky, minimum 70 % pro každý blok, zaokrouhlení před hodnocením, kompatibilních 12 čtení a barvy malé mapy jsou implementační rozhodnutí projektu. Citace procenta sama nevaliduje tyto kombinace. Podíl počtu měření není obecně neplatná metrika; zde je důležité výslovně znát jmenovatel a odlišné zpracování mezer či četnosti měření.

Přesný vztah nynějších pravidel k novějším doporučením, včetně věkové klasifikace a dalších cílových ukazatelů, rozlišuje [karta prahů](report-prahy.md). Tato stránka neprohlašuje nezávislé klinické ověření barev, individuálních cílů, pediatrické aplikace nebo celého reportu.

## Ověření

**100 ze 100 izolovaných kontrol** ověřilo 20 původních definic, původní časové váhy, denní okna, převod místního času a přesnou legendu malé mapy. Příklady zahrnuly rovnosti, nedostatek dat, chybějící metriky, osobní meze, duplicitní časy, rozdíl počtů a minut i reprodukci zelené buňky. Očekávání byla odvozena samostatně z rozhodovacích tabulek a jednoduché geometrie časových vah.

Překlad dne týdne a značka citace byly výslovné syntetické nosiče. Kontroly nespouštěly celý renderer, SQL, detekci epizod, plné sestavení rizikových bloků, skutečná zařízení ani klinický postup. Osm vybraných historických revizí a 40 přímých volání dokládá návaznosti; historie nahrazených pravidel zůstává v pracovní evidenci. [Podrobnosti ověření](../vyvoj/overeni-dokumentace.md#overeni-report-semafory).
